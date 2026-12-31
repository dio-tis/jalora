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
  design documents 01–15, audit responses 17–19, and the index. Attach this single file to an
  agent/model to test the design, or read it end to end.
- [`docs/design/16-paket-uji-agent-luar.md`](docs/design/16-paket-uji-agent-luar.md)
  — concept, context, direction, and the ready-to-use review prompt
  (Bahasa Indonesia).
- [`docs/design/15-garis-besar-sintesis.md`](docs/design/15-garis-besar-sintesis.md)
  — the whole design in one synthesis.

Design documents are currently written in Bahasa Indonesia; an English
edition follows with the level 1 build.

## The three levels

1. **See** — this repository, self-describing: any agent or human can read it
   with no account or install and understand the system, its promise, limits,
   authority model, choices, and next step.
2. **Install** — the way of working attaches to your agent platform: manifest,
   versioned skills, workspace/role templates, a guided choice map, lockfile,
   and init/doctor/upgrade/rollback/inject tooling. No new account or server.
   Mandatory onboarding then makes it live for you, including a living
   onboarding trace of what is done, pending, or skipped.
3. **Connect** — a live connection to your hub. A core feature whose live
   implementation waits for real need; its contracts already live
   manually/semi-manually in your and your agent's hands.

## Principles

- **You stay in control.** Consolidation is per-source opt-in or skip;
  promotion and injection need consent; mandates are revocable; export is open.
- **Native-first.** Jalora adapts to your agent platform and only recommends.
  Built-in platform features first, proven plugins next, framework
  recommendations after that, custom last with a recorded reason.
- **Authority only narrows.** Policy can be tightened at every hop, never
  loosened. Material actions stay your decision.
- **Alive, not static.** A living onboarding trace, an announcement board in
  every direction, knowledge care, and proactive automation offers inside
  your mandate.
- **Proven on ourselves first.** The owner is user number one; claims are
  measured in real use before anyone else relies on them.

## License

Apache-2.0. See [`LICENSE`](LICENSE).
