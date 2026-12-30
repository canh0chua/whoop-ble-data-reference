# WHOOP Over-Bluetooth Data Reference

What a WHOOP band transmits over Bluetooth LE, what each field means, what can
be recomputed from it, and what deliberately cannot be. App-agnostic: nothing
here depends on a particular client. Everything is reconstruction from public
protocol notes, community captures, decompiled official app code, and firmware
image analysis, with confidence levels stated per claim.

Scope: WHOOP 4.0 and WHOOP 5.0 / MG (gen-5 hardware codenames MAVERICK = 5.0
and GOOSE = MG; same flat firmware image serves both boards, firmware
50.41.1.0 / 50.42.1.0).

---

## 1. Architecture: who computes what

The band and the phone app have sharply different roles.

| Layer | Computes | Does NOT compute |
|---|---|---|
| Band (5.0/MG) | HR estimate, R-R intervals, beat quality, wear detection, AGC (auto gain for optical channels), hardware pedometer count + cadence + activity class (still/walk/run), motion/rest state, strap-fit metric, sleep-window SpO2 (result packed into a nightly summary; wire location not yet confirmed) | Recovery, strain, sleep staging/hypnogram, sleep performance, HRV baselines, VO2max, Whoop Age, calories, sleep need |
| Band (4.0) | HR, R-R, beat confidence (byte 255 = best), R-R quality bit, internal pedometer (count has no confirmed wire field) | Same as above |
| Phone app (official) | Nothing health-related. It is a transport + cache + UI. Raw packets go up; finished numbers come down. | Any score, any SpO2, any calibration |
| WHOOP cloud | Recovery, strain, sleep performance/need/consistency, SpO2 %, HRV/RHR/skin-temp baselines, VO2max, Whoop Age, trends, journal correlations | — |

Official-app evidence (decompiled APK): raw strap packets are stored in a Room
database (`sensor_data_packets(timestamp, packet_revision, packet_data BLOB,
version_id)`), gzipped and POSTed to `metrics-service/v1/metrics` with
hardware/firmware/DSP version headers; the Health Monitor screen (SpO2 included)
is fetched from `coaching-service/v1/health/bff/monitor`; trends come down as
cloud enum keys (`SPO2`, `VO2_MAX`, `WHOOP_AGE`, `SLEEP_NEED`, ...). The only
"spo2" symbols in the whole app are UI/trend keys. The SpO2 calibration curve
never exists on the phone: either the strap computes a % (5.0, proven below) or
the cloud does (4.0).

Firmware evidence (5.0 image, strings + layout): a `SIGPROC` subsystem runs
continuous signal processing, with log lines
`SIGPROC: generated a valid SPO2 during sleep`,
`SIGPROC: previous SPO2 values are %d %d %d` (a 3-night rolling history of
integer values), and a 3-hour sleep-window policy that escalates to
"high-freq SPO2 mode" when no valid value is produced. SpO2 generation is
therefore real, on-strap, integer-valued, nightly — the open problem is only
which wire field carries it.

---

## 2. BLE surface

### 2.1 GATT services

| Service | UUID | Purpose |
|---|---|---|
| WHOOP proprietary | `61080001-8d6d-82b8-614a-1c8cb0f8dcc6` | Command/notify channel. Characteristics `...02` (write), `...03/04/05` (notify, used for realtime + historical offload), `...07` (extra offload lane) |
| Heart Rate | `0x180D` / `0x2A37` | Standard profile, always available fallback |
| Battery | `0x180F` | Standard |
| Device Information | `0x180A` | Standard |

Frames use a WHOOP envelope: start byte `0xAA`, type, length, payload, CRC16
(header) + CRC32 (body) for 5.0 "format-1" framing. 4.0 uses its own envelope
with the same CRC discipline. Offsets below are absolute in the reassembled
frame, not notification-local; a record can span BLE fragments.

### 2.2 Packet types (5.0/MG)

| Type | Meaning |
|---|---|
| 40 | Live HR + R-R |
| 43 | Live sensor data (layout byte selects R16 ECG / R17 filtered ECG / R21 IMU / raw optical) |
| 47 | Historical (banked) data; layout byte selects R16/R17/R18/R20/R21/R26 or unknown |
| 48 | Events (id at byte 10, u32 timestamp at 12) |
| 49 | START/END/COMPLETE metadata for bulk transfers |
| 51/52 | Dedicated live/historical IMU streams (layout documented, output unconfirmed) |

4.0 equivalents: type 40 (realtime HR+R-R), type 43 (realtime raw layouts
1,917 B IMU / 1,921 B optical), type 47 (historical v5/7/9/12/24/25).

### 2.3 Command reference (canonical matrix, IDs 1–159)

Status: **S** = supported for the firmware version, **U** = not in documented set, **P** = partial/implemented outside documented set, **O** = observed outside documented set, **?** = unknown.

| ID | WHOOP 4 (41.17.6.0) | W4 | WHOOP 5/MG (50.42.1.0) | W5 | Detail |
|---|---|:---:|---|:---:|---|
| 1 | — | U | `LINK_VALID` | S | W5 |
| 2 | — | U | — | U | — |
| 3 | `TOGGLE_REALTIME_HR` | P/U | `TOGGLE_REALTIME_HR` | S | W4 · W5 |
| 4–5 | — | U | — | U | — |
| 6 | `GET_HARDWARE_INFO` | S | — | U | — |
| 7 | `REPORT_VERSION_INFO` | S | — | U | W4 |
| 8–9 | — | U | — | U | — |
| 10 | `SET_CLOCK` | O/U | `SET_CLOCK_DEPRECATED` | S | W4 · W5 |
| 11 | `GET_CLOCK` | O/U | `GET_CLOCK_DEPRECATED` | S | W4 · W5 |
| 12–13 | — | U | — | U | — |
| 14 | `TOGGLE_GENERIC_HR_PROFILE` | S | `TOGGLE_GENERIC_HR_PROFILE` | S | W5 |
| 15 | `FORGET_BONDS` | S | `FORGET_BONDS` | S | Sensitive |
| 16 | `TOGGLE_R7_DATA_COLLECTION` | S | — | U | — |
| 17–18 | — | U | — | U | — |
| 19 | `SET_R7_REALTIME_STREAM` | S | `RUN_HAPTIC_PATTERN_MAVERICK` | S | W4 · W5 Haptics |
| 20 | `ABORT_HISTORICAL_TRANSMITS` | O/U | `ABORT_HISTORICAL_TRANSMITS` | S | W4 · W5 |
| 21 | — | U | — | U | — |
| 22 | `SEND_HISTORICAL_DATA` | O/U | `SEND_HISTORICAL_DATA` | S | W4 · W5 |
| 23 | `HISTORICAL_DATA_RESULT` | O/U | `HISTORICAL_DATA_RESULT` | S | W4 · W5 |
| 24 | — | U | — | U | — |
| 25 | `FORCE_TRIM` | S | `FORCE_TRIM` | S | Sensitive |
| 26 | `GET_BATTERY_LEVEL` | S | `GET_BATTERY_LEVEL` | S | W4 · W5 |
| 27–28 | — | U | — | U | — |
| 29 | `REBOOT_STRAP` | S | `REBOOT_STRAP` | S | W4 · W5 |
| 30–31 | — | U | — | U | — |
| 32 | `POWER_CYCLE_STRAP` | S | `POWER_CYCLE_STRAP` | S | W4 · W5 |
| 33 | `SET_READ_POINTER` | S | `SET_READ_POINTER` | S | Sensitive |
| 34 | `GET_DATA_RANGE` | S | `GET_DATA_RANGE` | S | W4 · W5 |
| 35 | `GET_HELLO_HARVARD` | S | `GET_HELLO_HARVARD` | S | W4 · W5 |
| 36 | `START_FIRMWARE_LOAD` | S | — | U | — |
| 37 | `LOAD_FIRMWARE_DATA` | S | — | U | — |
| 38 | `PROCESS_FIRMWARE_IMAGE` | S | — | U | — |
| 39 | `SET_LED_DRIVE` | S | — | U | — |
| 40 | `GET_LED_DRIVE` | S | — | U | — |
| 41 | `SET_TIA_GAIN` | S | — | U | — |
| 42 | `GET_TIA_GAIN` | S | — | U | — |
| 43 | `SET_BIAS_OFFSET` | S | — | U | — |
| 44 | `GET_BIAS_OFFSET` | S | — | U | — |
| 45 | `ENTER_BLE_DFU` | S | — | U | — |
| 46 | `SEND_R7_PACKETS` | S | — | U | — |
| 47 | `SEND_R9_PACKETS` | S | — | U | — |
| 48 | `SEND_EVENT_PACKETS` | S | `SEND_EVENT_PACKETS` | S | W5 |
| 49 | `SAVE_R7_PACKETS` | S | — | U | — |
| 50 | `SAVE_R9_PACKETS` | S | — | U | — |
| 51 | `RESET_SIGNAL_PROCESSING` | S | — | U | — |
| 52 | `SET_DP_TYPE` | S | — | U | — |
| 53 | `FORCE_DP_TYPE` | S | — | U | — |
| 54 | `GET_DP_TYPE` | S | — | U | — |
| 55 | `PERSISTENT_SAVE_R10_R11` | S | — | U | — |
| 56 | `PERSISTENT_SAVE_R9` | S | — | U | — |
| 57 | `PERSISTENT_SET_AFE_CHANNEL` | S | — | U | — |
| 58 | `CONFIGURE_RAW_TRANSMIT_ONLY` | S | — | U | — |
| 59 | `SEND_R10_R11_PACKETS` | S | — | U | — |
| 60 | `SAVE_R10_R11_PACKETS` | S | — | U | — |
| 61 | `SET_AFE_PARAMETERS` | S | `SET_AFE_PARAMETERS` | S | Config |
| 62 | `GET_AFE_PARAMETERS` | S | `GET_AFE_PARAMETERS` | S | Config |
| 63 | `SEND_R10_R11_REALTIME` | S | — | U | W4 |
| 64 | `PERSISTENT_SAVE_R10_R11_ALIAS` | S | — | U | — |
| 65 | `GET_PACKET_CONFIG` | S | — | U | — |
| 66 | `SET_ALARM_TIME` | S | `SET_ALARM_TIME` | S | W4 · W5 |
| 67 | `GET_ALARM_TIME` | S | `GET_ALARM_TIME` | S | W4 · W5 |
| 68 | `RUN_ALARM` | S | `RUN_ALARM` | S | W4 · W5 |
| 69 | `DISABLE_ALARM` | S | `DISABLE_ALARM` | S | W4 · W5 |
| 70 | `SAVE_R12_OR_R24_PACKETS` | S | — | U | — |
| 71 | `SEND_R12_OR_R24_PACKETS` | S | — | U | — |
| 72 | `PERSISTENT_SAVE_R12_OR_R24` | S | — | U | — |
| 73 | `SET_SMART_ALARM_HAPTICS_PATTERN` | S | — | U | — |
| 74 | `GET_SMART_ALARM_HAPTICS_PATTERN` | S | — | U | — |
| 75 | `GET_PROTOCOL_VERSION` | S | — | U | — |
| 76 | `GET_ADVERTISING_NAME_HARVARD` | S | — | U | W4 |
| 77 | `SET_ADVERTISING_NAME_HARVARD` | S | — | U | W4 |
| 78 | `OPERATION_UNRESOLVED` | S | — | U | — |
| 79 | `RUN_HAPTICS_PATTERN` | S | — | U | W4 |
| 80 | `GET_ALL_HAPTICS_PATTERN` | S | — | U | — |
| 81 | `START_RAW_DATA` | S | `START_RAW_DATA` | S | W4 · W5 |
| 82 | `STOP_RAW_DATA` | S | `STOP_RAW_DATA` | S | W4 · W5 |
| 83 | `VERIFY_FIRMWARE_IMAGE` | S | `VERIFY_FIRMWARE_IMAGE` | S | Updates |
| 84 | `GET_BODY_LOCATION_AND_STATUS` | S | `GET_BODY_LOCATION_AND_STATUS` | S | W4 · W5 |
| 85 | `LOAD_FIRMWARE_DATA_ALIAS` | S | — | U | — |
| 86–95 | — | U | — | U | — |
| 96 | `ENTER_HIGH_FREQ_SYNC` | S | `ENTER_HIGH_FREQ_SYNC` | S | W4 · W5 |
| 97 | `EXIT_HIGH_FREQ_SYNC` | S | `EXIT_HIGH_FREQ_SYNC` | S | W4 · W5 |
| 98 | `GET_EXTENDED_BATTERY_INFO` | S | — | U | W4 |
| 99 | `RESET_FUEL_GAUGE` | S | — | U | — |
| 100 | `CALIBRATE_CAPSENSE` | S | — | U | — |
| 101 | `RESET_CAPSENSE` | S | — | U | — |
| 102 | `ENABLE_BLE_UART` | S | — | U | — |
| 103 | `DISABLE_BLE_UART` | S | `DISABLE_BLE_UART` | S | W5 |
| 104 | — | U | — | U | — |
| 105 | — | U | `TOGGLE_IMU_MODE_HISTORICAL` | S | Config |
| 106 | `SET_IMU_DATA_STREAM` | S | `TOGGLE_IMU_MODE` | S | W4 · Config |
| 107 | `GET_IMU_DATA_STREAM` | S | `ENABLE_OPTICAL_DATA` | S | W4 · Config |
| 108 | — | U | `TOGGLE_OPTICAL_MODE` | S | Config |
| 109–114 | — | U | — | U | — |
| 115 | `START_DEVICE_CONFIG_KEY_EXCHANGE` | S | `START_DEVICE_CONFIG_KEY_EXCHANGE` | S | Config |
| 116 | `SEND_NEXT_DEVICE_CONFIG` | S | `SEND_NEXT_DEVICE_CONFIG` | S | Config |
| 117 | `START_FF_KEY_EXCHANGE` | S | `START_FF_KEY_EXCHANGE` | S | W4 · Config |
| 118 | `SEND_NEXT_FF` | S | `SEND_NEXT_FF` | S | W4 · Config |
| 119 | `SET_DEVICE_CONFIG_VALUE` | S | `SET_DEVICE_CONFIG_VALUE` | S | Config |
| 120 | `SET_FF_VALUE` | S | `SET_FF_VALUE` | S | Config |
| 121 | `GET_DEVICE_CONFIG_VALUE` | S | `GET_DEVICE_CONFIG_VALUE` | S | Config |
| 122 | `STOP_HAPTICS` | P/U | `STOP_HAPTICS` | S | W4 · W5 |
| 123 | — | U | `SELECT_WRIST` | S | ECG |
| 124 | — | U | `TOGGLE_LABRADOR_DATA_GENERATION` | S | ECG |
| 125 | — | U | `TOGGLE_LABRADOR_RAW_SAVE` | S | ECG |
| 126 | — | U | `Send raw ECG` | S | ECG |
| 127 | — | U | `Save filtered ECG` | S | ECG |
| 128 | `GET_FF_VALUE` | S | `GET_FF_VALUE` | S | Config |
| 129 | `SET_R12_REALTIME_STREAM` | S | — | U | — |
| 130 | `GET_R12_REALTIME_STREAM` | S | — | U | — |
| 131 | `SET_SEND_R19_PACKETS` | S | — | U | — |
| 132 | `GET_SEND_R19_PACKETS` | S | — | U | — |
| 133–137 | — | ? | — | U | — |
| 138 | — | ? | `SET_SIGNAL_PROCESSING_CONFIGURATION` | S | Service |
| 139 | — | ? | `TOGGLE_LABRADOR_FILTERED` | S | ECG |
| 140 | — | ? | `SET_ADVERTISING_NAME` | S | Service |
| 141 | — | ? | `GET_ADVERTISING_NAME` | S | Service |
| 142 | — | ? | `START_FIRMWARE_LOAD_NEW` | S | Updates |
| 143 | — | ? | `LOAD_FIRMWARE_DATA_NEW` | S | Updates |
| 144 | — | ? | `PROCESS_FIRMWARE_IMAGE_NEW` | S | Updates |
| 145 | — | ? | `GET_HELLO` | S | W5 |
| 146 | — | ? | `SET_CLOCK` | S | W5 |
| 147 | — | ? | `GET_CLOCK` | S | W5 |
| 148 | — | ? | `SET_WEAR_DETECTION_OVERRIDE` | S | Service |
| 149 | — | ? | `SET_LED_ACCESSIBILITY` | S | Service |
| 150 | — | ? | `Set gyro mode` | S | Config |
| 151 | — | ? | `GET_BATTERY_PACK_INFO` | S | Transport |
| 152 | — | ? | `Get gyro mode status` | S | Config |
| 153 | — | ? | `TOGGLE_PERSISTENT_R20` | S | Config |
| 154 | — | ? | `TOGGLE_PERSISTENT_R21` | S | Config |
| 155 | — | ? | `START_CERTIFICATE_TRANSFER` | S | Certs |
| 156 | — | ? | `LOAD_CERTIFICATE` | S | Certs |
| 157 | — | ? | `VERIFY_CERTIFICATE` | S | Certs |
| 158 | — | ? | `PROCESS_CERTIFICATE` | S | Certs |
| 159 | — | ? | `LOCK_DEVICE` | S | Certs |

**Key observations:**
- WHOOP 4 has 85 `S`, 47 `U` IDs 1–132; WHOOP 5/MG has 71 `S`, 88 `U` IDs 1–159.
- 34 IDs supported by both, 51 only WHOOP 4, 15 only WHOOP 5/MG within 1–132, 22 only WHOOP 5/MG at 138–159.
- Numeric overlap ≠ semantic parity; payloads differ even for same-name commands.
- Certificate commands (155–159) are new in 5.0/MG; the firmware image I inspected (50.41.1.0) has no cert/PKI strings in the main app image — the WUFF update path uses CRC, not signature verification.

---

## 3. Record layouts (decodable today)

### 3.1 5.0/MG packet 40 — live HR + R-R

| Offset | Type | Field |
|---|---|---|
| 10 | u32 | Unix seconds |
| 14 | u16 | Sub-second timestamp part (scale unconfirmed; likely 1/32768 s) |
| 16 | u8 | HR bpm |
| 17 | u8 | R-R count |
| 18+2i | u16 | R-R ticks, 1/1024 s. ms = (ticks*1000+512)//1024 |

Recomputable: live HR, HRV from R-R (RMSSD/SDNN), respiration rate via RSA
(respiratory sinus arrhythmia modulation of R-R).

### 3.2 5.0/MG R18 — biometric summary (124 bytes, CRC32 at 120)

| Offset | Type | Field |
|---|---|---|
| 9 | u8 | layout = 18 |
| 11 | u32 | record index (not a timestamp) |
| 15 | u32 | Unix seconds |
| 22 | u8 | HR bpm |
| 23 | u8 | R-R count (max 4) |
| 24+2i | u16 | R-R words, 1/1024 s |
| 33 | u8 | cardiac-adjacent flags (unresolved) |
| 36 | u8 | HR/R-R quality flags (bits 4/5 = source selection + hold) |
| 37 | u8 | alternate HR bpm (validity unresolved) |
| 38 | u16 | R-R-adjacent packed word (unresolved) |
| 41 | f32 | dynamic (gravity-removed) acceleration, g |
| 45/49/53 | f32 | gravity x/y/z, g |
| 57 | u16 | cumulative step/motion counter (hardware pedometer; software override switches source, byte 64 = 0x10 marks override) |
| 59 | u16 | cadence-like raw byte (not a documented steps/min) |
| 61 | u16 | hardware counter when override active |
| 63 | u8 | activity class: 0 still, 1 walk, 2 run |
| 64 | u8 | 0x10 when software counter override active |
| 69/71 | i16 | auxiliary thermal channels, raw/10 °C |
| 73 | u16 | skin temperature, raw/100 °C |
| 75/77/79 | u16 | raw status words (no sleep-stage meaning) |
| 81 | bitfield | 2-bit groups: bits 0-1 on-wrist/validity, 2-3 wake-quality, 4-5 motion/rest state (0 WAKE, 1 STILL, 2 SLEEP, 3 UP), 6-7 unresolved |
| 82 | u8 | sleep-adjacent raw byte (0x80/0xA0 sentinels; NOT an established SpO2) |
| 106/107 | u8 | optical baseline-like values |
| 108/109 | u8 | optical amplitude-like values (128 = signal-quality sentinel) |
| 113 | f32 | unknown finite float |
| 120 | u32 | CRC32 over [8,120) |

Zero-filled convention tail: bytes 83-103, 105, 110-112, 117-119 — **the most
likely hiding place for a banked nightly SpO2**, alongside byte 82 itself and
the R22 research channels.

### 3.3 5.0/MG R20 — optical blocks (2,140 bytes)

Header + five 422-byte blocks. Each block: valid-sample count per slot (0-50),
source/emitter selectors A/B, drive config, detector routing, range, offset,
then raw optical counts (i32 slots A, i32 slots B). A/B are emitter paths, NOT
red/IR/green labels. Block 4 (index 3) has an alternate fallback source. Dark
control = zero-drive fourth block. All values are raw counts; no calibrated
optical unit is established.

Recomputable: pulse waveform, pulse-rate cross-check vs HR, signal-quality
metrics (saturation counts, window stats from the firmware's own AGC logs).

### 3.4 5.0/MG R21 — six-axis IMU (1,244 bytes)

Accel + gyro, 100-sample columns each (u16 valid counts at 24/630, samples as
i16 arrays). ICM-45686. Retained convention: accel raw/4096 g, gyro
raw*2000/32768 deg/s, sample i at base_time + i/100 (100 Hz). Physical
configuration not independently established.

Recomputable: motion intensity, orientation, workout detection, step
estimation independent of the pedometer counter.

### 3.5 5.0/MG R22 — research packet (188 bytes, versioned)

Inner version/subversion at bytes 21/22. v9 carries 5 numeric channels
(identifier at byte 141, replay order 1,2,4,5,3), 50 samples per channel as
32-bit initial pattern + 49 i16 adjacent differences (clipped, lossy).
Channels' physical mapping is unresolved. Version preference and queue replay
behavior are configurable. This is the most plausible carrier for unannounced
derived signals.

### 3.6 5.0/MG R26 — compact optical window (88 bytes)

Optical base value (i32 at 23) + 24 i16 adjacent deltas (clamped rails);
reconstruct 25 samples by cumulative sum. Burst counter at 21, summary motion
f32 at 75, status u16 at 79, on-wrist byte 81, signal-acceptance byte 82.
~26 samples/s windows. Same encoding also appears inside 4.0 v25 records.

### 3.7 4.0 historical v24 (per-second biometric record)

| Offset | Field |
|---|---|
| 11 | u32 Unix seconds |
| 17 | u16 capacitive wear sensor status (bits 11/14/15) |
| 21 | u8 HR bpm |
| 22 | u8 R-R count |
| 23.. | u16 R-R ms |
| 32 bit0 | R-R quality flag (odds ratio 2.5 vs pulse match, p 0.014) |
| 33 | u8 packed optical spectral candidates (not green) |
| 35 | u8 beat confidence, 255 best |
| 40/44/48 | f32 gravity x/y/z |
| 52 | f32 scratch (delayed motion copy or constant) |
| 56/60/64 | f32 gravity copy |
| 68/70 | u16 capacitive refs (named spo2_red/spo2_ir; NO light, NO SpO2) |
| 72/74 | u16 capacitive live counts |
| 76 | u16 skin temp, 0.1 °C |
| 78/80/82 | u16 optical slot-control words (not respiration, not quality) |

### 3.8 4.0 historical v25 (84-byte optical burst record)

Bursts of 40 every ~20 min: u32 seconds at 11, u16 subseconds (1/32768) at 15,
burst index at 17, absolute i32 optical sample at 19 + 24 i16 deltas (25
samples @ ~26/s), f32 motion intensity at 71 (equals v24 frame 36 of the same
tick), u16 optical control word at 75 (equals v24 frame 78). Byte 77 = v24
byte 32 bit 0. No gravity. Do not infer HR from these windows.

### 3.9 4.0 realtime raw (type 43, two layouts)

1,917 B: HR at 21, R-R at 23-30, 100x3 accel i16 at 89-688, 100x3 gyro at
692-1291. 1,921 B: optical header 21-41, one 24-bit AC-coupled optical
waveform stride-4 from 42 (up to 419 samples). Wavelength identity unassigned.

---

## 4. What you can compute from these streams

Fully supported today (capture-validated math):

- **Heart rate**: direct field (packet 40, R18 @22, v24 @21).
- **HRV**: RMSSD/SDNN from range-filtered R-R; stand-in intervals (333/500/2400
  ms) must be excluded via the quality bit.
- **Respiration rate**: RSA analysis of R-R intervals (detrend, peaks >= 2 s
  apart, breath intervals 1.5-12 s, rate = 60/median-interval; RRV = std).
- **Sleep staging**: actigraphy from gravity/motion (Cole-Kripke style) plus
  HR-based refinement; motion/rest state byte gives band-side WAKE/STILL/SLEEP
  labels that are hints, not a hypnogram.
- **Recovery / strain proxies**: your own formulas over nightly HRV, RHR, skin
  temp deviation, and daily load. Cloud formulas are not reproducible.
- **Workout detection & stats**: motion + HR windows; time-in-zone, avg/peak
  HR, heart-rate recovery from R-R around workout end.
- **Steps (5.0/MG)**: hardware pedometer counter @57 with correct
  source-selection handling (57 vs 61, byte 64 marker). Caveats: no confirmed
  midnight reset, rollover unresolved, not established as equal to app steps.
- **Steps (4.0)**: no wire field; compute your own pedometer from v24
  gravity/motion.
- **Skin temperature**: R18 @73 (raw/100) or v24 @76 (0.1 °C); track deviation
  from your own baseline. Absolute accuracy unchecked.
- **Wear/quality gating**: R18 byte 81 motion/rest + on-wrist bits, beat
  confidence, AGC saturation sentinels — use to discard bad data before
  scoring.
- **Signal-level research**: raw optical waveforms (R20/R26, 4.0 v25/type-43)
  for pulse analysis; six-axis raw for custom activity models; ECG waveforms
  (R16/R17) when ECG is active.

Computed on-strap but not yet decodable:

- **SpO2 % (5.0/MG)**: proven to exist (see §1) as an integer nightly value
  with a 3-night history buffer; wire field unconfirmed. Search space: R18
  zero-tail (83-103), byte 82, R22 channels. Practical validation path:
  enable all research channels, capture a full night's history offload, and
  correlate candidate fields against the official data export
  (app.whoop.com -> Data Export) which lists per-night SpO2, HRV, RHR, skin
  temp, respiratory rate.
- **Sleep SpO2 (4.0)**: no evidence of on-strap computation; cloud-side from
  uploaded raw packets. Not recoverable from BLE alone.
- **VO2max / fitness age**: cloud-only. Approximate with public formulas
  (e.g. 15.3 x HRmax/resting-HR, or HR-pace models from recorded runs).
- **Recovery/strain/sleep-performance exact scores**: cloud-only, intentionally
  not reproducible; build your own labeled scores from the same inputs.

---

## 5. Historical data offload (how the band backfills)

Banks records to internal flash; on connection a bulk transfer drains them:

1. Client sends SET_CLOCK and a history-read request; band responds with
   metadata (record counts, burst size, remaining).
2. Records stream as type-47 packets across notify characteristics; client
   ACKs bursts; a high-water mark advances.
3. 5.0/MG queues retained research records (R22) for replay in channel order
   1,2,4,5,3 after current data; replay is not chronological across channels.

Behavioral notes: offload happens only when the band is connected and bonded;
a workout recorded while disconnected is enriched afterwards (HR backfill,
zones, HRR, rescore) once history syncs. Backlog level/threshold and
auto-shutoff are exposed by the firmware status dump. 5.0 history sync on some
firmware emits long empty-offload streaks (treat as experimental).

---

## 6. Configuration & debug surface (5.0/MG firmware 50.41/50.42)

Named feature flags (SET_CONFIG, cmd 0x78; 32-byte NUL-padded ASCII name +
value byte at offset 32):

`sigproc_wear_detect`, `enable_rfid`, `max_collection_backlog`,
`cont_collection_mode`, `whoop_live_hr_in_adv_ind_pkt`,
`whoop_live_2_hrm_devices`, `make_hrfm_visible`, `enable_raw_data_w_ecg`,
`general_ab_test`, `enable_r22_packets`, `enable_r22_v2..v9_packets`,
`disable_pip_r26_packets`, `wear_detect_bias`, `enable_pdaf_walk_det`,
`enable_maverick_model`, `hr_ch_switching`, `ir_hw_switching`,
`enable_passive_strap_fit_gen5`, `enable_sig11_during_sleep`,
`enable_sig12`, `enable_frizzle_burst_mode`, `ir_1x_enable`, `enable_rocky2`,
`enable_r22_packets` (opens the 0x2F biometric stream),
`dorset_detection_period_min`.

Notable derived behaviors from firmware strings:

- AGC scheduler states (OFF/ON/NOT-SLEEP) with ON/OFF counts — optical
  channel auto-gain, logged per-photodiode.
- BIST modes (0 daily, 1 exercise, 2 sleep) — mock-data self-test; sleep BIST
  is the mode that exercises SpO2 generation.
- AFE configs 0-8 (0 = production, 1 = "Mystic", 2-7 = Whoop Labs A-F,
  8 = "Project Frizzle" burst mode).
- On-strap HeartKey ECG library: beat features (S1/S2), quality
  (Unknown/Low/Med/High), Afib flag, present flag; raw + filtered ECG packet
  generation are separately switchable.
- HR broadcast in advertising packets, including a second concurrent HRM
  device.
- Full read-oriented console over BLE UART: sigproc menu (q), sensors menu
  (s: R18/R20/R21 enables, realtime raw), AFE register dump, flash page
  header/spare dump (h/S), NVM peek/poke, version info (v/i: main version,
  Vhash, branch, build date, bootloader version, board ID).

Hardware identity (from firmware strings): Ambiq Apollo4 Blue Plus MCU
(Cortex-M4F), MAX86176 optical AFE, ICM-45686 IMU, AS6221 skin-temp sensor,
LC709205F fuel gauge, LP5562 LED driver, DRV2625 haptics, Cordio BLE stack,
Memfault observability, QP (QPC) active-object framework.

---

## 7. Confidence & rules of interpretation

Confidence tiers used above:

- **Capture-backed**: multiple independent records validate the field
  (packet 40, R18 core, R20 structure, R21, R26, v24 core, v25 core).
- **Convention**: widely used interpretation, not independently confirmed
  (IMU scales, some thermal channels, beat-confidence semantics).
- **Hypothesis**: consistent with evidence but unproven (byte-82 SpO2
  candidate, R22 channel meanings, v24/v25 unmapped tail contents).

Rules that keep reconstructions honest:

1. Never convert an unmapped byte into a health number.
2. Validate any candidate field against an independent ground truth (the
   official per-night data export) across multiple nights/devices before
   labeling it.
3. Preserve raw values alongside decoded ones; a firmware update can silently
   change an unmapped field.
4. Quality-flag your inputs (stand-in R-R, off-wrist, saturation) before
   computing anything a human will read.
5. Versioned layouts are different layouts, not revisions of one map.

---

## 8. Method & provenance

- Community protocol work: judes.club WHOOP 5 BLE write-up and interactive
  spec; Asherlc/dofek protocol notes; b-nnett/goose issue #24 (unsolicited
  historical type-47).
- Open-source client reconstruction (NOOP Forge) for v24/v25 paired-record
  validation studies, quality-bit statistics, stand-in R-R identification.
- Decompiled official Android app: Room schemas, upload pipeline, cloud
  endpoints, absence of local computation.
- WHOOP 5.0 firmware image (maverick 50.41.1.0, unencrypted, flat
  Cortex-M4F image, vector table at +0x200): SIGPROC/SpO2 log strings, AFE
  identity, feature-flag inventory, console menus, Memfault metric names,
  HeartKey ECG output formats.

## 9. Firmware distribution & storage (official app)

How a firmware update reaches the strap, per the decompiled Android app:

1. `PeriodicFwUpdateCheckWorker` polls `POST firmware-service/v4/firmware/check`
   (`getDesiredDeviceFirmwareConfig(deviceName, chipFirmwareVersions)`) for a
   newer `DesiredDeviceFirmwareConfig`.
2. `POST firmware-service/v4/firmware/version`
   (`downloadFirmwareUpdate`) returns `DesiredDeviceFirmwareUpdate`:
   `desired_device_firmware_config` + `firmware_zip_file` (a URL) plus the
   per-chip version lists (`current_chip_firmwares`,
   `chip_firmwares_of_upgrade`). Multi-chip: the zip bundles the MCU image
   (e.g. maverick `<ver>.zbin`) plus co-processor images (Nordic BLE, MAXIM
   AFE firmware).
3. All firmware-service calls ride the normal authenticated session
   (`Authorization: Bearer`, `AuthToken`/`AuthMaterial` from
   `auth-service/v2/whoop/*`); `reportFirmwareUpdateResult` additionally sends
   `X-WHOOP-Auxiliary-Device-Id`. There is no anonymous/public download path.
4. `FirmwareUpdateWorker` requires a connected strap and a decodable
   `WhoopFwDevice`; otherwise it aborts ("Strap is not connected. Cancelling
   FW Update job").
5. The zip is cached in app-private storage at
   `/data/data/com.whoop.android/files/whoop_firmware/`, named by device
   serial and version (`<serial>-<version>` style). The helper
   (`firmwareFilesHelper`) checks this cache before re-downloading; old
   versions can accumulate until cleaned.
6. Transfer to the strap uses the on-strap WUFF update protocol (CRC-checked
   update image, parsed and flashed by the band itself — "Update image CRC
   valid" in firmware logs).

Hardware codenames (official app enum): GEN_4 (WHOOP 4.0, version 4),
MAVERICK (WHOOP 5.0, version 5), GOOSE (WHOOP MG, version 5), plus unannounced
PUFFIN / MONUMENT / SYMPHONY. Maverick and Goose share one GATT service UUID
(`fd4b0001-...`) and one firmware image with per-board feature gating (ECG is
built for Maverick and gated out on Goose: "ECG Control not supported on
Goose hardware").

Raw captures and the firmware image are not redistributed here. Trademarks and
IP belong to WHOOP, Inc.; this document describes interoperability facts for
devices their owners possess.
