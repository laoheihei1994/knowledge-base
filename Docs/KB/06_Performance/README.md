# 06_Performance - 性能优化

## 📋 目录说明

本目录专注于 Unity 性能优化，包括 CPU、GPU、内存、IO 等各方面的性能分析和优化策略。

---

## 📝 建议文档清单

### 必备文档
- [ ] `profiling_guide.md` - 性能分析指南
  - Unity Profiler 使用
  - Deep Profile 模式
  - Memory Profiler
  - Frame Debugger

- [ ] `cpu_optimization.md` - CPU 优化
  - GC 优化（减少 GC Alloc）
  - 避免频繁装箱拆箱
  - 缓存组件引用
  - Update / FixedUpdate 优化

- [ ] `gpu_optimization.md` - GPU 优化
  - Draw Call 优化
  - 合批（Static/Dynamic Batching）
  - Overdraw 优化
  - Shader 优化

- [ ] `memory_optimization.md` - 内存优化
  - 纹理内存优化
  - Mesh 内存优化
  - 音频内存优化
  - 内存泄漏排查

### 推荐文档
- [ ] `loading_optimization.md` - 加载优化
  - 场景加载优化
  - 异步加载
  - 资源预加载策略
  - 启动速度优化

- [ ] `rendering_optimization.md` - 渲染优化
  - LOD（Level of Detail）
  - Occlusion Culling
  - Lightmap 优化
  - Shadow 优化

- [ ] `physics_optimization.md` - 物理优化
  - Rigidbody 优化
  - Collider 优化
  - Raycasting 优化
  - Physics Layer 配置

- [ ] `asset_optimization.md` - 资源优化
  - 纹理压缩
  - Mesh 压缩
  - 音频压缩
  - AssetBundle 优化

- [ ] `benchmark.md` - 性能基准测试
  - 性能指标定义
  - 测试方法
  - 各平台基准数据
  - 性能回归测试

---

## ✍️ 文档模板

```markdown
# [优化主题]

| 项目 | 说明 |
|------|------|
| **适用 Unity 版本** | Unity 2021.3 LTS 及以上 |
| **更新时间** | YYYY-MM-DD |
| **作者** | 作者姓名 |
| **标签** | #性能优化 #CPU / #GPU / #内存 |
| **适用平台** | Android / iOS / 微信小游戏 / 全平台 |

## 问题表现
描述性能问题的表现

## 分析方法
如何定位问题

## 优化方案

### 方案1
说明与实施步骤

### 方案2
说明与实施步骤

## 代码示例

\`\`\`csharp
// 优化前
// 不推荐的代码

// 优化后
// 推荐的代码
\`\`\`

## 效果对比
- 优化前：数据
- 优化后：数据
- 提升幅度：XX%

## 注意事项
- 副作用
- 适用场景

## 相关文档
- [文档链接](url)
```

---

## 🔗 相关目录

- [← 用户界面](../05_UI/README.md)
- [返回知识库首页](../README.md)
- [构建与 CI/CD →](../07_BuildAndCI/README.md)

---

**最后更新：2026-02-04**
