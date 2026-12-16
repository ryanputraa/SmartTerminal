# SmartTerminal

A Windows desktop camera app for a kiosk terminal: pick any connected camera, preview it full screen with a live FPS counter, and take snapshots or record video at up to 4K.

This was the first prototype of the SmartTerminal project, written in Python with PyQt5 and OpenCV. The project later moved to the browser as [SmartTerminal Web](https://github.com/ryanputraa/SmartTerminal-Web).

## Features

- **Camera discovery:** lists every DirectShow video device by name (through FFmpeg), so you pick "USB Camera" rather than "device 2". Device names with non-English characters, such as Chinese, are handled without crashing.
- **Resolution picker:** 1080p down to 240p by default, with an "Enable 4K" switch that adds 1440p and 2160p. Switching camera or resolution restarts the stream on the fly.
- **Live preview** scaled to the window with a rolling five-second FPS counter.
- **Snapshots** saved as JPEG or PNG.
- **Recording** to AVI (XVID) at the selected resolution.
- **MJPG capture** for higher frame rates on USB cameras that support it.
- **Launcher screen** with the app's branding and a one-click start; the camera view can return to it at any time.
- **Standalone build:** packaged with PyInstaller into a single `.exe` that runs without Python installed.

## Stack

- Python 3
- [PyQt5](https://pypi.org/project/PyQt5/) for the UI
- [OpenCV](https://pypi.org/project/opencv-python/) for capture, recording and snapshots
- [FFmpeg](https://ffmpeg.org/) for camera discovery
- [PyInstaller](https://pyinstaller.org/) for the Windows executable

## Running from source

Windows only (it uses DirectShow).

1. Install [FFmpeg](https://ffmpeg.org/download.html) and make sure `ffmpeg` is on your `PATH`.
2. Install the Python packages:

   ```bash
   pip install PyQt5 opencv-python
   ```

3. Start the launcher:

   ```bash
   python main_launcher.py
   ```

To open the camera view directly, run `python smart_terminal_camera.py`.

## Building the executable

```bash
pip install pyinstaller
pyinstaller main_launcher.spec
```

The executable lands in `dist/`. Keep `Logo.ico` and `Logo.png` next to it, since the app loads them at runtime. A ready-made build is in `dist/main_launcher.exe` and `SmartTerminal stable.zip`.

## Project layout

```
main_launcher.py          Launcher window
smart_terminal_camera.py  Camera view: discovery, preview, snapshot, recording
main_launcher.spec        PyInstaller build spec
assets/                   Icons
```

## Status

Prototype from August 2025, no longer developed. Its features, plus document scanning and support for more devices, continue in [SmartTerminal Web](https://github.com/ryanputraa/SmartTerminal-Web).
