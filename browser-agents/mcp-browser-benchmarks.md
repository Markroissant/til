# MCP and CLI browser benchmarks for coding agents

Tested on 2026-11-19 across 6 neutral tasks: reading a basic page, listing Hacker News, submitting a POST form, adding 3 items in TodoMVC, reading an Indonesian Wikipedia article, and checking bot detection.

## Problem

Browser tools differ sharply in latency and returned text size. Because every byte returned enters the model context (roughly 4 bytes per token), verbose DOM snapshots quickly raise token cost.

## Findings

All 5 open-source headless tools passed 6/6 functional tasks, but total output differed by up to 17x:

- `agent-browser` 0.43.0: 10.9s, 105 KB output (76 KB Wikipedia), 4 bot checks failed, score 85.6.
- `browser-use` CLI 1.0.6: 15.5s, 21 KB output (12 KB Wikipedia), 1 bot check failed, score 84.6.
- Chrome DevTools MCP 1.13.0: 15.7s, 256 KB output, 4 bot checks failed, score 76.7.
- Lightpanda MCP nightly 1.1.0 (Docker): 11.5s, 358 KB output, 6 bot checks failed, score 74.2.
- Playwright MCP 0.0.86: 17.9s, 362 KB output (299 KB Wikipedia), 3 bot checks failed, score 72.1.

In phase 2, attaching to a regular Chrome profile reduced bot-detection failures to 0 across tested extension and remote-debugging tools.

## Limitations

- `browser-use` achieved 21 KB partly because the harness used pre-known JS selectors (`js()` and `cdp()`); exploratory runs on unseen pages require extra inspection steps.
- Remote-debugging modes (`--auto-connect`, CDP, `--wsEndpoint`) trigger a Chrome confirmation dialog that times out after ~8s if unattended, while extension-based relays connect without the prompt.
