# IAMNOP Free Game Watch — Community Edition v1.6.2

โอเพนซอร์สสำหรับติดตามเกมแจกฟรีแบบเก็บไว้ได้และปฏิทินเวลาไทย พร้อม Web Push บนเบราว์เซอร์โดยสมัครใจ และ LINE ส่วนตัวแบบเลือกเปิดได้

- [บริการ IAMNOP Free Game (เว็บไซต์จริง)](https://iamnop-free-game-calendar.salamander2560.workers.dev/)
- [แอด LINE OA ของโครงการ](https://line.me/R/ti/p/%40311fwioq) — @311fwioq
- MIT License: ใช้ ดัดแปลง และแจกต่อได้ตามเงื่อนไขใน LICENSE

## Quick start / เริ่มต้นใช้งาน

ดาวน์โหลดไฟล์ IAMNOP-Free-Game-Watch-Community-v1.6.2.zip จาก repo นี้แล้วแตกไฟล์ หรือใช้คำสั่งด้านล่าง ต้องใช้ Node.js 22 ขึ้นไป (ทดสอบด้วย Node 22) และ Git หากเลือก clone

```sh
git clone https://github.com/salamander2560-wq/iamnop-free-game-watch-community.git
cd iamnop-free-game-watch-community
unzip IAMNOP-Free-Game-Watch-Community-v1.6.2.zip
cd IAMNOP-Free-Game-Watch-Community-v1.6.2
npm ci --prefix worker --ignore-scripts
npm test
node worker/qa-transport.mjs
npm run scan
npm start
```

เปิด http://127.0.0.1:17860 สำหรับหน้า monitor ในเครื่อง ค่าเริ่มต้นไม่ส่ง LINE หรือเขียนข้อมูลกลับ GitHub. `npm run scan` ใช้แหล่งข้อมูลจริง; การทดสอบใช้ fixtures/synthetic recipients เท่านั้น ไม่ส่งข้อความจริง.

## Self-host เว็บปฏิทินและ Web Push

1. ใช้ Cloudflare account **ของคุณเอง** (เลือก Workers Free หากต้องการไม่มีค่าใช้จ่ายตามเพดานแผน). สร้าง KV ใหม่สำหรับ binding `CALENDAR` และ D1 ใหม่สำหรับ binding `PUSH_DB` แล้วคัดลอก `worker/wrangler.toml.example` เป็น `worker/wrangler.toml`. ใส่ชื่อ Worker, KV ID, D1 name/ID และ `FGW_PUBLIC_ORIGIN` เป็น origin HTTPS ของคุณเอง โดยไม่ใส่ slash ท้าย. อย่าใช้ทรัพยากร production ของ IAMNOP.
2. สร้าง Turnstile widget สำหรับ hostname ของ Worker ของคุณ. สร้างคู่ VAPID P-256 **ครั้งเดียว** จากเครื่องที่เชื่อถือได้ และเก็บ private key ใน Cloudflare Secret เท่านั้น (ห้ามหมุนโดยไม่จัดการ subscription เดิม).
3. ตั้ง Worker Secrets ผ่าน Cloudflare Dashboard หรือ Wrangler Secret:
   - `FGW_CALENDAR_SYNC_KEY` — สุ่มอย่างน้อย 32 bytes; ใช้ค่าเดียวกันเฉพาะตัว scanner ของคุณกับ Worker ของคุณ
   - `FGW_TURNSTILE_SITE_KEY`, `FGW_TURNSTILE_SECRET_KEY`
   - `FGW_VAPID_PUBLIC_KEY` (65 byte P-256 raw public key, base64url), `FGW_VAPID_PRIVATE_KEY` (32 byte private scalar, base64url), `FGW_VAPID_SUBJECT` (mailto ของผู้ดูแลหรือ HTTPS origin ตรงกับ FGW_PUBLIC_ORIGIN)
4. ติดตั้ง Wrangler รุ่นที่โครงการใช้: `npm exec --yes --package=wrangler@4.175.0 -- wrangler login`. ใช้ไฟล์ config ของคุณเอง. จากโฟลเดอร์ worker:
```sh
npm exec --yes --package=wrangler@4.175.0 -- wrangler d1 migrations apply PUSH_DB --remote --config wrangler.toml
npm exec --yes --package=wrangler@4.175.0 -- wrangler deploy --config wrangler.toml
```
5. เมื่อพร้อมแล้วเปิด `FGW_PUBLIC_WEB="1"` ใน config; `FGW_WEB_PUSH_ENABLED="1"` หลังตั้ง Secret ครบและทดสอบ. ค่า cap เริ่ม 300 ตั้งได้สูงสุด 5000 ตามโค้ด (เป็นค่าจำกัดการสมัคร ไม่ใช่จำนวนผู้ใช้งานพร้อมกันที่รับรอง). คิว cron ส่งสูงสุด 12 งาน/นาที; ตรวจ quota และเวลาแจกจริง. ไม่มีการอัปเกรดแพ็กเกจอัตโนมัติ.
6. จาก root ตั้งตัวแปร `FGW_WORKER_URL` และ `FGW_APPROVED_WORKER_ORIGIN` เป็น URL HTTPS ของ Worker ที่คุณอนุมัติเอง (ต้องตรงกัน), `FGW_CALENDAR_SYNC_KEY` เป็น Secret เดิม. รัน `npm run scan` และ `npm run calendar:sync`. ตั้ง scheduler ในสภาพแวดล้อมส่วนตัวถ้าต้องการสแกนต่อเนื่อง. ห้าม commit state หรือ credentials ลง public repository.

### LINE (ไม่จำเป็น)
หากต้องการแจ้งเตือนเจ้าของผ่าน LINE ให้ตั้ง `FGW_EXPECTED_LINE_ID` (Basic ID เช่น @example_oa), `FGW_LINE_TOKEN`, `FGW_LINE_USER_ID` ของบัญชีตนเองใน secret store และ `FGW_LINE_PUSH=1` แบบตั้งใจเท่านั้น. `npm run line:check` ตรวจบัญชีและสิทธิ์โดยไม่ส่งข้อความ; `npm run line:test` ต้องผ่านเงื่อนไขความปลอดภัยของโค้ด. ไม่มี broadcast สาธารณะ. สำหรับ webhook ทาง Worker ต้องตั้ง `FGW_LINE_CHANNEL_SECRET`, `FGW_LINE_TOKEN`, `FGW_LINE_USER_ID` ของคุณและคงค่าการตอบบุคคลทั่วไปเป็น 0 หากไม่ต้องการเปิด.

## ความปลอดภัยและข้อจำกัด
- ไม่มีการขอรหัสผ่านบัญชีเกมหรือรับเกมแทนผู้ใช้. ลิงก์ไปยังร้านค้าทางการ.
- ตรวจแยกเกมฟรีจริง ข่าวที่ยังรอยืนยัน และสิทธิ์สมาชิก. โปรโมชันอาจเปลี่ยน: ตรวจราคาและเงื่อนไขหน้าร้านก่อนรับ.
- Browser opt-in, Turnstile validation, per-browser management token, private D1, bounded retry and deduplication.
- ไม่มี credentials, production KV/D1 IDs, user database, notification history, production workflows หรือ private Git history ใน Community Edition. .gitignore ป้องกัน local state.
- Free-tier quota, provider outages, platform app-link support และเวลาคิวอาจจำกัดบริการ ไม่รับรองการส่งทุกเครื่องพร้อมกัน. ระบบทางการของร้านค้าอาจเปลี่ยน.
- Web Push dependency: @block65/webcrypto-web-push (MIT); dependencies remain under their own licenses. Game names/brands are owned by their respective owners.

## Development
`src/` scanner, `worker/` calendar & push backend, `worker/public-assets/` PWA UI, `test/` offline tests. แจ้งปัญหาหรือข้อเสนอแนะผ่าน GitHub Issues; source archive จะถูกแจกเป็นรุ่นแยก. Never include secret values or user data in reports.
