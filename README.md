# Google Maps Automotive for BYD Sealion 7 (with Snow AI Support)

> รองรับเมนูและคำบรรยายครบทั้ง **ภาษาไทย (TH)** และ **ภาษาอังกฤษ (EN)** · *Full Thai & English UI menus included.*

### 📥 ดาวน์โหลดเวอร์ชันล่าสุด / Latest Releases (แยกสาย V2 / V1)

| สายเวอร์ชัน / Channel | รุ่นล่าสุด / Latest | ข้อกำหนด / Requires | จุดเด่น / Highlights | ดาวน์โหลด / Download |
|---|---|---|---|---|
| 🟢 **V2 (แนะนำ / Recommended)** | **`v2.0.4`** | **Morphe MicroG `8.0.1`** | Maps `26.11`, **แจ้งเตือนกล้องจับความเร็ว + หมุดกล้องบนแผนที่ 2 จอ**, หน้าตั้งค่า **6 หมวด OEM**, ปุ่มลัด `IC`, หน้าจอดู CPU/ความร้อน, รถ 3 มิติ **BYD Sealion 7** (`69.30 MB` ARM64) | [![Download V2](https://img.shields.io/badge/Download-V2%20(v2.0.4)-16a34a?style=for-the-badge)](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases/tag/v2.0.4) |
| 🔵 **V1 (Legacy)** | **`v1.0.0.8`** | **MicroG `7.3.0`** | Maps `26.10`, W-HUD, หน้าปัด IC MapLibre & ป้าย 3D, แยกช่อง OTA ถาวร (`68.28 MB` ARM64) | [![Download V1](https://img.shields.io/badge/Download-V1%20(v1.0.0.8)-2563eb?style=for-the-badge)](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases/tag/v1.0.0.8) |

> 📦 **คู่มือ PDF (ไทย/อังกฤษ) & แอปเสริม YouTube / YouTube Music (สำหรับ V2 + MicroG `8.0.1`)**: ดาวน์โหลดได้จากหน้า **[Release v2.0.0](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases/tag/v2.0.0)** · หรือดูทั้งหมดที่ **[All Releases](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases)**

---

## ⚠️ ข้อจำกัดความรับผิดชอบ / Disclaimer

- โปรเจกต์นี้พัฒนาขึ้นเพื่อการทดลองและการใช้งานส่วนตัวบนรถยนต์ **BYD Sealion 7 (DiLink 5.0 / Android 11)** เท่านั้น ไม่ใช่ซอฟต์แวร์อย่างเป็นทางการของ Google หรือ BYD
- **ไม่มีการดัดแปลงระบบควบคุมการขับขี่ ระบบขับเคลื่อน หรือระบบจัดการพลังงานของตัวรถ** (อ่านค่าแบตเตอรี่/เซนเซอร์แบบ Read-Only และส่งเฉพาะข้อมูลนำทางขึ้นหน้าจอ)
- ผู้ขับขี่ต้องให้ความสำคัญกับความปลอดภัยและปฏิบัติตามกฎจราจรเป็นหลัก ห้ามปรับตั้งค่าแอปพลิเคชันขณะขับขี่ ผู้พัฒนาไม่รับผิดชอบต่อความเสียหายใดๆ ที่อาจเกิดจากการใช้งาน
- *This unofficial build is for personal use on BYD Sealion 7 only. It does not modify driving, vehicle control, or power management systems (read-only telemetry). Always prioritize road safety and never adjust settings while driving.*

---

## 📸 ภาพตัวอย่างการใช้งานจริงบน BYD Sealion 7 / Real Car Screenshots

### หมุดกล้องจับความเร็วบนแผนที่ (จอกลาง + จอ IC) & หน้าตั้งค่าใหม่ 6 หมวด OEM (`v2.0.4`)
| หมุดกล้องจับความเร็วบนแผนที่ (มอเตอร์เวย์สาย 7) | หน้าตั้งค่าจัดหมวดใหม่ 6 หมวดหลักแบบ OEM |
|---|---|
| ![Speed Camera Map Pins](docs/screenshots/v2/v204_map_pins_mw7.png) | ![Redesigned 6-Category Settings](docs/screenshots/v2/v204_settings_6cat.png) |

| เมนูตั้งค่า `กล้องจับความเร็ว` (พร้อมสวิตช์หมุด 2 จอ) | หน้าต่างดูประสิทธิภาพเครื่องและความร้อน (`CPU / FPS`) |
|---|---|
| ![Speed Camera Settings](docs/screenshots/v2/v204_speedcam_menu.png) | ![Performance & Thermal Monitor](docs/screenshots/v2/v204_perf_monitor.png) |

### จอหลัก Maps `26.11` + รถ 3 มิติ BYD Sealion 7 + W-HUD & หน้าปัด IC
![Center Navigation with 3D BYD Sealion 7](docs/screenshots/v2/v2_center_nav_sealion7.png)

| เมนู `HUD และหน้าปัดรถ` (โหมดแผนที่เล็ก) | เมนูย่อย `ป้ายเลี้ยว 3D` |
|---|---|
| ![HUD and IC Menu](docs/screenshots/v2/v2_menu_hud_ic_map.png) | ![3D Turn Card Sub-options](docs/screenshots/v2/v2_menu_hud_ic_3dlane.png) |

| เมนูเลือก `ไอคอนรถ` (ฝัง BYD Sealion 7 ออฟไลน์) | หน้าจอ IC จริง: แผนที่เล็ก (ไร้โลโก้) & ป้ายเลี้ยว 3D Multi-Lane |
|---|---|
| ![Vehicle Icon Chooser](docs/screenshots/v2/v2_menu_vehicle_icon.png) | ![IC Live Comparison](docs/screenshots/v2/v2_ic_live_comparison.png) |

---

## ✨ ฟีเจอร์และความสามารถหลัก / Features (`V2` — ล่าสุด `v2.0.4`)

- **แจ้งเตือนกล้องจับความเร็ว & หมุดกล้องบนแผนที่ 2 จอ** *(ใหม่ใน `v2.0.4`)*:
  - แจ้งเตือนทั้งตอนนำทางและตอนขับปกติ (Free Drive) ด้วยการ์ดบนจอกลาง, ป้ายวงกลมแดงกะพริบบนจอหน้าปัด IC, เสียงพูดไทย/อังกฤษ และเสียงปิ๊บเตือนระยะ
  - แสดงหมุด **`📷 + ตัวเลขความเร็ว`** บนแผนที่ทั้งจอกลางและจอ IC (ขณะนำทางแสดงเฉพาะกล้องบน **เส้นทางสีฟ้า** และขณะไม่ได้นำทางแสดงกล้องรอบๆ ทั้งหมด) พร้อมสวิตช์เปิด/ปิดแยก 2 จอ
- **จัดหมวดหมู่หน้าตั้งค่าใหม่ 6 หมวดหลักสไตล์ OEM** *(ใหม่ใน `v2.0.4`)*: `HUD และหน้าปัดรถ`, `กล้องจับความเร็ว`, `แบตเตอรี่และ EV` (รวมตัวกรอง EV และการชำระเงินไว้ด้วยกัน), `แผนที่และการแสดงผล`, `บัญชีและการเชื่อมต่อ`, และ `อัปเดต`
- **ปุ่มลัดสลับโหมดหน้าปัด `IC` ในแถบเมนูด้านขวา**: แตะเพื่อสลับวน **`แผนที่เล็ก`** → **`ป้ายเลี้ยว 3D`** → **`แผนที่เต็ม`** ได้ทันที และยุบซ่อนอัตโนมัติเวลาเปิดหน้าค้นหาหรือตั้งค่า
- **หน้าต่างดูประสิทธิภาพเครื่องและความร้อน (`CPU / FPS`)** *(ใหม่ใน `v2.0.4`)*: ดูค่า CPU จอหลัก/จอหน้าปัด, ความลื่น (FPS), RAM และอุณหภูมิเครื่องได้แบบสดในเมนู `อัปเดต`
- **กระจกหน้า W-HUD & หน้าปัดรถหลังพวงมาลัย (IC) 3 รูปแบบ**: แผนที่เล็ก (Auto-Zoom ไร้โลโก้), ป้ายเลี้ยว 3D Multi-Lane, และแผนที่เต็มจอ พร้อมระบบคงการทำงานของ W-HUD ต่อเนื่องเมื่อสลับโหมด IC
- **ไอคอนรถ 3 มิติ `BYD Sealion 7 (สีเงิน)` ฝังในแอปพร้อมใช้ทันที (Offline Ready)** ทั้งจอหลักและจอ IC
- **EV Telemetry, Floating Window, Send to car & Snow AI**: คาดการณ์ % แบตปลายทาง, หน้าต่างลอยไม่บังกล้องถอยหลัง, ส่งสถานที่จากมือถือเข้าจอรถ, รองรับ Snow AI และอัปเดตผ่านป๊อปอัปในแอป

---

## 📖 คู่มือการใช้งานฉบับย่อ / Quick User Guide (`V2` — `v2.0.4`)

> เมนูทุกหน้าจอรองรับทั้ง **ภาษาไทย** และ **ภาษาอังกฤษ** อัตโนมัติตามภาษาของแอป  
> *All menus automatically support both **Thai** and **English** based on your app language.*

### 🇹🇭 คู่มือการใช้งาน (ภาษาไทย)

#### 1. การติดตั้งครั้งแรก
1. ติดตั้ง **Morphe MicroG `8.0.1`** ก่อน แล้วลงชื่อเข้าใช้บัญชี Google ให้เรียบร้อย
2. ติดตั้งไฟล์ **`Google-Maps-Automotive-26.11.300005.E-SL7-v2.0.4.apk`**
3. เปิดแอป **Maps** → แตะไอคอน **ตั้งค่า (⚙️)** มุมขวาบน และอนุญาตสิทธิ์ **“แสดงทับแอปอื่น (Display over other apps)”** เมื่อระบบถาม เพื่อให้หน้าปัด IC ทำงานได้สมบูรณ์

#### 2. การใช้งาน W-HUD และหน้าปัดรถ (`ตั้งค่า → HUD และหน้าปัดรถ`)
- **กระจกหน้า W-HUD**: เปิดเพื่อแสดงลูกศรนำทาง ระยะทาง และชื่อถนนบนกระจกหน้า BYD Sealion 7
- **จอหน้าปัด (IC)**: เลือกรูปแบบที่ต้องการได้ 4 แบบ:
  - **แผนที่เล็ก (Small Map)**: แผนที่สดขนาดกะทัดรัดในการ์ดฝั่งขวาของจอหน้าปัด
  - **ป้ายเลี้ยว 3D (3D Turn Card)**: ป้ายลูกศรนำทาง 3 มิติพร้อมแนะนำช่องทางเดินรถ
  - **แผนที่เต็ม (Full Map)**: แผนที่เต็มจอหน้าปัดเรือนไมล์
  - **ปิด (Off)**: กลับไปใช้หน้าปัดมาตรฐานเดิมของ BYD
- **ปุ่มลัด `IC` บนหน้าจอ**: แตะปุ่มวงกลม **`IC`** ใต้ปุ่ม EV ฝั่งขวาของแผนที่เพื่อสลับวน แผนที่เล็ก → ป้ายเลี้ยว 3D → แผนที่เต็ม ได้ทันทีขณะขับรถ (ซ่อนปุ่มนี้ได้ในเมนู `HUD และหน้าปัดรถ` และจะยุบซ่อนอัตโนมัติเวลาเปิดหน้าค้นหา/ตั้งค่า)

#### 3. การใช้งานกล้องจับความเร็วและหมุดกล้องบนแผนที่ (`ตั้งค่า → กล้องจับความเร็ว`)
- **เปิดแจ้งเตือนกล้องจับความเร็ว**: เปิดการแจ้งเตือนทั้งภาพ เสียงพูด และเสียงปิ๊บ ทำงานได้ทั้งตอนนำทางและตอนขับปกติ (Free Drive)
- **หมุดกล้องบนแผนที่จอกลาง / จอหน้าปัด (IC)**: เปิดหรือปิดการแสดงหมุด **`📷 + ตัวเลขความเร็ว`** แยกอิสระแต่ละจอได้
  - *ขณะกำลังนำทาง*: แสดงเฉพาะกล้องที่อยู่บน **เส้นทางสีฟ้า** เพื่อให้แผนที่สะอาดตา
  - *ขณะไม่ได้นำทาง (ขับปกติ)*: แสดงกล้องจับความเร็วรอบๆ บริเวณแผนที่ทั้งหมด
- **เงื่อนไขการแจ้งเตือน**:
  - **เตือนทุกครั้งที่มีกล้อง**: แจ้งเตือนทุกจุดที่เข้าใกล้กล้อง
  - **เตือนเมื่อขับเกินกำหนด**: แสดงป้ายพร้อมเสียงพูดเมื่อเข้าใกล้ความเร็วจำกัด (ภายใน `20 กม./ชม.`) และส่งเสียงปิ๊บเตือนเมื่อใกล้หรือเกินกำหนด (ภายใน `5 กม./ชม.`) ส่วนกล้องฝ่าไฟแดงเตือนเสมอ
- **ระยะแจ้งเตือนล่วงหน้า**: เลือก **ไดนามิก (อัตโนมัติ)** เพื่อปรับระยะตามความเร็วรถ หรือ **กำหนดเอง (Custom)** เพื่อตั้งระยะเองในแต่ละช่วงความเร็ว
- **ทดสอบแจ้งเตือนกล้อง**: กดเพื่อทดลองดูป้ายบนจอกลาง ป้ายกระพริบบนจอ IC และเสียงเตือนขณะจอดรถ

#### 4. แบตเตอรี่ EV, ตัวกรองสถานีชาร์จ และไอคอนรถ 3 มิติ
- **`ตั้งค่า → แบตเตอรี่และ EV`**: ตั้งค่าการเชื่อมต่อแบตเตอรี่ BYD, ไอคอน % แบตเตอรี่ถึงปลายทาง และ **ตัวกรอง EV และการชำระเงิน** (เลือกหัวชาร์จ ความเร็วชาร์จ และเครือข่ายชาร์จ) รวมไว้ในหมวดเดียว
- **`ตั้งค่า → แผนที่และการแสดงผล`**: ปรับขนาดจอ ธีมสี ภาษา **ไอคอนรถ 3 มิติ BYD Sealion 7** แถบจราจร และปุ่มซูม

#### 5. การอัปเดต, ดูประสิทธิภาพเครื่อง และกลุ่มช่วยเหลือ (`ตั้งค่า → อัปเดต`)
- **ตรวจสอบอัปเดตเวอร์ชันใหม่**: เช็กและกดอัปเดตเวอร์ชันใหม่จากในแอปได้ทันที
- **ประสิทธิภาพระบบและความร้อน (CPU / FPS)**: เปิดดูค่า CPU จอหลัก/จอหน้าปัด ความลื่น (FPS) หน่วยความจำ และอุณหภูมิเครื่องแบบสด
- **สอบถาม / แจ้งปัญหา (LINE OpenChat + QR)**: สแกน QR Code เพื่อเข้ากลุ่ม LINE OpenChat สอบถามหรือแจ้งปัญหา

---

### 🇬🇧 Quick User Guide (English)

#### 1. First-Time Setup
1. Install **Morphe MicroG `8.0.1`** first and sign in to your Google account.
2. Install **`Google-Maps-Automotive-26.11.300005.E-SL7-v2.0.4.apk`**.
3. Open **Maps**, tap the **Settings (⚙️)** icon on the top-right, and allow **"Display over other apps"** when prompted so the Instrument Cluster (IC) display can work.

#### 2. Using HUD & Instrument Cluster (`Settings → HUD & Cluster`)
- **Windshield W-HUD**: Turn ON to display turn arrows, distance, and road names on your Sealion 7 windshield HUD.
- **Instrument Cluster (IC)**: Choose your preferred mode:
  - **Small Map**: Compact live map inside the right IC card.
  - **3D Turn Card**: Large 3D turn arrows & multi-lane guidance signboard.
  - **Full Map**: Full-screen map across the Instrument Cluster.
  - **Off**: Keep BYD's default Instrument Cluster screen.
- **On-Screen `IC` Button**: Tap the circular **`IC`** button below the EV icon on the right side of the map to cycle through Small Map → 3D Turn Card → Full Map anytime. (You can hide this button in `HUD & Cluster` settings.)

#### 3. Using Speed Camera Alerts & Map Pins (`Settings → Speed Camera`)
- **Enable Speed Camera Alerts**: Turns on visual + voice + beep alerts for both Navigation and Free Drive.
- **Center Map Pins / IC Map Pins**: Toggle **`📷 + Speed Limit`** map pins independently for the Center Screen and Instrument Cluster.
  - *While navigating*: Shows only cameras along your **blue route**.
  - *While driving without navigation*: Shows all nearby cameras around you.
- **Alert Condition**:
  - **Always Alert**: Alerts for every camera ahead.
  - **Overspeed Only**: Shows the sign & voice alert when approaching within `20 km/h` of the limit, and plays the warning beep within `5 km/h` of the limit (red-light cameras always alert).
- **Advance Alert Distance**: Choose **Dynamic (Auto)** to adjust automatically by driving speed, or **Custom** to set your own distance for each speed range.
- **Test Alert**: Tap **Test Speed Camera Alert** to preview the Center card, IC flashing sign, and voice/beep audio while parked.

#### 4. Battery, EV Filters & 3D Car Icon
- **`Settings → Battery & EV`**: View/configure live BYD battery integration, arrival battery % icon, and **EV Filters & Payments** (plug types, charging speed, and payment networks).
- **`Settings → Map & Display`**: Customize display size, dark/light theme, language, **3D BYD Sealion 7 Vehicle Icon**, traffic delay bar, and zoom buttons.

#### 5. Updates, Performance Monitor & Support (`Settings → Updates`)
- **Check for Updates**: Check and install future updates directly inside the app.
- **System Performance & Thermal (CPU / FPS)**: View live CPU load (Center & IC), FPS, memory usage, and device temperature.
- **Support & Bug Reports (LINE OpenChat + QR)**: Scan the QR code to ask questions or report issues in our LINE OpenChat group.

---

## 📋 ความต้องการของระบบ & ข้อควรระวังสำคัญ / Requirements & Important Notes

1. **รถยนต์ที่รองรับ / Supported Car**: BYD Sealion 7 (DiLink 5.0 / Android 11, ARM64)
2. **จำเป็นต้องใช้ Morphe MicroG `8.0.1` / Requires Morphe MicroG `8.0.1`**:
   - ดาวน์โหลดได้จาก [Morphe MicroG 8.0.1](https://github.com/MorpheApp/MicroG-RE/releases/tag/8.0.1) (`microg-8.0.1-icon-arm64-v8a.apk`)
   - **ไม่รองรับ MicroG `7.3.0` ของ V1** — หากอัปเกรดจาก V1 (`v1.0.0.x`) ให้อัปเดต MicroG เป็น `8.0.1` ก่อน แล้วจึงติดตั้ง APK `v2.0.4` ทับได้เลย (บัญชี Google และสถานที่ติดดาวจะอยู่ครบ)
   - **สำคัญมาก (Location Permissions)**: หลังติดตั้ง Morphe MicroG `8.0.1` ต้องอนุญาตสิทธิ์ตำแหน่ง (**Location: Always Allow**) ให้กับ `Morphe MicroG` มิฉะนั้น Google Maps `26.11` จะค้างวนที่หน้าต้อนรับ
   - ปิด **Disable Autostart** ให้ทั้ง `Morphe MicroG` และ `Maps` ในการตั้งค่าของรถ
3. **สิทธิ์แสดงทับแอปอื่น (`SYSTEM_ALERT_WINDOW`)**: เปิดสิทธิ์ **"แสดงทับแอปอื่น"** ให้แอป `Maps` เพื่อให้หน้าปัด IC และหน้าต่างลอยทำงานได้สมบูรณ์
4. **การแยกช่องอัปเดต V1 / V2**: ช่องอัปเดต OTA ของ V1 (`v1.x`) และ V2 (`v2.x`) แยกจากกันโดยสมบูรณ์ เครื่องที่ยังใช้ V1 จะไม่ถูกบังคับอัปเดตข้ามมา V2
5. **แอปเสริมในชุด Release (`v2.0.0`)**: แนบไฟล์ **Morphe YouTube (`v21.35.448`)** และ **Morphe YouTube Music (`v9.35.54`)** ไว้ให้ในหน้า Releases สำหรับติดตั้งใช้งานร่วมกับ Morphe MicroG `8.0.1` ได้ทันที

---

## 💬 ช่องทางสอบถาม / แจ้งปัญหา (LINE OpenChat)

หากมีข้อสงสัย สามารถแจ้งปัญหาหรือสอบถามได้ที่ **LINE OpenChat**:  
👉 **[เข้าร่วม LINE OpenChat](https://line.me/ti/g2/0MhgX8D6L4VCalix27_V2RDzOesXu5RIJgvBbg?utm_source=invitation&utm_medium=link_copy&utm_campaign=default)**

*Have questions or want to report an issue? Join our LINE OpenChat via the link or scan the QR code below:*

<img src="docs/screenshots/v2/line_openchat_qr.png" alt="LINE OpenChat QR Code" width="220" />

---

## 🙏 เครดิตและคำขอบคุณ / Credits

- **คุณแฟรงก์ (`fangkampanat`)**: เจ้าของโปรเจกต์ต้นทาง [`google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches) (**v0.3.1**) สำหรับฐานแพตช์ Google Maps Automotive บนรถยนต์ BYD
- **Morphe Team**: ผู้พัฒนา [`Morphe Desktop`](https://github.com/MorpheApp/morphe-desktop), [`Morphe MicroG (8.0.1)`](https://github.com/MorpheApp/MicroG-RE) และชุดแพตช์ YouTube / YouTube Music
