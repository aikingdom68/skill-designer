# Skill 23 项审查清单（摘自方法论 §23）

## Frontmatter（6 项）

生成或审查前先判断目标模式：发布/通用校验用 Claude Code 原生模式；本地 Agent Teams 自用可用扩展模式。细节见 `frontmatter-compat.md`。

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 1 | name | 小写连字符，= 目录名 |
| 2 | description | 简洁、触发聚焦，不复述完整流程 |
| 3 | when-to-use | 扩展模式下有具体场景 + 触发词 + 输入状态；原生模式下并入 description |
| 4 | allowed-tools | 非空，名称正确 |
| 5 | context | 扩展模式下为 fork 或 inline；原生模式可省略 |
| 6 | agent | 扩展模式下指向正确 Agent；独立/原生 Skill 可省略 |

## 正文（10 项）

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 7 | Before Starting | 有前置检查 + 引用 ethos.md（团队 Skill） |
| 8 | 有序步骤 | 每步有完成标记 |
| 9 | Output 规范 | 路径 / 格式 / 命名都有 |
| 10 | 边界处理 | 输入不足 / 超出范围时怎么办 |
| 11 | 术语一致 | 全文用词一致 |
| 12 | Completion States | DONE / DONE_WITH_CONCERNS / BLOCKED |
| 13 | Quality Gates | Gate 1 CRITICAL + Gate 2 STANDARD |
| 14 | Good vs Bad | 对比示例 + 差异说明 |
| 15 | 事实锚定 | 内容类 Skill 有验证步骤 |
| 16 | Suppressions | 有「不标记」列表 |

## 4 件套（4 项）

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 17 | SKILL.md | ≤500 行 |
| 18 | assets/ | 目录存在，有模板文件（如需要） |
| 19 | references/ | 目录存在，有文件且被引用 |
| 20 | scripts/ | 如果被提及则存在 |

## 技术（3 项）

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 21 | 路径变量 | 用 `${CLAUDE_SKILL_DIR}`，不硬编码 |
| 22 | 文件引用 | references/ 下的文件在 SKILL.md 中被引用 |
| 23 | 脚本 | 可执行格式，参数化 |

## 通过门槛

| 得分 | 判定 |
|------|------|
| 21-23 项通过 | ✅ PASS |
| 16-20 项通过 | ⚠️ 有条件通过（修标记项） |
| ≤15 项通过 | ❌ FAIL |

## 评分标准

| 分数 | 表现 |
|------|------|
| 99 | 审查员 0 问题，验证充分，4 件套齐全 |
| 80 | 4 件套完整，质量门有效，有示例 |
| 60 | SKILL.md 完整但 references/ 空或无质量门 |
| 40 | Frontmatter 完整但正文结构不全 |
| 20 | 只有 SKILL.md，其他目录缺失 |

---

## Genre-specific 扩展子清单（第 24-30 项条件性审查）

**只对 Step 2.5 判定为「对话类」或「审计类」的 skill 触发。工具类 skill 跳过本节。**

### 对话类 skill 额外审查（7 项，参照 YC-office-hours-方法论沉淀）

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 24 | Hard gate (NEVER 列表) | SKILL.md 有显式 "NEVER 1/2/3..." 段落，列出至少 3 条绝对禁止行为 |
| 25 | 一次一题 + 显式 STOP | 追问段明确"一次一题"，每题后有 STOP 标记或"等用户回答再继续" |
| 26 | Pushback 追问模板库 | 针对"太宽泛/我都要/听起来不错/扩大范围"至少 3 条 canned 反击模板 |
| 27 | 反讨好黑名单 | 有 Voice 或黑名单段落，列出禁用讨好语（如"很好的想法"、"你说得对"） |
| 28 | 前提复述协议 | 有将用户描述转成 "X > Y" 可同意陈述 + 让用户确认的明确步骤 |
| 29 | 智能路由 | skill 内部分支自动判断，不依赖用户手动选 mode |
| 30 | 对抗性新会话审查触发 | 有 Gate 3 或等价的冷启动审查触发条件 |

### 审计类 skill 额外审查（7 项，参照 portfolio-audit-一次性审计样本）

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 24 | Persona 明确 | 审计员角色有清晰态度立场，不做讨好总结 |
| 25 | Rubric 维度清单 | 有明确的 N 类维度 + 每类权重 |
| 26 | 每档行为描述 | 每类至少 3 档（1/3/5 或等价）可观测行为，不用"质量要高"空话 |
| 27 | Failure looks like 反例 | 每类至少 1 条"差到什么程度"的真实反例 |
| 28 | X > Y 替代补丁 | 没有"如果 A 那 B"的补丁段，全部改为 "X 优先于 Y" 对比原则 |
| 29 | 输出模板完整 | overall impression + 维度打分表 + 优先修复 + gut check 四段齐全 |
| 30 | 管道步骤清晰 | 访问/读取/提取/循迹/分析管道有顺序和完成标记 |

### 工具类 skill

**不跑 24-30 项。原 23 项够用。**

## 扩展通过门槛

| skill genre | 通过标准 |
|---|---|
| 工具类 | 21-23 项通过 = PASS |
| 对话类 | 原 21-23 项通过 + 24-30 项 ≥5 项通过 + Gate 3 通过 = PASS |
| 审计类 | 原 21-23 项通过 + 24-30 项 ≥5 项通过 + Gate 3 通过 = PASS |

对话类/审计类不满足扩展门槛 → DONE_WITH_CONCERNS，标注未通过项。

---

## 可选验证审查（Step 8）

**只在用户选择验证强度后触发，不计入原 23 项。** 详细流程见 `references/skill-validation.md`。

| 强度 | 通过标准 |
|---|---|
| 轻量 | 至少 3 个 fresh context prompt：标准触发、模糊触发、边界不触发；结果已记录 |
| 中量 | 已完成 with_skill vs without_skill / old_skill 对照，并判断明显增益/无增益/负增益 |
| 重量 | 已创建 evals、运行 grader/benchmark 或等价审查、收集用户 review、处理 feedback |

### Description 触发审查

- [ ] description 覆盖真实触发说法，而不是只写功能名
- [ ] description 不复述完整流程，避免 Claude 只按 frontmatter 简化执行
- [ ] 至少有 should-trigger / should-not-trigger 边界样例，可从 `trigger-eval-template.json` 起步
- [ ] 误触发或不触发时，优先调整 description 而不是堆正文规则

### 技术校验

如果本地有 `skill-creator`，优先运行：

```bash
python ${SKILL_CREATOR_DIR}/scripts/quick_validate.py <skill-path>
```

发布或分享前再运行 `package_skill.py`。
