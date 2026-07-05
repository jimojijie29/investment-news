# Contributing Guide

<!-- AUTO-GENERATED: generated from project structure on 2026-07-05 -->

## Development Setup

1. Ensure Python 3.7+ is installed.
2. Clone the repository:
   ```bash
   git clone https://github.com/simonlin1212/investment-news.git
   cd investment-news
   ```
3. No package installation is required — the project uses only the Python standard library.
4. Configure your LLM provider in `llm.config.json`:
   - `claude-cli` (default): requires local Claude Code subscription.
   - `api`: requires an OpenAI-compatible API key.

## Available Scripts

See `docs/SCRIPTS.md` for a full reference.

| Command | Purpose |
|---------|---------|
| `python server.py [port]` | Start the local dashboard server. |
| `python scripts/fetch.py` | Fetch news from all sources into `data.js`. |
| `python scripts/digest.py` | Generate AI key points and translations in `data.js`. |
| `python scripts/build_sources.py` | Rebuild `sources.json` from the tier-1 list and test liveness. |

## Adding or Updating Sources

- Edit `sources.json` to add, remove, or adjust RSS/Atom sources.
- Each source must have `name`, `hint` (sector key), `type`, and `url`.
- Sector keys are defined in `sources.json` under `industries`.

## Code Style

- Use Python 3 standard library only.
- Keep functions focused and files cohesive.
- Use `encoding="utf-8"` for all file I/O and subprocess calls.
- Handle errors explicitly rather than swallowing exceptions.

## Testing

This project does not currently include an automated test suite. Before submitting changes:

1. Run `python -m py_compile server.py scripts/*.py` to verify syntax.
2. Start the server and confirm `http://localhost:8793` loads.
3. Trigger a refresh and verify that `data.js` is updated with both news items and AI points.

## Submitting Changes

- Keep changes atomic and well-described.
- Update relevant documentation in `docs/` if behavior changes.
- Verify no hardcoded secrets or credentials are included.

<!-- END AUTO-GENERATED -->
