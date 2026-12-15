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

## v1.0.2-fixed：修复官方原包两个致命 bug

装官方 v1.0.1 原包跑出 `ERROR: java.net.SocketException: socket failed: EPERM`，
37ms 就 FAIL —— 这次才真正进到利用链第一步，所以能定位到确切原因：

**① Manifest 漏了 `android.permission.INTERNET`**
Android 上 `untrusted_app` 域创建 socket 需要 INTERNET 权限，缺失时 `socket()`
被 SELinux 拦下直接 EPERM。`IpSecManager.openUdpEncapsulationSocket()` 与
`DatagramSocket()` 都过不去。对比三个正经上游全部声明了该权限：
- `mitschud/DirtyFrag`：`INTERNET` + `RECEIVE_BOOT_COMPLETED` + `WAKE_LOCK`
- `dugongzi/DirtyFragX`：同上 + `REQUEST_INSTALL_PACKAGES`
- `combeng6th/DirtyInit` 甚至写注释「INTERNET: only permission required for the
  exploit chain (IpSecManager + UDP loopback)」

而 V2301A 专属这份 Manifest 只声明了 `moe.shizuku.manager.permission.API_V23`。
本版补上 INTERNET，并在 `SocketException` 时打印精准诊断而不是只丢个堆栈。

**② 包名与 LKM/bootstrap 硬编码路径不一致**
`bootstrap.c` 写死：
```
KSUD_STAGE "/data/user_de/0/df.root/ksud"
PREFS_PATH "/data/user_de/0/df.root/shared_prefs/dfroot.xml"
```
预编译 `dfroot-android12-5.10.ko` 的 `call_usermodehelper` 也执行
`/data/user_de/0/df.root/bootstrap`。但原包 `applicationId` 是
`com.iqooneo8.dirtyfrag`，且 `stageBin` 用 CE context 的 `ctx.filesDir` 落到
`/data/user/0/.../files/` —— 即使修了 EPERM，LKM 加载成功后 bootstrap
也读不到 prefs（`/dev/dfme0`）、找不到 ksud，一样拿不到 root。

本版修正：
- `applicationId = "df.root"`（与全部上游及 LKM 硬编码一致）
- `stageBin` 用 `createDeviceProtectedStorageContext().filesDir.parentFile`
  → `/data/user_de/0/df.root/ksud` 与 `.../bootstrap`
- `dfroot` 偏好读写全部走 DE context，并显式写
  `soft_reboot=false` / `disable_modules=true`（对应上游 FAQ 的两个 escape hatch）
- `SocketException` 分支给出 DIAG 行

**注意**：包名变了属于新装，需先卸载官方 v1.0.1 原包；固定签名密钥不变。
