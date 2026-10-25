# Architecture

How the firmware and the Android app are built: components, tasks, data flow, the angle math, the boot sequence and the flash layout.

> Status: everything here is written and host-tested where it is hardware-independent. Nothing has run on the real board yet. Constants marked `TODO(hw)` in the code are still to be checked on hardware; see [Hardware bring-up](Hardware-Bring-Up).

## Firmware at a glance

| Item | Value |
|---|---|
| Framework | ESP-IDF 5.5.1, FreeRTOS at 1000 Hz |
| Language | C11; C++ only for XPowersLib (AXP2101 driver) |
| Board support | `waveshare/esp32_s3_touch_amoled_1_75` 3.0.1 (managed component) |
| GUI | LVGL 9.4 |
| BLE | NimBLE, peripheral only |
| Other dependencies | XPowersLib v0.3.3 (git), cJSON and mbedtls from ESP-IDF |
| Chip | ESP32-S3R8, 240 MHz, 16 MB flash (QIO), 8 MB octal PSRAM at 80 MHz |
| Version | `PROJECT_VER "0.1.0"`, project name `drillbalancer` |

The board's parts and pins are on [Hardware](Hardware).

## Components

All under `firmware/components/`, plus `firmware/main/`.

| Component | Files | Job | Host-tested |
|---|---|---|---|
| `level` | `level_math.c`, `fusion.c`, `level.c`, `accel_cal.c`, `vibration.c` | Vectors and quaternions; Mahony fusion with gyro bias learning; level modes, zero, tolerance bands, mount-calibration fit; six-position accelerometer calibration; running-motor (vibration) detector | yes (pure C) |
| `app_core` | `app_state.c` | The shared state snapshot (including the `vibrating` flag), the command queue, the activity timestamp, the common millisecond clock | |
| `settings` | `settings.c`, `settings_store.c` | Defaults, validation, JSON form (cJSON); NVS storage with version and CRC | `settings.c` |
| `board` | `pmu.cpp`, `pmu_events.c` | AXP2101 setup (charger, fuel gauge, PWR key, IRQs), status and event polling, rails off before sleep | `pmu_events.c` (register decoding) |
| `imu` | `imu.c`, `imu_frame.c` | QMI8658 register driver: FIFO, gap filling, rate measurement, self-test, wake-on-motion | `imu_frame.c` (frame decoding) |
| `power` | `power_fsm.c`, `power.c` | ACTIVE / DIM / SLEEP / OFF state machine, with the 3 min vibration hold; applying it: brightness, touch sleep, deep sleep, power-off | `power_fsm.c` |
| `ui` | `ui.c`, `ui_level.c`, `ui_settings.c`, `ui_cal.c`, `ui_logic.c`, `fonts/` | LVGL screens: level views, settings list, calibration guides, overlays | `ui_logic.c`; the screens via the UI preview |
| `ble` | `ble_service.c`, `ble_codec.c` | NimBLE GATT server, pairing, link policy; packet building and parsing | `ble_codec.c` |
| `ota` | `ota_proto.c`, `ota_update.c` | Transport-independent OTA protocol; `esp_ota_*` sink, project check, rollback confirm | `ota_proto.c` |
| `main` | `app_main.c`, `sensor_task.c`, `control.c` | Boot sequence, sensor task, control task | |

All components except `app_core` are compiled with `-Wdouble-promotion -Wshadow` (the ESP32-S3 FPU is single precision, so accidental double math is treated as a bug).

```mermaid
flowchart TB
  subgraph main
    APP[app_main.c<br/>boot sequence]
    SENS[sensor_task.c]
    CTRL[control.c]
  end
  UI[ui] --> CORE[app_core]
  BLE[ble] --> CORE
  BLE --> SET[settings]
  BLE --> OTA[ota]
  UI --> SET
  SENS --> IMU[imu]
  SENS --> LEVEL[level]
  SENS --> CORE
  CTRL --> CORE
  CTRL --> SET
  CTRL --> PWR[power]
  CTRL --> BOARD[board]
  CTRL --> SENS
  PWR --> BOARD
  PWR --> IMU
  SET --> LEVEL
  IMU --> LEVEL
  CORE --> LEVEL
  APP --> CTRL
  APP --> SENS
  APP --> UI
  APP --> BLE
```

## Tasks

| Task | Priority / core | Stack | Job |
|---|---|---|---|
| `sensor` (`main/sensor_task.c`) | 10, core 1 | 4096 | Every 20 ms (50 Hz): drain the IMU FIFO (batches of 64), apply the accelerometer calibration, run fusion on every sample, compute the level reading, publish it; feed the calibration collectors |
| LVGL | 6 | | The UI. A UI timer runs every 66 ms (about 15 Hz) and reads `app_state` snapshots |
| `control` (`main/control.c`) | 5 | 6144 | Execute app commands (from UI and BLE), waiting up to 200 ms for one; poll AXP2101 events every 200 ms and status every 500 ms; run the power state machine every loop |
| NimBLE host | core 0 | 6144 | GATT, pairing, config writes (cJSON, NVS), OTA flash writes |
| esp_timer | | | Angle notifications every 100 ms, status changes and a 1 s heartbeat, the OTA timeout, the reboot after OTA |

The stack sizes are `TODO(hw)`: their high-water marks are to be measured (bring-up step 26).

### Rules between tasks

- The UI and BLE **never touch the sensor, the PMU or other hardware**. They read `app_state` snapshots and post commands. The control task executes the commands.
- The sensor task owns the fusion filter, the level state and the calibration collectors. The control task reaches them only through `sensor_*()` calls, which take a mutex. The sensor task holds that mutex only while it runs one batch through the filter, never during I2C.
- Each producer has one setter in `app_state`; every consumer gets a consistent copy.
- Every settings writer goes through `settings_update()` (read-modify-write under a mutex). Every store posts `APP_CMD_SETTINGS_CHANGED`, and the control task then reloads everything derived from the settings. That reload is the only way a setting reaches the sensor task.

Commands (`app_cmd_id_t`): ZERO, CLEAR_ZERO, SET_MODE, NEXT_MODE (±1), MOUNT_CAL_START/FINISH, ACCEL_CAL_START/FINISH, CAL_CANCEL, SETTINGS_CHANGED, SLEEP, POWER_OFF, REBOOT, FACTORY_RESET. A calibration start carries `APP_CMD_ARG_FROM_BLE` when it came over BLE, so it can be cancelled when that link drops.

## Data flow

```mermaid
flowchart LR
  IMU[QMI8658<br/>448.4 Hz FIFO] -->|I2C, every 20 ms| ST[sensor task]
  ST -->|accel cal<br/>Mahony fusion<br/>level_compute| AS[(app_state<br/>snapshot)]
  ST -->|mount / sensor<br/>cal samples| COL[calibration<br/>collectors]
  PMU[AXP2101] -->|polled 200/500 ms| CT[control task]
  CT --> AS
  AS -->|about 15 Hz| UI[LVGL UI<br/>AMOLED]
  AS -->|10 Hz angle<br/>status on change + 1 s| BLE[NimBLE<br/>notifications]
  UI -->|commands| Q[[command queue]]
  BLE -->|commands, config| Q
  Q --> CT
  CT -->|zero, mode, cal,<br/>settings reload| ST
```

Step by step:

1. **IMU.** The QMI8658 runs at ±4 g and ±512 dps, ODR 448.4 Hz, with its on-chip low-pass filters (gyro about 24 Hz, accel about 12 Hz) and the FIFO in stream mode (128 samples).
2. **Read.** Every 20 ms the sensor task reads up to 64 samples. Samples lost while the FIFO is in read mode are found with the TIMESTAMP counter and filled in by interpolation, so the fusion time step stays fixed. The real sample rate is measured against `esp_timer` (2 s baseline; accepted within 10 % of nominal).
3. **Calibrate.** If a sensor calibration is stored, each accelerometer sample is corrected: `(raw - bias) * scale` per axis.
4. **Fuse.** Every sample goes through the Mahony filter. See [Angle math](#angle-math).
5. **Level reading.** Once per batch, `level_compute()` turns the orientation into elevation, yaw, bubble and deviation for the current mode, plus the status (on target, near, off).
6. **Publish.** The reading goes into the `app_state` snapshot with the `imu_ok`, `still` and `vibrating` flags.
7. **Activity.** Every raw accelerometer sample also goes into the vibration detector (`vibration.c`: a 6 Hz high-pass, then 0.5 s windows that are shaking when at least half their samples exceed 0.05 g; 3 shaking windows read RUNNING, 4 calm ones QUIET). If the largest bias-corrected gyro rate in a batch exceeds 0.3 rad/s, the task notes activity, but only while the accelerometer is calm, since a running motor can shake the gyro that much: fewer than half of the batch's samples may be shaking, and so may the 0.5 s window it falls in (`vib_calm()`, no hysteresis). A turn whose window is not decided yet (right after a start, an IMU restart or the motor stopping) is counted when that window closes calm and dropped if it shook. `vibrating` (RUNNING) goes to the power FSM, which counts it as activity for at most 3 min after the last noted activity (see [Power and sleep](Power-and-Sleep#vibration-while-drilling)).
8. **Consumers.** The UI redraws from the snapshot at about 15 Hz. BLE builds an angle packet every 100 ms. See [BLE protocol](BLE-Protocol).

**IMU lost.** If no new samples arrive for 200 ms, the sensor task logs `IMU lost: ...`, marks the IMU as lost and retries the init every 2 s. Meanwhile it publishes `imu_ok = false` with status OFF, so nothing ever shows green for a frozen reading. The UI shows "NO SENSOR" and ignores tap-to-zero. After a re-init, the fusion restarts at yaw 0, so the yaw reads invalid until the next zero.

## Angle math

### Frames

- **Board frame** (`fusion.h`): X to the right, Y up along the screen, Z out of the screen towards the user.
- **Drill axis:** the bit points along `-Z` with a perfect mount (the device sits on the back of the drill, screen towards the user). The [mount calibration](Calibration) replaces `-Z` with the measured axis (at most 15° away).
- **World frame:** Z up. The yaw reference is wherever the fusion started (yaw 0 at init).

### Fusion

A 6-axis Mahony filter (`fusion.c`):

| Parameter | Value |
|---|---|
| Accelerometer gain `kp` | 1.0 |
| Full accelerometer trust | `||a| - 1 g| <= 0.05 g` |
| No accelerometer correction | `||a| - 1 g| >= 0.25 g` (linear fade in between) |
| Still | gyro within 0.02 rad/s of the bias (0.1 rad/s before the bias is valid) and `||a| - 1 g| < 0.03 g`, for 0.5 s |
| Bias learning | while still: running mean, then an exponential average with tau 5 s; valid after 1 s of learning |
| Init | tilt from one accelerometer sample, yaw 0 |

There is no magnetometer, so yaw comes from the gyro alone and drifts. That is why the yaw is relative to the zero and gets a "stale" warning after `stale_s`.

### Readings

With `d` = drill axis and `up` = world up expressed in the board frame:

| Quantity | Formula | Sign |
|---|---|---|
| Elevation | `asin(d · up)` | bit above horizontal is positive |
| Heading | `atan2(dw.y, dw.x)` with `dw` = drill axis in the world frame | valid only when `hypot(dw.x, dw.y) >= 0.5`, i.e. the bit within 60° of horizontal |
| Yaw | heading relative to the zero heading | turned right is positive |
| Bubble x, y | tilt of `up` from the drill axis along the screen X and Y axes (made perpendicular to `d`) | the bubble moves towards the higher side, for floor and ceiling alike |

### Modes

| Mode | Value | Use | Deviation judged against `tol` / `near` |
|---|---|---|---|
| WALL | 0 | Horizontal hole: elevation plus relative yaw | elevation |
| FLOOR | 1 | Vertical hole in floor or ceiling: 2D bubble | `hypot(bubble_x, bubble_y)` |
| ANGLE | 2 | Hole at a set angle | elevation - `target` |

Status: `|deviation| <= tol` is ON_TARGET (green), `<= near` is NEAR (amber), otherwise OFF (white).

### Zero

`level_zero()` captures the current elevation, heading and bubble x/y. After that the readings are relative to them.

- **Yaw** is only valid when a zero is set *and* it was taken with a valid heading (bit not near vertical) *and* the bit is now within 60° of horizontal.
- **Stale:** `yaw_stale` is set once more than `stale_s` has passed since the zero.
- **Cleared by:**
  - a mode change between FLOOR and WALL/ANGLE (a zero from one family is about 90° off in the other; WALL and ANGLE share their zero);
  - a new drill axis (mount calibration);
  - a new sensor calibration;
  - *Clear zero* or a factory reset.
- **Heading reset:** after an IMU re-init the fusion restarts at yaw 0. The elevation and bubble zeros stay (they are gravity based), but yaw reads invalid until the next zero.
- **RAM only:** the zero is not stored, so a reboot or a wake from deep sleep loses it.

### Calibrations

Both are explained for users on [Calibration](Calibration). In short:

- **Sensor calibration** (`accel_cal.c`): an axis-aligned ellipsoid least-squares fit (6 unknowns: bias and scale per axis) over still poses. A pose is captured from a 0.5 s window where every axis stays within 0.02 g and the gyro within 0.1 rad/s, with a norm of 0.5-1.5 g. Poses closer than 20° to a kept one are ignored; at most 24 are kept. A direction counts as covered by a pose within 30° of it. Limits: |bias| <= 0.2 g, scale 0.9-1.1.
- **Mount calibration** (`level.c`): with the bit in a hole, rolling the drill moves the board-frame "up" vector around a cone whose axis is the drill axis. The fit takes the covariance of the up samples: the eigenvector of the smallest eigenvalue is the axis (flipped towards -Z). Checks: at least 10 samples; middle eigenvalue >= 0.005 (about ±45° of roll in a horizontal hole; this also rejects a vertical hole); smallest eigenvalue <= 1e-4 (about 0.6° off the cone, else "the bit moved"); axis within 15° of -Z. The collector drops the first 1000 ms after Start and the last 25 samples (0.5 s) before Finish, and stops at 6000 samples (2 min at 50 Hz).

## Boot sequence

From `main/app_main.c`:

```mermaid
flowchart TD
  A[log: DrillBalancer version] --> B{wake reason}
  B -- off-timer wake --> T[I2C, PMU init, IMU init] --> OFF[power off]
  B -- cold start or motion wake --> C[app_state init]
  C --> D[settings from NVS, defaults on failure]
  D --> E[I2C + PMU init: charger configured first]
  E --> F[display + brightness, headless if it fails]
  F --> G[IMU init, on failure the sensor task retries]
  G --> H[start sensor task]
  H --> I[UI init, only with a display]
  I --> J[BLE init, also creates OTA]
  J --> K[start control task]
  K --> L[OTA self-test, only after an update]
  L --> M[log boot done]
```

Notes:

- After a deep-sleep wake, the RTC hold on GPIO21 (the IMU wake line) is released first.
- On the off-timer wake, the IMU is still initialised, so the fallback to deep sleep (if the power-off does not take, for example because USB keeps the board up) can still wake on motion.
- The PMU comes up early "so a cold start on USB never charges the 1000 mAh cell with the AXP2101 defaults for long".
- The OTA self-test is described on [Firmware update (OTA)](Firmware-Update-OTA#reboot-self-test-and-rollback).

The power states after boot are on [Power and sleep](Power-and-Sleep).

## Flash layout

`firmware/partitions.csv`, 16 MB flash:

| Name | Type | Offset | Size |
|---|---|---|---|
| nvs | data/nvs | `0x9000` | `0x6000` (24 KB) |
| otadata | data/ota | `0xF000` | `0x2000` (8 KB) |
| phy_init | data/phy | `0x11000` | `0x1000` (4 KB) |
| ota_0 | app | `0x20000` | 6 MB |
| ota_1 | app | `0x620000` | 6 MB |

- There is no factory partition; rollback is enabled.
- ota_1 ends at `0xC20000`, so about 3.9 MB at the end of the flash is unused.
- NVS holds the settings (namespace `db`) and the BLE bonds (namespace `nimble_bond`).

## Configuration

- `firmware/sdkconfig.defaults` holds the board-wide options (target `esp32s3`, flash and partitions, PSRAM, caches, LVGL, rollback, console on USB Serial/JTAG).
- `firmware/sdkconfig.d/*.defaults` holds one fragment per feature: `ble`, `board`, `main`, `ui`. They are applied in name order after `sdkconfig.defaults`.
- Defaults apply only to options not yet in `sdkconfig`. After changing a defaults file, delete `firmware/sdkconfig` and `firmware/build/`.
- `DB_COMPONENTS="board;imu"` builds only some components (plus `main` and their dependencies); see [Development and testing](Development-and-Testing).

## Android app

Kotlin, Jetpack Compose (Material 3), one activity, coroutines and Flow, manual dependency injection. BLE uses Nordic's Android-BLE-Library (`no.nordicsemi.android:ble-ktx`). Package `dev.drillbalancer`, minSdk 26, target/compile SDK 37.

| Package | Content |
|---|---|
| `protocol` | The wire contract, no Android code: UUIDs, angle/status packets, commands, ATT errors, settings JSON with the firmware's limits and cross-field rules, firmware image checks, the OTA wire format and `OtaClient` (a port of `db_client.py`'s transfer loop) |
| `device` | `DeviceSession`: what the UI sees of one link. StateFlows for connection, angle, status, battery, device info, settings; suspend calls for connect, disconnect, pairing, settings and commands; a cold flow for OTA. Also `DeviceError` and `DisconnectReason` |
| `ble` | The real implementation: `BleDeviceSession` on `DrillBalancerManager` (a Nordic `BleManager`), `DeviceScanner`, `BlePermissions`, GATT error mapping, `ReconnectPolicy`, `LastDeviceStore` (DataStore) |
| `ui` | Compose screens and their ViewModels: connect, pairing, live, settings, calibrate, device, firmware update. `SessionViewModel` picks the connect screen or the tabs and owns the `PairingGate` |

```mermaid
flowchart LR
  UI[Compose screens<br/>+ ViewModels] --> Gate[PairingGate]
  UI --> DS[DeviceSession<br/>interface]
  Gate --> DS
  DS --> BDS[BleDeviceSession]
  BDS --> MGR[DrillBalancerManager<br/>Nordic BleManager]
  BDS --> OTA[OtaClient]
  MGR --> GATT[(Device GATT)]
```

- `DrillBalancerApp` creates one scanner, one last-device store and one `BleDeviceSession` per process, so a rotation keeps the link.
- BLE runs on a dedicated handler thread. Nordic's log tag is `DrillBalancerBle`.
- `PairingGate` wraps every protected action (settings save, mode tab, zero, calibrations, power commands, OTA). If the link is not bonded, or the device answers with an auth error, the action waits on the pairing screen and runs again after pairing.
- Reconnect backoff: 1, 2, 4, 8, 15 s (`ReconnectPolicy`); after a reboot or a firmware update the first attempt waits 3 s more. Drops that a retry cannot fix (sleep, power off, factory reset, `ble` switched off, Bluetooth off on the phone, wrong device) are not retried.
- The theme is dark only and uses the device's palette (green `#00E676`, amber `#FFB300`, red `#FF5252`, blue `#448AFF`, grey `#9E9E9E`).
- `FakeDeviceSession` exists only in the test sources; ViewModel tests run against it.

The screens are described on [Android app](Android-App). The protocol it speaks is on [BLE protocol](BLE-Protocol).

### Firmware as the source of truth

The firmware headers define the protocol. The app's `FirmwareConformanceTest` parses `ble_protocol.h`, `ota_proto.h`, `settings.h`, `level.h`, `accel_cal.h`, `app_state.h`, `ui_logic.c`, `ui_priv.h`, `partitions.csv` and more, and fails when a constant, limit, default, colour or packet layout in the app no longer matches. Change the firmware header first, then the app, then run the tests. See [Development and testing](Development-and-Testing).

## Related pages

- [Hardware](Hardware): parts, pins, I2C addresses
- [Power and sleep](Power-and-Sleep): the power state machine in detail
- [BLE protocol](BLE-Protocol) and [Firmware update (OTA)](Firmware-Update-OTA)
- [Simulator](Simulator): the same C core on a PC
- [Development and testing](Development-and-Testing): building and testing each part
