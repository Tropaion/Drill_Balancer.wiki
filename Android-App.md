# Android app

The companion app shows the live level, edits every setting, runs both
calibrations, sends power commands and updates the firmware, all over
Bluetooth LE. It also records [training data](Training-Data) from the
device over the device's own Wi-Fi, labels it, and uploads it to your
private GitHub data repo. Source: `app/` (Kotlin, Jetpack Compose with
Material 3, Nordic Android-BLE-Library, WorkManager). Package
`dev.drillbalancer`, version 0.2.1.

> **Status:** the app runs on a real phone with the board: pairing, live
> values, settings and recording sessions. It passes its JVM tests (unit,
> Robolectric and Roborazzi screenshot tests) and was tested end to end
> against the PC [Simulator](Simulator). Still to check with the board:
> calibrations, OTA, and the review and upload of its takes; see the app
> README's "First run on real hardware" checklist.
>
> The screenshots below are the committed Roborazzi reference images
> (rendered on the JVM, 720x1560 unless noted). Values in them, such as
> 87 %, MAC addresses or 21 KB/s, are test fixtures, not measurements.

## Requirements

- Android 8.0 (API 26) or newer, with Bluetooth LE.
- Install it from the [latest release](https://github.com/Tropaion/Drill_Balancer/releases/latest)
  or build it from source; see [Getting started](Getting-Started#7-install-the-android-app).
- The app tells you when GitHub has something newer: see
  [Updates from GitHub](#updates-from-github).
- The app has a dark theme only, with the same colours as the device
  (green, amber, red, blue, grey).

## Permissions

| Android version | Permissions asked at run time | Also needed |
|---|---|---|
| 12 and newer (API 31+) | *Nearby devices* (`BLUETOOTH_SCAN` with `neverForLocation`, `BLUETOOTH_CONNECT`) | Bluetooth on |
| 8 to 11 (API 26-30) | *Location* (`ACCESS_FINE_LOCATION`) | Bluetooth on, location services on (Android needs it to scan for BLE) |

Recording [training data](Training-Data) also needs (asked when you start
a recording session):

| Android version | Permissions asked at run time | Also needed |
|---|---|---|
| 17 and newer | *Nearby devices* (Wi-Fi, `NEARBY_WIFI_DEVICES` with `neverForLocation`), *Notifications* (optional; a refusal does not stop the recording), local network (`ACCESS_LOCAL_NETWORK`) | |
| 13 to 16 | *Nearby devices* (Wi-Fi), *Notifications* (optional; a refusal does not stop the recording) | |
| 10 to 12 | *Location* | location services on (Android needs it to join a network) |
| 8 and 9 | none | you join the device's Wi-Fi in the system settings |

The app does not use your location. `BLUETOOTH` and `BLUETOOTH_ADMIN` are
declared for Android 11 and older only. App backup is off.

## Screens

```mermaid
flowchart LR
  C[Connect] -->|device connected| T[Tabs]
  T --- L[Live]
  T --- S[Settings]
  T --- K[Calibrate]
  T --- D[Device]
  D -->|Firmware update| F[Firmware update]
  D -->|Recordings| R[Training data]
  C -->|Training data| R
  R --> N[New recording] --> Rec[Record]
  R --> V[Review]
  R --> U[Upload settings]
  P[Pairing] -.->|covers everything while an action waits for a bond| T
```

The connect screen shows until a device is connected. Then the app shows
four bottom tabs: **Live, Settings, Calibrate, Device**. *Firmware update*
and *Training data* are sub-screens of Device. *Training data* is also on
the connect screen: its list, the reviews and the upload settings work
without a device.

The top bar shows the device name, a link line and the battery:

| Link line | Meaning |
|---|---|
| Connected (green) | Linked and paired |
| Connected · not paired (grey) | Linked, reading works, changes will ask to pair |
| Reconnecting… (amber) | The link dropped; the app retries. An amber bar shows the reason and a **Stop** button. |

### Connect

![Connect: device list](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.connect.ConnectScreenshotTest.deviceList.png)

The screen first works through what blocks scanning, in this order:

1. "No Bluetooth LE": the phone cannot be used.
2. "Allow Nearby devices" (Android 12+) or "Allow location access"
   (Android 8-11). Button *Allow*. After a refusal that leaves Android's
   hint unclear (a dialog dismissed by tapping outside it or Back looks the
   same as a permanent denial) the panel keeps *Allow* and adds *Open app
   settings*. Only *Open app settings* is left after a sure permanent
   denial: the second "Don't allow", or Android refusing within 0.5 s
   without showing its dialog.
3. "Bluetooth is off": *Turn on Bluetooth*.
4. "Location is off" (Android 8-11 only): *Location settings*.

It refreshes when you come back to the app and when Bluetooth or location
is switched in the quick settings.

When it can scan:

- **Last used** shows the remembered device, or "`<address>` · not in
  range".
- **Nearby** lists every `DrillBalancer-XXXX` it hears, with signal bars
  (1-4) and a green *Paired* badge. A device is found by its name or by the
  service UUID in its scan response. Devices not heard for 10 s drop out.
- Nothing found: "No DrillBalancer found yet. Move the level to wake it up
  and keep it within a few metres." *Scan again* appears when the scan has
  stopped.
- Tap a row: "Connecting to `<name>`…" with *Cancel*.

Expected disconnects (sleep, power off, reboot, firmware updated,
Bluetooth switched off on the device) show as an info banner. A stale bond
or a factory reset shows a warning with a *Bluetooth settings* button.

### Pairing

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.pairing.PairingScreenshotTest.explain.png" width="240" alt="Pairing: explain"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.pairing.PairingScreenshotTest.waitingForCode.png" width="240" alt="Pairing: waiting"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.pairing.PairingScreenshotTest.staleBond.png" width="240" alt="Pairing: stale bond">

Reading the angles, status and settings works without pairing. Every
action that changes something needs a paired link: saving settings, the
zero and clear zero, calibrations, power commands and firmware
updates. The first such action opens the pairing screen; after pairing it
runs by itself.

1. "Pair with `<name>`": tap **Pair** (or *Not now*).
2. The device shows a 6-digit code on its screen.
3. Android's pairing dialog asks for it. Type the code shown on the
   DrillBalancer. No dialog? Look for a pairing notification at the top of
   the phone's screen.
4. The app writes an empty settings object `{}` as a probe. It changes
   nothing, but only succeeds on a paired link, so it proves both sides
   still hold the bond.

Pairing uses LE Secure Connections with the passkey. The device keeps only
passkey-authenticated bonds. See [BLE protocol](BLE-Protocol) for the
security details.

Pairing (and the probe) counts as a write, so it keeps the device out of
deep sleep for about 10 minutes. See [Power and sleep](Power-and-Sleep).

**Pair again (stale bond).** After a factory reset the device has forgotten
every phone, but the phone still has its old pairing. The app detects this
and shows "Pair again" with three steps: open Bluetooth settings, *Forget*
/ *Unpair* `DrillBalancer-XXXX`, come back and tap *Pair again*. The app
cannot remove the phone's pairing itself.

### Live

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.live.LiveScreenshotTest.wallOnTarget.png" width="240" alt="Live: wall"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.live.LiveScreenshotTest.floorBubbleNear.png" width="240" alt="Live: level"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.live.LiveScreenshotTest.floorZeroDisabled.png" width="240" alt="Live: level, Zero greyed out">

The same two views as the device (see
[Using the device](Using-the-Device#views)), from the 10 Hz angle stream.
The device picks the view from how it sits; the app only follows it.

- A title, **Wall** or **Level**, shows the view in use. It is hidden until
  the first reading has arrived. Firmware from before the one level screen
  can still report its angle mode; the app shows that as the wall view.
  Until the firmware is updated, a device left in angle mode still judges
  (colours) against its old target: swipe to WALL on the device, or update
  the firmware.
- **Zero** and **Clear zero** buttons. Zero works in the wall view only: it
  is greyed out while the level view shows the bubble (the device would
  refuse it with error `0x8B`). Clear zero is enabled only when a zero is
  set.
- Status line: "ON TARGET" (green), "NEAR" (amber) or "OFF TARGET", plus a
  *Still* dot when the device is not moving.
- Wall: the elevation with an up/down arrow, and the yaw bar with `R x.x°`
  / `L x.x°` once yaw is valid. Hints: "No zero set. Hold the drill
  straight on the mark and tap Zero to also see left/right.", "Left/right
  needs a new zero. Tap Zero." and "Yaw drifts: tap Zero to re-zero."
- Level: a bubble with the green (tolerance) and amber (near) rings, the
  tilt and "X ±a° Y ±b°".
- "NO SENSOR" with "--.-°" when the device's motion sensor is not
  answering.
- "Waiting for the level…" before the first packet. A reading older than
  1 s is treated as stale, and nothing shows green then.

### Settings

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.settings.SettingsScreenshotTest.loaded.png" width="240" alt="Settings"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.settings.SettingsScreenshotTest.entryMovesNearBand.png" width="240" alt="Settings: exact entry">

All device settings, including the two the device screen has no row for
(*Dimmed brightness*, *Yaw drift warning after*):

| Section | Rows |
|---|---|
| Level | Tolerance (green), Near band (amber), Yaw drift warning after |
| Display and power | Brightness, Dimmed brightness, Dim after, Sleep after, Power off after sleep |
| Connection | Bluetooth ("Lets this app connect.") |
| Calibration (read-only) | Sensor and Mount: Calibrated / Not calibrated; Settings version |

How editing works:

- Each number has `-` / `+` steppers on the same steps as the device. Tap
  the value to type an exact one ("0,5" and "0.5" both work). The entry
  dialog shows the range and, in amber, any knock-on change, for example
  "Near band (amber) becomes 2.50°."
- Changed rows get an amber border and a *changed* label. Invalid rows get
  a red border and "Out of range: ...".
- Rules applied on every edit: *near* is raised to *tolerance*, *dimmed
  brightness* is lowered to *brightness*, *sleep* is raised to *dim*.
- **Save (n)** writes only the changed keys, for example
  `{"tol":0.3,"near":2.5}`. The device applies them on top of its stored
  settings, so a save does not overwrite other fields changed on the device
  meanwhile (a field you changed in the app takes the app's value). The app
  then reads the settings back and shows "Saved." If only that read fails,
  the save still counts: a lost answer goes unmentioned (the values come
  with the next read), an unusable one shows "Saved, but reading the
  settings back failed: ..."
- *Discard* drops your edits; *Reload* reads the device again.
- If the device rejects a combination (ATT 0x82), the app reloads and keeps
  your edits on top. When the settings were changed on the device meanwhile,
  it says so and names any field it moved to fit them ("Near band (amber) is
  now 4.00°"), then either "Check your changes and tap Save again." or
  "Nothing is left to save."
- The settings are not pushed by the device, so the tab re-reads them every
  time you open it. Edits survive tab switches; Back with unsaved edits
  goes to Live instead of dropping them.
- Switching **Bluetooth** off warns: "Saving this disconnects the app. To
  connect again, turn Bluetooth on in the device's own settings."

Every key with range and default: [Settings reference](Settings-Reference).

### Calibrate

![Calibrate: overview](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.calibration.CalibrationScreenshotTest.overview.png)

"Calibrate the sensor first, then the mount. A new sensor calibration
resets the mount calibration." Two cards start the sensor and the mount
calibration. The run screens mirror the device: six tiles for the sensor,
a sample count for the mount, *Cancel* and *Finish*. The result screen
shows the device's message and *Done* or *Try again*; after a sensor
calibration it offers *Start mount calibration*.

A calibration started from the app is cancelled if the Bluetooth
connection drops. Keep the phone close. Step-by-step instructions and all
result messages: [Calibration](Calibration).

### Device

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.device.DeviceScreenshotTest.info.png" width="240" alt="Device info"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.device.DeviceScreenshotTest.factoryResetConfirm.png" width="240" alt="Factory reset confirm">

- **Device**: name, address, paired, model, maker, firmware version.
- **Battery**: charge (red below 10 %), voltage, charging (Charged /
  Charging / USB connected / No), power state (Active / Dimmed / Asleep /
  Off).
- Buttons: *Firmware update*, *Recordings* (section *Training data*),
  *Sleep*, *Reboot*, *Power off*, *Disconnect*, *Factory reset*.

| Action | Confirmation text |
|---|---|
| Sleep | "The connection ends. Move the device to wake it up." |
| Power off | "The connection ends. Press the PWR key to switch it on again." |
| Reboot | "The device restarts; the app reconnects by itself." |
| Factory reset | "All settings and both calibrations are lost, and the device forgets every phone it was paired with." Type `RESET` to enable the button. Afterwards remove the device in the phone's Bluetooth settings and pair again. |

### Firmware update

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.firmware.FirmwareScreenshotTest.picked.png" width="240" alt="Firmware: file picked"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.firmware.FirmwareScreenshotTest.sending.png" width="240" alt="Firmware: sending"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.firmware.FirmwareScreenshotTest.done.png" width="240" alt="Firmware: done">

1. Device tab -> *Firmware update*. It shows "Device runs `<version>`".
2. *Choose file* and pick a `drillbalancer.bin` from a firmware build
   (`firmware/build/drillbalancer.bin`). Copy it to the phone first.
3. The app checks the file before sending anything: ESP image magic, size
   up to 6 MiB, chip ESP32-S3, app descriptor, project name
   `drillbalancer`, and that the file is as long as its segment table says
   (a file cut off in copying is refused). It shows version, project, build
   date, ESP-IDF version,
   size and the start of the SHA-256. It warns if the device already runs
   that version.
4. *Install `<version>`*. Progress shows percent, bytes sent, speed and
   time left. The phone screen stays on.
5. "The device checks the image…", then "Device is rebooting". The app
   waits for the device to come back (up to 15 s for the drop, then until
   the reconnect succeeds or gives up) and reports the version it now runs.
   If the version is not the expected one, it shows "Update not applied":
   the device may have rolled back to the old image.

If the device's answer is lost while it checks the image (the connection
drops, or no answer comes), the app cannot tell whether the device
installed it. It shows "Waiting for the device", reconnects and decides
from the version: the new one is a success, the old one "Update failed".
If the device does not come back, the result is "Update not confirmed";
connect again to check the version. It is also "Update not confirmed" when
the image has the version the device ran before, since a rejected image
looks the same; install it again to be sure.

*Cancel* or Back asks "Stop the update?" ("The device keeps its current
firmware."). Cancelling works until the app has sent FINISH. If the
connection drops before FINISH, the device stops the update and the app
fails at once ("The connection dropped during the transfer…"); start it
again after the app has reconnected. Protocol,
checks and rollback: [Firmware update (OTA)](Firmware-Update-OTA).

**Update order for the one-level-screen firmware.** Install the new app
first, then the new firmware. Firmware 0.1.0 and 0.2.0 can't take an update
over the air, so install 0.2.1 or later over USB once
([Getting started](Getting-Started)); later updates go over the air from
the app. An older app can't
connect to the new firmware: it requires the `mode` and `target` settings,
which the firmware no longer sends. The new app works with the old firmware
until it is updated.

### Training data

How to set up the data repo and record, step by step:
[Training data](Training-Data). The screens:

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.training.TrainingScreenshotTest.listMixed.png" width="240" alt="Training data: list"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.training.TrainingScreenshotTest.setup.png" width="240" alt="New recording: setup"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.training.TrainingScreenshotTest.recording.png" width="240" alt="Recording a take">

| Screen | What it shows |
|---|---|
| **List** (*Device → Recordings*, or *Training data* on the connect screen) | *New recording*, the *Upload settings* line, and one row per recording: title (material, thickness, mode), date, length, size, the local stage and the upload stage. Every row but the take being recorded opens the review. *Select* ticks rows for *Delete N takes*. |
| **New recording** | The session's labels (material, thickness, mode, bit, drill type, motor, drill model, gear, speed setting, notes; remembered), the microphones, their gain (0-37 dB, default 6) and the longest take (1, 2, 5, 10 or 20 min, default 5). Hammer mode records ±16 g, the rest ±4 g. Hammer with a drill/driver or an impact driver, and screw with an SDS rotary hammer, show an amber hint; Start still records. *Start recording session* stays off, with the reason, while no device is connected, its firmware has no recorder, or a number field is not a number. After a refused permission (or with location services off on Android 10-12) an amber note offers *App settings* or *Location settings*. |
| **Record** | Starting the recorder, joining the device's Wi-Fi ("Waiting for your approval" the first time on Android 10+, the network and password on Android 8-9), connecting, then *Start take* / *Stop take* and *Finish session*. During a take: the time, the IMU profile, a 5 s acceleration sparkline, a level per microphone and the stream's counters. *Review* under the last take. |
| **Review** | Four signal lanes with phase bands, marker handles and count handles, zoom and pan, add, delete, move, tags, *Save* / *Accept all* / *Undo changes*, *Delete take*. See [Training data](Training-Data#reviewing). |
| **Upload settings** | Repository, token, test, options and the queue (below). |

Local stages: *Recording*, *Interrupted*, *Needs review*, *Saved*. Upload
stages: *Not uploaded*, *Queued*, *Uploading n %*, *Uploaded*, *Upload
failed* with the reason and *Retry upload* (or *Upload settings* when only
the token or the repository name can fix it).

A recording session runs in a foreground service, so the session goes on
with the screen off. Its notification has *Stop* during a take (with the
take time) and *Finish* (ends the session) between takes.
The record screen keeps the display on. A Bluetooth drop does not stop a
take ("Bluetooth to the device is lost. The stream goes on; without
Bluetooth the device ends the take after 2 minutes."). A recording needs
500 MB free on the phone.

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.training.review.ReviewScreenshotTest.reviewDenseTake.png" width="240" alt="Review: count handles"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.training.review.ReviewScreenshotTest.reviewDenseTakeZoomed.png" width="240" alt="Review: zoomed in"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.training.upload.UploadScreenshotTest.uploadOptionsAndQueue.png" width="240" alt="Upload settings: options and queue">

#### Upload settings

| Part | What it does |
|---|---|
| Repository | `owner/name` of your private data repo (prefilled with the project's own; replace it); *Save repository* when changed |
| Token | *No token set*, *Token set* or *Token rejected*; *Set token*, *Replace*, *Remove* (asks first). The token is typed into a password field, stored sealed with AES-256-GCM under an Android Keystore key, and never shown again. The creation steps show while no token is set or it was rejected: "Create it on GitHub > Settings > Developer settings > Fine-grained tokens: only this repo, Contents read and write." |
| Test connection | Asks GitHub about the saved repository: found, private, you may write to it, the dataset template is there; warns from 1 GB. Off while the repository field holds an unsaved name. |
| Wi-Fi only | On by default: uploads wait for Wi-Fi (no mobile data). Switching it moves every queued upload under the new rule. |
| Keep local copies | Off by default: a take's raw stream is deleted after its upload; the dataset files stay, so its labels can still be edited. |
| Mute audio while the motor is off | Off by default: silences the sound before the motor starts and after it has stopped, on the phone too, before the upload. Muted sound cannot be brought back. |
| Queue | Waiting, uploading, failed and uploaded counts, how many need their review first, and *Upload now* (off with "Nothing waits to be sent." when nothing does, and while the token is rejected) |

A saved review is uploaded by itself; uploads run one at a time in
WorkManager with a progress notification, are retried on network and
server errors (8 tries) and resume where they stopped. Details:
[Training data](Training-Data#upload).

## Connection behaviour

- Connect: 3 retries 300 ms apart, 15 s timeout; each GATT operation times
  out after 10 s.
- On connect the app requests MTU 247, the 2M PHY and balanced connection
  priority, subscribes to angle, status and battery, and reads status,
  battery, device information and settings.
- The device accepts only one connection at a time.
- After an unexpected drop the app reconnects with a backoff of 1, 2, 4, 8
  and 15 s (5 attempts), then returns to the connect screen. After a
  reboot or a firmware update the first attempt waits 3 s longer (4 s in
  all), to give the device time to boot.
- No reconnect after sleep, power-off, factory reset, Bluetooth switched
  off on the device, or Bluetooth off on the phone.
- Rotation keeps the link. On Android 11 and older, leaving the app with
  Back ends the link. On Android 12+ Back only moves the app to the
  background, and the link stays until the process ends.

## Troubleshooting

| Problem | What to try |
|---|---|
| The device is not in the list | Move it to wake it from deep sleep. Check that Bluetooth is on in the device's settings. Is another phone or PC connected? Only one link is allowed. On Android 8-11, turn location on. |
| "Scanning was started too often" | Android limits scan starts (the app keeps to 5 per 30 s). Wait 30 s. |
| No pairing dialog | Look for a pairing notification at the top of the phone's screen. |
| "Pairing failed" | The code was wrong, or the dialog was cancelled. Android drops the link after a cancelled dialog (with the simulator, after a wrong code too). Connect again if needed, then *Try again*. |
| "Pair again" / "the device no longer knows this phone" | Forget `DrillBalancer-XXXX` in the phone's Bluetooth settings, then pair again. Happens after a factory reset. |
| "Not paired. Pair with the device and enter the 6-digit code shown on its screen." | The action needs a paired link; follow the pairing screen. |
| "The pairing is not secure enough." | The bond has a short key. Remove the device in Bluetooth settings and pair again. |
| The app disconnected after a settings save | You switched Bluetooth off. Switch it on in the device's settings. |
| "Reconnecting…" does not succeed | The device may be asleep or out of range. Tap *Stop*, wake the device, connect again. |
| A calibration was cancelled | The link dropped during an app-started calibration. Start it again with the phone closer. |
| Firmware file rejected | Use a `drillbalancer.bin` from this project, not a bootloader, partition table or another project's image. |
| "Update not applied" after an update | The new image may have failed its self-test and rolled back. Check the serial log. |
| Live view shows "NO SENSOR" | The device's IMU is not answering; the firmware retries. Reboot the device if it stays. |
| "The device's firmware has no recorder" | Update the firmware. |
| The Wi-Fi join is declined or fails | *Try again*. Android 10-12: location services on. Android 13+: allow *Nearby devices*. |
| An upload failed | The row says why. Token, repository, conflict and protected-branch failures: see [Training data](Training-Data#troubleshooting). |

## For developers

Architecture, packages, the conformance tests against the firmware headers
and all test commands are in [Architecture](Architecture) and
[Development and testing](Development-and-Testing). To test the app
without a board, use the [Simulator](Simulator).

## Related pages

- [Using the device](Using-the-Device)
- [Calibration](Calibration)
- [Settings reference](Settings-Reference)
- [BLE protocol](BLE-Protocol)
- [Firmware update (OTA)](Firmware-Update-OTA)
- [Training data](Training-Data)
- [FAQ](FAQ)

## Updates from GitHub

The app checks for a new release when it opens or comes back, and when a
device connects. It needs no login, and the answer is kept for 10 minutes.
Offline, nothing shows.

- **Firmware:** after connecting, *Live* and *Device* show "Firmware x.y.z
  available" when the release is newer than the board. *Download* opens the
  Firmware screen with the image loaded; start the update there.
- **App:** *Connect* and *Device* show "App x.y.z available". *Download* opens
  Android's installer, which asks first. The first time, Android sends you to
  *Install unknown apps* for this app. Debug builds never show this notice.
- **What's new:** both notices have *What's new*, which shows the release's
  notes: headings, bullets and paragraphs as plain text, without links. One
  release carries the firmware and the app, so both show the same notes.
- *Dismiss* hides that version until a newer one is out. Nothing starts
  without a tap, and nothing interrupts a recording session.
