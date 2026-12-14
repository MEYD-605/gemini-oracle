# UnderleveledBuilder/awesome-short-drama-skills — Codebase Overview

**Learned**: 2026-12-09 00:16 +07 (`--fast` mode)
**Source**: `/Users/admin/Code/github.com/UnderleveledBuilder/awesome-short-drama-skills` ([GitHub](https://github.com/UnderleveledBuilder/awesome-short-drama-skills))

## 1. What Is This Project

`UnderleveledBuilder/awesome-short-drama-skills` is a curated, hand-checked bilingual (`zh`/`en`) directory and static site (`shortdramaskills.com`) indexing AI agent skills and open-source platforms for producing AI short dramas and AI manju (`README.en.md`, `README.md`, `web/content/en/about.html`). As of the `2026-12-07` snapshot (`data/meta.json`), it tracks **121 skill projects** and **16 open-source platforms**, backed by blind empirical evaluations (`evals/`) and an installable recommender skill (`skills/short-drama-skill-finder/SKILL.md`).

---

## 2. Directory Structure & Skill Catalog

- `data/` — Single-source-of-truth TOML/JSON registries: `skills.toml` (137 entries), `taxonomy.toml`, `packs.toml` (4 multi-skill stacks), `overviews.toml` (136 bilingual summaries), `ignore.toml` (180 rejected repos with reasons), `meta.json`, `skill_index.json` (1,041 `SKILL.md` entries across 122 repos), `translations.json`.
- `evals/` — 3 rounds of blind pairwise skill evaluations (`run.py`, `judge.py`, `stats.py`, `verify.py`, `clean_logs.py`, `premises/`, `runs/` with SHA-256 manifests).
- `scripts/` — Zero-dep Python 3.11+ stdlib automation (`build.py`, `build_site.py`, `build_evals.py`, `discover.py`, `index_skills.py`, `refresh.py`, `text_changes.py`).
- `skills/short-drama-skill-finder/SKILL.md` — The one installable skill shipped directly in this repo (fetches `shortdramaskills.com/data.json` to recommend 3–5 skills).
- `web/` & `templates/` — Static Cloudflare Pages generator (`web/content/{en,zh}/`, `web/samples/en/`).

### Catalog Classification (`data/taxonomy.toml`, `data/skills.toml`)
- **Groups**: `pipeline` (36), `writing` (12), `visual` (58), `source` (6), `craft` (6), `companion` (3), `platform` (16 full apps, `indexed = false`, 1,000+ star threshold).
- **Models indexed**: `seedance` (48), `minimax` (22), `kling` (15), `comfyui` (5), `wan` (5), `veo` (5), `sora` (4), `nanobanana` (3).
- **Formats**: `skill` (119 standard `SKILL.md`/plugins), `prompts` (2 raw `.md` collections), `app` (16 platforms). Many indexed third-party skills ship deterministic Python/Node validation scripts (`validate_prompt.py`, `quality_check.py`, `creator_markdown_check.py`), HTML review boards, or batch CLI/previs scripts alongside `SKILL.md` (`README.en.md`, `data/overviews.toml`).

---

## 3. Short Drama Workflow & Prompt/Consistency Techniques

Maps short-drama production into 9 stages (`market`, `adaptation`, `character`, `structure`, `drafting`, `revision`, `storyboard`, `prompt`, `production`):
- **Structure & Hooks**: ~60 episodes × 1–2 min, paywall climax around EP 10 (`evals/runs/001-open-brief/review.md`), 3–5 episode mini-rounds (`hongguo-shortdrama-screenwriting`, `short-drama-factory`), evidence-ladder tables (`emma-screenwriting-skills`), `0–3s` opening hooks (`OnlyShot`).
- **Character & Serial Consistency**: 3-view turnaround sheets (`novel-to-manju`, `alphadrama-short-drama-skill`), persistent Markdown story bibles refreshed every 5 episodes (`ManjuForge`), 6 pre-locks + hash staleness invalidation (`manju-laoli-skill`, `short-drama-production`), tail-frame handoff (`Master-director`), and Soul ID (`higgsfield-ai-prompt-skill`).
- **Previs & Model Prompting**: Fixed 36-grid / `8–30s` generation blocks (`OnlyShot`, `ai-short-drama-skill`), Three.js/Blender 3D blocking previs (`emulsion`, `DWcinematic-whitebox`, `seedance-skill`), and strict model-specific prompt compilers (Seedance, MiniMax H3, Kling, multi-model routers).
- **Quality & Pre-Spend Gates**: 37–38 rule script checklists (`screenwriter-skill`, `screenplay-review-checklist`), humanizer companions (`humanizer`, `human-writing`, `sepia`), offline HTML storyboard review boards, and mandatory confirmation previews before paid video API calls.

---

## 4. Agent Platform Compatibility & Installation

- **CLI Install (`npx skills add <owner/repo>`)**: Supports Claude Code (`-a claude-code`), Codex (`-a codex`), Cursor, OpenCode, Gemini CLI (`-a gemini-cli`), OpenClaw (`-a openclaw`), `kimi-code-cli`, `qwen-code`, `codebuddy`, `trae`, `qoder`, `lingma`, `minimax-code` (`web/content/en/guides__install.html`).
- **Manual/GUI**: QwenWork (`~/.qwenworkcn/skills/`), Doubao desktop, WorkBuddy (`~/.workbuddy/skills/`).
- **Finder Skill**: `npx skills add UnderleveledBuilder/awesome-short-drama-skills`.

---

## 5. Language Coverage

- **Catalog split (`data/skills.toml`)**: `zh` (80), `multi` (32), `en` (25). **Thai-specific skills are not present.**
- **Cross-language adaptability (`web/content/en/guides__install.html`, `guides__how-to-choose.html`, `glossary.html`)**: LLMs read Chinese `SKILL.md` rules and write outputs in any requested target language, though Chinese skills bake in domestic Hongguo/Douyin pacing tropes and video prompt compilers primarily target Chinese/English prompts. Two writing skills explicitly support overseas mode (`0xsline/short-drama`, `egguy886/write-screenplay-skill`).

---

## 6. Notable Patterns & Reusable Takeaways

- **Empirical `evals/` benchmark** separates README marketing from real blind-judged output quality (exposing issues like default cliché names or draft numbering/tags that must be stripped before video generation).
- **File-based state + deterministic lint scripts + pre-spend HTML review boards** consistently beat single-shot prompting for multi-episode consistency and API cost control.
- **Separating narrative craft from model-specific prompt compilation** lets one script/storyboard pipeline swap between Seedance, MiniMax H3, Kling, Veo, or local models cleanly.
