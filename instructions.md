# Voice Spectrum Analysis — Setup & Run Instructions

## Requirements

- Python 3.10 or newer
- [uv](https://docs.astral.sh/uv/getting-started/installation/) installed on your machine

---

## Step 1 — Place your audio files

Copy both audio files into the `voice-ai-code` folder (same folder as the notebook):

```
voice-ai-code/
├── voice.wav         ← real human voice recording
├── voiceai.wav       ← AI-generated voice recording
├── requirements.txt
├── instructions.md
└── voice_spectrum_analysis.ipynb
```

---

## Step 2 — Create a virtual environment

Open a terminal in the `voice-ai-code` folder and run:

```bash
uv venv
```

This creates a `.venv` folder in the project directory.

---

## Step 3 — Install dependencies

```bash
uv pip install -r requirements.txt
```

This installs librosa, numpy, matplotlib, scipy, jupyter, and all other required packages.

---

## Step 4 — Launch Jupyter

```bash
uv run jupyter notebook voice_spectrum_analysis.ipynb
```

Your browser will open automatically with the notebook ready to run.

---

## Step 5 — Run the notebook

Inside Jupyter, run all cells in order:

- Click **Kernel → Restart & Run All** in the menu bar, or
- Press **Shift + Enter** on each cell to run them one at a time

The notebook will load your audio files, play them back, and generate all comparison graphs automatically.

---

## Sections in the notebook

| Section | Description |
|---|---|
| 1 | Load audio files and play them back |
| 2 | **Waveform comparison** — overlaid, side-by-side, and difference plot |
| 3 | FFT frequency spectrum — both voices on the same chart |
| 4 | Smoothed power spectral density (Welch method) |
| 5 | STFT spectrograms — time vs frequency energy maps |
| 6 | Mel-frequency spectrograms |
| 7 | MFCCs — timbral texture comparison |
| 8 | Spectral features over time (centroid, bandwidth, rolloff, flatness) |
| 9 | Summary statistics printed to output |
| 10 | Fundamental frequency (F0) pitch tracking |

---

## Troubleshooting

**Wrong filename?**
If your AI voice file is not named `voiceai.wav`, open the notebook and change this line in Section 1:
```python
VOICE_AI_FILE = 'voiceai.wav'
```

**Missing packages?**
Re-run Step 3. Make sure you are in the correct folder before running the command.

**Browser does not open?**
Copy the URL printed in the terminal (starts with `http://localhost:8888`) and paste it into your browser manually.
