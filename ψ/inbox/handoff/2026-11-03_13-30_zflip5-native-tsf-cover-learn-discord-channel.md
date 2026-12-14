# Handoff: Z Flip 5 Native Cover-Screen TSF Shell · `/learn` `claude-discord-channel` · GmAtom Model Switch

**Date**: 2026-11-03 13:30 GMT+7
**Context**: 40% (ctx-autoforward hook, unattended)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`)
**Model**: `ag/gemini-4-argon-high` (live + pin + settings.json + desired-state.yaml ✅)
**Human**: Bo on Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`)

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Report return in Bo's Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) citing this handoff (`2026-11-03_13-30_zflip5-native-tsf-cover-learn-discord-channel.md`).
2. Check if Bo replied with any feedback after testing the upgraded Native Cover-Screen TSF 3D Shell on `Z Flip 5` (`SM-F731B`) or wants to proceed with Foldable App Ideas 3 (Digital Shrine & Wooden Fish 3D) / 4 (Pocket Trader Station).

---

## Done This Session (Verified)

### 1. GmAtom (`[clubs8t:gmatom]`) Model Switch to `ag/gemini-3.8-flash-high`
- Switched GmAtom on `Clubs8T` (`OnePlus 8T` pmOS) from `cc/claude-haiku-5-5` ➔ **`ag/gemini-3.8-flash-high`** per Bo's Mattermost DM (`2026-11-03 10:22`).
- Updated `~/.claude/channels/discord-gmatom/anthropic-model` (backup `.bak-20261103`), `~/.claude-gmatom/settings.json` (backup `.bak.20261103`), and `sombo-oracle/fleet/desired-state.yaml`.
- Verified respawned Claude CLI (`PID 3436760`) running `--model ag/gemini-3.8-flash-high` with `discord` (`PID 3436847`) and `oracle-channel` (`PID 3436849`) plugins attached.

### 2. `/learn` on `Soul-Brews-Studio/claude-discord-channel` (`v0.0.4-sbs.2`, commit `7370577`)
- Cloned to `/Users/admin/Code/github.com/Soul-Brews-Studio/claude-discord-channel` and symlinked in `ψ/learn/Soul-Brews-Studio/claude-discord-channel/origin`.
- Generated 3 uncontaminated docs (`0 hits` on contamination grep) + Hub Index + Trace learning:
  - `ψ/learn/Soul-Brews-Studio/claude-discord-channel/claude-discord-channel.md`
  - `ψ/learn/Soul-Brews-Studio/claude-discord-channel/2026-11-03/1207_ARCHITECTURE.md`
  - `ψ/learn/Soul-Brews-Studio/claude-discord-channel/2026-11-03/1207_CODE-SNIPPETS.md`
  - `ψ/learn/Soul-Brews-Studio/claude-discord-channel/2026-11-03/1207_QUICK-REFERENCE.md`
  - `ψ/memory/learnings/2026-11-03_claude-discord-channel.md`
- Verified `bun tests/ears-test.ts` passes **49/49 (`all ok`)** and compared P'Nat's 2,020-line `server.ts` against MacLab's current 910-line `server.ts` (noting Sombo's 10-line DM warm-up patch).

### 3. Z Flip 5 (`SM-F731B`, `192.168.1.197`) — Refactored TSF 3D Shell (`com.tsf.shell`) into a Standalone Native Universal Cover-Screen Launcher
- **New Java Modules (`src-helpers/com/tsf/shell/agent/`, compiled via `javac -> d8 -> baksmali` into both `~/z-flip5-prep/tsf-cover-shell` and `MEYD-605/oracle-3d-shell`)**:
  - `UniversalCoverProfile.java`: Table-driven `FoldableSpec` registry (`samsung`, `motorola`, `xiaomi`, `oppo`, `vivo`, `honor`, `generic-cover`) reading true hardware panel dimensions via `Display.getMode().getPhysicalWidth()/getPhysicalHeight()` (`748×720` on Z Flip 5, immune to One UI's `1282×1234` compatibility scaling). Dynamically computes `computeBottomInset` (`165px` on Flip 5), `computeDockClearance` (`120px`), `scaleScrollVelocity` (`0.18f`), live `onConfigurationChanged` / `onResume` `C3DEngine` viewport sync, and `startActivityOnCurrentDisplay` (`ActivityOptions.setLaunchDisplayId(displayId)` + `WINDOWING_MODE_FULLSCREEN`).
  - `TsfCoverAccessibilityService.java`: Built-in `AccessibilityService` + in-process `DisplayManager.DisplayListener` & `BroadcastReceiver` (`ACTION_USER_PRESENT`, `ACTION_SCREEN_ON`) inside `com.tsf.shell`.
- **Root-Cause Bugs Caught & Fixed During Live Hardware Verification**:
  1. **Hidden `res/xml-v13/accessibility_service_config.xml` Override**: Discovered via `aapt2 dump resources` that `res/xml-v13/accessibility_service_config.xml` had `android:packageNames="com.tsf.shell"` and `canRetrieveWindowContent="false"`, overriding `res/xml/` on Android 14 and blocking Display 1 events. Updated both XML files with `canRetrieveWindowContent="true"` + `flagRetrieveInteractiveWindows` and cleaned `$build_dir/apk` in `tools/build_oracle_shell.sh`.
  2. **Folded Keyguard Token**: Removed `isKeyguardLocked()` early return in `TsfCoverAccessibilityService` because Display 0 holds the `keyguard` sleep token whenever the phone is folded (`com.tsf.shell.Home` uses `android:showWhenLocked="true"`).
  3. **Sleep Freeze/Unfreeze Thrashing (`com.tsf.shell.widget.weather`)**: Added `PowerManager.isInteractive()` check in `OpenMeteoXml.java` (`OracleWeatherLiveClock` 15s thread) and added `com.tsf.shell` + `com.tsf.shell.widget.weather` to `cmd deviceidle whitelist`, reducing sleep `FreecessController` thrashing from **240/hr (4 per 20s) ➔ 0**.
  4. **AOD Notification Badge Spam (`0|com.tsf.shell|100`)**: Deleted legacy `"tsf_foreground_service"` / `"default_channelId"` channels and migrated to `"tsf_fg_silent_v2"` (`IMPORTANCE_MIN = 1`, `setShowBadge(false)`), reducing `BadgeRepositoryImpl` spam from **~120 per 20s (6/sec) ➔ 0**.
  5. **Retired Legacy `tsf_cover_guard.sh` Polling Loop**: Stopped `PID 1107` (which spawned `adb shell dumpsys` 360 times/hr with 2–12s lag), moved script to `.disabled-native-20261103`, and updated `~/.termux/boot/start_node.sh` (backup `.bak.20261103`). Measured standalone native `SubHomeActivity` intercept latency on Display 1 at **`161 ms`**.

---

## Pending / Next Steps
- [ ] Await Bo's feedback on Z Flip 5 Cover Screen TSF Shell tonight.
- [ ] Await Bo's RO test on `Clubs8T` (`OnePlus 8T` pmOS) with `memory@80b00000` reserved-memory DTB active.
