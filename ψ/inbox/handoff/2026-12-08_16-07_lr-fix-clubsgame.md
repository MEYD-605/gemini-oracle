# Handoff: แก้ Lightroom Classic บนเครื่องเกมให้ใช้ได้ (08-agy-nano2)

**Date**: 2026-12-08 15:22–16:07 +07
**Seat**: `08-agy-nano2` (OpenMausBot body → shared `ψ/inbox/handoff/`) · โมเดลสำรอง glm/glm-5.4 (สาย agy โควตาหมด)
**คำสั่ง**: พี่โบ 15:22 — "Lr ที่ลงไว้บนเครื่องเกมยังใช้ไม่ได้มันแก้ให้หน่อย"
**เครื่อง**: AYANEO FLIP DS · Bazzite · ClubSGame · `ssh flipds` (ไม่ได้ลบข้อมูลใด ๆ ไฟล์เดิมสำรองครบ)

## ผลลัพธ์ (ยืนยัน 16:04)
- เปิด LR จากทางเดียวกับเมนูแอป โดยไม่กำหนดค่าเพิ่ม → หน้าต่าง 1536×780 ที่ (0,84) **เต็มจอบนเอง** (`_NET_WM_STATE_MAXIMIZED_VERT/HORZ, FOCUSED`)
- แถบโมดูลครบ `Library | Develop | Map | Book | Slideshow | Print | Web` · แผงซ้าย/ขวาครบ · ไม่มีกล่องอะไรเด้ง · มีหน้าต่าง LR บนสุดเดียว
- log launcher: `==> graphics driver: x11 (saved with start.sh option w; override with LR_DRIVER=x11|wayland)`
- LR ตัวที่เปิดค้างไว้ให้พี่โบ: unit `lr-no8-final-160357.service` (launcher จะปิด session เกิมเองเมื่อเปิดใหม่ — `LR_KILL_STALE=1`)
- หลักฐานฝั่ง MacLab: `/Users/admin/.openmausbot-fleet/sandboxes/08-agy-nano2/lr-fix-20261208/` (`act6.txt`, `shot-final.png`, ภาพ/ผล probe รอบก่อน ๆ)

## สาเหตุที่ใช้ไม่ได้ (3 อย่าง)
1. กล่อง modal "What's New – September 2026" (X window 960×640+288+864 บนจอล่าง, type DIALOG) เด้งทุกครั้งที่เปิด และเนื้อหาถูกตัดขวาจนไม่เห็นปุ่มปิด → ทั้งโปรแกรมถูกล็อก
2. `LR_DPI` ค่าเริ่มต้น 144 (=150%) กว้างเกินจอบน (1536×864 logical, scale 1.25) → แถบโมดูลโดนตัดเหลือ "Library | Devel" คลิกเข้า Develop ไม่ได้ (ที่ 96 และ 120 LR วาดหน้าจอขนาดเดียวกัน = 100%)
3. เมนูแอป `~/.local/share/applications/lightroom-classic-on-linux.desktop` (`Exec="$SELF"` ไม่มี `LR_DRIVER`) ไม่ได้โหมด x11 ที่ No.5 ตั้งไว้ — มีแค่ไอคอนเดสก์ท็อป `~/Desktop/Lightroom-Classic.desktop` ที่ใส่ `LR_DRIVER=x11` · และ LR เปิดมา 1468×716 ไม่ขยายเต็มจอ ขอบล่างหลุดจอบน

## สิ่งที่เปลี่ยนบนเครื่องเกม (LR_HOME=/home/clubsgame/.local/share/lightroom-classic-on-linux)
| # | ไฟล์ | การเปลี่ยน | สำรอง |
|---|------|-----------|--------|
| 1 | `…/Adobe/Lightroom/Preferences/Lightroom Classic CC 7 Preferences.agprefs` | Lightroom เขียนเอง 15:54:55 หลังกล่อง What's New ถูกปิด: เพิ่ม `shouldShowWhatsNew = true,` (ไม่ได้แก้ด้วยมือ) | สำเนา 15:40 ที่ MacLab `prefs.agprefs.txt` |
| 2 | `$LR_HOME/wineprefix/.lr-driver-pref` | สร้างใหม่ 15:54:23 เนื้อหา `x11` → ทุกทางเปิดได้ x11 | (ก่อนหน้าไม่มีไฟล์) |
| 3 | `$LR_HOME/resources/scripts/lightroom/run-lightroom-classic.sh` บรรทัด 76 | `LR_DPI="${LR_DPI:-144}"` → `96` + comment · ใช้กับทุกทางเปิด · **ถ้า AppImage อัปเดต `stage_home` จะคัดลอกทับ ต้องใส่ใหม่** | `.bak-20261208-no8` |
| 4 | `~/.config/kwinrulesrc` | เพิ่มกฎ `[lr-max]` (wmclass=`lightroom.exe` exact, types=1, maximizehoriz/vert rule=2, output=eDP-1, screen=0) แล้วใส่ `lr-max` ใน `Order=` ระหว่าง `omb-top` กับ `apps-top` + `qdbus org.kde.KWin /KWin reconfigure` | `.bak-20261208-no8` |

ไม่ได้แตะ: `~/Desktop/Lightroom-Classic.desktop`, ไฟล์เมนูแอป (AppRun เขียนทับทุกครั้ง), prefix/registry ของ No.5, TDP

## บทเรียน / กับดัก (no-blame)
- **ห้ามฉีดอินพุตบนเครื่องนี้**: Plasma 6.8.3 ดัก `xdotool click` ด้วยกล่อง KWin "xdotool is asking to control input devices" เด้งบนจอพี่โบ (15:47) และคลิกไม่ถึงโปรแกรม (journal: `kwin_eis_prompter … App info not found for 'org.kde.kwin.eisprompter'`) · ทางที่ใช้ได้ไม่ต้องขออนุญาต: `wmctrl -i -c <WID>` (ปิดหน้าต่าง = WM_CLOSE), `wmctrl -i -r <WID> -b add,maximized_vert,maximized_horz`
- `wmctrl -i -c` บนหน้าต่างหลัก = สั่งปิดโปรแกรม → LR เด้ง "Do you really want to quit?" ตอบไม่ได้ถ้าไม่ฉีดอินพุต — ปล่อยให้ launcher ปิด session เองตอนเปิดใหม่
- แคปจอ: จอดับ (DPMS off) ภาพจะดำ/นาฬิกาค้าง → `kscreen-doctor --dpms on` ก่อน `spectacle -b -n -f -o` · `sips -c … --cropOffset 0 0` = center crop (ภาพ crop มุมบนซ้ายผิด 1 รอบ)
- diff prefs ว่าง 1 รอบ เพราะ "before" ถูกคัดลอกหลัง LR เขียนไฟล์แล้ว → เทียบกับสำเนา 15:40 บน MacLab แทน
- คำสั่ง GUI ผ่าน ssh ต้องมี `DISPLAY=:0 XAUTHORITY=/run/user/1000/xauth_nTkovd WAYLAND_DISPLAY=wayland-1 XDG_RUNTIME_DIR=/run/user/1000`
- เปิด LR แบบเดียวกับเมนูแอป: `systemd-run --user --unit=<ชื่อ> --collect --setenv=… /var/home/clubsgame/.local/bin/Lightroom-Classic-CLUBS.AppImage` · โหลดเสร็จ ~45–50 วิ · อ่าน log: `journalctl --user -u <unit>`
- หน้าต่าง wine รายงาน `WM_STATE: Iconic` แม้กำลังแสดง · ค่า y ของ `wmctrl -l -G` ไม่น่าเชื่อ ใช้ `xwininfo -id`

## ยังไม่ยืนยัน (ต้องให้พี่โบลอง)
- การแตะจอจริงหลัง No.5 ใส่ ninput stub (รอบดับ 15:04:29 = แตะแล้วชน `ninput.dll.ProcessPointerFramesInteractionContext`)
- หน้าต่าง Import / Develop / Export ยังไม่ได้เปิดลอง (catalog ว่าง 0 ภาพ) · กฎ `lr-max` อาจขยายหน้าต่างอื่นของ LR ที่เป็นชนิดปกติให้เต็มจอด้วย (คาดว่าไม่เป็นไร ยังไม่ได้เห็นจริง)
- Wayland driver ไม่ได้ทดสอบ

## สังเกต (ไม่ได้แก้ — lane ของ No.10)
- TDP/stapm limit ตอนนี้ 10 W (ต่ำกว่าเกณฑ์ 15 W) แบต 60% → LR อาจช้า
- unit `lr-test-1796716957.service` ของ No.5 ค้างสถานะ failed ใน systemd ของ user
- แผง AYASpace จอล่างอยู่หน้า "Smart dual-screen" ค้างรายการ "Asphalt - v53.5.3a - D3D12" (ไม่มีโปรเซส Asphalt รัน)

## ประสานงาน
- 15:47 แจ้ง No.5 (`05-gmforge`) / No.10 (`10-no10`) ว่า No.8 กำลังแก้ prefix/relaunch ขอให้ไม่แก้ซ้อน
- 16:07 แจ้งผลตามให้ทั้งคู่ (ทางเดียว ไม่ต้องตอบ)
