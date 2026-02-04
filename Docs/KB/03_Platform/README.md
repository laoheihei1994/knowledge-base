# 03_Platform - 平台适配

## 📋 目录说明

本目录专注于 Unity 跨平台开发的适配经验，记录 Android、iOS、微信小游戏等不同平台的特性差异、适配方案和注意事项。

---

## 📚 核心文档

### [平台差异对比矩阵](./platform_matrix.md)
系统对比各平台在文件系统、网络、线程、编译方式、资源加载、SDK 集成等方面的差异，是平台适配的速查手册。

---

## 📝 建议文档清单

### 通用适配文档
- [ ] `platform_detection.md` - 平台识别与条件编译
  - UNITY_ANDROID / UNITY_IOS 等宏定义
  - 运行时平台检测
  - 条件编译最佳实践

- [ ] `native_plugin.md` - 原生插件开发
  - Android 原生插件（Java/Kotlin）
  - iOS 原生插件（Objective-C/Swift）
  - Unity 与原生代码交互

- [ ] `third_party_sdk.md` - 第三方 SDK 集成
  - SDK 集成流程
  - 多平台 SDK 管理
  - SDK 冲突解决

### 平台特定目录

#### [Android 平台](./Android/README.md)
- 权限管理
- AndroidManifest 配置
- Gradle 构建配置
- 多渠道打包
- 特定机型适配

#### [iOS 平台](./iOS/README.md)
- Info.plist 配置
- 证书与描述文件
- Xcode 项目配置
- App Store 提交
- iOS 版本适配

#### [微信小游戏](./WeChatMiniGame/README.md)
- 微信小游戏环境限制
- WX SDK 集成
- 开放域与关系链
- 分包加载
- 微信审核要点

---

## ✍️ 文档模板

```markdown
# [平台名称] - [功能点] 适配指南

| 项目 | 说明 |
|------|------|
| **适用 Unity 版本** | Unity 2021.3 LTS 及以上 |
| **更新时间** | YYYY-MM-DD |
| **作者** | 作者姓名 |
| **标签** | #平台适配 #Android / #iOS / #微信小游戏 |
| **适用平台** | Android / iOS / 微信小游戏 |

## 平台特性
说明该平台在此功能点上的特殊性

## 适配要点
关键适配步骤

### 要点1
说明与代码示例

### 要点2
说明与代码示例

## 代码示例

\`\`\`csharp
// 示例代码
#if UNITY_ANDROID
    // Android 特定代码
#elif UNITY_IOS
    // iOS 特定代码
#endif
\`\`\`

## 测试验证
- 测试步骤
- 验证要点

## 已知问题
- 问题1及解决方案
- 问题2及解决方案

## 参考资料
- [官方文档](url)
```

---

## 🔗 相关目录

- [← 架构设计](../02_Architecture/README.md)
- [返回知识库首页](../README.md)
- [运行时 →](../04_Runtime/README.md)

---

**最后更新：2026-02-04**
