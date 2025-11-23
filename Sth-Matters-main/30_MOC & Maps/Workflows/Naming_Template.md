# 命名模板（示例）

> 参考《知识库改造方案》的命名规范，用于统一收件、归档与加工文件的命名和 Frontmatter 结构。

## 文件命名
`YYYYMMDD_主题关键词_体裁.md`

- 示例：`20250221_亲子沟通_周更.md`、`20250315_学习法_摘录.md`
- 建议在收件阶段即按模板命名，后续加工时仅补充细化标签或来源信息。

## Frontmatter 示例
```yaml
---
title: 亲子沟通
date: 2025-02-21
source: 知乎/周更/讨论
status: draft
categories: []
tags: [社科, 亲子, 周更]
---
```

- `status`：draft/published 等状态标记。
- `tags`：至少包含一级学科标签，可组合场景与形态标签，例如 `#社科 + #亲子 + #周更`。
- 可根据需要添加 `related`、`moc` 等字段，便于 Dataview 聚合与回链。
