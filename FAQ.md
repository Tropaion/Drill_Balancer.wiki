# FAQ

Short answers. Each one links to the page with the details. Answers only
say what the code does; where something needs the real board, it says so.

## Status

**Can I use it on a drill today?**
Not yet in a proven way. The firmware runs on the board and the app works
with it, but accuracy against a spirit level and battery life are not
measured yet (see [hardware bring-up](Hardware-Bring-Up)).

**Is there a ready-made APK or firmware binary?**
No. Build both from source: [Getting started](Getting-Started). The release
APK build is unsigned; there is no signing config and no release channel
yet.

**Does it work on another board?**
The firmware targets the Waveshare ESP32-S3-Touch-AMOLED-1.75-B through its
BSP and uses that board's IMU, PMU, touch and pin-out. Other boards are not
supported. See [Hardware](Hardware).

## Accuracy

**How accurate is it?**
*To be measured.* The targets are an error of at most 0.2° against a
spirit level after a mount calibration, and a reading that stays within
±0.3° while the motor runs at full speed. Neither has been measured yet.
The screen shows tenths of a degree.

**What do I have to do for good readings?**
Run the sensor calibration, then the mount calibration. Without them the
firmware assumes an ideal sensor and a drill axis exactly along -Z of the
board. See [Calibration](Calibration).

**Does it work while the motor runs?**
It is designed to. The IMU has an on-chip low-pass filter, and the fusion
filter trusts the accelerometer less the further its reading is from 1 g
(no correction at all at 0.25 g off). How steady the reading is on a
running drill, and whether the filter needs tuning, is a bring-up item.

**Why does left/right (yaw) drift?**
The IMU has an accelerometer and a gyroscope but no compass. Yaw comes from
the gyroscope only, relative to your zero, so it drifts over time. After 60
s (setting *Yaw drift warning after*, 10..600 s) the device shows "re-zero"
next to the yaw. See [Using the device](Using-the-Device#wall-horizontal-holes).

**Why is there no yaw?**
Yaw only shows after a zero, and only while the bit is within 60° of
horizontal. It also needs a new zero after the sensor restarted.

**Why did my zero disappear?**
The zero is kept in memory only. It is cleared by a reboot or a wake from
deep sleep, by a new
calibration, by *Clear zero* and by a factory reset. A trip to the bubble view
does not clear it. See [Using the device](Using-the-Device#zero).

**Which view for a ceiling hole?**
The device picks it: with the bit within 35° of vertical, up or down, it
shows the bubble (title LEVEL), which moves towards the higher side for both.

## Power and battery

**How long does the battery last?**
*To be measured.* The current in each state (active, dim, deep sleep, off)
has not been measured yet, so there is no runtime figure. See
[Power and sleep](Power-and-Sleep#to-be-measured).

**Does it wake up when I pick up the drill?**
That is the design: in deep sleep the IMU watches for motion (150 mg
threshold) and wakes the ESP32 on GPIO21. Whether picking up the drill
wakes it reliably, and a bump on the bench does not, is still to be tested
and tuned on the real board.

**Why doesn't the PWR key wake it from sleep?**
On this board the PMU's interrupt line only reaches the I/O expander, not a
pin that can wake the ESP32. Move the device to wake it. Or hold PWR for 4 s
(hardware off) and press it again. See
[Power and sleep](Power-and-Sleep#pwr-key).

**Why does it not go to sleep?**
Deep sleep is blocked while USB power is present, during a firmware update
or a calibration, while a training-data recording session is open (the red
REC pill), and for 10 minutes after a paired phone wrote something (pairing
counts). The screen still dims. See
[Power and sleep](Power-and-Sleep#what-blocks-deep-sleep).

**Why did the screen dim while I was drilling?**
A running drill counts as activity, but only for 3 minutes after you last
touched or moved the device; moving the drill (to the next hole, or while
the motor runs) or a tap starts the 3 minutes again. So a very long hole
held still can dim. Right after the device woke from sleep, if it is
already held still in the hole when it has booted, it can also dim once; a
tap fixes it. The vibration threshold is still to be tuned on
the board, so a very smooth drill may not be detected yet. Raise *Dim
after* (5..600 s) if it dims too early. See
[Power and sleep](Power-and-Sleep#vibration-while-drilling).

**Will vibration in my van keep it awake?**
Not by itself. Vibration only counts for 3 minutes after the last touch or
movement, so a device put away in a running van dims at most 3:30 min and
sleeps at most 5 min after you last handled it (with the default timings).
The van turning a corner turns the device too, which counts as moving it,
so on a drive with many turns it can stay awake; hold the PWR key 1.5 s to
switch it off for the drive. Strong
shaking can still wake it from sleep by motion; a wake by motion alone is
not activity, so it dims after 30 s and sleeps after 2 min again.

**Does it switch itself off?**
Yes. After 60 minutes in deep sleep (setting *Power off after sleep*, 0 =
never) it powers off, and below 5 % battery (not charging, no USB) it powers
off at once. Turn it on again with the PWR key.

**What is the charge current?**
The firmware sets 400 mA constant current, 25 mA termination and 4.2 V for
the 1000 mAh cell. The real charging behaviour is still to be checked. See
[Hardware](Hardware#battery).

## Phone and Bluetooth

**Is there an iPhone app?**
No. There is only the [Android app](Android-App). The BLE protocol is fully
documented in [BLE protocol](BLE-Protocol), so another client could be
written. On a PC you can use `firmware/tools/ble/db_client.py`.

**Do I need the app?**
No. Everything for daily use is on the device: the views, zero, the main
settings and both calibrations. Two settings are app-only (or
`db_client.py`): *Dimmed brightness* and *Yaw drift warning after*.
Firmware updates over the air also need the app or `db_client.py`; the
alternative is USB. Recording [training data](Training-Data) needs the
app.

**Why does the app ask me to pair?**
Reading is open, but every change (settings, zero, calibration,
commands, firmware update) needs a link paired with the 6-digit passkey
shown on the device. See [Android app](Android-App#pairing).

**Can two phones connect at once?**
No. The device allows one connection at a time. More than one phone can be
paired with it. When the bond store is full, a new passkey pairing replaces
the oldest bond.

**After a factory reset my phone cannot connect properly.**
The device has forgotten every phone. Remove `DrillBalancer-XXXX` in the
phone's Bluetooth settings and pair again. The app shows these steps.

**I switched Bluetooth off on the device. How do I get it back?**
On the device: Settings -> Bluetooth switch. The app cannot reach a device
with Bluetooth off.

## Training data

**What is the training data for?**
For a model that will recognise, on the device, what the drill is doing
(motor on, contact, breakthrough, ...), the material, the tool and problems
such as a stuck bit. The app records raw motion and sound with labels for
it. The model itself is not written yet. See [Training data](Training-Data).

**Where do my recordings go? Are they public?**
They stay on the phone until you set up your own **private** GitHub data
repo and a token in the app's *Upload settings*; then each reviewed
recording is uploaded there. Nothing goes to the project. Keep the repo
private: the audio can contain voices. *Mute audio while the motor is off*
silences the sound outside the motor's runs before the upload. See
[Training data](Training-Data#privacy).

**Why does the device ignore my touches?**
A take is being recorded (the pill reads "REC mm:ss"). Each touch is
written into the recording instead of zeroing. Hold
the REC pill for 2 s to stop the take on the device. See
[Using the device](Using-the-Device#recording-training-data).

**Why can I not calibrate or update the firmware?**
A recording session is open: OTA, a calibration and a recording session
exclude each other (a calibration on the device says "Not now: a recording
session is open."). Finish the session in the app.

**Does the recorder work with an iPhone or a PC?**
Not with an iPhone. On a PC, `db_client.py rec` can open a session, start
and stop takes and save the stream (`pull`) as a `.dbrec` file; `dbdata.dbrec`
turns it into a recording. See [BLE protocol](BLE-Protocol#recorder).

## Updates

**How do I update the firmware?**
Over USB with `idf.py flash` or with a release image and esptool
([Getting started](Getting-Started)), or over BLE from the app or
`db_client.py` ([Firmware update (OTA)](Firmware-Update-OTA)). Firmware 0.1.0
and 0.2.0 can't take an update over BLE: install 0.2.1 or later over USB
once.

**What if an update goes wrong?**
The image is checked (size, SHA-256, project name) before it is made
bootable. After the reboot the new firmware must pass a self-test (display,
IMU and PMU) or the bootloader goes back to the old image. A cancelled or
broken transfer keeps the current firmware. The rollback path has not been
tested on a real board yet.

## Development

**Can I try it without the board?**
Yes, with the PC [Simulator](Simulator): it runs the firmware's own logic on
Linux, appears to the app as a real `DrillBalancer-XXXX`, and has a web
panel with a copy of the screen. There is also a UI preview that renders the
device screens to PNG. See [Development and testing](Development-and-Testing).

**How fast does it update?**
The IMU samples at 448.4 Hz. The sensor task publishes a reading every 20 ms
(50 Hz), the UI takes a new reading about 15 times a second (every 66 ms),
and BLE sends angles at 10 Hz. A training-data recording keeps the raw IMU
samples as the chip delivers them (448.4 Hz, no low-pass, gaps left as
gaps) and the microphones at 16 kHz.
