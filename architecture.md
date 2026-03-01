# System Architecture & Database Design

## 📂 File Structure
การจัดวาง Folder เพื่อให้ง่ายต่อการซ่อมบำรุง (Maintainability):
- `/config/db.php` : การเชื่อมต่อฐานข้อมูลด้วย PDO
- `/auth/` : ระบบ Login / Logout
- `/api/` : ไฟล์ PHP สำหรับรับ-ส่งค่า AJAX (JSON Response)
- `/assets/` : เก็บไฟล์ CSS (Tailwind), JS (jQuery)
- `/views/` : ส่วนแสดงผล UI

## 🗄️ Database Schema
ใช้ชื่อฐานข้อมูล: `sports_borrow_db`
โครงสร้างตารางออกแบบมาเพื่อรองรับ Data Integrity และความรวดเร็วในการ Query

```sql
CREATE DATABASE IF NOT EXISTS sports_borrow_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE sports_borrow_db;

-- 1. ตารางผู้ใช้งาน (Users)
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL, -- เก็บแบบ Password Hash
    full_name VARCHAR(100) NOT NULL,
    role ENUM('admin', 'student', 'staff') DEFAULT 'student',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- 2. ตารางอุปกรณ์กีฬา (Equipments)
CREATE TABLE equipments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    equipment_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    status ENUM('available', 'borrowed', 'maintenance') DEFAULT 'available',
    image_url VARCHAR(255) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- 3. ตารางการทำรายการ (Transactions)
CREATE TABLE transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    equipment_id INT NOT NULL,
    borrow_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    return_date DATETIME DEFAULT NULL,
    status ENUM('borrowing', 'returned', 'late') DEFAULT 'borrowing',
    staff_id INT NULL, -- สำหรับระบุว่าเจ้าหน้าที่คนไหนเป็นคนรับคืน
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (equipment_id) REFERENCES equipments(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Insert ข้อมูลเริ่มต้นสำหรับ Admin
INSERT INTO users (username, password, full_name, role) 
VALUES ('admin', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'System Administrator', 'admin'); 
-- Note: Password คือ 'password' (ควรเปลี่ยนทันทีหลังติดตั้ง)
