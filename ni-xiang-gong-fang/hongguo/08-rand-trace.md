---
description: 纯小白随机源追踪教程：Hook libc.so 的 rand() 发现每次签名固定调用 4 次，把返回值强行锁死成 0 后 X-Helios 瞬间 36/36 字节完全定身，再顺着 returnAddress 动静态双重锁定 libmetasec_ml.so + 0x295e88 随机源封装函数
icon: dice-5
---

# 08 随机源追踪篇：Hook `libc rand()` 锁死 `X-Helios`，顺藤摸瓜直抵 `.so` 内部

上一篇我们在**同一秒、完全相同的 URL 和 Body** 下连采 3 次签名，发现 `X-Helios`（0/36 相同）和 `X-Medusa` 后段（仅 7~11/900 相同）每次都在剧烈变化——实锤了 `libmetasec_ml.so` 内部一定调用了随机数。

这一篇的小目标非常明确：**不硬读 60 万条汇编，直接去拦截第 6 篇体检看到的系统库函数 `libc.so → rand()`，一方面用“锁死随机数返回 0”的实验看清到底哪些头依赖它，另一方面顺着 `rand()` 的返回地址直接空降 `libmetasec_ml.so` 内部代码！**

---

## 一、第一关：拦截 `libc.so` 的 `rand()`，并做“锁死成 0”定身实验

### 1. 现象与猜想

第 6 篇用 `objdump -T` 体检 `libmetasec_ml.so` 时，导入表里明明白白列着 `rand`、`srand`、`time`（来自 Android 系统 C 标准库 `libc.so`）。

**猜想**：如果签名头里的变化真的全靠 `rand()`，那么只要我们在调用 `tryAddSecurityFactor` 期间，用 `rf7` 拦住 `libc.so` 的 `rand()` 并**把它的返回值强行改成固定值 `0`（`retval.replace(ptr(0))`）**，在同一秒内连调两次签名，受它控制的签名头应该会瞬间被“施了定身术”——**前后两次输出一字不差！**

### 2. 验证：真机运行 `trace_rand.js`

编写 `trace_rand.js`，在同一次注入里连续跑三组对照：
1. `NORMAL_1`：正常放行 `rand()`，看看 1 次签名到底调用了几次 `rand()`；
2. `LOCK0_A`、`LOCK0_B`：同一秒内把 `rand()` 返回值全部强改成 `0`，连调 2 次！

{% code title="trace_rand.js" lineNumbers="true" %}
```javascript
var randPtr = Module.findExportByName('libc.so', 'rand');
console.log('[RAND_PTR] ' + randPtr);

var active = false;    // 开关：只在调用签名期间记录，避免被 App 其他线程干扰
var lockZero = false;  // 开关：是否把 rand() 返回值强行锁死成 0
var callIdx = 0;

Interceptor.attach(randPtr, {
  onEnter: function () {
    if (!active) return;
    callIdx++;
    this._idx = callIdx;
  },
  onLeave: function (retval) {
    if (!active) return;
    var orig = '' + retval;
    if (lockZero) {
      retval.replace(ptr(0)); // 强行把随机数改成 0！
    }
    console.log('[RAND #' + this._idx + '] ret=' + orig + (lockZero ? ' -> 0' : ''));
  }
});

Java.ready(function () {
  var NP = Java.use('com.bytedance.frameworks.baselib.network.http.NetworkParams');
  var HashMap = Java.use('java.util.HashMap');
  var ArrayList = Java.use('java.util.ArrayList');
  var url = 'https://api5-normal-sinfonlineb.fqnovel.com/novel/player/multi_video_model/v1/?aid=8662';

  function callSign(tag, shouldLock) {
    var m = HashMap.$new();
    var l = ArrayList.$new();
    l.add('FDB18399E884AE58C1EB6EC352E2DB3C');
    m.put('x-ss-stub', l);

    callIdx = 0;
    lockZero = shouldLock;
    active = true;
    var out = NP.tryAddSecurityFactor(url, m);
    active = false;
    lockZero = false;

    var o = {};
    var it = out.keySet().iterator();
    while (it.hasNext()) {
      var k = '' + it.next();
      o[k] = '' + out.get(k);
    }
    console.log('[SIGN_OUT ' + tag + '] ' + JSON.stringify(o));
  }

  callSign('NORMAL_1', false); // 正常放行
  callSign('LOCK0_A', true);   // 锁死 rand() -> 0，第 1 次
  callSign('LOCK0_B', true);   // 锁死 rand() -> 0，第 2 次
});
```
{% endcode %}

冷启动红果后推到真机运行，实测输出如下：

```text
 [agent] [JS] [RAND_PTR] 0x758769cab0
 # 1. NORMAL_1（正常放行）：恰好调用 4 次 rand()
 [agent] [JS] [RAND #1] ret=0x36030af1
 [agent] [JS] [RAND #2] ret=0x3ba2964a
 [agent] [JS] [RAND #3] ret=0x3704bdb7
 [agent] [JS] [RAND #4] ret=0x497bd13

 # 2. LOCK0_A（强改返回 0）：依然恰好调用 4 次 rand()
 [agent] [JS] [RAND #1] ret=0x211031f7 -> 0
 [agent] [JS] [RAND #2] ret=0x37c8b160 -> 0
 [agent] [JS] [RAND #3] ret=0x36f462b -> 0
 [agent] [JS] [RAND #4] ret=0xca7ab27 -> 0

 # 3. LOCK0_B（强改返回 0）：同样恰好调用 4 次 rand()
 [agent] [JS] [RAND #1] ret=0x13ef759c -> 0
 [agent] [JS] [RAND #2] ret=0x148fc2cb -> 0
 [agent] [JS] [RAND #3] ret=0x63b04fb2 -> 0
 [agent] [JS] [RAND #4] ret=0x36030af1 -> 0
```

接着把 `LOCK0_A` 和 `LOCK0_B` 吐出的 6 个签名头并排逐字节比对（同一秒 `X-Khronos = 1796481560`）：

```text
=== LOCK0_A vs LOCK0_B 逐头对比 (K=1796481560) ===
  X-Khronos : 一致=True
  X-Argus   : 一致=True
  X-Ladon   : 一致=False
  X-Gorgon  : 一致=False
  X-Helios  : 一致=True  | 同字节=36/36 | len=36B/36B | hex[:12]=0000000031280c4b7fb3ff61
  X-Medusa  : 一致=False | 同字节=34/903 | len=903B/907B
```

**亲眼见证奇迹的两个细节**：
1. **`X-Helios` 彻底定身！**
   - `LOCK0_A`：`AAAAADEoDEt/s/9hiouiCMdQIEBfe5PMBJfTWL2TKFfJYh1S`
   - `LOCK0_B`：`AAAAADEoDEt/s/9hiouiCMdQIEBfe5PMBJfTWL2TKFfJYh1S`
   上一篇同秒同输入还是 `0/36` 字节相同，锁死 `rand() -> 0` 后瞬间变成 **`36/36` 一字不差**！而且它的前 4 个字节直接变成了 **`00 00 00 00`**（Base64 开头变成 `AAAAA`）——说明 `X-Helios` 的前 4 字节里直接塞了 `rand()` 生成的随机数！
2. **`X-Medusa` 部分定身、部分仍在变**：
   - 锁死 `rand() -> 0` 后，`X-Medusa` 紧跟在前 20 字节之后的 `[20..23]` 也跟着固定变成了 `00 00 00 01`（Base64 里出现 `AAAAB`），末尾甚至露出了大片 `0xff`（`//////////`）；
   - 但主体依然不同（`34/903` 字节相同），且 `X-Gorgon`、`X-Ladon` 也依然不同——这说明它们在 `rand()` 之外，还混入了**第二个动态源**（比如更精细的毫秒/微秒时间或另一套随机数）。

### 3. 结论

1. 每次调用签名，内部不多不少**固定消耗 4 次 `libc.so` 的 `rand()`**；
2. **`X-Helios` 的全部随机性 100% 来自 `libc.so` 的 `rand()`**；
3. `X-Medusa`、`X-Gorgon`、`X-Ladon` 既受 `rand()` 影响，又存在其他动态因子。

---

## 二、第二关：顺着 `this.returnAddress` 反查调用点，精准空降 `.so` 内部

### 1. 现象与猜想

既然确定每次签名都会调 4 次 `libc.so` 的 `rand()`，那**是谁调用的它？**
还记得第 6 篇科普过的 ARM64 返回地址寄存器 `x30` 吗？在 `rf7` 的 `Interceptor.attach` 里，直接读取 **`this.returnAddress`** 就能拿到 `rand()` 执行完准备返回的那一行代码地址！再减去 `libmetasec_ml.so` 的基址，就能一秒锁定它在 `.so` 里的精确文件偏移！

### 2. 验证：真机动态抓取 + 静态 `objdump` 双重印证

#### 动态：真机打印 4 次 `rand()` 的 `this.returnAddress`
在 `onEnter` 里加一行 `console.log('[RAND_RET #' + idx + '] retAddr=' + this.returnAddress);`，推到真机运行（本次进程 `PID=1505`，查 `/proc/1505/maps` 得 `libmetasec_ml.so` 基址 `BASE=0x7149eca000`）：

```text
PID=1505 BASE=0x7149eca000
 [agent] [JS] [RAND_RET #1] retAddr=486574259896
 [agent] [JS] [RAND_RET #2] retAddr=486574259896
 [agent] [JS] [RAND_RET #3] retAddr=486574259896
 [agent] [JS] [RAND_RET #4] retAddr=486574259896
```

4 次调用的返回地址竟然**全都是同一个数字 `486574259896`**！用 Python 转十六进制并减掉基址：

```bash
python3 -c 'print("retAddr =", hex(486574259896), "offset =", hex(486574259896 - 0x7149eca000))'
# 输出：retAddr = 0x714a15feb8 offset = 0x295eb8
```

#### 静态：用 `objdump` 反查全库谁在调用 `rand@plt`
> **小白名词解释：什么是 `rand@plt`？**
> `libmetasec_ml.so` 自己没写 `rand()` 的代码，它要借用系统库 `libc.so` 里的 `rand()`。为了方便跳转，编译器会在 `.so` 的 `.plt` 区域放一张“电话转接台（PLT 桩）”，代码里只要调用 `bl <rand@plt>`，转接台就会自动把电话接给系统里的 `libc.so → rand()`。

用 `objdump` 查出 `rand@plt` 的地址，并扫一遍整个 `.text` 段看看哪些地方在调它：

```bash
SO=unpacked/lib/arm64-v8a/libmetasec_ml.so
RAND_PLT=$(objdump -d --section=.plt "$SO" | grep "<rand@plt>:" | awk '{print $1}' | sed 's/^0*//')
echo "RAND_PLT=0x$RAND_PLT"
objdump -d --section=.text "$SO" | grep -E "bl\s+0x$RAND_PLT"
```

本机实测输出：
```text
RAND_PLT=0x3c0820
  195e2c: 9408aa7d     bl 0x3c0820 <rand@plt>
  1c9ee8: 9407da4e     bl 0x3c0820 <rand@plt>
  24fca0: 9405c2e0     bl 0x3c0820 <rand@plt>
  295eb4: 9404aa5b     bl 0x3c0820 <rand@plt>
```

**动静态严丝合缝！** 全库 60 万条指令里只有 4 处调 `rand@plt`，而第 4 处 **`0x295eb4: bl 0x3c0820 <rand@plt>`** 的下一条返回指令（`0x295eb4 + 4`）不多不少，**正是真机抓到的 `0x295eb8`**！

---

## 三、第三关：反汇编 `0x295e88`，竟撞见一个毫无混淆的清晰函数！

用 `objdump` 反汇编 `0x295eb4` 所在的完整函数（`0x295e88 ~ 0x295f04`）：

```bash
objdump -d --start-address=0x295e88 --stop-address=0x295f08 unpacked/lib/arm64-v8a/libmetasec_ml.so
```

{% tabs sync="codeview" %}
{% tab title="C 语言伪代码（小白直读）" %}
```c
// libmetasec_ml.so @ 0x295e88（几乎零混淆！）
// 全局标志位存在 0x460b10，用来记录“是不是已经播过随机种子”
static bool seeded = false;

int get_random() {
    if (!seeded) {                           // 0x295eac ~ 0x295eb0：还没播过种？
        if (__cxa_guard_acquire(&seeded)) {  // 0x295ee0：加锁，防止多线程同时重复播种
            unsigned int seed = get_seed();  // 0x295eec：调用 0x29bd64 获取初始种子
            srand(seed);                     // 0x295ef0：给 libc.so 的 rand() 播种！
            __cxa_guard_release(&seeded);    // 0x295efc：标记已播种并释放锁
        }
    }
    return rand();                           // 0x295eb4：直接返回 libc.so 的 rand()！
}
```
{% endtab %}
{% tab title="原始 ARM64 汇编（objdump）" %}
```asm
  ; 函数入口：0x295e88
  295ea4: adrp  x8, 0x460000
  295ea8: add   x8, x8, #0xb10         ; x8 = 全局标志位地址 0x460b10
  295eac: ldarb w8, [x8]               ; 原子读取：是否已经播过种？
  295eb0: tbz   w8, #0x0, 0x295ed8     ; 如果没播过种（bit0 == 0），跳去 0x295ed8 播种

  ; --- 已播种快路径：直接调用 rand() ---
  295eb4: bl    0x3c0820 <rand@plt>    ; 调用 libc.so 的 rand()！返回地址 = 0x295eb8
  ...
  295ed4: ret

  ; --- 首次播种慢路径（双检锁单例） ---
  295ed8: adrp  x0, 0x460000
  295edc: add   x0, x0, #0xb10
  295ee0: bl    0x3a4e14               ; __cxa_guard_acquire（线程安全加锁）
  295ee4: cbz   w0, 0x295eb4           ; 如果别的线程已经播好了，直接回去调 rand()
  295ee8: mov   x0, sp
  295eec: bl    0x29bd64               ; 获取随机种子！
  295ef0: bl    0x3c0840 <srand@plt>   ; 调用 libc.so 的 srand(seed) 播种
  295ef4: adrp  x0, 0x460000
  295ef8: add   x0, x0, #0xb10
  295efc: bl    0x3a4f6c               ; __cxa_guard_release（解锁并标为已播种）
  295f00: b     0x295eb4               ; 回到 0x295eb4 正式调 rand()
```
{% endtab %}
{% endtabs %}

### 结论

这一篇我们没啃一行复杂混淆，就用“Hook + 定身实验 + 返回地址反查”拿下了三大战果：
1. 实锤每次签名固定调用 **4 次 `libc.so → rand()`**，且 **`X-Helios` 的全部随机性 100% 由它控制**（锁死 `rand() -> 0` 后 `X-Helios` 瞬间 `36/36` 完全一致，前 4 字节清零）；
2. 动静态双重定位到 `libmetasec_ml.so` 内部无混淆的随机源封装函数 **`0x295e88`**（首次通过 `0x29bd64` 取种子并调 `srand()`，之后直调 `rand()`）；
3. 同时发现了新线索：锁死 `rand() -> 0` 后 `X-Medusa` 后段、`X-Gorgon`、`X-Ladon` 依然在变——说明它们背后还有**第二套动态输入**！

{% hint style="info" %}
**下一篇小目标**：沿着这一篇留下的两个精准线索继续往下挖——① 顺着 `0x295e88` 里的 `0x29bd64` 看清种子是从哪来的；② 既然锁死 `rand() -> 0` 能让 `X-Helios` 彻底定身，我们就用控制变量法测出 `X-Helios` 里的 36 个字节分别和 URL、Body、时间戳、4 次 `rand()` 之间是什么关系！
{% endhint %}
