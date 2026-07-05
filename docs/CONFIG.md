# Configuration Reference

<!-- AUTO-GENERATED: generated from llm.config.json and sources.json on 2026-07-05 -->

## LLM Provider (`llm.config.json`)

Choose one provider. The file is at the project root.

| Provider | Cost | Requirement | Use case |
|----------|------|-------------|----------|
| `claude-cli` (default) | $0 | Local Claude Code subscription (`claude login` once) | Local machine only, recommended |
| `api` | Per usage | OpenAI-compatible API key | Any machine, remote-friendly |

### Example: `claude-cli`

```json
{ "provider": "claude-cli" }
```

### Example: `api`

```json
{
  "provider": "api",
  "api": {
    "base_url": "https://api.deepseek.com",
    "api_key": "sk-...",
    "model": "deepseek-chat"
  }
}
```

You can also set the key via the environment variable named in `api_key_env` (default `LLM_API_KEY`).

## Sources (`sources.json`)

| Field | Type | Description |
|-------|------|-------------|
| `fetch.recent_days` | integer | How many days of news to keep (default `7`). |
| `industries` | array | 12 sectors with `key`, `name`, and `accent` color. |
| `sources` | array | RSS/Atom sources. Each item has `name`, `hint` (sector key), `type`, and `url`. |
| `redline_keywords` | array | Keywords used to filter out gambling, prediction markets, crypto, and adult content. |

### Adding a Source

Add one object to the `sources` array:

```json
{
  "name": "Example Media",
  "hint": "ai",
  "type": "rss",
  "url": "https://example.com/feed.xml"
}
```

#### Real example: 彭博社最新报道

```json
{
  "name": "彭博社最新报道",
  "hint": "macro",
  "type": "rss",
  "url": "https://bbg.buzzing.cc/feed.xml"
}
```

This feed is a standard Atom feed generated from Bloomberg articles with Chinese titles. `fetch.py` parses it without any custom code.

Valid `hint` values correspond to `industries[].key`: `ai`, `semi`, `robot`, `auto`, `energy`, `bio`, `space`, `security`, `tech`, `consumer`, `macro`, `science`.

<!-- END AUTO-GENERATED -->
