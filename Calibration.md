# Calibration

The DrillBalancer has two calibrations. Do them in this order:

1. **Sensor calibration** (six sides, on a table, off the drill).
2. **Mount calibration** (on the drill, bit in a hole, roll the drill).

Both can be started on the device (Settings) or in the
[Android app](Android-App) (Calibrate tab). Both results are stored in the
settings (NVS) and survive reboots and sleep.

> **Status:** the calibration math is host-tested (`test_accel_cal`, 24
> cases; `test_level`, 38 cases) and runs in the [Simulator](Simulator).
> Nothing has been calibrated on a real board yet. Real-world accuracy is
> *to be measured*.

## Why two calibrations

| | Sensor calibration | Mount calibration |
|---|---|---|
| Corrects | The accelerometer's bias and gain on each axis | How the device actually sits on the drill |
| Without it | A sensor with an offset reads a small tilt everywhere | A slightly crooked mount reads as an angle error |
| How | Six still poses, one per side, then an ellipsoid fit | Roll the drill about the bit in a hole; the "up" vectors trace a cone, and its axis is the drill axis |
| Where | Flat table, device off the drill | On the drill, bit in a horizontal or tilted hole |
| Result | Bias and scale per axis | The drill axis as a unit vector near -Z |

The mount calibration measures the drill axis with the accelerometer, so it
inherits any accelerometer error. That is why the sensor comes first, and
why **a new sensor calibration resets the mount calibration** back to the
nominal -Z axis. The device then tells you to redo the mount calibration.

The mount calibration corrects **wall holes only**. The wall view (the
crosshair) measures along the drill axis. The level view (the bubble)
measures the board's own face and ignores the mount calibration, so the
device lying flat on a surface reads level. For a floor hole the device has
to sit square on the drill.

A new calibration of either kind also clears the zero (see
[Using the device](Using-the-Device#zero)).

## Sensor calibration (six sides)

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-sensor-cal-partial.png" width="240" alt="Sensor calibration, 3 of 6 sides"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-sensor-cal-all.png" width="240" alt="Sensor calibration, all sides">

### On the device

1. Take the device off the drill and put it on a flat, steady surface.
2. Press the BOOT button to open the settings, then tap
   **Calibrate sensor**. The calibration starts at once.
3. Turn the device so each side faces up in turn: **Screen up, Screen down,
   Top edge up, Bottom edge up, Left edge up, Right edge up**.
4. Hold each pose still for about a second. When a pose is captured, its
   tile turns green and the counter shows `k / 6 sides`. For "screen down",
   turn the device back over to check the tile.
5. Tap **Finish** once all six tiles are green. It is disabled before that.

### In the app

Calibrate tab -> **Start sensor calibration**. The app shows the same six
tiles in the same order, the counter `n / 6 sides · k poses kept`, and
**Cancel** / **Finish**. Finish is enabled when all six sides are captured
and reads "Solving…" while the device computes the fit.

![App: sensor calibration in progress](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.calibration.CalibrationScreenshotTest.sensorMidway.png)

### What counts as a pose

| Rule | Value |
|---|---|
| Still window | 0.5 s with every accelerometer axis inside a 0.02 g range |
| Gyro limit during the window | 0.1 rad/s (a bring-up check: if a pose never turns green, this limit may need raising) |
| Acceptable magnitude | 0.5 g to 1.5 g |
| Duplicate poses | Poses closer than 20° to one already kept are ignored |
| Maximum poses kept | 24 |
| A side counts as covered | by a pose within 30° of it |

Extra tilted poses are allowed and improve the fit.

### Results

| Code | Device / app message | What to do |
|---|---|---|
| 0 | "Sensor calibrated. Now run the mount calibration." | Run the mount calibration |
| -3 | "Sensor calibrated. Now redo the mount calibration." | The old mount calibration was reset. Redo it. |
| 1 | "Not all six sides captured." | Capture every side |
| 2 | "Fit failed. Hold still and try again." | Repeat, steadier |
| 3 | "Sensor error too large. Try again; if it repeats, the sensor may be faulty." | The fit wants a bias above 0.2 g or a gain outside 0.9..1.1 |
| -2 | "Calibrated, but not saved. Please try again." | The flash write failed; the old calibration stays in use |

![Device: sensor calibrated, redo the mount](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-sensor-cal-redo-mount.png)

## Mount calibration (drill axis)

<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-mount-cal-ready.png" width="240" alt="Mount calibration, ready"> <img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-mount-cal-collect.png" width="240" alt="Mount calibration, collecting">

### On the device

1. Clip the device on the drill. Drill a hole first, or use an existing
   one. It can be **horizontal or tilted, but not vertical**.
2. Settings -> **Calibrate mount**. The screen says "Put the bit in a hole
   (horizontal or tilted), then tap Start."
3. Put the bit in the hole and tap **Start**.
4. "Roll the drill slowly back and forth, at least 45° each way. Keep the
   bit in the hole." The screen counts the samples.
5. Tap **Finish**. After a short "..." the result shows with **Retry** and
   **Done**. Retry starts collecting again at once.

The first second after Start and the last half second before Finish are
not used, so the taps do not disturb the fit. At most 2 minutes of samples
(6000 at 50 Hz) are kept.

```mermaid
stateDiagram-v2
  [*] --> READY: Calibrate mount
  READY --> COLLECT: Start
  READY --> [*]: Cancel
  COLLECT --> SOLVING: Finish
  COLLECT --> [*]: Cancel
  SOLVING --> RESULT
  RESULT --> COLLECT: Retry
  RESULT --> [*]: Done
```

### In the app

Calibrate tab -> **Start mount calibration**. The app starts collecting
straight away, so **put the bit in the hole before you tap**. It shows a
large sample count ("255+" once the status byte saturates), and **Cancel**
/ **Finish**. If the sensor is not calibrated yet, the card warns "Do the
sensor calibration first for the best result."

![App: mount calibration collecting](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.calibration.CalibrationScreenshotTest.mountCollecting.png)

### How the fit works

While you roll the drill about the bit, the gravity direction seen by the
device ("up") moves on a cone around the drill axis. The firmware takes the
covariance of the "up" vectors. The axis is the eigenvector with the
smallest eigenvalue, flipped to point along -Z. The checks:

| Check | Limit | Failure |
|---|---|---|
| Enough samples | at least 10 | Too few samples |
| Enough roll | middle eigenvalue >= 0.005 (about ±45° of roll in a horizontal hole) | Not enough roll. A vertical hole also fails here: rolling about a vertical bit does not move "up". |
| Bit steady | smallest eigenvalue <= 1e-4 (rms about 0.6° off the cone) | The bit moved |
| Mount straight enough | axis within 15° of -Z | Mount is too crooked |

### Results

| Code | Message | What to do |
|---|---|---|
| 0 | "Mount calibrated." | Done |
| 1 | "Too few samples. Roll a little longer." | Roll longer before Finish |
| 2 | "Not enough roll. Roll 45° each way, in a level or tilted hole." | Roll further, and do not use a vertical hole |
| 3 | "The bit moved. Keep it steady in the hole." | Keep the bit seated; roll slower |
| 4 | "Mount is too crooked. Re-seat the device." | Fix the mount, then retry |
| -2 | "Calibrated, but not saved. Please try again." | The old calibration stays in use |

![Device: not enough roll](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-mount-cal-fail.png)

## Cancelling and timeouts

- **Cancel** on the device or in the app stops a calibration. Nothing is
  stored.
- A calibration nobody finishes is cancelled after `sleep_s` + 5 minutes
  without activity (default 120 s + 5 min). A running calibration blocks
  deep sleep, so this keeps it from holding the device awake forever.
- A calibration started **over BLE** is also cancelled when that client
  disconnects. The app then says: "The calibration was cancelled because
  the connection dropped. Start it again." Keep the phone close.
- A calibration does not start while a training-data recording session or
  a firmware update is open: the device shows "Not now: a recording
  session is open." (or "Not now: an update is running."), and the app
  gets BUSY (0x86). Finish that first.

## Checking the state

- The app's Settings tab shows *Sensor* and *Mount* as *Calibrated* /
  *Not calibrated* (read-only).
- Over BLE, the status packet has `MOUNT_CAL` and `ACCEL_CAL` flags and the
  config JSON has `"cal":{"mount":...,"accel":...}`. See
  [BLE protocol](BLE-Protocol) and [Settings reference](Settings-Reference).
- With the Python client: `./db_client.py cmd accel-cal-start`, turn the
  device face by face, then `./db_client.py cmd accel-cal-finish`.

## Bring-up checks

On the first real board, check that the calibration tiles name the edge
that is really up, that every pose can be captured with the gyro limit, and
that the IMU axis map is right. See [Hardware bring-up](Hardware-Bring-Up)
(steps 11 and 15).

## Related pages

- [Using the device](Using-the-Device)
- [Android app](Android-App)
- [Architecture](Architecture): the angle math and fusion.
- [FAQ](FAQ)
