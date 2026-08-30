# งานส่วนนี้เป็นงานวิชา 01418332 Project Management and Digital Startup

## About
ระบบจัดการห้องสมุดออนไลน์ (E-Book / Library Management) ที่รองรับทั้งผู้ใช้งานทั่วไปและผู้ดูแลระบบ  
ผู้ใช้สามารถลงทะเบียน เข้าสู่ระบบ ค้นหาและดูหนังสือได้ ส่วนผู้ดูแลระบบสามารถจัดการหนังสือ ผู้ใช้งาน สร้างโค้ดหนังสือ และอัปโหลดไฟล์ผ่าน Cloudinary

## My Responsibilities

### Frontend Development
* พัฒนาหน้าเว็บทั้งหมดด้วย HTML, CSS และ JavaScript
* ออกแบบและพัฒนาหน้าจอสำหรับผู้ใช้งานทั่วไป (หน้าแรก, ห้องสมุด, เข้าสู่ระบบ, ลงทะเบียน)
* พัฒนาหน้าจอสำหรับผู้ดูแลระบบ (เพิ่มหนังสือ, สร้างโค้ดหนังสือ, เพิ่ม Admin)
* พัฒนาระบบ Theme สลับได้หลายแบบ (Retro, Swiss, Y2K)
* เชื่อมต่อ Frontend กับ Backend ผ่าน REST API
* แสดงข้อมูลหนังสือและผู้ใช้งานจาก Backend แบบ Dynamic

### Backend Development
* พัฒนา Backend ด้วย Node.js และ Express.js
* พัฒนา REST API สำหรับระบบ Authentication (Register, Login, OTP)
* พัฒนา REST API สำหรับจัดการข้อมูลหนังสือ (CRUD)
* พัฒนา API สำหรับระบบ Admin และการสร้าง Book Code
* เชื่อมต่อ Backend กับ MongoDB ผ่าน Mongoose
* พัฒนา Middleware สำหรับตรวจสอบสิทธิ์ (Auth) และการอัปโหลดไฟล์

### File & Email Management
* เชื่อมต่อ Cloudinary สำหรับจัดเก็บรูปภาพปกหนังสือ
* จัดการ URL ของรูปภาพผ่าน Cloudinary
* พัฒนาระบบส่ง OTP ผ่านอีเมล (sendEmail.js)

## Technologies

### Frontend
* HTML
* CSS (รองรับหลายธีม: Retro, Swiss, Y2K)
* JavaScript (Vanilla JS)

### Backend
* Node.js
* Express.js
* REST API
* Mongoose (MongoDB)

### Storage & Service
* Cloudinary (จัดเก็บรูปภาพ)
* Nodemailer / Email Service (ส่ง OTP)

## Main Features
* 📚 เพิ่ม / แก้ไข / ลบหนังสือ
* 🖼️ อัปโหลดและจัดการรูปภาพปกหนังสือผ่าน Cloudinary
* 🔑 ระบบ Authentication (Register / Login + OTP)
* 👤 จัดการข้อมูลผู้ใช้งาน
* 🎫 สร้างและจัดการ Book Code
* 🛠️ ระบบ Admin Panel
* 🎨 สลับธีมได้หลายแบบ
* 🔄 เชื่อมต่อข้อมูลระหว่าง Frontend และ Backend แบบ Real-time ผ่าน REST API
