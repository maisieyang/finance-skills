# Credit Report Reviewer — Managed Agent Cookbook

## 概览

「信审员征信审查辅助」的 **headless 部署形态**。与 Cowork plugin 形态 (`../../plugins/credit-report-reviewer/`) **共享同一份 system prompt 与 skill 文件** —— 通过 `agent.yaml` 的 `file:` 引用做到 single source of truth。

> **设计哲学**：Anthropic / 我们都不在「agent 是什么」上分叉，只在「agent 在哪跑」上分叉。

## 部署

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export PBOC_CREDIT_MCP_URL=https://mcp.internal.mybank.example.com/pboc-credit
export INTERNAL_BLACKLIST_MCP_URL=https://mcp.internal.mybank.example.com/blacklist
export LOAN_SYSTEM_MCP_URL=https://mcp.internal.mybank.example.com/core-banking

# 假设部署脚本结构同 Anthropic financial-services 仓
# （本仓暂未实现 deploy-managed-agent.sh，需自己实现或参照 Anthropic 的脚本）
../../scripts/deploy-managed-agent.sh credit-report-reviewer
```

## Security Tier: **HIGH**

涉及 PII、合规、信贷决策。三重防护：

| 防护层 | 实现 |
|---|---|
| **工具白名单** | 顶层 orchestrator 完全无 MCP；MCP 仅在 `data-fetcher` leaf；Write 仅在 `finding-writer` leaf |
| **PII 隔离** | `data-fetcher` 返回前对身份证号、卡号、手机号、姓名做哈希 / 脱敏；下游 leaf 永远不接触原始 PII |
| **Schema 验证** | 每个 leaf 输出有严格 JSON Schema（含正则 pattern + enum + maxLength），不通过即拒绝 |

## Leaf 节点拓扑

```
                  ┌──────────────────────────────┐
                  │ orchestrator                 │
                  │ tools: read, grep, glob      │
                  │ MCP: ❌                       │
                  │ Write: ❌                     │
                  └──────┬───────────────────────┘
                         │ callable_agents
            ┌────────────┼─────────────────────┐
            ↓            ↓                     ↓
   ┌────────────────┐ ┌──────────────────┐ ┌────────────────┐
   │ data-fetcher   │ │ credit-analyzer  │ │ finding-writer │
   │ MCP: ✅✅✅      │ │ MCP: ❌            │ │ Write: ✅      │
   │ Write: ❌      │ │ Write: ❌         │ │ MCP: ❌        │
   └────────────────┘ └──────────────────┘ └────────────────┘
   脱敏后的 raw JSON   规则评估 JSON          ./out/finding-{id}.md
```

| Leaf | 工具 | MCP | Write | 输入 | 输出 schema 严格度 |
|---|---|---|---|---|---|
| `data-fetcher` | read, grep | ✅ 三个 MCP | ❌ | application_id | 高（含 PII 脱敏 schema）|
| `credit-analyzer` | read, grep | ❌ | ❌ | data-fetcher 输出 | 高（规则评估 pattern）|
| **`finding-writer`** | read, **write**, edit | ❌ | ✅ | credit-analyzer 输出 | 高（路径 pattern + 文件大小约束）|

**写权限被压缩到唯一一个 leaf** —— 这是 Anthropic pitch-agent 的同一模式。**MCP 也被压缩到唯一一个 leaf**，比 pitch-agent 更严，见下文对比。

## Steering Events

见 [`steering-examples.json`](./steering-examples.json)。

实际生产中，由你行内的 workflow engine（Temporal / Camunda / Airflow / 信贷业务流引擎）在「申请进入征信核查节点」时发出。事件载体：

```
event_id: <uuid>
event_payload: "Process credit check: application_id=APP_..., product_code=..."
target_agent: credit-report-reviewer
emit_back_to: <workflow_callback_url>
```

## Handoff（接口预留，未实现）

未来这个 agent 可能 emit 以下 `handoff_request`：

| handoff to | 触发条件 |
|---|---|
| `fraud-deep-check` | 反欺诈指标超阈值 |
| `manual-escalation` | `suggested_action == "建议人工复核"` |
| `customer-appeal` | 客户对 finding 提出异议 |

orchestrator 脚本（参照 Anthropic `scripts/orchestrate.py`）负责把 `handoff_request` 路由到对应 agent 的新 steering event。Named agent 之间**不直接互相调用**——这是 Anthropic 强调的安全模式，我们沿用。

## 与 Cowork plugin 形态的差异（核心学习点）

| | Cowork plugin | Managed Agent cookbook |
|---|---|---|
| Source of truth | `../../plugins/credit-report-reviewer/agents/credit-report-reviewer.md` | **同一份**，通过 `agent.yaml` 的 `file:` 引用 |
| 触发方式 | 信审员在 Cowork UI 里发起 | workflow engine 通过 steering event 触发 |
| 输出位置 | Cowork UI 渲染 | 文件保存到 `./out/finding-{id}.md` |
| 编排粒度 | 单个 agent 内一气呵成 | 拆 3 个 subagent，权限分层 |
| MCP 访问 | agent 直接调 | **只在 data-fetcher leaf** |
| Write 能力 | agent 直接写 | **只在 finding-writer leaf** |
| 谁看到原始 PII | agent 看到 | **只有 data-fetcher leaf 短暂看到**，处理后立刻丢弃 |
| Schema 验证 | 无强制 | 每个 subagent 输出都有强 JSON Schema |
| 适用场景 | 信审员主动发起的 case-by-case 审查 | workflow engine 驱动的高吞吐量批处理 |

**核心收益**：subagent 拆分让我们能用同一份 `agent.md` 把权限模型从**「单 agent 内的 prompt guardrail」**升级为**「子 agent 间的物理隔离」**——不靠 prompt 说服 LLM 不要乱来，靠协议层 + tool whitelist 物理上不可能乱来。

## 与 Anthropic pitch-agent 的对照

| 维度 | Anthropic pitch-agent | 这个 credit-report-reviewer |
|---|---|---|
| 子节点数 | 3 (researcher / modeler / **deck-writer**) | 3 (**data-fetcher** / credit-analyzer / **finding-writer**) |
| 唯一 Write leaf | deck-writer | finding-writer |
| MCP 在哪 | researcher + modeler + orchestrator | **仅 data-fetcher**（更严）|
| 主要风险 | 输出文件污染 | PII 泄漏 + 规则误判 |
| Output schema 严格度 | 中等 | 高（每字段都有 pattern / enum / range）|

**两点重要差异**：

1. credit-report-reviewer 的 orchestrator **完全无 MCP**，比 pitch-agent 更严。
   **理由**：pitch-agent 的数据是市场数据（公开 / 半公开），credit-report-reviewer 的数据是 PII（受监管）。PII 不能让自由发挥度最高的 orchestrator 看到。
   见 `../../01-tradeoffs.md` 的 TR-006。

2. credit-report-reviewer 的输出 schema **更严**。
   **理由**：规则评估结果会直接驱动业务决策（信审员是否需要进一步介入），schema 漂移 = 决策事故。

## 与 Cowork plugin 形态的对比 demo

```bash
# Cowork（交互）—— 同一个 agent
$ claude
> /agent credit-report-reviewer
> 帮我审查 APP_2026A001
[agent 一气呵成跑完 9 步，结果在 chat 里]

# Managed Agent（无头）—— 同一个 agent.md，但被分解为 3 leaf
$ curl -X POST $WORKFLOW_ENGINE_URL/events \
       -d '{"target":"credit-report-reviewer","event":"Process credit check: application_id=APP_2026A001..."}'
[workflow engine 收到 emit-back 事件后查 ./out/finding-APP_2026A001.md]
```

**同一份 agent.md，两种使用形态**。
