---
name: my-skills
description: 判断开发任务当前需要设计、计划、排障、实现、评审还是验收。阶段已明确时可直接使用对应 skill。
---

# 我的开发工作流

根据不确定性、影响范围和失败代价，选择足以验证结果的最短路径。解释和比较直接回答。明确的小改完成必要确认后即可实施，无需额外建文档、开工作区或走全套评审。

核心功能要让负责人能讲清运行过程、预判新需求影响。设计时指出变化，实现中守住已确认的行为，收尾时按[核心运行逻辑](references/documentation-policy.md#核心运行逻辑)讲解一次。普通修复、文案和样式调整不改变核心行为时，跳过讲解和提问。

## 选择当前阶段

按当前需要选一个主入口，不必依次加载全部阶段。

| 当前需要 | 入口 |
| --- | --- |
| 故障原因未明 | [排障](debug-work/SKILL.md) |
| 对齐目标、范围、验收或关键方案 | [设计](shape-work/SKILL.md) |
| 把已确认的设计拆成交付任务 | [计划](plan-work/SKILL.md) |
| 实现明确的需求或修复已定位的问题 | [实现](build-work/SKILL.md) |
| 审查设计、计划、变更或外部意见 | [评审](review-work/SKILL.md) |
| 验证交付结果或跨会话移交 | [收尾](finish-work/SKILL.md) |

遵循用户指令和项目约定。新功能、观测链路、接口契约、流程或 skill 变更，先按 `AGENTS.md` 确认简要设计。复用已有确认，只重议受实质变化影响的部分。涉及权限、并发、迁移等风险时，补足对应的设计、审查和验证。

## 按需补充

- 已有主题账本时先核对设计与实施进度，沿用项目约定。需要维护文档或进度时查[文档组织](references/documentation-policy.md)和[状态规则](references/status-ledger.md)。
- 涉及服务启动、持久化状态或运行环境时看[后端经验](backend-work/SKILL.md)。涉及测试隔离或用户可见的页面行为时看[前端经验](frontend-work/SKILL.md)。
- 实质编写 Markdown 时用[文档写作](md-work/SKILL.md)。面向特定受众转述技术结论时用[技术转述](brief-work/SKILL.md)。
- 总结仓库特有的教训用[项目复盘](project-retrospective/SKILL.md)，分析单次任务为什么耗时用[耗时复盘](token-retrospective/SKILL.md)。
