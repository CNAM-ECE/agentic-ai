# Practical sessions (TD)
[← Back to home](../README.md)

Each TD has its own folder. Each folder holds the notebooks or scripts of the session, a `README.md`, a `requirements.txt`, a `.env.example` when API keys are needed and, when necessary, local documents (PDFs used for RAG).

| TD | Topic | Lesson notes | Slides / diagrams | Code |
|---|---|---|---|---|
| TD01 | Asynchronous programming | [Lesson 3](../notes/03-asynchronous-programming.md) | [03-asynchronous-programming.pdf](../lecture/slides/03-asynchronous-programming.pdf) | [asynchronous.ipynb](td01-async-programming/asynchronous.ipynb) |
| TD02 | Pydantic for agents | [Lesson 4](../notes/04-pydantic-data-validation.md) | — | [pydantic_for_agents.ipynb](td02-pydantic/pydantic_for_agents.ipynb) |
| TD03 | LangChain single agent | [Lesson 5](../notes/05-langchain-single-agent.md) | — | [td03-langchain-single-agent/](td03-langchain-single-agent/README.md) |
| TD04 | LangChain multi-agent research system | [Lesson 6](../notes/06-langchain-multi-agent.md) | [06-multi-agent-research-system](../lecture/diagrams/06-multi-agent-research-system.excalidraw) | [td04-langchain-multi-agent/](td04-langchain-multi-agent/README.md) |
| TD05 | LangGraph workflows | [Lesson 7](../notes/07-langchain-vs-langgraph.md) – [Lesson 12](../notes/12-iterative-workflows.md), [Lesson 14](../notes/14-persistence.md), [Lesson 21](../notes/21-human-in-the-loop.md) | [07-langchain-vs-langgraph](../lecture/diagrams/07-langchain-vs-langgraph.excalidraw), [08-12-langgraph-workflows](../lecture/diagrams/08-12-langgraph-workflows.excalidraw), [14-langgraph-persistence](../lecture/diagrams/14-langgraph-persistence.excalidraw), [21-langgraph-hitl](../lecture/diagrams/21-langgraph-hitl.excalidraw), [extra-langgraph-subgraphs](../lecture/diagrams/extra-langgraph-subgraphs.excalidraw) | [td05-langgraph-workflows/](td05-langgraph-workflows/README.md) |
| TD06 | Agentic chatbot | [Lesson 13](../notes/13-first-agentic-chatbot.md) – [Lesson 23](../notes/23-deployment-render.md) | [13-agentic-chatbot](../lecture/diagrams/13-agentic-chatbot.excalidraw), [21-agentic-chatbot-hitl](../lecture/diagrams/21-agentic-chatbot-hitl.excalidraw) | [td06-agentic-chatbot/](td06-agentic-chatbot/README.md) |
| TD07 | Advanced RAG (beyond the video) | extends [Lesson 20](../notes/20-rag-in-chatbot.md) | [graph-rag-neo4j.pdf](../lecture/slides/graph-rag-neo4j.pdf), [multimodal-rag-pinecone.pdf](../lecture/slides/multimodal-rag-pinecone.pdf) | [td07-advanced-rag/](td07-advanced-rag/README.md) |

Lessons 0–2 (foundations) and Lessons 7–8 (LangGraph concepts) are theory only and have no code of their own. Lessons 22–25 (deployment and capstones) use the instructor's separate repositories, linked from each note.

Environments, API keys and how to run notebooks and Streamlit apps are explained in the [setup guide](HOW-TO.md).
