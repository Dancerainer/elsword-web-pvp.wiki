## Choose the check

Run these commands at the repository root after following [[Getting Started|Getting-Started]].

| Command | What it checks | Inputs |
| --- | --- | --- |
| `pnpm run test:source` | Public-source audit and headless tests for combat, English text, clients and server behavior | Source checkout and its local test fixtures |
| `pnpm run test:network` | Focused transport regressions, including reconnect, receipt handling and compact movement | Source checkout |
| `pnpm run test:network:extended` | Wider client and server coverage, including real HTTP, WebSocket and SSE, ordered delivery and room recovery | Prepared native or resource fixtures for the relevant cases |
| `node tools/validation/measure-network-decode.mjs` | Time spent decoding EWNB binary envelopes and computing their equivalent JSON byte counts | `artifacts/native/skill-values.wasm` or a path supplied through `RF_CODEC_SKILL_VALUES` |

Some extended comparisons load older clients from Git objects. If you have the matching archived revisions locally, set `WEB_PVP_LEGACY_JSON_REF`, `WEB_PVP_V36_REF` and `WEB_PVP_V37_REF` to their respective refs. Cases tied to an unset ref report a skip. Record skips with the pass count when comparing runs. [Suite definitions](https://github.com/Dancerainer/elsword-web-pvp/blob/main/package.json) · [Archived-client comparisons](https://github.com/Dancerainer/elsword-web-pvp/blob/main/tests/unit/network2016-online-client-integration.test.mjs)

## Read the published results

The December 1, 2026 protocol update measured both compact and legacy representations using the production send path. The movement trace covered 60 simulation frames, 20 movement checkpoints and 42 input-channel messages per peer. The totals count application payload bytes and exclude the control handshake and lower-level network headers.

| Measurement | Previous | Compact |
| --- | ---: | ---: |
| Entire RTC input channel, EWNB | 8,113 B | 7,253 B |
| Entire RTC input channel, JSON | 27,774 B | 20,297 B |
| One successful WebSocket owner receipt with empty ID lists | 188 B | 55 B |

The separate decoder comparison processed 25 simulator-produced envelopes 100 times per sample. Across nine alternating timed pairs after warm-up on Node.js 24.22.3, median elapsed time fell from **82.79 ms to 43.06 ms** against the previous commit. The checked-in benchmark uses the installed decoder for both paths and verifies identical byte counts. Its output includes every measured trial and the corpus identity. [Published measurements](https://github.com/Dancerainer/elsword-web-pvp/blob/cc69499dcdf3bc5f36e217d5d2010566d1b7a17f/docs/NETWORK_PROTOCOL_UPDATE.md) · [Benchmark](https://github.com/Dancerainer/elsword-web-pvp/blob/main/tools/validation/measure-network-decode.mjs)

Two isolated Edge sessions on one host exercised a new and a previous English client. Each received 159 movement checkpoints from the other, and all 34 expected actions arrived. A four-client run then disconnected one pair and held its signaling for one second. Actions traveled through the server in both directions during the hold. Both peer data channels reopened, and the room admitted all 780 expected deliveries from 260 actions. The release also passed 58 public-source checks, 64 focused network checks and 439 expanded checks. The suites overlap. [Compatibility and recovery results](https://github.com/Dancerainer/elsword-web-pvp/blob/cc69499dcdf3bc5f36e217d5d2010566d1b7a17f/docs/NETWORK_PROTOCOL_UPDATE.md#compatibility-and-recovery-checks)

## Compare two deployments

Keep the build, preset, seed, assets and input trace fixed. Record the HUD route at both ends, then collect peer RTT or server upload ACK according to the displayed route. During a forced disconnect, record which actions reached each recipient and whether the remote fighter converged after recovery. Put application payload size, elapsed codec time and observed end-to-end latency in separate columns. A cross-ISP comparison needs real peers on those networks. [Measurement guide](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/NETWORK2016_MEASUREMENT.md) · [[Network Protocol|Network-Protocol]]
