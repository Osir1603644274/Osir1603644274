[技术专题](README.md)　/　导购 Agent　/　05

# 查一款手机，也要加载选购指南吗？

“有没有这款手机”只需要目录结果。“哪一款更适合打游戏”还需要比较依据。把加载指南做成独立工具之后，可以从工具回执判断模型何时真的使用了它。

![首次模型决策、校验、工具执行、回执回填与发布结果的循环](../diagrams/agent-loop.svg)

[编辑流程图](../diagrams/agent-loop.drawio)

### 模型提议动作，程序核对执行条件

首次规划保留两部分。`update` 提议修改哪些购物条件，`decision` 指定下一步动作和参数。系统提示词列出可用 Skill 的名称与适用场景。调用 `load_skill` 后，详细指令才随工具回执进入上下文。

程序按阶段核对可用工具、参数、权限和剩余调用次数。一次读取多部手机时，按实际读取件数计算成本。模型看到带调用编号的结果后，可以继续查询、选择展示内容或追问。发布前再核对商品编号与证据来源。

### 一次改动暴露了两个问题

隔离环境用同一 Qwen3-4B 量化模型和规划 LoRA，复查从两个会话起点分出的 5 个用例。**加载指南从 5 次降到 1 次**，最终商品 ID 与顺序保持一致。游戏推荐多了一次独立决策。

第一次拆分后，检索只取了 10 件低价商品，缺少游戏实测资料。模型又在只剩两次读取机会时请求了三件详情。后续把候选数量和展示数量分开，并根据剩余次数更新详情上限。恢复了三条游戏实测引用，散热证据不足的部分保留为未知。

### 如何复验

固定首轮请求数据，逐一记录工具名、实际读取件数、引用和展示顺序。该实验也调整了提示词和候选策略，5 例结果只反映这组改动的合并效果。下方链接提供公开版的规划与 Skill 入口，图中展示的是隔离实验流程。

**公开源码与测试**　[运行入口](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/runtime.py) · [Skill 目录](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/skills.py) · [规划测试](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/tests/test_guide_skills_planning.py)

---

[下一篇 · 商品检索与 MCP 的额外耗时](06-retrieval-mcp.md)
