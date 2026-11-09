# Development and testing

How the repository is laid out, how to run every test suite, how to add tests, and the conventions the code follows. For a first build and flash, start with [Getting started](Getting-Started).

> Status: all suites below run without the board, locally and in [CI](#continuous-integration) on every push. Passing tests say nothing about the `TODO(hw)` items; they need the board ([Hardware bring-up](Hardware-Bring-Up)).

## Repository layout

```
Drill_Balancer/
├── LICENSE                     Apache-2.0
├── README.md
├── .github/                    CI workflow (workflows/ci.yml) and the ESP-IDF subset action
├── tools/ci/                   CI job scripts; each runs the same way on a PC
├── docs/images/                device screen renders for the docs
├── app/                        Android companion app (Gradle root and only module)
│   ├── build.gradle.kts
│   ├── gradle/libs.versions.toml
│   └── src/
│       ├── main/java/dev/drillbalancer/   protocol, device, ble, recorder, upload, ui
│       └── test/
│           ├── java/dev/drillbalancer/    JVM + Robolectric tests
│           └── screenshots/               Roborazzi reference PNGs (committed)
└── firmware/                   ESP-IDF 5.5.1 project
    ├── CMakeLists.txt          PROJECT_VER, DB_COMPONENTS, sdkconfig layering
    ├── dependencies.lock       component versions (committed; CI checks it)
    ├── partitions.csv
    ├── sdkconfig.defaults
    ├── sdkconfig.d/            ble, board, main, recorder, ui fragments
    ├── main/                   app_main.c, sensor_task.c, control.c
    ├── components/             app_core, ble, board, imu, level, ota, power, recorder, settings, ui
    ├── test_host/              host tests (Unity, ctest) and the UI preview
    └── tools/
        ├── ble/                db_client.py: PC BLE client and its tests
        ├── sim/                PC simulator (C core + BlueZ + stream server + web panel)
        └── dataset/            dbdata: the training-data contract, validator, loader,
                                auto-detector, synthetic takes; the data repo's template
```

What the components do is on [Architecture](Architecture).

Generated and local files are gitignored: `firmware/build/`, `firmware/build-*/` (also the CI scripts' `build-ci*` folders), `firmware/build-test*/`, `firmware/managed_components/`, `firmware/sdkconfig`, the app's `build/`, `.gradle/`, `.kotlin/` and `local.properties`, the simulator's `.venv/`, `core/build/` and `state/`, the dataset tools' `.venv/`, `__pycache__/`, and the UI preview output `firmware/test_host/ui_preview/out/`. `firmware/dependencies.lock` is committed, so every build resolves the same component versions. `sdkconfig` is generated from `sdkconfig.defaults` and `sdkconfig.d/*.defaults` on the first build.

## Test suites at a glance

| Suite | Run from | Command | Size | Needs |
|---|---|---|---|---|
| Firmware host tests | `firmware/` | cmake + ctest, [below](#firmware-host-tests) | 20 suites, 420 cases | ESP-IDF tree (Unity, cJSON, mbedtls), cmake, ninja, gcc |
| UI preview | `firmware/` | `cmake --build build-test-all --target ui_preview_png` | 35 screens, 70 touch/flow checks | the above, plus `managed_components/lvgl__lvgl` and python3 |
| Python BLE client | `firmware/tools/ble` | `python3 db_client.py --dry-run` and `python3 -m unittest test_db_client` | codec self-check, 20 tests | python3 only |
| Simulator | `firmware/tools/sim` | `.venv/bin/python -m unittest discover -s tests` | 158 tests | venv, ESP-IDF tree; `dbus-daemon`, `node`, the dataset tools' venv and a built `drillbalancer.bin` optional |
| Dataset tools | `firmware/tools/dataset` | `.venv/bin/python -m unittest discover -s tests`, plus the fixture checks | 206 tests | venv (numpy, pandas, soundfile, jsonschema); the simulator's C core for the synthetic takes |
| CI scripts | repository root | `tools/ci/test_ci.sh` | 28 checks | bash, git, python3 |
| Android app | `app/` | `./gradlew testDebugUnitTest` | 685 tests (6 of them opt-in, skipped by default), incl. 93 in the screenshot test classes | Android SDK 37, JDK 17+ |

All figures are from local runs on 2026-10-27 at commit `e60e7b5`, every suite passing: ctest and the Unity summaries, the preview's `OK: 0 check failure(s)` run, `Ran N tests` of each Python suite, `28 passed, 0 failed` of `test_ci.sh`, and the app's JUnit XML (685 tests, 0 failures, 6 skipped).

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
- Without a full ESP-IDF install, `tools/ci/idf_subset.sh DEST` fetches just Unity, cJSON and mbedtls; then `export IDF_PATH=DEST` and use the cmake/ctest commands above. `tools/ci/firmware_host.sh` runs the whole suite and the UI preview the way CI does, but needs a full ESP-IDF (it sources `export.sh` and may run `idf.py reconfigure`).

| ctest suite | Source | Code under test | Cases |
|---|---|---|---|
| `test_level_math` | `test_host/test_level_math.c` | `level/level_math.c` | 7 |
| `test_fusion` | `test_host/test_fusion.c` | `level/fusion.c` (Mahony) | 9 |
| `test_level` | `test_host/test_level.c` | `level/level.c` (modes, zero, target, mount calibration) | 37 |
| `test_accel_cal` | `test_host/test_accel_cal.c` | `level/accel_cal.c` (six-position sensor calibration) | 24 |
| `test_vibration` | `test_host/test_vibration.c` | `level/vibration.c` (running-motor detector) | 15 |
| `test_turn` | `test_host/test_turn.c` | `level/turn.c` (turn detector: handling vs. motor vibration) | 11 |
| `test_lpf` | `test_host/test_lpf.c` | `level/lpf.c` (the software LPF under the RAW profiles) | 9 |
| `test_ble_codec` | `test_host/ble/test_ble_codec.c` | `ble/src/ble_codec.c` (also rec_ctrl, rec_state, LEVEL records) | 43 |
| `test_pmu_events` | `test_host/board/test_pmu_events.c` | `board/src/pmu_events.c` (AXP2101 register decoding) | 12 |
| `test_imu_frame` | `test_host/imu/test_imu_frame.c` | `imu/src/imu_frame.c` (QMI8658 frame decoding, profiles, gap plan, raw runs) | 35 |
| `test_ota_proto` | `test_host/ota/test_ota_proto.c` | `ota/src/ota_proto.c` + mbedtls SHA-256 | 38 |
| `test_power_fsm` | `test_host/power/test_power_fsm.c` | `power/src/power_fsm.c` (incl. the vibration hold and the recording block) | 58 |
| `test_rec_stream` | `test_host/recorder/test_rec_stream.c` | `recorder/src/rec_stream.c` (record encoding, CRC) | 11 |
| `test_rec_ring` | `test_host/recorder/test_rec_ring.c` | `recorder/src/rec_ring.c` (ring of whole records) | 13 |
| `test_rec_fsm` | `test_host/recorder/test_rec_fsm.c` | `recorder/src/rec_fsm.c` (sessions, takes, faults) | 28 |
| `test_rec_ts` | `test_host/recorder/test_rec_ts.c` | `recorder/src/rec_ts.c` (TIMESTAMP extension, rates) | 6 |
| `test_rec_golden` | `test_host/recorder/test_rec_golden.c` | the golden stream `vectors/golden_stream.bin`, which the app and `dbdata.dbrec` decode | 3 |
| `test_rec_util` | `test_host/recorder/test_rec_util.c` | `recorder/src/rec_util.c` (AP credentials, HELLO, audio channels, the IMU tap) | 7 |
| `test_settings` | `test_host/settings/test_settings.c` | `settings/src/settings.c` (+ cJSON) | 21 |
| `test_ui_logic` | `test_host/ui_preview/test_ui_logic.c` | `ui/src/ui_logic.c` | 33 |
| **Total** | | | **420** |

Not host-tested (device-only glue): `settings_store.c` (NVS), `ota_update.c` (`esp_ota_*`), `ble_service.c` (NimBLE), the I2C part of `imu.c`, `pmu.cpp` (XPowersLib), `power.c`, `recorder.c`, `rec_wifi.c` (soft-AP, TCP), `rec_audio.c` (I2S, ES7210), `main/control.c` and `main/sensor_task.c`. The UI screens (`ui.c`, `ui_level.c`, `ui_settings.c`, `ui_cal.c`) are exercised by the UI preview. Much of the glue also runs in the [simulator](Simulator) through `sim_core.c`, which mirrors it with the same constants.

### UI preview

`test_host/ui_preview` compiles the real UI sources against LVGL on the host, renders every screen to a PNG, and runs touch and flow checks: tap, swipe, long press, wake taps on a dimmed screen, the settings debounce, the calibration flows, the REC pill (touches during a take, the 2 s hold that stops it) and the calibration refused while a session has the device.

```sh
cmake --build build-test-all --target ui_preview_png   # writes test_host/ui_preview/out/*.png
```

- The `ui_preview_png` target only exists if `firmware/managed_components/lvgl__lvgl/lvgl.h` exists. Run `idf.py build` (or `idf.py reconfigure`) once so the component manager fetches LVGL, then re-run the `cmake -S test_host ...` configure step.
- It prints `OK: 0 check failure(s)` when every check passes. It renders 35 screens and has 70 `CHECK()`s in `preview.c`.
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

`test_db_client` (20 tests) runs the OTA sender against a fake device that follows `ota_proto.h` (ACK every `ack_every` chunks and after the last, one NACK per gap, old seq ignored, a lost ACK repeated) and can drop writes and ACKs. It also checks the codecs (the self-check, rec_ctrl encoding and decoding, MARK texts) and that an interrupted `rec pull` keeps what it scanned. The self-check compares the packet formats with the C headers, `rec_stream.h` included.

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
./db_client.py rec open                         # the recorder: open, start, stop, mark, state, close
./db_client.py rec pull --start --duration 20 -o take.dbrec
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
| `test_recorder.py` | 48 |
| `test_ble.py` | 23 |
| `test_power.py` | 20 |
| `test_web.py` | 19 |
| `test_ota.py` | 12 |
| `test_commands.py` | 9 |
| `test_level.py` | 7 |
| `test_config.py` | 5 |
| `test_calibration.py` | 5 |
| `test_status.py` | 5 |
| `test_core.py` | 5 |
| **Total** | **158** |

- No Bluetooth is needed, and no network setting changes: the recorder's stream server runs on loopback TCP. The BLE wire test starts one private `dbus-daemon` and is skipped if that is missing; the touch rules test needs `node`.
- The six tests that send the real firmware image (the four of `FirmwareImageOtaTest` and two in `test_ble.py`) are skipped unless `firmware/build/drillbalancer.bin` exists. CI runs them in a job of their own (`tools/ci/simulator_ota.sh`), which fails if one of them skips.
- One recorder test exports a take with the dataset tools' venv (`firmware/tools/dataset/.venv`, through `tests/dataset_probe.py`) and is skipped without it.
- `tests/simtest.py` holds shared helpers (a temporary state directory per test, a client, an OTA runner, an image builder).
- Packets are decoded with `db_client.py`, which was written against the C structs independently of the sim.
- The C core rebuilds itself when a firmware source is newer than the library, so these tests follow firmware changes.

See [Simulator](Simulator) for running it interactively.

## Dataset tools

`firmware/tools/dataset` holds `dbdata`, the training-data contract and its Python tools (Python 3.10 or newer; what they do is on [Training data](Training-Data)):

```sh
cd firmware/tools/dataset
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt   # once
.venv/bin/python -m unittest discover -s tests
.venv/bin/python -m dbdata.autodetect --check-fixtures    # the auto-detector's fixtures
.venv/bin/python fixtures/finalize/make_fixtures.py --check   # what the app's finalizer must reproduce
.venv/bin/python fixtures/labels/make_fixtures.py --check     # what the app's label port must reproduce
.venv/bin/python bootstrap_repo.py --check-pin             # the data repo Action's pinned validator
```

| File | Tests |
|---|---|
| `test_dbrec.py` | 44 |
| `test_validate.py` | 35 |
| `test_autodetect.py` | 32 |
| `test_labels.py` | 22 |
| `test_index.py` | 20 |
| `test_windows.py` | 18 |
| `test_io.py` | 10 |
| `test_synth.py` | 10 |
| `test_bootstrap.py` | 8 |
| `test_dataset.py` | 7 |
| **Total** | **206** |

- The synthetic takes (`dbdata.synth`) run the simulator's C core in process, so it must build (cmake, a C compiler, the ESP-IDF tree, as for the simulator). The tests that need it are skipped without it; the CI job fails first when the core cannot load.
- Some tests need `git` (and `bash`) and are skipped without them.
- `dbdata.dbrec` decodes the firmware's golden stream (`test_host/recorder/vectors/golden_stream.bin`) and checks itself against `rec_stream.h`; the app's `StreamVectorsTest` checks the same values.
- `bootstrap_repo.py --check-pin` exits 1 when the files of `dbdata` that the data repo's Action runs differ from the `dataset-v1` tag (it needs that tag in the checkout). The tag is moved after a contract change lands, so CI only warns about it.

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
- **Conformance tests.** `protocol/FirmwareConformanceTest` (18 tests) parses the firmware's C headers and sources from `../firmware` and fails when a UUID, flag bit, opcode, error code, packet layout, OTA constant, image check, settings limit, default, step preset, pose label or colour in the app no longer matches. `recorder/stream/RecStreamConformanceTest` (5 tests) does the same for the stream format in `rec_stream.h`. They need the whole repository checkout.
- **Replayed vectors.** `FakeOtaDeviceTest` replays the cases of the firmware's `test_ota_proto.c`. `WireVectorsTest` holds byte-exact vectors cross-checked against `test_ble_codec.c`, `test_ota_proto.c` and the `db_client.py` self-check. `StreamVectorsTest` decodes the firmware's golden stream field by field, with the values `dbdata.dbrec` checks. The finalizer, the auto-detector and the labels are checked against the dataset tools' fixtures in `firmware/tools/dataset/fixtures`.
- **Never cached.** Test tasks are never taken from the build cache, and they declare the firmware sources, the golden stream, the dataset contract and the fixtures as inputs, so a change there alone re-runs them.
- **Screenshots.** 92 reference PNGs in `app/src/test/screenshots/` (93 screenshot test methods; `DeviceScreenshotTest.voltageHasADecimalPointInAnyLocale` checks text only and writes no image), named `<fully qualified test class>.<method>.png`. They are rendered by Robolectric's native graphics on Linux at `w360dp-h780dp-xhdpi` (five long screens use a taller height). Re-record them on Linux after an intentional UI change and look at the changed images before committing.

### Opt-in tests

Six tests are skipped unless an environment variable names what they need. Gradle cannot see a running simulator or a plan file's content, so run them with `--rerun`:

| Test | Set | What it does |
|---|---|---|
| `recorder/SimulatorEndToEndTest.recordsATakeFromTheSimulator` | `DB_SIM_URL` (the simulator's panel); optional `DB_SIM_OUT` | Records one take from a running simulator through `RecordingController`, `LanLink` and the journal (the panel's API stands in for rec_ctrl and rec_state) and checks that the journal decodes without loss. `DB_SIM_OUT` keeps it as a `.dbrec` |
| `recorder/SimulatorEndToEndTest.recordsTheScenarioTakes` | `DB_SIM_URL`, `DB_SIM_SCENARIOS` (the path of a JSON file listing the takes); optional `DB_SIM_STORE_OUT`, `DB_SIM_TRUTH_OUT`, `DB_SIM_FINALIZE_OUT` | One session per planned take, with its setup, panel commands at given take times (e.g. a `scenario`) and its end (STOP, the device's own END, or a dropped client). Writes the store folders, the ground truth, and a finalized and auto-labelled copy in the data repo's layout |
| `recorder/export/FinalizerCrossCheckTest.recordingsForTheValidator` | `DB_FINALIZE_OUT` | Writes the finalized fixture takes in the data repo's layout, for `dbdata.validate` |
| `ui/training/review/ReviewValidatorExportTest` | `DB_REVIEW_OUT` | Runs finalize, auto-label and a scripted review on the fixture takes and writes the saved recordings, for `dbdata.validate` |
| `recorder/export/MuteValidatorExportTest` | `DB_MUTE_OUT` | Writes reviewed and muted recordings ("mute audio while the motor is off"), for `dbdata.validate` and `dbdata.windows` |
| `upload/GitHubLiveTest` | `DB_GITHUB_TOKEN`, `DB_GITHUB_LIVE_BRANCH` | Uploads a small take to a new branch of the private data repo named in the test (two commits, then an upload that must make none), compares the blob SHAs with the phone's files and deletes the branch. It refuses `main`, the default branch and an existing branch |

An end-to-end run against the simulator, from one terminal to the next:

```sh
cd firmware/tools/sim && ./run.sh --no-ble --rec-host 127.0.0.1
cd app && DB_SIM_URL=http://127.0.0.1:8765 DB_SIM_OUT=/tmp/e2e \
  ./gradlew testDebugUnitTest --tests '*SimulatorEndToEndTest' --rerun
```

The folders that `DB_SIM_FINALIZE_OUT`, `DB_FINALIZE_OUT`, `DB_REVIEW_OUT` and `DB_MUTE_OUT` write are checked with `.venv/bin/python -m dbdata.validate DIR` in `firmware/tools/dataset`. A `.dbrec` from `DB_SIM_OUT` is first turned into a recording with `python -m dbdata.dbrec export FILE ROOT --recording-id ID --session-id SID`. `DB_GITHUB_TOKEN` is never a Gradle input: it is read from the environment when the tests start, so it stays out of Gradle's task history, the configuration cache and the reports, and the test prints no message with it. The repository is hard-coded in the test, so it needs a token with access to that repository; how to set up your own private data repo and its fine-grained token is on [Training data](Training-Data#one-time-setup-your-own-data-repo).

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

**A stream format change** (`rec_stream.h`): the same order, then the app's `recorder/stream` decoder and `dbdata.dbrec`. `test_rec_golden` fails until the golden vector is rewritten on purpose (`REC_GOLDEN_UPDATE=1`); then run the dataset tests (their `dbrec` self-check and golden decode) and the app's `RecStreamConformanceTest` and `StreamVectorsTest`.

**A dataset contract change** (`firmware/tools/dataset/dbdata/contract`, the auto-detector, the finalizer's output): regenerate the fixtures the app checks against (`--update-fixtures`, `make_fixtures.py`), run the dataset tests and the app tests, then move the `dataset-v1` tag so the data repo's Action validates with the new `dbdata` (`bootstrap_repo.py --check-pin` says when it is due; see [Training data](Training-Data)).

**An app screen:** copy an existing `ui/*/…ScreenshotTest.kt` and keep the `Themed` wrapper from `ui/Fixtures.kt`. It forces a redraw after the first frame; without it Robolectric captures screens with no animation as blank. Then run `./gradlew recordRoborazziDebug`.

## Conventions visible in the code

**Firmware**

- C11, with C++ only where XPowersLib needs it (`pmu.cpp`).
- Headers use `#pragma once` and start with a comment that states the contract.
- Function names carry their module prefix: `level_*`, `fusion_*`, `lpf_*`, `settings_*`, `ota_proto_*`, `ble_codec_*`, `pmu_*`, `imu_*`, `power_fsm_*`, `rec_*`, `recorder_*`, `app_*`.
- Constants are `#define`s with their unit in the name: `_MS`, `_S`, `_DEG`, `_PCT`, `_G`, `_RAD_S`, `_MG`.
- Hardware-independent logic is split from the ESP glue so it can be host-tested and run in the simulator.
- Single-precision floats throughout (`-Wdouble-promotion` catches accidental double math), and `-Wshadow` is on.
- **`TODO(hw)`** marks every assumption that can only be checked on the board. There are 46; each maps to a step of the bring-up checklist. Grep for them: `grep -rn "TODO(hw)" firmware/components firmware/main`.
- The firmware headers are the source of truth for the protocol (`ble_protocol.h`, `ota_proto.h`, `settings.h`, and `rec_stream.h` for the recorder's stream). The dataset files are defined by `firmware/tools/dataset/dbdata/contract`.
- UI and BLE never touch hardware; they post commands (see [Architecture](Architecture#rules-between-tasks)).

**App**

- The `protocol` package has no Android dependencies.
- Manual dependency injection; one `BleDeviceSession` per process.
- Fakes (`FakeDeviceSession`, `FakeOtaDevice`) live only in the test sources.
- The recorder and the upload queue live at app scope (`DrillBalancerApp`), not in a screen's ViewModel, so a take outlives its screens and a BLE drop.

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

GitHub Actions, `.github/workflows/ci.yml`. Every push to any branch runs it, and it can be started by hand (`workflow_dispatch`). There is no `pull_request` trigger, so a pull request from a fork gets no CI; one from a branch of the repository shows that push's checks. A new push to a branch cancels the branch's older run; every run on `main` is kept.

Each job runs one script from `tools/ci`, and each script runs the same way on a PC (bash, from anywhere in the checkout):

| Job | Script | What it runs | Environment |
|---|---|---|---|
| Firmware host tests | `firmware_host.sh` | the host tests (ctest) and the UI preview, which must write PNGs | `espressif/idf:v5.5.1` container |
| Firmware build (ESP-IDF v5.5.1) | `firmware_build.sh` | `idf.py build` from the defaults alone, in `firmware/build-ci` with its own `sdkconfig`; the size check and the lock check | `espressif/idf:v5.5.1` container |
| Simulator tests | `simulator.sh` | the simulator suite (without the firmware image; the dataset tools' venv is set up for the recorder test) | Python 3.12, the ESP-IDF subset |
| Simulator OTA of the built image | `simulator_ota.sh` | the six image tests, with the image of this run's firmware build; fails if one of them skips | after the firmware build |
| Dataset tools | `dataset.sh` | the dataset tests, the fixture checks and `bootstrap_repo.py --check-pin` | Python 3.12, the ESP-IDF subset, full git history (for the tag) |
| CI script self-tests | `test_ci.sh` | the CI scripts against stand-ins for `idf.py`, cmake, ctest and pip | |
| BLE client self-checks | `db_client.sh` | `db_client.py --dry-run` and `test_db_client`, without bleak installed | Python 3.12 |
| Android app | `app.sh` | `./gradlew --continue testDebugUnitTest lintDebug verifyRoborazziDebug` | JDK 21, Android SDK platform 37.0 and build-tools 36.0.0 |

- **The ESP-IDF subset.** The simulator and dataset jobs need only Unity, cJSON and mbedtls from ESP-IDF. `tools/ci/idf_subset.sh` fetches just those, at the submodule commits of the `v5.5.1` tag, and the jobs cache them (`.github/actions/idf-subset`).
- **Pinned versions.** `tools/ci/versions.sh` holds the ESP-IDF version and the component manager version that wrote `firmware/dependencies.lock` (2.4.9). CI installs that one into the container, because the container's own version ignored the lock and resolved another LVGL.
- **Running a job on a PC.** For example `tools/ci/firmware_host.sh` or `tools/ci/app.sh`. They take ESP-IDF from `IDF_PATH` (default `~/esp/v5.5.1/esp-idf`) and the Android SDK from `app/local.properties` or `ANDROID_HOME`. The firmware scripts build in their own folders (`firmware/build-ci`, `firmware/build-ci-host`) and leave `firmware/build` and `firmware/sdkconfig` alone.

### Reading a failed run

- **Annotations first.** Every job script runs through `tools/ci/run_logged.sh`. When the script fails, it adds an error annotation with the lines that look like an error (at most 40: `error`, `FAIL`, `Traceback`, `What went wrong`, `undefined reference`, ...) and the last 60 lines of the output. Annotations show on the run's page without signing in to GitHub; the job log does not.
- **Firmware host tests.** ctest prints the failing Unity case with its file and line (`--output-on-failure`). A failed preview check prints a `FAIL  <condition> (line N)` line and `FAILED: N check failure(s)`; `ui_preview_png wrote no PNGs` means the target ran but wrote no image.
- **Firmware build.** The image must fit the smallest app partition; below 10 % free there is a warning. Below 125 KB of static internal RAM (D/IRAM) left the build fails: the recorder's Wi-Fi would not start on the board ([bring-up step 34](Hardware-Bring-Up)). Compiler warnings in `components/` and `main/` become warning annotations on their lines (at most 8 annotations; with more warnings, the last one gives the count of the rest, which are in the log); they do not fail the build. A component version other than the lock's fails with both versions in the message; any other rewrite of the lock is a warning.
- **Simulator OTA.** `no firmware image` means the build job failed; `FAILED: N of the image tests skipped` means a test did not find the image.
- **Dataset tools.** A failure in `Simulator core` means the C core did not build or load (the synthetic takes need it). `bootstrap_repo.py --check-pin` only warns: the `dataset-v1` tag is moved after a contract change lands, so it may lag a commit.
- **Android app.** With `--continue`, lint and the screenshot check still run after a test failure, so one run reports all three. On a failure the `app-reports` artifact has the test and lint reports, the JUnit XML and the Roborazzi diff images (`*_compare.png`, `*_actual.png`).
- **Job summaries.** The firmware build writes its size line (and, when there are any, the number of compiler warnings), the host tests the number of preview PNGs, and the app job its test counts (tests, failures, errors, skipped).
- **Artifacts.** `ui-preview` (the preview PNGs of the run), `firmware` (`drillbalancer.bin`, its `sdkconfig`, the build log and the lock), and `app-reports` on a failure.

## Related pages

- [Getting started](Getting-Started): toolchain, build, flash
- [Architecture](Architecture): what the code does
- [Simulator](Simulator): running the firmware logic on a PC
- [Hardware bring-up](Hardware-Bring-Up): what the tests cannot cover
- [Training data](Training-Data): the dataset tools and the data repo
- [Roadmap](Roadmap)
