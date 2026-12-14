# LilyGo T5 4.7" E-Paper Touch `[H716]` — Home Assistant Smart Dashboard (1S LiPo / 18650 Edition)

**Current Firmware:** `v2.4.1` (`esphome.project: kessellrun.lilygo-t5-dashboard`)

A complete, modular **ESPHome + Home Assistant** multi-tab capacitive touch dashboard engineered for the **LilyGo T5 4.7-Inch E-Paper Touch Non-Soldered Female Pin `[H716]`** (`ESP32-S3-WROOM-1-N16R8`, `16MB` Flash, `8MB` Octal PSRAM, `ED047TC1` `960×540` 16-grayscale E-Ink display, `GT911` capacitive touch, `PCF8563` RTC) running on a single-cell **`1S` `3.7V` LiPo or `18650` battery**.

Includes a **zero-dependency interactive HTML5 960×540 Hardware & Touch Simulator** (`simulator/index.html`) so you can test all 4 tabs, click GT911 touch hitboxes, drag the live 1S battery voltage slider (`3.20V–4.25V`), and inspect Home Assistant API calls in your browser before flashing your board.

---

## Documentation & Reports

1. **[Complete Beginner's Step-by-Step Installation & Setup Guide (`docs/STEP_BY_STEP_SETUP_GUIDE.md`)](docs/STEP_BY_STEP_SETUP_GUIDE.md)**
   - **Missing Items Checklist:** Choosing a `1S` `3.7V` LiPo or `18650` cell (`JST 2.0mm PH`), performing the **10-second Red/Black wire polarity check**, and configuring fonts.
   - **Home Assistant Setup:** Installing the File Editor add-on, loading `homeassistant/packages/lilygo_t5_dashboard.yaml`, and configuring the 5-day compact weather serializer.
   - **First-Time USB-C Flashing & Wireless OTA:** Putting the ESP32-S3 into Bootloader mode (`BOOT` + `RST`), flashing via Chrome/Edge (`web.esphome.io`), and pulling updates directly from GitHub via `esphome/remote_package.yaml`.
   - **Enabling Touch Control Permissions:** Checking *"Allow the device to perform Home Assistant actions"* in Home Assistant so tapping the screen toggles your lights, scenes, switches, and thermostat.
2. **[Battery Power Management & Test Report (`docs/BATTERY_POWER_MANAGEMENT_REPORT.md`)](docs/BATTERY_POWER_MANAGEMENT_REPORT.md)** *(ASD-STE100 Simplified Technical English)*
   - Full system power architecture, firmware optimization changelog (`503a09a` → `v2.4.1`), parallel Living Room & Bedroom `2,600 mAh` `18650` discharge test logs, and before/after Mermaid comparison charts showing a **`~9.5x` reduction in battery drain** (`13.9 mV/h` → `1.46 mV/h` across `119 h` steady state).
3. **[Hardware Pinout, 40-Pin Female Header & LiPo Battery Guide (`docs/LIPO_HARDWARE_GUIDE.md`)](docs/LIPO_HARDWARE_GUIDE.md)**
   - Complete internal ESP32-S3 GPIO map for the `[H716]` board, safe pins on the 40-pin non-soldered female socket, optional `BME280`/`SHT4x` wiring, and battery runtime math.
4. **[Open-Source References & Architectural Lineage (`docs/OPEN_SOURCE_REFERENCES.md`)](docs/OPEN_SOURCE_REFERENCES.md)**
   - How this firmware unifies `hbast/lilygo_t5_47_plus`, `nickolay/esphome-lilygo-t547plus`, `Xinyuan-LilyGO/LilyGo-EPD47`, `tolnai/esphome-dashboard-lilygo-t5`, `kotope/esphome_eink_dashboard`, and `rktdno/esphome-lilygo-t5-epaper-s3-pro`.

---

## Key Features (`v2.4.0`)

### 1. 4-Tab Interactive Capacitive Touch UI (`960×540` 16-Grayscale)
- **Persistent Top Status Bar (`y: 0..56`):** Live time (`12h AM/PM` or `24h`) and date (backed by the onboard `PCF8563` RTC), Wi-Fi RSSI bars, active Power Profile & Away Sleep pill (`AWAY SLEEP (6H)` when `zone.home == 0`), 1S battery gauge (`SoC % + Voltage + Charging icon`), plus quick-tap **`[CLEAN]`** (2-pass white-wipe anti-ghosting refresh) and **`[SLEEP]`** buttons.
- **Screen-Safe Sleep Mode (Anti-Ghosting):** When entering Deep Sleep, active Tab 0 control cards, active Tab 3 power profile cards, the active bottom nav tab, and the sleep callout banner automatically switch from solid black fills to crisp white-background outline styles so the E-Paper panel never sits in heavy black infill during long sleep cycles (zero extra battery cost).
- **Tab 0 — `CONTROLS` (Smart Home Touch Grid):** 2×3 grid of large capacitive touch cards supporting both Home Assistant `scene` (mutually exclusive active indicator) and `toggle` (`light` / `switch`) entities with optimistic visual feedback.
- **Tab 1 — `WEATHER` (Current Conditions & 5-Day Forecast):** Hero current weather card (`Temp`, `Feels Like`, `Humidity`, `Wind`, `UV Index`, `Pressure`) paired with a 5-day daily forecast (`Day | Icon | High/Low | Range Bar`) powered by Home Assistant's `weather.get_forecasts` action.
- **Tab 2 — `CLIMATE` (Multi-Room Matrix & Interactive HVAC Controller):** 2×2 room temperature/humidity matrix with comfort badges alongside an interactive Thermostat panel featuring **`[-]`** and **`[+]`** touch target-temperature buttons and indoor `CO2 (ppm)` / `AQI` gauges.
- **Tab 3 — `LIPO & POWER` (Battery Telemetry, Diagnostics & Version Info):** Visual 11-point discharge curve (`3.30V–4.20V`), real-time per-mode discharge timers, wakeup cause (`GPIO21 Wake Button`, `PCF8563 / Timer`, `Timer (RTC Guard)`, `Cold Boot / USB Reset`), firmware version (`FW: v2.4.0`), refresh counter, and interactive power-profile selector cards.

### 2. Ultra-Low-Power 1S Battery Management (`esphome/packages/lipo_power_manager.yaml`)
- **Verified `< 1 mA` Hardware Deep Sleep Teardown (`prepare_deep_sleep_peripherals`):**
  1. Drives `GT911` `INT` (`GPIO47`) low and sends the I2C hardware sleep command (`0x8040 = 0x05`, verified `0x5D=0` ACK).
  2. Shifts `0x00` into the `74HCT4094D` EPD power register (`epd_poweroff_all` sequence on `GPIO13/12/0`) to cut `VPOS`/`VNEG`/`POWER_EN` and extinguish the onboard blue LED.
  3. Isolates `13` non-strapping EPD parallel bus, I2C, touch, and ADC pins as floating inputs (`INPUT + FLOATING`) to prevent back-feeding current into the unpowered E-Paper panel.
- **Fast Single-Refresh `8 s` Timer Wakes + RTC Guard:** Untouched timer wakes sync with Home Assistant, perform a single E-Paper refresh right before sleep, and sleep early `2.5 s` after HA API connection (`8 s` max cap). An RTC-backed `entered_deep_sleep` guard prevents wakes from falsely falling into the `120 s` cold-boot OTA grace window.
- **Home Assistant Presence-Based `6 h` Away Sleep:** Subscribes to `zone.home` (configurable via `entity_home_occupancy`). When nobody is home (`zone.home == 0`), Deep Sleep automatically extends from **`30 min`** to **`6 h`** while keeping the `GPIO21` top wake button armed for instant manual wakeup.
- **3 Selectable Power Profiles:**
  1. **`Always Online (Modem Sleep)`:** Keeps Wi-Fi connected in `LIGHT` power-save mode for USB-C wall power or wireless OTA updates.
  2. **`Adaptive Hybrid`:** Instant touch response during active hours (`SoC > 35%`), automatically dropping into Deep Sleep during Quiet Hours (`23:00–06:00`), when `SoC <= 35%`, or when nobody is home.
  3. **`Max Battery (Deep Sleep)`:** Sleeps at `< 1 mA` between `30 min` Home / `6 h` Away updates and wakes immediately on the **`GPIO21` top wake button**. Projected **`60–90+ days`** per charge on a `2,600 mAh` `18650` cell.
- **Calibrated `GPIO14` ADC & Critical Low-Battery Protection (`< 3.32V`):** Uses ADC2/Wi-Fi `0V` collision debounce, a 5-sample median filter, USB-C/HX6610S charging detection, and a debounced Critical Battery Hibernate lock screen below `3.32V`.
- **Firmware Version Telemetry:** Exposes `Dashboard Firmware Version` (`v2.4.0`) and `ESPHome Build Version` as Home Assistant diagnostic text sensors.

### 3. Multi-Device GitHub Package Support
- **`esphome/remote_package.yaml`:** Self-contained GitHub package for the Living Room dashboard (`lilygo-t5-h716-dashboard`).
- **`esphome/bedroom_package.yaml` & `esphome/devices/bedroom-dashboard.yaml`:** Second-room dashboard package (`lilygo-t5-bedroom`) with independent room controls and static IP.

---

## Interactive Browser Simulator (`simulator/index.html`)

Explore the dashboard and test touch coordinates without hardware:
1. Open **`simulator/index.html`** directly in any web browser (Chrome, Edge, Firefox, or Safari — no local server or build step needed).
2. Click the bottom tabs (`CONTROLS`, `WEATHER`, `CLIMATE`, `LIPO & POWER`), tap the 6 smart home cards, adjust the HVAC setpoint with `[-]` / `[+]`, and watch the live **ESPHome <-> Home Assistant API Event Console**.
3. Use the **Hardware Control Panel** on the side to drag the **1S Battery Voltage Slider (`3.20V` to `4.25V`)**, toggle **USB-C Charging**, switch **Imperial vs. Metric**, toggle the **GT911 Touch Hitbox Overlay**, and simulate **Deep Sleep & `GPIO21` Wakeup**.

---

## Current Status & Upcoming (`v2.5.0` Roadmap)

- **Active Parallel A/B Discharge Test:** Living Room (`ec3f769`, `170.3 h` / `7.1` days elapsed, `13%`) and Bedroom (`v2.4.0`, `141.3 h` / `5.9` days elapsed, `59%`, `1.46 mV/h` over `119 h` steady state) are currently discharging to `< 10%` on `2,600 mAh` `18650` cells (see [`docs/BATTERY_POWER_MANAGEMENT_REPORT.md`](docs/BATTERY_POWER_MANAGEMENT_REPORT.md)).
- **Planned `v2.5.0` Updates (after discharge curves complete):**
  1. **Empirical `18650` SoC Curve Calibration:** Replace the generic `1S` LiPo 11-point voltage table with the measured `2,600 mAh` `18650` discharge curve across firmware and simulator.
  2. **Indefinite Critical Battery Hibernate:** Remove the `15 min` periodic check wake in Critical Battery Hibernate so a depleted device stays in indefinite Deep Sleep (zero timer wakes) until the user connects USB-C power and presses the `GPIO21` top wake button, with updated on-screen instructions.

---

## Validation

Run the automated project validator (`190` checks covering YAML syntax, C++ ID parity, substitutions, touch hitboxes, and remote package parity) before flashing or committing:

```powershell
cmd /c scripts\run_validator.bat
```

---

## Repository Structure

```text
lilygo-t5-ha-dashboard/
├── README.md                                   # Project overview, features & roadmap
├── docs/
│   ├── BATTERY_POWER_MANAGEMENT_REPORT.md      # ASD-STE100 power architecture, tests & charts
│   ├── STEP_BY_STEP_SETUP_GUIDE.md             # Beginner's hardware & HA installation guide
│   ├── LIPO_HARDWARE_GUIDE.md                  # H716 pinout, 40-pin female header & battery math
│   └── OPEN_SOURCE_REFERENCES.md               # Architectural lineage & driver references
├── esphome/
│   ├── lilygo-t5-h716-dashboard.yaml           # Local Living Room ESPHome configuration
│   ├── remote_package.yaml                     # Self-contained GitHub package (Living Room)
│   ├── bedroom_package.yaml                    # Self-contained GitHub package (Bedroom)
│   ├── devices/
│   │   └── bedroom-dashboard.yaml              # Thin Bedroom device entrypoint
│   ├── fonts/
│   │   ├── README.md                           # Font download links & MDI icon glyph table
│   │   ├── Roboto-Regular.ttf
│   │   ├── Roboto-Bold.ttf
│   │   └── materialdesignicons-webfont.ttf
│   ├── include/
│   │   └── epd_dashboard_ui.h                  # C++ 960x540 16-grayscale 4-tab UI renderer
│   └── packages/
│       ├── hardware_h716.yaml                  # ESP32-S3, Octal PSRAM, ED047TC1, GT911, PCF8563
│       ├── lipo_power_manager.yaml             # GPIO14 ADC, 11-pt SoC, Deep Sleep & Away engine
│       ├── ha_entities.yaml                    # Home Assistant sensors, switches & climate sync
│       └── touch_navigation.yaml               # GT911 960x540 touch hitboxes & HA service calls
├── homeassistant/
│   └── packages/
│       └── lilygo_t5_dashboard.yaml            # HA helpers, 5-day weather serializer & alerts
├── simulator/
│   ├── index.html                              # Interactive 960x540 E-Paper & Battery simulator
│   ├── simulator.css                           # Bezel styling, e-ink flash animations & controls
│   └── simulator.js                            # Canvas renderer, GT911 hitboxes & HA API log
└── scripts/
    ├── run_validator.bat                       # Windows wrapper for the automated validator
    └── validate_project.py                     # Automated YAML, C++ ID, and hitbox verifier
```
