# Settings reference

Every user setting of the DrillBalancer, with its JSON key, meaning, unit, default and range. The same settings are reachable from three places:

| Where | How | Page |
|---|---|---|
| Device screen | Press the BOOT button to open *Settings* | [Using the device](Using-the-Device) |
| Android app | *Settings* tab | [Android app](Android-App) |
| Any BLE client | Read/write the `config` characteristic as JSON | [BLE protocol](BLE-Protocol) |

The firmware is the source of truth: `firmware/components/settings/include/settings.h` (keys, limits) and `firmware/components/settings/src/settings.c` (defaults, validation, JSON). The app's `FirmwareConformanceTest` parses these files and fails if the app's copy of the limits or defaults drifts.

> Status: the settings code is host-tested (`test_settings`, 21 cases) and exercised by the [simulator](Simulator). On the board the app writes settings over BLE (checked with Invert dot).

## Settings table

| JSON key | Meaning | Type, unit | Default | Range | Device screen row | App row |
|---|---|---|---|---|---|---|
| `tol` | Tolerance: deviation at or below this is **green** (on target) | float, ° | 0.5 | 0.05 .. 5 | Tolerance (green) | Tolerance (green) |
| `near` | Near band: deviation at or below this is **amber** | float, ° | 2.0 | `tol` .. 20 | Near band (amber) | Near band (amber) |
| `target` | Elevation target in angle mode | float, ° | 45 | -90 .. 90 | Target angle | Target angle |
| `mode` | Level mode: `"wall"`, `"floor"` or `"angle"` | string | `"wall"` | one of the three | changed by swipe | Mode at start |
| `bright` | Screen brightness while active | int, % | 100 | 10 .. 100 | Brightness | Brightness |
| `dim_bright` | Screen brightness while dimmed | int, % | 20 | 1 .. `bright` | (none) | Dimmed brightness |
| `dim_s` | Idle time before the screen dims | int, s | 30 | 5 .. 600 | Dim after | Dim after |
| `sleep_s` | Idle time before deep sleep | int, s | 120 | `dim_s` .. 3600 | Sleep after | Sleep after |
| `off_min` | Time in deep sleep before the device powers off; 0 = never | int, min | 60 | 0 .. 1440 | Power off after sleep | Power off after sleep |
| `ble` | Bluetooth on or off | bool | `true` | | Bluetooth (switch) | Bluetooth |
| `stale_s` | Time after a zero when the yaw (left/right) reading is flagged as drifting | int, s | 60 | 10 .. 600 | (none) | Yaw drift warning after |
| `dot_inv` | Mirror the crosshair dot (and the up/down arrow and R/L) in x and y; the app's live view follows it | bool | `false` | | Invert dot (switch) | Invert dot |

All ranges are inclusive.

Notes on single keys:

- **`tol` and `near`** decide the colour of the reading. With deviation `e`: `|e| <= tol` is ON_TARGET (green), `|e| <= near` is NEAR (amber), anything else is OFF (white). See [Using the device](Using-the-Device). A [training-data](Training-Data) recording stores the settings of its take's start (`meta.json` `level`); its `off_angle` tag is set when the median deviation while drilling is above that `tol`.
- **`mode`** is the current level mode. It is stored, so the device starts in the mode it was last in. A swipe on the device, a mode tab in the app and the BLE `SET_MODE` command all store it. A mode change takes effect once it is stored.
- **`dim_bright`** and **`stale_s`** have no stepper on the device's own settings screen. Change them from the app or another BLE client.
- **`sleep_s`** is the idle time *from the last activity*, not from the moment the screen dimmed. What counts as activity and what blocks sleep (among others an open training-data recording session) is on [Power and sleep](Power-and-Sleep#what-blocks-deep-sleep).
- **`off_min`** arms a timer when the device enters deep sleep. When it fires, the device wakes only to power off. With 0 there is no timer and the device stays in deep sleep until it is moved.
- **`ble` = false** shuts Bluetooth down. Saving it from the app ends the connection; you can switch Bluetooth on again only on the device itself (its settings screen, or a factory reset there). During a recording session that is a Bluetooth drop: the take goes on, and the device ends it and the session after 2 minutes without the app ([BLE protocol](BLE-Protocol#recorder)).
- **`dot_inv`** only changes how the device draws its crosshair: on wall and angle the dot then shows which way to move the drill instead of where the bit points, and the bubble on floor / ceiling moves to the lower side. Firmware before it ignores the key; an app reading such firmware treats it as `false`.
- **`stale_s`**: yaw comes from the gyro alone and drifts. After this time the device shows the yaw in amber with "re-zero" (wall and angle mode), and sets the `YAW_STALE` flag in the angle packet.

## Cross-field rules

| Rule | What the steppers do |
|---|---|
| `near >= tol` | Raising `tol` above `near` raises `near` with it |
| `dim_bright <= bright` | Lowering `bright` below `dim_bright` lowers `dim_bright` with it |
| `sleep_s >= dim_s` | Raising `dim_s` above `sleep_s` raises `sleep_s` with it |

The device screen and the app both apply these "fixups" (`settings_fixup()` in the firmware, `fixup()` in the app). The app announces a knock-on change in its entry dialog, for example "Near band (amber) becomes 2.50°."

A raw JSON write over BLE does **not** apply fixups. The firmware checks the result as a whole and rejects it with `0x82` (JSON_RANGE) if a rule is broken. For example, with the defaults (`near` = 2), writing `{"tol":3}` fails; `{"tol":3,"near":3}` works.

The stored calibration fields are checked too, even when they are not marked valid:

- the drill axis must be a unit vector (within 1e-3) and no more than 15° from -Z;
- the accelerometer calibration must have |bias| <= 0.2 g and scale 0.9 .. 1.1 on each axis.

## Read-only fields

A config read returns all settings keys plus two read-only fields, `cal` (an object with two flags) and `ver`. They are ignored on write.

| Key | Type | Meaning |
|---|---|---|
| `cal.mount` | bool | A mount calibration (drill axis) is stored |
| `cal.accel` | bool | A sensor (accelerometer) calibration is stored |
| `ver` | int | Settings schema version, currently 1 (`SETTINGS_SCHEMA_VERSION`) |

The calibration values themselves (drill axis vector, accelerometer bias and scale) are stored with the settings but are not part of the JSON. They are only set by the calibrations on the device; see [Calibration](Calibration).

With factory defaults, a config read returns this compact JSON (no whitespace):

```json
{"tol":0.5,"near":2,"target":45,"mode":"wall","bright":100,"dim_bright":20,"dim_s":30,"sleep_s":120,"off_min":60,"ble":true,"stale_s":60,"dot_inv":false,"cal":{"mount":false,"accel":false},"ver":1}
```

Floats are written as the shortest of `%.6g` and `%.9g` that reads back as the same float, so `0.5` stays `0.5` and still round-trips exactly. The app writes floats as the shortest decimal (up to 9 significant digits, no exponent) that reads back as the same float (`formatFloat()` in `DeviceSettings.kt`).

## JSON write rules

Writes to the `config` characteristic follow these rules (`settings_apply_json()`):

- **Partial update.** Every key is optional. Only the keys present change. A write is applied onto the *stored* settings, so it never overwrites a field changed on the device in the meantime.
- **Unknown keys are ignored**, including `cal` and `ver`.
- **All or nothing.** The write is applied to a copy. If any key fails, nothing changes.
- **Types:**
  - float keys take any JSON number;
  - int keys take a whole JSON number (`30`, also `30.0`), but `30.5` is a type error;
  - `ble` takes `true` or `false` only (not `0`/`1`);
  - `mode` takes one of the three strings; another string is a range error, a non-string a type error.
- Integers are range-checked before they are narrowed, so `356` for an 8-bit field cannot wrap to a valid `100`.
- The object may be followed by whitespace or a NUL byte, nothing else.
- The write buffer on the device is 512 bytes. The full JSON is up to 384 bytes (`SETTINGS_JSON_MAX`), which is longer than one ATT packet at the default MTU, so clients use a long read (and a long write for big updates). See [BLE protocol](BLE-Protocol#config-characteristic).
- A config write needs a paired (bonded, authenticated) link. Reads are open.

Errors returned by a config write:

| ATT error | Name | Cause |
|---|---|---|
| `0x05` / `0x0F` | insufficient authentication / encryption | Not paired: pair first |
| `0x0C` | insufficient key size | Bond with a key shorter than 16 bytes |
| `0x0D` | invalid length | Empty write, or longer than the 512-byte buffer |
| `0x80` | JSON_PARSE | Not a JSON object, or junk after it |
| `0x81` | JSON_TYPE | A known key has the wrong type |
| `0x82` | JSON_RANGE | A value or a combination of values is out of range |
| `0x83` | STORE | Saving to flash failed; nothing changed |

A write is answered only after the change is stored.

## Steppers

The device screen and the app step through the same grids, so a value set in one place is reachable in the other. The app also accepts a typed value in range through its entry dialog (tap the value). The dialog rounds `tol` and `near` to 0.01° and `target` to 0.1°, the precision the screens show. The app's dialog accepts both `0,5` and `0.5`.

| Key | Step (device and app) |
|---|---|
| `tol` | 0.05° below 1°, 0.25° from 1° up |
| `near` | 0.25° up to 5°, 1° above |
| `target` | 1° |
| `bright` | 10 % |
| `dim_bright` | 5 % (app only) |
| `dim_s` | presets 5, 10, 15, 20, 30, 45, 60, 90, 120, 180, 300, 600 s |
| `sleep_s` | presets 15, 30, 45, 60, 90, 120, 180, 300, 600, 900, 1200, 1800, 2700, 3600 s, never below `dim_s` |
| `off_min` | presets 0 (Never), 15, 30, 60, 120, 240, 480, 720, 1440 min |
| `stale_s` | presets 10, 15, 20, 30, 45, 60, 90, 120, 180, 300, 600 s (app only) |

On the device, a long press on a stepper repeats. A change is saved 1 s after the last step (debounced). The save writes only the fields that were changed on screen, so a BLE write made meanwhile to another field is kept. A pending edit is also saved before sleep, power-off and reboot (including the reboot after a firmware update). While no edit is waiting to be saved, the settings screen re-reads the stored settings every second, so a change from the app shows up there.

<p>
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-settings-top.png" width="240" alt="Device settings screen, top">
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-settings-lower.png" width="240" alt="Device settings screen, lower part">
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.settings.SettingsScreenshotTest.loaded.png" width="180" alt="App settings tab">
</p>

*Device images are renders of the real UI code from the host preview, not photos. The app image is a screenshot-test baseline with test values.*

## When a change takes effect

Every stored change posts a "settings changed" command. The control task then reloads, in one go:

- the level configuration (tolerance, near band, target, drill axis, yaw stale time) and the mode;
- the accelerometer calibration;
- the power timeouts (`dim_s`, `sleep_s`, `off_min`);
- the brightness;
- Bluetooth on/off.

Some changes clear the zero: a mode change between floor and wall/angle, a new drill axis (mount calibration) and a new sensor calibration. Wall and angle mode share their zero. See [Using the device](Using-the-Device) and [Architecture](Architecture#zero).

## Storage

- Settings are stored in NVS, namespace `db`, key `settings`, as one blob: `u16 version`, `u16 size`, the settings struct, and a CRC32.
- At boot the device uses defaults if the blob is missing, unreadable, of another version or size, fails the CRC, or fails validation. The log says which.
- If NVS itself is unusable (no free pages, or a newer NVS format), it is erased. That also deletes the BLE bonds, so phones have to pair again.
- Every writer (BLE config write, the device settings screen, a mode change, calibration results, factory reset) goes through one read-modify-write under a mutex. It stores only a result that differs from the current settings.
- The **zero is not a setting.** It lives in RAM only, so a reboot or a wake from deep sleep loses it. The mode survives.

## Factory reset

A factory reset (device settings screen, app *Device* tab, or BLE command `0x23` with confirmation byte `0xA5`) does this:

1. cancels a running calibration;
2. clears the zero;
3. resets all settings to the defaults above, **both calibrations included**;
4. deletes all BLE bonds, which drops the link.

Afterwards, remove `DrillBalancer-XXXX` in the phone's Bluetooth settings and pair again. See [Android app](Android-App).

## Examples

With the Python client, from `firmware/tools/ble` (see [Development and testing](Development-and-Testing#python-ble-client)):

```sh
./db_client.py get-config
./db_client.py set-config tol=0.2 near=1.5 mode=floor ble=true
```

`set-config` turns `true`/`on`/`yes` and `false`/`off`/`no` into booleans, numbers into numbers, and anything else into a string.

Against the [simulator](Simulator), as if changed on the device's own screen (for example to provoke a `0x82` in the app):

```sh
curl -s -XPOST localhost:8765/api/cmd -d '{"cmd":"settings","set":{"tol":3,"near":3}}'
```

## Related pages

- [Using the device](Using-the-Device): what the settings do on the screen
- [Power and sleep](Power-and-Sleep): `dim_s`, `sleep_s`, `off_min`, brightness
- [Calibration](Calibration): the stored calibrations behind `cal.mount` and `cal.accel`
- [BLE protocol](BLE-Protocol): the `config` characteristic and error codes
- [Android app](Android-App): the Settings tab
