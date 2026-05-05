# RAG Chatbot F1

This repository is a prototype Retrieval-Augmented Generation (RAG) system for processing PDFs, storing embeddings in Qdrant, and answering questions using OpenAI.

## Overview

- `main.py`: Backend FastAPI + Inngest application that handles PDF ingestion and query events.
- `streamlit_app.py`: Simple Streamlit interface for uploading PDFs and asking questions.
- `data_loader.py`: Loads and chunks PDF text using `llama-index`.
- `vector_db.py`: Manages the Qdrant vector database.
- `custom_types.py`: Defines Pydantic models for the RAG workflow.

## Features

- Ingest PDF files into text chunks.
- Generate OpenAI embeddings using `text-embedding-3-large`.
- Store embeddings in Qdrant.
- Perform vector search to answer user questions with context.
- Web UI via Streamlit for upload and interaction.

## Requirements

- Python 3.13+
- Docker (recommended for Qdrant) or a running Qdrant instance at `http://localhost:6333`
- OpenAI API key
- Dependencies from `pyproject.toml`

## Quick Setup

1. Clone the repository:

```bash
git clone <repo-url>
cd "rag chatbot f1"
```

2. Create and activate a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

3. Install dependencies:

```powershell
pip install fastapi inngest llama-index-core llama-index-readers-file openai python-dotenv qdrant-client streamlit uvicorn
```

> Alternatively, if you want to install from `pyproject.toml`, use `pip install -e .`.

4. Run Qdrant locally:

```powershell
docker run -d --name qdrantRagDb -p 6333:6333 -v "${PWD}/qdrant_storage:/qdrant/storage" qdrant/qdrant
```

5. Create a `.env` file in the project root:

```text
OPENAI_API_KEY=your_openai_api_key_here
# optional
INNGEST_API_BASE=http://127.0.0.1:8288/v1
```

6. Start the backend FastAPI + Inngest server:

```powershell
uvicorn main:app --reload --port 8000
```

7. If needed, run the Inngest development client in another terminal:

```powershell
npx inngest-client@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
```

8. Run the Streamlit UI:

```powershell
streamlit run streamlit_app.py
```

## How to Use

1. Open the Streamlit app in your browser.
2. Upload a PDF file.
3. Once ingestion is triggered, ask a question in the form.
4. The app displays the generated answer and the source(s) retrieved from Qdrant.

## Architecture Details

- `data_loader.py`
  - Uses `PDFReader` from `llama_index.readers.file` to load PDF text.
  - Splits text into chunks of 1000 tokens with 200 tokens overlap.
  - Generates embeddings using OpenAI.

- `vector_db.py`
  - Connects to Qdrant at `http://localhost:6333`.
  - Creates a `docs` collection if it does not exist.
  - Stores vectors, payloads, and source metadata.
  - Searches for the top matching contexts for a query.

- `main.py`
  - Defines two Inngest functions:
    - `rag_inngest_pdf` for ingesting PDF files.
    - `rag_query_pdf_ai` for answering user questions.
  - `rag_query_pdf_ai` collects retrieved contexts and sends them to an OpenAI model for a concise answer.

## Event Names

- Ingest event: `rag/inngest_pdf`
- Query event: `rag/query_pdf_ai`

> Note: Make sure the event names match between `streamlit_app.py` and `main.py`.

## Troubleshooting

- If no answer appears, verify that `OPENAI_API_KEY` is set correctly.
- Ensure Qdrant is running and accessible at `http://localhost:6333`.
- Confirm that the Streamlit frontend is sending the correct ingest event name.
- If dependencies fail, reinstall them with `pip`.

## Next Improvements

- Add authentication and authorization.
- Support batch PDF ingestion.
- Add richer query UI and conversation history.
- Add fallback logic when retrieved context is insufficient.
