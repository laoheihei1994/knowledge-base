# 07_BuildAndCI - 构建与 CI/CD

## 📋 目录说明

本目录记录项目的打包流程、自动化构建、持续集成/持续部署（CI/CD）以及版本管理相关内容。

---

## 📝 建议文档清单

### 必备文档
- [ ] `build_process.md` - 打包流程
  - Unity Build Settings 配置
  - Player Settings 配置
  - BuildPipeline API 使用
  - 自定义打包脚本

- [ ] `multi_platform_build.md` - 多平台打包
  - Android 打包配置
  - iOS 打包配置
  - 微信小游戏打包配置
  - 平台切换自动化

- [ ] `ci_cd_setup.md` - CI/CD 配置
  - Jenkins / GitLab CI / GitHub Actions
  - 自动化构建流程
  - 构建触发条件
  - 构建产物管理

- [ ] `version_management.md` - 版本管理
  - 版本号规范（语义化版本）
  - Build Number 管理
  - Git 分支策略
  - Release Note 生成

### 推荐文档
- [ ] `multi_channel_packaging.md` - 多渠道打包
  - Android 多渠道配置
  - 渠道参数注入
  - 自动化渠道打包
  - 渠道统计

- [ ] `build_optimization.md` - 构建优化
  - 增量构建
  - 缓存策略
  - 并行构建
  - 构建时间优化

- [ ] `code_signing.md` - 代码签名
  - Android Keystore 管理
  - iOS 证书管理
  - 签名自动化
  - 密钥安全管理

- [ ] `asset_bundle_build.md` - AssetBundle 打包
  - AssetBundle 构建流程
  - 依赖管理
  - 增量更新策略
  - 版本兼容性

- [ ] `build_troubleshooting.md` - 构建问题排查
  - 常见构建错误
  - 编译错误排查
  - 链接错误排查
  - 平台特定问题

---

## ✍️ 文档模板

```markdown
# [构建主题]

| 项目 | 说明 |
|------|------|
| **适用 Unity 版本** | Unity 2021.3 LTS 及以上 |
| **更新时间** | YYYY-MM-DD |
| **作者** | 作者姓名 |
| **标签** | #构建 #CI/CD #自动化 |
| **适用平台** | Android / iOS / 微信小游戏 / 全平台 |

## 目标
说明要解决的问题或实现的功能

## 前置条件
- 条件1
- 条件2

## 实施步骤

### 步骤1
详细说明

### 步骤2
详细说明

## 配置示例

\`\`\`csharp
// C# 代码示例
\`\`\`

\`\`\`yaml
# CI 配置示例
\`\`\`

## 验证
如何验证配置正确

## 常见问题
### 问题1
解决方案

## 相关脚本/工具
- 脚本路径或工具链接

## 参考资料
- [文档链接](url)
```

---

## 🔗 相关目录

- [← 性能优化](../06_Performance/README.md)
- [返回知识库首页](../README.md)
- [问题排查 →](../08_Troubleshooting/README.md)

---

**最后更新：2026-02-04**
