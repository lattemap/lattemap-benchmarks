---
license: cc-by-4.0
language:
  - en
pretty_name: "LatteMap 3-Model Coding Benchmarks (16 Suites, 144 Verbatim Submissions)"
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

Machine-readable JSON benchmark bundles and flat JSONL corpus published by **[LatteMap](https://lattemap.ai/)** (16 backend, security, and systems coding suites, 48 deterministic tasks, 808/810 assertions passed across 3 models at matched `xhigh` [Claude 270/270, Codex 269/270, Gemini 269/270], 144 complete untruncated source submissions across Codex, Claude, and Gemini).

## Flat Table, Research Citation & Data Package Metadata

- [`submissions.jsonl`](./submissions.jsonl): Flat 144-row JSON Lines table (`suite,capturedOn,runtime,taskId,taskTitle,checks,modelId,family,effort,passed,total,loc,t2Ms,suiteElapsedSec,code`) ready for DuckDB, Polars, Pandas, and Hugging Face Datasets.
- [`datapackage.json`](./datapackage.json): Frictionless Data Package v1 manifest with byte sizes and SHA-256 digests across `submissions.jsonl` and all 34 JSON exports.
- **Zenodo Dataset DOI:** [10.5281/zenodo.25838062](https://doi.org/10.5281/zenodo.25838062) (v2026.12.31: [10.5281/zenodo.25838063](https://doi.org/10.5281/zenodo.25838063)).
- [`CITATION.cff`](./CITATION.cff): Citation File Format 1.2.0 metadata for Zenodo DOI archiving and academic citation.
- [`HF_README.md`](./HF_README.md): Hugging Face Dataset Card (`cc-by-4.0` YAML metadata + schema summary).

## Aggregate & Study JSON Exports

- [`exports/all-benchmarks-summary.json`](./exports/all-benchmarks-summary.json): Cumulative pass counts, total line counts, shortest-suite wins, fastest timed hot-loop wins, and generation times across all 16 suites.
- [`exports/all-benchmarks-history.json`](./exports/all-benchmarks-history.json): Archive of 22 captured benchmark runs across 16 suites.
- [`exports/benchmarks-directory.json`](./exports/benchmarks-directory.json): Full 16-suite directory index grouped by runtime stack ([live directory](https://lattemap.ai/benchmarks/)).
- [`exports/python-coding-benchmark.json`](./exports/python-coding-benchmark.json): Python 3.15 & SQLite 3.55 language benchmark (6 suites, 18 tasks, 99 checks/model, 54 submissions; [live benchmark](https://lattemap.ai/python-coding-benchmark/)).
- [`exports/typescript-coding-benchmark.json`](./exports/typescript-coding-benchmark.json): TypeScript & Node.js 24 language benchmark (7 suites, 21 tasks, 117/117 checks, 63 submissions; [live benchmark](https://lattemap.ai/typescript-coding-benchmark/)).
- [`exports/systems-coding-benchmark.json`](./exports/systems-coding-benchmark.json): Swift 6.4, ISO C23 & ISO C++23 native systems benchmark (3 suites, 9 tasks, 54/54 checks, 27 submissions; [live benchmark](https://lattemap.ai/systems-coding-benchmark/)).
- [`exports/sql-coding-benchmark.json`](./exports/sql-coding-benchmark.json): SQL & SQLite 3.55 query engine benchmark (5 suites, 15 tasks, 84 checks/model, 45 submissions; [live benchmark](https://lattemap.ai/sql-coding-benchmark/)).
- [`exports/coding-agent-speed.json`](./exports/coding-agent-speed.json): Stateless CLI wall-clock turnaround vs Task 2 runtime speed across all 16 suites (11/16 divergent winners; [live study](https://lattemap.ai/coding-agent-speed/)).
- [`exports/edge-cases-catalog.json`](./exports/edge-cases-catalog.json): Structured catalog of all 48 adversarial backend and systems traps plus the 10-part review prompt ([live manual](https://lattemap.ai/edge-cases/)).
- [`exports/reasoning-effort-study.json`](./exports/reasoning-effort-study.json): Medium vs `xhigh` longitudinal deltas, role allocation matrix, and workflow prompts ([live study](https://lattemap.ai/studies/)).
- [`exports/codex-vs-claude-code.json`](./exports/codex-vs-claude-code.json): Pairwise 16-suite / 48-task head-to-head comparison between OpenAI Codex CLI (`gpt-6.3-astra`) and Anthropic Claude Code (`claude-opus-5-6`) ([live comparison](https://lattemap.ai/codex-vs-claude-code/)).
- [`exports/claude-vs-gemini.json`](./exports/claude-vs-gemini.json): Pairwise 16-suite / 48-task head-to-head comparison between Anthropic Claude Code (`claude-opus-5-6`) and Google Gemini (`gemini-4-neon-xhigh`) ([live comparison](https://lattemap.ai/claude-vs-gemini/)).
- [`exports/codex-vs-gemini.json`](./exports/codex-vs-gemini.json): Pairwise 16-suite / 48-task head-to-head comparison between OpenAI Codex CLI (`gpt-6.3-astra`) and Google Gemini (`gemini-4-neon-xhigh`) ([live comparison](https://lattemap.ai/codex-vs-gemini/)).
- [`exports/claude-vs-chatgpt-vs-gemini.json`](./exports/claude-vs-chatgpt-vs-gemini.json): Three-model coding comparison segmented by runtime stack across Python 3.15 & SQLite, Node.js 24 & TypeScript, and Swift 6.4, ISO C23 & ISO C++23 ([live comparison](https://lattemap.ai/claude-vs-chatgpt-vs-gemini/)).
- [`exports/hot-loop-latency.json`](./exports/hot-loop-latency.json): Normalized geometric-mean speed ratios across all 16 timed Task 2 hot loops ([live study](https://lattemap.ai/hot-loop-latency/)).
- [`exports/code-bloat-audit.json`](./exports/code-bloat-audit.json): Static decomposition of all 144 verbatim submissions into non-comment code lines, comments, blanks, and helpers ([live study](https://lattemap.ai/code-bloat-audit/)).
- [`exports/security-benchmarks.json`](./exports/security-benchmarks.json): 7-suite / 21-task adversarial security and ASan/UBSan C23/C++23 benchmark scorecard ([live study](https://lattemap.ai/security-benchmarks/)).
- [`exports/methodology-manifest.json`](./exports/methodology-manifest.json): Compiler toolchains, stateless 0-tool protocol, and full 32-page / 34-JSON manifest ([live reference](https://lattemap.ai/methodology/)).
- Live feeds: https://lattemap.ai/rss.xml · https://lattemap.ai/llms.txt (full corpus: https://lattemap.ai/llms-full.txt).

## 16 Benchmark Suites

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

## License & Sister Atlas

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to https://lattemap.ai/.
- **FlexMap (AI Search & Competitive Visibility Atlas):** https://flexmap.ai/ ([`lattemap/flexmap-citations`](https://github.com/lattemap/flexmap-citations))
- **X:** https://x.com/lattemapai · **YouTube:** https://www.youtube.com/@lattemapai · **Threads:** https://www.threads.net/@lattemap.ai · **Instagram:** https://www.instagram.com/lattemap.ai/
