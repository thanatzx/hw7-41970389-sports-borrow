# 📋 Development Roadmap

## Phase 1: Foundation & Auth (Current)
- [ ] ออกแบบฐานข้อมูลและเขียน Migration Script
- [ ] สร้างไฟล์ `db.php` สำหรับเชื่อมต่อ PDO (Singleton Pattern)
- [ ] ทำระบบ Login ด้วย PHP (Password Hash)
- [ ] เชื่อมต่อ AJAX สำหรับ Login Form
- [ ] ใช้ jQuery Confirm แสดงผลเมื่อ Login สำเร็จ/พลาด

## Phase 2: CRUD Equipments
- [ ] หน้า Dashboard แสดงรายการอุปกรณ์ทั้งหมด
- [ ] Modal เพิ่ม/แก้ไข อุปกรณ์ (AJAX)
- [ ] ระบบลบข้อมูลพร้อมการยืนยัน (Confirm Dialog)

## Phase 3: Borrowing Logic
- [ ] ระบบทำรายการยืมอุปกรณ์ (Update Status อัตโนมัติ)
- [ ] หน้าประวัติการยืม-คืนสำหรับ User
- [ ] ระบบรับคืนอุปกรณ์สำหรับ Admin

## Phase 4: UI/UX Refinement
- [ ] ปรับแต่งหน้าตาด้วย Tailwind CSS ให้รองรับ Mobile
- [ ] เพิ่มระบบ Search และ Filter ประเภทกีฬา
