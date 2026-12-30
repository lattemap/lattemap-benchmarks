# LatteMap: Three-Model Coding Benchmark Bundles

Machine-readable JSON benchmark bundles published by **[LatteMap](https://lattemap.ai/)** (10 backend, security, and systems coding suites, 30 deterministic tasks, 162/162 assertions passed per model at matched `xhigh`, 90 complete untruncated source functions across Codex, Claude, and Gemini).

## Aggregate & Study JSON Exports

- [`exports/all-benchmarks-summary.json`](./exports/all-benchmarks-summary.json): Cumulative pass counts, total line counts, shortest-suite wins, fastest timed hot-loop wins, and generation times across all 10 suites.
- [`exports/all-benchmarks-history.json`](./exports/all-benchmarks-history.json): Archive of 16 captured benchmark runs across 10 suites.
- [`exports/edge-cases-catalog.json`](./exports/edge-cases-catalog.json): Structured catalog of all 30 adversarial backend and systems traps plus the 10-part review prompt ([live manual](https://lattemap.ai/edge-cases/)).
- [`exports/reasoning-effort-study.json`](./exports/reasoning-effort-study.json): Medium vs `xhigh` longitudinal deltas, role allocation matrix, and workflow prompts ([live study](https://lattemap.ai/studies/)).
- [`exports/codex-vs-claude-code.json`](./exports/codex-vs-claude-code.json): Pairwise 10-suite / 30-task head-to-head comparison between OpenAI Codex CLI (`gpt-6.3-astra`) and Anthropic Claude Code (`claude-opus-4-7`) ([live comparison](https://lattemap.ai/codex-vs-claude-code/)).
- [`exports/claude-vs-gemini.json`](./exports/claude-vs-gemini.json): Pairwise 10-suite / 30-task head-to-head comparison between Anthropic Claude Opus (`claude-opus-4-7`) and Google Gemini 4 Neon (`gemini-4.0-neon`) ([live comparison](https://lattemap.ai/claude-vs-gemini/)).
- [`exports/claude-vs-chatgpt-vs-gemini.json`](./exports/claude-vs-chatgpt-vs-gemini.json): Three-model coding comparison segmented by runtime stack across Python 3.15 & SQLite, Node.js 24 & TypeScript, and Swift 6.4 ([live comparison](https://lattemap.ai/claude-vs-chatgpt-vs-gemini/)).
- Live LLM index: https://lattemap.ai/llms.txt (full corpus: https://lattemap.ai/llms-full.txt).

## 10 Benchmark Suites

| Suite | Live Blind PR Review & Scorecard | Raw JSON Bundle |
| --- | --- | --- |
| Python & SQLite Core | https://lattemap.ai/ | [`exports/python-sqlite-benchmark.json`](./exports/python-sqlite-benchmark.json) |
| Node.js 24 HTTP & Security | https://lattemap.ai/benchmarks/node-http-core/ | [`exports/node-http-benchmark.json`](./exports/node-http-benchmark.json) |
| TypeScript Security & Diff | https://lattemap.ai/benchmarks/typescript-security-core/ | [`exports/typescript-security-benchmark.json`](./exports/typescript-security-benchmark.json) |
| SQLite Graph & Analytics | https://lattemap.ai/benchmarks/sqlite-analytics-core/ | [`exports/sqlite-analytics-benchmark.json`](./exports/sqlite-analytics-benchmark.json) |
| Python Async & Streaming | https://lattemap.ai/benchmarks/python-async-core/ | [`exports/python-async-benchmark.json`](./exports/python-async-benchmark.json) |
| Web Crypto & JWT Security | https://lattemap.ai/benchmarks/web-crypto-core/ | [`exports/web-crypto-benchmark.json`](./exports/web-crypto-benchmark.json) |
| Security Review Traps | https://lattemap.ai/benchmarks/security-review-traps/ | [`exports/security-review-traps-benchmark.json`](./exports/security-review-traps-benchmark.json) |
| Temporal & SemVer Core | https://lattemap.ai/benchmarks/temporal-semver-core/ | [`exports/temporal-semver-benchmark.json`](./exports/temporal-semver-benchmark.json) |
| HTTP/1.1 Desync & XFF | https://lattemap.ai/benchmarks/http-protocol-desync/ | [`exports/http-protocol-desync-benchmark.json`](./exports/http-protocol-desync-benchmark.json) |
| Swift 6.4 Systems Core | https://lattemap.ai/benchmarks/swift-systems-core/ | [`exports/swift-systems-benchmark.json`](./exports/swift-systems-benchmark.json) |

## License & Sister Atlas

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to https://lattemap.ai/.
- **FlexMap (AI Search & Competitive Visibility Atlas):** https://flexmap.ai/ ([`lattemap/flexmap-citations`](https://github.com/lattemap/flexmap-citations))
- **X:** https://x.com/lattemapai · **YouTube:** https://www.youtube.com/@lattemapai · **Threads:** https://www.threads.net/@lattemap.ai · **Instagram:** https://www.instagram.com/lattemap.ai/
