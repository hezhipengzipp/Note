# Note

Android、Flutter 及相关技术的学习笔记和面试知识点索引。

---

## 目录

### Android

| 分类 | 文档 |
|------|------|
| **核心机制** | [View 绘制流程与事件分发](study/Android/View绘制流程与事件分发详解.md) · [Handler 机制](study/Android/Handler机制详解.md) · [ActivityThread](study/Android/ActivityThread详解.md) · [ViewRootImpl 与 WindowManager](study/Android/ViewRootImpl与WindowManager详解.md) · [XML 布局加载流程](study/Android/XML布局加载流程详解.md) · [RecyclerView 四级缓存](study/Android/RecyclerView四级缓存详解.md) · [界面显示流程](study/Android/界面显示流程详解.md) |
| **Jetpack** | [Lifecycle](study/Android/jetpack/Lifecycle原理详解.md) · [LiveData](study/Android/jetpack/LiveData原理详解.md) · [ViewModel](study/Android/jetpack/ViewModel原理详解.md) · [WorkManager](study/Android/jetpack/WorkManager详解.md) |
| **跨进程通信** | [Binder 原理与 AIDL](study/Android/跨进程通信/Binder原理与AIDL详解.md) · [Messenger](study/Android/跨进程通信/Messenger详解.md) |
| **性能优化** | [内存优化](study/Android/性能优化/内存优化详解.md) · [卡顿检测](study/Android/性能优化/卡顿自动检测方案详解.md) · [启动耗时统计](study/Android/性能优化/启动耗时统计详解.md) · [布局优化](study/Android/性能优化/布局优化方案详解.md) · [GC 频繁导致卡顿](study/Android/性能优化/GC频繁导致卡顿详解.md) · [性能优化工具](study/Android/性能优化/性能优化工具详解.md) · [网络优化](study/Android/性能优化/网络优化详解.md) · [APM 平台搭建](study/Android/性能优化/APM平台搭建-上报数据点.md) · [Perfetto 使用指南](study/Android/性能优化/Perfetto使用指南.md) · [Perfetto 实战](study/Android/性能优化/Perfetto实战指南.md) · [AOP 实现方式](study/Android/性能优化/AOP实现方式详解.md) |
| **第三方库** | [OkHttp](study/Android/第三方库框架原理/OkHttp原理详解.md) · [Retrofit](study/Android/第三方库框架原理/Retrofit原理详解.md) · [Glide](study/Android/第三方库框架原理/Glide原理详解.md) · [LeakCanary](study/Android/第三方库框架原理/LeakCanary原理详解.md) |
| **IoT / 蓝牙** | [蓝牙 IoT 设备通信](study/Android/蓝牙IOT设备通信.md) · [MQTT 架构说明](study/Android/MQTT/MQTT架构说明.md) · [MQTT AndroidManifest 配置](study/Android/MQTT/AndroidManifest配置.md) |
| **相机开发** | [OpenGL ES 基础与渲染管线](study/Android/相机开发/OpenGL%20ES%20基础与渲染管线.md) · [Shader 编程与滤镜实现](study/Android/相机开发/Shader%20编程与相机滤镜实现.md) · [相机图像处理与性能优化](study/Android/相机开发/相机图像处理与性能优化.md) · [Surface 与 EGLSurface 关系](study/Android/相机开发/Surface%20与%20EGLSurface%20关系详解.md) · [摄像头跨进程共享方案](study/Android/摄像头跨进程共享方案.md) |
| **自动化构建** | [CI/CD 完全解析](study/Android/自动化构建/Android%20CI-CD%20完全解析.md) · [Fastlane 蒲公英自动发布](study/Android/自动化构建/Fastlane蒲公英自动发布配置.md) |

### Flutter

| 分类 | 文档 |
|------|------|
| **核心原理** | [三棵树原理与逻辑关系](study/flutter/三棵树原理与逻辑关系.md) · [三棵树面试深度解析](study/flutter/三棵树面试深度解析.md) · [单线程模型与 EventLoop](study/flutter/单线程模型与EventLoop.md) · [Dart 单线程与 Mutex](study/flutter/Dart单线程与Mutex锁.md) · [Future 原理](study/flutter/Future原理详解.md) · [Future 与 Completer 使用指南](study/flutter/Future_Completer使用指南.md) · [Stream 原理与使用详解](study/flutter/Stream原理与使用详解.md) · [IsolateNameServer 注册与查找](study/flutter/IsolateNameServer注册查找流程.md) · [PlatformChannel 底层原理](study/flutter/PlatformChannel底层原理.md) · [TaskRunner 工作原理](study/flutter/TaskRunner工作原理.md) · [Flutter 架构](study/flutter/flutter架构.md) · [Sliver 详解](study/flutter/Sliver详解.md) |
| **编译与模式** | [Debug / Release / Profile 模式对比](study/flutter/Debug与Release与Profile模式对比.md) · [JIT 与 AOT 编译对比](study/flutter/JIT与AOT编译对比.md) · [Dart VM 与 ART 的关系](study/flutter/DartVM与ART的关系.md) |
| **异步** | [IO 异步与 await 原理](study/flutter/IO异步与await原理.md) · [阻塞 IO 与非阻塞 IO](study/flutter/阻塞IO与非阻塞IO对比.md) · [Microtask 与 Isolate](study/flutter/异步场景选择-Microtask与Isolate.md) · [Dart 与 Kotlin 与 JS 异步对比](study/flutter/Dart与Kotlin与JS异步对比.md) · [Socket 与上下层通信](study/flutter/Socket与上下层通信机制.md) |
| **状态管理** | [Bloc 与 GetX 核心 API 速查](study/flutter/Flutter_Bloc与GetX核心API速查.md) · [Riverpod 使用与原理详解](study/flutter/Riverpod使用与原理详解.md) · [Riverpod、GetX 与 Bloc 底层原理对比](study/flutter/Riverpod与GetX与Bloc底层原理对比.md) |
| **第三方库** | [Provider 使用详解](study/flutter/第三方库框架原理/Provider使用详解.md) · [drift 使用详解](study/flutter/第三方库框架原理/drift使用详解.md) |
| **泛型** | [Dart 与 Java 与 Kotlin 泛型对比](study/flutter/Dart与Java与Kotlin泛型对比.md) |
| **工程** | [Mixin 使用与原理](study/flutter/Mixin使用与原理.md) · [part 与 import](study/flutter/part与import使用场景.md) · [扩展方法](study/flutter/扩展方法.md) · [屏幕适配方案](study/flutter/屏幕适配方案.md) · [混合开发方案](study/flutter/混合开发方案.md) · [原生与 Flutter 互相嵌入](study/flutter/原生与Flutter互相嵌入.md) · [多图下载并发设计](study/flutter/多图下载并发设计.md) · [固定并发数控制](study/flutter/并发请求控制-固定并发数.md) · [登录状态事件分发](study/flutter/一对多事件分发-登录状态同步.md) · [Flutter Plugin 使用详解](study/flutter/FlutterPlugin使用详解.md) · [Flutter FFI 入门与实践](study/flutter/Flutter%20FFI%20入门与实践.md) · [Melos 多包仓库实践](study/flutter/Melos多包仓库最佳实践方案.md) |
| **性能优化** | [性能优化总览](study/flutter/性能优化/Flutter性能优化总览.md) · [Widget 构建与重建优化](study/flutter/性能优化/Widget构建与重建优化.md) · [内存优化与泄漏排查](study/flutter/性能优化/内存优化与泄漏排查.md) · [列表性能优化](study/flutter/性能优化/列表性能优化.md) · [动画与渲染管线优化](study/flutter/性能优化/动画与渲染管线优化.md) · [图片加载与缓存优化](study/flutter/性能优化/图片加载与缓存优化.md) · [启动性能与包体积优化](study/flutter/性能优化/启动性能与包体积优化.md) · [DevTools 性能分析实战](study/flutter/性能优化/DevTools性能分析实战.md) |
| **故障排查** | [Flutter 白屏原因与排查](study/flutter/Flutter白屏原因与排查.md) |

### Framework

| 文档 |
|------|
| [SurfaceFlinger 详解](study/Framework/SurfaceFlinger详解.md) · [SurfaceFlinger 双缓冲与三缓冲](study/Framework/SurfaceFlinger双缓冲与三缓冲机制.md) · [PackageManagerService](study/Framework/PackageManagerService作用与逻辑.md) · [Zygote 与 AMS 为什么用 Socket](study/Framework/Zygote与AMS为什么用Socket通信.md) |

### Architecture

| 文档 |
|------|
| [Android / Flutter 架构分层](study/Architecture/Android_Flutter架构分层.md) · [MVP、MVVM 与 MVI 对比](study/Architecture/MVP与MVVM对比.md) · [Flutter 即时通讯 IM 架构设计](study/Architecture/Flutter即时通讯IM架构设计.md) · [Flutter IM 网络库设计](study/Architecture/Flutter-IM网络库设计.md) · [H5 活动页→App 延迟深度链接](study/Architecture/H5活动页到App内-延迟深度链接.md) |

### Java

| 分类 | 文档 |
|------|------|
| **集合** | [HashMap 原理](study/Java/HashMap原理详解.md) · [常用数据结构原理大全](study/Java/Java常用数据结构原理大全.md) |
| **并发** | [Java 锁原理](study/Java/Java锁原理.md) · [线程池](study/Java/线程池详解与最佳实践.md) · [大文件多线程下载与线程池设计](study/Java/大文件多线程下载与线程池设计.md) · [并发工具类](study/Java/并发工具类CountDownLatch_CyclicBarrier_Semaphore.md) · [NIO](study/Java/Java非阻塞IO%28NIO%29.md) |
| **JVM** | [JVM 内存模型与垃圾回收](study/Java/JVM内存模型与垃圾回收.md) |
| **泛型** | [Java 泛型详解](study/Java/Java泛型详解.md) |

### Kotlin

| 文档 |
|------|
| [Kotlin 泛型型变 (out/in)](study/kotlin/Kotlin泛型型变%28out与in%29.md) · [Kotlin 内联类](study/kotlin/Kotlin内联类.md) · [Kotlin 协程](study/kotlin/kotlin_协程.md) · [协程手动完成控制](study/kotlin/协程手动完成控制.md) |

### React

| 文档 |
|------|
| [React 面试题](study/React/React面试题.md) · [Webpack 与 Vite](study/React/Webpack与Vite.md) |

### 网络

| 文档 |
|------|
| [网络分层模型](study/网络/网络分层模型.md) · [TCP 与 HTTP 协议详解](study/网络/TCP与HTTP协议详解.md) · [HTTPS 证书验证与密钥交换](study/网络/HTTPS证书验证与密钥交换.md) · [RTSP 多客户端性能影响](study/网络/RTSP多客户端性能影响.md) |

### 设计模式

| 文档 |
|------|
| [单例模式](study/设计模式/单例模式详解.md) · [工厂方法模式](study/设计模式/工厂方法模式详解.md) · [代理模式](study/设计模式/代理模式详解.md) |

### 计算机基础

| 文档 |
|------|
| [计算机基本原理与组成](study/计算机/计算机基本原理与组成.md) |

### 算法

| 文档 |
|------|
| [Hot100 目录](study/Algorithm/Hot100/README.md) · [常见算法解题套路速记](study/Algorithm/常见算法解题套路速记.md) · [常见排序算法](study/Algorithm/常见排序算法.md) |

### WebRTC

| 文档 |
|------|
| [WebRTC 协商三阶段与 ICE 详解](WebRTC/WebRTC协商三阶段与ICE详解.md) · [Janus 协议与 SDK 技术难点](WebRTC/Janus协议与SDK技术难点.md) · [Janus handleId 详解](WebRTC/Janus_handleId详解.md) · [SSE 与 WebSocket 分工](WebRTC/SSE与WebSocket分工详解.md) · [信令服务器](WebRTC/信令服务器.md) · [信令通道架构说明](WebRTC/信令通道架构说明.md) · [视频通话详细流程图](WebRTC/视频通话详细流程图.md) · [码率/分辨率/帧率关系](WebRTC/码率、分辨率、帧率三者关系详解.md) · [专业术语解释](WebRTC/专业术语解释.md) · [简历关键词拆解](WebRTC/简历关键词逐个拆解.md) |

### SystemUI

| 文档 |
|------|
| [SystemUI 开发指南](SystemUi/Android_SystemUI_Development_Guide.md) · [SystemUI 概述](SystemUi/SystemUI.md) · [App 调用 SystemUI 快速入门](SystemUi/App_To_SystemUI_Quick_Start_Guide.md) · [StatusBar 模块](SystemUi/statusbar-module.md) · [NavigationBar 模块](SystemUi/m1-navigationbar-module.md) · [Notification 模块](SystemUi/notification-module.md) · [QS 模块](SystemUi/qs-module.md) · [下拉视图模块](SystemUi/pulldownview-module.md) · [项目指南](SystemUi/project-guide.md) · [SystemUI 与 Linux 开发手册](SystemUi/systemGit.md) |

### 面试速查

| 文档 |
|------|
| [面试指南](study/interview_guide.md) · [Android 综合](study/android.md) · [Framework 综合](study/framework.md) · [Java/Kotlin 综合](study/java_kotlin.md) · [Flutter 综合](study/flutter.md) · [综合](study/comprehensive.md) |

### 其他

| 文档 |
|------|
| [VPS 部署与配置速查](vps.md) |
