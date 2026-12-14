# Medisyn

Biomedical literature RAG and conversational research assistant built with **FastAPI**, **LangGraph**, **ChromaDB**, **BioPython**, and **Hugging Face** models.

## How It Works

1. **PubMed Ingestion (`load_docs.py`, `split_docs.py`, `store_docs.py`)**: Queries PubMed via `Bio.Entrez` (`esearch` / `efetch`), extracts article abstracts and metadata (title, journal, language, publication year/month), splits them with `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=200`), and stores them in batches of 5,000 in ChromaDB (`./chroma_langchain_db`).
2. **Models & Vector Store (`chat_model.py`, `embedding_model.py`, `chroma.py`)**: Uses `sentence-transformers/all-mpnet-base-v2` for embeddings and `TinyLlama/TinyLlama-1.1B-Chat-v1.0` (`HuggingFacePipeline` wrapped in `ChatHuggingFace`) for generation.
3. **Agent & Memory (`agent.py`, `retrieve.py`, `context.py`)**: Runs a LangGraph `create_react_agent` with a `retrieve` tool (`similarity_search(..., k=2)`) and `MemorySaver` for thread-scoped conversation history.
4. **API & UI (`main.py`, `template.py`)**: Exposes REST and WebSocket endpoints plus an HTML chat interface.

## Quick Start

```bash
cd temp_repos/Medisyn
python -m venv medisyn_env
medisyn_env\Scripts\activate   # Windows
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

- **Web UI**: `http://localhost:8000`
- **Swagger Docs**: `http://localhost:8000/docs`
- **Ingest a topic**: `POST /ingest_topic` with `{"topic": "your topic"}`
- **Chat**: `POST /chat` with `{"topic": "your topic", "messages": ["..."], "thread_id": "session_1"}` or connect via `ws://localhost:8000/ws/{thread_id}`
