<div align="center">

# Local AI Agent with RAG

### Ask your own knowledge base. Get answers grounded in what it says.

An end-to-end, local-first AI assistant built with **Python, LangChain, Ollama, ChromaDB, FastAPI, and PostgreSQL**. It retrieves relevant restaurant information and reviews, then gives that evidence to a locally served language model to answer questions.

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Ollama](https://img.shields.io/badge/LLM-Ollama-black?logo=ollama&logoColor=white)](https://ollama.com/)
[![Vector store](https://img.shields.io/badge/vector%20store-ChromaDB-EE4C2C)](https://www.trychroma.com/)

</div>

---

## The idea

Most chatbots answer from what a model remembers. This project takes a different route: **find relevant source material first, then answer from that context**.

```text
Your question → semantic search → relevant source passages → local LLM → grounded answer
```

The bundled demo knowledge base contains restaurant information and customer reviews. The architecture is split into small, replaceable layers, from document loading through the API and desktop client.

## A look inside

<p align="center">
  <img src="docs/assets/desktop-preview.svg" alt="Illustrative preview of the dark-themed Local AI Agent desktop chat interface" width="760">
</p>
<p align="center"><sub>Desktop UI preview — an illustration of the PySide6 client, not a captured running-app screenshot.</sub></p>

<p align="center">
  <img src="docs/assets/architecture.svg" alt="Architecture diagram showing document ingestion, local embeddings and Chroma retrieval, FastAPI chat, Ollama generation, and PostgreSQL conversation persistence" width="900">
</p>
<p align="center"><sub>One request path, with retrieval, generation, and durable conversation history kept in distinct components.</sub></p>

## What it does

- **Answers from retrieved context.** ChromaDB retrieves the five most relevant chunks from the restaurant knowledge base before generation.
- **Runs models locally.** Ollama serves `llama3.2` for chat and `mxbai-embed-large` for embeddings.
- **Keeps conversation history durable.** PostgreSQL stores conversations and messages; session IDs let the API reconnect a request to its conversation.
- **Exposes a REST API.** FastAPI provides health checks, session creation/revocation, and chat endpoints, with interactive API docs.
- **Includes a desktop client.** A PySide6 chat UI talks to the backend over HTTP; blocking chat requests run outside the GUI thread.
- **Loads multiple document formats.** Ingestion has loaders for CSV, code, DOCX, Markdown, PDF, and plain text.

> **Current scope:** the desktop file-picker is a UI hook only; selected files are not yet uploaded to or ingested by the API. The current RAG index is built from the bundled restaurant dataset.

## Architecture

```text
Documents ──► loaders ──► chunks ──► Ollama embeddings ──► ChromaDB
                                                               │
Desktop UI ──HTTP──► FastAPI ──► ChatEngine ──► retrieval ─────┤
                           │                 └──► Ollama LLM ◄─┘
                           └──► SessionManager ──► PostgreSQL
```

The layers have focused responsibilities:

| Layer | Responsibility |
| --- | --- |
| `ingestion/` | Detect file types, load source files, and split documents into chunks. |
| `knowledge/` | Embed, persist, and retrieve relevant chunks from ChromaDB. |
| `chat/` | Combine retrieved context and conversation history into an LLM request. |
| `api/` | Validate requests and expose health, session, and chat endpoints. |
| `persistence/` | Store sessions, conversations, and messages in PostgreSQL. |
| `gui/` | Provide a desktop chat client that communicates with the API. |

## Run it locally

### Requirements

- Python 3.13
- [Ollama](https://ollama.com/) with the two models used by this project
- PostgreSQL

### 1. Install Python dependencies


```bash
git clone https://github.com/OffensiveBackend/LocalAIAgentWithRAG
cd LocalAIAgentWithRAG
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r project_setup/requirements.txt
```

On Windows PowerShell, activate the environment with:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 2. Start Ollama and fetch the models

Make sure the Ollama service is running, then:

```bash
ollama pull llama3.2
ollama pull mxbai-embed-large
```

### 3. Configure PostgreSQL

Create a PostgreSQL database, then set its connection URL in a root-level `.env` file:

```dotenv
DATABASE_URL=postgresql://postgres:your-password@localhost:5432/local_ai_agent
```

Apply the project schema to that database:

```bash
psql "postgresql://postgres:your-password@localhost:5432/local_ai_agent" \
  -f persistence/database/schema.sql
```

Replace the example username, password, and database name with your local PostgreSQL settings. The `.env` file is loaded by the application and should stay out of version control.

### 4. Start the API

```bash
uvicorn api.server:app --host 127.0.0.1 --port 8000 --reload
```

On startup, the RAG layer loads the bundled restaurant files and uses the persistent Chroma store at `cache/chrome_langchain_db`. The API is available at `http://127.0.0.1:8000`; interactive docs are at [`/docs`](http://127.0.0.1:8000/docs).

### 5. Open the desktop client (optional)

In another terminal, with the virtual environment active:

```bash
python -m gui.main
```

The standalone command-line chat is also available:

```bash
python app.py
```

## Try the API

Create a session:

```bash
curl -X POST http://127.0.0.1:8000/sessions
```

Use the returned `session_id` to ask a question:

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"session_id":"<session-id>","question":"What do customers say about the restaurant?"}'
```

Other useful endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Check that the API is responding. |
| `POST` | `/sessions` | Create a persistent conversation session. |
| `POST` | `/chat` | Ask a question in a session. |
| `DELETE` | `/sessions/{session_id}` | Revoke a session without deleting its conversation. |

## Project layout

```text
api/                 FastAPI routes and request/response models
chat/                Chat engine, Ollama prompt, and conversation history
gui/                 PySide6 desktop client
ingestion/           File loaders, type detection, and chunking
knowledge/           Chroma vector store and retrieval
persistence/         PostgreSQL schema and repositories
data/                Bundled restaurant details and review dataset
tests/               Ingestion and RAG exploration scripts
docs/assets/         README visuals
```

## Engineering notes

Retrieval quality is a separate engineering problem from generation. The project keeps the retriever behind a small knowledge-service boundary and records investigation notes on validating the pipeline—from ingestion and vector persistence to retrieved evidence and the final answer—in [`engineering-log/`](engineering-log/).

The tests directory currently contains exploratory scripts rather than a fully automated test suite.

## Next steps

- Connect desktop file selection to a real upload-and-ingest API.
- Add automated tests for session lifecycle and retrieval behavior.
- Add retrieval diagnostics and answer-grounding evaluation.
- Expand the knowledge base beyond the bundled restaurant example.

---

<div align="center">

**Built to explore practical, inspectable local-first RAG — one layer at a time.**

</div>
