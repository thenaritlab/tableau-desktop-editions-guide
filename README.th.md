🌐 **Language:** [ไทย](README.th.md) · [English](README.en.md) · [日本語](README.ja.md)

# คู่มือเปรียบเทียบ Tableau Desktop ทั้ง 3 Edition

> Public Edition vs. Free Edition vs. Professional Edition (Creator) — คู่มือกลาง ๆ เพื่อเลือก Edition ที่เหมาะกับคุณ

---

## 1. สรุปสั้น (TL;DR)

- **กำลังเรียน Tableau หรือสร้าง portfolio สาธารณะ?** → **Public Edition** ฟรี รองรับสูงสุด 15M rows publish ขึ้น Tableau Public ได้ แต่ห้ามใช้เชิงพาณิชย์
- **ต้องวิเคราะห์ข้อมูลส่วนตัวหรือข้อมูลบริษัทบนเครื่องตัวเอง?** → **Free Edition** ฟรีถาวร ไม่จำกัด rows connector ครบ ใช้เชิงพาณิชย์ได้ แต่ publish หรือแชร์ไม่ได้
- **ต้อง publish และทำงานร่วมกันบน Tableau Cloud / Server?** → **Professional Edition** ผ่าน Creator license แบบเสียเงิน
- ทั้ง 3 Edition ใช้ **authoring engine ตัวเดียวกัน** — chart, dashboard, calculation, map ทำงานเหมือนกันทุกอย่าง
- **จุดเริ่มต้นที่แนะนำสำหรับคนส่วนใหญ่และทีมเล็ก: Free Edition** อัปเกรดเมื่อจำเป็นต้องแชร์เท่านั้น

---

## 2. ตารางเปรียบเทียบด่วน

| มิติ | Tableau Desktop **Public Edition** | Tableau Desktop **Free Edition** | Tableau Desktop **Professional Edition** |
|---|---|---|---|
| ราคา / ประเภท license | ✅ ฟรี (ไม่ใช่เชิงพาณิชย์) | ✅ ฟรี — ไม่มี trial ไม่หมดอายุ ไม่ต้องใช้บัตรเครดิต | ⚠️ เสียเงิน — รวมอยู่ใน Creator license (ราคาตั้ง ≈ US$75/user/เดือน Standard, US$115 Enterprise คิดรายปี — ตรวจสอบที่หน้า pricing) |
| กลุ่มผู้ใช้เป้าหมาย | ผู้เรียน นักศึกษา นักเล่าเรื่องด้วยข้อมูลสาธารณะ | บุคคล **และธุรกิจ** ที่วิเคราะห์ข้อมูลส่วนตัวบนเครื่อง | ทีมที่ต้อง publish แชร์ และ govern content |
| Data source และ connector | ⚠️ จำกัด: Google Drive, JSON, Excel 2007+, OData, PDF, spatial, statistical, text files | ✅ connector ครอบคลุม (ไฟล์ database cloud) — ❌ ไม่รองรับ published data source บน Cloud/Server | ✅ ทุก connector รวม published data source |
| ปริมาณข้อมูล / จำกัด rows | ⚠️ 15M rows ต่อ data source | ✅ ไม่จำกัด | ✅ ไม่จำกัด |
| ที่บันทึกไฟล์ | ✅ Local `.twb` / `.twbx` | ✅ Local `.twb` / `.twbx` | ✅ Local + Cloud/Server |
| ความเป็นส่วนตัว | ⚠️ ไฟล์ local เป็นส่วนตัว แต่สิ่งที่ publish จะ **เป็นสาธารณะ** | ✅ ส่วนตัวทั้งหมด — ข้อมูลไม่ออกจากเครื่อง | ✅ ส่วนตัว พร้อม permission และ governance |
| Publish ขึ้น Tableau Public | ✅ | ❌ | ✅ |
| Publish ขึ้น Tableau Cloud / Server | ❌ | ❌ | ✅ |
| แชร์ packaged workbook (.twbx) ให้ผู้อื่น | ❌ | ❌ | ✅ |
| Live data refresh | ⚠️ Google Drive เท่านั้น อัตโนมัติทุก 24 ชม. | ✅ | ✅ |
| Cloud storage | ✅ 10 GB บน Tableau Public | ❌ | ✅ Tableau Cloud / Server (ถ้ามี license) |
| Advanced authoring (LOD, table calc, parameter, action, story) | ✅ | ✅ | ✅ |
| ฟีเจอร์ AI / Agent / Pulse | ❌ (เป็นฟีเจอร์ฝั่ง Cloud) | ❌ (เป็นฟีเจอร์ฝั่ง Cloud) | ⚠️ ผ่าน Tableau Cloud / Tableau+ (ตรวจสอบสิทธิ์) |
| Collaboration และ governance | ⚠️ public profile เท่านั้น | ❌ | ✅ project, permission, subscription, alert |
| ใช้งาน offline | ✅ | ✅ | ✅ |
| ใช้เชิงพาณิชย์ได้? | ❌ | ✅ | ✅ |
| Support | ⚠️ knowledge base, docs, community forum | ⚠️ knowledge base, docs, community forum | ✅ technical support ตามข้อตกลง license |
| use case ทั่วไป | portfolio, งานเรียน, data journalism สาธารณะ | วิเคราะห์ส่วนตัว, รายงาน SMB, POC, ทดลองก่อนซื้อ | enterprise BI, governed dashboard, embedded analytics |

คำอธิบาย: ✅ มี · ⚠️ จำกัด / มีเงื่อนไข · ❌ ไม่มี

---

## 3. เจาะลึกแต่ละ Edition

### 3.1 Tableau Desktop Public Edition

**คืออะไร** — desktop client ฟรีที่ผูกกับแพลตฟอร์มชุมชน Tableau Public เดิมชื่อ "Tableau Public Desktop"

**เหมาะกับใคร** — นักศึกษา ผู้หางาน ผู้สนใจทั่วไป และนักข่าวที่ทำงานกับข้อมูลที่เผยแพร่ได้

**จุดแข็ง**
- authoring ครบทุกฟีเจอร์ ไม่มีค่าใช้จ่าย
- publish ขึ้น gallery ระดับโลก embed viz บนเว็บตัวเองได้
- cloud storage 10 GB รองรับผู้ชมระดับล้านคน
- คลัง dashboard สาธารณะใหญ่ที่สุดให้ศึกษา

**ข้อจำกัด**
- ไม่อนุญาตให้ใช้เชิงพาณิชย์
- connector จำกัดเฉพาะไฟล์ Google Drive และ OData
- จำกัด 15M rows ต่อ data source
- live refresh ได้เฉพาะ Google Drive ทุก 24 ชั่วโมง
- สิ่งที่ publish ทุกคนมองเห็น

**ค่าใช้จ่าย / license** — ฟรี ต้องมี Tableau Public account

### 3.2 Tableau Desktop Free Edition

**คืออะไร** — Tableau Desktop รุ่นฟรี ไม่หมดอายุ สำหรับการวิเคราะห์บนเครื่อง อยู่ตรงกลางระหว่าง Public กับ Professional

**เหมาะกับใคร** — ทุกคน ทั้งบุคคลและธุรกิจ ที่ต้องวิเคราะห์ข้อมูลที่เปิดเผยไม่ได้ หรือเกินข้อจำกัดด้าน connector และ rows ของ Public Edition

**จุดแข็ง**
- authoring engine เดียวกับรุ่นเสียเงิน: dashboard, map, LOD, table calc, forecasting, R/Python integration
- เชื่อมต่อ database และ cloud source ได้ ไม่ใช่แค่ไฟล์
- ไม่จำกัด rows
- live connection และ extract refresh ได้ปกติ
- ใช้เชิงพาณิชย์ได้
- ไม่มี trial ไม่หมดอายุ ไม่ต้องกรอกข้อมูลชำระเงิน

**ข้อจำกัด**
- publish ขึ้น Tableau Public, Tableau Cloud หรือ Tableau Server ไม่ได้
- แชร์ packaged workbook ให้ผู้ใช้อื่นไม่ได้
- เชื่อมต่อ published data source บน Cloud/Server ไม่ได้
- ไม่มีฟีเจอร์ฝั่ง Cloud (Pulse, Agent, subscription)
- support จำกัดที่ knowledge base, documentation และ community forum

**ค่าใช้จ่าย / license** — ฟรี ต้องกรอกฟอร์มลงทะเบียนตอนเปิดครั้งแรก

### 3.3 Tableau Desktop Professional Edition (Creator)

**คืออะไร** — Tableau Desktop เวอร์ชันเต็ม ปลดล็อกด้วยการ activate **Creator** license แบบเสียเงิน ซึ่งรวม Tableau Prep Builder และที่นั่งบน Tableau Cloud หรือ Server ด้วย

**เหมาะกับใคร** — analyst และทีมที่ต้อง publish ตั้งเวลา แชร์ และ govern content ทั่วองค์กร

**จุดแข็ง**
- ทุกอย่างใน Free Edition บวก publish ขึ้น Cloud/Server และ Tableau Public
- แชร์ไฟล์ `.twbx` ให้เพื่อนร่วมงาน
- เชื่อมต่อ published data source ที่ govern แล้ว
- เข้าถึงฟีเจอร์ Cloud: Pulse, Agent, subscription, data alert (ขึ้นกับแผน)
- technical support ทางการ

**ข้อจำกัด**
- ต้องจ่าย subscription รายปี ทุก deployment ต้องมี Creator อย่างน้อย 1 ที่นั่ง
- ราคาต่างกันตามแผน (Standard / Enterprise / Tableau+) และรูปแบบ (Cloud / Server)

**ค่าใช้จ่าย / license** — เสียเงิน แหล่งข้อมูลภายนอกรายงาน ≈ US$75/user/เดือน (Cloud Standard) ถึง US$115 (Enterprise) คิดรายปี **ยืนยันที่[หน้า pricing ทางการ](https://www.tableau.com/pricing)**

---

## 4. แนวทางตัดสินใจ

```mermaid
flowchart TD
    A[ต้อง publish หรือแชร์ dashboard<br>ให้คนอื่นไหม?] -->|ใช่| B{ข้อมูลเป็นสาธารณะได้ไหม?}
    A -->|ไม่| F[✅ Tableau Desktop Free Edition]
    B -->|ได้ และไม่ใช่เชิงพาณิชย์| P[Tableau Desktop Public Edition]
    B -->|ไม่ได้ หรือเป็นงานบริษัท| C[Tableau Desktop Professional Edition<br>Creator license]
    F -->|ภายหลังต้องแชร์?| C
```

**สรุปเป็นคำพูด**

- ถ้า **ไม่ต้องแชร์** → Free Edition
- ถ้าต้องแชร์งานที่ **เป็นสาธารณะและไม่ใช่เชิงพาณิชย์** → Public Edition
- ถ้าต้องแชร์งานที่ **เป็นส่วนตัวหรืองานธุรกิจ** → Professional Edition
- ถ้า **ไม่แน่ใจ** → เริ่มที่ Free Edition workbook เปิดใน Professional ได้ทันทีในภายหลัง

---

## 5. ทำไมควรเริ่มที่ Tableau Desktop Free Edition

1. **ไม่มีค่าใช้จ่าย ไม่มีเส้นตาย** ต่างจาก trial 14 วัน ไม่มีวันหมดอายุ ประเมินได้ตามจังหวะตัวเอง
2. **ข้อมูลจริง connector จริง** ทดสอบกับ database จริงของคุณได้ (PostgreSQL, SQL Server, Snowflake ฯลฯ) ไม่ใช่แค่ไฟล์ตัวอย่าง
3. **ไม่มีเพดาน rows** ข้อจำกัด 15M rows ของ Public Edition ไม่มีผล
4. **ส่วนตัวโดยออกแบบ** ไม่มีอะไรถูก upload ไปไหน เหมาะกับข้อมูลธุรกิจที่เป็นความลับ
5. **ทักษะเดียวกัน** ทุกเทคนิค chart, calculation, dashboard ใช้ต่อกับ Professional Edition ได้ 1:1
6. **ตัดสินใจซื้อได้ดีกว่า** ทีมพิสูจน์คุณค่าบนเครื่องได้ก่อนตัดสินใจซื้อ Creator license

**ข้อจำกัดที่ต้องพูดตรง ๆ** — Free Edition เป็นเครื่องมือ *ผู้ใช้เดียว* เมื่อใดที่ต้องส่ง dashboard ให้เพื่อนร่วมงาน ตั้งเวลา refresh บน server หรือเชื่อมต่อ governed data source คุณโตเกิน Free Edition แล้ว ซึ่งเป็นความตั้งใจของผู้ผลิต: มันคือทางเข้า ไม่ใช่จุดหมาย

---

## 6. เส้นทางอัปเกรด: Free → Professional

| สิ่งที่มี | ย้ายตามไปได้? |
|---|---|
| workbook `.twb` / `.twbx` | ✅ เปิดใน Professional Edition ได้ทันที |
| calculated field, parameter, set, LOD | ✅ ไม่เปลี่ยน |
| data source connection | ✅ connector เดียวกัน อาจต้องกรอก credential ใหม่ |
| extract (`.hyper`) | ✅ ใช้ต่อได้ |
| ประวัติการ publish | ❌ Free Edition ไม่มีอยู่แล้ว |
| content บน Cloud/Server | ❌ ต้อง publish ครั้งแรกหลัง activate |

**วิธีอัปเกรด** — ซื้อ Creator license แล้ว activate ในตัวติดตั้ง Tableau Desktop เดิม ไม่ต้องติดตั้งใหม่หรือแปลงไฟล์

---

## 7. คำถามที่พบบ่อย

**Q1. Free Edition คือ trial ใช่ไหม?**
ไม่ใช่ ไม่มีวันหมดอายุและไม่ต้องกรอกข้อมูลชำระเงิน

**Q2. ใช้ Free Edition ในที่ทำงานได้ไหม?**
ได้ เอกสารทางการระบุว่าสำหรับ "individuals or businesses" ในขณะที่ Public Edition ห้ามใช้เชิงพาณิชย์

**Q3. เชื่อม Free Edition กับ database ของบริษัทได้ไหม?**
ได้ รองรับ database และ cloud source ยกเว้นเฉพาะ *published* data source บน Tableau Cloud/Server

**Q4. ส่ง `.twbx` ที่สร้างใน Free Edition ให้เพื่อนร่วมงานได้ไหม?**
Free Edition ไม่รองรับการแชร์ packaged workbook ให้ผู้ใช้อื่น ต้องใช้ Professional Edition

**Q5. portfolio บน Public Edition จะเป็นอย่างไรถ้าเปลี่ยนมาใช้ Free Edition?**
ไม่มีผล Tableau Public profile ยังอยู่ เพียงแต่ Free Edition publish content ใหม่ขึ้นไปไม่ได้

**Q6. Free กับ Professional มีฟีเจอร์ chart เหมือนกันไหม?**
เหมือนกัน authoring engine เดียวกัน ต่างกันที่ connectivity การแชร์ และ support

**Q7. มี edition สำหรับนักศึกษาไหม?**
นักศึกษาและอาจารย์จะถูกนำไปที่ Public Edition ผ่าน Tableau Academic Programs ตรวจสอบเงื่อนไขปัจจุบันที่หน้า academic

**Q8. Edition ใดมี Tableau Pulse หรือ Tableau Agent?**
ทั้ง Public และ Free ไม่มี ฟีเจอร์เหล่านี้อยู่บน Tableau Cloud สำหรับแผนเสียเงินที่มีสิทธิ์

---

## 8. แหล่งอ้างอิงทางการ

- [Tableau Desktop Public Edition, Free Edition, and Professional Edition Feature Comparison](https://help.tableau.com/current/pro/desktop/en-us/desktop_comparison.htm) — แหล่งหลักของตารางเปรียบเทียบ
- [Get Tableau Desktop Free Edition](https://www.tableau.com/products/desktop-free/download)
- [Welcome to Tableau Desktop (Free)](https://www.tableau.com/learn/welcome-tableau-desktop-free)
- [Tableau Public](https://www.tableau.com/products/public)
- [Tableau Pricing](https://www.tableau.com/pricing)
- [Tableau Desktop Technical Specifications](https://www.tableau.com/products/techspecs)
- [Tableau Academic Programs](https://www.tableau.com/academic/students)

---

## 9. Changelog และข้อสงวนสิทธิ์

| วันที่ | การเปลี่ยนแปลง |
|---|---|
| 2026-08-31 | เผยแพร่ครั้งแรก ตรวจสอบกับหน้าเปรียบเทียบทางการของ Tableau Help |

**ตรวจสอบล่าสุด: 2026-08-31** ฟีเจอร์ ขอบเขต edition และราคาของ Tableau เปลี่ยนแปลงได้ตลอด คู่มือนี้ดูแลโดยชุมชนและไม่เกี่ยวข้องกับ Salesforce กรุณายืนยันข้อมูลปัจจุบันที่ tableau.com ก่อนตัดสินใจเรื่อง license
