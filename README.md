# Chatbot AI — Local RAG Backend

A retrieval-augmented generation prototype for asking questions about uploaded documents. The FastAPI backend ingests and splits documents, stores embeddings in ChromaDB, retrieves relevant passages, and streams responses using a locally served Ollama model. A Streamlit interface calls the backend.

For my newer document and website-based RAG application, see [AI Avatar Chatbot](https://github.com/Krishna-Kush-05/Ai-Avatar-Chatbot).

## Stack

- Python, FastAPI and Uvicorn
- LangChain, sentence-transformers and ChromaDB
- Ollama (default model: `mistral`, configurable with `OLLAMA_MODEL`)
- Streamlit

## Run locally

Install Python and Ollama, start Ollama, and pull the model (e.g. `ollama pull mistral`). From the repository root:

```bash
python -m venv .venv
```

Activate the virtual environment and install dependencies:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

In another terminal with the environment activated:

```bash
streamlit run streamlit_app.py
```

The backend runs at http://localhost:8000 (interactive API docs at `/docs`).

## API

- `POST /upload_knowledge` — upload documents for indexing.
- `POST /query` — query indexed knowledge and generate a response.
- `GET /db_stats` — database status.
- `POST /reset_db` — clear indexed data.

## Scope

This is a local prototype, not a production service. No authentication or measured answer-quality benchmark is documented here. Do not expose it to the public internet without securing the endpoints, especially the reset operation, and reviewing data handling.
