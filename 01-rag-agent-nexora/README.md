# RAG AI Agent — IT Outsourcing (Nexora)

An n8n Retrieval-Augmented Generation (RAG) workflow with a Telegram bot interface and a built-in document ingestion form, designed to answer questions about Nexora's IT outsourcing services, tech stacks, NDA, onboarding, and T&M reporting strictly from uploaded documents.

## Architecture

(workflow.png)

The workflow consists of two main pipelines:

1. **Document Ingestion:**
   - Accepts `.pdf`, `.docx`, `.txt`, and `.csv` files via an n8n Form Trigger.
   - Splits documents using `Recursive Character Text Splitter` (chunk overlap: `200`).
   - Generates embeddings with local **Ollama (`bge-m3:latest`)** and stores them in `Simple Vector Store` (`rag_it_outsourcing`).

2. **Telegram RAG Bot:**
   - Receives user messages via **Telegram Trigger**.
   - Routes queries to an **AI Agent** powered by local **Ollama (`qwen3.5:4b`)** with `Simple Memory` (keyed by Telegram `chat.id`).
   - Retrieves top-3 relevant document chunks via the `knowledge_base` vector store tool (`bge-m3:latest`).
   - Strips Markdown special characters and sends a grounded reply back to Telegram (or advises contacting a manager if the information is missing).

## Demo

![Telegram Bot Demo](demo-chat.png)

## Tech Stack

- **Orchestration:** n8n
- **LLM:** Ollama (`qwen3.5:4b`, `numCtx: 8192`)
- **Embeddings:** Ollama (`bge-m3:latest`)
- **Vector Store:** n8n In-Memory Simple Vector Store
- **Interface:** Telegram Bot API & n8n Form Trigger

## Setup Instructions

1. Open your n8n instance and create a new workflow.
2. Click **`...`** (top right) → **Import from File** → select `RagSystemWorkflow.json`.
3. Configure your own **Credentials** in the corresponding nodes:
   - **Ollama account** (with `qwen3.5:4b` and `bge-m3:latest` pulled locally)
   - **Telegram Bot API** token
4. Run the **On form submission** trigger to upload your knowledge base files (`.pdf`, `.docx`, `.txt`, or `.csv`).
5. Activate the workflow (using a public HTTPS webhook URL for Telegram) and send a message to your bot.

> **Note:** Since `Simple Vector Store` runs in memory, you will need to re-upload documents after restarting n8n. For production use, swap it with a persistent vector database (e.g., Qdrant, Pinecone, or PGVector).