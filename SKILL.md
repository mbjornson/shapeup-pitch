---
name: shapeup-pitch
description: Use when the user wants to write, shape, or draft a pitch for a product idea, feature, or project — including requests like "write a pitch", "shape this idea", "ShapeUp pitch", "prepare this for the betting table", or a raw idea that needs to become a pitch document.
---

# ShapeUp Pitch

## Overview

Turn a raw idea into a ShapeUp pitch: shaped enough to bet on, rough enough to leave room for the team. Fixed time, variable scope — the appetite is a budget, never an estimate.

**Core rule: never invent facts.** Ticket counts, user research, quotes, dependencies, team commitments — if the user didn't supply it, ask. If you can't ask (autonomous run), write `[NEEDS INPUT: …]` in place. A pitch with fabricated evidence is worse than an incomplete one, because it looks done.

## Process

1. **Load context.** Read these from the working directory if they exist:
   - `docs/COMPANY.md` — company, your role, team, stakeholders → informs section 8 (alignment/partners)
   - `docs/PRODUCT.md` — product description, design standards → informs sections 9 (affordances) and 11 (technical assumptions)
   - `docs/CUSTOMER.md` — JTBD, unmet needs, personas → informs sections 3–6 (problem, why it matters, impact, baseline)

   Facts from these files count as supplied evidence — cite the source file when you use one (e.g., "per docs/CUSTOMER.md"). They do not license inventing anything beyond what they say.

   **Any of the three missing?** Offer to create them before writing the pitch. Templates live in the `templates/` directory next to this SKILL.md. To create one: use the template's headings and fields as an interview guide — ask the user for their real values (one batch per file), then write `docs/<NAME>.md` in their structure with the user's answers. The template's bracketed placeholders and example values show format only — NEVER copy template example content (metrics, numbers, competitor descriptions) into the user's docs as if it were their data. If the user declines, proceed and note the missing docs in the pitch header. Autonomous run: don't create files; note missing docs and continue.
2. **Gather.** Check the input and context docs for: the raw idea, evidence the problem is real, current workarounds, appetite (time × people), dependencies/partners, known technical constraints. Ask for whatever is missing (one batch of questions, not a drip). Autonomous? Mark gaps `[NEEDS INPUT]` and continue.
3. **Shape.** Solution at breadboard/fat-marker level: places, affordances, connections. No wireframes, no implementation detail.
4. **Write** the pitch using the exact section list below — all 11, in order, none renamed, none merged.
5. **Self-check** against the checklist before delivering.
6. **Save** the pitch as a markdown file: `docs/pitches/<pitch-name-kebab-case>.md` relative to the current working directory (create the directory if needed), unless the user gives a different path. Then show the user the file path and the full pitch. If the environment has no file-write access, deliver the pitch in the response and say it wasn't saved.

## Required Sections (all 11, this order)

1. **Pitch name** — short, memorable, names the outcome not the tech.
2. **Appetite** — fixed time budget (e.g., "3 weeks, 1 designer + 1 engineer"). State explicitly: budget, not estimate; scope flexes, time doesn't. Include the **circuit breaker**: if the work isn't done when time runs out, it doesn't ship and gets no extension by default — it goes back to shaping and must be re-pitched.
3. **What problem are we solving?** — the raw idea, the use case, what motivates this. Real evidence only (tickets, quotes, data the user gave you).
4. **Does this problem matter?** — why this matters, and *why now instead of something else*. Answer the "why now" question explicitly.
5. **What's the impact?** — what happens if we *don't* do this? How will we know we succeeded? Name concrete success signals/metrics.
6. **What's the baseline?** — how users solve this today (workarounds, competitors, manual processes). Its own section, not a clause inside the problem.
7. **How much do we want to invest?** — connect appetite to trade-offs: what the fixed budget forces us to cut, what "good enough" looks like at this size. Fixed time, variable scope is a creative constraint.
8. **Are the right partners and people aligned?** — dependencies on other teams/systems/vendors, whether partners are prepared to support this, what alignment is still needed. If unknown, say `[NEEDS INPUT]` — do not assert alignment that wasn't stated.
9. **What are the key affordances and components?** — the shaped solution. Within the experience: how do I get there (entry points), what are the main tasks, where can I go (navigation/exits)? Breadboard or fat-marker sketch welcome.
10. **What are we NOT doing?** — guardrails, in/out of scope, known trade-offs, rabbit holes declared off-limits. Be specific enough that a builder mid-project can use it to say no.
11. **What are the technical assumptions?** — what we know works, what we know *won't* work, and the rabbit holes. A rabbit hole isn't shaped until it has an answer: for every hazard you spot, state the decision that patches it ("charts render as static images — accept imperfect", "row cap instead of async infrastructure"). A risk listed without a decision is not a rabbit hole entry — it's an unshaped bet; flag any that remain as explicit betting risks (`[UNRESOLVED: …]`) so the betting table sees them.

## Self-Check Before Delivering

- [ ] All 11 sections present, in order
- [ ] Every fact traceable to user input or a cited context doc (docs/COMPANY.md, docs/PRODUCT.md, docs/CUSTOMER.md) — zero invented numbers, quotes, or commitments
- [ ] Appetite stated as fixed budget with variable scope, circuit breaker included
- [ ] Every spotted hazard in section 11 paired with a patching decision, or flagged `[UNRESOLVED]`
- [ ] "Why now" answered explicitly (section 4)
- [ ] "What if we don't" answered explicitly (section 5)
- [ ] Alignment/dependencies addressed or marked `[NEEDS INPUT]` (section 8)
- [ ] Solution stays at affordance level — no specs, no pixel detail
- [ ] No-gos concrete, not generic ("no scope creep" is not a no-go)
- [ ] Context docs read (or noted missing) and cited where used
- [ ] Pitch saved to `docs/pitches/<name>.md` (or user-specified path) and the path reported

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Drifting to the 5-section "canonical" ShapeUp pitch (problem/appetite/solution/rabbit holes/no-gos) | Use the 11 sections above. They cover the canon and more — rabbit holes live in sections 10–11. |
| Inventing supporting evidence to make the pitch persuasive | Ask, or mark `[NEEDS INPUT]`. Persuasion comes from honesty about what's known. |
| Skipping partners/dependencies because the input didn't mention any | Absence of mention ≠ absence of dependencies. Ask, or flag as unknown. |
| Appetite written as an estimate ("this should take ~3 weeks") | Appetite is the ceiling we choose. Write "we're willing to spend 3 weeks" and name what gets cut if it's tight. |
| Over-specifying the solution (wireframes, schemas, week-by-week plans) | Shaped, not specified. The team building it makes those calls. |
| Copying template example values (metrics, competitor blurbs) into the user's context docs | Templates are interview guides. Every value in docs/COMPANY|PRODUCT|CUSTOMER.md must come from the user's answers. |
