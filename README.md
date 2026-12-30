# today-saas-msa-review

```yaml
skill: saas-msa-review
repo: https://github.com/AlibabaDamo888/today-saas-msa-review
for: Today (todayai.cn) local skill
category: legal
what: "专门审 SaaS/订阅协议：自动续约与取消窗口、涨价机制、数据导出与可迁移性、可用性 SLA、分处理者与 AI 权利。"
use_when:
  - "买 SaaS 要签 MSA"
  - "要查自动续约和涨价条款有没问题"
  - "SaaS 合同里的数据、SLA 条款看不清"
not_for:
  - "一次性商品采购合同"
  - "已经签了想维权"
triggers:
  - "审下这份 SaaS 合同"
  - "自动续约条款有没有问题"
  - "涨价条款能接受吗"
  - "SLA 达标吗"
skill_path: ~/.today/skills/user/saas-msa-review/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-saas-msa-review.git ~/.today/skills/user/saas-msa-review
commands:
  - "读 references/upstream-skill.md 的完整流程（anthropics/claude-for-legal）"
input: "SaaS 合同文本 + 角色 + 适用法"
output: "SaaS 专项审阅表 + 红线措辞 + 阻断项"
runtime: "纯提示词"
upstream: https://github.com/anthropics/claude-for-legal
upstream_stars: "10348"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)（2026-12-28：10348 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-saas-msa-review.git ~/.today/skills/user/saas-msa-review
```

「审下这份 SaaS 订阅协议，尤其看自动续约条款」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)

## 许可证

Apache-2.0，见 `LICENSE`。
