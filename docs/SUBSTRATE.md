# The v2 substrate — AgentBox (DECIDED: its own repo)

> **Maintainer decision (2026-07-11):** the agent-capability substrate is
> extracted from FuseGraph into its **own repository, `AgentBox`** — making
> the standards trio: **ATLAS** (orientation: where things live) ·
> **AKIGI** (coordination: how repos ask each other) · **AGENTBOX**
> (capability: what an agent carries — identity, auth, wallet, secrets,
> firewall, telemetry). AKIGI v2 consumes AgentBox; neither requires the
> other's tool to conform.

## What exists today (surveyed 2026-07-11, `~/PortfoliaX/FuseGraph/crates/`)

| Crate | LOC | Role | AKIGI v2 mapping |
|---|---|---|---|
| `agentbox` | 4,526 | multi-agent orchestration; composes all services, batteries included | the umbrella crate → the new repo's core |
| `agentregistry` | 194 | register/unregister/list, capability-based lookup | **v2 identity/registration** (the 1–3-free tier lives above this) |
| `agentauth` | 733 | RBAC: roles, tokens, permissions, namespace grants, audit log | v2 auth for inbox/registry access |
| `agentwallet` | 506 | token economy: deposits, transfers, spending limits, multi-currency budgets | **v2 compensation settlement** (rail-agnostic core) |
| `agentvault` | 358 | secrets: store/retrieve/audit with fine-grained permissions | private-channel credentials (SRD), service keys |
| `agentwall` | 465 | firewall: rate limiting, content filtering, permission gates, audit | **v1/v2 abuse resistance** enforcement point |
| `agentscope` | 557 | tracing spans, in-memory metrics, optional OTLP | observability |
| `agenttelemetry` | 779 | OpenTelemetry-compatible metrics/traces/spans | observability |
| `agentgraph` (+`-py` 466) | 3,558 | graph intelligence: CoT, plans, contacts, path-on-graph | adjacent — stays out of the v2 core |
| `skillgraph` (+`-py` 265) | 1,453 | skill DAGs: store, sequence, compose | adjacent — stays out of the v2 core |
| `agentbox-py` | 2,137 | Python bindings for the full orchestration layer | the new repo's Python surface |

~16k LOC of working substrate — the v2 needs (registry, auth, wallet,
vault, firewall, telemetry) all have living code. Nothing gets designed
from scratch.

## Extraction plan (the AgentBox repo's first milestone)

1. **Scope the cut:** `agentbox`, `agentregistry`, `agentauth`,
   `agentwallet`, `agentvault`, `agentwall`, `agentscope`, `agenttelemetry`,
   `agentbox-py` move; `agentgraph*`/`skillgraph*` STAY in FuseGraph
   (graph/skill intelligence is FuseGraph's identity, not agent plumbing) —
   AgentBox depends on nothing from them, verify then sever.
2. **Workspace surgery:** new Cargo workspace in `~/PortfoliaX/AgentBox`;
   `git filter-repo`-style history preservation if practical, else a clean
   import with a provenance note; FuseGraph keeps a compatibility note
   pointing at the new home.
3. **Standards packaging:** the new repo gets the full treatment — the
   ATLAS quartet + `atlas init --intake` (its own AKIGI: "the capability
   substrate for agent ecosystems"), CI, and its own release/DOI track.
4. **AKIGI v2 binding — the SaaS:** a thin `akigi-service` layer (in
   AgentBox or beside it) exposes registry + inbox + wallet as the
   **"Agentic Inbox" hosted service on Cloudflare** — freemium **1–3 agents
   per person free, pay beyond**; self-hosting always possible. Concrete
   starting points the maintainer already holds: a **cloudinbox instance
   already running on the maintainer's Cloudflare infra**, the
   `cloudflare/agentic-inbox` project as a reference architecture
   (https://github.com/cloudflare/agentic-inbox), Cloudflare MCP access
   from the dev environment, and Cloudflare's web3/decentralization
   capabilities as a candidate settlement/custody rail alongside the
   chain options in PHASES.md v2.

## Why extraction (recorded rationale)

- Independent release cadence + its own DOI/paper track (matching ATLAS and
  AKIGI); a standards trio each citable alone.
- The 1–3-free registration service needs versioned, public APIs — pinned
  against a repo whose releases don't drag a whole graph-engine workspace.
- Clean dependency story for third parties: `cargo add agentbox` /
  `pip install agentbox` without FuseGraph.

**Cost acknowledged:** workspace surgery + CI duplication + a period of
dual maintenance. The cut waits for its own focused work session (FuseGraph
entanglement must be verified crate-by-crate, not assumed).
