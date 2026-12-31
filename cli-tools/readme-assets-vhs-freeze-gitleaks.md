# Terminal GIFs, code screenshot contrast, and pre-push secret scans on Windows

Tested on 2026-12-26 (Windows 11, Ryzen 5 5600G, Python 3.14.6, Node 26.5.0, ffmpeg 8.1.2).

## Problem

README visuals and badges often break across Windows setups, fail WCAG contrast, or miss leaked credentials before push.

## Findings

- `vhs` 2.0.1 ran natively on Windows (with `ffmpeg` 8.1.2 in `PATH`, no manual `ttyd`), rendering a 900x360, 4.44s (111-frame, 8,919 B) terminal GIF in 6.84s (`Dracula` `#f8f8f2` on `#282a36` measured 13.36:1 contrast).
- `freeze` 0.2.2 rendered a 38-line Python file to a 2x HiDPI PNG (2791x2527, 964,364 B) in 1.06s warm. Passing an uninstalled `--font.family` (such as `Cascadia Code`) silently produced a blank PNG with zero error output. On WCAG 7:1 contrast checks, `freeze` `dracula` failed (`#ff79c6` at 5.97:1, `#bd93f9` at 5.90:1), while `github-dark` stayed at or above 7.51:1 (`#e6edf3` 16.02:1, `#ff7b72` 7.51:1).
- `mermaid-cli` 12.2.0 required `PUPPETEER_SKIP_DOWNLOAD=true` and a `puppeteer.json` pointing to local Chrome, exporting a 5-node diagram to SVG in 1.50s (15,673 B) and dark PNG in 1.42s (42,365 B).
- `gitleaks` 8.30.1 scanned a 5-file fixture (4 dummy secrets, 1 clean) in 0.50s (11.1 ms scan), exiting 1 on a dummy `github-pat` while missing dummy AWS and OpenAI patterns.
- `img.shields.io` returned HTTP 200 in 438 ms (1,270 B SVG), whereas the public `github-readme-stats` endpoint returned HTTP 503.

## Limitations

Each tool was tested on small synthetic fixtures. `gitleaks` relies on regex and entropy rules rather than exhaustive secret detection, and self-hosted `github-readme-stats` was not tested.
