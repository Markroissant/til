# Cutting CLI token overhead in coding agents

Tested on 2026-11-13 on Windows 11 using a 9-type CLI output corpus (110,027 `o200k` tokens) and end-to-end `claude -p` tasks.

## Problem

Verbose shell outputs, fixed system prompts, and unused MCP/skill definitions inflate per-turn context size and API cost in long coding-agent sessions.

## Findings

- `rtk` 1.2.0 compressed the 110,027-token corpus to 34,525 tokens (-68.6%): `git diff` -92%, `git status` -83%, `ls` -75%, and Python logs -97%.
- In end-to-end Sonnet tasks (8 facts per answer), combining `rtk` 1.2.0 with `context-mode` 2.1.10 lowered median cost from 0.216 USD (baseline) to 0.185 USD (-14%) while scoring 8/8 on all runs.
- Silent CLI flags cut output without extra tools: `robocopy` 596 to 1 token, `git commit -q` 78 to 0, and `pip install -q` 385 to 42.
- Trimming global instructions from 32.6 KB to 20.2 KB (-38%), disabling unused skills/agents, and cleaning duplicate MCP entries lowered fixed per-turn input from 73,693-73,923 to 55,781-61,604 tokens (-17% to -24%).

## Limitations

- The end-to-end sample is small: 3 runs for the combination against 5 baseline runs. `rtk` alone (2 runs) stayed at the baseline median of 0.216 USD, so a smaller corpus did not translate directly into lower cost.
- `rtk` hooks only rewrite Bash commands (not PowerShell) and break commands if `rtk` is missing from `PATH`.
- Proxy-based compressors (`headroom` 0.44.0 at 0.31 USD, `billion-context` 0.1.213 at 2.314 USD) disrupted prompt caching and raised cost above the 0.216-0.256 USD baseline.
- `ffmpeg -loglevel error` drops `loudnorm` QA metrics; `-hide_banner -nostats` is safer (1,580 to 833 tokens).
