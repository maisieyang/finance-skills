---
name: cross-verify-application
description: |
  将客户填报的申请单与征信报告 + 银行核心系统 + 内部黑名单数据做一致性核对，
  输出不一致项清单与建议追问问题。同时输出 verified_income_monthly 供 apply-credit-rules
  做 DBR 计算。

  STATUS: **DRAFT / STUB** —— 待 MyBank 一致性核对专家组评审后填充内容。
---

# 申请单跨数据一致性核对（待填充）

> ⚠️ 本 skill 处于 **占位状态（stub）**。下一轮 sprint 由风控部 + 客户经理部联合评审后填充。
>
> 不要在生产环境调用本 skill —— 当前实现返回 mock 数据。

## 待填充的核对维度

### 申请单 vs 征信报告

- 姓名（精确匹配）
- 身份证号（精确匹配 + 校验码验证）
- 户籍 / 居住地址（关键字匹配 + 地址解析）
- 工作单位（关键字匹配 + 企查查反查）
- 配偶信息（一致性）

### 申请单 vs 内部核心系统

- 当前持有产品列表
- 历史申请记录
- 历史拒绝原因
- 内部白名单 / 黑名单状态

### 申请单 vs 流水（收入核实）

- 月收入申报值 vs 近 6 个月流水均值
- 工资发放单位 vs 申请单填报单位
- 收入稳定性指标（变异系数 / 断流月份数）

### 申请单 vs 内部黑名单

- 直接命中
- 关联人命中（配偶、直系亲属、经营关联人）
- 历史关联交易黑名单

## 输出 Schema（待定）

```json
{
  "inconsistencies": [],
  "verified_income_monthly": null,
  "income_verification_method": null,
  "suggested_follow_up_questions": [],
  "high_risk_inconsistencies": []
}
```

## 审批状态

- DRAFT v0.0.1
- 未经评审
- 未授权生产使用
- 负责人：[TBD]
- 计划评审日期：[TBD]
