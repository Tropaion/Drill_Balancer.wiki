# Development and testing

How the repository is laid out, how to run every test suite, how to add tests, and the conventions the code follows. For a first build and flash, start with [Getting started](Getting-Started).

> Status: all suites below run without the board. Nothing has run on real hardware yet, so passing tests say nothing about the `TODO(hw)` items; those are on [Hardware bring-up](Hardware-Bring-Up). There is no CI yet; the tests are run locally.

## Repository layout

```
Drill_Balancer/
├── LICENSE                     Apache-2.0
├── docs/images/                device screen renders for the docs
├── app/                        Android companion app (Gradle root and only module)
│   ├── build.gradle.kts
│   ├── gradle/libs.versions.toml
│   └── src/
│       ├── main/java/dev/drillbalancer/   protocol, device, ble, ui
│       └── test/
│           ├── java/dev/drillbalancer/    JVM + Robolectric tests
│           └── screenshots/               Roborazzi reference PNGs (committed)
└── firmware/                   ESP-IDF 5.5.1 project
    ├── CMakeLists.txt          PROJECT_VER, DB_COMPONENTS, sdkconfig layering
    ├── partitions.csv
    ├── sdkconfig.defaults
    ├── sdkconfig.d/            ble, board, main, ui fragments
    ├── main/                   app_main.c, sensor_task.c, control.c
    ├── components/             app_core, ble, board, imu, level, ota, power, settings, ui
    ├── test_host/              host tests (Unity, ctest) and the UI preview
    └── tools/
        ├── ble/                db_client.py: PC BLE client and its tests
        └── sim/                PC simulator (C core + BlueZ + web panel)
```

What the components do is on [Architecture](Architecture).

Generated and local files are gitignored: `firmware/build/`, `firmware/build-*/`, `firmware/build-test*/`, `firmware/managed_components/`, `firmware/sdkconfig`, `firmware/dependencies.lock`, the app's `build/`, `.gradle/`, `.kotlin/` and `local.properties`, the simulator's `.venv/`, `core/build/` and `state/`, and the UI preview output `firmware/test_host/ui_preview/out/`. `sdkconfig` is generated from `sdkconfig.defaults` and `sdkconfig.d/*.defaults` on the first build.

## Test suites at a glance

| Suite | Run from | Command | Size | Needs |
|---|---|---|---|---|
| Firmware host tests | `firmware/` | cmake + ctest, [below](#firmware-host-tests) | 13 suites, 308 cases | ESP-IDF tree (Unity, cJSON, mbedtls), cmake, ninja, gcc |
| UI preview | `firmware/` | `cmake --build build-test-all --target ui_preview_png` | 31 screens, 49 touch/flow checks | the above, plus `managed_components/lvgl__lvgl` and python3 |
| Python BLE client | `firmware/tools/ble` | `python3 -m unittest test_db_client` | 17 tests (one of them runs the codec self-check) | python3 only |
| Simulator | `firmware/tools/sim` | `.venv/bin/python -m unittest discover -s tests` | 106 tests | venv, ESP-IDF tree; `dbus-daemon` and a built `drillbalancer.bin` optional |
| Android app | `app/` | `./gradlew testDebugUnitTest` | 314 tests, incl. 56 in the screenshot test classes | Android SDK 37, JDK 17+ |

The firmware, `db_client.py`, UI preview and simulator sizes are counted from the test sources. The Android figure is from the last local test report (2026-10-26: 314 passed, 0 failed).

## Firmware host tests

The hardware-independent firmware code is tested on the PC with Unity from the ESP-IDF tree. Run from `firmware/` (bash; in fish, wrap the lines in `bash -c '...'`):

```sh
export PATH=$HOME/.espressif/tools/cmake/3.30.2/bin:$HOME/.espressif/tools/ninja/1.12.1:$PATH
cmake -S test_host -B build-test-all -G Ninja
cmake --build build-test-all
ctest --test-dir build-test-all --output-on-failure
```

- The first line puts ESP-IDF's own cmake and ninja on `PATH`. Any recent cmake and ninja work too.
- `export.sh` and `idf.py` are not needed. Unity, cJSON and mbedtls come from `IDF_PATH`, default `~/esp/v5.5.1/esp-idf`. Without it, configure stops with "Unity not found ... set IDF_PATH".
- `test_host/stubs` stands in for the few ESP-IDF headers the driver code includes (`esp_err.h`, `driver/i2c_master.h`).
- Our code builds with `-Wall -Wextra -Werror -Wdouble-promotion -Wshadow`; third-party code is built as is.

| ctest suite | Source | Code under test | Cases |
|---|---|---|---|
| `test_level_math` | `test_host/test_level_math.c` | `level/level_math.c` | 7 |
| `test_fusion` | `test_host/test_fusion.c` | `level/fusion.c` (Mahony) | 9 |
| `test_level` | `test_host/test_level.c` | `level/level.c` (modes, zero, target, mount calibration) | 36 |
| `test_accel_cal` | `test_host/test_accel_cal.c` | `level/accel_cal.c` (six-position sensor calibration) | 24 |
| `test_vibration` | `test_host/test_vibration.c` | `level/vibration.c` (running-motor detector) | 15 |
| `test_turn` | `test_host/test_turn.c` | `level/turn.c` (turn detector: handling vs. motor vibration) | 11 |
| `test_ble_codec` | `test_host/ble/test_ble_codec.c` | `ble/src/ble_codec.c` | 29 |
| `test_pmu_events` | `test_host/board/test_pmu_events.c` | `board/src/pmu_events.c` (AXP2101 register decoding) | 12 |
| `test_imu_frame` | `test_host/imu/test_imu_frame.c` | `imu/src/imu_frame.c` (QMI8658 frame decoding) | 20 |
| `test_ota_proto` | `test_host/ota/test_ota_proto.c` | `ota/src/ota_proto.c` + mbedtls SHA-256 | 38 |
| `test_power_fsm` | `test_host/power/test_power_fsm.c` | `power/src/power_fsm.c` (incl. the vibration hold) | 56 |
| `test_settings` | `test_host/settings/test_settings.c` | `settings/src/settings.c` (+ cJSON) | 20 |
| `test_ui_logic` | `test_host/ui_preview/test_ui_logic.c` | `ui/src/ui_logic.c` | 31 |
| **Total** | | | **308** |

Not host-tested (device-only glue): `settings_store.c` (NVS), `ota_update.c` (`esp_ota_*`), `ble_service.c` (NimBLE), the I2C part of `imu.c`, `pmu.cpp` (XPowersLib), `power.c`, `main/control.c` and `main/sensor_task.c`. The UI screens (`ui.c`, `ui_level.c`, `ui_settings.c`, `ui_cal.c`) are exercised by the UI preview. Much of the glue also runs in the [simulator](Simulator) through `sim_core.c`, which mirrors it with the same constants.

### UI preview

`test_host/ui_preview` compiles the real UI sources against LVGL on the host, renders every screen to a PNG, and runs touch and flow checks: tap, swipe, long press, wake taps on a dimmed screen, the settings debounce and the calibration flows.

```sh
cmake --build build-test-all --target ui_preview_png   # writes test_host/ui_preview/out/*.png
```

- The `ui_preview_png` target only exists if `firmware/managed_components/lvgl__lvgl/lvgl.h` exists. Run `idf.py build` (or `idf.py reconfigure`) once so the component manager fetches LVGL, then re-run the `cmake -S test_host ...` configure step.
- It prints `OK: 0 check failure(s)` when every check passes. It renders 31 screens and has 49 `CHECK()`s in `preview.c`.
- `rgb2png.py` converts the raw frames. It tints the area outside the visible circle (radius 233) red and dashes the safe radius 225.
- The preview renders 32-bit colour; the panel runs RGB565, so colours on the device may band slightly differently.
- The device images in `docs/images/` were made with this preview.

<p>
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-overview.png" width="720" alt="UI preview renders: wall, floor, angle and settings">
</p>

## Python BLE client

`firmware/tools/ble/db_client.py` is a PC client for the whole GATT protocol (Python 3.9+, [bleak](https://github.com/hbldh/bleak) >= 0.22). Its tests and the codec self-check need neither bleak nor Bluetooth:

```sh
cd firmware/tools/ble
python3 -m unittest test_db_client   # OTA sender against a simulated device
python3 db_client.py --dry-run        # packet codec self-check, prints "self-check passed"
```

`test_db_client` runs the OTA sender against a fake device that follows `ota_proto.h` (ACK every `ack_every` chunks and after the last, one NACK per gap, old seq ignored, a lost ACK repeated) and can drop writes and ACKs.

For live use:

```sh
python3 -m venv .venv && . .venv/bin/activate   # fish: . .venv/bin/activate.fish
pip install -r requirements.txt
./db_client.py scan
./db_client.py pair
./db_client.py stream                           # angle (10 Hz) and status
./db_client.py stream --status-only -d 30
./db_client.py get-config
./db_client.py set-config tol=0.2 near=1.5 mode=floor ble=true
./db_client.py cmd zero
./db_client.py cmd set-mode angle
./db_client.py cmd accel-cal-start              # turn the device face by face, then accel-cal-finish
./db_client.py cmd factory-reset --yes
./db_client.py ota ../../build/drillbalancer.bin
```

Global options: `-a/--address`, `-n/--name` (e.g. `DrillBalancer-1A2B`), `-t/--timeout` (default 10 s). Pairing on Linux needs a BlueZ agent; see [BLE protocol](BLE-Protocol#security-pairing-and-bonding).

## Simulator tests

```sh
cd firmware/tools/sim
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt   # once
.venv/bin/python -m unittest discover -s tests
```

| File | Tests |
|---|---|
| `test_ble.py` | 22 |
| `test_power.py` | 20 |
| `test_web.py` | 16 |
| `test_ota.py` | 12 |
| `test_commands.py` | 9 |
| `test_level.py` | 7 |
| `test_config.py` | 5 |
| `test_calibration.py` | 5 |
| `test_status.py` | 5 |
| `test_core.py` | 5 |
| **Total** | **106** |

- No Bluetooth is needed. The BLE wire test starts one private `dbus-daemon` and is skipped if that is missing.
- `FirmwareImageOtaTest` is skipped unless `firmware/build/drillbalancer.bin` exists.
- `tests/simtest.py` holds shared helpers (a temporary state directory per test, a client, an OTA runner, an image builder).
- Packets are decoded with `db_client.py`, which was written against the C structs independently of the sim.
- The C core rebuilds itself when a firmware source is newer than the library, so these tests follow firmware changes.

See [Simulator](Simulator) for running it interactively.

## Android app

Run from `app/`:

```sh
./gradlew testDebugUnitTest      # all JVM and Robolectric tests
./gradlew verifyRoborazziDebug   # screenshot tests against src/test/screenshots
./gradlew recordRoborazziDebug   # re-record the reference screenshots
./gradlew compareRoborazziDebug  # write diff images to build/outputs/roborazzi
./gradlew lintDebug
./gradlew assembleDebug          # build/outputs/apk/debug/DrillBalancer-debug.apk
```

Requirements: Android SDK platform `android-37` and build-tools 36 (`sdk.dir` in `app/local.properties`, or `ANDROID_HOME`), and any JDK 17+ on `PATH`. The Gradle daemon runs on JDK 21 and downloads one if none is installed. The Gradle wrapper is 9.7.1.

- **Everything runs on the JVM**: plain unit tests, ViewModel tests with `FakeDeviceSession` and coroutines-test virtual time, and Robolectric (SDK 37) for the Android glue and the screenshots. No phone or emulator is needed.
- **Conformance tests.** `protocol/FirmwareConformanceTest` (17 tests) parses the firmware's C headers and sources from `../firmware` and fails when a UUID, flag bit, opcode, error code, packet layout, OTA constant, image check, settings limit, default, step preset, pose label or colour in the app no longer matches. It needs the whole repository checkout.
- **Replayed vectors.** `FakeOtaDeviceTest` replays the cases of the firmware's `test_ota_proto.c`. `WireVectorsTest` holds byte-exact vectors cross-checked against `test_ble_codec.c`, `test_ota_proto.c` and the `db_client.py` self-check.
- **Never cached.** Test tasks are never taken from the build cache, and they declare the firmware sources as inputs, so a firmware-only change re-runs them.
- **Screenshots.** 55 reference PNGs in `app/src/test/screenshots/` (56 screenshot test methods; `DeviceScreenshotTest.voltageHasADecimalPointInAnyLocale` checks text only and writes no image), named `<fully qualified test class>.<method>.png`. They are rendered by Robolectric's native graphics on Linux at `w360dp-h780dp-xhdpi` (two long screens use a taller height). Re-record them on Linux after an intentional UI change and look at the changed images before committing.

## How to add tests

**A firmware host test** for an existing pure-C module: add a `static void test_...(void)` function and a `RUN_TEST(test_...)` line in the matching `test_*.c`.

**A new host-tested module:**

1. Keep the logic in a pure-C file without ESP-IDF calls (the pattern is `ota_proto.c` next to `ota_update.c`, `power_fsm.c` next to `power.c`, `ble_codec.c` next to `ble_service.c`).
2. Create `firmware/test_host/<name>/CMakeLists.txt`. Every subdirectory with a `CMakeLists.txt` is picked up automatically. Follow `test_host/power/CMakeLists.txt`:

   ```cmake
   add_library(power_fsm_host STATIC ${COMPONENTS_DIR}/power/src/power_fsm.c)
   target_include_directories(power_fsm_host PUBLIC ${COMPONENTS_DIR}/power/include)
   target_compile_options(power_fsm_host PRIVATE ${STRICT_WARNINGS})

   add_executable(test_power_fsm test_power_fsm.c)
   target_compile_options(test_power_fsm PRIVATE -Wall -Wextra -Werror)
   target_link_libraries(test_power_fsm PRIVATE power_fsm_host unity)
   add_test(NAME test_power_fsm COMMAND test_power_fsm)
   ```
3. If the simulator should run it too, add the source to `firmware/tools/sim/core/CMakeLists.txt`.

**A UI change:** run the UI preview and look at the PNGs; the preview's checks cover the touch rules.

**A protocol change** (BLE, OTA, settings): change the firmware header first, then the app's `protocol` package, then `db_client.py` and the simulator if they are affected. Run the host tests, `./gradlew testDebugUnitTest` (the conformance test catches mismatches), the `db_client` tests and the simulator tests.

**An app screen:** copy an existing `ui/*/…ScreenshotTest.kt` and keep the `Themed` wrapper from `ui/Fixtures.kt`. It forces a redraw after the first frame; without it Robolectric captures screens with no animation as blank. Then run `./gradlew recordRoborazziDebug`.

## Conventions visible in the code

**Firmware**

- C11, with C++ only where XPowersLib needs it (`pmu.cpp`).
- Headers use `#pragma once` and start with a comment that states the contract.
- Function names carry their module prefix: `level_*`, `fusion_*`, `settings_*`, `ota_proto_*`, `ble_codec_*`, `pmu_*`, `imu_*`, `power_fsm_*`, `app_*`.
- Constants are `#define`s with their unit in the name: `_MS`, `_S`, `_DEG`, `_PCT`, `_G`, `_RAD_S`, `_MG`.
- Hardware-independent logic is split from the ESP glue so it can be host-tested and run in the simulator.
- Single-precision floats throughout (`-Wdouble-promotion` catches accidental double math), and `-Wshadow` is on.
- **`TODO(hw)`** marks every assumption that can only be checked on the board. There are 29; each maps to a step of the bring-up checklist. Grep for them: `grep -rn "TODO(hw)" firmware/components firmware/main`.
- The firmware headers are the source of truth for the protocol (`ble_protocol.h`, `ota_proto.h`, `settings.h`).
- UI and BLE never touch hardware; they post commands (see [Architecture](Architecture#rules-between-tasks)).

**App**

- The `protocol` package has no Android dependencies.
- Manual dependency injection; one `BleDeviceSession` per process.
- Fakes (`FakeDeviceSession`, `FakeOtaDevice`) live only in the test sources.

**Repository**

- Commit subjects are short and imperative: "Add Android companion app", "Resend a lost OTA ACK when the client retransmits".
- Shell commands in the READMEs are bash. In fish, wrap them in `bash -c '...'`.

## Firmware build variants

Build only some components (plus `main` and their dependencies) into a separate build directory:

```sh
DB_COMPONENTS="board;imu" idf.py -B build-x -D SDKCONFIG=build-x/sdkconfig build
```

After changing `sdkconfig.defaults` or a file in `sdkconfig.d/`, delete `firmware/sdkconfig` and `firmware/build/` before building again: defaults only apply to options that are not yet in `sdkconfig`.

## Continuous integration

There is none yet. Ideas for it are on the [Roadmap](Roadmap). A CI job would have to provide an ESP-IDF tree (Unity, cJSON and mbedtls for the host tests and the simulator), the managed components for the UI preview, and a Linux runner for the Roborazzi screenshots.

## Related pages

- [Getting started](Getting-Started): toolchain, build, flash
- [Architecture](Architecture): what the code does
- [Simulator](Simulator): running the firmware logic on a PC
- [Hardware bring-up](Hardware-Bring-Up): what the tests cannot cover
- [Roadmap](Roadmap)
