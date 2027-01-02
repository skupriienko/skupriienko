# Serhii Kupriienko (`@skupriienko`)

<div align="center">
  <a href="https://skupriienko.github.io/lab/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
      <img alt="Serhii Kupriienko — Architecting Deterministic Open-Source Systems" src="assets/banner-light.svg" width="100%">
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://skupriienko.github.io/lab/"><img src="https://img.shields.io/badge/AI_Lab-23_Workbenches_%2B_Pravopys-047857?style=flat-square&logo=googlechrome&logoColor=white" alt="Interactive AI Lab: 23 Workbenches + Pravopys-2026"></a>
  <a href="https://github.com/skupriienko?tab=repositories"><img src="https://img.shields.io/badge/Public_Repos-161_(159_Tools)-0F172A?style=flat-square&logo=github&logoColor=white" alt="161 Public Repositories (159 Tools + 2 Hub Repos)"></a>
  <a href="https://github.com/skupriienko?tab=repositories"><img src="https://img.shields.io/badge/Community_Goal-151_%2F_10%2C000_%E2%98%85_(1.51%25)-B45309?style=flat-square&logo=github&logoColor=white" alt="Community Milestone: 151 / 10,000 stars (1.51%)"></a>
  <a href="https://skupriienko.github.io/"><img src="https://img.shields.io/badge/Zero_Dependencies-Python_%2B_Pure_Safe_Rust-1D4ED8?style=flat-square&logo=rust&logoColor=white" alt="Zero Dependencies"></a>
  <a href="https://skupriienko.github.io/"><img src="https://img.shields.io/badge/PyPI_SDK_Scale-1M%2B%2Fmo-92400E?style=flat-square&logo=pypi&logoColor=white" alt="1M+/mo PyPI Downloads"></a>
  <a href="https://www.linkedin.com/in/serhii-kupriienko/"><img src="https://img.shields.io/badge/LinkedIn-Serhii_Kupriienko-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

## About Serhii Kupriienko (`@skupriienko`)

**Software & Systems Engineer · Python & Pure Safe Rust · Cross-Platform Packaging · Deterministic AI Protocols & Edge Security**

I scale Python SDKs to **1,000,000+ monthly PyPI downloads**, harden **1,000,000+ annual-user platforms** (**60%+** scraper traffic offloaded at Cloudflare WAF), and ship **161 public repositories** (**159** cataloged zero-dependency tools + **2** Hub repos) in **Python & Pure Safe Rust (`#![forbid(unsafe_code)]`)** with CLI + Stdio MCP interfaces, **23 Interactive AI Lab workbenches**, and **[Pravopys-2026](https://skupriienko.github.io/pravopys/)**. Former **History PhD** (`185+` academic citations, `1,480+` research followers) applying forensic primary-source rigor to dependency graphs, binary ABI stability, and deterministic agent infrastructure.

> **Community Milestone:** `151 / 10,000 ★ (1.51%)` · **`180` Days Remaining to July 1, 2027** — if any zero-dependency tool saves you a CI outage or audit cycle, starring the repo helps push open deterministic engineering forward.

-> **Explore the Interactive AI Lab (zero signup, runs in browser):** [skupriienko.github.io/lab/](https://skupriienko.github.io/lab/) · **Ukrainian Orthography 2026:** [skupriienko.github.io/pravopys/](https://skupriienko.github.io/pravopys/)

<div align="center">
  <a href="https://skupriienko.github.io/lab/formal-verify/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
      <img alt="5-Layer Deterministic Systems and Formal Verification Stack" src="assets/architecture-light.svg" width="100%">
    </picture>
  </a>
</div>

<details>
<summary><strong>30-Second Zero-Install Quickstart (CLI &amp; Stdio MCP)</strong></summary>

```bash
# Run any zero-dependency formal verifier or AI protocol immediately with uvx
uvx --from "git+https://github.com/skupriienko/trifecta-guard.git" trifecta-guard --help
uvx --from "git+https://github.com/skupriienko/exact-lens.git" exact-lens --help

# Or install cleanly with zero third-party Python dependencies
pip install "git+https://github.com/skupriienko/trifecta-guard.git"
```

```json
{
  "mcpServers": {
    "trifecta-guard": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/skupriienko/trifecta-guard.git", "trifecta-guard-mcp"]
    },
    "git-cortex": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/skupriienko/git-cortex.git", "git-cortex", "mcp"]
    }
  }
}
```

</details>

---

### Flagship Open Standards & Security Gateways

| Project | Focus | Scale & Architecture | Live Lab |
| :--- | :--- | :--- | :--- |
| **[pause-effect](https://github.com/skupriienko/pause-effect)** | Zero-GPU Sparse NLP (`Apache-2.0`) | `v2.0.5` scans `2%–8%` pause-anchored tokens at **533.70 ops/sec** (`3.74x` Rust `cdylib`) + 8k context skeletonizer | [Try Live](https://skupriienko.github.io/lab/pause-effect/) |
| **[mcp-spendguard](https://github.com/skupriienko/mcp-spendguard)** | L7 MCP Security (`Apache-2.0`) | `v1.0.3` **~0.08 ms/call** STDIO sanitizer, `SHA-256` `mcp-lock.json` pinning, OWASP MCP03 scan & 3-strike breaker | [Try Live](https://skupriienko.github.io/lab/mcp-spendguard/) |
| **[qloom](https://github.com/skupriienko/qloom)** | Agent State & Waves (`Apache-2.0`) | `v2.0.5` `QLOOM/2.0` 6-plane algebraic state (`@charter..@pulse`), `L4->L0` compaction, Bernstein R/W waves, `qloom-rs` Pure Safe Rust core | [Try Live](https://skupriienko.github.io/lab/qloom/) |
| **[quipu](https://github.com/skupriienko/quipu)** | Tabular Data & Seals (`Apache-2.0`) | `v2.1.3` `QUIPU/2.1` OpenAPI 3.1 / JSON Schema 2020-12 aligned lossless JSON bijection, typed `@table` grids, double-entry math (`^sum`, `^net`), `SHA-256` seals, `quipu-rs` Pure Safe Rust core | [Try Live](https://skupriienko.github.io/lab/quipu/) |
| **[git-cortex](https://github.com/skupriienko/git-cortex)** | Cognitive Memory (`MIT`) | `v1.1.0` zero-dep Git `reftable` + `?mode=ro` SQLite `FTS5`/2-hop PPR/`int8` vector cognitive memory & focus router, Pure Safe Rust `#![forbid(unsafe_code)]`, `97.2% R@5 / 99.6% R@10` LongMemEval (`[vectors]`), `94.65% R@10` LoCoMo (`[stdlib]`), 19-tool MCP | [Try Live](https://skupriienko.github.io/lab/git-cortex/) |
| **[pulse-spine](https://github.com/skupriienko/pulse-spine)** | WAL Event Spine (`Apache-2.0`) | `v1.0.1` pure-Python stdlib zero-daemon SQLite WAL + DLQ + asyncio SSE/WebSocket event broker with W3C TraceContext JSONL lifecycle | [Try Live](https://skupriienko.github.io/lab/pulse-spine/) |
| **[eloquence-engine](https://github.com/skupriienko/eloquence-engine)** | Rhetoric & Prose (`Apache-2.0`) | `v2.5.2` Python + Rust `cdylib` prose auditor, context-gated `ASD-STE100`, 7-Law Rhetorical FSM & 11-tool MCP | [Try Live](https://skupriienko.github.io/lab/eloquence-engine/) |
| **[rationale-engine](https://github.com/skupriienko/rationale-engine)** | First-Principles 5-Layer (`Apache-2.0`) | `v2.0.5` Python + Pure Safe Rust decision auditor (`Generic`, `SE`, `AI/ML`), 8-audience rigor advisor, MCDA & 12-tool MCP | [Try Live](https://skupriienko.github.io/lab/rationale-engine/) |
| **[roster-engine](https://github.com/skupriienko/roster-engine)** | Roster Governance (`Apache-2.0`) | `v1.1.3` Python + Pure Safe Rust 10-echelon registry, BM25 routing, Bernstein waves, Risk-Door arbiter & 12-tool MCP | [Try Live](https://skupriienko.github.io/lab/roster-engine/) |
| **[rostra](https://github.com/skupriienko/rostra)** | Dialectical Arena (`Apache-2.0`) | `v1.2.2` multi-agent debate protocol, Dung AF grounded solver, 164-entry 8-tradition catalog & 9-tool MCP | [Overview](https://skupriienko.github.io/lab/rostra/) |
| **[taxis](https://github.com/skupriienko/taxis)** | Subagent Taxonomy (`Apache-2.0`) | `v1.0.4` 28-role cognitive taxonomy, Rezaei BWM capability weighting, Bernstein verification & 8-tool MCP | [Overview](https://skupriienko.github.io/lab/taxis/) |
| **[siglum](https://github.com/skupriienko/siglum)** | OKF v0.3 Validator (`Apache-2.0`) | `v0.1.3` trust-tier provenance (`I204`), URI/path escape guard (`E301`), lifecycle conflict solver & Stdio MCP | [Overview](https://skupriienko.github.io/lab/siglum/) |
| **[semver-gate](https://github.com/skupriienko/semver-gate)** | API & Wheel Gate (`Apache-2.0`) | `v1.0.4` AST API contract diff, PEP 562/561/770 wheel security, Classic TDD witness gate & 8-tool MCP | [Overview](https://skupriienko.github.io/lab/) |
| **[verbwire](https://github.com/skupriienko/verbwire)** | CPDLC Stdio Wire (`Apache-2.0`) | `v0.1.0` `85-95%` agent log compression via column-zero `@@TOKEN` frames, atomic SHA-256 CAS `SPILL`/`SLICE`, Pure Safe Rust worker & 6-tool MCP | [Overview](https://skupriienko.github.io/lab/) |
| **[symlease](https://github.com/skupriienko/symlease)** | AST Symbol Leases (`Apache-2.0`) | `v0.1.0` zero-copy parallel agent editing (`BODY_ONLY_PARALLEL`), Cahill SSI `rw`-cycle blocking, SQLite-WAL leases, Pure Safe Rust worker & 6-tool MCP | [Overview](https://skupriienko.github.io/lab/) |
| **[grayck](https://github.com/skupriienko/grayck)** | Deontic Compiler (`Apache-2.0`) | `v0.1.0` zero-gray deontic interlingua compiler (`P(P(x))=P(x)`), dual-tier binary ROBDD prover (`<=64` vars), `@rule_contract` HD=1 flip-test verifier, Pure Safe Rust worker (`13.62x`) & 6-tool MCP | [Overview](https://skupriienko.github.io/lab/) |
| **[trifecta-guard](https://github.com/skupriienko/trifecta-guard)** | Lethal-Trifecta AppSec (`Apache-2.0`) | `v0.1.0` static Denning lattice prover (`U & S & E == 0`), lexicographic Dinic min-cut, HMAC-SHA256 declassification, 6-stratum policy compiler (`L0..L5`), Pure Safe Rust worker & 7-tool MCP | [Try Live](https://skupriienko.github.io/lab/formal-verify/) |
| **[idemp-wcet](https://github.com/skupriienko/idemp-wcet)** | Complexity & Retry Prover (`Apache-2.0`) | `v0.1.0` algebraic band-semigroup idempotence prover (`f(f(s)) = f(s)`), Thompson-NFA ReDoS/WCET Schmitt breaker, minimal pump witness, Pure Safe Rust worker & 7-tool MCP | [Try Live](https://skupriienko.github.io/lab/formal-verify/) |
| **[exact-lens](https://github.com/skupriienko/exact-lens)** | Dimensional & Lens Prover (`Apache-2.0`) | `v0.1.0` exact `Z^8` SI dimensional & rational ring prover, bidirectional Galois schema migration verifier (`D(U(x), R(x)) = x`), Pure Safe Rust worker & 7-tool MCP | [Try Live](https://skupriienko.github.io/lab/formal-verify/) |
| **[witness-parity](https://github.com/skupriienko/witness-parity)** | Py/Rust Bisimulation (`Apache-2.0`) | `v0.1.0` synchronous Python-vs-Safe-Rust Milner bisimulator (`16` traps + `ddmin`), `O(\|AST\|)` D-algorithm test-oracle observability verifier, Pure Safe Rust worker & 7-tool MCP | [Try Live](https://skupriienko.github.io/lab/formal-verify/) |
| **[hermetic-atom](https://github.com/skupriienko/hermetic-atom)** | Hermetic & Crash-Only FS (`Apache-2.0`) | `v0.1.0` 7-coordinate hermetic `O(log N)` Merkle first-byte divergence bisector, crash-only POSIX `AtomicTxn` (`st_dev`, `fsync`, `os.replace`), Pure Safe Rust worker & 7-tool MCP | [Try Live](https://skupriienko.github.io/lab/formal-verify/) |
| **[pravopys](https://github.com/skupriienko/pravopys)** | Ukrainian Orthography 2026 (`Apache-2.0`) | `§§ 1-168` Ruff-inspired linter, formatter, LSP & 12-tool MCP | [Try Live](https://skupriienko.github.io/pravopys/) |

---

### 9-Cluster Global Diamond Directory (`67` Public Research Prototypes + `51` OSS Core + `31` Business Gateways + `10` Heritage = `159` Tools)

> Every repository below ships with zero external Python runtime dependencies (`dependencies = []`), deterministic CLI + JSON output, and Stdio MCP support across the engineering suite (interactive showcase at [skupriienko.github.io/lab/](https://skupriienko.github.io/lab/)).

<details>
<summary><strong>Cluster 1 · Multi-Agent Orchestration, Protocols & Consensus</strong> (19 repositories)</summary>

- **[skill-chaining](https://github.com/skupriienko/skill-chaining)**: `v0.1.0` autonomous multi-skill DAG and StateFuzz FSM orchestrator for large AI agent skill libraries (`200+` `SKILL.md` modules) with `Generator!=Critic` verification, Pure Safe Rust graph/FSM core & `skill-chain-mcp`

- **[verbwire](https://github.com/skupriienko/verbwire)**: `v0.1.0` column-zero `@@TOKEN` CPDLC stdio wire protocol, atomic SHA-256 CAS `SPILL`/`SLICE` (`85-95%` token savings), Pure Safe Rust worker & 6-tool MCP
- **[qloom](https://github.com/skupriienko/qloom)**: `v2.0.5` QLOOM/2.0 6-plane algebraic agent state, Bernstein R/W waves & provenance + MCP
- **[quipu](https://github.com/skupriienko/quipu)**: `v2.1.3` QUIPU/2.1 lossless columnar tabular format, double-entry math & SHA-256 seals + MCP
- **[git-cortex](https://github.com/skupriienko/git-cortex)**: `v1.1.0` zero-dep Git `reftable` + `?mode=ro` SQLite `FTS5`/2-hop PPR/`int8` vector cognitive memory & focus router, Pure Safe Rust `#![forbid(unsafe_code)]`, `97.2% R@5 / 99.6% R@10` LongMemEval (`[vectors]`), `94.65% R@10` LoCoMo (`[stdlib]`) & 19-tool MCP
- **[pulse-spine](https://github.com/skupriienko/pulse-spine)**: `v1.0.1` pure-Python stdlib zero-daemon SQLite WAL + DLQ + asyncio SSE/WebSocket event broker with W3C TraceContext JSONL lifecycle + MCP
- **[monosteer](https://github.com/skupriienko/monosteer)**: Sparse-feature concept steering, sycophancy suppressor, MDL via-negativa diff gate & Gram-Schmidt orthogonalizer + MCP
- **[operad-capsule](https://github.com/skupriienko/operad-capsule)**: Cryptographic operadic pipeline composition, salted-leaf Merkle redaction & Winternitz PQ signatures + MCP
- **[roster-engine](https://github.com/skupriienko/roster-engine)**: `v1.1.3` 10-echelon multi-agent roster governance, BM25 routing, Bernstein waves & 12-tool MCP
- **[rostra](https://github.com/skupriienko/rostra)**: `v1.2.2` dialectical multi-agent debate protocol, Dung AF solver & adversarial arenas + 9-tool MCP
- **[taxis](https://github.com/skupriienko/taxis)**: `v1.0.4` 28-role subagent taxonomy, Rezaei BWM weighting & Bernstein wave planner + 8-tool MCP
- **[concurrency-gate](https://github.com/skupriienko/concurrency-gate)**: Symmetric Bernstein (RAW/WAR/WAW) disjoint-set scheduler for parallel agents
- **[mcp-chaining](https://github.com/skupriienko/mcp-chaining)**: Topological MCP tool mesh, BM25+trigram discovery & sandboxed sub-loops
- **[tool-chaining](https://github.com/skupriienko/tool-chaining)**: Universal meta-orchestrator & iterative 3-color DFS execution graph engine
- **[bounded-search](https://github.com/skupriienko/bounded-search)**: Single-pass token-bounded 4-step codebase search funnel
- **[expel](https://github.com/skupriienko/expel)**: SQLite FTS5 experiential failure memory & cross-session corrective invariants
- **[handoff-pack](https://github.com/skupriienko/handoff-pack)**: HMAC-SHA256 signed handoff packets, L0-L4 knapsack packer & secret redaction
- **[lats-bft](https://github.com/skupriienko/lats-bft)**: UCT Monte-Carlo tree search, 3f+1 BFT consensus & PageRank epistemic reputation
- **[desirepath](https://github.com/skupriienko/desirepath)**: Pheromone-decay multi-path graph router, CLI desire-path miner & Gestalt gap detector

</details>

<details>
<summary><strong>Cluster 2 · Code Intelligence, AST Refactoring & Rust/FFI</strong> (19 repositories)</summary>

- **[code-probatio](https://github.com/skupriienko/code-probatio)**: `v0.1.0` software-verification epistemology prover: weakest-precondition & Curry-Howard AST proof-certificate verifier, Deborah Mayo post-data severe mutation-power prover & 5-rung epistemic escalation gate, Pure Safe Rust worker & MCP · [Live Lab](https://skupriienko.github.io/lab/probatio/)

- **[exact-lens](https://github.com/skupriienko/exact-lens)**: `v0.1.0` exact `Z^8` SI dimensional & rational arithmetic prover + bidirectional Galois schema migration verifier (`D(U(x), R(x)) = x`), Pure Safe Rust worker & 7-tool MCP
- **[idemp-wcet](https://github.com/skupriienko/idemp-wcet)**: `v0.1.0` algebraic retry idempotence prover (`f(f(s)) = f(s)`) & linear-time Thompson-NFA ReDoS/WCET Schmitt breaker, Pure Safe Rust worker & 7-tool MCP
- **[witness-parity](https://github.com/skupriienko/witness-parity)**: `v0.1.0` differential Python-vs-Safe-Rust Milner bisimulation (`ddmin`) & `O(|AST|)` D-algorithm Boolean test-oracle sensitivity verifier, Pure Safe Rust worker & 7-tool MCP
- **[hermetic-atom](https://github.com/skupriienko/hermetic-atom)**: `v0.1.0` 7-coordinate hermetic `O(log N)` Merkle first-byte divergence bisector & crash-only POSIX `AtomicTxn` (`st_dev`, `fsync`, `os.replace`), Pure Safe Rust worker & 7-tool MCP

- **[symlease](https://github.com/skupriienko/symlease)**: `v0.1.0` zero-copy parallel agent editing via AST signature vs body hashes (`BODY_ONLY_PARALLEL`), Cahill SSI `rw`-cycle blocking, SQLite-WAL & 6-tool MCP
- **[amdahl-liebig](https://github.com/skupriienko/amdahl-liebig)**: Deterministic Amdahl/Gunther USL concurrency fitter, Liebig's Barrel bottleneck solver, Debye file heat & Critical-Period lock-in auditor + MCP · [Live Lab](https://skupriienko.github.io/lab/)
- **[smt-cad](https://github.com/skupriienko/smt-cad)**: Deterministic SMT parametric geometry, compliant flexure synthesis, G-code envelope verification & Kalman residual calibration + MCP

- **[code-graph](https://github.com/skupriienko/code-graph)**: Lexical-scope Python AST call-graph & refactoring blast-radius analyzer
- **[semver-gate](https://github.com/skupriienko/semver-gate)**: `v1.0.4` AST API contract, PEP 562/561/770 wheel security & Classic TDD witness gate + 8-tool MCP
- **[flowtoc](https://github.com/skupriienko/flowtoc)**: Goldratt Theory-of-Constraints wait-state, bus-factor & tectonic co-change profiler
- **[rustport](https://github.com/skupriienko/rustport)**: AST hot-loop detector & Pure Safe Rust FFI breakeven/dual-fallback scaffolder
- **[cicerograph](https://github.com/skupriienko/cicerograph)**: Differential folded-stack flamegraph comparator & Amdahl speedup narrator
- **[stratigraph](https://github.com/skupriienko/stratigraph)**: Geological git-history sedimentary layer, S-N fatigue & co-change shear analyzer
- **[apoptosis](https://github.com/skupriienko/apoptosis)**: Dead AST symbol, zombie CLI flag, Shannon drift & TTL deprecation apoptosis gate
- **[commit-rhetor](https://github.com/skupriienko/commit-rhetor)**: AST boilerplate-to-essence ratio linter, causal changelog & CI fail-fast ordering
- **[shoshin-gate](https://github.com/skupriienko/shoshin-gate)**: Blind anonymized PR diff reviewer, Aristotelian Matter-vs-Form & commit-rationale gate
- **[api-archeology](https://github.com/skupriienko/api-archeology)**: Legacy endpoint stability scorer, sunset header validator & MDD spec->code bijection
- **[hypobisect](https://github.com/skupriienko/hypobisect)**: Parallel hypothesis state-superposition evaluator & logarithmic invariant bisector

</details>

<details>
<summary><strong>Cluster 3 · Test Reliability, Chaos, Security & Supply Chain</strong> (24 repositories)</summary>

- **[pkg-probatio](https://github.com/skupriienko/pkg-probatio)**: `v0.3.0` universal polyglot package-building prover with Conda-build support and 15 static provers (recipe Galois MUS, archive relocation/symbol closure, CI log autopsy, RPATH lattice, free-threaded ABI, CEP-13 parity), Pure Safe Rust worker & MCP · [Live Lab](https://skupriienko.github.io/lab/probatio/)
- **[fault-trairupya](https://github.com/skupriienko/fault-trairupya)**: `v0.1.0` deductive debugging & CI prover: Dharmakirti Trairupya necessary-sign fault localization, Belnap-Dunn 4-valued flaky-CI bilattice & AI-patch double-run provenance cut verifier, Pure Safe Rust worker & MCP · [Live Lab](https://skupriienko.github.io/lab/probatio/)
- **[custody-taint](https://github.com/skupriienko/custody-taint)**: `v0.1.0` evidentiary provenance prover: exclusionary taint dominator/min-cut analyzer, C2PA-style media edit-DAG tamper-window verifier & Menger vertex-disjoint independent corroboration engine, Pure Safe Rust worker & MCP · [Live Lab](https://skupriienko.github.io/lab/probatio/)
- **[trifecta-guard](https://github.com/skupriienko/trifecta-guard)**: `v0.1.0` static Denning information-flow lattice prover (`U & S & E == 0`) with lexicographic Dinic minimum capability cuts and 6-stratum agent deontic policy compiler (`L0..L5`) + 7-tool MCP · [Live Lab](https://skupriienko.github.io/lab/formal-verify/)

- **[percolate-sre](https://github.com/skupriienko/percolate-sre)**: Deterministic SplitMix64 percolation cascade simulator, Patient-Zero root-cause ranker, Weber-Fechner alert adapter & Le Chatelier load-shedder + MCP · [Live Lab](https://skupriienko.github.io/lab/)
- **[undo-fix-gate](https://github.com/skupriienko/undo-fix-gate)**: `v1.0.0` deterministic undoable patch & fix verification gate with rollback invariants + MCP
- **[meter-guard](https://github.com/skupriienko/meter-guard)**: Deterministic token/cost metering & budget-cap guard for MCP and agentic pipelines (CLI)
- **[otel-breaker](https://github.com/skupriienko/otel-breaker)**: OpenTelemetry trace-budget & error-rate circuit breaker for distributed agent workflows (CLI)

- **[mcp-spendguard](https://github.com/skupriienko/mcp-spendguard)**: `v1.0.3` L7 STDIO MCP sanitizer (~0.08 ms/call), SHA-256 lockfile pinning & 3-strike breaker
- **[skill-scanner](https://github.com/skupriienko/skill-scanner)**: Static security & multiline prompt-injection scanner for AI agent skills
- **[hook-guard](https://github.com/skupriienko/hook-guard)**: Streaming 8,000-char ceiling enforcer with SHA-256 receipts preventing silent truncation
- **[statefuzz](https://github.com/skupriienko/statefuzz)**: 7-invariant plan state-machine verifier & SplitMix64 path fuzzer
- **[flakegate](https://github.com/skupriienko/flakegate)**: sys.monitoring post-mortem flight recorder, SplitMix64 chaos injector & Markdown doctest
- **[conda-polyglot-lock](https://github.com/skupriienko/conda-polyglot-lock)**: Bidirectional Conda/UV/Cargo lockfile translator & Rust SPDX license prover
- **[thymus-waf](https://github.com/skupriienko/thymus-waf)**: Negative-selection artificial immune API/MCP payload WAF & legacy schema shim
- **[stigmergy-guard](https://github.com/skupriienko/stigmergy-guard)**: Stigmergic deadlock watchdog, immune whitelisting & TTL token apoptosis
- **[evopip](https://github.com/skupriienko/evopip)**: Dependency bus-factor blast-radius scorer, Pareto SemVer solver & license prover
- **[memento-ci](https://github.com/skupriienko/memento-ci)**: Crash flight-recorder causal log slicer, contract verifier & stoic pre-mortem CI
- **[kintsugi-chaos](https://github.com/skupriienko/kintsugi-chaos)**: Incident Golden-Seam invariant verifier, naive-agent chaos & Via-Negativa shell linter
- **[episentry](https://github.com/skupriienko/episentry)**: Primary-source citation Geiger counter, Black-Mirror abuse matrix & backdoor AST scan
- **[clinproto-qa](https://github.com/skupriienko/clinproto-qa)**: Non-diagnostic software-QA verifier for HL7 FHIR contraindication & milestone FSMs
- **[openvex-gate](https://github.com/skupriienko/openvex-gate)**: EU CRA CSAF 2.0, OpenVEX v0.2.0, SBOM, ENISA EUVD & 24h Art. 14 SRP linter + MCP
- **[pciscript-guard](https://github.com/skupriienko/pciscript-guard)**: PCI DSS 4.0.1 6.4.3 & 11.6.1 payment-script authorization, SRI/CSP & QSA ledger + MCP
- **[pact-pcf](https://github.com/skupriienko/pact-pcf)**: WBCSD PACT v3.0.0 ProductFootprint JSON Schema, Decimal mass-balance & OIDC/Events gate + MCP

</details>

<details>
<summary><strong>Cluster 4 · Spec-Driven Engineering, Governance & Harnesses</strong> (15 repositories)</summary>

- **[grayck](https://github.com/skupriienko/grayck)**: `v0.1.0` zero-gray deontic interlingua compiler (`P(P(x))=P(x)`), dual-tier binary bitset/ROBDD prover (`<=64` vars), `@rule_contract` HD=1 flip-test synthesizer, Pure Safe Rust worker & 6-tool MCP
- **[agent-ready](https://github.com/skupriienko/agent-ready)**: 12-pillar static CI/CD & live-URL scanner for AI agent web readiness, `llms.txt`, RFC 9727/9728, MCP server cards, A2A, WebMCP & Bot Auth + MCP · [Live Lab](https://skupriienko.github.io/lab/)
- **[specdrift](https://github.com/skupriienko/specdrift)**: Deterministic AST-to-spec drift detector enforcing EARS/SDD contract parity across code & docs (CLI)
- **[context-cascade](https://github.com/skupriienko/context-cascade)**: 5-layer Cascade Context Mapping (`L0-L4`) token budget linter, KV-cache stability auditor, polarity conflict detector & progressive-disclosure optimizer + MCP · [Live Lab](https://skupriienko.github.io/lab/)

- **[agent-sdlc](https://github.com/skupriienko/agent-sdlc)**: 6-phase spec-driven artifact workflow engine (intent->spec->plan->tasks->tests->receipt)
- **[metaharness](https://github.com/skupriienko/metaharness)**: Level-2 recursive meta-harness auditing skill sizes, rule budgets & 8k hooks
- **[siglum](https://github.com/skupriienko/siglum)**: `v0.1.3` Open Knowledge Format (OKF v0.3) bundle validator, trust-tier auditor & URI resolver + MCP
- **[rationale-engine](https://github.com/skupriienko/rationale-engine)**: `v2.0.5` 5-layer first-principles decision auditor, 8-audience rigor advisor & MCDA + 12-tool MCP
- **[skill-breed](https://github.com/skupriienko/skill-breed)**: Biomimetic 4-allele interspecific cross-breeding & heterosis-gated skill synthesis
- **[donegate](https://github.com/skupriienko/donegate)**: Agent readiness scorer, Proof-of-Done completion gate & AST-to-README drift detector
- **[scriptforge](https://github.com/skupriienko/scriptforge)**: Python/Rust dev-environment security auditor, micro-CLI gate & launch pack compiler
- **[kredo-gate](https://github.com/skupriienko/kredo-gate)**: Constitutional value-alignment linter, bicameral veto gate & anti-lucky-pass prover
- **[argborrow](https://github.com/skupriienko/argborrow)**: Rust borrow-checker lifetime/ownership semantics applied to formal argument & ADR DAGs
- **[decidestack](https://github.com/skupriienko/decidestack)**: gdb + git-commit for high-stakes decisions: stack frames, Popper falsifiers & Brier scores
- **[lexblame](https://github.com/skupriienko/lexblame)**: Deterministic DOI/ISBN/statute citation verifier & git-blame modal regulatory differ

</details>

<details>
<summary><strong>Cluster 5 · Rhetoric, Writing, Linguistics & Knowledge Integrity</strong> (14 repositories)</summary>

- **[stemma-evid](https://github.com/skupriienko/stemma-evid)**: `v0.1.0` textual provenance prover: Aikhenvald/Murray multi-hop hearsay-laundering detector, Lingens fact-vs-opinion & Onus-Probandi partitioner, Lachmann stemma + Sparse-Merkle citation codec, Pure Safe Rust worker & MCP · [Live Lab](https://skupriienko.github.io/lab/probatio/)

- **[contra-lex](https://github.com/skupriienko/contra-lex)**: Contra Proferentem contract asymmetry scorer, cross-team Semantic Chirality detector, Zipf-Mandelbrot profiler & RFC Abilene-paradox consensus auditor + MCP · [Live Lab](https://skupriienko.github.io/lab/)

- **[pause-effect](https://github.com/skupriienko/pause-effect)**: `v2.0.5` zero-GPU sparse prosodic topic extractor (533+ ops/sec), 8k skeletonizer & MCP
- **[eloquence-engine](https://github.com/skupriienko/eloquence-engine)**: `v2.5.2` classical rhetoric, cadence, euphony, context-gated ASD-STE100 & 11-tool MCP
- **[ste-writer](https://github.com/skupriienko/ste-writer)**: ASD-STE100 Issue 9 & anti-AI fluff writing linter for deterministic specs
- **[pravopys](https://github.com/skupriienko/pravopys)**: Ukrainian Orthography 2026 (§§ 1-168) Ruff-inspired linter, formatter, LSP & 12-tool MCP · [Live Lab](https://skupriienko.github.io/pravopys/)
- **[intentcodec](https://github.com/skupriienko/intentcodec)**: Fillmore case-grammar semantic-frame codec & de re / de dicto entity binding verifier
- **[gardenpath](https://github.com/skupriienko/gardenpath)**: SQ3R structural map, Sapir-Whorf agency lexicon & Garden-Path ambiguity linter
- **[stylometry](https://github.com/skupriienko/stylometry)**: Authorial stylometric fingerprint, AI-slop divergence verifier & foresight trees
- **[negolint](https://github.com/skupriienko/negolint)**: Pre-send negotiation linter: BATNA/anchor check, accommodation & stance-shift audit
- **[praemissa](https://github.com/skupriienko/praemissa)**: Assumption-backed task DAG, Kuleshov montage analyzer & enthymeme premise extractor
- **[myelingc](https://github.com/skupriienko/myelingc)**: Sub-50ms Rust Markdown/OKF vault mark-and-sweep GC, Ebbinghaus decay & Hebbian edges
- **[bm25-sieve](https://github.com/skupriienko/bm25-sieve)**: Zero-LLM Pure Safe Rust BM25 + Jaccard/MinHash feed & research deduplicator
- **[zettellink](https://github.com/skupriienko/zettellink)**: Steelman counter-hypothesis builder, Zettelkasten blind-spot & Shoshin anomaly scanner

</details>

<details>
<summary><strong>Cluster 6 · Strategy, Dialectics & Creative Synthesis</strong> (10 repositories)</summary>

- **[agudeza](https://github.com/skupriienko/agudeza)**: Koestler bisociation & Gracian Agudeza orthogonal-domain collision synthesizer
- **[tetralemma](https://github.com/skupriienko/tetralemma)**: Catuskoti 4-quadrant tetralemma reframer & zero-based sunk-cost eviction gate
- **[dialectica](https://github.com/skupriienko/dialectica)**: Hegelian synthesis, CBT distortion deconstructor & 3rd-person Illeism advisor
- **[tradeoff-crucible](https://github.com/skupriienko/tradeoff-crucible)**: 39x39 engineering contradiction matrix, 40 inventive principles & Ideal Final Result compiler
- **[shadowcards](https://github.com/skupriienko/shadowcards)**: Adversarial shadow-assumption challenger, card-collision & role-inversion decks
- **[inner-council](https://github.com/skupriienko/inner-council)**: Multi-archetype internal boardroom simulator, values compass & narrative alchemy
- **[kairos-oracle](https://github.com/skupriienko/kairos-oracle)**: Opportune-window irreversibility simulator & 300-maxim situational decision matrix
- **[strategos](https://github.com/skupriienko/strategos)**: Force-concentration terrain allocator, 5-Dysfunctions health & Conway's-Law auditor
- **[oceanradar](https://github.com/skupriienko/oceanradar)**: Blue-Ocean ERRC feature-overlap scanner, 1% negative-outlier sensor & Roche-limit split
- **[zeigarnik](https://github.com/skupriienko/zeigarnik)**: Zeigarnik 2-min starter, activation-energy decomposer & abandoned-branch salvage

</details>

<details>
<summary><strong>Cluster 7 · Quantitative Risk, Cohort Analytics & Org Dynamics</strong> (10 repositories)</summary>

- **[savi-evalue](https://github.com/skupriienko/savi-evalue)**: `v0.1.0` exact-rational scientific inference engine: anytime-valid Ville supermartingale & e-BH monitor, VanderWeele-Ding confounding E-value + mechanistic gate & Popperian TOST kill-tripwire compiler, Pure Safe Rust worker & MCP · [Live Lab](https://skupriienko.github.io/lab/probatio/)

- **[keystone-org](https://github.com/skupriienko/keystone-org)**: Paine ecological keystone trophic-cascade simulator, Granovetter weak-tie bridge finder, Shannon/KL entropy delegation & Ricardo opportunity-cost allocator + MCP · [Live Lab](https://skupriienko.github.io/lab/)
- **[causal-do](https://github.com/skupriienko/causal-do)**: Interventional causal twin & counterfactual incident attribution engine with Pure Safe Rust graph core, do-calculus, d-separation & Shapley attribution + MCP

- **[fattail-sim](https://github.com/skupriienko/fattail-sim)**: Deterministic Pareto/Cauchy Monte-Carlo VaR/CVaR & Roche-limit stress simulator
- **[barbell-ev](https://github.com/skupriienko/barbell-ev)**: Taleb 90/10 barbell allocator, life-hour opportunity-cost & Pascal expected-value gate
- **[cohortpulse](https://github.com/skupriienko/cohortpulse)**: Zero-dep deterministic RFM, churn/LTV cohort modeling & persuasion path planner
- **[meetpulse](https://github.com/skupriienko/meetpulse)**: Calendar meeting-entropy burn rate, blind stance dispersion & async-readiness gate
- **[eqmirror](https://github.com/skupriienko/eqmirror)**: Conflict-deescalation NVC state machine, valence-arousal fronts & accommodation meter
- **[tacitmarket](https://github.com/skupriienko/tacitmarket)**: Tacit-competency & crisis-playbook matcher paired with SKILL.md marketplace linter
- **[wavecache](https://github.com/skupriienko/wavecache)**: Boltzmann free-energy KV eviction, Haar wavelet telemetry & hazard-decay CLI cache

</details>

<details>
<summary><strong>Cluster 8 · Cognitive Ergonomics, Habits, PKM & NLP/Data Legacy</strong> (23 repositories)</summary>

- **[zpd-forge](https://github.com/skupriienko/zpd-forge)**: Open-ended ZPD curriculum generator, MAP-Elites quality-diversity explorer, bounded Kripke invariant checker & Gittins-index R&D compute allocator + MCP

- **[cogtop](https://github.com/skupriienko/cogtop)**: Rust TUI/CLI uniting cognitive-load profiling, FOCUS-3 WIP cap & chronotype scheduling
- **[habitops-diff](https://github.com/skupriienko/habitops-diff)**: Declarative YAML routine-as-code reconciler with Higuchi fractal stability & entropy
- **[stoic-gate](https://github.com/skupriienko/stoic-gate)**: Stoic dichotomy-of-control intake classifier & emotional stressor circuit breaker
- **[aporia](https://github.com/skupriienko/aporia)**: Skill & competency prerequisite DAG pinpointing Socratic aporia gaps & minimal paths
- **[ultradian](https://github.com/skupriienko/ultradian)**: Chronotype peak/trough matcher, 90/20 ultradian packer & circadian defect-risk scorer
- **[mnemosyne](https://github.com/skupriienko/mnemosyne)**: Skill-DAG curriculum synthesizer, Protege-Effect Feynman evaluator & FSRS pacer
- **[neuroflux](https://github.com/skupriienko/neuroflux)**: Shannon/Boltzmann multi-domain disorder alerts, fractal habit tree & myelination curve
- **[focusblade](https://github.com/skupriienko/focusblade)**: Strict 7+/-2 / FOCUS-3 WIP gate, deadline scope-amputation & Peak-End scorer
- **[focuswall](https://github.com/skupriienko/focuswall)**: Distraction-domain blocklist, context-switch cooldown & Markdown frontmatter syncer
- **[entelechy](https://github.com/skupriienko/entelechy)**: Principles atlas compiler, calendar/git-log values drift auditor & Arete milestone graph
- **[ukrainian-stopwords](https://github.com/skupriienko/ukrainian-stopwords)**: 66★ · Curated Ukrainian stopword corpus for NLP pipelines
- **[python-atlas](https://github.com/skupriienko/python-atlas)**: 47★ · Curated Python engineering & learning roadmap
- **[ukrainian-sentiment](https://github.com/skupriienko/ukrainian-sentiment)**: 15★ · Ukrainian sentiment analysis lexicons & benchmarks
- **[conda-handbook](https://github.com/skupriienko/conda-handbook)**: 8★ · Conda packaging, binary ABI & environment migration reference
- **[colab-postgres](https://github.com/skupriienko/colab-postgres)**: 4★ · Python + PostgreSQL workflows for Google Colab
- **[pyxtract](https://github.com/skupriienko/pyxtract)**: 1★ · Fast structured data extraction utilities in Python
- **[docurl-parser](https://github.com/skupriienko/docurl-parser)**: Document & URL content extraction toolkit
- **[kyiv-weather](https://github.com/skupriienko/kyiv-weather)**: Deterministic Kyiv weather data scraper
- **[gmail-reader](https://github.com/skupriienko/gmail-reader)**: Lightweight Gmail automation & message parser
- **[serp-links](https://github.com/skupriienko/serp-links)**: Search result link extraction utility
- **[jobscraper](https://github.com/skupriienko/jobscraper)**: Automated job listing aggregation scraper
- **[python-reading](https://github.com/skupriienko/python-reading)**: Python technical article corpus & parser

</details>

<details>
<summary><strong>Cluster 9 · Regulatory, FinOps &amp; Enterprise Compliance Gateways</strong> (25 repositories)</summary>

- **[qualitas](https://github.com/skupriienko/qualitas)**: `v0.3.0` industrial & IT quality management, standardization, certification and flow engineering engine (SPC, FMEA/8D, ISO 9001 readiness, DORA/SRE/Little's Law), Pure Safe Rust worker & MCP

- **[battery-dpp](https://github.com/skupriienko/battery-dpp)**: Prevent EU Battery Regulation (2023/1542) market-access blocks. Validates Digital Product Passport JSON-LD, GS1 Digital Link QR...
- **[cbpr-gate](https://github.com/skupriienko/cbpr-gate)**: Stop cross-border wire repairs and SEPA Verification-of-Payee failures before settlement. Validates CBPR+ pacs.008/pain.001 structured...
- **[cdisc-gate](https://github.com/skupriienko/cdisc-gate)**: Stop FDA eCTD Technical Rejection Criteria (TRC) refusals before submission. Validates CDISC Define-XML 2.1, SDTM/ADaM OID...
- **[ddex-gate](https://github.com/skupriienko/ddex-gate)**: Eliminate DSP ingest rejections and royalty-split disputes before delivery. Validates DDEX ERN 4.3/4.3.2 XML, CISAC CWR v2.1/v2.2,...
- **[dispute-autopsy](https://github.com/skupriienko/dispute-autopsy)**: Stop losing winnable Visa CE 3.0 chargebacks and silent subscription revenue leaks. Assembles deterministic CE 3.0 evidence bundles and...
- **[dora-xbrl](https://github.com/skupriienko/dora-xbrl)**: Catch EU DORA (ITS 2024/2956) 15-table Register of Information failures before NCA submission. Validates xBRL-CSV foreign keys, EUIDs,...
- **[edi856-guard](https://github.com/skupriienko/edi856-guard)**: Prevent costly retail chargebacks from broken ASC X12 856 ASNs. Enforces GS1 Mod-10 SSCC-18/GTIN check digits, 3-way PO/ASN/Invoice...
- **[eforms-gate](https://github.com/skupriienko/eforms-gate)**: Stop EU TED eForms UBL 2.3 notices from failing portal submission over missing BT-fields, bad CPV check digits, or invalid NUTS codes —...
- **[emir-upi](https://github.com/skupriienko/emir-upi)**: Stop ESMA/FCA EMIR Refit trade repository rejections before T+1 deadlines. Validates ISO 20022 auth.030 XML, UTI/LEI mod-97, ANNA DSB...
- **[eudr-geojson](https://github.com/skupriienko/eudr-geojson)**: Eliminate EU TRACES NT polygon rejections before due-diligence filing. Validates WGS84 GeoJSON ring closure, anti-self-intersection, and...
- **[ferc881-gate](https://github.com/skupriienko/ferc881-gate)**: Prevent FERC eForms XBRL rejections and Order 881 transmission-rating compliance gaps. Validates Form 1/2/6/60/714 filings and TROLIE...
- **[iata-dgd](https://github.com/skupriienko/iata-dgd)**: Stop air-cargo holds and IATA DGR fines before tendering freight. Validates IATA e-DGD XML, UN 3480/3481/3090 lithium battery <=30% SoC...
- **[ics2-gate](https://github.com/skupriienko/ics2-gate)**: Prevent EU ICS2 Release 3 customs holds before cargo loads. Validates ENS XML, EU EORI identifiers, 6-digit WCO HS codes, consignee...
- **[iris-1099da](https://github.com/skupriienko/iris-1099da)**: Eliminate IRS IRIS Form 1099-DA schema rejections and TIN penalties before tax filing. Validates Pub 5719 XML, TIN/CUSIP/DTI check...
- **[ksef-gate](https://github.com/skupriienko/ksef-gate)**: Stop Polish KSeF 2.0 FA(3) e-invoice rejections before submission — zero-dependency XML schema, NIP mod-11, P_13..P_15 VAT arithmetic,...
- **[mismo-gate](https://github.com/skupriienko/mismo-gate)**: Reject bad Fannie Mae / Freddie Mac UAD 3.6 & UCD MISMO v3.6 appraisal XML before GSE submission—deterministic C1-C6/Q1-Q6, comp...
- **[ooxml-scrub](https://github.com/skupriienko/ooxml-scrub)**: Stop hidden Excel sheets, tracked Word changes, speaker notes, and author metadata from leaking into Virtual Data Rooms—deterministic...
- **[openbim-gate](https://github.com/skupriienko/openbim-gate)**: Stop BIM handover rejections before site coordination. Verifies IFC 4.3 STEP/XML models against buildingSMART IDS 1.0 Entity,...
- **[peppol-guard](https://github.com/skupriienko/peppol-guard)**: Stop failing Peppol, EN 16931, and LHDN MyInvois gateways on silent XML/VAT/IBAN errors: deterministic UBL 2.1 & CII compliance guard...
- **[stirshaken-gate](https://github.com/skupriienko/stirshaken-gate)**: Stop carrier call-blocking and FCC RMD enforcement actions before deployment. Validates FCC Robocall Mitigation filings, RFC 8225...
- **[subproc-sync](https://github.com/skupriienko/subproc-sync)**: Catch undeclared shadow subprocessors in Terraform/OpenTofu plans before deploy — GDPR Art. 28 DPA notice-window timer and Trust-Center...
- **[verifactu-gate](https://github.com/skupriienko/verifactu-gate)**: Prevent Spain AEAT Veri*factu rejections and broken invoice hash chains—deterministic Alta/Anulacion SHA-256 Huella, NIF/CIF/NIE, and QR...
- **[vies-vault](https://github.com/skupriienko/vies-vault)**: Stop VAT audit clawbacks on zero-rated EU B2B invoices: deterministic VIES receipt verification, fuzzy trader-address matching, and...
- **[wh347-guard](https://github.com/skupriienko/wh347-guard)**: Stop US DOL WH-347 certified payroll rejections and Davis-Bacon back-wage penalties before submission: prevailing wage, fringe benefit...

</details>

---

### Core Production Stack & Engineering Capabilities

| Cluster | Technologies & Verified Engineering Practices |
| :--- | :--- |
| **1. Languages & Services** | `Python` (`5+y`: `asyncio`, `FastAPI`, `Pydantic`, `Pandas`, strict typing) · `Rust` (`#![forbid(unsafe_code)]`, `cdylib` FFI & std-only CLI) · `Vanilla ES6+ / HTML5 Canvas` · `Bash` (`5+y`) · `C/C++` |
| **2. Packaging & Binary ABI** | `PyPI / wheel` (`5+y`) · `conda-forge / conda-build` (`--only-binary`, `cp310–cp314` migrations) · `Cargo` · `setuptools-scm` · `CMake / Meson / Make` · `GCC / Clang / MSVC` · `MSYS2` (`4+y`) · `CUDA` · `patchelf / ldd / otool / dumpbin` |
| **3. AI Protocols, RAG & Docs** | `MCP / A2A / WebMCP` · `Agentic RAG` (`llms.txt`, RFC 9727, ARD, `auth.md`) · `Docling / TableFormer / PyMuPDF / python-docx / lxml` · `SQLite FTS5` · `Knowledge Graphs` · `Ukrainian & Multilingual NLP` |
| **4. Edge & Supply-Chain Sec** | `Cloudflare WAF` (60%+ scraper offload, mTLS, TLS 1.3) · `OWASP MCP03` · `Strict CSP / Trusted Types / SHA-384 SRI` · `systemd ProtectSystem=strict` · `CVE / Dependency Auditing` |
| **5. Infra & Zero-Downtime** | `Linux` (`5+y`) · `macOS` (`5+y`) · `Nginx` · `KVM/QEMU` · `Blue-Green LTS migrations` (`RTO < 60s`) · `AWS S3` (Object Storage) · `Docker` · `GitHub Actions` (`4+y`, SHA-pinned CI) · `PostgreSQL / MariaDB / Redis / SQLite WAL` |
| **6. QA, Formal & SEO/AEO** | `pytest` (`4+y`) · `Ruff` · `mypy / Pyright` · `ROBDD / Denning Lattice / Dinic Min-Cut / Py↔Rust Bisimulation` · `Classic TDD` · `AST Fuzzing` · `Core Web Vitals` (`Lighthouse 95–100`) · `Schema.org JSON-LD` |

---

<p align="center">
  <strong>Full Showcase &amp; Interactive Lab:</strong> <a href="https://skupriienko.github.io/lab/">skupriienko.github.io/lab/</a> &nbsp;·&nbsp; <strong>Pravopys-2026:</strong> <a href="https://skupriienko.github.io/pravopys/">/pravopys/</a> &nbsp;·&nbsp; <strong>GitHub:</strong> <a href="https://github.com/skupriienko">Serhii Kupriienko (@skupriienko)</a> &nbsp;·&nbsp; <strong>Connect:</strong> <a href="https://www.linkedin.com/in/serhii-kupriienko/">LinkedIn</a>
</p>
<p align="center">
  <sub>Separate public ecosystem: <a href="https://github.com/toqkor">toqkor</a> (<code>tqr-core</code>, <code>tqr-packs</code>). All repository counts and star milestones above are strictly <code>@skupriienko</code>-scoped.</sub>
</p>
