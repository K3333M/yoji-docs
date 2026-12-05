---
description: 纯小白 Native 入口定位教程：先给 libmetasec_ml.so 做静态体检看清 OLLVM 混淆，再复用第 3 篇“直接从内存结构体抠指针”的思路，用 15 行 rf7 脚本从 ArtMethod 抠出 libmetasec_ml.so + 0x297890，并反汇编拆穿第一道花指令
icon: cpu
---

# 06 Native 入口篇：从 ArtMethod 抠出 `libmetasec_ml.so + 0x297890` 真身

上一篇我们把 Java 层剥了个精光，锁定了全部 178 个混淆类里唯一的 `native` 入口：`ms.bd.c.k3.a(int cmd, int b, long ptr, String url, Object extra)`。

这一篇的小目标很聚焦：**跨过 Java 与 C/C++ 之间的 JNI 桥梁，不靠猜、不碰易闪退的 `spawn`，在真机运行态中直接找出 `ms.bd.c.k3.a` 绑定到了哪一个 `.so` 的哪一个精确偏移，并反汇编验明正身。**

```mermaid
flowchart LR
    A["Java 唯一 native 方法<br/>ms.bd.c.k3.a"] --> B["读取隐藏字段<br/>Executable.artMethod"]
    B --> C["读取槽位 +0x10<br/>0x71592c2890"]
    C -->|"减去 /proc/PID/maps 基址<br/>0x715902b000"| D["精确文件偏移<br/>libmetasec_ml.so + 0x297890"]
```

---

## 一、第一关：给 `libmetasec_ml.so` 做体检，为什么静态找不到 `k3.a`？

### 1. 现象：4.3 MB 的 `.so` 里，导出表只有 1 个 `JNI_OnLoad`，搜字符串全为 0

第 1 篇侦察和第 5 篇解压 APK 时，我们已经拿到了 `unpacked/lib/arm64-v8a/libmetasec_ml.so`。在动手动态找入口之前，先用电脑自带的 `objdump` 和 `strings` 给它做个基础体检：

```bash
SO=unpacked/lib/arm64-v8a/libmetasec_ml.so

# 1. 查看文件大小与架构
ls -lh "$SO" && file "$SO"

# 2. 查看所有对外导出的函数（排除 *UND* 导入项）
objdump -T "$SO" | grep -v "\*UND\*" | grep -E "^[0-9a-f]"

# 3. 统计导入函数数量
objdump -T "$SO" | grep -c "\*UND\*"

# 4. 搜一搜抓包里的签名头名或 Java 类名
strings "$SO" | grep -iE "x-medusa|x-helios|x-gorgon|x-argus|ms/bd/c/k3" || echo "0 命中"

# 5. 查看 .text 代码段大小，并统计 OLLVM 特征指令（movk 常量分裂 / br,blr 间接跳转）
objdump -h "$SO" | grep -E "Name|\.text"
objdump -d --section=.text "$SO" | awk '
  /^[[:space:]]+[0-9a-f]+:/ { total++; if ($3=="movk") movk++; if ($3=="br"||$3=="blr") br++ }
  END { printf "total=%d movk=%d (%.2f%%) br/blr=%d (%.2f%%)\n", total, movk, movk*100/total, br, br*100/total }
'
```

本机实测输出：
```text
-rw-r--r--  4.3M  libmetasec_ml.so
ELF 64-bit LSB shared object, ARM aarch64, ..., stripped

00000000002a5194 g    DF .data.rel.ro   0000000000000334   JNI_OnLoad
145
0 命中

Idx Name   Size     VMA              Type
 13 .text  0024dd54 0000000000172900 TEXT
total=603923 movk=30210 (5.00%) br/blr=9184 (1.52%)
```

> **小白名词解释：体检报告透露了什么？**
> - **导出符号只有 1 个 `JNI_OnLoad`**：正常如果走“静态注册”，导出表里应该能直接看到 `Java_ms_bd_c_k3_a`；这里完全没有，说明它走的是**动态注册**（启动时在 `JNI_OnLoad` 里偷偷告诉系统 `k3.a` 对应哪个地址）。
> - **`603,923` 条指令 + `5.00% movk` + `1.52% br/blr` + `0 明文`**：这是典型的 **OLLVM 代码混淆**——把一个普通数字拆成多条 `movk` 拼接、把直接跳转改成运行时计算的间接跳转 `br`，并把所有字符串加密，专门防静态分析。

### 2. 猜想

常规教程遇到动态注册，会让你在 App 刚启动时用 `spawn` 模式去 Hook `RegisterNatives` 拦截注册瞬间。但我们在**第 2 篇已经踩过坑**：红果启动期有同步反调试，`spawn` 一挂就秒退！

换个思路——还记得**第 3 篇**我们怎么绕过 `SSL_CTX_set_custom_verify` 的吗？**错过了注册时机不要紧，注册完的地址一定老老实实躺在内存结构体里！**

在 Android ART 虚拟机中，每一个 Java `Method` 对象（父类 `java.lang.reflect.Executable`）里面都有一个隐藏的 `long` 字段叫 **`artMethod`**，它直接指向 C++ 层的 `art::ArtMethod` 结构体；对于已经注册好的 `native` 方法，它的底层 C/C++ 函数指针就存在 `ArtMethod` 结构体的固定槽位里！**只要用我们稳稳能跑的 `rf7` `attach` 进去，把 `ms.bd.c.k3.a` 的 `ArtMethod` 槽位读出来，就能直接拿到精确地址！**

---

## 二、第二关：15 行 `rf7` 脚本从 `ArtMethod` 抠出精确地址与偏移

### 1. 验证：真机读取 `ArtMethod` 槽位并对照 `/proc/$PID/maps`

编写 `find_k3_entry.js`，读取 `ms.bd.c.k3.a` 的 `artMethod` 指针，并依次打印它前面 7 个 8 字节槽位（`+0x0` ~ `+0x30`）：

{% hint style="warning" %}
**实操小坑**：反射读出来的 `artField.get(method)` 是十进制数字字符串（本次为 `1276043856`）。在 `rf7` 里直接写 `ptr('1276043856')` 会被当成十六进制 `0x1276043856` 导致 `RangeError: Invalid memory address`！必须先用 `Long.toHexString(...)` 转成标准 `0x...` 十六进制再传给 `ptr()`。
{% endhint %}

{% code title="find_k3_entry.js" lineNumbers="true" %}
```javascript
Java.ready(function () {
  var K3 = Java.use('ms.bd.c.k3');
  var Mod = Java.use('java.lang.reflect.Modifier');
  var Executable = Java.use('java.lang.reflect.Executable');
  var Long = Java.use('java.lang.Long');

  // 拿到 java.lang.reflect.Executable 里隐藏的 artMethod 字段
  var artField = Executable.class.getDeclaredField('artMethod');
  artField.setAccessible(true);

  var ms = K3.class.getDeclaredMethods();
  for (var i = 0; i < ms.length; i++) {
    if ('' + ms[i].getName() === 'a' && Mod.isNative(ms[i].getModifiers())) {
      // 转成带 0x 前缀的十六进制，避免 rf7 的 ptr() 误解析
      var decStr = '' + artField.get(ms[i]);
      var artMethodPtr = ptr('0x' + Long.toHexString(Long.parseLong(decStr)));
      console.log('[ART_METHOD] dec=' + decStr + ' ptr=' + artMethodPtr);

      // 依次读取 ArtMethod 结构体前几个 64 位指针槽位
      for (var off = 0; off < 0x38; off += 8) {
        console.log('[SLOT +0x' + off.toString(16) + '] ' + artMethodPtr.add(off).readPointer());
      }
    }
  }
});
```
{% endcode %}

冷启动红果后推到真机运行，并紧接着查看同一个进程 `/proc/$PID/maps` 中 `libmetasec_ml.so` 的内存范围：

```bash
adb shell "am force-stop com.phoenix.read && monkey -p com.phoenix.read -c android.intent.category.LAUNCHER 1" >/dev/null 2>&1
sleep 4
PID=$(adb shell "pidof -s com.phoenix.read" | tr -d '\r')
adb push find_k3_entry.js /data/local/tmp/find_k3_entry.js >/dev/null

(sleep 6; echo "exit") | adb shell "su -c 'timeout 10 /data/local/tmp/rf7 --pid $PID -l /data/local/tmp/find_k3_entry.js'" 2>&1 | grep -E "\[ART_METHOD|\[SLOT"
adb shell "su -c 'cat /proc/$PID/maps'" | grep "libmetasec_ml.so" | head -n 3
```

真机实测输出（`PID=24819`）：
```text
 [agent] [JS] [ART_METHOD] dec=1276043856 ptr=0x4c0ee250
 [agent] [JS] [SLOT +0x0] 0x100001094a87a4a0
 [agent] [JS] [SLOT +0x8] 0xffff00020000b837
 [agent] [JS] [SLOT +0x10] 0x71592c2890
 [agent] [JS] [SLOT +0x18] 0x7250cd1400
 ...
715902b000-71593ec000 r-xp 00000000 fd:2a 10456  .../lib/arm64/libmetasec_ml.so
71593ef000-7159414000 r--p 003c0000 fd:2a 10456  .../lib/arm64/libmetasec_ml.so
7159417000-715947e000 rw-p 003e4000 fd:2a 10456  .../lib/arm64/libmetasec_ml.so
```

> **纯小白大白话图解：怎么看懂这几行输出？**
> 1. **把内存想象成一条门牌号街道**：`/proc/$PID/maps` 就是这张**“小区门牌分配表”**，写明了每个 `.so` 文件被系统分配到了哪一段门牌号。
>    - 第一行 `715902b000-71593ec000 r-xp ... libmetasec_ml.so` 的意思是：**门牌号 `0x715902b000` 到 `0x71593ec000` 这一整栋楼，住的都是 `libmetasec_ml.so` 的代码**（`r-xp` 里的 `x` 代表可执行代码，就像“运行区”）。
> 2. **为什么只盯住 `[SLOT +0x10]` = `0x71592c2890`？**
>    - `+0x0`、`+0x8` 明显是打包的标志位和编号，不是内存门牌号；
>    - 拿 `+0x10` 抠出来的地址 `0x71592c2890` 和上面大楼门牌号**从左往右逐位比大小**：
>      - 大楼起点：`0x7159` **`02b`** `000`
>      - 我们抠出的地址：`0x7159` **`2c2`** `890`
>      - 大楼终点：`0x7159` **`3ec`** `000`
>    - `02b < 2c2 < 3ec`！说明 `ms.bd.c.k3.a` 指向的这个函数，**就住在这栋 `libmetasec_ml.so` 大楼里面**！
> 3. **为什么要做减法（`0x71592c2890 - 0x715902b000 = 0x297890`）？**
>    - Android 每次重启 App，都会把 `libmetasec_ml.so` 整栋楼**随机搬到新的起始门牌号**（安全机制叫 ASLR，下次重启基址就不再是 `0x715902b000`）。
>    - 但不管大楼搬去哪，**这个函数在楼里的“相对房间号（文件偏移）”永远不变**！用「函数门牌号 − 大楼起点门牌号」算出的 **`0x297890`**，就是我们去电脑上离线文件 `libmetasec_ml.so` 里找它的永久门牌！

```bash
python3 -c 'print("offset =", hex(0x71592c2890 - 0x715902b000))'
# 输出：offset = 0x297890
```

### 2. 结论

无需冒着闪退风险去 `spawn` 拦截 `RegisterNatives`，直接从运行态 `ArtMethod + 0x10` 槽位一枪锁定：**`ms.bd.c.k3.a` 对应的底层函数入口就在 `libmetasec_ml.so + 0x297890`**。

---

## 三、第三关：反汇编 `0x297890` 验明正身，亲手拆穿第一道 OLLVM 花指令

### 1. 现象与验证：打开 `0x297890` 的前 25 条 ARM64 指令

> **小白 30 秒速通 ARM64 寄存器（看懂下面汇编就靠这 4 个词）**：
> - **`x0` ~ `x7`**：CPU 手边的 64 位“草稿纸”，同时负责传递函数的前 8 个参数；**`w0` ~ `w7`** 是它们的低 32 位（用来装 `int` 整数）。
> - **`sp`（栈指针）**：指向当前函数临时记事本（栈）的顶部，用来临时保存现场。
> - **`x30`（返回地址）**：每当用 `bl` 跳去执行子函数时，CPU 会自动把“回来后该继续执行哪一行”记在 `x30` 里。
> - **`br x1`**：把 `x1` 里的数字当成目标地址，直接跳过去执行。

拿电脑自带的 `objdump` 反汇编 `libmetasec_ml.so` 从 `0x297890` 到 `0x297908` 的真实机器码：

```bash
objdump -d --start-address=0x297890 --stop-address=0x297908 unpacked/lib/arm64-v8a/libmetasec_ml.so
```

小白直接看「C 语言伪代码（小白直读）」标签，想对照每一条真实指令可切到「原始 ARM64 汇编」：

{% tabs sync="codeview" %}
{% tab title="C 语言伪代码（小白直读）" %}
```c
// ARM64 调用 JNI 静态方法时，系统按固定顺序把参数放进寄存器：
//   x0 = JNIEnv* env,  x1 = jclass clazz (静态方法没用到)
//   w2 = int cmd (如 0x03000001),  w3 = int b
//   x4 = jlong nativePtr (h5.a),   x5 = jstring url,   x6 = jobject extra (String[] headers)
jobject k3_a_entry(JNIEnv *env, jclass clazz, int cmd, int b, long ptr, jstring url, jobject extra) {
    // 1. 0x297890 ~ 0x2978a4：丢掉没用的 clazz，把 6 个有效参数往前挪一格并保存到栈上
    //    (w0=cmd, x1=env, w2=b, x3=ptr, x4=url, x5=extra)

    // 2. 0x2978c0 ~ 0x2978e4：OLLVM 第一道“花指令障眼法”！
    //    bl 0x2978d0 拿到了下一条指令地址 pc = 0x2978c4
    //    然后算目标地址：target = 0x2978c4 + 0x38 = 0x2978fc
    //    直接 br target 跳过中间 0x2978e8 ~ 0x2978f4 故意塞进去的垃圾字节（<unknown> + svc #0）！
    goto real_body_at_0x2978fc;
}
```
{% endtab %}
{% tab title="原始 ARM64 汇编（objdump）" %}
```asm
  ; --- 1. 标准 JNI 形参重排（完全没有混淆，一眼验明正身！） ---
  297890: mov  x1, x0            ; x1 = JNIEnv*
  297894: mov  w0, w2            ; w0 = int cmd (opcode)
  297898: mov  w2, w3            ; w2 = int b
  29789c: mov  x3, x4            ; x3 = long nativePtr (h5.a)
  2978a0: mov  x4, x5            ; x4 = jstring url
  2978a4: mov  x5, x6            ; x5 = jobject extra (headers)

  ; --- 2. 寄存器压栈保存现场 ---
  2978a8: sub  sp, sp, #0x50
  2978ac: stp  x29, x30, [sp, #0x40]
  2978b0: stp  x0, x1, [sp]
  2978b4: stp  x2, x3, [sp, #0x10]
  2978b8: stp  x4, x5, [sp, #0x20]
  2978bc: stp  x6, x7, [sp, #0x30]

  ; --- 3. OLLVM 花指令障眼法：计算 0x2978c4 + 0x38 = 0x2978fc 并跳转 ---
  2978c0: bl   0x2978d0          ; 把下一行地址 0x2978c4 放进 x30 后跳去 2978d0
  2978c4: mov  x1, x0            ; x0 刚从 2978d0 拿回 0x2978c4
  2978c8: add  x1, x1, #0x38     ; x1 = 0x2978c4 + 0x38 = 0x2978fc
  2978cc: br   x1                ; 真正跳向 0x2978fc！

  ; 小工具函数：单纯把返回地址 x30 读出来塞进 x0 返回
  2978d0: sub  sp, sp, #0x10
  2978d4: stp  x29, x30, [sp]
  2978d8: ldr  x0, [sp, #0x8]
  2978dc: ldp  x29, x30, [sp]
  2978e0: add  sp, sp, #0x10
  2978e4: ret

  ; 故意埋雷的假指令区（永远不会执行，专门搞崩反编译工具！）
  2978e8: sub  sp, sp, #0x40
  2978ec: stp  x29, x30, [sp, #0x30]
  2978f0: d61fffeb   <unknown>
  2978f4: svc  #0

  ; 真正继续执行的位置
  2978f8: add  sp, sp, #0x50
  2978fc: ldp  x6, x7, [sp, #0x30]
  297900: ldp  x4, x5, [sp, #0x20]
  297904: ldp  x2, x3, [sp, #0x10]
```
{% endtab %}
{% endtabs %}

### 2. 结论

1. **验明正身**：`0x297890` 前 6 条指令把 `x0`（`JNIEnv*`）和 `w2`~`x6`（5 个业务参数）逐一重排，和第 5 篇定位到的 `ms.bd.c.k3.a(int, int, long, String, Object)` **100% 吻合**；
2. **看清阻力**：一过前 12 条指令，`libmetasec_ml.so` 就立刻亮出了 OLLVM 间接跳转 + 垃圾字节花指令，后面还有 60 万条指令等着我们。

{% hint style="info" %}
**下一篇小目标**：面对 60 万条 OLLVM 混淆指令，直接硬读汇编会事倍功半。下一篇我们在进迷宫之前先做一次**黑盒字节剖析**——在真机上采集多组 6 个签名头的真实输出，逐字节拆解对比，看看哪些头其实是“纸老虎”、哪些字节藏着固定规律，把真正需要啃的硬骨头范围缩到最小！
{% endhint %}
