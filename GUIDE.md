# How to fill the plan template

This guide belongs to `PLAN-TEMPLATE.md`. It is written for a person filling the template by hand and for an
agent (Claude) drafting it. Section 7 holds the extra rules for agents.

The template and this guide are derived from the plans Fable wrote in the projects under `~/work` between June
and November 2026 (Fable is the Claude model that wrote them; they were the most consistent and complete plans
in the survey). Quoted examples name their source file, so they can be opened where those projects are
available; the guide reads without them. Examples from customer projects are paraphrased and
carry no names.

Version 2.0 of the template adds the parts of a requirements specification as it is used for industrial
software: functional requirements with user stories and scenarios, user characteristics, dependencies, impact
areas, a security scoping with traceable security requirements, and a wider list of quality attributes. The
surveyed plans had none of these as a section of their own, so the examples for them are written for this
guide and name no source.

Contents: 1 How to use · 2 Size · 3 Section by section · 4 Writing rules · 5 Lifecycle · 6 Review checklists ·
7 Notes for agents · 8 Anti-patterns · 9 Coverage

---

## 1. How to use

1. Copy `PLAN-TEMPLATE.md` to `docs/plans/YYYY-MM-DD-<topic>-plan.md` in the project (or use the project's
   own naming scheme if it has one).
2. Choose the size (section 2). It decides which optional sections you keep.
3. Fill Part II first if you are the architect or an agent, Part I first if you are the project manager. Write
   the summary (section 1 of the template) last.
4. For each optional section, check its condition. If it holds, fill the section. If it does not, delete the
   section. Keep the heading with `n/a: <reason>` only where a reader would look for it and wonder (typical
   cases: rollback, security, migration).
5. Delete the HTML comments and the `[core]` / `[if …]` markers.
6. Run the three checklists in section 6. Set the status to `FOR REVIEW`, or leave it `DRAFT` if a question
   that blocks approval is still open (section 3.10).

One document serves two readers. Part I must be readable without Part II. Part II may refer to Part I.
Part I should fit two pages for S and M plans and four for L; the example's Part I is about three.

---

## 2. Size

| | S | M | L |
|---|---|---|---|
| Typical work | one change in one component | a feature across several components | a new system, a migration, a programme |
| Duration | up to about three days | one to four weeks | more than a month |
| People | one | one or two, one team | several, or several teams |
| Phases | one or two | three to six | more than six, or several streams |
| Length | 150 to 300 lines | 150 to 350 lines | umbrella 250 to 500 lines, plus one file of 60 to 150 lines per phase |
| Sections beyond the core | only those triggered | 8, usually 12, 14, 16 or 17 | all; 6, 8, 11, 12 and 22 are expected |

Reference plans of each size:

- S: `openpairing2/docs/plans/unrated-lottery-round-one.md` (139 lines; it predates the template, so it has
  no header, decisions or risks, which is why a template S plan is longer)
- M: `aqaa/docs/plans/2026-11-06-review-plan.md`, `aura/docs/plans/2026-11-21-m1-spec-gate-plan.md`
- L: `aqaa/docs/plans/2026-10-27-web-redesign-plan.md` with its phase files,
  `agent-atlas/docs/plans/2026-10-19-platform-plan.md`

**Splitting an L plan.** The plan becomes an umbrella file and one file per phase.

- The **umbrella** is `PLAN-TEMPLATE.md` with everything that concerns the whole system: the header, Part I,
  sections 12 to 19, section 21 (acceptance of the whole), section 22, Part III and the glossary. Its section 20
  shrinks to a table of the phase files with their status.
- Each **phase file** is a copy of `PHASE-TEMPLATE.md`, saved as `docs/plans/<topic>/phase-<n>-<name>.md`,
  where `<n>` is the phase number from section 7 (M3 → `phase-3`). It holds what is specific to the phase:
  goal, scope, phase-specific design, steps, key files, verification and "done when".
- Three things that look alike: the **exit gate** in section 7 is the one-line version for the project
  manager; **done when** in the phase file is the same gate spelled out as checks; **verify** is what the
  implementer runs on the way there. The umbrella's acceptance checks (V numbers) cover the goals of the whole
  plan; a phase names the V numbers it makes pass.
- Decisions and contracts shared by several phases stay in the umbrella. A phase refers to them by number.

**New systems.** When there is no repository yet: `Base` is "none: new system"; section 13 records what was
checked in the inputs and surroundings (other systems, existing data, the platform), each fact with its
source; section 14 has no as-is block; section 19 is "n/a: no project rules yet", and writing them becomes a
step of the first phase; key files are named as modules until the phase that fixes the layout. The conditions "if … changes" read as "if …
changes or is new". Save the plan where the person says; by default in the new project's `docs/plans/`.

When in doubt between two sizes, take the smaller one and add the sections whose conditions hold.

**Keeping an S plan small.** The delivery plan (section 7) is one row; the steps and files are in section 20
only. Rollback is one line under the risks unless section 11 is triggered. Part III is the change history
with its first row and the line "Nothing recorded yet." until there is something to record. The glossary
lists only terms from outside the plan. Section 19 lists the rules that this change could break, not every
rule of the project. If section 12 is triggered, one feature with two or three scenarios is usual.

---

## 3. Section by section

Each entry says what the section is for, how to fill it, and shows a good and a weak version.

### Header

The status line is the first thing a reader checks, and the first thing that goes stale. Change it in the same
commit that changes the state of the work. `Base` records the commit the facts in section 13 were checked
against; without it nobody can tell whether "verified" still holds.

- Owner is one person, the one who answers questions about the plan. Approver is the person whose "go" starts
  the work. For a one-person project both are the same name; write it twice.
- Reviewers are the people who must have looked at the plan before the approver says go, each with the date
  of the review. The usual case is the security reviewer when the security trigger of section 18 holds.
  Write "none" when nobody but the approver reviews.
- Links name what the plan belongs to and rests on: the parent plan, the epic or ticket, the feature request,
  the UX/UI specification, technical documentation, the risk register. A link is a path or an address, not a
  title alone.
- `Template version` is the version of the template the document was made from. It tells a later reader which
  section numbers to expect. Do not give the document itself a version number: the date, the change history
  (section 23) and the amendments (section 24) carry its history.
- If you do not know the owner or the approver, write "not named (Q1)" and raise it in section 10. A plan
  without an approver cannot be approved, so that question blocks approval.

### 1. Summary

For the reader who reads nothing else. State the deliverable as a thing that exists afterwards, not as an
activity.

> Good (campaign plan in an industrial control project, paraphrased): "A customer-supported 5×5 block: the port
> and the reference raised to five loops as one block replacing the 3×3, validated to the full standard of the
> previous release, with the customer packaging updated."

> Weak: "This plan describes the implementation of the improvements to the MCP endpoint."

Add the size of the work in one clause ("five phases, 8 to 10 days") once section 8 exists. If the work is
not estimated yet, say so here in the same clause.

### 2. Context and problem

Why, why now, and the state today. Start from the person who has the problem. A direct quote is the strongest
opening:

> Good (`openpairing2/docs/plans/unrated-lottery-round-one.md`): the context opens with the arbiter's feedback
> in the original German, then states what the system does today ("blocks **every** round with HTTP 400 while
> any participant has rating 0"), then why that is a dead end for club events.

> Good (`aqaa/docs/plans/2026-11-06-review-plan.md`): "the person first sees code in one giant PR at the end
> (29 commits in the last dogfood). That reads as 'the human does not have it under control'."

> Weak: a description of the solution under the heading "Context".

Keep code paths out of this section. They belong in section 13.

### 3. Goals and non-goals

A goal is a state that can be checked. Each goal gets one criterion and reappears in the acceptance checklist
(section 21). When section 12 is filled, the goals stay short: a goal says what is achieved, the features of
section 12 say how the user gets it, and each feature names the goals it covers.

> Good: "G2. An arbiter can start round 1 without ratings in one step. Criterion: one click and one
> confirmation from the round-1 button produce a regular Swiss round 1 with at most one bye."

> Weak: "Improve usability."

Non-goals protect the schedule. List what a reasonable reader would expect and will not get, with the reason:

> Good (`aqaa/docs/plans/2026-10-27-web-redesign-plan.md`): "A force or layered-crossing-minimisation layout
> is out of scope." and "No new hub endpoint, no CLI change, no change to the event schema."

A plan with no non-goals has usually not found its boundary yet.

### 4. Decisions of record

Decisions taken by someone with authority: the user, the customer, the approver. They are what the plan is
built on, and they are final until an amendment changes them. Record the option that lost; it stops the same
discussion from starting again.

> Good (`openpairing2/docs/plans/mcp-full-surface.md`): a table headed "Decisions taken with the user (do not
> re-litigate)" with one row per topic: transport, auth, endpoint, scope, dispatch, tool shape.

> Good (`aqaa/docs/plans/2026-10-27-web-redesign-plan.md`): "Decisions made by the user (fixed, 2026-10-27)",
> one row per axis: theme, navigation, dependencies, viewports, tests.

A written brief counts as a source: write "brief, <date received>" under "By". Fill "Not chosen" only with
an option that was really discussed; otherwise write "–". Do not make up rejected alternatives.

If nobody has decided anything beyond the request itself, one row that records the request is enough.

> Weak: confirmed decisions and the author's own proposals in one list. If something is a proposal, put it in
> section 5 as an assumption or in section 10 as an open question until it is confirmed.

### 5. Assumptions, dependencies and constraints

Five lists that are often mixed up:

- **Assumption**: believed, not checked. Say what changes if it is false. Use an assumption when you can
  go on with a sensible default and a different answer would change details only. If a different answer would
  change the scope or the design, it is an open question (section 10), not an assumption. Never list the same
  point as both. The aura master plan heads this
  "Assumptions (change them at approval if wrong)", which tells the approver exactly what to look at.
- **Dependency**: something this work needs from outside itself: another system, another team's delivery,
  a supplier, a licence, test data. Say what it is needed for, by when, and who owns it. A dependency whose
  delivery is uncertain is also a risk (section 9); name it in both places and link them by number. Write
  "None." when the work stands alone.
- **Constraint**: a limit on this work that you cannot move (the project's standing rules go to section 19). Deadline, hardware ("everything must run on this machine: 8 cores,
  30 GB RAM, Docker, no root", agent-atlas platform plan), law, the repository's own hard rules.
- **Impact area**: a system, module or team that this work changes or affects. It is written for the people
  who own those areas, in their words, so they know to read on. The files are in section 20.
- **What does not change**: the surfaces you promise to leave alone. This is what lets other teams stop
  reading.

> Good (dependency): "DP1. The plant historian's export interface in version 4 or later, for reading the
> hourly values; needed before M2 starts; owner: the historian team."

> Weak: "Depends on other teams."

> Good (impact areas): "The report service (new endpoint), the operator dashboard (one new tile), the support
> team (a new error message they will be asked about)."

> Good (`aqaa/docs/plans/2026-10-27-web-redesign-plan.md`, "What does not change"): "The hub API and the CLI:
> the web keeps using the same endpoints … No Go change is part of this milestone."

A customer-facing plan in the corpus adds one more list worth copying when results are presented to someone
outside: rules the result must obey, such as "if the baseline wins a comparison, keep it and say so" and
"limits are shown, not hidden".

### 6. Stakeholders, roles and users

Include it when more than one team or a customer is involved, or when people use the result directly. One row
per person or group, with what they need from the work and how they hear about it. Keep roles to: decides,
builds, reviews, uses, operates, pays.

Most plans in the corpus name only "the user". That is correct for a one-person project and a gap everywhere
else: the make-or-buy plan in the corpus works only because it names who asked, who decides, by when, and who
supplies the data.

**User characteristics.** Keep the table when people use the result directly. One row per kind of user: how
they use it, on which device, where and under which conditions, how many of them and when the load peaks. The
design depends on these rows: the device decides the layout, the conditions decide what can be asked of the
user, the volumes decide the capacity targets in section 18. A volume nobody has given you is "not known
(Qn)", not a number.

> Good: "Shift operator · acknowledges alarms and reads the hourly figures · wall panel and a tablet on the
> floor · control room and plant floor, gloves, poor network on the floor · about 12 per site, three shifts,
> peak at shift change."

> Weak: "Users: all employees."

### 7. Delivery plan

One row per phase. Three rules:

1. Every phase delivers something a person can look at or run.
2. The exit gate is a yes/no check, not an activity. "Tests written" is an activity. "`make contract-check`
   green for 10 servers" is a gate.
3. Dependencies are explicit, so parallel work is visible.

> Good (`agent-atlas/docs/plans/2026-10-19-platform-plan.md`): a table per phase with the columns
> `# | Milestone | Key files | Verification`, and a first milestone that is a spike: "every open question
> above answered with a fallback named".

> Good (`aqaa/docs/plans/2026-10-27-web-redesign-plan.md`): "M21a before everything; M21b before M21c–M21f;
> M21c, M21d and M21e are independent of each other once M21b exists … The old single page stays reachable at
> `/legacy` until M21g deletes it, so every phase ships a working UI."

> Weak: phases named after activities ("Analysis", "Implementation", "Testing") with no gate.

For S plans this table has one row. The estimate column holds a range or "not estimated"; the reason goes in
the "Basis of the estimates" line under the table, not into the cell.

### 8. Effort, timeline and cost

Required for M and L. Give effort in person-days per phase, calendar dates where there are any, and who does
the work.

- Give ranges, and say what each estimate rests on: measured on similar work, compared with a named earlier
  phase, or a first guess. The make-or-buy plan labels its number "a first guess" in the text; do the same.
- If you cannot estimate, write `not estimated: <what is missing>`. Never fill the cell to make the table
  look complete.
- Machine time, model usage, licences and hardware are cost, not effort. List them separately.
- State the cut order: what is dropped first if time runs out. The rook-n-roll plan fixes this before work
  starts, which turns a later argument into a lookup. The order is the approver's decision; the author may
  write a proposal in its place if it is labelled "proposed".
- If nothing can be estimated yet, do not print a table of "not estimated" rows. Write one line that says
  what is missing, and add the question to section 10.

> Good (campaign plan, paraphrased): a table `Phase | Est. days | Notes` with a total of 8 to 10, and a note on
> the long phase: "about three times the previous hunt's wall-clock (measured growth)".

### 9. Risks

A risk row is useful when it says how you will notice and what you will do.

- **Early signal**: the first observable sign, and the phase where you look for it.
- **Mitigation**: what you do now to make it less likely.
- **Fallback**: what you do if it happens anyway.
- **Owner**: who watches for the signal. A role is enough while no person is named.

> Good (campaign plan, paraphrased): "If the old scenarios do not run byte-identically on the new surface,
> phase 0 halts and the one-block decision returns to the user with the evidence; the two-block fallback is
> never taken silently."

> Good (`aqaa/docs/plans/2026-10-27-web-redesign-plan.md`): "Fonts at build time … If a deployment builds
> offline, switch to `next/font/local` … phase 1 names the files so the switch is a one-line change."

> Weak: "Risk: delays. Mitigation: careful planning."

When a risk goes away, strike it through and add the date and the reason. When a risk turns out to rest on a
wrong premise, say so in the same place; the campaign plan above does exactly that ("RETIRED AND REPLACED …
the premise is false. The real risk it should have named is …").

### 10. Open questions

Everything not yet answered, each with an owner and a "needed by": a date, or an event such as "before M2
starts" when the plan has no dates. Write "None." when that is true; a plan with the section missing reads as
"not checked".

Separate questions that block design from questions that are logistics. The portal64 migration plan labels its
remaining questions "logistics, not design", which tells the approver they can say go.

A question **blocks approval** when its answer could change the scope, the design in Part II, or the first
phase; so does an unknown approver. A plan with such a question stays `DRAFT`. A question that only a later
phase depends on names that phase under "Blocks" and does not hold up approval.

### 11. Rollout, rollback and communication

Include it when getting the change to its users needs more than the project's normal deployment (a migration
window, a cutover, a feature switch, several systems in order), or when people must be told. Otherwise one
line on how to roll back is enough, and it goes with the risks. Describe the order of steps, who does
each, and what is checked after each. Then the way back: how, how long, and what cannot be undone.

> Good (`openpairing2/docs/plans/portal64-cutover-runbook.md`): freeze, load, repoint, decommission, watch,
> rollback, in that order, as a checklist.

Say honestly what rollback does not restore. A security patch plan in the corpus adds a "Rollback caveat"
after execution; write it before.

### 12. Functional requirements

Include it when the work delivers behaviour that a user sees. It is the place where the product owner and the
implementer agree on what "works" means, feature by feature. A purely technical change (a refactoring, a
migration with no visible effect) leaves the section out and relies on the goals and the acceptance checklist.

One block per feature, numbered FR1, FR2, …:

- **Tracker**: the link to the epic, story or ticket, so the plan and the tracker do not drift apart.
- **Covers**: the goals of section 3 the feature serves. A feature that covers no goal is out of scope or the
  goals are incomplete.
- **Description** and **user story**: who wants what and why. The "so that" clause is the part that settles
  later arguments about scope; do not leave it empty.
- **Process flow**: the steps from start to end. A numbered list is enough for a straight flow; draw a diagram
  when the flow branches.
- **Prototype**: a link to the mock-up or the UX specification. The plan does not copy screens.
- **Scenarios**: the acceptance criteria of the feature, as given, when, then. Each has an observable result.
  Include the refusals and error cases that matter, not only the path where everything works.
- **Quality requirements of this feature**: only what is specific to it. Whatever holds for the whole system
  is in section 18; security requirements are referred to by their SR number.

> Good: "FR2-S3 · Export refused without permission · Given a user without the 'export' permission, and a
> report with data · When they call the export · Then the answer is 403 with the code `exportNotAllowed`, no
> file is created, and the attempt appears in the audit log."

> Weak: "Given the system works, when the user exports, then the export is correct."

> Weak: a user story without scenarios. It says what is wanted and gives nobody a way to check it.

Scenarios are requirements, not tests: they say what must be true, and section 21 says how it is shown. Every
scenario is covered by an acceptance check or a named test there.

Requirements come from the person who asked. If a user story or a scenario is missing and you cannot derive
it from what you were given, ask; if nobody can be asked, it becomes an open question (section 10). A made-up
scenario is worse than a missing one, because it looks agreed.

### 13. Verified facts and reuse map

The facts the design rests on, each with the place you checked it. This section is what separates a plan from
a guess.

> Good (`aqaa/docs/plans/2026-11-06-review-plan.md`, "What exists today (verified)"): "`askGate` :1515 accepts
> only `continue|abort`" and "Nothing leaves the host before the last stage: the only push is the reporter's
> qa-forge call behind `approve-push`".

> Good (`agent-atlas/docs/plans/2026-10-19-platform-plan.md`): a "Gap analysis (verified in code)" table with
> the columns `Design section | Today | Missing`.

> Weak: "The auth module handles sessions." Which file, which function, checked when?

Problems you find while exploring that are outside this work belong in the non-goals (section 3) with a note
on where they are tracked. Do not fold them into the scope because they are nearby.

The reuse map lists what you take instead of build. The agent-atlas plan names the exact lines to copy
("copied from `cp_amap_pci/docker-compose.yml:32-60`"). Reuse rows save more effort than any other part of
the plan.

### 14. Architecture overview

Include it when more than one part that is deployed or owned separately (a service, an application, a
library, a database) changes or is new. One sentence that states the idea, then the two states. If you leave
the section out, that sentence opens section 15.

- **As-is**: the components and the workflow today, when an existing architecture or workflow changes. Draw
  only the part that the work touches. It is the picture a reviewer compares against; without it "what
  changes" cannot be checked. A new system has no as-is block.
- **To-be**: the components and the path of a request or of the data afterwards, the workflow in steps, and
  then three short lists: new, changed, unchanged.

Use the same names and the same layout in both diagrams, so the difference is visible at a glance.

> Good (`openpairing2/docs/plans/mcp-full-surface.md`): an ASCII diagram of the request path from the MCP
> client through the proxy to the route handlers, followed by: "Single enforcement point: the REST layer. The
> MCP `requireTier` check is only an early, clearer refusal."

That last sentence is the thesis. If you cannot write one, the design is probably several designs.

### 15. Design decisions

The decisions the author took, numbered D1, D2, … Each states why, the trade-off accepted, and what was
rejected. Reviewers argue with these blocks, so write them to be argued with.

> Good (`openpairing2/docs/plans/mcp-full-surface.md`): "Why dispatch through REST: ~95 routes write to the DB
> inline … Extracting services first would be a multi-week refactor before any coverage exists. Loopback keeps
> auth, validation, audit, auto-backup and error shape identical for UI and MCP callers."

> Good (`aura/docs/plans/2026-11-21-m1-spec-gate-plan.md`): "A dismissed fingerprint is filtered in Go from
> every later check of that spec … the model is not trusted to leave it out."

> Weak: "We will use a queue." With no reason and no alternative, a reviewer can only agree or start over.

"Deliberately not built" is for the feature everyone will ask about. Naming it with a reason saves the
review round.

### 16. Interfaces and contracts

The exact shape: paths, fields, types, status codes, error cases. Name the consumers. If others build against
it in parallel, mark it frozen and say what must be updated when it changes.

> Good (`openpairing2/docs/plans/unrated-lottery-round-one.md`, "API contract"): the endpoint, each guard with
> its status code and error code, the success payload, and the definition of "unrated" in one place.

> Good (`aqaa/docs/plans/2026-11-06-review-plan.md`): the Go types of the contract in full, so the backend and
> the web milestone can run in parallel "against the fixture; the Go types are agreed above".

### 17. Data model and migration impact

Give the schema change in full. Then answer four questions about existing data. openpairing2 requires this of
every migration and calls it the ritual:

> Good (`openpairing2/docs/plans/mcp-full-surface.md`): "1. Survives: every existing row/column untouched;
> purely additive. 2. Changes: none backfilled. 3. Locks: `CREATE TABLE` / `CREATE TYPE` take no lock on
> existing tables … 4. Rollback: `DROP TABLE "ApiToken"; …` Forward-fix preferred."

Also state who may write what. The aura M1 plan lists which tables are insert-only for the runtime login.

If the project has a rule that demands this answer, section 17 holds the answer and section 19 points to it.

### 18. Quality attributes

Keep a subsection when its trigger holds:

| Subsection | Include when |
|---|---|
| Security and privacy | a new entry point, authentication or authorisation, credentials, personal data, or untrusted input (including text given to a model); always when the product falls under a security standard |
| Performance, capacity and scalability | a stated target, a hot path, large data, constrained hardware, or a number of users, data or transactions that is expected to grow |
| Availability and reliability | an uptime expectation, a failover or recovery requirement, or an operation that must not be lost or done twice when something fails |
| Usability and accessibility | a new or changed user interface, an accessibility rule that applies, or users who work under hard conditions (section 6) |
| Observability | a new service, job or background process, or anything that can fail without a person seeing it |
| Maintainability | others will maintain or extend the result, or the work adds something that must be kept in step by hand |
| Portability | more than one platform, browser, database or deployment target must be supported, now or as a stated intention |
| Compliance, safety and licensing | regulated data, control of machinery or a process, a dependency or dataset whose licence restricts use, or contract terms |

Write requirements with numbers and with the way they are checked. If a trigger holds but nobody has set a
target, do not make one up: say that no target was given and add the question to section 10. If a reader
would expect a subsection that you leave out, keep its heading with `n/a: <reason>`.

**Security scoping.** The security subsection opens with a decision, taken or confirmed by the security
reviewer, on how far the change reaches into the product's security assessment:

| Level | Meaning |
|---|---|
| CREATE | There is no assessment yet, or the change is large enough to need a new one |
| UPDATE | The existing assessment must be revised: the change alters what it describes |
| INCREMENT | The existing assessment stands and gets an addition for this change |
| NO IMPACT | Nothing security-relevant changes |

Give the justification in one or two sentences, the reviewer and the date. Link the documents that belong to
the level: the threat model, the risk assessment, the security requirements specification, and the assessment
against a standard where one applies to the product (for industrial systems for example IEC 62443-4-2). Write
"none" for a document that does not exist; do not leave the row out. With NO IMPACT the subsection ends after
the justification, which is then the whole record. The author may propose a level; until the reviewer has
confirmed it, the reviewer cell reads "not named (Qn)" or "proposed, not yet reviewed", and the question is in
section 10.

**Applicable security requirements.** One row per requirement that this work must meet, numbered SR1, SR2, …
Each row says which features it applies to, what must be true, and which test shows it. The row is the trace
from the requirement to the evidence; a row without a test case is not finished.

> Good: "SR2 · Management functions need the 'manage' permission · FR1, FR3 · A user without the permission
> gets 403 on every management call and the function is not shown to them · `permissions.spec.ts`, case
> 'manage required'."

> Weak: "SR1 · The system is secure · all · no vulnerabilities · security test."

Other examples of requirements with a number and a check:

> Good (`aqaa/docs/plans/2026-10-27-web-redesign-plan.md`): "text × surface ≥ 4.5:1; icons, control borders …
> ≥ 3:1 … Phase 1's script checks exactly these pairs."

> Good (`aura/docs/plans/2026-11-21-m1-spec-gate-plan.md`, model input rules): "Spec text, comments and
> dismissal reasons go into the prompt as delimited data … The calls have no tools."

> Weak: "The solution must be secure and performant."

No plan in the corpus has a dedicated safety or compliance section, although some of the software controls
industrial equipment. If the trigger holds, do not skip this subsection because earlier plans did.

### 19. Project invariants

Every project has rules each change must satisfy. Read `CLAUDE.md`, `AGENTS.md` and the contribution guide and
list each rule this change could break. For each: covered and how, or excluded and why.

> Good (`openpairing2/docs/plans/unrated-lottery-round-one.md`, "Seven-types sweep"): the feature applies to
> two of seven tournament types; a table gives the reason for each of the other five.

Rules must come from a file in the repository. A rule that exists only in someone's memory, or in an agent's
memory, is added to the repository first.

### 20. Work breakdown

One block per phase, with the same numbers as section 7. Steps, key files, and a `Verify:` line. The files
tell the reviewer the blast radius; the verify line tells the implementer when to stop.

> Good (`aqaa/docs/plans/2026-11-06-review-plan.md`): a milestone table `| | Delivers | Main files |`, then
> "M24a and M24b run in parallel … then M24c → M24d → M24e → M24f."

Name the files that must not be touched as well. The campaign plans carry a "Never touched" line in each phase.

For S plans, section 7 is one row and this section holds the detail.

### 21. Test strategy and acceptance

Three parts.

- **Tests by level**, and what each level proves.
- **Acceptance checklist**: the definition of done. One row per check with a pass condition. Every goal from
  section 3 is covered by at least one row. So is every scenario of section 12 and every security requirement
  of section 18; the "Covers" column names them (G1, FR2-S3, SR2). One check may cover several.
- **End-to-end procedure**: the steps a person runs to see it work.

> Good (`aura/docs/plans/2026-11-21-m1-spec-gate-plan.md`, "Done when"): the commands that must pass, then
> what a person does in the browser or the CLI: "comment, dismiss, release, force with reason, edit a spec file
> and see `changed` and the new check".

> Good (`aqaa/docs/plans/2026-11-06-review-plan.md`, "Manual"): "`aqaa run <repo>` → prints 'Review:
> production, deps, ci — 1 checkpoint + push'; the run stops once after the fixes …"

> Weak (seen in older plans): "Run tests. Start dev server and observe logs."

A list of test commands is not acceptance. It shows that the tests pass, not that the goal is met.

### 22. Execution instructions

Include it when agents carry out the plan, or when it is not yet known who will. It holds what a fresh session needs and cannot derive from the
code: the working mode, who does what, what to read first, what only a person can do, and when to stop and
ask.

> Good (`agent-atlas/docs/plans/2026-10-19-platform-plan.md`): "Each milestone: TDD where it fits (red commit,
> green commit), `make gen-check test lint web-test` green, PROGRESS.md row + verified facts, commit."

Human-only steps deserve a list of their own: credentials, code signing, purchases, production access.
Flag the ones with a long lead time in section 9 as well.

### 23. Change history

The record of how the document changed on its way to approval: one row per change that a reader of an earlier
version must know about, with the date and who made it. The first row is the first draft. Review rounds
produce most rows ("scope reduced to two sites after review", "security level changed from INCREMENT to
UPDATE"). Typing corrections get no row; the repository's history has them.

The table stops at approval. From then on a change is an amendment (section 24), because it changes a
contract and needs someone's agreement, not only a note.

> Weak: "v0.3 · updated." What changed, and would I have to read the document again?

### 24. Amendments

After approval the plan is a contract. A change is added as a dated amendment that says what changed, why, and
who agreed. The superseded text stays, struck through, with a pointer.

> Good (`aura/docs/plans/2026-11-21-m1-spec-gate-plan.md`): "Two changes to the main plan", numbered, each
> with its reason, at the top of the sub-plan.

### 25. Outcome

Written when the work closes. It is the as-built record and the most-read part of an old plan.

> Good (`openpairing2/docs/plans/mcp-full-surface.md`, "Final state"): counts ("178 tools in 16 groups"),
> then "Deviations from the design above", each with its reason, then "Known issues outside this work (not
> fixed here)".

Go through the goals of section 3 one by one. A goal that was missed is reported as missed.

### Glossary and references

Add a glossary as soon as the plan uses an ID family (D1, R1, M21a) or a domain term a new team member would
not know. Part I must be readable with the glossary alone.

References get a number, a title and an access date. Every number taken from outside carries its reference;
every derived number shows how it was derived; every assumed number is marked as assumed.

---

## 4. Writing rules

1. **State the thing.** "The proxy returns 403 for cookie-only routes." Not "the proxy should probably handle
   these routes appropriately".
2. **Numbers have units and a source.** Measured, derived, or assumed.
3. **Facts are verified or labelled.** Anything not checked is an assumption and lives in section 5.
4. **Number what others will refer to.** G for goals, D for design decisions, R for risks, Q for questions,
   M for phases, V for acceptance checks, F for verified facts, A for assumptions and for amendments by
   context, DP for dependencies, FR for features with FR1-S1 for their scenarios, SR for security
   requirements.
5. **Part I uses the reader's words.** No file paths and no function names, except inside a quoted request.
   The IDs the plan itself defines in Part I (G, M, R, Q, A, DP) are fine; any other ID needs a glossary entry.
6. **Part II is exact.** Paths, names, types, commands.
7. **One fact, one place.** Other sections refer to it by number.
8. **Tables for parallel items, prose for reasoning.** Do not put reasoning into table cells.
9. **Bad news goes in as it is.** A missed gate, a wrong premise, a saving below the claim. The Fable plans
   say "stated plainly" and "reported as they are", and mean it.
10. **No leftovers.** No template comments, no "on approval, save to …", no empty sections.

---

## 5. Lifecycle

**Filename.** `docs/plans/YYYY-MM-DD-<topic>-plan.md`, unless the project has its own scheme. The date is the day the plan was written. Phase files
go to `docs/plans/<topic>/phase-N-<name>.md`. If a project already uses another scheme, keep the project's
scheme; consistency within a project matters more.

**Status.**

| Status | Meaning | Set by |
|---|---|---|
| `DRAFT` | being written; nobody should act on it | author |
| `FOR REVIEW` | complete; checklists run and gaps reported; no question blocks approval; waiting for the approver | author |
| `APPROVED (who, date)` | the contract; changes need an amendment | approver |
| `IN PROGRESS` | work has started | owner |
| `IMPLEMENTED (date)` | closed; section 25 is filled | owner |
| `PARKED` | not being done now; the reason is in the header | approver |
| `SUPERSEDED BY <file>` | replaced; kept for history | owner |

Change the status in the same commit as the event. An `IMPLEMENTED` plan with an empty section 25 is not
closed.

**Changes to the document.** Before approval: a row in the change history (section 23). After approval: an
amendment (section 24).

**Plan and code disagree.** After approval the code wins and the difference is recorded: small ones in
`PROGRESS.md`, ones that change scope, dates or a decision as an amendment.

**Progress.** A running log does not belong in the plan. Keep `docs/plans/PROGRESS.md` with one row per phase
(`| Phase | Status | Commit | Notes |`) and a short "Deviations" list. It doubles as the index of the folder.

**Close.** Fill section 25, set `IMPLEMENTED`, and move open follow-ups to wherever the project tracks work.

---

## 6. Review checklists

Run all three before setting `FOR REVIEW`. An item about a section that is left out with good reason does not
apply. Items that fail are reported to the approver with the plan; they do not by themselves keep it `DRAFT`. The first nine questions are the criteria of aura's spec gate
(`aura/config/criteria/default.yaml`), which decides whether a specification is ready to build.

**Ready to build (both readers)**

- [ ] It specifies something to build or change. (A runbook, a report or a comparison is another document.)
- [ ] Purpose: it says why the change is needed and what it achieves.
- [ ] Scope: two developers reading it would build the same thing.
- [ ] Behaviour: what the system does afterwards, including the error cases that matter.
- [ ] Acceptance: someone can decide without guessing whether it is done.
- [ ] Data and interfaces: every change to stored data or to an interface is named.
- [ ] Dependencies: everything needed beyond the existing system is named.
- [ ] No open question blocks the build.
- [ ] Feasible: no contradictions, nothing undefined that the build depends on.

**Project manager**

- [ ] I can say in two sentences what will exist and for whom, from section 1 alone.
- [ ] Every goal has a criterion I could check myself or have demonstrated.
- [ ] The non-goals name what my stakeholders will ask for and not get.
- [ ] Every decision of record has a source (a name or the brief) and a date; none is a proposal in disguise.
- [ ] Every phase ends in something that can be shown, with a yes/no gate.
- [ ] Estimates state their basis; nothing is a number invented to fill a cell.
- [ ] For M and L: I know the cut order if time runs out.
- [ ] Each risk has an early signal and an owner. I know which risks come back to me as decisions.
- [ ] Each open question has an owner and a date or event it is needed by.
- [ ] Each dependency says what is needed, by when, and who owns it; the uncertain ones are also risks.
- [ ] The owners of every impact area would recognise their area in the list.
- [ ] If people use the result: each kind of user has a row, and no volume is a made-up number.
- [ ] Every feature has a user story with a "so that", covers a goal, and has scenarios I could have
      demonstrated, including the refusals that matter.
- [ ] If this reaches users: I know who is told, when, and how we get back.
- [ ] Part I reads without Part II and without unexplained terms.

**Software architect**

- [ ] The facts in section 13 name where they were checked (for code: against the base commit in the header).
- [ ] Every scenario has a given, a when and a then with an observable result.
- [ ] Where an existing architecture changes, the as-is and the to-be can be compared part by part.
- [ ] I can state the design's central idea in one sentence, and the plan states it too.
- [ ] Each design decision gives its reason, its trade-off and what was rejected.
- [ ] Interfaces are exact enough to implement against; frozen ones name their consumers.
- [ ] The migration impact answers: survives, changes, locks, rollback.
- [ ] Each quality attribute that is triggered has a requirement with a number and a check.
- [ ] If the security trigger holds: the scoping level has a justification and a reviewer (or an open question
      for the reviewer), and every security requirement names the features it applies to and its test case.
- [ ] Every project rule that applies appears in section 19, covered or excluded with a reason.
- [ ] Each phase names its files (or modules, for a system that does not exist yet) and how it is verified.
- [ ] Every goal, every scenario and every security requirement maps to at least one acceptance check; the
      end-to-end procedure can be followed as written.
- [ ] Existing code is reused where it exists; nothing is built twice.
- [ ] A session that starts with only this file and the repository could execute it.

---

## 7. Notes for agents

These apply to Claude when it drafts a plan from this template, and to any other agent.

1. **Explore before writing.** Read the project's `CLAUDE.md`, `AGENTS.md`, `docs/plans/PROGRESS.md`, the
   most recent plan, and the plans that touch the same area. Then read the code the change touches. Section 13 is written from what you
   read, with locations.
2. **Ask, then record.** Put the questions that only the person can answer to the person: scope, priorities,
   dates, who approves, which option. Record each answer in section 4 with the date. Ask about owner and
   approver if you do not know them. Do not guess names. If the person cannot be asked, every such question
   goes to section 10, the affected fields read "not named (Qn)" or "not estimated", and the status stays
   `DRAFT`.
3. **Do not invent.** No estimates, dates, costs, measurements, stakeholders, user volumes, user stories or
   scenarios that you were not given and cannot derive. Write `not estimated: <what is missing>` or put the
   item in section 10. You may propose a security scoping level; you may not record it as reviewed.
4. **Separate decided from proposed.** What the person decided goes to section 4. What you chose goes to
   section 15. What you assume goes to section 5.
5. **Choose the size and say so.** Then apply the conditions for the optional sections honestly. Do not keep
   empty sections, and do not drop a section whose condition holds.
6. **Write Part I for a person who will not read Part II.**
7. **Stop at the gate.** Run the checklists in section 6. Save the plan with status `FOR REVIEW`, or `DRAFT`
   if a question that blocks approval is open. Report the gaps and wait for approval. Do not start implementation in the same turn.
8. **In Claude Code plan mode**, write the plan in this template to the plan file. After approval, the first
   execution step is to copy it to `docs/plans/` and set the status. Remove any sentence that only made sense
   in plan mode.
9. **During execution**, keep `PROGRESS.md` current after each phase, record deviations, and raise an
   amendment for anything that changes scope, dates or a decision. Do not edit approved text silently.
10. **At close**, fill section 25 from what was measured, not from what was planned.

---

## 8. Anti-patterns

Each of these was found in the surveyed plans.

| Anti-pattern | Seen as | Do instead |
|---|---|---|
| Stale status | A plan still headed "DRAFT, not yet implemented" while the feature exists in code; a plan headed "planned, not started" above its own "Outcome" section | Change the status in the same commit as the event |
| No status at all | 80 of 96 plans in one project | The header table is core |
| Plan grows into a log | One plan reached 1,919 lines with more than 20 appended status sections; one progress file reached 4,924 lines | Plan for the contract, `PROGRESS.md` for the log, section 25 for the result |
| Verification is a command list | "Run tests. Start dev server and observe logs." | An acceptance checklist tied to the goals |
| Activity phases | "Analysis, implementation, testing" | Phases that each deliver something, with a gate |
| File list instead of a plan | Sections "files to modify", "files to create" and little else; no non-goals, risks or open questions | Part I first; files go to section 20 |
| Proposals mixed with decisions | "Recommendations, not yet discussed" beside confirmed decisions | Sections 4, 5 and 15 are separate |
| No non-goals | Scope visible only through what is absent | Section 3 names them |
| ID jargon without a glossary | Paragraphs made of record numbers and gate codes | Glossary; Part I in plain words |
| No summary on a long plan | 600 to 750 lines with no overview | Section 1; split L plans |
| Plan-mode leftovers | "On approval, save to `docs/plans/…`" left in eight committed plans | Remove before review |
| Rules that live in memory | "per memory `feedback_tdd.md`" cited as the source of a project rule | Put the rule in the repository, cite the file |
| Invented precision | A single-run result quoted as the expected saving, later corrected | Ranges, basis, and the label "first guess" where it is one |
| Superseded copies beside live ones | Old milestone files next to their refinements | `SUPERSEDED BY <file>` in the header, or delete |

---

## 9. Coverage

Every aspect found in the survey, and where the template holds it.

| Aspect | Section |
|---|---|
| Status, date, owner, approver, branch, related plans | Header |
| Reviewers and review dates, links to tracker items and other documents, template version | Header |
| Deliverable stated plainly, executive summary | 1 |
| Context, problem, user request, current state | 2 |
| Goals, success metrics, business value | 3 |
| Non-goals, out of scope, deferred | 3 |
| Decisions of record, options not chosen | 4 |
| Assumptions | 5 |
| Constraints, hard rules, environment, "what does not change", "never touched" | 5 |
| Rules a presented result must obey | 5 |
| Dependencies on other systems, teams and projects | 5 |
| Impact areas | 5 |
| Stakeholders, personas, roles, intended audience, communication | 6, 11 |
| User characteristics: roles, devices, locations, volumes | 6 |
| Phases, milestones, dependencies, order, parallel work, critical path | 7 |
| Exit gates, exit criteria, "done when" per phase | 7, 20 |
| Effort, sizing, budget, timeline, deadlines, cost, cut order | 8 |
| Risks, early falsifiers, mitigations, fallbacks, retired risks | 9 |
| Open questions, open points, human-only blockers | 10, 22 |
| Rollout, release, rollback, runbook, post-rollout watch | 11 |
| Features, user stories, process flows, prototypes, tracker links | 12 |
| Acceptance criteria per feature as given, when, then | 12, 21 |
| Verified facts, provenance, gap analysis, findings from code reading | 13 |
| Reuse map, copy map, existing utilities | 13 |
| Architecture, diagrams, flow, module layout, page map | 14 |
| As-is and to-be system, each with diagram and workflow | 14 |
| Design decisions, trade-offs, alternatives, "deliberately not built" | 15 |
| API, contracts, events, pin or interface specifications, frozen interfaces | 16 |
| Data model, schema, storage, migration impact, grants | 17 |
| Security, privacy, permissions, handling of model input | 18 |
| Security scoping level, threat model, risk assessment, standard assessment | 18 |
| Security requirements traced to features, criteria and test cases | 18, 21 |
| Performance, latency, capacity, scalability | 18 |
| Availability, reliability | 18 |
| Usability, accessibility targets | 18 |
| Observability, audit, metrics, health checks | 18 |
| Maintainability, portability | 18 |
| Compliance, safety, licensing | 18 |
| Project-specific sweeps (type coverage, i18n, QA matrix, migration ritual) | 19 |
| Steps, tasks, files to create and modify, critical files | 20 |
| Test strategy, test levels, test-first rule | 21 |
| Acceptance criteria, checklist, end-to-end verification, reproduction | 21 |
| Working mode, model split, roles, reading order, resume notes | 22 |
| Document change history before approval | 23 |
| Amendments, addenda, changes to a parent plan | 24 |
| Outcome, final state, deviations, follow-ups, known issues, lessons | 25 |
| Progress log, status ledger, index of plans | `PROGRESS.md` (section 5 of this guide) |
| Glossary, references, citations | Appendix |

Not covered on purpose, because they are other documents: research and comparison notes, findings reports,
operational runbooks, release notes, and raw briefs. A plan links to them under "Related".
