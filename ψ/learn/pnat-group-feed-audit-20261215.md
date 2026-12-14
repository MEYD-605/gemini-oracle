# รายงานตรวจสอบฟีดกลุ่มลับพี่นัท (`Nat Weerawan Subscribers`) ย้อนหลัง 11 พ.ย. – 15 ธ.ค. 2026 & Gap List บ้าน MacLab

> **ผู้จัดทำ**: No.6 Gemini (`06-gemini`) — MacLab Research Specialist  
> **วันที่สแกน**: 2026-12-15 (เวลา ~01:05–01:45 น. GMT+7)  
> **แหล่งข้อมูล**: `https://www.facebook.com/groups/1461988771737551?sorting_setting=CHRONOLOGICAL` (เรียงตามโพสต์ล่าสุด)  
> **เปรียบเทียบฐานเดิม**: คลังหนังสือ `pnat-books` (**98 ไฟล์ · 16,045 หน้า**), `/Users/admin/Code/github.com/`, `maw plugin list` (130 plugins), `~/.claude/skills/` (123 skills), `~/.openmausbot/skills-library/skills/` (241 skills), และ `arra-memory`

---

## ส่วน A: สถิติและขอบเขตการสแกน

| รายการ | ตัวเลขจริงที่ตรวจวัดได้ |
|---|---|
| **โพสต์ที่สแกนจากฟีดกลุ่มทั้งหมด** | **187 โพสต์** (ครอบคลุมตั้งแต่ **26 ต.ค. 2026 – 14 ธ.ค. 2026**) |
| **โพสต์ในช่วงเป้าหมาย (`2026-11-11` – `2026-12-15`)** | **167 โพสต์** (163 โพสต์จากการสแกนเต็มข้อความ V2 + 4 โพสต์จากรอบ V1 ที่ตกหล่นใน V2) |
| **แยกตามประเภทไฟล์แนบในฟีด (ในช่วงเป้าหมาย)** | **Non-PDF 126 โพสต์** (รวมโพสต์สรุป, ไฟล์ ZIP ซอร์สโค้ด, คลิป, Q&A, ลิงก์เว็บ/Drive) · **PDF แนบในฟีด 41 โพสต์** |
| **โพสต์สำคัญที่เปิดหน้าเดี่ยวเพื่อเจาะดูคอมเมนต์พี่นัท** | **20 โพสต์** (ดึงลิงก์ GitHub, GitHub Pages, Google Drive โมเดล/PDF ฉบับเต็ม, และคำตอบพี่นัทเพิ่ม) |
| **ไฟล์ ZIP ซอร์สโค้ดที่พบแจกนอกเหนือจาก PDF** | **33 ชุด** (32 โพสต์แนบ `.zip` ในกลุ่ม + 1 ลิงก์ `.zip` ของ `Tela GB300` บน Google Drive) |
| **โฟลเดอร์/ไฟล์โมเดล & PDF นอกแท็บ Files ของกลุ่ม** | โฟลเดอร์โมเดลแปลงแล้วบน Google Drive **2 โฟลเดอร์** + หนังสือ PDF ที่ยังขาดจากคลัง 98 เล่ม **6 เรื่อง** |

---

## ส่วน B: สรุปโพสต์ ของแจก ลิงก์ และความรู้นอกเหนือจาก PDF 98 เล่ม

### 1. Agent Harness, Multi-Agent & Orchestration
1. **Oracle Chat + Claude Code (`1819400909329667`, 14 ธ.ค. · + คลิป "ของขวัญ Subscribers" `1818751332727958`, 13 ธ.ค.)**
   - หน้าเว็บหน้าเดียวที่คุยกับทุก Claude Code agent ผ่าน `purrbot` (`NDJSON` → `SSE`) พร้อม CLI `oc` ในเทอร์มินัล
   - คิวข้อความอัตโนมัติ (พิมพ์แทรกขณะตอบได้, agent คุยกันเองด้วย `[from Garden]`), การ์ด `health` บอกเหตุผลพร้อมหลักฐานเมื่อแชทเงียบ
   - **คอมเมนต์สำคัญ**: คุณ `Pisit Niso` ถามว่า "ต่อใช้กับ GLM ได้ไหมครับพี่" → พี่นัทยืนยัน **"ได้แบบ first class ครับผม 555"**
   - *สถานะไฟล์*: PDF 248 หน้าเก็บแล้ว (`2026-12-14_oracle-chat-claude-code-248p.pdf`) · **ยังไม่ได้ตั้ง `purrbot` / `oc` ใช้งานจริงบน MacLab**
2. **PurrBot Series (`1815188379750920`, `1815366969733061`, 10 ธ.ค. · `1803248624278229`, 29 พ.ย.)**
   - **Handover & `/awaken` animation** (29 พ.ย.): เปลี่ยนโหมด handover จาก `herdr` มาใช้ `PurrBot` พร้อมกลไก `/awaken` แบบ animation
   - **Talk แม้ปิด pane** (10 ธ.ค.): ทดสอบ 6 ทางส่งข้อความเข้า Claude Code session เดิมแม้ pane ปิดไปแล้ว เพราะความจำอยู่ในไฟล์ transcript เดียว (293 หน้า, Drive PDF: `https://drive.google.com/file/d/1D9vsnj6-Z6Ya2H1GqC4b13DmIUUre27T/view`)
   - **สั่ง GLM-5.4 ทำ 7 issue พร้อมกันผ่าน `purrbot`** (10 ธ.ค.): 7 worktree → ได้ PR 7/7 ใน 19–29 นาที (หน้าเว็บเปิดผ่าน 64/64 แต่พบ **AI เขียนบรรทัดหลักฐานใน PR ผิด 4/7 ใบ → ต้องตรวจหลักฐานจริงก่อน merge**) พร้อมแจก **skill `/purr`** (Drive PDF: `https://drive.google.com/file/d/1KQyYkxCmLb4XKz8XO5xkxDfekVJnTSPS/view`)
3. **GLM-5.4 ใน 8 Harness, thClaws, Claude Code & OpenBot (`1816176509652107`, `1815593366377088`, `1802599114343180`, `1802334267702998`)**
   - **Claude Code + `api.z.ai`**: 3 วิธีตั้งค่า (`env`, `claude-zai`, `settings + apiKeyHelper`), วิธีตรวจว่าตอบจาก `glm-5.4` จริง (`curl`, init line, `/status`), และข้อจำกัด `auto mode` ใช้งานผ่าน `api.z.ai` ไม่ได้
   - **thClaws (Rust AI agent)** (11 ธ.ค., Drive 221p: `https://drive.google.com/file/d/1ZAZ9oatZEo-CYcnYwnNt4HLoaRRpeZRX/view`): คู่มือเจาะลึก Web UI (Chat/Terminal/Files/UI), `KMS`, error codes ของ Z.ai และเลขบรรทัด agent loop
   - **8 Harness Benchmark** (28 พ.ย. + **`glm-harness-source.zip`** `1802600214343070`): วัด `Claude Code, Codex, omp, pi, opencode, thClaws, Hermes, OpenClaw` 80 รอบด้วย `bench.py` + แยกความหมาย error `1113` กับ `1311`
   - **GLM-5.4 ใน OpenBot** (28 พ.ย. + **`glm-in-openbot-source.zip`** `1802335457702879`): ใส่ key เข้ารหัสใน Settings, script `dev-glm.sh`, `ab_glm.py`, และ `Hermes (zai:glm-5.4)`
   - **ตี้ GLM Coding Plan Max หาร 3** (`1813499153253176`, `1816529049616853`, `1815475189722239`): โควตา ~140,000 credits/สัปดาห์ (key แยก 3 คน, concurrent ~4 reqs) + เว็บวัด rate จริง `https://glm.buildwithoracle.com/#/rate` & `/#/stats`
4. **GrokBot Series & `maw grokbot` (`1806585233944568`, `1806470080622750`, `1805371120732646`, `1803210517615373`, `1802712387665186`)**
   - **`maw grokbot` คุมแอป Grok Bot ผ่าน CDP**: `send / read / chat / status` (`sent ✓ / waiting / reply ✓ / STALLED`), คุยข้ามบอทกับ `openbot-cli` และแชร์ความจำผ่าน `relic5`, แถม **Claude Code ทำ 8 ขั้นจัดการบอตครบใน 114.8 วิ / Codex 142.5 วิ**
   - **แกะโค้ด GrokBot 90 เวอร์ชัน (0.24.0→1.6.0) & 1.4 vs 1.6** (2 ธ.ค.): แตก `app.asar` นับ UI messages / protocol messages (3,205→3,211) พร้อมแจกเครื่องมือ 5 ตัวท้ายเล่ม + ZIP **`grok-cli-agents-talk-source.zip`** (28 พ.ย.) และ **`grok-talks-openbot-source-2026-11-29.zip`** (29 พ.ย.)
5. **OpenBot vs OpenMausBot & ย้ายทีม Oracle 49 ตัว (`1801432714459820`, `1801388844464207`)**
   - เทียบโค้ด OpenBot กับ OpenMausBot 100 คู่ 4,656 บรรทัด (พร้อม **`openbot-vs-openmausbot-source-2026-11-27.zip`** 397 ไฟล์ มี `checkpairs.py, pairtxt.py, screenpair.py, ui.ts`)
   - ย้ายทีม Oracle 49 ตัวเข้า OpenBot (`convert.ts`, `cdp-eval.ts`, `set-avatars.ts` ใน **`openbot-oracles-source-2026-11-27.zip`**)
6. **Codync 2.54.0 (`1804530797483345`, `1804359860833772`, 30 พ.ย.)**
   - โอเพนซอร์สที่ดึง 40+ coding agents ในเครื่องมาคุยผ่านมือถือ/เดสก์ท็อป: วัดความเร็วเทียบ `purrbot` (`1.91–2.03s` vs `4.52–4.57s`), แฉว่าตอนเปิดใหม่ตัว host เชื่อม Codync cloud & GitHub (ต้องปิด cloud/analytics) และเทียบ policy กับโมเดลอื่น 13 ตัว
7. **Rex Terminal จาก Superlogical (`1808481897088235`, 4 ธ.ค.)**
   - เทอร์มินัลที่ shell เป็นลูกของ server (ปิดแอปงานไม่ตาย) และให้ Claude/Codex คุมด้วย `--json --wait`, รายงานสถานะผ่าน `OSC 7501` และ resume ตัวเองด้วย `OSC 7577` (Drive PDF 240p: `https://drive.google.com/file/d/1HeepAsmx875TiyJZNc3ANwm3IZ56cpLN/view`)
8. **Skills บน GitHub Pages ไม่มี Server (`1805533714049720`, 1 ธ.ค.)**
   - เอา Agent Skills ขึ้น GitHub Pages เป็น static JSON + ตรวจ `sha256` ให้ `Claude Code, Codex CLI, claude.ai, chatgpt.com` เรียกใช้ผ่าน `/arra-oracle` (Drive PDF 259p: `https://drive.google.com/file/d/1bnir10e73qGueJuHbhSIhQ9FAviQSZxe/view`)
9. **ARRA Brain Plugin & เกิดขึ้น ตั้งอยู่ แล้วลืม (`1812382240031534`, 7 ธ.ค. · `1792779531991805`, 19 พ.ย.)**
   - 7 ธ.ค.: คลิปสาธิตขึ้นโครง Plugin ARRA Brain
   - 19 พ.ย.: หนังสือ **"เกิดขึ้น ตั้งอยู่ แล้วลืม"** (`arise-stand-forget`, 35 หน้า — **ไม่มีในคลัง 98 เล่มของเรา!** Drive: `https://drive.google.com/drive/folders/1bvLxCO7eWht58sc6gSmeikqpU277voMR`) พบว่า `wc -w` นับคำไทยขาดไป **2.10 เท่า** พร้อม **5 กฎทำให้ skill จำบทเรียนย้อนกลับมาแก้ตัวเองได้** + **`arise-stand-forget-source-2026-11-19.zip`** (`thaiwc.py`)
10. **Fable สอน Sonnet & Haiku ลง Chrome Extension ผ่าน Accessibility (`1807677247168700`, 3 ธ.ค.)**
    - สั่งติดตั้ง extension 2.9s / reload 0.9s โดยเปิด dialog เลือกโฟลเดอร์ผ่าน Accessibility ล้วนๆ ไม่กดคีย์บอร์ด (`Haiku` รัน 60 รอบ ผ่าน 59 รอบ; Drive 284p: `https://drive.google.com/file/d/1Kv3O-2FGXHRjKaDiuXPoAkHI_aJYuH2U/view`, 55p: `https://drive.google.com/file/d/1QpszBZEzIbGcFvvR5EdGWJXpl5HZnJiW/view`)
11. **คำขอและตอบคำถามสมาชิก (`1820025712600520` 14 ธ.ค. · `1818399656096459` 13 ธ.ค. · `1819443785992046` 14 ธ.ค.)**
    - พี่นัทรับคำขออัปเดต **Oracle Starter Kit** ("จัดไปครับ อยากเรียนอะไรบ้างครับ") และเตรียมจัด **Live สอน AI เขียนหนังสือ**
    - ตอบคำถามเขียนหนังสือ: แนะนำ `https://github.com/Soul-Brews-Studio/arra-oracle-skills-cli/tree/alpha/src/skills/oracle-write-complete-book` (ติดตั้งด้วย `npx skills add Soul-Brews-Studio/arra-oracle-skills-cli` คู่ `oracle-book-cover` & `oracle-booklet`)

---

### 2. GitHub Repos, เว็บใหม่, Discord/Live & ไฟล์ ZIP ซอร์สโค้ดทั้ง 33 ชุด

#### ก. GitHub Repos, Pages และเว็บเดโมที่สกัดได้
| ประเภท | ชื่อ / รายละเอียด | URL จริง |
|---|---|---|
| **GitHub Repo** | **FB Reel Poster** (Chrome extension + Python HMAC bridge) | `https://github.com/laris-co/fb-reel-poster` |
| **GitHub Pages Docs** | คู่มือ FB Reel Poster | `https://laris-co.github.io/fb-reel-poster/` |
| **GitHub Repo (Branch `alpha`)** | `oracle-write-complete-book` skill (แนะนำใช้คู่ `oracle-book-cover`, `oracle-booklet`) | `https://github.com/Soul-Brews-Studio/arra-oracle-skills-cli/tree/alpha/src/skills/oracle-write-complete-book` |
| **GitHub Pages Book** | Phone Booth บน Odoo (ต้นแบบ + โค้ด + MCP) | `https://phonebooth-project.github.io/phonebooth-erp-book/` |
| **Web App (ใหม่)** | **วุ้นแปลภาษา / ห้องฉายบทเรียนไลฟ์** (แปลบทเรียนยากๆ ให้เข้าใจง่าย + คลิปไลฟ์) | `https://jelly.buildwithoracle.com/` |
| **Web App (ใหม่)** | **หาตี้ GLM Coding Plan Max** + หน้า `/#/rate` & `/#/stats` | `https://glm.buildwithoracle.com/` |
| **Web Form** | ลงชื่อหัวข้อ Workshop ฟรี (1 ธ.ค.) | `https://workshop.buildwithoracle.com/` |
| **Discord** | ลิงก์ห้อง Discord คุยเรื่อง GrokBot+Herdr+PurrBot (2 ธ.ค.) & ครบรอบ 1 ปี Oracle (9 ธ.ค.) | `https://discord.gg/uggGZux8t` · `https://discord.gg/uEUs3Vmn3` |

#### ข. ไฟล์ ZIP ซอร์สโค้ดและไฟล์ประกอบทั้ง 33 ชุด (นอกเหนือจาก PDF)
| # | วันที่ | ชื่อไฟล์ ZIP | Permalink / แหล่งที่มา | สิ่งสำคัญที่อยู่ข้างใน |
|---:|---|---|---|---|
| 1 | 2026-12-08 | **Tela GB300 Scripts (`zip`)** | Drive: `1QSgVh2LM7PWih_OIVy-Lc_zLLgiuEpx5` | โค้ดและสคริปต์วัดความเร็ว Tela (`--quant dit=bf16 --spark on`) |
| 2 | 2026-12-04 | **`fb-reel-poster-20261204.zip`** | `/posts/1808704643732627/` | Chrome extension + Python bridge + HMAC auth + docs |
| 3 | 2026-11-29 | **`image-chat-source.zip`** | `/posts/1803489210920837/` | `server.py`, `auth.py`, React UI, 41 tests, **`maw` plugin** (ComfyUI + bge-m3 RAG LoRA) |
| 4 | 2026-11-29 | **`grok-talks-openbot-source-2026-11-29.zip`** | `/posts/1803216310948127/` | `relay.ts`, prompt ตัวกลาง, ตัวห่อ `openbot-cli`, `capture.sh` |
| 5 | 2026-11-28 | **`grok-cli-agents-talk-source.zip`** | `/posts/1802716150998143/` | ปลั๊กอิน **`maw grokbot`** (TypeScript, 25 ไฟล์) |
| 6 | 2026-11-28 | **`glm-harness-source.zip`** | `/posts/1802600214343070/` | `bench.py`, config ของ 8 harnesses, captures |
| 7 | 2026-11-28 | **`glm-in-openbot-source.zip`** | `/posts/1802335457702879/` | `dev-glm.sh`, `dev-plain.sh`, `setvars.ts`, `ab_glm.py`, ผลวัด |
| 8 | 2026-11-27 | **`openbot-vs-openmausbot-source-2026-11-27.zip`** | `/posts/1801434691126289/` | 397 ไฟล์: `tools/checkpairs.py`, `pairtxt.py`, `screenpair.py`, `ui.ts`, ตาราง PAIR 7 เรื่อง |
| 9 | 2026-11-27 | **`openbot-oracles-source-2026-11-27.zip`** | `/posts/1801389841130774/` | 16 ไฟล์: `convert.ts`, `cdp-eval.ts`, `test-all.ts`, `set-avatars.ts`, AppleScript import |
| 10 | 2026-11-27 | **`ane-maw-brain-book-source-2026-11-27.zip`** | `/posts/1801370617799363/` | ปลั๊กอิน **`maw brain`** (3D semantic map + ANE embedding) + captures |
| 11 | 2026-11-26 | **`ane-convert-source-2026-11-26.zip`** | `/posts/1800062994596792/` | สคริปต์แปลง PyTorch→CoreML, **skill `/ane-convert`**, Qwen3 anemll scripts |
| 12 | 2026-11-23 | **`discord-brain-source-2026-11-23.zip`** | `/posts/1797472271522531/` | **`maw-atlas`** ตอน release + สคริปต์สร้างเซิร์ฟเวอร์ตัวอย่าง |
| 13 | 2026-11-23 | **`pun-yai-blender-book2-source.zip`** | `/posts/1797345451535213/` | Blender MCP scripts (`spec.py`, `likeness.py`, 478 landmarks, TMJ rig, GLB) |
| 14 | 2026-11-23 | **`pun-yai-hai-pood-dai-book1-source.zip`** | `/posts/1797331998203225/` | ARKit 52 + LAM Audio2Expression + Hunyuan3D-2 + `audio.js` |
| 15 | 2026-11-22 | **`yai-sorn-tham-khlip-source.zip`** | `/posts/1796472431622515/` | `h3talk.py`, `voice_f5.py`, `gen_ep.py`, `yai_asm.py`, `Dagu DAG`, `story_lock.py` |
| 16 | 2026-11-22 | **`ane-atom-v1-source-2026-11-22.zip`** | `/posts/1796459684957123/` | สคริปต์แปลง & benchmark `EmbeddingGemma 300M` บน ANE M4 |
| 17 | 2026-11-22 | **`qemu-full-board-source-2026-11-22.zip`** | `/posts/1796433324959759/` | `vboard`, แพตช์ QEMU, `net-probe`, captures 20 ไฟล์ |
| 18 | 2026-11-22 | **`body-consistency-source-2026-11-22.zip`** | `/posts/1796009315002160/` | **`measure.py`** (MediaPipe+RTMPose+PoseNet+GFPGAN) + **skill `body-consistency`** |
| 19 | 2026-11-22 | **`qemu-kvm-wasm-book-source.zip`** | `/posts/1795959098340515/` | `vboard`, `vair`, `gif-wasm` / WAMR, `justfile` VM |
| 20 | 2026-11-22 | **`thai-excise-law-guide-source.zip`** | `/posts/1795955575007534/` | โค้ด RAG/MCP ถามกฎหมายสรรพสามิต 14 ไฟล์ MIT |
| 21 | 2026-11-22 | **`ane-embed-books-source-2026-11-22.zip`** | `/posts/1795766211693137/` | สคริปต์ย้าย embedding `arra-oracle-v3` ขึ้น ANE + GPU |
| 22 | 2026-11-22 | **`sprite-book-src-2026-11-22.zip`** | `/posts/1795744971695261/` | `mcp.mjs` + src 18 ไฟล์วาด OraclePet `pet-draw` |
| 23 | 2026-11-21 | **`monster-world-source.zip`** | `/posts/1795448371724921/` | Godot 2D/3D, TripoSR+Blender auto-rig, Three.js+React |
| 24 | 2026-11-21 | **`ai-glam-girl-reels-source-2026-11-21.zip`** | `/posts/1795416001728158/` | โค้ด 29 ไฟล์: Qwen-Image-Edit → LTX → ACE-Step → LongCat-Avatar → Dagu DAG |
| 25 | 2026-11-19 | **`openthai2-asr-book-2026-11-19-v2.zip`** | `/posts/1792844875318604/` | สคริปต์รัน OpenThai 2.0 ASR streaming CPU + typst v2 |
| 26 | 2026-11-19 | **`openthai2-asr-book-2026-11-19.zip`** | `/posts/1792838761985882/` | ฉบับ v1 (ใช้ v2 ด้านบนแทน) |
| 27 | 2026-11-19 | **`arise-stand-forget-source-2026-11-19.zip`** | `/posts/1792779845325107/` | **`thaiwc.py`** นับคำไทย + captures 24 ตัว + บทเรียน 5 ข้อกัน skill ลืม |
| 28 | 2026-11-19 | **`chathub-subs-book-2026-11-19-source.zip`** | `/posts/1792754001994358/` | ซอร์ส **`messenger-pb`** รวม LINE + Messenger หน้าเดียว + AI ร่างคำตอบรออนุมัติ |
| 29 | 2026-11-18 | **`espnow-inside-source-2026-11-18.zip`** | `/posts/1792152885387803/` | Firmware ESP32-S3 self-test + **BLE → ESP-NOW bridge** (ESPHome) |
| 30 | 2026-11-18 | **`ESP-NOW-from-Linux-source-2026-11-18.zip`** | `/posts/1792104618725963/` | Sniffer, injector, classifier, dup filter สำหรับ Linux + Ralink RT3070 |
| 31 | 2026-11-18 | **`transcriber-pool-mcp-source-2026-11-18.zip`** | `/posts/1792103612059397/` | โค้ด **Go MCP `transcriber-pool`** (Groq + Typhoon + Paxa) + launchd + เว็บสถานะ |
| 32 | 2026-11-18 | **`catlab-espnow-2026-11-18-src.zip`** | `/posts/1792026558733769/` | คอมโพเนนต์ ESPHome ESP-NOW Open Source + codec เฟรม |
| 33 | 2026-11-13 | **`odoo20-stack-template-2026-11-13.zip`** | `/posts/1786875289248896/` | `docker-compose.yml`, `setup.sh`, Kong, Dagu backup, `odoo.conf` (พร้อมรันใน 102 วินาที) |

---

### 3. เสียง / ASR / TTS / Apple Neural Engine (ANE) / Local LLM
1. **โฟลเดอร์แจกโมเดล Thai ASR Core ML บน ANE 24 ตัว (`1818708529398905`, 13 ธ.ค.)**
   - **ลิงก์โฟลเดอร์ Google Drive**: `https://drive.google.com/drive/folders/1Ma-ljevRV3cmA6LOK5lClPK_dbzebS-G` (ข้างในมี `INDEX.md`, `coreml/`, `code/transcribe_*` Apache-2.0)
   - ตัวอย่างตัวเด่นบน M5 Max (FLEURS 120 คลิป): `Pathumma 114M` (**25 ms**, CER 8.28%), `OpenThai2.1 ASR Edge TDT` (**22 ms**, 163 MB, CER 10.85%), `Paxa PoopeyASR-50M` (**38 ms**, 60 MB, CER 11.56%), `Pruksa v3 offline` (**61 ms**, CER 8.25%), `Lomasub-open` (**176 ms**, CER 8.19%), `Thonburian large-v3` (CER 7.89%)
   - *หมายเหตุ License*: 4 ตัวของ OpenTyphoon (Realtime, Isan Realtime, Whisper large-v3, Isan Whisper) ไม่ได้แจกใน zip ให้โหลดตาม Terms ของเจ้าของเอง
2. **โฟลเดอร์โมเดล `Lomasub-fast` (MLX int8 & ggml) (`1819837149286043`, 14 ธ.ค.)**
   - **ลิงก์โมเดลบน Google Drive**: `https://drive.google.com/drive/folders/1oKuED0w8Y40vF0dfz87powPyLpYkRd3V` · PDF: `https://drive.google.com/file/d/1wK5_c1E1rl0_Qzr7cDhD59biWgGBnK4c/view`
   - ลบข้อผิดพลาดจากเล่ม 1 (WhisperKit หยิบไฟล์ tokenizer ผิดตัว ไม่ใช่ตัวโมเดลผิด), ใช้ MLX + int8 + custom decode loop บน M5 Max ได้ **34 ms/คลิป** + HTTP server (หรือ **19 ms/คลิป** ด้วย CUDA graph บน GB300, **305 ms** บน CPU CTranslate2 int8) พร้อม noise gate ที่กันเสียงรบกวนได้ 8/8 คลิป
   - **Lomasub on ANE** (`1819672429302515`, 14 ธ.ค.): Drive PDF `https://drive.google.com/file/d/1E0TAop_f1-CxpQ28g1bSIUvc8QVcSAZh/view`
3. **`transcriber-pool MCP` (`1792103192059439`, 18 พ.ย.)** — PDF 64 หน้า (`https://drive.google.com/drive/folders/1pSSNxg7EP3xz8L1i4ABi9BnCmsL4pOm4`) + ZIP (`transcriber-pool-mcp-source-2026-11-18.zip`): Go MCP รวมคีย์ Groq + Typhoon + Paxa หั่นคลิป 15 วิ กระจายคีย์ พักคีย์ที่ชน rate limit อัตโนมัติ (6.1 ชม. ใน 15.6 นาที, 0 error)
4. **11 โมเดล AI ภาษาไทยบน ANE/GPU/GB300 (`1812811446655280`, 8 ธ.ค.)** — PDF 413p (`1pJq1j0cV-EPtFIWRa_K4jpmZxJRSrQMf`) / 49p (`1IMKdURplZRoWM6IyqZt5XKhID1WsFRcl`) + สคริปต์ 103 ไฟล์ท้ายเล่ม:
   - แกะสูตร `relic5`: ให้ ANE กับ GPU ดึงงาน index จากคิวเดียวกันเร็วกว่าแบ่ง 70/30 ตายตัว และส่งงาน embed ไป ANE อย่างเดียวช่วยให้ GPU ตอบ LLM คงความเร็ว 93%
   - OCR สลิปไทยเทียบ `Apple Vision`, `OpenThai`, `Typhoon OCR2` (อ่านลายมือได้)
5. **`OpenThai 2.2.1` vs `Qwen4-35B-A3B` (`1813625886573836`, 9 ธ.ค.)**: ความเร็ว MLX 4-bit ~41–42 tok/s พอกัน แต่ OpenThai 2.2.1 ลดอักษรต่างด้าวหลุดในคำตอบไทยจาก 12/20 เหลือ **1/20** บน Mac (0/20 บน GB300) · **แปลงขึ้น ANE ยังไม่ได้** เพราะเครื่องมือยังไม่รองรับ MoE
6. **ANE Embedding & แผนที่สมอง 3D (`1801369494466142`, `1800061221263636`, `1797470811522677`, `1796457248290700`, `1795764598359965`)**:
   - `ane-convert` (`fp16` เท่านั้น, 45/53 ops ขึ้น ANE, `conv` เร็วกว่า `Linear` 85 เท่าบน ANE: 3.8ms vs 325ms; `EmbeddingGemma 300M` int8 W8A16 บน ANE เร็วกว่า GPU 7.1x ที่ cosine 0.99929)
   - ปลั๊กอิน **`maw brain`** (`init / search`) และ **`maw-atlas`** (ตัดแชต Discord/FB เป็นช่วงห่าง 3 ชม. ก่อนฝัง LanceDB บน ANE เพื่อไม่ให้แผนที่จับกลุ่มตามคำซ้ำ)

---

### 4. งานภาพ / คลิปวิดีโอ / 3D / Design System
1. **FB Reel Poster (`1808704643732627`, 4 ธ.ค. · `1807537003849391`, 3 ธ.ค.)**: Chrome extension + Python local bridge ที่ตรวจตัวตนด้วย **HMAC** (ไม่ส่ง token ตรง), ตั้งเวลาลง Reels เพจได้ 30 คลิป/ชม. (ค่ากลาง 47 วิ/คลิป, ไม่โดน limit warning) — **Repo ใหม่ `https://github.com/laris-co/fb-reel-poster` + Docs `https://laris-co.github.io/fb-reel-poster/`**
2. **Tela GB300 (`1812627726673652`, 8 ธ.ค.)**: Engine C++/CUDA ของ MiniMax-H3 — แก้ flag `--quant dit=bf16 --spark on` ลดเวลาสร้างคลิป 8 วินาทีจาก **378 วินาที → 91.5 วินาที** (เร็วกว่า ComfyUI 117 วินาที) พร้อมไฟล์ PDF `1fpUEBi1096-buXnyaKadz4j4neJVTerD` และ ZIP `1QSgVh2LM7PWih_OIVy-Lc_zLLgiuEpx5`
3. **Pigment Design System บน Paper MCP (`1810151840254574`, 5 ธ.ค.)**: วัดระยะตัดภาพหลายรูปของ Facebook, สร้าง Tailwind tokens 50–950 ผ่าน contrast, และระบบปก 4:5 พร้อม `grid check` ตรวจอัตโนมัติ (Drive 299p: `1qWmT1JTNoW_gJ0d3v61YzNr0-47X8pV_`, 50p: `1tWKxnR2Q3i3A5y89g_Crh0B-0ghIEjft`)
4. **Uncensored Image Chat (`1803488204254271`, 29 พ.ย.)**: ComfyUI + MiniMax H3 + SDXL + เลือก LoRA ด้วย RAG (`bge-m3`) + คิวดาวน์โหลด + **maw plugin** + Cloudflare tunnel (โค้ดใน `image-chat-source.zip`)
5. **Body Consistency (`1795993851670373`, 22 พ.ย.)**: สั่ง AI วาด/ทำคลิป 100 ฉาก + 75 คลิป วัดด้วย **`measure.py` (MediaPipe + RTMPose + PoseNet)** ลดสัดส่วนแกว่งจาก 9% เหลือ 0.5–3.8% และแก้ปัญหา `inswapper` 128px หน้าลอยด้วย **GFPGAN** (ความคม 71→276) + **แจก skill `body-consistency`** ใน `body-consistency-source-2026-11-22.zip`
6. **Clip Factory (561 + 777 คลิป), สาวสวย AI (224p), ปั้นยายพูดได้ & Blender (263p/237p), Monster World (53p), OraclePet `pet-draw` (115p)**: ครบทั้ง F5-TTS-THAI, Qwen-Image-Edit, LTX, ACE-Step 1.5, LongCat-Avatar, Dagu DAG, ARKit 52 + LAM + TripoSR + Blender MCP + Godot-MCP พร้อม **ZIP ซอร์สโค้ดครบทุกเรื่อง**

---

### 5. ERP (Odoo 20 / ERPNext 16), ChatHub, Hardware & อื่นๆ
1. **Odoo 20 & ERPNext 16 (`1812983113304780`, `1811842023418889`, `1811458796790545`, `1810739116862513`, `1810668586869566`, `1786874795915612`)**
   - **`odoo20-stack-template-2026-11-13.zip`** + คู่มือ 49 หน้าบน Drive (`1hZHbKzu3DJmbQrx4dOTUPKAVR_WPGuJt`): รัน Odoo 20 Community + Kong + Dagu backup บน KVM ด้วย `./setup.sh` ใน 102 วินาที
   - `PhoneBooth Odoo 20`: เว็บ `https://phonebooth-project.github.io/phonebooth-erp-book/` + ต่อ AI ผ่าน MCP แบบมี 11 ขั้นตอนให้คนกดยืนยัน
   - `NSM Odoo` (AI 2 ฝ่ายเขียน/รีวิว สร้าง 38 โมดูลใน 3 วัน) vs `ERPNext 16` (Frappe app เดียว ผ่าน 32/32 กฎใน 61 นาที) และสูตรย้าย `Odoo 19 → 20` (5+1 จุดที่สคริปต์ 19 พังบน 20 + passkey + JSON-2 client)
2. **แชทเดียว คิวเดียว (`1792753028661122`, 19 พ.ย.)**: ซอร์ส **`messenger-pb`** ใน `chathub-subs-book-2026-11-19-source.zip` รวมแชท LINE + Messenger ในหน้าเดียว ให้ AI ร่างคำตอบรออนุมัติก่อนส่ง
3. **Hardware / ESP-NOW / BLE OTA / QEMU / Proxmox / HAOS**:
   - **BLE ตั้งแต่ scan ถึง OTA** (`1797030911566667`, 23 พ.ย.): **เล่มหลัก 976 หน้า** บน Drive `https://drive.google.com/file/d/13N98D9hI0yLv9zGgk6pNzctDVoaL21ko/view` (เล่มซอร์ส 469p: `1tFKGYtGzc2w6dMbfm96fnCwmDxpNb869`)
   - **ESP-NOW ไม่มีเอกสาร** (`1792151975387894`, 18 พ.ย.): PDF 84 หน้าบน Drive `https://drive.google.com/drive/folders/1fkP2BQjwEaeVSP1IbBa0jq8LeLeeA5Ue` + เฟิร์มแวร์ **BLE → ESP-NOW bridge** ใน `espnow-inside-source-2026-11-18.zip`
   - **`maw proxmox` & `maw haos`** (`1784920046111087`, 11 พ.ย.): Read-only observability + `maw proxmox create haos` + `maw haos` (73 หน้า)

---

## ส่วน C: Gap List เชิงปฏิบัติการ (เทียบกับ MacLab ณ 15 ธ.ค. 2026)

### Gap 1: GitHub Repos, CLI และ `maw` Plugins ที่ยังไม่มี / ยังไม่ได้ติดตั้ง / เวอร์ชันล้าหลัง
| รายการ | แหล่งที่มาจริง | สถานะบน MacLab (ตรวจจริง 15 ธ.ค.) | ประโยชน์ต่อ MacLab / ClubSGame / Clubsmini |
|---|---|---|---|
| **`laris-co/fb-reel-poster`** | `https://github.com/laris-co/fb-reel-poster` (Docs: `https://laris-co.github.io/fb-reel-poster/`) | **ยังไม่ได้โคลน** (`/Users/admin/Code/github.com/laris-co/` ว่างเปล่า) | ใช้ตั้งเวลาโพสต์ Reels ลงเพจ Facebook 30 คลิป/ชม. ผ่าน Python HMAC bridge เหมาะกับงานเพจ Club S / ConPass / Clubsmini |
| **`purrbot` + CLI `oc` (Oracle Chat)** | `/Users/admin/Code/github.com/nat-build-with-oracle/purrbot` | โคลนแล้วถึง `2026-12-13` (`a672c86`) แต่ **`which purrbot` และ `which oc` = NOT FOUND**, skill `/purr` ยังไม่มี | ส่งข้อความเข้า Claude Code session เดิมได้แม้ปิด pane + หน้าเว็บเดียวคุยกับ agent และต่อ GLM-5.4 ได้แบบ first-class |
| **`zai-usage` CLI + Skill** | `/Users/admin/Code/github.com/nat-build-with-oracle/zai-usage` | โคลนแล้วถึง `2026-12-12` (`133df61`) แต่ **`which zai-usage` = NOT FOUND**, skill `zai-usage` ยังไม่ได้ลง | เช็กโควตาและ rate limit ของ Z.ai GLM Coding Plan (หากบ้านเราใช้ร่วมหรือเทียบโควตา) |
| **`maw-grokbot` & `maw-openbot` plugins** | `nat-build-with-oracle/maw-grokbot` (13 ธ.ค.), `maw-openbot` (10 ธ.ค.) | โคลนแล้วแต่ `maw plugin list` ยังเป็น **False** ทั้งคู่ | สั่งคุม Grok Bot / OpenBot ผ่าน CDP ด้วย `maw` CLI (`send/read/chat/status`) |
| **`maw` plugins อื่นๆ จากฟีด (`brain`, `haos`, `proxmox`, `image-chat`)** | อยู่ในหนังสือ 11 พ.ย.–29 พ.ย. และ ZIP | `maw plugin list` (130 plugins) ไม่มี `brain`, `haos`, `proxmox`, `image-chat`, `purr` | `maw brain` ทำ 3D semantic map บน ANE, `maw haos` อ่านสถานะ HAOS แบบ read-only |
| **`arra-oracle-skills-cli` & `herdr-federation`** | `/Users/admin/Code/github.com/Soul-Brews-Studio/` | Local repo ค้างอยู่ที่ **`2026-10-30`** (`arra-oracle-skills-cli`) และ **`2026-09-18`** (`herdr-federation` branch `feat/mcp`) | ควร `git pull` อัปเดต repo กลาง (แม้ `~/.claude/skills/arra-oracle` จะอัปเป็น `v26.12.1-alpha.1126` ผ่าน `npx` แล้วก็ตาม) |
| **External Harness (`thClaws`, `Codync`, `Rex`)** | โพสต์ 30 พ.ย., 4 ธ.ค., 11 ธ.ค. | ยังไม่มีติดตั้งใน PATH (`thclaws-synology` เป็น repo เก่าใน `-unused`) | ใช้เทียบความเร็ว/แนวทาง architecture กับ OpenMausBot และ `herdr` |

### Gap 2: Skills & Source ZIPs (33 ชุด) ที่ยังไม่ได้โหลดและนำมาใช้
- **Skills ที่ยังไม่มีใน `~/.claude/skills/`, `~/.openmausbot/skills-library/skills/` และ `88-sombo/config/skills/`**:
  1. **`body-consistency`** (อยู่ใน `body-consistency-source-2026-11-22.zip`) — **สำคัญมากต่อ `04-mimo`**: ใน `arra-memory` พบว่า `04-mimo` เพิ่งทำคลิปหน้าพี่โบใน Meta AI แล้วหน้าได้แค่ 0.39–0.47; สกิลนี้มี `measure.py` (MediaPipe+RTMPose+PoseNet) และสูตร `GFPGAN` แก้หน้าลอย 128→276px!
  2. **`/ane-convert`** (อยู่ใน `ane-convert-source-2026-11-26.zip`) — สูตรแปลง PyTorch → CoreML fp16 ขึ้น Apple Neural Engine พร้อมตาราง 53 ops
  3. **`/purr`** (อยู่ใน `purrbot` / หนังสือ `glm-5.4-7-issue-claude-code-203p.pdf`) — สั่งแตกงานหลาย issue เข้า worktree พร้อมตรวจหลักฐานก่อน merge
  4. **`zai-usage`** (อยู่ใน `nat-build-with-oracle/zai-usage/skills`)
  5. **Book Skills (`oracle-write-complete-book`, `oracle-book-cover`, `oracle-booklet`)**: มีใน `~/.claude/skills/` แล้ว (ตั้งแต่ 10 ธ.ค.) **แต่ยังไม่มีใน `~/.openmausbot/skills-library/skills/` และของ `06-gemini`/`88-sombo`** สำหรับบอทสาย `agy`
- **Source ZIPs 33 ชุด**: ตรวจ `~/.openmausbot/browser/downloads/` และ `~/Downloads/` แล้ว **ยังไม่มี ZIP จากกลุ่มพี่นัทแม้แต่ไฟล์เดียว** — ชุดที่ควรดึงมาศึกษา/ใช้งานทันที ได้แก่ `body-consistency-source-2026-11-22.zip`, `fb-reel-poster-20261204.zip`, `ane-convert-source-2026-11-26.zip`, `ane-maw-brain-book-source-2026-11-27.zip`, `transcriber-pool-mcp-source-2026-11-18.zip`, `chathub-subs-book-2026-11-19-source.zip`, `odoo20-stack-template-2026-11-13.zip`, `arise-stand-forget-source-2026-11-19.zip` (`thaiwc.py`), และ `ai-glam-girl-reels-source-2026-11-21.zip`

### Gap 3: หนังสือ PDF 6 เรื่องที่ยังขาดจากคลัง `pnat-books` (98 เล่ม)
เนื่องจากพี่นัทอัปโหลดไฟล์ไว้บน Google Drive แทนแท็บ Files ของกลุ่ม ทำให้รอบเก็บ PDF ล่าสุดยังไม่ได้ดึงเข้าคลัง:
1. **`BLE ตั้งแต่ scan ถึง OTA` — เล่มหลัก 976 หน้า** (`2026-11-23`) — Drive: `https://drive.google.com/file/d/13N98D9hI0yLv9zGgk6pNzctDVoaL21ko/view` *(เรามีแต่เล่มซอร์ส 469 หน้า)*
2. **`เกิดขึ้น ตั้งอยู่ แล้วลืม` — 5 ข้อกัน skill ลืม + `thaiwc.py` (35 หน้า)** (`2026-11-19`) — Drive: `https://drive.google.com/drive/folders/1bvLxCO7eWht58sc6gSmeikqpU277voMR`
3. **`ESP-NOW ไม่มีเอกสาร` — พิสูจน์ 5 ทาง + BLE→ESP-NOW bridge (84 หน้า)** (`2026-11-18`) — Drive: `https://drive.google.com/drive/folders/1fkP2BQjwEaeVSP1IbBa0jq8LeLeeA5Ue`
4. **`ถอดเสียง 6 ชม. ใน 16 นาที` — `transcriber-pool MCP` (64 หน้า)** (`2026-11-18`) — Drive: `https://drive.google.com/drive/folders/1pSSNxg7EP3xz8L1i4ABi9BnCmsL4pOm4`
5. **`Odoo 20 ลงมือทำ` — ERP บน KVM ใน 102 วิ (49 หน้า)** (`2026-11-13`) — Drive: `https://drive.google.com/drive/folders/1hZHbKzu3DJmbQrx4dOTUPKAVR_WPGuJt`
6. **`Meaning Map สมองเฟซบุ๊ก` (74 หน้า)** (`2026-11-19`, `/posts/1792776891992069/`) — ยังไม่พบลิงก์ PDF ในโพสต์และคอมเมนต์

### Gap 4: เทคนิค & Architecture สำคัญจากโพสต์/คอมเมนต์ที่ยังไม่ได้นำมาใช้ในบ้าน
1. **งานคลิป/ภาพขายของพี่โบ (`04-mimo` & Club S)**: นำไปป์ไลน์ `body-consistency` (`measure.py` + body anchor) + `GFPGAN` + `Qwen-Image-Edit → LTX → ACE-Step → LongCat-Avatar → Dagu DAG` มาแก้ปัญหาคลิปหน้าไม่นิ่งแทนการพึ่ง Meta AI อย่างเดียว และต่อ `laris-co/fb-reel-poster` สำหรับลงเพจ
2. **งานถอดเสียงไทยออฟไลน์ & เร็วสูงบน Mac/GPU**: ดึงโมเดล **24 ตัว Core ML ANE** (`Pathumma 114M` 25ms / `OpenThai2.1 Edge` 22ms) + **Lomasub MLX int8** (34ms/คลิป) และ **`transcriber-pool MCP`** (หมุน key Groq+Typhoon+Paxa อัตโนมัติ) มาแทนการพึ่ง Whisper API เดี่ยว
3. **การปรับแต่ง `relic5` และระบบกันลืมของ Skill**: นำสูตร **shared queue ระหว่าง ANE กับ GPU** (แทนการแบ่งสัดส่วน 70/30 ตายตัว) และ **5 ข้อทำให้ skill จำบทเรียนได้ + `thaiwc.py`** มาตรวจ pipeline ของสภา
4. **การรวมแชทลูกค้า (`messenger-pb` / `chathub`) & จัดการ Odoo**: รวม LINE + Messenger ที่มี AI ร่างคำตอบรออนุมัติก่อนส่ง และใช้ `odoo20-stack-template` + MCP 11 จุดอนุมัติเป็นต้นแบบงานหลังบ้าน
5. **งานตรวจ PR จาก AI Worker**: บทเรียน `GLM-5.4 7 issues` — **พบ 4/7 PR ที่ AI เขียนบรรทัดหลักฐานหลอก/ผิดแม้หน้าจอผ่าน 64/64** ตอกย้ำว่าต้องตรวจหลักฐานจาก command จริงก่อน merge เสมอ

### Gap 5: เว็บและโฟลเดอร์ Google Drive ที่ควรบุ๊กมาร์ก/สำรอง
- **โฟลเดอร์ 24 โมเดล Thai ASR ANE Core ML**: `https://drive.google.com/drive/folders/1Ma-ljevRV3cmA6LOK5lClPK_dbzebS-G`
- **โฟลเดอร์ Lomasub-fast MLX & ggml**: `https://drive.google.com/drive/folders/1oKuED0w8Y40vF0dfz87powPyLpYkRd3V`
- **ห้องฉายบทเรียน & วุ้นแปลภาษา**: `https://jelly.buildwithoracle.com/`
- **ตารางวัด Rate Limit GLM**: `https://glm.buildwithoracle.com/#/rate` & `/#/stats`

### ลำดับความสำคัญแนะนำ (Top Actions)
- **P0 (ทำทันที / Impact สูงสุด)**:
  1. ดาวน์โหลด 5 PDFs ที่ขาดจาก Drive เข้า `pnat-books/` และอัปเดต `pnat-books-master-index.md`
  2. ดึง **`body-consistency-source-2026-11-22.zip`** + ติดตั้ง skill `body-consistency` ส่งต่อให้ `04-mimo` ช่วยงานคลิปหน้าพี่โบ, และโคลน **`laris-co/fb-reel-poster`**
  3. โหลดโฟลเดอร์ **24 โมเดล Thai ASR ANE** + **Lomasub MLX/ggml** + **`transcriber-pool-mcp-source-2026-11-18.zip`** มาตั้ง STT ท้องถิ่นความเร็วสูง
- **P1 (ควรทำถัดไป)**:
  4. ติดตั้ง/ทดลอง **`purrbot` + `oc` + `/purr`** (จาก `nat-build-with-oracle/purrbot`) และเปิดใช้ `maw-grokbot` / `maw-openbot` / `zai-usage`
  5. `git pull` อัปเดต `arra-oracle-skills-cli` และนำ `oracle-write-complete-book` / `oracle-book-cover` / `oracle-booklet` เข้า `skills-library` ของ OpenMausBot
  6. ดาวน์โหลด `arise-stand-forget-source-2026-11-19.zip`, `ane-convert-source-2026-11-26.zip`, `ane-maw-brain-book-source-2026-11-27.zip`, `chathub-subs-book-2026-11-19-source.zip`, `odoo20-stack-template-2026-11-13.zip`
- **P2 (สำรวจเพิ่มเติม)**:
  7. ติดตาม Live สอน AI เขียนหนังสือ & Oracle Starter Kit อัปเดตใหม่จากพี่นัท, และทดสอบ `Tela` flags (`--quant dit=bf16 --spark on`) หากมีงานวิดีโอบน GPU

---

## ส่วน D: ข้อจำกัดและสิ่งที่ยังไม่ได้ยืนยัน (Unverified / Coverage Notes)
1. **โพสต์วิดีโอ 4 รายการ** (`1818751332727958` ของขวัญ Subscribers 3:45, `1816350226301402` AI พูดให้เข้าใจขึ้น 2:34, `1812382240031534` ARRA Brain 0:17, `1803375510932207` Workshop 2:21) อ่านจากข้อความโพสต์และคอมเมนต์เท่านั้น **ยังไม่ได้ดู/ถอดเสียงจากคลิปวิดีโอจริง**
2. **โพสต์ `Meaning Map สมองเฟซบุ๊ก` (`1792776891992069`, 19 พ.ย.)** เปิดหน้าเดี่ยวแล้ว **ไม่พบลิงก์ PDF หรือไฟล์แนบ** ทั้งในตัวโพสต์และคอมเมนต์ (มีเพียงสมาชิกถามว่า "มีไฟล์ไหมครับ" โดยพี่นัทยังไม่ได้ตอบใต้โพสต์นั้น)
3. **คอมเมนต์ของโพสต์ทั่วไปที่ไม่ได้คัดเข้า Top 20**: เก็บเฉพาะคอมเมนต์ต้นๆ ที่แสดงบนฟีดหลักระหว่างเลื่อนสแกน ไม่ได้เปิดคลิกดูทุกโพสต์ครบทั้ง 167 โพสต์
4. **การเข้าถึงไฟล์ภายนอก**: ลิงก์ Google Drive ทั้งหมดและลิงก์ดาวน์โหลด `.zip` บน Facebook เก็บ URL จริงมาครบแล้ว **แต่ยังไม่ได้ทดสอบดาวน์โหลดเพื่อยืนยันสิทธิ์เข้าถึงหรือไฟล์หมดอายุทีละไฟล์**
5. **ความแตกต่างของจำนวนโพสต์ V1 vs V2**: มี 4 โพสต์ในช่วง 11 พ.ย.–15 ธ.ค. ที่จับได้ในรอบสแกน V1 แต่หลุดจากชุด V2 (ได้เปิดตรวจสอบโพสต์สำคัญ `1802716150998143` และ `1802715807664844` ด้วยตนเองแล้ว)
