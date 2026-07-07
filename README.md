# finance-skills

> 一份关于「通用 LLM 平台怎么进入一个垂直行业」的研究与落地实践。
> 案例选了金融。

**造了什么**：[`mybank-credit-risk/`](mybank-credit-risk/) —— 在「中国银行个人消费贷征信核查」场景从零手写的垂直 plugin MVP：1 个 agent + 4 个 skill + 共享征信 MCP connectors plugin + managed-agent cookbook（1 agent + 3 subagents）+ 5 条显式 tradeoff 记录 + 私有 marketplace。

**跑在哪**：跑在自建的 [OpenHarness](https://github.com/maisieyang/build-my-own-harness) 上——harness 是基座，plugin 是垂直落地，「基座 + 插件」这条路是通的。

**方法论沉淀**：[`PLAYBOOK.md`](PLAYBOOK.md) —— 行业无关的 5-Phase 检查表，下一个行业（法律 / 医疗 / 保险）重跑即可。

其余部分（`financial-services/`）是对 Anthropic 开源垂直方案的完整研读材料——上游的作品，不是本仓的产出。

## 为什么有这个仓库

我在系统性地理解 **Anthropic（以及任何通用 LLM 平台）怎么进入各个垂直行业**。

这件事我拆成两层：

- **底层：Claude Code 这一类横向 Agent 平台是怎么搭出来的**
  之前我已经做过 0→1 的实践——研究 Codex 源码、对照 LangChain 的 Deep Agents 四原则、自己造了一个 Test Generation Agent。这一层关心的问题是：planning / context offload / task delegation / prompt engineering 在工业级 Agent 里到底长什么样。

- **上层：横向平台怎么落到一个具体行业的具体岗位**
  这是这个仓库要回答的问题。横向 LLM 已经"聪明但无上下文"——要把它做成一个会有人付钱的产品，必须补上 vocabulary / methodology / data / regulatory 四种上下文。这一层关心的不是模型能力，而是 **PM 纪律和领域知识的产品化**。

选金融作为第一个 vertical 案例有两个理由：

1. Anthropic 把 `financial-services` 这套设计**开源**了——这是迄今为止能找到的最完整的"横向 LLM 进入垂直行业"的工业级参考实现。
2. 金融是典型的 **高 ACV、强监管、知识密集**行业。在这里跑通的设计纪律（cell 拆分 / guardrail 前置 / 私有 marketplace / tradeoff 显式化）可以迁移到法律、医疗、保险、咨询等其他高价值行业。

## 学习路径（这个仓库的三块怎么连起来）

```
   读 (study)            造 (build)              沉淀 (distill)
       │                    │                       │
       ▼                    ▼                       ▼
  financial-services   mybank-credit-risk      PLAYBOOK.md
  Anthropic 官方仓     中国银行场景的           跨行业可复用的
  完整开源参考         最小复刻 (MVP)          方法论检查表
```

**第一步 · 读**:把 Anthropic 的 `financial-services` 仓完整读过一遍——10 个 named agent、vertical plugins、managed agent cookbooks、`sync-agent-skills` 这种工程化细节。重点不是"它做了什么"，而是 **它为什么这么拆**。

**第二步 · 造**:在「中国银行个人消费贷征信核查」这个具体场景下,按同样的设计 pattern **自己手写一份 MVP**——`mybank-credit-risk/`。一个 agent + 一个厚 skill + 一个共享 connectors plugin + 5 条 tradeoff 记录。所有内容是中文、数据是虚构的内网 MCP,但**机制和上游对齐**。
造的目的不是"产出一个能上线的东西",是**强迫自己回答上游隐含但没明写的那些 PM 问题**:为什么是这个 cell? 为什么 skill 在 vertical-plugin 里、agent 里只是个 reference? 为什么要拆共享 connectors?

**第三步 · 沉淀**:把上面两步学到的东西抽成 `PLAYBOOK.md`——一份**和行业无关**的方法论检查表。Phase 1(选 cell)到 Phase 5(recursion 扩展),每个 Phase 带自检清单。下一个行业(不管是法律还是医疗)拿这份 playbook 重跑一遍 5 个 Phase 即可。

## 仓库结构

```
finance-skills/
├── README.md                ← 你正在读的文件
├── PLAYBOOK.md              ← 第三步:跨行业可复用的方法论
├── financial-services/      ← 第一步:Anthropic 官方仓的本地副本(vendored)
└── mybank-credit-risk/      ← 第二步:自己手写的最小复刻
```

### `financial-services/` — Anthropic 官方仓的本地副本

这是 `anthropics/financial-services` 在 commit `96bc961`(2026-05-20)的快照,作为研究对象 vendored 进来。原始仓库见 https://github.com/anthropics/financial-services,License 仍是它自带的 LICENSE(MIT)。

**读这部分时关注**:
- `README.md` 第一段——"two ways from one source" 是整个仓库的设计核心
- `plugins/agent-plugins/<slug>/agents/<slug>.md` 是 canonical system prompt(薄)
- `plugins/vertical-plugins/<vertical>/skills/<skill>/SKILL.md` 是行业专家方法论(厚)
- `managed-agent-cookbooks/<slug>/agent.yaml` 怎么 reference 上面同一份 agent.md
- `scripts/sync-agent-skills.py` 怎么把 vertical-plugin 的 skill 同步到 agent-plugin 的 bundle

### `mybank-credit-risk/` — 自己手写的最小复刻

按 financial-services 的设计 pattern,在「中国某银行信审员处理个人消费贷征信核查」这个 cell 上手写的 MVP。

**读这部分时关注**:
- `plugins/credit-report-reviewer/skills/apply-credit-rules/SKILL.md`——这是仓库里唯一一份「**写到厚**」的 SKILL.md,演示"老兵脑子里那些不写下来就丢的判断"长什么样(连3累6、DBR 计算、E001 助学贷款豁免……)
- `plugins/credit-report-reviewer/agents/credit-report-reviewer.md`——agent.md 怎么薄、guardrail 怎么写
- `plugins/credit-bureau-connectors/`——为什么要把 MCP 数据连接拆成独立的 vertical plugin(同 connectors 未来会被 DBR / 反欺诈 / 贷后预警共用)
- `01-tradeoffs.md`——5 条架构级决策,每条都带"什么条件下会重新讨论"

`mybank-credit-risk/README.md` 里有这份和 `financial-services/plugins/agent-plugins/earnings-reviewer/` 对照阅读的建议。

> ⚠️ **mybank-credit-risk/ 是模拟练习,不是任何银行的生产代码**。数据接入 URL 全部是虚构的 `.example.com`、规则与阈值参考行业惯例但不能用于真实风控决策。它的价值在 **机制层面的复刻**,不在内容层面的准确。

### `PLAYBOOK.md` — 跨行业可复用的方法论

5 个 Phase + 每个 Phase 的自检清单 + 10 条易错点。从 financial-services + mybank-credit-risk 这次练习里抽出来的,但**刻意写成行业无关的版本**——下一个垂直行业(法律 / 医疗 / 保险 / 咨询)拿这份重跑即可。

## 怎么读这个仓库

如果你只有 10 分钟:读 `PLAYBOOK.md` 的「三个前提认知」一节。

如果你有 1 小时:按顺序读 `PLAYBOOK.md` → `mybank-credit-risk/01-tradeoffs.md` → `mybank-credit-risk/plugins/credit-report-reviewer/skills/apply-credit-rules/SKILL.md`。

如果你想完整对照:
1. 读 `financial-services/plugins/agent-plugins/earnings-reviewer/agents/earnings-reviewer.md`
2. 再读 `mybank-credit-risk/plugins/credit-report-reviewer/agents/credit-report-reviewer.md`
3. 看同一套机制在 US 投研场景 vs 中国银行场景下的具体形态差异

## 致谢与说明

- `financial-services/` 目录的全部内容版权属于 Anthropic,遵循其仓库自带的 LICENSE(MIT)。本仓库只把它作为研究对象 vendored 一份本地副本,未做任何修改。
- `mybank-credit-risk/` 和 `PLAYBOOK.md` 是我个人的学习练习与方法论沉淀。
- 这个仓库本身是 **学习笔记 + 设计练习**,不是任何 production-ready 的产品。
