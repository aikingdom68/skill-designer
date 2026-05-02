# Skill 验证与发布流程

本文件只在生成 Skill 后、用户选择验证强度时读取。目标不是替代用户自测，而是证明 Skill 在新会话里能稳定触发、正确执行，并且比不用 Skill 更有增益。

## 路径变量

本文件中的命令使用：

- `${SKILL_CREATOR_DIR}`：本地 `skill-creator` 目录；运行命令前先解析到当前机器的实际路径。
- `${CLAUDE_SKILL_DIR}`：当前 Skill 目录。

如果环境不同，先确认实际路径再运行命令；新生成的 Skill 不写个人绝对路径。

## 验证强度

| 强度 | 适用场景 | 输出 |
|---|---|---|
| 轻量 | 日常自用、小改动 | 3 个新会话测试 prompt + 结果记录 |
| 中量 | 重要 Skill、长期复用 | with_skill vs without_skill / old_skill 对照 |
| 重量 | 发布、分享、产品化 | evals、grader、benchmark、review viewer、description 优化、打包 |

## 轻量验证：3 个新会话 prompt

生成后至少设计 3 个真实 prompt：

1. **标准触发**：用户明确说要做/设计/创建这个能力。
2. **模糊触发**：用户没有说 Skill，但表达了重复流程、自动化、沉淀 SOP、复用能力。
3. **边界不触发**：包含相近关键词，但实际不该使用本 Skill，或应该拒绝/转交其它 Skill。

每个 prompt 都在 fresh context 测试，检查：

- 是否正确触发
- 是否遵循 Core Flow
- 是否在人工确认点停下
- 是否输出符合预期
- 是否有卡住、讨好、跑偏、过度发挥

## 中量验证：baseline 对照

同一组 prompt 至少跑两组：

- `with_skill`：使用当前 Skill。
- `without_skill`：不使用 Skill。
- 如果是改旧 Skill，则增加或替换为 `old_skill`：使用修改前快照。

对比维度：

| 维度 | 问题 |
|---|---|
| 触发 | 该用时是否使用，不该用时是否避免 |
| 流程 | 是否按 Skill 的步骤执行 |
| 质量 | 输出是否更完整、更稳定、更符合用户审美 |
| 边界 | 是否保留人工确认点，是否拒绝不适用场景 |
| 成本 | 是否明显增加无意义步骤、token 或时间 |

结论只分三类：

- **明显增益**：with_skill 在关键维度更好。
- **无明显增益**：with_skill 和 baseline 差不多，需要简化或重写核心假设。
- **负增益**：with_skill 更慢、更绕、更容易跑偏，必须回炉。

## 重量验证：eval 工作区

适合正式发布或长期使用的 Skill。

### 1. 建 evals/evals.json

在 Skill 目录下创建或复制模板：

- `${CLAUDE_SKILL_DIR}/references/eval-template.json`：golden-path / ambiguous-input / boundary-or-misuse 三类基础 eval。
- 复制到目标 Skill 的 `evals/evals.json` 后，把 prompt、expected_output、files、expectations 改成真实任务。

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "name": "golden-path",
      "prompt": "真实用户会输入的任务",
      "expected_output": "成功结果描述",
      "files": [],
      "expectations": [
        "输出遵循指定结构",
        "执行前完成必要追问",
        "没有跳过人工确认点"
      ]
    }
  ]
}
```

`expectations` 必须是可验证陈述。内容类/审美类可少放断言，更多依赖人类 review。

### 2. 跑 with_skill 与 baseline

每个 eval 建 workspace：

```text
{skill-name}-workspace/
└── iteration-1/
    └── eval-{id}-{name}/
        ├── with_skill/outputs/
        └── without_skill/outputs/ 或 old_skill/outputs/
```

如使用本地 `skill-creator` 工具链，按其流程运行 subagent、记录 transcript、`timing.json`、`grading.json`、`benchmark.json`。

### 3. 人类 Review

优先使用：

```bash
python ${SKILL_CREATOR_DIR}/eval-viewer/generate_review.py \
  <workspace>/iteration-1 \
  --skill-name "<skill-name>" \
  --benchmark <workspace>/iteration-1/benchmark.json
```

无浏览器或远程环境时使用 `--static <output.html>`。

用户 review 重点：

- 是否像用户想要的风格
- 是否有 AI 味/讨好/空话
- 是否过度追问或跳过追问
- 是否漏掉关键边界
- 是否比 baseline 真正更好

读取 `feedback.json` 后，只修能泛化的问题，不为单个 eval 过拟合。

### 4. 读取 transcript，提取重复劳动

重量验证不只看最终输出，也要看运行 transcript。若多个 eval 或多轮迭代里反复出现同一类劳动，沉淀到 Skill 结构里：

| 重复现象 | 沉淀位置 |
|---|---|
| 多次临时写同类脚本、转换器、校验器 | `scripts/` |
| 多次复制同类输出模板、表格、版式 | `assets/` |
| 多次复述同一套 rubric、样例、决策表 | `references/` |
| 多次走同一段可稳定复用的流程 | `SKILL.md` Core Flow |

只沉淀跨 eval 复用的模式；单个样例特有的补丁不要写进 Skill。

## Description 触发优化

`description` 是 Claude 决定是否加载 Skill 的主要依据。生成或大改 Skill 后，至少做轻量触发测试；正式发布前做完整触发 eval。

### 触发 eval 结构

```json
[
  {"query": "帮我把这个重复流程沉淀成 skill", "should_trigger": true},
  {"query": "参考这个 skill 帮我做一个自己的版本", "should_trigger": true},
  {"query": "帮我写一篇普通文章", "should_trigger": false},
  {"query": "帮我修改这个 Markdown 的错别字", "should_trigger": false}
]
```

设计原则：

- should-trigger 覆盖正式说法、口语说法、模糊说法、相邻场景。
- should-not-trigger 使用近似但不该触发的边界场景，不要用无关问题凑数。
- description 只写触发条件，不在 frontmatter 里复述完整流程，避免 Claude 只看 description 不读正文。

如果使用 `skill-creator` 自动优化，运行 `${SKILL_CREATOR_DIR}/scripts/run_loop.py`，取 test score 最好的 `best_description`。触发样例从 `${CLAUDE_SKILL_DIR}/references/trigger-eval-template.json` 复制起步，再替换为目标 Skill 的真实 should-trigger / should-not-trigger 查询。

## 技术校验与打包

如果本地存在 `skill-creator`：

```bash
python ${SKILL_CREATOR_DIR}/scripts/quick_validate.py <skill-path>
python ${SKILL_CREATOR_DIR}/scripts/package_skill.py <skill-path>
```

校验重点：

- `SKILL.md` 存在
- frontmatter YAML 可解析
- `name` / `description` 存在
- `name` kebab-case
- description 不超长
- 不使用当前运行环境不支持的 frontmatter 字段

## 反过拟合规则

验证失败后，先判断问题属于哪一层：

| 现象 | 处理方式 |
|---|---|
| 多个 eval 都失败 | 修改 Core Flow、边界或质量门 |
| 只有一个 eval 失败，但暴露通用缺口 | 增加原则、反例或人工确认点 |
| 只有一个 eval 失败，且高度依赖样例细节 | 不改 Skill；记录为样例限制 |
| baseline 也失败 | 先修 eval 设计，别急着改 Skill |
| assertion 两边都通过 | 断言区分度不足，重写 expectation |

禁止把某个测试 prompt 的关键词、文件名、固定答案硬编码进 Skill。Skill 只吸收可复用的判断规则、流程和工具。

## 回炉规则

- 轻量失败：修 Step 3/Step 7 的流程或触发描述。
- 中量无增益：重看 6D 的「体系」「审美」「创造力」。
- 重量 benchmark 高方差：增加更清晰的完成标记、反例或脚本。
- description 误触发：收窄触发条件；不触发：补充用户真实说法。

最多连续回炉 2 次；仍不稳定则标记 `DONE_WITH_CONCERNS`，说明风险和下一步。
