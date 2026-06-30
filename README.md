# 🧠 Personal Knowledge Base Agent

An AI agent that lets you save, organize, and semantically search your own notes using **Retrieval-Augmented Generation (RAG)**. Built as part of the ADYPU LLM Practicals coursework on AI Agents & RAG.

The agent uses tool-calling to decide when to store new knowledge, search past notes, list topics, or summarize a topic — all while maintaining multi-turn conversational memory.

## ✨ Features

- **Tool-calling agent** — automatically decides whether to save, search, list, or summarize based on user intent
- **Semantic search** over personal notes using vector embeddings (not just keyword matching)
- **Persistent storage** with ChromaDB, so notes survive across sessions
- **Multi-turn memory** — the agent can answer follow-up questions that reference earlier parts of the conversation
- **Topic tagging** — notes are organized under topics for easy filtering and summarization
- **Transparent RAG pipeline** — a step-by-step walkthrough (retrieve → augment → generate) showing exactly how chunks are fetched and used to answer a query

## 🏗️ Architecture

```
User Input
   │
   ▼
Tool-Calling Agent (Groq LLaMA 3.1 8B)
   │
   ├── add_note ──────────► Chunk & embed text → store in ChromaDB
   ├── search_knowledge ──► Embed query → similarity search → retrieve top-k chunks
   ├── list_topics ───────► List distinct topic tags in the vector store
   └── summarize_topic ───► Retrieve all chunks for a topic → LLM summary
   │
   ▼
Response (grounded in retrieved context)
```

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| Orchestration | [LangChain](https://www.langchain.com/) |
| LLM | [Groq](https://groq.com/) — LLaMA 3.1 8B Instant |
| Vector store | [ChromaDB](https://www.trychroma.com/) (persistent) |
| Embeddings | HuggingFace `sentence-transformers/all-MiniLM-L6-v2` (384-dim) |
| Agent framework | `create_tool_calling_agent` + `AgentExecutor` |

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- A free [Groq API key](https://console.groq.com/keys)

### Installation

```bash
git clone https://github.com/<your-username>/personal-knowledge-agent.git
cd personal-knowledge-agent
pip install -r requirements.txt
```

Or, if running directly from the notebook, just execute the install cell at the top — it installs everything needed:

```bash
pip install -q langchain==0.2.16 langchain-core==0.2.38 langchain-community==0.2.16 \
  langchain-groq==0.1.9 chromadb==0.5.3 sentence-transformers==3.0.1 groq
```

### Set up your API key

```bash
export GROQ_API_KEY="your-groq-api-key-here"
```

(Or set it via Colab secrets / a `.env` file, depending on your environment.)

### Run

Open `Personal_Knowledge_Agent.ipynb` in Jupyter or Google Colab and run all cells top to bottom.

## 💬 Example Usage

```python
kb_chat = KnowledgeBaseChat()

# Save a note
kb_chat.chat("""
Save this note under topic 'rag':
Retrieval Augmented Generation (RAG) combines information retrieval with LLM generation.
Pipeline: Load -> Split -> Embed -> Store -> Retrieve -> Augment -> Generate.
""")

# Ask a question — the agent searches the knowledge base first
kb_chat.chat("What do I know about reducing overfitting in ML models?")

# Follow-up question using conversational memory
kb_chat.chat("Based on what I saved about RAG, what is the benefit of using it over fine-tuning?")

# Summarize everything stored under a topic
kb_chat.chat("Give me a summary of everything I stored about machine learning.")
```

## 🧰 Agent Tools

| Tool | Description |
|---|---|
| `add_note(content, topic)` | Chunks and embeds new text, stores it in ChromaDB under a topic tag |
| `search_knowledge(query)` | Performs semantic similarity search over stored notes |
| `list_topics()` | Returns all distinct topics currently in the knowledge base |
| `summarize_topic(topic)` | Retrieves all notes under a topic and generates a concise summary |

## 🔬 RAG Pipeline Walkthrough

The notebook includes an explicit, step-by-step demonstration of the RAG pipeline for a sample query, printing:
1. **Retrieve** — the top-k most relevant chunks pulled from ChromaDB with their relevance scores
2. **Augment** — how retrieved chunks are assembled into context for the LLM
3. **Generate** — the final grounded answer produced by the LLM

This makes it easy to see exactly how retrieval reduces hallucination compared to asking the LLM directly.

## 📂 Project Structure

```
.
├── Personal_Knowledge_Agent.ipynb   # Main notebook (setup, agent, demo, RAG walkthrough)
├── knowledge_base_db/               # ChromaDB persistent storage (created at runtime)
└── README.md
```

## 📌 Notes

- The embedding model runs locally on CPU, so no extra API key is needed for embeddings.
- ChromaDB persists data to `./knowledge_base_db`, so notes saved in one session are available in the next.
- Built and tested using Groq's `llama-3.1-8b-instant` model for fast, low-latency responses.

## 📄 License

This project was built for educational purposes as part of the ADYPU LLM Practicals coursework. Feel free to fork and adapt it.
