[技术专题](README.md)　/　交易后端　/　02

# 支付已落库，消息还没发出，进程退出了怎么办？

一次故障注入中，模拟渠道已经扣款，交易侧订单却仍为待支付。此时最关键的问题是，重启后能否找到原事件，并确认它有没有生效。

![支付与事件同事务保存，重启后重投，交易侧按事件编号记录回执](../diagrams/payment-recovery.svg)

[编辑流程图](../diagrams/payment-recovery.drawio)

### 断点两侧都要留下记录

支付服务把支付状态和待投递事件放进同一个本地事务。进程重启后，投递任务可以根据原事件编号继续发送。交易服务处理事件时，在同一个事务中更新订单并保存回执。遇到重复消息，先按事件编号查回执，再向支付侧返回已有结果。

### 一次真实进程中断的前后状态

| 核对项 | 中断前 | 重启并收到业务确认后 |
| --- | --- | --- |
| 订单状态 | 待支付 | 已支付 |
| 原事件发送次数 | 0 | 1 |
| 业务处理结果 | 尚未确认 | `APPLIED` |
| 交易侧回执 | 尚未投递 | 1 条 |

从重启到观测到确认用时 **10.469 秒**。再次投递相同事件后，最终仍只有一笔模拟渠道扣款和一条交易回执。

### 如何复验

在隔离环境预置一笔待支付秒杀订单，分别启动支付、交易和库存进程，使用 RocketMQ 传递事件。测试程序提交模拟渠道的签名回调，在支付事务提交后、首次发送前结束支付进程。重启并重放原事件，按上表对账。

这次记录只覆盖一个故障点和一个样本。10.469 秒包含服务重启等待，不能推算恢复时延分布。

**公开源码与测试**　[支付事件存储](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/payment/PaymentEventStore.java) · [消息处理](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/payment/TradePaymentConsumer.java) · [交易回执](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/payment/TradePaymentOrders.java)

---

[下一篇 · 两级缓存为什么还会读到旧值](03-cache.md)
