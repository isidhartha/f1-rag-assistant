# Module API — F1 RAG Assistant

---

## `ingest(filePath: string): Promise<void>`

Loads, chunks, embeds, and stores a document in the vector store.

**Parameters:** `filePath` — absolute or relative path to a text or markdown file.

---

## `query(question: string): Promise<{ answer: string; sources: string[] }>`

Embeds the question, retrieves top-K context chunks, and generates an answer.

**Returns:** `{ answer, sources }` where `sources` is an array of source filenames.

---

## `getContext(query: string, topK: number): Promise<Chunk[]>`

Low-level retrieval function. Returns the top-K most semantically similar chunks.

**Type:** `Chunk = { text: string; source: string; score: number }`

---

## `clearStore(): Promise<void>`

Deletes all embeddings from the vector store (useful for re-ingestion).
