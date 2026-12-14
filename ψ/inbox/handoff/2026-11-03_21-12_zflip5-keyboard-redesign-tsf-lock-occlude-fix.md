# Handoff: Z Flip 5 Two-Zone Translucent Keyboard Redesign · TSF 3D Shell `showWhenLocked` / `SubScreenLockWindow` Root-Cause Fix

📡 **Session**: `b49bf753` | `cartographer-oracle`
**Date**: 2026-11-03 21:12 GMT+7
**Context**: 52% (`ctx-autoforward` hook, unattended)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`) | **Human**: Bo (`@khunbo`, Mattermost DM `mm-3p6w7dhozjrnbyg3xjchhfr8ur`)
**Model**: `ag/gemini-4-argon-high`

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Report return in Bo's Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) citing this handoff (`2026-11-03_21-12_zflip5-keyboard-redesign-tsf-lock-occlude-fix.md`).
2. Check if Bo has any feedback on the Z Flip 5 (`SM-F731B`) Two-Zone Translucent Keyboard (`KeyboardView` + `VoiceDockView`) and the `TSF 3D Shell` lock-screen app-launch fix (`UniversalCoverProfile.requestDismissKeyguard()`).

---

## What We Did (Verified on Hardware `192.168.1.197:5555`)

### 1. Z Flip 5 (`SM-F731B`) Custom Cover Keyboard — Two-Zone Glassmorphic Redesign (`dev.opencover`)
- **Problem**: The old single-window `OverlayKeyboard` (`Requested w=748 h=356`) overlapped the right-side camera cutout (`Rect(379, 654 - 748, 720)`), covered underlying app `[Send ➤]` buttons, and suffered from `NavigationBar1` (`mBaseLayer=241000`) bleeding over `TYPE_APPLICATION_OVERLAY` (`mBaseLayer=111000`).
- **Fix (`/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/`)**:
  - Upgraded to `TYPE_ACCESSIBILITY_OVERLAY` (`mBaseLayer=311000`, above `NavigationBar1`) and split into two geometric zones calibrated for the `748×720 px` Cover Display:
    - **Zone A (`KeyboardView`)**: Translucent frosted-glass key deck (`alpha ~15%`) with pill keys, positioned at `y_offset = 136 px` from bottom (`y_screen = 424..584` in 4-row QWERTY, or `y_screen = 496..584` in 2-row compact mode). Clears the camera cutout (`y = 604..720`) AND leaves `y_screen = 584..654` open so app `[Send ➤]` buttons and toolbars stay clickable.
    - **Zone B (`VoiceDockView`)**: Dedicated `374×66 px` (`PixelFormat.OPAQUE`) dock at `x = 0..374, y_screen = 654..720` rendering `[ |||   🎙️ TH   ∨ ]`. Center Mic button (`cx = 180`) triggers 1-tap `GoogleTTSRecognitionService` voice dictation (`TH`/`EN` toggle on long-press, no `hold = SPACE` conflict); right chevron (`∨`/`∧`) collapses/expands the key deck for voice-only mode.

### 2. Z Flip 5 (`SM-F731B`) `TSF 3D Shell` (`com.tsf.shell`) — Root-Cause Fix for `SubScreenLockWindow` (`พ.ย.` Calendar) Drop
- **Reproduced & Root-Caused from `logcat` (`20:06`, `20:10`, `20:12`, `20:31`, `20:54`)**:
  1. **`showWhenLocked="true"` App Launch Trap (`20:54:42.796`)**: Because `com.tsf.shell/.Home` has `android:showWhenLocked="true"`, it renders over a locked keyguard (`isKeyguardLocked == true`). When Bo tapped any normal app icon (e.g. `Mattermost` or `Facebook`) on `TSF 3D Shell` while the phone was locked, calling `startActivity()` directly pushed `com.tsf.shell/.Home` to background, triggered `wm_occluded_changed: [1,0]` and `wm_sleep_token: [1,1,keyguard]`, stopped both activities, and trapped Display 1 on Samsung's `SubScreenLockWindow` (`พ.ย.` calendar lock screen, `mBaseLayer=171000`).
     - **Fix**: Updated `UniversalCoverProfile.startActivityOnCurrentDisplay()` in both `/Users/admin/z-flip5-prep/tsf-cover-shell/` and `/Users/admin/Code/github.com/MEYD-605/oracle-3d-shell/` to check `KeyguardManager.isKeyguardLocked()` and call `km.requestDismissKeyguard(activity, callback)`, displaying `KEYGUARD_DIALOG` (Fingerprint/Pattern) over `TSF 3D Shell` first, launching the target app in `onDismissSucceeded()`, and keeping `TSF 3D Shell` in front on `onDismissCancelled()`.
  2. **`OFF -> DOZE` Single-Tap Trap (`20:10:01`, `20:12:53`, `20:31:12` — 26 occurrences in `logcat`)**: With `aod_tap_to_show_mode=1`, single-tapping the dark cover screen transitioned Display 1 from `STATE_OFF (1)` to `STATE_DOZE (3)` for `3.2 s` (showing `SubScreenLockWindow`) and back to `STATE_OFF`.
     - **Fix**: Set `aod_tap_to_show_mode=0` and `aod_mode=0`, and added `prevCoverState == STATE_OFF -> STATE_DOZE` wake-lock promotion (`SCREEN_BRIGHT_WAKE_LOCK | ACQUIRE_CAUSES_WAKEUP`) + `openLauncher("doze-tap-wake")` in `CoverWatcher.kt`.
  3. **`BAL_BLOCK` (`20:06:02.575`) & Home Button (`O`) Direct Intercept**:
     - Granted `appops set com.tsf.shell SYSTEM_ALERT_WINDOW allow`.
     - Updated `BankingMode.ensureService()` (`500 ms` self-heal on `CoverAccessibility.onDestroy()`) to keep **both** `dev.opencover/dev.opencover.watcher.CoverAccessibility` and `com.tsf.shell/com.tsf.shell.agent.TsfCoverAccessibilityService` bound (`retrieveInteractiveWindows=true`).
     - Enabled `OpenCover`'s `NavBar` (`enabled=true`, `style=BUTTONS`, `[ |||   O   < ]`) when the keyboard is closed so tapping `O` launches `com.tsf.shell/.Home` in `0 ms` without invoking Samsung's `SubHomeActivity`.

---

## Key Files Modified
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/AndroidManifest.xml`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/apps/AppLauncher.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/KeyboardPrefs.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/KeyboardView.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/Layouts.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/OverlayKeyboard.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/nav/NavBar.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/watcher/BankingMode.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/watcher/CoverAccessibility.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/watcher/CoverWatcher.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/watcher/KeepOnCover.kt`
- `/Users/admin/z-flip5-prep/tsf-cover-shell/src-helpers/com/tsf/shell/agent/UniversalCoverProfile.java`
- `/Users/admin/z-flip5-prep/tsf-cover-shell/src-helpers/com/tsf/shell/agent/TsfCoverAccessibilityService.java`
- `/Users/admin/Code/github.com/MEYD-605/oracle-3d-shell/src-helpers/com/tsf/shell/agent/UniversalCoverProfile.java`
- `/Users/admin/Code/github.com/MEYD-605/oracle-3d-shell/src-helpers/com/tsf/shell/agent/TsfCoverAccessibilityService.java`
