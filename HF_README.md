---
license: cc-by-4.0
language:
  - en
pretty_name: "LatteMap 3-Model Coding Benchmarks (40 Suites, 360 Verbatim Submissions)"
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
  - rust
  - golang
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

Machine-readable JSON benchmark bundles and flat JSONL corpus published by **[LatteMap](https://lattemap.ai/)** (40 backend, security, and systems coding suites, 120 deterministic tasks, 2103/2106 assertions passed across 3 models at matched `xhigh` [Claude 702/702, Codex 700/702, Gemini 701/702], 360 complete untruncated source submissions across Codex, Claude, and Gemini).

## Flat Table, Research Citation & Data Package Metadata

- [`submissions.jsonl`](./submissions.jsonl): Flat 360-row JSON Lines table (`suite,capturedOn,runtime,taskId,taskTitle,checks,modelId,family,effort,passed,total,loc,t2Ms,suiteElapsedSec,code`) ready for DuckDB, Polars, Pandas, and Hugging Face Datasets.
- [`datapackage.json`](./datapackage.json): Frictionless Data Package v1 manifest with byte sizes and SHA-256 digests across `submissions.jsonl` and all 75 JSON exports.
- **Zenodo Dataset DOI:** [10.5281/zenodo.25838062](https://doi.org/10.5281/zenodo.25838062) (v2026.12.31: [10.5281/zenodo.25838063](https://doi.org/10.5281/zenodo.25838063)).
- [`CITATION.cff`](./CITATION.cff): Citation File Format 1.2.0 metadata for Zenodo DOI archiving and academic citation.
- [`HF_README.md`](./HF_README.md): Hugging Face Dataset Card (`cc-by-4.0` YAML metadata + schema summary).

## Aggregate & Study JSON Exports

- [`exports/all-benchmarks-summary.json`](./exports/all-benchmarks-summary.json): Cumulative pass counts, total line counts, shortest-suite wins, fastest timed hot-loop wins, and generation times across all 40 suites.
- [`exports/all-benchmarks-history.json`](./exports/all-benchmarks-history.json): Archive of 46 captured benchmark runs across 40 suites.
- [`exports/benchmarks-directory.json`](./exports/benchmarks-directory.json): Full 40-suite directory index grouped by runtime stack ([live directory](https://lattemap.ai/benchmarks/)).
- [`exports/python-coding-benchmark.json`](./exports/python-coding-benchmark.json): Python 3.15 & SQLite 3.55 language benchmark (10 suites, 30 tasks, 171 checks/model, 90 submissions; [live benchmark](https://lattemap.ai/python-coding-benchmark/)).
- [`exports/typescript-coding-benchmark.json`](./exports/typescript-coding-benchmark.json): TypeScript & Node.js 24 language benchmark (10 suites, 30 tasks, 171/171 checks, 90 submissions; [live benchmark](https://lattemap.ai/typescript-coding-benchmark/)).
- [`exports/systems-coding-benchmark.json`](./exports/systems-coding-benchmark.json): Rust 1.101, Go 1.27, Swift 6.4, ISO C23 & ISO C++23 native systems benchmark (20 suites, 60 tasks, 360 checks/model, 180 submissions; [live benchmark](https://lattemap.ai/systems-coding-benchmark/)).
- [`exports/rust-coding-benchmark.json`](./exports/rust-coding-benchmark.json): Safe Rust 1.101 (`#![forbid(unsafe_code)]`) systems coding benchmark (5 suites, 15 tasks, 90/90 checks, 45 submissions; [live benchmark](https://lattemap.ai/rust-coding-benchmark/)).
- [`exports/go-coding-benchmark.json`](./exports/go-coding-benchmark.json): Go 1.27 (`go test -race`) concurrency & HTTP coding benchmark (5 suites, 15 tasks, 90/90 checks at `xhigh`, 45 submissions; [live benchmark](https://lattemap.ai/go-coding-benchmark/)).
- [`exports/cpp-coding-benchmark.json`](./exports/cpp-coding-benchmark.json): ISO C23 & ISO C++23 (-O3 + ASan/UBSan) systems coding benchmark (7 suites, 21 tasks, 126 checks/model, 63 submissions; [live benchmark](https://lattemap.ai/cpp-coding-benchmark/)).
- [`exports/swift-coding-benchmark.json`](./exports/swift-coding-benchmark.json): Apple Swift 6.4 (-O, plus -strict-concurrency=complete on 2 actor suites) systems & actor benchmark (3 suites, 9 tasks, 54/54 checks, 27 submissions; [live benchmark](https://lattemap.ai/swift-coding-benchmark/)).
- [`exports/sql-coding-benchmark.json`](./exports/sql-coding-benchmark.json): SQL & SQLite 3.55 query engine benchmark (7 suites, 21 tasks, 120 checks/model, 63 submissions; [live benchmark](https://lattemap.ai/sql-coding-benchmark/)).
- [`exports/database-storage-benchmarks.json`](./exports/database-storage-benchmarks.json): Cross-runtime database, WAL, LSM, B-Tree & HNSW vector storage benchmark (14 suites, 42 tasks, 246 checks/model, 126 submissions; [live benchmark](https://lattemap.ai/database-storage-benchmarks/)).
- [`exports/concurrency-async-benchmarks.json`](./exports/concurrency-async-benchmarks.json): Cross-runtime concurrency, Swift 6.4 actor, Go 1.27 `-race`, Python `asyncio` & C23 ABA lock-free benchmark (12 suites, 36 tasks, 213/213 checks, 108 submissions; [live benchmark](https://lattemap.ai/concurrency-async-benchmarks/)).
- [`exports/protocol-parser-benchmarks.json`](./exports/protocol-parser-benchmarks.json): Cross-runtime HTTP/1.1, HTTP/2 HPACK, QUIC, Protobuf, Wasm & JSON-RPC 2.0 wire-protocol parser benchmark (10 suites, 30 tasks, 177/177 checks, 90 submissions; [live benchmark](https://lattemap.ai/protocol-parser-benchmarks/)).
- [`exports/cryptography-auth-benchmarks.json`](./exports/cryptography-auth-benchmarks.json): Cross-runtime ChaCha20-Poly1305 AEAD, Ed25519 JWT, AES-GCM, HMAC, `__Host-sid` cookie, QUIC & PAX tar-jail benchmark (10 suites, 30 tasks, 171/171 checks, 90 submissions; [live benchmark](https://lattemap.ai/cryptography-auth-benchmarks/)).
- [`exports/compiler-vm-interpreter-benchmarks.json`](./exports/compiler-vm-interpreter-benchmarks.json): Cross-runtime Pratt AST, Tarjan SCC, Wasm VM, CDCL SAT, 15k-CFG linear-scan SSA, DP join planner & UTF-8 DFA benchmark (10 suites, 30 tasks, 180 checks/model, 90 submissions; [live benchmark](https://lattemap.ai/compiler-vm-interpreter-benchmarks/)).
- [`exports/streaming-compression-codec-benchmarks.json`](./exports/streaming-compression-codec-benchmarks.json): Cross-runtime Roaring bitmap, LZ77, DEFLATE, Kraft Huffman, HPACK, Dict+RLE, Protobuf, TLV & SWAR JSONL codec benchmark (11 suites, 33 tasks, 198/198 checks, 99 submissions; [live benchmark](https://lattemap.ai/streaming-compression-codec-benchmarks/)).
- [`exports/distributed-systems-consensus-benchmarks.json`](./exports/distributed-systems-consensus-benchmarks.json): Cross-runtime Raft Figure-8, RGA sequence CRDT, Go `-race` BBR & RFC 6962 Merkle, CRC-32C WAL & consistent hash benchmark (9 suites, 27 tasks, 162/162 checks, 81 submissions; [live benchmark](https://lattemap.ai/distributed-systems-consensus-benchmarks/)).
- [`exports/search-indexing-vector-benchmarks.json`](./exports/search-indexing-vector-benchmarks.json): Cross-runtime 32-dim HNSW, 3D Morton Z-order, 32-bit Roaring bitmap, SkipList, SQLite FTS5 & JSONB covering index, TS bytecode JSON query VM & Dict+RLE benchmark (11 suites, 33 tasks, 198 checks/model, 99 submissions; [live benchmark](https://lattemap.ai/search-indexing-vector-benchmarks/)).
- [`exports/graph-solver-algorithms-benchmarks.json`](./exports/graph-solver-algorithms-benchmarks.json): Cross-runtime 24k-edge Dinic max-flow, 40k semi-naive Datalog, bushy DP join planner, 1-UIP CDCL SAT, 20k Tarjan SCC, SemVer & HNSW graph benchmark (10 suites, 30 tasks, 177 checks/model, 90 submissions; [live benchmark](https://lattemap.ai/graph-solver-algorithms-benchmarks/)).
- [`exports/caching-rate-limiting-benchmarks.json`](./exports/caching-rate-limiting-benchmarks.json): Cross-runtime S3-FIFO, sharded singleflight, GCRA, token-bucket, Swift actor DRR mux & Int128 quota tree benchmark (11 suites, 33 tasks, 192/192 checks, 99 submissions; [live benchmark](https://lattemap.ai/caching-rate-limiting-benchmarks/)).
- [`exports/serialization-wire-format-benchmarks.json`](./exports/serialization-wire-format-benchmarks.json): Cross-runtime Protobuf, 250k PFOR bitpacking, Roaring bitmap, QUIC, HPACK, Dict+RLE, TLV, DEFLATE & PAX tar wire-format benchmark (13 suites, 39 tasks, 234/234 checks, 117 submissions; [live benchmark](https://lattemap.ai/serialization-wire-format-benchmarks/)).
- [`exports/memory-safety-sanitizers-benchmarks.json`](./exports/memory-safety-sanitizers-benchmarks.json): Cross-runtime sanitizer-verified benchmark across 7 Clang ASan/UBSan C23/C++23, 5 Safe Rust `#![forbid(unsafe_code)]`, 5 Go `-race` & 2 Swift `-strict-concurrency=complete` suites (19 suites, 57 tasks, 342 checks/model, 171 submissions; [live benchmark](https://lattemap.ai/memory-safety-sanitizers-benchmarks/)).
- [`exports/coding-agent-speed.json`](./exports/coding-agent-speed.json): Stateless CLI wall-clock turnaround vs Task 2 runtime speed across all 40 suites (30/40 divergent winners; [live study](https://lattemap.ai/coding-agent-speed/)).
- [`exports/reasoning-effort-benchmark.json`](./exports/reasoning-effort-benchmark.json): Full-corpus paired `high` vs `xhigh` benchmark across all 40 suites (120 tasks, 2087/2106 vs 2103/2106 checks, 1.66x to 2.29x CLI generation time) plus 6 `medium`-vs-`xhigh` suites ([live study](https://lattemap.ai/reasoning-effort-benchmark/)).
- [`exports/edge-cases-catalog.json`](./exports/edge-cases-catalog.json): Structured catalog of all 120 adversarial backend and systems traps plus the 10-part review prompt ([live manual](https://lattemap.ai/edge-cases/)).
- [`exports/reasoning-effort-study.json`](./exports/reasoning-effort-study.json): Medium vs `xhigh` longitudinal deltas, role allocation matrix, and workflow prompts ([live study](https://lattemap.ai/studies/)).
- [`exports/codex-vs-claude-code.json`](./exports/codex-vs-claude-code.json): Pairwise 40-suite / 120-task head-to-head comparison between OpenAI Codex CLI (`gpt-6.3-astra`) and Anthropic Claude Code (`claude-opus-5-6`) ([live comparison](https://lattemap.ai/codex-vs-claude-code/)).
- [`exports/claude-vs-gemini.json`](./exports/claude-vs-gemini.json): Pairwise 40-suite / 120-task head-to-head comparison between Anthropic Claude Code (`claude-opus-5-6`) and Google Gemini (`gemini-4-neon-xhigh`) ([live comparison](https://lattemap.ai/claude-vs-gemini/)).
- [`exports/codex-vs-gemini.json`](./exports/codex-vs-gemini.json): Pairwise 40-suite / 120-task head-to-head comparison between OpenAI Codex CLI (`gpt-6.3-astra`) and Google Gemini (`gemini-4-neon-xhigh`) ([live comparison](https://lattemap.ai/codex-vs-gemini/)).
- [`exports/claude-vs-chatgpt-vs-gemini.json`](./exports/claude-vs-chatgpt-vs-gemini.json): Three-model coding comparison segmented by runtime stack across Python 3.15 & SQLite, Node.js 24 & TypeScript, and Rust 1.101, Go 1.27, Swift 6.4, ISO C23 & ISO C++23 ([live comparison](https://lattemap.ai/claude-vs-chatgpt-vs-gemini/)).
- [`exports/hot-loop-latency.json`](./exports/hot-loop-latency.json): Normalized geometric-mean speed ratios across all 40 timed Task 2 hot loops ([live study](https://lattemap.ai/hot-loop-latency/)).
- [`exports/code-bloat-audit.json`](./exports/code-bloat-audit.json): Static decomposition of all 360 verbatim submissions into non-comment code lines, comments, blanks, and helpers ([live study](https://lattemap.ai/code-bloat-audit/)).
- [`exports/security-benchmarks.json`](./exports/security-benchmarks.json): 28-suite / 84-task adversarial security, safe-Rust, Go `-race`, and ASan/UBSan C23/C++23 benchmark scorecard ([live study](https://lattemap.ai/security-benchmarks/)).
- [`exports/methodology-manifest.json`](./exports/methodology-manifest.json): Compiler toolchains, stateless 0-tool protocol, and full 73-page / 75-JSON manifest ([live reference](https://lattemap.ai/methodology/)).
- Live feeds: https://lattemap.ai/rss.xml · https://lattemap.ai/llms.txt (full corpus: https://lattemap.ai/llms-full.txt).

## 40 Benchmark Suites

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
| Rust 1.101 Safe Systems | https://lattemap.ai/benchmarks/rust-systems-core/ | [`exports/rust-systems-benchmark.json`](./exports/rust-systems-benchmark.json) |
| Go 1.27 Concurrency & -race | https://lattemap.ai/benchmarks/go-concurrency-core/ | [`exports/go-concurrency-benchmark.json`](./exports/go-concurrency-benchmark.json) |
| Rust 1.101 Raft, WAL & LSM | https://lattemap.ai/benchmarks/rust-raft-wal/ | [`exports/rust-raft-wal-benchmark.json`](./exports/rust-raft-wal-benchmark.json) |
| Go 1.27 GCRA, Router & Breaker | https://lattemap.ai/benchmarks/go-http-limiter/ | [`exports/go-http-limiter-benchmark.json`](./exports/go-http-limiter-benchmark.json) |
| Swift 6.4 Concurrency & Wire | https://lattemap.ai/benchmarks/swift-concurrency-core/ | [`exports/swift-concurrency-benchmark.json`](./exports/swift-concurrency-benchmark.json) |
| Rust 1.101 HTTP/1.1, HNSW & S3-FIFO | https://lattemap.ai/benchmarks/rust-http-hnsw/ | [`exports/rust-http-hnsw-benchmark.json`](./exports/rust-http-hnsw-benchmark.json) |
| Go 1.27 WAL, Hash Ring & Sketch | https://lattemap.ai/benchmarks/go-consistent-wal/ | [`exports/go-consistent-wal-benchmark.json`](./exports/go-consistent-wal-benchmark.json) |
| TS JSON-RPC 2.0, WebStreams & Schema | https://lattemap.ai/benchmarks/ts-jsonrpc-streams/ | [`exports/ts-jsonrpc-streams-benchmark.json`](./exports/ts-jsonrpc-streams-benchmark.json) |
| C23 ChaCha20-Poly1305 & SWAR | https://lattemap.ai/benchmarks/c23-aead-simd-ring/ | [`exports/c23-aead-simd-ring-benchmark.json`](./exports/c23-aead-simd-ring-benchmark.json) |
| C++23 Join Planner, Dinic & DFA | https://lattemap.ai/benchmarks/cpp23-planner-flow-dfa/ | [`exports/cpp23-planner-flow-dfa-benchmark.json`](./exports/cpp23-planner-flow-dfa-benchmark.json) |
| Python 3.15 CDCL SAT, SSA & Tar | https://lattemap.ai/benchmarks/python-sat-ssa-tar/ | [`exports/python-sat-ssa-tar-benchmark.json`](./exports/python-sat-ssa-tar-benchmark.json) |
| Rust 1.101 Roaring, MVCC & PikeVM | https://lattemap.ai/benchmarks/rust-roaring-mvcc-regex/ | [`exports/rust-roaring-mvcc-regex-benchmark.json`](./exports/rust-roaring-mvcc-regex-benchmark.json) |
| Go 1.27 QUIC, BBR Pacer & Merkle | https://lattemap.ai/benchmarks/go-quic-congestion-merkle/ | [`exports/go-quic-congestion-merkle-benchmark.json`](./exports/go-quic-congestion-merkle-benchmark.json) |
| TypeScript RGA CRDT, Query & CSP | https://lattemap.ai/benchmarks/ts-crdt-query-sandbox/ | [`exports/ts-crdt-query-sandbox-benchmark.json`](./exports/ts-crdt-query-sandbox-benchmark.json) |
| Swift 6.4 B+Tree, Morton & Actor Mux | https://lattemap.ai/benchmarks/swift-btree-morton-mux/ | [`exports/swift-btree-morton-mux-benchmark.json`](./exports/swift-btree-morton-mux-benchmark.json) |
| C23 SkipList, PFOR Bitpack & TLS 1.3 | https://lattemap.ai/benchmarks/c23-bitpack-skiplist-tls13/ | [`exports/c23-bitpack-skiplist-tls13-benchmark.json`](./exports/c23-bitpack-skiplist-tls13-benchmark.json) |
| Python 3.15 Earley, Datalog & Bitemporal SQL | https://lattemap.ai/benchmarks/python-earley-datalog-bitemporal/ | [`exports/python-earley-datalog-bitemporal-benchmark.json`](./exports/python-earley-datalog-bitemporal-benchmark.json) |
| Safe Rust 1.101 FST, Elias-Fano & GCRA | https://lattemap.ai/benchmarks/rust-fst-eliasfano-gcra/ | [`exports/rust-fst-eliasfano-gcra-benchmark.json`](./exports/rust-fst-eliasfano-gcra-benchmark.json) |
| Go 1.27 Blocked Bloom, W-TinyLFU & SWIM | https://lattemap.ai/benchmarks/go-bloom-tinylfu-swim/ | [`exports/go-bloom-tinylfu-swim-benchmark.json`](./exports/go-bloom-tinylfu-swim-benchmark.json) |
| Python 3.15 Selinger, DDSketch & CAS SQL | https://lattemap.ai/benchmarks/python-selinger-sketch-cas/ | [`exports/python-selinger-sketch-cas-benchmark.json`](./exports/python-selinger-sketch-cas-benchmark.json) |

## License & Sister Atlas

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to https://lattemap.ai/.
- **FlexMap (AI Search & Competitive Visibility Atlas):** https://flexmap.ai/ ([`lattemap/flexmap-citations`](https://github.com/lattemap/flexmap-citations))
- **X:** https://x.com/lattemapai · **YouTube:** https://www.youtube.com/@lattemapai · **Threads:** https://www.threads.net/@lattemap.ai · **Instagram:** https://www.instagram.com/lattemap.ai/
