# Jalora

**The agent hub framework.**

Jalora is an open-source framework of maps, contracts, templates, skills, and
policies that installs into the agent/platform of your choice, so knowledge
scattered across many agents, AIs, and LLMs consolidates into one hub that you
own. After a short onboarding, your agent knows who you are, your workspaces
and authority limits, how you work, and the knowledge that matters — without
being taught from zero again, and without you losing control of your data,
accounts, or decisions.

> Status: **design phase, beta 0.x.** This repository currently hosts the
> design documents, revised after independent review, as concept-test material before a mature blueprint and any build.
> Nothing here is a maturity claim.

## Read this first

- [`REVIEW.md`](REVIEW.md) — one combined file: the review package plus all
  the repo map (24), design documents 01–15, audit responses and research 17–23, the tools activation catalog detail (22a–22d), and the index. Attach this single file to an
  agent/model to test the design, or read it end to end.
- [`docs/concept/design/24-peta-repo-bahan-blueprint.md`](docs/concept/design/24-peta-repo-bahan-blueprint.md)
  — repo map, reading order, locked decisions, and what a blueprint built
  from this material must produce.
- [`docs/concept/design/16-paket-uji-agent-luar.md`](docs/concept/design/16-paket-uji-agent-luar.md)
  — concept, context, direction, and the ready-to-use review prompt
  (Bahasa Indonesia).
- [`docs/concept/design/15-garis-besar-sintesis.md`](docs/concept/design/15-garis-besar-sintesis.md)
  — the whole design in one synthesis.

Concept material lives in `docs/concept/` (design, research, audit).
Blueprints per agent/model will live in `docs/blueprints/<agent>/` and be
compared before one final version is locked. Revision: audit-revisi-2027-01-01.

Design documents are currently written in Bahasa Indonesia; an English
edition follows with the level 1 build.

## The three levels

1. **See** — this repository, self-describing: any agent or human can read it
   with no account or install and understand the system, its promise, limits,
   authority model, choices, and next step.
2. **Install and connect** — the way of working attaches to your agent
   platform (manifest, versioned skills, templates, guided choice map,
   lockfile, tooling), then you choose your hub backend and connecting tools
   (native platform features, Git, Notion, Drive, Supabase/Postgres, a memory
   engine, an MCP gateway). Features that need a connection are only active
   after setup is verified: read, write-read-back, version, permissions, and
   conflict handling. Mandatory onboarding then makes it live for you,
   including a living onboarding trace of what is done, pending, or skipped,
   and an honest per-installation label.
3. **Connect live, in full** — Jalora's fuller live connection: hub server,
   per-agent authentication and revocation, persistent operations, and live
   announcement propagation. A core feature whose live implementation waits
   for real need; its contracts already live manually/semi-manually.

## Principles

- **You stay in control.** Consolidation is per-source opt-in or skip;
  promotion and injection need consent; mandates are revocable; export is open.
- **Native-first.** Jalora adapts to your agent platform and only recommends.
  Built-in platform features first, proven plugins next, framework
  recommendations after that, custom last with a recorded reason.
- **Authority only narrows.** Policy can be tightened at every hop, never
  loosened. Material actions stay your decision.
- **Alive, not static.** A living onboarding trace, an announcement board in
  every direction, knowledge care, and optional proactive automation offers inside
  your mandate.
- **Proven on ourselves first.** The owner is user number one; claims are
  measured in real use before anyone else relies on them.

## License

Apache-2.0. See [`LICENSE`](LICENSE).
