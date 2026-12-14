# Handoff: Z Flip 5 Cover Keyboard Audit · Restore Native HoneyBoard · Whisper / OpenWispr Research

📡 **Session**: `35cd8ae7` | `cartographer-oracle`
**Date**: 2026-11-03 14:15 GMT+7
**Context**: `/forward` requested by Bo (`mm-3p6w7dhozjrnbyg3xjchhfr8ur`)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`) | **Human**: Bo (`@khunbo`)
**Model**: `ag/gemini-4-argon-high`

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Report return in Bo's Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) citing this handoff (`2026-11-03_14-15_zflip5-keyboard-native-whisper-research.md`).
2. Follow up on Bo's choice for standalone Whisper / Floating Voice-to-Text on `Z Flip 5` (`OpenWispr` / `FUTO Voice Input` / `whisper-to-input` vs switching `HoneyBoard` Voice Input from `Samsung voice input` to `Google Voice Typing`).

---

## What We Did
- **Z Flip 5 (`SM-F731B`, `192.168.1.197`) Cover Screen Keyboard & Mic Root-Cause Audit**:
  - Audited `OpenCover`'s custom `OverlayKeyboard` (`Photo 1`) vs Samsung's native `HoneyBoard` (`Photo 2`) on the `748×720` cover panel.
  - Identified why `OverlayKeyboard` overlapped the bottom-right camera cutout (`Rect(379, 612, 748, 720)`) and `NavigationBar1` (`Rect(0, 654, 748, 720)`, `Z=35` above `TYPE_APPLICATION_OVERLAY` `Z=34`), and why its `KeyKind.VOICE` button failed on `>=350ms` press (`hold = KeyKind.SPACE` in `Layouts.kt` + cursor drag in `KeyboardView.kt`).
  - Disabled `OpenCover`'s blue `OverlayKeyboard` (`experimental=false`, `enabled=false` in `/data/user/0/dev.opencover/shared_prefs/keyboard.xml`) per Bo's directive (*"คีย์บอร์ดอันนี้ไม่เอาแล้วก็ได้ใช้"*), restoring Samsung's native Thai/English `HoneyBoard` (`Photo 2`, with `|||  🎙️  ∨` at the bottom).
  - Inspected `com.samsung.android.honeyboard/.settings.smarttyping.voiceinput.VoiceInputSettings` and found `Samsung voice input` (`com.samsung.android.bixby.ondevice.thth:asr`) was checked instead of `การพิมพ์ด้วยเสียงของ Google` (`Google Voice Typing`), causing `HoneyVoice` to enter `STATE_LISTENING -> STATE_CANCEL` on the Cover Screen.
- **Whisper / Apple & Android Open-Source Voice Dictation Research (per Bo's query on P'Nat's tool)**:
  - Verified that the `Whisper: Private Offline AI` app in Google Play Store (`฿125.00` by Ava Technologies Global) is a paid commercial wrapper, NOT the open-source tool.
  - Identified the Apple/macOS & Android open-source ecosystem used by P'Nat / devs:
    - **Apple / macOS**: Commercial tools are **Superwhisper**, **Wispr Flow**, and **MacWhisper**; the open-source alternative on macOS is **[VoiceInk](https://github.com/Beingpax/VoiceInk)** (GPL-3.0) + P'Nat's local `whisper.cpp` / Tauri voice bridge (`lab-experiments-distilled.md`).
    - **Android (Free & Open Source)**:
      1. **[OpenWispr](https://github.com/RohitAg13/openWispr)** (MIT) — Wispr Flow-style floating voice dictation supporting both Android (`android/`) and macOS (`macos/`).
      2. **FUTO Voice Input (`org.futo.voiceinput`)** / **[WhisperBoard](https://github.com/david-digitis/WhisperBoard)** / **[whisper-to-input](https://github.com/tyfnacici/whisper-to-input)** / **[voice-keyboard](https://github.com/rustemar/voice-keyboard)** — Free open-source Android Whisper STT keyboards/inputs (on-device `whisper.cpp` or Groq/OpenAI Whisper API).

---

## Pending
- [ ] Switch `HoneyBoard` Voice Input setting (`VoiceInputSettings`) on Z Flip 5 from `Samsung voice input` to `การพิมพ์ด้วยเสียงของ Google` (`Google Voice Typing`) when Bo is not actively using the screen.
- [ ] Install/configure Bo's preferred free open-source Whisper floating mic / voice input on Z Flip 5 (`OpenWispr` / `FUTO Voice Input` / `whisper-to-input`) so he has a 1-tap auto-dictation button without paying `฿125` on Play Store.

## Next Session
- [ ] Report return in Mattermost DM (`mm-3p6w7dhozjrnbyg3xjchhfr8ur`) and deploy the chosen open-source Whisper voice button + `Google Voice Typing` switch on Z Flip 5.

## Key Files
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/KeyboardPrefs.kt`
- `/Users/admin/z-flip5-prep/OpenCover/app/src/main/java/dev/opencover/keyboard/OverlayKeyboard.kt`
- `/Users/admin/Code/github.com/MEYD-605/cartographer-oracle/ψ/focus.md`
