# Changelog / บันทึกการเปลี่ยนแปลง

## v1.0.0.4 (2026-12-27)

### 🇹🇭 ภาษาไทย
**อัปเกรดระบบอัปเดตออนไลน์เป็นแบบอัตโนมัติในเบื้องหลัง (Silent Background OTA) ไม่รบกวนขณะขับรถ**

#### ✨ ฟีเจอร์ใหม่และการปรับปรุง
1. **🔄 อัปเดตย่อยอัตโนมัติในเบื้องหลัง (Silent Background OTA):**
   - เมื่อมีการออกแพตช์ย่อยแก้บั๊ก ระบบจะดาวน์โหลดและอัปเดตให้อัตโนมัติแบบเงียบๆ **เฉพาะตอนที่ไม่ได้นำทางอยู่** ไม่เด้งหน้าต่างกวนสายตาและไม่ต้องกดยืนยันเอง
   - แพตช์ย่อยใหม่จะรวมการแก้ไขก่อนหน้าทั้งหมดไว้ด้วยเสมอ เพื่อไม่ให้พลาดการแก้ไขแม้ข้ามรอบอัปเดต
2. **📦 แจ้งเตือนแบบ Popup เฉพาะอัปเดตเวอร์ชันใหญ่:**
   - หน้าต่างแจ้งเตือนอัปเดต (พร้อม QR Code) จะแสดงเฉพาะเมื่อมีการออกเวอร์ชันหลักรุ่นใหม่เท่านั้น และยังคงแสดงเฉพาะตอนที่ไม่ได้นำทางอยู่เพื่อความปลอดภัย
3. **✅ แสดงเลขเวอร์ชันปัจจุบันสะอาดตา:** หลังอัปเดตออนไลน์เสร็จจะแสดงเลขเวอร์ชันใหม่ทันทีในหน้าตั้งค่า

---

### 🇬🇧 English
**Silent Background OTA Updates & Cleaner Major Release Notifications**

#### ✨ New Features & Improvements
1. **🔄 Silent Background Minor Updates (OTA):**
   - Minor bugfix updates now download and apply automatically in the background **only when not actively navigating** — no popups or prompts interrupting you.
   - Every minor OTA update is cumulative (includes all prior minor fixes) so no device ever misses a fix.
2. **📦 Popup Prompts Only for Major Releases:**
   - Update popups (with QR Code) now appear only for major version releases, and strictly when not actively navigating.
3. **✅ Clean Version Display:** Immediately shows the updated current version cleanly in Settings after an OTA update.

---

## v1.0.0.3 (2026-12-27)

### 🇹🇭 ภาษาไทย
**เพิ่มฟีเจอร์อัปเดตออนไลน์ในแอป, ปุ่มแจ้งปัญหาจากจอรถ และระบบรหัสผู้ทดลองใช้แบบเป็นส่วนตัว**

#### ✨ ฟีเจอร์ใหม่
1. **🔄 อัปเดตออนไลน์ในแอป (Online Updates):**
   - ตรวจสอบเวอร์ชันใหม่อัตโนมัติเมื่อเปิดแอป โดยจะแจ้งเตือนเฉพาะตอนที่ **ไม่ได้นำทางอยู่** เพื่อความปลอดภัยขณะขับรถ (กดเลือก `อัปเดตเลย`, `ไว้ทีหลัง` หรือ `ข้ามเวอร์ชันนี้` ได้)
   - กดเช็กอัปเดตด้วยตัวเองได้ทุกเมื่อที่เมนู **ตั้งค่า (Settings) → อัปเดตออนไลน์ (OTA)**
   - รองรับการอัปเดตย่อยได้ทันทีในแอปโดยไม่ต้องติดตั้งไฟล์ใหม่ และหากเป็นอัปเดตใหญ่จะมี **QR Code** ให้สแกนดาวน์โหลดได้สะดวก
2. **🐞 ปุ่มรายงานปัญหาจากหน้าจอรถ:**
   - เพิ่มปุ่ม **รายงานปัญหา** ในเมนู `BYD Sealion 7` เพียงเลือกอาการที่พบแล้วกดส่ง (สามารถพิมพ์โน้ตเพิ่มได้ตามต้องการ) ช่วยให้ตรวจสอบและแก้ปัญหาได้รวดเร็วขึ้น
3. **🆔 รหัสประจำเครื่องสำหรับผู้ทดลองใช้ (เป็นส่วนตัว 100%):**
   - ระบบสร้างรหัสเฉพาะสำหรับแต่ละคันให้อัตโนมัติ และสามารถตั้งชื่อเล่นเองได้ในเมนู `BYD Sealion 7` (**ไม่มีการเก็บข้อมูลส่วนตัวใดๆ** เช่น เลขตัวถังรถ อีเมล เบอร์โทร หรือที่อยู่)

#### 🛠️ การปรับปรุงเพิ่มเติม
- **จอเรือนไมล์นิ่งและเสถียรขึ้น:** แก้ปัญหาหน้าจอเล็กพยายามดึงภาพซ้ำเมื่อมีการใช้งานร่วมกับแอปแผนที่อื่น

---

### 🇬🇧 English
**In-App Online Updates, Easy Bug Reporting from the Car Screen & Privacy-Friendly Tester ID**

#### ✨ New Features
1. **🔄 Online Updates in Settings:**
   - Automatically checks for new versions when you open the app and only notifies you when **not actively navigating** for driving safety (`Update Now`, `Later`, or `Skip`).
   - Check manually anytime from **Settings → Online Updates (OTA)**.
   - Minor updates apply right inside the app without reinstalling; major updates display a handy **QR Code** to download the new installer.
2. **🐞 In-App Report Error Button:**
   - Added a **Report Error** button inside the `BYD Sealion 7` menu — pick an issue category and send in two taps (optional note supported) to help speed up bug fixes.
3. **🆔 Privacy-Friendly Tester ID:**
   - Generates a unique anonymous ID per device with an optional nickname inside `BYD Sealion 7` (**no personal data collected** — no VIN, email, phone number, or home address).

#### 🛠️ Improvements
- **More Stable Instrument Cluster:** Reduced repeated screen refresh attempts when switching alongside other navigation apps.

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
