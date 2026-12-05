---
description: 承接上一篇“想用 Frida 绕过 Pinning 抓包却一挂就崩”，用大白话讲清反调试原理，复现 Frida 17 被杀与 5.4 内核报错，并用 rf7 实现稳定注入
icon: shield-alert
---

# 02 反调试篇：突破 Frida 检测实现稳定注入

承接上一篇：我们在尝试抓包时发现 `libttboringssl.so` 做了 SSL Pinning，于是决定用 **Frida** 注入进红果进程去关掉证书校验——结果刚把 Frida 挂上去，红果直接闪退崩溃！

> **小白名词解释：什么是“注入（Hook）”？什么是“反调试”？**
> - **注入（Hook）**：就像给正在运行的 App 装一个“监听器”或“外挂插件”（最常用的工具叫 **Frida**）。装上后，我们既能拦截 App 内部的函数、修改它的参数，也能直接替 App 调用它自己的函数。
> - **反调试**：App（这里是 `libmetasec_ml.so`）为了防破解，会在后台偷偷检查“有没有人给我装了 Frida？”。一旦发现，App 就会立刻自我了断（闪退）。

不解决反调试，后面抓包和分析全都没法做。本篇记录我们踩过的三个坑以及突破方法。

---

## 一、复现现象：为什么标准 Frida 挂不住？

先检查电脑端 Frida 版本，以及手机里 `frida-server`（手机端服务端）和红果 App 是否在运行：

```bash
# 查看电脑端 frida 命令的版本
frida --version

# su -c 表示用 Root 管理员权限在手机上执行命令
# ps -ef 列出手机当前所有正在运行的进程
# grep -E "frida|phoenix" 只筛选名字里带 frida 或 phoenix 的行
# grep -v grep 把 grep 命令自己那一行过滤掉
adb shell "su -c 'ps -ef | grep -E \"frida|phoenix\" | grep -v grep'"
```

预期输出：
```text
17.24.3
root          4415     1 0 07:38:14 ?     00:00:12 frida-server -D
u0_a194      19377  1003 7 17:47:38 ?     00:02:02 com.phoenix.read
```
第二列数字就是 **PID（进程号）**，这里红果的 PID 是 `19377`。

### 踩坑 1：Frida 17 跑老脚本直接报 `Java is not defined`

```bash
# 找出 frida 命令使用的是电脑上哪一个 Python 解释器（避免 import frida 找不到模块）
PY=$(head -n 1 /usr/local/bin/frida | sed 's/^#!//')

# 用这个 Python 连接 USB 手机，附加到红果进程（19377），并注入一段最简单的 JS 脚本
$PY -c '
import frida
s = frida.get_usb_device(timeout=5).attach(19377)  # 附加到目标进程
sc = s.create_script("Java.perform(function(){ send(\"ok\"); });")  # 创建 JS 脚本
sc.on("message", lambda m, d: print(m))            # 收到脚本发来的消息就打印出来
sc.load()                                          # 启动脚本
'
```

实际报错：
```text
{'type': 'error', 'description': "ReferenceError: 'Java' is not defined", 'stack': "ReferenceError: 'Java' is not defined\n    at <eval> (/script1.js:1:1)"}
```

**为什么？** 这不是 App 拦的，而是 **Frida 17 的版本变化**——从 17 开始，`Java` 对象不再默认内置在全局环境里，老教程里的 `Java.perform(...)` 会直接报错。

### 踩坑 2：改用纯原生脚本后，`spawn` 秒退、`attach` 过几秒被杀

我们绕开 `Java`，改用纯底层原生脚本测试 Frida 的两种注入方式：
- **`spawn` 模式（抢跑拦截）**：让 Frida 从零拉起 App，在它执行第一行代码前就挂上——启动不到 2 秒直接闪退。
- **`attach` 模式（半路插队）**：等 App 正常启动站稳后再挂上去——脚本刚加载成功打印了 `READY`，结果过 **3~5 秒**突然报错：
  ```text
  frida.InvalidOperationError: script has been destroyed
  ```
  紧接着红果进程直接消失。

### 思路推演：为什么会“过 3~5 秒才死”？

把两个现象连起来，就能反推出对方的检测逻辑：
1. **`spawn` 秒退** → App 刚启动时有一次同步检查，发现有人正在调试自己（Linux 会给每个进程建一份体检表 `/proc/self/status`，其中 **`TracerPid`** 记录“此刻谁在调试我”；正常为 `0`，一旦被调试器盯上就会变成非 `0`），App 一看不是 `0` 就当场退出。
2. **`attach` 能活 3~5 秒再死** → 说明 App 后台开了一个**定时巡检线程**（每隔几秒扫一遍），专门查上游 Frida 的经典特征：
   - 进程里的线程名（Frida 默认会建 `gum-js-loop`、`gmain`、`gdbus`）
   - 内存地图 `/proc/self/maps`（里面会出现 `frida-agent` 字样）
   - 本地通信端口（Frida 默认监听 `27042` 端口）

**破局思路**：既然对方盯着上游 Frida 的特征扫，那就**换一个没有这些默认特征的独立注入器 `rustFrida`**，并用 **`attach` 模式**避开启动期的同步检测。

---

## 二、踩坑 3：为什么原版 `rustFrida` 在旧内核手机上报错？

直接运行原版 `rustfrida` 时：

```bash
adb shell "su -c '/data/local/tmp/rustfrida --pid 19377 -l /data/local/tmp/test.js'"
```

实际报错：
```text
 [*] 正在附加到进程 PID: 19377 (Frida-style bootstrapper)
 [✓] bootstrapper 完成: libc API 已解析
 [✗] 注入失败: pidfd_getfd(pid=19377, fd=335) 失败: Function not implemented (os error 38)
```

**白话解释**：
- `Function not implemented` 意思是“手机内核压根没有这个功能”。
- 原版 `rustFrida` 需要靠内核的 `pidfd_getfd` 把通信管道从外部“递”进目标进程——这是 **Linux 5.6 内核**才新增的功能，而 OnePlus 9 底层还是 **Linux 5.4**。
- **解决办法**：给 `rustFrida` 打补丁，改用 Linux 全版本都支持的 **abstract Unix socket**（相当于在内存里约好一个暗号地址，注入后两边自己连上）。打完补丁编译出的二进制就是手机里的 `/data/local/tmp/rf7`。

---

## 三、完整实操：用 `rf7` 稳定注入并验证

{% stepper %}
{% step %}
### 1. 先冷启动红果，拿一个干净的 PID

```bash
# am force-stop：彻底杀掉红果进程（防止之前注入残留脏状态导致崩溃）
adb shell "am force-stop com.phoenix.read"

# monkey -p ... 1：模拟点击桌面图标启动红果；>/dev/null 2>&1 丢掉多余日志
adb shell "monkey -p com.phoenix.read -c android.intent.category.LAUNCHER 1" >/dev/null 2>&1

# 等 4 秒让 App 启动完毕、把核心 .so 都加载进内存
sleep 4

# pidof 查出红果的新 PID；tr -d '\r' 去掉 Android 输出末尾自带的回车符
PID=$(adb shell "pidof com.phoenix.read" | tr -d '\r')
echo "PID=$PID"
```

预期输出：
```text
PID=23438
```
{% endstep %}

{% step %}
### 2. 写一个最小验证脚本推送到手机

```bash
# cat << 'EOF' > 文件路径：把下面到 EOF 为止的内容原封不动写成手机上的一个文件
adb shell "cat << 'EOF' > /data/local/tmp/verify_rf7.js
// Module.findExportByName(库名, 函数名)：去内存里查找某个 .so 对外公开的 C 函数地址
// 这里顺便测试能否找到下一篇抓包要用的 libttboringssl.so 里的 SSL_do_handshake
var p = Module.findExportByName('libttboringssl.so', 'SSL_do_handshake');
console.log('[OK] SSL_do_handshake=' + p);
EOF"
```
{% endstep %}

{% step %}
### 3. 注入并验证进程能稳稳活过 8 秒

```bash
# 为什么要写 (sleep 8; echo "exit") | ... ？
# 因为 rf7 是交互式命令行，直接跑在脚本里读不到键盘输入（EOF）会瞬间退出。
# 用管道先等 8 秒，再给它发一句 "exit"，就能让它稳稳挂载 8 秒后再优雅卸载！
(sleep 8; echo "exit") | adb shell "su -c '/data/local/tmp/rf7 --pid $PID -l /data/local/tmp/verify_rf7.js'"

# 再次查询红果 PID，确认它还活着且没有重启
adb shell "pidof com.phoenix.read"
```

预期输出：
```text
 [✓] Loader: agent 加载成功
 [✓] Agent 已连接
 [*] 加载脚本: /data/local/tmp/verify_rf7.js
 [agent] [JS] [OK] SSL_do_handshake=0x713fbd16c0
=> undefined
rustfrida>  [*] 退出交互模式
 [agent] [agent] 退出清理完成，准备关闭 socket
23438
```

看到 `SSL_do_handshake=0x713fbd16c0`，且最后一行 `pidof` 依然是同一个 `23438`，反调试这关彻底拿下！
{% endstep %}
{% endstepper %}

---

## 四、`rf7` 写脚本的 4 个语法坑（下一篇立刻用到）

| 场景 | 网上常见 Frida 写法 | `rf7` 正确写法 | 不注意会怎样 |
| --- | --- | --- | --- |
| 进入 Java 环境 | `Java.perform(fn)` | `Java.ready(fn)` | `perform is not a function` |
| 保持脚本运行 | 直接运行 | `(sleep 15; echo "exit") \| ...` | 不保活 stdin 会刚挂上就自动退出 |
| 伪造 C 回调函数 | `new NativeCallback(...)` | 不支持，直接传空指针 `ptr(0)` | 写 `NativeCallback` 会报未定义 |
| 判断指针是否为空 | `ptr.isNull()` | `('' + p) !== '0x0' && ('' + p) !== '0'` | `rf7` 指针没有 `.isNull()` 方法 |

现在注入稳了，我们可以**回到第 1 篇未完成的主线**——进入 **03 抓包篇**，用 `rf7` 绕过 `libttboringssl.so` 的 SSL Pinning 把明文包抓出来！
