# RTA Pro — Real-Time Frequency Response Analyzer

A lightweight, single-file, zero-dependency browser-based **Real-Time Analyzer (RTA)** built with the Web Audio API and HTML5 Canvas.

🔗 **Live Demo:** [warmoder.github.io/rta](https://warmoder.github.io/rta/)

## Features

- **Real-Time FFT Spectrum Analysis**
  - Selectable FFT sizes: `2048`, `4096`, `8192`, `16384`, `32768`
  - Octave smoothing: Raw, `1/24`, `1/12`, `1/6`, `1/3` oct
  - Adjustable inertia/averaging and `+3 dB/oct` Pink tilt compensation
  - Simultaneous **Live**, **Peak** (infinite hold or decay), and **Average** curves
- **Visualization & Target Curves**
  - View modes: Line + Fill, 1/3 Octave Bars, Line + Bars
  - Reference target curves: **Flat**, **Harman (+4 dB bass)**, **House (Warm)**
  - Frequency range presets (`20–20k Hz`, `20–500 Hz`, `100–8k Hz`, `10–22k Hz`), custom dB scale, frequency band zones, and peak labels
- **Built-in Signal Generator**
  - Pink noise, White noise, Frequency sweep (`20 Hz → 20 kHz`, `5 / 10 / 20 s`), and Sine tone with output gain control
- **Microphone Calibration**
  - Load `.cal` / `.txt` / `.csv` microphone calibration files (REW / UMIK-1 / Dayton format)
- **Snapshots & Export**
  - Save, rename, and overlay multiple measurement snapshots for A/B comparison
  - Export graphs to **PNG** and spectrum data to **CSV**
- **Bilingual UI**: Ukrainian (`UK`) & English (`EN`)

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `M` | Start / Stop microphone |
| `Space` | Pause / Resume analysis |
| `R` | Reset measurements |
| `S` | Take snapshot |
| `F` | Toggle fullscreen |
| `Esc` | Close help modal |

*(Shortcuts also work with the Ukrainian keyboard layout.)*

## Usage

Open the [live version](https://warmoder.github.io/rta/) directly in a modern browser, or download `index.html` and open it locally (note: microphone access requires `https://` or `localhost`).

## License

Licensed under the [GPL-3.0](LICENSE) license.
