# CALMS บน Railway — คู่มือติดตั้ง

ระบบบริหารจัดการการแข่งขัน ที่พักและขนส่ง — ฉบับรันบน Cloud

เอกสารนี้สำหรับคนที่จะเอาระบบขึ้น Railway ไม่ต้องรู้เรื่อง Docker หรือ Linux
ทุกอย่างที่ต้องทำอยู่บนหน้าเว็บ ไม่มีหน้าจอดำ

---

## สิ่งที่ต้องรู้ก่อน

ระบบทำงานบน Cloud อย่างเดียว ไม่มีตัวติดตั้งลงเครื่องแล้ว ทุกคนเข้าผ่านเว็บจากที่ไหนก็ได้
แต่ถ้าเน็ตที่สนามล่ม คนที่สนามจะเข้าระบบไม่ได้จนกว่าเน็ตจะกลับมา
จึงควรเตรียมเน็ตสำรองไว้ (เช่น มือถือแชร์ หรือ 4G/5G pocket WiFi) ค่าใช้จ่ายราว $5/เดือน

---

## ตั้งครั้งแรก — ราว 15 นาที

### 1. สมัครและสร้างโปรเจกต์

[railway.com](https://railway.com) → สมัครด้วย GitHub → **New Project** → **Deploy from GitHub repo**
→ เลือก `TransCOMLS/Order-system-webportal`

Railway จะเห็นไฟล์ `Dockerfile` ในรีโปและสร้างให้เอง รอจนขึ้น **Active**

### 2. เพิ่มดิสก์ถาวร — ขั้นที่ห้ามข้าม

คลิกขวาที่ service → **Add Volume** → Mount path ใส่ **`/data`**

(ต้องเพิ่มที่หน้า Railway เท่านั้น Railway ไม่ยอมให้ประกาศ `VOLUME` ใน Dockerfile)

ไม่ทำขั้นนี้ ระบบยังรันได้ แต่**ข้อมูลหายทุกครั้งที่อัปเดต** เพราะคอนเทนเนอร์ถูกสร้างใหม่

### 3. ตั้งค่าตัวแปร

แท็บ **Variables** ของ service ใส่สี่ตัวนี้

| ตัวแปร | ค่า | หมายเหตุ |
|---|---|---|
| `PORTAL_ADMIN_EMAIL` | อีเมลแอดมิน | ใช้สร้างบัญชีแรกครั้งเดียว |
| `PORTAL_ADMIN_PASSWORD` | รหัสผ่าน 8 ตัวขึ้นไป | **จดไว้** ระบบอ่านกลับไม่ได้ |
| `PORTAL_BASE_URL` | `https://ชื่อโดเมนของคุณ` | ลิงก์ในอีเมลสร้างจากค่านี้ |
| `PORTAL_COMPANY_EMAIL` | อีเมลร้าน | **ต้องมี** พิมพ์บนหัวเอกสาร ในโค้ดมีแต่อีเมลตัวอย่าง |
| `PORTAL_EXAM_API` | ที่อยู่ `/exec` ของระบบสอบ | เปิดการตรวจเลขใบประกาศหลักสูตรของเจ้าหน้าที่ (ไม่ตั้ง = เก็บเลขไว้แต่ไม่ตรวจ) |
| `RAILWAY_RUN_UID` | `0` | **ต้องมี** Railway ต่อ Volume เป็นของ root ถ้าไม่ตั้ง ระบบเขียนข้อมูลลง `/data` ไม่ได้และไม่ขึ้น |

ไม่ต้องตั้ง `PORT` (Railway ให้เอง) ไม่ต้องตั้ง `PORTAL_SECRET_KEY` (ระบบสร้างเองเก็บไว้ใน `/data`)

ถ้าจะส่งอีเมล: Railway แผน Free / Trial / Hobby ปิดการส่งออกทาง SMTP จึงให้ส่งผ่าน **Gmail API** (ใช้ HTTPS) แทน

| ชื่อ | ค่า | หมายเหตุ |
|---|---|---|
| `PORTAL_GMAIL_CLIENT_ID` | Client ID ของ OAuth client | จาก Google Cloud Console |
| `PORTAL_GMAIL_CLIENT_SECRET` | Client secret | **ความลับ** พิมพ์ลง Railway เอง ห้ามส่งในแชต ห้ามใส่ใน repo |
| `PORTAL_GMAIL_REFRESH_TOKEN` | Refresh token (scope `gmail.send`) | **ความลับ** เช่นเดียวกัน |
| `PORTAL_GMAIL_FROM` | (ไม่บังคับ) อีเมลผู้ส่ง | ต้องเป็นอีเมลหรือ alias ของบัญชี Google นั้น ไม่ตั้ง = ใช้ `PORTAL_COMPANY_EMAIL` |

ครบ 3 ตัวแรกเมื่อไร ระบบส่งผ่าน Gmail API ทันที (หน้า Outbox ของแอดมินจะขึ้นว่า "Gmail API")

**วิธีได้ค่าทั้งสาม (ทำครั้งเดียว ใช้บัญชี Google Workspace ของร้าน):**
1. https://console.cloud.google.com → สร้างโปรเจกต์ (หรือใช้โปรเจกต์เดิม) → **APIs & Services → Library** → ค้น **Gmail API** → **Enable**
2. **OAuth consent screen** → User type **Internal** (เฉพาะคนในองค์กร — refresh token จะไม่หมดอายุใน 7 วันแบบโหมด Testing) → ใส่ชื่อแอปและอีเมลติดต่อ → บันทึก
3. **Credentials → Create credentials → OAuth client ID** → ชนิด **Web application** → Authorized redirect URIs ใส่ `https://developers.google.com/oauthplayground` → สร้าง แล้วคัดลอก Client ID และ Client secret
4. เปิด https://developers.google.com/oauthplayground → ไอคอนเฟือง (มุมขวาบน) → ติ๊ก **Use your own OAuth credentials** → วาง Client ID / secret
5. ช่อง scope ทางซ้าย พิมพ์ `https://www.googleapis.com/auth/gmail.send` → **Authorize APIs** → ลงชื่อเข้าด้วยบัญชีที่จะใช้ส่งเมล → อนุญาต
6. **Exchange authorization code for tokens** → คัดลอก **Refresh token**
7. Railway → service → **Variables** → ใส่ 3 ค่าข้างบน → Railway จะ deploy ใหม่เอง

ถ้า refresh token ถูกเพิกถอน (เปลี่ยนรหัสผ่าน / ถอนสิทธิ์แอป) ข้อความใน Outbox จะขึ้นว่า Gmail sign-in refused (… invalid_grant) — ทำข้อ 4–7 ใหม่

ยังใช้ SMTP ได้ถ้าย้ายไปแผน Pro: `PORTAL_SMTP_HOST`, `PORTAL_SMTP_USER`, `PORTAL_SMTP_PASSWORD`

### 4. ตั้งโดเมน

แท็บ **Settings → Networking** → **Generate Domain** จะได้ชื่อ `xxx.up.railway.app` ใช้ได้ทันที
หรือ **Custom Domain** ใส่ `calms.prathaitranslation.com` แล้วเพิ่ม CNAME ตามที่มันบอกที่ผู้ให้บริการโดเมน

HTTPS ได้เองทั้งสองแบบ ไม่ต้องขอใบรับรอง

### 5. เลือก region สิงคโปร์

**Settings → Region** → `Southeast Asia (Singapore)` — ใกล้ไทยที่สุด ทำก่อนสร้าง Volume
เพราะ Volume ย้าย region ไม่ได้

### 6. Deploy แล้วเปิดดู

กด **Deploy** รอราวหนึ่งนาที เปิดโดเมน เข้าด้วยอีเมล/รหัสผ่านจากข้อ 3

---

## ไม่ให้ดับกลางวันแข่ง

Railway สร้างระบบใหม่**ทุกครั้งที่โค้ดใน branch เปลี่ยน** ระบบดับราว 20–30 วินาที

**Settings → Source → Branch** ตั้งเป็น `release` ไม่ใช่ `main` — แล้วโค้ดจะขึ้นเฉพาะเมื่อมีการ
ย้ายไปที่ `release` ซึ่งทำเมื่อตั้งใจเท่านั้น ไม่ใช่ทุกครั้งที่มีการแก้

**อย่า deploy ระหว่างวันแข่ง** รอหลังจบวัน

---

## สำรองข้อมูล

ระบบสำรองให้เองทุกคืน **03:00 (เวลาไทย)** เก็บไว้ที่ `/data/backups/` แยกโฟลเดอร์ตามวัน
เก็บย้อนหลัง 30 คืน บีบอัดแล้ว ไฟล์ละไม่กี่ร้อย KB

**แต่ Volume ของ Railway ไม่มีสำเนาที่อื่น** ถ้า Volume เสีย สำรองก็เสียไปด้วย
อย่างน้อยเดือนละครั้ง และ**ก่อนงานแข่งทุกครั้ง** ให้ดึงออกมาเก็บไว้ที่อื่น

วิธีดึง: ติดตั้ง [Railway CLI](https://docs.railway.com/guides/cli) แล้ว

```
railway ssh -- cat /data/backups/$(railway ssh -- ls /data/backups | tail -1)/portal.db.gz > backup.db.gz
```

หรือง่ายกว่า: ใน dashboard → service → **Volume** → มีปุ่มดาวน์โหลดในบางแผน

สั่งสำรองเดี๋ยวนี้: `railway ssh -- python order_portal.py --backup`

---

## ดูโควตาการใช้

เมนู **Usage** ในบัญชี — ระบบนี้ใช้ราว $2/เดือน จากโควตา $5

**Settings → Usage Limits** ตั้งแจ้งเตือนที่ $10 แต่**อย่าตั้งให้หยุดบริการ** เพราะหยุดกลางวันแข่ง
แย่กว่าเสียเงินเพิ่มมาก

---

## ถ้ามีปัญหา

| อาการ | ดูที่ |
|---|---|
| ขึ้น "Application failed to respond" | แท็บ **Deployments → View Logs** ส่วนใหญ่คือยังไม่ตั้ง Volume หรือ build ยังไม่เสร็จ |
| Log ขึ้น `Permission denied` ที่ `/data` | ยังไม่ได้ตั้ง `RAILWAY_RUN_UID=0` (ข้อ 3) |
| เข้าได้แต่ข้อมูลหายหลังอัปเดต | ไม่ได้ตั้ง Volume ที่ `/data` (ข้อ 2) |
| ล็อกอินแอดมินไม่ได้ | ตัวแปรข้อ 3 ตั้งหลังจาก deploy ครั้งแรก — ระบบสร้างแอดมินเฉพาะตอนฐานข้อมูลว่าง ให้ลบ Volume แล้ว deploy ใหม่ |
| ลิงก์ในอีเมลกดไม่ได้ | `PORTAL_BASE_URL` ไม่ตรงกับโดเมนจริง |
