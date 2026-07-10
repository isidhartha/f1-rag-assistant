# F1 RAG Assistant

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-rag-assistant)](https://github.com/isidhartha/f1-rag-assistant/discussions)

A Retrieval-Augmented Generation (RAG) assistant for Formula 1 knowledge. Ingests race documents, regulations, and historical results, embeds them into a vector store, then answers natural-language queries with GPT-4o and cited sources.

## Features

- Document ingestion with automatic chunking and embedding
- Semantic vector search (OpenAI text-embedding-3-small)
- GPT-4o answer generation with source citations
- CLI interface: ingest docs, ask questions
- Extensible knowledge base — add any text/markdown/PDF
- Persistent vector store (no re-embedding on restart)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Embeddings | OpenAI text-embedding-3-small |
| Generation | GPT-4o |
| Vector Store | OpenAI Vector Store API |
| Runtime | Node.js 20+, TypeScript |

## Setup

```bash
git clone https://github.com/ramsidhartha/f1-rag-assistant
cd f1-rag-assistant
npm install
cp .env.example .env  # add your OPENAI_API_KEY
npm run ingest        # index documents
npm run ask -- "Who won the 2024 Monaco GP?"
```

## Architecture

```mermaid
flowchart LR
    A[Documents] --> B[Chunker]
    B --> C[OpenAI Embeddings]
    C --> D[Vector Store]
    E[User Query] --> F[Query Embedder]
    F --> D
    D --> G[Top-K Retrieval]
    G --> H[GPT-4o]
    H --> I[Answer + Citations]
```

## Screenshots

> 📸 Screenshots coming soon

## Author

Ram Sidhartha

---

## Demo

![Demo](docs/images/demo.gif)

### Desktop View

![Desktop screenshot](docs/images/screenshot_desktop.png)

### Key Feature

![Feature screenshot](docs/images/screenshot_feature.png)

### Mobile View

![Mobile screenshot](docs/images/screenshot_mobile.png)
