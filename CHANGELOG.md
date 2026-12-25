# Changelog

## v1.0.0.0 (2026-12-25)
**Initial Public Release — Google Maps Automotive Patch for BYD Sealion 7 (with Snow AI Compatibility)**

- Base Google Maps Automotive `v26.10.120003.E` (`arm64-v8a`) with MicroG-RE, EV Arrival %, Speed Limits, Traffic Delay, 3D Buildings, and Floating Maps.
- **BYD Sealion 7 W-HUD Integration:** Real-time turn-by-turn arrows, distance, and Thai/English road names with verified icon mapping for BYD Sealion 7 W-HUD.
- **BYD Sealion 7 IC Display:**
  - Rounded 3D emerald turn-by-turn signboard with EV Arrival % badge.
  - Automatic Full-Lane Signboard mode (up to 10 real lanes from Google Maps) when lane guidance is available.
  - Small & Full-Screen IC map with Route Polyline, Heading-Up / North-Up, Auto Day/Night theme, and Speed Auto-Zoom.
  - Safe steering-wheel card switching: zero interference with OEM cards (Speed Limit, TPMS, Media) and automatic map/signboard recovery when cycling back to the navigation card.
- **Snow AI Compatibility:** Built-in official Snow AI NavBridge compatibility plus a toggle in Settings → `BYD Sealion 7` to disable Snow AI NavListener if installed.
- **Clean Settings UI:** Dedicated `BYD Sealion 7` menu inside Google Maps Settings with build version shown cleanly in the dialog footer.
