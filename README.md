# GlassRAID — Interactive CLI & Plate Inspector

Production-grade browser build of [**GlassRAID**](https://github.com/hemanth2607-cyber/glassraid) (Code Olympics Winter 2026 · Sprint lane), styled with a Swiss split warm-paper + dark-terminal workspace.

Runs the **exact unmodified [`glassraid.py`](glassraid.py)** (commit `12116208c06dc2b4e37eebc8bf2cba7482f3eec4`, SHA-256 `20aa266622e431f978c15e4f4181c2c4f92c2fe7036d0440e051434bea5f842c0`) inside your browser via **Pyodide** (WebAssembly). Hosted separately so the main Sprint repo stays pure (`300/300` counted lines, stdlib only).

## Live URL

https://hemanth2607-cyber.github.io/glassraid-demo/

## Features

- **Real `xterm.js` terminal (`xterm.js 5.5` + `FitAddon`):** full character-grid terminal emulator (same engine as VS Code) with blinking block cursor, ANSI colors, selection/copy/paste, `ArrowLeft`/`ArrowRight` inline editing, `Ctrl+C`/`Ctrl+L`/`Ctrl+U`/`Ctrl+W`/`Ctrl+A`/`Ctrl+E`, `ArrowUp`/`ArrowDown` history, `Tab` completion, `&&` / `;` chaining, and `python3` interactive REPL (`code.InteractiveConsole` with `glassraid` pre-imported).
- **Direct cloud Linux VM option:** linked to [GitHub Codespaces](https://codespaces.new/hemanth2607-cyber/glassraid) for judges who want a full remote Linux shell with `git`, `bash`, `unittest`, and `sprint_count.py`.
- **Command guidebook (left panel):** concise reference of every subcommand, key flags (`--percent 30.1` = 77 rows, `--percent 30.5` = 78 rows fail, `--contiguous`, `--seed 42`), and raw-byte container attack helpers (`corrupt truncate|flip|delbyte|flipcrop`).
- **Workspace shell:** `ls`, `tree`, `cat`, `sha256sum`, `cmp`, `diff -r`, `cp`, `mv`, `rm -r`, `mkdir`, `upload`, `download`, `help`, `clear`.
- **Plates & Files tab:** live pixelated preview of every `.png` in `~/workspace` (with an explicit broken-wrapper notice when raw PNG bytes are corrupted), plus a full file table with SHA-256 prefixes and one-click download.
- **`glassraid.py` tab:** inspect or download the exact verbatim source file powering the sandbox.

Everything runs locally in your browser — nothing is uploaded to any server.
