# Simulator

`firmware/tools/sim` is a dummy DrillBalancer that runs on a Linux PC. It advertises over the PC's Bluetooth adapter, and to the Android app it looks like the real board. Use it to test the app, `db_client.py` or your own BLE client before the hardware is available, or without it.

It is not an emulator of the ESP32. It runs the firmware's **hardware-independent C code**, compiled for the PC, and replaces the ESP glue and the hardware with Python.

> Status: the board has not arrived yet, so the simulator is the only "device" anything has run against. It has its own test suite (106 tests, no Bluetooth needed). The Android app has been tested end to end on a real phone against it. It does not replace the [hardware bring-up](Hardware-Bring-Up): radio, timing, the sensor's real noise and the post-OTA self-test differ (see [Differences from the board](#differences-from-the-board)).

## How it is built

```mermaid
flowchart LR
  subgraph PC
    subgraph core["C core: libdbsim.so"]
      FW["firmware sources<br/>level, fusion, accel_cal, settings,<br/>ota_proto, ble_codec, power_fsm,<br/>ui_logic, pmu_events, imu_frame"]
      GLUE["sim_core.c<br/>stands in for control.c, sensor_task.c,<br/>ble_service.c, ota_update.c, power.c"]
    end
    PY["dbsim (Python)<br/>physics, device clock, BLE, web"]
    PY -- ctypes --> core
    PY -- D-Bus --> BZ[BlueZ]
    PY -- HTTP + websocket --> WEB[web panel<br/>127.0.0.1:8765]
  end
  BZ -- BLE --> PHONE[Android app<br/>or db_client.py]
```

| Part | Content |
|---|---|
| `core/` | `sim_core.c` and `CMakeLists.txt`. Builds `core/build/libdbsim.so` from the firmware's own sources plus cJSON and mbedtls SHA-256 from the ESP-IDF tree. `sim_core.c` stands in for the ESP glue with the same constants. |
| `dbsim/core.py` | ctypes wrapper. One device per process; its state lives in C statics. |
| `dbsim/physics.py` | A virtual drill with its IMU at 448.4 Hz (the firmware's ODR). Samples go through the firmware's IMU frame decoding, so they are quantised and clipped like the QMI8658's. |
| `dbsim/device.py` | The device clock and its tasks. |
| `dbsim/ble.py` | The BLE peripheral on BlueZ over D-Bus: the firmware's GATT table, the advertisement and a DisplayOnly pairing agent. |
| `dbsim/web/` | The control panel (aiohttp server, `index.html`, `app.js`, `style.css`, `screen.py`). |
| `state/` | Persistent state: settings, calibration, the OTA-installed version, the sim's bond records. |
| `tests/` | The test suite. |
| `run.sh` | Start script; creates the venv on first use. |

## Requirements

- Linux with BlueZ 5.x (tested with 5.87) and `bluetoothd` running.
- A Bluetooth adapter that supports the LE peripheral role.
- Python 3.10 or newer (tested with 3.14).
- cmake, ninja and a C compiler. ESP-IDF's cmake and ninja under `~/.espressif/tools` are found automatically.
- ESP-IDF at `~/esp/v5.5.1/esp-idf`, for cJSON and SHA-256 (see [Getting started](Getting-Started)).
- Python packages (`requirements.txt`): `dbus-fast>=5.2`, `aiohttp>=3.14`. The core and its tests need only the standard library.

No root is needed: the default D-Bus policy lets a desktop user talk to BlueZ.

## Setup and start

```sh
cd firmware/tools/sim
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
./run.sh
```

`run.sh` does the venv and pip steps itself on its first run. The C core builds itself on first use, and again whenever a firmware source (or a `test_host/stubs` header) is newer than the library.

```sh
./run.sh                    # BLE on hci0 + web panel on http://127.0.0.1:8765
./run.sh --no-ble           # device and web panel only, no Bluetooth
.venv/bin/python -m dbsim -h
```

| Flag | Default | Meaning |
|---|---|---|
| `--adapter` | `hci0` | BlueZ adapter |
| `--state-dir` | `tools/sim/state` | settings, calibration, OTA image, bond records |
| `--no-web` / `--no-ble` | | leave out the panel / Bluetooth |
| `--host` | `127.0.0.1` | panel address. The panel has no login: keep it on localhost. |
| `--web-port` (or `--port`) | `8765` | panel port |
| `-q`, `--quiet` | | print only passkeys, warnings and errors |

The terminal prints passkeys (in a box), the firmware, BLE and simulator log, state changes and OTA progress.

Ctrl+C drops the link, unregisters from BlueZ and puts the adapter back as it was (alias, pairable, powered). While the sim runs, the adapter's alias is `DrillBalancer-XXXX`, and the PC's other Bluetooth devices see that name too. After a crash, reset it:

```sh
bluetoothctl system-alias ''
```

To build the C core by hand (this also finds ESP-IDF's cmake and ninja):

```sh
.venv/bin/python -c 'from dbsim import core; print(core.build_lib(quiet=False))'
```

With cmake and ninja on `PATH`, `cmake -S core -B core/build -G Ninja && cmake --build core/build` works as well. The core is built with `-Wall -Wextra -Werror -Wshadow`.

## Web panel

Open <http://127.0.0.1:8765>.

**Left: the screen.** A live copy of the round 466×466 screen, drawn from the firmware's state the way `components/ui` draws it:

- the wall, floor and angle views, with green, amber and white from the same status flags;
- the yaw bar, the battery, charging and BLE icons;
- the low-battery banner and the ZERO toast;
- the calibration guides;
- the pairing passkey and OTA progress overlays;
- dim (lower brightness); sleep and off (black).

Mouse or touch input on the copy follows the firmware's rules:

| Gesture | Action |
|---|---|
| Tap | zero |
| Swipe left / right | next / previous mode |
| Hold 1 s | settings |

As on the device, a press that wakes a dimmed screen does nothing else, and the passkey and OTA overlays swallow touches. On the settings screen the list scrolls, and the action buttons work (*Calibrate mount*, *Calibrate sensor*, *Clear zero*, *Factory reset*, *Back*). The steppers only show the current values; change settings from the app.

**Right: the controls.**

| Group | Controls |
|---|---|
| Orientation | Sliders and number boxes for elevation (-90..90°), yaw and roll about the bit. Presets: wall 0°, floor (bit down), ceiling (bit up), 45°. |
| Drill | *Drill running* vibration toggle with intensity, and a *detected* / *quiet* pill showing what the firmware's vibration detector reads; noise level. From about 0.06 g the detector reads the drill as running (about 1.5 s after the toggle), and it counts as activity for up to 3 min after the last touch or movement, as on the board. Its gyro noise is no turn (the firmware's turn detector low-passes the gyro), while moving the drill counts, also with the drill running or right after switching it off. |
| Calibration helpers | The six table poses (they light up as the sensor calibration captures them); *roll in hole* for the mount calibration; mount offset; accelerometer bias and scale errors; the corrections the firmware found |
| Power | Battery % and the USB, charging and charge-done toggles; PWR key (short press = sleep, hold = off; ignored for 2 s after a boot); *motion nudge* (wakes the device from deep sleep) |
| Faults | IMU lost; BUSY on the next N commands; drop N OTA indications; slow flash (a delay per OTA write; writes past 24 buffers are lost); settings store fails; OTA flash writes fail; disconnect now |
| Status | Device and power state, firmware version, the current reading, the phone's address, security (paired/bonded), MTU, subscriptions, calibration state |
| OTA | Progress, rate in KB/s, the last transfer |
| Settings | The stored settings JSON (read-only) |
| Event log | Newest first: connects, pairing, GATT writes with decoded commands, ATT errors returned, subscriptions, the firmware log. Filters by source. |

## Scripting the panel

`POST /api/cmd` takes the same JSON commands the page sends. `GET /api/state` returns one state frame. Every value is range-checked; a bad command gets HTTP 400 with the reason.

```sh
curl -s -XPOST localhost:8765/api/cmd -d '{"cmd":"pose","elevation":12.5}'
curl -s -XPOST localhost:8765/api/cmd -d '{"cmd":"busy","n":2}'
# as if changed on the device's own settings screen (e.g. to provoke a 0x82 in the app)
curl -s -XPOST localhost:8765/api/cmd -d '{"cmd":"settings","set":{"tol":3,"near":3}}'
curl -s localhost:8765/api/state
```

Commands (from `dbsim/web/server.py`):

| `cmd` | Arguments | Effect |
|---|---|---|
| `pose` | `elevation` (±90), `yaw` (±180), `roll` (±180) | Set the drill pose |
| `preset` | `name`: `wall`, `floor`, `ceiling`, `deg45` | Pose preset |
| `face` | `face`: `+X`, `-X`, `+Y`, `-Y`, `+Z`, `-Z` | Board lying on a table with that face up (sensor calibration) |
| `vibration` | `g` (0..2) | Drill vibration (detected from about 0.06 g) |
| `noise` | `level` (0..20) | Sensor noise multiplier |
| `mount_offset` | `x`, `y`, `z` (±15°) | Crooked mount |
| `accel_error` | `bias` (±0.25 g), `scale` (0.8..1.25), `gyro_bias` (±0.1 rad/s), each a 3-vector | Sensor errors |
| `roll` | `on`, `amplitude` (5..90°, default 50), `period` (1..30 s, default 4) | Roll back and forth about the bit |
| `nudge` | | A light knock, well above the 150 mg wake-on-motion threshold |
| `touch` | `action`: `press`, `tap`, `swipe`, `hold`, `button`; `dir` for swipes; `button` for buttons | Touch the screen copy |
| `battery` | `percent`, `valid`, `charging`, `charge_done`, `vbus` | Battery and USB state |
| `settings` | `set`: object of settings keys | Change settings as the device screen would |
| `pwrkey` | `long` (bool) | PWR key short press, or held 4 s |
| `imu` | `present` (bool) | Lose or restore the IMU |
| `busy` | `n` (0..50) | Answer the next N command writes with BUSY |
| `drop_ind` | `count` (0..100), `after` | Drop OTA indications |
| `disconnect` | | Drop the link now |
| `slow_flash` | `ms` (0..500) | Delay per OTA flash write |
| `store_fail` | `on` | Make the settings store fail |
| `flash_fail` | `on` | Make OTA flash writes fail |

Requests from other web pages get HTTP 403: the server accepts only a browser `Origin` that is its own address, and a `Host` that is an IP address or `localhost`. Scripts send no `Origin` and are not affected.

## Using it with the app

1. Start the sim (`./run.sh`). It advertises as `DrillBalancer-XXXX` (the last two bytes of the adapter's address), fast for 30 s, then slow.
2. In the app, scan and tap `DrillBalancer-XXXX`. Live angles, status and settings work without pairing.
3. The first write asks you to pair, as with the board (LE Secure Connections, MITM, the device shows a code). When you tap *Pair*, the 6-digit passkey appears on the panel's screen, in a banner under it and in the terminal. Type it into Android's pairing dialog.
4. Move the sliders and watch the app follow.
5. OTA works with a real `firmware/build/drillbalancer.bin`. The image is checked as `esp_ota_end()` would, and the sim then "reboots" into the new version.

A pairing where no passkey was shown (Just Works) stays unauthenticated, and that bond is deleted when the phone disconnects, as on the board.

**Forgetting the device on the phone:**

- **After a factory reset** (device menu, panel or app): the sim removes the BlueZ bonds it made, as the board forgets its bonds. Remove `DrillBalancer-XXXX` in the phone's Bluetooth settings and pair again. The app asks you to do this.
- **After deleting `tools/sim/state`:** settings and calibration go back to defaults, but BlueZ keeps the bond (in `/var/lib/bluetooth`). The sim no longer knows it made that bond, so a later factory reset will not remove it. To start clean on both sides, run `bluetoothctl remove <phone address>` on the PC and forget the device on the phone.

The sim works with `db_client.py` the same way; see [BLE protocol](BLE-Protocol) for pairing from a PC.

## Typical test scenarios

| To test | Do this |
|---|---|
| Colours and status | Move elevation across `tol` and `near`; switch modes; use the presets |
| Yaw and its stale warning | Zero, change yaw, wait past `stale_s` (default 60 s) |
| Sensor calibration | Start it, then click the six table poses (`face`) |
| Mount calibration | Set a mount offset, start, switch on *roll in hole*, finish; check the correction found |
| Calibration failures | Roll with a small amplitude ("Not enough roll"), or set big accelerometer errors |
| Power states | Wait for dim and sleep; *motion nudge* to wake; PWR key; battery below 5 % without USB |
| Vibration hold | Touch the screen, switch on *Drill running*: no dim for 3 min, then dim after 3 min + `dim_s` and sleep after 3 min + `sleep_s`. The 150 mg wake on motion then reboots it at once, and each wake dims after `dim_s` and sleeps after `sleep_s` (the van case) |
| BUSY handling | `busy` with N, then send commands from the app |
| OTA resend paths | `drop_ind`, `slow_flash`, `disconnect` during an update; `flash_fail` |
| Store failure | `store_fail`, then save settings or finish a calibration ("Calibrated, but not saved") |
| NO SENSOR | `imu` with `present: false` |

## Differences from the board

**Radio and timing**

- The PC's adapter and BlueZ settle connection parameters, MTU, PHY and data length with the phone. A BlueZ peripheral cannot request connection parameters, so the firmware's fast/slow request is only logged. OTA throughput and notification timing therefore differ from the board.

**Address and bonds**

- The sim uses the PC adapter's public address, which never changes. The phone caches the GATT table per address.
- Bonds live in BlueZ's store, next to the PC's own devices. The sim removes only the bonds it made.

**Pairing**

- A wrong or cancelled passkey is not reported over D-Bus. The passkey screen clears after 35 s or on disconnect.
- After a wrong passkey the PC's kernel drops the link about 2 s later (the phone sees `0x13`); the board keeps it. After a cancelled dialog Android drops the link itself, with the board as well.
- There is no `0x0C` for short keys (BlueZ's `KeySize` needs root).
- A write on an unencrypted link from a bonded phone gets `0x05` instead of `0x0F`. The app treats both as "pair first".

**GATT**

- BlueZ adds its own GAP/GATT characteristics.
- BlueZ puts its own Device Information service (PnP ID only) ahead of the firmware's. The app reads the strings from whichever instance has them. Setting `DeviceID = false` under `[General]` in `/etc/bluetooth/main.conf` removes it (needs root and a BlueZ restart).
- The service UUID goes in the advertising data and the name in the scan response, the reverse of the board. Android scans actively and gets both.
- A disconnect made by the device arrives at the phone as `0x13`.

**Not simulated**

- the post-OTA self-test and rollback;
- the fuel gauge (the battery is what the panel says);
- lever-arm acceleration;
- the accelerometer's low-pass filter. The vibration detector therefore sees the motor tones (147 and 233 Hz) in full, where the board's 11.9 Hz filter removes most of them, and the gyro vibration is white noise (0.1 rad/s per g on each axis: 3 % of the samples pass 0.3 rad/s at 1 g, half of them at 2 g, which the turn detector must reject). The intensity is a stand-in for what reaches the detectors on the board: the sim proves their logic and the 3 min hold, not the 0.05 g and 0.3 rad/s thresholds (bring-up step 14);
- the settings steppers on the screen.

## Tests

```sh
cd firmware/tools/sim
.venv/bin/python -m unittest discover -s tests
```

- The tests run without Bluetooth: the core and physics, every characteristic and command, calibration, power, OTA, the BLE layer (with BlueZ calls recorded, plus one private D-Bus daemon) and the web panel.
- The BLE wire test is skipped if `dbus-daemon` is missing. The test with a real firmware image is skipped unless `firmware/build/drillbalancer.bin` exists.
- Packets are decoded with `tools/ble/db_client.py`, which was written against the C structs independently of the simulator.
- The suite has 106 test methods across the ten `tests/test_*.py` files.

More on all test suites: [Development and testing](Development-and-Testing).

## Related pages

- [Android app](Android-App): the app you test against the sim
- [BLE protocol](BLE-Protocol): what the sim speaks
- [Firmware update (OTA)](Firmware-Update-OTA): updating the sim with a real image
- [Architecture](Architecture): the firmware code the sim runs
- [Development and testing](Development-and-Testing)
