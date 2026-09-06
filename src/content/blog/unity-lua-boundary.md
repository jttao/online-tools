---
title: "Unity 与 Lua 热更新的边界怎么划"
description: "用稳定性、迭代频率和性能成本判断逻辑应该放在 C# 还是 Lua。"
publishedAt: 2026-08-28
tags: ["Unity", "Lua", "Architecture"]
---

在 Unity + Lua 项目中，真正困难的不是让 Lua 跑起来，而是长期维持清晰的职责边界。

## 一个可执行的判断顺序

1. 生命周期和基础设施留在 C#。
2. 高频迭代的业务表现层放到 Lua。
3. 性能敏感循环先保留在 C#，通过窄接口暴露能力。
4. 跨语言数据结构保持简单，避免深层对象图。

## 接口比实现更重要

热更新层依赖稳定契约。接口如果频繁漂移，Lua 的迭代优势会被联调和兼容成本抵消。因此，应优先设计少而稳定的能力接口，而不是直接暴露大量 Unity 对象。

```csharp
public interface IRoleView
{
    void SetVisible(bool isVisible);
    void PlayState(string stateName);
}
```

这类接口可以把引擎细节封装在 C#，同时让 Lua 聚焦业务编排。
