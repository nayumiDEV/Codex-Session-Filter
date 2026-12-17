# CodexSessionFilter

A local API gateway and Web UI console for Codex and compatible clients. It folds completed conversation history, preserves native attachments, routes across multi-provider pools with automatic `429` / `402` failover, and compacts only when folding cannot resolve a history limit.

![Dashboard](dashboard.png)

*Isolated local test traffic.*

## Download

**Hybrid 2.2.2** - default port **6969** - **10** concurrent requests - embedded **Web UI** at `http://localhost:6969/`.

| Platform | x64 | ARM64 |
| --- | --- | --- |
| Windows | [Download EXE](dist/CodexSessionFilter-Hybrid-win-amd64.exe) | [Download EXE](dist/CodexSessionFilter-Hybrid-win-arm64.exe) |
| Linux | [Download](dist/CodexSessionFilter-Hybrid-linux-amd64) | [Download](dist/CodexSessionFilter-Hybrid-linux-arm64) |
| macOS | [Download](dist/CodexSessionFilter-Hybrid-macos-amd64) | [Download](dist/CodexSessionFilter-Hybrid-macos-arm64) |

macOS builds are ad-hoc signed, not notarized. Current version: [dist/version](dist/version).

## Quick start

Windows:

```powershell
.\CodexSessionFilter-Hybrid-win-amd64.exe
```

Linux:

```bash
chmod +x ./CodexSessionFilter-Hybrid-linux-amd64
./CodexSessionFilter-Hybrid-linux-amd64
```

macOS (Apple Silicon):

```bash
chmod +x ./CodexSessionFilter-Hybrid-macos-arm64
./CodexSessionFilter-Hybrid-macos-arm64
```

- **Proxy endpoint:** point Codex or any OpenAI-compatible client at **`http://localhost:6969/v1`**.
- **Web UI Console:** open **`http://localhost:6969/`** (opens automatically on interactive/packaged launch; use `--no-open` to suppress or `--no-web-ui` for headless proxy-only operation).
- **First launch:** configure your upstream base URL, optional API keys, protocol translation, and statistics persistence either in the **Web UI Quick Setup Wizard** or directly in the terminal. Leave the proxy running; press **Ctrl+C** to stop it.

## Web UI Console (Minimal & Advanced Modes)

The zero-dependency, offline-capable Web Console runs on the same local port (`http://localhost:6969/`) alongside proxy traffic:

- **Minimal Mode (default):** clean overview KPIs, 1-click active provider & routing switcher in the top bar, preset provider chips (OpenAI, OpenRouter, Anthropic, Groq, DeepSeek, Azure OpenAI, Together AI, Ollama), and the 12 core gateway settings.
- **Advanced Mode:** unlocks the full global routing policy matrix, 4-tab per-provider inspector (custom headers, per-provider translation/model maps, fold budgets, cooldowns, daily USD caps), all runtime flags with live CLI/ENV/JSON source badges, `--print-config` viewer, and redacted/full JSON profile import/export.
- **Live SSE Analytics:** rolling `5m`, `1h`, and `24h` time-series charts, Min/Avg/P50/P95/P99 latency and TTFT, prompt cache hit rate & spend savings, hop-by-hop request/failover inspector, and 1-click CSV/JSON export.

## Multi-provider pool, failover & API keys

Configure multiple upstream providers in the Web UI or `CodexSessionFilter-Hybrid.json`:

- **Routing strategies:** `failover` (priority order), `round-robin`, `weighted` (smooth weighted round-robin), `least-latency` (EWMA), and `manual` pinning, with sticky session affinity so active Codex threads stay on the same healthy upstream.
- **Automatic `429` & `402` failover:** per-provider `429` retry budgets run first; exhausted rate limits (`429`), quota/credit depletion (`402` / `insufficient_quota`), `5xx` errors, or transport timeouts automatically cool down the failing provider and fail over to the next healthy provider before headers are sent (`x-proxy-provider` and `x-proxy-failover-count` identify the winning route).
- **Per-provider & Proxy API keys:** inject a global `--api-key` (`--upstream-api-key`) or distinct per-provider keys and custom auth headers (`Authorization`, `api-key`, `x-api-key`). Optionally set `--proxy-key` (`--proxy-api-key`) to require an access key from local clients; the proxy validates it in constant time and strips it before forwarding upstream.

## Recovery

The proxy starts a local watcher automatically. For an encrypted-output error it repairs the affected Codex chat in place first (byte-for-byte rollout and SQLite backups are written before any change), then falls back to a fresh recovery chat if repair is unsafe or not applicable. In-place repair needs only Node.js 20+ and Python 3.11+; the fresh recovery chat also needs an authenticated Codex CLI. If API compaction fails, it asks `codex app-server --stdio` to compact that thread and retries once. Proxy traffic works without any of these.

Both the terminal dashboard and the Web UI **Recovery & Live Logs** tab report watcher health and incident ledgers:

- `Codex recovery:` shows the watcher state (`watching all local chats - auto/semi`).
- `Encrypted recovery:` counts detected encrypted function-output errors and how they were handled: `N found`, `N repaired` (chat fixed in place), `N new chat` (fresh recovery chat), `N waiting`, `N review`.
- `History recovery:` counts folds, compactions, forced compactions and session rotations.

`watching all local chats - auto` means the CLI was found; `- semi` means it is still missing. Monitoring and in-place repair keep running in semi mode; only the fresh-chat continuation waits for a CLI, so `new chat` stays at 0 until one is available (restart as Administrator if needed).

## Protocol translation and model fallback

- `--translate off|responses-to-chat|chat-to-responses|both` rewrites requests between `/v1/responses` and `/v1/chat/completions` (requests, JSON replies and streaming). `off` keeps every request on its original protocol. Individual providers can override or inherit the global setting.
- `--model-override gpt-6.1-sol` forces one model for every request (globally or per provider).
- `--model-map astra-6.3=gpt-6.1-sol,...` replaces requested model names before the request is sent.
- `--model-fallback gpt-6.1-sol,gpt-6.1-mini` tries those models in order when the upstream rejects the requested/mapped model.

Mapped models are tried first, then the fallback list. Active runtime state is visible in the Web UI and at `http://localhost:6969/_codex_session_filter/health`.

## Flags

| Flag | Purpose |
| --- | --- |
| `--base-url URL` | Default upstream provider base URL. |
| `--api-key KEY`, `--upstream-api-key KEY` | Global fallback upstream API key. |
| `--proxy-api-key KEY`, `--proxy-key KEY` | Require a local access key from clients (`--no-proxy-key` disables). |
| `--port 6969`, `-p 6969` | Local port for proxy (`/v1/*`) and Web UI (`/`). |
| `--no-web-ui` | Disable the embedded Web UI console and control plane API. |
| `--open` / `--no-open`, `--open-browser MODE` | Browser launch behavior on startup (`auto`, `always`, `off`). |
| `--max-concurrent 10`, `--max-queue 32` | Request capacity. |
| `--save-stats` / `--no-save-stats` | Persist cumulative statistics or not. |
| `--no-recovery` | Disable the local watcher. |
| `--rate-limit-retries 5`, `--rate-limit-delay 10000` | Retry HTTP 429; wait 10 s, then 20 s, 40 s, ... (Retry-After wins), 5 attempts by default. |
| `--translate MODE` | Opt-in Responses/Chat translation: `off`, `responses-to-chat`, `chat-to-responses`, `both`. |
| `--model-override NAME` | Force one upstream model for every request. |
| `--model-map from=to` | Replace requested model names before the upstream call. |
| `--model-fallback a,b` | Models to try in order after a model-not-found/unsupported error. |
| `--compact-api responses` | Native compact trigger; `standalone` uses `/responses/compact`. |
| `--compaction off` | Disable lossy compact fallback. |
| `--fold-policy maximal` | Fold all understood completed groups; `windowed` with `--keep-turns`. |
| `--session-recovery auto` | Session-error recovery; `off` disables it. |
| `--session-retries 5` | Session rotation retries (0-100). |
| `--upstream-retries 5`, `--transient-retries 5` | Retry budgets (0-100). |
| `--session-rotate-after N` | Proactive rotation for a known request cap. |
| `--filter-names trace-id,telemetry` | Remove metadata/header/query names. |
| `--header "Name: Value"` | Add or replace an upstream header; repeatable. |
| `--banner full` | `compact`, `off`, or `--banner-file PATH`. |
| `--dashboard off` | Disable the terminal TUI dashboard; `--dashboard-interval MS` sets refresh. |
| `--request-timeout 1800000` | Total deadline in ms, including retries and compact. |
| `--config PATH` | Use another settings JSON; `--print-config` shows effective values (redacted). |
| `--startup-pause auto` | Keep the packaged Windows window open on error; `always` or `off`. |
| `--help` | List every flag and environment variable. |

Settings, provider pools, routing rules, UI preferences, and checkpoints persist in `CodexSessionFilter-Hybrid.json` beside the executable. Priority: **CLI > environment > JSON > defaults**. Keep that file private; checkpoints and provider profiles can contain history and keys.

## Updates

Each start reads [dist/version](https://raw.githubusercontent.com/nayumiDEV/Codex-Session-Filter/main/dist/version) (or check on demand from the Web UI). A newer version downloads the matching build from `dist/`, validates the version it prints, and installs it. On Windows the file is stored as `<exe>.update` and swapped in on the next launch. Set `CODEX_SESSION_FILTER_NO_UPDATE=1` to skip the check.

MIT (c) [Nayumi.DEV](https://nayumi.dev)
