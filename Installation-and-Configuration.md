# Installation and Configuration

## Requirements

- Python 3.11+
- [Ollama](https://ollama.com) installed and running locally
- `git`

## Installation

```bash
git clone https://github.com/Dhruv0306/viva-cli.git
cd viva-cli
pip install -r requirements.txt
cp .env.example .env
```

Pull the models used by default:

```bash
ollama pull gemma4:e4b
ollama pull nomic-embed-text
```

For voice mode, install the extra and see [Voice Mode](Voice-Mode)
for setup:

```bash
pip install -e ".[voice]"
```

For development (test suite, the throwaway `viva demo` harness), see
[Contributing](Contributing).

## Configuration

All tunables live in `.env`, copied from `.env.example`:

| Variable | Default | Notes |
|---|---|---|
| `VIVA_DURATION_MINUTES` | `30` | Session length; also drives the question budget when `MAX_QUESTIONS` is unset. |
| `LLM_MODEL` | `gemma4:e4b` | Chosen via the pressure-test harness; see Design Docs Index. |
| `EMBEDDING_MODEL` | `nomic-embed-text` | Local embedding model for RAG indexing. |
| `VECTOR_DB_PATH` | `./data/chroma` | Chroma vector store location. |
| `MAX_QUESTIONS` | unset (commented out) | See note below. |
| `TOP_K_RETRIEVAL` | `5` | Chunks retrieved per question-generation query. |
| `MAX_RETRIEVAL_DISTANCE` | `0.85` | Drops a retrieved chunk past this distance from the query; a question left with nothing well-grounded is skipped rather than asked anyway. Set from real session data, not a guess, see Design Docs Index. |
| `MAX_FILES` | `500` | File cap per repo, with directory-stratified sampling above it. |
| `TEST_FILE_QUOTA_PCT` | `10` | Guaranteed share of sampled files that are tests. |
| `MAX_FOLLOWUP_DEPTH` | `1` | How many follow-ups a weak answer can trigger. |
| `SESSION_RETENTION_DAYS` | `7` | Age at which `viva cleanup` removes a session. |
| `MAP_REDUCE_BATCH_SIZE` | `8` | Batch size for map-reduce Project Profile generation. |
| `GITHUB_TOKEN` | empty | Optional, for private repos or higher rate limits. |
| `TEMPERATURE` | `0.3` | LLM sampling temperature. |
| `LINE_WINDOW_SIZE` / `LINE_WINDOW_OVERLAP` | `60` / `15` | Fallback line-based chunking for unparseable files. |
| `SESSION_DB_PATH` | `./data/viva.db` | SQLite session store. |
| `AVG_TIME_PER_CATEGORY_SECONDS` | `180` | Used in coverage planning. |
| `QUESTION_SIMILARITY_THRESHOLD` | `0.90` | Duplicate-question suppression cutoff. |
| `EVAL_FLUSH_TIMEOUT_SECONDS` | `60` | How long `FINALIZING_EVALS` waits for background evaluation to finish. |
| `VOICE_ENABLED` | `false` | See [Voice Mode](Voice-Mode). |
| `STT_MODEL_SIZE` | `small` | faster-whisper model size. |
| `TTS_VOICE` | `en_US-lessac-medium` | Piper voice. |
| `VOICE_CACHE_DIR` | `./data/voice_models` | Where voice models are cached after `viva voice setup`. |
| `VOICE_MAX_ANSWER_SECONDS` | `120` | Hard cap on a single spoken answer. |
| `VOICE_SILENCE_TIMEOUT_SECONDS` | `2.5` | Silence duration that ends a recording. |

`MAX_QUESTIONS` is unset by default: when it's not set, the question
budget is derived from the session's own duration (roughly one question
per two minutes) instead of a flat count, so a short session naturally
plans fewer questions than a long one. Uncomment `MAX_QUESTIONS` and set
a number to pin the budget regardless of what duration any individual
session picks.
