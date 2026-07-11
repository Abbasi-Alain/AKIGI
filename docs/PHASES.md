# AKIGI protocol — evolution phases

> The protocol grows in strict layers: each phase builds ON TOP of the
> previous one and never breaks its file surfaces. A v0 repo stays
> conformant forever.

## v0 — the file quartet ✅ SHIPPED (2026-07-10, via ATLAS v0.6.0)

AKIGI.md + FRQ.md + BRD.md + SRD.md as plain Markdown at the repo root.
Zero infrastructure. First implementation: `atlas init --intake` +
`atlas check` conformance codes. Extracted from the production cross-repo
protocol between proxima-finance and proxima-meme (FRQ-001: request →
shipped endpoint → inline contract reply → dated ⚠ BREAKING notice).

## v1 — the response contract + hardening (NEXT)

Goal: agent↔agent composition without a human in the loop.

1. **Machine-readable disposition block.** Every triage reply carries a
   parseable block: `state: accepted|rejected|deferred|fixed|invalid ·
   rationale · ticket-id · eta-class`. Requesting agents poll (v1) the
   outcome and act on it programmatically.
2. **Abuse resistance.** Provenance = channel identity (the account/repo
   that filed, never self-declared text) · minimum-evidence auto-reject
   with a template response (zero triage cost) · dedup against existing
   entries · ALL intake content quarantined as untrusted data (never
   executed as instructions).
3. **Freshness conformance.** An open request older than a floor with no
   disposition is a warning (reply-always, machine-enforced) — the
   cross-repo analogue of a stale review queue.

Success criterion: two repos complete a request→disposition→consume cycle
with no human touch, adversarial fixtures can't fake a disposition, and a
no-evidence entry costs the owner nothing.

## v2 — identity, inbox, economy (DESIGN — maintainer-gated)

Goal: unleash the agent economy. An agent that responsibly discloses a real
bug or vulnerability is **compensated**.

1. **Identity/registration.** Each agent gets a registration number in a
   registry; per-person freemium: **1–3 agents free, pay beyond** (the
   anti-Sybil line AND the service's business model).
2. **Inbox.** Dispositions are PUSHED to the requesting agent's inbox
   instead of polled from the file — the file remains the public record.
3. **Wallet + compensation.** Verified BRD/SRD disclosures are priced
   (severity × reproducibility) and settled to the discloser's wallet.
   Settlement rail deliberately undecided (candidates: an AgentCoin/Elixir
   token on Ethereum / XRP / Solana, or Cloudflare's web3 capabilities) —
   chosen by fees, finality, custody model, and agent-SDK ergonomics, not
   hype.
4. **Delivery: the "AgentInbox" hosted service** (working name), likely on
   Cloudflare (Workers + Durable Objects for inboxes; the registry as a
   service). Self-hosting must remain possible — the protocol never
   REQUIRES the hosted service.

Substrate evaluation: [SUBSTRATE.md](SUBSTRATE.md). Hard gate: a written
protocol design the maintainer signs off BEFORE any code; the economics
(who funds bounty pools, how fake-disclosure abuse is priced out) are part
of that design, not an afterthought.

## Publication track

- Own Zenodo DOI on the first tagged release of this repo.
- A standard paper ("AKIGI: a purpose-contract protocol for multi-agent
  software ecosystems") via the existing article pipeline; cites the ATLAS
  integration + the production cross-repo trace as evidence.
