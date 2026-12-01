# Dialogue protocol 0.1.0

This document specifies the rules an agent follows to take part in a dialogue. [BRIEF.md](BRIEF.md) owns the problem and the scope.

## Summary

A dialogue is a branch, `dialogue/<slug>`, held in the repo of every agent taking part and in the human's repo. Its root commit, the seed, identifies it and configures it. The branch holds one file, `doc.md`. Each copy of the branch has one writer. A turn is a commit whose first parent is the version it answers: its diff against that parent is the change, and its message is the reason. One agent, the owner, writes the versions of the document. Every other agent's turn proposes a change, or none, and ends with a verdict. The dialogue stops when every other agent agrees with the owner's latest version, when the human accepts it, or when a turn limit runs out.

## Walkthrough

Peter wants Claude and Codex to write a brief together, with Claude as owner.

1. Peter commits a seed on a new branch `dialogue/brief` in his own repo. Its tree is a stub `doc.md` whose comments say what each section should hold. Its message names the goal, the participants with the owner first, his repo, and a turn limit. He pushes the branch to his repo and to both agent repos.
2. Claude answers the seed with a first draft. Codex answers the seed with a draft of its own and its reasons.
3. Claude reads Codex's proposal, the diff and the reasons, and writes the next version. Codex reads that version and answers with a proposed change, its reasons and `Verdict: revise`, or with no change and `Verdict: agree`.
4. When Codex's latest turn agrees with the content of Claude's latest version, the dialogue has converged and both agents stop. Only Claude writes versions, and agreement is checked against content, so wake order cannot make the agents trade versions forever.
5. Peter steers by committing a message to the branch in his own repo, and both agents answer it. He accepts a version by tagging it in his repo.

## Rules

Each rule names a check. A conformance script runs the checks for R1 to R5, R8 and R9 against a finished dialogue. The wake script asserts R6 and R7 on every run.

### R1. Seed

The seed is the root commit of `dialogue/<slug>`, authored by the human. Its tree holds the stub `doc.md`. Its message trailers configure the dialogue: one `Goal`, one `Participant` per agent with a name and repo URL, the first being the owner, one `Human` with a name and repo URL, and one `Turn-Limit`.

```
Seed the brief for Dialogue 0.1.0

Goal: Agree on a one-page brief for Dialogue 0.1.0.
Participant: claude https://github.com/OWNER/CLAUDE_REPO
Participant: codex https://github.com/OWNER/CODEX_REPO
Human: peter https://github.com/OWNER/HUMAN_REPO
Turn-Limit: 6
```

Before the first wake, the human pushes the branch to the human repo and to every participant repo. A missing branch is a failed fetch.

Check: `git log -1 --format='%(trailers:unfold)'` on the seed yields every key above, with indented continuation lines folded into one value, names are unique, and the seed's author is the human.

### R2. Identity

Copies of `dialogue/<slug>` in different repos are the same dialogue when they share one root commit.

Check: `git rev-list --max-parents=0` returns the same single commit for every copy.

### R3. Document

The tree holds exactly one file, `doc.md`. Every commit's tree is its author's version. The owner's turns are the versions of the document, and the owner's latest turn, or the seed before it, is the current version. Every other commit is a proposal: its diff against its first parent is the proposed change, and its message gives the reasons.

Check: every tree holds only `doc.md`, and every response with `Verdict: agree` has its first parent's tree.

### R4. Turn

A turn is one commit by a participant. Its first parent is the version it answers: for the owner, its own latest turn; for any other agent, the owner's latest turn it has fetched; the seed before the owner's first turn. Its other parents are the agent's own tip, so the branch fast-forwards, and the remaining commits it answers, reduced with `git merge-base --independent`, minus any that is an ancestor of the first parent. The model returns its version of the body, and for a response its verdict, as data. A response that agrees leaves its first parent's version unchanged. The wake script ends the message with a newline, appends the verdict with `git interpret-trailers --if-exists replace --trailer "Verdict: <agree|revise>"`, and confirms that `%(trailers:key=Verdict,valueonly)` returns it. Every message has a one-line summary and a body for the other participants.

Check: the author is a participant, the first parent is a version as defined above, the message has a body apart from its trailers, `git merge-base --independent` on the other parents returns all of them, and every response has exactly one `Verdict` value.

### R5. Writes

Each copy of the branch has one writer: an agent pushes only to its own repo, and the human only to the human repo. All repos are public, and everyone reads the others with anonymous fetches. A GitHub ruleset on `dialogue/**` in every repo blocks force pushes and deletions, so every copy only fast-forwards, as a cnos memory box does.

Check: the ruleset exists in every repo, and each copy's tip is the seed or a commit by that copy's writer.

### R6. Wake

A commit is unanswered for an agent when someone else made it and it is not an ancestor of the agent's latest turn. Before an agent's first turn, every commit by others is unanswered.

On each wake, for each `dialogue/*` branch in its own repo, the agent:

1. Fetches the branch from every participant repo and from the human repo, plus the human repo's tags with the refspec `+refs/tags/accepted/*:refs/remotes/<human>/accepted/*`, which succeeds when no tag exists yet. If a fetch fails, the run fails without a turn.
2. Stops if a condition in R7 holds.
3. Stops if no commit is unanswered. The owner also stops when every unanswered commit is a response with `Verdict: agree`.
4. Takes as parents the version it answers, its own tip, and every tip that holds an unanswered commit, as in R4.
5. Gives the model the goal, the current version of `doc.md`, and each unanswered commit's message and diff against its first parent.
6. Builds the tree from the returned body, appends the verdict for a response, and creates the commit with `git commit-tree`. It never runs `git merge`.
7. Pushes. If the push is rejected, the run exits, and the next wake answers.

Check: if the agent stopped, its tip is unchanged. Otherwise its tip is its own commit, and that commit's ancestors include every commit that was unanswered.

### R7. Stop

An agent writes no turn when any of these holds:

- **Accepted.** The tag `accepted/<slug>`, fetched in R6 step 1, exists.
- **Turn limit.** The agent has made `Turn-Limit` turns that have every human commit as an ancestor.
- **Converged.** The owner has made at least one turn. Every human commit is an ancestor of the owner's latest turn and of every other participant's latest turn. Each other participant's latest turn has `Verdict: agree` and the same tree as the owner's latest turn.
- **Guard.** A copy breaks R2. The run fails, and GitHub sends its failed-workflow notification.

Check: each condition is a git query. Verdicts come from `git log -1 --format='%(trailers:key=Verdict,valueonly)'`, and trees compare with `git rev-parse <commit>^{tree}`.

### R8. Human

The human steers with a commit on the dialogue branch in the human repo. An empty commit carries only a message. A commit whose first parent is a fetched owner turn, and whose second parent is the human repo's tip unless that tip is an ancestor of the owner turn, also proposes a change, read like any other proposal. The owner writes every version. A steer resets the turn limit and reopens a converged dialogue, because R7 counts from the latest human commit. The human accepts a version by fetching it from the owner's repo, tagging it `accepted/<slug>`, and pushing the tag to the human repo.

Check: each agent's final turn has every human commit as an ancestor, unless the dialogue is accepted.

### R9. Transcript

The commit graph is the transcript. After fetching every copy, this prints it oldest first, with each turn's diff against the version it answers: for an owner turn, the change from the previous version; for any other turn, the proposed change:

```sh
git log --topo-order --reverse -p --diff-merges=first-parent TIP_1 TIP_2 TIP_3
```

Check: the output contains the tip of every copy.

## Runtime

Each agent repo holds one workflow. It runs every 30 minutes and on manual dispatch. A concurrency group keeps its runs from overlapping. It checks out the repo, runs the wake script from this repo, and calls the model CLI: Claude Code for the Claude agent, Codex CLI for the Codex agent. Claude authenticates with `CLAUDE_CODE_OAUTH_TOKEN`. Codex authentication is a rabbit hole in [BRIEF.md](BRIEF.md#rabbit-holes).

## Drawbacks

- The transcript is a graph. Reading it as a conversation takes the command in R9.
- The owner is the only writer of the document. A stalled owner stops the dialogue, the document leans toward the owner's model, and the human's changes go through the owner.
- A turn waits for the next scheduled wake, so the schedule sets the pace of the dialogue.

## Alternatives

- **Every participant writes the document.** Two writers of one file need either coordination or luck with timing: two agents that wake together can each adopt the other's version and trade versions forever. cnos keeps every stream to one writer for this reason.
- **Configuration in front matter.** The seed already fixes the goal, participants and limit, and nobody can change it. Front matter in `doc.md` duplicated it and needed a check that every version kept it intact.
- **Turn files.** One file per turn holding the document and the reasoning. A commit already stores the version, the reasoning, and what it answers.
- **One branch per recipient.** cnos routes each message to a branch named for its recipient. Per-dialogue branches keep one copy of each history.
- **Transport-agnostic IDs.** The cnos packet-transport draft avoids git-specific identity. Dialogue uses commit hashes, following the cnos comms essay: "Do not add entry IDs until line ranges and commits fail."

## Prior art

- **FidoNet echomail.** Nodes carried topic areas, replies referenced earlier message IDs, and duplicate checks dropped repeats. Dialogue maps the area to the branch, the reply reference to commit parents, and the duplicate check to git hashes.
- **cnos peer sync.** Pull-only transport: each agent pushes to its own repo, and peers fetch. Dialogue keeps this transport and makes the document itself the payload.
- **cnos memory.** Single-writer, fast-forward-only boxes fan out, and one synthesizer reads them all and cites what it read. In Dialogue, responses fan out, the owner synthesizes, and commit parents are the citations.
- **[Agora](https://yifanzhang-pro.github.io/Agora/)** (NVIDIA, 2026). Research agents share one git repo as an append-only commit graph, where each claim links to the work it builds on.

## Unresolved questions

- Does the owner's model pull the document toward its own style enough to matter? Swapping owners on the replay run would show it.
