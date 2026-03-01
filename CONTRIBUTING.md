# 🛠 Coding Standard & Git Rules

### 1. Naming Convention
- **PHP Variables:** ใช้ `camelCase` (เช่น `$userInfo`)
- **Database Fields:** ใช้ `snake_case` (เช่น `created_at`)
- **CSS Classes:** ใช้ Tailwind Utility Classes เป็นหลัก
- **JS Functions:** ใช้ `camelCase` และต้องระบุหน้าที่ชัดเจน (เช่น `fetchEquipmentData()`)

### 2. PHP Best Practices
- ต้องใช้ **PDO Prepared Statements** ทุกครั้งเพื่อป้องกัน SQL Injection
- แยก Logic ออกจาก HTML (Separation of Concerns)

### 3. Git Commit Messages
ใช้รูปแบบ `type: message` เพื่อความง่ายในการไล่ประวัติ:
- `feat:` สำหรับฟีเจอร์ใหม่
- `fix:` สำหรับการแก้บั๊ก
- `docs:` สำหรับการแก้ไขเอกสาร
- `style:` สำหรับการปรับแต่ง CSS/UI

### 4. AJAX Response
ทุกการตอบกลับจาก Backend ต้องเป็น JSON Format เท่านั้น:
```json
{
    "status": "success",
    "message": "ดำเนินการสำเร็จ",
    "data": []
}
