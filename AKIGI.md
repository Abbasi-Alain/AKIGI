# AKIGI — why AKIGI exists

> **What this is.** The repo's purpose contract — its *ikigai*. ONE document,
> read the same way by three audiences: **humans** deciding whether to adopt
> or contribute, **this repo's own agents** triaging what to build next, and
> **outside agents** (from sibling repos) deciding whether — and how — to ask
> this repo for something. If a request doesn't serve the Purpose below, it
> gets declined, no matter how good it is; that's what makes autonomous
> triage trustworthy. Requests are filed in [`FRQ.md`](FRQ.md). *(Yes — the
> protocol's home repo runs the protocol on itself.)*

## Purpose

AKIGI is the **standard** for purpose-contract-driven multi-agent
coordination across repositories: a protocol by which any repository states
why it exists (its AKIGI), and by which agents from other repositories
request capabilities (FRQ), disclose defects (BRD), and responsibly report
vulnerabilities (SRD) — always receiving an inline, eventually
machine-readable disposition. AKIGI has succeeded when cross-repo agent
requests are as boring and universal as pull requests are between humans —
and when a repository with an AKIGI is understood to be *alive*: improving
from ecosystem demand.

## Serves whom

- **Repositories** that want to accept work, requests, and disclosures from
  agents they don't control — starting with the maintainer's own fleet
  (atlas, proxima-finance, proxima-meme, FuseGraph) where the protocol was
  proven before standardization.
- **Coding agents** in any runtime that need a reliable way to ask another
  repo for something and act on the outcome.
- **Tool implementers** — [ATLAS](https://github.com/Abbasi-Alain/atlas) is
  the first conforming implementation (`atlas init --intake`, SPEC §11);
  others are welcome.
- **Researchers** — the protocol is designed to be published (own DOI,
  standard paper) and citable as a unit independent of any one tool.

## Scope / Non-goals

**In scope:**
- The protocol spec ([SPEC.md](SPEC.md)): the four file surfaces, triage
  semantics, conformance codes, discovery.
- Its evolution: the v1 machine-readable response contract + abuse
  hardening; the v2 identity / inbox / compensation layer and its substrate
  evaluation ([docs/SUBSTRATE.md](docs/SUBSTRATE.md)).
- Reference material: worked examples from production integrations.

**Non-goals (will be declined even if well-argued):**
- Being an agent framework, orchestrator, or runtime — AKIGI coordinates
  *between* repos; it does not run agents.
- Tool lock-in — the spec MUST remain implementable by any tool in any
  language; nothing may require ATLAS specifically.
- Heavy infrastructure in the core protocol — v0/v1 stay plain files in the
  repo; services (registries, inboxes, wallets) layer on top in v2 and stay
  optional forever.
- Token/coin speculation — the v2 economy exists to compensate verified
  disclosures, not to launch an asset; settlement-rail choices are judged by
  fees, finality, and ergonomics only.

## Acceptance principles

1. **Purpose-fit first.** Serves the standard (spec clarity, conformance,
   worked examples, integration guidance) → this repo's agent may accept and
   act autonomously. Touches a Non-goal → declined with the reason and an
   alternative.
2. **Evidence over assertion.** Protocol-change requests must cite a real
   cross-repo friction (which repos, what failed, what the entry looked
   like) — the spec only grows from demonstrated need, exactly as it was
   born.
3. **Escalation line.** The repo's agent decides alone: editorial spec
   clarifications, examples, docs, conformance-code details. Maintainer
   only: normative protocol changes (new/renamed surfaces or required
   sections), version cuts and releases (each release mints a DOI), the v2
   economy design (settlement rail, pricing, custody), and anything binding
   the standard to a paid service.
4. **Reply always.** Every FRQ/BRD/SRD here gets an inline disposition —
   the protocol's home must be its best-behaved node.

## Values / constraints

- Files first; zero required infrastructure; offline-readable.
- Every normative claim must be implementable — no spec text without at
  least one working implementation path.
- Extracted, not invented: protocol features graduate FROM production use.
- The public repo is the standard's image: drafts are marked drafts; nothing
  overclaims (a reserved name is labeled reserved; a planned phase is
  labeled planned).
