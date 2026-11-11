# Training data

The DrillBalancer can record what happens while you drill: the raw motion
sensor (IMU), both microphones and the level readings. The Android app
labels each recording, you check the labels, and the app uploads it to a
**private** GitHub repository of your own. The goal is a dataset for an
on-device model that recognises the drilling phases (motor on, contact,
breakthrough, ...), the material, the tool and problems such as a stuck
bit. That model does not exist yet; see [Roadmap](Roadmap).

> **Status:** recording runs on the board with a real phone: BLE control,
> the soft-AP join, takes streamed at about 72 kB/s with no lost records.
> Takes recorded from the [simulator](Simulator) were finalized,
> auto-labelled, reviewed and uploaded by the app, end to end. Still open on
> the board: the review and upload of its takes, microphone order and gain,
> throughput at a distance, Wi-Fi/BLE coexistence, and an IMU sample counter
> (the IMU's timestamp reads 0 on this board, so takes carry no chip time);
> see [Hardware bring-up](Hardware-Bring-Up#recorder-training-data).

## How it works

```mermaid
flowchart LR
  D[DrillBalancer<br/>IMU + 2 mics] -->|BLE: control| P[Phone app]
  D -->|own Wi-Fi: raw stream| P
  P -->|finalize, auto-label| R[Review on the phone]
  R -->|Git Data API| G[Your private<br/>data repo]
  G -->|push| A[validate Action:<br/>check, index.csv, stats.md]
  G -->|git clone| T[dbdata.Dataset<br/>on a PC]
```

- **BLE controls** the recorder (open a session, start and stop takes);
  the data (about 71 KB/s) goes over the device's **own Wi-Fi soft-AP**.
  The phone keeps its mobile data meanwhile.
  Protocol details: [BLE protocol](BLE-Protocol#recorder).
- A **session** is one Wi-Fi network (one Android approval) and holds many
  **takes**. Each take becomes one **recording** in the dataset.
- After a take the app writes the dataset files and labels them with its
  auto-detector. You check and correct the labels, then **Save**. A saved
  review is uploaded on its own.
- In the data repo a GitHub Action validates each new recording and
  regenerates `index.csv` and `stats.md`. On a PC the Python package
  `dbdata` loads the recordings as aligned IMU and audio windows with
  labels.

What a recording holds:

| File | Content |
|---|---|
| `meta.json` | ids and versions, IMU profile, audio settings, sync fit, gaps, level settings, your session labels, the review status, sha256 and size of every data file |
| `events.json` | the labels (events, spans, holes); labels live only here |
| `imu.csv.gz` | raw int16 accelerometer and gyroscope counts, 448.4 Hz, with gap flags |
| `level.csv.gz` | the device's 10 Hz level readings, with the zero in effect. Its `mode` column is the view in use row by row: 0 wall (crosshair), 1 level (bubble) |
| `audio.flac` | 16 kHz, 16-bit, Mic 1 and Mic 2 |
| `audio_sync.csv` | the audio's timing on the device clock |
| `device_events.csv` | the device's own events (touches, vibration detector, profile), optional |

In `meta.json`, `level.mode` is the view of the first level row and `level.target_deg` is 0: the device has one level screen and no target angle any more. The schema is unchanged, so older recordings still validate. In the level view the off angle (`deviation`) is the tilt of the board's face, which equals the drill's tilt when the device sits square on the drill.

The full format is in `firmware/tools/dataset/README.md`.

## One-time setup: your own data repo

You need a private GitHub repository for the data, the template pushed into
it from a PC, and a token for the app. The project's own data repo is
private and is not shared; everyone sets up their own.

### 1. Create the repository

On GitHub, create a new, empty, **private** repository, for example
`<you>/Drill_Balancer_Data`. Keep it private: the audio can contain voices
(see [Privacy](#privacy)).

### 2. Push the template from a PC

The template (`firmware/tools/dataset/repo_template`: README, the
`validate` workflow, `.gitattributes`, `.gitignore`) and the contract
(taxonomy and JSON schemas) are copied by `bootstrap_repo.py`. It needs the
`dbdata` environment (Python 3.10 or newer):

```sh
cd firmware/tools/dataset
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

git clone https://github.com/<you>/Drill_Balancer_Data.git ~/data/Drill_Balancer_Data
.venv/bin/python bootstrap_repo.py ~/data/Drill_Balancer_Data
```

It writes `README.md`, `.github/workflows/validate.yml`, `.gitattributes`,
`.gitignore`, `taxonomy/taxonomy.v1.json`, `schema/*.schema.json`,
`recordings/.gitkeep` and a first, empty `index.csv` and `stats.md`. It
never touches git: review the files, then commit and push to `main`
yourself:

```sh
cd ~/data/Drill_Balancer_Data
git add -A && git commit -m "Dataset template"
git branch -M main && git push -u origin main
```

| Option | Effect |
|---|---|
| (none) | Copy; a file that differs from the template is kept and reported (`--force` overwrites) |
| `--force` | Overwrite files that differ (after a contract change) |
| `--check` | Only report what differs; exit 1 if anything does |
| `--check-pin` | Compare this `dbdata` with the one the Action pins; exit 1 if they differ |

The app cannot fill an empty repository: an upload to one fails with "The
repository ... is empty: push the dataset template from the PC first".

The workflow fetches its validator from the public main repo at the tag
`dataset-v1` (`DBDATA_REPO` and `DBDATA_REF` in `validate.yml`), so it
needs no secret. If you change the contract in a fork, point those two at
your fork and your own tag.

Do not protect `main` against pushes: the app commits to it, and so does
the Action (the new `index.csv`).

### 3. Create a fine-grained token

On GitHub: *Settings > Developer settings > Fine-grained tokens*, a new
token:

| Field | Value |
|---|---|
| Repository access | Only your data repo, nothing else |
| Permissions | **Contents: Read and write** |
| Optional | **Actions: Read** (not used by the app) |

The app needs nothing else. Do not give the token to anyone, and do not
paste it into an issue, a log or a chat.

### 4. Enter both in the app

*Upload settings* (on the *Training data* list, the line under *New
recording*):

1. **Repository**: the field comes with the project's own (private)
   repository filled in; replace it with `owner/name` of your repo, then
   *Save repository*.
2. **Token**: *Set token*, paste it. The app stores it encrypted
   (AES-256-GCM, key in the Android Keystore) and from then on shows only
   *Token set*, *Replace* and *Remove*. It never shows the token again.
3. **Test connection**: checks that the repository exists and is private,
   that the token may write to it, and that the template is there
   (`schema/meta.v1.schema.json`). From 1 GB of repository size it warns.

Details of the screen: [Android app](Android-App#upload-settings).

## Recording

What you need: the device with the recorder firmware, the app, the phone
within Wi-Fi range of the device, 500 MB free on the phone, and the battery
at 15 % or more (or USB power).

1. Open *Device → Recordings* (section *Training data*), or *Training
   data* on the connect screen (the list works without a device).
2. *New recording*. Fill in the session's labels: material and thickness,
   mode, bit type and diameter, drill type, motor, drill model, gear,
   speed setting, notes. They are remembered for the next session.
   Material, drill type, motor and bit offer *Unknown*. A number left empty
   and gear "?" mean unknown. Mode is Drill, Hammer or Screw. **No names or places in the notes**: they go
   into the dataset.
3. Choose the microphones, the gain (0 to 37 dB, default 6 dB) and the
   longest take (1, 2, 5, 10 or 20 min; default 5 min). Hammer mode records
   ±16 g so the blows are not clipped; everything else ±4 g. Without a
   microphone the take records motion only.
4. *Start recording session*. The app opens the session over BLE (it asks
   to pair if the phone is not paired yet), the device starts its Wi-Fi,
   and the app joins it:
   - Android 10 and newer: the first time Android asks whether DrillBalancer
     may connect to that network. Allow it.
   - Android 8 and 9: the screen shows the network and the password; join it
     in the Wi-Fi settings and come back.
5. **Ready**. *Start take* just before you drill, *Stop take* after the
   drill has stopped. One take per hole works best. Start as many takes as
   you like, then *Finish session*.

On the device, a red **REC** pill sits where the view title is: "REC ready"
between takes, "REC mm:ss" during a take. During a take the screen does not
react to touches (each touch is written into the recording instead), so a
stray touch cannot zero. **Hold the pill for 2 s** to
stop the take on the device itself. While a session is open the device
dims as usual but does not go to sleep, and a calibration or a firmware
update is refused; see [Using the device](Using-the-Device#recording-training-data).

The record screen shows the elapsed time, a 5 s sparkline of the
acceleration, a level meter per microphone and the stream's counters (rate,
lost records, IMU and audio gaps). A notification keeps the session
running with the screen off: *Stop* during a take, *Finish* (ends the
session) between takes.

What ends a take or a session:

| Event | What happens |
|---|---|
| *Stop take*, or the pill held 2 s | The take ends normally |
| Longest take reached | The take ends (reason max_s) |
| Bluetooth lost | The take goes on. Without Bluetooth for 2 min the device ends the take and the session |
| Wi-Fi stream lost (out of range, 10 s without data) | The take is kept as *Interrupted*; the app reconnects to the same session |
| Battery below 8 % without USB | The take stops. Below 15 % no new take starts |
| Sleep, power-off or reboot (PWR key, BLE command) | The take ends first |
| 15 min in a session without a take | The device closes the session |

## Reviewing

When a take ends the app writes its dataset files and runs its
auto-detector on them (a port of `dbdata.autodetect`, detector
`dbauto/1.2.0`). The row in the list then reads **Needs review**. Open it,
or tap *Review* under the last take on the record screen. The review needs
no device.

- **Signals**: four lanes (IMU energy, sound, motor pitch, cutting noise),
  with the phases the labels give as coloured bands behind them.
- **Markers**: one handle per label above the lanes, with a line to its
  marker. Two close markers stack in two rows. Where more crowd together, a
  **count handle** stands for them ("4 / zoom"): tap it to zoom in on them.
  The selected marker always keeps its own handle.
- **Move** a marker by dragging its handle (it snaps to 10 ms) or with
  -100 / -10 / +10 / +100 ms. *Reset* puts a moved auto marker back.
- **Zoom** with - / + (down to 0.2 s), **pan** with ‹ ›, *All* for the
  whole take. A tap on the lanes sets the cursor.
- **Add** a marker of any type at the cursor; **Delete** the selected one.
- **Uncertain** markers (confidence below 0.6) are dashed amber. Tap each
  one to confirm it, or *Accept all*.
- **Tags** per hole: outcome tags, the off-angle tag (set from the device's
  level), and the detector's suggestions (stuck, wobble, wander, speech) to
  keep or drop.
- **Save** checks the order of the labels first and names the marker to
  fix, for example "Contact at 2.14 s: the motor is off there. Add Motor on
  before it, or move it." Then the row reads **Saved** and the upload is
  queued.

Every change is kept as a draft at once; Back or the app dying loses
nothing. *Undo changes* drops the draft and closes the review, *Reset all
to auto* goes back to the detector's labels (both ask first when they would
drop edits).

**Delete take**, the red button at the end of the review, removes a take
you don't want (it asks first). A take that was not uploaded is gone for
good and is never uploaded. An uploaded one is only removed from the phone;
the data repo keeps it. An upload of that take still waiting or running is
stopped; one that is already committing still reaches the data repo. It
also works for a take that cannot be reviewed. To delete several takes,
tap *Select* above the list, tick them and tap *Delete N takes*.

The labels:

| Label | Kind | Meaning |
|---|---|---|
| `motor_on`, `motor_off` | point | The motor starts / stops |
| `contact` | point | The bit touches the workpiece (starts a hole) |
| `breakthrough` | point | The bit comes out the other side |
| `retract` | point | The bit leaves a blind hole |
| `kickback` | point | The drill twists about the bit |
| `stuck`, `wander`, `wobble` | span | Problems |
| `handling` | span | Moved with the motor off |
| `ignore` | span | Speech, a bump or other (no loss there) |

A hole is `contact`, then `breakthrough` or `retract`; a motor run is
`motor_on`, its holes, `motor_off`. A take may end in any state (stopped
with the motor still running).

## Upload

A saved review is uploaded on its own, one commit per recording ("Add
`<id>`: ..."), to `recordings/YYYY/YYYY-MM/<id>/` on `main`. Recordings that
still need review wait. Each row in the list shows *Not uploaded*,
*Queued*, *Uploading n %*, *Uploaded* or *Upload failed* with the reason.

- **What is sent**: `meta.json`, `events.json` and the data files
  `meta.json` lists, each checked against its sha256 first. Never the raw
  stream (`stream.dbr`), `take.json` or the review's working files.
- **Saving again** after an upload sends only what changed, as a commit
  "Update labels of `<id>`".
- **Wi-Fi only** (on by default): uploads wait for an unmetered network.
- **Keep local copies** (off by default): off deletes a take's raw stream
  after its upload. The dataset files stay, so the labels can still be
  edited and uploaded again.
- **Upload now** sends every reviewed recording not uploaded yet.
- Uploads run one at a time in the background (WorkManager) with a progress
  notification. Network and server errors are retried (8 tries), rate
  limits waited out. An upload cut short resumes where it stopped.
- On Android 12 and newer an upload started while the app is in the
  background sends at most 24 MB; a larger one waits (*Queued*) until you
  next open the app.

### What the Action does

On every push to `recordings/**`, `taxonomy/**`, `schema/**` or the
workflow, the data repo's `validate` Action:

1. checks out the metadata of every recording, plus the data files of the
   recordings to check (new or changed ones, and any not checked yet);
2. checks out `dbdata` from the public main repo at `dataset-v1`;
3. checks the repo's contract copies, validates those recordings, and
   commits a new `index.csv` and `stats.md`.

An invalid recording stays in the repo with `valid=0` in the index, and
the run fails so you see it; the loader skips it. *Actions → validate →
Run workflow* with *all* validates every recording again. `index.csv` and
`stats.md` are written only by the Action; never edit them by hand.

## Privacy

- **Keep the data repo private.** The audio can hold voices and room
  sound. Do not publish recordings, or anything made from their audio, while
  they may contain voices.
- The app records no location, time zone, names, emails, Android ID, phone
  serial or device MAC address. The board id is a salted hash, and the
  reviewer is a random per-install id. The validator rejects files with
  such keys, and email or MAC addresses in text.
- Notes are free text of at most 200 characters. Never write names or
  places into them.
- **Mute audio while the motor is off** (Upload settings, off by default):
  before the upload the app silences the audio outside the motor's runs
  (before each `motor_on` and after the end of its spin-down, with a 50 ms
  margin), on the phone too. `meta.json` lists the muted spans. **Muted
  sound cannot be brought back**: moving labels later can mute more, never
  less. A recording whose audio cannot be muted (no labels, no usable sync)
  is not uploaded, and the row says why.
- The token is stored encrypted on the phone and appears in no log, message
  or file. *Remove* deletes it from the phone only; revoke it on GitHub if
  you no longer need it.

## Using the data in Python

Clone your data repo and the main repo, set up `firmware/tools/dataset` as
in [step 2](#2-push-the-template-from-a-pc), then:

```python
import sys; sys.path.insert(0, "firmware/tools/dataset")
from dbdata import Dataset, load_taxonomy

ds = Dataset(["~/data/Drill_Balancer_Data"], split="train",
             filters={"imu_profile": "RAW448", "mode": ["drill", "hammer"], "material": "wood"},
             win_s=1.0, hop_s=0.5, boundary_policy="ignore")
print(len(ds), "recordings")
a = ds.arrays()          # valid windows of all recordings, cached in ~/.cache/dbdata
x_imu = a["imu"]         # (K, 448, 6) float32, m/s^2 and rad/s, calibrated
x_mic = a["audio"]       # (K, 2, 16000) float32 in [-1, 1)
y = a["phase"]           # (K,) index into load_taxonomy().phases
w = a["weight"]          # (K,) loss weight (0 near phase boundaries, unknown, ignore spans)
```

- `Dataset` reads `index.csv` and by default keeps valid, not rejected
  recordings. Filters take a value, a list or a function per index column;
  `"wood"` also matches `wood/softwood`.
- **Splits** are fixed per session (`crc32(session_id) % 10`: 0-7 train,
  8 val, 9 test), so the takes of one workpiece never end up in both train
  and test.
- **Phases** per window: `off`, `spinup`, `free_run`, `drilling`,
  `breakthrough`, `spindown`, `unknown`. `boundary_policy` is `ignore`
  (weight 0 within 50 ms of a phase change), `hard` or `soft`.
- Several roots can be given, for example a second repo for the next
  year.

Checks by hand:

```sh
.venv/bin/python -m dbdata.validate ~/data/Drill_Balancer_Data/recordings/2026/2026-10/<id>
.venv/bin/python -m dbdata.index ~/data/Drill_Balancer_Data --check
.venv/bin/python -m dbdata.stats ~/data/Drill_Balancer_Data
```

All commands, the file format, the validator's checks and the
auto-detector are in `firmware/tools/dataset/README.md`.

## Limits

- A take is at most 20 minutes (about 55 MB). Every file stays below the
  validator's 95 MB limit (GitHub's is 100 MB); no Git LFS.
- When a data repo nears 5 GB, start a new one; `Dataset` accepts several.
- The auto-detector is tuned on simulated takes only. On the simulator's
  evaluation set it reaches an event F1 of 0.959 for the motor runs and 1.0
  for contacts and breakthroughs, but `motor_on` comes late in a loud room,
  and without audio it finds only the motor runs. Review every take.
- Microphone order and gain, the delay between IMU and audio, and the
  throughput at a distance are not measured yet (`TODO(hw)`).
- RAW897 (896.8 Hz) exists in the firmware but is experimental; the app
  records RAW448 (±4 g) or RAW448_16G (±16 g, hammer mode).
- Android 8 and 9 cannot join the device's Wi-Fi for the app; you join it in
  the system settings.

## Trying it without the board

The [simulator](Simulator) runs the same recorder, with simulated drilling
scenarios (motor, contact, breakthrough, hammer blows) for the IMU and both
microphones. The app reaches its stream over the network the phone is on,
or over a PC hotspot (`--rec-ap`) to try the Wi-Fi join.

## Troubleshooting

| Problem | What to try |
|---|---|
| "Token rejected. Replace the token in Upload settings." | GitHub answered 401 for the token (expired, revoked or wrong). All uploads stop until you *Replace* it; the new one sends the queue again. |
| "No upload token. Set one in Upload settings." | *Set token* in Upload settings. |
| "Repo not found or no access" | Check `owner/name`, and that the token's repository access includes this repo. |
| "GitHub refused it: the token may not write ..." | Give the token **Contents: Read and write**. |
| "The repository ... is empty: push the dataset template from the PC first" | Run `bootstrap_repo.py` and push ([step 2](#2-push-the-template-from-a-pc)). |
| "The repository ... has no branch main." | Push the template to `main`. |
| "Not uploaded: the data repo's copy was changed since this phone uploaded it" | Someone changed that recording's labels in the repo (on a PC). *Retry upload* overwrites them with the phone's labels; if the PC's are the ones to keep, leave it. |
| "Not uploaded: GitHub refused to move the branch main (...). Is the branch protected?" | Branch protection or a ruleset blocks the push. Allow pushes to `main` for your account (the Action needs them too). |
| "No connection to GitHub after 8 tries" | Check the network (with *Wi-Fi only*, a Wi-Fi network), then *Retry upload*. |
| "Waiting for the app to be open: too much to upload in the background." | Open the app; the upload starts with its notification. |
| "Not uploaded: the audio cannot be muted (...)" | Mute is on and the recording has no labels or no usable audio timing. Not retried. |
| *Upload now* is off: "Nothing waits to be sent." | Every reviewed recording is uploaded; the others still need review. |
| The Action fails | A recording is invalid (`valid=0`; the *Validate* step names the check), or the repo's `taxonomy/` and `schema/` copies differ from the pinned validator's (the contract changed): update your main-repo checkout, check it with `bootstrap_repo.py --check-pin` (exit 0: it is the pinned one; exit 1: run `--force` from a checkout of the pinned tag, `git checkout dataset-v1`, not from main), then `bootstrap_repo.py <clone> --force`, commit and push. |
| "The device's firmware has no recorder. Update its firmware." | Flash a firmware with the recorder ([Firmware update (OTA)](Firmware-Update-OTA)). |
| "The battery is too low for a recording. Plug in USB." | Below 15 % without USB no take starts. |
| "The recorder cannot do that now ..." | A firmware update or a calibration runs; wait for it to end. |
| The Wi-Fi join is declined or does not finish | *Try again* (joins the same session again). On Android 10-12 location services must be on; on Android 13+ allow *Nearby devices* (Android 17+ also the local network permission). |
| A take reads *Interrupted* | The stream dropped during it, or the app was stopped. What arrived is kept and can be reviewed. |

## Related pages

- [Android app](Android-App#training-data): the screens
- [BLE protocol](BLE-Protocol#recorder): rec_ctrl and rec_state
- [Simulator](Simulator)
- [Power and sleep](Power-and-Sleep#what-blocks-deep-sleep): a session blocks sleep
- [Roadmap](Roadmap)
