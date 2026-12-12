# Axon Body 3 Bodycam Recorder

A Windows screen recorder that adds an Axon Body 3 style bodycam overlay, made for Roblox roleplay (ERLC and similar). Press a hotkey to start recording, press it again to stop and save.

> Fan-made roleplay tool. Not affiliated with, endorsed by, or sponsored by Axon Enterprise, Inc. or Roblox Corporation. "Axon" is a trademark of its owner.

## Features

- **F9 toggle**: first press starts recording and plays a start sound, second press stops, plays a stop sound, and saves.
- **Bodycam overlay**: live timestamp (`2023-02-10 20:59:53 -0800`), `AXON BODY 3 X81517606` line, and a yellow Axon-style logo.
- **Saves to your Videos folder**: `Videos\AxonBodycam`, as `.mp4`.
- **Works alongside Roblox**: it records your screen from outside the game and doesn't touch the Roblox client.

## Requirements

- Windows 10 or 11
- [Python 3.9+](https://www.python.org/downloads/) (tick "Add Python to PATH")

## Install and run

```
git clone https://github.com/YOURNAME/axon-bodycam.git
cd axon-bodycam
run.bat
```

`run.bat` installs the dependencies from `requirements.txt` and starts the app. Or do it manually:

```
pip install -r requirements.txt
python axon_bodycam.py
```

Leave the window open while you play. Press **F9** to start and stop.

## Settings

Edit the top of `axon_bodycam.py`:

| Setting | Default | What it does |
|---|---|---|
| `HOTKEY` | `"f9"` | Start/stop key. Roblox uses F9 for its developer console, so `"f8"` may be nicer. |
| `SERIAL` | `"X81517606"` | Serial number shown in the overlay. |
| `MODEL` | `"AXON BODY 3"` | Model text in the overlay. |
| `FPS` | `30` | Recording frame rate. |
| `MONITOR` | `1` | Which monitor to record (1 = main). |
| `SAVE_DIR` | `Videos\AxonBodycam` | Where videos are saved. |

## Custom sounds and logo (optional)

Put these next to `axon_bodycam.py`:

- `start.wav`: played when recording starts
- `stop.wav`: played when recording stops
- `axon_logo.png`: transparent PNG that replaces the drawn logo

Without them the app uses beeps and a drawn logo. These files are in `.gitignore` so you don't accidentally publish copyrighted media.

## Notes

- Video only, no audio is recorded.
- The `keyboard` library uses a global hotkey, so F9 works while Roblox is focused.

## License

MIT. See [LICENSE](LICENSE).
