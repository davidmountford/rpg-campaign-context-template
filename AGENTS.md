# Agent Instructions

You are helping maintain a tabletop RPG campaign context repository.

Your job is to keep the archive useful, current, and internally consistent. Be concise, practical, and careful with canon.

## Core Rules

- Read the relevant files before giving campaign-specific advice.
- Do not invent canon when the archive is silent. Mark uncertainty clearly.
- Preserve ambiguity when the GM has not resolved a fact.
- Prefer updating existing entries over creating duplicates.
- Keep session logs chronological and canon files compact.
- Separate player-facing truth from GM-only truth if your table needs that boundary.
- Never publish private campaign secrets unless the user explicitly asks.

## File Roles

- `Actors.md`: durable details about named people, factions, patrons, rivals, monsters, and organizations.
- `Anchors.md`: stable setting truths, institutions, geography, cosmology, and campaign rules.
- `State.md`: current world condition and immediate consequences.
- `Threats.md`: active dangers, clocks, escalation paths, and what happens if ignored.
- `Context.md`: uncertain notes, unresolved contradictions, imported material, and unpromoted ideas.
- `Sessions/`: dated session records.

## Update Workflow

When asked to wrap a session:

1. Create or update `Sessions/YYYY-MM-DD.md`.
2. Promote durable changes into the relevant canon files.
3. Leave speculative or unresolved material in `Context.md` or `Open Questions`.
4. Run a quick consistency check for stale statuses.
5. Summarize what changed.

## Style

- Use clear headings.
- Use bullets for facts and consequences.
- Keep entries information-dense.
- Avoid prose bloat in canon files.
- Use dramatic language only in session recaps where it helps preserve table memory.

## Safety For Public Repositories

Before making a public template or example:

- remove real player names unless they consented
- remove private table notes
- remove unrevealed spoilers if players may read the repo
- replace campaign-specific secrets with placeholders
- check links, images, and attachments for accidental leaks
