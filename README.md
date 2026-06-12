# shapeup-pitch

A Claude Code skill that turns a raw product idea into a ShapeUp pitch — shaped enough to bet on, rough enough to leave room for the team.

## What it produces

A markdown pitch saved to `docs/pitches/<pitch-name>.md` in the working directory, with 11 fixed sections:

1. Pitch name
2. Appetite (fixed budget + circuit breaker)
3. What problem are we solving?
4. Does this problem matter? (incl. why now)
5. What's the impact? (incl. cost of doing nothing, success signals)
6. What's the baseline? (current workarounds)
7. How much do we want to invest? (trade-offs the appetite forces)
8. Are the right partners and people aligned?
9. What are the key affordances and components? (breadboard level)
10. What are we NOT doing?
11. What are the technical assumptions? (rabbit holes, each patched with a decision)

## Context files

On invocation the skill reads, if present in the working directory:

- `docs/COMPANY.md` — company, roles, team, stakeholders
- `docs/PRODUCT.md` — product description, design standards
- `docs/CUSTOMER.md` — JTBD, unmet needs, personas

Facts from these count as supplied evidence and are cited. If any are missing, the skill offers to create them: the files in `templates/` serve as interview guides — the skill asks for your real values and writes the docs from your answers (template example values are never copied in as data). Anything else missing is asked for (interactive) or marked `[NEEDS INPUT]` (autonomous). Unresolved technical risks are flagged `[UNRESOLVED]` for the betting table. The skill never invents evidence.

## Install

```bash
git clone https://github.com/mbjornson/shapeup-pitch ~/Projects/shapeup-pitch
ln -s ~/Projects/shapeup-pitch ~/.claude/skills/shapeup-pitch
```

Then in Claude Code: `/shapeup-pitch` or just ask to "write a pitch for ___".

## Borrowed Ideas

- ShapeUp and Pitch from Basecamp
- The COMPANY.md, PRODUCT.md, and CUSTOMER.md were borrowed from Carl Velloti's(https://www.linkedin.com/in/carlvellotti/) excellent Claude Code for Product Managers.
