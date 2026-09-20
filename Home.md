# viva-cli wiki

A local-LLM RAG tool that analyzes a GitHub project and conducts a timed,
code-grounded viva (oral exam) on it, then reports what you knew, what
you missed, and how to improve. Point it at a repo and it clones the
project, builds an understanding of its architecture via
retrieval-augmented analysis, then runs a configurable timed Q&A session
grounded entirely in your actual code, not generic interview questions.
Every question traces back to a real file or function, and every
evaluation is judged against that same code rather than the model's
general opinions. Everything runs on a local LLM through
[Ollama](https://ollama.com): no API keys, no per-call cost, no code
leaves your machine.

This wiki is a browsable companion to the docs shipped in the repo
itself. The repo docs remain canonical; this wiki summarizes and links
back to them rather than duplicating their full content.

## Pages

- **[Installation and Configuration](Installation-and-Configuration)**
  — requirements, setup, and every `.env` tunable.
- **[CLI Commands](CLI-Commands)** — every `viva` subcommand, the smoke-test
  commands, and viva room (`viva serve`).
- **[Architecture Overview](Architecture-Overview)** — the component
  diagram, session state machine, and how the pieces fit together.
- **[Voice Mode](Voice-Mode)** — spoken questions and answers, in the CLI
  and in the browser.
- **[Roadmap and Phases](Roadmap-and-Phases)** — the phased build plan,
  what's shipped, and where design decisions live.
- **[Design Docs Index](Design-Docs-Index)** — a page-by-page guide to
  `docs/system-design/` in the main repo.
- **[Contributing](Contributing)** — dev setup, test suite, and the
  patch-series workflow this project uses.

## Project status

Phases 0 through 17 are implemented (walking skeleton through CLI
logging hygiene), covering the full pipeline, the timed session loop,
grounded evaluation, reporting, a browser UI ("viva room") with
token-based access for non-local binds, voice I/O in both the CLI and
browser, category-spread architecture-tier questions with
duration-scaled budgeting, a retrieval-quality distance filter, and an
instruction-injection boundary on every LLM system prompt. See
[Roadmap and Phases](Roadmap-and-Phases) for the phase-by-phase
breakdown and the [CHANGELOG](https://github.com/Dhruv0306/viva-cli/blob/main/CHANGELOG.md)
for what shipped in each release (currently v0.3.0).

Early build stage. Not yet ready for general use, and no license has
been chosen yet.
