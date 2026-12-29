# MindBridge

[中文 README](README.zh-CN.md) · [Live site](https://mindbridge.liangyue.site) · [Diary](https://mindbridge.liangyue.site/demo) · [Interview demo](https://mindbridge.liangyue.site/interview-demo)

A reflective AI companion powered by a transparent temporal Memory Core. Instead of flattening a person into timeless vector chunks, MindBridge tracks the source, timestamp, decay, and validity of each memory across local AI coding tools and serves the same T1/T2/T3 store over REST and MCP.

Parsing, storage, and local MLX extraction stay on the user's Mac; hosted extraction is an explicit opt-in for generating training data. The public [Companion Loop](https://mindbridge.liangyue.site/interview-demo) ([中文](https://mindbridge.liangyue.site/interview-demo/zh)) is a deterministic synthetic demo with no login required and does not connect to Cassie's private store.

> **Status: frozen as a portfolio project (2026-12-30).** The code, evals and measured results below are kept as they were last verified. The local backend has not run since 2026-09-27, and the nightly ingest job and MCP registrations have been removed. The hosted site still works: the Companion Loop is synthetic, and the Diary shows labelled sample data. See [Why it was frozen](#why-it-was-frozen).

## Architecture: two capture paths, three memory tiers

- **Path A (passive log parsing)**: reads local JSONL transcripts from Claude Code (`~/.claude/projects/**/*.jsonl`) and Codex CLI (`~/.codex/sessions/**/rollout-*.jsonl`, archived sessions), building rule-based daily cards first and optionally running local MLX extraction via **Night Shift** (launchd → Postgres job ledger → Redis → idempotent Celery worker). ChatGPT and web Claude expose no history API and are out of scope.
- **Path B (active MCP read/write)**: standard stdio MCP server exposing `get_daily_review`, separate T2/T3 reads, confirmed durable writes, and a Pattern Candidate review loop for Claude Code, Codex, Claude Desktop, Cursor, and VS Code.

| Tier | Holds | Backed by |
| --- | --- | --- |
| T1 | Daily raw turns (with project, git branch, tool names) | In-process session buffer + Postgres |
| T2 | Structured day and session cards | Rule-based summary + optional local MLX narrative |
| T3 | Time-decayed operational and reflective memory (`created_at`, `valid_at`) | Postgres + pgvector |

- **Two T3 lanes**: **Operational** memory (`coding_style`, `tool_preference`, `behavioral_fact`, `schedule`) is staged in the Memory Inbox and only promoted on explicit keep/edit; **Reflective** memory rejects writes unless `confirmed_by_user=true`.
- **Memory Garden (non-destructive audit)**: `GET /memories/{id}` inspects decay state; `PATCH /memories/{id}` supports `archive` or `edit` (creates a replacement row linked via `superseded_by` without deleting history).

## Measured baselines

| Benchmark | Result | Sample | Source / protocol |
| --- | --- | ---: | --- |
| Teacher first-attempt schema compliance | **84.7%** | 281 | Sonnet via `claude-cli`; `--stats` |
| Teacher on date-isolated local holdout | **82.2%** | 45 | Captured first-attempt flags |
| Qwen2.5-3B MLX LoRA pilot (local Mac) | **86.7%** | 45 | Seed 3407, repairs excluded (`evals/mlx_holdout_seed_3407.json`, 18.8 s/pair) |
| Semantic query cache (`nomic-embed-text`) | **Disabled (unsafe)** | 35 pairs | Unrelated query pair scored 0.9992 vs 0.9064 true paraphrase; 50% false-hit rate |

- Exact-key caching remains enabled; `cache_semantic_enabled` stays `false` because a false hit returns the wrong memory while a miss costs one vector search.
- The default embedder is an offline deterministic hashing fallback for booting and mechanical tests; eval scripts refuse to publish semantic retrieval numbers under it.
- Postgres was designed to be disposable: T1/T2 state can be rebuilt from local transcripts and `train/dataset/extraction.jsonl` with zero model calls. Hand-confirmed T3 records cannot, and this rebuild has not been re-run since the freeze.
- The memory-engine smoke tests in `evals/results.json` are small: dedup 7 pairs, supersede exclusion 2 cases, both 100%. Conflict detection is **0/2**: each pair of contradictory preferences scored about 0.60 cosine, below the 0.80 dedup threshold, so the new one was inserted beside the old one instead of superseding it. This is a known gap, not a solved problem.

## Backend quickstart

Requires Docker. Last run end to end in September 2026.

```bash
cp .env.example .env
.venv/bin/pip install -e .        # installs `mindbridge` and `mindbridge-mcp`
docker compose up -d db redis     # Postgres+pgvector (:5433) and Redis (:6379)
docker compose up -d api worker   # FastAPI (:8000) + Celery Night Shift worker
curl localhost:8000/healthz
docker compose run --rm evals     # reproducible metrics -> evals/results.json
```

## Current state

Frozen on 2026-12-30. "Built" means the component was implemented and ran end to end before the freeze; none of it is running now.

| Component | Status |
| --- | --- |
| Landing page (`/`), Diary (`/demo` with live/sample source banner), Companion Loop (`/interview-demo`) | Built; hosted, Diary on labelled sample data |
| `api/` FastAPI three-tier store, decay retrieval, cosine dedup, Memory Garden | Built |
| `mcp_server/` stdio server (`get_daily_review`, T2/T3 reads, confirmed writes, Pattern Candidates) | Built; unregistered from clients |
| `ingest/` Claude Code + Codex CLI readers, launchd scheduler, Night Shift Postgres/Redis/Celery worker | Built and ran locally until 2026-09-27; schedule removed |
| `train/` Qwen2.5-3B 4-bit MLX LoRA adapter (`train/outputs/mlx-adapters/`) + local HTTP provider | Built locally; adapter not published |
| Learning-infrastructure extension (CorpCheck trajectories, GSM8K SFT/GRPO) | Not started ([roadmap](docs/LEARNING_INFRASTRUCTURE_ROADMAP.md)) |

## Why it was frozen

- **What happened.** Docker stopped being available on the Mac. The nightly job failed to start the database on 2026-09-26 and 09-27, then from 09-28 logged `SKIPPED: Docker is not running` 90 times and exited 0. No scheduler, monitor or person noticed for three months, and MCP reads failed with connection refused for the same period.
- **Why nobody noticed.** A skipped run was treated as success (`cli/__main__.py`), and freshness was only checked by a manual `mindbridge doctor`. Across about 1,650 local Claude Code sessions the MCP tools were called 24 times in total, and the write tools never. A plain-file memory loaded at session start was doing the daily job instead.
- **What it would take to revive it.** Host Postgres + pgvector instead of Docker (Redis is already optional on the read path), count consecutive skipped nights as a failure and raise a notification, and surface data staleness inside MCP responses rather than only in `doctor`.
- **Decision.** The engineering findings are the durable value: the measured data traps in [AGENTS.md](AGENTS.md), the bge-m3 bilingual retrieval result and the semantic-cache rejection. They stay here as a reproducible record; the daily memory role moved to a file-based setup.

## Detailed documentation

- **CLI, Codex MCP setup, launchd scheduling, M2 MLX training & DB rebuild**: [docs/OPERATIONS_AND_CLI.md](docs/OPERATIONS_AND_CLI.md)
- **Two-minute interview walkthrough**: [docs/INTERVIEW_DEMO.md](docs/INTERVIEW_DEMO.md)
- **Learning infrastructure roadmap**: [docs/LEARNING_INFRASTRUCTURE_ROADMAP.md](docs/LEARNING_INFRASTRUCTURE_ROADMAP.md)

Licensed under [Apache 2.0](LICENSE).
