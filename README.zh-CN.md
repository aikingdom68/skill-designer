# Skill Designer

[English](README.md)

Skill Designer 是一个用于设计、拆解、混搭、优化、验证和发布 Claude Code Skill 的 Claude Code Skill。

它可以把一个粗糙的自动化想法、一个已有 Skill 文件，或者一套你经常重复执行的工作流，转成结构化的 Skill 能力包：包含触发条件、边界、流程、质量门、验证方式和发布建议。

## 它能做什么

Skill Designer 支持四种典型工作流：

- **从零创建**：把一个模糊想法转成完整 Skill 设计。
- **逆向拆解**：用六维度画布分析一个已有 Skill。
- **混搭改造**：吸收别人的 Skill 精华，再结合你的需求生成新版本。
- **迭代优化**：优化已有 Skill 的触发、流程、边界、验证和发布准备。

## 为什么需要它

很多不好用的 Skill 不是模型问题，而是设计问题：场景太宽、触发太模糊、流程靠感觉、没有质量门、没有验证。

Skill Designer 的作用是让一个 Skill 在生成文件之前，先被完整设计一遍。它会逼你把重复动作拆成稳定流程，把模糊判断变成可执行规则，把“质量要高”变成可检查的标准。

它特别适合把你在 Claude Code 里反复做的工作沉淀成可复用能力，而不是停留在一次性 prompt。

## 仓库结构

```text
skill-designer/
├── README.md                 # 英文 GitHub 首页
├── README.zh-CN.md           # 中文文档
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── skill/
│   └── skill-design/
│       ├── SKILL.md
│       └── references/
│           ├── skill-spec.md
│           ├── skill-6d.md
│           ├── skill-audit-23.md
│           ├── skill-validation.md
│           ├── frontmatter-compat.md
│           ├── eval-template.json
│           └── trigger-eval-template.json
└── examples/
    ├── example-prompt-create-skill.md
    ├── example-prompt-audit-skill.md
    └── example-output-outline.md
```

## 安装

把可安装的 Skill 目录复制到 Claude Code 的 skills 目录：

```bash
cp -r skill/skill-design ~/.claude/skills/
```

然后重启 Claude Code，让 Skill 重新加载。

> Windows Git Bash 注意：请复制真实文件夹。除非你非常确定当前 Claude Code 环境能正确处理符号链接，否则不要用 `ln -s` 安装。

## 使用方式

当你想设计、创建、拆解、改造、测试、优化、打包或发布 Claude Code Skill 时使用：

```text
/skill-design
我每周都会把杂乱会议记录整理成 founder update。帮我把这个流程设计成一个可复用的 Claude Code Skill。
```

Skill 会按以下流程推进：

1. 判断这个动作适不适合做成 Skill；
2. 判断 Skill 类型：工具类、对话类或审计类；
3. 走六维度设计画布；
4. 砍掉伪需求并补齐边界；
5. 确认命名和归属位置；
6. 用户确认后再生成文件；
7. 跑质量审查，并按需做触发与效果验证。

## 示例

见 `examples/` 目录：

- `example-prompt-create-skill.md`
- `example-prompt-audit-skill.md`
- `example-output-outline.md`

## 适合场景

适合在这些情况下使用：

- 你每天或每周都在重复一个 Claude Code 工作流；
- 你想把 SOP、清单或决策流程做成可复用 Skill；
- 你有一个已有 Skill，但触发不准或输出不稳定；
- 你想把 Skill 打包分享或开源；
- 你需要明确的质量门，再信任一个 Skill。

## 不适合场景

不适合：

- 一次性 prompt；
- 普通文章写作或内容起草；
- 简单 Markdown 修改；
- 完整多 Agent 团队设计；
- 高风险、不可逆、必须人工把关的自动化。

## 设计模型

Skill Designer 基于六维度能力画布：

| 维度 | 追问 |
| --- | --- |
| 场景 | 这个 Skill 解决哪个具体重复动作？ |
| 体系 | 背后是否有稳定 SOP、流程或决策树？ |
| 数据 | 输入、输出和案例是什么？ |
| 基本功 | 需要哪些 Claude Code 工具或外部脚本？ |
| 审美 | 怎么判断产出好还是差？ |
| 创造力 | 为什么这个流程能跑通？核心假设是什么？ |

它还包含 23 项审查清单、frontmatter 兼容指南，以及可选的触发测试和发布验证流程。

## 发布说明

当前 `SKILL.md` 使用 Claude Code 原生 frontmatter 字段，更适合分享、通用校验和开源发布。只在本地 Agent Teams 使用的扩展路由信息，建议放在正文或 references 里，不要放进 frontmatter。

## License

MIT
