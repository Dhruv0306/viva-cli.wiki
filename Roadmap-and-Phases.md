# Roadmap and Phases

Full build plan with exit criteria:
[`docs/plan.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/plan.md).
Full changelog by release:
[`CHANGELOG.md`](https://github.com/Dhruv0306/viva-cli/blob/main/CHANGELOG.md).

Each phase is independently testable and produces a working, demoable
slice. Phases 0 through 13 are implemented as of this writing.

| Phase | What it added |
|---|---|
| 0 | Walking skeleton: thinnest slice through the whole pipeline, to de-risk local-model structured-output reliability and independent-timer plumbing early. |
| 1 | Scaffold, config loading, and the `LLM_MODEL` pressure-test harness that picked the default model. |
| 2 | Ingestion: clone, walk, hard-exclusion filtering, stack detection. |
| 3 | Analysis: tree-sitter AST extraction, map-reduce Project Profile generation with a hierarchical-reduce fallback for large repos. |
| 4 | RAG indexing: chunking, local embeddings, commit-keyed Chroma vector store with reuse. |
| 5 | Question generation: category-based coverage planning, just-in-time grounded generation. |
| 6 | Session loop: `viva start`/`resume`/`list`, timer, SQLite persistence. |
| 7 | Evaluation: grounded, structured per-answer evaluation with a backgrounded feedback worker. |
| 8 | Reporting: `viva report`, aggregation into strengths/weaknesses/topics-to-revisit. |
| 9 | Polish: `viva cleanup` (NFR7 retention), auditing the rest of the polish list against what earlier phases already shipped. |
| 10 | Web UI: `viva serve` / viva room, a FastAPI server plus static HTML+JS front end, same operations as the CLI. |
| 11 | Voice I/O (CLI): faster-whisper + Piper, opt-in via `VOICE_ENABLED`. |
| 12 | Web voice I/O: the same voice mode inside viva room, per-browser-session toggle. |
| 13 | Architecture-tier questions: the `architecture` category split into an extensible topic set (overview, pipeline, security, integration, concurrency), asked ahead of other categories, with a duration-scaled question budget. |

## Principles behind the plan

- **Design doc before code.** Every phase starts with a committed design
  doc; architectural decisions are confirmed before implementation
  begins.
- **Real-world testing is non-negotiable.** Passing the automated suite
  alone isn't enough; each phase gets run against real repos with real
  Ollama models, and actual bugs found that way get documented with a
  root cause and a regression test.
- **Bisect-safe patch series.** Every commit leaves the full test suite
  passing independently. Patches are delivered via `git format-patch`
  and applied with `git am --3way`; bugs found after a patch is applied
  get a new numbered patch on top rather than a rebase of what's
  already landed.

See [Design Docs Index](Design-Docs-Index) for the design doc behind
each phase.
