# CLI Commands

Full contract, including exit codes:
[`docs/system-design/06-cli-contract-and-profile-scaling.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/06-cli-contract-and-profile-scaling.md)
§6.1.

## Core session commands

Start a new viva:

```bash
viva start https://github.com/<owner>/<repo> [--branch main] [--duration 30] [--session-name my-project]
```

List past or resumable sessions (session IDs aren't shown anywhere else
after the initial run):

```bash
viva list [--status in_progress|complete|...]
```

Resume an interrupted session:

```bash
viva resume <session-id>
```

View a past report:

```bash
viva report <session-id> [--format md|json] [--output report.md] [--allow-partial]
```

Remove session/Q&A records, Project Profile JSON files, and Chroma
collections past retention (NFR7), or everything with `--all`:

```bash
viva cleanup [--older-than <days>] [--all]
```

## viva room (browser UI)

Same operations as the CLI, over the same Orchestrator/SessionStore:

```bash
viva serve [--host 127.0.0.1] [--port 8000]
```

Open `http://127.0.0.1:8000` for a browser page that starts/resumes
sessions, answers questions live, and views reports. The default
`--host 127.0.0.1` needs nothing else, it's a local single-user tool
with the same trust boundary the CLI itself already has. See
[`docs/system-design/15-phase-10-web-ui-design.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/15-phase-10-web-ui-design.md).

Binding to any other address (`--host 0.0.0.0`, to reach it from
another device on your network) is different: `viva serve` prints an
access token at startup, and every `/api/*` request needs it from then
on. The printed link already carries `?token=...` and works as-is; a
different browser or device needs the token added as a query parameter
(`?token=<token>`) or an `X-Viva-Token` header, or it gets `401`. See
[`docs/system-design/21-phase-15-serve-authentication-design.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/21-phase-15-serve-authentication-design.md).

## Voice mode

```bash
pip install -e ".[voice]"
viva voice setup [--stt-model small] [--tts-voice en_US-lessac-medium]
```

Then set `VOICE_ENABLED=true` in `.env` before `start`/`resume`/`serve`.
Falls back to typed input automatically if nothing's heard or a
model/microphone/speaker isn't available. See [Voice Mode](Voice-Mode)
for the full picture.

## Smoke-test commands

Four Phase 2/3/4/5 commands exist for manually exercising ingestion,
analysis, indexing, and question generation against a real repo, ahead
of a full `viva start`:

```bash
viva ingest https://github.com/<owner>/<repo> [--branch main]
viva analyze https://github.com/<owner>/<repo> [--branch main] [--output project_profile.json]
viva index https://github.com/<owner>/<repo> [--branch main] [--query "how is auth handled?"]
viva questiongen https://github.com/<owner>/<repo> [--branch main]
```

## Dev-only demo

The throwaway `viva demo` harness from the original walking skeleton
(Phase 0) still exercises the two riskiest assumptions end-to-end
(local-model structured-output reliability, and a timer that excludes
LLM latency), independent of the real pipeline above:

```bash
pip install -e ".[dev]"
cp .env.example .env   # then set LLM_MODEL to a model you've pulled
viva demo
```
