# Handoff: Z Flip 5 Thai Kedmanee Cover Keyboard · Lid Accelerometer Auto-Rotate (0°⇄180°) · Top Status Bar Toggles · MacLab RunCatNeo Quota Fix

📡 **Session**: `dfae29ec` | `cartographer-oracle`
**Date**: 2026-11-04 11:41 GMT+7
**Context**: `/forward` requested by Bo (`@khunbo`, Mattermost DM `mm-3p6w7dhozjrnbyg3xjchhfr8ur`)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`) | **Human**: Bo (`@khunbo`)
**Model**: `ag/gemini-4-argon-high`

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Read `ψ/focus.md` and this handoff (`2026-11-04_11-41_zflip5-thai-kb-autorotate-runcat-fix.md`).
2. Tell Bo in Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) that No.5 is back from `/forward` → `/clear`.

---

## What We Did

### 1. Z Flip 5 (`SM-F731B`, `748×720`) Cover Keyboard Overhaul (`OpenCover`)
- **Full 5-Row Standard Thai Kedmanee (`แป้นพิมพ์ภาษาไทย เกตุมณี`)**:
  - Added `Layouts.thaiLetters` and `Layouts.thaiShifted` in `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/Layouts.kt` with all 44 consonants, vowels, tone marks (`่ ้ ๊ ๋ ์ ็`), and Thai numerals (`๑-๙`), plus long-press popups for every shifted character.
  - Added `[🌐 ไทย / 🌐 EN]` language toggle key (`KeyKind.VOICE_LANG`) on the bottom row (`KeyboardView.kt`, `OverlayKeyboard.kt`) that switches both the keyboard layout (5-row Thai Kedmanee ⇄ 4-row English QWERTY) and voice recognition language (`th-TH` ⇄ `en-US`) in sync.
- **100% Opaque Matte Carbon Dark Panel (`#0C1017`) & Quick Work/Dev Toolbar**:
  - Replaced the translucent keyboard background with a 100% opaque Matte Carbon Dark (`#0C1017`) panel and solid slate key caps so underlying chat text never bleeds through.
  - Added top Quick Work / Dev Toolbar (`[All] [Copy] [Paste] [Cut] [Undo] [/] [←] [→]`) backed by `ClipboardManager`.
  - Lowered `OverlayKeyboard` to `y = 66` (`y_bottom = 654`) at `0°` (flush with `DisplayCutout` `Rect(379, 654 - 748, 720)`) and `y = 4` at `180°`.
  - Replaced synthetic `isFakeBoldText` and raw emojis with `sans-serif-medium` + custom vector icons (`Shift`, `Backspace`, `Enter`, `</>`, `←`, `→`).
- **3 Borderless Monk Parakeet Buttons (`NavBar.kt` & `VoiceDockView`)**:
  - Kept all 3 Monk Parakeets (`x = 66, 176, 286` at `0°`; `x = 454, 564, 674` upright in the top-right folder tab at `180°`) borderless on a 100% transparent background.

### 2. Z Flip 5 Hardware Accelerometer Auto-Rotate (`0° ⇄ 180°`) & Top Bar Toggles
- **Hardware Sensor Discovery (`dumpsys sensorservice`)**:
  - Verified that `lsm6dsv LSM6DSV Accelerometer Non-wakeup` (`android.sensor.accelerometer`, `type=1`) stays active while the phone is folded and requires no special permission.
  - Because `lsm6dsv` is mounted in the lid half (`+Y` points from hinge to camera edge), when folded shut:
    - Upright `0°` (hinge at top, cameras at bottom): `y < -3.8 m/s²` (`-9.85`) ➔ `wantRot = 0` (`0°`)
    - Flipped `180°` (cameras at top, hinge at bottom): `y > +3.8 m/s²` (`+9.85`) ➔ `wantRot = 2` (`180°`)
  - Wired `RotationFeature.syncSensor()` (`RotationFeature.kt`, `CoverAccessibility.kt`) with a 350 ms debounce, registered **only** while `COVER_DISPLAY == Display.STATE_ON` (0% battery drain while sleeping).
- **Top Status Bar Toggles (`TopQuickBarView` in `NavBar.kt`)**:
  - Added `[ 🔄 ออโต้ 0°/180° ]` (1-tap manual flip `0° ⇄ 180°`, long-press toggle Auto/Lock) and `[ 🟢 Tailscale ]` (1-tap VPN toggle via `com.tailscale.ipn/.IPNReceiver`, long-press open Tailscale app) to the top status bar when the cover notification/QS shade is pulled down.

### 3. MacLab (`100.83.0.1`) `RunCatNeo` Quota Sync Fix (`/Users/admin/.claude/runcat-machine.sh`)
- **Root Cause**: `~/.9router/db/data.sqlite` (`providerConnections`) has two active rows for `provider = 'claude'`: `fd4fa047-eefa-4336-be4e-955c8b729c18` (`Boom Claude Ultra (Monthly Sub)` with 88% remaining) and `direct-anthropic-apikey-maclab` (`Boom Claude API Key` with no `/api/usage` quotas). `runcat-machine.sh` previously did `cids[row[1]] = row[0]`, overwriting the Monthly Sub connection with the API Key connection and leaving `runcat-claude.json` frozen at `1% 1Tu` (from 2026-11-03).
- **Fix**: Updated `runcat-machine.sh` to collect all active connection IDs per provider (`cids.setdefault(row[1], []).append(row[0])`) and iterate via `fetch_provider_usage()` until finding a connection with non-empty `"quotas"`. Also added `🟣 Claude Fable (7d)` (`100%`) to `runcat-claude.json` and `🟣 Claude/GPT Weekly` (`40%`) to `runcat-agy.json`.
- **Team Sync**: Notified `00-gmgrok`, `04-mimo`, and `88-sombo` via MQTT (`send_to_oracle`); `04-mimo` confirmed syncing the multi-connection rule into `~/.hermes-no4/skills/apple/runcat-custom-metrics`.

---

## Pending
- [ ] Monitor Z Flip 5 cover auto-rotate (`0° ⇄ 180°`) and Thai Kedmanee keyboard ergonomics during Bo's daily use

## Next Session
- [ ] Check Mattermost DM (`mm-3p6w7dhozjrnbyg3xjchhfr8ur`) for any new tuning requests from Bo on Z Flip 5 or MacLab

## Key Files
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/Layouts.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/KeyboardView.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/OverlayKeyboard.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/nav/NavBar.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/phone/RotationFeature.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/phone/PhonePrefs.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/watcher/CoverAccessibility.kt`
- `/Users/admin/.claude/runcat-machine.sh`
