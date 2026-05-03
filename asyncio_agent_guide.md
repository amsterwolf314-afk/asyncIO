# Python asyncio 入门到 Agent 开发实战

这份笔记面向已经会写普通 Python 函数、现在想掌握 `asyncio` 的开发者。背景重点放在 agent 开发：并发调用 LLM、工具、检索服务、数据库、浏览器自动化接口，以及处理超时、取消、限流和流式结果。

## 1. 先建立直觉

`asyncio` 解决的问题不是“让 Python 代码变成多核并行”，而是“当程序在等待外部东西时，不要傻等”。

典型等待包括：

- 等 LLM API 返回
- 等向量数据库检索返回
- 等 HTTP 工具接口返回
- 等浏览器页面加载
- 等文件、网络、数据库响应

普通同步代码像这样：

```python
result1 = call_llm(prompt1)      # 等 2 秒
result2 = call_search(query)     # 再等 1 秒
result3 = call_tool(args)        # 再等 3 秒
```

如果这些任务互不依赖，理论上总耗时接近最长的那个任务，而不是所有任务时间相加。`asyncio` 让你把“等待时间”重叠起来。

核心概念：

- `coroutine`：协程，由 `async def` 定义，调用后得到一个可等待对象。
- `await`：暂停当前协程，把控制权还给事件循环，等结果回来再继续。
- `event loop`：事件循环，负责调度所有可运行的协程。
- `Task`：被事件循环调度执行的协程。
- `Future`：未来会有结果的对象，底层概念，日常写业务代码较少直接创建。

## 2. 最小语法

```python
import asyncio

async def say_hello():
    await asyncio.sleep(1)
    return "hello"

async def main():
    result = await say_hello()
    print(result)

asyncio.run(main())
```

注意：

- `async def` 函数被调用时不会立刻执行函数体。
- 必须 `await` 它，或者把它包装成 `Task` 交给事件循环。
- 普通 `.py` 文件里常用 `asyncio.run(main())`。
- Jupyter Notebook 里通常已经有事件循环，可以直接在单元格里写 `await main()`。

## 3. `await` 是让出控制权，不是开新线程

```python
import asyncio
import time

async def fake_api(name, delay):
    print(f"{name} start")
    await asyncio.sleep(delay)
    print(f"{name} done")
    return name

async def sequential():
    start = time.perf_counter()
    await fake_api("llm", 2)
    await fake_api("search", 1)
    print("elapsed:", round(time.perf_counter() - start, 2))

asyncio.run(sequential())
```

上面仍然是顺序执行，因为你写的是“先等第一个，再等第二个”。

要并发，需要创建任务：

```python
async def concurrent():
    start = time.perf_counter()

    task1 = asyncio.create_task(fake_api("llm", 2))
    task2 = asyncio.create_task(fake_api("search", 1))

    result1 = await task1
    result2 = await task2

    print(result1, result2)
    print("elapsed:", round(time.perf_counter() - start, 2))

asyncio.run(concurrent())
```

这时两个任务会一起开始，总耗时接近 2 秒。

## 4. `asyncio.gather`: 等一组任务全部完成

`gather` 适合“同时发起一批任务，最后按输入顺序拿结果”。

```python
async def call_tool(tool_name, delay):
    await asyncio.sleep(delay)
    return f"{tool_name} result"

async def main():
    results = await asyncio.gather(
        call_tool("search", 1.0),
        call_tool("weather", 0.5),
        call_tool("calculator", 0.2),
    )
    print(results)

asyncio.run(main())
```

重要特点：

- 返回顺序和传入顺序一致，不是完成顺序。
- 如果某个任务抛异常，默认会让 `gather` 也抛异常。
- 可以用 `return_exceptions=True` 把异常当成结果返回。

```python
async def maybe_fail(name):
    await asyncio.sleep(0.2)
    if name == "bad_tool":
        raise RuntimeError("tool failed")
    return f"{name} ok"

async def main():
    results = await asyncio.gather(
        maybe_fail("search"),
        maybe_fail("bad_tool"),
        maybe_fail("calculator"),
        return_exceptions=True,
    )

    for item in results:
        if isinstance(item, Exception):
            print("error:", repr(item))
        else:
            print("success:", item)

asyncio.run(main())
```

在 agent 场景里，`return_exceptions=True` 很常见。一个工具失败，不一定要让整个 agent 崩掉，可以把失败信息交给后续推理。

## 5. `asyncio.as_completed`: 谁先完成先处理谁

如果你在做多个检索源、多个模型、多个工具调用，有时希望最快的结果先进入后续处理。

```python
async def retrieve(source, delay):
    await asyncio.sleep(delay)
    return f"{source}: docs"

async def main():
    tasks = [
        retrieve("vector_db", 0.8),
        retrieve("web_search", 1.5),
        retrieve("cache", 0.2),
    ]

    for done in asyncio.as_completed(tasks):
        result = await done
        print("got:", result)

asyncio.run(main())
```

`gather` 适合“全部结果都要，顺序要稳定”。`as_completed` 适合“谁先来先用谁”。

## 6. `TaskGroup`: 更结构化的并发

Python 3.11 引入了 `asyncio.TaskGroup`。它适合把一组同生共死的任务放进一个明确作用域里。

```python
import asyncio

async def worker(name, delay):
    await asyncio.sleep(delay)
    print(f"{name} done")

async def main():
    async with asyncio.TaskGroup() as tg:
        tg.create_task(worker("a", 0.3))
        tg.create_task(worker("b", 0.5))

asyncio.run(main())
```

特点：

- 离开 `async with` 时，里面创建的任务都已经结束。
- 如果其中一个任务失败，其他任务会被取消。
- 错误会以 `ExceptionGroup` 的形式向外抛出。

对于 agent 的一个“步骤”，如果多个子任务必须整体成功，`TaskGroup` 比散落的 `create_task` 更容易维护。

## 7. 超时: agent 不能无限等

真实系统里，一次工具调用、一次检索、一次模型请求都应该有超时。

Python 3.11 推荐：

```python
async def slow_tool():
    await asyncio.sleep(10)
    return "done"

async def main():
    try:
        async with asyncio.timeout(1):
            result = await slow_tool()
            print(result)
    except TimeoutError:
        print("tool timeout")

asyncio.run(main())
```

旧写法也常见：

```python
result = await asyncio.wait_for(slow_tool(), timeout=1)
```

区别：

- `asyncio.timeout()` 是上下文管理器，可以包住一段异步逻辑。
- `asyncio.wait_for()` 是包住一个 awaitable。

## 8. 取消: 不是报错这么简单

取消是 asyncio 的核心机制。超时、父任务失败、用户中断，都可能触发取消。

```python
async def long_running_tool():
    try:
        while True:
            print("working...")
            await asyncio.sleep(0.5)
    except asyncio.CancelledError:
        print("cleanup before cancel")
        raise

async def main():
    task = asyncio.create_task(long_running_tool())
    await asyncio.sleep(1.2)
    task.cancel()

    try:
        await task
    except asyncio.CancelledError:
        print("task cancelled")

asyncio.run(main())
```

实践建议：

- 捕获 `CancelledError` 后，做清理，然后 `raise` 重新抛出。
- 不要无意中吞掉取消信号。
- 清理动作可以包括关闭连接、释放浏览器页面、写日志、回收临时资源。

## 9. 限流: `Semaphore`

Agent 经常要同时发很多请求，但外部 API 有并发限制。`Semaphore` 用来控制同时运行的任务数量。

```python
import asyncio
import random

sem = asyncio.Semaphore(3)

async def call_llm(i):
    async with sem:
        delay = random.uniform(0.2, 1.0)
        await asyncio.sleep(delay)
        return f"llm response {i}"

async def main():
    results = await asyncio.gather(*(call_llm(i) for i in range(10)))
    print(results)

asyncio.run(main())
```

这里同时最多只有 3 个 `call_llm` 进入关键区域。

## 10. 队列: `asyncio.Queue`

当 agent 有“生产任务”和“消费任务”时，队列很有用。例如：规划器不断产生 tool call，worker 池不断执行 tool call。

```python
import asyncio

async def producer(queue):
    for i in range(5):
        await queue.put(f"job-{i}")
    await queue.put(None)

async def consumer(queue):
    while True:
        job = await queue.get()
        try:
            if job is None:
                break
            await asyncio.sleep(0.3)
            print("processed", job)
        finally:
            queue.task_done()

async def main():
    queue = asyncio.Queue()
    await asyncio.gather(producer(queue), consumer(queue))

asyncio.run(main())
```

多 worker 版本里，通常会放多个 `None` 作为结束信号，或者在 `queue.join()` 之后取消 worker。

## 11. 异步上下文管理器: `async with`

当资源的进入和退出本身也是异步的，就会用 `async with`。

```python
class AsyncSession:
    async def __aenter__(self):
        print("open connection")
        await asyncio.sleep(0.1)
        return self

    async def __aexit__(self, exc_type, exc, tb):
        print("close connection")
        await asyncio.sleep(0.1)

    async def get(self, url):
        await asyncio.sleep(0.2)
        return f"content from {url}"

async def main():
    async with AsyncSession() as session:
        html = await session.get("https://example.com")
        print(html)

asyncio.run(main())
```

真实库里，HTTP session、数据库连接、浏览器上下文都常见这种模式。

## 12. 异步迭代器: `async for`

流式 LLM 输出、事件流、消息队列，都可能用 `async for`。

```python
async def fake_stream():
    for token in ["Hello", ", ", "async", " world"]:
        await asyncio.sleep(0.2)
        yield token

async def main():
    async for token in fake_stream():
        print(token, end="")

asyncio.run(main())
```

异步生成器用 `async def` 加 `yield` 定义。

## 13. 同步阻塞函数怎么办: `asyncio.to_thread`

如果某个库没有异步版本，而且函数会阻塞，例如 CPU 较轻的文件处理、同步 SDK 调用，可以临时放到线程池：

```python
import asyncio
import time

def blocking_call(name):
    time.sleep(1)
    return f"{name} done"

async def main():
    result = await asyncio.to_thread(blocking_call, "sync sdk")
    print(result)

asyncio.run(main())
```

注意：

- `to_thread` 适合 I/O 阻塞或轻量同步函数。
- 重 CPU 计算不适合靠 `asyncio` 提速，通常考虑进程池、向量化或专门服务。

## 14. Agent 开发中的常见结构

一个简化 agent loop 可能长这样：

```python
async def agent(user_input):
    memory = []

    while True:
        plan = await call_llm_for_next_action(user_input, memory)

        if plan["type"] == "final":
            return plan["answer"]

        tool_calls = plan["tool_calls"]
        tool_results = await asyncio.gather(
            *(run_tool(call) for call in tool_calls),
            return_exceptions=True,
        )

        memory.append({
            "plan": plan,
            "tool_results": tool_results,
        })
```

加上工程化考虑后，通常会变成：

```python
async def safe_run_tool(call, sem):
    async with sem:
        try:
            async with asyncio.timeout(8):
                return await run_tool(call)
        except Exception as exc:
            return {
                "tool": call["name"],
                "ok": False,
                "error": repr(exc),
            }

async def run_agent_step(tool_calls):
    sem = asyncio.Semaphore(5)
    return await asyncio.gather(
        *(safe_run_tool(call, sem) for call in tool_calls),
    )
```

这个结构包含 agent 开发里最常见的几个关注点：

- 并发执行工具
- 限制最大并发
- 给每个工具设置超时
- 把错误转成可继续推理的数据

## 15. 常见坑

### 忘记 await

```python
result = call_llm(prompt)  # 这里得到的是 coroutine，不是结果
```

正确：

```python
result = await call_llm(prompt)
```

### 在 async 函数里用阻塞 sleep

```python
import time

async def bad():
    time.sleep(1)  # 会卡住整个事件循环
```

正确：

```python
async def good():
    await asyncio.sleep(1)
```

### 以为 create_task 会自动等待

```python
asyncio.create_task(do_something())
# main 结束后，后台任务可能也被取消
```

如果任务结果很重要，就要保存任务并等待：

```python
task = asyncio.create_task(do_something())
result = await task
```

### 在 Jupyter 里调用 `asyncio.run`

Notebook 通常已经运行了事件循环，所以更推荐：

```python
await main()
```

普通 `.py` 文件才常写：

```python
asyncio.run(main())
```

## 16. 一张实践决策表

| 需求 | 推荐工具 |
| --- | --- |
| 定义异步函数 | `async def` |
| 等待一个异步结果 | `await` |
| 普通脚本启动异步程序 | `asyncio.run(main())` |
| 后台启动一个任务 | `asyncio.create_task()` |
| 等一批任务全部完成 | `asyncio.gather()` |
| 谁先完成先处理谁 | `asyncio.as_completed()` |
| 一组任务同生共死 | `asyncio.TaskGroup` |
| 控制最大并发数 | `asyncio.Semaphore` |
| 生产者消费者 | `asyncio.Queue` |
| 超时控制 | `asyncio.timeout()` 或 `asyncio.wait_for()` |
| 调用同步阻塞函数 | `asyncio.to_thread()` |
| 流式结果 | `async for` |
| 异步资源管理 | `async with` |

## 17. 建议学习顺序

1. 先熟悉 `async def`、`await`、`asyncio.run`。
2. 再练 `create_task`、`gather`、`as_completed`。
3. 接着学超时、取消、异常处理。
4. 然后补上 `Semaphore`、`Queue`。
5. 最后把它们组合进一个 agent loop。

`asyncio` 最开始难，是因为它把“时间”和“控制权”暴露给你了。掌握以后，它会变成 agent 工程里的基本功：让等待变得可控，让并发变得清晰，让失败不会轻易拖垮整个系统。
