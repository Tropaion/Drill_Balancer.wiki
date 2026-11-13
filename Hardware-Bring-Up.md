# Hardware bring-up

The board arrived on 2026-10-29 and runs the firmware, together with the app on a real phone, recording sessions included. The steps and the [measurements table](#measurements-to-record) record each result so far.

This page follows the bring-up checklist in [`firmware/README.md`](https://github.com/Tropaion/Drill_Balancer/blob/main/firmware/README.md#bring-up-checklist-hardware) (36 steps) and the app's first-run checklist in [`app/README.md`](https://github.com/Tropaion/Drill_Balancer/blob/main/app/README.md#first-run-on-real-hardware) (16 items). Every `TODO(hw)` marker in the firmware maps to one of the 36 steps.

Keep a serial monitor open for all steps (from `firmware/`, with ESP-IDF exported; see [Getting started](Getting-Started)):

```sh
idf.py -p /dev/ttyACM0 monitor
```

## Overview

```mermaid
flowchart LR
  A["Before power<br/>1-2"] --> B["Power, AXP2101<br/>3-7"]
  B --> C["IMU, QMI8658<br/>8-15"]
  C --> D["Sleep and wake<br/>16-21"]
  D --> E["Display and UI<br/>22"]
  E --> F["BLE and OTA<br/>23-26"]
  F --> R["Recorder<br/>27-36"]
  R --> G["App on a phone<br/>16 items"]
```

## Before power

**1. Battery polarity. Check this before you plug the cell in.**

Measure the cell's connector with a multimeter and compare it with the BAT+/BAT- marking at the board's battery socket. LiPo connectors of the same shape (here MX1.25 / Micro JST 1.25) come wired both ways. **Reverse polarity destroys the AXP2101.** See [Hardware](Hardware).

**2. First power-up on USB, without the battery.**

Flash and check the log for these lines:

- `DrillBalancer v...`
- the PMU line with `battery absent ... VBUS on`
- `QMI8658 6DOF 448.4 Hz`
- `boot done`
- no I2C errors

## Power (AXP2101)

| Step | Check | Code |
|---|---|---|
| 3. Rails | VCC3V3 (DCDC1) at 3.3 V and A3V3 (ALDO1) at 3.3 V. Compare the rail table at the top of `pmu.cpp` with Waveshare's board schematic. | `components/board/src/pmu.cpp` |
| 4. Charging | Battery (after step 1) and USB connected; USB meter or ammeter in series with the cell. REG 0x61 reads 0x02 (50 mA precharge; the log says so if not). Constant current stays at no more than 400 mA (the cell allows 500 mA). Charging stops at about 25 mA and 4.2 V. Log, BLE status and UI show charging and charge-done. The cell does not get warm. | `pmu.cpp` |
| 5. Fuel gauge at boot | Log `pmu_get_status()` for the first 10 s after a cold start and after a battery swap. The low-battery power-off is armed after 5 s; if the gauge reports nonsense for longer, raise the delay. Check that the burst reads of REG 00-01, 34-35 and 48-4A work: the logged battery voltage matches a meter on the cell, and the PWR key events of step 7 arrive. | `main/control.c` `BATTERY_SETTLE_MS`; `pmu.cpp` |
| 6. Power-off | Measure how long VCC3V3 takes to drop after `pmu_power_off()`. With USB connected: does it stay off or come back? The PWR key turns it on again. | `components/power/src/power.c` `POWER_OFF_SETTLE_MS` |
| 7. PWR key | Short press = sleep, 1.5 s hold = clean off, 4 s hold = hardware off. Power on with presses of about 0.5 s, 1.2 s and 2 s: the device must stay on (log: "ignored: power-on press"). | `main/control.c` `PWRKEY_BOOT_IGNORE_MS` |

## IMU (QMI8658)

| Step | Check | Code |
|---|---|---|
| 8. Byte order | Screen up, at rest: the raw Z word is about +8192 (0x2000), not byte-swapped. | `components/imu/src/imu.c`, CTRL1.BE |
| 9. FIFO burst | Decoded FIFO samples read about 1 g at rest (burst read with ADDR_AI = 0). | `imu.c` |
| 10. Data registers with FIFO running | The self-test passes while the FIFO streams. | `imu.c`, `imu_read` |
| 11. Axis mapping | Accel: screen up gives +Z = +1 g, top edge up +Y = +1 g, right edge up +X = +1 g. Gyro: turning the device counter-clockwise (seen from the front) gives positive gyro Z. UI: in the level view, lowering the right edge moves the bubble to the left; the calibration tiles name the edge that is really up. | `imu.c` `IMU_AXIS_MAP`; `components/ui/src/ui_logic.c` |
| 12. FIFO loss | Done on the board: TIMESTAMP reads 0, so no gap is filled and no rate is measured. Samples arrive at about 444 Hz and about 384 per second reach the 20 ms read. One full turn must read 360° (it read 359.5°; the fixed step gave 307°). A hard shake must not reach the gyro's ±2048 dps for long (peak 2047 dps, 9 samples in one of four shakes). In normal running the log never shows `IMU lost: no new samples` or `FIFO read mode left on retry`. | `imu.c`; `main/sensor_task.c` `IMU_LOST_MS` |
| 13. Partial FIFO read | Samples left unread stay queued (happens only if the 64-sample batch is smaller than the FIFO content, e.g. after a stall). | `imu.c` |
| 14. Low-pass filter, vibration and turn detectors | Tune the LPF on a running drill (gyro 24 Hz / accel 12 Hz now, `imu_frame.c` CTRL5_LEVEL): steady reading without too much lag. Then the vibration detector (6 Hz high-pass, 0.05 g now) and the turn detector (3 Hz low-pass, 0.3 rad/s now), which only see what the LPFs pass, so retune them whenever the LPF changes. The log shows `vibration running/quiet, duty NN %` on each change, and each 0.5 s window's duty and largest low-passed turn rate at debug level. The drill held still at its lowest speed gives a duty of at least 0.8 in nearly every window; handling, walking and the bench at most 0.2 (keep the high-pass at 4 Hz or more). With the drill held still at every speed (also while the motor starts and stops, and in hammer mode), next to a running machine and in a car going straight, the turn rate stays below 0.3 rad/s; if not, lower the turn low-pass (not below about 1.5 Hz) before raising the threshold. Carrying and briskly repositioning the drill passes 0.3 rad/s at least every few seconds, so the screen does not dim during handling. A move straight after releasing the trigger counts. | `components/imu/src/imu_frame.c`; `components/level/src/vibration.c`; `components/level/src/turn.c` |
| 15. Gyro limit for the sensor calibration | Every pose of the six-side calibration is accepted. If a pose never turns green, raise the limit (0.1 rad/s now). | `components/level/include/accel_cal.h` `ACCEL_CAL_MAX_GYRO_RAD_S` |

## Sleep and wake

| Step | Check | Code |
|---|---|---|
| 16. WoM polarity | In deep sleep GPIO21 (IMU INT2) sits low and goes high on motion. INT2 is push-pull (with open-drain the RTC pull-down is the only pull). The device does not wake straight away (a latched interrupt would loop sleep/wake). | `components/imu/include/imu.h` `IMU_WAKE_LEVEL`; `power.c` |
| 17. WoM threshold | Now 150 mg, accel at 21 Hz with 16-sample blanking. A light tap or picking the device up wakes it. A drill lying on a bench, or a bench being bumped, should not. | `power.c` `WAKE_ON_MOTION_MG`; `imu.c` |
| 18. ALDO1 in sleep | Measure the sleep current with ALDO1 (A3V3, ES7210 mic ADC) on and off. If off saves current without upsetting the I2C bus, switch it off after `imu_enable_wake_on_motion()`. | `pmu.cpp` |
| 19. Display and touch in sleep | The panel only goes to brightness 0; no SLPIN is sent because the BSP hides the panel handle. If the sleep current is too high, create the display with `bsp_display_new()` so `esp_lcd_panel_disp_sleep()` can be called. The CST9217 gets 0xD105 at 0x5A: check it is ACKed (no "Touch sleep command failed"), measure the sleep current with and without it, and check touch works after a motion wake. | `power.c` `display_off`, `touch_sleep` |
| 20. IRQ lines in sleep | In deep sleep, press PWR and plug/unplug USB: AXP_IRQ (TCA9554 P5) and the TCA9554 INT stay high, and the sleep current does not step up. | `pmu.cpp` `pmu_prepare_sleep` |
| 21. Current per state | Measure on the battery side, see the [record table](#measurements-to-record). | |

## Display and UI

**22. Visible area** (`components/ui/src/ui_priv.h`). The CO5300 must show the full inscribed circle, radius 233, centred, with nothing clipped at the rim. Check touch alignment with taps near the edge. In the settings list, the rows above and below the centred one are fully visible and their buttons easy to hit; a drag that starts on a label or a gap scrolls.

Also compare the screen with the preview renders on [Using the device](Using-the-Device). The renders are 32-bit colour; the panel runs RGB565.

## Buttons

- BOOT (GPIO0) opens and leaves the settings, also on a quick press, with no side effect on the display or the I2C bus. Held at reset it still selects download mode.
- A 1 s hold on the screen zeroes; a tap does nothing.

## BLE and OTA

| Step | Check | Code |
|---|---|---|
| 23. Pairing and link policy | Pair with `db_client.py pair`: the passkey shows on the screen. Run `stream`, `get-config`, `set-config`. A factory reset (`cmd factory-reset --yes`) drops the link and the PC must pair again. A scanner app that connects and does nothing is dropped after 60 s, and the device still goes to sleep. Repeated pairing: forget the device on the phone and pair again; a cancelled or wrong passkey must only cost another pairing (NimBLE deletes the old bond before the new pairing has succeeded). | `components/ble/src/ble_service.c` |
| 24. OTA throughput | A full OTA without NACKs or resends while flash sectors are erased (do the NimBLE ACL/msys buffers absorb 32 chunks in flight?). Note the KB/s. Done on the board: 1.6 MB in 18 s (about 90 KB/s), no NACK, no resend. The first try stalled after START until NimBLE's GATT client was built in, because only it handles the phone's confirmation of an indication (`sdkconfig.d/ble.defaults`). | `ble_service.c` |
| 25. Rollback | OTA a good image: it confirms itself (`image confirmed`; seen on the board after the OTA in step 24) and survives a reboot. Then OTA an image whose self-test fails on purpose: it rolls back after about 5 s (IMU and PMU checks are retried that long). | `main/app_main.c` |
| 26. Stack high-water marks | `uxTaskGetStackHighWaterMark()` for the NimBLE host task (6144 B) after a config write and a full OTA; the sensor task (4096 B) after a sensor calibration and an IMU re-init; the control task (6144 B) after a calibration finish and a factory reset; the recorder's `rec` (6144 B), `rec_tx` (4096 B) and `rec_mic` (4096 B): done on the board after a session with takes and a close (about 4.5, 2.9 and 2.5 KB); still open: `rec_tx` after a long take with retransmits. | `ble_service.c`, `main/sensor_task.c`, `main/control.c`, `components/recorder/src/recorder.c` |

See [BLE protocol](BLE-Protocol) and [Firmware update (OTA)](Firmware-Update-OTA).

## Recorder (training data)

Open a session with `db_client.py rec open`, record with `rec start` / `rec stop` and fetch the stream with `rec pull`; `python -m dbdata.dbrec export` in `firmware/tools/dataset` turns a `.dbrec` into a dataset folder (see [BLE protocol](BLE-Protocol#recorder)).

| Step | Check | Code |
|---|---|---|
| 27. Microphones | Tap next to each microphone in turn (`rec start --mics 3`): the tap is loudest in its own channel, MIC1 the left one (channel 0 of `audio.flac`). Record a running drill in wood and masonry at 0, 6, 12 and 18 dB; keep the STATS clip count at 0 with headroom and make that the app's default (6 dB now). Between takes the microphones are off (no MCLK on GPIO42). | `components/recorder/include/rec_stream.h` `REC_MIC_*`; `components/recorder/src/rec_audio.c` |
| 28. Audio clock and DMA | Over a 5 min take with both microphones the STATS audio rate is within 0.1 % of 16 000 Hz, the DMA overflow count stays 0 while the AP sends, and the AUDIO sample indices have no jumps. | `rec_audio.c` |
| 29. IMU-audio offset | Tap the housing hard, motor off: once both are on the device clock (the sync fit) the impulse lines up in `imu.csv.gz` and `audio.flac`. Note the fixed offset (the ES7210's filter delay) for the dataset's alignment constant. | `rec_audio.c`, the block timestamp |
| 30. RAW profiles | LPFs off: the spectrum of a running drill in RAW448 for tones folded down by the 448.4 Hz sampling. Hammer drilling in RAW448: does ±4 g clip? RAW897: the FIFO loss (about 25 % expected), and whether the profile stays. After a profile switch TIMESTAMP restarts from 0. The STATS imu_period_ns of a RAW897 take is half a RAW448 take's within 0.1 % (a measured period is scaled to the new ODR at a switch). In the wall view with a zero set, a RAW take leaves the yaw valid and where it was (fusion goes through the switch). | `components/imu/src/imu_frame.c`, `imu_frame.h`; `components/imu/include/imu.h` |
| 31. LPF stand-in | Drill held still, same pose, motor running: a LEVEL take and a RAW448 take give LEVEL records within about 0.2° of each other; a quick 20° tilt lags alike; the vibration detector (step 14) decides the same. | `components/level/include/lpf.h` |
| 32. Soft-AP and the phone | The app joins `DB-XXXX-YYYY` after one approval dialog and the phone keeps its mobile data; the log shows `stream client connected`; a second phone cannot join; walking out of range during a take ends it (CLIENT_LOST) and the session waits for the phone; CLOSE ends with `soft-AP down`. A phone switched to flight mode in READY is lost within about 11 s (`stream client lost`, TCP keepalive) and another phone can join within 30 s (the AP's station inactivity timeout); a phone left idle in READY for 5 min stays connected. | `components/recorder/src/rec_wifi.c` |
| 33. Throughput and coexistence | A 5 min RAW448 take with both microphones at 1, 5 and 10 m: kB/s, STATS ring high-water, no dropped records; the BLE angle notifications stay at 10 Hz (no seq gaps). Try another channel if either is poor (channel 6 now). ESP-IDF rates a soft-AP with a station next to a BLE connection C1, "supported but the performance is unstable" (`api-guides/coexist.rst`), so a poor result is possible. It also advises the Wi-Fi task and the BT controller and host on different cores; all three are on core 0 now. Repeat with `CONFIG_ESP_WIFI_TASK_PINNED_TO_CORE_1=y` (the Wi-Fi task, prio 23, then preempts the sensor task: watch the IMU loss and the angle stream) and with `CONFIG_BT_CTRL_PINNED_TO_CORE_1=y` plus `CONFIG_BT_NIMBLE_PINNED_TO_CORE_1=y`, and keep the best. | `rec_wifi.c`; `sdkconfig.d/recorder.defaults` |
| 34. Internal heap | The log lines `AP up: internal heap ... free, largest block ...` (the AP up) and `rec_mic: internal heap ... free, largest block ...` (a take's microphones on, 8 KB of I2S DMA more). At least 20 KB must stay free; otherwise lower the static Wi-Fi TX buffers or move `rec`'s stack to PSRAM. Done on the board: about 57 KB free with the AP up and 48 KB during a take, the largest block 31 KB. LVGL's draw code is in IRAM for the colour formats the UI uses only (`sdkconfig.d/memory.defaults`, `ui.defaults`): from PSRAM the level dot lagged, and with every format in IRAM only 35 KB stayed free and Wi-Fi could not start. The CI build fails below 125 KB of static internal RAM (150 KB now), which would leave less than 20 KB during a take. | `components/recorder/src/recorder.c`; `rec_audio.c` |
| 35. Current and heat while recording | Battery-side current with the AP up and a take running (BLE connected, both microphones); the case temperature after a 20 min take. See the [record table](#measurements-to-record). | |
| 36. Session end and shutdown | With `rec pull` running, end a RAW448 take with both microphones by CLOSE, by the BLE grace (the phone's Bluetooth out of range for 2 min) and by a short PWR key press: each pull ends with END, and the log shows `soft-AP down in N ms` without `did not close`. Note the `soft-AP ...` start and `down` times and `shut down in N ms`; keep `REC_WIFI_SETUP_MS` above the slowest seen. A rec_ctrl write is answered within a few ms while the AP comes up or goes down. | `components/recorder/src/rec_wifi.c`; `rec_glue.h` `REC_WIFI_SETUP_MS`; `recorder.c` |

## The app on a real phone

From `app/README.md`, "First run on real hardware". None of this could be checked without a phone and a board:

1. **Permissions and switches:** the permission request, a dismissed dialog keeping *Allow* next to *Open app settings*, "denied for good" leaving only *Open app settings*, the enable-Bluetooth dialog, location services on Android 8-11, the screen updating when Bluetooth is toggled in the quick settings.
2. **Scan:** found by name or by the service UUID in the scan response; devices age out after 10 s; scanning stops in the background or when a connection starts.
3. **Connect:** timeout and retries, MTU 247, 2M PHY and connection priority (Nordic log, tag `DrillBalancerBle`), service validation, notifications for angle (10 Hz), status and battery.
4. **Long config read and write:** the read (continued with Read Blob) parses; a save with many changed keys (a long write) is applied once.
5. **Pairing:** the system passkey dialog on the first protected action; a correct code continues the action; a wrong code or a cancelled dialog shows "Pairing failed"; the `{}` probe write succeeds after pairing.
6. **Stale bond:** factory-reset from the app, reconnect, try a protected action. Note which GATT status Android reports and whether the app shows the "remove the pairing" steps.
7. **Status 0x85** on the command characteristic (the device's BAD_ARG, Android's GATT_ERROR elsewhere): a real phone error must not show as "bad argument".
8. **Live data:** the Wall / Level title, zero / clear zero (Zero greyed out in the level view), colours against the device screen, the NO SENSOR panel, yaw drift warning.
9. **Calibration:** sensor tile progress and result, mount sample count ("255+"), the -3 "redo the mount calibration" result, cancellation when the link drops.
10. **Settings:** every field saves; `ble=false` disconnects with the right message; cross-field fixups.
11. **Power commands:** sleep, power off, reboot (the app reconnects about 4 s after the device is back), factory reset.
12. **Firmware update:** file picker, image checks, throughput, cancel (ABORT), screen stays on, reboot and reconnect with the new version, how long the FINISH write takes on a full-size image (the app gives that write its own 30 s timeout; a check over 10 s must still end in a definite answer), how long after the reboot the phone sees the drop (the app waits 15 s), a failed update leaves the old firmware running.
13. **Reconnect:** out of range and back ("Reconnecting…", backoff 1, 2, 4, 8, 15 s, then the connect screen).
14. **Lifecycle:** rotation during live view, calibration and update; Back on Android 11 or older ends the link; on Android 12+ it stays until the process ends.
15. **Training data:** the join dialog on Android 10+ (approve; decline, then *Try again* reuses the device's session), whether mobile data stays the default with the soft-AP joined, the foreground notification and its *Stop* with the screen off, a 20 min take (no stall, the journal's size), Bluetooth out of range during a take (the take goes on; after 2 min the device ends it), walking out of Wi-Fi range (interrupted, reconnect), the manual join on Android 8-9 (which network the socket takes), the `rec_state` subscription after a reconnect, and on Android 17 the local network permission dialog on the first *Start* and what a refusal does.
16. **Upload:** a token set and tested, a saved review uploading on Wi-Fi with its notification (also with the screen off), a 20 min take's upload (tens of MB, the foreground service of type dataSync on Android 14+), *Wi-Fi only* holding uploads on mobile data, a revoked token (401 stops the queue), the journal deleted after the upload, and the commits in the data repo (one per recording, "Update labels" after a second save).

The app has been tested end to end on a real phone against the [simulator](Simulator) for items 1-14. That covers the phone side of them, but the simulator differs from the board in radio, timing and some pairing error codes, and it does not simulate rollback. Throughput, the board's pairing behaviour and rollback still need the board; the link values it negotiates are on [BLE protocol](BLE-Protocol#connection-parameters-mtu-and-phy).

For items 15 and 16 there has been one end-to-end run so far, without a phone: five simulator takes, recorded through the app's recording engine in a JVM test over the LAN (`SimulatorEndToEndTest`, with the simulator's web API in place of BLE), were finalized, auto-labelled, reviewed and uploaded by the app in the Android emulator, checked by the data repo's validate Action and loaded with `dbdata.Dataset`. The recorder then ran on the board with a real phone (BLE control, the soft-AP join, takes streamed without loss); the review and upload of board takes and steps 27-36 are open.

## `TODO(hw)` markers by component

46 markers in `firmware/components` and `firmware/main`. Find them with:

```sh
grep -rn "TODO(hw)" firmware/components firmware/main
```

| Component | File | What | Step |
|---|---|---|---|
| level | `components/level/include/accel_cal.h` | gyro limit < 0.1 rad/s during the sensor calibration | 15 |
| level | `components/level/src/vibration.c` | vibration detector `hp_hz`, `amp_g` | 14 |
| level | `components/level/src/turn.c` | turn detector `lp_hz`, `rate_rad_s`: below it with the motor running, above it while handling | 14 |
| level | `components/level/include/lpf.h` | the software LPF against the chip's | 31 |
| board | `components/board/src/pmu.cpp` | register auto-increment for burst reads | 5 |
| board | `pmu.cpp` | ALDO1 in sleep | 18 |
| board | `pmu.cpp` | IRQ lines in sleep | 20 |
| imu | `components/imu/src/imu.c` | byte order (CTRL1.BE) | 8 |
| imu | `imu.c` | FIFO burst without auto-increment | 9 |
| imu | `imu.c` | data registers with the FIFO running | 10 |
| imu | `imu.c` | axis map (identity until checked) | 11 |
| imu | `imu.c` | gap-fill ratio, about 10 % expected | 12 |
| imu | `imu.c` | partial FIFO read | 13 |
| imu | `components/imu/src/imu_frame.c` | LPF tuning (CTRL5_LEVEL) | 14 |
| imu | `imu_frame.c` | aliasing with the LPFs off | 30 |
| imu | `imu_frame.c` | RAW897 loss | 30 |
| imu | `imu_frame.c` | whether hammer drilling clips at ±4 g | 30 |
| imu | `components/imu/include/imu.h` | TIMESTAMP restarts after a reset (epoch) | 30 |
| imu | `components/imu/src/imu_frame.h` | a measured period scaled to another ODR (1:2 for RAW897) | 30 |
| imu | `imu.c` | wake-on-motion, tap/bench | 17 |
| power | `components/power/src/power.c` | INT2 push-pull vs open-drain | 16 |
| power | `power.c` | WoM threshold | 17 |
| power | `power.c` | touch sleep command 0xD105 | 19 |
| power | `power.c` | display SLPIN | 19 |
| power | `power.c` | `POWER_OFF_SETTLE_MS` | 6 |
| ui | `components/ui/src/ui_priv.h` | visible circle r = 233 | 22 |
| ui | `components/ui/src/ui_logic.c` | calibration tile labels | 11 |
| ui | `ui_logic.c` | bubble direction | 11 |
| ble | `components/ble/src/ble_service.c` | repeated pairing | 23 |
| ble | `ble_service.c` | host task stack high-water mark | 26 |
| recorder | `components/recorder/include/rec_stream.h` | MIC1 is the left I2S channel | 27 |
| recorder | `components/recorder/src/rec_audio.c` | microphone mask and gain defaults | 27 |
| recorder | `rec_audio.c` | the ES7210's delay (tap test) | 29 |
| recorder | `components/recorder/src/rec_wifi.c` | channel 6, throughput and coexistence | 33 |
| recorder | `rec_wifi.c` | `rec_tx` stack after a long take with retransmits | 26 |
| recorder | `rec_wifi.c` | station inactivity timeout and TCP keepalive | 32 |
| recorder | `components/recorder/src/rec_glue.h` | the soft-AP's start and teardown time (`REC_WIFI_SETUP_MS`, the shutdown bound) | 36 |
| main | `main/control.c` | control task stack | 26 |
| main | `main/control.c` | `BATTERY_SETTLE_MS` | 5 |
| main | `main/control.c` | `PWRKEY_BOOT_IGNORE_MS` / ONLEVEL eFuse | 7 |
| main | `main/sensor_task.c` | sensor task stack | 26 |

## Measurements to record

Rows with a result are measured on the board. Copy the table into an issue or this wiki and fill in the rest.

| Quantity | Condition | Expected / target | Measured |
|---|---|---|---|
| VCC3V3, A3V3 | running | 3.3 V each | to be measured |
| Charge current | constant-current phase | at most 400 mA | to be measured |
| Charge termination | end of charge | about 25 mA at 4.2 V | to be measured |
| Cell temperature | while charging | not warm | to be checked |
| VCC3V3 fall time | after `pmu_power_off()` | within `POWER_OFF_SETTLE_MS` (1000 ms) | to be measured |
| IMU sample rate | running | within 10 % of 448.4 Hz | about 444 Hz; about 384 samples/s reach the 20 ms read (step 12) |
| Interpolated samples | running | about 10 % | none: TIMESTAMP reads 0, so no gap is filled (step 12) |
| Current, ACTIVE | 100 % brightness, BLE connected | | to be measured |
| Current, ACTIVE | 100 % brightness, no BLE link | | to be measured |
| Current, DIM | 20 % brightness | | to be measured |
| Current, deep sleep | with and without ALDO1, touch sleep | | to be measured |
| Current, power-off | | µA range | to be measured |
| Battery runtime | from the currents above | | to be estimated |
| WoM sensitivity | tap, pick-up, bench bump | wakes on tap/pick-up, not on bench | to be checked |
| Vibration duty | drill held still at lowest and highest speed, in wood and masonry; bench; bench next to a running machine; handling, walking; hammering on the bench; car ride | drill ≥ 0.8, the others ≤ 0.2 | to be measured |
| Turn rate maximum, no handling | drill held still at every speed, motor starting and stopping, hammer mode; bench next to a running machine; car going straight | below 0.3 rad/s | to be measured |
| Turn rate while handling | carrying, picking up, brisk repositioning between holes, no touch | above 0.3 rad/s at least every few seconds; no dim | to be measured |
| Move right after the motor stops | release the trigger, move straight to the next hole | the move counts (no dim 3 min + `dim_s` later) | to be checked |
| Long hole | 60 s hole, drill held still | screen stays bright | to be checked |
| Sleep after put-away | in a running vehicle; on a drive with turns | steady: within 3 min + `sleep_s`; with turns: note whether and when it sleeps; note how often WoM wakes it | to be checked |
| OTA throughput | full image, MTU 247, 2M PHY if negotiated | | about 90 KB/s (1.6 MB in 18 s), Android 16 phone, 2M PHY, 15 ms interval |
| Stack high-water marks | NimBLE host, sensor, control, rec, rec_tx, rec_mic | above zero with margin | recorder: rec 4.5 KB of 6 KB, rec_tx 2.9 of 4 KB, rec_mic 2.5 of 4 KB; NimBLE, sensor, control to be measured |
| Microphone level | running drill, wood and masonry, 0-18 dB gain | no clipping, headroom | to be measured |
| Audio rate | 5 min take | within 0.1 % of 16 000 Hz, no DMA overflows | to be measured |
| IMU-audio offset | tap test | a fixed value for the dataset | to be measured |
| Recording throughput | RAW448, both microphones, 1 / 5 / 10 m | about 71 KB/s, no dropped records | about 72 kB/s, no lost records, phone next to the board; 1 / 5 / 10 m to be measured |
| Internal heap | AP up; take with microphones | at least 20 KB free | 57 KB (AP up), 48 KB (take) |
| Current, recording | AP, BLE, both microphones | | to be measured |
| Angle accuracy | against a spirit level at 0° and 90°, after mount calibration | error ≤ 0.2° | to be measured |
| Steadiness | drill held still, motor at full speed | reading within ±0.3° | to be measured |

Both targets are goals for version 1 (see [Roadmap](Roadmap#next-hardware-bring-up)), not measured results.

## Related pages

- [Hardware](Hardware): parts, pins, battery
- [Getting started](Getting-Started): build, flash, monitor
- [Power and sleep](Power-and-Sleep): what steps 16-21 test
- [BLE protocol](BLE-Protocol#recorder): the recorder that steps 27-36 test
- [Calibration](Calibration): needed for the accuracy check
- [Roadmap](Roadmap): where bring-up fits
