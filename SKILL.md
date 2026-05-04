---
name: pipeline-pe
description: |
  诊断和优化 pipeline 控制类 skill 的编排设计。触发条件：(1) 用户要求"优化 pipeline skill"、"检查 skill 的编排"、"这个 skill 的流程设计合理吗"；(2) 用户要求审查含多步骤、多 agent、prompt chaining、上下文管理等 pipeline 模式的 skill；(3) 用户说"帮我改进编排逻辑"、"看看这个 skill 有没有踩坑"。
  不适用于：单 prompt 的 skill（无 pipeline 结构）、纯内容生成类 skill、非 LLM 编排类 skill。
---

# pipeline-pe — Pipeline Skill 诊断与优化

用从 Prompt Engineering 领域蒸馏出的 20 条最佳实践规范，扫描任意 pipeline 类 skill 的设计，定位偏离点，给出可执行的优化建议。

## 诊断流程

对目标 skill 按 6 层逐层扫描，每层检查完毕输出诊断结果，全部完成后给出综合优化方案。

```
Layer 1: 架构层  → 整体结构设计       → 详见 references/architecture.md
Layer 2: 流程层  → 步骤/barrier/并行   → 详见 references/flow.md
Layer 3: 上下文层 → token/信息传递     → 详见 references/context.md
Layer 4: 格式层  → 中间结果/输出约束   → 详见 references/format.md
Layer 5: 容错层  → 错误处理/降级       → 详见 references/resilience.md
Layer 6: 评测层  → 验证机制            → 详见 references/evaluation.md
```

## 输出格式

```markdown
## 诊断报告：[skill 名称]

### 总体评分：X/100

### 各层诊断

#### Layer 1: 架构层 — [通过/警告/不通过]
- [spec ID] ✅ 符合 / ⚠️ 部分偏离 / ❌ 严重偏离
  - 现状：...
  - 建议：...

（每层同格式，详见各层 references 文件中的检查项）

### 优化优先级
1. P0（必须修复）：...
2. P1（建议修复）：...
3. P2（锦上添花）：...
```

## 评分权重

| 层 | 权重 | 满分 | 参考文件 |
|----|------|------|---------|
| 架构 | 20% | 20 | `references/architecture.md` — S1.1-S1.4 |
| 流程 | 25% | 25 | `references/flow.md` — S2.1-S2.4 |
| 上下文 | 20% | 20 | `references/context.md` — S3.1-S3.4 |
| 格式 | 15% | 15 | `references/format.md` — S4.1-S4.3 |
| 容错 | 10% | 10 | `references/resilience.md` — S5.1-S5.3 |
| 评测 | 10% | 10 | `references/evaluation.md` — S6.1-S6.2 |

评分标准：90-100 优秀 | 70-89 良好 | 50-69 及格 | <50 需重构

## 诊断步骤

1. 读取目标 skill 的 SKILL.md 及其引用的全部文件
2. 逐层读取 `references/` 下对应的规范文件
3. 对每条规范（S1.1-S6.2）执行检查，记录 ✅/⚠️/❌
4. 汇总评分，按 P0/P1/P2 排序优化建议
5. 输出诊断报告

## 快速检查清单

不需要逐层深入时，用以下清单做快速扫描：

- [ ] 每个 LLM 步骤有 Role+Task？（S1.1）
- [ ] System/User Prompt 分层？（S1.2）
- [ ] 管线 ≤ 5 步？（S2.1）
- [ ] 并行步骤有 barrier？（S2.2）
- [ ] 有 token 预算管理？（S3.1）
- [ ] 关键信息不在上下文中间？（S3.2）
- [ ] 有输出格式硬约束？（S4.3）
- [ ] 有错误处理机制？（S5.1）
- [ ] 中间结果可追踪？（S5.3）
- [ ] 有逐步评测？（S6.1）
