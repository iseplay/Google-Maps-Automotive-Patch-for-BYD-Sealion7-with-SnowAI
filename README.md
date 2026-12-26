# Google Maps Automotive Patch for BYD Sealion 7 (Compatibility with Snow AI)

> **[🇹🇭 ภาษาไทย (Thai)](#ภาษาไทย-thai)** &nbsp;|&nbsp; **[🇬🇧 English](#english)** &nbsp;|&nbsp; **[⬇️ Download APK (Releases)](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases)** &nbsp;|&nbsp; **[📄 คู่มือ PDF (Thai)](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases/download/v1.0.0.2/GMapAuto-SL7-v1.0.0.2-User-Guide.pdf)**

---

<a id="ภาษาไทย-thai"></a>
## 🇹🇭 ภาษาไทย (Thai)

**Google Maps Automotive (`v26.10.120003.E`, `arm64-v8a`)** รุ่นปรับแต่งสำหรับรถ **BYD Sealion 7 (DiLink 5.0 / Android 11)** พัฒนาต่อยอดจากแพตช์ฐานของ **Fang ([`fangkampanat/google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches))** โดยเพิ่มการเชื่อมต่อกระจกหน้า **W-HUD**, จอเรือนไมล์ **Instrument Cluster (IC)** แบบเนทีฟ และรองรับการทำงานร่วมกับ **Snow AI** เต็มรูปแบบ

> [!IMPORTANT]
> **ดาวน์โหลดไฟล์ APK พร้อมติดตั้งได้จากหน้า [Releases](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases)**  
> รีโปสาธารณะนี้เผยแพร่เฉพาะเอกสารการใช้งาน คู่มือการติดตั้ง และไฟล์ APK ที่บิลด์พร้อมใช้งานในหน้า Releases เท่านั้น

> [!CAUTION]
> **ข้อจำกัดความรับผิดชอบและแจ้งการเก็บล็อก (Disclaimer & Testing Notice)**
> - แอปพลิเคชันและแพตช์นี้พัฒนาขึ้น **เพื่อใช้งานส่วนตัวของผู้พัฒนาเอง** แต่ยินดีแบ่งปันให้ผู้ที่สนใจนำไปทดลองใช้งานได้ฟรี
> - ผู้ใช้งานยอมรับความเสี่ยงด้วยตนเองทั้งหมด (**Use at your own risk**) ผู้พัฒนา **ไม่ขอรับผิดชอบต่อความเสียหาย ผลกระทบ หรือเหตุการณ์ใดๆ ที่อาจเกิดขึ้นตามมาทั้งสิ้น** จากการติดตั้งหรือใช้งานซอฟต์แวร์นี้ไม่ว่ากรณีใดๆ
> - **การเก็บล็อกการทำงานช่วงทดสอบ:** ในเวอร์ชันทดสอบปัจจุบัน แอปพลิเคชันมีการเก็บบันทึกและส่งล็อกการทำงานของระบบนำทาง (เช่น สถานะการแสดงผล W-HUD, จอเรือนไมล์ IC และข้อผิดพลาดของแอป) เพื่อใช้ตรวจสอบและปรับปรุงแก้บั๊ก ทั้งนี้ผู้ใช้งานสามารถเลือกปิดการส่งล็อกออนไลน์อัตโนมัติได้ทุกเมื่อที่เมนู **Google Maps → Settings → BYD Sealion 7**
> - โปรเจกต์นี้พัฒนาโดยชุมชนอย่างไม่เป็นทางการ ไม่มีส่วนเกี่ยวข้องหรือได้รับการรับรองจาก Google, BYD, Morphe หรือ Snow AI

### ฟีเจอร์หลัก (Key Features)

1. **ส่งข้อมูลนำทางขึ้นกระจกหน้า W-HUD (BYD Sealion 7)**
   - แสดงลูกศรนำทาง ระยะทางถึงทางเลี้ยว และชื่อถนนภาษาไทย/อังกฤษ บนกระจกหน้า W-HUD แบบเรียลไทม์
   - แมปไอคอนลูกศรครบทุกสัญลักษณ์ตามตาราง W-HUD ของ BYD Sealion 7 (เลี้ยวซ้าย/ขวา, กลับรถ, วงเวียนพวงมาลัยขวา RHD, ทางแยก, ทางเชื่อม, ทางออก, จุดหมาย, เรือเฟอร์รี, ด่านเก็บเงิน)
   - เปิด/ปิดเซสชัน W-HUD อัตโนมัติเมื่อเริ่มและจบการนำทาง (Clean Stop คืนหน้าจอเดิมสะอาด)
2. **แสดงผลบนจอเรือนไมล์ Instrument Cluster (IC)**
   - รองรับทั้ง **จอเล็ก (Small Card)** และ **เต็มจอ (Full Screen)**
   - **ป้ายลูกศร 3D (Rounded 3D Signboard):** ไอคอนลูกศร 3 มิติสีเขียวมรกตคมชัด อ่านง่าย พร้อมป้ายแสดง **% แบตเตอรี่ถึงปลายทาง (EV Arrival %)**
   - **โหมดป้ายช่องจราจรเต็มจอ (Full-Lane Signboard):** เมื่อถนนมีข้อมูลช่องจราจรจริงจาก Google Maps จะสลับแสดงป้ายช่องจราจรขนาดใหญ่ (ไฮไลต์เลนแนะนำชัดเจน รองรับสูงสุด 10 เลน) และกลับเป็นลูกศร 3D ใหญ่อัตโนมัติเมื่อถนนไม่มีป้ายเลน
   - **แผนที่บนจอ IC:** รองรับเส้นทางนำทางสีฟ้า (Route Polyline), หมุนตามหน้ารถ (Heading-Up) หรือทิศเหนือ (North-Up), ธีมกลางวัน/กลางคืน/อัตโนมัติ และ Auto-Zoom ตามความเร็วรถ
   - **สลับการ์ดพวงมาลัยปลอดภัย 100%:** ไม่รบกวนหน้าการ์ด OEM อื่นๆ ของรถ (เช่น ขีดจำกัดความเร็ว, ลมยาง, มีเดีย) และกู้คืนแผนที่/ป้ายนำทางอัตโนมัติเมื่อกดวนกลับมาหน้าการ์ดนำทาง
3. **ความเข้ากันได้กับ Snow AI (Compatibility with Snow AI)**
   - รองรับ **Snow AI NavBridge** (ค้นหาสถานที่, ค้นหาระหว่างทาง, สั่งนำทาง, ยกเลิกนำทาง, ดึงสถานะเส้นทาง) ใช้งานได้ทั้งรถที่ติดตั้งและไม่ได้ติดตั้ง Snow AI
   - มีสวิตช์เลือก **ปิด/เปิด Snow AI NavListener** ในเมนู `BYD Sealion 7` เพื่อป้องกันการส่งข้อมูลนำทางซ้ำซ้อนขึ้นหน้าปัด โดยยังคงใช้คำสั่งเสียงและควบคุม Google Maps ผ่าน Snow AI ได้ปกติ 100%
4. **ฟีเจอร์ Google Maps Automotive สำหรับรถ BYD (ต่อยอดจากฐาน v0.2.4)**
   - ทำงานร่วมกับ **MicroG-RE 7.3.0** (ลงชื่อเข้าใช้ Google Account, บันทึกที่อยู่ บ้าน/ที่ทำงาน, ส่งเส้นทางจากมือถือ **Send to Car**)
   - **EV Battery & Arrival %:** อ่านค่าแบตเตอรี่รถเพื่อคำนวณ % แบตเตอรี่ถึงปลายทางและจุดชาร์จ
   - **Speed Limits & Traffic Delay:** ป้ายจำกัดความเร็ว, เวลาล่าช้าจากรถติด, แถบความคืบหน้าการเดินทาง, อาคาร 3 มิติ, ลูกศรนำทางสมูทในอุโมงค์ และหน้าต่างลอย **Floating Maps Window**

### เมนูตั้งค่า `BYD Sealion 7` ใน Google Maps Settings

ไปที่ **Google Maps → Settings → BYD Sealion 7** เพื่อปรับแต่งตัวเลือกทั้งหมดได้ทันที:

| กลุ่มการตั้งค่า | ตัวเลือกที่มีให้ปรับ |
|---|---|
| **1. สวิตช์หลักการส่งออกจอ** | เปิด/ปิดการส่งข้อมูลขึ้น **W-HUD** / เปิด/ปิดการแสดงผลบนจอเรือนไมล์ **IC** |
| **2. การแสดงผลบนจอ IC** | เลือกขนาด (**จอเล็ก / เต็มจอ**), เนื้อหา (**แผนที่ / ป้ายลูกศร & เลน / การ์ด OEM**), วิดเจ็ตจอเล็กเมื่อเปิดแผนที่เต็มจอ |
| **3. รูปแบบแผนที่ IC** | ทิศทางแผนที่ (**Heading-Up / North-Up**), ธีมสี (**Auto / สว่าง / มืด**), **Auto-Zoom** ตามความเร็ว, เส้นทางสีฟ้า (**Route Polyline**), ป้าย **EV Arrival %** |
| **4. ความเข้ากันได้กับ Snow AI** | ตรวจจับสถานะ Snow AI อัตโนมัติ และสวิตช์ปิด/เปิด **Snow AI NavListener** |

### สิ่งที่จำเป็นต้องติดตั้ง (Requirements & Downloads)

| รายการ | เวอร์ชันที่แนะนำ | ลิงก์ดาวน์โหลด | หมายเหตุ |
|---|---|---|---|
| **Google Maps Patch (APK นี้)** | `v1.0.0.2` (`arm64-v8a`) | [หน้า Releases ของรีโปนี้](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases) | ไฟล์ `Google-Maps-Automotive-26.10.120003.E-SL7-v1.0.0.2.apk` |
| **คู่มือการใช้งานฉบับ PDF (ภาษาไทย)** | `v1.0.0.2` | [ดาวน์โหลด PDF](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases/download/v1.0.0.2/GMapAuto-SL7-v1.0.0.2-User-Guide.pdf) | รวมคู่มือติดตั้ง, ฟีเจอร์ลิสต์, ตัวอย่างป้าย IC 3D และหน้าจอ W-HUD จริง |
| **MicroG-RE** *(จำเป็น)* | **`7.3.0`** | [MicroG-RE 7.3.0](https://github.com/MorpheApp/MicroG-RE/releases/tag/7.3.0) | เลือกไฟล์ **`microg-7.3.0-icon-arm64-v8a.apk`** (ต้องถอน MicroG รุ่นอื่นก่อนถ้ามี) |
| **Google TTS for MicroG-RE** *(แนะนำ)* | ล่าสุด | [fangkampanat/google-tts-microg](https://github.com/fangkampanat/google-tts-microg) | สำหรับเสียงนำทางอ่านชื่อถนนภาษาไทย/อังกฤษ เมื่อเสียงออนไลน์ไม่พร้อม |
| **รุ่นรถที่รองรับ** | DiLink 5.0 (Android 11, ARM64) | — | พัฒนาและทดสอบจริงบน **BYD Sealion 7** |

### คู่มือการติดตั้งทีละขั้นตอน (Installation Guide)

#### ขั้นที่ 1: ติดตั้งและตั้งค่า MicroG-RE 7.3.0 (จำเป็น)
1. ดาวน์โหลดไฟล์ **`microg-7.3.0-icon-arm64-v8a.apk`** จาก [MicroG-RE 7.3.0](https://github.com/MorpheApp/MicroG-RE/releases/tag/7.3.0) และติดตั้งบนจอกลางของรถ *(หากมี MicroG เวอร์ชันอื่นติดตั้งอยู่ให้ถอนการติดตั้งออกก่อน)*
2. ไปที่การตั้งค่ารถ BYD → **Disable Autostart (ปิดการเปิดอัตโนมัติ)** → **ปิดสวิตช์ (Turn OFF)** สำหรับ **MicroG RE** เพื่อให้ทำงานเบื้องหลังได้ต่อเนื่อง
3. เปิดแอป **MicroG-RE** แล้วลงชื่อเข้าใช้บัญชี Google ของคุณ
4. *(สำหรับใช้งาน Send to Car ส่งพิกัดจากมือถือมาที่รถ)* ใน MicroG-RE ให้เปิด **Cloud messaging** และคง **Device registration** ไว้เป็นเปิด

#### ขั้นที่ 2: ติดตั้งเสียงนำทาง Google TTS *(แนะนำ)*
1. ดาวน์โหลดและติดตั้ง **[Google TTS for MicroG-RE](https://github.com/fangkampanat/google-tts-microg)**
2. เปิดแอปเพื่อดาวน์โหลดชุดเสียงภาษาไทย / ภาษาอังกฤษ เพื่อให้ Maps อ่านชื่อถนนภาษาไทยได้ชัดเจน

#### ขั้นที่ 3: ติดตั้ง Google Maps Automotive Patch (`v1.0.0.2`)
1. ดาวน์โหลดไฟล์ **`Google-Maps-Automotive-26.10.120003.E-SL7-v1.0.0.2.apk`** จากหน้า [Releases](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases)
2. ติดตั้งลงบนหน้าจอกลาง BYD Sealion 7 (ผ่าน USB Flash Drive หรือ ADB)
3. เปิดแอป **Maps** และกดอนุญาตสิทธิ์ทุกอย่างที่ Android ร้องขอ (ตำแหน่งที่ตั้งตลอดเวลา, แจ้งเตือน ฯลฯ)
4. อนุญาตสิทธิ์ **Display over other apps (แสดงทับแอปอื่น)** ให้กับ **Maps** เพื่อให้แสดงผลแผนที่/ป้ายลูกศรบนจอเรือนไมล์ IC และ Floating Window ได้แม้พับหน้าจอ Maps
5. ไปที่ **Disable Autostart** ของรถ BYD → **ปิดสวิตช์ (Turn OFF)** สำหรับ **Maps** เพื่อให้ฟีเจอร์ Send to Car และการทำงานเบื้องหลังเสถียร *(หมายเหตุ: ระบบ BYD จะเปิดกลับทุกครั้งหลังติดตั้งหรืออัปเดตแอป)*
6. เปิด **Google Maps → Settings → BYD Sealion 7** แล้วเปิด/ปรับแต่งการแสดงผล **W-HUD** และ **จอ IC** ตามต้องการ

#### ขั้นที่ 4: การใช้งานร่วมกับ Snow AI *(ถ้าติดตั้ง Snow AI ไว้)*
- ระบบ **Snow AI NavBridge** ทำงานร่วมกันได้ทันทีโดยอัตโนมัติ
- แนะนำให้เข้าไปที่ **Google Maps → Settings → BYD Sealion 7 → ปิดตัวดักนำทางของ Snow AI (NavListener)** เพื่อไม่ให้ Snow AI ส่งข้อมูลนำทางซ้ำซ้อนขึ้นหน้าปัด (คำสั่งเสียงและการสั่งค้นหา/นำทางผ่าน Snow AI ยังทำงานได้ครบ 100%)

#### คำสั่ง ADB เสริม *(Optional — ไม่บังคับ)*
ตัว APK สามารถติดตั้งผ่าน USB หรือ `adb install` ปกติและกดอนุญาตสิทธิ์บนหน้าจอรถได้ครบโดยไม่ต้องใช้คำสั่ง ADB แต่สำหรับผู้ที่เชื่อมต่อ ADB อยู่แล้ว สามารถใช้คำสั่งทางลัดต่อไปนี้ได้:
- **เปิดสิทธิ์สวิตช์ปิด/เปิด Snow AI NavListener ใน 1 แตะ** *(หากไม่รันคำสั่งนี้ แอปจะพาเปิดหน้า Notification Access ให้กดปิดเองได้ตามปกติ)*:
  ```bash
  adb shell pm grant app.morphe.android.apps.maps.automotive android.permission.WRITE_SECURE_SETTINGS
  ```
- **ทางลัดเปิดสิทธิ์ Display over other apps (แสดงทับแอปอื่น)** แทนการกดในเมนูของรถ:
  ```bash
  adb shell appops set app.morphe.android.apps.maps.automotive SYSTEM_ALERT_WINDOW allow
  ```

### หมายเหตุด้านความปลอดภัย (Safety Note)
- แพตช์นี้เชื่อมต่อเฉพาะส่วน **การแสดงผล (Display-Only)** บนกระจกหน้า W-HUD และจอเรือนไมล์ IC เท่านั้น
- ไม่มีการแก้ไข ดัดแปลง หรือแทรกแซงระบบขับเคลื่อน ระบบเบรก ระบบจัดการพลังงาน หรือระบบความปลอดภัย (ADAS) ของตัวรถ
- ค่าความสว่าง ตำแหน่ง และมุมมองของ W-HUD ยึดตามการตั้งค่ามาตรฐานในเมนูของตัวรถทั้งหมด

---

<a id="english"></a>
## 🇬🇧 English

A customized **Google Maps Automotive (`v26.10.120003.E`, `arm64-v8a`)** build for **BYD Sealion 7 (DiLink 5.0 / Android 11)**, built upon the upstream patch foundation by **Fang ([`fangkampanat/google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches))**, adding native **W-HUD** & **Instrument Cluster (IC)** navigation integration and full **Snow AI** compatibility.

> [!IMPORTANT]
> **Download the ready-to-install signed APK from [Releases](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases).**  
> This public repository provides documentation, installation guides, and pre-built APK releases only.

> [!CAUTION]
> **Disclaimer & Testing Notice**
> - This project was created **primarily for the developer's own personal use** and is shared publicly for anyone who wishes to try it.
> - **Use at your own risk:** The developer assumes **no responsibility or liability whatsoever** for any consequences, damages, malfunctions, or issues arising from installing or using this software.
> - **Testing Diagnostics Logging:** During this testing phase, the application collects and uploads operational diagnostics logs (such as W-HUD / IC display states and app events) strictly to help identify and fix bugs. You can turn off automatic online log uploads at any time in **Google Maps → Settings → BYD Sealion 7**.
> - This is an unofficial community project and is not affiliated with or endorsed by Google, BYD, Morphe, or Snow AI.

### Key Features

1. **BYD Sealion 7 W-HUD Integration (Windshield HUD)**
   - Real-time turn-by-turn arrows, distance to next maneuver, and Thai/English street names projected directly onto the BYD Sealion 7 W-HUD.
   - Complete W-HUD icon mapping verified on BYD Sealion 7 (turns, U-turns, RHD roundabouts, forks, merges, off-ramps, destination pin, ferry, toll).
   - Automatic W-HUD session start/clean stop when navigation begins and ends.
2. **BYD Sealion 7 Instrument Cluster (IC) Display**
   - Supports both **Small Card** and **Full-Screen** IC display modes.
   - **Rounded 3D Signboard:** High-contrast emerald 3D turn-by-turn arrows with an **EV Arrival %** badge.
   - **Automatic Full-Lane Signboard Mode:** Switches to large highlighted lane guidance (up to 10 real lanes from Google Maps) whenever lane data is available, and automatically reverts to the large 3D arrow otherwise.
   - **IC Map Engine:** Supports blue **Route Polyline**, **Heading-Up / North-Up** orientation, **Auto / Light / Dark** theme, and speed-based **Auto-Zoom**.
   - **Safe Steering-Wheel Card Switching:** Zero interference with OEM cluster cards (Speed Limit, TPMS, Media) and automatic map/signboard recovery when cycling back to the navigation card.
3. **Compatibility with Snow AI**
   - Built-in **Snow AI NavBridge** support (search, search along route, start/stop navigation, route state) — works smoothly whether Snow AI is installed or not.
   - Dedicated toggle in `Settings → BYD Sealion 7` to disable **Snow AI NavListener** to prevent duplicate HUD/IC updates while keeping Snow AI voice search & map control 100% functional.
4. **Google Maps Automotive Enhancements for BYD (from v0.2.4 base)**
   - Full **MicroG-RE 7.3.0** support (Google Account sign-in, Home/Work shortcuts, phone **Send to Car**).
   - **EV Battery & Arrival %**, **Speed Limits**, **Traffic Delay & Trip Bar**, **3D Buildings**, smooth tunnel arrow, and **Floating Maps Window**.

### `BYD Sealion 7` Settings Menu

Open **Google Maps → Settings → BYD Sealion 7** to configure all options:

| Section | Available Options |
|---|---|
| **1. Master Output Switches** | Enable/disable **W-HUD** output and **Instrument Cluster (IC)** display |
| **2. IC Display Mode** | Size (**Small / Full Screen**), Content (**Map / 3D Arrow & Lanes / OEM Card**), and Small-card widget when Full-Screen Map is active |
| **3. IC Map Styling** | Orientation (**Heading-Up / North-Up**), Theme (**Auto / Light / Dark**), Speed **Auto-Zoom**, **Route Polyline**, **EV Arrival %** badge |
| **4. Snow AI Compatibility** | Auto-detects Snow AI installation and provides a toggle to disable/enable **Snow AI NavListener** |

### Requirements & Downloads

| Component | Recommended Version | Download Link | Notes |
|---|---|---|---|
| **Google Maps Patch (This APK)** | `v1.0.0.2` (`arm64-v8a`) | [GitHub Releases](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases) | `Google-Maps-Automotive-26.10.120003.E-SL7-v1.0.0.2.apk` |
| **MicroG-RE** *(Required)* | **`7.3.0`** | [MicroG-RE 7.3.0](https://github.com/MorpheApp/MicroG-RE/releases/tag/7.3.0) | Download **`microg-7.3.0-icon-arm64-v8a.apk`** (uninstall any other MicroG first) |
| **Google TTS for MicroG-RE** *(Recommended)* | Latest | [fangkampanat/google-tts-microg](https://github.com/fangkampanat/google-tts-microg) | Spoken street names when Google's online TTS voice is unavailable |
| **Target Vehicle** | DiLink 5.0 (Android 11, ARM64) | — | Developed & road-tested on **BYD Sealion 7** |

### Step-by-Step Installation Guide

#### Step 1: Install & Configure MicroG-RE 7.3.0 *(Required)*
1. Download **`microg-7.3.0-icon-arm64-v8a.apk`** from [MicroG-RE 7.3.0](https://github.com/MorpheApp/MicroG-RE/releases/tag/7.3.0) and install it on your head unit *(uninstall any previous MicroG first)*.
2. In BYD head unit settings → **Disable Autostart**, turn **OFF** for **MicroG RE**.
3. Open **MicroG-RE** and sign in to your Google account.
4. *(For Send to Car)* Enable **Cloud messaging** and keep **Device registration** turned ON inside MicroG-RE.

#### Step 2: Install Google TTS *(Recommended)*
1. Download and install **[Google TTS for MicroG-RE](https://github.com/fangkampanat/google-tts-microg)**.
2. Open it to download your preferred voice language packs (Thai / English) for clear spoken turn-by-turn street names.

#### Step 3: Install Google Maps Automotive Patch (`v1.0.0.2`)
1. Download **`Google-Maps-Automotive-26.10.120003.E-SL7-v1.0.0.2.apk`** from [Releases](https://github.com/iseplay/Google-Maps-Automotive-Patch-for-BYD-Sealion7-with-SnowAI/releases).
2. Install the APK on your BYD Sealion 7 head unit (via USB flash drive or ADB).
3. Launch **Maps** and grant all requested Android permissions (Location, Notifications, etc.).
4. Grant **Display over other apps** permission to **Maps** so the IC display and Floating Window stay active even when Maps is minimized.
5. In BYD's **Disable Autostart**, turn **OFF** for **Maps** so Send to Car and background features stay reliable *(BYD resets this after each install/update)*.
6. Open **Google Maps → Settings → BYD Sealion 7** to enable and customize **W-HUD** and **IC** options.

#### Step 4: Using with Snow AI *(Optional)*
- **Snow AI NavBridge** compatibility works out of the box.
- If Snow AI is installed, open **Google Maps → Settings → BYD Sealion 7** and enable **Disable Snow AI NavListener** to avoid duplicate HUD/IC updates while keeping Snow AI voice search and map control fully functional.

#### Optional ADB Shortcuts *(Not Required)*
Normal USB or `adb install` works out of the box with no special ADB commands required. If you already have ADB connected, these optional shortcuts are available:
- **Enable 1-tap Snow AI NavListener toggle** *(without this, tapping the switch simply opens Android's Notification Access settings so you can toggle it manually)*:
  ```bash
  adb shell pm grant app.morphe.android.apps.maps.automotive android.permission.WRITE_SECURE_SETTINGS
  ```
- **Grant Display over other apps permission via ADB** instead of the head unit UI:
  ```bash
  adb shell appops set app.morphe.android.apps.maps.automotive SYSTEM_ALERT_WINDOW allow
  ```

### Safety Note
- This patch interacts strictly with **Display-Only** interfaces (W-HUD and Instrument Cluster).
- It never modifies, overrides, or interferes with drivetrain, braking, power management, or ADAS safety systems.
- W-HUD brightness, height, and angle remain fully controlled by the vehicle's native settings.

---

## Credits & Acknowledgements / เครดิตและคำขอบคุณ

- **Fang ([`fangkampanat`](https://github.com/fangkampanat))** — Creator and maintainer of the original upstream patch repository **[`fangkampanat/google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches)** (Base v0.2.4, MicroG-RE integration, BYD EV Battery, Send to Car, Speed Limits, Traffic Delay, Floating Maps) and **[`fangkampanat/google-tts-microg`](https://github.com/fangkampanat/google-tts-microg)**. This project builds directly upon Fang's remarkable foundation.
  *(ขอขอบคุณ **คุณแฟรงค์ (`fangkampanat`)** เจ้าของรีโปต้นทาง [`google-maps-automotive-patches`](https://github.com/fangkampanat/google-maps-automotive-patches) และ [`google-tts-microg`](https://github.com/fangkampanat/google-tts-microg) ที่เป็นรากฐานสำคัญในการพัฒนาต่อยอดสำหรับ BYD Sealion 7)*
- **Snow AI Developer** — For the official **Snow AI NavBridge** library and integration protocol.
  *(ขอขอบคุณผู้พัฒนา **Snow AI** สำหรับไลบรารีและโปรโตคอล NavBridge ต้นฉบับ)*
- **[Morphe](https://github.com/MorpheApp)** & **[MicroG-RE](https://github.com/MorpheApp/MicroG-RE)** — Patching framework and MicroG-RE runtime.
- **BYD Community** — BYD Dolphin, Seal, Atto 3, Yuan Up, and Sealion 7 owners who contributed feedback and testing.

> *Disclaimer: This project is unofficial and is not affiliated with or endorsed by Google, BYD, Morphe, or Snow AI.*
