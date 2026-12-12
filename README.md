# Codex Session Filter

A local proxy for OpenAI-compatible providers. It folds older conversation history, keeps images and files in their native format, compacts only after a history limit, and can recover eligible Codex chats after encrypted-output failures.

![Codex Session Filter dashboard preview](docs/images/dashboard.png)

If this project helps you, please [star the repository](https://github.com/nayumiDEV/Codex-Session-Filter). A star helps other users find it.

## Downloads

| Platform | x64 | ARM64 |
| --- | --- | --- |
| Windows | [EXE](dist/Codex-Session-Filter-win-amd64.exe) | [EXE](dist/Codex-Session-Filter-win-arm64.exe) |
| Linux | [Binary](dist/CodexSessionFilter-linux-amd64) | [Binary](dist/CodexSessionFilter-linux-arm64) |
| macOS | [Intel](dist/CodexSessionFilter-macos-amd64) | [Apple Silicon](dist/CodexSessionFilter-macos-arm64) |

Choose the file matching the computer that will run the proxy. macOS builds are ad-hoc signed and are not notarized; Gatekeeper may ask you to approve them.

## Quick start

The first-run wizard asks for your provider API base URL and GitHub username. Keep the provider API key in your Codex or API client.

### Windows PowerShell

```powershell
.\dist\Codex-Session-Filter-win-amd64.exe
```

Use the ARM64 filename on Windows ARM devices.

### Linux

```sh
chmod +x ./dist/CodexSessionFilter-linux-amd64
./dist/CodexSessionFilter-linux-amd64
```

### macOS

```sh
chmod +x ./dist/CodexSessionFilter-macos-arm64
./dist/CodexSessionFilter-macos-arm64
```

Use the `amd64` build on Intel Macs.

On first launch, the wizard asks for the provider API base URL and checks that the supplied GitHub username has publicly starred this repository. To skip the star check, set `CODEX_GITHUB_GATE=0` before starting the proxy. Advanced users can provide `--base-url` and `--github-username` directly.

Point your client’s API base URL to **`http://127.0.0.1:6969/v1`** and leave the proxy running. Press **Ctrl+C** in its terminal to stop it. Use `--port` if 6969 is already occupied, then update the client URL to match.

## Settings and upgrades

The proxy saves settings and durable recovery data in `CodexSessionFilter-Hybrid.json` beside the executable. Keep this file private: it can contain conversation checkpoints, session aliases and saved settings. The upstream API key stays in your client configuration.

To upgrade, stop the proxy, replace the binary, keep the JSON file beside it, then start the new binary. Use `--config PATH` when you want the JSON stored elsewhere.

Settings can be supplied as command-line flags, environment variables or JSON settings. The priority is **command line → environment → JSON → defaults**. JSON setting names match flags without the leading `--`; for example, `--max-concurrent` is stored as `"max-concurrent"`.

## Common options

Run `--help` for the complete list of flags and environment-variable names. Values can be passed after a space or with `=`.

### Starting and connecting

| Flag | Default | What it does |
| --- | --- | --- |
| `--base-url URL` | Saved URL or first-run prompt | Upstream provider URL, commonly ending in `/v1`. |
| `--port PORT`, `-p PORT` | `6969` | Local port for the proxy. |
| `--github-username NAME` | Ask in an interactive terminal | Username used for the public star check. |
| `--config PATH` | JSON beside the executable | Read and save settings and recovery state in this file. |
| `--print-config` | — | Print effective settings and their sources, then exit. |
| `--help`, `--version` | — | Show available options or the build version. |

### Folding, compacting and session recovery

| Flag | Default | What it does |
| --- | --- | --- |
| `--fold-policy maximal\|windowed` | `maximal` | `maximal` folds every older completed group that can be safely archived. `windowed` keeps a larger recent native window. |
| `--keep-turns N` | `100` | Sets the retained-turn target for `windowed` folding; range `4`–`1000000`. With `maximal`, safe older history is folded without waiting for this threshold. |
| `--compaction auto\|off` | `auto` | After the provider rejects history for turn/context limits, `auto` requests native compaction and retries. Compaction may summarize older detail. |
| `--compact-api responses\|standalone` | `responses` | Use the Responses compaction trigger, or the separate `/responses/compact` endpoint. The provider must support the selected route. |
| `--compact-max-items N` | `48` | Maximum original-history items in each compact window; range `8`–`96`. |
| `--compact-max-calls N` | `32` | Maximum compact requests in one recovery; range `1`–`64`. |
| `--session-recovery auto\|off` | `auto` | Recover recognized session-expired and request-cap errors by changing the session alias and retrying. |
| `--session-retries N` | `5` | Maximum session-rotation retries; use `0` to disable them. |
| `--session-rotate-after N` | `0` | Proactively rotate an alias after N requests. `0` leaves rotation reactive to recognized errors. |
| `--upstream-retries N` | `5` | Retries eligible upstream server errors. |
| `--transient-retries N` | `5` | Retries transient network and HTTP failures, honoring upstream retry delays. |
| `--no-recovery` | Recovery enabled | Run the API proxy without the local Codex watcher. Folding and compacting remain available. |
| `--codex PATH` | Auto-discover | Select the Codex CLI executable for local recovery. |
| `--codex-home PATH` | `~/.codex` | Select a non-default Codex data directory. |
| `--recovery-runtime PATH` | Per-user runtime folder | Store watcher status, leases and recovery checkpoints in this folder. |

### Capacity, timeouts and display

| Flag | Default | What it controls |
| --- | --- | --- |
| `--max-concurrent N` / `--max-queue N` | `10` / `32` | Active requests and requests waiting in the local queue. |
| `--queue-timeout MS` | `120000` | Maximum time waiting for a local request slot. |
| `--connect-timeout MS` | `30000` | Time allowed to connect to the upstream. |
| `--upstream-timeout MS` | `900000` | Upstream inactivity deadline. |
| `--request-timeout MS` | `1800000` | Total request deadline, including queueing, retries and compaction. |
| `--max-body-bytes N` / `--max-decoded-bytes N` | `64 MiB` / `128 MiB` | Incoming wire and decompressed request limits. |
| `--max-response-bytes N` | `64 MiB` | Buffered response limit. |
| `--max-sse-frame-bytes N` | `16 MiB` | Maximum size of one streamed event. |
| `--max-buffered-bytes N` | `256 MiB` | Budget for request buffers retained by the proxy; this is not a process RAM limit. |
| `--dashboard auto\|off` | `auto` | Show or hide the live terminal dashboard. |
| `--dashboard-interval MS` | `500` | Dashboard refresh interval. |
| `--banner full\|compact\|off` | `full` | Choose the startup banner style. |
| `--save-stats` / `--no-save-stats` | First-run choice | Save or disable aggregate usage statistics. |
| `--filter-names NAME,...` | Empty | Remove selected metadata, header or query names while preserving conversation content. Alias: `--filter-name`. |
| `--debug` / `--no-debug` | Off | Write diagnostic details to `debug.log`; keep that file private. |

## Local Codex recovery

The watcher starts with the proxy by default. Automatic continuation needs Node.js 20+, Python 3.11+ with SQLite support, and an authenticated Codex CLI. The CLI may be installed with Codex Desktop or through npm; the watcher searches for the native CLI and does not launch the Desktop GUI. If those recovery components are unavailable, API proxying, folding and compaction can still run.

## Troubleshooting

- **Port already in use:** close the other proxy, or start this one with `--port 6970` and point the client to `http://127.0.0.1:6970/v1`.
- **Upstream authentication error:** check the API key in your client and the URL passed to `--base-url`.
- **Local recovery unavailable:** install Node.js 20+, Python 3.11+ with SQLite, and Codex CLI; check the dashboard’s watcher status.
- **Need to see what will be used:** run `--print-config`. Use `--help` for all advanced limits, storage settings and environment variables.

## Support the project

If Codex Session Filter is useful to you, please [star the repository](https://github.com/nayumiDEV/Codex-Session-Filter). You can support continued development through [GitHub Sponsors](https://github.com/sponsors/nayumiDEV).

MIT License · © [Nayumi.DEV](https://nayumi.dev)
