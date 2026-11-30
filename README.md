# 3D Language Explorer Globe with Streaming Log Engine and Local Audio

A functional template from **A Elite Estrangeira**: an **Elixir server** that decides, a **3D globe** (standalone Language Explorer), and **standard file reading** on the BEAM. There is no C++: the desktop shell uses the **machinery-blank-template**, and content logic lives in Elixir.

## Role in the dark web platform

This globe is the visualization layer of the **Illuminati Dark Web Monitoring** platform. It is loaded with **fictitious dark web test data** — synthetic mentions, leaks, and threat signals by country and language — to test globe rendering, markers, search, sounds, and interactions. No real dark web content is used in testing. This globe is an installable module of the **A Elite Estrangeira Institute** platform and the base for new globe models, such as **Constellation Dark Web**, among 14 models still to be recovered.

## The server contract

1. **The client never commands.** The page only sends data (`POST /api/v1/report`).
2. **The server decides.** Decisions are born in `backend/lib/native_beam/machinery.ex`, function `decide/3`.
3. The page fetches decisions (`GET /api/v1/commands`), executes only its allowlist (`ping`, `shutdown`), and returns the result (`POST /api/v1/ack`).

## The 3D globe

`backend/priv/globo/` holds the standalone Language Explorer:

- `index.html` — globe shell, paths rewritten to the session token at response time
- `assets/`, `chunks/` — JS bundles, absolute paths rewritten to `/:token/globo/`
- `data/` — local data: **7,860 languages**, fuzzy search, SVG assets
- `audio/`, `media/` — **sounds and videos** served locally (50 MP3, WAV audio, MP4/WebM/MOV media)
- `machinery.js` — the Machinery loop: the client sends, the server decides

The router serves everything under `/:token/globo/`, with SPA fallback for deep routes (`/languages/...`). Nothing leaks outside the token.

## Optimizations

- **Streaming file reading:** `File.stream!` with constant memory, even for millions of log lines; paginated read, tail, and bounded search.
- **Backpressure:** `POST /api/v1/report` limited per second; above the limit the server answers **429** with `Retry-After`.
- **Backoff:** on 429, 5xx, or network failure, the page waits exponentially with jitter (1s to 30s max), honoring `Retry-After`; success resets the backoff.
- **Online statistics:** Welford online variance for beacon intervals; ETS tables for first-seen values and process trees; ring buffers for surrounding-event queries.
- **Benchmarks:** execution SLA (latency/throughput) and display SLA (page rendering) recorded in `BENCHMARK.md` and `SLA-EXIBICAO.md`.

## Techniques

- **Multi-format parser:** JSON, key=value, syslog, and text with first-match-wins and ISO 8601 UTC timestamps.
- **Temporal aggregation:** time windows with thresholds over log streams.
- **Drop rules and projection:** configurable noise removal and field selection.
- **Anomaly score:** points per anomaly; above the threshold the server emits an `alert` command.
- **First-seen detection:** new values and services flagged the first time they appear.
- **Beaconing:** interval regularity classified as automated, suspect, or human.
- **Flows and sessions:** 5-tuple parsing with pps/bps/bpp, coalescing, and bidirectional sessionizing.
- **DGA detection:** NXDOMAIN rate, Shannon entropy, and first-seen domains.
- **Zeek TSV:** `#fields` parsing with epoch-to-UTC conversion, auto-detected.
- **Timeline and pivot:** event timelines, surrounding-event ring buffers, and network pivots.
- **Windows events:** canonical fields per event ID from Event Viewer exports.
- **Command obfuscation score:** 0-100 scoring with Base64/UTF-16LE decoding and re-scoring.
- **Process tree sanity:** wrong parent, typo, wrong path, and suspicious chain verdicts.
- **Persistence hunting:** services, scheduled tasks, WMI, and Run keys crossed with first-seen data.
- **Hypothesis hunts:** supported, refuted, or inconclusive verdicts over preloaded hypotheses.

## API (everything behind the session token)

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/:token/` | empty WebGL shell |
| GET | `/:token/globo/` | 3D Language Explorer globe |
| GET | `/:token/health.json` | server status |
| POST | `/:token/api/v1/report` | client to server (data) |
| GET | `/:token/api/v1/commands` | server to client (decisions) |
| POST | `/:token/api/v1/ack` | client to server (result) |
| GET | `/:token/api/v1/files` | list data files |
| GET | `/:token/api/v1/logs/read` | paginated log lines |
| GET | `/:token/api/v1/logs/search` | bounded log search |
| GET | `/:token/api/v1/net/beacons` | beaconing analysis |
| GET | `/:token/api/v1/dns/dga` | DGA candidates |
| GET | `/:token/api/v1/proc/tree` | process tree |
| GET | `/:token/api/v1/persist/scan` | persistence hunt |
| POST | `/:token/api/v1/hunts/run` | run a hypothesis |

The server listens only on `127.0.0.1`, ephemeral port, with a per-session UUID token. Outside the token, everything is 404.

## Run (Windows)

```text
ABRIR.cmd
```

The script validates the toolchain, compiles if needed, starts the server, waits for the ready file, and opens the interface in the machinery-blank-template shell. Closing the window stops the server.

## License

All Rights Reserved. © A Elite Estrangeira.
