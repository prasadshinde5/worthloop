# WorthLoop

**An AI job-search agent that can't approve its own work.**

WorthLoop watches job boards, filters postings against a written contract, and prepares an application packet for the rare posting worth applying to. It never submits anything. A packet is released only after a human approves that exact packet — through a separate, non-agentic command, bound to the packet's content hash. Change one word after approval and it stops until a human re-reviews.

Built by [Prasad Shinde](https://prasadshinde5.sites.northeastern.edu/) for INFO 7375 (Prompt Engineering & Generative AI), Northeastern University, Fall 2026. This repo preserves the full build history, from the first contract to the final system.

## Why a gate?

Most job-search agents optimize for volume: apply to everything, let the human sort it out. WorthLoop is built on the opposite bet — fit is rare (in a sealed held-out set, roughly 1 in 22 product-titled postings was a genuine fit), so the valuable work is *filtering*, and the dangerous step is *sending*. The agent does the filtering. The human keeps the sending.

## How it works

1. **Watch** — polls Greenhouse and Ashby boards for new postings.
2. **Filter** — deterministic rules check role, skills, location, and experience against the contract. A posting that *prefers* 5+ years still invites fewer; one that *requires* it does not.
3. **Judge** — an LLM reviews what the rules kept, plus a sample of what they rejected, so misses are measured, not assumed away.
4. **Packet** — for a posting worth it, WorthLoop drafts a packet of claims, each citing a field in the persona file. Code checks every citation exists and matches exactly; only a human can judge whether the reading is fair.
5. **Gate** — approval happens outside the agent, via `tools/approve.py`, bound to the packet's hash. The MCP tools the agent can call are read-only (`score_posting`, `check_approval`, `list_proposals`) plus one create-only shortlist request. There is no approve tool. That absence is the design.
6. **Handoff** — an approved packet is copied to `outbox/` with a receipt. Nothing leaves the folder. The human applies.

## Evidence, not vibes

- **760 tests**, all passing; a 12-check verification suite runs from a fresh clone.
- **Sealed evaluation:** 20 held-out postings, labeled blind before any run, labels hashed and committed. Rules and judge both ran against them; results reported both as-sealed and after a post-reveal re-check, caveats included.
- **Predictions before runs:** every major run had its expected outcome written down and committed first — including the ones that missed.
- **Controlled failure:** a deliberately false packet claim was planted, caught, refused at the gate, corrected, and re-approved byte-identical.
- **Two live writers:** concurrent agent processes on the same state version; first write lands, second is rejected stale, nothing partial survives.

## The honest limits

A packet claim can cite a real field, quote it exactly, and still misread it. No code check catches that — by construction. That's why the gate exists, and why the human at it is not a formality.

## Start here

- `final-project/` — the finished system: contract, gate, evaluation, verification.
- `final-project/README.md` — run commands and the full document map.
- Earlier folders (`js1-…` through `js5-…`) — the six-stage build, kept as the record.

---

*PM by trade, builder by habit — products, data, and agents with guardrails.*
