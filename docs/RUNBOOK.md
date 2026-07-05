# Runbook

<!-- AUTO-GENERATED: generated from project structure and source code on 2026-07-05 -->

## Quick Start

### From the command line

```bash
cd D:\AI_Tools\finance\investment-news
python server.py
```

Then open `http://localhost:8793` in your browser.

### From the desktop (Windows)

Double-click the **Investment News** shortcut on the desktop. It will start the server in the background and open the browser automatically.

If the shortcut is not present, the underlying launchers are:
- `investment-news.vbs` — starts the server silently (no console window)
- `investment-news.bat` — starts the server in a minimized console window

## Daily Refresh

1. Open `http://localhost:8793`.
2. Click the **⟳** button in the top-left corner.
3. Wait for the spinner to finish. The page will reload automatically.

This runs `fetch.py` followed by `digest.py` on the server.

## Health Checks

| Check | Expected result |
|-------|-----------------|
| Server listening | `curl http://localhost:8793/` returns HTTP 200 |
| Data present | `data.js` exists and contains `window.DATA` |
| AI points present | Each sector in `data.js` has a non-empty `points` array after refresh |

## Common Issues

### `UnicodeDecodeError: 'gbk' codec can't decode byte...` on Windows

This happens when Python decodes subprocess output as GBK instead of UTF-8. Ensure `encoding="utf-8"` is set on all `subprocess.run` calls in `server.py` and `scripts/llm.py`.

### `UnicodeDecodeError` or garbled output when running `fetch.py` / `digest.py` directly on Windows

The Chinese Windows console uses GBK encoding by default. Some scripts contain UTF-8 characters in warning messages that can crash or garble the output. Two workarounds:

- **Recommended**: Run them through the server (`python server.py`) and use the browser refresh button.
- **Alternative**: Set the console encoding before running:
  ```cmd
  chcp 65001
  set PYTHONIOENCODING=utf-8
  python scripts/fetch.py
  ```

### Port 8793 already in use

Either stop the existing process or start the server on a different port:

```bash
python server.py 8794
```

Then open `http://localhost:8794`.

### Refresh button shows "刷新失败"

- Make sure you started the dashboard with `python server.py`, not a static file server.
- Check that port `8793` is reachable and not blocked by a firewall.

### A sector has news but no AI points

The LLM call may have failed for that sector. Re-run digest manually:

```bash
python scripts/digest.py
```

Successfully processed sectors are skipped automatically.

## Stopping the Server

- If running in a visible terminal, press `Ctrl+C`.
- If started from the desktop launcher, find the `python.exe` process running `server.py` in Task Manager and end it.

<!-- END AUTO-GENERATED -->
