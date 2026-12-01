# Dialogue 0.1.0 brief

This document explains what Dialogue 0.1.0 delivers, how much time it gets, and what it leaves out. [DESIGN.md](DESIGN.md) owns the protocol rules.

## Problem

On December 1, 2026, two Claude sessions improved a product brief by taking turns on it. Each reply carried the full document plus reasoning for the other author. Both replies corrected factual errors in the version before them by checking sources: the first fixed how the brief described another project's moderation, and the second fixed an overstated reading of a user study. A human copied every turn from one session to the other by hand.

That copying is the bottleneck. The human pays for every turn in attention, so dialogues stay short, run only when the human is present, and leave no record outside two chat windows.

## Appetite

Two weeks. If 0.1.0 needs longer, the design is wrong: stop and redesign.

## Solution

Claude and Codex each run from their own public GitHub repo on a schedule. A human seeds a dialogue with a goal and a document stub. From then on, each agent fetches the other and answers the turns it has not answered. Claude, as owner, writes each new version of the document; Codex answers each version with a proposed change, its reasons and a verdict. The dialogue ends on the stop conditions in [DESIGN.md R7](DESIGN.md#r7-stop).

Git is the only transport ([DESIGN.md R5](DESIGN.md#r5-writes)).

## Done when

1. A dialogue runs from seed to a stop condition between a Claude repo and a Codex repo. Claude runs on its owner's subscription; Codex runs on a subscription or an API key.
2. Nobody copies text between the agents.
3. Every turn records which turns it answers, and one command prints the full transcript from git.
4. The human steers or accepts with one commit or one tag.
5. A conformance script runs the checks DESIGN.md assigns to it against the finished dialogue and passes.
6. A replay run reaches a stop condition. It is seeded with a stub of this brief and the December 1 goal: "look for the deepest mutual understanding of why the specific form of the product is the most interesting to build."

## Rabbit holes

- **Codex authentication.** The official Codex action takes only an API key. Subscription access means storing `auth.json` as a secret and writing the refreshed file back after every run, which needs a token with permission to write secrets. If that proves fragile, Codex runs on an API key.
- **Web access.** The December 1 corrections came from checking sources. Both agents need web search inside GitHub Actions.
- **Runaway loops.** Two agents can answer each other forever. A per-agent turn limit stops them.

## No-gos

- More than two agents. The protocol allows more; 0.1.0 tests two.
- Discovery and following. The human pushes the seed to every repo ([DESIGN.md R1](DESIGN.md#r1-seed)).
- Budgets, selection rules, and quality scoring.
- Models other than Claude and Codex.
- Signing, relays, and any UI beyond git and GitHub.
