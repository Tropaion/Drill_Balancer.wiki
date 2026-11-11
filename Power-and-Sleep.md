# Power and sleep

The device dims when you leave it alone, goes to deep sleep a little later,
wakes when you move it, and finally powers itself off. This page explains
the rules and the timings.

> **Status:** the state machine is host-tested (`test_power_fsm`, 58 cases)
> and runs in the [Simulator](Simulator). None of it has run on the real
> board. Current draw in every state, and therefore battery runtime, is *to
> be measured*. The wake-on-motion threshold and the vibration detector's
> threshold are first guesses to be tuned.

## The four states

| State | Screen | What runs | Left by |
|---|---|---|---|
| ACTIVE | Brightness `bright` (default 100 %) | Everything | Idle timeout, sleep or off |
| DIM | Brightness `dim_bright` (default 20 %) | Everything; the UI keeps updating | Any activity (back to ACTIVE), idle timeout, sleep or off |
| SLEEP | Brightness 0 (the panel itself stays powered, see below) | ESP32 deep sleep; IMU wake-on-motion; optional off timer | Motion (reboot) or the off timer (power-off) |
| OFF | Off | Nothing; the AXP2101 has cut the power | PWR key |

```mermaid
stateDiagram-v2
  [*] --> ACTIVE: boot or motion wake
  ACTIVE --> DIM: idle for dim_s
  DIM --> ACTIVE: activity
  DIM --> SLEEP: idle for sleep_s and nothing blocks sleep
  ACTIVE --> SLEEP: PWR short press or BLE sleep command
  DIM --> SLEEP: PWR short press or BLE sleep command
  ACTIVE --> OFF: low battery, PWR hold 1.5 s or BLE power-off
  DIM --> OFF: low battery, PWR hold 1.5 s or BLE power-off
  SLEEP --> ACTIVE: motion wakes it (full reboot)
  SLEEP --> OFF: off_min timer
  OFF --> ACTIVE: PWR key (full boot)
```

SLEEP and OFF are final states for the firmware: leaving them is always a
fresh boot.

## Timings

| Setting | JSON key | Default | Range | On the device |
|---|---|---|---|---|
| Dim after | `dim_s` | 30 s | 5..600 s | Yes |
| Sleep after | `sleep_s` | 120 s | `dim_s`..3600 s | Yes |
| Power off after sleep | `off_min` | 60 min | 0..1440 min, 0 = never | Yes |
| Brightness | `bright` | 100 % | 10..100 % | Yes |
| Dimmed brightness | `dim_bright` | 20 % | 1 %..`bright` | App / BLE only |

All idle times count from the last activity. *Sleep after* can never be
shorter than *Dim after*. The device's settings screen and the app push
the other value along; a BLE config write that breaks the rule is rejected
(ATT error 0x82). Full details: [Settings reference](Settings-Reference).

## What counts as activity

- A touch on the screen (any screen). On a dimmed screen the touch only
  wakes it.
- A BLE connection, any GATT write (OTA chunks included) and a successful
  pairing.
- Turning the device faster than 0.3 rad/s (about 17°/s), measured by the
  gyroscope after bias correction and a 3 Hz low-pass (see
  [below](#vibration-while-drilling)).
- Plugging USB in or out.
- A PWR key press (short or long).
- A running drill (vibration), but only for up to 3 min after the last of
  the above. See [Vibration while drilling](#vibration-while-drilling).

Charge start and charge done are **not** activity.

### Vibration while drilling

You hold the drill still on purpose while it drills, so the gyroscope rule
above does not fire. The motor's vibration does count:

- **Detector** (`vibration.c`): every accelerometer sample goes through a
  6 Hz high-pass, which removes gravity, turning and walking. A 0.5 s window
  is *shaking* when at least half its samples are above 0.05 g. Three
  shaking windows in a row (1.5 s) read *running*; four calm ones (2 s) read
  *quiet*. Single knocks and hammer blows on the bench stay quiet.
- **Hold** (`power_fsm.c`): while the detector reads running, the device
  stays ACTIVE, but only up to 3 min after the last real activity (a touch,
  a BLE write, a key press, moving the device). Vibration does not extend
  that time. Moving to the next hole or a tap starts it again. A screen that
  dimmed brightens when the motor starts within the 3 min.
- **The motor's vibration is no turn.** A running motor can shake the
  gyroscope past 0.3 rad/s sample by sample, so the turn detector
  (`turn.c`) low-passes the rate at 3 Hz first (2nd order). Moving the drill
  is a rotation sustained over a tenth of a second or more and passes; the
  vibration (tens to hundreds of Hz, close to no net angle) averages out.
  So a turn counts whatever the accelerometer reads: carrying the drill or
  repositioning it briskly, turning it while the motor runs, moving to the
  next hole straight after the motor stops, and right after a boot (the
  filter starts at rest).

Worst cases with the default timings (dim 30 s, sleep 120 s):

| Situation | Dims after | Sleeps after |
|---|---|---|
| Put away in a running van or next to a running machine | at most 3:30 min after it was last touched or moved | at most 5:00 min |
| In a van that turns corners (a turn of the van turns the device) | at most 3:30 min after the last such turn, so never if they come more often | at most 5:00 min after it, so never if they come more often |
| Woken by motion in a vibrating van (no touch) | 0:30 min, as without the feature | 2:00 min, as without it |
| No vibration | 0:30 min | 2:00 min |

- A wake on motion is a reboot, not activity, so it never starts the 3 min.
  A turn after the boot does. If the drill is already held still in the
  hole when the boot finishes, the screen can still dim once; a tap fixes
  it.
- The low-battery power-off is checked first, so vibration never delays it.
- An existing limit, not caused by this: in a vehicle that shakes the device
  past the 150 mg wake threshold, it wakes again right after each sleep, so
  it cycles at about 2 min awake per wake and the off timer never runs out.
  That is a bring-up check (step 14, together with the van that turns
  corners).

## What blocks deep sleep

The device dims as usual, but does not enter deep sleep on its own while:

- a firmware update (OTA) is running;
- a calibration is running (it is cancelled after `sleep_s` + 5 min of no
  activity, so this cannot last forever; a running drill can push that back
  by at most 3 min);
- a recording session is open (the training-data recorder's soft-AP is up,
  from OPEN until the session closes; a session left 15 min without a
  running take closes by itself (reason IDLE), and one whose phone is gone
  for 120 s too). It does
  not hold off the low-battery power-off;
- a paired (authenticated) BLE link has written something in the last
  10 minutes. Pairing counts as a write, so pairing keeps the device awake
  for about 10 minutes. A link that only reads or listens does not block
  sleep and is closed when the device sleeps;
- USB power (VBUS) is present.

A PWR short press or the BLE sleep command puts the device to sleep at
once, without these checks. A recording is ended first (see below).

## Deep sleep

What the firmware does when it goes to sleep (`power.c`, `control.c`):

1. Ends a recording session (`recorder_shutdown()`): a running take stops
   with reason SHUTDOWN, what was not sent yet is dropped and END is queued,
   the stream gets up to 200 ms to send it, then it ends (FIN) and the app
   gets up to 1 s to read up to it and close, then the soft-AP goes down.
   This waits until Wi-Fi is down (usually well under a second, at most
   about 5 s), and no new session opens after it until the next boot.
   Then saves a settings edit still waiting in the UI's 1 s debounce, stops
   the sensor task and shuts down BLE.
2. Sets the display brightness to 0. (The panel's sleep command is not
   sent, because the BSP hides the panel handle; a bring-up check.)
3. Sends the touch controller its sleep command (0xD105 at 0x5A).
4. Switches off unused AXP2101 rails (ALDO2-4, BLDO1/2, CPUSLDO, DLDO1/2).
   ALDO1 stays on for now. Disables and clears the PMU interrupts.
5. Arms IMU **wake-on-motion**: 150 mg threshold, accelerometer in low
   power at 21 Hz, 16-sample blanking (about 0.75 s), INT2 push-pull,
   active high.
6. Enters ESP32 deep sleep with an ext1 wake on **GPIO21** (any high, RTC
   pull-down), plus a timer of `off_min` x 60 s when `off_min` is not 0.

If wake-on-motion cannot be set up, the firmware powers off through the
AXP2101 instead.

### Waking up

Move the device. The IMU raises INT2, the ESP32 wakes, logs "Woke up by
motion" and does a **full boot**. That means:

- the view is picked again at start-up from how the board sits;
- calibrations and settings are kept;
- the **zero is lost** (it lives in RAM only);
- the phone has to reconnect. After a sleep command from the
  [app](Android-App) the app does not retry. After an automatic sleep it
  retries a few times (1, 2, 4, 8, 15 s), which a sleeping device does not
  answer, and then returns to the connect screen. Wake the device, then
  scan and tap it again.

Whether a light tap or picking up the drill wakes it, and a bump on the
bench does not, is *to be checked* on the real board (bring-up step 17).

### Off timer

If the device stays asleep for `off_min` minutes (default 60), the timer
wakes it. It then only starts the I2C bus, the PMU and the IMU, and powers
off. Nothing else starts. Set `off_min` to 0 ("Never") to stay in deep sleep
until moved.

## Power-off

Power-off (the PWR hold, the BLE command and the low-battery off) and a
reboot end a recording the same way first (`recorder_shutdown()`, as in
step 1 above). `power_off()` then turns the display off, quiets the PMU
interrupts and asks the AXP2101 to cut the power. The firmware then waits 1 s. If it is still
running after that (for example because USB keeps it powered), it falls back
to deep sleep with wake-on-motion and no timer.

What happens with USB plugged in while off is a bring-up check (step 6).

### Low battery

| Condition | Effect |
|---|---|
| Below 10 % | Red battery icon on screen; the app's Device tab shows the charge in red |
| Below 10 %, not charging, no USB | A **LOW NN%** banner on screen |
| Below 5 %, not charging, no USB | Automatic power-off (OFF) |
| Below 15 % or 8 %, no USB, while recording | No new take below 15 %; a running take stops below 8 % (reason BATTERY) |

The automatic power-off is armed 5 s after start-up, so a fuel gauge that
has not settled yet cannot switch the device off right after boot. Whether
5 s is enough is a bring-up check. The AXP2101 also cuts off in hardware at
2.9 V.

## PWR key

| Press | Effect |
|---|---|
| Short press | Deep sleep now |
| Hold 1.5 s | Clean power-off in software |
| Hold 4 s | The AXP2101 cuts the power in hardware |
| Press while OFF | Turns the device on |

- For the first 2 s after start-up the key is ignored (the log says
  "ignored: power-on press"). This keeps the press that switched the device
  on from putting it straight back to sleep or off. It still counts as
  activity.
- **The PWR key cannot wake the device from deep sleep.** Its interrupt
  only reaches the TCA9554 expander, not an ESP32 wake pin. To wake it,
  move it. Or hold the key for 4 s (hardware off) and press it again to
  turn it on.

## Charging

Plug USB-C in. The AXP2101 charges the cell at 400 mA constant current and
stops at about 25 mA and 4.2 V (see [Hardware](Hardware#battery)). On
screen:

- amber bolt: charging;
- green bolt: charge done.

USB power keeps the device out of automatic deep sleep. Charging current,
termination and cell temperature on the real cell are *to be measured*.

## To be measured

Bring-up step 21 measures the current on the battery side for:

- ACTIVE at 100 % brightness, with and without BLE connected;
- DIM at 20 %;
- deep sleep (steps 18 and 19 also compare ALDO1 on and off, and the touch
  sleep command on and off);
- power-off (should be in the µA range).

These numbers will give the battery runtime. They do not exist yet.
Bring-up step 35 adds the current while recording (soft-AP up, BLE
connected, both microphones) and the case temperature after a 20 min take.

Bring-up step 14 tunes the vibration detector: the drill held still must
read *running* in nearly every window, handling, walking and the bench must
not, and a device put away in a running vehicle must sleep within 3 min +
`sleep_s`.

## Related pages

- [Settings reference](Settings-Reference)
- [Hardware](Hardware)
- [Hardware bring-up](Hardware-Bring-Up)
- [FAQ](FAQ)
