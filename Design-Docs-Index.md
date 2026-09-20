# Design Docs Index

This page mirrors
[`docs/system-design/README.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/README.md)
in the main repo, which is the detailed reference record behind
[`docs/design.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/design.md)
(the canonical, build-facing design). Read `design.md` first if you're
building; come here for the reasoning behind a decision, or the history
of what was tried and rejected along the way. Links below point at the
files in the main repo.

- **[01-resolved-decisions.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/01-resolved-decisions.md)** — the design decisions with the most alternatives considered: file-sampling strategy, structured-output reliability, and ground-truth grounding for evaluation.
- **[02-iteration-log.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/02-iteration-log.md)** — the four architecture iterations and what forced each revision.
- **[03-final-architecture.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/03-final-architecture.md)** — the fully detailed architecture: components, state machine, data contracts, timing model, storage, failure handling.
- **[04-open-questions.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/04-open-questions.md)** — product/design questions not yet resolved.
- **[05-repo-lifecycle-and-language-coverage.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/05-repo-lifecycle-and-language-coverage.md)** — tree-sitter fallback chunking, Chroma collection keying/staleness, resume-vs-changed-repo behavior, the NFR7 retention policy.
- **[06-cli-contract-and-profile-scaling.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/06-cli-contract-and-profile-scaling.md)** — the full `viva` CLI command contract (args, flags, exit codes) and the hierarchical-reduce fallback for large repos.
- **[07-llm-model-pressure-test-results.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/07-llm-model-pressure-test-results.md)** — results of the `LLM_MODEL` pressure-test harness: accuracy, classification stability, and citation-compliance rate across candidate models.
- **[08-phase-3-analyzer-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/08-phase-3-analyzer-design.md)** — Phase 3 Analyzer design: tree-sitter dependency choice, per-language extraction, the `ProjectProfile` unification decision.
- **[09-phase-4-indexing-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/09-phase-4-indexing-design.md)** — Phase 4 Indexer/RAG design: chunk/metadata schema, `EmbeddingClient` interface, Chroma collection keying.
- **[10-phase-5-questiongen-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/10-phase-5-questiongen-design.md)** — Phase 5 QuestionGen design: coverage-plan distribution, just-in-time grounded generation, query-reformulation fix.
- **[11-phase-6-session-loop-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/11-phase-6-session-loop-design.md)** — Phase 6 Session Loop design: SQLite schema, Orchestrator `start`/`resume` flow, the time-budget collapse logic.
- **[12-phase-7-evaluator-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/12-phase-7-evaluator-design.md)** — Phase 7 Evaluator design: the two-call classify/feedback split, the four-state `eval_status` model.
- **[13-phase-8-report-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/13-phase-8-report-design.md)** — Phase 8 Report design: lazy on-demand `ReportBuilder`, aggregation rules, Markdown/JSON dual render.
- **[14-phase-9-polish-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/14-phase-9-polish-design.md)** — Phase 9 Polish design: the audit that narrowed real scope to `viva cleanup`, reference-counted Chroma collection cleanup.
- **[15-phase-10-web-ui-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/15-phase-10-web-ui-design.md)** — Phase 10 Web UI design: `viva serve`, the `WebSessionUI`/queue bridge, the viva-web to viva room rename.
- **[16-phase-11-voice-io-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/16-phase-11-voice-io-design.md)** — Phase 11 Voice I/O design: engine choices, the `record()`/`transcribe()` clock split.
- **[17-phase-12-web-voice-io-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/17-phase-12-web-voice-io-design.md)** — Phase 12 Web Voice I/O design: server-side Piper synthesis, raw-PCM `AudioWorklet` capture.
- **[18-phase-13-architecture-tier-questions-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/18-phase-13-architecture-tier-questions-design.md)** — Phase 13 design: the architecture topic registry, phase-keyed ranking, duration-derived `max_questions` with live-loop replenishment.
- **[19-panel-review-findings-2026-09.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/19-panel-review-findings-2026-09.md)** — a September 2026 external panel review of the live codebase, grouped by reviewer persona: the git-clone URL validation gap, the session-list stored XSS, `viva serve`'s no-auth posture, the missing instruction-injection boundary, and the `duration_minutes` bug.
- **[20-phase-14-security-hardening-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/20-phase-14-security-hardening-design.md)** — Phase 14 design: why the URL/token validation and scheme-restriction findings collapse into one `validate_repo_url()` function instead of three separate checks.
- **[21-phase-15-serve-authentication-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/21-phase-15-serve-authentication-design.md)** — Phase 15 design: the shared-secret access token, why a warning-only flag and a full login system were both rejected, and every point in `app.js` a token needs wiring through.
- **[22-phase-16-grading-integrity-observability-design.md](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/22-phase-16-grading-integrity-observability-design.md)** — Phase 16 design: the retrieval-quality distance filter and its logging, and the instruction-injection boundary added to all four LLM system prompts.

See also:
[`requirements.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/requirements.md)
(functional/non-functional requirements) and
[`plan.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/plan.md)
(phased build plan).
