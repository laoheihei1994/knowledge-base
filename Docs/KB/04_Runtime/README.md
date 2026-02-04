# 04_Runtime - 运行时

## 📋 目录说明

本目录包含 Unity 运行时相关的内容，涵盖资源管理、热更新、脚本生命周期、内存管理、GC 优化等核心运行时机制。

---

## 📝 建议文档清单

### 必备文档
- [ ] `resource_management.md` - 资源管理
  - AssetBundle 管理
  - Addressables 使用
  - 资源加载与卸载策略
  - 资源引用计数管理

- [ ] `hot_update.md` - 热更新方案
  - 热更新架构设计
  - 更新流程与版本管理
  - 资源更新策略
  - 代码热更新（如 ILRuntime / HybridCLR）

- [ ] `lifecycle_management.md` - 生命周期管理
  - MonoBehaviour 生命周期
  - GameObject 创建与销毁
  - 场景对象生命周期管理

- [ ] `memory_management.md` - 内存管理
  - 内存分配机制
  - GC 优化策略
  - 内存泄漏排查
  - Profiler 使用

### 推荐文档
- [ ] `object_pool.md` - 对象池
  - 对象池设计
  - GameObject 池化
  - UI 对象池化

- [ ] `coroutine_async.md` - 协程与异步
  - Coroutine 使用规范
  - async/await 实践
  - UniTask 使用

- [ ] `serialization.md` - 序列化
  - Unity 序列化机制
  - JSON / Protobuf 使用
  - 自定义序列化

- [ ] `script_execution_order.md` - 脚本执行顺序
  - Awake / Start / Update 执行时机
  - 脚本执行顺序配置
  - 初始化顺序管理

---

## ✍️ 文档模板

```markdown
# [运行时机制标题]

| 项目 | 说明 |
|------|------|
| **适用 Unity 版本** | Unity 2021.3 LTS 及以上 |
| **更新时间** | YYYY-MM-DD |
| **作者** | 作者姓名 |
| **标签** | #运行时 #资源管理 |
| **适用平台** | 全平台 |

## 机制说明
详细说明该运行时机制

## 使用场景
- 场景1
- 场景2

## 最佳实践

### 实践1
说明与示例代码

### 实践2
说明与示例代码

## 性能考虑
- 性能影响分析
- 优化建议

## 常见问题
### 问题1
解决方案

## 参考资料
- [Unity 官方文档](url)
```

---

## 🔗 相关目录

- [← 平台适配](../03_Platform/README.md)
- [返回知识库首页](../README.md)
- [用户界面 →](../05_UI/README.md)

---

**最后更新：2026-02-04**
