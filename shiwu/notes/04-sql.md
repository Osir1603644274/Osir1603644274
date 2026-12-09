[技术专题](README.md)　/　交易后端　/　04

# 商品筛选快了 616 毫秒，用户也会早 616 毫秒看到结果吗？

在“1000 元以下苹果手机”的隔离对照中，**筛选 SQL 的 P95 从 754.35 ms 降至 138.58 ms**。同一批请求的整轮 HTTP P95 却从 34.177 秒变为 34.352 秒。

![商品筛选和整轮 HTTP 的 P95 对比，两组耗时分别按毫秒和秒展示](../diagrams/sql-latency.svg)

### 联合索引省掉了哪一步

在 7,637,055 行商品表副本上，对照品牌索引和 `(brand, category_l3, price_minor)` 联合索引。只按品牌定位时，还要在该品牌商品中检查品类和价格。组合索引先定位品牌与三级品类，再沿价格顺序扫描预算范围。来源、在售状态、币种等条件仍然要校验。

### 先证明两组找的是同一批商品

实验服务取消目录截断。两组都返回全部 **1,687 个 ID**，在该范围内做关键词与向量召回，融合后取前 100 件精排。每组预热两次，再随机安排 40 对请求的先后顺序。逐轮比对候选集合和最终 10 件商品的顺序，均一致。

### 为什么整轮差异不显著

模型规划占整轮耗时的比例中位数约为 96%。对 40 对样本成对重采样，整轮 P95 差值的 95% 区间约为 **−1.89 至 +5.77 秒**，包含零。两段耗时的 P95 也可能来自不同请求。

复验时，可用 `EXPLAIN ANALYZE` 比较索引选择和实际扫描行数，再分别记录 SQL 与 Agent HTTP 耗时。该计时不含浏览器与前端代理。公开版目录接口设有候选上限，直接调用默认接口无法复现本次全量候选实验。

**公开源码与测试**　[目录筛选 SQL](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/product/GuideCatalogController.java) · [范围条件](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/catalog_scope.py) · [检索入口](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/runtime.py)

---

[下一篇 · Skill 应该由谁选择](05-agent-loop.md)
