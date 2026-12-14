---
pattern: "Learned 4 top AI short-drama repos (Toonflow-app, huobao-drama, Jellyfish, awesome-short-drama-skills) for MacLab production architecture"
date: 2026-12-09
source: "learn: HBAI-Ltd/Toonflow-app, chatfire-AI/huobao-drama, Forget-C/Jellyfish, UnderleveledBuilder/awesome-short-drama-skills"
concepts: ["learn", "codebase", "ai-short-drama", "toonflow", "huobao-drama", "jellyfish", "skills", "mcp"]
---

# Learned AI Short-Drama Repositories (2026-12-09)

1. **Toonflow-app** (`HBAI-Ltd/Toonflow-app`, MIT, Bun + Vue 3 + Vue Flow): Strongest fit for MacLab & agent orchestration — ships 22 UI languages including **Thai (`th.json`)**, builds natively for macOS Intel `x64` and Docker, exposes **Dual MCP (`127.0.0.1:10588/mcp` + `toonflow-mcp`) & A2A (`/a2a/:name`)**, includes `TrumanMap` 3D whitebox previs, image grid-split/relighting/multi-angle tools, ComfyUI `.ts` adapter onboarding, and local ONNX utilities (`Real-ESRGAN`, `RIFE`, `ORMBG`, `Demucs`, `DeepFilterNet3`). No native multi-track NLE UI (uses FFmpeg tool calls) and no auth on port `3000` in single-user mode.
2. **huobao-drama** (`chatfire-AI/huobao-drama`, **CC BY-NC-SA 4.0**, Nuxt 3 + Hono + Mastra + SQLite): Cleanest end-to-end FFmpeg final-cut pipeline (extract -> character sheets -> Seedance/MiniMax/Wan3 + uploaded voice reference audio -> FFmpeg merge + subtitle burn-in + Jianying `.zip` export), zero GPU required, but **non-commercial license** and **no MCP**.
3. **Jellyfish** (`Forget-C/Jellyfish`, Apache-2.0, FastAPI + React + LangGraph/DeepAgents + MySQL/RustFS): Strongest **Canvas MCP** (`~50` Streamable HTTP tools with layout preview & grouped edit receipts) and strict `identity` reference conflict checks, but heavy infra (MySQL + RustFS), no standalone TTS, and retired full-episode video concatenation.
4. **awesome-short-drama-skills** (`UnderleveledBuilder/awesome-short-drama-skills`, CC0, 121 skills + 16 platforms): Shows winning engineering patterns from blind evals (`evals/`): persistent Markdown story bibles, deterministic Python/Node validators, pre-spend HTML review boards, and separating narrative scriptwriting from model-specific video prompt compilation.
