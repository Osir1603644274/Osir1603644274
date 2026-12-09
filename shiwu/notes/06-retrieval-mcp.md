[技术专题](README.md)　/　导购 Agent　/　06

# 批量查询接入 MCP，要为每件商品调用一次工具吗？

一次报价请求可以携带 10 个商品 ID。模型选择批量工具，Java 商品服务仍按一批处理。这样可以单独测量接入 MCP 增加的时间。

![明确目录条件与 BM25、DPR 双路召回是两个候选入口，共用后续精排](../diagrams/retrieval.svg)

[编辑流程图](../diagrams/retrieval.drawio)

### 哪些商品进入这批请求

快速检索启用本地商品服务、且有可用目录条件时，Java 接口按条件筛选，最多返回 160 个候选 ID，直接送入后续排序。其他查询走 BM25 倒排索引与 DPR 向量召回。RRF 将同一商品在两路的名次换算成分数并相加，再补入两路前列遗漏的候选。

两条路径都批量读取本地商品资料。设有预算时，先核对报价再精排。无预算时，先精排再核对靠前商品的报价。最多 100 件参加交叉编码器打分，最终返回最多 10 件商品数据，由前端生成卡片。

### 接入代价有多大

![四个 Java 接口的直连与 MCP 计时结果](../diagrams/mcp-latency.svg)

每个接口对照 20 对。10 件商品的批量报价 P95 从 **24.428 ms 变为 32.537 ms**。另用“1000 元以下苹果手机”做 20 对完整请求，直连与 MCP 的整轮 P95 分别为 **4.043 秒和 4.132 秒**。20 对的商品顺序、价格、约束和工具调用次数均一致。

### 如何复验

预热两条路径，轮换执行顺序。固定商品 ID、批次大小与输入，比较业务字段时忽略报价采集时间戳。接口计时和整轮计时分别统计。这里测量的是本地读请求，不能据此推算远程网络下的开销。[联合索引实验](04-sql.md)使用了不同的候选规模与推理配置。

**公开源码与测试**　[候选入口](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/runtime.py) · [融合与排序](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/ranking.py) · [Java MCP 工具](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/java_mcp_server.py) · [批量调用测试](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/tests/test_search_agent_v2_java_mcp.py)

---

[下一篇 · 如何区分本轮条件、账号偏好和历史订单](07-memory.md)
