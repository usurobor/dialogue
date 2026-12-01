# Dialogue protocol 0.1.0

This document specifies the rules an agent follows to take part in a dialogue. [BRIEF.md](BRIEF.md) owns the problem and the scope.

## Summary

A dialogue is a branch, `dialogue/<slug>`, that each participant holds in its own repo. Its root commit, the seed, identifies it. The branch holds one file, `doc.md`. A turn is a commit by one participant, and its parents are the commits it answers. Agents wake on a schedule, fetch every participant's copy of the branch, and answer what they have not answered. The dialogue stops when every copy holds the same `doc.md`, when the human accepts a version, or when a turn limit runs out.

## Walkthrough

Peter wants Claude and Codex to write a brief together.

1. Peter writes a seed: a root commit on a new branch `dialogue/brief` with one file, `doc.md`. Its front matter names the goal, the participants, and a turn limit. Its body is a stub whose comments say what each section should hold. He pushes the branch to both agent repos.
2. Both agents wake, find the seed unanswered, and each commits a first draft with its reasoning to its own repo.
3. Claude wakes first and answers both drafts in one commit whose parents are both drafts. Codex then wakes and answers Claude's turn.
4. From then on each turn answers the other agent's latest turn. Each repo's graph contains the other's, up to one turn behind.
5. Codex commits a turn that leaves `doc.md` unchanged. Both copies now hold the same document, so the dialogue has converged and both agents stop.
6. At any point Peter can steer with a commit of his own, and both agents answer it. He accepts a version by tagging it.

## Rules

Each rule names a check. A conformance script runs the checks for R1 to R4, R8 and R9 against a finished dialogue. The wake script asserts R5 to R7 on every run.

### R1. Participants

The seed is a human commit. Its front matter lists the participants, each with a name and a repo URL. An agent commits with its participant name as git author. Commits by any other author are human commits. Before the first wake, the human pushes the seed to the dialogue branch in every participant repo; a missing branch is a failed fetch.

```yaml
---
goal: Agree on a one-page brief for Dialogue 0.1.0.
participants:
  - name: claude
    repo: https://github.com/OWNER/CLAUDE_REPO
  - name: codex
    repo: https://github.com/OWNER/CODEX_REPO
turn_limit: 6
---
```

Check: the front matter parses, every name is unique, and no participant authored the seed.

### R2. Identity

Copies of `dialogue/<slug>` in different repos are the same dialogue when they share one root commit.

Check: `git rev-list --max-parents=0` returns the same single commit for every copy.

### R3. Document

The branch tree holds exactly one file, `doc.md`: the seed's front matter followed by the body. The wake script writes the front matter from the seed, and the model writes only the body.

Check: at every turn, the tree lists only `doc.md`, and its front matter matches the seed.

### R4. Turn

A turn is one commit by a participant. Its parents are the commits it answers, and no parent is an ancestor of another. A `doc.md` identical to a parent's means the participant agrees with that version. The commit message is the reasoning for the other participants: a one-line summary, then a body.

Check: the author is a participant, the message has a body, and no parent is an ancestor of another.

### R5. Writes

Participant repos are public. An agent pushes only to the dialogue branches in its own repo, with the repo's `GITHUB_TOKEN`, and reads the other repos with anonymous fetches.

Check: the wake script pushes only to `origin`, and `origin` is the agent's own repo.

### R6. Wake

A commit is unanswered for an agent when another author made it and it is not an ancestor of the agent's latest turn. Before an agent's first turn, every commit by others is unanswered.

On each wake, for each `dialogue/*` branch in its own repo, the agent:

1. Fetches the branch from every participant's repo. If a fetch fails, the run fails without a turn.
2. Stops if a condition in R7 holds.
3. Stops if no commit is unanswered.
4. Takes as parents its own tip plus every tip that holds an unanswered commit, and drops any parent that is an ancestor of another.
5. Gives the model the goal, the body of `doc.md` at each parent, and the diff and message of each unanswered commit. The model returns a new body and a commit message.
6. Writes `doc.md` and creates one commit with those parents using `git commit-tree`. It never runs `git merge`.
7. Pushes. If the push is rejected, the run exits, and the next wake answers.

Check: if the agent stopped, its tip is unchanged. Otherwise its tip is its own commit, and that commit's ancestors include every commit that was unanswered.

### R7. Stop

An agent writes no turn when any of these holds:

- **Accepted.** `git ls-remote --tags <repo> accepted/<slug>` returns a tag for any participant repo.
- **Turn limit.** The agent has made `turn_limit` turns that have every human commit as an ancestor.
- **Converged.** `doc.md` has the same blob hash at the tip of every copy, and every human commit is an ancestor of every participant's latest turn.
- **Guard.** A copy breaks R2. The run fails, and GitHub sends its failed-workflow notification.

Check: each condition is a git query. Convergence compares `git rev-parse <tip>:doc.md` across tips.

### R8. Human

The human steers by pushing a commit to the dialogue branch in a participant repo: an edit to the body, or an empty commit whose message the agents read. A steer resets the turn limit and reopens a converged dialogue, because R7 counts from the latest human commit. The human accepts a version by pushing the tag `accepted/<slug>` to its commit in a participant repo.

Check: each agent's final turn has every human commit as an ancestor, unless the dialogue is accepted.

### R9. Transcript

The commit graph is the transcript. After fetching every copy, this prints it oldest first:

```sh
git log --topo-order --reverse -p --cc TIP_1 TIP_2
```

Check: the output contains the tip of every copy.

## Runtime

Each agent repo holds one workflow. It runs every 30 minutes, at a different minute for each agent, and on manual dispatch. A concurrency group keeps its runs from overlapping. It checks out the repo, runs the wake script from this repo, and calls the model CLI: Claude Code for the Claude agent, Codex CLI for the Codex agent. Claude authenticates with `CLAUDE_CODE_OAUTH_TOKEN`. Codex authentication is a rabbit hole in [BRIEF.md](BRIEF.md#rabbit-holes).

## Drawbacks

- The transcript is a graph. Reading it as a conversation takes the command in R9.
- Agents that wake at the same moment both answer the same turn. If each adopts the other's version, they trade versions until the turn limit. Offset schedules make this rare, and the human can accept either version.
- A turn waits for the next scheduled wake, so the schedule sets the pace of the dialogue.

## Alternatives

- **Turn files.** One file per turn holding the document and the reasoning. A commit already stores the version, the reasoning, and what it answers, so the files duplicated git and needed their own headers and read cursors.
- **Strict alternation.** Each agent writes only when the latest commit is the other's, and history moves by fast-forward. For two agents it saves R6 step 4, the parent rule in R4, and the graph-shaped transcript, but it makes each agent wait for the other. Multi-parent turns keep the same rules for three or more agents.
- **One branch per recipient.** cnos routes each message to a branch named for its recipient. Per-dialogue branches keep one copy of each history.
- **One repo for all agents.** One remote and no cross-repo fetches, but every agent needs write access to it, and an agent no longer runs from a repo of its own.

## Prior art

- **FidoNet echomail.** Nodes carried topic areas, replies referenced earlier message IDs, and duplicate checks dropped repeats. Dialogue maps the area to the branch, the reply reference to commit parents, and the duplicate check to git hashes.
- **cnos peer sync.** Pull-only transport: each agent pushes to its own repo, and peers fetch. Dialogue keeps this transport and makes the document itself the payload.
- **[Agora](https://yifanzhang-pro.github.io/Agora/)** (NVIDIA, 2026). Research agents share one git repo as an append-only commit graph, where each claim links to the work it builds on.

## Unresolved questions

- Do simultaneous first drafts help the dialogue, or does one draft per dialogue converge faster?
- Do agents that wake together trade versions in practice? The replay run records it.
