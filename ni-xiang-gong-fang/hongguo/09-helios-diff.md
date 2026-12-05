---
description: 纯小白单变量差分教程：先反汇编 0x29bd64 拆穿手写 syscall 取种子套路，再利用“锁死 rand()”超能力在真机跑 8 组控制变量差分，精准查清 4 次 rand() 归属，并把 X-Helios 的 36 字节切开为 4B 随机盐 + 16B(含时间) + 16B(不含时间)
icon: sliders-horizontal
---

# 09 Helios 差分篇：锁死 `rand()` 做单变量差分，彻底切开 `X-Helios` 的 36 字节

上一篇我们解锁了一项强力技能——**拦截 `libc.so` 的 `rand()` 并任意指定它的 4 次返回值**。只要把 4 次 `rand()` 全锁成 `0`，`X-Helios` 就会瞬间“定身”，同一秒内 36/36 字节完全可复现！

这一篇我们只定一个小目标：**趁着 `X-Helios` 已经被我们“定身”了，先顺手解开上一篇 `0x29bd64` 取种子的悬念，再用 8 组单变量差分实验，把 `X-Helios` 的 36 个字节和 4 次 `rand()` 各自的归属彻底切开看清！**

---

## 一、第一关：解开悬念——`0x29bd64` 是从哪拿到随机种子的？

### 1. 现象与猜想

上一篇反汇编 `0x295e88` 时看到，首次调用 `rand()` 前它会先调 `0x29bd64` 拿一个种子喂给 `srand()`。既然 `0x295e88` 几乎没有混淆，`0x29bd64` 很可能也很干净，直接用 `objdump` 看看！

### 2. 验证：反汇编 `0x29bd64` 与它调用的 `0x29b20c`

```bash
SO=unpacked/lib/arm64-v8a/libmetasec_ml.so
objdump -d --start-address=0x29bd64 --stop-address=0x29bdc0 "$SO"
objdump -d --start-address=0x29b20c --stop-address=0x29b240 "$SO"
```

{% tabs sync="codeview" %}
{% tab title="C 语言伪代码（小白直读）" %}
```c
// 1. 0x29b20c：通用系统调用包装器（藏了一个小算术障眼法！）
long raw_syscall(long fake_num, long a0, long a1, ...) {
    long real_num = fake_num - 0xe9;   // 减去 233！还原出真正的 Linux 系统调用号
    return svc_0(real_num, a0, a1);    // 直接敲 Linux 内核大门（绕过 libc.so 防被 Hook）
}

// 2. 0x29bd64：手写版 time() 函数
long get_seed(long *out) {
    struct timeval tv;                 // 栈上 sp+8 准备一个结构体接收 {秒, 微秒}
    // 传入 0x192 (402)，进入 raw_syscall 减去 233 = 169！
    // 在 ARM64 Linux 系统调用表里，169 号正是 gettimeofday（获取当前时间）
    long ret = raw_syscall(402, &tv, NULL);
    long sec = (ret >= 0) ? tv.tv_sec : -1;
    if (out != NULL) *out = sec;
    return sec;                        // 把当前 Unix 秒级时间当作 srand() 的种子！
}
```
{% endtab %}
{% tab title="原始 ARM64 汇编（objdump）" %}
```asm
  ; --- 0x29bd64：取种子函数 ---
  29bd80: add   x1, sp, #0x8         ; 参数 1：&tv（栈上用来装时间的结构体地址）
  29bd84: mov   w0, #0x192           ; 参数 0：假调用号 402（0x192）
  29bd88: mov   x2, xzr              ; 参数 2：NULL
  29bd90: bl    0x29b20c             ; 调底层 syscall 包装器
  29bd94: ldr   x8, [sp, #0x8]       ; 取出 tv.tv_sec（当前 Unix 秒数）
  29bd98: cmp   x0, #0x0             ; 检查系统调用是否成功
  29bd9c: csinv x0, x8, xzr, ge      ; 成功返回秒数，失败返回 -1

  ; --- 0x29b20c：原始 syscall 包装器 ---
  29b20c: sub   x0, x0, #0xe9        ; 402 - 233 = 169（ARM64 __NR_gettimeofday）
  29b210: mov   x8, x0               ; ARM64 规定系统调用号放在 x8 寄存器
  29b214: mov   x0, x1               ; 其余参数依次前移一格
  29b218: mov   x1, x2
  ...
  29b22c: svc   #0                   ; 直接陷入 Linux 内核执行系统调用！
  29b23c: ret
```
{% endtab %}
{% endtabs %}

> **小白名词解释：什么是 `svc #0`（原始系统调用）？**
> 普通 App 想问手机“现在几点了”，通常是调用 `libc.so` 里的 `gettimeofday()`，但这很容易被我们用 Frida Hook 拦住。为了防拦截，安全库自己用 `svc #0` 指令**绕过 `libc.so`，直接敲 Linux 内核的大门**，还顺手把系统调用号 `169` 加上 `233` 写成 `402`，防止别人静态搜 `169`！

### 3. 结论

`0x29bd64` 就是手写版的 `time()`：通过 `svc #0` 执行 `169` 号系统调用 `gettimeofday`，拿当前 Unix 秒级时间给 `srand()` 播种。

---

## 二、第二关：单变量差分实验——4 次 `rand()` 分别喂给了谁？`X-Helios` 吃什么输入？

### 1. 现象与猜想

我们已经知道每次签名会调 4 次 `rand()`，现在把 `rand()` 的 4 次返回值当成 **4 个独立旋钮**，设计 8 组控制变量实验，在真机上一次跑完：
- **实验 A（逐个拨动 4 个 `rand()` 旋钮）**：
  - `R_0000`：`[0, 0, 0, 0]`（基准）
  - `R_1000`：`[0x11223344, 0, 0, 0]`（只改第 1 次 `rand`）
  - `R_0100`：`[0, 0x11223344, 0, 0]`（只改第 2 次 `rand`）
  - `R_0010`：`[0, 0, 0x11223344, 0]`（只改第 3 次 `rand`）
  - `R_0001`：`[0, 0, 0, 0x11223344]`（只改第 4 次 `rand`）
- **实验 B（锁死 `rand=[0,0,0,0]`，逐个拨动业务输入）**：
  - `IN_URL`：只把 URL 里的 `aid=8662` 改成 `aid=8663`
  - `IN_STUB`：只把 `x-ss-stub` 最后 1 位 `C` 改成 `D`
  - `IN_SEC`：休眠 1.1 秒后，用一模一样的 URL 和 `x-ss-stub` 再调一次（只让时间戳变化）

### 2. 验证：真机运行 `diff_helios.js` 并用 Python 对比

{% code title="diff_helios.js" lineNumbers="true" %}
```javascript
var randPtr = Module.findExportByName('libc.so', 'rand');
var active = false;
var randPlan = [0, 0, 0, 0];
var idx = 0;

Interceptor.attach(randPtr, {
  onEnter: function () {
    if (!active) return;
    this._i = idx++;
  },
  onLeave: function (retval) {
    if (!active) return;
    var v = (this._i < randPlan.length) ? randPlan[this._i] : 0;
    retval.replace(ptr(v)); // 按预设脚本精确喂入指定数值！
  }
});

Java.ready(function () {
  var NP = Java.use('com.bytedance.frameworks.baselib.network.http.NetworkParams');
  var HashMap = Java.use('java.util.HashMap');
  var ArrayList = Java.use('java.util.ArrayList');
  var Thread = Java.use('java.lang.Thread');

  var baseUrl = 'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?aid=8662';
  var baseStub = 'FDB18399E884AE58C1EB6EC352E2DB3C';

  function runCase(tag, plan, url, stub) {
    var m = HashMap.$new();
    var l = ArrayList.$new();
    l.add(stub);
    m.put('x-ss-stub', l);

    randPlan = plan;
    idx = 0;
    active = true;
    var out = NP.tryAddSecurityFactor(url, m);
    active = false;

    var o = {};
    var it = out.keySet().iterator();
    while (it.hasNext()) {
      var k = '' + it.next();
      o[k] = '' + out.get(k);
    }
    console.log('DIFF ' + JSON.stringify({ tag: tag, plan: plan, sig: o }));
  }

  // 实验 A：逐个拨动第 1、2、3、4 次 rand()
  runCase('R_0000', [0, 0, 0, 0], baseUrl, baseStub);
  runCase('R_1000', [0x11223344, 0, 0, 0], baseUrl, baseStub);
  runCase('R_0100', [0, 0x11223344, 0, 0], baseUrl, baseStub);
  runCase('R_0010', [0, 0, 0x11223344, 0], baseUrl, baseStub);
  runCase('R_0001', [0, 0, 0, 0x11223344], baseUrl, baseStub);

  // 实验 B：锁死 rand=[0,0,0,0]，逐个改变 URL / x-ss-stub / 时间
  runCase('IN_URL',  [0, 0, 0, 0], baseUrl.replace('8662', '8663'), baseStub);
  runCase('IN_STUB', [0, 0, 0, 0], baseUrl, 'FDB18399E884AE58C1EB6EC352E2DB3D');
  Thread.sleep(1100);
  runCase('IN_SEC',  [0, 0, 0, 0], baseUrl, baseStub);
});
```
{% endcode %}

真机采集全部 8 组落盘到 `diff_results.jsonl` 后，用 Python 逐字节对照，实测输出简直像开了透视挂：

```text
BASE (R_0000, K=1796482131) Helios = 00000000 | 46d34bf5e97de8e06da9518feb8143605f7b93cc0497d358bd932857c9621d52
BASE Medusa[20:28] = 00000001418a0008 | Medusa[-8:] = ffffffffffff0000

R_1000   K=1796482131 | Helios[0:4]=44332211 (头同=False) | Helios[4:36]同= 0/32 | Medusa[20:24]=00000001 | Medusa[-6:]=ffffffff0000
R_0100   K=1796482131 | Helios[0:4]=00000000 (头同=True ) | Helios[4:36]同=32/32 | Medusa[20:24]=00000001 | Medusa[-6:]=ffffffff0000
R_0010   K=1796482131 | Helios[0:4]=00000000 (头同=True ) | Helios[4:36]同=32/32 | Medusa[20:24]=44330001 | Medusa[-6:]=efcdfffe2211
R_0001   K=1796482131 | Helios[0:4]=00000000 (头同=True ) | Helios[4:36]同=32/32 | Medusa[20:24]=00000001 | Medusa[-6:]=ffffffff0000
IN_URL   K=1796482131 | Helios[0:4]=00000000 (头同=True ) | Helios[4:36]同= 0/32 | Medusa[20:24]=00000001 | Medusa[-6:]=ffffffff0000
IN_STUB  K=1796482131 | Helios[0:4]=00000000 (头同=True ) | Helios[4:36]同=32/32 | Medusa[20:24]=00000001 | Medusa[-6:]=ffffffff0000
IN_SEC   K=1796482133 | Helios[0:4]=00000000 (头同=True ) | Helios[4:36]同=16/32 | Medusa[20:24]=00000001 | Medusa[-6:]=ffffffff0000
```

**盯住上面最后一行 `IN_SEC` 里的 `Helios[4:36]同=16/32`！**
为什么改了时间戳后，32 个字节里**不多不少正好有一半（16 个字节）完全没变、另一半全变了？**

立刻用 Python 把 `R_0000` 和 `IN_SEC` 的 `X-Helios` 按 `[0:4]`、`[4:20]`、`[20:36]` 切成三段打印出来：

```text
R_0000 [0:4]   = 00000000
IN_SEC [0:4]   = 00000000                          same= True

R_0000 [4:20]  = 46d34bf5e97de8e06da9518feb814360
IN_SEC [4:20]  = 7715193b9b12e710d09e19bbc952b33b  same= False

R_0000 [20:36] = 5f7b93cc0497d358bd932857c9621d52
IN_SEC [20:36] = 5f7b93cc0497d358bd932857c9621d52  same= True
```

---

## 三、结论：8 组差分实验换来的三大硬核真相

没啃一行 OLLVM 混淆代码，只靠控制变量法，我们就把两个最核心的签名头切开了清晰的结构：

1. **精准查清了 `rand #1` 和 `rand #3` 的归属**：
   - **`rand #1` 专供 `X-Helios`**：传入 `0x11223344` 后，`Helios[0:4]` 直接明文变成小端序 `44 33 22 11`，且它同时参与后面 32 字节的加密；改 `rand #2 / #3 / #4` 对 `X-Helios` 零影响。
   - **`rand #3` 喂给了 `X-Medusa`**：传入 `0x11223344` 后，`Medusa[20:22]` 变成低 2 字节小端 `44 33`，最末尾 `Medusa[-2:]` 变成高 2 字节小端 `22 11`！
2. **彻底切开了 `X-Helios` 的 36 字节真实布局**：

| 字节区间 | 长度 | 实测依赖的输入 | 不依赖的输入 |
| --- | --- | --- | --- |
| `Helios[0:4]` | 4 字节 | 仅 `rand #1`（明文小端序） | URL、Body、时间 |
| `Helios[4:20]` | 16 字节 | `rand #1` + URL + **时间戳 `X-Khronos`** | POST Body (`x-ss-stub`) |
| `Helios[20:36]` | 16 字节 | `rand #1` + URL | **时间戳 `X-Khronos`**、POST Body (`x-ss-stub`) |

3. **顺便发现了一个关键业务事实**：
   - 第 4 篇消融实验证实了“换掉 POST Body 会验签失败”，而今天 `IN_STUB` 证实了 **`X-Helios` 根本不看 `x-ss-stub`（32/32 字节纹丝不动）**——这就反推出：**服务端校验 POST Body MD5 的重任，100% 落在 `X-Medusa` 身上！**

{% hint style="info" %}
**下一篇小目标**：看 `X-Helios` 那两块工整的 **16 字节 + 16 字节**（`16 字节 = 128 bit`，正是 AES-128 / 分组密码或 MD5 的标准块大小！），再加上 `libmetasec_ml.so` 里肯定藏着标准密码学算法（如 SHA-256 / AES / SM3）。下一篇我们就去 `libmetasec_ml.so` 的静态数据段里**扫描密码学特征常量表**，并结合真机或模拟执行，把藏在 `.so` 里的核心加密算法原形揪出来！
{% endhint %}
