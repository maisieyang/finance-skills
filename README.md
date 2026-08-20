# finance-skills

> 用模拟信审 Plugin 验证「横向 Harness + 垂直能力包」路径。

## 为什么做这个项目

在[《拆解 Anthropic 的产品逻辑》](https://github.com/maisieyang/writing/blob/main/anthropic-product-logic.md)中，我梳理了 Anthropic 的产品体系，也由此理解了 Plugin 对商业的重要性：它把专业知识与技能封装成可安装、可售卖、可独立版本管理的产品单元，是专业能力商业化的一种表达方式。

但当时我还缺少两样东西：

1. **技术答案**：Plugin 到底是什么？
2. **一手体感**：只有亲手构建一个 Plugin，才能真正理解这套抽象如何工作。

为此，我参考 Anthropic 的 [financial-services](https://github.com/anthropics/financial-services)，写了一个模拟信审 Claude Code-format Plugin，再把它接入自己构建的 [OpenHarness](https://github.com/maisieyang/build-my-own-harness)。整个发现、加载和执行过程没有增加任何信审专用代码。

做完之后，Plugin 对我不再是一个抽象概念。技术上，它本质是对知识和专业能力的封装：Skill 沉淀方法论，Agent 组织工作流，connectors 连接数据与工具，权限声明划定执行边界；Harness 只负责通用运行机制。

## 怎么接入 OpenHarness

从本仓库根目录将两个 Plugin 复制到 OpenHarness：

```bash
mkdir -p ~/.openharness/plugins
cp -r mybank-credit-risk/plugins/credit-report-reviewer \
  ~/.openharness/plugins/credit-report-reviewer
cp -r mybank-credit-risk/plugins/credit-bureau-connectors \
  ~/.openharness/plugins/credit-bureau-connectors
```

确认安装并启动会话：

```bash
oh plugins list
oh chat --enable-plugins
```

在会话中查看并触发 Skill：

```text
/skills
/credit-report-reviewer__parse-credit-report 申请号12345
```
