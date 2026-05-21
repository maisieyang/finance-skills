# MyBank Credit Risk Plugins

**这是一个模拟的私有 marketplace**，用于演示「通用 LLM 平台垂直化到具体银行业务」的最小可运行版本。

## 它不是什么

- 不是真实银行的生产代码
- 不是任何合规审计材料
- 数据接入 URL 全部是虚构的 `.example.com` 内网示例
- 阈值与规则参考行业惯例，**不能**直接用于真实风控决策

## 它是什么

- 一个完整的 `.claude-plugin/marketplace.json` 实例（**私有** marketplace 形态）
- 两个相互配合的 plugin：
  - `credit-report-reviewer` —— agent + 4 个 skill
  - `credit-bureau-connectors` —— 共享 MCP 连接器
- 演示「信审员处理个人消费贷征信核查」这个真实工作流，如何落到 agent / skill / MCP 三个原语上

## 结构

```
.claude-plugin/marketplace.json     ← 私有 catalog
plugins/
├── credit-report-reviewer/         ← agent plugin
│   ├── .claude-plugin/plugin.json
│   ├── agents/credit-report-reviewer.md
│   └── skills/
│       ├── parse-credit-report/SKILL.md
│       ├── apply-credit-rules/SKILL.md          ← 重点看这份
│       ├── cross-verify-application/SKILL.md    ← stub
│       └── draft-credit-finding/SKILL.md        ← stub
└── credit-bureau-connectors/       ← vertical plugin（共享 MCP）
    ├── .claude-plugin/plugin.json
    └── .mcp.json
01-tradeoffs.md                     ← 设计过程中做出的 5 个产品决策
```

## 重点看哪份文件

1. `plugins/credit-report-reviewer/agents/credit-report-reviewer.md`
   —— 工作流编排（薄）+ guardrail（厚）
2. `plugins/credit-report-reviewer/skills/apply-credit-rules/SKILL.md`
   —— **行业专家深度知识的样子**（连3累6、DBR 算法、政策豁免……）
3. `01-tradeoffs.md`
   —— 设计这个 plugin 时被迫做出的 5 个 PM 决策，每条带"什么会让我们改回去"

## 与 Anthropic 官方 financial-services 的关系

兄弟目录 `../financial-services/` 是 Anthropic 官方仓的本地副本，作为对照参考。这个 mybank-credit-risk 是**按它的设计 pattern 在中国银行场景下的最小复刻**：

- mirror 了 agent-plugin / vertical-plugin 的拆分
- mirror 了 `tools:` 白名单 + guardrail + Skill 调用的结构
- 但是**所有内容是中文**（终端用户是中国信审员）
- 数据连接是内网 MCP（不是 FactSet 这种公开金融数据商）

读这份 + 读 `../financial-services/plugins/agent-plugins/earnings-reviewer/agents/earnings-reviewer.md`，可以对比看出"同一套机制在不同行业上的样子"。
