# Course plan: Agentic AI

[← Back to home](../README.md)

## Course identification

| Field | Value |
|---|---|
| Title | Agentic AI: From LLMs to Production Multi-Agent Systems |
| Level / degree | To be defined by the institution |
| Semester / academic year | To be completed |
| Course leader | To be completed |
| Volume | 26 lessons (~24 h of video) and 7 practical sessions (TD) |
| ECTS | To be validated against the programme |
| Prerequisites | Advanced Python; basic understanding of generative AI and LLMs |
| Software | Anaconda (Python 3.11), VS Code, Git + GitHub, Docker Desktop, Postman |

## Description

The course takes the student from plain LLM applications to autonomous, tool-using agents built with LangGraph and deployed to the cloud. Lessons present concepts, design choices and limits; practical sessions (TD) apply them in notebooks and Streamlit apps taken from the course *Agentic AI – Complete Course for Beginners* (freeCodeCamp.org, Boktiar Ahmed Bappy), extended with advanced RAG, guardrails and evaluation modules.

## Learning outcomes

By the end of the course, the student will be able to:

1. explain how an agent differs from an LLM app and a RAG pipeline, and name its core characteristics and components;
2. write asynchronous Python and validate data and LLM output with Pydantic;
3. build single-agent and multi-agent systems with LangChain tools, agents and LCEL chains;
4. design LangGraph workflows (sequential, parallel, conditional, iterative) with typed state, reducers and checkpointers;
5. build an agentic chatbot with persistence, streaming, threads, tools, RAG and human-in-the-loop, monitored with LangSmith;
6. containerise and deploy an agent with Docker and a CI/CD pipeline.

## Progression

| Phase | Lessons | Concepts | Practical session (TD) | Slides / diagrams |
|---|---|---|---|---|
| 1. Foundations | [0](../notes/00-introduction-and-planning.md), [1](../notes/01-evolution-from-llms-to-agentic-ai.md), [2](../notes/02-agentic-ai-characteristics-and-components.md) | LLM → RAG → agent; autonomy, goals, planning, reasoning, adaptability, context; five components | — | — |
| 2. Python for agents | [3](../notes/03-asynchronous-programming.md), [4](../notes/04-pydantic-data-validation.md) | Coroutines, `asyncio.gather`, concurrency vs parallelism; `BaseModel`, validators, structured output | [TD01](../td/td01-async-programming/README.md), [TD02](../td/td02-pydantic/README.md) | [Async slides](slides/03-asynchronous-programming.pdf) |
| 3. LangChain agents | [5](../notes/05-langchain-single-agent.md), [6](../notes/06-langchain-multi-agent.md) | ReAct agent and executor, custom tools; multi-agent pipeline with shared state | [TD03](../td/td03-langchain-single-agent/README.md), [TD04](../td/td04-langchain-multi-agent/README.md) | [Multi-agent diagram](diagrams/06-multi-agent-research-system.excalidraw) |
| 4. LangGraph | [7](../notes/07-langchain-vs-langgraph.md) – [12](../notes/12-iterative-workflows.md) | Workflow vs agent; state, nodes, edges, reducers; sequential, parallel, conditional and iterative workflows | [TD05](../td/td05-langgraph-workflows/README.md) | [LangChain vs LangGraph](diagrams/07-langchain-vs-langgraph.excalidraw), [Workflows](diagrams/08-12-langgraph-workflows.excalidraw) |
| 5. Agentic chatbot | [13](../notes/13-first-agentic-chatbot.md) – [21](../notes/21-human-in-the-loop.md) | Checkpointer and threads, streaming, SQLite memory, LangSmith, tools, RAG, `interrupt` and HITL | [TD06](../td/td06-agentic-chatbot/README.md) | [Chatbot](diagrams/13-agentic-chatbot.excalidraw), [Persistence](diagrams/14-langgraph-persistence.excalidraw), [HITL](diagrams/21-agentic-chatbot-hitl.excalidraw) |
| 6. Deployment | [22](../notes/22-cicd-deployment-aws.md), [23](../notes/23-deployment-render.md) | Dockerfile, GitHub Actions CI/CD, AWS EC2 self-hosted runner, Render | external repo | — |
| 7. Capstones | [24](../notes/24-project-bappygpt.md), [25](../notes/25-project-tripmate-ai.md) | FastAPI agent apps, long-term memory, multi-agent planner, Postgres checkpointer | external repos | — |
| + Beyond the video | TD READMEs | Subgraphs, guardrails, agent evaluation, LLM gateway; CRAG, Self-RAG, Agentic, Graph and Multimodal RAG | [TD05](../td/td05-langgraph-workflows/README.md), [TD07](../td/td07-advanced-rag/README.md) | [GraphRAG](slides/graph-rag-neo4j.pdf), [Multimodal RAG](slides/multimodal-rag-pinecone.pdf), [Subgraphs](diagrams/extra-langgraph-subgraphs.excalidraw) |

## Teaching methods

- **Lessons:** short explanations with Mermaid diagrams, code walkthroughs and callouts on pitfalls.
- **TD:** run, extend and debug the notebooks and apps; compare stages of the chatbot by diffing backend / frontend pairs.
- **Personal work:** finish incomplete cells, rebuild a stage from scratch, and deploy one capstone.

## Assessment

Grading rules, weights and resit rules are not fixed in this repository. They must follow the programme and the institution's rules. A recommended rubric covers code correctness, justification of design choices (workflow vs agent, tools, memory), evaluation of agent behaviour, safety (guardrails, HITL) and reproducibility.

## References and resources

- [Agentic AI – Complete Course for Beginners — freeCodeCamp.org](https://www.youtube.com/watch?v=Zy7EXDONlTY)
- [entbappy/Complete-Agentic-AI-Course](https://github.com/entbappy/Complete-Agentic-AI-Course)
- [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
- [LangChain documentation](https://python.langchain.com/docs/introduction/)
- [Pydantic documentation](https://docs.pydantic.dev/latest/)

The TD material in this repository is based on the course repository cited above. The notes and course plan add a teaching progression; they do not replace the original resources.
