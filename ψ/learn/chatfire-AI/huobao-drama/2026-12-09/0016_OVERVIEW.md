# chatfire-AI/huobao-drama — Codebase Overview (`v5.0.5`)

**Learned**: 2026-12-09 00:16 +07 (`--fast` mode)
**Source**: `/Users/admin/Code/github.com/chatfire-AI/huobao-drama` ([GitHub](https://github.com/chatfire-AI/huobao-drama))

## 1. What Is This Project

Huobao Drama (火宝短剧) is a full-stack TypeScript AI short-drama production platform automating novel/script rewriting, character/scene/prop extraction, reference image generation, storyboard breakdown, multimodal video generation, and FFmpeg compositing/export (`package.json`, `README.en.md`, `CLAUDE.md`). It ships as a web/Docker service and an Electron desktop app for macOS and Windows (`Dockerfile`, `desktop/electron-builder.yml`).

---

## 2. Directory Structure, Tech Stack & Entry Points

- `frontend/` — Nuxt 3 (`^3.17.5`, `ssr: false` SPA) + Vue 3 (`^3.5.13`) + `vue-i18n` + pure CSS (`frontend/package.json`, `frontend/nuxt.config.ts`).
- `backend/` — Hono (`^4.12.9`) HTTP API + `@mastra/core` (`^1.17.0`) AI agents + `better-sqlite3` (`^12.4.1`, WAL) + `drizzle-orm` (`^0.45.1`) + `fluent-ffmpeg` (`ffmpeg-static` / `ffprobe-static`) + `sharp` (`backend/package.json`, `backend/src/index.ts`). **Go and Python are not present.**
- `backend/workspace/` — Mastra `LocalFilesystem` workspace holding editable prompts (`backend/workspace/prompts/*.md`) and skills (`backend/workspace/skills/**/SKILL*.md`) (`backend/src/agents/skills.ts`, `backend/src/agents/prompts.ts`).
- `desktop/` — Electron `37.10.3` + esbuild backend bundle + `electron-builder` (`desktop/src/main.ts`, `desktop/electron-builder.yml`).
- `docker/`, `Dockerfile`, `docker-compose.yml` — Containerized single-service deployment with Watchtower sidecar.
- `data/` — Runtime data root (`huobao.sqlite3` + `static/`).

---

## 3. AI Short Drama Workflow

1. **Project & Style Setup**: Drama (`aspect_ratio` `16:9`/`9:16`, 8 `style_presets`) + Episode locking active image/video config (`backend/src/routes/episodes.ts`, `backend/src/db/sqlite-schema.ts`).
2. **Script Rewriting**: `script_rewriter` Mastra agent converts raw text into structured scenes/action/dialogue with `episode_snapshots` backups (`backend/src/agents/index.ts`, `backend/src/services/snapshots.ts`).
3. **Character, Scene & Key-Prop Extraction**: Async `extractor` agent deduplicates drama characters (including multi-outfit `character_stylings`), scenes (`location + time`), and 0–3 props (`backend/src/agents/tools/extract-tools.ts`, `backend/src/services/extraction.ts`).
4. **Reference Image Generation**: `prompt_generator` agent crafts turnaround character sheets, empty-scene angles, and white-background props (`backend/src/services/final-prompt.ts`); image adapters in `backend/src/services/adapters/` support **OpenAI** (`openai-image.ts`), **Gemini** (`gemini-image.ts`), and **Volcano Engine Ark Seedream** (`volcengine-image.ts`).
5. **Storyboard & Multimodal Video**: `storyboard_breaker` splits scripts into 8–15s storyboard segments with `@Name` visual and `#Name` voice tokens (`backend/src/agents/tools/storyboard-tools.ts`, `backend/src/services/video-prompts.ts`). Supported video providers (`backend/src/services/adapters/registry.ts`):
   - **Volcano Engine (`volcengine-video.ts`)**: `doubao-seedance-2-0-*` / `2-5-*` (4–30s, multimodal refs, audio toggle).
   - **MiniMax (`minimax-video.ts`)**: `MiniMax-H3*` (4–15s, up to 2K, native sync audio).
   - **Alibaba Bailian (`aliyun-wan-video.ts`)**: `wan3.0-video-prime` / `wan3.0-video` (2–30s, up to 1080p, audio toggle).
   - Includes a zero-dep AWS SigV4 **S3 Media Relay** (`backend/src/services/media-relay.ts`) for passing local audio/video refs when `PUBLIC_BASE_URL` is unset.
   - Text providers (`backend/src/agents/index.ts`, `backend/src/services/ai.ts`): `openai` (including local OpenAI-compatible LAN hosts with `ALLOW_PRIVATE_AI_HOST=true`), `gemini`, `anthropic`, `volcengine`.
6. **Audio / Voice Reference (No Standalone TTS)**: Standalone TTS agents were explicitly removed (`backend/tests/remove-audio-tts-structure.test.mjs`). Voice consistency uses user-uploaded voice samples (`POST /api/v1/characters/:id/voice`), validated/transcoded to 48kHz mono WAV via FFmpeg (`backend/src/services/reference-audio.ts`) and bound via `#Name` (`backend/src/services/character-voice-references.ts`).
7. **FFmpeg Merge & Export**: `POST /api/v1/merge/episodes/:id/merge` (`backend/src/services/ffmpeg-merge.ts`) runs fast `concat` or normalized `filter_complex` with optional `.ass`/`.srt` subtitle burning (`backend/src/services/subtitle.ts`) plus zero-dep JianyingPro `.zip` draft export (`backend/src/services/jianying-export.ts`).

---

## 4. MCP / Agent / CLI / API Integration

- **MCP**: **not present** (`backend/`, `frontend/`, `desktop/` contain no MCP code).
- **CLI**: **not present** as a user-facing CLI (npm dev/build/utility scripts only).
- **Agents**: 4 Mastra agents (`script_rewriter`, `extractor`, `storyboard_breaker`, `prompt_generator`) via `/api/v1/agent/:type/{stream,chat}` (`backend/src/routes/agent.ts`).
- **REST API**: `/api/v1/*` (`dramas`, `episodes`, `characters`, `scenes`, `props`, `storyboards`, `tasks`, `merge`, `ai-configs`, `prompts`, `skills`, `settings`, `storage`).

---

## 5. Installation & Local Run Requirements

- **Prerequisites**: Node.js `20+`, npm `9+`. SQLite (`better-sqlite3`), `ffmpeg-static`, and `ffprobe-static` are bundled (`backend/package.json`).
- **Source / Production (`package.json`, `README.en.md`)**:
  - Dev: `cd backend && npm install && npm run dev` (`:5679`) + `cd frontend && npm install && npm run dev` (`:3013`).
  - Prod: `cd frontend && npm run generate && cp -r .output/public dist && cd ../backend && npm start`.
- **Docker**: `docker run -d --name huobao-drama -p 5679:5679 -v huobao-data:/app/data huobao/huobao-drama:4.0.6` (`README.en.md`).
- **GPU & macOS**: **No GPU required** (all image/video generation is API-based; FFmpeg/Sharp run on CPU). First-class macOS Intel (`x64`) + Apple Silicon (`arm64`) support (`desktop/electron-builder.yml`). Unsigned DMG triggers Gatekeeper (`xattr -cr` helper bundled).

---

## 6. Language & i18n Support

- **4 Built-in Languages (`zh`, `en`, `ja`, `ko`)**: 991-line UI locale files in `frontend/app/locales/{zh,en,ja,ko}.json` (`frontend/app/composables/i18n.ts`), plus localized prompts (`backend/workspace/prompts/*.{en,ja,ko}.md`), localized skills (`backend/workspace/skills/**/SKILL.{en,ja,ko}.md`), and `content_language` setting (`backend/src/agents/language.ts`). Thai is not built in (`en` UI + `content_language` prompt override needed).

---

## 7. Notable Patterns, Strengths & Gotchas

- **Strengths**: Cleanest single-app full pipeline including **FFmpeg merge + subtitle burn-in + Jianying export**; SQLite + bundled FFmpeg makes setup trivial; race-safe image/video task recovery (`backend/src/services/generation.ts`); `new-api` thinking-off fetch wrapper (`backend/src/agents/index.ts`); zero-dep S3 media relay.
- **Gotchas**:
  - **License (`LICENSE`, `README.en.md`)**: **CC BY-NC-SA 4.0** — **commercial use is prohibited without prior written permission**.
  - **No MCP**, **no standalone TTS/lip-sync** (relies on Seedance/MiniMax/Wan native audio + uploaded voice clips).
  - Extraction/batch prompt job status lives in-memory (`Map` in `extraction.ts`, `video-prompts.ts`), unlike `sys_task`.
  - Must run `npm run generate` (not `nuxt build`) for production static output (`CLAUDE.md`).
