# TTRPG Campaign Context Template

A lightweight Markdown template for maintaining tabletop RPG campaign canon, session history, active threats, and agent-readable context.

This repository is meant for later games, public examples, and show-and-tell. It gives a GM or assistant a compact, current view of the game world without asking anyone to reread a whole vault, chat log, or sprawling campaign notebook every time.

The pattern is simple:

- `Actors.md` tracks people, factions, monsters, patrons, rivals, and organizations.
- `Anchors.md` tracks stable world truths, locations, cosmology, institutions, and rules of the setting.
- `State.md` tracks what is true right now.
- `Threats.md` tracks active danger clocks, villains, pressure fronts, and consequences.
- `Context.md` tracks uncertain notes, contradictions, imported material, and ideas not yet promoted to canon.
- `Sessions/` stores dated session logs as the intake layer before changes are promoted into the canon files.

## Use This Template

1. Click **Use this template** on GitHub, or clone/fork it.
2. Replace the example Glassbridge material with your own campaign details.
3. Keep public-safe examples in the repo if players or other GMs may see it.
4. Put unrevealed secrets, private player notes, and sensitive table material in a private repo or ignored folder.
5. Commit after each meaningful campaign update so the archive has a clear timeline.

## Why This Exists

Agentic tools are strongest when they have crisp context boundaries. A campaign can produce hundreds of pages of notes, but most tasks only need the current actors, pressures, unresolved questions, and latest session outcomes.

This repo is designed to help an assistant:

- refresh itself before a session
- write session recaps
- update canon consistently
- spot unresolved consequences
- avoid hallucinating old or contradictory lore
- help the GM plan from the current situation instead of stale memory

## Suggested Workflow

1. Before play, ask the agent to read `README.md`, `State.md`, `Threats.md`, `Actors.md`, and the latest session log.
2. During or after play, add a new dated file under `Sessions/YYYY-MM-DD.md`.
3. After the session, promote durable changes into `Actors.md`, `State.md`, `Threats.md`, or `Anchors.md`.
4. Put uncertain material in `Context.md` instead of pretending it is canon.
5. Commit after each coherent update.

## Repository Layout

```text
.
|-- Actors.md
|-- Anchors.md
|-- Context.md
|-- State.md
|-- Threats.md
|-- Sessions/
|   `-- 0000-00-00.md
`-- AGENTS.md
```

## Session Log Shape

Use the example in `Sessions/0000-00-00.md` as a starting point.

Recommended sections:

- `Recap`
- `Live Timeline`
- `Major Outcomes`
- `Canon Follow-Ups`
- `Open Questions`

## Agent Instructions

The `AGENTS.md` file tells coding or writing agents how to work with this archive. Customize it for your table's tone, naming conventions, spoiler boundaries, safety preferences, and update rules.

## Public Template Notes

This repository intentionally uses placeholder examples. Replace them with your own campaign material.

If your live campaign includes player secrets, unrevealed villains, sensitive personal notes, or private table dynamics, keep those in a private repository or excluded folders.

## License

MIT. Use, remix, and adapt the structure for your own tables.
