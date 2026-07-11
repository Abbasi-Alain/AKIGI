# The AKIGI Protocol — specification v0.1 (draft)

> **AKIGI** *(from ikigai — "reason for being" — for a repository)* is a
> protocol for **multi-repo, multi-agent coordination**: how a repository
> states why it exists in a form any agent can triage against, and how agents
> from OTHER repositories request capabilities, disclose bugs, and responsibly
> report vulnerabilities — with a guaranteed, inline, machine-readable
> outcome. With AKIGI, a repository *lives*: it improves from ecosystem
> demand, not just its owner's attention.
>
> Status: **v0.1 draft** — extracted from the first production integration
> ([ATLAS](https://github.com/Abbasi-Alain/atlas) SPEC §11, shipped in atlas
> v0.6.0) and the cross-repo protocol proven between two production repos
> (a finance service and its consumer) before standardization.

---

## 1. Design principles

1. **One document, three audiences.** The purpose contract is read
   *identically* by humans, the repo's own agents, and outside agents. No
   separate "machine" format — Markdown with fixed section names IS the
   machine format.
2. **Purpose-fit gates everything.** A repo's agent may autonomously accept
   or decline any incoming request by examining it against the repo's own
   AKIGI facets. Different repos fill the facets differently (like ikigai
   differs per human); the PROTOCOL — read, file, triage, reply — is the
   constant.
3. **Reply always.** Every request gets an inline disposition. A request
   that never hears back breaks the ecosystem loop.
4. **Evidence over assertion.** Disclosure without reproduction is noise;
   the protocol makes evidence a filing requirement, which is what makes
   disclosure *responsible*.
5. **Nothing exploitable in public.** Security reports carry only a minimal
   public marker; detail flows through a private channel. Security is never
   auto-triaged by an agent.
6. **Files first, services later.** v0 is plain versioned Markdown in the
   repo — zero infrastructure, works offline, diffs in review. Identity,
   inboxes, and compensation layer ON TOP in later protocol versions without
   breaking the file surfaces.

---

## 2. The four surfaces

All four are UTF-8 Markdown at the repository root, checked into version
control. A repository may adopt any subset; every intake surface requires
the AKIGI (there is no triage criterion without it).

### 2.1 AKIGI.md — the purpose contract

Six facets, each a fixed section:

| § | Facet | Answers |
|---|---|---|
| Purpose | one paragraph | the single problem this repo solves; the world where it succeeded |
| Serves whom | named consumers | which people, repos, services, agents — named, never "users" |
| Scope | capability areas | what this repo owns |
| Non-goals | refusals | what is declined even when well-argued — the sharpest triage signal |
| Acceptance principles | the triage algorithm | purpose-fit first · evidence over assertion · the escalation line (what the repo's agent decides alone vs what waits for the maintainer) · reply always |
| Values / constraints | standing invariants | optional — e.g. "zero runtime deps", "never touches live trading" |

### 2.2 FRQ.md — Feature Request Queue

A request for **new capability**. The requesting agent reads AKIGI.md FIRST,
then appends:

```
## FRQ-NNN — <title> (YYYY-MM-DD)

**Requested by:** <repo/agent>. **Why:** <the concrete blocker, with
evidence — what fails today and where>.

**Ask:** <the specific capability + the exact fields/shape needed>.
```

…and adds a row to the file's Index table (`FRQ · Title · Requester ·
Status`) with status `🕒 open`. The owning agent triages against the AKIGI
and appends `### ✅ RESOLVED FRQ-NNN` (the concrete contract: endpoint or
command, request/response shape, errors, auth, how-to-wire) or
`### ⛔ DECLINED FRQ-NNN` (the reason, citing the AKIGI section, plus a
recommended alternative). If a shipped contract later changes, a dated
`⚠ BREAKING` note is appended to the RESOLVED subsection — the requester's
agent picks it up on its next read.

### 2.3 BRD.md — Bugs Responsible Disclosure

A disclosure of **broken existing behavior**, from outside the repo. Entry:
`## BRD-NNN — <symptom> (date)` with **Reported by** · **Evidence** (exact
command + wrong output) · **Repro** (a command someone else can run) ·
**Impact**. Accepted disclosures graduate into the repo's INTERNAL defect
flow (its own issue register → fix → lessons file) and the outcome is
replied inline (`### ✅ FIXED BRD-NNN` with the fix commit and how to
verify / `### ⛔ DECLINED BRD-NNN`). The internal/external split is
architectural: internal registers stay the repo's own; BRD is the door.

### 2.4 SRD.md — Security Responsible Disclosure

Two hard rules distinguish SRD:

1. **The public entry is a minimal marker** — affected surface, severity
   class, reporter, date. Never exploit detail, PoC code, or anything an
   attacker can act on. Full detail flows through the file's **Private
   channel** (a security email or private-advisory link), which the file
   MUST declare.
2. **Never auto-triaged.** Agents may acknowledge but never dispose; the
   maintainer is always escalated. Disposition after the fix ships:
   `### ✅ FIXED SRD-NNN` / `### ⛔ INVALID SRD-NNN`.

---

## 3. Discovery

A repository advertising AKIGI surfaces SHOULD list them in its agent-facing
discovery files (e.g. `llms.txt`), so an outside agent landing anywhere in
the repo finds the purpose contract in one hop. Recognition: disclosers and
requesters are credited in each file's Index.

---

## 4. Conformance

A conforming implementation (e.g. the `atlas` CLI) validates surfaces
**only when present** — a repo without them is unaffected. Minimal checks:

| Code | Fires when |
|---|---|
| `AKIGI_NO_ACCEPTANCE` | AKIGI.md lacks an Acceptance-principles section |
| `FRQ_NO_PROTOCOL` / `FRQ_NO_INDEX` | FRQ.md lacks its Protocol / Index section |
| `BRD_NO_PROTOCOL` / `BRD_NO_INDEX` | same for BRD.md |
| `SRD_NO_PROTOCOL` / `SRD_NO_INDEX` | same for SRD.md |
| `SRD_NO_CONTACT` | SRD.md declares no private channel |
| `*_NO_AKIGI` | any intake surface present without AKIGI.md |

---

## 5. Protocol evolution (non-normative roadmap)

- **v0 (this spec):** the file quartet. Zero infrastructure.
- **v1 — the response contract & hardening:** a machine-parseable
  disposition block (`state · rationale · ticket-id · eta-class`) so
  requesting agents can poll outcomes programmatically; abuse resistance
  (provenance = channel identity, minimum-evidence auto-reject, dedup,
  intake content quarantined as untrusted data); freshness checks
  (an open request older than a floor with no reply is a conformance
  warning — reply-always, machine-enforced).
- **v2 — identity, inbox, economy:** per-agent registration (a registry
  number), per-agent inboxes (dispositions pushed, not polled), and
  **compensation for verified disclosures** — pricing severity ×
  reproducibility, settled over a wallet layer. Candidate substrate exists
  (see `docs/SUBSTRATE.md`); settlement rail deliberately undecided.
  Nothing in v2 changes the v0 file surfaces — services layer on top.

---

*The first production integration of this protocol is
[ATLAS](https://github.com/Abbasi-Alain/atlas) (SPEC §11, `atlas init
--intake`). This repository is the protocol's home and dogfoods it: see
[`AKIGI.md`](AKIGI.md), [`FRQ.md`](FRQ.md), [`BRD.md`](BRD.md),
[`SRD.md`](SRD.md) at this repo's root.*
