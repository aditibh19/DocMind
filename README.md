# DocMind

A document Q&A app built on retrieval-augmented generation (RAG). You upload files, ask questions in a chat, and get answers based on your own documents, with the source file and page shown for each answer.

I built it to understand how a RAG system fits together end to end: ingestion, vector storage, retrieval, prompting, chat memory, and keeping each user's data separate.

![Home](screenshots/home.png)

## What it does

- Upload PDF, Word, Markdown, TXT and CSV files (single or multiple, up to 25 MB each)
- Ask questions across all your documents or just one
- Answers include citations (file name, page, matching snippet)
- Streaming responses, so text appears as it is generated
- Follow-up questions work; conversation history is stored in the database
- A search dialog that shows the raw chunks matching a query, with similarity scores
- A document view that shows how a file was split into chunks
- Login with JWT; every user only sees and searches their own documents

## Architecture

```mermaid
flowchart LR
    UI["React frontend<br/>(Vite, Zustand)"] -->|REST + JWT| API["Spring Boot API"]

    subgraph Backend
        API --> Ingest["Ingestion pipeline<br/>parse, chunk, embed"]
        API --> RAG["RAG service<br/>retrieve, build prompt, call LLM"]
        RAG --> Mem["Chat memory<br/>(JPA)"]
    end

    Ingest -->|embeddings| PG[("PostgreSQL + pgvector")]
    RAG -->|similarity search<br/>filtered by userId| PG
    Mem --> PG
    Ingest -->|embedding calls| LLM["LLM provider<br/>(OpenAI or Ollama)"]
    RAG -->|chat calls| LLM
```

Everything persistent lives in one PostgreSQL instance: users, document metadata, conversations, chat messages and the vector store. There is no separate vector database to run.

### Ingestion flow

1. The file is uploaded and a `document_metadata` row is created with status `PROCESSING`.
2. The text is extracted (Spring AI's PDF reader for PDFs, Apache Tika for everything else).
3. The text is split into token-based chunks.
4. Each chunk is tagged with metadata: `userId`, `documentId`, `fileName`, `pageNumber`, `chunkIndex`.
5. Chunks are embedded and written to the `vector_store` table.
6. The status becomes `INDEXED`, or `FAILED` with the error message saved on the row.

### Query flow

1. The question comes in with a `conversationId` (and optionally a `documentId`).
2. The question is embedded and searched against pgvector, **filtered by the logged-in user's id**.
3. The top matching chunks are put into the system prompt as context.
4. Previous messages for the conversation are loaded from the database and added by Spring AI's memory advisor.
5. The LLM answers, and the new messages are saved.
6. The response returns the answer plus a citation for each chunk used.

## Design decisions

**pgvector instead of a dedicated vector database.** One database to run, and relational data and vectors can be queried and backed up together. For a project of this size the extra service would add setup cost without a real benefit. At large scale a dedicated vector store would be worth reconsidering.

**User isolation through metadata filtering.** Each chunk stores its owner's `userId`, and every similarity search applies that filter. The filter is applied on the server, so the client cannot skip it. Document lists are scoped the same way.

**Chat memory in PostgreSQL.** Conversations and messages are stored in tables, behind Spring AI's `ChatMemory` interface. History survives restarts, and the controller code doesn't need to manage it. Only the last few messages are loaded per request.

**Stateless authentication.** JWT tokens, so any backend instance can verify a request without session storage.

**Provider abstraction.** The app talks to models through Spring AI, so switching between OpenAI and a local Ollama model is a dependency and config change, not a code change. The one thing that must match is the vector dimension: 1536 for OpenAI's `text-embedding-3-small`, 768 for `nomic-embed-text`.

**Chunk size.** Chunks are about 700 tokens. Smaller chunks give more precise matches but lose surrounding context; larger ones keep context but dilute relevance. The value is configurable.

## Tech stack

| Part | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Zustand |
| Backend | Java 21, Spring Boot 4.1, Spring AI 2.0, Spring Data JPA, Spring Security |
| Database | PostgreSQL 16 with the pgvector extension (HNSW index, cosine distance) |
| Models | OpenAI `gpt-4o-mini` and `text-embedding-3-small`, or Ollama (`llama3.2`, `nomic-embed-text`) |
| Parsing | Spring AI PDF reader, Apache Tika |
| API docs | springdoc-openapi (Swagger UI) |
| Infrastructure | Docker Compose (database) |

## Data model

- `users`: account and role
- `document_metadata`: one row per uploaded file (owner, status, pages, chunk count, error message)
- `vector_store`: chunk text, embedding and metadata (managed by Spring AI)
- `conversations`: one per chat, owned by a user
- `chat_messages`: messages in each conversation (user, assistant, system)

## Running it locally

### Prerequisites

- Java 21 or newer
- Docker Desktop
- Node.js 18 or newer
- An OpenAI API key, or Ollama for free local models (see below)

### 1. Start the database

```bash
docker compose up -d
```

This starts PostgreSQL with pgvector on port 5434. Tables are created automatically when the backend first starts.

### 2. Start the backend (port 8081)

```bash
# macOS / Linux
export OPENAI_API_KEY=your-key
./mvnw spring-boot:run
```

```powershell
# Windows PowerShell
$env:OPENAI_API_KEY="your-key"
.\mvnw.cmd spring-boot:run
```

Swagger UI is at http://localhost:8081/swagger-ui.html

If PostgreSQL rejects the connection with a time zone error (for example `Asia/Calcutta`), add `-Duser.timezone=Asia/Kolkata` to the JVM arguments:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.jvmArguments=-Duser.timezone=Asia/Kolkata"
```

### 3. Start the frontend (port 3000)

```bash
cd frontend/docmind-frontend
npm install
npm run dev
```

Open http://localhost:3000, register, upload a document, and ask a question. The dev server proxies `/api` to the backend.

### Using Ollama instead of OpenAI

1. Install Ollama and pull the models:
   ```bash
   ollama pull llama3.2
   ollama pull nomic-embed-text
   ```
2. In `pom.xml`, replace `spring-ai-starter-model-openai` with `spring-ai-starter-model-ollama`.
3. In `application-dev.yml`, replace the OpenAI block with the Ollama base URL and models, and set `spring.ai.vectorstore.pgvector.dimensions` to `768`.
4. Drop the old vector table so it is recreated with the new dimension:
   ```bash
   docker exec -it doc-mind-postgres psql -U postgres -d docmind -c "DROP TABLE IF EXISTS vector_store;"
   ```

## API

All endpoints except register and login need an `Authorization: Bearer <token>` header.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/auth/register` | Create an account |
| POST | `/api/v1/auth/login` | Log in, returns a token |
| POST | `/api/v1/documents/upload` | Upload and index one file |
| POST | `/api/v1/documents/upload-multiple` | Upload several files |
| GET | `/api/v1/documents/user` | List your documents |
| GET | `/api/v1/documents/{id}` | Get one document |
| DELETE | `/api/v1/documents/{id}` | Delete a document |
| POST | `/api/v1/chat/query` | Ask a question, returns answer and citations |
| POST | `/api/v1/chat/stream` | Same, streamed |
| POST | `/api/v1/chat/search/similarity` | Raw chunk search, no LLM |

## Configuration

Main settings are in `src/main/resources/application-dev.yml`.

| Setting | Default | Notes |
|---|---|---|
| `OPENAI_API_KEY` | none | Read from the environment |
| `JWT_SECRET` | development value | Set your own for anything real |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | localhost, 5434, docmind, postgres, postgres | Database connection |
| `app.rag.chunk-size` | 700 | Tokens per chunk |
| `app.rag.top-k` | 5 | Chunks retrieved per question |
| `spring.servlet.multipart.max-file-size` | 25MB | Upload limit |

## Screenshots

| Chat | Semantic search |
|---|---|
| ![Chat](screenshots/chat.png) | ![Search](screenshots/search.png) |

![Document chunks](screenshots/chunks.png)

## Known limitations

- Chat history is stored on the server, but the API has no endpoints yet for listing or reloading past conversations, so the UI keeps its own copy in the browser.
- The similarity threshold is 0, so retrieval always returns the top-k chunks even when none are really relevant.
- Documents are processed during the upload request. Large files would be better handled in a background job with progress updates.
- Scanned or image-only PDFs have no extractable text and fail to index (there is no OCR step).
- The single-document endpoints (get and delete by id) should also check ownership on the server.
- CORS is open and a default JWT secret ships in the config. Both are fine for local development only.
- There are only default Spring Boot tests so far.

