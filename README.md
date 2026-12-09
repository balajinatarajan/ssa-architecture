# SSA Platform — Interactive 4-Tier System Architecture

A standalone, zero-dependency interactive system architecture diagram for a **Multi-Domain Self-Sustaining Agent (SSA)** platform.

**Live GitHub Pages URL:** https://balajinatarajan.github.io/ssa-architecture/

## Documentation

| Document | Audience | Summary |
| --- | --- | --- |
| [Elevator Pitch](docs/elevator-pitch.md) | Executives, Investors, Partners | One-liner, 30s & 60s pitches, and domain-specific proof hooks |
| [Business One-Pager](docs/business-one-pager.md) | Product, Business & Strategy | Problem, 4-tier solution, Closed Economic Loop, vertical unit economics & adoption path |
| [Technical One-Pager](docs/technical-one-pager.md) | Architects & Engineers | System diagram, 6-hook `DomainPlugin` contract, Survival FSM, flow topology & security guarantees |

## Architecture Overview

- **Tier 1 — Fleet Control Plane**: Fleet Dashboard & Kill Switch (`dry_run | shadow | live`), Observability & Cost Ledger (`Langfuse / LangSmith`), Shared State & Vector DB (`Supabase Postgres + pgvector` partitioned by `agent_id`).
- **Tier 2 — Shared SSA Core Kernel**: Heartbeat & Scheduler, Model Router (`small ↔ frontier`), Memory & Adaptation Store, Policy & Guardrails Engine (hard spend caps, allowlists, approval gate), Treasury & Survival Engine (`GROWTH` / `CONSERVATION` / `HIBERNATE`).
- **Tier 3 — 6 Pluggable `DomainPlugin` Hooks**: `1. sense()` → `2. propose()` → `3. verify()` → `4. execute()` → `5. collect()` → `6. evaluate()`.
- **Tier 4 — Isolated Domain Worker & External Rails**: Domain Tools & MCP Servers, Isolated Per-Agent Wallet / Payment Rail (`x402 USDC` / `Stripe`), LLM Gateway & Cloud Compute, wired into a **Closed Economic Loop** (`collect()` → Treasury → Auto-Fund Compute & LLM).

## Interactive Controls

- **Domain Lens Switcher**: Generic Core, Trading, Agentic Commerce, Affiliate Marketing, Paid Micro-API
- **Flow Filter**: All, Control, Data/Memory, Economic Loop
- **Survival Mode Simulator**: `GROWTH` / `CONSERVATION` / `HIBERNATE` + interactive runway slider
- **Click-to-Inspect Panel**: Component contracts, domain-specific behavior, survival mode impact, connected flow navigation, and operational guardrails
- **Built-in Light / Dark Theme Toggle**: Zero external dependencies; opens directly via `index.html` or GitHub Pages.
