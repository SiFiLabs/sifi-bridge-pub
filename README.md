# SiFi Bridge

The public-facing SiFi Bridge repository

## Installation

### Quick Install

The install scripts check the downloaded archive against the release's `SHA256SUMS` and stop without installing anything if it does not match. Releases older than 3.0 have no `SHA256SUMS`, so they are installed with a warning instead.

#### Linux/macOS

Run the following command to install the latest version:

```bash
curl -fsSL https://raw.githubusercontent.com/SiFiLabs/sifi-bridge-pub/main/scripts/install.sh | bash
```

By default, this installs to `~/.local/bin`. To install to a different directory:

```bash
curl -fsSL https://raw.githubusercontent.com/SiFiLabs/sifi-bridge-pub/main/scripts/install.sh | INSTALL_DIR=/usr/local/bin bash
```

#### Windows

Run the following command in PowerShell to install the latest version:

```powershell
irm https://raw.githubusercontent.com/SiFiLabs/sifi-bridge-pub/main/scripts/install.ps1 | iex
```

By default, this installs to `$env:LOCALAPPDATA\Programs\SiFiBridge`. To install to a different directory:

```powershell
& ([ScriptBlock]::Create((irm https://raw.githubusercontent.com/SiFiLabs/sifi-bridge-pub/main/scripts/install.ps1))) -InstallDir "C:\Path\To\Install"
```

### Manual Installation

1. Download the appropriate release for your platform from the [Releases](https://github.com/SiFiLabs/sifi-bridge-pub/releases/latest) page
2. Extract the archive (`.tar.gz` for Linux/macOS, `.zip` for Windows)
3. Move the binary to a directory in your PATH
   - Linux/macOS: `~/.local/bin` or `/usr/local/bin`
   - Windows: `%LOCALAPPDATA%\Programs\SiFiBridge` or `C:\Program Files\SiFiBridge`
4. Make it executable (Linux/macOS only): `chmod +x sifibridge`
5. Add the directory to your PATH if needed

### Verifying a download

Each release includes `SHA256SUMS`, the SHA-256 hash of every file in the release, and `SHA256SUMS.minisig`, a signature over it made with the SiFi Labs release key:

```
RWQPCcRwp9iqWrbVQNylR1hb8hw8WqZagPzzv3Nc4on+U8l/lHyCDx52
```

1. Download `SHA256SUMS`, `SHA256SUMS.minisig` and your archive into the same folder.
2. Check the signature with [minisign](https://jedisct1.github.io/minisign/):

   ```bash
   minisign -Vm SHA256SUMS -P RWQPCcRwp9iqWrbVQNylR1hb8hw8WqZagPzzv3Nc4on+U8l/lHyCDx52
   ```

   It must print `Signature and comment signature verified`, and the trusted comment must name the version you downloaded, for example `sifibridge 3.0.0`.
3. Check your archive against the signed hashes:

   ```bash
   sha256sum -c --ignore-missing SHA256SUMS           # Linux
   shasum -a 256 -c --ignore-missing SHA256SUMS       # macOS
   ```

   On Windows, compare the output of `Get-FileHash <archive>` in PowerShell with the archive's line in `SHA256SUMS`.

## CLI

The SiFi Bridge CLI is currently closed-source. The official releases are exposed on this repository in the Releases tab.

For CLI usage, use `sifibridge --help` to see available options and subcommands.

For REPL usage, use `sifibridge -p` followed by `> help` to see the REPL commands help page.

## Python

The [`sifi-bridge-py`](https://pypi.org/project/sifi-bridge-py/) package runs the bridge inside Python and returns samples as numpy arrays. It needs Python 3.11 or later:

```bash
pip install sifi-bridge-py
```

```python
import sifibridge

bridge = sifibridge.Bridge()
device = bridge.connect()          # first SiFi device found
stream = device.subscribe()        # subscribe before you start
device.start()
for packet in stream:
    if packet.packet_type == "ecg":
        print(packet.channels["ecg"], packet.timestamps)  # numpy arrays, volts and seconds
        break
device.stop()
```

Version 3.0 replaced the 2.x package, which drove the `sifibridge` executable, so scripts written for 2.x need porting. The documentation is at [docs.sifilabs.com](https://docs.sifilabs.com/cli).

## Changelog

[CHANGELOG.md](CHANGELOG.md) covers the 3.x releases and every release before 3.0.0. The 2.x line continues with fixes, recorded in [CHANGELOG.md on the `v2` branch](https://github.com/SiFiLabs/sifi-bridge-pub/blob/v2/CHANGELOG.md).

## Troubleshooting

- At the first launch on MacOS devices, you may see a popup stating: "sifibridge cannot be opened because the developer cannot be verified". To fix this (MacOS Sequoia), go into System Settings -> Privacy & Security -> Scroll to "Security" -> Allow sifibridge
