# 平台差异对比矩阵

| 项目 | 说明 |
|------|------|
| **适用 Unity 版本** | Unity 2021.3 LTS 及以上 |
| **更新时间** | 2026-02-04 |
| **作者** | System |
| **标签** | #平台适配 #对比矩阵 |
| **适用平台** | Android / iOS / 微信小游戏 |

---

## 📋 概述

本文档以表格形式系统对比 Android、iOS、微信小游戏三大平台在各技术维度的差异与注意事项，帮助开发者快速了解平台特性，制定适配策略。

---

## 🗂️ 文件系统

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **存储路径** | `Application.persistentDataPath`<br/>对应 `/data/data/{package}/files`<br/>外部存储需申请权限 | `Application.persistentDataPath`<br/>对应 `Documents/` 目录<br/>受沙盒限制 | 本地存储 API：`wx.getFileSystemManager()`<br/>用户目录：`wx.env.USER_DATA_PATH` |
| **权限要求** | Android 10+ Scoped Storage<br/>需 `READ_EXTERNAL_STORAGE`<br/>`WRITE_EXTERNAL_STORAGE` | 沙盒机制，无需额外权限 | 无需权限，但有存储容量限制 |
| **存储容量** | 取决于设备空间 | 取决于设备空间 | 单个小游戏不超过 200MB<br/>超出需清理 |
| **文件访问** | 支持直接文件路径访问 | 支持直接文件路径访问 | 仅支持异步文件 API<br/>不支持同步 I/O |
| **特殊注意** | Android 11+ 分区存储限制<br/>目录访问框架（SAF） | iCloud 自动备份<br/>Documents 目录会同步 | 首包限制 4MB<br/>需分包策略 |

---

## 🌐 网络

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **HTTP/HTTPS** | 完全支持<br/>UnityWebRequest 可用 | 完全支持<br/>iOS 9+ 强制 HTTPS（ATS） | 仅支持 HTTPS<br/>需配置域名白名单 |
| **WebSocket** | 完全支持 | 完全支持 | 支持，通过 `wx.connectSocket()` |
| **证书验证** | 可自定义证书验证 | 可自定义证书验证<br/>ATS 可配置例外 | 必须使用合法证书<br/>无法自定义验证 |
| **下载管理** | 支持后台下载 | 支持后台下载（NSURLSession） | `wx.downloadFile()`<br/>有并发限制（最多 10 个） |
| **网络状态** | `Application.internetReachability` | `Application.internetReachability` | `wx.getNetworkType()`<br/>`wx.onNetworkStatusChange()` |
| **特殊注意** | 需 `INTERNET` 权限 | ATS 配置（Info.plist） | 域名需在小程序后台配置<br/>不支持 IP 直连 |

---

## 🧵 线程与多线程

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **线程模型** | 支持多线程<br/>`System.Threading` | 支持多线程<br/>`System.Threading` | **不支持多线程**<br/>单线程 JavaScript 环境 |
| **异步操作** | `async/await` 完全支持 | `async/await` 完全支持 | 仅主线程，需用回调/Promise |
| **协程** | Coroutine 完全支持 | Coroutine 完全支持 | Coroutine 支持，但受单线程限制 |
| **后台任务** | 支持后台 Service | 后台任务受限（Background Modes） | **不支持后台执行**<br/>小游戏挂起后暂停 |
| **特殊注意** | 注意线程安全<br/>UI 操作需在主线程 | 后台模式需申请能力<br/>有时间限制 | 所有操作在主线程<br/>避免长时间同步操作 |

---

## 🔧 编译与 AOT/IL2CPP

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **脚本后端** | Mono / IL2CPP 可选 | **仅 IL2CPP**<br/>（iOS 不支持 JIT） | WebGL 编译为 WASM/JS |
| **编译方式** | IL2CPP：AOT 编译<br/>生成 C++ 代码 | IL2CPP：AOT 编译<br/>生成 C++ 代码 | WebGL 转 WebAssembly<br/>或 asm.js |
| **反射限制** | IL2CPP 下反射受限<br/>需 link.xml 配置 | IL2CPP 下反射受限<br/>需 link.xml 配置 | 反射基本不可用<br/>避免使用反射 |
| **代码裁剪** | Managed Stripping Level 可配置 | Managed Stripping Level 可配置<br/>需保留必要代码 | 代码裁剪严格<br/>包体优化关键 |
| **特殊注意** | ProGuard / R8 混淆<br/>可能影响反射 | Bitcode 可选（已逐步废弃）<br/>注意 Strip Engine Code | 首包 4MB 限制<br/>代码分包策略 |

---

## 📦 资源加载

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **AssetBundle** | 完全支持<br/>可从本地或网络加载 | 完全支持<br/>可从本地或网络加载 | 支持，但受包体限制<br/>建议 CDN 加载 |
| **Addressables** | 完全支持 | 完全支持 | 支持，需配置远程加载 |
| **Resources** | 支持，但不推荐 | 支持，但不推荐 | 支持，但增加首包大小 |
| **StreamingAssets** | 支持，只读 | 支持，只读 | 支持，计入首包大小 |
| **缓存策略** | 本地缓存无限制 | 本地缓存无限制 | 缓存有限制（200MB）<br/>需管理缓存生命周期 |
| **特殊注意** | 动态下载无限制 | 动态下载无限制 | 分包加载策略<br/>预下载机制 |

---

## 💳 支付与 SDK 集成

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **支付方式** | 支付宝、微信支付、Google Play 内购等<br/>第三方 SDK 集成 | Apple IAP（内购）<br/>必须使用 IAP 购买虚拟商品 | 微信支付<br/>`wx.requestMidasPayment()` |
| **SDK 集成** | 多种第三方 SDK<br/>通过 .aar / .jar 集成 | 多种第三方 SDK<br/>通过 Framework 集成 | 仅限微信官方 SDK<br/>JS API 调用 |
| **支付限制** | 无特殊限制 | 虚拟商品必须 IAP<br/>30% 平台抽成 | 虚拟商品使用 Midas<br/>平台抽成 |
| **第三方登录** | QQ、微信、微博等<br/>集成对应 SDK | Apple Sign In（强制要求）<br/>其他第三方可选 | 微信登录<br/>`wx.login()` |
| **特殊注意** | 多渠道 SDK 管理<br/>版本冲突处理 | App Store 审核严格<br/>IAP 强制使用 | 支付需小游戏资质<br/>审核严格 |

---

## 🎯 性能与优化

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **GPU** | Mali、Adreno、PowerVR 等<br/>设备碎片化严重 | Apple GPU（Metal）<br/>性能统一且优秀 | WebGL 1.0/2.0<br/>性能受浏览器限制 |
| **内存** | 设备差异大<br/>低端机 2GB 以下常见 | 相对充裕<br/>但有内存警告机制 | **严格限制**<br/>Android 500MB<br/>iOS 800MB |
| **启动速度** | 冷启动较慢<br/>可优化 | 冷启动较快 | 首次加载受首包限制<br/>需优化资源加载 |
| **性能工具** | Unity Profiler<br/>Android Profiler<br/>Snapdragon Profiler | Unity Profiler<br/>Xcode Instruments<br/>Metal Debugger | 微信开发者工具<br/>远程调试<br/>性能面板 |
| **特殊注意** | 低端机适配<br/>多分辨率适配 | 注意内存峰值<br/>避免内存警告 | 严格控制内存<br/>避免复杂场景 |

---

## 🐞 调试与日志

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **真机调试** | USB 调试<br/>ADB 连接 | USB 调试<br/>Xcode 连接 | 微信开发者工具<br/>真机预览 + 远程调试 |
| **日志查看** | `adb logcat`<br/>Unity 日志输出 | Xcode Console<br/>Device Logs | 微信开发者工具 Console<br/>`wx.getLogManager()` |
| **Crash 收集** | 第三方 SDK（Bugly、Firebase）<br/>NDK Crash 需特殊处理 | 第三方 SDK（Bugly、Firebase）<br/>Xcode Crash 报告 | 微信后台错误日志<br/>限定时间窗口 |
| **性能监控** | Unity Profiler<br/>自定义埋点 | Unity Profiler<br/>自定义埋点 | 微信性能监控 API<br/>`wx.reportPerformance()` |
| **特殊注意** | 混淆后堆栈需还原 | 需保留 dSYM 文件还原堆栈 | 日志保留时间有限<br/>及时获取 |

---

## ⚠️ 审核与发布

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **审核平台** | Google Play、国内应用市场<br/>（华为、小米、OPPO 等） | App Store | 微信小游戏平台 |
| **审核周期** | Google Play：数小时<br/>国内市场：1-3 天 | 1-3 天<br/>加急审核可申请 | 1-7 天 |
| **审核要点** | 权限使用说明<br/>隐私政策<br/>内容合规 | 隐私政策、IAP、功能完整性<br/>禁止热更新代码 | 内容合规<br/>资质齐全<br/>功能完整 |
| **版本更新** | 强制更新需用户确认 | 强制更新需用户确认<br/>不能绕过 App Store | 可静默更新<br/>版本管理灵活 |
| **特殊注意** | 多渠道版本管理 | TestFlight 测试<br/>审核驳回常见 | 首次提审需完整资质<br/>类目选择准确 |

---

## 🔐 安全与隐私

| 维度 | Android | iOS | 微信小游戏 |
|------|---------|-----|-----------|
| **隐私政策** | Android 11+ 强制隐私说明 | iOS 14+ ATT（App Tracking Transparency）<br/>隐私营养标签 | 需在小游戏设置中配置<br/>用户隐私保护指引 |
| **权限申请** | 运行时权限<br/>需弹窗说明 | 权限描述（Info.plist）<br/>首次使用时申请 | 无需传统权限<br/>但需用户授权（如地理位置） |
| **数据加密** | 支持 Keystore 存储密钥 | 支持 Keychain 存储密钥 | 本地存储建议加密<br/>敏感数据后端存储 |
| **代码混淆** | ProGuard / R8 | 不支持代码混淆<br/>IL2CPP 提供一定保护 | 代码混淆有限<br/>WASM 一定程度保护 |
| **特殊注意** | Root 检测<br/>防二次打包 | 越狱检测 | 防篡改相对简单<br/>依赖微信环境 |

---

## 📊 待补充项目

以下内容将在后续版本中补充：

- [ ] 推送通知对比
- [ ] 地理位置服务对比
- [ ] 相机与相册访问对比
- [ ] 社交分享对比
- [ ] 广告 SDK 集成对比
- [ ] 多语言与本地化对比
- [ ] 无障碍功能支持对比

---

## 🔗 相关文档

- [Android 平台适配](./Android/README.md)
- [iOS 平台适配](./iOS/README.md)
- [微信小游戏适配](./WeChatMiniGame/README.md)
- [返回平台适配首页](./README.md)
- [返回知识库首页](../README.md)

---

## 📝 更新日志

| 版本 | 日期 | 更新内容 | 作者 |
|------|------|---------|------|
| 1.0 | 2026-02-04 | 初始版本，包含 10 个维度对比 | System |

---

**提示：** 本文档会持续更新，如发现遗漏或错误，欢迎提交 PR 或 Issue！
