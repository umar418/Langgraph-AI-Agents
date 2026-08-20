# Aegntic AI — Building AI Agents with LangGraph

A hands-on collection of AI agents built with [LangGraph](https://langchain-ai.github.io/langgraph/) and LangChain, working up from a single-node "hello world" graph to a tool-calling ReAct agent and a document-grounded RAG agent.

Each project is self-contained and focuses on one core concept in agent design — state, routing, loops, tool use, memory, and retrieval — so the repo doubles as a readable reference for how LangGraph fits together.

---

## What's Inside

### Part 1 — Graph Fundamentals (Notebooks)

Five notebooks that build up the LangGraph mental model one primitive at a time. No LLM calls — pure graph mechanics, so the control flow stays visible.

| # | Notebook | Concept |
|---|----------|---------|
| 1 | [`Agent 1/Hello_World.ipynb`](Agent%201/Hello_World.ipynb) | Single-node graph, `TypedDict` state, entry/finish points |
| 2 | [`Agent 2/Multiple_Inputs.ipynb`](Agent%202/Multiple_Inputs.ipynb) | Multi-field state; one node branching on an `operation` input |
| 3 | [`Agent 3/Sequential_graph.ipynb`](Agent%203/Sequential_graph.ipynb) | Chaining nodes with edges; state accumulating across steps |
| 4 | [`Agent 4/Conditional_graph.ipynb`](Agent%204/Conditional_graph.ipynb) | Conditional edges — a router node that dispatches to add/subtract |
| 5 | [`Agent 5/Looping_graph.ipynb`](Agent%205/Looping_graph.ipynb) | Cycles — a binary-search number guesser that loops with hints until it wins or hits 7 attempts |

Every notebook renders its compiled graph with `app.get_graph().draw_mermaid_png()`, so you can see the topology you just built.

### Part 2 — LLM-Powered Agents (Scripts)

Five runnable agents in [`AI Agents/`](AI%20Agents), each adding one real capability on top of the graph fundamentals.

| Script | What it does |
|--------|--------------|
| [`Agent_bot.py`](AI%20Agents/Agent_bot.py) | Minimal LLM node — takes one prompt, streams it through a single-node graph to GPT-4o |
| [`Memory_Agent.py`](AI%20Agents/Memory_Agent.py) | Adds conversation memory by threading the full message history back into each turn |
| [`ReAct_Agent.py`](AI%20Agents/ReAct_Agent.py) | Tool-calling loop — the model calls an `add` tool, the graph routes to `ToolNode`, then back to the model until it stops requesting tools |
| [`Drafter_Agent.py`](AI%20Agents/Drafter_Agent.py) | A writing assistant with `update` and `save` tools that edits a document in memory and writes it to disk when you're done |
| [`Rag_Agent.py`](AI%20Agents/Rag_Agent.py) | Retrieval-augmented agent over a real PDF — chunks it, embeds it into Chroma, and exposes the retriever as a tool the model can call repeatedly |

---

## The ReAct Loop

The pattern shared by the tool-using agents (`ReAct_Agent.py`, `Drafter_Agent.py`, `Rag_Agent.py`):

```mermaid
graph LR
    START --> A[agent / llm]
    A -->|tool_calls present| T[tools]
    T --> A
    A -->|no tool_calls| END
```

The model decides whether it needs a tool. If it does, a conditional edge routes to the tool node, the result is appended to state as a `ToolMessage`, and control returns to the model — repeating until the model answers directly. That cycle is what turns a chat completion into an agent.

---

## Getting Started

### Prerequisites

- Python 3.11+ (developed on 3.14)
- An OpenAI API key

### Setup

```bash
git clone <your-repo-url>
cd "Aegntic AI"
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

```bash
pip install langgraph langchain langchain-openai langchain-community langchain-chroma langchain-text-splitters chromadb pypdf python-dotenv ipykernel
```

Create a `.env` file in the project root:

```bash
OPENAI_API_KEY=sk-your-key-here
```

> `.env` is not tracked by git. Never commit your API key.

### Running the agents

Run the scripts from the project root (the RAG agent resolves its PDF relative to that path):

```bash
python "AI Agents/ReAct_Agent.py"
```

```bash
python "AI Agents/Memory_Agent.py"
```

```bash
python "AI Agents/Drafter_Agent.py"
```

```bash
python "AI Agents/Rag_Agent.py"
```

`Memory_Agent.py` runs until you type `exit`; `Rag_Agent.py` accepts `exit` or `quit`.

For the notebooks:

```bash
jupyter notebook
```

---

## Concepts Covered

- **State design** — modeling agent state with `TypedDict` and choosing between overwrite semantics and `Annotated[Sequence[BaseMessage], add_messages]` reducers
- **Graph construction** — nodes, edges, entry points, and compilation
- **Conditional routing** — branching on state to pick the next node
- **Cycles** — loops with termination conditions, and why an agent needs them
- **Tool calling** — defining tools with `@tool`, binding them with `.bind_tools()`, and executing them via `ToolNode`
- **Memory** — persisting conversation history across invocations
- **RAG** — PDF loading, recursive chunking with overlap, embeddings, a persisted Chroma vector store, and retrieval exposed as an agent tool
- **Streaming** — consuming graph execution with `app.stream(..., stream_mode="values")`

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Orchestration | LangGraph |
| LLM | OpenAI GPT-4o via `langchain-openai` |
| Embeddings | `text-embedding-3-small` |
| Vector store | ChromaDB |
| Document loading | PyPDFLoader + `RecursiveCharacterTextSplitter` |
| Config | python-dotenv |

---

## Project Structure

```
Aegntic AI/
├── Agent 1/Hello_World.ipynb          # Single node
├── Agent 2/Multiple_Inputs.ipynb      # Multi-field state
├── Agent 3/Sequential_graph.ipynb     # Chained nodes
├── Agent 4/Conditional_graph.ipynb    # Conditional routing
├── Agent 5/Looping_graph.ipynb        # Cycles
├── AI Agents/
│   ├── Agent_bot.py                   # Minimal LLM node
│   ├── Memory_Agent.py                # Conversation memory
│   ├── ReAct_Agent.py                 # Tool-calling loop
│   ├── Drafter_Agent.py               # Document editing tools
│   ├── Rag_Agent.py                   # RAG over PDF
│   └── Stock_Market_Performance_2024.pdf
└── .gitignore
```

---

## Notes

- The RAG agent persists its Chroma collection (`stock_market`) to disk on first run; subsequent runs re-embed unless you point `persist_directory` at the existing store.
- `Rag_Agent.py` currently hardcodes an absolute `persist_directory` — change it to a relative path before running on another machine.
- Every agent calls the OpenAI API, which incurs cost. The notebooks in Part 1 do not.

---

## License

MIT — free to use, learn from, and build on.
