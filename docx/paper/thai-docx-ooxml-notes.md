# โน้ตแก้ปัญหา `thaiDistribute` ยืดแปลก ๆ เมื่อสร้างไฟล์ Word (`.docx`) ภาษาไทยด้วยโค้ด

> ปัญหานี้เจอบ่อยเวลาใช้ Python (`xml.etree.ElementTree` / `python-docx`) สร้างไฟล์ `.docx` ที่มี **ภาษาไทยปนภาษาอังกฤษหรือตัวเลข** แล้วจัดแบบกระจายไทย (`thaiDistribute`)

## 1. อาการที่พบ
- เมื่อเปิดใน Microsoft Word ข้อความภาษาไทยที่มีคำภาษาอังกฤษ ตัวเลข หรือวงเล็บปนอยู่จะ**ยืดช่องว่าง/ตัวอักษรห่างผิดปกติ**
- แม้จะตั้ง `<w:jc w:val="thaiDistribute"/>` แล้วก็ตาม

## 2. สาเหตุที่แท้จริง (Root Cause)
- Microsoft Word แยกการตัดคำและการเฉลี่ยระยะภาษาไทยด้วยแท็ก **`<w:cs/>` (Complex Script)** ภายใน `<w:rPr>`
- ถ้าสร้าง `<w:r>` ก้อนเดียวปนไทย+อังกฤษโดย**ไม่มี `<w:cs/>`** Word จะมองข้อความไทยเป็น Latin ปกติ ทำให้การจัด `thaiDistribute` พัง

## 3. วิธีแก้ที่ถูกต้อง (Checklist)
1. **แยก run (`<w:r>`) ระหว่างภาษาไทยกับภาษาอังกฤษ/ตัวเลข:**
   - ข้อความไทย (`\u0E00–\u0E7F`) → **ใส่ `<w:cs/>`** ใน `<w:rPr>`
   - ข้อความอังกฤษ / ตัวเลข / ช่องว่าง / เครื่องหมาย → **ไม่ใส่ `<w:cs/>`**
2. **กำหนดภาษาเริ่มต้นใน `word/styles.xml` (`<w:docDefaults>`):**
   ```xml
   <w:lang w:val="en-US" w:bidi="th-TH"/>
   ```
3. **เลือกค่า `<w:jc>` ให้เหมาะกับแต่ละส่วน:**
   - ย่อหน้าเนื้อหาภาษาไทย → `w:val="thaiDistribute"` *(ต้องมี `<w:cs/>` คู่กันเสมอ)*
   - `Abstract` / เนื้อหาภาษาอังกฤษล้วน → `w:val="both"` (Justify ปกติ)
   - `เอกสารอ้างอิง` (มี DOI / URL ยาว) → `w:val="left"` แบบ hanging indent

## 4. ตัวอย่าง Regex Python สำหรับแยก Run
```python
import re

THAI_SPLIT_RE = re.compile(r"([\u0E00-\u0E7F]+)")

def is_thai(seg: str) -> bool:
    return bool(re.search(r"[\u0E00-\u0E7F]", seg))
```

## 5. ข้อควรระวังเพิ่มเติม
- หากแก้ไขไฟล์ `.docx` ที่มีอยู่แล้วด้วย `xml.etree.ElementTree` ให้ **register และ merge `xmlns:*` ทุกตัว** จาก `<w:document>` ต้นฉบับเสมอ เพื่อไม่ให้ `mc:Ignorable` ขาด namespace แล้ว Word แจ้งเตือนไฟล์เสีย
- หลังสร้างไฟล์ทุกครั้ง ให้เช็ก `zipfile.testzip() is None` และนับจำนวน `<w:cs/>` tags ใน `word/document.xml`
