# Architecture — F1 RAG Assistant

## Overview

A two-phase RAG system: an offline ingestion pipeline and an online query pipeline.

## Ingestion Pipeline (`npm run ingest`)

1. **Document loading** — reads files from the `data/` directory (Markdown, plain text)
2. **Chunking** — splits documents into overlapping chunks (~500 tokens with 50-token overlap) to preserve context at boundaries
3. **Embedding** — each chunk is embedded using `text-embedding-3-small` (1536 dimensions)
4. **Storage** — embeddings and metadata stored in the OpenAI Vector Store (or local file store)

## Query Pipeline (`npm run ask`)

1. **Query embedding** — the user's question is embedded with the same model
2. **Top-K retrieval** — cosine similarity search returns the `TOP_K` most relevant chunks
3. **Context assembly** — retrieved chunks are concatenated into a prompt context block
4. **Generation** — GPT-4o produces an answer grounded in the retrieved context, with source filenames cited

## Chunking Strategy

Recursive character splitting respects paragraph and sentence boundaries before falling back to character splits. This reduces the probability of splitting mid-sentence which degrades embedding quality.

## Vector Store

The OpenAI Vector Store API is used for simplicity. For a self-hosted alternative, pgvector or ChromaDB can be dropped in by replacing the store adapter.
