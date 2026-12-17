<!-- Layout references: https://github.com/anmol098/anmol098 and https://github.com/innng/innng -->
<img align="right" width="26%" src="./profile/fox.webp" alt="戴着耳机在森林里写代码的小狐狸">

<p align="center">
  <img src="./header.svg" alt="Hello, world!" width="65%"><br>
  <strong>2027 届软件工程应届生</strong><br>
  后端开发 · AI 应用
</p>

<p align="center">
  <img src="./profile/skills.svg" alt="Java / Python / Spring / FastAPI / Vue / MySQL / Redis / RabbitMQ / Docker" width="57%">
</p>

```python
stack = dict(
  java="Spring Boot",
  python="FastAPI",
  ai="RAG + MCP",
  db="MySQL + Redis",
)
```

### 实习经历

**全栈开发实习 · 智能工单助手**

我把约 800 条历史工单和常见问题整理成知识库，设计了能给出处理建议、标明原文出处的 RAG 问答流程。遇到证据不足的问题，助手会转交人工复核。

为了让客服换个说法也能找到相似案例，我结合问题改写、关键词与向量混合检索、结果重排，把离线测试集上的 **Recall@5 从约 81% 提升到 93%**。

**后端开发实习 · 高并发活动系统**

用户连点两次，或者网络超时后自动重试，同一笔请求都只能扣一次库存。我负责接口幂等和库存一致性设计，用请求标识识别重复提交，并用 Redis 和 Lua 保证资格校验与库存扣减原子执行。

上线前，我参与了异常场景测试和并发压测。核心接口在压测中稳定达到 **约 2,300 QPS**，测试期间未发现超卖或重复扣减。

### 精选项目

<p align="center">
  <a href="https://github.com/WanAn9966/Luck-Flow"><img width="390" src="./profile/Luck-Flow.svg" alt="Luck-Flow · 企业活动管理系统，包含后台管理与 H5 活动页。"></a>
  <a href="https://github.com/WanAn9966/zhang-ai-agent"><img width="390" src="./profile/zhang-ai-agent.svg" alt="zhang-ai-agent · 检索知识库、调用工具，支持流式对话和会话记忆。"></a>
  <br>
  <a href="https://github.com/WanAn9966/ai-customer-service"><img width="390" src="./profile/ai-customer-service.svg" alt="ai-customer-service · 电商售后客服，支持订单查询、政策问答和人工确认。"></a>
  <a href="https://github.com/WanAn9966/Devil-Roulette"><img width="390" src="./profile/Devil-Roulette.svg" alt="Devil-Roulette · Java 控制台回合制游戏，包含人机对战和道具系统。"></a>
</p>

<details>
<summary><strong>更多技术细节</strong></summary>

- **后端开发**　常用 Spring Boot、FastAPI，擅长 MySQL 慢查询调优。
- **并发与异步**　用 Redis 做缓存和限流，熟悉 RocketMQ 和 Celery。
- **AI 应用**　熟悉 Spring AI、LangGraph，擅长 RAG 混合检索与重排。
</details>

### 贡献记录

<p align="center">
  <img src="https://streak-stats.demolab.com?user=WanAn9966&amp;theme=react&amp;hide_border=true&amp;background=17211F&amp;stroke=555967&amp;ring=A8C89E&amp;fire=FFAA68&amp;currStreakLabel=A8C89E&amp;sideLabels=FFFFFF&amp;dates=A5ADBA&amp;disable_animations=true" alt="GitHub 贡献总数、当前和最长连续贡献天数" width="495">
</p>
