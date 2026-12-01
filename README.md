<div align="center">
<h1>ZhangSystemHook</h1>
<p>基于 libxposed API 102 的原生 Android 系统增强模块：无障碍防检测、音频路由修正、截图检测拦截与设备策略调整。</p>
<img src="https://img.shields.io/badge/platform-LSPosed%20libxposed%20102-orange" alt="LSPosed"><img src="https://img.shields.io/badge/Android-8.1%2B-3DDC84" alt="Android"><img src="https://img.shields.io/badge/minSdk-27-blue" alt="minSdk"><img src="https://img.shields.io/badge/Kotlin-JVM%2017-7F52FF" alt="Kotlin"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [工作原理](#工作原理)
- [API 参考](#api-参考)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

ZhangSystemHook 是一个**纯原生 libxposed API 102** 的系统增强模块。它在 `system_server`、Settings Provider、ColorOS 桌面以及被单独授权的目标应用中安装 Hook，提供五组彼此独立的能力：

1. **无障碍防检测** —— 让指定应用看不到系统中的无障碍服务、启用状态与相关事件。
2. **音频路由修正** —— 阻止第三方应用把系统切进通话模式，并修正扬声器 / 蓝牙 / 听筒与通话音量。
3. **截图检测拦截** —— Android 14+ 官方截图回调拦截，可选增强模式过滤媒体查询。
4. **设备策略与桌面** —— 放宽设备所有者前置检查，调整 ColorOS 最近任务应用锁规则。
5. **一体化设置界面** —— iOS 风格分组、深浅色、应用分类搜索、配置导入导出与功能自检。

模块已移除 YukiHookAPI、旧 `XposedBridge` API、KSP 入口与跨进程数据通道，配置走 libxposed Remote Preferences。

> [!WARNING]
> 模块会注入 `system_server` 并改变系统服务返回值。错误的名单配置可能导致目标应用异常、无障碍功能失效或系统不稳定。请只在你拥有并可恢复的设备上使用，并保留通过 Recovery 禁用模块的能力。

## 特性

| 功能组 | 能力 |
|---|---|
| 无障碍防检测 | 服务注册、服务列表、Settings/Provider、应用查询、监听器五类路径；用户白名单、系统黑白名单、系统组件保护 |
| 高性能模式 | 默认跳过节点与事件 Hook；关闭后按需安装扩展 Hook，重新开启后回调快速放行 |
| 音频 | 普通应用通话模式回落、通信设备路由、扬声器、蓝牙兼容、媒体与通话/SCO 音量同步、听筒状态处理 |
| 截图 | Android 14+ `onScreenCaptured` 拦截；增强模式过滤媒体查询与截图关键词 URI 观察者 |
| 设备策略 | `hasAccountsOnAnyUser`、设备所有者前置校验等 |
| ColorOS 桌面 | 最近任务应用锁数量、默认锁、有效性判断 |
| 设置界面 | 分组 UI、深色模式、总开关、框架状态、应用分类/搜索、桌面图标显隐、导入导出、功能测试 |

## 环境要求

| 项 | 值 |
|---|---|
| `minSdk` | 27（Android 8.1） |
| `targetSdk` | 35 |
| `compileSdk` | 37 |
| JVM Target | 17 |
| 构建链 | AGP 9.3.0、Gradle 9.5.0、AGP 内置 Kotlin |
| libxposed API / service | 102.0.0 |
| 模块元数据 | `minApiVersion=102`、`targetApiVersion=102`、`staticScope=false`、`exceptionMode=protective` |
| 推荐作用域 | `system`、`com.android.providers.settings`、`com.android.launcher` |
| 版本号 | 来自 `version.properties`，当前 `VERSION_CODE=21` → `1.2.1` |

> [!WARNING]
> 必须使用支持 **libxposed API 102** 的框架。仅支持传统 API 93 的旧版 LSPosed 无法加载本模块。API 102 中系统框架标识是 `system`，不是旧 API 的 `android`。

## 安装

<details>
<summary>展开：安装、作用域与重启</summary>

1. 安装 APK（`io.github.fairyxh.ZhangSystemHook`）。
2. 在 LSPosed / 支持 API 102 的框架中启用模块。
3. 确认推荐作用域：
   - **系统框架**（`system`）—— 无障碍核心拦截、音频、DPM、截图回调；
   - **设置存储**（`com.android.providers.settings`）—— Settings Provider 路径；
   - **ColorOS 桌面**（`com.android.launcher`）—— 最近任务应用锁功能。
4. **重启系统**加载新的核心 Hook。
5. 打开模块设置页，按需配置名单与功能开关。
6. 应用内扩展功能（扩展无障碍查询、增强截图）需要把目标应用**额外加入框架作用域**，并重启目标应用。

</details>

> [!WARNING]
> 安装或更新 APK 后必须重启系统才能加载新的系统侧 Hook。仅重启目标应用只能刷新应用内 Hook。发布通道：Xposed-Modules-Repo（`io.github.fairyxh.ZhangSystemHook`）。

## 快速开始

```powershell
# 构建 + 单测
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:assembleRelease --console=plain --no-daemon > build.log 2>&1
Get-Content build.log -Tail 80

# 产物
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/apk/release/app-release-unsigned.apk
```

若项目目录被同步软件监控，可把输出与缓存移出：

```powershell
.\gradlew.bat :app:assembleDebug --console=plain --no-daemon `
  --project-cache-dir D:/BuildCache/ZhangSystemHook `
  -PbuildOutputRoot=D:/BuildOutput/ZhangSystemHook > build.log 2>&1
Get-Content build.log -Tail 80
```

## 使用说明

### 名单语义（关键）

| 调用者 | 默认模式 | 系统白名单模式 |
|---|---|---|
| 普通用户应用 | 勾选 = 允许读取，未选 = 阻止 | 同左 |
| 系统 / 更新系统应用 | 勾选 = 阻止，未选 = 允许 | 勾选 = 允许，未选 = 阻止 |
| `android.` 系统组件 | 按系统黑名单 | `block_system=false` 时保护放行 |
| 模块自身 | 系统侧阻止（用于自检） | 系统侧阻止 |

- 共享 UID 的应用，必须其**所有包**都在允许集合内才放行。
- 增强截图复用同一份名单作为目标集合，但与无障碍名单是两个用途。
- 关闭总开关或无障碍开关时一律放行。

### 高性能模式

- 默认开启：只安装服务端与 Settings 路径的核心 Hook，跳过节点/事件级 Hook。
- 关闭后：按需安装 `ContentResolver.query`、`queryIntentServices`、`getPackageInfo`、`registerReceiver`、`AccessibilityNodeInfo`、`AccessibilityEvent` 等扩展 Hook。
- 重新开启后扩展 Hook 回调快速放行；要彻底移除已安装节点 Hook 需重启目标应用。

### 音频修正

- 普通应用请求 `IN_CALL` / `IN_COMMUNICATION` / `CALL_SCREENING` 时改为 `MODE_NORMAL`；
- 通信设备路由到听筒时替换为扬声器；
- 应用读写 `VOICE_CALL` / SCO 音量时映射到媒体流；
- 听筒连接状态被报告为不可用。

真实电话、蓝牙与 OEM 路由仍建议实机回归；媒体 0 会映射到通话流最低索引 1，不保证通信音频完全静音。

### 截图拦截

- **官方回调**：Android 14+ 拦截 `ActivityRecord.onScreenCaptured` / `reportScreenCaptured`，默认开启；
- **增强模式**：默认关闭；对作用域内目标应用包装媒体查询 Cursor，过滤含 `screenshot`、`截屏`、`截图`、`pictures/screenshots`、`dcim/screenshots` 的行；
- 不修改媒体数据库，不阻止截图生成或保存，不解除 `FLAG_SECURE`。

### 配置迁移与导入导出

- 首次启动会迁移模块自身旧偏好中的已知键；
- 框架未连接时本地保存待同步，连接后提交；
- 导入兼容旧版仅含 `_block_apps` 的 XML，新版导出同时包含功能开关。

## 工作原理

### 模块分布（实验性示意图）

```mermaid
graph TD
    A[HookEntry onModuleLoaded] --> B[绑定远程偏好]
    A --> C[onSystemServerStarting]
    A --> D[onPackageReady]
    C --> C1[AccessibilityHooker]
    C --> C2[AudioCommunicationModeHooker]
    C --> C3[ScreenCaptureDetectionHooker]
    C --> C4[DevicePolicyHooker]
    D --> D1[应用侧无障碍路径]
    D --> D2[增强截图]
    D --> D3[ColorOS 桌面 Hook]
```

### 注入方式

- 入口：`io.github.fairyxh.ZhangSystemHook.hook.HookEntry`，继承无参 `XposedModule`。
- 声明：`META-INF/xposed/java_init.list`。
- 作用域：`META-INF/xposed/scope.list` = `system`、`com.android.launcher`、`com.android.providers.settings`。
- `staticScope=false`：支持在设置页申请核心作用域与名单应用的动态作用域，是否通过由框架决定。

### 统一的返回值约定

`HookRuntime` 把回调映射到 `hook(method).intercept(chain)`：

| 操作 | 行为 |
|---|---|
| before 改写 `args` | `chain.proceed(newArgs)`，保留原返回 |
| before 设置 `result`（含 null） | 跳过原方法；after 仍可处理 |
| after 设置 `result` | 原方法已执行，仅替换返回值 |
| before 回调异常 | 以原参数放行 |
| after 回调异常 | 保留原返回，不重复原操作 |
| 原方法异常 | 直接传播，不重试 |
| 总开关关闭 | 直接 `chain.proceed()` |

方法表按 Class 缓存，同一回调类重复安装会去重，避免配置刷新重复挂钩，也避免无障碍与增强截图争用 `ContentResolver.query`。

### 权限与身份判定

- 系统与 Settings Provider 路径根据 **Binder UID** 解析调用者；
- 系统未完成启动、用户未解锁、身份不明或系统基础 UID 时**放行**；
- 启动状态检查间隔 5 秒，UID 分类缓存 60 秒、上限约 512 条；
- 应用内路径使用已捕获的 `Application Context` 与进程包名；
- 模块 APK **不额外注入自身**，无障碍自检走系统服务路径。

### 关键 Hook 点

| 组 | Hook 点 |
|---|---|
| 无障碍 | `AccessibilityManagerService.addClient`、服务列表方法、`ContentProvider.Transport.call`、`Settings.Secure.get*/get*ForUser`、应用内 `AccessibilityManager` |
| 音频 | `AudioService.setMode`、`setOriginalMode`、`onUpdateAudioMode`、`setModeInt`、`AudioSystem.setPhoneState`、`setCommunicationDevice*`、`setSpeakerphoneOn`、`adjust*Volume*`、`getStreamVolume`、`setStreamVolume*`、`setDeviceConnectionState*`、`getDevicesForAttributes` |
| 截图 | `ActivityRecord.onScreenCaptured` / `reportScreenCaptured`、`ContentResolver.registerContentObserver`、`ContentResolver.query` |
| DPM | `DevicePolicyManagerService.hasAccountsOnAnyUser`、`enforceCanSetDeviceOwnerLocked`、`checkDeviceOwnerProvisioningPreConditionLocked` |
| 桌面 | `AppLockModel.isExceededLockLimit`、`AppLockInfo.isAllowDefaultLock` / `isUseless` |

具体方法名与返回类型见 [`docs/HOOKS_AND_FEATURES.md`](docs/HOOKS_AND_FEATURES.md)。

### 音频日志与性能

音频路径的 43 处 info/debug 日志改为惰性表达式并限流；方法、字段与反射候选均缓存；延迟纠正执行前会再次核对开关、持有者与实际模式。

## API 参考

模块**不导出** Service、ContentProvider 或广播 Action。对外可见的只有配置键与 XML 导入导出格式。

### 配置键

| 键 | 类型 | 默认 | 作用 |
|---|---|---|---|
| `_enable_module` | boolean | — | 模块总开关 |
| `accessibility_hook_enable` | boolean | — | 无障碍 Hook 开关 |
| `high_performance_mode` | boolean | true | 高性能模式（跳过节点/事件 Hook） |
| `allow_client_method` | boolean | — | 对 `addClient` 单独放行 |
| `system_app_whitelist` | boolean | — | 系统应用改为白名单语义 |
| `block_system` | boolean | — | 是否拦截 `android.` 系统组件 |
| `_block_apps` | string set | — | 用户应用名单 |
| `show_notice` | boolean | — | 诊断与限流 Toast |
| `MothodMonitor_SW` | boolean | false | 方法监视器（键名拼写为项目原样） |
| `enable_android14_screenshot_blocker` | boolean | true | Android 14+ 截图回调拦截 |
| `enable_enhanced_screenshot_blocker` | boolean | false | 增强截图过滤 |
| `block_third_party_communication_mode` | boolean | false | 阻止第三方通话模式 |
| `dpm_enabled` | boolean | true | 设备策略调整 |
| `launcher_enabled` | boolean | true | ColorOS 桌面调整 |
| `extended_filter_enabled` | boolean | false | 高级广播/反射过滤 |

## 配置

- **存储**：本地偏好镜像 + libxposed Remote Preferences；离线编辑记录 pending keys，连接后同步。
- **优先级**：已存在的远程配置优先于无改动的旧镜像。
- **热路径**：`target` 侧只读远程偏好 + 强引用变更监听 + 内存快照，不轮询偏好、不重建名单集合。
- **导入导出**：XML，使用 `XmlSerializer` 转义；兼容旧版仅含 `_block_apps` 的文件。

> [!WARNING]
> 桌面图标显隐只操作 `.Home` activity-alias；隐藏后仍可从框架管理器打开设置。不要通过禁用主 Activity 来隐藏图标。

## 项目结构

```text
ZhangSystemHook/
├── app/src/main/
│   ├── java/io/github/fairyxh/ZhangSystemHook/
│   │   ├── core/          # HookRuntime、名单策略、反射缓存、音量映射
│   │   ├── hook/          # HookEntry 与各功能 Hooker
│   │   ├── data/          # 内存快照、远程偏好、迁移、XML
│   │   ├── application/   # 原生 Application、启动检查、限流提示
│   │   ├── ui/            # iOS 风格界面与应用列表
│   │   └── utils/tool/    # libxposed service 连接与动态作用域
│   ├── res/               # 界面资源（构建时过滤 .baiduyun.*）
│   └── resources/META-INF/xposed/
│       ├── java_init.list
│       ├── module.prop
│       └── scope.list
├── app/src/test/          # 名单、音量、配置快照、拦截链测试
├── docs/                  # Hook 说明、迁移记录、截图、发布说明
├── version.properties     # VERSION_CODE=21
└── build.gradle.kts
```

## 常见问题

**Q：框架里看不到模块 / 无法启用。**
确认框架支持 libxposed API 102。旧版 LSPosed（API 93）加载不了本模块。

**Q：作用域里没有「系统框架」选项。**
API 102 的标识是 `system`；部分管理器把它显示为 System Framework。不要勾选 `android` 代替。

**Q：无障碍拦截对某个应用无效。**
检查该应用是否在允许集合、是否与其他包共享 UID、是否需要加入框架作用域。系统未解锁或启动未完成时模块会放行。

**Q：关闭高性能模式后没有立即生效。**
扩展 Hook 在关闭高性能模式时安装；重新开启后回调放行。彻底移除节点 Hook 需重启目标应用。

**Q：截图拦截没生效。**
官方回调要求 Android 14+ 且系统侧 Hook 已加载（需重启系统）。增强模式还要求目标应用在作用域内，且只过滤媒体查询结果，不阻止截图本身。

**Q：音频修改影响了真实通话。**
音频路径按 UID 与模式判定，但真实电话、蓝牙与 OEM 路由仍可能有差异。请先在测试设备验证，必要时关闭 `block_third_party_communication_mode`。

**Q：构建通过但设备上没效果。**
构建成功不等同 ROM 适配成功。系统 Hook 的生效取决于安装签名、调用命中与设备行为，验收边界见 [`docs/API102_MIGRATION.md`](docs/API102_MIGRATION.md)。

## 贡献

- Hook 点变更必须同步更新 `docs/HOOKS_AND_FEATURES.md`；
- 新增功能必须提供独立开关，默认值不得改变既有行为；
- 名单与音量换算改动需补充 `app/src/test/` 下的单测；
- 不要提交 `build.log`、APK 产物或签名文件。

## 许可证

GPL-3.0（见 `LICENSE`）。

> 本项目修改系统服务行为，可能与厂商 ROM 的私有实现冲突。仅在自有设备与合法授权场景使用。
