# Using the device

How to read the screen and operate the DrillBalancer with your fingers. For
the phone side see [Android app](Android-App).

> **Status:** this page describes what the firmware is written to do. It has
> not run on the real board yet. The pictures are renders of the real UI
> code on a PC (host preview, 32-bit colour), not photos. The real panel
> runs RGB565, and its visible area is still to be checked.

## The level screen at a glance

![Wall mode, on target](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-wall.png)

| Element | Where | Meaning |
|---|---|---|
| Title | Top | The mode: `WALL`, `FLOOR / CEILING` or `ANGLE` |
| Status ring | Around the edge, a 270° arc open at the bottom | Full at 0° deviation, empty at 3 x the near band. Coloured by status. |
| Main number | Centre | Wall: the elevation. Floor / ceiling: the total tilt. Angle: the elevation, with the difference from the target below it (see below) |
| Status bar | Bottom | Battery icon and percent, charge bolt, Bluetooth icon |

### Colours

Each mode has one deviation value. Its size decides the colour:

| Colour | Status | Rule | Default |
|---|---|---|---|
| Green | On target | deviation <= tolerance | 0.5° |
| Amber | Near | deviation <= near band | 2.0° |
| White | Off | larger than the near band | |

Change the tolerance and near band in the settings (on the device or in the
app). See [Settings reference](Settings-Reference).

### Status bar icons

| Icon | Meaning |
|---|---|
| Battery (5 levels) and percent | Shown when the fuel gauge reading is valid. Red below 10 %. Hidden with no battery. |
| Charge bolt, amber | Charging |
| Charge bolt, green | Charge done |
| Bluetooth, blue | A phone or PC is connected |

## Gestures

| Gesture | On the level screen | Elsewhere |
|---|---|---|
| Tap | Zero the reading (a green **ZERO** toast shows for 0.7 s) | Buttons |
| Swipe left | Next mode: wall -> floor/ceiling -> angle -> wall | |
| Swipe right | Previous mode | Settings: back to the level screen |
| Hold 1 s without moving | Open the settings | |

Details:

- A tap only counts if your finger moves no more than 24 px. A swipe is
  never also a tap.
- The hold is a deliberate 1 s, not LVGL's usual 400 ms long press, because
  you touch the screen while handling the drill.
- Tap-to-zero is ignored while the sensor is not working (**NO SENSOR**).
- **A touch on a dimmed screen only wakes it.** The touch is dropped before
  any button sees it, on every screen. Touch again to act.
- A mode change is stored in the settings, so the device starts in the last
  mode after a reboot or a wake from sleep.
- **During a training-data take, touches do nothing** except on the REC
  pill (see [below](#recording-training-data)).

## Modes

### Wall: horizontal holes

![Wall mode, near, charging](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-wall-near-charging.png)

- The main number is the **elevation**: how far the bit points above or
  below horizontal. An up arrow means the bit points up, a down arrow means
  it points down. No arrow when on target.
- After a zero the elevation is relative to the zero.
- Below the number, a **yaw bar** shows left/right turning relative to the
  zero, with `L x.x°` or `R x.x°`. The bar spans 3 x the near band each
  way; the near band is a third of the half width. Its marker is coloured
  by the same tolerance rules.
- Yaw is only shown after you zero, and only while the bit is within 60° of
  horizontal. Yaw comes from the gyroscope alone (there is no compass), so
  it drifts.

**Yaw drift warning.** When more time than the *yaw drift warning*
setting (default 60 s) has passed since the zero, an amber hint
**"Yaw drifts: tap to re-zero"** appears. Tap to zero again.

![Wall mode with the yaw drift warning](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-wall-yaw-stale.png)

### Floor / ceiling: vertical holes

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-floor.png" width="240" alt="Floor mode on target"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-floor-off.png" width="240" alt="Floor mode, bubble at the rim">

- A bubble view with a crosshair. The bubble moves towards the higher side,
  like a real bubble level, for floor and ceiling holes alike.
- The amber ring is the near band, at a third of the view radius. The green
  ring is the tolerance, scaled to match. The view's edge is 3 x the near
  band.
- When the tilt is larger than the view, the bubble stays pinned to the
  rim.
- The number below is the total tilt from vertical.
- The direction of the bubble on the real board is a bring-up check.

### Angle: holes at a set angle

![Angle mode, near the target](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-angle.png)

- `TARGET xx.x°` at the top shows the target angle (default 45°, range -90°
  to +90°; positive is above horizontal).
- The big number is the elevation.
- Below it, the signed difference from the target, coloured by status. Only
  the difference is coloured.
- Set the target on the device (*Target angle*) or in the app.

## Zero

Tap the level screen to zero. From then on, elevation, bubble and yaw read
relative to that moment. Use it to match an existing hole or a reference
surface, and to start the yaw reading.

The zero is cleared by:

- switching between floor/ceiling and wall or angle mode (wall and angle
  share their zero);
- a new mount calibration (new drill axis);
- a new sensor calibration;
- *Clear zero* in the settings or the app, and a factory reset.

The zero lives in memory only. A reboot or a wake from deep sleep starts
without a zero.

## Other screens and overlays

| Screen | When | Picture |
|---|---|---|
| **NO SENSOR** | The IMU stopped answering (no samples for 200 ms). The firmware retries every 2 s. | [render](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-no-sensor.png) |
| **LOW NN%** banner | Battery below 10 %, not charging, no USB. Touches pass through it. Hidden during pairing and OTA. | [render](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-low-battery.png) |
| Pairing passkey | A phone or PC is pairing: 6 digits and "Enter this code on your phone" | [render](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-passkey.png) |
| OTA progress | A firmware update is running: "Updating", percent, "Do not switch off" | [render](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-ota.png) |
| ZERO toast | After a tap-to-zero | [render](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-zero.png) |
| **REC** pill | A training-data recording session is open: red pill where the mode title is, "REC ready" between takes, "REC mm:ss" during a take. Below the LOW banner when both show. | |

To protect the AMOLED from burn-in, the level content shifts by up to 4 px
on a 3x3 grid every 3 minutes.

## Recording (training data)

The app can record the raw sensor and both microphones for the
[training data](Training-Data). The device only shows it:

- While a session is open, a red **REC** pill covers the mode title:
  "REC ready" between takes, "REC mm:ss" (the take's time) during a take.
  The level keeps working underneath.
- During a take the screen ignores touches (no zero, no mode change, no
  settings), because each touch is written into the recording instead.
  **Hold the pill for 2 s** to stop the take on the device. As "REC ready"
  the pill is only a label; touches go to the screen beneath it.
- While a session is open the device dims as usual but does not go to
  deep sleep. A calibration does not start (the guide says "Not now: a
  recording session is open."), and a firmware update is refused too;
  finish the session in the app first.
- The PWR key (sleep or off) and the low-battery power-off still work;
  they end the take first. Below 8 % battery without USB a take stops,
  below 15 % none starts.

## Settings screen

Hold the level screen for 1 s. Leave with a swipe right or the *Back*
button at the end of the list.

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-settings-top.png" width="240" alt="Settings, top"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-settings-lower.png" width="240" alt="Settings, lower part">

The list scrolls from anywhere and snaps the nearest row to the centre.
Rows away from the centre narrow and fade, so nothing is cut off by the
round panel.

| Row | What it does | Steps |
|---|---|---|
| Tolerance (green) | Green band | 0.05° steps below 1°, 0.25° above |
| Near band (amber) | Amber band | 0.25° steps up to 5°, 1° above |
| Target angle | Target for angle mode | 1° |
| Brightness | Screen brightness when active | 10 % |
| Dim after | Idle time before dimming | 5, 10, 15, 20, 30, 45, 60, 90, 120, 180, 300, 600 s |
| Sleep after | Idle time before deep sleep (never below *Dim after*) | 15 s ... 3600 s presets |
| Power off after sleep | Time in deep sleep before powering off | Never, 15, 30, 60, 120, 240, 480, 720, 1440 min |
| Bluetooth | Switch BLE on or off | |
| Calibrate mount | Opens the mount calibration guide | |
| Calibrate sensor | Opens the sensor calibration guide | |
| Clear zero | Clears the zero ("Zero cleared") | |
| Factory reset | Red. Asks first (see below). | |
| Firmware x.y.z | The running firmware version | |
| Back | Back to the level screen | |

- Hold a `-` or `+` button to repeat.
- A change is saved 1 s after your last tap. A pending change is also saved
  before sleep, power-off and reboot. If saving fails, a red "Not saved"
  toast shows.
- Only the fields you changed on the screen are written. A change made over
  BLE in the meantime to another field is kept.
- The screen re-reads the settings every second, so changes from the app
  show up.
- Two settings have no row on the device: *Dimmed brightness* and *Yaw
  drift warning after*. Change them in the app or with `db_client.py`. See
  [Settings reference](Settings-Reference).
- If you switch **Bluetooth** off, the app can no longer connect. Switch it
  on again here.

### Factory reset

![Factory reset confirmation](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-settings-reset.png)

"Factory reset? All settings and both calibrations will be lost." with
*Cancel* and *Reset*. A reset:

- cancels a running calibration and clears the zero;
- restores all settings to defaults, including both calibrations;
- deletes all Bluetooth bonds, so every phone has to pair again (and you
  have to remove the device in the phone's Bluetooth settings first).

## Power

The screen dims after 30 s and the device goes to deep sleep after 120 s
without activity (defaults). Moving the device wakes it. A running drill
held still keeps the screen on, for up to 3 min after you last touched or
moved the device. Details, including the PWR key, are in
[Power and sleep](Power-and-Sleep).

## Related pages

- [Calibration](Calibration): do this before you rely on the readings.
- [Settings reference](Settings-Reference)
- [Power and sleep](Power-and-Sleep)
- [Android app](Android-App)
- [Training data](Training-Data)
- [FAQ](FAQ)
