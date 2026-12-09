![袁明珠 Mingzhu Yuan · Java 后端与 AI Agent 开发 · 北京航空航天大学 2028 届](assets/profile.png)

我在北京航空航天大学读电子信息硕士，主要做 **Java 交易后端** 和 **AI 导购**。在拾物商城里，我关注两个问题。导购给出的推荐能不能查到依据？下单超时后，怎样确认订单到底有没有建成？

## [拾物商城](https://github.com/Osir1603644274/ecommerce-shopping-agent)

[交易后端](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/docs/demo/backend/README.md)　 /　 [导购 Agent](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/docs/demo/agent/README.md)　 /　 [商城前端](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/docs/demo/frontend/README.md)　 /　 [项目图册 ↗](shiwu/overview.pdf)　 [演示视频 ↗](shiwu/media/demo.mp4)

[![拾物导购实录 · 预算内选手机，展开实测来源](shiwu/media/guide.gif)](shiwu/README.md)

用户说“京东 3000 元以内适合打游戏的手机”。导购先查预算内的商品，再核对具体型号、游戏负载和帧率来源。京东价格来自历史采集，本地商城商品可进入订单预览。

| 我遇到的问题 | 怎样验证 |
| --- | --- |
| [秒杀请求已经受理，什么时候才算建单成功？](shiwu/notes/01-flash-sale.md) | 按 MySQL 提交时间统计每分钟建单量，另查未完成的到期取消任务。 |
| [库存回执丢失，能不能再扣一次？](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/docs/demo/backend/README.md) | 用原命令编号回查预占结果，区分失败和结果未知。 |
| [怎么让模型知道“刚才的前三款”指谁？](shiwu/notes/07-memory.md) | 保存用户实际看到的商品顺序，按编号查证据。 |
| [筛选 SQL 快了，导购也会更快吗？](shiwu/notes/04-sql.md) | 交替运行 40 对相同请求，分别比较 SQL 和整轮响应的 P95。 |

[全部技术专题](shiwu/notes/README.md)　 ·　 [架构图与产品实录](shiwu/README.md)　 ·　 [项目演进与早期笔记](projects.md)

## [大规模个性化召回 · TencentGR-1M](https://github.com/Osir1603644274/tencentgr-retrieval)

在约 478 万件候选上研究个性化召回。分阶段评估 U2 和多路融合，并分析为什么整体指标上升后，长尾商品的召回仍未达到预期。

[个性化召回实验](https://github.com/Osir1603644274/tencentgr-retrieval/blob/main/reports/PHASE2_FINAL_RESULT.md)　 ·　 [多路融合与长尾分析](https://github.com/Osir1603644274/tencentgr-retrieval/blob/main/reports/PHASE3_FINAL_RESULT.md)
