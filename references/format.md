# Layer 4：格式层规范

## S4.1 — 约束模式选择

**规范**：根据场景选择合适的输出约束模式。

**来源**：A8-输出格式约束

**选型决策**：
```
需要模型做工具选择决策？ → Function Calling
需要输出严格符合 Schema？ → Structured Outputs
只需要合法 JSON？ → JSON Mode
跨模型通用？ → Prompt-based 软约束
```

**检查**：
- skill 中的结构化输出用了什么约束模式？
- 是否过度约束（简单任务用了 Function Calling）？
- 是否约束不足（复杂 Schema 用了 JSON Mode）？

---

## S4.2 — Schema 设计原则

**规范**：扁平优于嵌套、必填字段尽量少、用 enum 约束值域。

**来源**：A8-输出格式约束

**检查**：
- Schema 嵌套是否超过 3 层？
- 必填字段是否过多？
- 是否有 enum 约束值域？

**偏离**：
- Schema 嵌套 4-5 层 → Constrained Decoding 状态机爆炸
- 所有字段必填 → 模型容易遗漏
- 字段值域无约束 → 输出不可预测

---

## S4.3 — 格式幻觉防御

**规范**：必须有机制保证输出格式的可靠性，不能依赖模型"自觉"。

**来源**：A7 + A8

**检查**：
- 是否使用了 Structured Outputs / Function Calling 硬约束？
- 如果用软约束，是否有格式校验 + 重试机制？
- 是否有防御性解析（strip markdown 包裹、字段名模糊匹配）？

**偏离**：
- 只在 prompt 中说"请输出 JSON"，无硬约束 → 格式幻觉风险高
- 无格式校验 → 下游解析可能因格式问题崩溃
