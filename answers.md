# Lab L1 
Thanakrit Thipayaroek  67116368

## Q1 · เครื่องมือ
ไม่เจอปัญหา เช็กจากบรรทัด `[√] Flutter (Channel stable)` (ติดตั้ง Flutter SDK พร้อมใช้) กับ `[√] Android toolchain` (ตั้งค่า Android SDK และยอมรับ license เรียบร้อยแล้ว)

## Q2 · Reload
- กด `r` (Hot Reload) ค่า Likes ยังเป็น 3 เหมือนเดิม เพราะ Hot Reload แค่ส่งโค้ดที่แก้เข้าไปใน Dart VM โดยเก็บค่า state เดิมไว้
- กด `R` (Hot Restart) ค่า Likes กลับไปเป็น 0 เพราะ Hot Restart ล้าง state ทั้งหมดทิ้งแล้วเริ่มรันแอปใหม่

## Q3 · โค้ดและ Git
- `_likes++` ต้องอยู่ใน `setState()` เพราะถ้าบวกค่าตัวแปรเฉยๆ Flutter จะไม่รู้ว่าต้องอัปเดตหน้าจอ `setState()` จะเป็นตัวสั่งให้เรียก `build()` ใหม่อีกรอบเพื่อให้ UI แสดงเลขล่าสุด
- Commit ที่เลือก: `Add like counter with setState` เป็น commit ที่เปลี่ยน `HomePage` จาก `StatelessWidget` เป็น `StatefulWidget` แล้วเพิ่มตัวแปร `_likes`, ฟังก์ชัน `_like()` กับปุ่ม `FilledButton`

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | เปิดแอป | title มีรหัส ไอคอน ชื่อ “Likes: 0” | แสดง AppBar รหัส 67116368 ไอคอน ชื่อ และ Likes: 0 |
| Normal | กด Like หนึ่งครั้ง | “Likes: 1” | แสดง Likes: 1 |
| Boundary | กด Like เร็ว ๆ 20 ครั้ง | “Likes: 20” ไม่มี error | แสดง Likes: 20 ไม่มี error |
| Boundary | หมุนจอเป็นแนวนอน | ยังอยู่กลางจอ ไม่ overflow | ยังอยู่กลางจอ ไม่มีแถบเหลืองดำ overflow |
| Reload | กด 3 ครั้ง แล้ว r แล้ว R | หลัง r ได้ 3 · หลัง R ได้ 0 | หลัง r ได้ 3 และหลัง R ได้ 0 |
| Failure | ปิด emulator แล้ว flutter run | “No supported devices connected.” | ขึ้นข้อความ No supported devices connected. |

## การใช้ AI
ใช้ Antigravity Gemini 4 Hydrogen 
-ช่วยวางลำดับขั้นตอนการทำงานตามใบงาน สกัดออกมาให้เข้าใจง่ายขึ้น
-แนะนำโครงสร้างโค้ด Flutter ใน lib/main.dart สำหรับ StatelessWidget, StatefulWidget และการใช้ setState()
-ช่วยตรวจสอบความถูกต้องของโค้ด และช่วยปรับแก้ปัญหาตอนเปิด Android Emulator ที่ค้างอยู่
-ช่วยจัดเรียงคำตอบใน answers.md ในรูปแบบ markdown format โดยผมเป็นคนรันทดสอบบนเครื่อง และทำ Git commit push  ด้วยมือตัวเอง
-ช่วยเช็คไฟล์ทั้งหมดที่ต้องส่งในเครื่องว่าครบตามคำสั่งหรือไม่