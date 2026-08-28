# pixel98

[English](README.md) | [繁體中文](README.zh-TW.md)

A Windows 98–inspired image resolution simulator. Compare **140p–1080p** visually, upload your own images, and experience resolution changes directly in the browser—no install, no backend.

## Features

- Simulate vertical resolutions: 140p, 240p, 360p, 480p, 720p, 1080p
- Full-screen pixelated upscale preview via Canvas
- Upload a local image (processing stays in the browser)
- Multilingual UI: Traditional Chinese, Simplified Chinese, English, Japanese, German, French
- Draggable Win98-style info window (minimize / maximize)

## Quick start

Open the project with any static file server from the repo root:

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Then visit `http://localhost:8080` in your browser.

> Opening `index.html` via `file://` may work for the local default image, but a local HTTP server is recommended.

## How it works

1. Draw the source image into a low-resolution offscreen canvas (object-cover, height = selected “p”).
2. Scale that result up to the viewport with nearest-neighbor sampling (`imageSmoothingEnabled = false`).
3. The result approximates how the same picture looks when rendered at a lower vertical resolution and stretched to fill the screen.

## Project layout

```
pixel98/
├── index.html                 # App (HTML / CSS / JS)
├── assets/morella-castle.jpg  # Default image (local)
├── README.md                  # English
├── README.zh-TW.md            # Traditional Chinese
└── LICENSE                    # GPL-3.0
```

## Default image

The bundled default photo is a medieval castle in Morella, Spain, from [Wikimedia Commons](https://commons.wikimedia.org/) under **CC0 1.0**. Stored locally as `assets/morella-castle.jpg`.

## License

[GNU General Public License v3.0](LICENSE)
