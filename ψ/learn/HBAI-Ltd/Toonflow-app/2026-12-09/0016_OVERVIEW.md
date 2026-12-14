# HBAI-Ltd/Toonflow-app — Codebase Overview

**Learned**: 2026-12-09 00:16 +07 (`--fast` mode)
**Source**: `/Users/admin/Code/github.com/HBAI-Ltd/Toonflow-app` ([GitHub](https://github.com/HBAI-Ltd/Toonflow-app))

## 1. What Is This Project

Toonflow is an MIT-licensed, open-source AI short drama, animated comic, and short video creation platform (`README.md`, `docs/readme/readmeEn.md`, `package.json`). It combines an infinite node-based canvas, a 3D white-box previsualization studio (`TrumanMap`), script/storyboard editing, multi-reference AI image/video/audio generation, local ONNX/FFmpeg media processing, and built-in AI Agent / MCP / A2A automation (`README.md`, `apps/server/src/app.ts`).

---

## 2. Directory Structure, Tech Stack & Entry Points

### Top-Level Layout (`package.json`)
- **`apps/`**: Runnable application targets:
  - `apps/web` (`@toonflow/web`): Vue 3 SPA frontend (`apps/web/src/main.ts`, `apps/web/src/App.vue`, `apps/web/src/router/index.ts`).
  - `apps/server` (`@toonflow/server`): Express 5 + Bun HTTP/SSE/MCP/A2A backend (`apps/server/src/index.ts`, `apps/server/src/app.ts`).
  - `apps/desktop` (`@toonflow/desktop`): Electrobun 2.0.7 desktop shell wrapping `@toonflow/server/app` and `build/web` (`electrobun.config.ts`, `apps/desktop/src/bootstrap.ts`, `apps/desktop/src/index.ts`).
  - `apps/mobile` (`@toonflow/mobile`): Android ARM64 APK wrapper bundling Bun + GeckoView + `@toonflow/server` + `@toonflow/web` (`apps/mobile/package.json`, `.github/workflows/debug.yml`).
  - `apps/updateServer` (`@toonflow/updateServer`): Standalone Express 5 update-hosting server (`apps/updateServer/package.json`).
- **`packages/`**: Workspace libraries and built-in plugins:
  - **Core infrastructure**: `file` (`@toonflow/file`, unified atomic FS wrapper), `i18n` (`@toonflow/i18n`), `ffmpeg` (`@toonflow/ffmpeg`), `asr` (`@toonflow/asr`), `mcp` (`@toonflow/mcp`), `providers` (`@toonflow/providers`), `providerWeb` (`@toonflow/provider-web`), `pluginServer` (`@toonflow/plugin-server`), `startup` (`@toonflow/startup`), `assets` (`@toonflow/assets`), `modelIcons` (`@toonflow/model-icons`).
  - **Plugin scaffolds & shared UI**: `nodeScaffold`, `nodeShared`, `toolScaffold`, `extScaffold`, `teamScaffold`.
  - **Built-in canvas nodes (`packages/nodes/*`)**: `textNode`, `imageNode`, `imageGenerationNode`, `videoNode`, `videoGenerationNode`, `audioNode`, `audioGenerationNode`, `frameAnalysisNode`, `trumanMap`.
  - **Built-in agent tools (`packages/tools/*`)**: `askUser`, `assetOperator`, `browser`, `canvas`, `ffmpeg`, `pluginDeveloper`, `sandbox`, `skillOperator`, `trumanMap`, `webFetch`, `webSearch`, `workspace`.
  - **Workspace extensions (`packages/ext/*`)**: `canvasNode`, `image`, `md`, `media`, `txt`.
  - **Built-in skills & teams**: `packages/skills/{canvas,workflow,v118workflow}`, `packages/teams/storyboardTeam`.
  - **Multi-tenant suite (`packages/multiTenant/*`)**: `adminWeb`, `auth`, `billing`, `db`, `gateway`, `models`, `sourceMapping`, `userWeb`.
- **Other top-level files**: `Dockerfile`, `compose.yaml`, `electrobun.config.ts`, `AGENTS.md`, `patches/` (4 `patchedDependencies` in `package.json`: `@vue-flow/core`, `@vue-flow/minimap`, `@earendil-works/pi-agent-core`, `@earendil-works/pi-coding-agent`).

### Tech Stack & Persistence
- **Runtime & Package Manager**: Bun `1.4.5`, TypeScript (`~6.0.3` / `^7.0.2`), ESM (`package.json`, `Dockerfile`).
- **Frontend (`apps/web/package.json`)**: Vue `^3.5.42`, Vite `^8.2.2`, Pinia `^4.0.3`, Vue Router `^5.3.1`, `@vue-flow/core` `^1.48.2` + `@dagrejs/dagre`, `dockview-vue`, Element Plus `^2.14.5`, TDesign Vue Next / `@tdesign-vue-next/chat`, Tiptap `3.31.3`, Three.js `0.184.0`, ArtPlayer `5.4.0`, ECharts, Shiki.
- **Backend (`apps/server/package.json`)**: Express `^5.2.1`, Zod `^4.6.2`, `@earendil-works/pi-ai` `0.85.1` & `@earendil-works/pi-coding-agent` `^0.85.1`, `@modelcontextprotocol/*` `^2.0.0`, `@babel/parser`, `conf` `^15.1.0`. File-based routing in `apps/server/src/routes/**/*.ts` compiled into `apps/server/src/router.ts` via `apps/server/src/core.ts`.
- **Database / Storage**:
  - **Single-user / Local mode**: No SQL database. Settings, plugin metadata, MCP/A2A configs, and provider configs live in `data/settings.json` (`0o600`) via `conf` (`apps/server/src/utils/conf/index.ts`, `AGENTS.md`). Projects live in user-chosen directories (or `data/workspaces/*`) as canvas `.json` files, `.md` text node contents, and `assets/<nodeId>/...` files (`AGENTS.md`, `packages/nodes/textNode/readme.md`, `packages/nodes/trumanMap/readme.md`).
  - **Multi-tenant mode (optional)**: Drizzle ORM (`drizzle-orm` `^0.45.4`) supporting SQLite (`data/multiTenant/multiTenant.sqlite` via `bun:sqlite`) or MySQL (`mysql2`) configured in `data/multiTenant/dataSource.json` (`packages/multiTenant/db/package.json`, `packages/multiTenant/db/index.ts`).

---

## 3. AI Short Drama Workflow

Toonflow models the end-to-end short drama pipeline (`README.md`: script/storyboard -> characters & scenes -> 3D previs -> per-shot video generation -> clip/export) across visual canvas nodes and guided Agent workflows (`packages/skills/workflow/SKILL.md`, `packages/skills/canvas/references/videoProduction.md`):

1. **Script & Storyboard**:
   - **Document Panel & Text Nodes**: Rich-text/Markdown script editing via Tiptap in `apps/web/src/pages/workspace/panels/document/` and `packages/nodes/textNode/readme.md`.
   - **Guided Workflow Skill & Storyboard Team**: `packages/skills/workflow/SKILL.md` enforces an S0–S7 pipeline (preferences -> style lock via 1 confirmation image -> SOP routing -> script -> asset table -> shot breakdown -> prompt writing). `packages/teams/storyboardTeam/team.json` defines a 3-agent delegation team (`director`, `writer`, `reviewer`).
2. **3D Previsualization (`TrumanMap`)**:
   - `packages/nodes/trumanMap/readme.md` (Three.js-based 3D white-box studio inside a canvas node) builds 3D sets from 64 preset sets and 80,000+ procedural assets (`README.md`), places character blocking/routes (Quaternius CC0 animations), auto-generates camera shots/cuts by dialogue, and switches lighting/weather (`suncalc`).
   - Exports directly back to the canvas as per-shot image nodes, HTML/printable PDF shot lists, and 720p/1080p MP4 previs videos (`packages/nodes/trumanMap/readme.md`). Optional custom 3D prop modeling uses `Kiln` via `packages/tools/trumanMap/readme.md`.
3. **Character & Scene Asset Consistency**:
   - **Asset Library**: Global reusable asset store (`apps/server/src/routes/assets/*`, `apps/server/src/agent/assets.ts`) for characters, scenes, and props.
   - **Image Editing & Consistency Tools (`packages/nodes/imageNode/src/index.vue`, `packages/nodes/imageNode/src/components/`)**: Built-in `imageGridSplit.vue`, `imageMultiAngle.vue` / `imageMultiAngleStage.vue`, `imageLighting.vue` / `imageLightingStage.vue`, `imageInpaintPrompt.vue`, `imagePanorama.vue`, `imageUpscaleEditor.vue`, and `materialNormalEditor.vue`.
   - **Multi-Reference Binding (`@` / `{{ref N}}`)**: `packages/nodeShared/src/useNodeReferences.ts` and `packages/skills/canvas/references/videoProduction.md` bind ordered upstream text/image/video/audio edges (`in` handle) to prompt placeholders `{{ref 1}}`, `{{ref 2}}`, etc.
4. **Infinite Canvas**:
   - Implemented with `@vue-flow/core` (`apps/web/src/pages/workspace/panels/canvas/index.vue`, `canvasHost.vue`) with typed node ports (`STRING`, `INT`, `FLOAT`, `BOOLEAN`, `IMAGE`, `MASK`, `LATENT`, `AUDIO`, `VIDEO`, `MODEL`, `CLIP`, `VAE`, `CONDITIONING`, `*`) in `packages/nodeScaffold/readme.md`.
5. **Models Supported (Cloud API vs. ComfyUI vs. Local Execution)**:
   - **Text / LLM APIs (`apps/server/src/utils/ai/provider.ts`)**: `@earendil-works/pi-ai` built-in providers plus custom `openai-completions`, `openai-responses`, and `anthropic-messages` endpoints.
   - **Media APIs (`apps/server/src/utils/media/provider.ts`, `builtin.ts`, `README.md`)**: Dynamically loaded `.ts` adapter modules; `README.md` lists built-in support for Seedance, Seedream, MiniMax, and Wan, plus third-party APIs.
   - **ComfyUI**: No native ComfyUI client is bundled; `apps/web/src/components/settings/panels/mediaModel/providerPrompt.ts` provides an AI onboarding prompt that converts a user's ComfyUI API workflow JSON into a sandboxed `.ts` media provider adapter.
   - **Local GPU / CPU Media Models (`apps/server/src/utils/localModel/catalog.ts`, `index.ts`, `onnx/runner.ts`)**: No PyTorch/Diffusers diffusion video generator is bundled. Local execution uses **ONNX Runtime 1.22.0** via `bun:ffi` (DirectML GPU on Windows `x64`/`arm64`, CPU elsewhere) plus standalone binaries: Anime4K, RIFE 4.25 Lite, Real-ESRGAN ×4, Depth Anything V2 Small, ORMBG, Robust Video Matting, MI-GAN, DeepBump, TEED, Anime Face Segmentation, MediaPipe, PP-OCRv5, XFeat, VitTrack, Silero VAD, DeepFilterNet3, Demucs, and `whisper.cpp`.
6. **Video Analysis, Assembly & Export**:
   - **Frame Analysis (`packages/nodes/frameAnalysisNode/readme.md`)**: Local FFmpeg + RGB/color-histogram shot boundary detection outputting keyframe JPGs, H.264/AAC MP4 shot clips, MP3 audio tracks, and JSON shot lists.
   - **FFmpeg Assembly**: Multi-clip concatenation/export runs via `packages/tools/ffmpeg` (`concat`, `save`, `screenshots`) or per-node/TrumanMap downloads rather than a standalone multi-track NLE timeline page in `apps/web/src/router/index.ts`.

---

## 4. MCP / Agent / CLI / API Integration

- **MCP Server & Stdio Bridge (`packages/mcp/`, `apps/server/src/app.ts`, `apps/server/src/utils/mcp/tools.ts`)**:
  - Streamable HTTP on `127.0.0.1:10588/mcp` (and Express `/mcp`) with Bearer token auth (`packages/mcp/README.md`, `apps/server/src/app.ts`).
  - Stdio bridge (`packages/mcp/src/stdio.ts`, `bin: { "toonflow-mcp": "./src/stdio.ts" }` in `packages/mcp/package.json`).
  - Exposes `getAppState`, `searchPluginMarket`, `installMarketPlugin`, UI/document/settings tools, `workspaceFiles`, `listAppOperations` / `appOperation` (31 ops), `runAgent`, all enabled canvas/tool plugin tools (`getCanvas`, `addNode`, `connectNodes`, `nodeTools`, `ffmpeg`, `ffprobe`), and `toonflow://skills/<skill>/<file>` resources, plus exportable skill `packages/mcp/skills/toonflow/SKILL.md`.
- **A2A (`apps/server/src/agent/a2a/index.ts`, `apps/server/src/app.ts`)**: Mounted at `/a2a/:name`, exposes Agent Cards and runs installed agent teams (e.g., `storyboardTeam`).
- **Built-in AI Agent & Tools (`apps/server/src/agent/`, `packages/tools/*`)**: `@earendil-works/pi-coding-agent` + `@earendil-works/pi-ai` with sub-agents, teams, scheduled automations, and 12 built-in tool packages.
- **HTTP REST API (`apps/server/src/routes/*`)**: Auto-mapped `/api/*` Express 5 routes.
- **CLI**: Only `toonflow-mcp` stdio bridge (`packages/mcp/package.json`) and `bun run ...` scripts (`package.json`).

---

## 5. Installation & Local Run Requirements

- **Docker (`README.md`, `Dockerfile`, `compose.yaml`)**: `docker compose up -d --build` (exposes `http://127.0.0.1:3000`, persists `data/`).
- **Source (`README.md`, `package.json`)**: `bun install --frozen-lockfile && bun run build:server && mkdir -p data/workspaces/myProject && bun run start:server` (dev: `bun run dev`).
- **Runtime Dependencies**: Strictly `bun@1.4.5`; system `ffmpeg` (or auto-downloaded `6.1.1` static binaries via `packages/ffmpeg/src/catalog.ts`); Python **not required**; GPU **not required** for API workflow; Node.js `>=22.2` only if using `Kiln` inside `TrumanMap` (`packages/nodes/trumanMap/readme.md`).
- **macOS Intel (`x64`) Compatibility**: First-class supported target (`macX64` in `.github/workflows/release.yml`, `electrobun.config.ts`, `apps/desktop/runtimeInfo.json`), requires **macOS 14+** (`README.md`). Local `whisperRuntime` binary download in `apps/server/src/utils/localModel/catalog.ts` is `win32-x64`-only and DirectML GPU is Windows-only.

---

## 6. Language & i18n Support

- **UI Localization (22 Languages)**: `@toonflow/i18n` (`packages/i18n/readme.md`, `packages/i18n/src/locales/*.json`) includes **Thai (`th.json`)**, `en.json`, `zhCn.json`, `zhTw.json`, `ja.json`, `ko.json`, `vi.json`, etc., plus per-request `Accept-Language` isolation (`apps/server/src/app.ts`).
- **Chinese Primary Areas**: Source comments (`AGENTS.md`), built-in agent skills (`packages/skills/*/SKILL.md`), `storyboardTeam/team.json`, custom media provider prompt (`providerPrompt.ts`), and fallback `trumanMap` 3D asset labels (`packages/i18n/readme.md`).

---

## 7. Notable Patterns, Strengths & Gotchas

- **Strengths**: MIT license (`package.json`); native Thai UI (`packages/i18n/src/locales/th.json`); Intel macOS + Docker support; dual MCP + A2A automation; `TrumanMap` 3D whitebox previsualization; ComfyUI `.ts` adapter onboarding prompt; local ONNX image/audio tools.
- **Gotchas**: No login auth on port `3000` in single-user mode (`README.md` Section 4.4 — use SSH tunnel or auth reverse proxy); no multi-track NLE timeline UI (assembly uses `packages/tools/ffmpeg`); no built-in local diffusion video generator (requires external video APIs or ComfyUI); `AGENTS.md` forbids `.test.ts`/`.spec.ts` files in the repo; `whisperRuntime` auto-download is Windows-only.
