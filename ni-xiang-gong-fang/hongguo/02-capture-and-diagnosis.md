---
description: 手把手复盘红果短剧真实排障过程：从离线排雷、真机绕过反调试与 BoringSSL Pinning 抓包，到通过消融实验锁定 X-Medusa + X-Helios 强校验
icon: terminal
---

# 02 实战：从零打通真机抓包到锁定核心校验

本篇按真实时间顺序记录一次完整的排障闭环：**在连着 OnePlus 9（Android 16，`com.phoenix.read 7.3.9.70`）的环境下，如何一步步排雷、踩坑、抓到明文包、拿到 `200 OK` 播放数据，并最终精准定位出下一个要攻克的核心问题。**

---

## 第一步：离线排雷——先排除低成本假设

在动真机之前，先写脚本对 `multi_video_model/v1/` 跑了一轮离线矩阵测试，几秒钟排除了一大堆常见猜想：

- **签名变体**：无签名、4 字节短签名、短签名 + 格式合法的随机 `X-Helios`/`X-Medusa`、`video_detail` 可用的 `comment` 长签名、以及补齐了 `X-SS-STUB` 和 POST body MD5 的完整长签名。
- **环境与参数变体**：换 7 个 `fqnovel.com` 域名、切 IPv4/IPv6、换 `aid`（`8662`/`1967`/`3019`）和 `version_code`、省略或置空 `device_id`/`iid`、测同族路径 `video_model/v1/` 和 `multi_video_model/player/v1`。

**结论**：所有离线变体 100% 返回 `HTTP 200` + `Content-Length: 0`，而同域名 `video_detail/v1/` 和 `multi_video_detail/v1/` 照常返回 `code:0`。说明问题出在真机请求中某个我们**尚未复现的校验要素**上，必须上真机看真实流量。

---

## 第二步：真机抓包——连过四关拿到明文请求

对字节系 App（内置 TTNet / `libsscronet.so` + `libttboringssl.so`）抓包，几乎每一步都会遇到坑。下面是实际踩过的坑和逐一破局的方法：

{% stepper %}
{% step %}
### 坑 1：标准 Frida 17 既缺 `Java` 又触发反调试
直接用本机 `frida 17.24.3` 附加进程时碰到两个问题：
1. Frida 17 默认不再把 `Java` 注入全局对象，脚本直接报 `ReferenceError: 'Java' is not defined`；
2. 哪怕改用纯原生脚本，`frida.spawn` 会直接闪退，`frida.attach` 挂上几秒后也会被反调试杀掉进程（报错 `script has been destroyed`）。

**破局**：改用设备端编译好、针对 Linux 5.4 内核打过 abstract Unix socket 补丁的隐蔽注入器 `rf7`（`rustFrida`）。原生 Hook 极其稳定，进程不再崩溃。

{% hint style="info" %}
`rf7` 的两个使用习惯要注意：注入前先 `am force-stop` 目标 App 避免残留；非交互运行时用 `(sleep 14; echo "exit") | adb shell ...` 喂住 stdin，否则重定向 EOF 会让它刚挂上就立刻退出。
{% endhint %}
{% endstep %}

{% step %}
### 坑 2：Android 16 系统证书与 USB 反向代理
Android 14+ 的系统根证书不在 `/system/etc/security/cacerts`，而是在 APEX 目录 `/apex/com.android.conscrypt/cacerts`。

先算出本机 `mitmproxy` 证书的旧版 hash：
```bash
openssl x509 -inform PEM -subject_hash_old -in ~/.mitmproxy/mitmproxy-ca-cert.pem | head -n 1
# 输出：c8750f0d
```
把 `c8750f0d.0` 通过 `tmpfs` 覆盖挂载进 `/apex/com.android.conscrypt/cacerts`，再用 `nsenter` 同步到 `zygote` / `zygote64` 的挂载命名空间。然后用 USB 反向代理免去局域网折腾：
```bash
adb reverse tcp:18888 tcp:18888
adb shell "settings put global http_proxy 127.0.0.1:18888"
mitmdump -p 18888 -s mitm_addon.py
```
{% endstep %}

{% step %}
### 坑 3：`libttboringssl.so` 的 SSL Pinning 拦住所有请求
冷启动红果后，`mitmdump` 终于收到了 `api5-normal-sinfonlineb.fqnovel.com:443` 的连接，但立刻报错：
```text
Client TLS handshake failed. The client does not trust the proxy's certificate
(ssl/tls alert certificate unknown)
```
说明 App 走的是内置 `libttboringssl.so` 的自定义校验回调（`SSL_CTX_set_custom_verify`），根本不认系统证书。

这里连续踩了两个小坑，非常值得记住：
1. **没有 `NativeCallback`**：`rf7` 不支持 Frida 的 `NativeCallback`，但 BoringSSL 允许直接把模式设成 `0`（`SSL_VERIFY_NONE`）、回调传 `ptr(0)`（`NULL`）来关闭校验。
2. **只清 `SSL` 不清 `SSL_CTX` 依然失败**：只在 `SSL_do_handshake` 里调 `SSL_set_custom_verify(ssl, 0, ptr(0))` 没用，因为连接级回调为空时 BoringSSL 会回退执行 `SSL_CTX` 上的全局回调！同时 `rf7` 的指针没有 `.isNull()` 方法，判空要写 `('' + ctx) !== '0x0'`。

最终只用 20 行纯原生脚本就彻底打通了 Pinning：
```javascript
var getCtx    = new NativeFunction(Module.findExportByName('libttboringssl.so', 'SSL_get_SSL_CTX'), 'pointer', ['pointer']);
var ctxCustom = new NativeFunction(Module.findExportByName('libttboringssl.so', 'SSL_CTX_set_custom_verify'), 'void', ['pointer', 'int', 'pointer']);
var ctxVerify = new NativeFunction(Module.findExportByName('libttboringssl.so', 'SSL_CTX_set_verify'), 'void', ['pointer', 'int', 'pointer']);
var sslCustom = new NativeFunction(Module.findExportByName('libttboringssl.so', 'SSL_set_custom_verify'), 'void', ['pointer', 'int', 'pointer']);
var sslVerify = new NativeFunction(Module.findExportByName('libttboringssl.so', 'SSL_set_verify'), 'void', ['pointer', 'int', 'pointer']);

Interceptor.attach(Module.findExportByName('libttboringssl.so', 'SSL_do_handshake'), {
  onEnter: function (args) {
    var ssl = args[0];
    var ctx = getCtx(ssl);
    if (ctx && ('' + ctx) !== '0x0' && ('' + ctx) !== '0') {
      ctxCustom(ctx, 0, ptr(0));
      ctxVerify(ctx, 0, ptr(0));
    }
    sslCustom(ssl, 0, ptr(0));
    sslVerify(ssl, 0, ptr(0));
  }
});
```
{% endstep %}

{% step %}
### 坑 4：拿到明文包，但只抓到了 `tt-ok` 流量
Pinning 绕过后，`mitmdump` 立刻抓到了 `GET /reading/bookapi/bookmall/tab/v` 的完整明文！从中拿到了这台真机当前的全部真实上下文：
- `device_id=111521496047832`（15 位）、`iid=111521496051928`、`cdid`、`klink_egdi`
- `Cookie`（含 `ttreq=...`、`install_id=...`、`store-region=cn-hn`）
- `User-Agent`：`com.phoenix.read/73970 (...; tt-ok/3.12.13.20)`
- 全部 6 个签名头（`X-Argus`、`X-Gorgon`、`X-Helios`、`X-Khronos`、`X-Ladon`、`X-Medusa`）

至于为什么 `multi_video_model` 没进代理：看 `User-Agent` 就懂了——`bookmall` 走的是 OkHttp（`tt-ok`）会走系统 HTTP 代理，而 Cronet 核心接口走 QUIC（UDP 443）会绕过代理。但此时我们已经拿到了真实设备上下文，可以直接切到**签名预言机**来打通 `multi_video_model`！
{% endstep %}
{% endstepper %}

---

## 第三步：抓到包之后怎么分析，怎么突破 `200` 空响应？

拿到真机的真实 `device_id`、`iid` 和 `Cookie` 后，我立刻做了两次验证：

1. **直接复用 `bookmall` 的请求头 + Cookie 去打 `multi_video_model/v1/`**：结果依然是 `200 len=0`。说明不是因为缺 Cookie 或 `device_id` 没注册。
2. **用 `rf7` 在真机进程内调用 `NetworkParams.tryAddSecurityFactor(url, headers)` 实时给 `multi_video_model/v1/` 签名**：
   - **第一次尝试**：传了一个随手写的占位 `x-ss-stub`，重放结果还是 `200 len=0`！
   - **关键转折**：核对 POST body 的真实 MD5 时发现两者不一致。把精确的 POST body 大写 MD5（`FDB18399E884AE58C1EB6EC352E2DB3C`）填入 `x-ss-stub` 再让真机签一次，主机重放——

```text
EXACT_STUB_RESULT: 200 24096 b'{"BaseResp":{"StatusCode":0,"StatusMessage":"success"},"code":0,"data":{"7712681987210742846":{"expire_time":...,"video_model":...'
```

**瞬间突破！24096 字节完整 1080p `video_model` 直接返回！**

{% hint style="success" %}
这一步的启示非常大：千万不要在没拿到 Baseline 前就去反编译几 MB 的 `.so`。只要在电脑上跑出一个 100% 成功的基准请求，剩下的定位工作只需要 30 秒。
{% endhint %}

---

## 第四步：定位“下一个真正的问题”——两轮消融实验

拿到 24 KB 成功的基准请求后，不要停在“真机能签通”，而是立刻写脚本做**控制变量消融实验**，把非必需的干扰项全部剥离出去：

### 第一轮：逐项删除与伪造

| 序号 | 操作 | HTTP 状态 | 响应大小 | 结论 |
| --- | --- | --- | --- | --- |
| 0 | Baseline（完整真机头 + Cookie） | `200` | `23889 B` | 基准成功 |
| 1 | 删掉 `Cookie` | `200` | `23947 B` | **不需要 Cookie** |
| 2 | 删掉 `Cookie` + 所有扩展头 | `200` | `23929 B` | 全部非必需 |
| 3 | **删掉 `X-Medusa`** | `200` | **`0 B`** | **必检** |
| 4 | **删掉 `X-Helios`** | `200` | **`0 B`** | **必检** |
| 5–8 | 分别删掉 `X-Gorgon` / `X-Argus` / `X-Ladon` / `X-Khronos` | `200` | `23763–24178 B` | **全部不校验** |
| 9 | 删掉请求头里的 `X-SS-STUB` | `200` | `23968 B` | 网关自己对 Body 算 MD5 验签 |
| 10 | **把 `X-Medusa` 换成随机值** | `200` | **`0 B`** | **校验真实密文** |
| 11 | **把 `X-Helios` 换成随机值** | `200` | **`0 B`** | **校验真实密文** |
| 12–14 | 把 `X-Gorgon` / `X-Argus` / `X-Ladon` 换成随机值 | `200` | `23790–24088 B` | 均不校验 |

### 第二轮：最小集合与输入绑定测试

把 `Cookie`、`X-Gorgon`、`X-Argus`、`X-Ladon`、`X-Khronos`、`X-SS-STUB` **全部删光**，只发 `X-Medusa` + `X-Helios` 两个签名头，再逐项篡改请求内容：

| 序号 | 测试项 | 响应结果 | 推论 |
| --- | --- | --- | --- |
| 1 | 仅发 `X-Medusa` + `X-Helios`，原样请求 | `200`, `23954 B` | **最小可工作集合只有这两个头** |
| 2 | 替换 POST Body 里的 `vid` | `200`, `0 B` | 强绑定 POST Body（经由 MD5） |
| 3 | 替换 URL Query 里的 `device_id` | `200`, `0 B` | 强绑定 Query 参数 |
| 4 | 替换 URL Query 里的 `_rticket` | `200`, `0 B` | 强绑定完整 Query 串 |
| 5 | 精简 URL 为 `?aid=8662` | `200`, `0 B` | 强绑定完整 URL |

---

## 本阶段复盘与下一篇目标

至此，原本一团迷雾的“红果源播放不了”，已经被精确收敛为一条清晰的因果链：

1. **为什么坏了**：红果网关最近对 `/novel/player/multi_video_model/v1/` 正式开启了 **`X-Medusa` + `X-Helios` 的服务端密码学强校验**；而客户端现有实现只做了格式占位（36 字节随机 Helios + 前 20 字节 XOR 头 + 914 字节随机 Medusa）。
2. **哪些不用白费力气**：不需要 Cookie、不需要设备注册、不需要 `X-Gorgon` / `X-Argus` / `X-Ladon` / `X-Khronos`。
3. **下一个要解决的问题**：深入 `libmetasec_ml.so`，追踪 **`X-Helios`（内部名 `X-Neptune`）** 与 **`X-Medusa`（内部名 `X-Pluto`）** 如何将完整 URL Query 与 `x-ss-stub`（Body MD5）打包并加密生成真实密文，最终在 Go 端完成离线纯算还原。

*(收尾习惯：所有抓包实验结束后，务必核对 `adb shell settings get global http_proxy` 已恢复为 `:0`，并清理 `/data/local/tmp/` 下的临时脚本。)*
