---
name: saas-msa-review
description: "专门审 SaaS/订阅协议：自动续约与取消窗口、涨价机制、数据导出与可迁移性、可用性 SLA、分处理者与 AI 权利。用户说「审下这份 SaaS 合同」时用。"
metadata:
  version: "today.1"
  today:
    category: legal
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# saas-msa-review（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：买 SaaS 要签 MSA
- **用**：要查自动续约和涨价条款有没问题
- **用**：SaaS 合同里的数据、SLA 条款看不清
- **不用**：一次性商品采购合同
- **不用**：已经签了想维权

## 怎么做

1. 确认你方是买方还是卖方，适用法是什么。
2. 读 playbook.md 对应立场（含 SaaS 专项；缺失用通用起始立场并标待确认）。
3. 逐项查：续约期与取消通知窗口、续约价与涨幅上限、数据导出/删除/留存、可用性 SLA 与赔付、分处理者与 AI 训练权利、责任上限、管辖。
4. 输出：每项现状 vs 你的立场 → 可接受/需改/阻断；给红线句。

## 规则

- 续约与涨价条款单独列醒目；算清提前多少天要发取消通知（区分工作日/自然日）。
- 不替用户算法律后果，拿不准标待律师。
- 数据/AI 权利不清就写清「合同没写」。

**不是法律意见。** 产出是审阅草稿，最终要由律师或负责人拍板；管辖区默认按用户告知的适用法，未告知就先问。上游要求先有团队立场手册（playbook）：放在本技能目录 `playbook.md`（或 `~/.today/skills/user/<本技能>/playbook.md`）；没有就先按通用起始立场审并标出「待律师确认」，不硬编阈值。
