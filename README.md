# LatteMap: Three-Model Coding Benchmark Bundles

Machine-readable JSON benchmark bundles published by **[LatteMap](https://lattemap.ai/)** (6 backend and security coding suites, 18 deterministic tasks, 90/90 assertions passed per model, 54 complete untruncated source functions across Codex, Claude, and Gemini).

## Aggregate JSON Exports

- [`exports/all-benchmarks-summary.json`](./exports/all-benchmarks-summary.json): Cumulative pass counts, total line counts, shortest-suite wins, fastest timed micro-benchmark wins, and generation times across all 6 suites.
- [`exports/all-benchmarks-history.json`](./exports/all-benchmarks-history.json): Historical benchmark run archive.
- Live LLM index: https://lattemap.ai/llms.txt (full corpus: https://lattemap.ai/llms-full.txt).

## Six Benchmark Suites

| Suite | Live Blind PR Review & Scorecard | Raw JSON Bundle |
| --- | --- | --- |
| Python & SQLite Core | https://lattemap.ai/ | [`exports/python-sqlite-benchmark.json`](./exports/python-sqlite-benchmark.json) |
| Node.js 24 HTTP & Security | https://lattemap.ai/benchmarks/node-http-core/ | [`exports/node-http-benchmark.json`](./exports/node-http-benchmark.json) |
| TypeScript Security & Diff | https://lattemap.ai/benchmarks/typescript-security-core/ | [`exports/typescript-security-benchmark.json`](./exports/typescript-security-benchmark.json) |
| SQLite Analytics Core | https://lattemap.ai/benchmarks/sqlite-analytics-core/ | [`exports/sqlite-analytics-benchmark.json`](./exports/sqlite-analytics-benchmark.json) |
| Python 3.15 Async & SSE | https://lattemap.ai/benchmarks/python-async-core/ | [`exports/python-async-benchmark.json`](./exports/python-async-benchmark.json) |
| Node 24 WebCrypto & Ed25519 | https://lattemap.ai/benchmarks/web-crypto-core/ | [`exports/web-crypto-benchmark.json`](./exports/web-crypto-benchmark.json) |

## Sister Atlas & Channels

- **FlexMap (AI Search & Competitive Visibility Atlas):** https://flexmap.ai/ ([`lattemap/flexmap-citations`](https://github.com/lattemap/flexmap-citations))
- **YouTube:** https://www.youtube.com/@lattemapai
- **X:** https://x.com/lattemapai
- **Threads:** https://www.threads.net/@lattemap.ai
