[技术专题](README.md)　/　导购 Agent　/　07

# “第三款”“以后优先大屏”“上次买的”分别去哪里查？

“第三款”需要上一次展示的顺序。“以后优先大屏”需要知道为谁买、买哪类商品。“上次买的”则要核对本人订单。三类信息的来源和写入时机都不同。

![短期会话、长期偏好与历史订单分别进入本轮导购，前两者按规则写回](../diagrams/memory.svg)

[编辑流程图](../diagrams/memory.drawio)

### 三轮对话中，哪些条件应该留下

以下是同一组三轮请求的实际结构化状态。两种工具接入方式各跑了一遍，记录一致。

| 用户输入 | 保留的硬性条件 | 不能据此推断的条件 |
| --- | --- | --- |
| 找苹果手机 | 苹果、手机 | 价格和成色 |
| 一千元以下 | 苹果、手机、预算上限 100,000 分 | 只看二手 |
| 适合打游戏的 | 苹果、手机、预算上限 100,000 分 | 只看全新或二手 |

游戏需求用于评估适用性。表中只列硬性条件。每轮还要保存实际展示的商品顺序，下轮才能把“第三款”还原成具体商品 ID。

### 什么可以跨会话保存

“以后给我爸买手机，大字优先”同时说明了长期意愿、使用人、品类和偏好。符合规则的偏好在本轮完成后按账号保存，用户可以修改或删除。“这次给自己买”只影响当前选择。用户问上次买过什么时，系统在登录后查询本人订单，并关联商品资料。

### 如何复验

分开测试换会话、换使用人、临时覆盖和删除偏好。检查每轮状态与实际工具参数，再用另一个测试账号确认订单与偏好相互隔离。三轮样本只能验证这组具体表述。

**公开源码与测试**　[会话存储](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/conversation_store.py) · [账号偏好](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/account_preferences.py) · [历史订单](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/agent/app/search_agent_v2/purchase_history.py) · [偏好测试](https://github.com/Osir1603644274/ecommerce-shopping-agent/blob/main/tests/test_guide_account_preferences.py)

---

[下一篇 · 中断后从哪里继续](08-recovery.md)
