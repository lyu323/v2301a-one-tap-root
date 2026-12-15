# V2301A 一键临时 Root（全新仓库）

目标只有一个：在 **iQOO Neo8 / V2301A / PD2301**（内核
`5.10.246-gki-g8c3d0d7851ff`，Android 16 / OriginOS 6）上，给出一个**完整可构建、
装上就能跑**的一键临时 Root APK。

## 与之前「整合壳」的根本区别

之前把各项目的 `.so` 当 shell 命令 `./xxx.so`，并依赖无线调试 / Shizuku / ADB 配对；
日志里的 `TLSV1_ALERT_CERTIFICATE_REQUIRED`、`ECONNREFUSED`、
`TLS exporter 不可用` 全都是**通道错误被当成载荷输出**，载荷根本没在设备上执行。

本工程直接用上游 `mcxiaochenn/iqooNeo8-V2301A-DirtyFrag` 的完整 Gradle 工程：
- App 以自身 UID 通过 `IpSecManager` 建立 AES-CBC ESP transform；
- CMake 从 `exp.c` / `libcxx.S` / `elf_parser.c` 编译出 `libdfroot.so`，装进
  `nativeLibraryDir`，由 `DirtyFragRunner.kt` 用 `ProcessBuilder` 直接执行；
- 全程**不需要 ADB 权限、无线调试配对、Shizuku、Stellar、电脑或已有 root**；
- bootstrap 从 `/data/user_de/0/df.root/` 读 ksud，因此要求先装一个自带
  `libksud.so` 的 SU 管理器（KernelSU / KernelSU Next / SukiSU / APatch / BakaSU）。

## 使用

1. 装一个带 `libksud.so` 的 root 管理器（本机 KernelSU 已装）；
2. 安装 `apk/V2301A一键临时Root.apk`；
3. 打开，在「ROOT 管理器」里选中 KernelSU；
4. 点「一键越狱」，等日志出现 `KernelSU module loaded`，再去管理器授权；
5. 若之前跑过一次导致 `/dev/df` 已存在，**先重启手机再跑一次**（上游互斥机制）。

## 构建

CI（`.github/workflows/build-apk.yml`）在 push 时自动：装 JDK21 / Android SDK 37 /
NDK 28 / CMake 3.22 → `./gradlew :app:assembleDebug` → 用仓库内固定密钥
`signing/release.jks` 重签 → 把成品提交回 `apk/` 目录。签名固定，可覆盖升级。

本地复现：JDK 21、Android SDK 37、`ndk;28.2.13676358`、`cmake;3.22.1`，
`cd app && echo "sdk.dir=$ANDROID_HOME" > local.properties && ./gradlew :app:assembleDebug`。

## 来源与许可

- 上游工程：`mcxiaochenn/iqooNeo8-V2301A-DirtyFrag`（V2301A 一键 App）
- 利用链：`mitschud/DirtyFrag`（GPL-2.0-only）、`diabl0w/DFRoot`
- UI：`Yunnijian/OnePlus16-Jailbreak`（MIT）、COUI
- 参考：`lsposed/lspromise`、`polygraphene/DFReroot`、`combeng6th/DirtyInit`、
  `nemoiwkryang/pd2301-dirtyfrag-root`、`fynks/awesome-temporary-root`
- 设备端 ko：官方 `dfroot-android12-5.10.ko`（14,120B，vermagic 与本机匹配）

整体按 GPL-2.0-only 分发；仅用于自有设备研究与 root 管理。
