# Changelog / บันทึกการเปลี่ยนแปลง

## v1.0.0.3 (2026-12-27)

### 🇹🇭 ภาษาไทย
**เพิ่มระบบอัปเดตออนไลน์ (Hybrid OTA), ระบบรหัสเครื่องไม่ระบุตัวตน (`SL7-XXXX-XXXX`), เมนูแจ้งบั๊กในแอป และแก้บั๊ก `IC_RECOVER`**

#### ✨ ฟังก์ชันใหม่ (New Features)
1. **ระบบอัปเดตออนไลน์ (Hybrid Online Hot-Update / OTA):**
   - รวมปุ่ม **`อัปเดตออนไลน์ (OTA)`** ไว้ที่เดียวในหน้า Settings หลักของ Google Maps และเช็กอัปเดตอัตโนมัติจาก GitHub Releases ทุกครั้งที่เปิดแอป (ใช้ `ETag 304` ประหยัดโควต้า)
   - เด้ง Popup แจ้งอัปเดตเฉพาะตอน **ไม่ได้นำทางอยู่** เพื่อความปลอดภัยขณะขับรถ (พร้อมปุ่ม `อัปเดตเลย` / `ไว้ทีหลัง` / `ข้ามเวอร์ชันนี้`)
   - **Minor / Hot-Update:** อัปเดตไฟล์ตั้งค่า W-HUD, หน้าจอ IC UI และโมดูลระบบได้ทันทีโดย **ไม่ต้องติดตั้ง APK ใหม่** (แก้ข้อจำกัด BYD DiLink 5 บล็อกการติดตั้ง APK บนรถ) พร้อมตรวจลายเซ็นดิจิทัล **RSA-SHA256** และ **Boot-Loop Auto-Rollback** อัตโนมัติหากแครชตอนเปิดแอป
   - **Major APK Update:** แจ้งเตือนชัดเจนเมื่อต้องติดตั้ง APK ใหม่ผ่าน ADB พร้อมแสดง **QR Code** ลิงก์หน้า GitHub Release ในตัว
   - หลังอัปเดต OTA สำเร็จ จะแสดงเลขเวอร์ชันปัจจุบันใหม่ทันทีอย่างสะอาดตา
2. **ระบบรหัสเครื่องแบบไม่ระบุตัวตน (`SL7-XXXX-XXXX`) & การลงทะเบียนผู้ทดลองใช้:**
   - สร้างรหัสเครื่องแบบ One-way Salted SHA-256 (**ไม่เก็บข้อมูลส่วนตัว/เปราะบางใดๆ** — ไม่มี VIN, IMEI, อีเมล, เบอร์โทร หรือพิกัดส่วนตัว)
   - สามารถแตะดูรหัสเครื่องและตั้งชื่อเล่นผู้ทดลองใช้ได้ในเมนู `Settings → BYD Sealion 7`
3. **เมนู `🐞 รายงานปัญหา (Report Error)` ใน `BYD Sealion 7`:**
   - กดแจ้งปัญหาได้ภายใน 2 แตะ เลือกหมวดหมู่ปัญหา + พิมพ์รายละเอียดเพิ่มเติมได้ (ไม่บังคับ) ส่งพร้อมสถานะการตั้งค่าและล็อกวินิจฉัยล่าสุด 250 บรรทัด

#### 🛠️ รายการแก้ไขบั๊ก (Bug Fixes)
- **แก้ `IC_RECOVER` ยิงซ้ำกรณีแอปอื่นยึด `focus == 2`:** เพิ่ม Cooldown 10 วินาที และจำกัดสูงสุด 3 ครั้งต่อเซสชัน

---

### 🇬🇧 English
**Hybrid Online Hot-Update (OTA), Anonymous Device Serial (`SL7-XXXX-XXXX`), In-App Error Reporting & `IC_RECOVER` Cooldown Fix**

#### ✨ New Features
1. **Hybrid Online Hot-Update (OTA):**
   - Single **`Online Updates (OTA)`** entry in Google Maps' main Settings screen with automatic startup checks against GitHub Releases (using `ETag 304`).
   - Driving-safe update popup appears only when **not actively navigating** (`Update Now` / `Later` / `Skip`).
   - **Minor / Hot-Update:** Applies RSA-SHA256 signed W-HUD config, IC UI, and DEX updates **without reinstalling the APK** (working around BYD DiLink 5 sideloading restrictions), protected by a 10-second **Boot-Loop Auto-Rollback**.
   - **Major APK Update:** Clearly notifies when an ADB APK install is required and renders an in-app **QR Code** to the GitHub Release page.
   - Displays the updated current version cleanly immediately after OTA completion.
2. **Privacy-First Anonymous Device Serial (`SL7-XXXX-XXXX`):**
   - One-way salted SHA-256 identifier (**zero PII** — no VIN, IMEI, email, phone, or personal GPS) with optional tester nickname in `Settings → BYD Sealion 7`.
3. **In-App `🐞 Report Error` Menu inside `BYD Sealion 7`:**
   - 2-tap bug reporting with issue categories, optional note, current settings state, and latest 250 diagnostic log lines.

#### 🛠️ Bug Fixes
- **Fixed `IC_RECOVER` spam when another map holds `focus == 2`:** Added 10-second cooldown and max-3 retry cap per session.

---

## v1.0.0.2 (2026-12-26)

### 🇹🇭 ภาษาไทย
**อัปเดตแก้บั๊กและเพิ่มความสามารถใหม่จากผลทดสอบขับจริงบน BYD Sealion 7 (เทียบจาก v1.0.0.0)**

#### 🛠️ รายการแก้ไขบั๊ก (Bug Fixes)
1. **แก้ป้ายช่องจราจรจอเล็ก IC แสดงกลับรถปลอมที่เลนขวาสุดและจำนวนเลนไม่ตรงถนนจริง:**
   - ปรับตัวอ่านช่องจราจรให้ยอมรับเฉพาะข้อมูลเลนจริงของ Google Maps (`nbb` ที่มี `laneTurns(`) และตัดข้อมูลชื่อถนน (`nbz` / `StepCue`) ออก 100% ไม่สร้างป้ายเลนปลอมอีก
   - แก้การอ่านสถานะเลนแนะนำจาก `guidance: 0` (แทนการอ่านบูลีน `isRight` ผิดพลาด) ทำให้ไฮไลต์ช่องที่ต้องวิ่งและทิศลูกศรตรงกับจอกลาง Google Maps 100%
   - ป้องกันป้าย 1 เลนหรือถนนที่ไม่มีเลน (แสดงเป็นโหมดลูกศร 3D ใหญ่แทน)
2. **แก้ทิศทางลูกศรกลับรถขวา (Right U-Turn):** แยกลูกศรกลับรถซ้าย (`↶`) และกลับรถขวา (`↷`) ให้โค้งขวาลงถูกต้องสำหรับพวงมาลัยขวา
3. **แก้ชื่อถนนยาวขาดบนป้ายจอเล็ก IC:** ย่อคำนำหน้าไทย/อังกฤษอัตโนมัติ (เช่น ตัด `เลี้ยวซ้าย เข้าสู่`, `ขับตรงไปตลอดโดยวิ่งบน`, ย่อ `ถนน → ถ.`, `ซอย → ซ.`) และเลื่อนแบบ Marquee นุ่มนวลอัตโนมัติเมื่อชื่อถนนยาวเกินกรอบ
4. **แก้ไอคอน W-HUD เบี่ยง/ชิด ซ้าย-ขวา แสดงเป็นเลี้ยวปกติ:** แยกแยะข้อความ "เบี่ยงซ้าย/ขวา", "ชิดซ้าย/ขวา", "หักศอก" ให้ส่งไอคอนตรงท่าทางจริง
5. **แก้ไอคอน W-HUD ค้างหรือผิดความหมาย (ผ่านการถ่ายรูปทดสอบจริงครบ 19 สัญลักษณ์):**
   - **ทางบรรจบ (`MERGE`):** เปลี่ยนเป็นลูกศรสับเลนเข้าทางหลักคมชัด สมมาตร (ไม่คล้ายวงเวียน)
   - **ถึงจุดหมาย (`DESTINATION`):** เปลี่ยนเป็นหมุดจุดหมายจริงทุกครั้ง (แก้บั๊กเฟิร์มแวร์ค้างลูกศรเดิม)
   - **วงเวียนพวงมาลัยขวา (RHD ไทย — วนตามเข็มนาฬิกา CW):** ใช้รหัสวงเวียนตามเข็มที่รองรับจริงทั้งหมด
   - **ทางออก (`OFF_RAMP`):** ใช้ลูกศรทางออกที่คมชัดชัดเจนทั้งซ้ายและขวา
6. **แก้ระยะทาง `distM=0` และเฟรมว่างกะพริบตอนเปลี่ยนสเต็ป:** ส่งระยะทางที่ตรงกับหน้าจอและกรองเฟรมว่าง `0 m` ออกทั้งหมด
7. **ลดสแปม `IC_RECOVER`:** เพิ่ม Cooldown และจำกัดจำนวนครั้งการฟื้นหน้าต่างบนเครื่องที่ยังไม่ได้ให้สิทธิ์ Overlay

#### ✨ ฟังก์ชันใหม่ (New Features)
- **Smart Road Shortening + Smooth CSS Marquee บนจอเล็ก IC:** ย่อชื่อถนนให้อ่านไวขณะขับ และเลื่อนอัตโนมัติเฉพาะเมื่อข้อความยาวเกินความกว้างป้าย
- **Maneuver-Aware Multi-Lane Highlighting:** เลือกลูกศรที่ตรงกับท่าทางถัดไปในเลนแนะนำอัตโนมัติ (เช่น เลนที่ไปได้ทั้งเลี้ยวซ้ายและตรง จะแสดงลูกศรเลี้ยวซ้าย `↰` เมื่อท่าทางถัดไปคือเลี้ยวซ้าย)
- **Hardware-Verified 19-Icon W-HUD Mapping:** ตารางไอคอน W-HUD ที่ทดสอบจริงบน BYD Sealion 7 ครบทุกท่าทาง
- **Improved Diagnostics Logging:** เพิ่ม Auto-Chunking ป้องกันข้อความถูกตัดกลางคัน และลดความถี่ล็อกระยะทางเป็นทุก 10 วินาที

---

### 🇬🇧 English
**Road-Test Bugfixes & New Features on BYD Sealion 7 (since v1.0.0.0)**

#### 🛠️ Bug Fixes
1. **Fixed IC Multi-Lane Signboard False Right-Lane U-Turn & Mismatched Lane Counts:**
   - Upgraded lane parser to strictly accept verified Google Maps `Lane` (`nbb` with `laneTurns(`) and 100% reject road-name `StepCue` (`nbz`) objects.
   - Fixed recommended-lane detection to read `guidance: 0` (instead of misreading `isRight`), ensuring highlighted lanes and arrows match the main Google Maps screen 100%.
   - Enforced `lanes.length >= 2` guard so 0–1 lane roads cleanly display the big 3D turn arrow.
2. **Fixed Right U-Turn Arrow Direction:** Separated Left U-Turn (`↶`) and Right U-Turn (`↷`) SVGs so right-side U-turns curve clockwise correctly for RHD roads.
3. **Fixed Clipped Long Road Names on IC Signboard:** Automatically strips verbose Thai/English turn prefixes and smoothly scrolls overflowing road names.
4. **Fixed W-HUD Slight / Keep / Sharp Turns:** No longer falls back to generic 90° turn arrows when Google Maps reports `TURN`.
5. **Fixed W-HUD Sticking / Mismatched Icons (19 Hardware-Verified Icons):**
   - **Merge Left/Right:** Crisp symmetric merge arrows (no longer resembling a roundabout).
   - **Destination Pin:** Switched to verified pin icon (fixed firmware sticking on previous arrow).
   - **Roundabouts (RHD Clockwise):** Updated to verified CW roundabout icons.
   - **Off-Ramps:** Verified crisp left/right exit arrows.
6. **Fixed `distM=0` & Blank Transition Frames:** Synced shown distance and filtered empty `0 m` transition frames.
7. **Reduced `IC_RECOVER` Log Spam:** Added backoff and retry cap when Overlay permission is missing.

#### ✨ New Features
- **Smart Road Shortening + Smooth CSS Marquee on IC Signboard:** Concise road labels with automatic horizontal marquee only when text overflows.
- **Maneuver-Aware Multi-Lane Highlighting:** Automatically selects the maneuver-matching arrow glyph in multi-turn recommended lanes.
- **Hardware-Verified 19-Icon W-HUD Map:** Empirically verified on real BYD Sealion 7 windshield HUD.
- **Improved Diagnostics Logging:** Auto-chunking for long payloads and 10-second distance throttling.

---

## v1.0.0.0 (2026-12-25)

### 🇹🇭 ภาษาไทย
**รีลีสสาธารณะครั้งแรก — Google Maps Automotive Patch for BYD Sealion 7 (รองรับ Snow AI)**
- ใช้ฐาน **Google Maps Automotive `v26.10.120003.E`** (`arm64-v8a`) พัฒนาต่อยอดจากแพตช์ต้นทางของ **Fang ([`fangkampanat/google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches)) v0.2.4** (MicroG-RE 7.3.0, EV Arrival %, Send to Car, Speed Limits, Traffic Delay, 3D Buildings, Floating Maps)
- **W-HUD (กระจกหน้า BYD Sealion 7):** แสดงลูกศรนำทาง ระยะทาง และชื่อถนนไทย/อังกฤษ พร้อมตารางแมปไอคอนที่ทดสอบจริงบนรถ
- **จอเรือนไมล์ IC (Instrument Cluster):**
  - ป้ายลูกศร 3D มนสีเขียวมรกต + ป้าย **EV Arrival %**
  - โหมดป้ายช่องจราจรเต็มจอ (**Full-Lane Signboard**) แสดงเลนจริงจาก Google Maps สูงสุด 10 เลน
  - แผนที่จอเล็ก/เต็มจอ พร้อมเส้นทางสีฟ้า (Route Polyline), Heading-Up / North-Up, ธีมกลางวัน-กลางคืนอัตโนมัติ และ Auto-Zoom ตามความเร็ว
  - ระบบสลับการ์ดพวงมาลัยปลอดภัย ไม่รบกวนการ์ด OEM (ขีดจำกัดความเร็ว, ลมยาง, มีเดีย) และคืนภาพนำทางอัตโนมัติเมื่อกดวนกลับ
- **รองรับ Snow AI เต็มรูปแบบ:** รองรับ Snow AI NavBridge พร้อมสวิตช์ปิด/เปิด **Snow AI NavListener** ในเมนู `Settings → BYD Sealion 7`

### 🇬🇧 English
**Initial Public Release — Google Maps Automotive Patch for BYD Sealion 7 (with Snow AI Compatibility)**
- Built on **Google Maps Automotive `v26.10.120003.E`** (`arm64-v8a`) extending **Fang's [`fangkampanat/google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches) v0.2.4** (MicroG-RE 7.3.0, EV Arrival %, Send to Car, Speed Limits, Traffic Delay, 3D Buildings, Floating Maps).
- **BYD Sealion 7 W-HUD Integration:** Real-time turn-by-turn arrows, distance, and Thai/English street names with empirically verified BYD Sealion 7 W-HUD icon mapping.
- **BYD Sealion 7 IC Display:**
  - Rounded 3D emerald turn-by-turn signboard with EV Arrival % badge.
  - Automatic Full-Lane Signboard mode (up to 10 real lanes from Google Maps) when lane guidance is available.
  - Small & Full-Screen IC map with Route Polyline, Heading-Up / North-Up, Auto Day/Night theme, and Speed Auto-Zoom.
  - Safe steering-wheel card switching: zero interference with OEM cards (Speed Limit, TPMS, Media) and automatic map/signboard recovery when cycling back to the navigation card.
- **Snow AI Compatibility:** Built-in Snow AI NavBridge compatibility plus a toggle in `Settings → BYD Sealion 7` to disable Snow AI NavListener if installed.
