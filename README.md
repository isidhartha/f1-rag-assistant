# F1 RAG Assistant

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-rag-assistant)](https://github.com/isidhartha/f1-rag-assistant/discussions)

A Retrieval-Augmented Generation pipeline for answering Formula 1 questions using a vector database. You point it at URLs or text files, it scrapes and chunks the content, embeds it with OpenAI's embedding model, and stores the vectors in DataStax AstraDB. Then when you ask a question, it embeds the query, pulls the closest chunks from the vector store, and passes them to GPT-4o to generate a grounded answer.

I kept wanting to ask specific questions about F1 technical regulations and historical race data but had to read through PDFs manually. This project builds a retrieval pipeline over those documents so you can ask questions in plain English and get answers grounded in the actual source material.

The ingest script starts from a list of URLs — Wikipedia pages, race reports, regulation documents, whatever you want in the knowledge base. Playwright handles scraping so JavaScript-rendered pages work correctly. After chunking, it generates an embedding for each chunk and uploads them to an AstraDB collection. The answer script embeds your question, queries the collection for the top matches, and sends the retrieved text as context to GPT-4o.

A concrete example: asking "Why are George Russell and Max Verstappen arguing after Qatar 2024?" returns an answer pulled from the scraped article context rather than the model's pre-training knowledge, so it can reason accurately about events up to whenever you last ran the ingest.

## Features

- **Playwright-based scraper** — handles JavaScript-rendered pages that basic HTTP fetchers miss, splits the page content into overlapping text chunks
- **OpenAI text-embedding-3-small** — generates 1536-dimensional vectors for each chunk and for query text
- **AstraDB vector store** — uses `@datastax/astra-db-ts` to create a collection, upload chunked embeddings, and query by vector similarity
- **Source-tagged documents** — each stored chunk includes the source URL alongside the vector and text for traceability
- **Two-script architecture** — `ingest.ts` builds the knowledge base, `answer.ts` queries it; you run them separately so ingestion is a one-time or on-demand step
- **GPT-4o answer generation** — takes the retrieved chunks as context and generates a natural-language answer
- **TypeScript end to end** — both scripts run with `ts-node`, no build step required for development
- **Extensible URL list** — add any URL to the `urls` array in `ingest.ts` to expand the knowledge base

## Tech Stack

| Library | Purpose |
|---|---|
| `@datastax/astra-db-ts` | AstraDB client for vector store operations |
| `openai` | Embeddings (`text-embedding-3-small`) and chat completion (`gpt-4o`) |
| `langchain` | Document loading and text splitting |
| `playwright` | Scraping JavaScript-rendered pages |
| `TypeScript 5` | Runtime via `ts-node` |

## Setup

```bash
git clone https://github.com/isidhartha/f1-rag-assistant.git
cd f1-rag-assistant
npm install
cp .env.example .env
```

Fill in `.env`:

```
OPENAI_API_KEY=sk-...
ASTRA_DB_APPLICATION_TOKEN=AstraCS:...
ASTRA_DB_API_ENDPOINT=https://<your-db-id>-<region>.apps.astra.datastax.com
ASTRA_DB_COLLECTION=f1_knowledge
```

Ingest your knowledge base:

```bash
npm run ingest
```

Ask a question:

```bash
npm run answer
```

To change the question, edit the `askQuestion(...)` call in `src/answer.ts`. To add more sources, add URLs to the `urls` array in `src/ingest.ts` and re-run ingest.

## Architecture

```mermaid
flowchart LR
    A[URL list\ningest.ts] --> B[Playwright scraper\nJS-rendered page content]
    B --> C[LangChain text splitter\nchunks with overlap]
    C --> D[OpenAI Embeddings\ntext-embedding-3-small]
    D --> E[AstraDB Collection\nvector + text + source]

    F[User question\nanswer.ts] --> G[Embed query\ntext-embedding-3-small]
    G --> H[Vector similarity search\nAstraDB top-K]
    H --> I[GPT-4o\nquestion + retrieved context]
    I --> J[Answer]
```

## Demo

![Desktop view](docs/images/screenshot_desktop.png)

![Feature highlight](docs/images/screenshot_feature.png)

<details>
<summary>Mobile / compact view</summary>

![Mobile view](docs/images/screenshot_mobile.png)

</details>

![Demo walkthrough](docs/images/demo.gif)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT

## Author

[isidhartha](https://github.com/isidhartha)
