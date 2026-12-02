# Agentic AI: From LLMs to Production Multi-Agent Systems

Course materials for building production-ready multi-agent systems with **LangChain** and **LangGraph**. The track follows one course, [**Agentic AI – Complete Course for Beginners**](https://www.youtube.com/watch?v=Zy7EXDONlTY) (freeCodeCamp.org, taught by Boktiar Ahmed Bappy, ~24 h), and goes from *"what is an agent?"* to a **tool-using, RAG-enabled, human-in-the-loop chatbot deployed with CI/CD**, then two capstone projects.

The repository follows the same layout as the [machine-learning](https://github.com/CNAM-ECE/machine-learning) course. It has three main folders:

- **`lecture/`**: course plan, slides and editable architecture diagrams;
- **`td/`**: one folder per practical session (notebooks, scripts, data and setup);
- **`notes/`**: one detailed lesson note per video chapter.

```text
├── lecture/
│   ├── COURSE-PLAN.md          # Objectives, learning outcomes, progression
│   ├── diagrams/               # Excalidraw sources (VS Code: Excalidraw extension)
│   └── slides/                 # Course PDFs (async, GraphRAG, multimodal RAG)
├── notes/                      # Lesson 0 to Lesson 25 + index
├── td/
│   ├── HOW-TO.md               # Environments, API keys, how to run each TD
│   ├── README.md               # TD index
│   └── tdNN-*/                 # Code, notebooks and documents for one session
└── interview-prep/             # Agentic-AI interview and résumé guides (PDF)
```

## Course path

| Phase | Theme | Lesson notes | Slides / diagrams | TD (code) |
|:--:|:--|:--|:--|:--|
| 1 | Foundations: LLM → RAG → agent; characteristics and components | [Lesson 0](notes/00-introduction-and-planning.md) – [Lesson 2](notes/02-agentic-ai-characteristics-and-components.md) | — | — |
| 2 | Python for agents: `asyncio`, Pydantic | [Lesson 3](notes/03-asynchronous-programming.md) – [Lesson 4](notes/04-pydantic-data-validation.md) | [Async slides](lecture/slides/03-asynchronous-programming.pdf) | [TD01](td/td01-async-programming/README.md), [TD02](td/td02-pydantic/README.md) |
| 3 | LangChain agents: single ReAct agent, multi-agent research pipeline | [Lesson 5](notes/05-langchain-single-agent.md) – [Lesson 6](notes/06-langchain-multi-agent.md) | [Multi-agent diagram](lecture/diagrams/06-multi-agent-research-system.excalidraw) | [TD03](td/td03-langchain-single-agent/README.md), [TD04](td/td04-langchain-multi-agent/README.md) |
| 4 | LangGraph: state, nodes, edges, reducers; sequential, parallel, conditional, iterative | [Lesson 7](notes/07-langchain-vs-langgraph.md) – [Lesson 12](notes/12-iterative-workflows.md) | [LangChain vs LangGraph](lecture/diagrams/07-langchain-vs-langgraph.excalidraw), [Workflows](lecture/diagrams/08-12-langgraph-workflows.excalidraw) | [TD05](td/td05-langgraph-workflows/README.md) |
| 5 | Agentic chatbot: persistence, streaming, threads, SQLite, LangSmith, tools, RAG, HITL | [Lesson 13](notes/13-first-agentic-chatbot.md) – [Lesson 21](notes/21-human-in-the-loop.md) | [Chatbot](lecture/diagrams/13-agentic-chatbot.excalidraw), [Persistence](lecture/diagrams/14-langgraph-persistence.excalidraw), [HITL](lecture/diagrams/21-agentic-chatbot-hitl.excalidraw) | [TD06](td/td06-agentic-chatbot/README.md) |
| 6 | Deployment: Docker, GitHub Actions CI/CD on AWS EC2, Render | [Lesson 22](notes/22-cicd-deployment-aws.md) – [Lesson 23](notes/23-deployment-render.md) | — | external deploy repo |
| 7 | Capstones: BappyGPT, TripMate AI | [Lesson 24](notes/24-project-bappygpt.md) – [Lesson 25](notes/25-project-tripmate-ai.md) | — | external project repos |
| + | Beyond the video: subgraphs, guardrails, agent evaluation, LLM gateway, advanced RAG (CRAG, Self-RAG, Agentic, Graph, Multimodal) | TD READMEs | [GraphRAG](lecture/slides/graph-rag-neo4j.pdf), [Multimodal RAG](lecture/slides/multimodal-rag-pinecone.pdf), [Subgraphs](lecture/diagrams/extra-langgraph-subgraphs.excalidraw) | [TD05](td/td05-langgraph-workflows/README.md), [TD07](td/td07-advanced-rag/README.md) |

```mermaid
flowchart LR
    P1["Foundations"] --> P2["Asyncio + Pydantic"] --> P3["LangChain agents"] --> P4["LangGraph workflows"]
    P4 --> P5["Chatbot: memory, tools, RAG + HITL"] --> P6["Docker, CI/CD, cloud"] --> P7["Capstone projects"]
```

| Resource | Contents |
|---|---|
| [Course plan](lecture/COURSE-PLAN.md) | Objectives, learning outcomes, prerequisites, session-by-session progression |
| [Lesson notes](notes/README.md) | Full lesson index with video timestamps |
| [TD index](td/README.md) | For each session: notebooks, scripts and the lessons they implement |
| [Setup guide](td/HOW-TO.md) | Environments, API keys, running notebooks and Streamlit apps |
| [Interview prep](interview-prep/README.md) | Interview and résumé guides for agentic-AI roles |

> [!NOTE]
> Deployment files (Lessons 22–23) and the two capstones live in the instructor's separate repos: [Agentic-Chatbot-using-LangGraph](https://github.com/entbappy/Agentic-Chatbot-using-LangGraph), [BappyGPT](https://github.com/entbappy/BappyGPT), [TripMate-AI](https://github.com/entbappy/TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph).

## Quick start

```bash
git clone https://github.com/CNAM-ECE/agentic-ai.git && cd agentic-ai

# pick a TD, e.g. the final chatbot
cd td/td06-agentic-chatbot
conda create -n langgraph-test python=3.11 -y && conda activate langgraph-test
pip install -r requirements.txt
cp .env.example .env            # fill in the keys you need
streamlit run app_hitl.py
```

API keys, per-TD environments and runtime files are described in the [setup guide](td/HOW-TO.md).

## Conventions

| Topic | Rule |
|---|---|
| Lesson notes | `notes/NN-kebab-title.md`, titled `# Lesson N: Title`. Each starts with a **Video, Code, Diagram** header line and ends with numbered **References** |
| TD folders | `td/tdNN-topic/`, numbered in course order. Upstream file names are kept so they match the video |
| Environments | **One conda env per TD**. Pinned versions differ (LangChain 0.1.x in TD03, 1.x elsewhere) |
| Secrets | Only `.env.example` (empty values) is committed. Copy it to `.env`, which `.gitignore` excludes |
| Callouts | GitHub `> [!NOTE]` / `[!TIP]` / `[!IMPORTANT]` / `[!WARNING]` / `[!CAUTION]`; diagrams in Mermaid |

## Reference documentation

1. [LangGraph](https://langchain-ai.github.io/langgraph/)
2. [LangChain](https://python.langchain.com/docs/introduction/)
3. [LangSmith](https://docs.smith.langchain.com/)
4. [Pydantic](https://docs.pydantic.dev/latest/)
5. [Python `asyncio`](https://docs.python.org/3/library/asyncio.html)

## Sources and attribution

1. [Agentic AI – Complete Course for Beginners — freeCodeCamp.org](https://www.youtube.com/watch?v=Zy7EXDONlTY)
2. [entbappy/Complete-Agentic-AI-Course](https://github.com/entbappy/Complete-Agentic-AI-Course)

The lesson notes in `notes/` are my own write-ups of publicly taught material and are released under the [Apache 2.0 License](LICENSE). The code in `td/` and the files in `lecture/slides`, `lecture/diagrams` and `interview-prep` come from the instructor's course repository and remain the work of their original author. See [NOTICE](NOTICE). The course content belongs to its instructor and freeCodeCamp.org.
