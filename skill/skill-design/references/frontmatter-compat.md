# Frontmatter 兼容模式

不同 Skill 运行环境支持的 frontmatter 字段不完全一致。生成或校验 Skill 时，先判断目标环境。

## Claude Code 原生模式

适合：希望通过官方/通用 skill 校验、发布给更多人使用。

推荐字段：

```yaml
---
name: skill-name
description: "Use when 用户处于什么场景、说什么话、需要什么能力"
allowed-tools:
  - Read
  - Write
  - Edit
---
```

可选字段：

- `license`
- `metadata`
- `compatibility`

避免使用当前校验器不支持的字段；如果 `quick_validate.py` 报 unexpected key，优先切换到原生模式。

## Agent Teams 扩展模式

适合：只在本地团队/个人 Agent 系统中使用，需要更细的路由信息。

可增加：

```yaml
when-to-use: |
  触发条件 + 关键词 + 输入状态
context: fork
agent: builder
```

注意：扩展字段可能无法通过官方 `skill-creator/scripts/quick_validate.py`。需要发布或打包时，以原生模式为准。

## Description 写法

`description` 只回答：Claude 什么时候应该加载这个 Skill？

要写：

- 用户会怎么说
- 什么场景该触发
- 哪些模糊说法也该触发
- 哪些相邻场景不该触发

不要写：

- 完整执行步骤
- 长篇流程复述
- 质量审查细节
- 产出目录长列表

原因：description 太像流程时，Claude 可能只按 frontmatter 的摘要执行，而不读取正文。

## 快速判断

| 目标 | 用哪个模式 |
|---|---|
| 本地自用、依赖 Agent Teams 路由 | 扩展模式 |
| 准备分享、发布、打包 | 原生模式 |
| 不确定 | 先用原生模式，把扩展信息放正文或 references |
