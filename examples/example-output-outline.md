# Example Output Outline

A typical Skill Designer run produces a proposal like this before file generation:

```markdown
## Skill Name

`example-skill`

## One-Line Definition

A Claude Code Skill that turns a repeated workflow into a stable, reviewable, reusable capability.

## Trigger Conditions

Use when the user wants to automate or package this repeated workflow.
Do not use for one-off prompts or unrelated content drafting.

## Input / Output

- Input: source material, goal, constraints, examples, and quality preferences.
- Output: a complete Skill package with `SKILL.md`, references, optional assets, and validation guidance.

## Core Flow

1. Confirm the repeated scenario.
2. Decide whether it is suitable for a Skill.
3. Fill the six-dimensional canvas.
4. Trim vague requirements.
5. Confirm naming and ownership.
6. Generate files after user approval.
7. Run quality checks.

## Tool Routing

| Need | Tool |
| --- | --- |
| Read existing files | Read / Glob / Grep |
| Create or update Skill files | Write / Edit |
| Run validation scripts | Bash |

## Boundaries

- Ask before generating files.
- Stop when the task is too vague or too risky.
- Keep human confirmation for subjective or high-impact decisions.

## Quality Gates

- The Skill has a clear trigger.
- The workflow has ordered steps and completion markers.
- References are present and used.
- The output has good and bad examples.
```
