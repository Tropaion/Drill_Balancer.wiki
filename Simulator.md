# Simulator

`firmware/tools/sim` is a dummy DrillBalancer that runs on a Linux PC. It advertises over the PC's Bluetooth adapter, and to the Android app it looks like the real board. Use it to test the app, `db_client.py` or your own BLE client before the hardware is available, or without it. It also runs the training-data recorder: the stream on the PC's network (or a Wi-Fi hotspot), simulated microphones, and scripted drilling with its ground truth.

It is not an emulator of the ESP32. It runs the firmware's **hardware-independent C code**, compiled for the PC, and replaces the ESP glue and the hardware with Python.

> Status: the simulator is the way to test the app and the firmware's logic without the board. It has its own test suite (170 tests, no Bluetooth needed). The Android app has been tested end to end on a real phone against it (live view, settings, calibration, OTA). The recorder ran end to end once: takes recorded through the app's engine in a JVM test (over the LAN, the panel's API in place of BLE), then finalized, reviewed and uploaded by the app in the Android emulator. The `--rec-ap` hotspot join has not been tried; the soft-AP join was tested on the board. It does not replace the [hardware bring-up](Hardware-Bring-Up): radio, Wi-Fi, timing, the sensor's real noise, the microphones and the post-OTA self-test differ (see [Differences from the board](#differences-from-the-board)).

## How it is built

```mermaid
flowchart LR
  subgraph PC
    subgraph core["C core: libdbsim.so"]
      FW["firmware sources<br/>level, fusion, accel_cal, lpf, settings,<br/>ota_proto, ble_codec, power_fsm,<br/>ui_logic, pmu_events, imu_frame,<br/>rec_stream, rec_ring, rec_fsm, rec_ts, rec_util"]
      GLUE["sim_core.c<br/>stands in for control.c, sensor_task.c,<br/>ble_service.c, ota_update.c, power.c,<br/>recorder.c, rec_wifi.c, rec_audio.c"]
      AUD["sim_audio.c<br/>the microphones' sound"]
    end
    PY["dbsim (Python)<br/>physics, device clock, BLE,<br/>stream server, web"]
    PY -- ctypes --> core
    PY -- D-Bus --> BZ[BlueZ]
    PY -- HTTP + websocket --> WEB[web panel<br/>127.0.0.1:8765]
  end
  BZ -- BLE --> PHONE[Android app<br/>or db_client.py]
  PY -- "TCP 47100 (LAN or hotspot)" --> PHONE
```

| Part | Content |
|---|---|
| `core/` | `sim_core.c`, `sim_audio.c`, `sim_rand.h` and `CMakeLists.txt`. Builds `core/build/libdbsim.so` from the firmware's own sources plus cJSON and mbedtls SHA-256 from the ESP-IDF tree. `sim_core.c` stands in for the ESP glue with the same constants, including the FIFO read of `imu.c` (it loses samples during a read, as the chip does). `sim_audio.c` makes the microphones' sound. |
| `dbsim/core.py` | ctypes wrapper. One device per process; its state lives in C statics. |
| `dbsim/physics.py` | A virtual drill with its IMU at the profile's ODR. Samples go through the firmware's IMU frame decoding, so they are quantised and clipped like the QMI8658's. `DrillScenario` scripts a drilling session and its ground truth. |
| `dbsim/device.py` | The device clock and its tasks. |
| `dbsim/ble.py` | The BLE peripheral on BlueZ over D-Bus: the firmware's GATT table, the advertisement and a DisplayOnly pairing agent. |
| `dbsim/recorder.py` | The recorder's stream server (TCP on the LAN, or on a NetworkManager hotspot with `--rec-ap`). |
| `dbsim/wire.py` | Loads `tools/ble/db_client.py`, whose codecs the simulator shares. |
| `dbsim/web/` | The control panel (aiohttp server, `index.html`, `app.js`, `style.css`, `screen.py`, and `touch.js` with the screen's press rules). |
| `state/` | Persistent state: settings, calibration, the OTA-installed version, the sim's bond records, and the recorder's ground truth (`rec_truth_<take>.json`). |
| `tests/` | The test suite; `dataset_probe.py` runs one recorder check with the dataset tools' venv. |
| `run.sh` | Start script; creates the venv on first use. |

## Requirements

- Linux with BlueZ 5.x (tested with 5.87) and `bluetoothd` running.
- A Bluetooth adapter that supports the LE peripheral role.
- Python 3.10 or newer (tested with 3.14).
- cmake, ninja and a C compiler. ESP-IDF's cmake and ninja under `~/.espressif/tools` are found automatically.
- ESP-IDF at `~/esp/v5.5.1/esp-idf`, for cJSON and SHA-256 (see [Getting started](Getting-Started)).
- Python packages (`requirements.txt`): `dbus-fast>=5.2`, `aiohttp>=3.14`. The core and its tests need only the standard library.
- For `--rec-ap` only: NetworkManager (`nmcli`) and a Wi-Fi interface that can run a hotspot.
- For one recorder test only: the dataset tools' venv (`firmware/tools/dataset/.venv`, see [Development and testing](Development-and-Testing#dataset-tools)).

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
| `--rec-host`, `--rec-port` | the PC's LAN address, `47100` | the recorder's stream server (see [Recorder](#recorder)) |
| `--rec-ap`, `--rec-ap-ifname` | off | serve the stream on a Wi-Fi hotspot instead (NetworkManager) |
| `--rec-ring-kib` | `512` | the recorder's stream ring (the board has 4096) |
| `--no-rec` | | no stream server |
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

- the wall view (title WALL) and the bubble (title LEVEL), with green, amber and white from the same status flags;
- the yaw bar, the battery, charging and BLE icons;
- the low-battery banner and the ZERO toast;
- the calibration guides;
- the pairing passkey and OTA progress overlays;
- the REC pill of a recording session ("REC ready", red "REC mm:ss");
- dim (lower brightness); sleep and off (black).

Mouse or touch input on the copy follows the firmware's rules:

| Gesture | Action |
|---|---|
| Hold 1 s | zero (wall view only) |
| Tap | nothing |

As on the device, a press that wakes a dimmed screen does nothing else, and the passkey and OTA overlays swallow touches. During a take the REC pill takes touches only while it reads "REC mm:ss" (held 2 s it stops the take, and that press opens no settings); every touch during a take becomes an EVENT TOUCH in the stream. As "REC ready" it is a label, and a tap goes to what lies under it. The press rules are in `dbsim/web/touch.js`. On the settings screen the list scrolls, and the action buttons work (*Calibrate mount*, *Calibrate sensor*, *Clear zero*, *Factory reset*, *Back*). The steppers only show the current values; change settings from the app.

**Right: the controls.**

| Group | Controls |
|---|---|
| Orientation | Sliders and number boxes for elevation (-90..90°), yaw and roll about the bit. Presets: wall 0°, floor (bit down), ceiling (bit up), 45°. The view on the screen copy follows this pose, as on the device: the bubble from 55° elevation, the crosshair below 35°, the current view in between. |
| Drill | *Drill running* vibration toggle with intensity, and a *detected* / *quiet* pill showing what the firmware's vibration detector reads; noise level. From about 0.06 g the detector reads the drill as running (about 1.5 s after the toggle), and it counts as activity for up to 3 min after the last touch or movement, as on the board. Its gyro noise is no turn (the firmware's turn detector low-passes the gyro), while moving the drill counts, also with the drill running or right after switching it off. |
| Calibration helpers | The six table poses (they light up as the sensor calibration captures them); *roll in hole* for the mount calibration; mount offset; accelerometer bias and scale errors; the corrections the firmware found |
| Power | Battery % and the USB, charging and charge-done toggles; the BOOT button (settings); PWR key (short press = sleep, hold = off; ignored for 2 s after a boot); *motion nudge* (wakes the device from deep sleep) |
| Recorder | The session and take state, the stream (address, client, kB/s), the ring and its drops, the IMU and audio counters, the running scenario and the take's ground truth. Controls: the session as the app drives it over BLE (open, start a take with a profile and the microphones, stop, mark, close; the endpoint and token for runs without Bluetooth), a drilling scenario (drill or hammer, holes, breakthrough / retract / mixed, stuck, kickback, seed), stall the stream for N seconds, drop the client, the microphones' sensitivity |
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
# a drilling scenario, and the ground truth of the running (or last) take
curl -s -XPOST localhost:8765/api/cmd -d '{"cmd":"scenario","mode":"hammer","holes":2,"seed":7}'
curl -s localhost:8765/api/rec/truth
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
| `rec` | `op`: `open`, `close`, `take_start`, `stop`, `mark`; for `take_start` `profile` (`LEVEL`, `RAW448`, `RAW448_16G`, `RAW897`), `mic_mask`, `gain_db`, `max_s`, `take_id`; for `mark` `code`, `text` | A rec_ctrl write as the app sends it, checked as a BLE write is. The session's endpoint and token are in `GET /api/state` under `snap.recorder.session` |
| `scenario` | `mode` (`drill`, `hammer`), `holes` (1..20), `outcome` (`breakthrough`, `retract`, `mixed`), `stuck`, `stuck_exit` (`restart`, `pull`), `kickback`, `seed`, `free_hz` (60..500), `sag` (0.05..0.4), `spinup_s`, `free_s`, `drill_s`, `gap_s`, `lead_s`, `level`; or `stop: true` | Start (or stop) a drilling scenario |
| `rec_stall` | `s` (0.1..60) | Stall the stream; 10 s or more loses the client |
| `rec_client_drop` | | Drop the stream client |
| `mic_gain` | `db` (-40..40), optional `mic` (1 or 2) | Microphone sensitivity |

Requests from other web pages get HTTP 403: the server accepts only a browser `Origin` that is its own address, and a `Host` that is an IP address or `localhost`. Scripts send no `Origin` and are not affected.

## Using it with the app

1. Start the sim (`./run.sh`). It advertises as `DrillBalancer-XXXX` (the last two bytes of the adapter's address), fast for 30 s, then slow.
2. In the app, scan and tap `DrillBalancer-XXXX`. Live angles, status and settings work without pairing.
3. The first write asks you to pair, as with the board (LE Secure Connections, MITM, the device shows a code). When you tap *Pair*, the 6-digit passkey appears on the panel's screen, in a banner under it and in the terminal. Type it into Android's pairing dialog.
4. Move the sliders and watch the app follow.
5. OTA works with a real `firmware/build/drillbalancer.bin`. The image is checked as `esp_ota_end()` would, and the sim then "reboots" into the new version.
6. Training data: open a session from the app's Training data area. In the default LAN mode the app connects to the PC over the phone's Wi-Fi network, with no join dialog; the PC's firewall must let the phone reach TCP port 47100. Start a scenario on the panel during a take.

A pairing where no passkey was shown (Just Works) stays unauthenticated, and that bond is deleted when the phone disconnects, as on the board.

**Forgetting the device on the phone:**

- **After a factory reset** (device menu, panel or app): the sim removes the BlueZ bonds it made, as the board forgets its bonds. Remove `DrillBalancer-XXXX` in the phone's Bluetooth settings and pair again. The app asks you to do this.
- **After deleting `tools/sim/state`:** settings and calibration go back to defaults, but BlueZ keeps the bond (in `/var/lib/bluetooth`). The sim no longer knows it made that bond, so a later factory reset will not remove it. To start clean on both sides, run `bluetoothctl remove <phone address>` on the PC and forget the device on the phone.
- **Forgotten on the phone only:** the PC keeps its half of the bond. Android then shows "Pair with DrillBalancer-XXXX?" on every connection and the app cannot reconnect: BlueZ asks it to encrypt right at the connect, the board never does. The sim log points this out; run `bluetoothctl remove <phone address>` on the PC and pair again from the app.

The sim works with `db_client.py` the same way; see [BLE protocol](BLE-Protocol) for pairing from a PC.

## Recorder

The training-data recorder runs as on the board: the app writes rec_ctrl (OPEN, TAKE_START, STOP, MARK, CLOSE), reads and subscribes rec_state, connects to the stream and saves the records. The C core runs the firmware's own `rec_fsm`, `rec_ring`, `rec_stream`, `rec_ts` and `rec_util`; `sim_core.c` mirrors the glue. Protocol and stream format: [BLE protocol](BLE-Protocol#recorder).

**LAN mode (the default).** The board opens a Wi-Fi soft-AP; the simulator serves the stream from the PC instead, on its LAN address and port 47100. The address is found by asking the kernel which source address it would use towards the network (this sends nothing and changes no setting).

- rec_state carries the NO_AP flag, an empty SSID and passphrase, that address and port, and the session token, so the app connects over the network the phone is on, with no join dialog.
- The client sends HELLO within 5 s or is closed; one client at a time; a client the device takes gets HELLO_OK first.
- `--rec-host 127.0.0.1` keeps the stream on the PC (scripts, tests). The address must be IPv4 (rec_state carries 4 bytes).
- A server that cannot start (an IPv6 address, the port in use) is a warning: the simulator runs on, and every OPEN fails with reason AP_FAIL (the panel says why).
- The device's timeouts (HELLO 5 s, a send blocked 10 s, a stall, the 200 ms drain, the 1 s linger) run on the device's clock: real time in `python -m dbsim`, faster in tests.

**Hotspot mode (`--rec-ap`).** For the app's soft-AP join without the board: at OPEN the sim runs `nmcli device wifi hotspot` with the session's credentials (SSID `DB-<mac4>-<rand4>`, a 20-character passphrase, channel 6) and serves the stream on the hotspot's address; CLOSE takes the hotspot down. This changes the PC's Wi-Fi: the interface leaves its network for the session.

**How a session ends**, as on the board: CLOSE, the BLE grace, sleep, power-off and reboot let the sender drain the ring for 200 ms, then the stream ends with a FIN and the client gets 1 s to read up to it and close its side. Until the endpoint is down the session keeps the device: an OPEN is refused (REC_STATE) even when rec_state already says IDLE. After sleep, power-off or reboot no session opens until the next boot. OTA, a calibration and a session exclude each other, as on the board.

**Scenarios and ground truth.** A drilling scenario drives the IMU and the microphones from one motor state, per hole:

| Phase | What the sim does |
|---|---|
| Spin-up, free run | the motor's tones (233 Hz by default) |
| Cutting | the motor sags about 20 % (`sag`, 0.05..0.4, ±15 % per hole), more broadband noise, the axial push |
| Breakthrough | the speed jumps back, a 1.5-2 g lunge along the bit and a wobble that swings back within about 0.1 s |
| Retract | a slow recovery, no impulse |
| Hammer mode | 5-10 g blows at about 45 Hz while cutting (they clip a ±4 g take; RAW448_16G keeps them) |
| Stuck | the first hole stalls: the motor stops in the hole, restarts and pulls out (`stuck_exit` `pull`: pulled out with the motor off) |
| Kickback | the drill twists about the bit where it catches |
| Spin-down, off | per hole |

A scenario is seeded: the same arguments give the same session. Its ground truth uses the dataset's names (events `motor_on`, `contact`, `breakthrough`, `retract`, `motor_off`, `kickback`, the span `stuck`, holes) in device time (`esp_timer` µs, like the stream). It is written to `state/rec_truth_<take>.json` when a take ends and served at `GET /api/rec/truth` while it runs; it never goes into the stream. A scenario stopped early ends there in the truth too.

**What the stream carries:**

- IMU records from the active profile's raw FIFO frames, one per timestamp run. The simulated QMI8658 loses the samples that arrive while a FIFO read is in progress (about 12 % at 448 Hz, 20 % at 897 Hz) and its TIMESTAMP counts them, so the driver's gap code runs. The board differs here: its TIMESTAMP reads 0, so it fills nothing, and every IMU record comes out marked DISCONT without a usable chip time. A profile switch or an IMU re-init resets the chip (180 ms without samples, TIMESTAMP from 0, EPOCH), and EVENT PROFILE comes before the first IMU record of the profile.
- AUDIO: 16 kHz stereo blocks of 256 frames: the motor's harmonics, the cutting noise and the impact bursts of the scenario. MIC2 hears it 3 frames later and 1.5 dB quieter. The take's `gain_db` is applied as the ES7210's gain.
- LEVEL at 10 Hz, STATS at 1 Hz, and the EVENTs: TOUCH, MARK, BLE_LOST/BACK, IMU_LOST/BACK, VIB_START/STOP, PROFILE.
- END with the reason: STOP or CLOSE, `max_s`, the 120 s BLE grace, the battery below 8 %, the IMU lost for 5 s, sleep / power-off / reboot. A lost client gets no END; the session waits for it again.

The ring is 512 KiB by default, so a stall fills it within seconds: records that do not fit are dropped and counted, and their seq numbers stay used. A client that stops reading backs the stream up the same way, once its own receive buffer and 23 KB on the PC side (the board's TCP send buffer) are full.

**Pulling a take on the PC.** Over BLE: `db_client.py rec pull --start --duration 20 -o take.dbrec`. Without Bluetooth (`--no-ble`) the panel plays the app's part:

```sh
./run.sh --no-ble --rec-host 127.0.0.1
curl -s -XPOST localhost:8765/api/cmd -d '{"cmd":"rec","op":"open"}'
curl -s localhost:8765/api/state | jq .snap.recorder.session    # ip, port, token
../ble/db_client.py rec pull --host 127.0.0.1 --port 47100 --token TOKEN -o take.dbrec &
curl -s -XPOST localhost:8765/api/cmd -d '{"cmd":"rec","op":"take_start","profile":"RAW448","max_s":20}'
```

The pull ends with the take's END. In `firmware/tools/dataset`, `python -m dbdata.dbrec export take.dbrec ROOT --recording-id ID --session-id SID` turns it into a dataset recording. `dbdata.synth` does the same in process (no BLE, no network): it plays scenarios on a simulated device, exports each take and writes its ground truth as the labels, for the auto-detector's tests and fixtures. See [Training data](Training-Data).

## Typical test scenarios

| To test | Do this |
|---|---|
| Colours and status | Move elevation across `tol` and `near`; use the presets (the wall and floor presets switch the view) |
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
| Recording a take | `rec` open, then `scenario`, then `rec` take_start; or the app's Training data area |
| Stream loss | `rec_stall` with 10 s or more, or `rec_client_drop`: the take stops without END and the session waits for the client |
| BLE grace | `disconnect` during a take: the take goes on; after 120 s it ends with reason BLE lost and the session closes |
| Recording and battery | `battery` below 15 % without USB: TAKE_START gets `0x8A`; below 8 % a running take ends |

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
- BlueZ asks a bonded phone to encrypt as soon as it connects; the board never asks. A phone that forgot the bond therefore gets Android's pairing prompt right at the connect. With the board it reconnects without one, and the app asks for the passkey when it needs the authenticated link.

**GATT**

- BlueZ adds its own GAP/GATT characteristics.
- BlueZ puts its own Device Information service (PnP ID only) ahead of the firmware's. The app reads the strings from whichever instance has them. Setting `DeviceID = false` under `[General]` in `/etc/bluetooth/main.conf` removes it (needs root and a BlueZ restart).
- The service UUID goes in the advertising data and the name in the scan response, the reverse of the board. Android scans actively and gets both.
- A disconnect made by the device arrives at the phone as `0x13`.

**Recorder**

- No Wi-Fi soft-AP in the default LAN mode (`--rec-ap` uses a PC hotspot instead).
- The stream ring is 512 KiB by default, against the board's 4 MB.
- The sensor clock and the host clock run at exactly the nominal rates, and the microphones are synthetic (see [Recorder](#recorder)).

**Not simulated**

- the post-OTA self-test and rollback;
- the fuel gauge (the battery is what the panel says);
- lever-arm acceleration;
- the accelerometer's low-pass filter, by default. The vibration detector therefore sees the motor tones (147 and 233 Hz) in full in a LEVEL take or without a session, where the board's 11.9 Hz filter removes most of them. Under a RAW recording profile the firmware's software stand-in for the chip's LPFs (`lpf.h`) filters the level path, here as on the board; `Core.chip_lpf(True)` models the chip's LPFs under LEVEL with the same filter, which the tests use to compare a RAW take with a LEVEL one. The gyro vibration is white noise (0.1 rad/s per g on each axis: 3 % of the samples pass 0.3 rad/s at 1 g, half of them at 2 g, which the turn detector must reject). The intensity is a stand-in for what reaches the detectors on the board: the sim proves their logic and the 3 min hold, not the 0.05 g and 0.3 rad/s thresholds (bring-up step 14);
- the settings steppers on the screen.

## Tests

```sh
cd firmware/tools/sim
.venv/bin/python -m unittest discover -s tests
```

- The tests run without Bluetooth and change no network setting: the core and physics, every characteristic and command, calibration, power, OTA, the BLE layer (with BlueZ calls recorded, plus one private D-Bus daemon), the web panel, and the recorder (`test_recorder.py`: stream continuity and counted drops, the FIFO losses, IMU and audio rates, every END reason, rec_state in LAN mode, the stream server and `db_client`'s pull over loopback TCP, a RAW take's level against a LEVEL take's).
- One recorder test exports a take with the dataset tools (`dbdata.dbrec` and `dbdata.validate`, through `tests/dataset_probe.py`) and checks that the breakthrough shows in the IMU and in the audio within 5 ms of the ground truth; it is skipped without `firmware/tools/dataset/.venv`.
- Skipped when something is missing: the BLE wire test without `dbus-daemon`, the touch rules test without `node`, the six tests that send a real firmware image without `firmware/build/drillbalancer.bin`. CI runs those six in a job of their own with the image it built (see [Development and testing](Development-and-Testing#continuous-integration)).
- Packets are decoded with `tools/ble/db_client.py`, which was written against the C structs independently of the simulator.
- The suite has 170 test methods across the eleven `tests/test_*.py` files.

More on all test suites: [Development and testing](Development-and-Testing).

## Related pages

- [Android app](Android-App): the app you test against the sim
- [BLE protocol](BLE-Protocol): what the sim speaks
- [Training data](Training-Data): what the recorded takes become
- [Firmware update (OTA)](Firmware-Update-OTA): updating the sim with a real image
- [Architecture](Architecture): the firmware code the sim runs
- [Development and testing](Development-and-Testing)
