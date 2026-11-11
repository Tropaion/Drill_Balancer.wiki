# BLE protocol

The DrillBalancer is a BLE peripheral (NimBLE on the ESP32-S3). Over BLE it streams the angles and its status, takes settings and commands, accepts firmware updates, and controls the training-data recorder. This page describes the wire protocol for anyone who wants to write a client.

Sources of truth:

- [`firmware/components/ble/include/ble_protocol.h`](https://github.com/Tropaion/Drill_Balancer/blob/main/firmware/components/ble/include/ble_protocol.h): GATT layout, packets, commands, errors, security and link policy;
- [`firmware/components/ota/include/ota_proto.h`](https://github.com/Tropaion/Drill_Balancer/blob/main/firmware/components/ota/include/ota_proto.h): the OTA wire format (see [Firmware update (OTA)](Firmware-Update-OTA));
- [`firmware/tools/ble/db_client.py`](https://github.com/Tropaion/Drill_Balancer/blob/main/firmware/tools/ble/db_client.py): the reference PC client.

The Android app's `protocol` package is a copy of this contract; `FirmwareConformanceTest` checks it against the C headers on every test run, and `RecStreamConformanceTest` checks the app's stream decoder against `rec_stream.h`.

> Status: the codec is host-tested (`test_ble_codec`, 45 cases), and the whole protocol runs in the [simulator](Simulator) over BlueZ. The link values measured on the board are under [Connection parameters](#connection-parameters-mtu-and-phy); throughput (OTA) on the board is still to be measured (see [Hardware bring-up](Hardware-Bring-Up)).

## Overview

```mermaid
sequenceDiagram
  participant P as Phone / PC
  participant D as DrillBalancer
  D-->>P: advertising "DrillBalancer-XXXX"
  P->>D: connect
  D->>P: request 2M PHY, data length 251
  P->>D: MTU exchange (app asks for 247)
  P->>D: subscribe angle, status, battery
  D-->>P: angle notify, 10 Hz
  D-->>P: status notify, on change + 1 s heartbeat
  P->>D: read config (long read)
  Note over P,D: open so far. The first protected write needs pairing
  P->>D: write config / command
  D-->>P: ATT error 0x05 or 0x0F (not paired)
  P->>D: pair (LE Secure Connections)
  Note over D: shows a 6-digit passkey on screen
  P->>D: passkey entered by the user, bond stored on both sides
  P->>D: write again: accepted
```

## Advertising

| Item | Value |
|---|---|
| Name | `DrillBalancer-XXXX`, where XXXX are the last two bytes of the BT MAC in hex |
| Advertising data | flags and the complete name |
| Scan response | the 128-bit main service UUID (it does not fit next to the name) |
| Fast advertising | 100-110 ms interval, for 30 s after boot, after Bluetooth is switched on, and after a link ends or a connect attempt fails |
| Slow advertising | 1000-1050 ms interval, after that, with no end |
| Type | connectable, undirected, general discoverable; legacy advertising |
| Connections | one at a time (`CONFIG_BT_NIMBLE_MAX_CONNECTIONS=1`) |

The device advertises only while it is awake and `ble` is `true` in the [settings](Settings-Reference). In deep sleep and when powered off, BLE is off.

The app matches a device by name prefix `DrillBalancer-` or by the main service UUID.

## GATT layout

UUID base: `d71b0000-8a3e-4f6c-b5d2-1c9e0a7f4b63`. A short id `x` goes into bytes 2..3, so id `0x0002` is `d71b0002-8a3e-4f6c-b5d2-1c9e0a7f4b63`.

| Service / characteristic | UUID | Properties | Security | Payload |
|---|---|---|---|---|
| **Device Information** | `0x180A` | | | |
| Manufacturer Name | `0x2A29` | read | open | `DrillBalancer` |
| Model Number | `0x2A24` | read | open | `DrillBalancer (ESP32-S3-Touch-AMOLED-1.75)` |
| Firmware Revision | `0x2A26` | read | open | firmware version, e.g. `0.1.0` |
| **Battery** | `0x180F` | | | |
| Battery Level | `0x2A19` | read, notify | open | u8 %, 0 while the gauge is not valid; notified only when a valid reading changes |
| **DrillBalancer** | `d71b0001-…` | | | |
| angle | `d71b0002-…` | notify | open | [angle packet](#angle-packet), 14 bytes, 10 Hz |
| config | `d71b0003-…` | read, write | read open; write encrypted + authenticated, 16-byte key | [settings JSON](Settings-Reference) |
| command | `d71b0004-…` | write | encrypted + authenticated, 16-byte key | [u8 opcode, args](#commands) |
| status | `d71b0005-…` | read, notify | open | [status packet](#status-packet), 10 bytes |
| **OTA** | `d71b0100-…` | | | |
| ota_ctrl | `d71b0101-…` | write, indicate | encrypted + authenticated, 16-byte key | [OTA control](Firmware-Update-OTA#messages) |
| ota_data | `d71b0102-…` | write without response | encrypted + authenticated, 16-byte key | `u16 seq` + payload |
| **Recorder** | `d71b0200-…` | | | |
| rec_ctrl | `d71b0201-…` | write | encrypted + authenticated, 16-byte key | [u8 op, args](#recorder) |
| rec_state | `d71b0202-…` | read, notify | encrypted + authenticated, 16-byte key (read; notified to such a link only) | [rec_state packet](#rec_state-packet), 86 bytes |

The DIS and Battery services are defined in the firmware's own GATT table (NimBLE's built-in DIS/BAS services are off).

## Packets

All integers are little-endian. Angles are signed centi-degrees (int16): `1234` = 12.34°. Rounding is half away from zero; values beyond the int16 range saturate; NaN becomes 0.

### Angle packet

Notified on `angle` every 100 ms (10 Hz) while a client is subscribed. Paused during an OTA transfer.

| Offset | Type | Field | Meaning |
|---|---|---|---|
| 0 | u8 | version | 1 |
| 1 | u8 | mode | the view in use: 0 wall (crosshair), 1 level (bubble). 2 was the old angle mode; the firmware never sends it now, and a client that reads it from older firmware can show the wall view |
| 2 | u8 | flags | see below |
| 3 | u8 | seq | +1 per notification, wraps |
| 4 | i16 | elevation | bit above horizontal is positive; relative to the zero once one is set |
| 6 | i16 | yaw | turned right since the zero is positive |
| 8 | i16 | bubble_x | tilt from vertical along the screen X axis |
| 10 | i16 | bubble_y | tilt from vertical along the screen Y axis |
| 12 | i16 | deviation | the error the current view judges against the tolerance |

Python: `struct.unpack("<BBBBhhhhh", data)`.

Flags:

| Bit | Name | Set when |
|---|---|---|
| 0 | ON_TARGET | `|deviation| <= tol` |
| 1 | NEAR | `tol < |deviation| <= near` |
| 2 | YAW_VALID | a zero is set with a valid heading, and the bit is within 60° of horizontal |
| 3 | YAW_STALE | more than `stale_s` has passed since the zero |
| 4 | ZERO_SET | a zero is set (either view, also with the bit vertical) |
| 5 | STILL | the fusion filter sees the device as still |
| 6 | IMU_OK | the reading is valid and fresh |

Without `IMU_OK`, only `ZERO_SET` may be set and the angles mean nothing. The device sends a reading older than 500 ms without `IMU_OK`, so a client never shows a frozen value as valid.

The device picks the view from how the board sits: the bubble while the bit is within 35° of vertical, the crosshair while it is more than 55° from vertical, and in between the view it had. A client does not choose it. What `deviation` holds per view:

| View (`mode`) | deviation |
|---|---|
| wall (0) | elevation (target 0°) |
| level (1) | `hypot(bubble_x, bubble_y)`, the tilt of the board's own face |

The math is on [Architecture](Architecture#angle-math).

### Status packet

Readable, and notified on change (a change in `battery_mv` alone does not count) plus a heartbeat every 1 s.

| Offset | Type | Field | Meaning |
|---|---|---|---|
| 0 | u8 | version | 1 |
| 1 | u8 | battery_pct | 0..100; 0 while BATTERY_VALID is clear |
| 2 | u16 | battery_mv | battery voltage in mV; 0 while BATTERY_VALID is clear |
| 4 | u8 | flags | see below |
| 5 | u8 | power_state | 0 ACTIVE, 1 DIM, 2 SLEEP, 3 OFF |
| 6 | u8 | cal_kind | 0 IDLE, 1 MOUNT, 2 ACCEL (sensor) |
| 7 | u8 | cal_samples | mount: samples so far; sensor: poses kept. Saturates at 255 |
| 8 | u8 | cal_coverage | sensor calibration: sides captured, bits below |
| 9 | i8 | cal_last_result | result of the last calibration finish, see below |

Python: `struct.unpack("<BBHBBBBBb", data)`.

Status flags:

| Bit | Name |
|---|---|
| 0 | BATTERY_VALID |
| 1 | CHARGING |
| 2 | CHARGE_DONE |
| 3 | VBUS (USB power present) |
| 4 | MOUNT_CAL (a mount calibration is stored) |
| 5 | ACCEL_CAL (a sensor calibration is stored) |
| 6 | CALIBRATING |
| 7 | RECORDING (a recorder session is open) |

`cal_coverage` bits: +X `0x01`, -X `0x02`, +Y `0x04`, -Y `0x08`, +Z `0x10`, -Z `0x20`.

`cal_last_result`:

| Value | Mount calibration | Sensor calibration |
|---|---|---|
| 0 | OK | OK (there was no mount calibration to reset) |
| 1 | TOO_FEW_SAMPLES | POOR_COVERAGE (not all six sides) |
| 2 | TOO_LITTLE_ROLL | FIT_FAILED |
| 3 | NOT_ON_CONE (the bit moved) | OUT_OF_RANGE (bias or scale beyond limits) |
| 4 | OFFSET_TOO_LARGE (more than 15° from -Z) | |
| -1 | none yet, or cancelled | same |
| -2 | solved, but not stored; the old calibration stays in use | same |
| -3 | | OK and stored; the mount calibration was reset, redo it |

The status packet does not say which calibration produced `cal_last_result`. A client remembers the last non-IDLE `cal_kind` (the app does). See [Calibration](Calibration) for what the results mean.

## Config characteristic

- **Read** (open): the full settings JSON, up to 384 bytes. That is longer than one ATT packet, so a client uses a long read (Read Blob). The device captures the JSON at offset 0, so all parts of one long read belong together.
- **Write** (paired link only): a JSON object with the keys to change. Partial, atomic, unknown keys ignored. A long (prepared/queued) write is applied once, on execute. The write buffer is 512 bytes.
- The answer comes after the change is stored.
- The config characteristic is **not notified**. A client re-reads it when it needs fresh values (the app does so on every resume of its Settings tab).

Keys, ranges, rules and error codes are on [Settings reference](Settings-Reference).

The Android app sends an empty object `{}` as a probe after pairing: it changes nothing, but needs the authenticated link, so it proves both sides still hold the bond.

## Commands

Write to `command`: one opcode byte, then the arguments. Paired link only.

| Opcode | Name | Args | Effect |
|---|---|---|---|
| `0x01` | ZERO | | Zero on the current orientation. Refused with `0x8B` (NO_ZERO) while the level shows the bubble: only the wall view zeroes |
| `0x02` | CLEAR_ZERO | | Clear the zero |
| `0x03` | (reserved) | | Was SET_MODE. Removed: a write gets `0x84` |
| `0x10` | MOUNT_CAL_START | | Start the mount calibration |
| `0x11` | MOUNT_CAL_FINISH | | Solve and store it |
| `0x12` | ACCEL_CAL_START | | Start the sensor calibration |
| `0x13` | ACCEL_CAL_FINISH | | Solve and store it |
| `0x14` | CAL_CANCEL | | Cancel a running calibration |
| `0x20` | SLEEP | | Deep sleep now |
| `0x21` | POWER_OFF | | Power off now |
| `0x22` | REBOOT | | Restart |
| `0x23` | FACTORY_RESET | u8 `0xA5` | Settings and both calibrations to defaults, delete all bonds, drop the link; without `0xA5` gives `0x85` |

- Missing or extra bytes give `0x0D`. An unknown opcode gives `0x84`.
- A command write is answered once the command is queued for the control task. A full queue gives `0x86` (BUSY): try again.
- `MOUNT_CAL_START` and `ACCEL_CAL_START` also give `0x86` while a recording session is open or an OTA update runs (OTA, a calibration and a session exclude each other): end that first.
- A calibration started over BLE is cancelled when that client's link drops. Any calibration is cancelled after `sleep_s` + 5 minutes without activity.
- `SLEEP`, `POWER_OFF`, `REBOOT` and `FACTORY_RESET` end the link. The link may close before the write's answer arrives; the app counts such an expected drop as success.

The `db_client.py cmd` names are: `zero`, `clear-zero`, `mount-cal-start`, `mount-cal-finish`, `accel-cal-start`, `accel-cal-finish`, `cal-cancel`, `sleep`, `power-off`, `reboot`, `factory-reset` (needs `--yes`).

## ATT error codes

| Code | Name | Where | Meaning |
|---|---|---|---|
| `0x05` | Insufficient Authentication | protected writes | Pair first |
| `0x0F` | Insufficient Encryption | protected writes | Pair first |
| `0x0C` | Insufficient Encryption Key Size | protected writes | Key shorter than 16 bytes; remove the pairing and pair again |
| `0x0D` | Invalid Attribute Value Length | command, config, ota_ctrl | Wrong command length; empty or oversized config or ota_ctrl write |
| `0x80` | JSON_PARSE | config | Not a JSON object |
| `0x81` | JSON_TYPE | config | A known key has the wrong type |
| `0x82` | JSON_RANGE | config | A value or combination is out of range |
| `0x83` | STORE | config | Saving to flash failed; nothing changed |
| `0x84` | UNKNOWN_CMD | command | Unknown opcode (the firmware may be older than the client) |
| `0x85` | BAD_ARG | command | FACTORY_RESET without `0xA5` |
| `0x86` | BUSY | command | Command queue full, try again; a calibration start while a recording session or an OTA update has the device |
| `0x87` | UNAVAILABLE | ota_ctrl, ota_data | OTA not available (its init failed) |
| `0x88` | REC_STATE | rec_ctrl | Not in this recorder state, or an OTA update or a calibration runs |
| `0x89` | REC_RADIO | rec_ctrl OPEN | The stream buffer could not be allocated |
| `0x8A` | REC_BATTERY | rec_ctrl TAKE_START | Battery below 15 % without USB |
| `0x8B` | NO_ZERO | command | ZERO while the level shows the bubble |

rec_ctrl also answers `0x84` (unknown op), `0x85` (an argument out of range, a MARK text with control characters or broken UTF-8) and `0x86` (the recorder did not take it in time; it is then not carried out, not even later). The answer normally comes within milliseconds: the soft-AP comes up and goes down in the background, rec_state says when.

Note for Android clients: Android's `GATT_*` constants for `0x80..0x8B` have other meanings (`0x88..0x8B` are GATT_PENDING, GATT_AUTH_FAIL, GATT_MORE and GATT_INVALID_CFG). The app trusts `0x80..0x83` only on config writes, `0x84`, `0x86` and `0x8B` only on commands (not `0x85`, which is Android's GATT_ERROR), `0x87` only on OTA, and maps `0x88..0x8A` on rec_ctrl writes before any rule for its own stack's codes.

## Recorder

The training-data recorder streams raw IMU frames, both microphones and the device's level over Wi-Fi; BLE only controls it. A **session** is one soft-AP and one TCP connection (one Android approval dialog) and holds many **takes**; each take is one recording.

```mermaid
sequenceDiagram
  participant P as Phone
  participant D as DrillBalancer
  P->>D: rec_ctrl OPEN
  D-->>P: rec_state AP_STARTING, then WAIT_CLIENT with SSID, passphrase, address, token
  P->>D: join the soft-AP DB-XXXX-YYYY, TCP 192.168.4.1:47100, HELLO (token + version)
  D-->>P: rec_state READY; stream: HELLO_OK
  P->>D: rec_ctrl TAKE_START
  D-->>P: stream: SESSION, IMU / AUDIO / LEVEL / EVENT / STATS ...
  P->>D: rec_ctrl STOP
  D-->>P: stream: the rest, then END; rec_state READY
  P->>D: rec_ctrl CLOSE
  D-->>P: rec_state CLOSING, then IDLE; the soft-AP is gone
```

rec_ctrl ops (`ble_protocol.h` `DB_REC_OP_*`):

| Op | Name | Args | Effect |
|---|---|---|---|
| `0x01` | OPEN | | Start a session: the soft-AP and the stream server. Refused (`0x88`) while an OTA update or a calibration runs |
| `0x02` | CLOSE | | End the take (if any) and the session |
| `0x03` | TAKE_START | u8 profile, u8 mic_mask, u8 gain_db, u16 max_s, u32 take_id | READY only. Profile 0 LEVEL, 1 RAW448, 2 RAW448_16G (hammer), 3 RAW897; mic_mask bit 0 MIC1, bit 1 MIC2 (0 = no audio); gain 0..37 dB; max_s 0 (= 300) .. 1200 |
| `0x04` | STOP | | End the take (also OK when it already ended) |
| `0x05` | MARK | u16 code, text (UTF-8, at most 40 bytes, no control characters) | An EVENT MARK in the stream |

The write is answered once the recorder has taken the op. OPEN answers once the stream buffer is there; the soft-AP comes up afterwards, and rec_state says when (or CLOSING with reason AP_FAIL). CLOSE answers once the session is CLOSING; the soft-AP goes down afterwards (rec_state IDLE).

### rec_state packet

| Offset | Type | Field | Meaning |
|---|---|---|---|
| 0 | u8 | version | 1 |
| 1 | u8 | state | 0 IDLE, 1 AP_STARTING, 2 WAIT_CLIENT, 3 READY, 4 RECORDING, 5 DRAINING, 6 CLOSING |
| 2 | u8 | reason | why the last take or session ended: 0 none, 1 user, 2 max_s, 3 client lost, 4 BLE lost, 5 battery, 6 IMU, 7 shutdown, 8 AP failed, 9 no client, 10 idle |
| 3 | u8 | flags | bit 0 NO_AP (connect over the current network: the simulator), 1 CLIENT, 2 AUDIO (the take records audio; cleared when its microphones could not start, and its END and STATS then count no audio frames), 3 IMU_LOST, 4 BATTERY_LOW |
| 4 | u32 | take_id | the current or last take |
| 8 | u16 | elapsed_s | of that take |
| 10 | u16 | max_s | its limit |
| 12 | u32 | sent_kib | stream data sent this session |
| 16 | u32 | dropped | records dropped this take (stream buffer full) |
| 20 | u8 | ring_pct | stream buffer fill |
| 21 | u8 | profile | of the take |
| 22 | u8 | channel | Wi-Fi channel, 0 without AP |
| 23 | u8 | reserved | |
| 24 | u16 | port | stream server |
| 26 | u8[4] | ip | its address, first octet first |
| 30 | char[16] | ssid | NUL-padded |
| 46 | char[24] | pass | NUL-padded, 20 characters |
| 70 | u8[16] | token | for HELLO |

Address, port, SSID, passphrase and token are zero unless the session can be joined (WAIT_CLIENT to DRAINING). rec_state is notified on every change of the state, reason, flags, take or profile, and once a second during a take (with the current elapsed_s and counters).

Fault rules: a BLE drop does not stop a take (the device keeps recording; after 120 s without the app it stops the take and closes the session). A lost stream client (TCP closed, the phone leaving the AP, a send blocked for 10 s, or about 11 s of TCP keepalive without an answer) stops the take without END and the session waits for the phone again. Below 15 % battery without USB no take starts; below 8 % a running one stops. Sleep, power-off and reboot end a take with END first.

The `db_client.py rec` commands are `open`, `close`, `start`, `stop`, `mark`, `state` and `pull` (pull saves a `.dbrec` file). In the [simulator](Simulator#recorder) rec_state carries the NO_AP flag, an empty SSID and passphrase, and the PC's LAN address: the client connects over the network it is on, with no join.

### Stream

The stream runs over Wi-Fi, not BLE. The source of truth is [`rec_stream.h`](https://github.com/Tropaion/Drill_Balancer/blob/main/firmware/components/recorder/include/rec_stream.h); the app's decoder and `dbdata.dbrec` (the dataset tools) check themselves against it.

- **Connection.** One TCP connection per session to port 47100 at the address in rec_state (192.168.4.1 on the soft-AP). The client sends HELLO (18 bytes: the 16-byte token from rec_state, then u16 version 1) within 5 s; a wrong token or version closes the connection. After that only the device sends. Its first record on a connection it takes is HELLO_OK (no payload, seq 0): wait for it before TAKE_START, since rec_state cannot tell your connection from one that went before it.
- **Records.** All integers little-endian, no padding: an 8-byte header (`u8 type, u8 ver, u16 len, u32 seq`), `len` bytes of payload (at most 4096), then the CRC-32 (zlib's) over header and payload.
- **Takes.** A take is SESSION (seq 0), then IMU, AUDIO, LEVEL, EVENT and STATS records, each source in time order, then END. `seq` counts every record of the take, also those the device dropped because its buffer was full: a jump of k means k - 1 records are missing. Between takes the connection carries nothing.
- **Robustness.** A decoder skips records of an unknown type or version (`len` says how far) and resynchronises byte by byte after a CRC error or an implausible header.
- **Times.** `host_us` is the device's `esp_timer` (µs since boot). The IMU and audio sample clocks are tied to it by (count, `host_us`) pairs, which the app fits.

| Type | Name | Payload | Content |
|---|---|---|---|
| `0x01` | SESSION | 78 bytes + JSON | take id, start time, board id (a salted hash; the MAC never leaves the device), firmware version with its git revision, IMU profile, its registers, ODR and scales, axis map, audio rate, channels, microphones and gain, `max_s`; then the settings and calibration in effect as JSON |
| `0x02` | IMU | 20 bytes + n x 12 | one timestamp run of a FIFO read: the chip TIMESTAMP of the first sample, the (TIMESTAMP, `host_us`) pair of the read, flags DISCONT and EPOCH (the IMU was reset: TIMESTAMP counts anew), then n samples as int16 counts in the board frame (ax ay az gx gy gz) |
| `0x03` | AUDIO | 20 bytes + samples | one I2S DMA block (256 frames, 16 ms): the index of its first frame, `host_us` at its end, flag OVF_BEFORE (frames lost to a DMA overflow before it), interleaved int16 samples |
| `0x04` | EVENT | 12 bytes + text | `host_us`, code, arg, up to 64 bytes of UTF-8: MARK, TOUCH, BLE_LOST, BLE_BACK, IMU_LOST, IMU_BACK, VIB_START, VIB_STOP, PROFILE |
| `0x05` | STATS | 56 bytes | once a second: IMU samples sent and lost, measured IMU period, audio frames, overflows, measured audio rate and clipped samples, buffer high-water mark, dropped records and bytes, battery |
| `0x06` | LEVEL | 26 bytes | 10 Hz: the angle packet's fields plus the zero in effect |
| `0x07` | HELLO_OK | none | the device took this connection; not part of a take |
| `0x0F` | END | 37 bytes | the reason (as in rec_state, 1..7) and the take's totals |

A RAW448 take with both microphones is about 71 KB/s. The dataset files made from a take are on [Training data](Training-Data).

## Security: pairing and bonding

- **LE Secure Connections only.** Legacy pairing is disabled in the build (`CONFIG_BT_NIMBLE_SM_LEGACY=n`).
- **MITM with a passkey.** The device's IO capability is DisplayOnly. During pairing it shows a random 6-digit passkey on its screen ("Enter this code on your phone"); the user types it on the phone or PC.
- **Bonding.** Keys (ENC and ID) are distributed both ways, so a phone's resolvable private address maps to its bond. Bonds are stored in NVS (namespace `nimble_bond`) and survive reboots and deep sleep.
- **16-byte keys.** The protected characteristics require a 16-byte key. This guards against a KNOB-style key-size downgrade.
- **Only passkey bonds are kept.** A Just Works bond (a peer without input) is deleted. When the bond store is full, only an authenticated bond with a 16-byte key may evict the oldest one. A repeated pairing replaces an existing bond only if the new one is authenticated with a 16-byte key.
- **Factory reset** deletes all bonds and ends the link. Every phone or PC must then remove the old pairing on its side and pair again.

What needs pairing:

| Open (no pairing) | Needs a bonded, authenticated link |
|---|---|
| DIS, Battery, angle, status, config **read** | config **write**, command, ota_ctrl, ota_data, rec_ctrl, rec_state |

Pairing from a PC with `db_client.py` on Linux needs a BlueZ agent:

```sh
bluetoothctl
[bluetooth]# agent KeyboardOnly
[bluetooth]# default-agent
```

Then run `./db_client.py pair` in `firmware/tools/ble` and type the passkey shown on the device. A desktop environment usually brings its own agent (a passkey dialog).

Open point (to be checked on the board): NimBLE deletes the old bond before a new pairing has succeeded, so a failed repeat pairing must cost only another pairing. This is `TODO(hw)` in `ble_service.c`, step 23 of [Hardware bring-up](Hardware-Bring-Up).

## Link policy

| Rule | Value |
|---|---|
| Idle link timeout | A link that is not authenticated, not pairing and has no subscription is dropped after 60 s. A failed pairing restarts that minute. |
| Keeping the device awake | Only an authenticated link with a GATT write in the last 10 minutes blocks deep sleep. Every write counts, OTA chunks included, and so does pairing. |
| Sleep | Any other link is closed when the device goes to sleep. |
| Connection activity | Connect, every GATT write and a successful pairing count as activity for the [power state machine](Power-and-Sleep). |

So a scanner app that connects and does nothing is dropped after a minute, and a phone that only watches the live view does not keep the device out of sleep.

## Connection parameters, MTU and PHY

The device asks; the central (phone) decides.

| Item | Device side |
|---|---|
| ATT MTU | Preferred 247. The peripheral does not start the MTU exchange; the app requests 247. Without an exchange the MTU stays 23. |
| PHY | The device requests 2M after connecting (falls back to 1M if the central does not support it). |
| Data length | 251 bytes / 2120 µs requested, so a 247-byte MTU is not split into 27-byte fragments. |
| Connection interval | 30-60 ms normally; 7.5-15 ms during an OTA transfer |
| Latency, supervision timeout | 0, 5 s |

The app additionally requests 2M PHY and `CONNECTION_PRIORITY_BALANCED` on connect, and `CONNECTION_PRIORITY_HIGH` during OTA.

Measured on the board with a Galaxy Z Fold7 (outside OTA): MTU 247, the 2M PHY, a data length of 251, a 30 ms connection interval, latency 5 (set by the phone) and a 5 s supervision timeout. The interval during OTA is still to be measured.

## Writing a client: checklist

1. Scan for the name prefix `DrillBalancer-` or the main service UUID (it is in the scan response, so scan actively).
2. Connect, exchange the MTU (ask for 247), subscribe to angle, status and battery.
3. Read status, DIS and config (long read).
4. Decode the angle packet; ignore the angles unless `IMU_OK` is set. Treat a reading as stale if no packet arrived for about 1 s (the app's choice).
5. For the first protected write, expect `0x05`/`0x0F`, pair with the passkey shown on the device, then retry.
6. After a factory reset or a deleted bond on the device, the phone still holds an old bond. Protected writes then fail with an auth error; the user must remove the pairing on the phone and pair again.
7. To record: subscribe to rec_state (paired link), write OPEN, wait for WAIT_CLIENT, join the network it names (unless NO_AP), connect, send HELLO and wait for HELLO_OK before TAKE_START. Close the socket when the device ends the stream (EOF): it waits up to 1 s for that before the soft-AP goes down.

## Related pages

- [Settings reference](Settings-Reference): the config JSON
- [Firmware update (OTA)](Firmware-Update-OTA): the OTA service
- [Android app](Android-App): how the app uses this protocol
- [Simulator](Simulator): the protocol on a PC, and its differences from the board
- [Training data](Training-Data): what the app makes of the recorder's stream
- [Architecture](Architecture): where the BLE service sits in the firmware
