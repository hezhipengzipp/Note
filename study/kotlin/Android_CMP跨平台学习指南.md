# Android CMP（Compose Multiplatform）跨平台学习指南

如果你已经具备 **Android + Jetpack Compose** 基础，学习 **CMP（Compose Multiplatform）** 的性价比非常高——CMP 的 UI API 与 Jetpack Compose 几乎一致，核心学习成本不在“怎么画 UI”，而在于 **多平台代码隔离、生态库替换，以及与 iOS 原生的互操作**。

---

## 一、先厘清概念：KMP 与 CMP 的关系

- **KMP（Kotlin Multiplatform）**：跨平台共享**业务逻辑层**（网络、缓存、State/ViewModel 等），UI 仍可各自原生（Android 用 Jetpack Compose，iOS 用 SwiftUI）。
- **CMP（Compose Multiplatform）**：在 KMP 基础上，把 **UI 层** 也用 Compose 跨端共享。
  - **Android / iOS / Desktop（Windows、macOS、Linux）**：均已达到生产可用（Stable）。
  - **Web（基于 Kotlin/Wasm）**：处于 Beta 阶段。

---

## 二、五阶段学习路线

### 阶段 1：补齐前置基础（约 1 周，已有基础可快速过一遍）

1. **Jetpack Compose 深度理解**
   - 状态提升（State Hoisting）、重组（Recomposition）作用域。
   - Side Effects（`LaunchedEffect`、`DisposableEffect`、`rememberCoroutineScope` 等）。
   - Material 3 主题与布局适配。
2. **纯 Kotlin 思维**
   - 熟练使用 Coroutines、Flow，以及 `kotlinx.*` 系列。
   - 戒掉在公共代码里依赖 JVM API（如 `java.io`、`java.time`、`SimpleDateFormat`、`Thread`）的习惯。
3. **Gradle Kotlin DSL**
   - 看懂 `build.gradle.kts` 和 `libs.versions.toml`（Version Catalog），多平台项目非常依赖它来管理各端依赖。

---

### 阶段 2：理解 KMP 项目结构与平台隔离（约 1 周）

1. **用官方脚手架建第一个项目**
   - 打开 [Kotlin Multiplatform Wizard](https://kmp.jetbrains.com/)，勾选 Android + iOS（如果没有 Mac，可先勾 Android + Desktop 练手，UI 跑在桌面上秒开调试）。
2. **掌握 Source Sets 目录结构**
   - `commonMain`：所有端共享的代码（绝大多数业务逻辑和 Compose UI 写在这里）。
   - `androidMain` / `iosMain` / `desktopMain` / `wasmJsMain`：各平台专属实现。
   - 层级共享目录（如 `appleMain`）。
3. **掌握两种原生能力桥接方式**
   - **`expect / actual`**：适合轻量级平台差异（如获取设备信息、日志、UUID、系统时间）。
   - **接口抽象 + 依赖注入（更推荐）**：在 `commonMain` 定义 `interface`（如扫码、支付、蓝牙、定位），各端实现后通过 DI 注入，比到处写 `expect/actual` 更易测试和维护。

---

### 阶段 3：掌握 CMP 核心框架能力（约 1–2 周）

1. **多平台资源管理（Compose Resources）**
   - 不再使用 Android 的 `R.drawable` / `R.string`。
   - 学习使用 `composeResources/` 目录放置图片、字体、多语言 `strings.xml` 和原始文件，通过生成的 `Res.drawable.*`、`Res.string.*` 配合 `painterResource` / `stringResource` 在 `commonMain` 中统一调用。
2. **跨平台生命周期与导航**
   - 使用官方的多平台 `androidx.lifecycle`（`ViewModel`、`viewModelScope`、`collectAsStateWithLifecycle`）。
   - 学习多平台 `Navigation Compose` 进行页面路由与传参（也可以调研社区常用的 Decompose / Voyager）。
3. **提升调试效率**
   - 在 `commonMain` 中使用 `@Preview` 预览。
   - 使用 **Compose Hot Reload**（配合 Desktop target 实现改代码实时热重载，大幅缩短 UI 调试反馈时间）。

---

### 阶段 4：替换日常开发的“跨平台生态库”（约 2 周）

Android 常用库（Retrofit、Gson、Hilt、Glide）绑定了 JVM/Android 机制，在 `commonMain` 里**不能直接用**，需要切换成以下主流 KMP/CMP 生态：

| 能力 | 原生 Android 常用 | CMP 推荐替代方案 |
| :--- | :--- | :--- |
| **网络请求** | Retrofit + OkHttp | **Ktor Client** |
| **JSON 序列化** | Gson / Moshi | **kotlinx.serialization** |
| **依赖注入** | Hilt / Dagger | **Koin** 或 kotlin-inject |
| **图片加载** | Glide / Coil 2 | **Coil 3**（支持 KMP，配合 Ktor） |
| **本地数据库** | Room（旧版） | **Room（KMP 版）** 或 **SQLDelight** |
| **KV 存储** | SharedPreferences / DataStore | **DataStore（KMP 版）** 或 `multiplatform-settings` |
| **日期时间** | `java.time` / `SimpleDateFormat` | **kotlinx-datetime** |
| **日志** | Logcat / Timber | **Kermit** 或 **Napier** |
| **权限/文件等** | Android SDK | `moko-permissions` / `FileKit` 等社区库 |

---

### 阶段 5：深入原生互操作与双端体验打磨（进阶）

当跨端页面开始嵌入真实原生工程时，重点攻克以下问题：

1. **iOS 互操作（核心难点）**
   - **SwiftUI / UIKit 里嵌 Compose**：学习 `ComposeUIViewController` 和自适应尺寸（Content-based sizing），把 CMP 作为局部页面或组件嵌入现有 iOS App。
   - **Compose 里嵌原生 iOS 控件**：学习 `UIKitView` / `UIKitViewController`，用于接入地图、WebView、播放器、相机等重原生控件。
   - **Swift 调用体验优化**：了解 Kotlin/Native 导出到 Objective-C/Swift 时的类型限制，以及如何用 **SKIE** 等工具改善密封类、Flow、挂起函数在 Swift 中的调用体验。
2. **Android 互操作**
   - `AndroidView` 嵌入原生 View、Context 获取（通过启动初始化或 DI 注入 Application Context）、系统权限与回调处理。
3. **双端体验细节**
   - `WindowInsets`（刘海屏、状态栏、底部安全区、软键盘遮挡）。
   - 导航差异（iOS 边缘右滑返回手势 vs Android 预测性返回手势）。
   - 字体渲染与屏幕密度适配。

---

## 三、推荐实战路径

1. **练手项目（全 CMP 实现）**
   - 做一个包含 **列表请求 + 详情页 + 本地缓存 + 夜间模式/多语言** 的小型 App（如天气、记账、RSS 阅读器、GitHub 客户端）。
   - 把 `Ktor + kotlinx.serialization + Coil 3 + Room/DataStore + Koin + Navigation` 完整串一遍。
2. **真实业务模拟（混合集成）**
   - 新建一个原生 Android + 原生 iOS（SwiftUI）壳工程，把 CMP 编译成共享模块嵌入进去，练习：
     - 从原生页面跳转到 CMP 页面，再从 CMP 跳回原生页。
     - 原生端向 CMP 传递登录态 Token 与埋点回调。

---

## 四、Android 开发者最容易踩的坑

- **不要“先写完 Android 几个月再跑 iOS”**：尽早在 Mac 上用模拟器或真机同时验证 iOS，能及时发现 JVM 依赖污染、UI 安全区错位或手势冲突。
- **过度使用 `expect / actual`**：能用面向接口 + 依赖注入解决的业务逻辑不要全写成 `expect / actual`，否则代码耦合高且难以单测。
- **iOS 调试门槛**：编译 iOS 必须有 macOS 和 Xcode；当 Kotlin/Native 在 iOS 崩溃时，需要学会看 Xcode 的调用栈并排查内存/线程问题。
- **谨慎对待重原生模块**：视频播放、WebView、地图、推送、蓝牙等能力不要强求在 Compose 里重写，直接交给原生通过桥接封装。

---

## 五、官方学习入口

- **官方总文档**：[Compose Multiplatform 官方文档（kotlinlang.org）](https://kotlinlang.org/docs/compose-multiplatform.html)
- **项目生成器**：[Kotlin Multiplatform Wizard](https://kmp.jetbrains.com/)
- **官方示例**：在 GitHub 上查看 `JetBrains/compose-multiplatform` 仓库下的示例工程，以及 JetBrains 官方提供的 KMP Samples。
