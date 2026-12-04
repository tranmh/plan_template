# Plan template

A template for project plans and specifications, with a guide for filling it. One document serves two readers:
the project manager reads Part I, the software architect reads Part II.

| File | What it is |
|---|---|
| [`PLAN-TEMPLATE.md`](PLAN-TEMPLATE.md) | The template. Copy it for each new plan |
| [`PHASE-TEMPLATE.md`](PHASE-TEMPLATE.md) | The file for one phase of a large plan |
| [`GUIDE.md`](GUIDE.md) | How to fill each section, with good and weak examples, size rules, review checklists |
| [`examples/mcp-full-surface.md`](examples/mcp-full-surface.md) | A real plan from openpairing2, rewritten into the template |
| [`skill/write-plan/`](skill/write-plan/SKILL.md) | A Claude Code skill that makes Claude write plans in this template |

## Use it by hand

1. Copy `PLAN-TEMPLATE.md` to `docs/plans/YYYY-MM-DD-<topic>-plan.md` in your project.
2. Choose the size (S, M or L; `GUIDE.md` section 2) and fill the sections that apply.
3. Run the checklists in `GUIDE.md` section 6, then set the status to `FOR REVIEW`.

## Use it with Claude Code

Install the skill once, for all projects:

```bash
ln -s ~/work/specification_template/skill/write-plan ~/.claude/skills/write-plan
```

Then, in any project, ask for a plan ("write a plan for …") or type `/write-plan`. Claude reads the project,
asks you the decisions, writes the plan to `docs/plans/`, and stops for your review.

The skill folder links to the template and the guide in this folder, so an edit here takes effect in the next
session.

## The structure in short

- **Header:** status, date, owner, approver, reviewers, size, base commit, links, template version.
- **Part I, Management:** summary · context and problem · goals and non-goals · decisions of record ·
  assumptions, dependencies and constraints · stakeholders and users · delivery plan · effort, timeline and
  cost · risks · open questions · rollout and rollback.
- **Part II, Technical:** functional requirements (user stories and scenarios) · verified facts and reuse ·
  architecture, as-is and to-be · design decisions · interfaces · data model and migration impact · quality
  attributes with security scoping · project invariants · work breakdown · tests and acceptance · execution
  instructions.
- **Part III, Record:** change history · amendments · outcome.

Thirteen of the 25 sections are core. The others carry a condition and are left out when it does not hold.
The template is at version 2.0; a plan records the version it was made from in its header.

## Adapt it to a project

- Keep the project's own filename scheme if it has one.
- Put the project's standing rules (for example "state the migration impact", "cover all tournament types")
  in the project's `CLAUDE.md`. Section 19 of the template picks them up from there.
- If a project needs a section in every plan, add it to that project's copy of the template, not here.

## Where it comes from

The template is derived from the plans Fable wrote in the projects under `~/work` (about 80 of roughly 460
plan files surveyed in November 2026). It keeps what those plans do well and adds what a project manager or
architect needs and the plans rarely had: a metadata header, goals with criteria, named non-goals, owners,
effort and dates, and a fixed place for the outcome. `GUIDE.md` section 9 maps every aspect found in the
survey to a section.

Version 2.0 adds the parts of a requirements specification as used for industrial software: functional
requirements with user stories and given/when/then scenarios, user characteristics, dependencies and impact
areas, a security scoping with traceable security requirements, more quality attributes, and a change
history.
