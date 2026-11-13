# Architecture

How the firmware and the Android app are built: components, tasks, data flow, the recording path, the angle math, the boot sequence and the flash layout.

> Status: everything here is written and host-tested where it is hardware-independent, and the [simulator](Simulator) runs the same C core. The firmware runs on the board, including the recorder's soft-AP and microphone capture. Constants marked `TODO(hw)`, among them the microphone level and order, are still to be checked on hardware; see [Hardware bring-up](Hardware-Bring-Up).

## Firmware at a glance

| Item | Value |
|---|---|
| Framework | ESP-IDF 5.5.1, FreeRTOS at 1000 Hz |
| Language | C11; C++ only for XPowersLib (AXP2101 driver) |
| Board support | `waveshare/esp32_s3_touch_amoled_1_75` 3.0.1 (managed component) |
| GUI | LVGL 9.4 |
| BLE | NimBLE, peripheral only |
| Other dependencies | XPowersLib v0.3.3 (git), `esp_codec_dev` 1.5.11 (the ES7210; comes with the board support), cJSON and mbedtls from ESP-IDF |
| Wi-Fi | soft-AP and lwIP, only while a recording session is open |
| Chip | ESP32-S3R8, 240 MHz, 16 MB flash (QIO), 8 MB octal PSRAM at 80 MHz |
| Version | `PROJECT_VER`, read from the repository's `VERSION` file (0.2.0); project name `drillbalancer` |

The board's parts and pins are on [Hardware](Hardware).

## Components

All under `firmware/components/`, plus `firmware/main/`.

| Component | Files | Job | Host-tested |
|---|---|---|---|
| `level` | `level_math.c`, `fusion.c`, `level.c`, `accel_cal.c`, `vibration.c`, `turn.c`, `lpf.c` | Vectors and quaternions; Mahony fusion with gyro bias learning; the view (crosshair or bubble), zero, tolerance bands, mount-calibration fit; six-position accelerometer calibration; running-motor (vibration) detector; turn detector for the power policy; the software stand-in for the chip's LPFs under the recording profiles | yes (pure C) |
| `app_core` | `app_state.c` | The shared state snapshot (including the `vibrating` flag), the command queue, the activity timestamp, the common millisecond clock | |
| `settings` | `settings.c`, `settings_store.c` | Defaults, validation, JSON form (cJSON); NVS storage with version and CRC | `settings.c` |
| `board` | `pmu.cpp`, `pmu_events.c` | AXP2101 setup (charger, fuel gauge, PWR key, IRQs), status and event polling, rails off before sleep | `pmu_events.c` (register decoding) |
| `imu` | `imu.c`, `imu_frame.c` | QMI8658 register driver: FIFO, gap filling, rate measurement, self-test, wake-on-motion; the profiles (LEVEL, and RAW448, RAW448_16G, RAW897 for recordings) and the raw frames with their timestamp runs | `imu_frame.c` (frame decoding, profiles, gap plan) |
| `power` | `power_fsm.c`, `power.c` | ACTIVE / DIM / SLEEP / OFF state machine, with the 3 min vibration hold; applying it: brightness, touch sleep, deep sleep, power-off | `power_fsm.c` |
| `ui` | `ui.c`, `ui_level.c`, `ui_settings.c`, `ui_cal.c`, `ui_logic.c`, `fonts/` | LVGL screens: level views, settings list, calibration guides, overlays | `ui_logic.c`; the screens via the UI preview |
| `ble` | `ble_service.c`, `ble_codec.c` | NimBLE GATT server, pairing, link policy; packet building and parsing | `ble_codec.c` |
| `ota` | `ota_proto.c`, `ota_update.c` | Transport-independent OTA protocol; `esp_ota_*` sink, project check, rollback confirm | `ota_proto.c` |
| `recorder` | `rec_stream.c`, `rec_ring.c`, `rec_fsm.c`, `rec_ts.c`, `rec_util.c`, `recorder.c`, `rec_wifi.c`, `rec_audio.c` | The training-data recorder: stream format, PSRAM ring, session/take state machine, time keeping; the `rec` task, the Wi-Fi soft-AP and TCP stream server, I2S capture from the ES7210 | the `rec_*` files except `rec_wifi.c` and `rec_audio.c` |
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
  BLE --> REC[recorder]
  UI --> REC
  SENS --> REC
  CTRL --> REC
  REC --> CORE
  REC --> IMU
  REC --> SET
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
  APP --> REC
```

## Tasks

| Task | Priority / core | Stack | Job |
|---|---|---|---|
| `sensor` (`main/sensor_task.c`) | 10, core 1 | 4096 | Every 20 ms (50 Hz): drain the IMU FIFO (batches of 64), apply the accelerometer calibration, run fusion on every sample, compute the level reading, publish it; feed the calibration collectors; hand the raw frames to the recorder's tap; switch the IMU profile the recorder asks for |
| `rec_mic` (`components/recorder/src/rec_audio.c`) | 9, core 1 | 4096 | Created at boot; works only during a take with microphones: read the I2S DMA blocks (256 frames, 16 ms) into AUDIO records |
| LVGL | 6 | | The UI. A UI timer runs every 66 ms (about 15 Hz) and reads `app_state` snapshots |
| `control` (`main/control.c`) | 5 | 6144 | Execute app commands (from UI and BLE), waiting up to 200 ms for one; poll AXP2101 events every 200 ms and status every 500 ms; run the power state machine every loop |
| `rec` (`components/recorder/src/recorder.c`) | 5 | 6144 | The recorder's state machine: rec_ctrl commands, Wi-Fi, TCP, BLE and IMU events, a 100 ms tick (timeouts, LEVEL records at 10 Hz, STATS at 1 Hz); short steps only, so a command is answered within milliseconds |
| `rec_tx` (`components/recorder/src/rec_wifi.c`) | 4, core 0 | 4096 | Brings the soft-AP up and down (asked for by `rec`, which never waits for it); the stream server on 192.168.4.1:47100: HELLO check, HELLO_OK once `rec` holds the client, then sends the ring to that one client (Nagle on, END pushed) |
| NimBLE host | core 0 | 6144 | GATT, pairing, config writes (cJSON, NVS), OTA flash writes |
| Wi-Fi, lwIP, event loop | IDF | | Only while a recording session is open |
| esp_timer | | | Angle notifications every 100 ms, status changes and a 1 s heartbeat, rec_state notifications, the OTA timeout, the reboot after OTA, the recorder tick |

The recorder's stacks are measured on the board (bring-up step 26): `rec` about 4.5 KB (at a take's start, the SESSION settings JSON), `rec_tx` about 2.9 KB (in `esp_wifi_init()`), `rec_mic` about 2.5 KB. With 4096 bytes `rec` ran past its stack into `rec_mic`'s TCB and the board reset at the first take. The sensor, control and NimBLE stacks are still to be measured.

### Rules between tasks

- The UI and BLE **never touch the sensor, the PMU or other hardware**. They read `app_state` snapshots and post commands. The control task executes the commands. Recorder commands (BLE rec_ctrl, the REC pill's stop) go to the recorder's own queue, since a take's parameters do not fit an app command.
- The recorder's producers (the sensor tap, audio capture, touch and vibration events, the `rec` task's LEVEL and STATS) push whole records into one ring, each through a gate the state machine opens and closes, so nothing of a take follows its END.
- **OTA, a calibration and a recording session exclude each other** through one arbiter in `app_state`: `app_excl_acquire()` takes the device (an atomic test and set) at the OTA START, the calibration start (control task) and the session's OPEN (`rec` task), and `app_excl_release()` gives it back when the transfer ends, the calibration ends, or the session is closed and Wi-Fi is down. The BLE command write and the screen's calibration guides look at the owner first and refuse a calibration start where it was asked for (BUSY; a text on the screen); one that slips past them is counted as refused (`app_cal_status_t.refused`), which the guide shows too.
- The sensor task owns the fusion filter, the level state and the calibration collectors. The control task reaches them only through `sensor_*()` calls, which take a mutex. The sensor task holds that mutex only while it runs one batch through the filter, never during I2C.
- Each producer has one setter in `app_state`; every consumer gets a consistent copy.
- Every settings writer goes through `settings_update()` (read-modify-write under a mutex). Every store posts `APP_CMD_SETTINGS_CHANGED`, and the control task then reloads everything derived from the settings. That reload is the only way a setting reaches the sensor task.

Commands (`app_cmd_id_t`): ZERO, CLEAR_ZERO, MOUNT_CAL_START/FINISH, ACCEL_CAL_START/FINISH, CAL_CANCEL, SETTINGS_CHANGED, SLEEP, POWER_OFF, REBOOT, FACTORY_RESET. A calibration start carries `APP_CMD_ARG_FROM_BLE` when it came over BLE, so it can be cancelled when that link drops.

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
  CT -->|zero, cal,<br/>settings reload| ST
```

Step by step:

1. **IMU.** The QMI8658 runs at ±4 g and ±2048 dps, ODR 448.4 Hz, with its on-chip low-pass filters (gyro about 24 Hz, accel about 12 Hz) and the FIFO in stream mode (128 samples). During a recording take it may run a RAW profile instead (LPFs off, ±512 dps; ±4 g or ±16 g at 448.4 Hz, or 896.8 Hz): then every batch goes through a software copy of those LPFs (`lpf.c`, a 2nd-order Butterworth per axis) before step 3, and the recorder records the unfiltered frames.
2. **Read.** Every 20 ms the sensor task reads up to 64 samples. About 14 % of the samples are lost while the FIFO is in read mode. The board's TIMESTAMP registers read 0, so a gap cannot be seen or filled in; fusion instead shares the time since the last batch among the batch's samples (`imu_batch_step()`), which keeps rotations the right size. On a chip whose TIMESTAMP counts, as in the simulator, lost samples are found with it and filled in by interpolation, and the sample rate is measured against `esp_timer` (2 s baseline; accepted within 10 % of nominal).
3. **Calibrate.** If a sensor calibration is stored, each accelerometer sample is corrected: `(raw - bias) * scale` per axis.
4. **Fuse.** Every sample goes through the Mahony filter. See [Angle math](#angle-math).
5. **Level reading.** Once per batch, `level_compute()` turns the orientation into elevation, yaw, bubble and deviation for the current view, plus the status (on target, near, off).
6. **Publish.** The reading goes into the `app_state` snapshot with the `imu_ok`, `still` and `vibrating` flags.
7. **Activity.** Every raw accelerometer sample also goes into the vibration detector (`vibration.c`: a 6 Hz high-pass, then 0.5 s windows that are shaking when at least half their samples exceed 0.05 g; 3 shaking windows read RUNNING, 4 calm ones QUIET). Every bias-corrected gyro sample goes into the turn detector (`turn.c`: a 3 Hz 2nd-order low-pass, which keeps rotation sustained over a tenth of a second or more and averages out the motor's vibration). If its rate exceeds 0.3 rad/s anywhere in a batch, the task notes activity, whatever the accelerometer reads. The filter restarts at rest with the fusion (start-up, IMU restart), so the first samples of motor noise are no turn. `vibrating` (RUNNING) goes to the power FSM, which counts it as activity for at most 3 min after the last noted activity (see [Power and sleep](Power-and-Sleep#vibration-while-drilling)).
8. **Consumers.** The UI redraws from the snapshot at about 15 Hz. BLE builds an angle packet every 100 ms. See [BLE protocol](BLE-Protocol).

**IMU lost.** If no new samples arrive for 200 ms, the sensor task logs `IMU lost: ...`, marks the IMU as lost and retries the init every 2 s. Meanwhile it publishes `imu_ok = false` with status OFF, so nothing ever shows green for a frozen reading. The UI shows "NO SENSOR" and ignores tap-to-zero. After a re-init, the fusion restarts at yaw 0, so the yaw reads invalid until the next zero.

## Recording path

The training-data recorder (`components/recorder`) records the IMU samples as the chip delivers them (without the gap filling, and under a RAW profile without the chip's low-pass filters), both microphones and the device's level reading. BLE only controls it; the data goes over the device's own Wi-Fi soft-AP. The protocol is on [BLE protocol](BLE-Protocol#recorder), the dataset it becomes on [Training data](Training-Data).

```mermaid
flowchart LR
  ST[sensor task] -->|IMU: raw FIFO frames<br/>per timestamp run;<br/>EVENT VIB_START/STOP| RING[(stream ring<br/>4 MB PSRAM)]
  MIC[rec_mic task<br/>ES7210, I2S 16 kHz] -->|AUDIO| RING
  REC[rec task] -->|SESSION, LEVEL 10 Hz,<br/>STATS 1 Hz, EVENT, END| RING
  UI[UI touches] -->|EVENT TOUCH| RING
  RING --> TX[rec_tx task]
  TX -->|TCP 47100<br/>soft-AP| PHONE[app]
  PHONE -->|rec_ctrl over BLE| REC
  REC -->|rec_state| PHONE
  REC -->|IMU profile| ST
```

1. **Session.** OPEN allocates the ring and takes the device in the arbiter (no OTA or calibration meanwhile); `rec_tx` brings up the soft-AP `DB-XXXX-YYYY` (WPA2, a new 20-character passphrase per session, channel 6, one station). The phone joins, sends HELLO with the session token and gets HELLO_OK.
2. **Take.** TAKE_START sets the IMU profile (the sensor task applies it at its next pass), switches the microphones on if the take has any, and opens the gates of the producers. Every record goes into the ring whole; a record that does not fit is dropped, but its `seq` is still used, so the app sees the gap.
3. **IMU.** The sensor task hands each FIFO read's raw frames to the recorder (a non-blocking copy), split into runs of consecutive chip timestamps. The level pipeline still gets the gap-filled samples; the recording gets only real ones, and the gaps show as timestamp jumps.
4. **Audio.** `rec_audio.c` runs its own RX-only I2S channel on the board's pins (16 kHz, 16-bit stereo, MCLK 256 x fs) and the ES7210 with the take's microphones and gain. Each 256-frame DMA block gets an `esp_timer` timestamp; the microphones are powered only during a take.
5. **Sending.** `rec_tx` sends the ring to the one client. A send blocked for 10 s, the station leaving or TCP keepalive (5 s idle, 3 probes 2 s apart) loses the client: the take stops without END and the session waits for the phone again.
6. **End.** STOP, `max_s`, the battery (below 8 % without USB), or the IMU lost for 5 s end the take: its sources stop first, then the rest of the ring goes out and END last (DRAINING, at most 2 s; what is left after that is dropped and counted in END). A shutdown (sleep, power-off, reboot) instead drops what was not sent, queues END at once and closes the session. CLOSE, the BLE grace (120 s) and a shutdown drain the ring for 200 ms, end the stream with a FIN, give the client 1 s to close, and then take Wi-Fi down completely.

The pure parts are host-tested and also built into the simulator: `rec_stream` (the record format), `rec_ring`, `rec_fsm` (sessions, takes, faults; its output is a bitmask of actions the glue carries out), `rec_ts` (24-bit TIMESTAMP extension, rate estimates) and `rec_util` (AP credentials, the HELLO check, audio channel selection, the tap's bookkeeping).

**Raw profiles and the level.** Under RAW448, RAW448_16G and RAW897 the chip's low-pass filters are off, so the recording sees the motor's vibration. The sensor task then runs fusion, the level, both detectors and the calibration collectors on a filtered copy (`lpf.c`: a 2nd-order Butterworth per axis at the LEVEL profile's corners, accel 11.9 Hz and gyro 24.2 Hz). A profile switch changes only the decode scale and the filter, which goes on from the last sample, so the reading, the zero and the WALL heading do not jump. A measured sample rate stays in use across the switch (scaled to the new ODR). The filter cannot undo aliasing; bring-up step 31 compares it with the chip.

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
| Bubble x, y | tilt of `up` from the board's own face (`-Z`) along the screen X and Y axes; the mount calibration is not applied | the bubble moves towards the higher side, for floor and ceiling alike |

### Views

`level_t` keeps one view, picked from the absolute elevation of the drill axis (gravity alone, so it needs no zero and does not drift): the bubble from 55°, the crosshair below 35°, and in between the view it had. At boot, with no view yet, 45° is the limit. With no fresh IMU reading the view stays. The 20° gap keeps the view from flickering near 45° or while drilling with vibration. The view is the `mode` field of the reading and of the angle packet.

| View | `mode` value | Use | Deviation judged against `tol` / `near` |
|---|---|---|---|
| WALL (crosshair) | 0 | Horizontal hole: elevation plus relative yaw, along the drill axis with the mount calibration | elevation |
| LEVEL (bubble) | 1 | Vertical hole in floor or ceiling, or a surface: 2D bubble on the board's face | `hypot(bubble_x, bubble_y)` |
| (ANGLE) | 2 | The removed angle mode: reserved, never sent | |

The reserved value 2 stays because the dataset code in `dbrec.py` checks the enum. The stored settings keep two unused fields (the old mode and target) so that an OTA rollback to older firmware keeps the settings and both calibrations.

Status: `|deviation| <= tol` is ON_TARGET (green), `<= near` is NEAR (amber), otherwise OFF (white).

### Zero

`level_zero()` captures the current elevation and heading. After that the wall view's elevation and yaw are relative to them. It only works in the wall view: while the bubble shows, the control task drops the command and the BLE service refuses it with `0x8B`. The bubble is never relative to a zero.

- **Yaw** is only valid when a zero is set *and* it was taken with a valid heading (bit not near vertical) *and* the bit is now within 60° of horizontal.
- **Stale:** `yaw_stale` is set once more than `stale_s` has passed since the zero.
- **Cleared by:**
  - a new drill axis (mount calibration);
  - a new sensor calibration;
  - *Clear zero* or a factory reset.
- **Kept across the bubble view:** a trip to the bubble view (laying the drill down) does not clear the zero. It applies again when the crosshair returns, and the stale rule counts from the zero as before.
- **Heading reset:** after an IMU re-init the fusion restarts at yaw 0. The elevation zero stays (it is gravity based), but yaw reads invalid until the next zero.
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
  G --> R[recorder init: rec, rec_tx, rec_mic tasks]
  R --> H[start sensor task]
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
- The image is about 1.7 MB (with the recorder's Wi-Fi and lwIP), so each slot has about 4.3 MB to spare.
- NVS holds the settings (namespace `db`), the BLE bonds (namespace `nimble_bond`) and the recorder's board-id salt (namespace `recorder`). Wi-Fi stores nothing there.

## Configuration

- `firmware/sdkconfig.defaults` holds the board-wide options (target `esp32s3`, flash and partitions, PSRAM, caches, LVGL, rollback, console on USB Serial/JTAG).
- `firmware/sdkconfig.d/*.defaults` holds one fragment per feature: `ble`, `board`, `main`, `memory`, `recorder`, `ui`. They are applied in name order after `sdkconfig.defaults`. `recorder` puts Wi-Fi and lwIP buffers in PSRAM where they can go, keeps the Wi-Fi code out of IRAM and sizes the TCP send buffer.
- Defaults apply only to options not yet in `sdkconfig`. After changing a defaults file, delete `firmware/sdkconfig` and `firmware/build/`.
- `DB_COMPONENTS="board;imu"` builds only some components (plus `main` and their dependencies); see [Development and testing](Development-and-Testing).

## Android app

Kotlin, Jetpack Compose (Material 3), one activity, coroutines and Flow, manual dependency injection. BLE uses Nordic's Android-BLE-Library (`no.nordicsemi.android:ble-ktx`). Package `dev.drillbalancer`, minSdk 26, target/compile SDK 37.

| Package | Content |
|---|---|
| `protocol` | The wire contract, no Android code: UUIDs, angle/status/rec_state packets, commands and rec_ctrl ops, ATT errors, settings JSON with the firmware's limits and cross-field rules, firmware image checks, the OTA wire format and `OtaClient` (a port of `db_client.py`'s transfer loop) |
| `device` | `DeviceSession`: what the UI sees of one link. StateFlows for connection, angle, status, battery, device info, settings; suspend calls for connect, disconnect, pairing, settings and commands; a cold flow for OTA. Also `DeviceError` and `DisconnectReason` |
| `ble` | The real implementation: `BleDeviceSession` on `DrillBalancerManager` (a Nordic `BleManager`), `DeviceScanner`, `BlePermissions`, GATT error mapping, `ReconnectPolicy`, `LastDeviceStore` (DataStore) |
| `recorder` | The training-data engine at app scope: `RecordingController` (session, takes, the stream into a journal per take), `RecorderService` (foreground service and notification), `RecordingStore` (the takes on the phone, recovery of an interrupted journal), `SetupStore` |
| `recorder/stream` | `StreamDecoder`: the stream records of `rec_stream.h`, incremental, with CRC resync |
| `recorder/net` | `StreamLink`: `ApLink` joins the device's soft-AP for this app only (`WifiNetworkSpecifier`, no internet capability, the socket from that network); `LanLink` connects over the network the phone is on (the simulator's NO_AP, or the soft-AP joined by hand in the system settings below API 29) |
| `recorder/export` | `Finalizer`: a take's journal into the dataset files; a pure-Kotlin `FlacEncoder`; muting the audio while the motor is off |
| `recorder/label` | The auto-detector (pure Kotlin, versioned `DetectParams`), the labels and phases, the review's data |
| `upload` | Upload to the private GitHub data repo: `TokenVault` (Android Keystore AES-GCM), `HttpGitHubApi` (Git Data API on `HttpURLConnection`), `DatasetUploader` (one commit per recording), `UploadWorker` (WorkManager), `UploadQueue` |
| `ui` | Compose screens and their ViewModels: connect, pairing, live, settings, calibrate, device, firmware update, and `ui/training` (list, setup, record, review, upload settings). `SessionViewModel` picks the connect screen or the tabs and owns the `PairingGate` |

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

- `DrillBalancerApp` creates one scanner, one last-device store and one `BleDeviceSession` per process, so a rotation keeps the link. It also holds the recorder (`RecordingController`, `RecordingStore`, the auto-labeler) and the upload queue, so a take outlives its screens and a BLE drop.
- BLE runs on a dedicated handler thread. Nordic's log tag is `DrillBalancerBle`.
- `PairingGate` wraps every protected action (settings save, zero, calibrations, power commands, OTA). If the link is not bonded, or the device answers with an auth error, the action waits on the pairing screen and runs again after pairing.
- Reconnect backoff: 1, 2, 4, 8, 15 s (`ReconnectPolicy`); after a reboot or a firmware update the first attempt waits 3 s more. Drops that a retry cannot fix (sleep, power off, factory reset, `ble` switched off, Bluetooth off on the phone, wrong device) are not retried.
- The theme is dark only and uses the device's palette (green `#00E676`, amber `#FFB300`, red `#FF5252`, blue `#448AFF`, grey `#9E9E9E`).
- `FakeDeviceSession` exists only in the test sources; ViewModel tests run against it.

The screens are described on [Android app](Android-App). The protocol it speaks is on [BLE protocol](BLE-Protocol).

### Firmware as the source of truth

The firmware headers define the protocol. The app's `FirmwareConformanceTest` parses `ble_protocol.h`, `ota_proto.h`, `settings.h`, `level.h`, `accel_cal.h`, `app_state.h`, `ui_logic.c`, `ui_priv.h`, `partitions.csv` and more, and fails when a constant, limit, default, colour or packet layout in the app no longer matches. `RecStreamConformanceTest` does the same for the stream format in `rec_stream.h`, and `StreamVectorsTest` decodes the firmware's golden stream (`test_rec_golden.c`) field by field, with the values the dataset tools' own decoder checks. Change the firmware header first, then the app, then run the tests. See [Development and testing](Development-and-Testing).

## Related pages

- [Hardware](Hardware): parts, pins, I2C addresses
- [Power and sleep](Power-and-Sleep): the power state machine in detail
- [BLE protocol](BLE-Protocol) and [Firmware update (OTA)](Firmware-Update-OTA)
- [Simulator](Simulator): the same C core on a PC
- [Training data](Training-Data): what the recorder's takes become
- [Development and testing](Development-and-Testing): building and testing each part
