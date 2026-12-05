---
description: 从零分析红果短剧 App（com.phoenix.read）的真实起点：查包名、试探网页端、配 Android 16 证书尝试抓包，撞上 SSL Pinning 后通过 .so 体检找到原因并引出 Frida 注入
icon: compass
---

# 01 侦察与初次抓包尝试：拿到陌生 App 第一步怎么搞

假设你今天第一次拿到 **红果短剧**，目标很明确：**抓到它的网络请求，看清接口和参数，然后自己用 Python 协议模拟出来**。

下面完全按真实排障顺序走一遍：每一步为什么这么做、遇到了什么墙、怎么把问题一步步往深处推。

---

## 一、先确认基础信息：包名、版本与网页端

本文基于：macOS 电脑（`python3`、`curl`、`adb`、`mitmdump`）+ 已 Root 并开启 USB 调试的 Android 16 手机（OnePlus 9，已安装红果短剧）。

### 1. 查清目标 App 的包名和版本

```bash
# 查看电脑是否连上了手机（adb = Android 调试桥）
adb devices -l

# pm list packages 列出所有已安装 App；grep -iE 忽略大小写筛选包含关键词的包名
adb shell "pm list packages | grep -iE 'phoenix|dragon|hongguo'"

# dumpsys package 查看该 App 的详细安装信息，只取版本号两行
adb shell "dumpsys package com.phoenix.read | grep -E 'versionCode|versionName' | head -n 4"
```

预期输出：
```text
List of devices attached
41259d30               device usb:337641472X product:OnePlus9 model:LE2110 device:OnePlus9 transport_id:44

package:com.phoenix.read
    versionCode=73970 minSdk=21 targetSdk=35
    versionName=7.3.9.70
```

> **小白名词解释**：每个 Android App 都有唯一的“身份证号”叫**包名**（这里是 `com.phoenix.read`）；`versionName`（`7.3.9.70`）是给用户看的版本号，`versionCode`（`73970`）是给程序和服务器比对用的纯数字构建号。

### 2. 顺手看一眼官方网页版有没有捷径

逆向前的好习惯：**能从浏览器 F12 解决的，绝不去硬啃手机 App**。打开红果官网 `https://hongguoduanju.com`，随便点进一部剧（网址里带着 `series_id=7711642328418487358`），用一段短脚本把网页 HTML 里藏着的初始数据 `_ROUTER_DATA` 抠出来看看：

{% code title="check_web.py" lineNumbers="true" %}
```python
import urllib.request, json

# 伪装成普通浏览器发 GET 请求
req = urllib.request.Request(
    "https://hongguoduanju.com/detail?series_id=7711642328418487358",
    headers={"User-Agent": "Mozilla/5.0"}
)
body = urllib.request.urlopen(req, timeout=15).read().decode("utf-8", "ignore")

# 找到 "_ROUTER_DATA" 后面的第一个 "{"，用 raw_decode 解析出完整 JSON 对象
start = body.find("{", body.find("_ROUTER_DATA"))
data, _ = json.JSONDecoder().raw_decode(body[start:])

sd = data["loaderData"]["detail_page"]["seriesDetail"]
print("总集数:", sd.get("episode_cnt"), "网页开放集数:", sd.get("accessible_episode_cnt"))
print("vid_list:", sd.get("vid_list"))
```
{% endcode %}

预期输出：
```text
总集数: 120 网页开放集数: 5
vid_list: ['v1_NDiQHmtI2N7j-ujg6rLIz1JGHzI', 'v1_j-smvmuaJF0NklTaEyFgIOtleKA', 'v1_HP2YHvGt4DkBNu2sAZ7PW3CYFCU', 'v1_awfC7ddx2Va6pbfeUpyzoMLlXbw', 'v1_1AZqcfDZbUzBeJkN-_sSII72f9k']
```

结论很明确：120 集的剧，网页端只给前 5 集试看，且把分集 ID 加密成了 `v1_...`。网页没捷径，只能正面抓手机 App 的包！

---

## 二、常规起手式：装系统证书 + 开代理尝试抓包

> **小白名词解释：HTTPS 抓包为什么必须装证书？**
> 手机和服务器之间是 HTTPS 加密聊天。抓包工具（`mitmdump`）相当于在中间放一个“翻译官”，它会给手机发一张自己签的“伪造身份证（CA 证书）”。只有把这张证书塞进手机的**系统受信任证书列表**，手机才会放心地把加密数据交给“翻译官”解成明文。

### 1. 给 Android 16 注入系统证书

> **为什么 Android 14+ 装证书看起来这么多命令？**
> 从 Android 14 起，系统证书目录 `/apex/com.android.conscrypt/cacerts` 被锁死成**只读**，直接 `cp` 拷不进去。下面脚本的思路很简单，分 4 步：
> 1. 用 `tmpfs` 在手机内存里开辟一块可写临时空间；
> 2. 把系统原本的官方证书 + 我们自己的抓包证书都拷进这块内存空间；
> 3. 用 `mount -o bind` 把这块内存空间像“贴膜”一样盖在原只读目录上（重启手机自动还原，安全无损）；
> 4. 用 `nsenter` 钻进 **`zygote`**（Android 专门负责“生”新 App 的母体进程）的视角再贴一次膜，这样后面新启动的 App 才能看到新证书。

先把 `mitmproxy` 证书按 Android 规范（`<旧版8位哈希>.0`）推到手机：

```bash
# 算出证书的旧版 Subject Hash（首次运行 mitmdump 会自动在 ~/.mitmproxy/ 生成证书）
HASH=$(openssl x509 -inform PEM -subject_hash_old -in ~/.mitmproxy/mitmproxy-ca-cert.pem | head -n 1)
echo "CERT HASH = $HASH"

# 推送到手机临时目录
adb push ~/.mitmproxy/mitmproxy-ca-cert.pem /data/local/tmp/${HASH}.0
```

预期输出：
```text
CERT HASH = c8750f0d
/Users/.../.mitmproxy/mitmproxy-ca-cert.pem: 1 file pushed, 0 skipped.
```

在手机上保存并执行挂载脚本 `/data/local/tmp/inject.sh`：

{% code title="/data/local/tmp/inject.sh" lineNumbers="true" %}
```bash
set -e                                   # 任何一行报错立刻停止
H=c8750f0d                               # 上一步算出的证书哈希
SRC=/apex/com.android.conscrypt/cacerts  # Android 14+ 系统只读证书目录

rm -rf /data/local/tmp/cacerts
mkdir -p /data/local/tmp/cacerts
mount -t tmpfs tmpfs /data/local/tmp/cacerts   # 在内存里挂一块可写虚拟盘

cp $SRC/* /data/local/tmp/cacerts/             # 先把系统原本自带的官方证书全拷过来
cp /data/local/tmp/$H.0 /data/local/tmp/cacerts/  # 再塞进我们自己的抓包证书

chown root:root /data/local/tmp/cacerts/*      # 改文件所有者为 root
chmod 644 /data/local/tmp/cacerts/*            # 改权限为“管理员可写、所有人可读”
chcon u:object_r:system_file:s0 /data/local/tmp/cacerts/*  # 补齐 SELinux 安全标签
mount -o bind /data/local/tmp/cacerts $SRC     # 把内存盘“贴”到系统原目录上覆盖它（重启自动恢复）

# Android 每个 App 都是由 zygote（孵化器进程）克隆出来的，必须钻进 zygote 的视角再贴一次
for pid in $(pidof zygote zygote64); do
  nsenter --mount=/proc/$pid/ns/mnt -- /bin/mount -o bind /data/local/tmp/cacerts $SRC
done

ls $SRC | wc -l                                # 数一下证书总数
ls -l $SRC/$H.0                                # 确认抓包证书已生效
```
{% endcode %}

执行验证：
```bash
adb shell "su -c 'sh /data/local/tmp/inject.sh'"
```

预期输出：
```text
142
-rw-r--r-- 1 root root 1172 2026-12-01 21:01 /apex/com.android.conscrypt/cacerts/c8750f0d.0
```

### 2. 开启 USB 反向代理并冷启动红果试抓

> **小白名词解释：什么是 `adb reverse` 和 `127.0.0.1`？**
> `127.0.0.1` 永远代表“设备自己”。`adb reverse tcp:18888 tcp:18888` 相当于顺着 USB 数据线挖了一条直通隧道——把手机代理设成 `127.0.0.1:18888` 后，手机流量会自动穿过 USB 线直达电脑的 `18888` 端口（免去了折腾 Wi-Fi 局域网 IP 和防火墙的麻烦）。

```bash
# 1. 把手机本地 18888 端口通过 USB 映射到电脑 18888 端口
adb reverse tcp:18888 tcp:18888

# 2. 把手机全局 HTTP 代理设成 127.0.0.1:18888
adb shell "settings put global http_proxy 127.0.0.1:18888"

# 3. 后台启动 mitmdump 监听 18888 端口，日志存到 /tmp/mitm.log
mitmdump -p 18888 > /tmp/mitm.log 2>&1 &
MPID=$!

# 4. 必须冷启动红果（热运行中的旧连接不会走新设的代理）
adb shell "am force-stop com.phoenix.read"
adb shell "monkey -p com.phoenix.read -c android.intent.category.LAUNCHER 1" >/dev/null 2>&1
sleep 8

# 5. 关掉抓包并立刻恢复手机代理（:0 = 关闭代理，防止手机断网）
kill $MPID 2>/dev/null || true
adb shell "settings put global http_proxy :0"

# 6. 看看 mitmdump 到底有没有收到红果的请求
grep "fqnovel.com" /tmp/mitm.log | head -n 6
```

---

## 三、撞上第一堵墙：抓不到包！

查看日志输出：
```text
[18:24:44.230][[::1]:63856] server connect api5-normal-sinfonlineb.fqnovel.com:443 ([2408:874f:a000:4::95]:443)
[18:24:45.649][[::1]:63856] Client TLS handshake failed. The client does not trust the proxy's certificate for api5-normal-sinfonlineb.fqnovel.com (OpenSSL Error([('SSL routines', '', 'ssl/tls alert certificate unknown')]))
```

### 怎么读懂这个现象？
1. 第 1 行 `server connect api5-normal-sinfonlineb.fqnovel.com:443` → 说明 **代理已经通了**，而且顺便拿到了红果的 API 域名 `api5-normal-sinfonlineb.fqnovel.com`。
2. 第 2 行 `ssl/tls alert certificate unknown` → 明明装了系统证书，App 还是拒收并断开了连接！

### 查原因：看看 App 到底用了什么网络库？

> **小白名词解释：什么是 `.so` 文件？什么是 SSL Pinning（证书锁定）？**
> - **`.so` 文件**：Android App 上层界面用 Java/Kotlin 写，而加密、网络、安全防护这些底层硬核逻辑通常用 C/C++ 编译成 `.so` 动态库（类似 Windows 的 `.dll`）。
> - **SSL Pinning（证书锁定）**：普通 App 验身份证时“只要手机系统认可的证书都放行”；而开了 SSL Pinning 的 App 相当于**兜里提前藏了官方服务器的照片**，抓包工具伪造的证书就算有系统背书，脸对不上也会被当场踢出去！

我们查看红果安装目录里的 64 位 `.so` 库：

```bash
# 查出红果安装目录路径，去掉前缀 "package:" 和末尾 "/base.apk"
APK_DIR=$(adb shell "pm path com.phoenix.read" | head -n 1 | sed 's/package://; s|/base.apk||; s/\r//')

# 列出和安全、网络、播放器相关的 .so 文件
adb shell "ls -la $APK_DIR/lib/arm64/ | grep -E 'metasec|cronet|boringssl|ttmplayer|ssc'"
```

预期输出：
```text
-rwxr-xr-x 1 system system 4501136 2026-09-20 13:12 libmetasec_ml.so
-rwxr-xr-x 1 system system 6252992 2026-09-20 13:12 libsscronet.so
-rwxr-xr-x 1 system system  367512 2026-09-20 13:12 libttboringssl.so
-rwxr-xr-x 1 system system 2971888 2026-09-20 13:12 libttmplayer.so
```

**破案了！** 红果根本没走 Android 系统自带的网络栈，而是用了字节自研的 `libsscronet.so` + **`libttboringssl.so`**，在底层 C++ 里做了 **SSL Pinning（证书锁定）**——它只认自己写死的服务器证书，根本不看系统证书目录！

---

## 四、自然引出下一关：想用 Frida 绕过，结果 App 直接崩了

既然是 `libttboringssl.so` 拦住了抓包，标准思路就是：**用动态注入工具 Frida 挂进红果进程，把 `libttboringssl.so` 的证书校验关掉，再重新抓包！**

但当我们真的把 Frida 挂上 `com.phoenix.read` 时，还没来得及写绕过脚本，红果就因为 `libmetasec_ml.so` 的**反调试保护**直接闪退/自杀了。

所以，在继续回到主线抓包之前，我们必须先解决这个挡路石——进入下一篇：**02 反调试篇：突破 Frida 检测实现稳定注入**。
