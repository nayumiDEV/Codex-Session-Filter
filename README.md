# CodexSessionFilter

A local API proxy and multi-provider gateway for Codex and compatible clients. It folds completed conversation history, keeps attachments in their native format, compacts only when folding cannot resolve a history limit, and runs local Codex session recovery automatically.

![Dashboard](dashboard.png)

*Isolated local test traffic.*

## Download

**Hybrid 2.3.3** — default port **`6969`** — **`10`** concurrent requests by default.

| Platform | x64 | ARM64 |
| --- | --- | --- |
| Windows | [Download EXE](dist/CodexSessionFilter-Hybrid-win-amd64.exe) | [Download EXE](dist/CodexSessionFilter-Hybrid-win-arm64.exe) |
| Linux | [Download](dist/CodexSessionFilter-Hybrid-linux-amd64) | [Download](dist/CodexSessionFilter-Hybrid-linux-arm64) |
| macOS | [Download](dist/CodexSessionFilter-Hybrid-macos-amd64) | [Download](dist/CodexSessionFilter-Hybrid-macos-arm64) |

macOS builds are ad-hoc signed, not notarized. Current version: [dist/version](dist/version).

## Quick Start

Windows:

```powershell
.\CodexSessionFilter-Hybrid-win-amd64.exe --base-url https://your-provider.example/v1
```

Linux:

```bash
chmod +x ./CodexSessionFilter-Hybrid-linux-amd64
./CodexSessionFilter-Hybrid-linux-amd64 --base-url https://your-provider.example/v1
```

macOS (Apple Silicon):

```bash
chmod +x ./CodexSessionFilter-Hybrid-macos-arm64
./CodexSessionFilter-Hybrid-macos-arm64 --base-url https://your-provider.example/v1
```

Point your Codex or compatible client at **`http://localhost:6969/v1`**. Keep your API key in the client, or configure per-provider upstream keys and an optional local proxy key (`--upstream-api-key` / `--proxy-key`).

Use `--headless`, `--no-gui`, or `--cli` (or set `PROXY_GUI=off` / `CODEX_HEADLESS=1`) to run in terminal/CLI mode with the VT100 dashboard (`Ctrl+C` to stop). Non-interactive piped subprocesses and displayless Linux hosts automatically select headless mode. Set `CODEX_GITHUB_GATE=0` (or verify a public GitHub star) to control the first-run star gate.

## Desktop GUI & System Tray

The standalone binary launches an **Obsidian Dark 5-view Console** with a collapsible left navigation rail, a 52px top global bar (live endpoint copy, **Route** selector, **Active** provider switcher, `Start` / `Stop` / `Restart` / `Setup` controls, and 1-click update restart), **Minimal / Advanced Mode** toggle, and a first-provider onboarding dialog:

- **Overview**: 4 KPI cards (`Throughput & RPM`, `Latency Avg / P95`, `Cache Hit & Savings`, `Failovers & Recovery`), `5m Live` / `1h Rolling` traffic and latency area chart, live **Upstream Provider Pool** table with 1-click `Use` and `Reset`, `Context Optimization & Compaction` breakdown, and `Session Recovery & Recent Routing Events` feed.
- **Providers & Routing**: Minimal Mode for rapid pool management + Advanced Mode for deep per-provider tuning across `Connection & Auth`, `Models & Protocol` (including `Reasoning Effort Override` and `Protocol Translate`), `Context, Folding & Filter`, and `Resilience, Cooldowns & Budget` (including `Retry on Every Error`), 10 built-in presets (OpenAI, OpenRouter, Azure OpenAI, Anthropic OpenAI-Compat, Anthropic Messages API, Google Gemini API, Groq, DeepSeek, Together AI, Local Ollama/vLLM), `Probe All` / `Test Connection`, and `Reset Cooldowns`. At least one provider is always required and cannot be deleted.
- **Analytics**: `5m` / `1h` / `24h` time-window selector, provider filter, 8 latency & rate tiles (`Min`, `Avg`, `P50`, `P95`, `P99`, `Avg TTFT`, `Output tok/s`, `429 / 402 Retries`), 2x2 chart grid (`By Provider` / `By Model` breakdown and `402 Quota` outcome slice), searchable **Request & Failover Inspector**, JSON/CSV export, and **Reset Stats**.
- **Configuration**: searchable global-only runtime settings editor (per-provider upstream, model, translation, reasoning effort, folding, and retry settings live in **Providers & Routing**), **UI & Appearance** (`accent`, `density`, `fontScale`, `pollIntervalMs`, `sidebarCollapsed`, `defaultTab`, `showChartGrid`, `exposeProviderHeaders`), OS **Launch at Login**, tray behavior toggles, **Profiles & Backup** (`Export Redacted JSON`, `Export Full JSON`, `Import Profile JSON`, `Reset Defaults`), and **Effective Config JSON** (`--print-config`) viewer.
- **Recovery & Logs**: **Scan Recovery Logs**, **Redetect Codex CLI**, **Run Cleanup**, **Check Updates**, and **Restart & Apply Update** toolbar, **Incident & Repair Ledger** with JSON inspector, and severity-filterable (`ALL`, `ROUTING`, `DEBUG`, `INFO`, `WARN`, `ERROR`) runtime and debug log console.
- **System Tray**: Direct root-level **Switch Provider** list (`Auto (Routing Policy)` + configured providers), **Routing Mode** submenu, quick-jump to all 5 views, minimize/close-to-tray (`--minimize-to-tray`, `--close-to-tray`, `--start-minimized` / `--tray`), `Start` / `Stop` / `Restart` / `Quit`, and 1-click **Restart & Apply Update** when an update is staged.

## Multi-Provider Pool, Keys & Routing

When `providers` are configured in `CodexSessionFilter-Hybrid.json` (or via **Providers & Routing**), the proxy acts as a resilient multi-provider gateway while keeping a synthesized default profile when empty:

- **Routing strategies**: `failover` (priority order), `round-robin`, `weighted` (smooth weighted round-robin), `least-latency` (EWMA latency), and `manual` (pins `activeProviderId` unless `manualFailover` is enabled).
- **Pre-header failover & quota protection**: fails over before response headers are sent on HTTP `429` (honoring `Retry-After` / `Retry-After-Ms`), HTTP `402` and quota/billing errors (`insufficient_quota`, `billing_hard_limit_reached`, `credit_balance_too_low`, `payment_required`, `quota_exceeded`, `account_deactivated`), `5xx`, optional `401/403`, and transport/timeout errors.
- **Per-provider & proxy API keys**: configure an upstream key per provider (or globally via `--api-key` / `--upstream-api-key`, `UPSTREAM_API_KEY`, or `apiKeyHeader` such as `authorization`, `x-api-key`, `x-goog-api-key`, or `api-key`) and optionally protect the local proxy listener with `--proxy-api-key` / `--proxy-key` (`PROXY_API_KEY`). Secrets are redacted in `--print-config`, logs, and redacted profile exports.
- **Sticky sessions, circuit breakers & budgets**: `stickySessions` pin conversations to healthy providers for `stickyTtlMs` (default 30 minutes) and rebind cleanly on failover; per-provider `circuitBreakerThreshold`, `maxConcurrent`, and `dailyBudgetUsd` (with `costMultiplier`) route around degraded or over-budget upstreams automatically.

## Local Codex Recovery

The proxy starts a pure-Python local watcher automatically:

- **In-place repair first**: monitors `logs_2.sqlite` for encrypted function-output decode failures, inspects `state_5.sqlite`, `thread_history_1.sqlite`, and the rollout JSONL read-only, writes byte-for-byte backups first, and repairs only the unusable replay part so the original chat can resume.
- **Fresh-chat fallback**: if in-place repair is unsafe or not applicable, starts a fresh recovery chat in the original working directory with the same model and permissions (requires an authenticated Codex CLI).
- **Forced app-server compaction**: if API compaction fails, invokes `codex app-server --stdio` (`thread/compact/start`) on the local thread ID and retries the request once.
- **Watcher modes**: `watching all local chats - auto` indicates Codex CLI was discovered; `- semi` means monitoring and in-place repair are active while fresh-chat continuation waits for a CLI (restart as Administrator if needed).

## Protocol Translation & Model Fallback

Both features are opt-in and configurable via CLI flags, JSON settings, or per-provider overrides:

- `--translate` rewrites requests, JSON replies, and SSE streams across OpenAI Responses (`/v1/responses`), Chat Completions (`/v1/chat/completions`), Anthropic Messages (`/v1/messages`), and Google Gemini (`/v1beta/models/{model}:generateContent` / `:streamGenerateContent?alt=sse`): `off`, `responses-to-chat`, `chat-to-responses`, `both`, `responses-to-anthropic`, `chat-to-anthropic`, `anthropic-to-responses`, `anthropic-to-chat`, `responses-to-google`, `chat-to-google`, `google-to-responses`, `google-to-chat`, `anthropic-to-google`, `google-to-anthropic`.
- `--model-map astra-6.3=gpt-6.1-sol,...` maps requested model names before sending upstream.
- `--model-fallback gpt-6.1-sol,gpt-6.1-mini` tries fallback models in order when the upstream rejects the requested/mapped model.
- `--model-override gpt-6.1-sol` forces one model for every request (exposed in `/_codex_session_filter/health`).
- Per-provider `reasoningEffortOverride` (`inherit`, `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `disabled`) overrides reasoning effort on Responses (`reasoning.effort`), Chat Completions (`reasoning_effort`), Google Gemini (`generationConfig.thinkingConfig.thinkingBudget`), and strips `thinking` on Anthropic when set to `none`/`disabled`.

## Configuration, SQLite Storage & Migration

Configuration lives in **`CodexSessionFilter-Hybrid.json`** beside the executable (or `--config PATH`; read-only installations fall back to per-user app data). All runtime state, caches, cumulative statistics, GitHub verification cache, and recovery records are stored in a companion WAL-mode SQLite database (**`CodexSessionFilter-Hybrid.sqlite`**) instead of rewriting JSON on every request. Priority: **CLI > environment > JSON settings > defaults**.

- **Config-only JSON**: `CodexSessionFilter-Hybrid.json` stores only configuration (`version`, `settings`, `providers`, `routing`, `ui`, `baseUrl`, `saveStats`, and recovery paths).
- **SQLite data store**: `CodexSessionFilter-Hybrid.sqlite` stores `state_sections` (`fold`, `compact`, `chatCompact`, `sessions`), atomic delta-merged `stats_counters`, `meta` (including GitHub star verification cache), and per-key `recovery_records` (keeping `status.json` as a fast sidecar).
- **Legacy auto-migration**: existing unified `CodexSessionFilter-Hybrid.json` or legacy `CodexSessionFilter.json` entries (`github`, `stats`, `state`) are automatically imported into `CodexSessionFilter-Hybrid.sqlite` without modifying legacy files.
- **Cumulative stats persistence**: enabled via `--save-stats` / `--persist-stats`, the `saveStats` JSON setting, or interactive prompt; survives proxy and GUI restarts (`--no-save-stats` disables persistence).

## Flags

| Flag | Purpose | Env / Default |
| --- | --- | --- |
| `--base-url URL` | Upstream provider base URL | `UPSTREAM_BASE_URL` |
| `--api-key KEY`, `--upstream-api-key KEY` | Upstream API key sent to provider | `UPSTREAM_API_KEY` |
| `--proxy-api-key KEY`, `--proxy-key KEY` | Require bearer/key auth on local proxy (`--no-proxy-key` clears) | `PROXY_API_KEY` |
| `--port N`, `-p N` | Local listening port | `PORT` (`6969`) |
| `--github-username USER` | GitHub username for first-run star gate (`CODEX_GITHUB_GATE=0` skips) | `CODEX_GITHUB_USERNAME` |
| `--config PATH` | Unified settings JSON path | beside executable |
| `--save-config`, `--print-config` | Persist effective settings on start, or print redacted effective JSON and exit | — |
| `--save-stats`, `--persist-stats` | Persist cumulative statistics (`--no-save-stats`, `--no-persist-stats` disable) | `CODEX_SAVE_STATS` |
| `--stats-save-interval MS` | Statistics flush interval in ms | `PROXY_STATS_SAVE_INTERVAL_MS` (`1000`) |
| `--translate MODE` | Protocol translation across Responses, Chat Completions, Anthropic Messages, and Google Gemini (`off`, `both`, `responses-to-chat`, `chat-to-responses`, `responses-to-anthropic`, `chat-to-anthropic`, `anthropic-to-responses`, `anthropic-to-chat`, `responses-to-google`, `chat-to-google`, `google-to-responses`, `google-to-chat`, `anthropic-to-google`, `google-to-anthropic`; `--no-translate` sets `off`) | `CODEX_TRANSLATE` (`ask`) |
| `--model-map from=to` | Comma-separated model name replacements | `CODEX_MODEL_MAP` |
| `--model-fallback a,b` | Fallback models tried in order on model-not-found errors | `CODEX_MODEL_FALLBACK` |
| `--model-override NAME` | Force one upstream model for all requests | `CODEX_MODEL_OVERRIDE` |
| `--fold-policy MODE`, `--keep-turns N` | `maximal` or `windowed` history folding; recent native turns to keep | `CODEX_FOLD_POLICY` (`maximal`), `KEEP_TURNS` (`100`) |
| `--compaction MODE`, `--compact-api API` | `auto` / `off` compaction; `responses` or `standalone` (`/responses/compact`) | `CODEX_COMPACTION` (`auto`), `CODEX_COMPACT_API` (`responses`) |
| `--compact-max-items N`, `--compact-max-calls N` | Bounds for compaction items (`8-96`) and calls (`1-64`) | `48`, `32` |
| `--session-recovery MODE`, `--session-retries N` | Auto session alias rotation (`auto`/`off`) and retry budget (`0-100`) | `PROXY_SESSION_RECOVERY` (`auto`), `SESSION_RETRIES` (`5`) |
| `--session-rotate-after N` | Proactive session rotation after `N` requests | `PROXY_SESSION_ROTATE_AFTER` (`0`) |
| `--upstream-retries N`, `--transient-retries N` | Upstream and transient error retry budgets (`0-100`) | `5`, `5` |
| `--rate-limit-retries N`, `--rate-limit-delay MS` | HTTP `429` retry budget (`0-100`) and initial backoff (`Retry-After` honored) | `5`, `10000` |
| `--retry-on-every-error`, `--no-retry-on-every-error` | Retry every HTTP `4xx`/`5xx`, pre-header error, and transport failure up to configured retry budgets (per-provider override supported) | `RETRY_ON_EVERY_ERROR` (`false`) |
| `--filter-names LIST`, `--filter-name NAME` | Metadata/header/query names to strip | `FILTER_NAMES` |
| `--header "Name: Value"` | Add or replace an upstream header (repeatable) | `PROXY_HEADERS` |
| `--max-concurrent N`, `--max-queue N` | Request concurrency and queue limit | `10`, `32` |
| `--queue-timeout MS`, `--upload-timeout MS`, `--connect-timeout MS` | Queue, upload, and TCP connect timeouts | `120000`, `120000`, `30000` |
| `--upstream-timeout MS`, `--header-timeout MS`, `--idle-timeout MS` | Upstream response, header, and SSE idle timeouts | `900000`, auto, auto |
| `--request-timeout MS` | Total request deadline including retries and compaction | `PROXY_REQUEST_TIMEOUT_MS` (`1800000`) |
| `--max-body-bytes N`, `--max-decoded-bytes N` | Wire and decompressed request body limits | `64 MiB`, `128 MiB` |
| `--max-response-bytes N`, `--max-error-bytes N` | Buffered response and error payload limits | `64 MiB`, `1 MiB` |
| `--max-sse-frame-bytes N`, `--max-buffered-bytes N` | Per-SSE event limit and retained buffer limit | `16 MiB`, `256 MiB` |
| `--recovery`, `--no-recovery` | Enable or disable local Codex recovery watcher | `CODEX_RECOVERY_ENABLED` (`true`) |
| `--codex PATH`, `--codex-home PATH` | Explicit Codex CLI binary and `CODEX_HOME` directory | `CODEX_RECOVERY_CODEX`, `CODEX_HOME` |
| `--recovery-runtime PATH`, `--recovery-deployment PATH` | Override recovery runtime or deployment directory | `CODEX_RECOVERY_RUNTIME`, `CODEX_RECOVERY_DEPLOYMENT` |
| `--state-max-bytes N`, `--state-cleanup-interval MS`, `--state-ttl MS` | Unified JSON cap, cache cleanup interval, and cache entry TTL | `128 MiB`, `60000`, `86400000` |
| `--recovery-retention MS`, `--recovery-max-checkpoints N`, `--recovery-max-bytes N` | Recovery ledger retention and size limits | `30d`, `100`, `16 MiB` |
| `--fold-max-entries N`, `--fold-max-bytes N` | Fold cache entry and byte caps | `64`, `32 MiB` |
| `--compact-max-entries N`, `--compact-max-bytes N` | Compact cache entry and byte caps | `64`, `32 MiB` |
| `--session-max-entries N`, `--session-max-bytes N` | Session alias cache entry and byte caps | `2048`, `2 MiB` |
| `--compact-state`, `--fold-state`, `--chat-compact-state`, `--session-state` | Legacy state JSON paths imported once into unified JSON | — |
| `--gui`, `--headless`, `--no-gui`, `--cli` | Select desktop GUI (`on`) or terminal/headless mode (`off`) | `PROXY_GUI` (`auto`) |
| `--start-minimized`, `--tray` | Start desktop GUI hidden in the system tray | `PROXY_START_MINIMIZED` (`false`) |
| `--minimize-to-tray`, `--no-minimize-to-tray` | Minimize window to system tray vs taskbar | `PROXY_MINIMIZE_TO_TRAY` (`true`) |
| `--close-to-tray`, `--no-close-to-tray` | Hide to system tray on window close vs exit | `PROXY_CLOSE_TO_TRAY` (`true`) |
| `--banner MODE`, `--banner-file PATH` | Terminal banner (`full`, `compact`, `off`) or custom banner file | `PROXY_BANNER` (`full`) |
| `--dashboard MODE`, `--dashboard-interval MS` | Terminal VT100 dashboard (`auto`, `off`) and refresh rate | `auto`, `500` |
| `--startup-pause MODE` | Keep packaged Windows console open on error (`auto`, `always`, `off`) | `PROXY_STARTUP_PAUSE` (`auto`) |
| `--debug`, `--no-debug` | Sanitized request/routing/stream logging to `debug.log` & GUI console | `DEBUG` (`false`) |
| `--help`, `-h`, `--version` | Show CLI help or print `CodexSessionFilter Hybrid 2.3.3` | — |

## Automatic Self-Update & 1-Click Restart

On startup (and on demand via **Check Updates** in **Recovery & Logs** or the system tray), packaged binaries check [dist/version](https://github.com/nayumiDEV/Codex-Session-Filter/raw/refs/heads/main/dist/version) (with automatic CDN fallback). When a newer version is published:

1. A non-modal popup notifies you of the new version and asks whether to download it (you can dismiss it with **Later** and reopen it anytime from the top-bar update button).
2. Clicking **Download & Update** downloads the matching `CodexSessionFilter-Hybrid-*` binary with a live progress bar (and automatic mirror retry), validates it via `--version`, shuts down the running proxy cleanly, swaps the binary into place, launches the new version automatically, and deletes the old executable (retrying briefly in the background on Windows if the exiting process still holds a handle).
3. In the desktop GUI, a **Restart to Apply** button appears in the top bar, in **Recovery & Logs** (**Restart & Apply Update**), and in the **System Tray** menu — clicking any of them cleanly shuts down the proxy (freeing port `6969`), applies the staged update, and launches the new version automatically.

Set `CODEX_SESSION_FILTER_NO_UPDATE=1` to disable update checks.

MIT (c) [Nayumi.DEV](https://nayumi.dev)
