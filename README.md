# Python asyncio 入门到 Agent 开发实战

面向已掌握普通 Python 函数的开发者，通过 agent 开发场景系统学习 `asyncio`。

## 内容

[asyncio_agent_guide.md](asyncio_agent_guide.md) — 从基础概念到高级模式的完整指南，涵盖：

- 协程、事件循环、Task 的工作原理
- 并发执行 LLM 调用、工具调用、检索服务
- 超时与取消处理
- Semaphore 限流
- Queue 生产者-消费者模式
- 流式输出 (async for)
- 同步代码桥接 (to_thread)
- 错误处理策略

[asyncio_agent_examples.ipynb](asyncio_agent_examples.ipynb) — 可运行的 Jupyter Notebook，包含全部代码示例和一个迷你 agent 编排示例。

## 使用

```bash
# 启动 Jupyter Notebook
jupyter notebook asyncio_agent_examples.ipynb
```

指南和 notebook 配套使用，建议先浏览指南建立概念，再在 notebook 中交互式运行示例。
