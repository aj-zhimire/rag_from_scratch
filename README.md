# rag_from_scratch

A small from-scratch RAG learning project using:

- `ChromaDB` for vector storage and retrieval
- `sentence-transformers/all-mpnet-base-v2` for embeddings
- `Ollama` with `qwen2.5:7b` for local answer generation

## Current Workflow

1. Load PDF files from `data/`
2. Extract text with `pypdf`
3. Chunk documents into smaller passages
4. Embed chunks with `all-mpnet-base-v2`
5. Store chunks in a persistent Chroma collection
6. Retrieve relevant chunks for a question
7. Send retrieved context to a local LLM through Ollama

## Project Files

- `rag.ipynb`: main notebook for loading, chunking, embedding, retrieval, and generation
- `data/`: source PDF files
- `chroma_db/`: local Chroma persistence directory

## Local Requirements

- Python virtual environment
- Ollama running locally on `127.0.0.1:11434`
- Local Ollama model such as `qwen2.5:7b`

## Next Steps

- Add retrieval evaluation for contextual relevance
- Add answer evaluation for faithfulness
