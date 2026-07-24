# AGENTS.md

Guidance for AI coding agents (Claude Code, Cursor, Codex, etc.) and for human contributors using them in this repository.

This file is the single source of truth for "how to contribute here". `CLAUDE.md` exists for tooling that looks for that filename and points to this file.

## Repository

- **Repo:** personal fork [`wolff-singleton/whatsapp-mcp`](https://github.com/wolff-singleton/whatsapp-mcp), based on [`verygoodplugins/whatsapp-mcp`](https://github.com/verygoodplugins/whatsapp-mcp).
- **`origin` remote:** personal fork. Push local branches here.
- **`upstream` remote:** source fork. Pull shared updates from here.
- **Default branch:** `main`. All PRs target `main`.
- **Releases:** automated via [release-please](https://github.com/googleapis/release-please) — do **not** hand-edit `CHANGELOG.md` or version numbers.

## Local customisations

This is a **personal fork** of [`verygoodplugins/whatsapp-mcp`](https://github.com/verygoodplugins/whatsapp-mcp) (itself a fork of `lharries/whatsapp-mcp`). Local changes are pushed to `origin`, not `upstream`.

- **`personal` branch** — holds all local tweaks (Docker setup, minor adjustments, etc.). This is the working branch for day-to-day use. Push this branch to `origin/personal`.
- **`main` branch** — kept aligned with `upstream/main` unless intentionally maintaining fork-specific commits. Pull upstream updates here, push them to `origin/main`, then rebase `personal` on top:

  ```bash
  git checkout main
  git fetch upstream
  git merge --ff-only upstream/main
  git push origin main

  git checkout personal
  git rebase main
  git push origin personal
  ```

- **Git operations are performed by Codex**, not Claude Code. Claude Code edits working-tree files only; Codex handles staging, committing, and rebasing.
- **Create commits on `personal` only.** Do not commit directly on `main` or any other branch.

## Architecture (read first)

Two components, one repo:

```
whatsapp-mcp/
├── whatsapp-bridge/        # Go bridge — talks to WhatsApp Web via whatsmeow
│   ├── main.go             # REST API + event loop
│   ├── webhook.go          # Outgoing webhook for incoming messages
│   └── store/              # SQLite (whatsapp.db, messages.db) + media — gitignored
├── whatsapp-mcp-server/    # Python MCP server — exposes tools to AI clients
│   ├── main.py             # FastMCP tool definitions
│   ├── whatsapp.py         # DB queries + bridge HTTP client
│   └── audio.py            # FFmpeg helpers
└── .github/                # CI, release, security workflows
```

Data flow: AI client → MCP server (Python) → reads SQLite directly **or** calls bridge REST (`http://localhost:8080/api/*` by default; configurable via `WHATSAPP_API_URL` and `WHATSAPP_BRIDGE_PORT`) → bridge (Go) → WhatsApp Web.

Two SQLite databases:

- `whatsapp.db` — owned by whatsmeow (sessions, contacts, LID map). Treat as opaque.
- `messages.db` — owned by the bridge (chats, messages). Schema is ours.

## Scope rules

Before writing code, check [`ROADMAP.md`](./ROADMAP.md). Anything in "out of scope" should be turned into a polite "won't ship" reply, not a PR.

If unsure whether something is in scope, **open an issue first**. Do not open a PR larger than ~300 LOC without prior discussion.

## PR rules

1. **One concern per PR.** A PR titled "feat: X and also fix Y and refactor Z" gets sent back. Split it.
2. **Conventional commits in the title.** `feat:`, `fix:`, `chore:`, `docs:`, `ci:`, `refactor:`, `test:`, `perf:`. Use `!` (`feat!:`) or `BREAKING CHANGE:` in the body for breaking changes.
3. **Reference an issue** for any `feat:` PR (`Closes #N`). Bug fixes don't strictly require an issue but are easier to review with one.
4. **Update docs in the same PR.** README, `CLAUDE.md`/`AGENTS.md`, or inline tool descriptions if you changed user-visible behavior.
5. **Tests.** Add or update tests for any code you touch in `whatsapp-mcp-server/`. The Go bridge has fewer tests today; matching the existing bar is fine, but don't *remove* coverage.
6. **No drive-by formatting.** Don't reformat files you didn't otherwise change. Keep diffs reviewable.
7. **No new top-level dependencies** without justification in the PR description.
8. **Security-sensitive changes** (auth, file paths, network bind, command exec) get extra scrutiny — call them out in the PR body.

## Local commands

```bash
# Go bridge
cd whatsapp-bridge
go run .                    # dev
go build -o whatsapp-bridge && ./whatsapp-bridge   # release-ish
golangci-lint run           # lint
go test ./...               # tests (sparse today)

# Python MCP server
cd whatsapp-mcp-server
uv sync --extra dev
uv run main.py              # dev
uv run pytest -v            # tests
uv run ruff check .         # lint
uv run ruff format .        # format
```

## PR review and CI

For PR creation, hosted review, CI, and merge readiness, use the installed `babysit` skill (`~/.autovault/skills/babysit/SKILL.md`) as the canonical procedure.

## Environment variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `WHATSAPP_DB_PATH` | `../whatsapp-bridge/store/messages.db` | SQLite path used by the MCP server |
| `WHATSMEOW_DB_PATH` | `../whatsapp-bridge/store/whatsapp.db` | whatsmeow SQLite (LID ↔ phone resolution via `whatsmeow_lid_map`) |
| `WHATSAPP_API_URL` | `http://localhost:8080/api` | Bridge REST endpoint |
| `WHATSAPP_BRIDGE_PORT` | `8080` | Port the bridge binds to |
| `WHATSAPP_BRIDGE_TOKEN` | generated next to `WHATSMEOW_DB_PATH` as `.bridge-token` | Bearer token required for bridge REST calls |
| `WHATSAPP_HUB_URL` | `http://localhost:8767/ui/whatsapp` | AutoHub status/pairing page opened by macOS bridge notifications |
| `WHATSAPP_MEDIA_ROOTS` | `~/.local/share/whatsapp-mcp/outbox` | Path-list of directories allowed for outbound media files |
| `WHATSAPP_ALLOWED_NUMBERS` | unset (full access) | Comma-separated phone numbers (full international form, no `+`/leading `0`) this MCP server instance may read from and send to. When set, all other DMs and **all** groups are hidden. Enforced in `whatsapp.py`; per-instance, so each project/LLM can scope one shared account. |
| `WHATSAPP_ALLOWED_ACCOUNTS` | unset (any account) | Comma/space-separated phone numbers the **bridge itself** may pair with. A QR scan from any other account is rejected in `PrePairCallback`, before credentials are stored. Distinct from `WHATSAPP_ALLOWED_NUMBERS` (which scopes MCP reads/sends, not pairing). |
| `WHATSAPP_DEVICE_NAME` | `whatsmeow` (whatsmeow default) | Linked-device label shown in WhatsApp > Linked Devices. Applied at pair time only (`store.DeviceProps.Os`); re-pair to change |
| `WHATSAPP_MCP_TRANSPORT` | `stdio` | MCP transport to serve clients: `stdio`, `http`, or `sse` |
| `WHATSAPP_MCP_HOST` | `127.0.0.1` | Bind address for the `http`/`sse` transports |
| `WHATSAPP_MCP_PORT` | `8000` | Port for the `http`/`sse` transports |
| `WEBHOOK_URL` | `http://localhost:8769/whatsapp/webhook` | Outgoing webhook for incoming messages (empty falls back to this default) |
| `WEBHOOK_ENABLED` | `true` | Set to `false` to disable outbound webhooks entirely |
| `WHATSAPP_AUTO_DOWNLOAD_MEDIA` | `true` | Automatically download incoming media, including webhook image bytes. `false` keeps webhook metadata/text without `mediaBase64` and leaves downloads to `/api/download` (`download_media`); delayed downloads may fail after media expires. Status messages are stored but never auto-downloaded or forwarded |
| `FORWARD_SELF` | `true` | Whether self-sent messages are forwarded (`getEnvBool` default; set `FORWARD_SELF=false` to disable) |
| `WHATSAPP_PARENT_WATCHDOG_S` | `30` | Stdio parent-liveness poll interval (seconds). Exits when the original parent is gone (POSIX reparent). Soft stdin EOF alone does not exit. |
| `WHISPER_MODEL` | unset | Required model-file path for default whisper.cpp transcription |
| `WHISPER_LANGUAGE` | `auto` | Language for whisper.cpp transcription |
| `WHATSAPP_TRANSCRIPTION_PROVIDER` | `whisper_cpp` | `whisper_cpp` or `openai_compatible`; transcription is opt-in via the tool |
| `WHATSAPP_TRANSCRIPTION_URL` | unset | Required full HTTP(S) endpoint for `openai_compatible`; audio is uploaded here, use loopback to keep it local |
| `WHATSAPP_TRANSCRIPTION_MODEL` | unset | Required model ID for the HTTP provider (e.g. `parakeet`) |
| `WHATSAPP_TRANSCRIPTION_LANGUAGE` | `auto` | HTTP provider language; `auto` omits the language field |
| `WHATSAPP_TRANSCRIPTION_API_KEY` | unset | Optional bearer token for the HTTP provider |

When adding a new env var: document it here, in `README.md`, and in `.env.example`.

## Gotchas (read before editing)

1. **JIDs.** WhatsApp identifies users as `1234567890@s.whatsapp.net` (DM), `123456@g.us` (group), and `<random>@lid` (link-ID, anonymous). The bridge maintains a phone↔LID map in `whatsapp.db.whatsmeow_lid_map`. Many "user is missing" / "messages don't show" bugs trace back to JID-form mismatches. Always think about both forms.
2. **Media files** live under `store/{chat_jid}/` with timestamp + message-ID filenames. Don't hand-construct these paths in client code; use the bridge's `/api/download` endpoint.
3. **Audio.** WhatsApp voice messages must be Opus `.ogg`. The MCP server's `send_audio_message` tool auto-converts via FFmpeg if installed.
4. **History sync** is controlled by the *primary* device (the phone). The bridge can request more at pair time (see the `--full-history-pair` flag) or for a single chat at runtime (`POST /api/history`, see `history_ondemand.go`), but the phone has the final word. A fresh re-link triggers history sync, which back-fills inbound messages from any offline/logged-out window — so an outage's incoming messages are usually recovered, not lost.
5. **`messages.db` is the source of truth for the MCP server.** Don't make the MCP server dependent on the bridge being up for *read* operations. The server opens it read-only via `_connect_messages_db()` and raises `FileNotFoundError` if it is missing rather than letting `sqlite3.connect` create an empty one; keep new read paths on that helper.
6. **Outgoing calls are not visible to linked devices.** Don't promise features that depend on them.
7. **Intel macOS dependency builds.** Patched `cryptography` is required even when Intel Mac wheels are unavailable. Source builds need Rust, OpenSSL, pkg-config, and Xcode Command Line Tools (see README prerequisites); do not restore the old `<49` pin to avoid installing build tools.
8. **Process name ≠ binary name.** `whatsapp-bridge/go.mod` declares `module whatsapp-client`, so `go run .` runs as **`whatsapp-client`** (not `whatsapp-bridge`). To find/kill the dev bridge use `pgrep -af whatsapp-client` or match by port (`ss -ltnp | grep :8080`). The Docker build (`Dockerfile`) outputs a `whatsapp-bridge` binary; the container is `whatsapp-mcp-bridge-1`.
9. **`messages.db` timestamps are stored in UTC.** Convert to local before displaying or reasoning about "when" (ACST = `+9 hours +30 minutes`); don't assume local time when filtering by `timestamp`.
10. **Ad-hoc `sqlite3` reads can hit `database is locked`** while the bridge is running — it holds a write lock, worst right after pairing. Use `sqlite3 -cmd ".timeout 5000" …` for CLI queries. The MCP server's own reads are unaffected.

## Bridge recovery — QR re-link (server-side device removal)

Symptoms: sends fail with `Not connected`; `whatsmeow_device` is empty; the canary is red; container logs show `Got device removed stream error` / `Device logged out`. This is a **server-side device removal and requires a fresh QR scan** — distinct from the 405 "client outdated" case, which only needs a whatsmeow bump + rebuild.

1. **Rebuild + restart** (picks up any committed whatsmeow bump): `docker compose build bridge && docker compose up -d bridge`.
2. **Grab the QR payload** from the logs — it rotates ~every 20s:
   ```bash
   docker logs whatsapp-mcp-bridge-1 2>&1 | grep -oP 'Emitting QR code \K[^\x1b]+' | tail -1
   ```
   The logged string (including the `https://wa.me/…` prefix) **is** the exact QR data.
3. **Render a scannable PNG.** whatsmeow's half-block terminal QR does not survive a chat renderer. No `qrencode`/`python-qrcode` is installed, so use an ephemeral env: `uv run --no-project --with 'qrcode[pil]' python …`. Because the code rotates, keep the PNG refreshed (loop: re-read the latest log line, re-render on change, exit once `whatsmeow_device` > 0).
4. **Show it:** `xdg-open <png>` (Nat's desktop is `DISPLAY=:0`).
5. **Scan from the allow-listed phone only** — `WHATSAPP_ALLOWED_ACCOUNTS` (currently `61494559126`). Any other account is rejected in `PrePairCallback`.
6. **Verify pairing:** `whatsmeow_device` = 1; logs show `Successfully paired …61494559126… / Successfully connected and authenticated`. A `stream:error 515` immediately after pairing is normal (whatsmeow reconnects and re-authenticates).
7. **Confirm the send path now** — don't wait for the 30-min timer: `systemctl --user start whatsapp-canary.service`, then `journalctl --user -u whatsapp-canary.service -n 5` (`Finished` = green; `Failed with result 'exit-code'` = still broken).

After a successful re-link, history sync back-fills inbound messages from the offline window (see Gotcha 4).

## Where to make changes

| You want to… | Touch this file |
|---|---|
| Add or modify an MCP tool | `whatsapp-mcp-server/main.py` |
| Change DB queries / data conversion | `whatsapp-mcp-server/whatsapp.py` |
| Change bridge REST API or event handling | `whatsapp-bridge/main.go` |
| Change webhook payload | `whatsapp-bridge/webhook.go` |
| Change CI behavior | `.github/workflows/*.yml` |
| Change release behavior | `release-please-config.json`, `.release-please-manifest.json` |

## Persona for AI agents working in this repo

- **Be terse.** Don't restate the question.
- **Be decisive.** Pick the smallest change that fixes the problem.
- **Bias to action** for low-risk improvements (lint, tests, error messages, comments that explain *why*).
- **Ask** before architectural changes, dependency additions, or anything in `ROADMAP.md`'s "out of scope".
- **Cite files with `path:line`** when discussing code.
- **Never** edit `CHANGELOG.md`, version constants in `pyproject.toml`/`go.mod`, or `.release-please-manifest.json` directly.

## Reporting bugs / requesting features

- Bugs: use the **Bug report** issue template. Include bridge + MCP server versions, OS, exact reproduction.
- Features: use the **Feature request** template. State the problem, not the solution. Confirm it fits `ROADMAP.md`.

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the human-facing contribution guide.
