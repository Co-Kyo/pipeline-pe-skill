# pipeline-pe

Pipeline Skill 诊断与优化工具。用从 Prompt Engineering 领域蒸馏出的 20 条最佳实践规范，扫描任意 pipeline 类 skill 的编排设计，定位偏离点，给出可执行的优化建议。

## 它做什么

给它一个包含多步骤编排的 skill，它会按 6 层逐层扫描，输出诊断报告：

1. **架构层** — prompt 结构是否完整、管线模式选择是否合理
2. **流程层** — 步骤深度是否超标、并行/barrier 设计是否正确
3. **上下文层** — token 预算分配、Lost in the Middle 防御、压缩策略
4. **格式层** — 输出约束模式选择、Schema 设计、格式幻觉防御
5. **容错层** — 错误处理四件套（重试/降级/校验/熔断）、可观测性
6. **评测层** — 逐步评测机制、触发场景覆盖

最终输出一份评分报告（满分 100）+ P0/P1/P2 分级的优化建议。

## 何时触发

```
用户："帮我优化这个 skill"
用户："检查一下这个 skill 的 pipeline 设计"
用户："这个 skill 的流程合理吗"
用户："看看这个 skill 有没有踩坑"
```

不适用于：单 prompt 的 skill、纯内容生成类 skill、非 LLM 编排类 skill。

## 规范来源

20 条规范从以下 Prompt Engineering 领域研究中蒸馏：

| 能力域 | 覆盖规范 |
|--------|---------|
| 结构化 Prompt 设计 (A7) | S1.1, S1.2, S4.3 |
| Prompt Chaining (A9) | S1.3, S1.4, S2.1, S2.3, S2.4, S3.3, S3.4, S5.1, S5.3 |
| 输出格式约束 (A8) | S4.1, S4.2 |
| 上下文窗口管理 (A16) | S3.1, S3.2 |
| Multi-Agent 协调 (P10) | S1.4, S2.2, S5.2 |
| Prompt 评测体系 (A15) | S6.1 |
| cangjie-skill RIA++ | S6.2 |

## 快速检查

不需要完整诊断时，用这 10 项做快速扫描：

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

## 目录结构

```
pipeline-pe/
├── SKILL.md                  ← 诊断主流程（81 行）
├── README.md                 ← 本文件
└── references/               ← 分层规范详情
    ├── architecture.md       ← Layer 1: 架构层（S1.1-S1.4）
    ├── flow.md               ← Layer 2: 流程层（S2.1-S2.4）
    ├── context.md            ← Layer 3: 上下文层（S3.1-S3.4）
    ├── format.md             ← Layer 4: 格式层（S4.1-S4.3）
    ├── resilience.md         ← Layer 5: 容错层（S5.1-S5.3）
    └── evaluation.md         ← Layer 6: 评测层（S6.1-S6.2）
```

## 安装

```bash
# OpenClaw
cp -r pipeline-pe ~/.openclaw/skills/

# 或通过 clawhub
clawhub install pipeline-pe
```

## 使用

```
# 在 OpenClaw 中直接说：
"帮我检查一下 scenario-pipeline 这个 skill 的 pipeline 设计"

# agent 会自动加载 pipeline-pe skill，读取目标 skill，
# 按 6 层逐层扫描，输出诊断报告。
```

## 评分标准

| 分数 | 等级 | 含义 |
|------|------|------|
| 90-100 | 优秀 | 符合最佳实践 |
| 70-89 | 良好 | 有改进空间 |
| 50-69 | 及格 | 存在明显问题 |
| < 50 | 不达标 | 需要重构 |

## License

MIT
