# Forget-C/Jellyfish — Codebase Overview

**Learned**: 2026-12-09 00:16 +07 (`--fast` mode)
**Source**: `/Users/admin/Code/github.com/Forget-C/Jellyfish` ([GitHub](https://github.com/Forget-C/Jellyfish))

## 1. What Is This Project

**Jellyfish** (`jellyfish-backend` / `jellyfish-frontend`, Apache-2.0) is an AI short-drama production workspace for splitting chapters into scenes, managing visual references in a shared asset library, and generating/comparing candidate image and video frames on a node-based storyboard canvas (`README.md`, `backend/pyproject.toml`, `front/package.json`, `LICENSE`). It pairs a React + Vite frontend with a FastAPI + LangChain/LangGraph + DeepAgents backend, a DB-backed async task worker, and a Streamable HTTP Canvas MCP server (`backend/app/main.py`, `backend/app/canvas_mcp/server.py`).

---

## 2. Directory Structure, Tech Stack & Entry Points

- `backend/` — Python `3.12` (`>=3.11`, `uv`), FastAPI `>=0.115.0`, SQLAlchemy 2 async + Alembic (`MySQL 9.0` with `READ COMMITTED` in Compose, SQLite `aiosqlite` default in `backend/app/config.py`), `boto3` S3/RustFS storage, `langchain`/`langgraph`/`deepagents==0.7.41`, `mcp>=1.27.1,<2` (`backend/pyproject.toml`, `backend/app/core/db.py`).
  - Single independent DB-polling worker (`python -m app.task_worker`); **no Redis/Celery** (`docs/development/architecture/task-execution.md`).
- `front/` — Node `24` (`>=20`), `pnpm@9.15.9`, React `18.2`, TypeScript, Vite `5.0`, Ant Design `^6.7.2` + `@ant-design/x`, Tailwind CSS, Zustand, `i18next`, `fflate`, OpenAPI codegen (`front/package.json`, `front/src/App.tsx`).
- `deploy/` — Dockerfiles + Compose stack (`mysql`, `rustfs`, `backend-init-storage`, `backend-migrate`, `backend-seed-system-data`, `backend`, `task-worker`, `front` Nginx) (`deploy/compose/docker-compose.yml`).
- `docs/`, `site/`, `scripts/` — Architecture docs, user guide site, commit/hook scripts.

---

## 3. AI Short Drama Workflow

1. **Script & Chapter Division**: `ConsistencyCheckerAgent`, `ScriptOptimizerAgent`, and `ScriptSimplifierAgent` inspect typos/grammar/ambiguity; chapters divide into ordered `sequences` with immutable `directing_division_versions` snapshots (`backend/app/chains/agents/`, `backend/app/api/v1/routes/studio/directing.py`).
2. **Character & Asset Consistency**:
   - Shared cross-project asset library (actors, scenes, props, costumes) with portrait/detail analysis agents (`backend/app/models/studio_assets.py`).
   - Strict `identity` + `subject` reference validation (`backend/app/services/directing/identity_references.py`) rejects cross-source conflicts.
   - Continuity checking (`.../continuity-check`), continuity cards (`direction.continuity`, `direction.space_rule`, `direction.fact`, `review.check`), and video boundary-frame extraction (`backend/app/services/directing/media.py`) for first-frame carryover.
3. **Unified Node-Graph Canvas**: Shares one canvas engine across free canvases and scene storyboard canvases with typed directing cards (camera, lighting, performance, blocking, narrative, sound, continuity), `canvas_precheck`, single-card execution, and an embedded `deepagents` Canvas Assistant (`backend/app/services/generation_canvas/catalog.py`, `assistant.py`).
4. **Supported Models (API-Only, `backend/app/core/integrations/`)**:
   - **Text/Multimodal**: `openai` (and OpenAI-compatible), `aliyun_bailian` (`qwen3-vl-*`, `qwen3.8-omni-flash`).
   - **Image**: `openai`, `volcengine` (`doubao-seedream-*`), `vidu` (`viduq2`, `viduq1`), `kling` (`kling-v3`).
   - **Video**: `openai` (`sora-*`), `volcengine` (`doubao-seedance-*` incl. native audio), `vidu` (`viduq3-*`, `viduq2-*`, `viduq1*`, `vidu2.0`), `kling` (`kling-3.0*`).
   - **Audio / TTS**: **Not present** (`ModelCategoryKey` only has `text`, `image`, `video` in `backend/app/models/llm.py`; TTS models are explicitly filtered out in `model_catalog.py`).
5. **FFmpeg & Export**: FFmpeg/FFprobe handle duration probing, boundary-frame extraction, and multimodal check remuxing (`backend/app/services/directing/media.py`, `check_media.py`). **Full-scene timeline concatenation (`scene_export`) was retired** (`docs/development/architecture/directing-foundation.md`); outputs download individually or as browser `.zip` via `fflate` (`CanvasOutputActions.tsx`).

---

## 4. MCP / Agent / CLI / API Integration

- **Canvas MCP Server (`backend/app/canvas_mcp/server.py`)**: Streamable HTTP on `/mcp` (`FastMCP`, Bearer auth via `MCP_SECRET_KEY`, `CORS_ORIGINS` check) registering ~50 tools across 8 modules (discovery, lifecycle, layout, grouped edits with preview/receipts, precheck, execution/events/cancel, canvas checks, scene storyboards).
- **Internal Agents**: 7 extraction/check agents (`backend/app/chains/agents/`) + `deepagents` Canvas Assistant with 5 bundled skills (`backend/app/assistant_skills/`).
- **REST API & CLI**: `/api/v1/*` (`docs`, `redoc`); developer CLI `python -m app.dev api|worker|status|task <id>` (`backend/app/dev.py`).

---

## 5. Installation & Local Run Requirements

- **Docker Compose (`README.md`, `deploy/compose/docker-compose.yml`)**: `cp deploy/compose/.env.example deploy/compose/.env && docker compose --env-file deploy/compose/.env -f deploy/compose/docker-compose.yml up --build -d` (UI `:7788`, API `:8000`, RustFS `:9001`).
- **Hybrid Local Dev (`docs/development/guides/local-development.md`)**: Docker for `mysql` + `rustfs`, then `uv sync && uv run python -m app.dev api`, `uv run python -m app.dev worker`, `pnpm install && pnpm dev`.
- **GPU & macOS**: **No GPU required** (API-only inference). Explicitly supported for macOS local development (`uv` + `pnpm` + Docker Compose middleware).

---

## 6. Language & i18n Support

- **Frontend UI (`zh-CN` default + `en-US` switcher)**: `i18next` (`front/src/i18n.ts`) with locale JSONs + ~264 KB `en-US/ui.json` (`front/src/uiText.ts`). Thai is not present.
- **Backend Prompts/Catalog**: Hardcoded in Chinese (`backend/app/chains/agents/*.py`, `generation_canvas/catalog.py`, `backend/app/assistant_skills/*/SKILL.md`).

---

## 7. Notable Patterns, Strengths & Gotchas

- **Strengths**: Apache-2.0 license; rock-solid `TaskService` single-writer + frozen `execution_config` snapshots + `READ COMMITTED` MySQL discipline; most comprehensive **Canvas MCP** toolset (`~50` tools with preview/approval receipts); strict `identity` reference conflict validation.
- **Gotchas**: Heavy stack (MySQL 9.0 + RustFS + API + single `task_worker` process — multi-worker scaling unsupported per `task-execution.md`); **full-episode FFmpeg export retired** (outputs download individually or `.zip`); **no standalone TTS/audio generation**; `/mcp` silently returns `404` unless `MCP_SECRET_KEY` is non-empty (`backend/app/main.py`).
