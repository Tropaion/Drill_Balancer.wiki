# DrillBalancer wiki

DrillBalancer is a clip-on digital level for power drills. A small round
touch screen sits on the back of the drill and faces you. It shows how far
the bit is off level, off a target angle, or off vertical, so you can drill
straight holes without a spirit level.

![Wall, floor/ceiling, angle and settings screens](https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-overview.png)

*Screens rendered on a PC from the real firmware UI code (host preview), not
photos of the device.*

## Status

> **The board has not arrived yet. Nothing has run on real hardware.**
>
> - The firmware is written, builds with ESP-IDF 5.5.1 and passes its host
>   tests on a PC (20 test suites, 420 test cases). CI on GitHub Actions
>   runs them, the build and every other suite on each push.
> - The Android app is written and passes its JVM tests (unit, Robolectric
>   and Roborazzi screenshot tests). It has been tested end to end on a real
>   phone against the PC simulator.
> - The [training-data recorder](Training-Data) ran end to end against the
>   simulator: record (the app's engine in a JVM test), then auto-label,
>   review and upload in the Android emulator; the run on a real phone is
>   next.
> - Every hardware-dependent detail (axis directions, wake-on-motion,
>   current draw, charging, panel visible area, OTA speed, microphones,
>   Wi-Fi throughput) is still to be checked. See
>   [Hardware bring-up](Hardware-Bring-Up).

Numbers in this wiki come from the code and its constants. Anything that
needs the real board is marked *to be measured*.

## What it does

| Feature | Short description | Page |
|---|---|---|
| Wall mode | Elevation of the bit (above or below horizontal), plus left/right yaw after a zero | [Using the device](Using-the-Device) |
| Floor / ceiling mode | A 2D bubble for vertical holes | [Using the device](Using-the-Device) |
| Angle mode | Elevation against a target angle (default 45°) | [Using the device](Using-the-Device) |
| Tolerance colours | Green on target, amber near, white off | [Using the device](Using-the-Device) |
| Two calibrations | Six-side sensor calibration and a mount (drill axis) calibration | [Calibration](Calibration) |
| Auto dim, sleep and off | Dims, then deep sleep with wake-on-motion, then powers off | [Power and sleep](Power-and-Sleep) |
| Bluetooth LE | Live angles, settings, commands, pairing with a passkey | [BLE protocol](BLE-Protocol) |
| Firmware update over BLE | From the app or a Python client, with rollback | [Firmware update (OTA)](Firmware-Update-OTA) |
| Android app | Live view, settings, calibration, device control, firmware update, training data | [Android app](Android-App) |
| Training data | Records raw IMU and both microphones over the device's own Wi-Fi, auto-labels and reviews the takes, uploads them to your private GitHub data repo | [Training data](Training-Data) |
| PC simulator | Runs the firmware logic on Linux as a BLE device with a web panel | [Simulator](Simulator) |

## Hardware in one line

A [Waveshare ESP32-S3-Touch-AMOLED-1.75-B](Hardware) board (round 466x466
AMOLED, touch, QMI8658 IMU, AXP2101 power chip) and a 1000 mAh LiPo cell.
See [Hardware](Hardware), and read the battery
polarity warning there before you plug in a cell.

## Page index

**Overview**
- [Hardware](Hardware): parts, battery, mounting and orientation, pins.
- [Roadmap](Roadmap): milestones, status, next steps, ideas.
- [FAQ](FAQ): short answers to practical questions.

**Using**
- [Getting started](Getting-Started): toolchain, build, flash, first boot, app install.
- [Using the device](Using-the-Device): screens, gestures, modes, settings.
- [Calibration](Calibration): sensor and mount calibration, step by step.
- [Power and sleep](Power-and-Sleep): dim, sleep, wake-on-motion, power-off, charging.
- [Android app](Android-App): screens, pairing, flows, troubleshooting.
- [Training data](Training-Data): record, review and upload takes; your own private data repo; the data in Python.

**Reference**
- [Settings reference](Settings-Reference): every setting, its range and default.
- [BLE protocol](BLE-Protocol): services, packets, commands, errors, pairing.
- [Firmware update (OTA)](Firmware-Update-OTA): the update protocol, checks and rollback.
- [Architecture](Architecture): firmware tasks, data flow, angle math, app structure.

**Development**
- [Simulator](Simulator): the PC device simulator and its web panel.
- [Development and testing](Development-and-Testing): repo layout and all test suites.
- [Hardware bring-up](Hardware-Bring-Up): the first-run checklist for the real board.

## Repository

- Code: <https://github.com/Tropaion/Drill_Balancer>
- `firmware/`: ESP-IDF firmware, host tests, Python BLE client, PC simulator,
  dataset tools (`firmware/tools/dataset`, package `dbdata`).
- `app/`: Android companion app.
- `tools/ci/`, `.github/workflows/`: CI on GitHub Actions.
- `docs/images/`: device screen renders used in this wiki.
- License: Apache-2.0.
