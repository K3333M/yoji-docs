# 目录

* [逆向工坊](README.md)

## 红果短剧（com.phoenix.read）

* [01 侦察与初次抓包尝试：拿到陌生 App 第一步怎么搞](hongguo/01-overview.md)
* [02 反调试篇：突破 Frida 检测实现稳定注入](hongguo/02-anti-debug.md)
* [03 抓包篇：攻破 BoringSSL Pinning 拿到明文与接口](hongguo/03-packet-capture.md)
* [04 风控定位篇：用消融实验锁定 X-Medusa + X-Helios](hongguo/04-ablation.md)
* [05 Java 追踪篇：从 tryAddSecurityFactor 剥到唯一 native 入口](hongguo/05-native-entry.md)
* [06 Native 入口篇：从 ArtMethod 抠出 libmetasec_ml.so + 0x297890 真身](hongguo/06-native-so-entry.md)
* [07 黑盒解剖篇：真机批量采样，给六个签名头拍一张“字节 X 光片”](hongguo/07-header-anatomy.md)
* [08 随机源追踪篇：Hook libc rand() 锁死 X-Helios，顺藤摸瓜直抵 .so 内部](hongguo/08-rand-trace.md)
* [09 Helios 差分篇：锁死 rand() 做单变量差分，彻底切开 X-Helios 的 36 字节](hongguo/09-helios-diff.md)
