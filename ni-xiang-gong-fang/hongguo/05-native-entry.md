---
description: 纯小白 Java 层追踪教程：严格按「现象 → 猜想 → 验证 → 结论」，从真机提取 APK 到反汇编 DEX，再配合 rf7 真机反射探针，一步步剥开 178 个混淆类，锁定唯一 native 入口 ms.bd.c.k3.a 并证实 h5.a 是原生堆指针
icon: git-branch
---

# 05 Java 追踪篇：从 tryAddSecurityFactor 剥到唯一 native 入口

上一篇我们从抓包头 `X-SS-STUB` 顺藤摸瓜锁定了 `NetworkParams.tryAddSecurityFactor(url, headers)`，并用真机实测和消融实验证实了真正卡脖子的两个签名头就是它吐出来的 `X-Medusa` 和 `X-Helios`。

这一篇我们只定一个干净利落的小目标：**掀开 `tryAddSecurityFactor` 的盖子，沿着 Java 调用链一路往下剥，找到真正把请求交给底层 `.so` 算加密的那个唯一 `native` 入口，并搞清楚它到底传了哪些参数进去。**

> **小白名词解释：为什么一个 App 里既有 `.dex` 又有 `.so`？**
> - **Java 层（`.dex` 文件）**：App 绝大多数界面和业务逻辑用 Java/Kotlin 写成，打包进 APK 里的 `classes.dex`、`classes2.dex`……相对容易反汇编看懂。
> - **Native 层（`.so` 文件）**：用 C/C++ 编译出的机器码（像 Windows 下的 `.dll`），核心加密和风控（`libmetasec_ml.so`）通常藏在这里。
> - **JNI 与 `native` 方法**：Java 呼叫 C/C++ 的桥梁。只要在 Java 代码里看到某个方法带 **`native`** 关键字，就说明它自己不写实现，真正干活的代码在 `.so` 里。

```mermaid
flowchart LR
    A["NetworkParams.tryAddSecurityFactor<br/>(classes19.dex, 纯 Java)"] --> B["运行时回调对象<br/>ms.bd.c.g5 → ms.bd.c.h5<br/>(classes14.dex)"]
    B --> C["唯一 JNI 闸门<br/>ms.bd.c.k3.a (native)"]
    C --> D["底层动态库<br/>libmetasec_ml.so（第 6 篇）"]
```

---

## 一、第一关：`tryAddSecurityFactor` 藏在 24 个 DEX 里的哪一个？

### 1. 现象：拉出 APK 解压后，居然有 24 个 DEX，且 13 个都搜到了 `NetworkParams`

先把真机上当前安装的红果 `base.apk` 拉到电脑上，解压出里面的所有 `classes*.dex` 和 `libmetasec_ml.so`，然后搜一下 `NetworkParams` 在哪：

```bash
# 1. 查询红果 APK 在手机里的真实安装路径并拉回电脑
mkdir -p ch05 && cd ch05
APK_PATH=$(adb shell "pm path com.phoenix.read" | tr -d '\r' | sed 's/^package://')
adb pull "$APK_PATH" ./base.apk

# 2. 只解压出所有 .dex 和 arm64 的 libmetasec_ml.so
unzip -q -o base.apk 'classes*.dex' 'lib/arm64-v8a/libmetasec_ml.so' -d ./unpacked

# 3. 看看有多少个 dex，以及有几个 dex 里出现了 NetworkParams
ls unpacked/classes*.dex | wc -l
grep -al "Lcom/bytedance/frameworks/baselib/network/http/NetworkParams;" unpacked/classes*.dex | wc -l
```

真机实测输出：
```text
/data/app/~~.../com.phoenix.read-.../base.apk: 1 file pulled, 0 skipped. (145174497 bytes)
      24
      13
```

整个 APK 138 MB，拆出 **24 个 `classes*.dex`**，而直接用 `grep` 搜类名，竟然在 **13 个 dex** 里都搜到了！

### 2. 猜想

Android 大型 App 都会做 **MultiDex 分包**（把所有类拆散塞进多个 `classesN.dex`）：
1. 其他 12 个 dex 里只是**引用**了 `NetworkParams` 的名字，真正**定义**了 `tryAddSecurityFactor` 代码的只有一个 dex；
2. `tryAddSecurityFactor` 本身大概率只是个纯 Java 调度壳，真正算签名的代码藏在它运行时调用的另一个类里。

### 3. 验证

#### 静态验证：用 Android SDK 自带的 `dexdump` 精准锁定定义文件
不用安装任何第三方大工具，直接用 Android SDK `build-tools` 自带的 `dexdump` 扫描刚才命中的 13 个 dex，看哪一个真正包含 `Class descriptor : 'Lcom/bytedance/frameworks/baselib/network/http/NetworkParams;'`：

```bash
# 路径按本机 Android SDK 版本调整（这里使用 build-tools/36.0.0）
DEXDUMP=~/Library/Android/sdk/build-tools/36.0.0/dexdump

for f in $(grep -al "Lcom/bytedance/frameworks/baselib/network/http/NetworkParams;" unpacked/classes*.dex); do
  if "$DEXDUMP" "$f" | grep -q "Class descriptor  : 'Lcom/bytedance/frameworks/baselib/network/http/NetworkParams;'"; then
    echo "FOUND_DEF: $(basename "$f")"
  fi
done
```

实测输出：
```text
FOUND_DEF: classes19.dex
```

#### 动态验证：直接问真机里的红果 App，它运行时把活儿交给了谁？
静态看接口往往要顺着继承树翻半天，而我们已经有 `rf7` 了——直接写一段十几行的探针脚本，在真机运行态里用 **Java 反射（Reflection）**直接问两件事：
1. `tryAddSecurityFactor` 到底是不是 `native`？
2. `NetworkParams` 里和 `SecurityFactor` 相关的静态回调字段，此刻指向哪个真实对象？

> **小白名词解释：什么是“Java 反射”和 `setAccessible(true)`？**
> 正常写代码时，类里面标成 `private`（私有）的变量就像上了锁的抽屉，外面不让看。而 Java 的**反射机制**配合 `setAccessible(true)` 就像一把万能钥匙，能在程序运行时强行打开任意类的私有抽屉，把里面存的真实对象掏出来看个明白。

{% code title="probe_java_chain.js" lineNumbers="true" %}
```javascript
Java.ready(function () {
  var NP = Java.use('com.bytedance.frameworks.baselib.network.http.NetworkParams');
  var Mod = Java.use('java.lang.reflect.Modifier');

  // 1. 检查 tryAddSecurityFactor 是否带有 native 修饰符
  var methods = NP.class.getDeclaredMethods();
  for (var i = 0; i < methods.length; i++) {
    var m = methods[i];
    if ('' + m.getName() === 'tryAddSecurityFactor') {
      console.log('[METHOD] ' + m.toString() + ' | isNative=' + Mod.isNative(m.getModifiers()));
    }
  }

  // 2. 打印所有包含 SecurityFactor 的静态回调字段当前指向的实际类名
  var fields = NP.class.getDeclaredFields();
  for (var j = 0; j < fields.length; j++) {
    var f = fields[j];
    var name = '' + f.getName();
    if (name.indexOf('SecurityFactor') !== -1) {
      f.setAccessible(true);
      var val = f.get(null);
      console.log('[FIELD] ' + name + ' = ' + (val ? val.getClass().getName() : 'null'));
    }
  }
});
```
{% endcode %}

冷启动红果后推到手机用 `rf7` 执行：

```bash
adb shell "am force-stop com.phoenix.read && monkey -p com.phoenix.read -c android.intent.category.LAUNCHER 1" >/dev/null 2>&1
sleep 4
PID=$(adb shell "pidof -s com.phoenix.read" | tr -d '\r')
adb push probe_java_chain.js /data/local/tmp/probe_java_chain.js
(sleep 6; echo "exit") | adb shell "su -c '/data/local/tmp/rf7 --pid $PID -l /data/local/tmp/probe_java_chain.js'" 2>&1 | grep -E "METHOD|FIELD"
```

真机实测输出：
```text
 [agent] [JS] [METHOD] public static java.util.Map com.bytedance.frameworks.baselib.network.http.NetworkParams.tryAddSecurityFactor(java.lang.String,java.util.Map) | isNative=false
 [agent] [JS] [FIELD] sAddOecSecurityFactorProcessCallback = null
 [agent] [JS] [FIELD] sAddSecurityFactorProcessCallback = ms.bd.c.g5
```

### 4. 结论

- `NetworkParams` 定义在 **`classes19.dex`**；
- `tryAddSecurityFactor` 的 `isNative=false`，**是纯 Java 方法**；
- 运行时它依赖的回调对象就是 **`ms.bd.c.g5`**。

---

## 二、第二关：178 个混淆类里，藏着几个 `native` 入口？

### 1. 现象：顺藤摸瓜到 `classes14.dex`，发现 `ms/bd/c/` 包下密密麻麻塞了 178 个混淆类

沿用刚才的办法定位 `ms.bd.c.g5`，发现它定义在 **`classes14.dex`**，而且它所在的 `ms/bd/c/` 包底下全是用两三个字母加数字混淆命名的类（`g5`、`h5`、`k3`、`a3`……），足足有 **178 个类**，一个一个翻根本不现实。

### 2. 猜想

不管 Java 外壳把代码拆散混淆成几百个类，只要最终要进入 `libmetasec_ml.so` 算加密，就**必须**经过带 `NATIVE` 修饰符的 JNI 方法。只要把 `ms/bd/c/` 下所有带 `NATIVE` 标记的方法一网打尽，就能直接抓住咽喉！

### 3. 验证

用 `dexdump` 统计 `classes14.dex` 里 `Lms/bd/c/` 类的总数，并只筛选带 `NATIVE` 标记的方法：

```bash
# 1. 统计 ms/bd/c/ 包下的类数量
"$DEXDUMP" unpacked/classes14.dex | grep "Class descriptor  : 'Lms/bd/c/" | wc -l

# 2. 找出 ms/bd/c/ 包下所有带 NATIVE 标记的方法
"$DEXDUMP" unpacked/classes14.dex | awk '
  /Class descriptor/{cls=$0; in_ms=($0 ~ /Lms\/bd\/c\//)}
  in_ms && /NATIVE/{print cls; print prev; print $0}
  {prev=$0}
'
```

实测输出：
```text
     178
  Class descriptor  : 'Lms/bd/c/k3;'
      type          : '(IIJLjava/lang/String;Ljava/lang/Object;)Ljava/lang/Object;'
      access        : 0x0109 (PUBLIC STATIC NATIVE)
```

整整 178 个混淆类里，**全世界就只有这 1 个 `native` 方法**：`ms.bd.c.k3.a(int, int, long, String, Object)`！

接着我们用 `dexdump -d` 查看 `classes19.dex` 中 `tryAddSecurityFactor` 的实际字节码，亲眼确认它是怎么调用 `k3.a` 的（同样提供「Java 伪代码」与「原始反汇编」对照；这里的“编译器内联”是指编译器为了跑得快，把小函数 `g5` 里的代码直接复制粘贴进了调用它的 `tryAddSecurityFactor` 里面）：

```bash
"$DEXDUMP" -d unpacked/classes19.dex | awk '/tryAddSecurityFactor/{show=1} show{print; n++} n>160{exit}'
```

{% tabs sync="codeview" %}
{% tab title="Java 伪代码（小白直读）" %}
```java
// NetworkParams.tryAddSecurityFactor(String url, Map<String, List<String>> headers)
// （编译器已将 ms.bd.c.g5 的回调逻辑直接内联到这里）
public static Map tryAddSecurityFactor(String url, Map<String, List<String>> headers) {
    ms.bd.c.g5 cb = (ms.bd.c.g5) sAddSecurityFactorProcessCallback;
    if (cb == null || url == null || headers == null) return new HashMap();

    // 阶段 1：调用 k3.a(0x01000001, ...) 解密字符串，校验 URL 协议合法性
    String lowerUrl = url.toLowerCase();
    String s1 = (String) ms.bd.c.k3.a(0x01000001, 0, 0L, "3b346d", new byte[]{0x2a,0x74,0x54,0x50});
    if (!lowerUrl.contains(s1)) { /* 继续检查下一组加密字符串，都不含则抛异常 */ }

    // 阶段 2：把 Map<String, List<String>> 拉平成扁平的 [k1, v1, k2, v2, ...] 数组
    ArrayList<String> flat = new ArrayList<>();
    for (Map.Entry<String, List<String>> e : headers.entrySet()) {
        if (e.getKey() != null && e.getValue() != null && e.getValue().size() > 0) {
            flat.add(e.getKey());
            flat.add(e.getValue().get(0));
        }
    }
    String[] headerArr = flat.toArray(new String[0]);

    // 阶段 3：取出 g5.a (即 h5) 里的 long 字段 h5.a，调用唯一 native 入口算签名！
    long nativePtr = cb.a.a; // g5.a.a
    return (Map) ms.bd.c.k3.a(0x03000001, 0, nativePtr, url, headerArr);
}
```
{% endtab %}
{% tab title="原始反汇编（dexdump）" %}
```smali
0002: sget-object v1, NetworkParams.sAddSecurityFactorProcessCallback
0007: check-cast v1, Lms/bd/c/g5;
...
# 阶段 1：用命令码 0x01000001 调用 k3.a 解密 7 组混淆字符串（如 "3b346d"、"91824b"、"2a670a"）
001e: const v8, #01000001
0024: const-string v12, "3b346d"
0026: invoke-static/range {...}, Lms/bd/c/k3;.a:(IIJLjava/lang/String;Ljava/lang/Object;)Ljava/lang/Object;
002c: invoke-virtual {v3, v5}, Ljava/lang/String;.contains:(Ljava/lang/CharSequence;)Z
...
# 阶段 2：遍历 headers Map，把每个 (key, value.get(0)) 依次塞进 ArrayList，转成扁平 String[]
00e4: invoke-virtual {v5, v11}, Ljava/util/ArrayList;.add:(Ljava/lang/Object;)Z
00e7: invoke-virtual {v5, v10}, Ljava/util/ArrayList;.add:(Ljava/lang/Object;)Z
0108: invoke-virtual {v5, v2}, Ljava/util/ArrayList;.toArray:([Ljava/lang/Object;)[Ljava/lang/Object;
...
# 阶段 3：取出 g5.a (即 h5 对象) 里的 long 字段 h5.a，发起核心签名调用！
010f: const v2, #03000001
0113: iget-object v1, v1, Lms/bd/c/g5;.a:Lms/bd/c/h5;
0115: iget-wide v4, v1, Lms/bd/c/h5;.a:J
011c: invoke-static/range {v1..v6}, Lms/bd/c/k3;.a:(IIJLjava/lang/String;Ljava/lang/Object;)Ljava/lang/Object;
```
{% endtab %}
{% endtabs %}

同时顺手看一眼 `classes14.dex` 里的 `ms.bd.c.h5.finalize()`（Java 对象的“临终遗嘱”，对象被垃圾回收销毁前自动执行），还能发现它在销毁时调用了 `k3.a(0x03000002, 0, h5.a, null, null)` 和 `k3.a(0x06000002, 0, h5.a, null, null)`，随后把 `h5.a` 设为 `-1`。

### 4. 结论

Java 层整整 178 个 `ms.bd.c.*` 类没有任何加密算法，只是一个安检 + 打包外壳。所有底层操作全部汇聚到一个唯一入口 **`ms.bd.c.k3.a(cmd, b, ptr, str, extra)`**，靠第一个参数 `cmd` 区分功能：

| 命令码（`cmd`） | 调用位置 | 用途 |
| --- | --- | --- |
| `0x01000001` | `tryAddSecurityFactor`（7 处） | 字符串解密（用于校验 URL 协议等） |
| `0x03000001` | `tryAddSecurityFactor` 核心处 | **主签名计算（生成 6 个签名头）** |
| `0x03000002` / `0x06000002` | `ms.bd.c.h5.finalize()` | 销毁释放底层上下文资源 |

---

## 三、第三关：传给 `k3.a` 的神秘长整数 `h5.a` 到底是什么？

### 1. 现象：真机读出 `h5.a = 497803750672`，它像时间戳又不像时间戳

上面核心调用 `k3.a(0x03000001, 0, h5.a, url, String[] headers)` 的 5 个参数里，前两个是常量，后两个是 `url` 和 `headers`，唯独第三个 `long` 类型的 `h5.a` 摸不清底细。

我们写一段脚本推到真机，把运行时 `g5.a.a`（即 `h5.a`）的真实值打出来，同时顺手传一个非法 URL 测试一下上面的 URL 校验分支：

{% code title="probe_h5.js" lineNumbers="true" %}
```javascript
Java.ready(function () {
  var NP = Java.use('com.bytedance.frameworks.baselib.network.http.NetworkParams');
  var HashMap = Java.use('java.util.HashMap');

  // 沿着 NetworkParams -> g5 -> h5 -> long a 一路读出真实值
  var f = NP.class.getDeclaredField('sAddSecurityFactorProcessCallback');
  f.setAccessible(true);
  var g5 = f.get(null);
  var h5Field = g5.getClass().getDeclaredField('a');
  h5Field.setAccessible(true);
  var h5 = h5Field.get(g5);
  var aField = h5.getClass().getDeclaredField('a');
  aField.setAccessible(true);
  console.log('[H5.a] ' + aField.get(h5));

  // 故意传一个不带 http/https 的非法 URL，验证前面的校验逻辑
  try {
    NP.tryAddSecurityFactor('bad_url_without_scheme', HashMap.$new());
  } catch (e) {
    console.log('[EX1] ' + e);
  }
});
```
{% endcode %}

真机实测输出：
```text
 [agent] [JS] [H5.a] 497803750672
 [agent] [JS] [EX1] InternalError: Java._invokeStaticMethod: exception in com.bytedance.frameworks.baselib.network.http.NetworkParams.tryAddSecurityFactor(...)
```

### 2. 猜想

看到 12 位数字 `497803750672`，很容易直觉猜成“毫秒时间戳”。但算一下账：2026 年的毫秒时间戳是 13 位（`1796...`），4978 亿毫秒折合 1985 年，完全对不上！

再结合刚才在 `h5.finalize()` 里看到的现象——**对象被垃圾回收时，会把 `h5.a` 传给 `k3.a` 释放，然后把 `h5.a` 改成 `-1`**——这在 Android JNI 开发中是教科书级的固定套路：**`h5.a` 根本不是时间戳，而是 C++ 在底层内存堆上 `new` 出来的上下文对象指针（`nativePtr`）！**

> **小白名词解释：为什么 Java 要用 `long` 存 C++ 指针？**
> Java 对象归虚拟机管，C++ 在底层创建的对象放在系统的原生堆内存（Android 16 默认用 `scudo` 分配器管理）里。Java 没法直接捏着一个 C++ 对象，只能用一个 64 位整数（`long`）记下它在内存里的“门牌号”，每次调 `.so` 时把这个门牌号递回去，C++ 就能立刻找到它。

### 3. 验证

把 `497803750672` 转成十六进制，再直接去查真机红果进程的内存地图 `/proc/$PID/maps`，看这个地址是不是真落在进程的内存空间里：

```bash
PID=$(adb shell "pidof -s com.phoenix.read" | tr -d '\r')
python3 -c 'print(hex(497803750672))'
adb shell "su -c 'cat /proc/$PID/maps'" | awk '$1 ~ /^73e/' | head -n 5
```

真机实测输出：
```text
0x73e76a6d10
73e761f000-73e765f000 rw-p 00000000 00:00 0  [anon:scudo:primary]
73e765f000-73e7e5f000 rw-p 00000000 00:00 0  [anon:scudo:primary]
73e7e5f000-73f761e000 ---p 00000000 00:00 0  [anon:scudo:primary_reserve]
```

**严丝合缝！** `0x73e76a6d10` 精准落在 `73e765f000 ~ 73e7e5f000` 这块可读写（`rw-p`）的 **`[anon:scudo:primary]`**（Android 原生 C/C++ 内存堆）里！

### 4. 结论

到此，Java 层已经被彻底剥了个精光，没有任何黑箱：
1. `NetworkParams.tryAddSecurityFactor` 只是纯 Java 外壳，校验 URL 合法性后，把 `Map` 请求头拉平成 `[k1, v1, k2, v2, ...]` 的 `String[]`；
2. 178 个 `ms.bd.c.*` 混淆类里**只有一个 `native` 入口**：`ms.bd.c.k3.a(0x03000001, 0, h5.a, url, String[] headers)`；
3. 第三个参数 `h5.a` 是指向 Android 原生 `scudo` 堆的 **C++ 上下文指针**（本次运行实测为 `0x73e76a6d10`），并非时间戳。

{% hint style="info" %}
**下一篇小目标**：Java 层已经追到尽头，下一篇我们正式跨过 JNI 桥梁，进入 `libmetasec_ml.so`——先给它做个静态体检，再在运行态直接抠出 `ms.bd.c.k3.a` 对应的 `.so` 精确函数地址与汇编入口！
{% endhint %}
