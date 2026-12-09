# 从商户查询到购物决策

[返回主页](README.md)　 ·　 [拾物商城](https://github.com/Osir1603644274/ecommerce-shopping-agent)　 ·　 [工程专题](shiwu/notes/README.md)

早期原型用商户查询验证模型能否正确选工具。拾物把问题向前推进了一步。商品目录来自不同服务，模型还要区分哪些信息足以支持推荐、哪些操作必须交给用户确认。

| 问题 | 早期原型 · MingTest | 拾物商城 |
| --- | --- | --- |
| 怎样让模型使用真实数据？ | [商户详情工具](https://github.com/Osir1603644274/MingTest/blob/main/docs/learning-notes/2026-06-24/get-shop-detail-tool.md) | [目录查询与 MCP](shiwu/notes/06-retrieval-mcp.md) |
| 怎样延续上一轮需求？ | [多轮会话记忆](https://github.com/Osir1603644274/MingTest/blob/main/docs/learning-notes/2026-06-25/multi-turn-session-memory.md) | [预算、指代与实际展示顺序](shiwu/notes/07-memory.md) |
| 推荐依据来自哪里？ | [评论检索评测](https://github.com/Osir1603644274/MingTest/blob/main/docs/learning-notes/2026-06-26/rag-evaluation-baseline.md) | [型号映射与实测来源](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/datasets/knowledge/jd-phone-guide/README.md) |
| 服务中断后，任务进度怎么保留？ | [早期服务结构](https://github.com/Osir1603644274/MingTest/blob/main/docs/project-guide.md) | [检查点与中断恢复](shiwu/notes/08-recovery.md) |

### 代码和实验记录

- [拾物商城](https://github.com/Osir1603644274/ecommerce-shopping-agent) 收录交易服务、交互界面和导购实现。三部分共用一套商品与订单流程。
- [本地生活原型](https://github.com/Osir1603644274/MingTest) 保留早期服务和学习笔记。复现时使用该仓库自己的依赖和启动说明。
- [TencentGR-1M 个性化召回](https://github.com/Osir1603644274/tencentgr-retrieval) 使用独立数据集和评测协议。其结果不用于衡量拾物商城的商品检索效果。
