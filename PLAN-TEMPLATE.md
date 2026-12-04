<!--
PLAN TEMPLATE, version 2.0. How to fill it: GUIDE.md. A filled example: examples/mcp-full-surface.md.
For a size-L plan this file is the umbrella; each phase gets a file from PHASE-TEMPLATE.md.

Markers on each heading:
  [core]    every plan has this section
  [if ...]  include the section when the condition holds; otherwise delete it,
            or keep the heading with one line "n/a: <reason>" when a reader would look for it

Delete all HTML comments and all markers before you ask for review.
Save as docs/plans/YYYY-MM-DD-<topic>-plan.md, or in the project's own naming scheme if it has one.
-->

# <Title: what is delivered, in the reader's words>

| | |
|---|---|
| **Status** | DRAFT <!-- DRAFT · FOR REVIEW · APPROVED (who, date) · IN PROGRESS · IMPLEMENTED (date) · PARKED · SUPERSEDED BY <file> --> |
| **Date** | YYYY-MM-DD (last change: YYYY-MM-DD) |
| **Owner** | <who answers for the plan; if unknown: "not named (Q1)" and ask in section 10> |
| **Approver** | <who says go> |
| **Reviewers** | <role: name, reviewed YYYY-MM-DD; "none"> <!-- whoever must look at it before approval: typically the security reviewer when the security trigger of section 18 holds, the architect, the UX lead --> |
| **Size** | S / M / L <!-- GUIDE.md section 2 --> |
| **Base** | branch `<name>` at `<commit>` <!-- the code state the facts below were verified against; new system: "none: new system" --> |
| **Links** | <"none"> <!-- what this plan belongs to or rests on: parent plan, sub-plans, ADRs, epic or ticket, feature request, UX/UI specification, technical documentation, risk register --> |
| **Template version** | 2.0 <!-- the version of the template this document was made from, not a version of the document --> |

---

# Part I: Management

<!-- Reader: project manager, product owner, customer contact. Target: two pages (size L: up to four).
     No code paths (a quoted request may contain them). The IDs this plan defines (G, M, R, Q, A)
     are fine; other IDs need a glossary entry. -->

## 1. Summary [core]

<!-- Two to five sentences. What exists when this is done, for whom, and what it costs in time (or "not estimated").
     Write it last. A reader who stops here knows what was approved. -->

## 2. Context and problem [core]

<!-- Why this work, why now. The current state in facts. Who asked, in their words if you have them.
     What happens if nothing is done. -->

## 3. Goals and non-goals [core]

**Goals**

| # | Goal | Success criterion (measurable or checkable) |
|---|---|---|
| G1 | | |

**Non-goals**

<!-- What a reasonable reader might expect and will not get, each with the reason
     or the place where it is tracked. -->

- 

## 4. Decisions of record [core]

<!-- Decisions taken by a person with authority. They are final for this plan: reopen one only
     through an amendment (section 24). Technical decisions the author took go to section 15.
     "Not chosen": the option that was discussed and lost; "–" if none was discussed.
     "By": a name, or "brief, <date received>" when the decision comes from a written request. -->

| # | Question | Decision | Not chosen | By, date |
|---|---|---|---|---|
| 1 | | | | |

## 5. Assumptions, dependencies and constraints [core]

**Assumptions** <!-- believed true, not verified; say what changes if one is false -->

| # | Assumption | If false |
|---|---|---|
| A1 | | |

**Dependencies** <!-- what this work needs from outside itself: another system, team, project, supplier or delivery. "None." if there are none -->

| # | Depends on | For what, and by when | Owner |
|---|---|---|---|
| DP1 | | | |

**Constraints** <!-- fixed limits on this work: deadline, budget, platform, law. Standing rules of the repository go to section 19 -->

- 

**Impact areas** <!-- systems, modules and teams this work changes or affects, in the reader's words; the files are in section 20 -->

- 

**What does not change** <!-- systems, interfaces and files this work will not touch -->

- 

## 6. Stakeholders, roles and users [if more than one team, or a customer, is involved, or people use the result directly]

| Who | Role in this work | Needs from it | Informed how |
|---|---|---|---|
| | decides / builds / reviews / uses / operates / pays | | |

**User characteristics** <!-- keep when people use the result directly; one row per kind of user -->

| User role | How they use it | Device | Location or conditions | Volume and peak times |
|---|---|---|---|---|
| | | | | |

## 7. Delivery plan [core]

<!-- One row per phase or milestone. Each ends in something a person can look at.
     The exit gate is a check with a yes/no answer, not an activity. -->

| # | Phase | Delivers | Depends on | Estimate | Exit gate |
|---|---|---|---|---|---|
| M1 | | | | | |

Order and parallel work: <!-- which phases can run side by side; the critical path -->

Basis of the estimates: <!-- measured, compared with <earlier work>, or guess; or "not estimated: <what is missing>" -->

## 8. Effort, timeline and cost [if size M or L]

| Phase | Effort (person-days) | Start | End | Who |
|---|---|---|---|---|
| | | | | |
| **Total** | | | | |

<!-- State the basis of every estimate (measured, compared with <earlier work>, guess).
     An unknown is written as "not estimated: <what is missing>", never as a number.
     If nothing can be estimated yet, replace the table by that one line. -->

- **Fixed dates:** 
- **Cost beyond effort:** <!-- licences, hardware, cloud, model usage, external suppliers -->
- **If time runs out, cut in this order:** <!-- the approver's decision; an author's proposal is allowed if labelled "proposed" -->

## 9. Risks [core]

| # | Risk | Early signal | Mitigation | Fallback | Owner |
|---|---|---|---|---|---|
| R1 | | | | | |

<!-- Early signal: what you will see first if the risk is coming true, and in which phase.
     Owner: a person, or a role when no person is named yet.
     A risk that has gone is struck through with the date and reason, not deleted. -->

## 10. Open questions [core]

<!-- Questions that are not answered yet. Write "None." if there are none.
     "Needed by" is a date or an event ("before M2 starts").
     "Blocks": "approval" if the answer could change scope, the design or the first phase;
     otherwise the phase it blocks. -->

| # | Question | Owner | Needed by | Blocks |
|---|---|---|---|---|
| Q1 | | | | |

## 11. Rollout, rollback and communication [if rollout needs more than the normal deployment, or people must be told]

- **Rollout steps:** <!-- order, who does each, what is checked after each -->
- **Rollback:** <!-- how, how long it takes, what cannot be undone -->
- **Who is told, when, by whom:** <!-- users, operators, support, customer -->
- **Watch after rollout:** <!-- what, for how long, who -->

---

# Part II: Technical

<!-- Reader: software architect and whoever implements. Be exact: paths, names, numbers.
     Section 12 is also read, and usually written, by the product owner. -->

## 12. Functional requirements [if the work delivers behaviour that a user sees]

<!-- One block per feature. A feature is something a user can do afterwards that they could not do before.
     Every scenario has all three of given, when and then, and a result that can be observed.
     Requirements that only the person who asked can state are asked for, not made up (section 10). -->

### FR1. <feature name>

- **Tracker:** <!-- link to the epic, story or ticket; "none" -->
- **Covers:** <!-- the goals of section 3 this feature serves: G1, G2 -->
- **Description:** <!-- what the feature is for and how it behaves -->
- **User story:** As a <user role>, I want to <action>, so that <benefit>.
- **Process flow:** <!-- the steps from start to end, as a diagram (ASCII or mermaid) or a numbered list -->
- **Prototype:** <!-- link to the mock-up or UX specification; "none" -->

| # | Scenario | Given (precondition) | When (action) | Then (expected result) | Notes |
|---|---|---|---|---|---|
| FR1-S1 | | | | | |

- **Quality requirements of this feature:** <!-- only what is specific to it (a response time, a role restriction);
     everything that holds for the whole system goes to section 18. Refer to security requirements by SR number. -->

## 13. Verified facts and reuse map [core]

<!-- What the design rests on, each fact with where it was checked. Mark anything not checked
     as an assumption and move it to section 5. -->

| # | Fact | Verified at (`file:line`, command, document) |
|---|---|---|
| F1 | | |

**Reuse** <!-- existing code, patterns and tools this work uses instead of building new -->

| Existing | Where | Used for |
|---|---|---|
| | | |

## 14. Architecture overview [if more than one separately deployed or owned part changes or is new]

<!-- One sentence that states the idea. Then the two states. -->

**As-is** <!-- keep when an existing architecture or workflow changes; delete for a new system.
     One diagram of the components today, and the workflow today in steps. -->

**To-be** <!-- one diagram (ASCII or mermaid) of the components and the path of a request or of the data,
     and the workflow afterwards in steps. Then what is new, what changes, what stays. -->

## 15. Design decisions [core]

<!-- If section 14 is left out, start here with one sentence that states the idea of the design.
     Then one block per decision. Numbered, so reviews and amendments can refer to them. -->

### D1. <decision in one line>

- **Why:** 
- **Trade-off accepted:** 
- **Alternatives rejected:** <!-- each with its reason -->
- **Deliberately not built:** <!-- if any -->

## 16. Interfaces and contracts [if an interface changes or is new]

<!-- APIs, events, file formats, CLI, configuration. For each: the exact shape, error cases,
     who consumes it, and whether it is frozen ("do not change without updating <consumer>"). -->

## 17. Data model and migration impact [if stored data changes or is new]

<!-- Schema changes in full. Then the impact on existing data: -->

1. **Survives:** 
2. **Changes:** 
3. **Locks:** <!-- which, for how long -->
4. **Rollback:** 

## 18. Quality attributes [each subsection if triggered]

<!-- Keep a subsection when its trigger holds (GUIDE.md section 3.18). Delete the others.
     A requirement has a number or a condition, and the way it is checked. -->

### Security and privacy

**Scoping**

| | |
|---|---|
| **Level** | CREATE / UPDATE / INCREMENT / NO IMPACT <!-- CREATE: a new security assessment is needed; UPDATE: the existing one must be revised; INCREMENT: it stands and gets an addition; NO IMPACT: nothing security-relevant changes --> |
| **Justification** | <why this level> |
| **Security reviewer** | <name, date; "not named (Qn)"> |
| **Threat model** | <link; "none"> |
| **Risk assessment** | <link; "none"> |
| **Security requirements specification** | <link; "none"> |
| **Standard assessment** | <link; "none"> <!-- when a security standard applies to the product, e.g. IEC 62443-4-2 --> |

<!-- If the level is NO IMPACT, the subsection ends here: the justification is the record. -->

**Applicable security requirements**

| # | Requirement | Applies to | Acceptance criterion | Test case |
|---|---|---|---|---|
| SR1 | <!-- from the security requirements specification, or stated here --> | <!-- FR numbers, or "all" --> | | <!-- link or test name --> |

### Performance, capacity and scalability
### Availability and reliability
### Usability and accessibility
### Observability
### Maintainability
### Portability
### Compliance, safety and licensing

## 19. Project invariants [if the project defines any]

<!-- The checks the project's own rules demand of every change (CLAUDE.md, AGENTS.md,
     contribution guide). One row per rule: covered, or excluded with the reason.
     If another section answers the rule (e.g. migration impact in section 17), point to it. -->

| Rule (source) | Applies | How covered, or why excluded |
|---|---|---|
| | | |

## 20. Work breakdown [core]

<!-- One block per phase of section 7, same numbers.
     Size L: replace the blocks by a table of the phase files (phase, file, status). -->

### M1. <phase name>

- **Steps:** 
- **Key files:** <!-- create / modify / do not touch -->
- **Verify:** <!-- the command or the observation that shows the phase is done -->

## 21. Test strategy and acceptance [core]

**Tests** <!-- by level: unit, integration, end to end, manual; what each level proves -->

**Acceptance checklist** <!-- the definition of done; every goal of section 3 appears here, and so does every
     scenario of section 12 and every security requirement of section 18, by its number -->

| # | Check | Pass condition | Covers |
|---|---|---|---|
| V1 | | | G1 |

**End-to-end procedure** <!-- the ordered steps a person runs to see it work, with expected results -->

1. 

## 22. Execution instructions [if agents execute the plan, or it is not yet known who does]

- **Working mode:** <!-- worktree or branch, commit rhythm, test-first or not, review points -->
- **Who does what:** <!-- people, models, parallel lanes -->
- **Reading order for a fresh session:** 
- **Human-only steps:** <!-- credentials, signing, purchases, production access -->
- **Stop and ask when:** 

---

# Part III: Record

<!-- Parts I and II are not rewritten silently. Before approval a change gets a row in section 23;
     after approval a change is an amendment (section 24). -->

## 23. Change history [core]

<!-- One row per change to the document that a reader of an earlier version must know about, from the
     first draft to approval. Typing corrections do not get a row. After approval, use section 24. -->

| Date | Change | By |
|---|---|---|
| YYYY-MM-DD | First draft | |

<!-- Until there is something to record, delete sections 24 and 25 and leave the line below. -->

Nothing recorded yet.

## 24. Amendments [when the plan changes after approval]

<!-- ### A1 (YYYY-MM-DD): <what changed and why; who agreed>
     Mark the superseded text above with ~~strikethrough~~ and "see A1". -->

## 25. Outcome [at close]

- **Final state:** <!-- what exists now; counts and measurements -->
- **Goals:** <!-- each goal of section 3: met, partly, not met, with evidence -->
- **Deviations from the plan:** 
- **Not done, and where it is tracked:** 
- **Known issues found on the way, outside this work:** 

---

## Glossary [if the plan uses terms or ID families a new reader does not know]

| Term | Meaning |
|---|---|
| | |

## References [if external sources are cited]

1. 
