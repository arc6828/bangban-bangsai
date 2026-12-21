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
   - ข้อความอังกฤษ / ตัวเลข / เครื่องหมาย Latin → **ไม่ใส่ `<w:cs/>`**
   - ⚠️ **ข้อควรระวังเรื่องช่องว่างระหว่างคำไทย:** regex แบบ `r"([\u0E00-\u0E7F]+)"` จะหั่นช่องว่างระหว่างคำไทยออกเป็น run ว่างแบบ non-CS จำนวนมาก (พบ 216 runs ใน `paper-st-udru_v2.docx`) ทำให้ Word มองเป็นช่องว่างแบบ Latin และยืดระยะต่างจากช่องว่างไทยเวลาใช้ `thaiDistribute` ควรทดสอบแยกเฉพาะช่วงที่ติดอักษรอังกฤษ/ตัวเลขจริง หรือคง `xml:space="preserve"` ให้ครบทุก `<w:t>` ที่มีช่องว่างนำหน้า/ต่อท้าย
2. **กำหนดภาษาทั้งใน `word/styles.xml` และใน `<w:rPr>` ของทุก run:**
   ```xml
   <w:lang w:val="en-US" w:bidi="th-TH"/>
   ```
   - ใส่ใน `<w:docDefaults>` ของ `word/styles.xml` **และ** ใน `<w:rPr>` ของทุก run ใน `document.xml` / `header*.xml` / `footer*.xml`
   - ตั้ง `w:rFonts` ให้ครบทั้ง 4 ค่า (`ascii`, `hAnsi`, `cs`, `eastAsia`) และจับคู่ `sz`/`szCs`, `b`/`bCs`, `i`/`iCs` ให้ตรงกันเสมอ
3. **ต้องมี `word/settings.xml` (อย่าลบ/ลืมสร้างตอน generate `.docx` จากศูนย์):**
   - ตัวอย่างปัญหาที่เจอจริงใน `paper-st-udru_v2.docx`: ไม่มี `word/settings.xml` และ `word/fontTable.xml` เลย ส่วน `paper-st-udru.docx` มี `compatibilityMode="12"` (Word 2007) ทำให้การตัดบรรทัดและการกระจายไทยไม่ตรงกับ Word รุ่นใหม่
   - ควรมี `word/settings.xml` ที่ผูกกับ `word/_rels/document.xml.rels` และ `[Content_Types].xml` พร้อมแท็กต่อไปนี้:
     ```xml
     <w:characterSpacingControl w:val="doNotCompress"/>
     <w:compat>
       <w:applyBreakingRules/>
       <w:compatSetting w:name="compatibilityMode" w:uri="http://schemas.microsoft.com/office/word" w:val="15"/>
       <w:compatSetting w:name="useWord2013TrackBottomHyphenation" w:uri="http://schemas.microsoft.com/office/word" w:val="1"/>
     </w:compat>
     <w:themeFontLang w:val="en-US" w:bidi="th-TH"/>
     ```
4. **เลือกค่า `<w:jc>` ให้เหมาะกับแต่ละส่วน:**
   - ย่อหน้าเนื้อหาภาษาไทย → `w:val="thaiDistribute"` *(ต้องมี `<w:cs/>` และ `<w:lang w:bidi="th-TH"/>` คู่กันเสมอ)*
   - `Abstract` / เนื้อหาภาษาอังกฤษล้วน → `w:val="both"` (Justify ปกติ)
   - `เอกสารอ้างอิง` (มี DOI / URL ยาว) → `w:val="left"` แบบ hanging indent
5. **รักษาลำดับลูกของ `<w:rPr>` ตามสเปก ECMA-376:**
   - ลำดับที่ถูกต้อง: `rFonts` → `b` → `bCs` → `i` → `iCs` → `color` → `sz` → `szCs` → `highlight` → `vertAlign` → `cs` → `lang`
   - ถ้าวางสลับลำดับ Word อาจแจ้งไฟล์เสียหรือเพิกเฉยต่อบาง property

## 4. ตัวอย่าง Regex Python สำหรับแยก Run
```python
import re

THAI_SPLIT_RE = re.compile(r"([\u0E00-\u0E7F]+)")

def is_thai(seg: str) -> bool:
    return bool(re.search(r"[\u0E00-\u0E7F]", seg))
```

## 5. ข้อควรระวังเพิ่มเติม & Checklist ตรวจหลังสร้างไฟล์
- หากแก้ไขไฟล์ `.docx` ที่มีอยู่แล้วด้วย `xml.etree.ElementTree` ให้ **register และ merge `xmlns:*` ทุกตัว** จาก `<w:document>` ต้นฉบับเสมอ เพื่อไม่ให้ `mc:Ignorable` ขาด namespace แล้ว Word แจ้งเตือนไฟล์เสีย
- หลังสร้าง/แก้ไขไฟล์ทุกครั้ง ให้เช็ก:
  1. `zipfile.testzip() is None`
  2. มี `word/settings.xml` (พร้อม `themeFontLang` + `compatibilityMode=15`) และผูกไว้ใน `[Content_Types].xml` + `word/_rels/document.xml.rels`
  3. Mixed Thai+Latin runs = `0`, Thai-only runs without `<w:cs/>` = `0`, non-Thai runs with `<w:cs/>` = `0`
  4. `<w:lang w:val="en-US" w:bidi="th-TH"/>` มีครบใน `<w:rPr>` ทุก run และ `<w:rPr>` เรียงลำดับถูกต้องตาม ECMA-376
  5. `b`/`bCs`, `i`/`iCs`, `sz`/`szCs` ตรงกัน และ `<w:t>` ที่มีช่องว่างนำหน้า/ต่อท้ายมี `xml:space="preserve"` ครบ
