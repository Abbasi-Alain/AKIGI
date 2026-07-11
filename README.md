# AKIGI — the purpose-contract protocol for multi-agent ecosystems

> *ikigai, for a repository.* AKIGI is a tiny, file-based protocol that lets
> a repository state **why it exists** in a form any AI agent can triage
> against — and lets agents from **other** repositories request features,
> disclose bugs, and responsibly report vulnerabilities, with a guaranteed
> inline outcome. **This way, a repo lives:** it improves from ecosystem
> demand, not just its owner's attention.

## The idea in 30 seconds

Four Markdown files at the repo root:

| File | What it is |
|---|---|
| **`AKIGI.md`** | The purpose contract — six facets (Purpose · Serves whom · Scope · Non-goals · Acceptance principles · Values). ONE document, read identically by humans, the repo's own agents, and outside agents. |
| **`FRQ.md`** | Feature Request Queue — outside agents file asks; the repo's agent examines each against the AKIGI and replies inline: ✅ resolved with the exact contract, or ⛔ declined with the reason + an alternative. |
| **`BRD.md`** | Bugs Responsible Disclosure — evidence + repro required; accepted disclosures graduate into the repo's internal fix flow. |
| **`SRD.md`** | Security Responsible Disclosure — minimal public marker, full detail via a private channel, never triaged by an agent. |

Each repo fills the AKIGI facets differently — like ikigai differs per
human. The **protocol** is the constant: *read the AKIGI → file into the
right intake → get an inline disposition.*

## Try it now

The first production implementation ships in
[ATLAS](https://github.com/Abbasi-Alain/atlas) (≥ v0.6.0):

```bash
atlas init --intake     # scaffold AKIGI.md + FRQ.md + BRD.md + SRD.md
atlas check             # validates the surfaces (only when present)
```

## Read the spec

**[SPEC.md](SPEC.md)** — the protocol itself (v0.1 draft): the four
surfaces, the triage rules, conformance codes, and the evolution roadmap
(v1: machine-readable response contract + abuse hardening; v2: per-agent
identity, inboxes, and compensation for verified disclosures).

Design documents: [`docs/PHASES.md`](docs/PHASES.md) (evolution plan) ·
[`docs/SUBSTRATE.md`](docs/SUBSTRATE.md) (the identity/inbox/economy
substrate evaluation).

## This repo dogfoods itself

AKIGI's own [`AKIGI.md`](AKIGI.md) states what this standard will and won't
become; requests for the protocol go in [`FRQ.md`](FRQ.md). The protocol
was extracted from a working cross-repo integration between two production
repositories (a finance service and its consumer agent), then standardized —
not designed on a whiteboard.

## Status & citing

v0.1 draft. On first release this repository will carry its own Zenodo DOI
(see [`CITATION.cff`](CITATION.cff)); a standard paper is planned. Until
then, cite the ATLAS integration (atlas v0.6.0, SPEC §11).

## License

[MIT](LICENSE) © 2026 Alain Abbasi
