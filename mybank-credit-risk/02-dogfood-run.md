# Dogfood Run 实录 — mybank plugin 跑在自建 OpenHarness 上

> **这是什么**:README 里那句"跑在自建的 OpenHarness 上——这条路是通的"的过程与判断记录。
> **来源**:机制层证据在 OH 仓库 `learnings/phase-18.md` §1、`learnings/phase-19.md` §1(dogfood 当时落盘);本文补的是判断层——为什么做、"通"的判据怎么定、哪些判断在哪一刻定型。判断层内容采自 2026-07-09 口述访谈,事发一个月后追记。

## 时间线

| 日期 | 事件 |
|---|---|
| 2026-05-21 | finance-skills 建仓:读 Anthropic 官方 financial-services 仓 → 手写 mybank-credit-risk MVP(当时跑在 Claude Code 上) |
| 2026-06-06 | OH phase 18(M1 · slash-skill triggering):单文件 `parse-credit-report.md` dogfood,G2 关闭(commit `49adde0`) |
| 2026-06-07 | OH phase 19(M2 · CCPluginLoader):两个 plugin 整树 dogfood,G1 关闭(`04d2f08`);当天以用户身份使用时触发 D38.8 hotfix(`5a1aa2d`/`5a47cfd`) |
| 2026-07-07 | finance-skills README 改版,首句定为 "runs-on-OpenHarness"(`087fc4d`) |

## 因果方向:应用倒逼基座

念头从一开始就是完整的:**"我要让 mybank plugin 跑在自己的 OH 上。"** 驱动是好奇——plugin 到底是什么?Claude Code 怎么就能轻易去到金融、律师、法律这些高价值行业?想造一个、自己验证一遍。路径:先学官方开源的金融 plugin → 自己造一个 → 跑在自己的 harness 上。OH 侧的 phase 18/19(CC skill 接入 M1/M2)是被这个目标排出来的——不是基座验收顺手找了个测试物料,是应用把基座的路线图逼了出来。

## 造的过程给了两层收获(判断在此定型,早于终端时刻)

1. **技术层:plugin 存在的意义是商业化。** marketplace、权限管理、版本控制——这三件不是工程装饰,是把领域能力变成可售卖单元的基础设施。"harness 是基座,plugin 是垂直落地"这个判断在理解这一点时定型,不是后来在终端里看到报告才有的。
2. **体验层:亲历了 FDE 的工作流。** 我不是信贷领域的业务专家,但和 AI 一起从 0 造这个 plugin 的过程,等于假装成业务专家把领域知识(连3累6、DBR 计算、E001 助学贷款豁免)沉淀成 SKILL.md——这正是 FDE(Forward Deployed Engineer)帮企业落地时做的事。造 plugin 的过程就是一次 FDE 工作流的亲历。

## 零改动安装是刻意设计,不是意外之喜

两个 `cp -r`、不改名、不改 schema、不加 settings flag。刻意的理由:**CC 的 skill/plugin 格式已经是行业事实标准**——证据是 my-skills 的上游(一个开源 skill 仓)自动兼容 claude code / codex / windsurf / cursor。所以"零改动跑 CC 格式"不是对某一家的兼容,是对事实标准的接入,是任何 plugin / 任何 harness 的自然需求。

## "通"的判据(诚实账:通到哪一层)

**验证到的**:格式 → 加载 → 触发 → 方法论执行,这条链全通。`oh plugins list` 识别双 plugin;`/credit-report-reviewer__parse-credit-report 申请号12345` 端到端跑完;LLM 消费 SKILL.md 的规则并生成了完整的、看上去很专业的信审报告;M2 的 catalog injection 下 LLM 理解的是整个 plugin 的 workflow,不只是被调用的单个 skill。

事发当天(2026-06-07)的 session 另记有四条行为观察(parse-credit-report + apply-credit-rules 两个 skill 的真 LLM 测试):

1. 规则 ID(H001-H305 / S001-S010 / E001-E006)100% 对照 SKILL.md,没有 hallucinate 编号
2. **常识预测与 skill body 不一致时,LLM 跟 skill body 走**(DBR 房贷排除按 skill 里的 PCL-2025-Q2 policy,不按通用常识)——这是"SKILL.md 是可执行 spec 而非参考文档"的直接证据
3. cross-skill 边界被尊重:parse 的 HIGH_MOBILITY 不强串到 apply 的规则触发
4. D38.8 的二阶段 placeholder 把 LLM 从"自行探索"扳到"回头问用户"

**没验证的**:数据层。MCP 真连被 D39.9 明确划出 M2 范围(connectors 的 MCP_SERVERS=0),征信 URL 全是虚构的 `.example.com`,**报告里的数据是和 AI 一起虚构的**。

所以 README 那句"这条路是通的",指的是机制链,不含真实数据接入。当时敢在这一层下结论,是因为要回答的问题("CC 的 plugin 生态模式能不能在自建 harness 上复现")到方法论执行这层就已经有答案了;数据接入是另一个问题域的事。

## 两个时刻

- **终端时刻(6-07)**:自己写的 plugin,工作在自己写的 harness 上,产出一份看上去很专业的信审报告。三个月的两条线(build-my-own-harness、finance-skills)在这一屏合流。当天原话:"我想要做的事:harness 的基座可以接上一层的 plugin,这个可以去到各个垂直行业——现在这一条链路已经跑通了。"
- **用户时刻(D38.8)**:dogfood 关门后,以真实用户身份用空参数 `/<skill>` 打 qwen3.7-max,吃了 400(thinking-mode 拒收 2-message envelope)。修复走了协议级(synth envelope 恒为 3 消息)而非 provider 特判——"自己当自己 harness 的用户"暴露了 dogfood 脚本覆盖不到的路径。

## 指针

- 机制层逐步证据:OH 仓 `learnings/phase-18.md` §1(setup / 碰撞测试 / 三个 drift)、`learnings/phase-19.md` §1(双 plugin tree / plugin_discovered 事件 / namespaced 触发)
- 边界决策:OH 仓 `decisions/38-phase-18-boundary.md`、`decisions/39-phase-19-boundary.md`(含 D39.9 的 .mcp.json 出 scope)
- 本仓:`01-tradeoffs.md`(造 plugin 时的 5 条架构决策)、`PLAYBOOK.md`(事后抽的跨行业方法论)
