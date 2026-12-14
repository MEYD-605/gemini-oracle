# OpenMausBot Learning Index

## Source
- **Origin**: ./origin/
- **GitHub**: https://github.com/milind-soni/OpenMausBot

## Explorations

### 2026-12-14 1942 (multi-server & remote-teammates)
- [[2026-12-14/1942_ARCHITECTURE|Architecture]]
- [[2026-12-14/1942_CODE-SNIPPETS|Code Snippets]]
- [[2026-12-14/1942_QUICK-REFERENCE|Quick Reference]]

**Key insights**:
- OpenMausBot `0.1.206` รองรับการแยกเซิร์ฟเวอร์อิสระเต็มรูปแบบ แล้วเชื่อมบอทข้ามเครื่องผ่านเมนู **เพื่อนร่วมทีมบนเซิร์ฟเวอร์อื่น** (`remote-teammates.json`, `/api/remote-teammates`) โดยใช้คีย์ `bak_...` จาก **การ์ด Bot API** ของบอทฝั่งปลายทาง
- บนเครือข่าย Tailscale (`100.x.y.z` หรือ `*.ts.net`) ใช้ `http://<tailscale-ip>:8799` ตรงๆ ได้เลย ไม่บังคับ HTTPS และสลับดูทุกเครื่องจากแถบแท็บด้านบนของแอปเดียว (`คอมพิวเตอร์เครื่องนี้` | `MacLab` | `ClubsGame` | `＋`)
- การแยกเซิร์ฟเวอร์ทำให้เครื่องเกมรัน `pi` / `agy` / Local `srida` / Browser ของตัวเองได้แท้ 100% โดยไม่พึ่งสคริปต์ SSH ครอบ และถ้า MacLab ล่ม เครื่องเกมก็ยังทำงานต่อได้อิสระ
