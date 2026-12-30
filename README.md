# Google Maps Automotive for BYD Sealion 7 (with Snow AI Support)

> **รุ่นล่าสุด / Latest Release: `V2 (v2.0.0)`** — Google Maps Automotive `26.11.300005.E` + W-HUD + Instrument Cluster (IC) + 3D BYD Sealion 7 Icon + Morphe MicroG `8.0.1`  
> รองรับเมนูและคำบรรยายครบทั้ง **ภาษาไทย (TH)** และ **ภาษาอังกฤษ (EN)** · *Full Thai & English UI menus included.*

[![Latest Release](https://img.shields.io/github/v/release/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI?label=Latest%20Release)](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases/latest)

---

## ⚠️ ข้อจำกัดความรับผิดชอบ / Disclaimer

- โปรเจกต์นี้พัฒนาขึ้นเพื่อการทดลองและการใช้งานส่วนตัวบนรถยนต์ **BYD Sealion 7 (DiLink 5.0 / Android 11)** เท่านั้น ไม่ใช่ซอฟต์แวร์อย่างเป็นทางการของ Google หรือ BYD
- **ไม่มีการดัดแปลงระบบควบคุมการขับขี่ ระบบขับเคลื่อน หรือระบบจัดการพลังงานของตัวรถ** (อ่านค่าแบตเตอรี่/เซนเซอร์แบบ Read-Only และส่งเฉพาะข้อมูลนำทางขึ้นหน้าจอ)
- ผู้ขับขี่ต้องให้ความสำคัญกับความปลอดภัยและปฏิบัติตามกฎจราจรเป็นหลัก ห้ามปรับตั้งค่าแอปพลิเคชันขณะขับขี่ ผู้พัฒนาไม่รับผิดชอบต่อความเสียหายใดๆ ที่อาจเกิดจากการใช้งาน
- *This unofficial build is for personal use on BYD Sealion 7 only. It does not modify driving, vehicle control, or power management systems (read-only telemetry). Always prioritize road safety and never adjust settings while driving.*

---

## 📸 ภาพตัวอย่างการใช้งานจริงบน BYD Sealion 7 / Real Car Screenshots

### จอหลัก Maps `26.11` + รถ 3 มิติ BYD Sealion 7 + แถบจราจร + แบตเตอรี่ EV
![Center Navigation with 3D BYD Sealion 7](docs/screenshots/v2/v2_center_nav_sealion7.png)

### เมนูตั้งค่า `HUD และหน้าปัดรถ` & เมนูเลือก `ไอคอนรถ` (รองรับภาษาไทย / English)
| เมนู `HUD และหน้าปัดรถ` (โหมดแผนที่เล็ก) | เมนูย่อย `ป้ายเลี้ยว 3D` |
|---|---|
| ![HUD and IC Menu](docs/screenshots/v2/v2_menu_hud_ic_map.png) | ![3D Turn Card Sub-options](docs/screenshots/v2/v2_menu_hud_ic_3dlane.png) |

| เมนูเลือก `ไอคอนรถ` (ฝัง BYD Sealion 7 ออฟไลน์) | หน้าจอ IC จริง: แผนที่เล็ก (ไร้โลโก้) & ป้ายเลี้ยว 3D Multi-Lane |
|---|---|
| ![Vehicle Icon Chooser](docs/screenshots/v2/v2_menu_vehicle_icon.png) | ![IC Live Comparison](docs/screenshots/v2/v2_ic_live_comparison.png) |

---

## ✨ ฟีเจอร์และความสามารถหลัก / Features (`v2.0.0`)

- **กระจกหน้า W-HUD (Windshield HUD)**: แสดงลูกศรนำทาง ระยะทาง และชื่อถนนภาษาไทยบนกระจกหน้าอัตโนมัติขณะนำทาง
- **หน้าปัดรถหลังพวงมาลัย (Instrument Cluster / IC) ครบ 3 รูปแบบในเมนูเดียว (`HUD และหน้าปัดรถ` / `HUD and instrument cluster`)**:
  - **ป้ายเลี้ยว 3D (3D Turn Card)**: ป้ายลูกศร 3 มิติ, ลูกศรเลนถนน 3–4 เลน, หมายเลขถนน, เวลาถึงปลายทาง และ % แบตเตอรี่ (พร้อมโหมดลูกศร OEM และตัววิ่งชื่อถนนภาษาไทย)
  - **แผนที่เล็ก (Small Map)**: แผนที่ Google Maps แท้ในช่องนำทางของหน้าปัด พร้อม **Auto-Zoom ตามความเร็ว**, สีสภาพจราจรสด, สลับโหมดกลางวัน/กลางคืนอัตโนมัติ และซ่อนโลโก้เกะกะออกให้ดูสะอาดตา
  - **แผนที่เต็มจอ (Full Map `1920×720`)**: แผนที่ Google Maps แท้เต็มหน้าปัด
- **ไอคอนรถ 3 มิติ `BYD Sealion 7 (สีเงิน)` ฝังในแอปพร้อมใช้ทันที (Offline Ready)**:
  - แสดงรถ 3 มิติ BYD Sealion 7 ทั้งบนจอหลักและจอ IC โดยไม่ต้องต่อเซิร์ฟเวอร์ภายนอก (และยังเลือก ลูกศร / รถเก๋ง / SUV / รถกระบะ จาก Google ได้)
- **หน้าจอนำทาง Maps `26.11` รุ่นใหม่**:
  - ซ่อนปุ่มซูมอัตโนมัติ, การ์ดเวลาถึงชิดขอบจอ, แถบสีสภาพจราจร + เวลาที่รถติดเพิ่ม `(+N นาที)`
  - ตึก 3 มิติ (3D Buildings), ป้ายจำกัดความเร็ว, สลับโหมดกลางวัน/กลางคืนตามไฟหน้าหรือเวลา, ทางลัดบ้าน/ที่ทำงาน
- **EV Telemetry, Floating Window & Send to car**:
  - อ่าน % แบตเตอรี่รถและคาดการณ์ % แบตเตอรี่เมื่อถึงจุดหมาย พร้อมไอคอนแบตเตอรี่มุมจอ
  - **หน้าต่างลอย (Floating Window)**: แสดงแผนที่ย่อเมื่อสลับไปแอปอื่น (ไม่บังกล้องถอยหลัง)
  - **Send to car**: ส่งสถานที่จาก Google Maps บนมือถือเข้าจอรถได้ทันที
- **รองรับ Snow AI & อัปเดตออนไลน์แบบถามยืนยัน (In-App OTA)**:
  - มีสวิตช์ปิดตัวดักนำทางของ Snow AI (`NavListener`) กันชนกันบนจอ IC/W-HUD ขณะที่ยังสั่งค้นหาผ่าน Snow AI ได้ปกติ
  - แจ้งเตือนเมื่อมีเวอร์ชันใหม่พร้อมให้ผู้ใช้เลือก **อัปเดตเลย** หรือ **ไว้ทีหลัง** ทุกครั้ง

---

## 📋 ความต้องการของระบบ & ข้อควรระวังสำคัญ / Requirements & Important Notes

1. **รถยนต์ที่รองรับ / Supported Car**: BYD Sealion 7 (DiLink 5.0 / Android 11, ARM64)
2. **จำเป็นต้องใช้ Morphe MicroG `8.0.1` / Requires Morphe MicroG `8.0.1`**:
   - ดาวน์โหลดได้จาก [Morphe MicroG 8.0.1](https://github.com/MorpheApp/MicroG-RE/releases/tag/8.0.1) (`microg-8.0.1-icon-arm64-v8a.apk`)
   - **ไม่รองรับ MicroG `7.3.0` ของ V1** — หากอัปเกรดจาก V1 (`v1.0.0.x`) ให้อัปเดต MicroG เป็น `8.0.1` ก่อน แล้วจึงติดตั้ง APK `v2.0.0` ทับได้เลย (บัญชี Google, สถานที่ติดดาว และ Serial เครื่องจะอยู่ครบ)
   - **สำคัญมาก (Location Permissions)**: หลังติดตั้ง Morphe MicroG `8.0.1` ต้องอนุญาตสิทธิ์ตำแหน่ง (**Location: Always Allow**) ให้กับ `Morphe MicroG` มิฉะนั้น Google Maps `26.11` จะค้างวนที่หน้าต้อนรับ
   - ปิด **Disable Autostart** ให้ทั้ง `Morphe MicroG` และ `Maps` ในการตั้งค่าของรถ
3. **สิทธิ์แสดงทับแอปอื่น (`SYSTEM_ALERT_WINDOW`)**: เปิดสิทธิ์ **"แสดงทับแอปอื่น"** ให้แอป `Maps` เพื่อให้หน้าปัด IC และหน้าต่างลอยทำงานได้สมบูรณ์
4. **การแยกช่องอัปเดต V1 / V2**: ช่องอัปเดต OTA ของ V1 (`v1.x`) และ V2 (`v2.x`) แยกจากกันโดยสมบูรณ์ เครื่องที่ยังใช้ V1 จะไม่ถูกบังคับอัปเดตข้ามมา V2
5. **แอปเสริมในชุด Release (`v2.0.0`)**: แนบไฟล์ **Morphe YouTube (`v21.35.448`)** และ **Morphe YouTube Music (`v9.35.54`)** ไว้ให้ในหน้า Releases สำหรับติดตั้งใช้งานร่วมกับ Morphe MicroG `8.0.1` ได้ทันที

---

## 📥 ดาวน์โหลด & คู่มือการติดตั้ง / Download & User Guide

- ดาวน์โหลด APK ล่าสุด, แอปเสริม YouTube / YouTube Music และคู่มือ PDF ฉบับละเอียด (ไทย/อังกฤษ) ได้ที่หน้า **[Releases](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases/latest)**

---

## 🙏 เครดิตและคำขอบคุณ / Credits

- **คุณแฟรงก์ (`fangkampanat`)**: เจ้าของโปรเจกต์ต้นทาง [`google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches) (**v0.3.1**) สำหรับฐานแพตช์ Google Maps Automotive บนรถยนต์ BYD
- **Morphe Team**: ผู้พัฒนา [`Morphe Desktop`](https://github.com/MorpheApp/morphe-desktop), [`Morphe MicroG (8.0.1)`](https://github.com/MorpheApp/MicroG-RE) และชุดแพตช์ YouTube / YouTube Music
