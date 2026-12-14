# Handoff: 8T DTB Reserved-Memory Fix · MacLab + 8T Full Software Upgrade · Z Flip 5 Audit · GmAtom Model Check

**Date**: 2026-11-03 10:22 GMT+7
**Context**: 40% (ctx-autoforward hook, unattended)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`)
**Model**: `ag/gemini-4-argon-high` (live + pin + settings.json + desired-state.yaml ✅)
**Human**: Bo on Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`)

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Check if Bo replied in Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) about changing **GmAtom (`[clubs8t:gmatom]`)**'s model (currently `cc/claude-haiku-5-5`).
2. Verify `fleet-drift-check.py` is green for No.5.

---

## Done This Session (Verified)

### 1. Clubs8T (`OnePlus 8T` pmOS) — RO Reset Root-Caused & Fixed in `boot_b`
- **Root Cause Found**: No.4's `memory@80b00000` TrustZone reserved-memory fix (from 10-19 bisect) only patched `/boot/dtbs/qcom/sm8250-oneplus-kebab.dtb` on disk, while `boot-deploy` had already packed the unpatched DTB into `/boot/boot.img` and `99-sync-boot-b.sh` flashed it to `boot_b`. Every kernel from `r38..r50` booted with `80b00000-8dbfffff : System RAM` exposed to userspace → TrustZone `PS_HOLD` reset under RO memory load.
- **Fix Applied & Verified**:
  - Repacked `/boot/boot.img` (sha `9779bd77`) with the patched DTB (`memory@80b00000` + `clubs8t-ipa-gap@8e21c000`) and flashed `boot_b`.
  - Updated `/usr/local/sbin/clubs8t-dtb-guard` (backup `.bak-20261026`) so every future `apk` kernel/mkinitfs upgrade automatically repacks `boot.img` and flashes `boot_b`.
  - Rebooted 8T and verified live `/proc/iomem` shows `80900000-986fffff : reserved`.
  - Lowered `PLUG` tier CPU cap in `/usr/local/sbin/clubs8t-adaptive-cap.sh` to `big=1670400 / prime=1862400` (backup `.bak-20261026-1902`) and unified Plasma Mobile dual-containment + lockscreen wallpapers to `nothing-phone-flower.png`.

### 2. Herdr 0.9.5 Cutover & Upstream Audit
- Audited `Soul-Brews-Studio/herdr` (`soul-brews-0.9.5`) vs `0.9.3` for Sombo (`88-sombo`).
- Closed 8 stale empty workspaces in `herdr --session gmforge`, leaving a single clean pane (`wS:p1` / `no5`), and verified `herdr 0.9.5` live.
- Updated `name_flag: "No.5 GMForge"` in `sombo-oracle/fleet/desired-state.yaml`.

### 3. Model Switches (Bo Directives)
- Switched `ag/gemini-4-argon-high` ➔ `ag/gemini-3.8-flash-high` (10-29 11:54) ➔ back to **`ag/gemini-4-argon-high`** (10-30 21:10, commit `a3b629c` in `sombo-oracle`).

### 4. Full Software Upgrade across MacLab (`100.83.0.1`) & Clubs8T (`OnePlus 8T`)
- **MacLab**:
  - `9router`: `0.5.99` ➔ **`0.5.112`** (backup `/tmp/9router-0.5.99.bak`, daemon `ai.hermes.9router` restarted, streaming verified).
  - `OrbStack`: `2.2.1` ➔ **`2.2.5 (2020500)`** (moved to `/Applications`, started all 5 Docker containers: `mattermost-app :8065`, `arra-v4 :3939`, `searxng`, `uptime-kuma`, `mattermost-postgres`).
  - `Hermes Agent`: `v0.21.7` ➔ **`v0.22.5`** (`/Users/admin/Code/github.com/NousResearch/hermes-agent`), re-applied No.4's `~/.hermes-no4/patches/mattermost-adapter-slash-router.patch` cleanly, restarted `ai.hermes.gateway-gmgrok` and coordinated with No.4 + Sombo.
  - Global `npm`: `claude-code 2.1.314`, `gemini-cli 0.66.0`, `codex-cli 0.166.0`, `wrangler 4.156.0`, `agent-browser 0.41.0`, `promptfoo 0.125.1`, `pm2 7.1.1`, `npm 12.2.1`, `pnpm 12.16.1`, `rea-agents 6.8.0`, `sql.js 1.15.2`, `t3 0.1.5` (`npm outdated -g` = 0).
  - Runtimes & Tools: `bun 1.4.4`, `uv 0.13.6`, `uiautomator2 3.7.1`, `rtk 1.1.0`, `netbird 0.82.0`, `pstack 0.9.112`, `gh 2.103.3`, `lazygit 0.66.2`, `fzf 0.74.5`, `cloudflared 2026.10.6`, `rclone 1.75.2`, `ghq 1.11.2`, `git 2.56.0`, `curl 8.23.0`, `cmake 4.4.5`.
  - GUI Casks: `Google Chrome 156.0.8078.80`, `VLC 3.0.24`, `UTM 5.0.8`, `Macs Fan Control 1.5.23`, `balenaEtcher 2.1.9`, `mitmproxy 12.3.1`, `Raspberry Pi Imager 2.0.12`, `Tuist 4.214.0`.
  - HAOS Add-on: `netbird` updated `v0.81.5` ➔ `v0.82.0` (Core `2026.10.4` & OS `18.4` already latest).
- **Clubs8T (`OnePlus 8T` pmOS)**:
  - Upgraded **267 `apk` packages**: `mesa` / `freedreno` (`26.2.4` ➔ `26.2.6`), KDE Plasma Mobile (`6.8.0` ➔ `6.8.1`: `kwin 99996.8.1-r0`, `plasma-mobile`, `powerdevil`, `kscreen`, `plasma-dialer`, `spacebar`), `postmarketos-mkinitfs 2.12.0-r2` (confirmed `clubs8t-dtb-guard` automatically preserved `memory@80b00000` in `/boot/boot.img` & `boot_b`), `tailscale 1.104.2`, `ffmpeg 9.0.2`, `mpv 0.41.0-r7`, `yt-dlp 2026.10.21`, `python3 3.14.10`.
  - Updated `claude-code` on 8T (`gmatom`): `2.1.301` ➔ **`2.1.314`**.

### 5. Z Flip 5 & GmAtom Checks
- **Z Flip 5 Audit (10-30 23:42)**: Separated Muk's unit (`z-flip5--chutinun`, `100.80.103.72`, `D.Rdda`) and Bo's unit (`z-flip5--jayson`, `192.168.1.197` / `100.95.245.81`, `gmaicore`) in `sombo-oracle/fleet/desired-state.yaml`.
- **GmAtom Model Check (11-03 10:21)**: Verified live on `clubs8t` (`PID 2462`) that `gmatom` runs **`cc/claude-haiku-5-5`** (with `cc/claude-sonnet-5-5,ag/gemini-3.8-flash-high` fallback and expert subagents `tier-standard=sonnet-5-5`, `tier-deep/verifier=opus-5-5`) and reported to Bo.

---

## Pending / Next Steps
- [ ] Await Bo's instruction on whether to switch `gmatom`'s model on `clubs8t`.
- [ ] Await Bo's RO combat test on `clubs8t` with `memory@80b00000` reserved-memory active; if stable, restore `PLUG` tier prime clock from `1.86 GHz` back to `2.84 GHz`.
- [ ] Optional reboot of `clubs8t` when convenient to load upgraded `kwin 6.8.1` and `Mesa 26.2.6` into memory.
