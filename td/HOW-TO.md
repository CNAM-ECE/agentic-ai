# Setup guide

[← Back to the TD index](README.md)

## 1. One environment per TD

Every TD folder ships its own `requirements.txt`. Use **one conda environment per TD**, because the pinned versions differ (LangChain 0.1.x in TD03, 1.x elsewhere).

```bash
cd td/td06-agentic-chatbot
conda create -n langgraph-test python=3.11 -y && conda activate langgraph-test
pip install -r requirements.txt
```

TD01 uses only the standard library and runs in any Python 3.11 kernel.

## 2. API keys

Copy `.env.example` to `.env` in the TD folder and fill in only the keys that TD needs. `.env` is excluded by `.gitignore`; never commit it.

```bash
cp .env.example .env
```

| Key | Used by | Get it |
|---|---|---|
| `OPENAI_API_KEY` | TD03, TD04, TD05 (notebooks 1–8), TD06 (stages 1–3), CRAG, Self-RAG | platform.openai.com |
| `GOOGLE_API_KEY` | TD05 (notebooks 9–12), TD06 (stages 4–7), free tier | aistudio.google.com |
| `GROQ_API_KEY` | guardrails, evaluation, agentic / graph / multimodal RAG, free tier | console.groq.com |
| `TAVILY_API_KEY` | web search tools | tavily.com |
| `OPENWEATHER_API_KEY`, `ALPHAVANTAGE_API_KEY`, `WEATHERSTACK_API_KEY` | weather / stock tools | provider dashboards |
| `PINECONE_API_KEY`, `NEO4J_*` | advanced RAG (TD07) | pinecone.io, neo4j.com/aura |
| `LANGSMITH_*` | tracing (optional) | smith.langchain.com |

## 3. Running notebooks and apps

- **Notebooks:** open the `.ipynb` from the TD folder with Jupyter or VS Code and select the TD's environment as the kernel. Run cells in order.
- **Streamlit apps:** from the TD folder, `streamlit run app_*.py` (see each TD README for the stage map).
- **CLI scripts:** `python main.py` (TD03, TD04) or `python chatbot_with_hitl.py` (TD06).

Runtime artifacts (`chatbot.db*`, `faiss_db/`, `chroma_db/`, `*.pkl`, `__pycache__/`) are git-ignored and rebuilt on first run.

## 4. Slides and diagrams

- PDFs in [`lecture/slides/`](../lecture/slides/) open in any PDF reader.
- `.excalidraw` files in [`lecture/diagrams/`](../lecture/diagrams/) open with the **Excalidraw** VS Code extension or at [excalidraw.com](https://excalidraw.com).
- `chatbot.db` opens with the **SQLite Viewer** VS Code extension.
