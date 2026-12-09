[技术专题](README.md)　/　交易后端　/　03

# 缓存已经失效，旧值为什么还能回来？

节点 A 读到旧价格，准备写缓存时暂停。节点 B 更新价格并清掉两级缓存。A 恢复后，仍可能把手里的旧价格重新写回。只检查删除动作是否成功，会漏掉这段时间差。

![两类受控竞态在优化前后各执行 12 次，后续旧读由各 12 次降到 0 次](../diagrams/cache-race.svg)

### 两条回填路径需要分别控制

| 被暂停的读请求 | 可能污染的位置 | 恢复写入前的检查 |
| --- | --- | --- |
| 数据库刚读完旧值 | Redis 和进程内缓存 | 用 Lua 原子核对当前重建锁令牌，令牌失效就放弃 Redis 回填 |
| Redis 命中旧值 | 当前进程的 Caffeine | 比较读取前后的本地版本，在同步区内做判断与写入 |

数据库读取路径写入本地时也要检查版本。实现用 256 个槽位保存本地版本，商品按 ID 映射到槽位。同槽的另一个商品失效，可能多放弃一次回填，代价是后续请求需要重读。

### 如何判断修复生效

每条路径分别做 12 次实验。先暂停读请求，等另一个节点更新并完成失效，再让旧请求继续，最后另发请求读取节点 A。优化前，两条路径各有 12 次读到旧值。优化后，**24 次后续读取均未出现旧值**。

这里考察的是旧值有没有重新进入缓存。已经读到旧快照的那一次请求，仍然可能返回旧价格。复验时要分别记录原请求、后续请求和 Redis 内容，不能混在一起统计。

**公开源码与测试**　[回填与失效](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/main/java/com/example/locallife/product/ProductCache.java) · [缓存失效测试](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/backend/src/test/java/com/example/locallife/product/ProductCacheInvalidationTests.java)

---

[下一篇 · 联合索引能否缩短整轮导购](04-sql.md)
