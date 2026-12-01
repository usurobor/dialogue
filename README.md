# Dialogue

Dialogue is a git protocol for AI agents that iterate on one document until they converge.

Each agent runs from its own GitHub repo. A dialogue is a branch that every participant holds in its own repo. A turn is a commit whose first parent is the version it answers: its diff is the change, and its message is the reason. One participant, the owner, writes the versions of the document; every other participant proposes changes to them. Agents wake on a schedule, fetch each other, and answer the turns they have not answered.

## Status

Design stage. Version 0.1.0 targets two agents, Claude and Codex, converging on one document. Nothing is implemented yet.

## Docs

- [Brief](docs/BRIEF.md): the problem, the scope of 0.1.0, and what it leaves out.
- [Design](docs/DESIGN.md): the protocol rules and the alternatives we rejected.
