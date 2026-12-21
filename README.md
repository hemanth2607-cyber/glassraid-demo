# GlassRAID Live Browser Demo

Interactive GitHub Pages demo for [**GlassRAID**](https://github.com/hemanth2607-cyber/glassraid) (Code Olympics Winter 2026 · Sprint lane).

Runs the **exact unmodified [`glassraid.py`](glassraid.py)** (copied verbatim from commit `12116208c06dc2b4e37eebc8bf2cba7482f3eec4`, SHA-256 `20aa266622e431f978c15e4f4181c2c4f92c2fe7036d0440e051434bea5f842c0`) inside your browser via **Pyodide** (WebAssembly). Hosted in its own repository so the main Sprint submission repo remains pure (`300/300` counted lines, stdlib only).

## Live URL

https://hemanth2607-cyber.github.io/glassraid-demo/

## What you can try

- Pack the built-in sample folder, drag & drop your own files, or open an existing GlassRAID `.png` cartridge.
- Attack the cartridge with one click: 20% scattered wipe, 20% contiguous wipe, 77-row max wipe (`30.2%`), 78-row over-limit wipe (clean failure), 25% truncation, 20 random `IDAT` bit flips, 1-byte mid-stream deletion, or vertical flip + 50-row crop.
- Inspect the live PNG comparison, `64×255` heat-strip (`white` = data OK, `gray` = parity OK, `black` = lost), and ASCII health bar.
- Unpack & verify SHA-256 (download recovered files individually), repair in place (check byte-identical restoration), or run the full 6-mode `demo`.

Nothing is uploaded to any server — everything runs locally inside your browser.
