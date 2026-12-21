# GlassRAID — Interactive CLI & Plate Inspector

Production-grade browser build of
[**GlassRAID**](https://github.com/hemanth2607-cyber/glassraid) (Code Olympics
Winter 2026 · Sprint lane), styled with a Swiss split warm-paper + dark-terminal
workspace.

Runs the **exact unmodified [`glassraid.py`](glassraid.py)** (commit
`12116208c06dc2b4e37eebc8bf2cba7482f3eec4`, SHA-256
`20aa266622e431f978c15e4f4181c2c4f92c2fe7036d0440e051434bea5f842c0`) inside your
browser via **Pyodide** (WebAssembly). Hosted separately so the main Sprint repo
stays pure (`300/300` counted lines, stdlib only).

## Live URL

https://hemanth2607-cyber.github.io/glassraid-demo/

## Features

- **Dual `xterm.js 5.5` terminals + live Output panel:**
  - **Terminal 1 · Linux (`bash`)** (`judge@glassraid:~/workspace$`) and
    **Terminal 2 · Windows (`PowerShell` syntax)**
    (`PS C:\Users\judge\glassraid>`), switchable between `Both`, `Linux`, and
    `Windows` layouts. Both share one Pyodide virtual filesystem so you can pack
    on Linux and damage/unpack/verify on Windows. (Native cross-platform test
    suites verified `85/85 OK` on both Windows 11 and Linux WSL Ubuntu.)
  - Dedicated **Output** section below the terminals showing the latest command,
    shell, `EXIT` badge, elapsed ms, full stdout/stderr, copy button, and live
    pixelated PNG thumbnails (`plate.png`, `broken.png`, `health.png`).
  - Supports blinking block cursor, ANSI colors, readline editing
    (`Ctrl+C`/`Ctrl+L`/`Ctrl+U`/`Ctrl+W`/`Ctrl+A`/`Ctrl+E`),
    `ArrowUp`/`ArrowDown` history, `Tab` completion, `&&`/`;` chaining,
    `python3` / `python` interactive REPL, and Windows aliases (`dir`, `type`,
    `Get-FileHash`, `fc`, `copy`, `move`, `del`, `md`, `cls`, `py`).
- **Direct cloud Linux VM option:** linked to
  [GitHub Codespaces](https://codespaces.new/hemanth2607-cyber/glassraid) for
  judges who want a full remote Linux shell with `git`, `bash`, `unittest`, and
  `sprint_count.py`.
- **Interactive 7-step spotlight tour:** game-style overlay highlighting each
  section (auto-opens on first visit and hard refresh, auto-scrolls and tracks
  targets via `requestAnimationFrame`, supports wheel scrolling, `←`/`→`/`Esc`,
  and replay anytime via the **Tour** button).
- **Command guidebook (left panel):** concise reference of every subcommand, key
  flags (`--percent 30.1` = 77 rows, `--percent 30.5` = 78 rows fail,
  `--contiguous`, `--seed 42`), and raw-byte container attack helpers
  (`corrupt truncate|flip|delbyte|flipcrop`). Clicking a card types the command
  into the active terminal without auto-running it so you can edit flags or
  press `Enter`.
- **Workspace shell:** `ls`, `tree`, `cat`, `sha256sum`, `cmp`, `diff -r`, `cp`,
  `mv`, `rm -r`, `mkdir`, `upload`, `download`, `help`, `clear`.
- **Plates & Files tab:** live pixelated preview of every `.png` in
  `~/workspace` (with an explicit broken-wrapper notice when raw PNG bytes are
  corrupted), plus a full file table with SHA-256 prefixes and one-click
  download.
- **`glassraid.py` tab:** inspect or download the exact verbatim source file
  powering the sandbox.

Everything runs locally in your browser — nothing is uploaded to any server.
