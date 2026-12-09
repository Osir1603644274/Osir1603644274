![拾物商城 · 从多轮选购到订单履约](../assets/home.png)

[返回个人主页](../README.md)　 ·　 [打开源码](https://github.com/Osir1603644274/ecommerce-shopping-agent)　 ·　 [11 页项目图册](overview.pdf)　 ·　 [96 秒视频](media/demo.mp4)　 ·　 [技术专题](notes/README.md)

## 从搜索到比较

下面是本地演示版的三个独立访客对话。动图和视频由真实页面记录剪辑，等待时间已压缩。公开源码、演示环境和各项实验的版本有差异，具体条件见各篇专题。演示只查询商品，没有下单或支付。

### 01　查找本地商品

“帮我找一款保温杯。” 展开执行过程，可以核对传给检索工具的词和返回的商品。商城商品使用本地演示价。

[![保温杯搜索与商品卡片](media/local-search.gif)](media/local-search.png)

[初始页面](media/welcome.png)　 ·　 [保温杯检索结果](media/local-search.png)　 ·　 [上下文构建](media/context.png)　 ·　 [商品召回明细](media/retrieval.png)

<details>
<summary>查看保温杯检索经过的工具</summary>

![工具决策与结果回填](media/loop.gif)
</details>

### 02　预算内选手机

“京东 3000 元以内适合打游戏的手机。” 先看型号和历史采集价，再展开游戏实测条件。不同测试的画质、游戏和时间有差异，不能直接按帧率高低排出名次。

[![查看游戏手机推荐依据](media/guide.gif)](media/evidence.png)

[推荐结果](media/guide.png)　 ·　 [实测依据与来源](media/evidence.png)　 ·　 [Skill 详情](media/skill.png)

[工具选择与证据校验](notes/05-agent-loop.md)　 ·　 [批量检索和 MCP](notes/06-retrieval-mcp.md)

### 03　比较刚才展示的商品

“京东有华为手机吗？” 接着问“请对比刚才推荐的前两款的价格”。两件商品是同一型号的不同配色，历史采集价均为 2,099 元。

[![再次提问后按展示顺序生成比较表](media/compare.gif)](media/compare.png)

[比较表](media/compare.png)　 ·　 [多轮引用与记忆](notes/07-memory.md)

## 系统图解

| 读图 | 问题 | 可编辑源文件 |
| --- | --- | --- |
| [系统架构](diagrams/system.svg) | 哪些调用经过导购服务，哪些直接进入交易系统？ | [draw.io](diagrams/system.drawio) |
| [秒杀建单](diagrams/flash-sale.svg) | 请求已受理，什么时候算建单成功？ | [draw.io](diagrams/flash-sale.drawio) |
| [支付恢复](diagrams/payment-recovery.svg) | 支付落库后，谁负责补发消息？ | [draw.io](diagrams/payment-recovery.drawio) |
| [导购循环](diagrams/agent-loop.svg) | 收到工具结果后，模型怎样决定下一步？ | [draw.io](diagrams/agent-loop.drawio) |
| [商品检索](diagrams/retrieval.svg) | 目录筛选与混合召回分别在什么条件下使用？ | [draw.io](diagrams/retrieval.drawio) |
| [会话与偏好](diagrams/memory.svg) | 商品引用、长期偏好和本人订单如何区分？ | [draw.io](diagrams/memory.drawio) |

[建单吞吐](notes/01-flash-sale.md)　 ·　 [缓存竞态](notes/03-cache.md)　 ·　 [筛选 SQL 与整轮耗时](notes/04-sql.md)　 ·　 [MCP 调用开销](notes/06-retrieval-mcp.md)
