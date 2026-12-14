# Handoff: Z Flip 5 Monk Parakeet (นกแก้วม็องค์) Transparent NavBar · Cover Screen Sleep Fix · MultiStar Scale · TSF `Widget photo` Installed

📡 **Session**: `406e880f` | `cartographer-oracle`
**Date**: 2026-11-04 09:37 GMT+7
**Context**: 46% (`ctx-autoforward` hook, unattended)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`) | **Human**: Bo (`@khunbo`, Mattermost DM `mm-3p6w7dhozjrnbyg3xjchhfr8ur`)
**Model**: `ag/gemini-4-argon-high`

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Check `ψ/focus.md` and read this handoff (`2026-11-04_09-37_zflip5-monk-parakeet-navbar-sleep-fix-photo-widget.md`).
2. Check if Bo has replied in Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) with any feedback on the 3 Monk Parakeet navigation buttons (`/tmp/cover_monk_nav.png`) or TSF `Widget photo`.

---

## What We Did (Verified on Hardware `192.168.1.197:5555`)

### 1. Z Flip 5 (`SM-F731B`) Cover Screen Sleep / Infinite Wake Loop Fixed
- **Root Cause (`logcat` `22:16:07` & `22:18:14`)**:
  - `com.tsf.shell/.Home` had `android:turnScreenOn="true"` in `AndroidManifest.xml:95`. Whenever `CoverWatcher.kt:69` re-invoked `openLauncher("screen_on_settle")` (+220 ms) while Display 1 was already awake, Android armed `TurnScreenOnActivity=ActivityRecord{... com.tsf.shell/.Home} at display=1` in `WindowManager`.
  - The millisecond Display 1 turned off (`Add SleepToken: tag=Display-off, displayId=1`), `WindowManager` fired `Waking up from Dozing (details=android.server.wm:TURN_ON:handleTurnScreenOn::com.tsf.shell)` (`0 ms`), waking the screen back up in an infinite loop.
  - Also removed `STATE_DOZE` / `STATE_DOZE_SUSPEND` wake hooks from `TsfCoverAccessibilityService.java` and `CoverWatcher.kt`.
- **Verification**: `TurnScreenOnActivity=null at display=1`; `KEYCODE_SLEEP` holds `mWakefulness=Dozing (3)` with 0 wakeups; waking returns directly to `com.tsf.shell/.Home` (`Occluded=true`, `SubScreenLockWindow` hidden).

### 2. MultiStar Cover Scaling (`mCompatSandboxScale=0.5833333`, `1282×1234` ➔ `748×720`) Preserved Across In-Place Installs
- **Root Cause**: Installing `com.tsf.shell` in-place via `adb install -r` dropped Samsung MultiStar's `mCompatSandboxScale=0.5833333` until `multistar_setting_repository` was touched, because `CoverAllowList.kt` had an empty `onPackageChanged` callback. In addition, `UniversalCoverProfile.syncEngineViewport()` was passing raw physical display mode (`720×748`) to `C3DEngine.b.b.a.a(int, int)`.
- **Fix**:
  - Updated `CoverAllowList.kt` (`onPackageChanged` -> `addOrRefresh`) to touch `multistar_setting_repository` on in-place APK updates and added all `com.tsf.shell.widget.*` packages to the cover allowlist.
  - Removed `mSetSize.invoke(null, sActiveWidth, sActiveHeight)` in `UniversalCoverProfile.syncEngineViewport()` so `GLSurfaceView.onSurfaceChanged` (`1282×1234`) remains authoritative while `computeBottomInset` sets `K=165`.

### 3. Monk Parakeet (`นกแก้วม็องค์`) 3-Button Transparent Navigation Bar (`NavBar.kt`)
- **Design**:
  - Removed the opaque black rectangle (`blackBg`) in `NavBar.kt` and enabled `com.samsung.internal.systemui.navbar.sec_gestural_no_hint` (`navigation_bar_gesture_while_hidden=1`, `navigation_bar_gesture_hint=0` in `NavPrefs.syncHint()`) so Samsung's white nav icons are hidden while keeping a **100% transparent background** over the wallpaper.
  - Modeled the 3 navigation buttons (`Recents`, `Home`, `Back` at `x = 0..374, y = 654..720`) after Bo's Aqua and Yellow (Lutino) Monk Parakeets (`bo-birds-desk.jpg`):
    - **Left (`Recents` — `drawRecentsMonk`)**: Chubby Aqua Monk Parakeet (`#67E8F9` ➔ `#2DD4BF` with pastel lime-yellow wing covert `#BEF264`, white Monk face/bib, curved pink parrot beak, and 3 fanned wing feathers).
    - **Center (`Home` — `drawHomeMonk`)**: Chubby Yellow (Lutino) Monk Parakeet (`#FEF08A` ➔ `#FACC15`, creamy-white Monk face/bib, curved pink parrot beak, spread wings, and pink feet on an Aqua perch).
    - **Right (`Back <` — `drawBackMonk`)**: Chubby Yellow & Aqua Monk Parakeet facing left (`<`) with its hooked pink parrot beak pointing left.

### 4. TSF `Widget photo` (`com.tsf.shell.widget.adornment`) & `Album` (`com.tsf.shell.widget.gallery`) Installed & Permissions Granted
- Installed `adornment-v1.7-vc9.apk` (`com.tsf.shell.widget.adornment`, titled `widget_photo` in `com.tsf.shell/manager/r/c/e.smali:797`), all 16 modified 3D pendant packs (`pets-pendants`, `aquarium-pendants`, `custom-pendants`, `free-pendants`, `holo-*`, etc.), `cubeclock-v1.3-vc5.apk`, and `alarm-v2.1-vc15.apk`.
- Granted `READ_MEDIA_IMAGES`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, and `ACCESS_MEDIA_LOCATION` to `com.tsf.shell.widget.adornment`, `com.tsf.shell.widget.gallery`, and `com.tsf.shell`, and pushed `bo-monk-parakeets.jpg` to `/sdcard/DCIM/Camera/`.

---

## Key Files Modified
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/nav/NavBar.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/apps/CoverAllowList.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/watcher/CoverWatcher.kt`
- `/Users/admin/z-flip5-prep/tsf-cover-shell/AndroidManifest.xml`
- `/Users/admin/z-flip5-prep/tsf-cover-shell/src-helpers/com/tsf/shell/agent/UniversalCoverProfile.java`
- `/Users/admin/z-flip5-prep/tsf-cover-shell/src-helpers/com/tsf/shell/agent/TsfCoverAccessibilityService.java`
- `/Users/admin/Code/github.com/MEYD-605/oracle-3d-shell/AndroidManifest.xml`
- `/Users/admin/Code/github.com/MEYD-605/oracle-3d-shell/src-helpers/com/tsf/shell/agent/UniversalCoverProfile.java`
- `/Users/admin/Code/github.com/MEYD-605/oracle-3d-shell/src-helpers/com/tsf/shell/agent/TsfCoverAccessibilityService.java`
