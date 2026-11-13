# Getting started

This page takes you from a fresh clone to a flashed board and the Android
app on your phone.

> **Status:** the firmware runs on the board, built and flashed with the
> steps below. [Hardware bring-up](Hardware-Bring-Up) lists what is still to
> be checked on it.
>
> No board yet? You can try the firmware logic and the app with the
> [Simulator](Simulator).

## 1. Get the code

```sh
git clone https://github.com/Tropaion/Drill_Balancer.git
cd Drill_Balancer
```

All commands below start in the repository root unless a step says
otherwise.

## 2. Install ESP-IDF 5.5.1

The firmware needs ESP-IDF **5.5.1** (`idf >=5.5` in
`firmware/main/idf_component.yml`; the docs and scripts assume 5.5.1). The
commands in the repo expect it at `~/esp/v5.5.1/esp-idf`.

First install the host packages that Espressif lists for your OS in the
[ESP-IDF Linux/macOS setup guide](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/get-started/linux-macos-setup.html).
Then:

```sh
mkdir -p ~/esp/v5.5.1
cd ~/esp/v5.5.1
git clone -b v5.5.1 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32s3
```

`install.sh` puts the toolchain, cmake and ninja under `~/.espressif/tools`.
The [host tests](Development-and-Testing) and the [Simulator](Simulator) use
those too.

## 3. Build the firmware

The commands are bash. If your shell is fish, keep the `bash -c '...'`
wrapper as shown.

```sh
bash -c 'cd firmware && . ~/esp/v5.5.1/esp-idf/export.sh >/dev/null 2>&1 && idf.py build'
```

What happens on the first build:

- The component manager downloads the managed components into
  `firmware/managed_components/`: the Waveshare BSP 3.0.1, LVGL 9.4 and
  XPowersLib v0.3.3.
- `sdkconfig` is generated from `sdkconfig.defaults`, then
  `sdkconfig.d/*.defaults` in name order (`ble`, `board`, `main`,
  `recorder`, `ui`). The target `esp32s3` is pinned in `sdkconfig.defaults`.
- The image lands in `firmware/build/drillbalancer.bin`. A local build was
  about 1.7 MB (Wi-Fi for the training-data recorder included), in a 6 MB
  OTA slot.

If you change a defaults file later, delete `firmware/sdkconfig` and
`firmware/build/` before you build again. Defaults only apply to options
that are not yet in `sdkconfig`.

`sdkconfig`, `dependencies.lock`, `build/` and `managed_components/` are
gitignored.

## 4. Before you power the board

> **Check the battery polarity first.** LiPo plugs of the same shape come
> wired both ways, and reverse polarity destroys the AXP2101. Measure the
> cell's plug with a multimeter and compare it with the BAT+ / BAT- marking
> at the board's socket. See [Hardware](Hardware#battery).

For the very first power-up, use USB only and leave the battery out
(checklist step 2 in [Hardware bring-up](Hardware-Bring-Up)).

## 5. Flash and monitor over USB-C

Flashing and the serial console both use the board's native USB-C port
(USB Serial/JTAG). On Linux it shows up as `/dev/ttyACM0`.

```sh
bash -c 'cd firmware && . ~/esp/v5.5.1/esp-idf/export.sh >/dev/null 2>&1 && idf.py -p /dev/ttyACM0 flash monitor'
```

- If `/dev/ttyACM0` does not show up, hold **BOOT** and press **RESET**,
  then try again.
- If you get "permission denied" on the port, your user needs to be in the
  group that owns `/dev/ttyACM0` (often `dialout` or `uucp`, depending on
  the distribution).
- Leave the monitor with `Ctrl+]`.
- UART0 only goes to the expansion header. The console is on USB.

**Installing a release instead of building.** Each
[release](https://github.com/Tropaion/Drill_Balancer/releases) has the
firmware image `drillbalancer-<version>.bin`. On a board that already runs
DrillBalancer firmware, esptool (part of ESP-IDF, or `pip install esptool`)
installs it without a build:

```sh
esptool.py --chip esp32s3 -p /dev/ttyACM0 erase_region 0xf000 0x2000
esptool.py --chip esp32s3 -p /dev/ttyACM0 write_flash 0x20000 drillbalancer-0.2.1.bin
```

The first command clears otadata, so the board starts the first OTA slot
even if an update over BLE had moved it to the second. Settings and
calibrations stay. A new board needs the full `idf.py flash` once, because
the release image has no bootloader or partition table.

## 6. First boot

The boot log should contain these lines (log prefixes and other lines left
out), with no I2C errors:

```text
DrillBalancer v0.2.1
battery absent ... VBUS on ...        (the PMU line, with USB and no battery)
QMI8658 6DOF 448.4 Hz, +-4 g, +-2048 dps, profile LEVEL, FIFO stream
boot done (cold start)
```

On screen you should see the level screen (**WALL** with the bit horizontal, **LEVEL** with it vertical), the
status ring and the battery area at the bottom. Without a battery the
battery icon stays hidden.

If the display cannot start, the firmware runs on without it ("headless"):
BLE and the sensor keep working. If the IMU does not answer, the screen
shows **NO SENSOR** and the firmware retries in the background.

Next steps on a new device:

1. Run the **sensor calibration** on a flat table. See
   [Calibration](Calibration).
2. Clip the device on the drill and run the **mount calibration**.
3. Learn the gestures in [Using the device](Using-the-Device).
4. Optional: record [training data](Training-Data) with the app. It needs a
   private GitHub repository of your own for the uploads.

## 7. Install the Android app

The easy way: install `drillbalancer-<version>.apk` from the
[latest release](https://github.com/Tropaion/Drill_Balancer/releases/latest).
The app then tells you when a newer one is out. Or build it from source.

Requirements (from `app/README.md`):

- Android SDK with platform `android-37` and build-tools 36. Point the build
  at it in `app/local.properties` (`sdk.dir=/home/you/Android/Sdk`) or set
  `ANDROID_HOME`. Android Studio writes `local.properties` when it opens the
  project.
- Any JDK 17 or newer on `PATH` to start `./gradlew`. The Gradle daemon
  runs on JDK 21 and Gradle downloads one if none is installed.
- Network access for the first build.
- A phone with Android 8.0 (API 26) or newer and Bluetooth LE.

Build and install over USB:

```sh
cd app
./gradlew installDebug
```

For `installDebug`, enable *Developer options -> USB debugging* on the
phone, connect it and accept the RSA prompt. `adb devices` must list the
phone.

To build the APK only:

```sh
cd app
./gradlew assembleDebug    # app/build/outputs/apk/debug/DrillBalancer-debug.apk
```

`./gradlew assembleRelease` builds an **unsigned** release APK; a phone only
accepts it once it is signed. A debug build and a release install have
different signatures, so changing between them means an uninstall.

Then follow [Android app](Android-App) for the first connection and
pairing.

## Optional: the Python BLE client

`firmware/tools/ble/db_client.py` talks to the device from a PC (scan, pair,
stream, settings, commands, OTA). It needs Python 3.9+ and bleak:

```sh
cd firmware/tools/ble
python3 -m venv .venv && . .venv/bin/activate   # fish: . .venv/bin/activate.fish
pip install -r requirements.txt
./db_client.py scan
```

Details: [BLE protocol](BLE-Protocol) and
[Firmware update (OTA)](Firmware-Update-OTA).

## Related pages

- [Hardware](Hardware)
- [Hardware bring-up](Hardware-Bring-Up)
- [Development and testing](Development-and-Testing): host tests, UI
  preview, app tests.
- [Simulator](Simulator)
