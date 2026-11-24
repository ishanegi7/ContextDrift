# ContextDrift

<div align="center">

**Self-Healing Middleware & Continuous Knowledge Auditor for RAG Pipelines**

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![ChromaDB](https://img.shields.io/badge/Vector_DB-ChromaDB-orange.svg?style=flat-square)](https://www.trychroma.com/)
[![React + Vite](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61dafb.svg?style=flat-square&logo=react&logoColor=black)](https://vitejs.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg?style=flat-square)](LICENSE)

<p align="center">
  When documentation updates, traditional vector stores accumulate conflicting facts.<br/>
  <b>ContextDrift</b> detects semantic contradictions at ingestion time, automatically deprecates outdated chunks, logs complete SQLite lineage, and guarantees retrieval only touches verified, active knowledge.
</p>

[The Problem](#-the-problem-context-drift-in-rag) • [How It Works](#-how-contextdrift-solves-it) • [Key Features](#-key-features) • [Quickstart](#-quickstart) • [60-Second Demo](#-60-second-demo-walkthrough) • [API Reference](#-api-reference) • [Project Structure](#-project-structure)

</div>

---

## ⚡ The Problem: Context Drift in RAG

```
               [ User Query: "How many annual leaves do employees get?" ]
                                          │
                                          ▼
                         Standard Vector Similarity Search
                       ┌─────────────────────────────────────┐
                       ▼                                     ▼
             [ Leave Policy 2024 ]                 [ Leave Policy 2026 ]
          "Employees get 24 days..."            "Employees get 15 days..."
                       └─────────────────────────────────────┘
                                          │
                                          ▼
                       LLM receives conflicting context:
             "Employees receive either 24 or 15 days of annual leave..."
                                         [X]
```

When new documents are ingested into conventional vector databases, old conflicting chunks persist. Because cosine similarity measures **semantic proximity** rather than **temporal freshness**, outdated chunks continue to match user queries with high scores, causing hallucinations and contradictory answers.

---

## 🛠️ How ContextDrift Solves It

ContextDrift intercepts incoming documents during ingestion and audits them against existing knowledge in real time:

```
POST /api/ingest
  Document (Markdown / Text / File)
    │
    ▼
  Paragraph-aware Chunking (300–500 chars, 60 char overlap)
    │
    ▼
  FastEmbed Neural Embedding (sentence-transformers/all-MiniLM-L6-v2)
    │
    ▼
  Top-k Active Neighbourhood Search in ChromaDB (where={"active": true}, cosine >= 0.70)
    │
    ▼
  Evaluator (LLM: Groq / OpenAI / Gemini OR Deterministic Heuristic Fallback)
    │
    ├─── CONTRADICTORY ───► Old Chunk: active=false, status="deprecated", superseded_by=New
    │                      New Chunk: active=true,  status="latest",     supersedes=Old
    │                      Lineage:   Old -SUPERSEDED_BY-> New recorded in SQLite & Audit Log
    │
    ├─── DUPLICATE ───────► New chunk skipped (not re-stored), duplicate audit row logged
    │
    └─── ADDITIVE ────────► New chunk stored alongside existing chunks with active=true

POST /api/query
  Embed Prompt ───► ChromaDB (where={"active": true})  ───► Authoritative context for answer
               ───► ChromaDB (where={"active": false}) ───► "Blocked as stale" chunks for auditing
```

---

## ✨ Key Features

- **Automated Self-Healing**: Contradictory chunks are automatically superseded without manual database surgery or full re-indexing.
- **Active-Filtered RAG Retrieval**: Answers are generated strictly from `active: true` knowledge. Stale chunks that match the query are intercepted and exposed for inspection.
- **Human-in-the-Loop Reversal**: Revert any self-healing decision with a single click. Reverting reinstates the older chunk as `latest` and marks the newer chunk `rejected`. Re-applying restores the automated verdict.
- **Knowledge Lineage Graph**: Backed by SQLite, ContextDrift tracks `Document`, `Chunk`, and `Entity` nodes with `CONTAINS`, `ABOUT`, `SUPERSEDED_BY`, and `SUPERSEDES` relationships, exportable as JSON.
- **Zero-Config Offline Out of the Box**: Runs locally without requiring an API key using FastEmbed and a deterministic heuristic auditor.
- **Multi-LLM Integration**: Seamlessly switch to live LLM evaluation with Groq, OpenAI (or any OpenAI-compatible endpoint), or Google Gemini.
- **Dual Frontend Interfaces**: Includes both a lightweight built-in FastAPI static dashboard and a modern React + Vite + Tailwind CSS web app.

---

## 🚀 Quickstart

### 1. Clone & Set Up Environment

```bash
git clone https://github.com/ishanegi7/ContextDrift.git
cd ContextDrift

# Create and activate a virtual environment
python -m venv .venv
# On Windows:
.\.venv\Scripts\activate
# On Linux/macOS:
# source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Configure Environment (Optional)

```bash
cp .env.example .env
```

*By default, no API key is required.* ContextDrift runs out of the box using FastEmbed and an offline heuristic evaluator. To use a cloud LLM, set ONE of:
- `GROQ_API_KEY=...`
- `OPENAI_API_KEY=...`
- `GEMINI_API_KEY=...`

### 3. Run the Backend Server

```bash
uvicorn app.main:app --reload
```

- **Built-in Dashboard**: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- **OpenAPI Swagger Docs**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### 4. Run the React Frontend (Optional)

```bash
cd frontend
npm install
npm run dev
```

The React dashboard runs at [http://localhost:5173](http://localhost:5173).

---

## ⏱️ 60-Second Demo Walkthrough

1. **Ingest and test tab**:
   - Click **A: Ingest Leave Policy 2024** (*"Employees get 24 paid annual leaves..."*).
   - Click **B: Ingest Leave Policy 2026** (*"Employees get 15 paid annual leaves..."*).
   - Observe the neighborhood search trace, the **`CONTRADICTORY`** verdict (24 to 15), and the real-time word-level diff. The 2024 chunk is marked red (`deprecated`), and the 2026 chunk is marked green (`active`).
2. **RAG playground tab**:
   - Ask: *"How many paid annual leaves do employees get?"*
   - The response cites the 2026 policy. The 2024 policy appears under **Blocked as stale** with the exact deprecation reason.
3. **Conflict resolution tab**:
   - Click **Revert / undo** on the conflict card.
   - Return to the RAG playground and ask the question again: the 2024 chunk is back in use!
   - Click **Re-apply healing** to restore the automated deprecation.

---

## 📡 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/ingest` | Ingest document via JSON (`{doc_name, text}`) or multipart form (`doc_name`, `text`, `file`) |
| `POST` | `/api/query` | Query RAG with `{prompt, top_k}`; returns `answer`, `used_chunks`, and `blocked_chunks` |
| `GET` | `/api/chunks` | Retrieve all chunks with metadata (`?status=latest\|deprecated\|rejected`) |
| `GET` | `/api/audit-logs` | Retrieve the self-healing timeline (`?conflicts_only=true&limit=100`) |
| `POST` | `/api/conflicts/{id}/toggle` | Revert or re-apply a specific self-healing decision |
| `GET` | `/api/lineage` | Export the knowledge lineage graph (`nodes`, `edges`, `stats`) |
| `GET` | `/api/stats` | System health score, chunk counts, and healed/reverted metrics |
| `GET` | `/api/health` | Active embedder, model name, and LLM evaluator status |
| `POST` | `/api/reset` | Clear all chunks, SQLite lineage graph, and audit records |

### Ingestion Example

```bash
curl -X POST http://127.0.0.1:8000/api/ingest \
  -H "Content-Type: application/json" \
  -d '{"doc_name":"leave_2024.md","text":"Employees get 24 paid annual leaves per year."}'
```

---

## 📂 Project Structure

```
ContextDrift/
├── app/
│   ├── main.py           # FastAPI application, ingest & query pipelines, routes
│   ├── config.py         # Environment-driven settings and model provider selection
│   ├── models.py         # Pydantic v2 schemas for requests, responses, and evaluation
│   ├── vector_store.py   # Semantic chunker, FastEmbed/hashing embedder, ChromaDB wrapper
│   ├── evaluator.py      # Multi-provider conflict auditor (Groq / OpenAI / Gemini / Mock)
│   ├── graph_lineage.py  # SQLite knowledge lineage graph and audit logger
│   └── static/           # Single-page dashboard (index.html, app.js, Tailwind CSS)
├── frontend/             # Modern React + Vite + Tailwind CSS dashboard
│   ├── src/              # React components (Ingest, Conflicts, Playground, Diff)
│   └── package.json
├── .env.example          # Sample environment configuration
├── requirements.txt      # Core Python dependencies
├── netlify.toml          # Netlify deployment configuration
└── README.md             # Project documentation
```

---

## 📄 License

This project is licensed under the MIT License.
