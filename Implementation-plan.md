# SecondSelf — Phase-Wise Implementation Plan

This plan turns [Problem_Statement.md](./Problem_Statement.md) and [architecture.md](./architecture.md) into executable phases. Each phase has **goals**, **tasks**, **verification**, and **exit criteria**. Use **real personal data** for capture and wiki tests—not placeholder lorem ipsum.

---

## Overview

| Phase | Name                    | Maps to                   | Primary output                               |
| ----- | ----------------------- | ------------------------- | -------------------------------------------- |
| **0** | Project setup           | Pre–Week 1                | Repo scaffold, env, dependencies             |
| **1** | Capture pipeline        | Week 1 — The Archivist    | `capture.py`, 10+ items in `raw/`            |
| **2** | Auto-classify (PARA)    | Week 2.1 — The Librarian  | `classify.py`, wiki notes from raw           |
| **3** | Auto-link (embeddings)  | Week 2.2 — The Librarian  | `link.py`, linked `wiki/`, embeddings index  |
| **4** | Graph build + viz       | Week 3 — The Cartographer | `build_graph.py`, `graph.json`, graph viewer |
| **5** | RAG + Streamlit shell   | Week 4.1–4.2 — The Oracle | `ask.py`, `app.py`                           |
| **6** | Local integration test  | Test pass 1               | End-to-end pipeline on your machine          |
| **7** | Local UI + RAG test     | Test pass 2               | Graph, ask, edge scenarios                   |
| **8** | Deploy                  | Ship                      | Public URL (Streamlit Cloud / HF Spaces)     |
| **9** | Production verification | Final QA                  | README, GitHub, full acceptance checklist    |

```mermaid
flowchart LR
    P0[Phase 0 Setup] --> P1[Phase 1 Capture]
    P1 --> P2[Phase 2 Classify]
    P2 --> P3[Phase 3 Link]
    P3 --> P4[Phase 4 Graph]
    P4 --> P5[Phase 5 Ask + App]
    P5 --> P6[Phase 6 Integration]
    P6 --> P7[Phase 7 Local QA]
    P7 --> P8[Phase 8 Deploy]
    P8 --> P9[Phase 9 Final test]
```

---

## Phase 0 — Project Setup

**Goal:** A clean Python project ready for Week 1 code. No feature logic yet beyond placeholders.

### Tasks

1. **Initialize repository layout** (per architecture §3):
   - Create directories: `raw/`, `wiki/`, `raw/files/`, `data/` (optional but recommended)
   - Add `.gitkeep` in empty dirs if needed so Git tracks them
2. **Create `requirements.txt`** with pinned/minimum versions:
   - Phase 0 minimum: none required for empty scaffold
   - Comment or section headers for later: `requests`, `python-dotenv`, `pyyaml`, `groq`, `sentence-transformers`, `streamlit`, `numpy`
3. **Create `.env.example`**:
   - `GROQ_API_KEY=`
   - `SIMILARITY_THRESHOLD=0.75`
   - `MAX_LINKS_PER_NOTE=5`
   - `EMBEDDING_MODEL=all-MiniLM-L6-v2`
4. **Add `.gitignore`**: `.env`, `__pycache__/`, `.venv/`, `data/embeddings.pkl`, large binaries in `raw/files/` (policy: ignore `*.pdf` in raw if desired, or document what you commit)
5. **Python environment**: Python 3.10+ virtualenv; `pip install -r requirements.txt` (install full list when starting Phase 2)
6. **Stub files** (empty or docstring-only): `capture.py`, `classify.py`, `link.py`, `build_graph.py`, `ask.py`, `app.py`
7. **README skeleton**: project name, one-line goal, link to Problem_Statement / architecture / this plan

### Verification

- [ ] `raw/` and `wiki/` exist
- [ ] `.env.example` documents required secrets
- [ ] Virtualenv activates; `python --version` ≥ 3.10
- [ ] Repo can be initialized on GitHub (no secrets committed)

### Exit criteria

Phase 0 complete when folder structure and tooling match architecture §3 and Problem Statement Week 1 prerequisite (“set up project structure from scratch”).

---

## Phase 1 — Capture Pipeline (Week 1: The Archivist)

**Goal:** One command captures a **note**, **link**, or **file** into `raw/` with **timestamp** + **unique ID** + content metadata.

**Reference:** architecture §5.1, Problem Statement Week 1.

### Tasks

1. **Define raw capture schema** (architecture §4.1):
   - Fields: `id`, `timestamp`, `type`, `content`, optional `source_url`, `file_path`, `mime_type`, `processed: false`
   - Filename pattern: e.g. `{iso_timestamp}_{id}.json`
2. **Implement `capture.py` CLI**:
   - `python capture.py note "<text>"`
   - `python capture.py link "<url>"`
   - `python capture.py file "<path>"`
3. **Note capture:** store text in `content`
4. **Link capture:** store URL; optional `requests` fetch for page title/snippet (fail gracefully offline)
5. **File capture:** copy file to `raw/files/{id}_{basename}`; set `file_path`, `mime_type`; for text files optionally read into `content`
6. **Output:** print capture `id` and file path
7. **Optional:** add `lib/paths.py` with `ROOT`, `RAW_DIR`, `WIKI_DIR`

### Verification (real data)

- [ ] Capture at least **3 notes**, **3 links**, **3 files** (10+ total)
- [ ] Every JSON has UUID + ISO timestamp
- [ ] Re-run capture does not corrupt existing files

### Acceptance criteria (Problem Statement Week 1)

- [ ] `raw/` and `wiki/` folder structure exists
- [ ] One command captures note, link, AND file
- [ ] Every capture has timestamp + unique ID
- [ ] 10+ real items captured

### Exit criteria / badge

**Ship the Capture Pipeline** — 🏅 The Archivist

---

## Phase 2 — Auto-Classify (Week 2.1: The Sorting Hat)

**Goal:** Unprocessed raw captures → wiki markdown with **PARA category**, **tags**, **one-line summary**, **title**.

**Reference:** architecture §5.2, §4.2.

### Prerequisites

- Groq account + `GROQ_API_KEY` in `.env`
- Install: `groq`, `python-dotenv`, `pyyaml`, `requests`

### Tasks

1. **Create `lib/llm.py`** (or inline in `classify.py` initially):
   - Load env; Groq client; retry on rate limit
   - `classify_capture(content: str) -> dict` returning JSON: `para`, `tags`, `summary`, `title`
2. **PARA system prompt:** Projects, Areas, Resources, Archives with brief definitions
3. **Content truncation:** e.g. first 8k characters before LLM call
4. **Implement `classify.py`**:
   - `python classify.py` — all raw where `processed == false`
   - `python classify.py --id <uuid>` — single capture
   - Write `wiki/{id}.md` or `wiki/{slug}.md` with YAML frontmatter + body (original content)
   - Set `processed: true` on raw JSON
5. **Idempotency:** skip if wiki exists for `capture_id` unless `--force`

### Verification

- [ ] Run on all Phase 1 captures
- [ ] Spot-check 5 notes: PARA label makes sense; tags and summary are usable
- [ ] Invalid/missing API key shows clear error

### Exit criteria (partial Week 2)

All raw items from Phase 1 have corresponding wiki files with frontmatter populated.

---

## Phase 3 — Auto-Link (Week 2.2: Connect the Dots)

**Goal:** Embedding-based similarity → **wikilinks** between related notes; persist **embeddings index**.

**Reference:** architecture §5.3, §4.3.

### Prerequisites

- Install: `sentence-transformers`, `numpy`
- Wiki populated from Phase 2

### Tasks

1. **Create `lib/embeddings.py`**:
   - Load model (`all-MiniLM-L6-v2` or env override)
   - `encode(text) -> vector`
   - `cosine_similarity(a, b)`
   - Save/load index to `data/embeddings.pkl` (or JSON): `note_id`, `vector`, `text_hash`
2. **Implement `link.py`**:
   - `python link.py` — process all wiki notes
   - `python link.py --note-id <id>` — incremental
   - Embed `title + summary + body` (truncate long bodies)
   - For each pair above `SIMILARITY_THRESHOLD`, insert `[[target-id]]` if missing
   - Cap links per note (`MAX_LINKS_PER_NOTE`)
   - Exclude self-links
3. **Capture more raw items** if total wiki notes &lt; **15**; re-run classify + link

### Verification

- [ ] Embeddings file exists and grows with notes
- [ ] At least 2–3 related pairs linked without manual tagging
- [ ] Re-running `link.py` does not duplicate links

### Acceptance criteria (Problem Statement Week 2)

- [ ] Any raw capture → category + tags + summary automatically
- [ ] PARA categorization working
- [ ] Embeddings computed per note
- [ ] Related notes auto-linked
- [ ] **15+ real items** → organized `wiki/`

### Exit criteria / badge

**Ship the Self-Organizing Wiki** — 🏅 The Librarian

---

## Phase 4 — Graph Data + Interactive Brain (Week 3: The Cartographer)

**Goal:** Wiki → `graph.json`; force-directed **interactive** graph with hover, drag, zoom.

**Reference:** architecture §5.4–5.5, §4.4.

### Tasks

#### 4A — Graph export

1. **Implement `build_graph.py`**:
   - Scan `wiki/**/*.md`
   - Parse frontmatter (PyYAML)
   - Parse `[[wikilink]]` patterns; resolve to node `id`
   - Build nodes: `id`, `label`, `para`, `tags`, `summary`, `content_preview`
   - Build edges: `source`, `target`, `type`, optional `weight`
   - Write `graph.json` (root or `data/graph.json`)
   - CLI: `python build_graph.py -o graph.json`

#### 4B — Interactive viewer

2. **Choose library:** vis-network (recommended for speed) or Cytoscape.js
3. **Create `static/graph_viewer.html`** (or inline HTML generator):
   - Load graph JSON
   - Force-directed physics; pulse/animation on nodes (CSS or vis options)
   - Hover tooltip: title, summary, content preview
   - Drag nodes; mouse wheel zoom; fit button
4. **Standalone test:** open HTML with embedded/sample `graph.json` before Streamlit

### Verification

- [ ] Node count == wiki note count (minus parse failures)
- [ ] Edge count reflects wikilinks
- [ ] Hover shows real note content from your corpus
- [ ] Drag + zoom work in browser

### Acceptance criteria (Problem Statement Week 3)

- [ ] Script builds nodes + edges and exports clean JSON
- [ ] Interactive force-directed graph renders from JSON
- [ ] Hover reveals note content
- [ ] Drag + zoom work
- [ ] Built from real notes

### Exit criteria / badge

**Ship the Living Brain** — 🏅 The Cartographer

---

## Phase 5 — RAG + Streamlit App (Week 4: The Oracle)

**Goal:** `ask()` over your wiki; single Streamlit app with **Brain** tab + **Ask** tab.

**Reference:** architecture §5.6–5.7.

### Tasks

#### 5A — `ask.py`

1. **Implement `ask(question: str, top_k: int = 5) -> dict`**:
   - Embed question (same model as Phase 3)
   - Retrieve top-k from embeddings index
   - Load full note text from `wiki/`
   - Optional: 1-hop neighbor expansion via `graph.json`
   - LLM synthesis with “answer only from context; cite sources”
   - Return `answer` + `sources` list
2. **CLI:** `python ask.py "your question here"`
3. **Test 5+ real questions** you could answer from your notes

#### 5B — `app.py`

4. **Install:** `streamlit`
5. **Streamlit layout:**
   - Sidebar: note count, “Rebuild graph” button (subprocess or import `build_graph`)
   - Tab **Brain:** `st.components.v1.html` with graph viewer + injected JSON
   - Tab **Ask:** text input, submit, display answer + expanders for sources
6. **Startup:**
   - If `graph.json` missing/stale, run/build graph
   - `@st.cache_resource` for embedding model + index
7. **Guardrails:** message if `GROQ_API_KEY` missing on Ask tab

### Verification

- [ ] `streamlit run app.py` works locally
- [ ] Graph and Ask both functional in one app
- [ ] Answers reference your actual note titles/content

### Exit criteria (partial Week 4)

Local Streamlit runs full UX; RAG returns grounded answers for test questions.

---

## Phase 6 — Local Integration Test (Test Pass 1)

**Goal:** Prove the **full pipeline** on your machine in one scripted run.

### Test script (manual or `scripts/e2e_local.sh` / `.ps1`)

1. Capture a **new** note with a unique keyword
2. `python classify.py --id <new_id>`
3. `python link.py --note-id <new_id>`
4. `python build_graph.py -o graph.json`
5. Confirm new node appears in graph JSON
6. `python ask.py "question mentioning unique keyword"`
7. Confirm retrieved sources include the new note

### Checklist

- [ ] capture → classify → link → graph → ask succeeds without manual file edits
- [ ] No regression on existing 15+ wiki notes
- [ ] Logs/errors are understandable

### Exit criteria

Documented successful e2e run (screenshot or terminal log snippet in README optional).

---

## Phase 7 — Local UI + RAG QA (Test Pass 2)

**Goal:** Stress UI, config, and quality before deploy.

### Tasks

1. **Graph:** large corpus scroll/zoom; empty wiki handling message
2. **Ask:** empty question; nonsense question; question with no relevant notes
3. **Config:** change `SIMILARITY_THRESHOLD`; re-link and rebuild graph
4. **Performance smoke:** first ask after cold start (model load) acceptable on your hardware
5. **Fix bugs** found in Phases 6–7 before deploy

### Checklist

- [ ] Streamlit Brain tab loads graph.json &lt; 10s for your corpus size
- [ ] Ask tab shows sources when answer is grounded
- [ ] App behaves if wiki is empty (friendly empty state)

### Exit criteria

No blocking bugs for deploy; known limitations documented for README.

---

## Phase 8 — Deploy (Streamlit Cloud or Hugging Face Spaces)

**Goal:** **Public URL** serving `app.py` with secrets on the host.

**Reference:** architecture §7.2.

### Tasks

1. **Finalize `requirements.txt`** — all runtime deps pinned reasonably
2. **README:** setup, env vars, local run, capture/classify/link commands, deploy URL placeholder
3. **GitHub:** push public repo; **no** `.env` or private notes you don’t want public (sanitize or use demo subset)
4. **Pre-deploy decision:**
   - **Option A:** Commit sanitized `wiki/`, `graph.json`, embeddings for demo
   - **Option B:** Generate graph on first app load (slower cold start; document in README)
5. **Streamlit Community Cloud** (or HF Spaces):
   - Main file: `app.py`
   - Python version match local
   - Set `GROQ_API_KEY` in dashboard secrets
6. **Smoke test on public URL:** graph loads, ask returns response

### Checklist

- [ ] Live URL opens without login (unless you add optional password)
- [ ] Secrets only in platform settings
- [ ] README updated with live link

### Exit criteria

Shareable public URL documented in README.

---

## Phase 9 — Final Verification + Deliverables

**Goal:** Match **Final Deliverables** in Problem Statement.

### Full acceptance checklist

**Week 4 / Oracle**

- [ ] `ask()` returns answers synthesized from your notes (retrieval + LLM)
- [ ] One Streamlit app: graph + search bar
- [ ] Deployed live with public URL
- [ ] Full pipeline works end-to-end **in deployed app**

**Whole project**

- [ ] Public GitHub repo with clean README + setup instructions
- [ ] Live deployed URL — graph + ask working
- [ ] E2E verified: capture → classify → link → graph → ask
- [ ] All four milestones: Archivist, Librarian, Cartographer, Oracle

### Final README sections

1. What SecondSelf is
2. Quick start (venv, env, `streamlit run app.py`)
3. CLI pipeline commands
4. Architecture link
5. Live demo URL
6. License / privacy note (your brain data stays yours)

### Exit criteria / badge

**Ship SecondSelf** — 🏅 The Oracle

---

## Suggested Timeline (4 Weeks)

| Calendar week | Phases | Focus                            |
| ------------- | ------ | -------------------------------- |
| Week 1        | 0 → 1  | Setup + 10+ captures             |
| Week 2        | 2 → 3  | Classify, link, 15+ wiki         |
| Week 3        | 4      | Graph JSON + interactive viz     |
| Week 4        | 5 → 9  | RAG, Streamlit, deploy, final QA |

Phases 6–7 can overlap late Week 4 before Phase 8.

---

## Command Reference (Happy Path)

```powershell
# After Phase 0–1
python capture.py note "My idea"
python capture.py link "https://example.com"
python capture.py file ".\document.pdf"

# After Phase 2–3
python classify.py
python link.py
python build_graph.py -o graph.json

# After Phase 5
python ask.py "What do I know about X?"
streamlit run app.py
```

---

## Dependencies Between Phases

| Phase | Depends on               | Blocks |
| ----- | ------------------------ | ------ |
| 0     | —                        | 1      |
| 1     | 0                        | 2      |
| 2     | 1, GROQ_API_KEY          | 3      |
| 3     | 2, sentence-transformers | 4, 5   |
| 4     | 3                        | 5, 6   |
| 5     | 3, 4                     | 6      |
| 6     | 5                        | 7, 8   |
| 7     | 6                        | 8      |
| 8     | 7                        | 9      |
| 9     | 8                        | —      |

---

## Optional Follow-Up (Post–Phase 9)

- Copy docs to `docs/` for edge-case analysis (see Problem Statement prompt 4)
- Unit tests: graph parser, capture schema, cosine similarity
- PDF text extraction in classify path
- `lib/` refactor if scripts grew duplicated code

---

_Next document:_ [edge-case.md](./edge-case.md) (corner scenarios)—to be generated from architecture + this plan.
