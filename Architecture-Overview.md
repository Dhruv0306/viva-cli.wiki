# Architecture Overview

Canonical source: [`docs/design.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/design.md)
in the main repo. This page is a summary; `design.md` and
`docs/system-design/03-final-architecture.md` are authoritative for
anything more detailed.

## Components

```
CLI / UI  (Typer+Rich CLI; FastAPI web UI, viva room)
    |
Orchestrator
    (owns the session state machine; every other component is a
     service the orchestrator calls, no service calls another directly)
    |
    +-- Ingest
    +-- Analyzer
    +-- Indexer/RAG (Chroma)
    +-- QuestionGen (planner + generator)
    +-- Evaluator (background worker)
          |
          +-- ReportBuilder

Session Store (SQLite) and Project Profile Store (JSON):
every component reads/writes through these, never in-memory only.
```

Components never call each other directly. The Orchestrator mediates
everything through the Session Store, which keeps each stage
independently testable and makes crash recovery close to free.

viva room's `/api/*` routes sit in front of the same Orchestrator the
CLI calls directly, gated by a shared-secret access token whenever
`viva serve` is bound to a non-loopback address (unauthenticated on the
default loopback bind). See [CLI Commands](CLI-Commands) for the token
flow.

## Session state machine

```
INIT
  -> INGESTING        (clone, filter, sample to file cap)
  -> ANALYZING         (map-reduce summarization -> Project Profile)
  -> INDEXING          (tree-sitter chunk -> embed -> vector store)
  -> PLANNING          (category coverage plan built from Project Profile)
  -> IN_PROGRESS        <-> (ASKING -> AWAITING_ANSWER -> [EVAL queued async] -> next)
  -> TIME_EXPIRED | QUESTIONS_EXHAUSTED
  -> FINALIZING_EVALS  (flush any evals not finished during the session)
  -> SUMMARIZING
  -> COMPLETE
```

Every transition is persisted immediately rather than held only in
memory, which is what makes `viva resume` possible after a crash.

## Sampling strategy (file cap enforcement)

Two-pass filtering:

1. **Hard exclusion** (doesn't count toward the cap): VCS/dependency/
   build directories, binaries, lockfiles, oversized generated files.
2. **Priority ranking** (if remaining files exceed the cap): an
   always-include tier (README, entry points, manifests), import-graph
   centrality, directory-stratified budget allocation across top-level
   modules, and a guaranteed test-file quota (default 10%).

The Project Profile always records what was excluded or sampled, and
the Question Generator can't target excluded files.

## Where the detail lives

`docs/system-design/` in the main repo has one design doc per phase
plus a set of cross-cutting reference docs (resolved decisions,
iteration log, final architecture, open questions, CLI contract). See
[Design Docs Index](Design-Docs-Index) for the full breakdown.
