---
description: 纯小白黑盒字节剖析教程：不碰一行混淆汇编，在真机上采集 A 组（跨秒换 URL）与 B 组（同秒同输入）7 组受控样本，手把手带读者从原始字节里推导出 X-Argus 小端时间戳与 X-Medusa 前 20 字节异或掩码，并实锤加密算法内部掺入了随机源
icon: scan-search
---

# 07 黑盒解剖篇：真机批量采样，给六个签名头拍一张“字节 X 光片”

上一篇我们拿到了 `libmetasec_ml.so + 0x297890` 的精确入口，但也看到了迎面扑来的 60 万条 OLLVM 混淆指令。

在真正钻进 60 万条汇编迷宫之前，逆向老手一定会先做一件性价比极高的事——**给输出数据拍一张“字节 X 光片”**。这一篇的小目标非常清晰：**在真机上采集两组受控样本，把 6 个签名头解码成原始字节并排对比，亲手拆穿“纸老虎”，摸清真正硬骨头（`X-Medusa` 与 `X-Helios`）的底细。**

---

## 一、第一关：设计两组“照妖镜”受控实验，在真机批量采样

### 1. 现象与猜想

如果我们只看 1 组抓包里的签名头，看到的是一堆乱码（如 `uB4Uaw==`、`EVUNQztc...`），根本分不清哪些是时间戳、哪些是版本号、哪些是真加密。

用控制变量法设计两组样本，就能让 6 个头瞬间原形毕露：
- **A 组（跨秒 + 换 URL）**：每隔 1.1 秒调一次 `tryAddSecurityFactor`，依次改 `aid`、加参数、换路径——用来观察**哪些字节跟着时间变，哪些跟着 URL 变**。
- **B 组（同一秒 + 完全相同输入）**：不休眠，在**同一秒内**对完全一模一样的 URL 和 `x-ss-stub` 连续调 3 次——**如果输入一字不差、连时间戳都相同，输出却每次面目全非，就能实锤算法内部掺了随机数！**

### 2. 验证：真机运行批量采样脚本

编写 `sample_headers.js` 推到真机运行，把 7 组真实样本（`A1~A4` + `B1~B3`）保存到电脑上的 `samples.jsonl`：

{% code title="sample_headers.js" lineNumbers="true" %}
```javascript
Java.ready(function () {
  var NP = Java.use('com.bytedance.frameworks.baselib.network.http.NetworkParams');
  var HashMap = Java.use('java.util.HashMap');
  var ArrayList = Java.use('java.util.ArrayList');
  var Thread = Java.use('java.lang.Thread');

  function signOnce(tag, url) {
    var m = HashMap.$new();
    var l = ArrayList.$new();
    l.add('FDB18399E884AE58C1EB6EC352E2DB3C');
    m.put('x-ss-stub', l);
    var out = NP.tryAddSecurityFactor(url, m);
    var o = {};
    var it = out.keySet().iterator();
    while (it.hasNext()) {
      var k = '' + it.next();
      o[k] = '' + out.get(k);
    }
    console.log('SAMPLE ' + JSON.stringify({ tag: tag, url: url, sig: o }));
  }

  // A 组：每秒采 1 次，依次改变 URL 参数和路径
  var urlsA = [
    ['A1_base',  'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?aid=8662'],
    ['A2_aid',   'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?aid=8663'],
    ['A3_param', 'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?aid=8662&b=1'],
    ['A4_path',  'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/video_detail/v1/?aid=8662']
  ];
  for (var i = 0; i < urlsA.length; i++) {
    signOnce(urlsA[i][0], urlsA[i][1]);
    Thread.sleep(1100);
  }

  // B 组：不休眠，同一秒内对完全相同的 URL 连采 3 次
  var sameUrl = 'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?aid=8662';
  for (var j = 1; j <= 3; j++) {
    signOnce('B' + j + '_same', sameUrl);
  }
});
```
{% endcode %}

冷启动红果后执行采集：

```bash
adb shell "am force-stop com.phoenix.read && monkey -p com.phoenix.read -c android.intent.category.LAUNCHER 1" >/dev/null 2>&1
sleep 4
PID=$(adb shell "pidof -s com.phoenix.read" | tr -d '\r')
adb push sample_headers.js /data/local/tmp/sample_headers.js >/dev/null

(sleep 10; echo "exit") | adb shell "su -c 'timeout 14 /data/local/tmp/rf7 --pid $PID -l /data/local/tmp/sample_headers.js'" 2>&1 \
  | grep "SAMPLE " | sed 's/.*SAMPLE //' > samples.jsonl
wc -l samples.jsonl
# 真机实测输出：7 samples.jsonl
```

---

## 二、第二关：手把手看懂怎么从字节里拆穿 `X-Argus` 和 `X-Medusa` 头 20 字节

先用一段 Python 把 7 组样本里的 Base64 全部解码成十六进制字节，并排打印出来：

{% code title="analyze_samples.py" lineNumbers="true" %}
```python
import json, base64, struct

rows = [json.loads(l) for l in open("samples.jsonl")]

print("=== 1. 六个头总览与 X-Argus 验算 ===")
for r in rows:
    s = r["sig"]
    k = int(s["X-Khronos"])
    argus_raw = base64.b64decode(s["X-Argus"])
    # "<I" 表示按“小端序 4 字节无符号整数”把 4 个字节还原成数字
    argus_le = struct.unpack("<I", argus_raw)[0]
    ladon_raw = base64.b64decode(s["X-Ladon"])
    helios_raw = base64.b64decode(s["X-Helios"])
    medusa_raw = base64.b64decode(s["X-Medusa"])
    print(f"{r['tag']:10s} K={k} Argus={argus_raw.hex()} (LE={argus_le}, eq={argus_le==k}) "
          f"Ladon={ladon_raw.hex()} Gorgon={s['X-Gorgon'][:16]}.. "
          f"Helios({len(helios_raw)}B)={helios_raw[:6].hex()}.. Medusa({len(medusa_raw)}B)")

print("\n=== 2. X-Medusa 前 20 字节 XOR X-Khronos 验算 ===")
for r in rows:
    k = int(r["sig"]["X-Khronos"])
    m = base64.b64decode(r["sig"]["X-Medusa"])
    # "<5I" 表示把前 20 字节按每 4 字节切分成 5 个小端整数
    fields = struct.unpack("<5I", m[:20])
    masks = [f"0x{f ^ k:08x}" for f in fields]
    print(f"{r['tag']:10s} raw[:20]={m[:20].hex()} -> XOR K = {masks}")
```
{% endcode %}

运行 `python3 analyze_samples.py`，真机样本实测输出：

```text
=== 1. 六个头总览与 X-Argus 验算 ===
A1_base    K=1796480696 Argus=b81e146b (LE=1796480696, eq=True) Ladon=755e2aca Gorgon=8404c0f10000370e.. Helios(36B)=acfd62469ceb.. Medusa(912B)
A2_aid     K=1796480697 Argus=b91e146b (LE=1796480697, eq=True) Ladon=0e60a110 Gorgon=840490760000daff.. Helios(36B)=f2df585d64d9.. Medusa(920B)
A3_param   K=1796480698 Argus=ba1e146b (LE=1796480698, eq=True) Ladon=75ad37fa Gorgon=8404b0ea00001b76.. Helios(36B)=65651d14d17a.. Medusa(921B)
A4_path    K=1796480699 Argus=bb1e146b (LE=1796480699, eq=True) Ladon=0e9e3500 Gorgon=840400d50000bef8.. Helios(36B)=2c106a516732.. Medusa(920B)
B1_same    K=1796480700 Argus=bc1e146b (LE=1796480700, eq=True) Ladon=749fdc8a Gorgon=8404604700004b1f.. Helios(36B)=37a4b412bf6d.. Medusa(921B)
B2_same    K=1796480700 Argus=bc1e146b (LE=1796480700, eq=True) Ladon=0e9ffa00 Gorgon=840450540000199b.. Helios(36B)=1f1b0f48c539.. Medusa(920B)
B3_same    K=1796480700 Argus=bc1e146b (LE=1796480700, eq=True) Ladon=749fa28a Gorgon=8404706a0000bc3e.. Helios(36B)=d889a60404e6.. Medusa(921B)

=== 2. X-Medusa 前 20 字节 XOR X-Khronos 验算 ===
A1_base    raw[:20]=bd1e146b95555ba1f16b192887abba479a73d83d -> XOR K = ['0x00000005', '0xca4f4b2d', '0x430d7549', '0x2caeb53f', '0x56cc6d22']
A2_aid     raw[:20]=bc1e146b94555ba1f06b192886abba479b73d83d -> XOR K = ['0x00000005', '0xca4f4b2d', '0x430d7549', '0x2caeb53f', '0x56cc6d22']
A3_param   raw[:20]=bf1e146b97555ba1f36b192885abba479873d83d -> XOR K = ['0x00000005', '0xca4f4b2d', '0x430d7549', '0x2caeb53f', '0x56cc6d22']
A4_path    raw[:20]=be1e146b96555ba1f26b192884abba479973d83d -> XOR K = ['0x00000005', '0xca4f4b2d', '0x430d7549', '0x2caeb53f', '0x56cc6d22']
B1_same    raw[:20]=b91e146b91555ba1f56b192883abba479e73d83d -> XOR K = ['0x00000005', '0xca4f4b2d', '0x430d7549', '0x2caeb53f', '0x56cc6d22']
B2_same    raw[:20]=b91e146b91555ba1f56b192883abba479e73d83d -> XOR K = ['0x00000005', '0xca4f4b2d', '0x430d7549', '0x2caeb53f', '0x56cc6d22']
B3_same    raw[:20]=b91e146b91555ba1f56b192883abba479e73d83d -> XOR K = ['0x00000005', '0xca4f4b2d', '0x430d7549', '0x2caeb53f', '0x56cc6d22']
```

下面我们**不跳任何一步**，手把手还原怎么从这堆十六进制里看出这两大规律的：

### 拆解 1：怎么一步步看出 `X-Argus` 只是 `X-Khronos` 时间戳？

1. **先看现象**：把 7 组 `X-Argus`（原本是 8 字符 Base64，末尾带 `==`）解码成 4 个字节排在一起：
   - 第 1 秒（`A1`）：`b8` `1e` `14` `6b`
   - 第 2 秒（`A2`）：`b9` `1e` `14` `6b`
   - 第 3 秒（`A3`）：`ba` `1e` `14` `6b`
   - 第 4 秒（`A4`）：`bb` `1e` `14` `6b`
   - 第 5 秒（`B1~B3` 连发 3 次）：全是 `bc` `1e` `14` `6b`
2. **顺藤摸瓜猜想**：后面 3 个字节 `1e 14 6b` 纹丝不动，只有第 1 个字节每过 1 秒刚好 `+1`（十六进制里 `8 → 9 → a → b → c` 就是每次 `+1`），而且同一秒内不管发多少次都完全不变！**什么东西每秒刚好 `+1`？秒级时间戳 `X-Khronos`！**
3. **手算验证“小端序（Little-Endian）”**：
   - 人类写数字习惯把大位数放左边（比如“一千二百三十四”写成 `1234`），而手机 ARM 芯片在内存里存整数时，习惯把**最小的那个字节放最前面**，这就叫**小端序**。
   - 把 `b8 | 1e | 14 | 6b` 按**字节块**从右往左倒过来拼（注意：`b8` 这 2 个字符是一整块字节，不能拆成 `8b`！）：
     ```text
     内存字节顺序（小端）： b8 | 1e | 14 | 6b
     倒过来按人类习惯读：   6b | 14 | 1e | b8  →  十六进制 0x6b141eb8
     ```
   - 用 Python 把 `0x6b141eb8` 转成十进制：
     ```bash
     python3 -c 'print(int("6b141eb8", 16))'
     # 输出：1796480696  ← 和第一列的 X-Khronos=1796480696 一模一样！
     ```
   - 7 组样本全部验证 `eq=True`，彻底实锤：**这个短格式 `X-Argus` 和 URL、Body 毫无关系，纯粹就是把 `X-Khronos` 按小端序存成 4 个字节，再做了一次 Base64 编码！**

### 拆解 2：怎么想到把 `X-Medusa` 前 20 字节和 `X-Khronos` 做异或（`^`）的？

1. **先看现象**：盯着上面 `X-Medusa` 的最前面 4 个字节看：
   - 第 1 秒（`A1`）：`bd` `1e` `14` `6b`
   - 第 2 秒（`A2`）：`bc` `1e` `14` `6b`
   - 第 3 秒（`A3`）：`bf` `1e` `14` `6b`
   - 第 4 秒（`A4`）：`be` `1e` `14` `6b`
   - 第 5 秒（`B1~B3`）：全是 `b9` `1e` `14` `6b`
2. **一秒发现端倪**：它的后 3 个字节竟然**也是 `1e 14 6b`**（和刚才的 `X-Argus` 一模一样！）——但第 1 个字节不是乖乖 `+1`，而是在 `bd → bc → bf → be → b9` 之间上下跳动！
3. **猜想与手算验证“异或（XOR）”**：
   - 在计算机里，让相邻递增的数字（`b8, b9, ba, bb, bc`）变成上下跳动（`bd, bc, bf, be, b9`），最经典的位运算就是**异或（XOR，符号 `^`，二进制位“相同得 0、不同得 1”）**。
   - 异或有一个逆向神技——**可逆性**：如果 `时间戳 ^ 掩码 = 密文`，那反过来拿 **`密文 ^ 时间戳`** 就能直接把掩码算出来！我们当场拿 Python 试一下第 1 个字节：
     ```bash
     python3 -c '
     for argus_b, medusa_b in [(0xb8,0xbd), (0xb9,0xbc), (0xba,0xbf), (0xbb,0xbe), (0xbc,0xb9)]:
         print(hex(argus_b), "^", hex(medusa_b), "=", hex(argus_b ^ medusa_b))
     '
     # 实测输出：全部等于 0x5！
     ```
   - 立刻举一反三：把 `X-Medusa` 紧接着的第 2~5 组（每组 4 字节，共 20 字节）也按小端整数和 `X-Khronos` 做异或，上面脚本的输出立刻证明：**7 组样本一字不差吐出完全相同的 5 个固定常数掩码**：
     ```text
     mask = [0x00000005, 0xca4f4b2d, 0x430d7549, 0x2caeb53f, 0x56cc6d22]
     ```
   - 也就是说，`X-Medusa` 前 20 字节根本不需要逆向汇编，公式已经 100% 确定：`field[i] = khronos ^ mask[i]`（5 组小端整数）！

---

## 三、第三关：同秒同输入对比，锁定真正的硬骨头与随机源

### 1. 现象与验证：把 `B1`、`B2`、`B3`（完全同秒、同 URL、同 Body）逐字节比对

往 `analyze_samples.py` 末尾追加几行，统计同一秒 `K=1796480700` 下，`B1` 与 `B2`、`B3` 有多少字节相同：

```python
bs = [r for r in rows if r["tag"].startswith("B")]
for i in range(1, len(bs)):
    h0, hi = base64.b64decode(bs[0]["sig"]["X-Helios"]), base64.b64decode(bs[i]["sig"]["X-Helios"])
    m0, mi = base64.b64decode(bs[0]["sig"]["X-Medusa"]), base64.b64decode(bs[i]["sig"]["X-Medusa"])
    print(f"B1 vs B{i+1}: K={bs[0]['sig']['X-Khronos']}/{bs[i]['sig']['X-Khronos']} | "
          f"Helios同字节={sum(a==b for a,b in zip(h0,hi))}/{len(h0)} | "
          f"Medusa前20B同字节={sum(a==b for a,b in zip(m0[:20],mi[:20]))}/20 | "
          f"Medusa后段同字节={sum(a==b for a,b in zip(m0[20:],mi[20:]))}/{min(len(m0),len(mi))-20}")
```

实测输出：
```text
B1 vs B2: K=1796480700/1796480700 | Helios同字节=0/36 | Medusa前20B同字节=20/20 | Medusa后段同字节=11/900
B1 vs B3: K=1796480700/1796480700 | Helios同字节=0/36 | Medusa前20B同字节=20/20 | Medusa后段同字节=7/901
```

> **小白怎么看 `11/900` 和 `7/901`？**
> 哪怕是两段毫无关系的纯随机乱码，每个字节取值只有 0~255（256 种可能），在 900 个位置上碰巧撞车的概率也有 `900 ÷ 256 ≈ 3.5` 个字节。`Helios` `0/36`、`Medusa` 后段仅 `7~11/900` 且总长度还在 `920B / 921B` 浮动——说明它们是**彻头彻尾的高熵动态密文**！

### 2. 全景总结：六个签名头 X 光片

| 签名头 | 解码后长度 | 本篇实测结论 |
| --- | --- | --- |
| `X-Khronos` | 10 字符十进制 | Unix 秒级时间戳（**100% 摸清**） |
| `X-Argus` | 4 字节（Base64） | `X-Khronos` 小端 4 字节（**100% 摸清**） |
| `X-Ladon` | 4 字节（Base64） | 短格式，同秒同输入每次不同 |
| `X-Gorgon` | 26 字节（Hex） | 固定头 `84 04` + 2B 变化 + 固定 `00 00` + 20B 变化摘要 |
| `X-Helios` | 36 字节（Base64） | **同秒同输入 `0/36` 相同**，全高熵动态密文 |
| `X-Medusa` | ~912~921 字节（Base64） | **前 20B 为 `khronos ^ mask[0..4]`（7/7 零例外）**，后段 ~900B 为全高熵动态密文 |

### 3. 结论与破局线索

`B1`、`B2`、`B3` 的输入（URL、请求头、甚至秒级时间戳 `1796480700`）**100% 一模一样**，但 `X-Helios`、`X-Medusa[20:]`、`X-Gorgon`、`X-Ladon` 每一次输出却全不相同——这只有一种可能：**`libmetasec_ml.so` 在算签名时偷偷调用了随机数源！**

{% hint style="info" %}
**下一篇小目标**：还记得第 6 篇体检 `libmetasec_ml.so` 的导入表时，我们亲眼看到它导入了系统 C 库的 **`rand`、`srand`、`time`** 吗？下一篇我们不硬啃 60 万条汇编，直接在真机上 Hook `libc.so` 的 `rand()`，看看每次算签名到底抽了几次随机数，再顺着 `rand()` 的返回地址反查调用点，像顺藤摸瓜一样直插 `libmetasec_ml.so` 的加密腹地！
{% endhint %}
