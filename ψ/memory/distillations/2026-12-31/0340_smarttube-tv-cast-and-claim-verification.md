# Nightly Distillation — 06-gemini (maclab)

## Context
Session covered (a) finishing SmartTube setup on an Android TV (Sony BRAVIA): Google account sign-in via TV code flow, enabling phone-to-TV casting, and (b) a research detour on running Linux / Windows-on-ARM / macOS on tablets and foldables, where the assistant's difficulty estimate had to be corrected after reading the project README.

## Lesson 1 — Toggling a setting is not the same as the service being live
SmartTube's `Remote control` and `Show in YouTube cast list (DIAL)` switches were both on, yet the TV was not discoverable: the Lounge session started but DIAL port 8765 was never advertised. A full app close-and-reopen made the TV announce itself. Lesson: after flipping a network-advertisement toggle in an Android TV app, restart the app, then prove the end state with live checks (Lounge log line present, port 8765 listening, TV answering discovery by name, hitting the app endpoint) before reporting success to the user.

## Lesson 2 — Account sign-in on a TV is always a user-held step
An assistant operating a TV over ADB cannot complete a Google login on the user's behalf: verification must happen on the user's own phone/computer. The usable pattern is to open the sign-in screen on the TV, read out the pairing code (or QR / short link), tell the user the code expires and can be re-issued, and pre-warn about the "unverified app" security prompt for unofficial clients. Never imply the login was performed remotely.

## Lesson 3 — Check the primary source before estimating difficulty
After the user pushed back on a "very hard" verdict for installing macOS on a tablet, the project README showed the actual install is one `fastboot boot installer.img` command from any host OS, then an on-device wizard (partition layout choice, download, auto-write), with post-install updates handled on-device. The real friction sits earlier: bootloader unlock (full data wipe), slot/partition decisions, model- and chip-specific patched bootloader/kernel, and future Android updates breaking the setup. Lesson: separate "how hard is the install step" from "how hard are the prerequisites and risks", and verify against the project's own docs instead of inferring from community posts.

## Operational Guards
- Any change described as "done" needs a live re-check of the resulting state, not a re-read of the toggle.
- Distinguish assistant-executable actions from identity-gated ones (logins, 2FA, payments) up front.
- When a user contradicts an estimate, re-verify from the source document and issue an explicit correction.
- Volatile artefacts (pairing codes, session tokens) expire — offer to re-issue rather than assuming the first code still works.
