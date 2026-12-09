[技术专题](README.md)　/　导购 Agent　/　08

# 进程中断以后，哪些任务应该继续？

同一次中断，可能发生在规划刚完成、工具已经返回、会话已经更新这三个位置。恢复时先检查任务版本和用户是否取消，再根据已经保存的结果决定从哪里继续。

### 三个断点，检查同一件事

在隔离 Redis 上使用固定模型输出和真实 Go MCP 查询，分别强制停止子进程。恢复后将展示商品与正常请求逐项对比。

| 中断位置 | 重点核对 | 恢复结果 |
| --- | --- | --- |
| 规划完成后 | 已有规划是否可复用 | 6 件商品，顺序一致 |
| 工具结果保存后 | 是否重复查询目录 | 6 件商品，顺序一致 |
| 会话写入后、发布前 | 是否重复提交本轮状态 | 6 件商品，顺序一致 |

三个样本每次都只记录到一次实际目录查询。固定模型输出让这组实验能单独检查恢复逻辑。

### 另外两组故障实验如何计算恢复率

| 对象 | 命中故障 | 应自动恢复 | 实际恢复 |
| --- | ---: | ---: | ---: |
| Agent 子进程，模拟工具与存储 | 5 | 3 | 3 |
| Java 命令服务，模拟交易账本 | 18 | 9 | 9 |

用户取消和会话版本变化各 1 例，均不应继续执行旧任务。模拟账本中，只有声明但未提交、服务持续不可用、明确被拒绝各 3 例，单列观察。遇到交易结果不明，先用原业务键查询已有结果，避免把不确定状态当成新交易。

### 如何复验

按[故障矩阵说明](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/tests/guide_fault_matrix/README.md)分别运行子进程与模拟账本测试。先看故障是否真的命中，再看恢复资格、最终业务状态与重复操作次数。两组计时起点不同，成功样本也很少，最近秩 P95 在这里等于各组最大值。

**公开源码与测试**　[检查点](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/checkpoint.py) · [恢复测试](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/tests/test_search_agent_v2_recovery.py) · [导购服务说明](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/docs/GUIDE_AGENT.md)

---

[返回专题目录](README.md)
