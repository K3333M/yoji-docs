---
description: 从零打通 Android 16 真机 + TTNet/BoringSSL SSL Pinning + 反调试 App 的明文抓包全流程
icon: network
---

# 抓包篇：Android 16 + TTNet/BoringSSL 真机抓包实战

对现代大厂 Android App（尤其是字节系使用自研 TTNet / `libsscronet.so` + `libttboringssl.so` 的应用）抓包，单纯设置 Wi-Fi 代理几乎一定会失败。本篇总结一套经过真机验证的**分层排查与破局流程**，记录每一步为什么卡住、以及如何用最小代价绕过。

## 抓包决策全景

```mermaid
flowchart TD
    A["设置代理 + 安装系统 CA"] --> B{"mitmdump 看到 CONNECT?"}
    B -- "否" --> C["检查进程是否热运行缓存旧连接 / 走 QUIC UDP 443"]
    C --> D["冷启动 App 或屏蔽 UDP 443"]
    B -- "是，但报 certificate unknown" --> E["存在自研 SSL 库 Pinning（如 libttboringssl.so）"]
    E --> F{"Frida spawn/attach 是否触发反调试?"}
    F -- "是" --> G["切换隐蔽注入工具（如 rustFrida）"]
    F -- "否" --> H["Hook SSL_do_handshake 清空 SSL_CTX custom_verify"]
    G --> H
    H --> I["成功拿到明文 HTTPS/HTTP2 流量"]
```

---

## 第一关：Android 16 系统级 CA 证书注入

从 Android 14 起，系统受信任根证书迁移到了 APEX 模块目录 `/apex/com.android.conscrypt/cacerts`，只挂载传统的 `/system/etc/security/cacerts` 已经无效。

核心做法是**用 `tmpfs` 覆盖挂载，并同步 `nsenter` 到 `zygote` 及目标进程命名空间**：

{% stepper %}
{% step %}
### 计算 mitmproxy 证书的旧版 Subject Hash

```bash
openssl x509 -inform PEM -subject_hash_old -in ~/.mitmproxy/mitmproxy-ca-cert.pem | head -n 1
# 示例输出：c8750f0d
```

将证书重命名为 `<hash>.0`（如 `c8750f0d.0`）推送到 `/data/local/tmp/`。
{% endstep %}

{% step %}
### 将证书挂载进 Conscrypt APEX 与进程命名空间

```bash
H=c8750f0d
SRC=/apex/com.android.conscrypt/cacerts
rm -rf /data/local/tmp/cacerts && mkdir -p /data/local/tmp/cacerts
mount -t tmpfs tmpfs /data/local/tmp/cacerts
cp $SRC/* /data/local/tmp/cacerts/
cp /data/local/tmp/$H.0 /data/local/tmp/cacerts/
chown root:root /data/local/tmp/cacerts/*
chmod 644 /data/local/tmp/cacerts/*
chcon u:object_r:system_file:s0 /data/local/tmp/cacerts/*
mount -o bind /data/local/tmp/cacerts $SRC

for pid in $(pidof zygote zygote64); do
  nsenter --mount=/proc/$pid/ns/mnt -- /bin/mount -o bind /data/local/tmp/cacerts $SRC
done
```
{% endstep %}

{% step %}
### 通过 USB 反向代理免除局域网配置

使用 `adb reverse` 直接走 USB 通道，避免手机与电脑跨网段或防火墙拦截：

```bash
adb reverse tcp:18888 tcp:18888
adb shell "settings put global http_proxy 127.0.0.1:18888"
mitmdump -p 18888 -s capture_addon.py
```

{% hint style="warning" %}
抓包结束后**务必**执行 `adb shell "settings put global http_proxy :0"` 与 `adb reverse --remove tcp:18888`，否则手机断网。
{% endhint %}
{% endstep %}
{% endstepper %}

---

## 第二关：绕过反调试与 Frida 版本坑

在实测高防护 App 时，常会同时遇到两个阻碍：

1. **标准 `frida-server` 被反调试秒杀**：
   - `frida.spawn` 启动直接闪退；
   - `frida.attach` 挂上几秒后进程自杀，报错 `frida.InvalidOperationError: script has been destroyed`。
   - **解法**：使用无特征/隐蔽注入器（本环境为针对 Linux 5.4 内核打过 abstract Unix socket 补丁的 `rustFrida` / `rf7`），原生 hook 极其稳定。
2. **Frida 17 与 `rustFrida` 的 JS API 差异**：
   - Frida 17 默认不再将 `Java` 注入全局对象（会报 `ReferenceError: 'Java' is not defined`）；
   - `rustFrida` 使用 `Java.ready(fn)` 而非 `Java.perform(fn)`，不支持 `NativeCallback`，且 `NativePointer` 没有 `.isNull()` 方法（判空需用 `('' + p) !== '0x0'`）。
   - **避坑**：用 `rustFrida` 注入前先 `am force-stop` 目标 App，避免重复注入同一进程残留状态；后台挂脚本时通过 `(sleep 20; echo "exit") | ...` 保持 stdin 不提前 EOF。

---

## 第三关：一击绕过 `libttboringssl.so` 的 SSL Pinning

当 `mitmdump` 日志出现：

```text
Client TLS handshake failed. The client does not trust the proxy's certificate
(ssl/tls alert certificate unknown)
```

说明目标 App 没有走系统证书链，而是用内置的 `libttboringssl.so` 注册了自定义证书校验回调（`SSL_CTX_set_custom_verify`）。

### 常见误区：只清 `SSL` 不清 `SSL_CTX`

在 BoringSSL 源码中，如果只对单次连接调用 `SSL_set_custom_verify(ssl, 0, NULL)`，BoringSSL 在发现连接级回调为空时，**仍会回退执行 `SSL_CTX` 上注册的全局 `custom_verify` 回调**，导致 Pinning 依然生效。

### 正确做法：在 `SSL_do_handshake` 入口同时清空 `SSL_CTX` 与 `SSL`

无需 `NativeCallback`，只需要在 `SSL_do_handshake` 触发时通过 `SSL_get_SSL_CTX(ssl)` 取出上下文，把 `mode` 设为 `0`（`SSL_VERIFY_NONE`）、回调设为 `NULL`：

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

{% hint style="success" %}
这套 Hook 只有 20 行纯原生代码，不依赖 `Java` 环境、不依赖 `NativeCallback`，即使 `SSL_CTX` 在 `attach` 之前就已创建也能立即生效。
{% endhint %}

---

## 第四关：抓不到核心接口时的两条捷径

即使代理和 Pinning 都打通，有时仍会出现**部分接口进了 `mitmdump`，核心播放接口却没出现**的情况，常见原因有两个：

1. **热连接未切代理 / QUIC 绕过代理**：`tt-ok`（OkHttp）走 TCP HTTP 代理，但 Cronet 底层常走 HTTP/3（QUIC / UDP 443）直连，绕过系统代理。冷启动 App 可解决热连接问题；必要时临时禁用 UDP 443 迫使 Cronet 降级为 TCP HTTPS。
2. **签名预言机（Signature Oracle）直调法**：当你已经从抓到的普通接口拿到真实设备参数（`device_id`、`iid`、`cdid`、`Cookie`、`User-Agent`）时，可以直接在真机进程内**主动调用签名函数**（如 `NetworkParams.tryAddSecurityFactor(url, headers)`）为目标接口实时生成签名，再在主机上用 Python 重放请求。

{% hint style="warning" %}
**主动调用签名函数时最容易踩的坑**：POST 请求一定要把真实的 `x-ss-stub`（即 POST body 的大写 MD5）放进传入的 `headers` Map 中！如果传错或漏传 `x-ss-stub`，签名函数依然会正常吐出 6 个头，但发给服务端会直接被网关静默拦截（返回 `HTTP 200` + `Content-Length: 0`）。
{% endhint %}
