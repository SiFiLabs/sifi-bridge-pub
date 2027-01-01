# Change Log

This file summarizes the changes of every SiFi Bridge release.

## 3.0.1 - 2026-12-31

### Fixed

- Fixed a `for packet in stream` loop in Python waiting forever after `bridge.close()` or the end of a `with` block. The loop now ends.
- Fixed a failed CSV export damaging the files of an earlier one.
- Fixed a crash when importing an HDF5 file with a channel shorter than its timestamps, and partial acquisitions left behind by a failed import.
- Fixed `trace()` returning `NaN` for a whole stretch when only some of its samples were lost. `samples()` still has each lost sample as `NaN`.
- Fixed `trace()` moving points it had already returned as a live window scrolls. Points for the same window can differ from 3.0.0.

## 3.0.0 - 2026-12-30

This release includes a native Python package, device-clock timestamps with conversion to computer time, per-sensor LSL streams with events, and buffer commands that work one acquisition at a time. The Changed and Removed sections list what a script or analysis written for 2.0 must adapt to.

### Added

- Added the `sifibridge` Python package, installed with `pip install sifi-bridge-py`, which runs the bridge inside Python and returns samples as numpy arrays. It replaces the 2.x `sifi-bridge-py`, which drove the `sifibridge` executable, so scripts need porting; the package README describes the API.
- Added `sifibridge list [ble|serial]`, which prints the devices in range and exits.
- Added `-e/--exec` and `-s/--script` to run a sequence of REPL commands and exit, with `sleep` to hold an acquisition open: `sifibridge -e connect -e start -e 'sleep 10s' -e stop`.
- Added device-clock timestamps on firmware 1.17 or later: each sample is timed by the device and corrected for its sensor's filter delay. `time_base` in `> info` and HDF5 exports is `device` for these, and `nominal` on older firmware, where timestamps count from the start at the nominal rate.
- Added `> configure mains-frequency 50|60` and `mains_frequency` in `> info` and HDF5 exports: the frequency the mains notch removes, one for the whole device, 60 Hz by default.
- Added conversion of device timestamps to computer time on firmware 1.17 or later, typically within 2 to 5 ms: `host_timestamps` in HDF5 exports, a `host_time` column in CSV exports, and the clock model as `clock` in `> info` and `> buffer info`.
- Added a clock probe every 2 s during an acquisition on firmware 1.17 or later, to tighten that conversion. Turn probes off with `--no-clock-probes`.
- Added timing records on firmware 1.17 or later: per frame, when it left the device and reached the computer, and about once a second, lost frames and each sensor's measured sample-rate error. `--timing` streams them as `timing_link`, `timing_epoch` and `timing_probe` packets, `> buffer info` summarizes them as `timing`, and HDF5 and CSV exports write them.
- Added an `<id>-events` LSL marker stream, with `event` and `trigger_id` channels for button presses and software events, and channel labels, units and device details to every LSL stream's metadata.
- Added `state` to each acquisition in `> buffer list` and `> buffer info`: `recording`, `complete`, or `interrupted` when a download broke off or the connection was lost.
- Added to HDF5 exports the `units` of every channel, the event code legend as `codes`, `samples_lost` per sensor, `duration_s`, `end_datetime`, and the rest of the device configuration.
- Added `<device>_<start>_info.json` beside a CSV export, with the start time and its UTC offset, each column's unit, and the device configuration.
- Added `high_gain` to `> info` and HDF5 exports, so whether ECG and EMG ran at high gain can be read back.
- Added `rssi`, the signal strength in dBm, and `serial_number` to BLE `list` entries. `connect` also accepts the serial number.
- Added `--timeout` to `> connect`: how long to look for the device, in seconds, 5 by default.
- Added `kind` to every error reply, such as `device_busy`, `unsupported` or `invalid_command`, to branch on without parsing `message`. A failed firmware update names the stage that failed.
- Added Tab completion and hints to the REPL for commands, flags, setting values and devices, and the accepted values to the error for a bad setting value.
- Added `lowpass`, the IMU's low-pass cutoff in Hz, to `> configure imu`, Python and HDF5 exports. Devices with an ICM45686 take `off`, the default, or the sampling rate divided by 4 to 128; devices with an ICM42688 take 42, 84, 126 or 170, the default.
- Added `fs`, the PPG output rate `sps / avg`, to the `ppg` settings in `> info`.
- Added `LICENSE` and `THIRD-PARTY-NOTICES.md` to the CLI archive and the Python wheel. The Python package's sources, type stubs and examples are MIT-licensed.

### Changed

- Changed `sifibridge dfu <HANDLE> <PATH>` to `sifibridge dfu [--handle <HANDLE>] <PATH>`. Without `--handle` it scans and asks to confirm the one device it finds; `--yes` skips the question.
- Changed `> start --set-default` to a separate command: run `> save-button-config` before `> start`.
- Changed `id` to `address` in `list` entries and `mac` to `address` on packets, holding the MAC, the macOS UUID or the serial port; `id` now always means the device id. The serial number is `serial_number` instead of `service_data.generic_name`, and `> list serial` lists only USB serial ports.
- Changed the device model's key from `device` to `model` in `> info`, packets and REPL replies, and from `device_type` to `model` in HDF5 exports.
- Changed `device` to `device_id` in `> buffer list` and `> buffer info`.
- Changed the HDF5 `device_name` attribute to hold the device's name. The id it held before is now `device_id`.
- Changed `battery_%` to `battery` in `> info` and on status packets. The value is still in percent.
- Changed the SiFiBand's EMG from `emg_armband` to `emg`, as packet type, `> buffer pull --sensor` value and HDF5 group. Its channels are still `emg0` to `emg7`.
- Changed setting names so `> info`, HDF5 exports and `> configure` agree: `filter.enabled`, `fc_low` and `fc_high` are now `bandpass`, `bandpass_low` and `bandpass_high`; `i_ir`, `i_r`, `i_g` and `i_b` are now `led_ir`, `led_red`, `led_green` and `led_blue`; `--sens` is now `--sensitivity` and `--acc-range` is `--accel-range`.
- Changed `bw` in the `imu` settings of `> info` to `lowpass`. `bw` read 170 on every device; `lowpass` reads 0 on devices with an ICM45686, which record without a low-pass unless you set one.
- Changed `enable_leds` to `night_mode` in `> info` and HDF5 exports, with the value inverted to match `> configure night`.
- Changed `mains_notch` from a frequency per sensor to `on` or `off`, since the device has one frequency for all sensors. Replace `--mains-notch 50` with `> configure mains-frequency 50`.
- Changed the EDA defaults of `dc_notch` and `mains_notch` from on to off, since firmware up to 1.18 does not apply either to EDA. EDA samples are unchanged. To set them on, use `> configure eda --dc-notch on --mains-notch on`.
- Changed HDF5 exports to write each setting as `> configure` spells it, and `accel_range` as a number.
- Changed `data` to `channels` on packets, in REPL, TCP and UDP JSON.
- Changed `sample_rate` on packets to `fs`. On firmware 1.17 or later it is the rate the device states, which can differ from the configured rate; on older firmware it is still measured from packet arrivals, and is `null` instead of `0.0` on a sensor's first packet.
- Changed JSON timestamps (`timestamps`, `received_at`, `start_time`) to be written to the microsecond, which shortens every data line.
- Changed `nominal` timestamps to start one sample period in, such as 0.002 s at 500 Hz, instead of at 0. This affects firmware older than 1.17 and downloaded recordings. The copy of each sensor's first sample that was added at 0 is gone, so each sensor has one sample fewer and `duration_s` is one sample period shorter. To get the old series back, repeat the first sample at 0.
- Changed `configuration` to `config` in `> info` replies.
- Changed `> configure` replies to give the `config` entries the command changed, such as `{"memory_mode": "streaming"}`, instead of the command's arguments.
- Changed `> configure memory` to refuse `device` and `both` on a SiFiBand or SiFiBand Focus, which have no onboard memory, with the error kind `unsupported`. Their `memory_mode` now reads `streaming` instead of `both`.
- Changed the model of a device that has not identified itself from `Invalid` to `Unknown`, in `> info`, packets, LSL metadata and HDF5 exports.
- Changed `help` over `--tcp-in` or piped input to answer `{"help": {"text": ...}}` on stdout, instead of printing the help to stderr.
- Changed `device_state` values from the firmware's names, such as `connected_memory_ble_working`, to `idle`, `streaming`, `device`, `both` or `unknown`.
- Changed packet `status` to say only whether the packet decoded: `ok`, `invalid` or `invalid_datetime`. A `memory` packet's `memory_event` now says what happened (`erased`, `download_completed`, ...), and status packets no longer report `recording`: read `device_state`.
- Changed software events on firmware 1.17 or later to code 3, `software_trigger`, timed when the device received the command. `> event` returns each event's `trigger_id`, which the HDF5 `event` group records. Older firmware still sends code 2, `software`.
- Changed settings to be refused with `device_busy` while a device records, because the device applies them only when an acquisition starts. The PPG LED currents and sensitivity can still change mid-recording.
- Changed `> download-memory` to be refused with `device_busy` while the device records, since live samples ended up in the downloaded recordings. Run `> stop` first.
- Changed `> download-memory` to keep the streamed copy of a recording instead of replacing it. Both are listed, and the new `origin` in `> buffer list`, `> buffer info` and exports says `streamed` or `downloaded`.
- Changed export filenames of downloaded recordings to end their start time with `-downloaded`, such as `Left_Band_20260827T143005-downloaded_emg.csv`, so they never overwrite the streamed copy's files.
- Changed a device downloading its memory to refuse every command except `disconnect` with `device_busy`.
- Changed `> buffer export` to write the device's latest acquisition instead of all of them. Use `--id` for another one, or `--all` for every acquisition.
- Changed `> buffer list` to one summary per acquisition: `id`, `device_id`, `device_name`, `start_time`, `duration_s`, `state`, `origin` and `sensors`. Sample counts moved to `> buffer info`, which also gives each sensor's `fs` (`null` for events), and the recording's settings as `config` in place of `device_config`.
- Changed `start_time` in `> buffer list` and `> buffer info` from a local `"YYYY-MM-DD HH:MM:SS"` string to Unix epoch seconds, so a sample's absolute time is `start_time + timestamp`.
- Changed `> buffer pull` to take `--start`/`--end` instead of `--from`/`--to`, and `--last-s` instead of `--last-seconds`. Its reply names each sensor's samples `channels` instead of `values`, and gives the sensor's `fs`.
- Changed export filenames to start with the device's name instead of its id, such as `Left_Band_20260827T143005_emg.csv`.
- Changed LSL output to one stream per sensor named `<id>-<sensor>`, such as `BP_4E99-ecg`, instead of one stream per channel. The `source_id` is the device's serial number, so LabRecorder picks a stream back up after a reconnect.
- Changed LSL timestamps to follow the device clock on firmware 1.17 or later, accurate to a few milliseconds. On older firmware they are spaced at the sensor's rate instead of sharing the time the packet was pushed.
- Changed LSL streams to close when their device disconnects, and memory downloads to no longer be published to LSL.
- Changed `received_at` to count from one reading of the computer's clock at the acquisition start, so a clock adjustment during an acquisition no longer shows as a jump.
- Changed `> configure` to refuse a `bandpass_high` that is not below half the sampling rate, with `invalid_argument`. For EMG at 500 Hz, give 249 or less, or leave it out.
- Changed `> configure` to move a cutoff that a new `fs` cannot give, if the command leaves it out. EMG's 450 Hz `bandpass_high` becomes 249 Hz at 500 Hz, and returns when `fs` goes back up. The IMU's `lowpass` follows `fs` too.
- Changed `> configure` to refuse a `bandpass_low` at or above `bandpass_high`.
- Changed `> configure` to refuse an ECG or EMG `bandpass_low` above 11% of the sampling rate, the highest the device applies: 55 Hz at 500 Hz.

### Removed

- Removed `> configure low-latency` and `low_latency_mode`, since a device always streams in low latency. On firmware older than 1.17, `start` logs a warning that timestamps are nominal.
- Removed `sensors` from `> info`. A sensor the device lacks has `null` in place of its settings.
- Removed `timestamps` from `status`, `start_time` and `memory` packets, where it held the arrival time. Read `received_at` instead.
- Removed `start_packet` and `device_info` packets from the data output; `> info` reports what they carried.
- Removed the `fs` attribute from the HDF5 `event` group, since events are irregular.

### Fixed

- Fixed a refused `> configure` command applying some of its settings.
- Fixed ECG recording with EMG's mains notch frequency, or none, when the two were set differently.
- Fixed the default EMG bandpass filter running up to 450 Hz at a sampling rate of 500 Hz, above the 250 Hz the rate can represent. It now ends at 249 Hz there, and `> info` shows the value in use.
- Fixed `> start` reporting success when the device ignored the start. It now answers with the error kind `not_started` after up to 3 s.
- Fixed commands such as `> erase-memory`, `> start` and `> stop` reporting success when the connection had just dropped. They now answer with an error.
- Fixed a lost connection going unnoticed until a command was sent. The bridge now disconnects the device within about 2 s, sends a `connection_lost` packet and marks the recording `interrupted`.
- Fixed sample timestamps stretching when the sampling rate changed during a recording or a download moved on to the next stored recording.
- Fixed an export right after `> download-memory` missing the end of the recording.
- Fixed `> download-memory` over Bluetooth waiting forever when the device sends no recording data. It now fails after 10 s without any.
- Fixed a long CSV export dropping data from devices still recording.
- Fixed `> list` answering with an empty list when Bluetooth or the serial ports could not be queried. It now reports the error.
- Fixed `> download-memory` on a SiFiBand or SiFiBand Focus, which have no memory, by refusing it with the error kind `unsupported`.
- Fixed `> buffer export` naming the format `Csv` or `Hdf5` in its reply instead of `csv` or `hdf5`.
- Fixed an event sent within 50 ms of `> stop` never being recorded, on firmware 1.17 or later. Such a `> stop` now waits up to 100 ms.

## 2.0.6 - 2026-12-26

### Added

- Added a message on stderr at `> start` when ECG and EMG record with different mains notch frequencies. The device has one for both, and uses EMG's.

### Fixed

- Fixed ECG recording with EMG's mains notch frequency when EMG was not recording, or with no notch at `--mains-notch 50` or `60` when EMG's was off.

## 2.0.5 - 2026-12-23

### Fixed

- Fixed recordings with the same start time replacing each other in the buffer, such as several started with the button. `> download-memory` now keeps each one as its own acquisition.
- Fixed `> download-memory` replacing the device's settings with those of the last recording downloaded, which the next `> start` then used.
- Fixed downloaded recordings stating the device's current memory mode, Bluetooth power, night mode and EDA excitation frequency instead of their own.
- Fixed live PPG being offset by a constant when the sensitivity set before a recording was not `medium`. Live levels now match the downloaded recording, so they are lower at `low` and higher at `high` and `max`.

## 2.0.4 - 2026-12-14

### Fixed

- Fixed the PPG scaling when changing sensitivity during a recording. There may still be a short transient immediately after changing the parameter.
- Fixed a rare case where a software event and button event emitted in the same BLE frame could be misinterpreted by Bridge.
- A SiFiBand or SiFiBand Focus refuses ECG at 1000 or 2000 Hz, and accepts 250 and 500 Hz. BioPoint still accepts every ECG rate.
- Fixed devices ignoring a start sent right after other commands.

## 2.0.3 - 2026-11-14

### Fixed

- When connecting to devices by name, sifibridge now prefers exact matches over partial matches.
- Removed 1600 Hz EMG from BioPoint as it was unsupported. 1600 Hz EMG remains supported for SiFiBand.
- A SiFiBand Focus, which has no temperature sensor, no longer streams `temperature` packets or reports `temperature` in `status` packets.

## 2.0.2 - 2026-11-10

### Added

- SiFi Bridge is licensed under the SiFi Labs 4-Clause License.

### Changed

- The first packet of a sensor stream reports `sample_rate: 0.0` instead of omitting the field. The rate takes two samples to measure, so `0.0` means not yet measured; every sensor packet now carries `sample_rate`

### Fixed

- Fixed ECG and EMG gains.
- A data packet's `sample_rate` stays correct when the computer's clock is adjusted during a recording (a time sync, a manual change, waking from sleep). Such an adjustment used to make `sample_rate` disappear or read far too low for the rest of the acquisition. `received_at` is still the computer's clock time, in Unix epoch seconds
- `firmware_version` names the firmware release with a two-digit revision, as releases are numbered: firmware 1.06 is `"1.06"`, where it was reported as `"1.6"`. This applies to `info` and to the `firmware_version` attribute of an HDF5 export

## 2.0.1 - 2026-09-17

### Added

- Added quoting to REPL and TCP input, so an argument with spaces in it like a path or a device name, can be passed as one value: `> connect "My Band"`, `> buffer export --format csv --dir "/Users/me/My Data"`, `> dfu "C:\My Firmware\app.zip"`. An unterminated quote answers with an `Error` on stdout.

### Changed

- Removed the JSON error messages in terminal sessions when entering invalid/unknown commands.

### Removed

### Fixed

## [2.0.0] - 2026-09-12

This release is made jointly with the release of the next generation SiFi devices with expanded configuration capabilities. Refer to the new [docs](https://docs.sifilabs.com/) for in-depth documentation about the new features and possible configurations.

### Added

- Added `SiFiBandFocus` as a device type. It reports `"device": "SiFiBandFocus"`
- Added a `sensors` object to device `> info`, listing which sensors the connected device physically has (`{"ecg": false, "emg": true, ...}`)
- Added the device working state. It shows up as `"device_state"` both in device info and on Status data packets
- Added support for changing sensor sampling rates via each sensor's `> configure <sensor> --fs`
- For PPG, configuration exposes the two hardware primitives directly: `> configure ppg --sps` (raw AFE rate) and `--avg` both enforced. The effective output rate (`sps / avg`) is capped at 800 Hz
- Added `> configure temperature` to configure the temperature sensor
- Added new IMU configurations to REPL, refer to docs for details
- Added new PPG configurations to REPL, refer to docs for details
- Added mains notch and DC notch filtering to ECG, EMG and EDA
- Added `timestamps` key to packets, which contain the unix epoch timestamp of each sample.
- Added support for automatic reconfiguration from StartPacket
- Added `> download-memory` to REPL for a more streamlined interface to download a device's data to disk
- Added `> configure night on|off` to disable the LEDs (BLE, Power and User LED) during acquisition for specific use cases
- Added `> configure high-gain on|off` to toggle high gain on the ECG and EMG ADC (high gain uses more of the dynamic range; off is normal gain)
- Added `> dfu` to the REPL
- Added `> rename` command to rename a device. You can then connect either via the custom name, device type (eg BioPoint) or auto-connect
- Added support for device events, which are currently either (a) button press or (b) software event (see [here](#events))
- Added `> event` to generate a "Software Event"
- Added `"start_time"` key to Start Time packet. It contains the acquisition start time as a unix epoch timestamp, used internally as the acquisition's timebase for the current acquisition
- Added the buffering subsystem, exposed via `buffer` subcommands.
- Added the HDF5 export format, which is more efficient, self-contained and more adapted for biosignal acquisitions under `buffer export hdf`.
- Added first-class device action commands to the REPL, replacing the generic `> command <raw>`: `> led <1|2> --state <on|off>`, `> motor [--intensity <0-10>] [--state <on|off>]`, `> status-update <on|off>`, `> erase-memory` and `> power-off`. `> motor` subsumes the former `> configure motor-intensity`: pass `--intensity` to set the level, `--state` to start/stop, or both (at least one required)
- Added `--all` flag to `> configure`, `> start`, `> stop`, `> event`, `> led`, `> motor`, `> status-update`, `> erase-memory` and `> power-off` to apply the command to every managed device instead of only the active one. Per-device responses are returned as an aggregated `multi` response.
- Added `> erase-memory --format`, which fully formats the device's internal flash instead of only erasing the stored recordings.

### Changed

- Streamlined device information in command responses. Commands include: the device unique `id`, the device name `name`, connection status `connected`, device type `device`. All commands include this info, **except Buffer commands and List**.
- Streamlined REPL commands failure mode. Commands that fail (i.e., trying to configure without a device) will return an `Error` with an optional `message` field containing details on the error
- Changed the prompt from `>>>` to `>`
- Export filenames now stamp the acquisition start with ISO 8601 basic format (`AA_BB_CC_DD_EE_FF_20260827T143005_emg.csv`). Files still sort chronologically. This also addresses previous issues reported when exporting a device ID'd via MAC on Windows due to the colons (":")
- PPG now always delivers packets with each channel of equal length
- `> info` reports the device configuration under `configuration` rather than a second `device` key. The response emitted `device` twice in one object — once as the device type string, once as the configuration block — and duplicate keys are undefined behaviour in JSON: some parsers keep the first, some the last, some reject the document outright, so the type string was unreachable to a standard parser. `device` now means the same thing in every response: the device type, as a string
- Renamed `> configure channels` to `> configure sensors` for consistency
- Renamed several commands/flags for a consistent v2 surface: `> show` → `> info`; `> update-firmware` → `> dfu` (matches the CLI subcommand); `> configure night-mode` → `> configure night` and `> configure low-latency-mode` → `> configure low-latency`; the device selector is now `handle` everywhere (`> select <handle>`, `buffer --handle`); PPG LED currents `--iir/--ired/--igreen/--iblue` → `--led-ir/--led-red/--led-green/--led-blue`; ECG/EMG/EDA bandpass cutoffs `--flo/--fhi` → `--bandpass-low/--bandpass-high`; `buffer export` now takes `--format`. `> led` and `> motor` now take their state via `--state` rather than a positional (`> led` to leave room for future per-LED config); `> configure motor-intensity` was folded into `> motor --intensity` (validated `0..=10`)
- All sensor configurations are now optional. Omitting a parameter will leave it as-is.
- `> download-memory` downloads the data from the device memory into the **buffering subsystem**. To export to file, it is required to subsequently use `buffer export`
- Renamed `"devices"` field from `> start; stop; event` commands to `"id"` to be in-line with the other packets' schema
- Renamed `"data_lost_count"` Data Packet key to `"samples_lost"`
- Renamed the Data Packet's packet time-of-arrival key from `"timestamp"` to `"received_at"`, to avoid confusion with the per-sample `"timestamps"` array. `"received_at"` is the host's Unix epoch arrival time; `"timestamps"` is the device-derived per-sample series
- Data Packet `"data"` channels are now emitted in a stable, deterministic order instead of a randomized one
- Changed `"timestamps"` to be relative to the acquisition start time instead of Unix Epoch
- `on50`, `on60` renamed to `50` and `60` in the CLI arguments
- `> configure imu --acc-range` now takes a plain number for readability, and offers only `8` and `16`, defaulting to `16`. The firmware reads the IMU through its 20-bit high-resolution FIFO, which pins sensitivity to one step size per IMU part: a narrower range buys no resolution, and below ±8 g it only clips
- Reworked the device lifecycle (see [here](#device-lifecycle))
- Improved BLE robustness in the connection process
- Removed `BioPoint_v1_0`, `BioPoint_v1_1`, etc. in favor of a unified `BioPoint` device type. `info` contains the `firmware_version` and `hardware_version` fields (new firmware only).
- Sending commands (configure, etc.) without a device returns an `error` instead of an error log
- `download-memory` has been changed to a device-blocking operation. Upon completion, it returns a `download-memory` response. A timeout or fail returns a `error` response.
- **Breaking:** `--tcp-out` now **binds** a TCP port and lets any number of clients connect to subscribe to the data stream, instead of connecting outward to a single fixed sink. Each subscriber is served independently — a slow or disconnected consumer no longer affects the others. Connect to it to receive data (e.g. `nc <ip> <port>`).
- TCP output records are now newline-delimited JSON, so streaming clients can split the byte stream into individual packets.
- Moved `start_time` out of a Start Time packet's `data` channels to a top-level `start_time` field
- TCP input replies are now newline-delimited, as the data output stream already was, so a client can frame consecutive replies instead of receiving `{...}{...}`

### Removed

- Removed `> serial` due to the new `> download-memory` command
- Removed "Max" from BleTxPower options
- CSV publisher has been removed. It is now a thin hook onto the buffering subsystem in an export-only manner using `> buffer export`.
- Removed deep sleep command as it is now obsolete
- Removed the `> command` subcommand
- Removed `> configure imu --gyro-range`, along with the `gyro_range` field in device `> info` and the matching HDF5 attribute. The firmware reads the IMU through its 20-bit high-resolution FIFO, which pins gyroscope full scale per IMU part no matter what that field is set to — selecting a narrower range bought no resolution and did not change the range delivered. The pinned full scale for each part is documented in the device spec sheet (§6.1, Packet Structure); the IMU part itself is still reported, as `chip` in device `> info` and on the exported `imu` group. Only 2.0.0 pre-releases ever exposed this setting
- Removed the `accel_range` HDF5 attribute on the exported `imu` group. Full-scale selection does not change the step size the high-resolution FIFO delivers, so it is not needed to interpret the data; the setting is still reported in device `> info`
- Removed `completed` from the acquisitions reported by `> buffer list` and `> buffer info`. It only ever flipped when the _next_ acquisition started, so a stopped acquisition was indistinguishable from a running one and the field could not be used for what it looked like it meant

### Fixed

- A Start Time packet whose datetime does not exist no longer crashes the bridge. A device whose real-time clock came up wrong (an impossible date, or an hour skipped by a daylight-saving change) took down the connection to that device; it is now reported as `"status": "invalid_datetime"` on the packet, with no `start_time`, and the acquisition keeps recording
- Fixed potential issues in the memory download when Status Updates were enabled. Bridge now temporarily disables status update during the download and restores them after.
- The first packet of a sensor stream no longer reports `sample_rate: 0.0`. The rate takes two samples to measure; until then the field is now absent rather than zero, so a consumer reading it off the first packet has nothing to divide by
- Unrecognised commands now answer on stdout with an `Error` object, like every other failure. The diagnostic went only to stderr as human-readable text, so a client waiting on stdout for a reply — the documented way to drive the REPL — waited forever on a typo. `help` still prints its text to stderr and is not wrapped in an error
- `samples_lost`, `timestamps` and `data` are no longer marked `required` by the schema exported from `> schema`. All three are omitted when empty — `samples_lost` on every healthy packet — so anyone generating a strict parser from that schema, which the docs recommend, rejected the entire data stream
- Every channel the bridge emits is now declared in the exported `BioChannel` schema: `memory_used_kbytes`, the Start Time date parts (`year` through `second`), and the flash self-test diagnostics (`bad_page_index`, `bad_page_total`, `test_progress`). Code generated from `> schema` had no type for channels the device sends on every status update. The names on the wire are unchanged
- Various TCP input improvements
- Various UDP output fixes and improvements
- Fixed the Data Packet `sample_rate`, which read systematically low
- Fixed PPG conversion factors and added real-time update of PPG parameters
- Fixed Memory download sample timestamps
- Fixed the program hanging on `exit`/`quit` (requiring Ctrl-C) when `--tcp-out` was active
- Fixed a side-effect where sampling rates could get reset to defaults sometimes after starting an acquisition
- Fixed HDF5 and CSV export failing on Windows when the device's ID is its MAC address dur to colon characters. Characters that are reserved on any platform are now replaced with `_` in the filename; the ID is still recorded verbatim in the HDF5 `device_name` attribute
- Fixed CSV exports potentially putting their columns in a different order on every run. Column order is now the canonical channel order (`ecg`, `emg`, `eda`, `imu`, `ax`…`qz`, `ppg`…)
- Fixed two acquisitions that start within the same second exporting to the same filename, where the second silently overwrote the first. The later one now gets a numbered suffix
- Fixed a failed HDF5 export destroying the file left by a previous successful export of the same acquisition
- Various fixes related to `> dfu` to improve robustness

### New packet structure (PPG)

```json
{
  "device": "BioPointV1_3",
  "id": "default-1",
  "mac": "00:11:22:33:44:55:66",
  "packet_type": "ppg",
  "data": {
    "g": [
      8133.8832600000005,
      ...,
      8133.742590000001
    ],
    "b": [
      8066.9243400000005,
      ...,
      8067.768360000001
    ],
    "r": [
      8057.780790000001,
      ...,
      8057.5776000000005
    ],
    "ir": [
      8075.4739500000005,
      ...,
      8074.629930000001
    ]
  },
  "timestamps": [
    1758673309.48,
    ...,
    1758673310.2
  ],
  "samples_lost": 0,
  "sample_rate": 42.39877719866005,
  "status": "ok",
  "received_at": 1758673310.618
}
```

### Events

Events are externally generated, currently either via button or software (BLE command). They can be used in live trials to mark something in time in sync with other sensors. They are treated much like other sensors.

The following event types are defined, and are encoded with the packet's `data` field. The timestamp is the time at which the event occured, just like all other sensors.

- 0: null event (should never occur)
- 1: button event
- 2: software event

```json
{
  "device": "BioPointV1_3",
  "id": "default-1",
  "mac": "00:11:22:33:44:55:66",
  "packet_type": "event",
  "data": {
    "event": [1]
  },
  "timestamps": {
    "event": [1758673309.48]
  },
  "samples_lost": {
    "event": 0
  },
  "sample_rate": 0,
  "status": "ok",
  "received_at": 1758673310.618
}
```

### Device lifecycle

In previous sifibridge versions, devices had an immutable name (BioPoint*v1_3, SiFiBand, etc.). To handle multiple devices at once, sifibridge proposed \_managers*, which were basically a software abstraction with a user-defined name to interact with a device.

They were created with `> new <manager name>` and deleted with `> delete`. After creation, the user needed to `> connect` to a device. In short, it was a 2-step workflow.

The new firmware supports _custom naming_, and devices expose their generic, unique name in the advertisement. This means that devices can be differentiated even with the same user-facing _BLE local name_. This allowed us to make the manager transparent.

**The changes.** `new` and `delete` were removed from the CLI. `connect`ing to a device will create a manager and connect to the device. `disconnect`ing will disconnect and delete the manager.

At the same time, the commands include more information about the device:

```json
> connect
{
  "connect": {
    "id": "C2:EC:EF:30:0D:10",
    "name": "my_biopoint",
    "device": "BioPointV1_3",
    "connected": true,
    "mac": "C2:EC:EF:34:0E:00"
  }
}
```

where `id` is the manager's ID, `name` is the device's BLE local name, `device` is the device type, and `mac` is the device's MAC address (UUID on MacOS).

As for `list devices`:

```json
> list devices
{
  "list": {
    "devices": [
      {
        "id": "C2:EC:EF:34:0E:00",
        "name": "my_biopoint"
      }
    ]
  }
}

```

Devices can be `select`ed both via **ID** or **name**. Same for `buffer` commands.

## [1.4.0] - 2025-07-20

This release adds a new command to the REPL to download to CSV and makes the BLE handling more robust.

### Added

- `download-memory` command in the REPL to download the device's onboard memory to CSV files. Supports BLE and serial download.

### Fixed

- Improved the robustness of BLE handling

## [1.3.4] - 2025-04-02

This release allows Linux users to select a specific bluetooth adapter. This feature has only been tested on a Ubuntu system using `bluez`.

### Added

- **Linux only**: setting the `SIFIBRIDGE_BLE_ADAPTER` environment variable to a bluetooth adapter (e.g., `hci0`) will make sifibridge prioritize using that adapter, falling back to the first found adapter otherwise.
- Added support for serial download to CSV

### Fixed

- Improved the robustness of CSV publisher

## [1.3.3] - 2025-03-14

This release changes the Linux compilation runner.

### Changed

- Changed GitHub runner from `ubuntu-latest` to `ubuntu-22.04` for compatibility

## [1.3.2] - 2025-02-11

This release allows to connect to arbitrarily-named SifiBands and BioPoints.

### Added

- `show` shows the MAC address.

### Changed

- Bridge is able to connect and detect the device type for any Sifiband/BioPoint versions.

### Fixed

- Fixed temperature packets not being generated with SiFiBand
- Fixed an issue with Sifiband type detection

### Known issues

- To monitor: whether the missing printed messages issue is 100% fixed.
- M2/M3-based Macs seem to have much lower BLE throughput than expected, leading to lost data (`lost_data_count` key of packets).
- Some computers seem to have high latency when restarting `sifibridge`.

## [1.3.1] - 2025-02-02

This release implements some security fixes.

### Added

- Upon startup and when `connect`ing or `list ble`ing, an error message is sent to `stderr` if BLE is off.

### Changed

### Fixed

- Fixed the error message returned when `select`ing an inexisting device.
- Added checks to ensure a connection cannot be stolen (e.g., `connect BioPoint_v1_3; new device2; connect BioPoint_v1_3`).
- Fixed a bug where without `-p`, some response messages would not be printed on screen.
- Archer TX50E (Intel chipset) SiFiBand connection issues were fixed with a SiFiBand firmware update.

### Known issues

- To monitor: whether the missing printed messages is 100% fixed.
- M2/M3-based Macs seem to have much lower BLE throughput than expected, leading to lost data (`lost_data_count` key of packets).
- Some computers seem to have high latency when restarting `sifibridge`.

## [1.3.0] - 2024-12-15

This release adds many new features to SiFi Bridge, a built-in Lua plugin system, DFU, shell completion script generation, verbose flags. It also contains some formatting changes made for consistency and robustness.

### Added

- Lua plugins are now supported in the REPL with `>>> plugin -[source] path/to/plugin.lua`. They apply to the _active_ device only and can receive data either from biosensors (EMG, ECG, etc.) or from other plugins.
- ̀`sifibridge completion <SHELL>` commands to generate CLI autocompletion scripts.
- `sifibridge ble upgrade [...]` command to upgrade a device's firmware.
- `-v[...]` verbose flag added to show internal logs.
- Added a "connected" field to `>>> show`.
- Added progress indicators for the `sifibridge ble analyze` suite of commands
- Temperature values are now treated as a first-class BioSensor, meaning it can be used with all publishers and plugins.

### Changed

- A "new" response is sent upon startup, in response to sifibridge creating a default device.
- Responses are now sent with a more robust format: `{"response_type": {<payload as before>}}`.
- Battery field in status packet renamed to `"battery_%"`.
- `>>> show` now includes more information, such as `"battery_%"` and `"memory_used_kbytes"`.
- BioArmband has been renamed to SiFiBand.
- Timestamps now use the local time instead of UTC.
- All serialization is now in snake_case, **except** the device type field (BioPointV1_3, SiFiBand)
- PPG values are now scaled in nA instead of pA

### Fixed

- CSV publisher now handles multiple devices properly
- Fixed a regression with BioPoint_v1_0

### Known issues

- Archer TX50E Bluetooth adapter currently does not work with BioArmband since a recent driver update (tested on PopOs 22.04 and Windows 11).
- M2/M3-based Macs seem to have high latency with SiFiBand.
- Some computers seem to have high latency when restarting `sifibridge`.

## [1.2.1] - 2024-11-14

### Added

### Changed

### Fixed

- Connect by UUID/MAC now works again.

### Known issues

Archer TX50E Bluetooth adapter currently does not work with BioArmband since a recent driver update (tested on PopOs 22.04 and Windows 11).

## [1.2.0] - 2024-10-14

This release adds a new cli commands to Bridge, new data output formats as well as some fairly major internal changes, resulting in a better overall experience.

### Added

- `--csv-out` to save data packets into csv files, which are created by Bridge itself and named with the following template: `<device-name>_<yyyy-mm-dd-hh-mm-ss>_<channel>.csv`
- `--udp-out` to send data packets to a specified UDP socket.
- Added the `sifibridge ble analyze` subcommand to analyze some aspects of SiFi devices at runtime.

### Changed

- SiFi Bridge output now differentiates between _input responses_ and _data packets_. _Input responses_ are always sent to the **same transport** as the input transport, while _Data packets_ are only sent to the **output transport** (eg CSV, UDP, etc.).
- The concept of _managers_ has been reverted back to _devices_ for clarity.
- `--tcp-out` **no longer binds a port**. Now, `sifibridge` connects as a **client** to the specified IP address.
- The LSL integration has been majorly reworked, now supporting dynamic reconfiguration of streams as devices are reconfigured.
- Updated inline documentation strings.

### Fixed

### Known issues

Archer TX50E Bluetooth adapter currently does not work with BioArmband since a recent driver update (tested on PopOs 22.04 and Windows 11).

## [1.1.1] - 2024-09-19

### Fixed

- Fixed a regression which could prevent some command output from showing and increased CPU usage

## [1.1.0] - 2024-09-18

This release adds a few new cli commands to Bridge, as well as some more performance and safety features.

### Added

- `--lsl` flag to enable LSL output of **data packets**. Status packets are still delivered via the chosen output transport and so are response packets from the REPL
- `ble latency` to do a `Low Latency` packet latency test (only supported on latest BioPoints as of now)
- `ble throughput` to test the full-duty data throughput of a device
- `ble command` to send a command from the cli entry

### Changed

- Quaternions are now called `qw, qx, qy, qz` (previously `w, x, y, z`)
- Quaternions are now normalized

### Fixed

- Fixed a few minor bugs

### Known issues

Archer TX50E Bluetooth adapter currently does not work with BioArmband since a recent driver update (tested on PopOs 22.04 and Windows 11).

## [1.0.0] - 2024-08-15

Finally, SiFi Bridge is at a point where it is convenient and stable enough to be released officially as 1.0.0!

This release marks a major leap in both ease-of-use and documentation accessibility of SiFi Bridge and we would be grateful for users to open issues directly in this repo for any suggestions or bugs encountered.

### Added

- CLI entry subcommands for one-shot operations
- LabStreamingLayer integration
- REPL inline documentation
- Bridge will now send back an acknowledgement (and status) response whenever a manager command or a device command is sent

### Changed

- The old REPL commands API is completely scrapped in favor of the subcommand REPL API
- It is no longer possible to chain multiple subcommands in a single prompt
- Accelerometer data is now in m/s² (previously in g's)
- PPG data is now in lm (previously raw sensor value)

### Fixed

- Fixed a bad handling of stdin, which caused incredibly high memory consumption when Bridge was used alongside Python
- Fixed MacOS UUID and Win/Lin MAC Address which were reversed
