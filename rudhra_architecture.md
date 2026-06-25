# Rudhra — Complete Backend & System Architecture

---

## 1. System Topology

Rudhra is a multi-capability AI assistant platform composed of four distinct runtime layers that communicate via HTTP and IPC.

```
┌─────────────────────────────────────────────────────────────────┐
│                      FRONTEND (Next.js)                         │
│  rudhra-ui/ — React components, App Router, SSE consumers       │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP / Server-Sent Events (SSE)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              API GATEWAY  (FastAPI — api_server.py)             │
│  • CORS middleware                                              │
│  • Route dispatch                                               │
│  • Pydantic request validation                                  │
│  • asyncio.to_thread() for sync isolation                       │
│  • StreamingResponse for SSE streaming                          │
└───────┬──────────────────┬──────────────────────────────────────┘
        │                  │
        ▼                  ▼
┌──────────────┐   ┌────────────────────────────────────────────────┐
│  FAST LLM    │   │        LANGGRAPH AGENT ENGINE (backend.py)     │
│ (gpt-4o-mini │   │  • UnifiedAgent / StateGraph                   │
│  via OpenR.) │   │  • Tool Router Loop (max 10 steps)             │
│  Direct gen  │   │  • web_search_tool (Tavily)                    │
│  for simple  │   │  • generate_image_tool (FLUX)                  │
│  queries +   │   │  • GitHub Tools (mcp_tools.py)                 │
│  translation │   │  • MCP Servers: Calendar + Filesystem          │
└──────────────┘   └────────────────────────────────────────────────┘
        │                  │
        └──────────┬───────┘
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│               DATABASE LAYER  (db_bck.py)                       │
│  PostgreSQL (LOCAL — localhost) + Railway (REMOTE cloud)        │
│  Tables: chat_threads, chat_messages, chat_attachments,         │
│          chat_download_configs, checkpoints (LangGraph)         │
└─────────────────────────────────────────────────────────────────┘
        │                  │
        ▼                  ▼
┌──────────────┐   ┌────────────────────────────────────────────────┐
│  FAISS VDB   │   │       PLAN & STUDY DB (plan_study_db.py)       │
│  (disk/index)│   │  tasks table — LOCAL + REMOTE Railway sync     │
└──────────────┘   └────────────────────────────────────────────────┘
```

---

## 2. API Gateway — `api_server.py`

**Framework:** FastAPI with a single `APIRouter` mounted at `/api`.

### 2.1 Startup Lifecycle

```python
@app.on_event("startup")
async def startup_event():
    asyncio.create_task(agent_core.initialize())   # Non-blocking agent boot
    
@app.on_event("startup")
async def init_plan_study_schema():
    await asyncio.to_thread(init_plan_schema)       # DB schema migration
```

On startup, two concurrent tasks fire:
1. The `UnifiedAgent` is initialized in the background (spawns MCP subprocess servers, builds LangGraph graph, binds tools).
2. The PostgreSQL `tasks` schema is migrated for Plan & Study.

### 2.2 Dual-LLM Routing Strategy

Every chat request passes through a **keyword heuristic dispatcher**. This avoids the latency of the full agent for simple conversational queries.

```
POST /api/chat → hybrid_stream()
       │
       ▼
  keyword match?  ──YES──→  agent_core.ready? ──YES──→ LangGraph Agent
       │                            │
       │                           NO ──→ FAST_LLM (fallback)
       │
      NO ──→ FAST_LLM (direct streaming)
```

**Tool-trigger keywords (fires Agent path):**
`latest, news, today, price, stock, live, ipl, score, current, real-time, search, find, what is, who is, repo, github, project, save, desktop, file, folder, directory, calendar, meeting, event, generate, image, draw`

**Models in use:**

| Role | Model | Provider | Temp |
|---|---|---|---|
| `FAST_LLM` (simple chat + translate) | `gpt-4o-mini` | OpenRouter | 0.7 |
| `UnifiedAgent.llm` (agent reasoning) | `gpt-4o-mini` | OpenRouter | 0.1 |
| RAG generation (`rag_llm`) | `gpt-4o-mini` | OpenRouter | 0.1 |
| Vision analysis | `llama-3.2-11b-vision-instruct` | NVIDIA NIM | — |
| Audio transcription | `gemini-2.5-flash` | Google GenAI | — |

### 2.3 SSE Streaming Pattern

All chat and RAG responses use `StreamingResponse` with `media_type="text/event-stream"`. Every chunk is a JSON-encoded SSE event:

```
data: {"type": "title",  "title": "Thinking..."}   ← Handshake (keeps proxy alive)
data: {"type": "chunk",  "content": "..."}          ← Token stream
data: {"type": "done"}                              ← Terminal signal
data: {"type": "error",  "content": "..."}          ← Error signal
```

> [!IMPORTANT]
> The `title` handshake event is sent *before* any LLM call. This is a critical architectural decision: it prevents Nginx/proxy 504 timeouts on long-running model calls.

---

## 3. LangGraph Agent Engine — `backend.py`

### 3.1 State Machine

```python
class ChatState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]
    image_bytes: Optional[bytes]
```

The graph is a **single-node cycle** with implicit self-looping via the tool execution while-loop inside `agent_node`. It compiles with a `PostgresSaver` checkpointer, meaning every agent state snapshot is persisted to PostgreSQL keyed by `thread_id`.

```
START → agent_node → END
          ↑___↑  (internal tool loop, max 10 steps)
```

### 3.2 Tool Execution Loop

```python
while steps < 10:
    response = self.llm_with_tools.invoke([sys_msg] + messages)
    
    if not response.tool_calls:
        return {"messages": [response]}   # Terminal — no more tools needed
    
    for call in response.tool_calls:
        result = tool_obj.invoke(args)    # Execute tool
        messages.append(ToolMessage(...)) # Feed result back to LLM
    
    steps += 1
```

The LLM continues calling tools until it produces a response with no `tool_calls`, or the step ceiling (10) is hit.

### 3.3 Tool Inventory

| Tool | Implementation | Type |
|---|---|---|
| `web_search_tool` | Tavily `advanced` search, 10 results, raw content | LangChain `@tool` |
| `generate_image_tool` | FLUX model via `image_gen.py`, returns `[IMAGE_BASE64]` | LangChain `@tool` |
| `list_github_repos` | GitHub REST API v3 | `mcp_tools.py` function |
| `count_github_repos` | GitHub REST API v3 | `mcp_tools.py` function |
| `get_repo_details` | GitHub REST API v3 | `mcp_tools.py` function |
| `list_repo_files` | GitHub REST API v3 | `mcp_tools.py` function |
| `read_repo_file` | GitHub REST API v3, base64 decode | `mcp_tools.py` function |
| `detect_repo_tech_stack` | GitHub REST API v3 `/languages` | `mcp_tools.py` function |
| `add_event` | Calendar MCP server (stdio) | MCP via `calendar_server.py` |
| `get_events` | Calendar MCP server (stdio) | MCP via `calendar_server.py` |
| File system tools | Filesystem MCP server (stdio) | MCP via `filesystem_server.py` |

### 3.4 Image Data Flow (Special Case)

When `generate_image_tool` runs, it returns a `[IMAGE_BASE64]` prefixed string. The agent node intercepts this *before* creating an `AIMessage`:

```python
if result.startswith("[IMAGE_BASE64]"):
    img_data = base64.b64decode(result.replace("[IMAGE_BASE64]", ""))
    att_id = db_manager.save_image_attachment(active_tid, img_data)
    return {"messages": [AIMessage(content=f"[IMAGE_STORED_ID:{att_id}]")]}
```

The image bytes are persisted to the `chat_attachments` table (PostgreSQL `BYTEA`). The frontend receives the attachment ID and fetches the image via a separate `/api/attachments/{id}` call, decoupling generation from delivery.

### 3.5 Multi-Modal Vision

Image analysis uses **NVIDIA NIM** (not OpenRouter) because `gpt-4o-mini` via OpenRouter doesn't support vision in tool-bound agents. The `analyze_image()` method POSTs raw base64 image data to `integrate.api.nvidia.com` with `meta/llama-3.2-11b-vision-instruct` and injects the description as a `SystemMessage` into the agent's message list.

### 3.6 Audio Transcription

Voice input is handled separately from the agent loop via `POST /api/voice/transcribe`. The audio bytes are sent to **Gemini 2.5 Flash** using the Google GenAI SDK's native multi-modal parts API (`types.Part.from_bytes`), which natively handles `audio/webm`. The transcribed text is then routed through the normal chat pipeline.

---

## 4. MCP Server Architecture

The project implements **two local MCP servers** that run as subprocesses, communicating over `stdio` using the MCP protocol:

```
api_server.py (Parent Process)
    └── backend.py: MultiServerMCPClient
            ├── calendar_server.py  (child subprocess, stdio)
            └── filesystem_server.py (child subprocess, stdio)
```

### 4.1 Calendar MCP Server (`calendar_server.py`)

**Storage Strategy — Dual Persistence:**
1. **Local JSON** (`calendar_db.json`): Acts as the primary fast-write store. Events are written here first.
2. **Remote PostgreSQL** (Railway): On every `save_db()` call, a `threading.Thread` daemon is spawned to asynchronously sync all local events to the cloud `events` table.

The calendar uses natural language date parsing via `dateutil.parser.parse(fuzzy=True)` as a fallback to `strptime`, making it resilient to conversational date formats like "tomorrow at 3pm".

Events older than 2 days are automatically **pruned** from the local JSON on every `load_db()` call via `prune_db()`.

---

## 5. RAG Pipeline — Document Intelligence

### 5.1 Ingestion Flow (`ingest_service.py`)

```
User uploads PDF
    │
    ▼
SHA-256 hash of raw bytes (rag_manager.py)
    │
    ├── hash exists in registry.json? → return "exists" (dedup)
    │
    └── New file:
            ├── Save raw PDF to /data/{hash}.pdf
            ├── Extract text per page (pypdf)
            ├── Chunk text: CHUNK_SIZE=1000, OVERLAP=300 (sliding window)
            ├── Create LangChain Documents with metadata: {source, page, chunk, hash}
            ├── Embed with OpenAI text-embedding-3-small (via OpenRouter)
            ├── Build FAISS index
            ├── Save FAISS index to /index/{hash}/
            └── Append entry to registry.json
```

**Key design decision:** Each uploaded document gets its **own isolated FAISS index** at `index/{sha256_hash}/`. This means query-time retrieval is always scoped to a single document — there is no shared vector space. This prevents cross-document context contamination.

### 5.2 Query Flow (`POST /api/rag/query`)

```
Query + document hash
    │
    ├── SSE handshake: "Reading PDF..."
    │
    ├── FAISS.load_local(index/{hash}/)
    │
    ├── similarity_search(query, k=5) → top-5 chunks
    │
    ├── Web search trigger check:
    │       keywords: [latest, news, today, price, stock, live, ...]
    │       + TAVILY_API_KEY present?
    │               ↓ YES
    │       TavilyClient.search(advanced, max_results=3, include_answer=True)
    │       → web_context string (currently isolated from final prompt)
    │
    ├── Strict document-only prompt:
    │       "If context contains answer → generate detailed answer
    │        If NOT in context → output exactly 'not found in document'"
    │
    ├── rag_llm.astream(prompt) → stream chunks via SSE
    │
    └── Save Q&A to chat_messages (FTS indexing) + chat_threads
```

> [!NOTE]
> The `web_context` variable is fetched but currently not injected into the final LLM prompt. The strict prompt enforces document-only grounding to eliminate hallucination. The web context scaffolding exists and is ready to be activated as a hybrid RAG+Web mode.

### 5.3 Material Registry (`registry.json`)

A flat JSON manifest tracking all ingested documents:
```json
{
  "materials": [
    {
      "source_filename": "attention.pdf",
      "content_hash": "abc123...",
      "vector_db_path": "index/abc123.../",
      "upload_date": "2026-05-10 19:00:00"
    }
  ]
}
```
This avoids a database round-trip for material listing and provides O(1) duplicate detection.

---

## 6. Database Architecture — `db_bck.py`

### 6.1 Schema

```sql
-- Chat thread index (sidebar)
CREATE TABLE chat_threads (
    thread_id TEXT PRIMARY KEY,
    title TEXT,
    user_id TEXT,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Full-text search index (GIN on tsvector)
CREATE TABLE chat_messages (
    id SERIAL PRIMARY KEY,
    thread_id TEXT REFERENCES chat_threads(thread_id) ON DELETE CASCADE,
    role TEXT,
    content TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_chat_messages_content_fts 
    ON chat_messages USING GIN (to_tsvector('english', content));

-- Per-thread PDF export path
CREATE TABLE chat_download_configs (
    thread_id TEXT PRIMARY KEY,
    pdf_path TEXT NOT NULL,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Binary image/attachment storage
CREATE TABLE chat_attachments (
    attachment_id SERIAL PRIMARY KEY,
    thread_id TEXT,
    file_data BYTEA,
    mime_type TEXT
);

-- LangGraph state persistence (auto-managed by PostgresSaver)
-- Tables: checkpoints, checkpoint_blobs, checkpoint_writes
```

### 6.2 Dual-Write Strategy

The application maintains **two separate PostgreSQL connections** for operational resilience:

| Connection | Role | Provider |
|---|---|---|
| `DATABASE_URL` | Primary read/write for all app tables and LangGraph checkpoints | Local PostgreSQL |
| `REMOTE_DB` (Railway) | Redundant write target for `tasks` (Plan & Study) | Railway Cloud |

For Plan & Study operations, every write iterates through `[(LOCAL_DB, "LOCAL"), (REMOTE_DB, "REMOTE")]`. If the local database is unavailable, the remote persists. Reads prefer remote first (for latest data) and fall back to local.

### 6.3 Full-Text Search Implementation

Search uses PostgreSQL's native FTS engine with a multi-strategy fallback:

```sql
WHERE to_tsvector('english', m.content) @@ plainto_tsquery('english', %s)  -- FTS
   OR t.title ILIKE %s                                                      -- title wildcard
   OR (m.content ILIKE %s OR m.content ILIKE %s ...)                       -- word ILIKE
ORDER BY ts_rank(...) DESC
```

Results include `ts_headline()` for highlighted snippets with `<b>` tags. This three-tier search ensures partial word matches survive even when stemming misses them.

### 6.4 LangGraph Persistence

```python
def get_checkpointer():
    return PostgresSaver.from_conn_string(DB_URL)
```

`PostgresSaver` is a LangGraph-managed context manager. On `checkpointer.setup()`, it auto-creates three checkpoint tables in the same database. Thread history is stored as serialized state snapshots, not individual messages — allowing full graph state rollback per `thread_id`.

The `chat_messages` table (plain text) is a **parallel write** to the LangGraph checkpoint store, existing solely to power the FTS search feature. LangGraph state is the source of truth for message history; `chat_messages` is the search index.

### 6.5 Cascading Delete

Thread deletion performs a **5-step ordered cascade**:
1. Delete `chat_attachments` (orphan binary data)
2. Delete `chat_download_configs` (PDF path config)
3. Delete LangGraph checkpoint rows (`checkpoints`, `checkpoint_blobs`, `checkpoint_writes`)
4. Delete FTS search index (`chat_messages`)
5. Delete the thread record itself (`chat_threads`)

---

## 7. Plan & Study Architecture — `plan_study_db.py`

### 7.1 Flat Schema, Hierarchical API

The entire Plan & Study system is built on a **single flat table**:

```sql
CREATE TABLE tasks (
    id SERIAL PRIMARY KEY,
    subject_name VARCHAR(100) NOT NULL,
    topic_name VARCHAR(100) NOT NULL,
    deadline TIMESTAMP NOT NULL
);
```

There are no relational tables for "Plans" or "Subjects". The hierarchy is entirely **reconstructed at query time** in Python:

```python
# db_get_all_plans() — in-memory aggregation
subjects_map = {}
for task in flat_task_list:
    subjects_map.setdefault(task["subject_name"], {"chapters": []})
    subjects_map[task["subject_name"]]["chapters"].append(task)

plan = {"id": 1, "plan_name": "My Study Plan", "subjects": list(subjects_map.values())}
```

**Why?** This removes the need for JOINs and FK constraints. The frontend receives the full nested structure it expects, while the DB stays operationally simple and maximally portable.

---

## 8. Language Translation Architecture

**Endpoint:** `POST /api/chat/translate`

Translation is entirely LLM-based — no external translation API (DeepL, Google Translate) is used.

```python
sys_msg = SystemMessage(
    content=f"You are a professional translator. Translate the following text into 
    {target_language}. Maintain the original markdown formatting. Do not add any 
    conversational filler."
)
res = await FAST_LLM.ainvoke([sys_msg, HumanMessage(content=body.text)])
```

- Uses `FAST_LLM` (not the agent), keeping latency minimal.
- The system prompt explicitly instructs markdown preservation, which is critical since the content being translated is usually already-rendered chat output (with headers, bold, code blocks).
- Response is synchronous JSON (`{"translated_text": "..."}`) — not streamed.

---

## 9. Exam Mode Architecture — `exam_mode.py`

Exam mode is a separate PDF-processing pipeline exposed via three endpoints:

| Endpoint | Function | Description |
|---|---|---|
| `POST /api/exam/process` | `count_pages_in_files` | Page count validation before exam generation |
| `POST /api/exam/start` | `extract_questions_from_files` / `extract_mcq_questions_from_files` | LLM-based Q generation from PDF content |
| `POST /api/exam/evaluate` | `evaluate_answer_improved` | LLM-based answer scoring (text) |
| `POST /api/exam/evaluate-image` | `evaluate_image_answer` | Vision-based answer scoring (handwritten) |

All exam files are received as `List[UploadFile]`, wrapped in `io.BytesIO` objects to simulate file objects, and processed in a thread pool via `asyncio.to_thread`.

---

## 10. Complete Data Flow — End-to-End Chat Request

```
1. Frontend sends POST /api/chat {thread_id, message, image_base64?}

2. api_server.py: keyword scan → route decision
   ├── Agent path: agent_core.chatbot.stream(...)
   │       → UnifiedAgent.agent_node()
   │               → LLM reasons over system prompt + last 16 messages
   │               → tool_calls? → execute tool → append ToolMessage → loop
   │               → final AIMessage → return to api_server
   │
   └── Fast LLM path: FAST_LLM.astream([SystemMessage, HumanMessage])
                → token chunks yielded directly

3. Each token/chunk: yield SSE event {"type":"chunk","content":"..."}

4. On completion:
   ├── asyncio.create_task → agent.update_state() → LangGraph checkpoint written to PostgreSQL
   ├── db.save_plain_text_message() → chat_messages (FTS index)
   └── db.save_chat_thread() → chat_threads (sidebar)

5. yield SSE event {"type":"done"}
```

---

## 11. Technology Stack Summary

| Layer | Technology | Purpose |
|---|---|---|
| **API Framework** | FastAPI | Async HTTP, SSE, route dispatch |
| **Agent Orchestration** | LangGraph (`StateGraph`) | Stateful multi-step tool execution |
| **LLM Provider** | OpenRouter → GPT-4o-mini | Chat, reasoning, RAG generation |
| **Vision** | NVIDIA NIM (Llama 3.2 11B Vision) | Image analysis |
| **Audio** | Google GenAI (Gemini 2.5 Flash) | Voice transcription |
| **Web Search** | Tavily API (advanced depth) | Real-time web retrieval |
| **Embeddings** | OpenAI text-embedding-3-small | Document vectorization |
| **Vector Store** | FAISS (local disk) | Per-document similarity search |
| **Primary DB** | PostgreSQL (local) | Threads, messages, checkpoints |
| **Remote DB** | PostgreSQL on Railway | Cloud sync for tasks & calendar |
| **MCP Protocol** | `langchain-mcp-adapters` | Calendar + filesystem tool servers |
| **Frontend** | Next.js (App Router) | React UI, SSE consumption |

