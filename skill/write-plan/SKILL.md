---
name: write-plan
description: Write a project plan or specification in the standard two-part template (management part for the project manager, technical part for the software architect). Use when the user asks for a plan, a spec, a specification, an implementation plan or a design for a feature, change, migration or new system, or asks to turn an existing plan into the template. Also use in plan mode when the result will be kept in docs/plans.
---

# Write a plan in the standard template

These files next to this one define the result:

- `PLAN-TEMPLATE.md`: the structure. Copy it; do not rebuild it from memory.
- `PHASE-TEMPLATE.md`: the file for one phase of a large plan.
- `GUIDE.md`: how to fill each section, the size rules, the review checklists, and the rules for agents
  (its section 7). Read it before writing the first plan in a session.

The plan has three parts. Part I is for the project manager and must read without Part II. Part II is for the
architect and the implementer. Part III is the record, filled after approval.

## Procedure

1. **Read the project.** `CLAUDE.md`, `AGENTS.md`, `docs/plans/PROGRESS.md` if present, the most recent
   file in `docs/plans/`, and the plans that touch the same area. Note the project's rules that every change must satisfy (they go to
   section 19) and its filename scheme (keep it if it differs from the default).

2. **Explore the code** the change touches. Collect facts with their location (`file:line`, a command and its
   output, a document). Collect what can be reused. Note the commit you verified against.
   For a new system with no repository, inspect its inputs and surroundings instead and follow "New systems"
   in `GUIDE.md` section 2.

3. **Ask the person** what only they can answer: scope and priorities, which option where there are several,
   dates and budget if any, who owns and who approves the plan. When the work changes what a user sees
   (section 12), ask for the user stories and the scenarios you cannot derive from the request, and for who
   the users are. When the security trigger holds (section 18), ask who the security reviewer is; you may
   propose a scoping level but not record it as reviewed. Ask in one round where possible. Record each
   answer as a decision of record with the date. If the person cannot be asked, do not guess: each question
   becomes an open question in section 10, the affected fields say "not named (Qn)" or "not estimated", and
   the status stays `DRAFT`.

4. **Choose the size** S, M or L by the table in `GUIDE.md` section 2, and tell the person which you chose.
   For L, write an umbrella file and one file per phase (`GUIDE.md` section 2, "Splitting an L plan").

5. **Fill the template.** Part II first, then Part I, the summary last. For each optional section check its
   condition: fill it, delete it, or keep the heading with `n/a: <reason>` where a reader would look for it.

6. **Check.** Remove the template comments and markers. Run the three checklists in `GUIDE.md` section 6
   against the draft. Fix what you can; list what you cannot.

7. **Save and stop.** Write the plan to `docs/plans/YYYY-MM-DD-<topic>-plan.md` (or the project's own scheme
   from step 1) with status `FOR REVIEW`, or
   `DRAFT` if a question that blocks approval is open (`GUIDE.md` section 3.10).
   Report to the person: the path, the size, the summary, the open questions, and any checklist item that
   does not pass. Do not start implementing. Do not commit unless asked.

## Rules that are easy to break

- **Do not invent.** No estimates, dates, costs, names, measurements, user volumes, user stories or scenarios
  you were not given and cannot derive. Write `not estimated: <what is missing>` or raise an open question.
- **Keep three things apart:** what the person decided (section 4), what you chose (section 15), what you
  assume (section 5).
- **Every fact in section 13 has a location.** Anything unchecked is an assumption.
- **Every goal has a criterion and an acceptance check.** So has every scenario (section 12) and every
  security requirement (section 18). A list of test commands is not acceptance.
- **Part I has no code paths** and no IDs without a glossary entry.
- **No question that blocks approval** in a plan marked `FOR REVIEW`. An unknown approver is such a question.

## In plan mode

Write the plan in this template to the plan file that plan mode names. When the plan is approved, the first
execution step is to copy it to `docs/plans/YYYY-MM-DD-<topic>-plan.md` and set the status to
`APPROVED (who, date)`. Remove sentences that only made sense in plan mode.

## After approval

- Keep `docs/plans/PROGRESS.md` current: one row per phase with status, commit and notes.
- A change to scope, dates or a decision is an amendment (section 24), dated, with the superseded text struck
  through. Do not edit approved text silently. (Before approval, a change gets a row in the change history,
  section 23.)
- At close, fill section 25 from what was measured and set the status to `IMPLEMENTED (date)`.

## Converting an existing plan

Move the content into the template without changing its meaning. Where the template asks for something the
old plan does not have, write that it is not stated; do not fill the gap. Tell the person which sections came
out empty.
