<div align="center">

# Discord Quest Simulator

**Simulates game activity and completes video quests to claim Discord Quest rewards without installing games.**

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-black)
![Language](https://img.shields.io/badge/Python-3-black)
![License](https://img.shields.io/badge/License-MIT-black)

</div>

## What it does

- **Simulate gameplay quests:** Runs lightweight simulated process names matching Discord detectable games to earn play rewards.
- **Complete video quests:** Reports watch progress directly through the local Discord debug port for trailer and video tasks.
- **Zero credential sharing:** Interacts with your active local desktop session without reading, copying, or storing Discord tokens.
- **Cross-platform support:** Operates on Windows, Linux, and macOS with native desktop scripts and one-line installers.

## Quick start

Install with a single command for your operating system:

```bash
# Linux
curl -fsSL https://raw.githubusercontent.com/IamOumarIbrahim/discord-quest-simulator/main/install.sh | bash

# Windows (PowerShell)
irm https://raw.githubusercontent.com/IamOumarIbrahim/discord-quest-simulator/main/install.ps1 | iex
```

To run manually from source:

```bash
git clone https://github.com/IamOumarIbrahim/discord-quest-simulator.git
cd discord-quest-simulator
python3 quest_runner.py
```

Prerequisites: Python 3 with the standard Tkinter graphical user interface (GUI) package.

## Usage

The table lists the tools included in this repository.

| Tool | Target Quest Type | Interface |
|---|---|---|
| `quest_runner.py` | Play game for 15 minutes | Graphical desktop app |
| `video_quest.py` | Watch video or trailer | Command line interface |
| `discord_console_completer.js` | Direct client injection | Webpack console script |

### 1. Gameplay Quests

1. Accept the quest inside the Discord desktop client.
2. Launch `quest_runner.py` or open **Discord Quest Runner** from your application menu.
3. Search for the target game and double-click to add it to your selection list.
4. Click **Start** to spawn the simulated process window and wait for the required duration.
5. Claim your reward in Discord and click **Stop all**.

### 2. Video Quests

1. Accept the video quest inside Discord.
2. Execute the automated video runner:
   ```bash
   python3 video_quest.py --launch
   ```
3. The script launches Discord with remote debugging enabled and streams progress to completion.
4. Claim your reward in Discord once the terminal outputs completion status.

<details>
<summary>CLI options, troubleshooting, and uninstallation</summary>

### CLI Options for `video_quest.py`

| Flag | Description | Default |
|---|---|---|
| `--list` | List available video quests and current progress | n/a |
| `--launch` | Automatically launch or restart Discord with debug flags | `False` |
| `--name <query>` | Filter completion to quests matching a specific substring | n/a |
| `--port <port>` | Remote Chrome DevTools debug port | `9222` |

### Troubleshooting

- **Missing Tkinter on Linux:** Install the distribution package using `sudo apt install python3-tk` (Debian/Ubuntu), `sudo pacman -S tk` (Arch Linux), or `sudo dnf install python3-tkinter` (Fedora).
- **Video Quest Timing:** Discord server validation requires watch intervals to match elapsed time since quest acceptance. If a video reports incomplete, wait two minutes and rerun.
- **Reverse Engineering Notes:** See [docs/TECHNICAL.md](docs/TECHNICAL.md) for detailed analysis of Discord native game scanners and RPC mechanisms.

### Uninstallation

- **Windows:** Run `& ([scriptblock]::Create((irm https://raw.githubusercontent.com/IamOumarIbrahim/discord-quest-simulator/main/install.ps1))) -Uninstall`
- **Linux:** Run `curl -fsSL https://raw.githubusercontent.com/IamOumarIbrahim/discord-quest-simulator/main/install.sh | bash -s -- --uninstall`

</details>

## License

Released under the [MIT License](LICENSE).
