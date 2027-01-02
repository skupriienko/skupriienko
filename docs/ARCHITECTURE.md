# Architecture: `skupriienko` (GitHub Profile Hub)

`skupriienko` is the public GitHub profile repository (`https://github.com/skupriienko`) presenting **161 public repositories** (**159 zero-dependency Python & Pure Safe Rust (`#![forbid(unsafe_code)]`) engineering tools + 2 Hub repos**) across **9 discovery clusters**, anchored by the **golden exemplar `grayck`** (deontic interlingua compiler with dual-tier ROBDD prover) and linked to the **23 Interactive AI Lab workbenches** (`https://skupriienko.github.io/lab/`) and **Pravopys-2026** (`https://skupriienko.github.io/pravopys/`).

Community milestone snapshot (`@skupriienko`-scoped): **`151 / 10,000 ★ (1.51%)` · `180` days remaining to July 1, 2027**.

## Profile & Discovery Architecture (ASCII Diagram)

```text
+-----------------------------------------------------------------------+
|  GitHub Profile: `https://github.com/skupriienko`                     |
|  - Dark/Light SVG banners (`assets/banner-dark.svg`, `banner-light`)  |
|  - Flat-square shields.io badges (23 Workbenches+Pravopys, 161 Repos) |
|  - Community Milestone: 151 / 10,000 ★ (1.51%) · 180d to 2027-07-01   |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  Flagship Table (22 Featured Standards, Provers & Security Gateways)  |
|  - Golden Exemplar : `grayck` (deontic compiler, ROBDD, Safe Rust)    |
|  - Core Protocols  : `quipu`, `qloom`, `verbwire`, `symlease`         |
|  - NLP & Memory    : `pause-effect`, `git-cortex`, `pravopys`         |
|  - Formal Provers  : `trifecta-guard`, `idemp-wcet`, `exact-lens`     |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  9-Cluster Collapsible Directory (`<details>` · 159 Tools)            |
|  - Cluster 1–8 : Multi-agent, AST/Rust, Chaos/Sec, Spec/SDD, Rhetoric,|
|                  Strategy, Quant Risk, Cognitive/PKM/Heritage         |
|  - Cluster 9   : 25 Regulatory, FinOps & Enterprise Compliance Gates  |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  Live Destinations: `skupriienko.github.io/lab/` & `/pravopys/`       |
+-----------------------------------------------------------------------+
```

## Repository Structure & Key Assets

| Path | Responsibility | Notes |
| :--- | :--- | :--- |
| `README.md` | Public GitHub profile README | Rendered directly on `github.com/skupriienko` |
| `assets/banner-dark.svg` | Dark-mode hero banner | Selected via `<picture>` `prefers-color-scheme: dark` |
| `assets/banner-light.svg` | Light-mode hero banner | Selected via `<picture>` `prefers-color-scheme: light` |
| `docs/ARCHITECTURE.md` | Profile architecture & hygiene invariants | Documents structure, privacy boundary, and FMEA |

## Core Publishing Invariants

1. **Zero Private Repo Leaks:** Internal/private repositories are strictly excluded from public profile listings, badges, and links.
2. **Accurate Portfolio Counts:** Reflects **161 public repositories** (**159** cataloged tools across **9 discovery clusters** + **2** Hub repos: `67` public prototypes, `51` OSS core, `31` business/compliance gateways, `10` heritage repos).
3. **Golden Exemplar Visibility:** Highlights `grayck` (`v0.1.0`, `P(P(x))=P(x)`, dual-tier ROBDD prover, Pure Safe Rust worker `13.62x`, 6-tool MCP) in both Flagship and Cluster 4 sections.
4. **Adaptive Theme Support:** `<picture>` element switches cleanly between dark and light SVG banners.
5. **Dual Readability:** Uses collapsible `<details>` clusters so human visitors skim quickly while search/LLM crawlers parse the full catalog.
6. **Zero Build Complexity:** Pure Markdown + static SVGs with zero runtime JS or backend services.

## Content Layout & Rendering Flow

1. **Hero & Badges:** Centered SVG banner + 5 flat-square shields.io badges linking to the AI Lab, repo list, PyPI scale, and LinkedIn.
2. **Executive Positioning:** Single concise bio paragraph establishing Python/Rust packaging, Cloudflare WAF hardening, and PhD research background.
3. **Flagship Table:** 22 high-signal projects with SPDX license, version, architecture summary, and direct Option A subpage links (`/lab/<slug>/` & `/pravopys/`).
4. **9-Cluster Directory:** Collapsible `<details>` lists organized by engineering problem domain.
5. **Production Stack Table:** 6-cluster skills matrix covering languages, binary ABI, AI protocols, edge security, infra, and QA.

## AIAG-VDA FMEA (Failure Modes & Effects Analysis)

| # | Failure Mode | Effect | S | O | D | RPN | Mitigation |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | Private repo name leaked in public README | Confidentiality breach | 10 | 2 | 2 | 40 | Explicit zero-leak audit prior to every publish |
| 2 | Stale repo or cluster count badge | Credibility drift | 5 | 4 | 2 | 40 | Sync badge/header against portfolio inventory |
| 3 | Broken SVG banner path | Ugly broken hero image | 6 | 2 | 2 | 24 | Keep `assets/banner-{dark,light}.svg` in repo |
| 4 | Missing H1 / malformed Markdown table | Poor rendering & a11y | 4 | 3 | 2 | 24 | Valid semantic heading hierarchy |
| 5 | Outdated version tag on flagship repo | Reader confusion | 4 | 4 | 3 | 48 | Periodic sync against `pyproject.toml` versions |
| 6 | Dead external link in cluster directory | 404 on visitor click | 5 | 3 | 3 | 45 | Periodic link check against public GitHub repos |

## Security & Privacy Boundaries

- **Public Metadata Only:** Contains only intentionally published repository names, versions, licenses, and public links.
- **No Secrets or PII:** Zero tokens, private emails, or internal workstation paths.
- **No Private Cross-Links:** Strictly separated from private/quarantined repositories.

## Maintenance Workflow
1. Sync flagship version tags and cluster counts when shipping major portfolio updates.
2. Verify zero private repository names appear in `README.md`.
3. Keep `assets/banner-dark.svg` and `assets/banner-light.svg` consistent with profile positioning.
4. Cross-link live browser demos directly to `https://skupriienko.github.io/lab/` (23 workbenches) and `https://skupriienko.github.io/pravopys/`.

## Cluster Inventory Summary
- **Cluster 1:** Multi-Agent Orchestration, Protocols & Consensus (19 repos)
- **Cluster 2:** Code Intelligence, AST Refactoring & Rust/FFI (19 repos)
- **Cluster 3:** Test Reliability, Chaos, Security & Supply Chain (24 repos)
- **Cluster 4:** Spec-Driven Engineering, Governance & Harnesses (15 repos, incl. `grayck`)
- **Cluster 5:** Rhetoric, Writing, Linguistics & Knowledge Integrity (14 repos)
- **Cluster 6:** Strategy, Dialectics & Creative Synthesis (10 repos)
- **Cluster 7:** Quantitative Risk, Cohort Analytics & Org Dynamics (10 repos)
- **Cluster 8:** Cognitive Ergonomics, Habits, PKM & NLP/Data Legacy (23 repos)
- **Cluster 9:** Regulatory, FinOps & Enterprise Compliance Gateways (25 repos)

## Reader-First UX Principles
- Above-the-fold hero banner and 1-line positioning statement.
- Flat-square shields.io badges without clutter.
- Prominent link to zero-signup interactive browser AI Lab.
- Collapsible `<details>` sections keeping page scroll manageable.
- Consistent `version` / `license` / `architecture` phrasing across entries.
- Explicit **Connect** links at footer (`skupriienko.github.io`, GitHub, LinkedIn).

## Compatibility & Standards
- GitHub Flavored Markdown (GFM) `<picture>` and `<details>` tags.
- Zero external CSS/JS dependencies.
- Accessible `alt` text on hero banners and badges.
- Responsive `width="100%"` SVG scaling across desktop and mobile viewports.

## Summary of Design Goals
- Clear, credible, scannable engineering profile hub.
- Accurate 161-repo (159 tools + 2 Hub) / 9-cluster public catalog.
- Zero private repo leakage.
- Prominent golden-exemplar (`grayck`) and AI Lab discovery path.
