# Lesson (03): Asynchronous Programming for AI Agents

## (01): Why agents need asynchronous programming

Agent frameworks rely on asynchronous execution, although each framework models orchestration in a different way:

| Framework | Orchestration model | Async support |
|---|---|---|
| **LangGraph** | State machine (graph) | Built in |
| **AutoGen** | Actor model | Core |
| **CrewAI** | Role based process | Supported |

An AI agent often spends time waiting for network calls, web search, scraping, and database queries. Synchronous code waits for one task to finish before starting the next. Asynchronous code can overlap independent tasks, while tasks with dependencies still run in order

```mermaid
flowchart TB
    subgraph Sync["Synchronous: one task at a time"]
        direction LR
        S1["Weather: 4 sec"] --> S2["News: 2 sec"] --> S3["Total: 6 sec"]
    end

    subgraph Async["Asynchronous: independent tasks overlap"]
        direction LR
        Start["Start both"] --> A1["Weather: 4 sec"]
        Start --> A2["News: 2 sec"]
        A1 --> Done["Both complete: about 4 sec"]
        A2 --> Done
    end

    subgraph EventLoop["Event loop while tasks wait"]
        direction LR
        Request["Weather request"] --> Wait["Await response"] --> Other["Run news task"] --> Resume["Resume weather task"]
    end
```

> [!IMPORTANT]
> **Asynchronous programming** lets a program manage multiple tasks without blocking while one task waits for an external event. It is especially useful for network requests, file access, and database queries. During a wait, the program can make progress on other work

**Analogy:** One burner and three dishes means cooking one after another: T1 + T2 + T3. Three burners let all three cook at once, so the total time is about max(T1, T2, T3)

## (02): Subroutines and coroutines

| | Subroutine (`def`) | Coroutine (`async def`) |
|---|---|---|
| Call behavior | The caller waits until the function returns | The function can pause at `await` and return control to the event loop |
| During I/O wait | The thread does no useful work | The event loop can run other coroutines |
| Sleep | `time.sleep()` | `await asyncio.sleep()` |

> [!TIP]
> Step through the synchronous example on [Python Tutor](https://pythontutor.com) to see how each function runs before the next one starts. The site does not support importing `time`, so remove the sleep calls

## (03): Synchronous and asynchronous examples

**Synchronous:** about 6 seconds (4 + 2)

```python
import time

def fetch_weather():
    print("Fetching weather data...")
    time.sleep(4)            # simulate network delay
    print("Weather data fetched.")

def fetch_news():
    print("Fetching news data...")
    time.sleep(2)
    print("News data fetched.")

def main():
    start = time.time()
    fetch_weather()
    fetch_news()
    print(f"Total time taken: {time.time() - start} seconds")

main()
```

**Asynchronous:** about 4 seconds, which is max(4, 2)

```python
import asyncio, time

async def fetch_weather():
    print("Fetching weather data...")
    await asyncio.sleep(4)   # NOT time.sleep, which would block the loop
    print("Weather data fetched.")

async def fetch_news():
    print("Fetching news data...")
    await asyncio.sleep(2)
    print("News data fetched.")

async def main():
    start = time.time()
    await asyncio.gather(fetch_weather(), fetch_news())
    print(f"Total time taken: {time.time() - start} seconds")

await main()                 # top level await works in Jupyter
                             # use asyncio.run(main()) in a Python file
```

> [!WARNING]
> Calling `time.sleep()` or another blocking client inside `async def` freezes the event loop and removes the benefit. Use async native calls such as `asyncio.sleep`, `httpx.AsyncClient`, and `llm.ainvoke`

## (04): Concurrency and parallelism

| | Concurrency | Parallelism |
|---|---|---|
| Definition | Managing tasks whose lifetimes overlap | Running tasks at the same time on multiple threads or processes |
| Hardware | Can use one core through context switching | Uses multiple cores |
| Python tools | `asyncio` | `multiprocessing`, `concurrent.futures` |
| Best for | I/O bound work | CPU bound work |

```mermaid
flowchart LR
    subgraph C["Concurrency: one core"]
        direction LR
        c1["T1"] --> c2["T2"] --> c3["T1"] --> c4["T2"]
    end
    subgraph P["Parallelism: two cores"]
        direction TB
        p1["Core 1: T1"]
        p2["Core 2: T2"]
    end
```

> [!NOTE]
> LangGraph, AutoGen, and CrewAI usually handle `asyncio` for you. The syntax still appears throughout agent code, so it is important to understand `async def`, `await`, `ainvoke`, and `astream`

## (05): References

[1] Event loop, tasks, and `gather`: [Python asyncio documentation](https://docs.python.org/3/library/asyncio.html)

[2] Async invocation and graph streaming: [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
