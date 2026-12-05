---
description: 纯小白风控定位教程：带着读者从抓包头出发，逐行翻看反汇编代码与 Java 伪代码定位签名函数 tryAddSecurityFactor 与 X-SS-STUB 大写 MD5 算法，再用真机签名预言机与两轮 Python 消融实验锁定 X-Medusa + X-Helios
icon: microscope
---

# 04 风控定位篇：用消融实验锁定 X-Medusa + X-Helios

上一篇我们抓到了真机的真实参数，但直接用 Python 请求 `POST /novel/player/multi_video_model/v1/` 却收到了一个 **`HTTP 200` 但内容为空（`len=0`）** 的响应。

> **小白名词解释：本篇要用的两个核心技巧**
> 1. **签名预言机（Signature Oracle）**：我们现在还不会自己算签名，但手机里的红果 App 自己会算！既然已经用 `rf7` 注入进去了，我们就**直接调用 App 内部的签名函数，让它帮我们算一次**（借鸡生蛋），拿到真签名在电脑上重放，先把“能成功拿到数据”的基准请求（Baseline）跑通。
> 2. **消融实验（Ablation Study）**：初中物理的**控制变量法**——拿到 100% 成功的请求后，每次只删掉或改坏**一个**字段，发给服务器看它还给不给数据。删了照样给数据，说明服务器根本不查这个字段；删了或改坏了立刻变 `len=0`，说明这就是真正的风控校验点！

---

## 一、零先验溯源：怎么从抓包结果找到签名函数与 `X-SS-STUB` 算法？

要让 App 帮我们算签名，必须先回答两个问题，而且**不能靠猜，全从当前 APK 的真实代码里找答案**：
1. 签名函数藏在哪个类里、叫什么名字、参数是什么类型？
2. 抓包里看到的 `X-SS-STUB` 请求头到底是怎么算出来的？

### 1. 现象：直接搜 `X-Medusa` / `X-Helios`，24 个 DEX 全部 0 命中

从真机拉出红果 `base.apk` 解压出全部 24 个 `classes*.dex`，先按最直觉的思路搜索第 3 篇抓到的签名头名：

```bash
mkdir -p ch04_trace && cd ch04_trace
APK_PATH=$(adb shell "pm path com.phoenix.read" | tr -d '\r' | sed 's/^package://')
adb pull "$APK_PATH" ./base.apk
unzip -q -o base.apk 'classes*.dex' -d ./unpacked

# 1. 直接搜安全头名：结果全空（0 命中）
grep -al -iE "x-medusa|x-helios|x-gorgon" unpacked/classes*.dex || echo "0 命中"

# 2. 换搜同一次请求里出现的明文头 X-SS-STUB
grep -al -i "x-ss-stub" unpacked/classes*.dex | xargs -n1 basename
```

实测输出：
```text
0 命中
classes19.dex
classes24.dex
```

### 2. 猜想

`X-Medusa`、`X-Helios` 这些安全头名被藏在底层 `.so` 里加密了，所以 Java 层搜不到明文。但**同一次请求里发出去的 `X-SS-STUB` 一定是在 Java 网络层拼装的**——把命中的 `classes19.dex` 和 `classes24.dex` 都扫一遍，看看它们各自把 `X-SS-STUB` 写在了什么类里，就能区分出哪一个是**全 App 通用的底层网络库**，进而一箭双雕拿到 `X-SS-STUB` 算法和签名入口！

### 3. 验证 A：先对比 `classes19.dex` 与 `classes24.dex`，为什么锁定 19？

用 Android SDK 自带的 `dexdump` 把命中的 2 个文件都反汇编，列出 `X-SS-STUB` 各自所在的类名和方法名：

```bash
DEXDUMP=~/Library/Android/sdk/build-tools/36.0.0/dexdump
"$DEXDUMP" -d unpacked/classes19.dex > unpacked/classes19.dump
"$DEXDUMP" -d unpacked/classes24.dex > unpacked/classes24.dump

python3 -c '
for name in ("classes19.dump", "classes24.dump"):
    print(f"=== {name} ===")
    cur_cls = cur_m = ""
    with open(f"unpacked/{name}", "rb") as f:
        for line in f:
            s = line.decode("latin1")
            if "Class descriptor  :" in s: cur_cls = s.strip()
            elif "      name          :" in s: cur_m = s.strip()
            elif "x-ss-stub" in s.lower():
                print(" ", cur_cls, "|", cur_m)
'
```

实测输出：
```text
=== classes19.dump ===
  Class descriptor  : 'Lcom/bytedance/frameworks/baselib/network/http/cronet/impl/b;' | name : 'G'
  Class descriptor  : 'Lcom/bytedance/frameworks/baselib/network/http/ok3/impl/c;' | name : 'F'
=== classes24.dump ===
  Class descriptor  : 'Lpd3/c;' | name : 'a'
```

一眼高下立判：
- `classes24.dex` 里只有 1 个被混淆成 `pd3/c` 的局部业务类（用 Kotlin 手动拼了一次 `X-SS-STUB`）；
- `classes19.dex` 里直接命中了**全 App 通用的字节底层网络库** `com.bytedance.frameworks.baselib.network.http`，而且同时涵盖第 3 篇抓包看到的 **Cronet**（`cronet/impl/b`）和 **OkHttp3**（`ok3/impl/c`）两条主干！所以毫不犹豫锁定 **`classes19.dex`** 往下追。

### 4. 验证 B：顺着 `X-SS-STUB` 逐行看懂它的计算算法

在 `classes19.dump` 的 `com.bytedance.frameworks.baselib.network.http.ok3.impl.c` 中，我们亲眼看到 `X-SS-STUB` 是这样塞进 HTTP 请求头的（小白直接看「Java 伪代码」标签即可，想核对原汁原味字节码可切到「原始反汇编」）：

{% tabs sync="codeview" %}
{% tab title="Java 伪代码（小白直读）" %}
```java
// com.bytedance.frameworks.baselib.network.http.ok3.impl.c.F()
TypedOutput body = request.getBody();
String stub = body.md5Stub();           // 调用请求体的 md5Stub() 算出摘要
if (stub != null) {
    builder.addHeader("X-SS-STUB", stub); // 塞进 X-SS-STUB 请求头
}
```
{% endtab %}
{% tab title="原始反汇编（dexdump）" %}
```smali
0196: invoke-virtual {v12}, Lcom/bytedance/retrofit2/client/Request;.getBody:()Lcom/bytedance/retrofit2/mime/TypedOutput;
0199: move-result-object v12
019a: invoke-interface {v12}, Lcom/bytedance/retrofit2/mime/TypedOutput;.md5Stub:()Ljava/lang/String;
019d: move-result-object v12
019e: if-eqz v12, 01a5
01a0: const-string v6, "X-SS-STUB"
01a2: invoke-virtual {v2, v6, v12}, Lokhttp3/Request$Builder;.addHeader:(Ljava/lang/String;Ljava/lang/String;)Lokhttp3/Request$Builder;
```
{% endtab %}
{% endtabs %}

顺着 `md5Stub()` 在同一个 `classes19.dump` 里继续往下追，找到实现类 `TypedByteArray.md5Stub()`：

{% tabs sync="codeview" %}
{% tab title="Java 伪代码（小白直读）" %}
```java
// com.bytedance.retrofit2.mime.TypedByteArray.md5Stub()
public String md5Stub() {
    if (this.bytes == null) {
        return null;
    }
    this.mBodyMd5Stub = DigestUtil.md5Hex(this.bytes); // 把请求体原始字节交给 DigestUtil
    return this.mBodyMd5Stub;
}
```
{% endtab %}
{% tab title="原始反汇编（dexdump）" %}
```smali
0000: iget-object v0, v1, Lcom/bytedance/retrofit2/mime/TypedByteArray;.bytes:[B
0002: if-nez v0, 0006
0004: const/4 v0, #int 0
0005: return-object v0
0006: invoke-static {v0}, Lcom/bytedance/retrofit2/mime/DigestUtil;.md5Hex:([B)Ljava/lang/String;
0009: move-result-object v0
000a: iput-object v0, v1, Lcom/bytedance/retrofit2/mime/AbsTypedOutput;.mBodyMd5Stub:Ljava/lang/String;
000e: return-object v0
```
{% endtab %}
{% endtabs %}

再追进去看 **`DigestUtil.md5Hex`** 和 **`encodeHex`**：

{% tabs sync="codeview" %}
{% tab title="Java 伪代码（小白直读）" %}
```java
// com.bytedance.retrofit2.mime.DigestUtil
private static final char[] DIGITS_UPPER = {
    '0','1','2','3','4','5','6','7','8','9','A','B','C','D','E','F'
};

public static String md5Hex(byte[] bytes) {
    MessageDigest md = MessageDigest.getInstance("MD5"); // 标准 MD5
    byte[] digest = md.digest(bytes);
    return new String(encodeHex(digest));                // 查 DIGITS_UPPER 转全大写十六进制
}
```
{% endtab %}
{% tab title="原始反汇编（dexdump）" %}
```smali
# 1. DigestUtil.md5Hex([B)
0000: const-string v0, "MD5"
0002: invoke-static {v0}, Ljava/security/MessageDigest;.getInstance:(Ljava/lang/String;)Ljava/security/MessageDigest;
0008: invoke-virtual {v0, v2}, Ljava/security/MessageDigest;.digest:([B)[B
000c: invoke-static {v2}, Lcom/bytedance/retrofit2/mime/DigestUtil;.encodeHex:([B)[C
0010: invoke-direct {v1, v2}, Ljava/lang/String;.<init>:([C)V
0013: return-object v1

# 2. DigestUtil.encodeHex([B) 查的字符表是私有静态常量 DIGITS_UPPER
000b: sget-object v5, Lcom/bytedance/retrofit2/mime/DigestUtil;.DIGITS_UPPER:[C
```
{% endtab %}
{% endtabs %}

用一行 Python 从 `classes19.dex` 的 `array-data` 偏移 `0x69a8c8` 把 `DIGITS_UPPER` 字符表读出来确认：

```bash
python3 -c '
dex = open("unpacked/classes19.dex", "rb").read()
print("DIGITS_UPPER =", repr(dex[0x69a8c8+8 : 0x69a8c8+8+32].decode("utf-16le")))
'
# 实测输出：DIGITS_UPPER = '0123456789ABCDEF'
```

> **小白名词解释：什么是 MD5？**
> MD5 是一种“数字指纹”算法：不管输入是一句话还是一整篇 JSON，它都会算出一个固定 32 字符的指纹。只要原文里多了一个空格，算出来的指纹就会面目全非，所以服务器拿它来核对请求体有没有被中途篡改。

**真相 100% 落锤**：`X-SS-STUB` 没有任何魔改，就是**对 POST 请求体的原始字节做标准 MD5，再按 `0123456789ABCDEF` 转成 32 位全大写十六进制字符串**！

### 5. 验证 C：同包顺藤摸瓜锁定 `NetworkParams.tryAddSecurityFactor` 并真机验货

既然 `X-SS-STUB` 位于 `com.bytedance.frameworks.baselib.network.http.ok3.impl.c`，我们直接看同包 `ok3/impl/` 下的拦截器，一眼撞见名字直白到不能再直白的类：**`OkHttp3SecurityFactorInterceptor`**（安全因子拦截器——OkHttp 里的 `Interceptor` 就像快递发出前的“流水线安检口”，每个 HTTP 请求发出去前都要从这里过一遍，顺手把签名头贴在包裹上再放行）。

翻开它的 `intercept` 方法（`classes19.dump` 行 1530420 起）：

{% tabs sync="codeview" %}
{% tab title="Java 伪代码（小白直读）" %}
```java
// com.bytedance.frameworks.baselib.network.http.ok3.impl.OkHttp3SecurityFactorInterceptor.intercept()
String url = request.url().toString();
// OkHttp 的 toMultimap() 返回 Map<String, List<String>>（每个 header 值装在 List 里）
Map<String, List<String>> headers = request.headers().toMultimap();

// 核心一步：调用 NetworkParams.tryAddSecurityFactor 生成全部安全头
Map<String, String> secHeaders = NetworkParams.tryAddSecurityFactor(url, headers);
```
{% endtab %}
{% tab title="原始反汇编（dexdump）" %}
```smali
0027: invoke-virtual {v0}, Lokhttp3/Request;.url:()Lokhttp3/HttpUrl;
002b: invoke-virtual {v1}, Lokhttp3/HttpUrl;.toString:()Ljava/lang/String;
002f: invoke-virtual {v0}, Lokhttp3/Request;.headers:()Lokhttp3/Headers;
0033: invoke-virtual {v2}, Lokhttp3/Headers;.toMultimap:()Ljava/util/Map;
0037: invoke-static {v1, v2}, Lcom/bytedance/frameworks/baselib/network/http/NetworkParams;.tryAddSecurityFactor:(Ljava/lang/String;Ljava/util/Map;)Ljava/util/Map;
```
{% endtab %}
{% endtabs %}

> **顺便看懂了参数格式**：因为这里传进去的是 `request.headers().toMultimap()`（类型为 `Map<String, List<String>>`），所以后面我们写预言机脚本时，每个 header 的值都必须用 `ArrayList` 包起来！

**真机当场验货**：用 `rf7` 调一次 `NetworkParams.tryAddSecurityFactor(url, m)`，打印它返回的全部键名和长度：

```text
 [agent] [JS] [OUT_HEADER] X-Ladon (len=8) = de6emg==
 [agent] [JS] [OUT_HEADER] X-Khronos (len=10) = 1796476013
 [agent] [JS] [OUT_HEADER] X-Argus (len=8) = bQwUaw==
 [agent] [JS] [OUT_HEADER] X-Gorgon (len=52) = 840470ab000093f194fe075baae410f7...
 [agent] [JS] [OUT_HEADER] X-Helios (len=48) = EVUNQztcb/nJzwrBhOcGrPpsjLAdjt6y...
 [agent] [JS] [OUT_HEADER] X-Medusa (len=1220) = aAwUa0BHW6EkeRkoUrm6R09h2D0aLAAB...
```

### 6. 结论

到这里，所有前提全部有源码和真机实测作证：
1. **为什么选 `classes19.dex`**：对比命中的 2 个 dex，`classes24.dex` 只是局部混淆类 `pd3/c`，而 `classes19.dex` 是全 App 通用的字节底层网络库（同时包含 Cronet 与 OkHttp3）；
2. **`X-SS-STUB` 算法**：来自 `TypedByteArray.md5Stub()` → `DigestUtil.md5Hex()` → 标准 MD5 + `DIGITS_UPPER` 全大写；
3. **签名生成入口**：来自 `OkHttp3SecurityFactorInterceptor.intercept()` → **`NetworkParams.tryAddSecurityFactor(String url, Map<String, List<String>> headers)`**，真机实测一口气返回全部 6 个签名头。

---

## 二、第一步：按源码还原的算法算出 POST Body 的 `X-SS-STUB`

在第一次借真机算签名时，如果随手填一个假的 `x-ss-stub`，真机虽然能算出 6 个头，发给服务器依然是 `200 len=0`。因为 `tryAddSecurityFactor` 只接收 `url` 和 `headers`、不接收 `body`，客户端必须先把 `body` 按上面从 `DigestUtil.md5Hex` 看出来的规则算出全大写 MD5 放进 `x-ss-stub` 交给签名函数，服务器收到后自己对 `body` 重算一遍 MD5 核对——差一个空格都会验签失败。

按上面反汇编证实的规则，用 Python 算出测试 Body 的精确 `X-SS-STUB`：

{% code title="calc_stub.py" lineNumbers="true" %}
```python
import json, hashlib

# 构造要发给 multi_video_model/v1/ 的 JSON 请求体
payload = {
    "biz_param": {
        "detail_page_version": 0, "device_level": 3,
        "disable_digg_stat": False, "disable_video_relate_book": False,
        "need_all_video_definition": True, "need_mp4_align": False,
        "use_os_player": False, "use_server_dns": False,
        "video_platform": 1024,
    },
    # "1" 表示类型，列表里是要查的视频 ID（vid）
    "mixed_video_id_map": {"1": ["7712681987210742846"]},
}

# separators=(",", ":") 去掉 JSON 里的多余空格（紧凑格式），
# 确保发请求时的原始字节和这里算 MD5 的字节完全一致
body = json.dumps(payload, separators=(",", ":")).encode()

# 严格对应 DigestUtil.md5Hex：标准 MD5 + DIGITS_UPPER（.upper() 全大写）
print("X-SS-STUB =", hashlib.md5(body).hexdigest().upper())
```
{% endcode %}

预期输出：
```text
X-SS-STUB = FDB18399E884AE58C1EB6EC352E2DB3C
```

---

## 三、第二步：逐行看懂真机签名预言机脚本

把刚刚定位到的 `NetworkParams.tryAddSecurityFactor(url, headers)` 写成完整的预言机脚本 `/data/local/tmp/probe_sign_real.js` 推到手机上：

{% code title="/data/local/tmp/probe_sign_real.js" lineNumbers="true" %}
```javascript
// Java.ready(...) 是 rf7 进入 Java 运行环境的固定写法（类似上游 Frida 的 Java.perform）
Java.ready(function () {
  var NP = Java.use('com.bytedance.frameworks.baselib.network.http.NetworkParams');
  var HashMap = Java.use('java.util.HashMap');
  var ArrayList = Java.use('java.util.ArrayList');

  // 对照 OkHttp3SecurityFactorInterceptor 里的 Headers.toMultimap()，
  // 第二个参数必须是 Map<String, List<String>>
  var m = HashMap.$new();
  var add = function (k, v) {
    var l = ArrayList.$new();
    l.add(v);
    m.put(k, l);
  };

  // 填入第 3 篇抓包里的必要输入头，尤其是刚才算出的精确 x-ss-stub
  add('sdk-version', '2');
  add('x-xs-from-web', '0');
  add('x-ss-stub', 'FDB18399E884AE58C1EB6EC352E2DB3C');

  // 用当前毫秒时间戳作为 _rticket，拼出完整请求 URL（参数来自第 3 篇抓包结果）
  var nowMs = Date.now();
  var url = 'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/'
    + '?ac=wifi&aid=8662&app_name=novelread'
    + '&cdid=3a205dab-4ec6-4d2b-8ae2-3e6e5f93d042&channel=gray_test_64'
    + '&device_brand=OnePlus&device_id=111521496047832&device_platform=android'
    + '&device_type=LE2110&dpi=450&host_abi=arm64-v8a&iid=111521496051928'
    + '&klink_egdi=AAIE7gVFGqIu9GbhGca8lxKN50U18nV_k0kHeQ5b-jTpeQ5x5c_4Sqzt'
    + '&language=zh&manifest_version_code=73970&os=android&os_api=36&os_version=16'
    + '&resolution=1080*2209&rom_version=BP4A.251205.006&ssmix=a'
    + '&update_version_code=73970&version_code=73970&version_name=7.3.9.70'
    + '&_rticket=' + nowMs;

  // 核心一步：调用 App 自己的签名方法，out 是返回的 Java Map（装着 6 个签名头）
  var out = NP.tryAddSecurityFactor(url, m);

  // 把 Java Map 遍历转成普通 JS 对象，方便转 JSON 打印给电脑端 Python 读取
  var o = {};
  var it = out.keySet().iterator();
  while (it.hasNext()) {
    var k = it.next();
    o['' + k] = '' + out.get(k);
  }

  console.log('REAL_SIG ' + JSON.stringify({ url: url, nowMs: nowMs, sig: o }));
});
```
{% endcode %}

冷启动红果，运行 `rf7` 拿签名并存进电脑的环境变量 `OUT`：

```bash
adb shell "am force-stop com.phoenix.read && monkey -p com.phoenix.read -c android.intent.category.LAUNCHER 1" >/dev/null 2>&1
sleep 4
PID=$(adb shell "pidof -s com.phoenix.read" | tr -d '\r')

OUT=$(adb shell "su -c 'timeout 8 /data/local/tmp/rf7 --pid $PID -l /data/local/tmp/probe_sign_real.js'" 2>&1 | grep "REAL_SIG " | head -n 1 | sed 's/.*REAL_SIG //')
echo "$OUT" | cut -c 1-220
```

预期输出：
```text
{"url":"https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?ac=wifi&aid=8662...","nowMs":1796467242105,"sig":{"X-Ladon":"dZbsKg==","X-Khronos":"1796467242","X-Argus":"duQTaw==", ...
```

---

## 四、第三步：第一轮消融实验（逐个删减与伪造）

### 为什么既要“删掉”又要“伪造”？
- 只测试“删掉”：删了挂掉，只能说明服务器检查了“这个头存不存在”（也许填个假值就能糊弄过去）。
- 加上“伪造”（填长度相同但内容随机的假数据）：删了挂、**填假值也挂**，才能实锤服务器做了**真加密校验**！

> **小白名词解释：为什么下面伪造假数据时用了 `Base64` 和 `Hex`？**
> 加密算法算出来的是电脑底层的不可见二进制字节，没法直接写进 HTTP 请求头，所以必须转成普通字母数字：
> - **`Hex`（十六进制）**：用 `0-9` 和 `a-f` 表示，1 字节变成 2 个字符（比如 `X-Gorgon` 的 52 字符 = 26 字节）；
> - **`Base64`**：用字母、数字和 `+`/`/`/`=` 表示，每 3 字节变成 4 个字符（比如 `X-Helios` 的 48 字符 = 36 字节）。

{% code title="ablation_round1.py" lineNumbers="true" %}
```python
import json, urllib.request, hashlib, sys, base64, os

obj = json.loads(sys.argv[1])
url = obj["url"]
sig = obj["sig"]

body = json.dumps({
    "biz_param": {
        "detail_page_version": 0, "device_level": 3,
        "disable_digg_stat": False, "disable_video_relate_book": False,
        "need_all_video_definition": True, "need_mp4_align": False,
        "use_os_player": False, "use_server_dns": False,
        "video_platform": 1024,
    },
    "mixed_video_id_map": {"1": ["7712681987210742846"]},
}, separators=(",", ":")).encode()
stub = hashlib.md5(body).hexdigest().upper()

base_headers = {
    "User-Agent": "com.phoenix.read/73970 (Linux; U; Android 16; zh_CN_#Hans; LE2110; Build/BP4A.251205.006;tt-ok/3.12.13.20)",
    "Accept": "application/json",
    "Content-Type": "application/json; charset=utf-8",
    "Cookie": "store-region=cn-hn; store-region-src=did; install_id=111521496051928; ttreq=1$983aa8c0d9dc5ab33856106583ca6954520345d2;",
    "X-XS-From-Web": "0",
    "Sdk-Version": "2",
    "X-SS-Req-Ticket": str(obj["nowMs"]),
    "X-SS-STUB": stub,
    "x-tt-store-region": "cn-hn",
    "x-tt-store-region-src": "did",
    "x-vc-bdturing-sdk-version": "4.0.3.cn",
    "lc": "101",
}
base_headers.update(sig)

def test(label, mutate=None):
    h = dict(base_headers)
    if mutate:
        mutate(h)
    req = urllib.request.Request(url, data=body, headers=h, method="POST")
    with urllib.request.urlopen(req, timeout=10) as r:
        d = r.read()
        print(f"{label:26s} -> {r.status} len={len(d)}")

test("0.baseline_all")
test("1.no_cookie", lambda h: h.pop("Cookie", None))
test("2.no_extras_meta", lambda h: [h.pop(k, None) for k in ("Cookie","x-tt-store-region","x-tt-store-region-src","x-vc-bdturing-sdk-version","lc")])
test("3.no_X-Medusa", lambda h: h.pop("X-Medusa", None))
test("4.no_X-Helios", lambda h: h.pop("X-Helios", None))
test("5.no_X-Gorgon", lambda h: h.pop("X-Gorgon", None))
test("6.no_X-Argus", lambda h: h.pop("X-Argus", None))
test("7.no_X-Ladon", lambda h: h.pop("X-Ladon", None))
test("8.no_X-Khronos", lambda h: h.pop("X-Khronos", None))
test("9.no_X-SS-STUB", lambda h: h.pop("X-SS-STUB", None))

test("10.fake_X-Medusa", lambda h: h.update({"X-Medusa": base64.b64encode(os.urandom(930)).decode()}))
test("11.fake_X-Helios", lambda h: h.update({"X-Helios": base64.b64encode(os.urandom(36)).decode()}))
test("12.fake_X-Gorgon", lambda h: h.update({"X-Gorgon": "840400000000" + os.urandom(20).hex()}))
test("13.fake_X-Argus", lambda h: h.update({"X-Argus": base64.b64encode(os.urandom(4)).decode()}))
test("14.fake_X-Ladon", lambda h: h.update({"X-Ladon": base64.b64encode(os.urandom(4)).decode()}))
```
{% endcode %}

运行 `python3 ablation_round1.py "$OUT"`，预期输出：

```text
0.baseline_all             -> 200 len=23889   <-- 基准成功！拿到 ~24 KB 完整 1080p video_model
1.no_cookie                -> 200 len=23947
2.no_extras_meta           -> 200 len=23929
3.no_X-Medusa              -> 200 len=0       <-- 删掉就挂！
4.no_X-Helios              -> 200 len=0       <-- 删掉就挂！
5.no_X-Gorgon              -> 200 len=23980
6.no_X-Argus               -> 200 len=24147
7.no_X-Ladon               -> 200 len=23763
8.no_X-Khronos             -> 200 len=24178
9.no_X-SS-STUB             -> 200 len=23968   <-- 发请求时可以不带，但网关会自己对 Body 算 MD5 验签
10.fake_X-Medusa           -> 200 len=0       <-- 伪造也挂，说明真校验了加密内容！
11.fake_X-Helios           -> 200 len=0       <-- 伪造也挂，说明真校验了加密内容！
12.fake_X-Gorgon           -> 200 len=24088
13.fake_X-Argus            -> 200 len=23941
14.fake_X-Ladon            -> 200 len=23790
```

---

## 五、第四步：第二轮消融实验（最小集合 + 反推签名输入）

第一轮把范围从十几个头缩到了 2 个。第二轮验证两件事：
1. 把其他所有头**一次性全删光**，只发 `X-Medusa` + `X-Helios` 还能不能过？
2. 复用同一组签名，把 Body 里的 `vid` 或 URL 里的 `device_id` / `_rticket` 改掉，还能不能过？（用来反推加密算法到底把哪些字段算进去了！）

{% code title="ablation_round2.py" lineNumbers="true" %}
```python
import json, urllib.request, sys

obj = json.loads(sys.argv[1])
url = obj["url"]
sig = obj["sig"]

def make_body(vid):
    return json.dumps({
        "biz_param": {
            "detail_page_version": 0, "device_level": 3,
            "disable_digg_stat": False, "disable_video_relate_book": False,
            "need_all_video_definition": True, "need_mp4_align": False,
            "use_os_player": False, "use_server_dns": False,
            "video_platform": 1024,
        },
        "mixed_video_id_map": {"1": [vid]},
    }, separators=(",", ":")).encode()

only_mh = {
    "User-Agent": "com.phoenix.read/73970 (Linux; U; Android 16; zh_CN_#Hans; LE2110; Build/BP4A.251205.006;tt-ok/3.12.13.20)",
    "Accept": "application/json",
    "Content-Type": "application/json; charset=utf-8",
    "X-Medusa": sig["X-Medusa"],
    "X-Helios": sig["X-Helios"],
}

def test(label, u, b):
    req = urllib.request.Request(u, data=b, headers=only_mh, method="POST")
    with urllib.request.urlopen(req, timeout=10) as r:
        d = r.read()
        print(f"{label:26s} -> {r.status} len={len(d)}")

test("1.only_medusa_helios_same", url, make_body("7712681987210742846"))
test("2.different_vid_same_sig",  url, make_body("7713433386819275800"))
test("3.different_did_same_sig",  url.replace("111521496047832", "7589123456789012345"), make_body("7712681987210742846"))
test("4.different_rticket",       url.replace(str(obj["nowMs"]), str(obj["nowMs"] + 12345)), make_body("7712681987210742846"))
test("5.minimal_url",             "https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?aid=8662", make_body("7713433386819275800"))
```
{% endcode %}

运行 `python3 ablation_round2.py "$OUT"`，预期输出：

```text
1.only_medusa_helios_same  -> 200 len=23954   <-- 只发两个头照样成功！
2.different_vid_same_sig   -> 200 len=0       <-- 强绑定 POST Body MD5
3.different_did_same_sig   -> 200 len=0       <-- 强绑定 device_id
4.different_rticket        -> 200 len=0       <-- 强绑定 _rticket
5.minimal_url              -> 200 len=0       <-- 强绑定完整 URL Query
```

---

## 六、总结：这一阶段我们搞清楚了什么？

回头看这 4 篇，每一个类名、每一种算法都有源码和实测数据作证：
1. **为什么锁定 `classes19.dex`**：对比命中的 2 个 dex，`classes24.dex` 只是局部混淆类 `pd3/c`，而 `classes19.dex` 才是全 App 通用的字节底层网络库（同时包含 Cronet 与 OkHttp3）。
2. **`X-SS-STUB` 的来源**：从 `ok3/impl/c` → `TypedByteArray.md5Stub()` → `DigestUtil.md5Hex()` 亲眼看到是标准 MD5 + `DIGITS_UPPER` 全大写。
3. **签名入口的来源**：从同包下的 `OkHttp3SecurityFactorInterceptor.intercept()` 锁定 `NetworkParams.tryAddSecurityFactor(url, Map<String, List<String>>)`，真机一调即吐出全部 6 个签名头。
4. **真正卡脖子的校验**：服务端对 `multi_video_model/v1/` 强制校验 **`X-Medusa`** 和 **`X-Helios`** 的真实加密内容，并且强绑定**完整 URL Query** 和 **POST Body MD5**；`Cookie`、`X-Gorgon`、`X-Argus`、`X-Ladon`、`X-Khronos`、`X-SS-STUB` 均非必需。
5. **下一步**：进入第 5 篇，掀开 `NetworkParams.tryAddSecurityFactor` 的盖子，沿着 Java 层一路剥到真正的底层 `native` 入口。
