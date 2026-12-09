[技术专题](README.md)　/　交易后端　/　01

# 秒杀接口返回成功，订单就建好了吗？

用户拿到受理编号时，库存服务可能还没收到预占命令。要衡量建单能力，得沿着同一个编号，追到订单在 MySQL 提交的时刻。

![资格校验、受理请求、转发预占、库存回执、事务建单与结果查询](../diagrams/flash-sale.svg)

[编辑流程图](../diagrams/flash-sale.drawio)

### 两道关口分别控制什么

Redis Lua 在一次操作中检查用户资格并预扣活动名额，减少同一用户反复抢购。交易服务保存请求后，通过 RocketMQ 转发预占命令。库存服务按操作编号处理，只有收到成功回执，交易服务才会在本地事务中写订单、更新请求。重复查询沿用原请求编号。

### 30 分钟内实际提交了多少单

复核历史压测记录，1,800 秒内提交 **1,493,262 单，平均 829.59 TPS**。第 18 分钟最低，47,858 单除以 60 秒得到 797.63 TPS。从请求发起到建单提交的 P95 为 1.272 秒。

![30 个分钟窗口的实际建单吞吐](../diagrams/flash-throughput.svg)

窗口结束后继续处理，最终记录了 1,494,000 个受理并建单的不同请求。收尾快照中还有 **854,577 笔**待支付订单已到期，尚未取消。这次测量只说明建单吞吐，取消队列能否跟上仍要单独验证。

### 如何复核

用同一个起止时间框定 30 个分钟窗口。按订单提交时间分桶，去重后相加，再除以 1,800 秒。另按请求编号关联入口与提交时间，计算耗时分位数。最后核对到期待取消的订单数，避免把异步积压漏掉。

**公开源码与测试**　[受理与查询](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/flashsale/FlashSaleService.java) · [库存消息](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/flashsale/FlashSaleStockRocketMq.java) · [事务建单](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/flashsale/FlashSaleOrderPersistenceService.java)

---

[下一篇 · 支付消息丢在进程里怎么办](02-payment-recovery.md)
