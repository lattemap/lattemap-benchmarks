---
license: cc-by-4.0
language:
  - en
pretty_name: "LatteMap 3-Model Coding Benchmarks (20 Suites, 180 Verbatim Submissions)"
size_categories:
  - n<1K
task_categories:
  - text-generation
  - question-answering
tags:
  - code
  - benchmark
  - python
  - typescript
  - sqlite
  - swift
  - c23
  - cpp23
  - security
configs:
  - config_name: default
    data_files:
      - split: train
        path: submissions.jsonl
---

# LatteMap: Three-Model Coding Benchmark Bundles

Machine-readable JSON benchmark bundles and flat JSONL corpus published by **[LatteMap](https://lattemap.ai/)** (20 backend, security, and systems coding suites, 60 deterministic tasks, 1024/1026 assertions passed across 3 models at matched `xhigh` [Claude 342/342, Codex 341/342, Gemini 341/342], 180 complete untruncated source submissions across Codex, Claude, and Gemini).

## Flat Table, Research Citation & Data Package Metadata

- [`submissions.jsonl`](./submissions.jsonl): Flat 180-row JSON Lines table (`suite,capturedOn,runtime,taskId,taskTitle,checks,modelId,family,effort,passed,total,loc,t2Ms,suiteElapsedSec,code`) ready for DuckDB, Polars, Pandas, and Hugging Face Datasets.
- [`datapackage.json`](./datapackage.json): Frictionless Data Package v1 manifest with byte sizes and SHA-256 digests across `submissions.jsonl` and all 39 JSON exports.
- **Zenodo Dataset DOI:** [10.5281/zenodo.25838062](https://doi.org/10.5281/zenodo.25838062) (v2026.12.31: [10.5281/zenodo.25838063](https://doi.org/10.5281/zenodo.25838063)).
- [`CITATION.cff`](./CITATION.cff): Citation File Format 1.2.0 metadata for Zenodo DOI archiving and academic citation.
- [`HF_README.md`](./HF_README.md): Hugging Face Dataset Card (`cc-by-4.0` YAML metadata + schema summary).

## Aggregate & Study JSON Exports

- [`exports/all-benchmarks-summary.json`](./exports/all-benchmarks-summary.json): Cumulative pass counts, total line counts, shortest-suite wins, fastest timed hot-loop wins, and generation times across all 20 suites.
- [`exports/all-benchmarks-history.json`](./exports/all-benchmarks-history.json): Archive of 26 captured benchmark runs across 20 suites.
- [`exports/benchmarks-directory.json`](./exports/benchmarks-directory.json): Full 20-suite directory index grouped by runtime stack ([live directory](https://lattemap.ai/benchmarks/)).
- [`exports/python-coding-benchmark.json`](./exports/python-coding-benchmark.json): Python 3.15 & SQLite 3.55 language benchmark (7 suites, 21 tasks, 117 checks/model, 63 submissions; [live benchmark](https://lattemap.ai/python-coding-benchmark/)).
- [`exports/typescript-coding-benchmark.json`](./exports/typescript-coding-benchmark.json): TypeScript & Node.js 24 language benchmark (8 suites, 24 tasks, 135/135 checks, 72 submissions; [live benchmark](https://lattemap.ai/typescript-coding-benchmark/)).
- [`exports/systems-coding-benchmark.json`](./exports/systems-coding-benchmark.json): Swift 6.4, ISO C23 & ISO C++23 native systems benchmark (5 suites, 15 tasks, 90/90 checks, 45 submissions; [live benchmark](https://lattemap.ai/systems-coding-benchmark/)).
- [`exports/sql-coding-benchmark.json`](./exports/sql-coding-benchmark.json): SQL & SQLite 3.55 query engine benchmark (5 suites, 15 tasks, 84 checks/model, 45 submissions; [live benchmark](https://lattemap.ai/sql-coding-benchmark/)).
- [`exports/coding-agent-speed.json`](./exports/coding-agent-speed.json): Stateless CLI wall-clock turnaround vs Task 2 runtime speed across all 20 suites (13/20 divergent winners; [live study](https://lattemap.ai/coding-agent-speed/)).
- [`exports/reasoning-effort-benchmark.json`](./exports/reasoning-effort-benchmark.json): Paired `high` vs `xhigh` benchmark across 4 hard VM, HTTP/2, C23 & C++23 suites (12 tasks, 216/216 vs 216/216 checks, 1.53x to 1.95x CLI generation time) plus 6 `medium`-vs-`xhigh` suites ([live study](https://lattemap.ai/reasoning-effort-benchmark/)).
- [`exports/edge-cases-catalog.json`](./exports/edge-cases-catalog.json): Structured catalog of all 60 adversarial backend and systems traps plus the 10-part review prompt ([live manual](https://lattemap.ai/edge-cases/)).
- [`exports/reasoning-effort-study.json`](./exports/reasoning-effort-study.json): Medium vs `xhigh` longitudinal deltas, role allocation matrix, and workflow prompts ([live study](https://lattemap.ai/studies/)).
- [`exports/codex-vs-claude-code.json`](./exports/codex-vs-claude-code.json): Pairwise 20-suite / 60-task head-to-head comparison between OpenAI Codex CLI (`gpt-6.3-astra`) and Anthropic Claude Code (`claude-opus-5-6`) ([live comparison](https://lattemap.ai/codex-vs-claude-code/)).
- [`exports/claude-vs-gemini.json`](./exports/claude-vs-gemini.json): Pairwise 20-suite / 60-task head-to-head comparison between Anthropic Claude Code (`claude-opus-5-6`) and Google Gemini (`gemini-4-neon-xhigh`) ([live comparison](https://lattemap.ai/claude-vs-gemini/)).
- [`exports/codex-vs-gemini.json`](./exports/codex-vs-gemini.json): Pairwise 20-suite / 60-task head-to-head comparison between OpenAI Codex CLI (`gpt-6.3-astra`) and Google Gemini (`gemini-4-neon-xhigh`) ([live comparison](https://lattemap.ai/codex-vs-gemini/)).
- [`exports/claude-vs-chatgpt-vs-gemini.json`](./exports/claude-vs-chatgpt-vs-gemini.json): Three-model coding comparison segmented by runtime stack across Python 3.15 & SQLite, Node.js 24 & TypeScript, and Swift 6.4, ISO C23 & ISO C++23 ([live comparison](https://lattemap.ai/claude-vs-chatgpt-vs-gemini/)).
- [`exports/hot-loop-latency.json`](./exports/hot-loop-latency.json): Normalized geometric-mean speed ratios across all 20 timed Task 2 hot loops ([live study](https://lattemap.ai/hot-loop-latency/)).
- [`exports/code-bloat-audit.json`](./exports/code-bloat-audit.json): Static decomposition of all 180 verbatim submissions into non-comment code lines, comments, blanks, and helpers ([live study](https://lattemap.ai/code-bloat-audit/)).
- [`exports/security-benchmarks.json`](./exports/security-benchmarks.json): 11-suite / 33-task adversarial security and ASan/UBSan C23/C++23 benchmark scorecard ([live study](https://lattemap.ai/security-benchmarks/)).
- [`exports/methodology-manifest.json`](./exports/methodology-manifest.json): Compiler toolchains, stateless 0-tool protocol, and full 37-page / 39-JSON manifest ([live reference](https://lattemap.ai/methodology/)).
- Live feeds: https://lattemap.ai/rss.xml · https://lattemap.ai/llms.txt (full corpus: https://lattemap.ai/llms-full.txt).

## 20 Benchmark Suites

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
| C23 Systems & Memory | https://lattemap.ai/benchmarks/c23-systems-core/ | [`exports/c23-systems-benchmark.json`](./exports/c23-systems-benchmark.json) |
| Distributed Consensus & Ring | https://lattemap.ai/benchmarks/distributed-consensus-core/ | [`exports/distributed-consensus-benchmark.json`](./exports/distributed-consensus-benchmark.json) |
| TypeScript Compiler & Graph | https://lattemap.ai/benchmarks/typescript-compiler-core/ | [`exports/typescript-compiler-benchmark.json`](./exports/typescript-compiler-benchmark.json) |
| C++23 Systems & RAII | https://lattemap.ai/benchmarks/cpp23-systems-core/ | [`exports/cpp23-systems-benchmark.json`](./exports/cpp23-systems-benchmark.json) |
| SQLite 3.55 FTS5 & JSONB | https://lattemap.ai/benchmarks/sqlite-query-engine/ | [`exports/sqlite-query-engine-benchmark.json`](./exports/sqlite-query-engine-benchmark.json) |
| Node 24 SQLite & Binary | https://lattemap.ai/benchmarks/node-sqlite-binary-core/ | [`exports/node-sqlite-binary-benchmark.json`](./exports/node-sqlite-binary-benchmark.json) |
| Wasm Bytecode VM & Sandbox | https://lattemap.ai/benchmarks/wasm-bytecode-vm/ | [`exports/wasm-bytecode-vm-benchmark.json`](./exports/wasm-bytecode-vm-benchmark.json) |
| HTTP/2 HPACK & RFC 9113 | https://lattemap.ai/benchmarks/http2-hpack-core/ | [`exports/http2-hpack-benchmark.json`](./exports/http2-hpack-benchmark.json) |
| C23 ABA Arena & Framed Ring | https://lattemap.ai/benchmarks/c23-lockfree-arena/ | [`exports/c23-lockfree-arena-benchmark.json`](./exports/c23-lockfree-arena-benchmark.json) |
| C++23 Columnar & Int128 | https://lattemap.ai/benchmarks/cpp23-columnar-codec/ | [`exports/cpp23-columnar-codec-benchmark.json`](./exports/cpp23-columnar-codec-benchmark.json) |

## License & Sister Atlas

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to https://lattemap.ai/.
- **FlexMap (AI Search & Competitive Visibility Atlas):** https://flexmap.ai/ ([`lattemap/flexmap-citations`](https://github.com/lattemap/flexmap-citations))
- **X:** https://x.com/lattemapai · **YouTube:** https://www.youtube.com/@lattemapai · **Threads:** https://www.threads.net/@lattemap.ai · **Instagram:** https://www.instagram.com/lattemap.ai/
