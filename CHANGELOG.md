# Changelog

## 0.1.0 · 2026-09-13

First public version.

A keyword-triggered card book for companion agents: one Markdown card per person, event, place, thing or in-joke, written into the prompt by a gateway or a Claude Code hook when the conversation mentions it. Installed from GitHub; there is no PyPI package.

### Added

- **Card format**: Markdown with YAML frontmatter, one card per subject. Kinds `people`, `event`, `place`, `thing`, `slang` and free-form `entry`, decided by the directory. Forgiving frontmatter parsing; unknown headings are preserved. Directory and section names are configurable per vault through `kinds.yaml`.
- **Matching**: keyword, alias and title matching over the current message plus the last `scan_depth` turns; `secondary.all` / `any` / `not` conditions; one level of `refs`; extra weight on the current message; a character budget that always lets the top card through; per-file fingerprint caching.
- **Gateway** (`lorecards gateway`): a proxy in front of an OpenAI-compatible or Anthropic Messages API that injects matching cards into the prompt, streaming included. Works with any client that lets you set a base URL. Upstream credentials pass through untouched and unlogged; if injection fails, the request is forwarded unmodified.
- **Dedupe**: a per-conversation ledger (`<vault>/.lorecards/injections.json`) keeps the same card from being injected, and billed, on every consecutive turn. Tunable with `--reinject-after`. Conversations are identified by `X-Lorecards-Conversation` or a fingerprint of how the conversation opened, and by `session_id` in the Claude Code hook. A client that trims its history starts a new count instead of silencing a card.
- **Web editor and HTTP API** (`lorecards ui`): one dependency-free page for writing cards (forms built from each kind's schema, keyword chips, try-a-sentence, recently surfaced, health check, import/export, archive and restore), plus the JSON API it is built on. Works on a phone and installs as a PWA; makes no external requests. Shown in English or Chinese following the browser, or chosen with `?lang=en` / `?lang=zh`. Beyond localhost a `--token` is required.
- **Guards**: the editor API checks `Host` and `Origin` and requires `X-Lorecards: 1` on writes, so another browser tab cannot reach a localhost vault. The gateway takes its own `--token` (sent as `X-Lorecards-Token`, never the upstream's `Authorization`), requires one beyond localhost, and refuses any request carrying an `Origin` header. The dedupe ledger is written under a file lock.
- **Hit log**: each surfacing is recorded in `hits.jsonl`, including the first 200 characters of the triggering message; `--no-log` on `gateway`, `hook` and `ui` turns it off.
- **Private sections**: sections named in `private_sections` (default `correspondence`) stay on the card and stay editable, but are never matched on and never injected.
- **MCP server** (`lorecards-mcp`, stdio or streamable HTTP) with `write_card`, `read_card` and `list_cards`, the writing end. There is no recall tool: surfacing is done by the gateway and the hook. Works with the `mcp` SDK 1.x and 2.x.
- **Claude Code hook** (`lorecards hook`) for `UserPromptSubmit`, so cards surface on every turn without a tool call. Reads recent turns from the transcript when the hook payload points at one, and never blocks a prompt.
- **CLI**: `try`, `list`, `read`, `check`, `init`, `import`, `export`, `hook`, `ui`, `gateway`.
- **SillyTavern lorebook import/export**, including `selectiveLogic` mapping and verbatim preservation of fields lorecards does not interpret.
- Optional `[zh]` extra for jieba segmentation; without it, matching falls back to substring search plus whitespace and punctuation tokens.
