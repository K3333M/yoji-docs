---
description: 承接反调试突破回到抓包主线：如何从 1 条包卡住排查出 Cronet Pinning 回调偏移 +0xc8，用 25 行脚本强改校验返回值为 0，瞬间抓出 86 条全量明文接口
icon: network
---

# 03 抓包篇：攻破 BoringSSL Pinning 抓出全量明文包

第 2 篇已经用 `rf7` 解决了反调试，现在回到第 1 篇的主线：**把之前报 `certificate unknown` 的 Cronet 流量全部抓成明文！**

---

## 一、踩坑与推演：为什么常规 Hook 抓不到 Cronet 的包？

回到抓包主线后，我们一共经历了三次层层递进的排查，**每一步的思路都非常值得记住**：

1. **为什么不去 Hook Java 层的证书校验（`TrustManager`）？**
   第 1 篇已经看到红果用了 C++ 写的 `libsscronet.so` + `libttboringssl.so`，TLS 握手（每次连 HTTPS 服务器前互相“核对身份证”的加密协商过程）完全在底层 `.so` 里完成，压根不经过 Java 层。
2. **为什么直接 Hook `SSL_CTX_set_custom_verify` 一次都没触发？**
   我们尝试用 `rf7` 去拦截 `SSL_CTX_set_custom_verify`（BoringSSL 用来注册自定义证书校验回调的函数），结果日志里**一次命中都没有**！
   **原因**：因为我们为了躲避反调试用的是 `attach`（App 启动 1~2 秒后才附加），而 Cronet 早在 App 启动第 0.5 秒就已经调用完 `SSL_CTX_set_custom_verify` 把回调注册好了！等我们挂上去时，注册动作早就结束了。
3. **破局思路：既然错过注册时机，就去内存里把它“抠”出来！**
   每次建立新 HTTPS 连接前，App 必然会调用 `SSL_do_handshake(ssl)`。虽然错过了注册瞬间，但只要我们知道**那个回调函数指针保存在 `SSL_CTX` 结构体的第几个字节（偏移量）**，就能在 `SSL_do_handshake` 门口直接从内存里读出 Cronet 的回调函数地址，然后直接拦截那个回调函数，把它的返回值强行改成 `0`（在 BoringSSL 里，`0` = `ssl_verify_ok` = 证书校验通过）！

> **小白名词解释：什么是“结构体偏移（比如 `ctx + 0xc8`）”？**
> 把 C 语言结构体想象成**一排紧挨着的快递柜**，第一个格子在 `0` 号位置，结构体里的每个变量按字节依次往后占格子。`ctx + 0xc8` 意思就是：**从 `ctx` 这个结构体的起点往后数 `0xc8`（十进制 200）个字节的那个格子**——Cronet 的证书校验函数地址就老老实实躺在这个格子里！

---

## 二、3 秒钟算出回调指针在结构体里的精确偏移

怎么知道 `custom_verify_callback` 存在 `SSL_CTX` 结构体的第几个字节？**直接读 `SSL_CTX_set_custom_verify` 这个函数自己的前 3 条机器码！**

因为它的 C 语言源码极其简单，就是把参数存进结构体字段里：
```c
void SSL_CTX_set_custom_verify(SSL_CTX *ctx /* x0 */, int mode /* w1 */, cb /* x2 */) {
    ctx->verify_mode = mode;
    ctx->custom_verify_callback = cb;
}
```

我们在手机上跑一个 8 行的 `rf7` 小脚本，把这个函数在内存里的前 8 条指令（每条 4 字节）打印出来：

```bash
adb shell "cat << 'EOF' > /data/local/tmp/read_off.js
['SSL_CTX_set_custom_verify', 'SSL_set_custom_verify'].forEach(function (name) {
  var p = Module.findExportByName('libttboringssl.so', name);
  if (!p) return;
  var out = [];
  for (var i = 0; i < 8; i++) {
    // readU32() 读取 4 字节（一条 ARM64 指令），转成十六进制
    out.push('0x' + p.add(i * 4).readU32().toString(16));
  }
  console.log('[INSN] ' + name + ': ' + out.join(' '));
});
EOF"

PID=$(adb shell "pidof -s com.phoenix.read" | tr -d '\r')
(sleep 3; echo "exit") | adb shell "su -c '/data/local/tmp/rf7 --pid $PID -l /data/local/tmp/read_off.js'" 2>&1 | grep "\[INSN\]"
```

预期输出：
```text
 [agent] [JS] [INSN] SSL_CTX_set_custom_verify: 0xb9013001 0xf9006402 0xd65f03c0 ...
 [agent] [JS] [INSN] SSL_set_custom_verify: 0xf9400408 0xb4000068 0x3903a101 0xf9001902 0xd65f03c0 ...
```

**逐条翻译这 3 条 ARM64 指令（不需要会汇编也能看懂）**：
- `0xb9013001` → `str w1, [x0, #0x130]`（把第 2 个参数 `mode` 存到 `ctx + 0x130`）
- `0xf9006402` → `str x2, [x0, #0xc8]`（把第 3 个参数 `cb` 存到 **`ctx + 0xc8`**！算法：指令中间的偏移字段 `0x19 × 8 = 0xc8`）
- `0xd65f03c0` → `ret`（函数返回）

同理，`SSL_set_custom_verify` 里 `0xf9400408` + `0xf9001902` 告诉我们：单次连接 `ssl` 的配置指针在 `ssl + 8`，回调在 `config + 0x30`。

---

## 三、逐行看懂终极绕过脚本 `/data/local/tmp/unpin_cronet_exact.js`

> **小白名词解释：`onEnter` 和 `onLeave` 是什么？**
> 用 `Interceptor.attach` 拦截一个函数时，可以在两个时间点插手：
> - **`onEnter`（刚进函数门口）**：可以偷看或篡改别人传进来的参数（`args[0]`、`args[1]`…）；
> - **`onLeave`（函数刚算完准备交卷时）**：可以偷看或强改它的返回值（`retval.replace(...)`），比如把“校验失败”强改成 `0`（通过）！

拿到了精确偏移 `+0xc8` 和 `[ssl+8]+0x30`，就能写出真正必杀 Cronet BoringSSL Pinning 的脚本：

{% code title="/data/local/tmp/unpin_cronet_exact.js" lineNumbers="true" %}
```javascript
// NativeFunction(函数地址, 返回值类型, [参数类型列表])：把 C 函数包装成 JS 函数调用
// 这里包装 SSL_get_SSL_CTX(ssl)，用于顺着单次连接 ssl 找到全局上下文 ctx
var getCtx = new NativeFunction(
  Module.findExportByName('libttboringssl.so', 'SSL_get_SSL_CTX'),
  'pointer', ['pointer']
);

var hooked = {};  // 记录已经挂过钩子的回调地址，避免重复挂载

// 给抠出来的证书校验回调函数挂钩子，强行把它的返回值改成 0（ssl_verify_ok = 校验通过）
function hookCb(cb, tag) {
  if (!cb) return;
  var key = '' + cb;  // 转成字符串形式的地址（如 "0x7134d3f940"）
  if (key === '0x0' || key === '0' || hooked[key]) return;  // 空指针或已挂过就跳过
  hooked[key] = true;
  console.log('[U] found ' + tag + ' cb=' + key);

  var hits = 0;
  // Interceptor.attach 拦截这个校验函数；onLeave 在函数即将返回时触发
  Interceptor.attach(cb, {
    onLeave: function (retval) {
      hits++;
      // 打印前 5 次拦截：你会看到原本返回 0x1(校验失败) 或 0x2(重试)，被我们强改成了 0(通过)！
      if (hits <= 5) console.log('[U] ' + tag + ' verify orig=' + retval + ' -> 0');
      retval.replace(ptr(0));  // 强行替换返回值为 0（ssl_verify_ok）
    }
  });
}

// 在每次 TLS 握手的必经入口 SSL_do_handshake 设卡
Interceptor.attach(Module.findExportByName('libttboringssl.so', 'SSL_do_handshake'), {
  onEnter: function (args) {
    try {
      var ssl = args[0];       // args[0] 是当前连接的 SSL* 指针
      var ctx = getCtx(ssl);   // 找到它所属的全局 SSL_CTX* 指针

      // 1. 从全局 ctx+0xc8 偏移处直接读出 Cronet 早已注册好的校验函数指针并 Hook
      if (ctx && ('' + ctx) !== '0x0' && ('' + ctx) !== '0') {
        hookCb(ctx.add(0xc8).readPointer(), 'ctx+0xc8');
      }

      // 2. 从单次连接 [ssl+8]+0x30 偏移处读出连接级校验函数指针并 Hook（双保险）
      var cfg = ssl.add(8).readPointer();
      if (cfg && ('' + cfg) !== '0x0' && ('' + cfg) !== '0') {
        hookCb(cfg.add(0x30).readPointer(), 'cfg+0x30');
      }
    } catch (e) {}
  }
});
console.log('[U] hooked SSL_do_handshake');
```
{% endcode %}

---

## 四、一键抓出全量 Cronet 明文包！

### 1. 准备 `mitmdump` 落盘脚本 `mitm_addon.py`

{% code title="mitm_addon.py" lineNumbers="true" %}
```python
import json

OUT = "/tmp/mitm_capture.jsonl"  # 每行保存一条完整请求 JSON

def response(flow):
    host = flow.request.pretty_host
    path = flow.request.path
    # 过滤掉图片、视频流、静态资源，保留所有 API 业务请求
    if any(ext in path.lower() for ext in (".jpg", ".png", ".webp", ".mp4", ".image", ".css", ".js")):
        return
    resp_text = flow.response.get_text(strict=False) if flow.response else ""
    rec = {
        "method": flow.request.method,
        "url": flow.request.pretty_url,
        "status": flow.response.status_code if flow.response else None,
        "resp_len": len(flow.response.raw_content) if flow.response and flow.response.raw_content else 0,
        "headers": dict(flow.request.headers),
        "req_body": flow.request.get_text(strict=False)[:3000],
        "resp_body": resp_text[:1200],
    }
    with open(OUT, "a") as f:
        f.write(json.dumps(rec, ensure_ascii=False) + "\n")
```
{% endcode %}

### 2. 运行抓包并在手机上点播一部短剧

```bash
rm -f /tmp/mitm_capture.jsonl
adb reverse tcp:18888 tcp:18888
adb shell "settings put global http_proxy 127.0.0.1:18888"
mitmdump -q -p 18888 -s mitm_addon.py > /tmp/mitm.log 2>&1 &
MPID=$!
sleep 1

adb shell "am force-stop com.phoenix.read"
adb shell "monkey -p com.phoenix.read -c android.intent.category.LAUNCHER 1" >/dev/null 2>&1
sleep 2

# pidof -s 只取单个主进程 PID，防止有子进程时返回两个 PID
PID=$(adb shell "pidof -s com.phoenix.read" | tr -d '\r')
echo "MAIN PID=$PID"

# 挂上 unpin_cronet_exact.js 保持 20 秒，期间在手机上点开一部短剧播放并滑到下一集
(sleep 20; echo "exit") | adb shell "su -c '/data/local/tmp/rf7 --pid $PID -l /data/local/tmp/unpin_cronet_exact.js'"

# 清理现场：关 mitmdump、恢复手机代理、撤掉 USB 隧道
kill $MPID 2>/dev/null || true
adb shell "settings put global http_proxy :0"
adb reverse --remove tcp:18888 2>/dev/null || true
```

`rf7` 侧预期输出（清晰看到原本校验失败的 `0x2`/`0x1` 被强改成了 `0`）：
```text
MAIN PID=25145
 [agent] [JS] [U] hooked SSL_do_handshake
rustfrida>  [agent] [JS] [U] found ctx+0xc8 cb=0x7134d3f940
 [agent] [JS] [U] ctx+0xc8 verify orig=0x2 -> 0
 [agent] [JS] [U] ctx+0xc8 verify orig=0x1 -> 0
 [agent] [JS] [U] ctx+0xc8 verify orig=0x1 -> 0
```

查看抓到的接口清单：
```bash
python3 -c '
import json
with open("/tmp/mitm_capture.jsonl") as f:
    rows = [json.loads(l) for l in f]
print("总共抓到明文请求数:", len(rows))
for i, r in enumerate(rows[:20]):
    print(i, r["method"], r["status"], r["resp_len"], r["url"].split("?")[0])
'
```

预期输出（原本只能抓 1 条，现在瞬间涌出 86 条全量 Cronet 明文 HTTPS 接口！）：
```text
总共抓到明文请求数: 86
0 GET 200 22181 https://api5-normal-sinfonlineb.fqnovel.com/reading/bookapi/bookmall/tab/v
4 POST 200 52 https://api5-normal-sinfonlineb.fqnovel.com/reading/msgapi/syncAll/v
8 GET 200 1166 https://api5-normal-sinfonlineb.fqnovel.com/reading/user/info/v
44 GET 200 10661 https://api5-normal-sinfonlineb.fqnovel.com/reading/bookapi/bookmall/tab/v
58 GET 200 18641 https://api3-normal-sinfonlineb.fqnovel.com/reading/bookapi/read_history/list/v
82 GET 200 347 https://api5-normal-sinfonlineb.fqnovel.com/reading/media/play/strategy/
...
```

在手机上点开一部短剧播放，就能直接在 `/tmp/mitm_capture.jsonl` 中抓到完整的播放链路接口、请求头与 POST Body：
- 详情接口：`POST /novel/player/video_detail/v1/`（传入 `{"series_id": "7711642328418487358"}`，返回全集数字 `vid`，如第 1 集 `7712681987210742846`）
- 取流接口：`POST /novel/player/multi_video_model/v1/`（传入 `{"biz_param": {...}, "mixed_video_id_map": {"1": ["7712681987210742846"]}}`，返回 24 KB 的 1080p 直链与解密密钥）

同时从抓包记录中提取出真机完整的公共参数与请求头结构：
```text
=== 关键网址参数（Query） ===
  aid = 8662
  device_id = 111521496047832
  iid = 111521496051928
  cdid = 3a205dab-4ec6-4d2b-8ae2-3e6e5f93d042
  klink_egdi = AAIE7gVFGqIu9GbhGca8lxKN50U18nV_k0kHeQ5b-jTpeQ5x5c_4Sqzt
  version_code = 73970
=== 请求头（Headers） ===
  cookie: store-region=cn-hn; store-region-src=did; install_id=111521496051928; ttreq=1$983aa8c...
  x-argus: i+kTaw==
  x-gorgon: 8404002f0000ebe4fe88f28b8ccd4c095290223938aef78d1e1d
  x-helios: 51zPQo5McD0TJK6Cqd22WQD1ciPXXEbACXWgeMqCrYY+FiU0
  x-khronos: 1796467083
  x-ladon: dKht+g==
  x-medusa: jukTa6aiXKHCnB4otFy9R6mE3z3kewAB...
```

---

## 五、尝试用 Python 协议模拟，撞上新墙：`HTTP 200` 空包！

抓到完整接口、真机参数和 POST Body 后，顺理成章进入下一步——**写 Python 脚本脱离手机自己模拟请求**！

但当我们把抓到的 `device_id`、`iid`、`Cookie` 和 POST Body 拼进 Python 请求 `POST /novel/player/multi_video_model/v1/` 时，却收到了：
```text
status: 200 len: 0
server-timing: inner; dur=18, ..., tt_agw; dur=11
```

明明一模一样的接口和 Body，手机能拿到 24 KB 数据，Python 重放却返回 `200` 空包！原因显而易见：**请求头里那 6 个动态加密参数（`X-Argus`、`X-Gorgon`、`X-Helios`、`X-Khronos`、`X-Ladon`、`X-Medusa`）里，有服务端强校验的防篡改签名**。

先核对手机代理已恢复：
```bash
adb shell "settings get global http_proxy"
# 预期输出：:0
```

接下来自然进入 **04 风控定位篇**：面对 6 个加密头 + Cookie，不用盲目全逆向，教你用签名预言机与两轮消融实验精准揪出真正被校验的那两个头！
