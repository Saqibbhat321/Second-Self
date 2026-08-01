# SecondSelf — System Architecture

This document describes **how** to build SecondSelf: a personal AI second brain that captures knowledge, self-organizes it (PARA + embeddings), visualizes it as an interactive graph, and answers questions via retrieval-augmented generation (RAG). It aligns with [Problem_Statement.md](./Problem_Statement.md) and the four-week milestone plan.

---

## 1. Vision and Scope

### 1.1 Problem

Traditional note apps accumulate content without retrieval or synthesis. SecondSelf inverts that: **capture once**, let AI **classify and link**, **explore** relationships visually, and **query** in natural language over your own corpus.

### 1.2 Success Criteria (System Level)

| Capability | Outcome                                                                            |
| ---------- | ---------------------------------------------------------------------------------- |
| Capture    | One command ingests note, URL, or file into `raw/` with timestamp + unique ID      |
| Organize   | PARA category, tags, summary; wiki notes with auto-links from embedding similarity |
| Visualize  | Force-directed graph from wiki links; hover, drag, zoom                            |
| Answer     | `ask()` retrieves relevant notes and synthesizes via LLM                           |
| Ship       | Single Streamlit app (graph + search) on a public URL                              |

### 1.3 Non-Goals (v1)

- Multi-user auth, team workspaces, or sync across devices
- Real-time collaborative editing
- Mobile-native clients (web via Streamlit is sufficient)
- Paid-only LLM APIs as a hard requirement (Groq/Llama 3 + local embeddings preferred)

---

## 2. High-Level Architecture

```mermaid
flowchart TB
    subgraph ingest [Ingestion Layer]
        CLI[capture.py CLI]
        RAW[(raw/ captures)]
    end

    subgraph organize [Organization Layer]
        CLS[classify.py PARA + LLM]
        LNK[link.py embeddings]
        WIKI[(wiki/ markdown notes)]
        EMB[(embeddings index)]
    end

    subgraph present [Presentation Layer]
        BG[build_graph.py]
        GJ[graph.json]
        ASK[ask.py RAG]
        APP[app.py Streamlit]
    end

    subgraph external [External Services]
        GROQ[Groq / Llama 3 API]
        ST[Streamlit Cloud / HF Spaces]
    end

    CLI --> RAW
    RAW --> CLS
    CLS --> WIKI
    WIKI --> LNK
    LNK --> WIKI
    LNK --> EMB
    WIKI --> BG
    BG --> GJ
    GJ --> APP
    EMB --> ASK
    WIKI --> ASK
    ASK --> GROQ
    CLS --> GROQ
    APP --> ASK
    APP --> ST
```

**Pipeline stages (logical, not necessarily one long-running job):**

1. **Capture** → immutable-ish raw records in `raw/`
2. **Classify** → promote/process into structured wiki pages
3. **Link** → update wiki with `[[wikilinks]]` or equivalent from similarity
4. **Graph build** → derive nodes/edges JSON for the UI
5. **Ask** → embed query → retrieve → LLM answer
6. **App** → orchestrates graph render + ask UI; deployment bundles repo + secrets

---

## 3. Repository and Module Layout

```
secondself/
├── raw/                    # Raw captures (JSON or markdown + metadata per file)
├── wiki/                   # Processed notes (frontmatter + body + links)
├── data/                   # Optional: embedding cache, graph build artifacts
│   ├── embeddings.pkl      # or .json / sqlite — per-note vectors + ids
│   └── graph.json            # exported graph (or root-level graph.json)
├── capture.py
├── classify.py
├── link.py
├── build_graph.py
├── ask.py
├── app.py
├── lib/                    # Recommended shared package (optional refactor)
│   ├── models.py           # Capture, WikiNote, GraphNode, GraphEdge
│   ├── paths.py            # ROOT, RAW_DIR, WIKI_DIR constants
│   ├── llm.py              # Groq client, prompts, retry
│   └── embeddings.py       # load model, encode, similarity
├── requirements.txt
├── .env.example            # GROQ_API_KEY, etc.
└── README.md
```

The problem statement shows a flat layout; introducing a small `lib/` keeps `classify`, `link`, and `ask` from duplicating I/O and prompt logic. Phase 0 can stay flat and refactor when Week 2 starts.

---

## 4. Data Models

### 4.1 Raw Capture (`raw/`)

Each capture is a **single file** (recommended: JSON for structured fields + optional file path reference).

| Field        | Type          | Description                                      |
| ------------ | ------------- | ------------------------------------------------ |
| `id`         | string (UUID) | Unique capture ID                                |
| `timestamp`  | ISO 8601 UTC  | When captured                                    |
| `type`       | enum          | `note` \| `link` \| `file`                       |
| `content`    | string        | Text body or fetched link summary placeholder    |
| `source_url` | string?       | For links                                        |
| `file_path`  | string?       | Relative path if binary copied into `raw/files/` |
| `mime_type`  | string?       | For files                                        |
| `processed`  | boolean       | Whether promoted to wiki (default false)         |

**File naming:** `{timestamp}_{id}.json` or `{id}.json` for sortability.

**Design choice:** Keep raw **append-only**; classification writes to `wiki/` and marks raw as processed rather than deleting raw.

### 4.2 Wiki Note (`wiki/`)

Markdown with YAML frontmatter (human-readable, graph-friendly).

| Frontmatter field     | Description                                        |
| --------------------- | -------------------------------------------------- |
| `id`                  | Same as capture id or wiki-specific id             |
| `capture_id`          | Link back to raw                                   |
| `title`               | Short title (from summary or LLM)                  |
| `para`                | `Projects` \| `Areas` \| `Resources` \| `Archives` |
| `tags`                | list of strings                                    |
| `summary`             | one-line summary                                   |
| `created` / `updated` | timestamps                                         |
| `links`               | optional explicit list of linked note ids          |

**Body:** Original content + inline `[[note-id-or-slug]]` links inserted by `link.py`.

**PARA folders (optional):** `wiki/Projects/`, etc., or single folder with `para` in frontmatter only. Single folder + frontmatter simplifies graph build; PARA can still filter in UI later.

### 4.3 Embeddings Index

| Record   | Fields                                                                    |
| -------- | ------------------------------------------------------------------------- |
| Per note | `note_id`, `vector` (float[]), `text_hash` (invalidate on content change) |

Storage options (in order of simplicity):

1. **Pickle/JSON** next to wiki — fine for &lt;500 notes
2. **SQLite** with blob column — scales slightly better
3. Recompute all on small corpora during development

**Model:** `sentence-transformers` (e.g. `all-MiniLM-L6-v2`) — local, no API cost.

### 4.4 Graph Export (`graph.json`)

```json
{
  "nodes": [
    {
      "id": "uuid",
      "label": "Title",
      "para": "Resources",
      "tags": ["tag1"],
      "summary": "...",
      "content_preview": "first N chars for hover"
    }
  ],
  "edges": [
    {
      "source": "uuid-a",
      "target": "uuid-b",
      "type": "related",
      "weight": 0.82
    }
  ],
  "meta": {
    "generated_at": "ISO8601",
    "node_count": 0,
    "edge_count": 0
  }
}
```

Edges come from:

- Parsed `[[wikilinks]]` in markdown
- Optional: explicit `links` in frontmatter

---

## 5. Component Design

### 5.1 `capture.py` (Week 1 — The Archivist)

**Interface:**

```text
python capture.py note "idea text..."
python capture.py link "https://..."
python capture.py file "./path/to/doc.pdf"
```

**Responsibilities:**

- Parse CLI args; detect type
- Generate UUID + timestamp
- For **link**: optionally fetch title/description (stdlib + requests; graceful fallback if offline)
- For **file**: copy or reference under `raw/files/{id}_{basename}`; store metadata only in JSON if large binaries are undesirable
- Write capture JSON to `raw/`
- Print capture id and path (for scripting)

**Dependencies:** `uuid`, `datetime`, `pathlib`, `argparse`, optional `requests`, ` shutil`

### 5.2 `classify.py` (Week 2.1 — The Librarian)

**Interface:**

```text
python classify.py              # process all unprocessed raw
python classify.py --id <uuid>  # single item
```

**Flow:**

1. Load unprocessed raw captures
2. Build prompt with PARA definitions + content (truncate if needed)
3. Call Groq (Llama 3) with **structured output** (JSON: category, tags, summary, suggested_title)
4. Write `wiki/{slug-or-id}.md` with frontmatter + body
5. Set `processed: true` on raw JSON

**LLM layer (`lib/llm.py`):**

- Read `GROQ_API_KEY` from environment
- Retry on rate limit with backoff
- Max tokens and content truncation policy (e.g. first 8k chars)

**PARA prompt:** Include Tiago Forte-style definitions so categories stay consistent.

### 5.3 `link.py` (Week 2.2)

**Interface:**

```text
python link.py                  # all wiki notes
python link.py --note-id <id>   # incremental on new note
```

**Flow:**

1. Load embedding model once
2. For each note, compute embedding on `title + summary + body` (or chunk long bodies)
3. Compare to all other notes (cosine similarity)
4. If `similarity >= THRESHOLD` (e.g. 0.75, tunable via env): append wikilink if not already present
5. Persist updated markdown + embeddings index

**Incremental strategy:** When a new note arrives, only compare against existing index; append new vector to index.

**Edge handling:** Self-similarity excluded; cap max auto-links per note (e.g. 5) to avoid hairballs.

### 5.4 `build_graph.py` (Week 3.1)

**Interface:**

```text
python build_graph.py -o graph.json
```

**Flow:**

1. Scan `wiki/*.md` (recursive if PARA subfolders)
2. Parse frontmatter + extract `[[...]]` links
3. Resolve link targets to note ids (slug map)
4. Emit nodes/edges JSON
5. Optionally run as pre-build step before Streamlit start

### 5.5 Interactive Graph (Week 3.2)

**Options:**

| Library          | Pros                      | Cons                        |
| ---------------- | ------------------------- | --------------------------- |
| **vis-network**  | Fast setup, force physics | Heavier bundle in Streamlit |
| **Cytoscape.js** | Rich graph API            | More setup                  |

**Streamlit integration patterns:**

1. **`st.components.v1.html`**: embed HTML/JS that loads `graph.json` inline or via path
2. **Static asset**: ship `graph_viewer.html` + inject JSON at build time

**UX requirements:** force-directed layout, hover tooltip with summary + preview, drag, zoom, fit-to-screen.

**Performance:** For &gt;200 nodes, consider limiting labels to on-hover or clustering by `para`.

### 5.6 `ask.py` (Week 4.1 — The Oracle)

**Interface:**

```python
def ask(question: str, top_k: int = 5) -> dict:
    """
    Returns {
      "answer": str,
      "sources": [{"id", "title", "snippet", "score"}]
    }
    """
```

**RAG pipeline:**

1. Embed question with same model as `link.py`
2. Retrieve top-k notes from embeddings index
3. Optionally expand with 1-hop linked notes from graph
4. Build context block: title, summary, excerpt per note (token budget)
5. LLM prompt: "Answer only from context; cite note titles; say if insufficient"
6. Return answer + sources for UI

**CLI:** `python ask.py "What did I save about X?"`

### 5.7 `app.py` (Week 4.2)

**Layout (Streamlit):**

- Sidebar: rebuild graph button, link to docs, optional PARA filter
- Main tab 1: **Brain** — embedded graph component
- Main tab 2: **Ask** — text input, answer, expandable sources
- Optional: show last capture time / note count

**Startup sequence:**

1. Ensure `graph.json` exists (run `build_graph.py` if missing or stale)
2. Load embeddings lazily on first ask (cache in `@st.cache_resource`)

**Deployment:** `requirements.txt` pins versions; secrets via platform env vars.

---

## 6. Technology Stack

| Layer                   | Choice                                           | Rationale                        |
| ----------------------- | ------------------------------------------------ | -------------------------------- |
| Language                | Python 3.10+                                     | Problem statement + ML ecosystem |
| Capture / ETL           | stdlib + argparse                                | Simple CLI                       |
| Classification & QA LLM | Groq API (Llama 3)                               | Free tier, fast                  |
| Embeddings              | sentence-transformers                            | Local, no cost                   |
| Wiki format             | Markdown + YAML frontmatter                      | Portable, git-friendly           |
| Graph UI                | vis-network or Cytoscape in HTML component       | Interactive force graph          |
| App shell               | Streamlit                                        | Rapid full-stack for graph + ask |
| Deploy                  | Streamlit Community Cloud or Hugging Face Spaces | Public URL, free tier            |
| VCS                     | GitHub                                           | Final deliverable                |

---

## 7. End-to-End Flows

### 7.1 Happy Path: New Note to Answer

```mermaid
sequenceDiagram
    participant U as User
    participant C as capture.py
    participant R as raw/
    participant CL as classify.py
    participant W as wiki/
    participant L as link.py
    participant B as build_graph.py
    participant A as app.py / ask.py

    U->>C: capture note
    C->>R: write JSON
    U->>CL: classify (manual or cron)
    CL->>W: new .md + PARA
    U->>L: link
    L->>W: wikilinks + embeddings
    U->>B: build graph
    B->>B: graph.json
    U->>A: open app / ask question
    A->>A: retrieve + LLM
    A->>U: answer + sources
```

### 7.2 Deployment Flow

1. Push repo to GitHub (no secrets in repo)
2. Connect Streamlit Cloud to repo; set `GROQ_API_KEY`
3. Main file: `app.py`
4. **Important:** Pre-build `graph.json` in repo or generate on first run; wiki/raw can be sample or user's own — for public demo, ship sanitized subset
5. Verify: graph loads, ask returns grounded answer

---

## 8. Configuration and Secrets

| Variable               | Required          | Purpose                   |
| ---------------------- | ----------------- | ------------------------- |
| `GROQ_API_KEY`         | Yes (Week 2+)     | classify + ask            |
| `SIMILARITY_THRESHOLD` | No (default 0.75) | auto-linking              |
| `MAX_LINKS_PER_NOTE`   | No (default 5)    | graph density             |
| `EMBEDDING_MODEL`      | No                | override default MiniLM   |
| `DATA_ROOT`            | No                | override paths for deploy |

Use `.env` locally; `.env.example` documents keys. Never commit `.env`.

---

## 9. Operational Concerns

### 9.1 Idempotency

- **classify:** Skip if wiki file exists for capture_id unless `--force`
- **link:** Re-run safe; merge links without duplicates
- **build_graph:** Full rebuild from wiki (source of truth)

### 9.2 Observability

- Structured logging to stdout (capture id, classify result, link pairs created)
- Streamlit: surface errors when graph.json missing or API key unset

### 9.3 Cost and Limits

- Groq: batch classify off-peak; truncate long PDF text unless extracted
- Embeddings: CPU acceptable for small corpora; cache vectors

### 9.4 Security (Public Deploy)

- API keys only in host secrets
- Do not expose full raw captures if they contain private data — document that users deploy their own instance
- Optional: basic Streamlit password for public demos (not required by spec)

---

## 10. Testing Strategy (Architecture-Level)

| Layer  | Approach                                                         |
| ------ | ---------------------------------------------------------------- |
| Week 1 | 10+ real captures; verify schema                                 |
| Week 2 | 15+ items; manual spot-check PARA + links                        |
| Week 3 | Graph node/edge counts match wiki links                          |
| Week 4 | Golden questions with expected source notes; deployed smoke test |

Automated tests (optional): unit tests for graph parser, similarity function, and JSON schema validation for captures.

---

## 11. Milestone Mapping

| Week | Badge            | Architecture components                                    |
| ---- | ---------------- | ---------------------------------------------------------- |
| 1    | The Archivist    | `raw/`, `wiki/` scaffold, `capture.py`, capture schema     |
| 2    | The Librarian    | `classify.py`, `link.py`, embeddings index, wiki schema    |
| 3    | The Cartographer | `build_graph.py`, `graph.json`, graph HTML/JS in Streamlit |
| 4    | The Oracle       | `ask.py`, RAG, `app.py`, Streamlit Cloud deploy            |

---

## 12. Future Extensions (Post-v1)

- Watch folder / browser extension for capture
- PDF text extraction (PyMuPDF) in classify pipeline
- Chunked embeddings for long documents
- Scheduled classify+link on git push or cron
- Neo4j or SQLite graph DB if note count grows large
- Multi-modal embeddings for images in files

---

## 13. Architecture Decision Records (Summary)

| Decision       | Choice                 | Alternatives considered       |
| -------------- | ---------------------- | ----------------------------- |
| Raw storage    | JSON files in `raw/`   | SQLite, single log file       |
| Wiki format    | Markdown + frontmatter | Pure JSON notes               |
| Link detection | Embeddings + threshold | LLM-only pairing (costly)     |
| Graph storage  | Derived `graph.json`   | Live parse on every page load |
| UI framework   | Streamlit              | FastAPI + React (more time)   |
| LLM provider   | Groq                   | OpenAI, local Ollama          |

---

This architecture is the blueprint for **implementation-plan.md** (phases 0–9: setup, weekly builds, local test, deploy). Each module should be buildable and testable in isolation against real user data, matching the problem statement’s week-by-week deliverables.
