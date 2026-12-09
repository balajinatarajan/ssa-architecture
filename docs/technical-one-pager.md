# Technical One-Pager — Multi-Domain Self-Sustaining Agent (SSA) Platform

> **Interactive Diagram:** [balajinatarajan.github.io/ssa-architecture/architecture.html](https://balajinatarajan.github.io/ssa-architecture/architecture.html) | **Companion Docs:** [Elevator Pitch](elevator-pitch.md) · [Business One-Pager](business-one-pager.md)

---

## Architecture Thesis

The SSA Platform decouples **fleet governance** (Tier 1), **domain-agnostic runtime & financial homeostasis** (Tier 2), **pluggable domain execution** (Tier 3), and **sandboxed infrastructure & payment rails** (Tier 4). Adding a new business vertical requires implementing only six typed lifecycle hooks while inheriting distributed scheduling, budget-aware model routing, tenant-isolated vector memory, deterministic guardrails, and an automated compute-funding circuit.

---

## 4-Tier System Architecture

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TIER 1 · FLEET CONTROL PLANE                                                 │
│ [Fleet Dashboard & Kill Switch]  [Observability & Cost Ledger]  [Shared DB]  │
│  dry_run | shadow | live          Langfuse / LangSmith (OTel)    Supabase +  │
│  Global halt & posture control    Per-step token & tool cost     pgvector    │
│                                                                  (agent_id)  │
└───────────────────┬──────────────────────────▲───────────────────────▲───────┘
                    │ Control                  │ Traces / Burn         │ RLS
┌───────────────────▼──────────────────────────┴───────────────────────▼───────┐
│ TIER 2 · SHARED SSA CORE KERNEL                                              │
│ [Heartbeat &  ] [Model Router   ] [Memory &      ] [Policy &    ] [Treasury &│
│ [Scheduler    ] [small↔frontier ] [Adaptation    ] [Guardrails  ] [Survival  │
│  Lease locks     Budget-aware      pgvector +       Hard caps,     GROWTH /  │
│  Survival tick   Escalation        Playbooks        Allowlists     CONSERV. /│
│                                                     Approval gate  HIBERNATE │
└───────┬─────────────────┬────────────────▲───────────────┬─────────────▲──┬──┘
        │ Wake            │ Infer / Recall │ Feedback      │ Gate        │  │
┌───────▼─────────────────▼────────────────┴───────────────▼─────────────┼──┼──┐
│ TIER 3 · 6 PLUGGABLE DomainPlugin HOOKS                                │  │  │
│ [1. sense()] → [2. propose()] → [3. verify()] → [4. execute()]         │  │  │
│                                                      │                 │  │  │
│                    [6. evaluate()] ◀── [5. collect()]◀┘                │  │  │
└───────▲──────────────────────────────────────┬─────────────────────────┼──┼──┘
        │ Signals                              │ Settlement              │  │
┌───────┴──────────────────────────────────────▼─────────────────────────┴──▼──┐
│ TIER 4 · ISOLATED DOMAIN WORKER & EXTERNAL RAILS     CLOSED ECONOMIC LOOP    │
│ [Domain Tools & MCP Servers]  [Per-Agent Wallet / Rail]  [LLM Gateway &      │
│  Sandboxed worker (gVisor/     x402 USDC smart wallet     Cloud Compute]     │
│  Firecracker), egress list     Stripe Connect / Issuing   Auto-funded pool   │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Interfaces & Contracts

### 1. The 6-Hook `DomainPlugin` Interface (Tier 3)

Every domain (`Trading`, `Agentic Commerce`, `Affiliate Marketing`, `Paid Micro-API`) implements a single deterministic lifecycle contract:

```ts
interface DomainPlugin<TState, TAction> {
  sense(ctx: AgentContext): Promise<ObservationDelta<TState>>;            // Read-only; delta dedup skips no-op cycles
  propose(obs: ObservationDelta<TState>, mem: PlaybookMatch[]): Promise<ActionProposal<TAction>[]>; // Uses Model Router
  verify(proposals: ActionProposal<TAction>[], policy: PolicyEngine): Promise<VerifiedAction<TAction>[]>; // Signed gate
  execute(action: VerifiedAction<TAction>, posture: Posture): Promise<ExecutionReceipt>; // Honors dry_run|shadow|live
  collect(receipts: ExecutionReceipt[]): Promise<RevenueSettlement>;      // Reconciles cleared x402 / Stripe inflows
  evaluate(p: ActionProposal<TAction>, r: ExecutionReceipt, s: RevenueSettlement): Promise<AdaptationUpdate>;
}
```

### 2. Treasury & Survival Finite State Machine (Tier 2)

```ts
type SurvivalMode = "GROWTH" | "CONSERVATION" | "HIBERNATE";

interface TreasuryState {
  agent_id: string;
  liquid_reserve_usd: number;
  daily_burn_usd: number;       // Metered LLM + compute + rail fees
  daily_inflow_usd: number;     // Cleared settlements from 5. collect()
  runway_days: number;          // Hysteresis-buffered runway estimate
  mode: SurvivalMode;
  auto_fund_threshold_usd: number;
}
```

| Parameter | `GROWTH` (`> 45d`) | `CONSERVATION` (`10–45d`) | `HIBERNATE` (`< 10d`) |
| --- | --- | --- | --- |
| **Heartbeat Cadence** | `30s` + event wakes | `5m` revenue-bearing wakes | `6h` keepalive balance poll |
| **Model Router Mix** | `~65%` frontier / `~35%` small | `~15%` frontier / `~85%` small + cache | Suspended (deterministic rules only) |
| **Policy Spend Cap** | `100%` baseline ceiling | `35%` tightened ceiling + lower approval gate | `0%` outbound outflow (read-only) |
| **Hook Posture** | All 6 hooks active | High-ROI playbooks; exploration throttled | `propose()` & `execute()` paused; `collect()` passive |
| **Compute Auto-Fund** | Proactive top-ups from surplus | Essential credits only | Paused; workers scale to zero |

---

## Data, Control & Economic Flows

1. **Control Flow:** `Fleet Dashboard` → `Policy Engine` & `Heartbeat` (enforcing `dry_run | shadow | live` and emergency halt); `Treasury Engine` → `Heartbeat`, `Model Router`, and `Policy Engine` (propagating Survival Mode budgets); `Policy Engine` → `3. verify()` → `4. execute()` → `Domain Tools & MCP`.
2. **Data & Adaptation Flow:** `Domain Tools` → `1. sense()` → `2. propose()` (assisted by `Model Router` and `Memory Store` backed by `Supabase pgvector`) → `6. evaluate()` → writes ground-truth ROI updates back to `Memory Store` and OpenTelemetry traces to `Observability & Cost Ledger` (`Langfuse / LangSmith`).
3. **Closed Economic Loop:** `5. collect()` settles cleared revenue into the **Isolated Per-Agent Wallet** (`x402 USDC` / `Stripe Connect`) → emits verified inflow to **Treasury & Survival Engine** → triggers **Auto-Fund Compute & LLM** transfer to **LLM Gateway & Cloud Compute** → streams metered consumption back to the **Observability & Cost Ledger**.

---

## Security, Isolation & Reliability Guarantees

- **Multi-Tenant Partitioning:** `Supabase Postgres + pgvector` tables are partitioned by `agent_id` with Row-Level Security (RLS) enforced via per-agent scoped JWTs; append-only tables preserve immutable audit and ledger records.
- **Non-Bypassable Policy Firewall:** `Policy & Guardrails Engine` executes deterministic compiled rules outside LLM context. `4. execute()` requires a cryptographically signed `VerifiedAction` token issued by `3. verify()`, preventing prompt-injection bypasses.
- **Sandboxed Execution & Custody:** Each agent runs domain MCP tools inside an isolated container (`gVisor` / `Firecracker`) with strict egress allowlists and proxy-injected credentials. Payment signing occurs in a segregated KMS/enclave with on-rail velocity caps (smart-wallet session keys and `Stripe Issuing` spend controls).
- **Idempotency & Fail-Closed Leases:** Distributed lease locks prevent overlapping heartbeat cycles; deterministic cycle idempotency keys prevent duplicate orders or double charges; loss of Fleet Control Plane heartbeat fails closed into `dry_run`.
- **Zero Unattributed Spend:** The LLM Gateway enforces mandatory `agent_id` + `trace_id` headers and hard prepaid credit cutoffs so no agent can accrue unbacked cloud or inference debt.
