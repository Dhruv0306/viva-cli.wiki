# Contributing

Full guide:
[`CONTRIBUTING.md`](https://github.com/Dhruv0306/viva-cli/blob/main/CONTRIBUTING.md)
in the main repo. This page summarizes it.

This project is design-doc-driven: `docs/requirements.md`,
`docs/design.md`, and `docs/plan.md` are the source of truth for what
to build and why, read those before starting. Work belonging to a
later phase than what `docs/plan.md` currently has in progress
generally shouldn't be started early, the phased sequencing exists to
de-risk assumptions in a specific order, not arbitrarily (see
[`docs/system-design/02-iteration-log.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/02-iteration-log.md)).
Anything that changes the shape of the system, a new component, a new
data contract, a changed state-machine transition, gets a "Design
question" issue opened first.

## Dev setup

```bash
git clone https://github.com/<your-username>/viva-cli.git
cd viva-cli
python3 -m venv .venv
source .venv/bin/activate        # .venv\Scripts\activate on Windows
pip install -e ".[dev]"
cp .env.example .env
ollama pull gemma4:e4b
ollama pull nomic-embed-text
```

## Running tests

```bash
pytest -q
```

Any change touching the timer, LLM client, or schemas needs a test
exercising it directly, these are the components Phase 0 exists to
de-risk, and regressions there are expensive to catch late.

## Commits and PRs

`.gitmessage` has the commit template (`git config commit.template
.gitmessage` to use it locally). Imperative summary line, under ~72
characters, explain why in the body when the diff alone doesn't make
it obvious. PRs should stay scoped to one phase or concern, and the PR
template's testing section needs real evidence against the relevant
`docs/plan.md` exit criteria, not just "tests pass."

## Code style

Python 3.11+, type-hinted, `from __future__ import annotations` at the
top of new modules. Small, focused modules over large ones, mirroring
the component-boundary rule in `docs/design.md` §1. No network calls in
tests except through an explicitly mocked client, the suite has to run
without Ollama installed or running at all.
