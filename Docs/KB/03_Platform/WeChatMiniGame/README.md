# 微信小游戏平台适配

## 📋 目录说明

本目录记录 Unity 微信小游戏平台的特性、适配经验和最佳实践。

---

## 📝 建议文档清单

### 必备文档
- [ ] `environment_limits.md` - 环境限制
  - 包体大小限制（4MB 首包）
  - 内存限制
  - 不支持的 API
  - WebGL 限制

- [ ] `wx_sdk.md` - WX SDK 集成
  - Unity WebGL 导出配置
  - 微信小游戏转换工具
  - WX API 调用
  - 登录与授权

- [ ] `open_data_context.md` - 开放域与关系链
  - 开放域（Open Data Context）
  - 主域与开放域通信
  - 好友排行榜
  - 群分享

- [ ] `subpackage.md` - 分包加载
  - 分包策略
  - 资源分包
  - 预下载与按需加载

- [ ] `file_system.md` - 文件系统
  - 本地存储限制
  - wx.getFileSystemManager API
  - 缓存管理

### 推荐文档
- [ ] `performance_optimization.md` - 性能优化
  - 首屏加载优化
  - 资源压缩
  - 代码剪裁
  - WebGL 性能优化

- [ ] `審核 checklist.md` - 审核要点
  - 微信审核规范
  - 常见拒审原因
  - 测试账号准备

- [ ] `payment.md` - 支付接入
  - 微信支付配置
  - 虚拟道具购买
  - 支付回调处理

- [ ] `ad_integration.md` - 广告接入
  - Banner 广告
  - 激励视频广告
  - 插屏广告

---

## 🔗 相关目录

- [← iOS 平台](../iOS/README.md)
- [返回平台适配](../README.md)
- [返回知识库首页](../../README.md)

---

**最后更新：2026-02-04**
