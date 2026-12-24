# AGENTS.md

## โปรเจกต์นี้คืออะไร
เว็บภาษาไทยของระบบยืม-คืนครุภัณฑ์ แจ้งซ่อม และแจ้งติดตั้ง แยกหน้าตาม role: ผู้ใช้ทั่วไป (`student`, `teacher`), `staff`, `admin`
ข้อมูลทั้งหมดมาจาก Express API อีก repo หนึ่ง ที่นี่ไม่มีการต่อฐานข้อมูล branch หลักคือ `main`

## Stack
- Next.js 16 (App Router) + React 19 เป็น JavaScript/JSX ไม่มี TypeScript ต้องใช้ Node >= 20.9
- Tailwind CSS 4, axios, react-select, SweetAlert2, recharts
- `antd` อยู่ใน `package.json` แต่ไม่มีไฟล์ไหน import

## คำสั่ง
- ติดตั้ง: `npm ci`
- dev: `npm run dev`
- build: `npm run build`
- lint: `npm run lint` ตรวจเฉพาะ `.js` ถ้าแก้ `.jsx` ให้รัน `npx eslint --ext .jsx <folder>` (ถ้าไม่ใส่ `--ext` ไฟล์จะถูกข้าม) หลายหน้ามี error `react-hooks/rules-of-hooks` อยู่ก่อนแล้วเพราะตั้งชื่อ component ว่า `page` ตัวเล็ก
- ไม่มี test และ typecheck

## โครงสร้าง
- `src/app/(auth)/`: login และลืมรหัสผ่าน
- `src/app/{users,staff,admin}/`: หน้าของแต่ละ role แต่ละกลุ่มมี `layout.js` ที่ครอบ provider
- `src/app/api/{auth,users,staff,admin}/`: route handler ที่ส่งต่อคำขอไป backend
- `src/components/{users,staff,admin}/<feature>/`: UI ของแต่ละหน้า ส่วนที่ใช้ร่วมกันอยู่ใน `src/components/inputs/`
- `src/context/`: ข้อมูลผู้ใช้ที่ login และตัวเลขแจ้งเตือนของ staff (`useNotifications`)
- `src/middleware.js`: redirect ตาม role
- `src/mock/`: ข้อมูลตัวอย่าง หลายไฟล์ยัง import ค้างไว้แต่ไม่ได้ใช้ ข้อมูลจริงมาจาก `/api/...`
- import ด้วย alias `@/` = `src/`

## แบบแผนในโค้ด
- component เรียก `/api/...` ของ Next ด้วย axios เท่านั้น ไม่เรียก backend ตรง
- route handler (ยกเว้นกลุ่ม `auth/`) ทำแบบเดียวกัน: อ่าน cookie `token`, ส่ง `Authorization: Bearer`, เรียก URL จาก `process.env`, ถ้า backend ตอบ error ให้ส่ง body และ status เดิมกลับ ไม่งั้นตอบ 500
- URL ของ backend เก็บเป็น env หนึ่งตัวต่อหนึ่ง endpoint ถ้ามี id จะใส่ `{id}` ในค่าแล้วแทนด้วย `.replace("{id}", encodeURIComponent(id))`
- ใน `[id]/route.js` ต้อง `await context.params` ก่อนใช้
- route บางตัวคืน `result.data` บางตัวคืน `result` ทั้งก้อน ดู route นั้นก่อนเขียน component ที่เรียก
- cookie `token` เป็น `httpOnly` โค้ดฝั่ง browser อ่านไม่ได้ ข้อมูลผู้ใช้ให้เอาจาก context
- หน้า `/staff` เข้าได้เฉพาะ role `staff` ส่วน `admin` จะถูกส่งไป `/admin`
- แจ้งเตือนและยืนยันใช้ `Swal.fire`
- วันที่ใช้ปนกันทั้ง dayjs, luxon และ date-fns ให้ใช้ตัวที่ไฟล์นั้นใช้อยู่
- หลังเปลี่ยนสถานะคำขอฝั่ง staff โค้ดเดิมเรียก `fetch...Requests()` จาก `useNotifications` เพื่ออัปเดตตัวเลขที่ sidebar

## จุดที่พลาดง่าย
- ชื่อตัวแปรทั้งหมดอยู่ใน `.env.example` ซึ่ง AI แก้ไม่ได้ ถ้าเพิ่ม endpoint ใหม่ให้เขียนชื่อ env และ path ของ backend ไว้ในรายงาน
- `*.txt` ถูก ignore ไฟล์ `.txt` ที่สร้างใหม่จะไม่เข้า commit
- รูปจากโดเมนใหม่ที่ใช้กับ `next/image` ต้องเพิ่มใน `images.domains` ของ `next.config.mjs`

## ห้าม
- ห้ามอ่าน สร้าง แก้ หรือ commit `.env*`
- ห้าม push, merge หรือ deploy
