# Skill 文件规范（摘自方法论 §19）

## Frontmatter

```yaml
---
name: write-article             # kebab-case，= 目录名
description: |                  # 简洁、触发聚焦，不复述完整流程
  撰写公众号长文
when-to-use: |                  # 扩展字段：触发条件 + 关键词 + 输入状态
  用户说「写文章」「出稿」「公众号」时触发
  需要：选题 + 素材（至少 3 条）
allowed-tools:                  # 最小权限
  - Read
  - Write
  - Edit
  - WebSearch
context: fork                   # 扩展字段：fork | inline
agent: builder                  # 扩展字段：由哪个 Agent 执行
---
```

## Frontmatter 兼容说明

需要通过官方/通用校验或准备发布时，优先读取 `frontmatter-compat.md` 并使用 Claude Code 原生模式；本地 Agent Teams 自用时可使用扩展字段。

## 4 件套目录

```
skill-name/
├── SKILL.md          # ≤500 行，可执行内容
├── assets/           # 产出模板、示例文件
├── references/       # 决策表、样本、客户素材（至少 1 个文件）
└── scripts/          # 辅助脚本（API 封装、自动化）
```

**references/ 不能为空。** 至少放一个参考文件

## SKILL.md 正文结构

```markdown
# {Skill 名称}

## Before Starting

<!-- 前置检查，每次运行时先过一遍 -->

- [ ] 读取 `${CLAUDE_SKILL_DIR}/references/...`
- [ ] 读取团队 `shared/ethos.md`（如果是团队 Skill）
- [ ] 确认输入满足：{列出前置条件}

## Core Flow

### Step 1：{步骤名}
{具体操作}
完成标记：{怎么判断做完了}

### Step 2：...

### Step N：事实锚定（内容类 Skill 必须有）
- 所有事实性声明必须验证来源
- 无法验证的标记 ⚠️ 待验证

## Output

- 路径：`{具体路径模式}`
- 格式：{Markdown / JSON / ...}
- 命名：{命名规则}

## Completion States

| 状态 | 含义 |
|------|------|
| DONE | 全部完成，已验证 |
| DONE_WITH_CONCERNS | 完成，但有 N 项待验证（已标记 ⚠️） |
| BLOCKED | 前置条件不满足，无法执行 |

## Quality Self-Check

### Gate 1：CRITICAL（不过 = 不输出）
- [ ] {关键检查项}

### Gate 2：STANDARD（不过 = 标注但输出）
- [ ] {标准检查项}

## Good vs Bad

**好的：**
> {具体示例}

**差的：**
> {具体示例}

**差在哪：** {实质性差异说明}

## Suppressions

<!-- 不要标记的例外情况 -->

- 用户个人观点不算事实错误
- 修辞性表达不算 AI 味
- 已在 references/ 中验证过的内容不重复验证
```

## 命名规范

| 对象 | 格式 | 示例 |
|------|------|------|
| Skill 目录 | `kebab-case/` | `write-tweet/`、`dbs-diagnosis/`、`skill-design/` |
| 品牌化/命名空间 Skill | `{prefix}-{功能}/` | `team-writer/`、`agent-reach/` |
| 路径变量 | `${CLAUDE_SKILL_DIR}` | 引用当前 Skill 目录，不硬编码绝对路径 |

## 归属规则

| 条件 | 放哪里 | 例子 |
|------|--------|------|
| 只有一个团队用 | `team-xxx/skills/` | opc 的 write-tweet |
| 多个团队共用 / 独立使用 | `~/.claude/skills/` | `writer`、`agent-reach` |

判断流程：
```
这个 Skill 会被第二个团队用到吗？
├── 会 → 放 .claude/skills/
└── 不会 → 放 team-xxx/skills/
    └── 以后需要共用了？→ 移到 .claude/skills/，更新所有引用
```
