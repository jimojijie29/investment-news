# Script Reference

<!-- AUTO-GENERATED: generated from source code on 2026-07-05 -->

This document lists the executable scripts in the `investment-news` project.

## Entry Points

| Command | File | Description |
|---------|------|-------------|
| `python server.py [port]` | `server.py` | Start the local dashboard server (default port `8793`) and expose the `/api/refresh` endpoint. |
| `python scripts/fetch.py` | `scripts/fetch.py` | Fetch the latest news from all sources in `sources.json`, apply redline filtering and time-window cutoffs, and write raw data to `data.js`. |
| `python scripts/digest.py` | `scripts/digest.py` | Read `data.js`, call the configured LLM to generate Chinese "今日要点" (key points) and translate titles, then write the enriched data back to `data.js`. |
| `python scripts/build_sources.py` | `scripts/build_sources.py` | Rebuild `sources.json` from the built-in tier-1 media list and perform liveness checks (optional maintenance tool). |

## Refresh Workflow

The browser refresh button triggers the same sequence as running these two commands:

```bash
python scripts/fetch.py
python scripts/digest.py
```

`server.py` invokes them automatically when it receives `POST /api/refresh`.

## Requirements

- Python 3.7+
- Standard library only (`urllib`, `json`, `xml.etree`, `http.server`, `subprocess`)
- A configured LLM provider (`claude-cli` or OpenAI-compatible API)

<!-- END AUTO-GENERATED -->
