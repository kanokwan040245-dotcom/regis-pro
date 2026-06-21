# REGIS PRO – Registration Management System

ระบบจัดการงานทะเบียน/บัญชี/กฎหมาย (Demo, ใช้ mock data) สร้างด้วย Next.js 14 + React + Tailwind CSS + Recharts + Lucide Icons

## โครงสร้างโปรเจกต์

```
regis-pro/
├── app/
│   ├── layout.js       # Root layout
│   ├── page.js         # หน้าเว็บหลัก (Dashboard, Projects, CRM, ...)
│   └── globals.css      # Tailwind + font
├── package.json
├── next.config.js
├── tailwind.config.js
├── postcss.config.js
└── .gitignore
```

## รันบนเครื่องตัวเอง

ต้องมี [Node.js](https://nodejs.org) เวอร์ชัน 18 ขึ้นไป

```bash
npm install
npm run dev
```

เปิดเบราว์เซอร์ไปที่ `http://localhost:3000`

## วิธีอัปขึ้น GitHub

1. สร้าง repo ใหม่บน GitHub (เช่น `regis-pro`) — **อย่าติ๊ก** "Add a README" (เพราะมีอยู่แล้ว)
2. ในเครื่องตัวเอง รันคำสั่งในโฟลเดอร์นี้:

```bash
git init
git add .
git commit -m "Initial commit: REGIS PRO demo"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/regis-pro.git
git push -u origin main
```

## วิธี Deploy ขึ้น Vercel (ฟรี, ได้ลิงก์จริง)

1. เข้า [vercel.com](https://vercel.com) แล้ว Sign in ด้วยบัญชี GitHub
2. กด **Add New → Project**
3. เลือก repo `regis-pro` ที่เพิ่ง push ขึ้นไป
4. Vercel จะตรวจพบว่าเป็น Next.js โปรเจกต์อัตโนมัติ — กด **Deploy** ได้เลยโดยไม่ต้องตั้งค่าอะไรเพิ่ม
5. รอประมาณ 1–2 นาที จะได้ลิงก์ เช่น `https://regis-pro.vercel.app`

ทุกครั้งที่ push โค้ดใหม่ขึ้น branch `main` ระบบจะ deploy เวอร์ชันใหม่ให้อัตโนมัติ

## หมายเหตุ

- ข้อมูลทั้งหมดในระบบตอนนี้เป็น **mock data** (ฝังอยู่ใน `app/page.js`) ยังไม่เชื่อมต่อฐานข้อมูลจริง
- ปุ่ม Add / Edit / Delete / Export ส่วนใหญ่อยู่ในระดับ Demo UI (ยังไม่บันทึกข้อมูลจริง)
- ขั้นตอนถัดไปที่แนะนำ: เชื่อมต่อฐานข้อมูล (เช่น PostgreSQL/Supabase), ระบบ Authentication, และ API สำหรับ Email/LINE Notification จริง
