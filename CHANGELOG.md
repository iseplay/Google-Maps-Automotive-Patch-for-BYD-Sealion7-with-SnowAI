# Changelog / บันทึกการเปลี่ยนแปลง

## v1.0.0.2 (2026-12-26)

### 🇹🇭 ภาษาไทย
**อัปเดตปรับปรุงความแม่นยำ W-HUD และป้ายช่องจราจรจอเล็ก IC จากการทดสอบขับจริงบน BYD Sealion 7**
- **W-HUD เบี่ยง/ชิด ซ้าย-ขวา แม่นยำขึ้น:** แก้ปัญหาข้อความ "เบี่ยงซ้าย/ขวา", "ชิดซ้าย/ขวา", "หักศอก" แสดงเป็นลูกศรเลี้ยวปกติ
- **ตารางไอคอน W-HUD ผ่านการยืนยันจริงครบ 19 สัญลักษณ์:**
  - เพิ่มไอคอน **ทางบรรจบซ้าย/ขวา (`MERGE`)** คมชัดสมมาตร ไม่ดูคล้ายวงเวียน
  - แก้ไอคอน **ถึงจุดหมาย (`DESTINATION`)** ให้เปลี่ยนเป็นหมุดจุดหมายจริงทุกครั้ง (แก้บั๊กค้างลูกศรเดิม)
  - ปรับไอคอน **วงเวียนพวงมาลัยขวา (RHD ประเทศไทย — วนตามเข็มนาฬิกา CW)** ให้ถูกต้องทั้งหมด
  - แก้ระยะทาง `distM` ให้ตรงกับระยะที่แสดง และกรองเฟรมว่าง `0 m` ตอนเปลี่ยนสเต็ปไม่ให้กะพริบ
- **จอเล็ก IC หลายเลนตรงกับจอกลาง Google Maps:** อัปเกรดตัวอ่านช่องจราจรให้อ่านตรงจาก `laneGuidances` และ `LaneDirection` ของ Google Maps (แสดงทิศทางลูกศรแต่ละเลนและไฮไลต์ช่องที่แนะนำตรงตามจอกลาง)

### 🇬🇧 English
**Road-Test Accuracy Update for BYD Sealion 7 W-HUD & IC Multi-Lane Guidance**
- **Accurate W-HUD Slight / Keep / Sharp Arrows:** Fixed slight/keep turns displaying as standard 90° turns when Google Maps reports generic `TURN`.
- **Hardware-Verified 19-Icon W-HUD Mapping:**
  - Updated **Merge Left/Right** to crisp symmetric merge arrows.
  - Fixed **Destination Pin** icon sticking on previous maneuver arrow.
  - Refined **Roundabout** icons for RHD clockwise (CW) navigation.
  - Fixed occasional `0 m` transition frame flicker and distance sync.
- **Exact IC Multi-Lane Signboard:** Upgraded lane parser to read directly from Google Maps `laneGuidances` / `LaneDirection` (matching both arrow direction and recommended lane highlights on the main screen).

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
