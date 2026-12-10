# Battery Power Management and Test Report (ASD-STE100)

**Document ID:** `LILYGO-T5-H716-PWR-001`  
**System:** LilyGo T5 4.7-Inch E-Paper Touch Dashboard (`H716`, ESP32-S3)  
**Test Devices:** Living Room (`lilygo-t5-h716-dashboard`, `192.168.1.61`) and Bedroom (`lilygo-t5-bedroom`, `192.168.1.25`)  
**Battery Type:** Single-cell (`1S`) `18650` lithium-ion cell, `2,600 mAh` nominal capacity  
**Report Status:** Active Parallel A/B Test Log (Update 7 — `2026-12-10 09:37`, Living Room `71 h` on `ec3f769` + Bedroom `41 h` on `v2.4.0`)

---

## 1. Purpose and Scope

This report records the battery power management design, firmware changes, and test results for the LilyGo T5 4.7-inch E-Paper dashboard. This report uses ASD-STE100 Simplified Technical English rules. You can update this report as new log files become available.

---

## 2. System Power Architecture

### 2.1 Hardware Components That Use Battery Power

| Component | Interface / Pin | Active Behavior | Deep Sleep Requirement |
| :--- | :--- | :--- | :--- |
| **ESP32-S3 MCU + Wi-Fi** | Internal SoC | Connects to Wi-Fi and Home Assistant API | Stop radio and enter Deep Sleep mode |
| **ED047TC1 E-Paper Display** | 8-bit parallel bus + `74HCT4094D` (`GPIO0`, `GPIO12`, `GPIO13`) | Refreshes screen in `~2.4 s` | Cut `POWER_EN` rail (blue LED off) and isolate bus pins |
| **GT911 Touch Controller** | I2C (`GPIO17`, `GPIO18`, address `0x5D`), INT (`GPIO16`/`GPIO47`) | Scans touch input every `100 ms` | Drive INT low and send I2C sleep command `0x8040 = 0x05` |
| **PCF8563 Real-Time Clock** | I2C (`GPIO17`, `GPIO18`, address `0x51`) | Keeps wall-clock time during sleep | Remains active at microamp current |
| **Battery Voltage Divider** | `GPIO14` (`100 kΩ / 100 kΩ`) | Measures battery voltage (`2:1` ratio) | Isolate `GPIO14` as floating input |
| **Wake Button** | `GPIO21` (`RTC_GPIO21`) | Wakes ESP32-S3 immediately on press | Remains armed as `EXT0` wake source |

### 2.2 Power Profiles

1. **Always Online (`Mode 0`):** The device stays on Wi-Fi in Modem Sleep mode. The device does not enter Deep Sleep mode. Use this profile for USB-C wall power or OTA firmware updates.
2. **Adaptive Hybrid (`Mode 1`):** The device stays on Wi-Fi during daytime when battery charge is above `35%`. The device enters Deep Sleep mode during Quiet Hours (`23:00` to `06:00`), when battery charge is `35%` or lower, or when nobody is home.
3. **Max Battery (`Mode 2`):** The device stays in Deep Sleep mode at all times between wake cycles. The device wakes every `30 min` when a person is home, every `6 h` when nobody is home, or immediately when you press the `GPIO21` button.

### 2.3 Expected Power Consumption Targets

| Operating State | Target Current (`3.8 V` Battery) | Target Power |
| :--- | :---: | :---: |
| **Active Wi-Fi and E-Paper Refresh** | `115 mA` to `135 mA` | `0.44 W` to `0.51 W` |
| **Wi-Fi Modem Sleep (Awake Idle)** | `18 mA` to `45 mA` | `0.07 W` to `0.17 W` |
| **Optimized Deep Sleep (`1S` Battery Port)** | `0.18 mA` to `0.33 mA` | `0.0007 W` to `0.0013 W` |

---

## 3. Firmware Changes Made During Investigation

### 3.1 Baseline Firmware (`503a09a`)

The baseline firmware had these power limitations:

* The firmware woke every `15 min` (`96` wakes per day) and stayed awake for `12 s`.
* The firmware refreshed the E-Paper display two times on each timer wake.
* The firmware did not send the sleep command to the GT911 touch controller.
* The firmware did not clear the `74HCT4094D` display power register before sleep.
* The firmware did not isolate the parallel display pins, I2C pins, or ADC pin during sleep.

### 3.2 Phase 1 Power Optimization (`5727f71`)

We made these firmware changes in commit `5727f71`:

1. Added `prepare_deep_sleep_peripherals` to shift `0x00` into the `74HCT4094D` register (`epd_poweroff_all` sequence). This action cuts display power and turns off the blue LED.
2. Added GT911 I2C sleep command (`0x8040 = 0x05`) before sleep and a boot wake pulse on `GPIO47`.
3. Removed the duplicate E-Paper refresh on timer wakes. Each untouched timer wake performs one refresh right before sleep.
4. Added early sleep completion (`2.5 s` after Home Assistant API connection, `8 s` maximum cap).
5. Changed the default Max Battery sleep interval from `15 min` to `30 min` (`1,800 s`).
6. Added Home Assistant presence tracking (`zone.home`). When nobody is home, the firmware extends Deep Sleep to `6 h` (`21,600 s`) and shows `AWAY SLEEP (6H)` in the header.

### 3.3 Phase 2 Deep Sleep Leakage Fix (`ec3f769`)

We made these firmware changes in commit `ec3f769`:

1. Drove both `GPIO47` and `GPIO16` low before the GT911 sleep command to cover all PCB revisions. Added log output (`GT911 sleep cmd sent`) to verify I2C acknowledgement.
2. Added `gpio_hold_en` on `GPIO12` (`CFG_CLK`) and `GPIO13` (`CFG_DATA`) during sleep to prevent `74HCT4094D` clock noise. Released both holds at boot (`priority: 800.0`).
3. Isolated `16` GPIO pins (`GPIO3`, `4`, `5`, `6`, `7`, `9`, `10`, `14`, `16`, `17`, `18`, `38`, `40`, `41`, `46`, `47`) as floating inputs before sleep. This action prevents current from flowing from the ESP32-S3 into the unpowered E-Paper panel and external pull-up resistors.
4. Increased the rising-voltage charge detection threshold from `0.015 V` to `0.045 V` to stop false `LiPo Battery Charging >> ON` events during normal battery discharge.

### 3.4 Phase 3 Wake-Cause Fix (`c05279d`)

We made these firmware changes in commit `c05279d` to resolve the `123 s` cold-boot wake anomaly while keeping the `< 1 mA` deep-sleep gains from `ec3f769`:

1. Removed `gpio_hold_en` on `GPIO12` and `GPIO13` and excluded ESP32-S3 strapping pins (`GPIO3`, `GPIO46`) and `GPIO16` from `kIsolatePins`. Kept `GPIO47` GT911 sleep (`0x5D=0`) and non-strapping EPD/I2C/ADC pin isolation (`13` pins).
2. Added an RTC-backed boolean `entered_deep_sleep` set right before `deep_sleep.enter`. If `esp_sleep_get_wakeup_cause()` returns `0` after deep sleep, `on_boot` treats the wake as `Timer (RTC Guard)` (`8 s` single-refresh wake) instead of entering the `120 s` cold-boot grace window.
3. Added boot diagnostic logging of `esp_sleep_get_wakeup_cause()`, `esp_reset_reason()`, and `entered_deep_sleep`.

### 3.5 Phase 4 Screen-Safe Sleep Mode (`334b08f`)

We made these display changes in commit `334b08f` to prevent E-Paper ghosting during long Deep Sleep periods with zero extra battery draw:

1. Switched active Tab 0 control cards, active Tab 3 power mode cards, the active bottom navigation tab, and the sleep callout banner from solid black fills to white-background outline styles whenever `is_going_to_sleep` is true.
2. Updated the `[ CLEAN ]` button (`trigger_full_clean_refresh`) to execute a two-pass anti-ghosting cycle: Pass 1 writes an all-white screen (`clean_wipe_pass`), and Pass 2 redraws the dashboard.

---

## 4. Test Sequence and Measured Data

### 4.1 Test 1 — USB-C Power Bank Baseline (`503a09a`)

* **Power Source:** Anker Prime `9.6K` `65 W` Power Bank via `5 V` USB-C port.
* **Duration:** `12 h`.
* **Result:** Power bank charge decreased from `100%` to `67%` (`~11.7 Wh` total loss). The power bank display showed `0.2 W` output (`~40 mA` at `5 V`) during sleep.
* **Analysis:** The `65 W` USB-C converter burned `~75%` to `80%` of the lost energy as internal overhead. Also, the `503a09a` firmware left peripherals active during sleep.

### 4.2 Test 2 — Bedroom Device 21-Hour Battery Test (`5727f71`)

* **Device:** `lilygo-t5-bedroom` (`192.168.1.25`), `2,600 mAh` `18650` battery, Max Battery profile (`30 min` wakes).
* **Log Window:** `2026-12-06 10:26` to `2026-12-07 07:27` (`21 h` total; `19 h` after surface charge settled).
* **Hardware Observation:** The onboard blue LED turned completely off during sleep.
* **Wake Behavior:** Each timer wake lasted `~8 s` and ran `1` E-Paper refresh (`~2.39 s`).

| Timestamp | Settled Time | Voltage | Battery % | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `2026-12-06 10:26` | — | `4.16 V` | `97%` | Switched to Max Battery (`30 min`) |
| `2026-12-06 11:26` | `0.0 h` | `4.10 V` | `93%` | Post-charge surface voltage settled |
| `2026-12-06 16:26` | `5.0 h` | `4.04 V` | `88%` | `-5%` |
| `2026-12-06 21:26` | `10.0 h` | `4.01 V` | `84%` | `-4%` |
| `2026-12-07 01:27` | `14.0 h` | `3.97 V` | `79%` | Includes `1 min` manual wake at `00:27` |
| `2026-12-07 04:27` | `17.0 h` | `3.95 V` | `75%` | `-4%` |
| `2026-12-07 06:27` | `19.0 h` | `3.92 V` | `70%` | `-5%` |

* **Measured Drain Rate:** `-23%` in `19 h` (`~29%` per day, or `~3.4 days` per charge).
* **Calculated Average Current:** `~31 mA` (`~0.5 mA` from wakes, `~30 mA` during sleep). This result led to the Phase 2 GPIO isolation fix (`ec3f769`).

### 4.3 Test 3 — Living Room Device Battery Test (`ec3f769`, Active)

* **Device:** `lilygo-t5-h716-dashboard` (`192.168.1.61`), `2,600 mAh` `18650` battery, Max Battery profile (`30 min` wakes).
* **Firmware Build:** `2026-12-07 08:19:42 -0800` (commit `ec3f769`).
* **Log Window (Parts 1, 2, and 3):** `2026-12-07 10:58` to `2026-12-08 06:34` (`19.6 h` total; `19.1 h` settled).

| Timestamp | Settled Time | Voltage (Settled Awake) | Battery % | Awake Duration | GT911 Sleep ACK |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Dec 7 10:59` | — | `4.19 V` | `99%` | Manual switch to Max Battery | `0x5D=0` (OK) |
| `Dec 7 11:29` | `0.0 h` | `4.14–4.15 V` | `96%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 7 14:08` | `2.6 h` | `4.12 V` | `94–95%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 7 16:46` | `5.3 h` | `4.10–4.11 V` | `93%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 7 19:57` | `8.5 h` | `4.09 V` | `92%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 7 21:32` | `10.1 h` | `4.09 V` | `92%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 7 23:40` | `12.2 h` | `4.09 V` | `92%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 8 00:11` | `12.7 h` | `4.09 V` | `92%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 8 01:15` | `13.8 h` | `4.07 V` | `91%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 8 02:51` | `15.4 h` | `4.07 V` | `91%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 8 04:26` | `17.0 h` | `4.07 V` | `90–91%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 8 06:01` | `18.5 h` | `4.06–4.07 V` | `90–91%` | `123 s` (anomaly) | `0x5D=0` (OK) |
| `Dec 8 06:34` | `19.1 h` | `4.06–4.07 V` | `90–91%` | `123 s` (anomaly) | `0x5D=0` (OK) |

* **Measured Drain Rate (`19.1 h` settled):** `-5%` to `-6%` (`-0.08 V`, from `4.14–4.15 V` to `4.06–4.07 V`), which equals `~6.5%` to `7.5%` per day (`~170 mAh` to `195 mAh` per day, or `~13` to `15` days per charge).
* **Overnight `10.5 h` Window (`19:57` to `06:34`):** Voltage decreased by only `0.02 V` (`4.09 V` to `4.07 V`, `-1%` to `-2%`).
* **Direct `19 h` Comparison (`5727f71` vs. `ec3f769`):**
  * **Test 2 (`5727f71`, `19.0 h`):** `-23%` (`-0.18 V`, `~29%` per day, `~3.4` days per charge).
  * **Test 3 (`ec3f769`, `19.1 h`):** `-5%` to `-6%` (`-0.08 V`, `~6.5%` to `7.5%` per day, `~13` to `15` days per charge) — a **`4x` improvement**, even with the `123 s` awake anomaly active.

### 4.4 14-Day Living Room Historical Comparison (`history (1).csv`, Nov 24 to Dec 8)

Home Assistant recorded `7,031` voltage samples for `lilygo-t5-h716-dashboard` from `2026-11-24 14:00Z` to `2026-12-08 15:05Z`. The data contains `5` discharge windows on the same `2,600 mAh` `18650` battery:

| Window | Dates (UTC) | Firmware State | Settled Voltage Range | Duration | Drop Rate (`mV/h`) | Voltage After `20 h` |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **Window 1** | `Nov 25 09:00Z` to `Nov 26 18:00Z` | Baseline (`503a09a`) | `4.136 V` → `3.748 V` | `33.0 h` | `11.75 mV/h` | `~3.91 V` |
| **Window 2** | `Nov 29 02:00Z` to `Nov 30 17:00Z` | Baseline (`503a09a`) | `4.125 V` → `3.642 V` | `39.0 h` | `12.38 mV/h` | `~3.92 V` |
| **Window 3** | `Nov 30 19:00Z` to `Dec 02 17:00Z` | Baseline (`503a09a`) | `4.131 V` → `3.491 V` | `46.0 h` | `13.91 mV/h` | `~3.88 V` |
| **Window 4** | `Dec 06 05:00Z` to `Dec 07 15:00Z` | Transition (`503a09a` / `5727f71`) | `4.146 V` → `3.776 V` | `34.0 h` | `10.88 mV/h` | `~3.93 V` |
| **Window 5** | `Dec 07 19:00Z` to `Dec 10 17:00Z` | **Phase 2 (`ec3f769`)** | **`4.146 V` → `3.904 V`** | **`70.0 h`** | **`3.46 mV/h`** (`4.67 mV/h` last `24 h`) | **`4.066 V`** (`3.904 V` at `70 h`) |

* **Key Before-vs-After Proof:** Before commit `ec3f769` (Window `3`), the Living Room device dropped `13.91 mV/h` and depleted to `3.491 V` in `46.0 h`. On commit `ec3f769` (Window `5`), the same device is at `3.904 V` (`67%`) after `70.0 h` settled (`71.0 h` total) while still running `123 s` wakes (`Last Wakeup Cause` remained `Cold Boot / USB Reset` since `Dec 07 08:21`).
* **Empirical `18650` Curve Insight (Window 3):** Window `3` captured a full `46 h` discharge from `4.131 V` to `3.491 V`. The `18650` cell follows an almost linear slope from `4.03 V` down to `3.50 V` (`3.74 V ≈ 35%`, `3.67 V ≈ 24%`, `3.58 V ≈ 13%`), which differs from the generic `1S` LiPo pouch curve currently in the firmware. Window `5` will confirm this curve at low current once it reaches `< 10%`.

### 4.5 Test 4 — Bedroom Device Parallel A/B Test (`c05279d` → `v2.4.0`, Active)

* **Device:** `lilygo-t5-bedroom` (`192.168.1.25`), `2,600 mAh` `18650` battery, Max Battery profile (`30 min` Home / `6 h` Away).
* **Firmware Build:** Started on commit `c05279d` (`2026-12-08 13:30 PST`, `8 s` wake fix); updated wirelessly to **`v2.4.0`** (commit `0808e3a`, adding Screen-Safe Sleep Mode, 2-pass `[ CLEAN ]`, and version telemetry) on `2026-12-09 ~10:50 PST` without recharging.
* **Test Start (Full Charge):** `2026-12-08 16:00 PST` (`4.181 V`).
* **Settled Window:** `2026-12-08 21:00 PST` to `2026-12-10 09:00 PST` (`36.0 h` settled; `41.0 h` total).

| Timestamp (PST) | Elapsed (Settled) | Hourly Median Voltage | Reported SoC | Wake / Event Notes |
| :--- | :---: | :---: | :---: | :--- |
| `Dec 8 16:00` | — | `4.181 V` | `99%` | Test start (full charge); `Timer (RTC Guard)` active |
| `Dec 8 21:00` | `0.0 h` | `4.119 V` | `93%` | Post-charge surface voltage settled (`GPIO21` wake at `21:44`) |
| `Dec 9 02:00` | `5.0 h` | `4.079 V` | `91%` | Overnight unattended sleep (`GPIO21` wake at `00:33`) |
| `Dec 9 08:00` | `11.0 h` | `4.073 V` | `90%` | Flat plateau before OTA update |
| `Dec 9 11:00` | `14.0 h` | `4.030 V` | `88%` | Temporary load dip during wireless OTA flash to `v2.4.0` |
| `Dec 9 14:00` | `17.0 h` | `4.050 V` | `89%` | Post-OTA voltage rebound |
| `Dec 9 17:00` | `20.0 h` | `4.033 V` | `87%` | `PCF8563 / Timer` at `17:26` |
| `Dec 10 01:00` | `28.0 h` | `4.025 V` | `86%` | Overnight steady state |
| `Dec 10 07:00` | `34.0 h` | `4.022 V` | `85%` | Overnight steady state (`Timer (RTC Guard)` / `PCF8563 / Timer`) |
| `Dec 10 09:00` | `36.0 h` | `4.023 V` | `85%` | Latest sample (`-8%` over `36.0 h` including OTA flash) |

* **Wake Fix Verification (`Last Wakeup Cause`):** Bedroom alternated cleanly between native `PCF8563 / Timer` and `Timer (RTC Guard)` across all automatic wakes (`16:26`, `17:26`, `03:23`, `03:53`, `05:23`, `05:53`, `08:53`, `09:23`). The RTC guard caught every `wakeup_cause == 0` wake so the device never entered the `120 s` cold-boot grace window.
* **Direct `19 h` Parallel A/B Comparison (`Dec 9 14:00` to `Dec 10 09:00`):**
  * **Living Room (`ec3f769`, `123 s` wakes):** `4.000 V` → `3.904 V` (`-0.096 V`, **`~5.1 mV/h`**).
  * **Bedroom (`v2.4.0`, `8 s` wakes):** `4.050 V` → `4.023 V` (`-0.027 V`, **`1.42 mV/h`**; only **`0.002 V`** over the `8 h` overnight window `01:00` to `09:00`).
  * **A/B Result:** Fixing the `123 s` wake anomaly cut Bedroom's voltage drop rate by **`~3.6x`** compared to the Living Room device running in parallel.

### 4.6 Before-and-After Battery Drain Comparison Charts

#### Settled Battery Voltage Over `36 h` (`2,600 mAh` `18650` Cell)

```mermaid
xychart-beta
    title "Settled 18650 Battery Voltage Over 36 Hours (Before vs. After)"
    x-axis ["0h", "6h", "12h", "18h", "24h", "30h", "36h"]
    y-axis "Battery Voltage (V)" 3.50 --> 4.20
    line [4.13, 4.05, 4.00, 3.91, 3.83, 3.74, 3.65]
    line [4.15, 4.10, 4.07, 4.06, 4.06, 4.05, 4.04]
    line [4.12, 4.08, 4.07, 4.05, 4.03, 4.02, 4.02]
```

* **`Baseline 503a09a`** (steepest drop): Living Room Window 3 (`13.9 mV/h`, depleted to `3.49 V` at `46 h`).
* **`Phase 2 ec3f769`** (middle curve): Living Room Window 5 (`< 1 mA` sleep + `123 s` wake anomaly).
* **`Phase 3/4 v2.4.0`** (flattest tail): Bedroom Test 4 (`< 1 mA` sleep + `8 s` wakes; includes wireless OTA at `14 h`).

#### Settled Battery Percentage (`%`) Over `36 h` (`2,600 mAh` `18650` Cell)

```mermaid
xychart-beta
    title "Settled 18650 Battery Percentage Over 36 Hours (Before vs. After)"
    x-axis ["0h", "6h", "12h", "18h", "24h", "30h", "36h"]
    y-axis "Battery Charge (%)" 0 --> 100
    line [95, 89, 83, 68, 52, 28, 14]
    line [96, 93, 91, 90, 90, 89, 88]
    line [93, 91, 90, 89, 86, 85, 85]
```

* **`Baseline 503a09a`** (steepest drop): `95%` → `14%` over `36 h` (`-81%`, Living Room Window 3).
* **`Phase 2 ec3f769`** (top curve): `96%` → `88%` over `36 h` (`-8%`, Living Room Window 5; dropped to `67%` by `70 h` due to `123 s` wakes).
* **`Phase 3/4 v2.4.0`** (flattest tail): `93%` → `85%` over `36 h` (`-8%` including wireless OTA at `14 h`; only `-1%` over the final `12 h`).

#### Steady-State Voltage Drop Rate by Firmware Stage (`mV/h`, Lower Is Better)

```mermaid
xychart-beta
    title "Measured Battery Drain Rate by Firmware Stage (mV/h)"
    x-axis ["Baseline 503a09a", "Phase 1 5727f71", "Phase 2 ec3f769", "Phase 3/4 v2.4.0"]
    y-axis "Drop Rate (mV/h)" 0 --> 15
    bar [13.9, 9.5, 3.5, 1.4]
```

* **Total Reduction:** Steady-state voltage drop decreased from **`13.9 mV/h`** (Baseline `503a09a`) to **`1.4 mV/h`** (`v2.4.0` post-OTA steady state) — a **`~10x`** reduction in battery drain.

### 4.7 Unified `18650` State-of-Charge (SoC) Curve (Living Calibration)

This section defines a single unified voltage-to-percentage curve for all LilyGo T5 dashboards powered by `2,600 mAh` `18650` cells. We calculate each `10%` point as the **arithmetic mean** of all discharge datasets that have completed through that SoC tier, with fixed safety endpoints at `4.20 V` (`100%`) and `3.30 V` (`0%`). We update this table and curve with each new Home Assistant data dump until Living Room Window 5 and Bedroom Test 4 reach less than `10%`.

```mermaid
xychart-beta
    title "Unified 18650 Battery SoC Curve (Arithmetic Mean of Measured Runs)"
    x-axis ["0%", "10%", "20%", "30%", "40%", "50%", "60%", "70%", "80%", "90%", "100%"]
    y-axis "Cell Voltage (V)" 3.30 --> 4.20
    line [3.30, 3.53, 3.62, 3.70, 3.78, 3.84, 3.91, 3.98, 4.03, 4.06, 4.20]
```

* **`Unified 18650 Curve (Mean)`:** Single best-estimate SoC lookup curve for all dashboard SoC plots (`4.20 V` down to `3.30 V`).

| State of Charge | Living Room `W2` (`38.9 h`) | Living Room `W3` (`46.1 h`) | Living Room `W5` (`70 h`, Active) | Bedroom `Test 4` (`36 h`, Active) | **Unified `18650` Curve (Mean)** | Current `v2.4.0` `kCurve` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`100%`** | `4.20 V` | `4.20 V` | `4.20 V` | `4.20 V` | **`4.20 V`** | `4.20 V` |
| **`90%`** | `4.06 V` | `4.05 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`4.06 V`** | `4.06 V` |
| **`80%`** | `4.05 V` | `4.02 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`4.03 V`** | `3.98 V` |
| **`70%`** | `4.01 V` | `3.96 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`3.98 V`** | `3.92 V` |
| **`60%`** | `3.93 V` | `3.89 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`3.91 V`** | `3.87 V` |
| **`50%`** | `3.86 V` | `3.82 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`3.84 V`** | `3.82 V` |
| **`40%`** | `3.80 V` | `3.75 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`3.78 V`** | `3.79 V` |
| **`30%`** | `3.72 V` | `3.67 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`3.70 V`** | `3.75 V` |
| **`20%`** | `3.64 V` | `3.61 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`3.62 V`** | `3.70 V` |
| **`10%`** | — | `3.53 V` | *Pending `< 10%`* | *Pending `< 10%`* | **`3.53 V`** | `3.61 V` |
| **`0%`** | `3.30 V` | `3.30 V` | `3.30 V` | `3.30 V` | **`3.30 V`** | `3.30 V` |

* **Calculation Method:**
  * For `20%` through `90%`, the Unified `18650` value is the arithmetic mean of Living Room `W2` and Living Room `W3` (for example, `70% = (4.005 + 3.958) / 2 = 3.98 V`).
  * For `10%`, only `W3` discharged below `3.64 V`, so `W3` (`3.53 V`) sets the current estimate.
  * For `100%` (`4.20 V`) and `0%` (`3.30 V`), endpoints are fixed for full-charge ceiling and cell safety.
  * When Living Room `W5` (currently `3.904 V`) and Bedroom `Test 4` (currently `4.023 V`) complete their discharge runs to less than `10%`, their full-run deciles will be added to the table and averaged into the Unified `18650` Curve for firmware `v2.5.0`.

---

## 5. Findings From Test 3 (Parts 1, 2, and 3)

### 5.1 Confirmed Deep Sleep Breakthrough

1. **GT911 Touch Sleep Confirmed:** Every sleep entry logged `GT911 sleep cmd sent (0x5D=0, 0x14=2)`. Code `0` confirms the GT911 controller at I2C address `0x5D` acknowledged the sleep command.
2. **Deep Sleep Current Is Now Under `1 mA`:**
   * Total daily battery use in Test 3 is `~170 mAh` to `195 mAh` per day (`~7 mA` to `8 mA` overall average).
   * The `123 s` wake anomaly (`48` wakes per day `× 123 s = 1.64 h` per day at `~100–120 mA`) accounts for `~164 mAh` to `197 mAh` per day — nearly **all** of the measured battery drain.
   * The remaining Deep Sleep current is now **under `~1 mA`** (down from `~30 mA` in Test 2).
3. **Projected Runtime After Wake Fix:** When we restore `8 s` wakes (`~13 mAh` per day), total daily use drops to approximately `~20 mAh` to `35 mAh` per day (`~0.8%` to `1.4%` per day). That gives an estimated **`60` to `90+` days** per charge on a `2,600 mAh` `18650` battery.
4. **Presence-Based `6 h` Away Deep Sleep Verified on Both Devices (`history (3).csv`):**
   * **Living Room:** Slept from `2026-12-08 19:15 PST` to `2026-12-09 01:11 PST` (`5.93 h` / `356 min` — full `6 h` timer cycle).
   * **Bedroom:** Entered `6 h` Away Sleep at `2026-12-08 19:00 PST` and woke immediately on manual `GPIO21` press at `21:44 PST` (`2.73 h`); completed a full `6 h` Away Sleep cycle from `2026-12-09 17:26 PST` to `2026-12-09 23:23 PST` (`5.96 h` / `358 min`).

### 5.2 Confirmed Anomaly — `123 s` Awake Window on Every Wake (`ec3f769`)

* **Symptom:** In Test 3, every `30 min` wake stayed awake for `123 s` instead of `8 s` and refreshed the E-Paper display `3` to `4` times per wake.
* **Confirmed Root Cause (`history.csv`):** Home Assistant `Last Wakeup Cause` history confirms the exact change:
  * On `2026-12-06 10:48` (commit `5727f71`), the device reported `PCF8563 / Timer` and ran normal `8 s` wakes.
  * On `2026-12-07 08:21` (after flashing commit `ec3f769`), `Last Wakeup Cause` changed to `Cold Boot / USB Reset` and remained `Cold Boot / USB Reset` across all subsequent `30 min` wakes.
  * Because `on_boot` sets `is_cold_boot = true` on `Cold Boot / USB Reset`, every `30 min` wake enters the `120 s` OTA grace window.
* **Impact:** Staying awake `123 s` every `30 min` (`98 min` per day at `~80–120 mA`) wastes approximately `130 mAh` to `190 mAh` per day (`~5%` to `7%` per day). Fixing this anomaly will increase battery life further.

---

## 6. Next Steps

1. **Full Discharge Data Collection:** Continue collecting Living Room (`ec3f769`) and Bedroom (`v2.4.0`) logs without recharging until battery charge reaches less than `10%`. This full discharge curve provides exact time-versus-voltage points for the `2,600 mAh` `18650` cell.
2. **Calibrate Power Tab SoC Curve (`v2.5.0`):** Replace the generic `1S` LiPo 11-point lookup table in `lipo_power_manager.yaml`, `epd_dashboard_ui.h`, `remote_package.yaml`, and `simulator/simulator.js` with the measured `18650` discharge curve so the Power tab SoC graph and percentage match real battery behavior.
3. **Harden Critical Battery Hibernate (`v2.5.0`):** Remove the `15 min` periodic wake timer from Critical Battery Hibernate so the device stays in indefinite Deep Sleep (zero timer wakes) until the user connects USB-C power and presses the `GPIO21` top wake button. Update the Critical Battery E-Paper screen message to instruct the user to connect USB-C power and press the wake button to resume.
4. **Update Living Room Device:** After the Living Room discharge run reaches less than `10%`, flash `v2.5.0` to bring both devices onto the `8 s` wake fix, Screen-Safe Sleep Mode, calibrated `18650` SoC curve, and hardened Critical Battery Hibernate.
