# SecondSelf — Edge Cases & Corner Scenarios

This document catalogs **edge cases**, **failure modes**, and **mitigations** for SecondSelf. Use it during implementation (Phases 1–9), QA (Phases 6–7), and deploy (Phases 8–9). Sources: [architecture.md](./architecture.md), [docs/Implementation-plan.md](./docs/Implementation-plan.md).

**Legend**

| Severity | Meaning |
|----------|---------|
| **Critical** | Data loss, wrong answers presented as fact, or security leak |
| **High** | Pipeline broken or major UX failure |
| **Medium** | Degraded behavior; workaround exists |
| **Low** | Cosmetic or rare; document only |

---

## 1. Capture (`capture.py`) — Phase 1

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| C-01 | Empty note text (`note ""`) | Reject with clear CLI error; no empty JSON file | Medium | Validate `content` non-empty after strip |
| C-02 | Very long note (100k+ chars) | Capture succeeds; store full text in raw | Medium | Classify truncates later; document limit in README |
| C-03 | Note with only whitespace | Treat as empty (C-01) | Low | `strip()` before validate |
| C-04 | Unicode / emoji / RTL text | UTF-8 JSON and files; no mojibake | High | `encoding="utf-8"` on all writes |
| C-05 | Newlines and quotes in shell (PowerShell vs bash) | User can pass multiline via file redirect or quoted args | Medium | Document PowerShell quoting; optional `note -f path.txt` |
| C-06 | Invalid or missing link URL | Reject malformed URL; allow `http://` and `https://` | Medium | `urllib.parse` validation |
| C-07 | Link fetch timeout / offline | Save URL in raw; `content` = URL or minimal placeholder | Medium | try/except on `requests`; never fail capture |
| C-08 | Link returns 404 / paywall / bot block | Capture still saved; snippet empty or status in metadata | Low | Optional `fetch_status` field |
| C-09 | Redirect chains (short URL) | Store original URL; optional resolve final URL | Low | Do not follow infinite redirects |
| C-10 | File path does not exist | CLI error; no partial write | High | Check `Path.exists()` before copy |
| C-11 | File path is directory | Reject | Medium | `Path.is_file()` |
| C-12 | Very large file (GB) | Avoid copying whole file blindly | High | Size cap or metadata-only + warn; document in README |
| C-13 | Filename with special chars on Windows | Sanitize basename on copy | High | Use UUID prefix; strip illegal chars |
| C-14 | Duplicate capture of same link/text | Allowed (append-only); two distinct IDs | Low | By design |
| C-15 | Disk full on write | Fail loudly; no corrupt half-JSON | Critical | Write to temp then atomic rename |
| C-16 | Concurrent captures (two terminals) | Both succeed; unique UUIDs | Medium | No shared mutable state in capture |
| C-17 | `raw/` missing | Auto-create dirs or clear error | High | Ensure Phase 0 dirs exist; create if missing |
| C-18 | Binary file (image, zip) | Copy to `raw/files/`; `content` empty or hash only | Medium | Set `mime_type`; classify may skip body text |
| C-19 | Text file with wrong encoding | Best-effort decode; replacement chars OK | Medium | try utf-8, fallback latin-1 |
| C-20 | Symlink as file input | Copy target or reject symlink (pick one policy) | Low | Document: follow symlink for copy size risk |

---

## 2. Auto-Classify (`classify.py`) — Phase 2

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| CL-01 | Missing `GROQ_API_KEY` | Exit with message pointing to `.env` | High | Check env before batch run |
| CL-02 | Invalid API key | Clear auth error from Groq | High | Surface response body snippet |
| CL-03 | Rate limit / 429 | Retry with exponential backoff | High | architecture §5.2 |
| CL-04 | LLM returns non-JSON / malformed JSON | Retry once; then skip item and log | High | JSON schema validation + fallback |
| CL-05 | LLM returns invalid PARA value | Map to closest or default `Resources`; log | Medium | Enum validate + normalize |
| CL-06 | Empty raw `content` (file-only capture) | Classify from filename, mime, URL fields | Medium | Build prompt from available fields |
| CL-07 | Content exceeds context window | Truncate (e.g. 8k chars) before API call | High | Log truncation |
| CL-08 | PDF/binary in raw without text extraction | Weak summary; tags from filename | Medium | Post-v1: PyMuPDF; document v1 limit |
| CL-09 | Raw JSON corrupted / invalid | Skip file; log path | Medium | try/except per file in batch |
| CL-10 | Raw already `processed: true` | Skip unless `--force` | Low | Idempotency |
| CL-11 | Wiki exists but raw not marked processed | `--force` or reconcile job | Medium | classify skip logic uses capture_id |
| CL-12 | `--id` unknown UUID | Error: not found | Low | Scan raw for id |
| CL-13 | LLM hallucinated tags (50+ tags) | Cap tag count (e.g. 10) | Low | Post-process response |
| CL-14 | Title/summary with YAML-breaking chars (`:`, `#`) | Quote strings in frontmatter | High | Use PyYAML safe dump |
| CL-15 | Partial failure mid-batch | Continue other files; summary at end | Medium | Per-item try/except |
| CL-16 | Network drop mid-request | Retry; do not mark processed | High | Only set processed after wiki write |
| CL-17 | Wiki write succeeds, raw update fails | Inconsistent state | Critical | Update raw first or use transaction: write wiki then raw; on raw fail, log for manual fix |
| CL-18 | Duplicate classify with `--force` | Overwrite wiki; update timestamps | Medium | Document overwrite behavior |

---

## 3. Auto-Link (`link.py`) — Phase 3

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| L-01 | Single note in wiki | No links; embedding stored | Low | Skip pairwise or N/A |
| L-02 | Empty wiki | No-op with message | Low | Phase 7 empty state |
| L-03 | Self-similarity = 1.0 | Never link note to itself | High | Exclude same id |
| L-04 | Threshold too low (0.5) | Hairball graph | Medium | Env `SIMILARITY_THRESHOLD`; README tuning |
| L-05 | Threshold too high (0.95) | No links | Medium | Document tuning |
| L-06 | Identical duplicate notes | High similarity; max links cap | Low | `MAX_LINKS_PER_NOTE` |
| L-07 | Re-run `link.py` | No duplicate `[[links]]` | High | Check before insert |
| L-08 | Note edited manually after link | Re-embed if `text_hash` changed | Medium | architecture §4.3 |
| L-09 | Embeddings index missing | Rebuild from all wiki notes | Medium | Full scan fallback |
| L-10 | Embeddings index stale (new notes) | Incremental `--note-id` or full rebuild | Medium | Implementation plan Phase 3 |
| L-11 | Model download fails (first run) | Clear error; offline install docs | High | HF cache / pre-download in README |
| L-12 | Wrong `EMBEDDING_MODEL` vs index | Dimension mismatch on load | Critical | Store model name in index meta; validate |
| L-13 | Very long note body | Truncate for embedding input | Medium | Same policy as classify |
| L-14 | Non-English notes | MiniLM still works; quality may vary | Low | Document language caveat |
| L-15 | Tie scores for 6th link | Respect `MAX_LINKS_PER_NOTE` top-N | Low | Sort by score, take top N |
| L-16 | Wikilink to deleted note id | Orphan edge in graph phase | Medium | build_graph drops unresolved edges |
| L-17 | Markdown body contains `[[...]]` user wrote | Do not duplicate; merge | Medium | Regex aware of existing links |
| L-18 | O(n²) compare with 500+ notes | Slow run | Medium | Batch matrix or ANN later; OK for v1 scope |

---

## 4. Graph Build (`build_graph.py`) — Phase 3–4

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| G-01 | Wiki file missing frontmatter | Skip or node with defaults; log | Medium | Parser tolerant mode |
| G-02 | Invalid YAML frontmatter | Skip file; log path | Medium | try/except PyYAML |
| G-03 | `[[link]]` target does not exist | Omit edge or dangling node policy | Medium | **Recommend:** omit edge, log warning |
| G-04 | Link by slug vs UUID mismatch | Slug map from all note ids/titles | High | Central resolve function |
| G-05 | Duplicate edges A→B and B→A | Both OK or dedupe undirected | Low | Document; vis-network handles |
| G-06 | Zero nodes | Export valid JSON `{nodes:[], edges:[]}` | Medium | Empty graph UI message |
| G-07 | Node with empty title | Use id as label | Low | Fallback label |
| G-08 | Huge `content_preview` | Cap preview length (e.g. 500 chars) | Medium | Truncate in export |
| G-09 | Special chars break JSON | Proper JSON escape | High | `json.dump` |
| G-10 | Wiki in subfolders (`wiki/Projects/`) | Recursive glob | High | architecture §5.4 |
| G-11 | Stale `graph.json` after new link | Re-run build before app | Medium | App rebuild button / startup check |
| G-12 | Circular link chains | Valid edges; no infinite loop in builder | Low | Graph is DAG-like only in layout |

---

## 5. Interactive Graph (UI) — Phase 4–5

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| V-01 | `graph.json` missing | Friendly error in Brain tab | High | Phase 5 startup build |
| V-02 | Invalid JSON | Error message; no blank iframe | High | Validate parse in app |
| V-03 | 200+ nodes | Slow physics; cluttered labels | Medium | Hide labels until hover; stabilize physics |
| V-04 | Single node | Render one node; no crash | Low | min node count handling |
| V-05 | Hover on node with empty preview | Show title/summary only | Low | Fallback tooltip text |
| V-06 | Streamlit iframe height | Graph visible without scroll trap | Medium | Fixed height component |
| V-07 | JSON injected in HTML XSS | Notes are user's own; still escape | Critical | Escape when embedding in HTML |
| V-08 | Mobile / small viewport | Zoom/pan still usable | Low | Optional; desktop-first OK for v1 |
| V-09 | Very long tooltip | Truncate in hover | Low | CSS max-height + scroll |

---

## 6. Ask / RAG (`ask.py`) — Phase 5

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| A-01 | Empty question | Reject in UI/CLI | Low | Phase 7 |
| A-02 | Whitespace-only question | Reject | Low | strip() |
| A-03 | No embeddings index | Message: run link.py first | High | Check index exists |
| A-04 | Empty wiki / no matches | Answer: insufficient context; empty sources | High | Prompt + UI copy |
| A-05 | Low similarity scores (all below threshold) | Still return top_k with disclaimer | Medium | Optional min score filter |
| A-06 | LLM ignores context and hallucinates | Prompt: cite sources; show sources in UI | Critical | System prompt + user verification |
| A-07 | Question longer than embed input | Truncate question | Medium | Cap length |
| A-08 | Retrieved notes contradict each other | LLM should acknowledge conflict | Medium | Prompt instruction |
| A-09 | top_k = 0 or negative | Default to 5 | Low | Validate args |
| A-10 | Context exceeds LLM window | Truncate per-note excerpts | High | Token budget per source |
| A-11 | Groq down during ask | Error to user; graph tab still works | High | Separate try/except for ask |
| A-12 | Question about topic never captured | Honest "not in your notes" | High | Retrieval + prompt |
| A-13 | PII in question logged | Do not log full question in production | Medium | Log level policy |
| A-14 | 1-hop graph expansion pulls irrelevant neighbors | Cap expanded notes | Medium | Optional flag |
| A-15 | Same note retrieved twice | Dedupe by id in context | Low | Set of source ids |

---

## 7. Streamlit App (`app.py`) — Phase 5–7

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| S-01 | Missing `GROQ_API_KEY` on Ask tab | Inline warning; disable submit or show error on submit | High | Guardrails in plan |
| S-02 | `@st.cache_resource` stale after wiki update | Document "Restart app" or cache key on mtime | Medium | Cache key includes index hash |
| S-03 | Rebuild graph button during read | No corrupt JSON | Medium | Write temp file then replace |
| S-04 | User spams Ask button | Debounce or disable while loading | Low | `st.session_state` loading flag |
| S-05 | Cold start: model load 30s+ | Show spinner | Medium | Phase 7 performance |
| S-06 | Running on Streamlit Cloud without wiki in repo | Empty brain unless demo data committed | High | Phase 8 Option A/B |
| S-07 | `DATA_ROOT` wrong on deploy | Paths broken | High | Test deploy paths; default to repo root |

---

## 8. End-to-End Pipeline — Phases 6–7

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| E-01 | Capture without classify | Raw grows; wiki unchanged; ask misses new item | Medium | Document required order |
| E-02 | Classify without link | Wiki exists; no/similarity links; ask may still retrieve | Medium | Run link before ask |
| E-03 | Link without rebuild graph | Brain outdated | Medium | Rebuild after link |
| E-04 | Manual edit to wiki bypasses raw | Allowed; re-link updates embeddings | Low | text_hash invalidation |
| E-05 | Delete wiki file manually | Orphan raw processed=true | Medium | No auto-heal in v1; document |
| E-06 | Delete raw file manually | Wiki orphan | Low | Wiki remains source for graph/ask |
| E-07 | Run full pipeline twice | Idempotent except new captures | High | Tests in Phase 6 |

---

## 9. Configuration & Environment

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| ENV-01 | `.env` not loaded locally | Missing key errors | High | python-dotenv in classify/ask |
| ENV-02 | Invalid `SIMILARITY_THRESHOLD` (abc) | Fall back to 0.75 | Low | Parse with default |
| ENV-03 | Threshold > 1 or < 0 | Clamp or reject | Low | Validate range |
| ENV-04 | Python 3.9 or below | Unsupported | Medium | README 3.10+ |
| ENV-05 | Python 3.14+ package incompatibility | Pin versions in requirements | High | Test pip install on deploy |

---

## 10. Deployment — Phases 8–9

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| D-01 | Secrets committed to GitHub | **Never**; rotate key if leaked | Critical | .gitignore; pre-push checklist |
| D-02 | Private notes in public repo | Privacy breach | Critical | Sanitize demo subset; .gitignore raw/files |
| D-03 | `sentence-transformers` too heavy for free tier | Build fail or OOM | High | Pre-bake embeddings in repo; lighter deploy doc |
| D-04 | First deploy: model download timeout | Failed boot | High | Commit cached model or use smaller embed |
| D-05 | Streamlit sleep / cold start | Slow first load | Low | Expected on free tier |
| D-06 | HF/Groq region blocked | API errors | Medium | Document VPN/alternate provider post-v1 |
| D-07 | `requirements.txt` unpinned breaks deploy | Pin after local success | High | Phase 8 task |
| D-08 | graph.json too large for HTML inject | Browser hang | Medium | Cap nodes for demo or lazy load |
| D-09 | Only Ask works, graph blank | Partial failure | High | Smoke test both tabs on URL |

---

## 11. Security & Privacy

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| SEC-01 | Public URL exposes all captures | User choice of demo data | Critical | architecture §9.4 |
| SEC-02 | XSS via note content in graph HTML | Escape JSON/HTML | Critical | V-07 |
| SEC-03 | Path traversal in `capture.py file` | Resolve paths under allowed roots | High | Reject `..` outside cwd |
| SEC-04 | SSRF via link capture fetching internal IPs | Optional: block private IP ranges | Medium | Post-v1 hardening |
| SEC-05 | API key in Streamlit logs | Keys only in secrets manager | Critical | Never st.write secrets |

---

## 12. Data Integrity & Recovery

| ID | Scenario | Expected behavior | Severity | Mitigation |
|----|----------|-------------------|----------|------------|
| R-01 | Partial wiki write (crash) | Detect incomplete frontmatter | Medium | Validate before mark processed |
| R-02 | Lost embeddings.pkl | Regenerate via link.py | Medium | Wiki is source of truth |
| R-03 | Lost graph.json | Regenerate via build_graph.py | Low | Derived artifact |
| R-04 | Git merge conflict on wiki md | Manual resolve | Low | Normal git workflow |
| R-05 | UUID collision | Astronomically rare; regenerate if detected | Low | Check file exists before write |

---

## 13. QA Matrix (Phase 7 Quick Reference)

Run these before deploy:

| Test | Related IDs |
|------|-------------|
| Empty wiki → graph + ask | G-06, V-01, A-04, S-06 |
| Empty question | A-01, A-02 |
| Nonsense question | A-12 |
| No API key | CL-01, S-01 |
| Offline link capture | C-07 |
| 15+ notes link + graph counts | L-07, G-11, E-07 |
| Change threshold + re-link | L-04, L-05 |
| Large graph performance | V-03 |
| Deploy smoke: graph + ask | D-09 |

---

## 14. Out of Scope (v1 — Document, Don't Fix Yet)

- Multi-user authentication and authorization
- Real-time sync across devices
- PDF full-text extraction in classify (CL-08)
- Chunked embeddings for book-length notes
- Automatic scheduled pipeline (cron)
- Neo4j / vector DB at scale (L-18)
- SSRF hardening (SEC-04) beyond basic URL validation

---

## 15. When to Update This Doc

- New CLI flags or env vars added
- Changed idempotency or file layout
- Production incident or failed Phase 6–9 test
- New integration (Ollama, OpenAI, etc.)

---

*Related:* [architecture.md](./architecture.md) · [Implementation-plan.md](./Implementation-plan.md)
