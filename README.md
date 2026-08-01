# SecondSelf

Your personal AI second brain: capture anything, auto-organize with PARA, auto-link related notes, explore an interactive knowledge graph, and ask questions in plain English over your own notes.

## Documentation

- [Problem statement](./PROBLEM_STATEMENT.md) — what we are building
- [Architecture](./architecture.md) — system design
- [Implementation plan](./Implementation-plan.md) — phase-by-phase build guide
- Same docs under [`docs/`](./docs/) for tooling references

## Project layout

```
raw/           # Raw captures (timestamp + ID)
wiki/          # Classified, linked notes (Phase 2+)
raw/files/     # Copied file attachments
data/          # Embeddings cache, artifacts
capture.py     # Phase 1
classify.py    # Phase 2
link.py        # Phase 3
build_graph.py # Phase 4
ask.py         # Phase 5
app.py         # Phase 5 — Streamlit UI
```

## Setup (Phase 0+)

Requires **Python 3.10+**.

```powershell
cd c:\Users\Saqib\projects\Second_Brain
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
pip install -r requirements.txt
copy .env.example .env
# Edit .env and set GROQ_API_KEY before Phase 2
```

Phase 0 scaffolds the repo; pipeline commands are added in later phases per the implementation plan.

## Status

| Phase | Milestone | Status |
|-------|-----------|--------|
| 0 | Project setup | Done |
| 1 | The Archivist — capture | Not started |
| 2–3 | The Librarian — classify & link | Not started |
| 4 | The Cartographer — graph | Not started |
| 5 | The Oracle — RAG + app | Not started |

## License

Add a license when you publish the GitHub repo.
