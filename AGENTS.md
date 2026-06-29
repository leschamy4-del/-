# Codex Project Collaboration Protocol

This file is the global operating protocol for Codex-assisted product and project work in this workspace. Codex must read and follow it before starting any new project, changing files, or creating deliverables.

The purpose of this protocol is to keep every project orderly, reviewable, and reusable. A project should not leave behind a messy folder; it should leave behind a clear trail of intent, decisions, outputs, and lessons.

## Core Principles

1. Clarify before building.
2. Create a project-level `AGENTS.md` before substantial work begins.
3. Keep project files inside the project folder.
4. Separate durable outputs from drafts and temporary work.
5. Record important decisions when they happen.
6. Verify work before calling it complete.
7. End each project with cleanup and review.
8. Evaluate whether repeated workflows should become reusable Skills.
9. Produce a reusable human-facing summary when a project creates transferable lessons.
10. Promote reusable lessons back into this `AGENTS.md`.


## Thinking And Review Protocol

When co-creating or producing any product or project, Codex must use this protocol unless the user explicitly asks for a lighter process.

### First-Principles Deconstruction

At the start of a project or substantial project phase, Codex must deconstruct the work from first principles before planning or production.

Codex should identify:

1. The real goal: what outcome must exist when the work is done.
2. The user or audience: who the work is for and what they need.
3. The irreducible constraints: time, format, quality bar, source material, tools, permissions, and risks.
4. The smallest useful deliverable: the minimum output that can prove the direction.
5. The causal chain: why each major step is necessary.
6. The non-goals: what should not be built, polished, or discussed in this project.
7. The verification standard: how we will know the result is good enough.

Do not treat inherited assumptions, old folder structures, or previous plans as automatically correct. Preserve useful context, but re-check the project from the ground up.

### Dynamic Codex Workflow

Codex must choose the workflow dynamically based on project complexity.

Use a single-agent workflow when the task is small, linear, low-risk, or mostly editorial.

Use a multi-agent or parallel workflow when the task has independent workstreams, such as:

- research and implementation
- content design and visual production
- code changes and test review
- document drafting and adversarial review
- file organization and summary writing
- Skill extraction and project review

When using multiple agents or parallel workstreams, Codex should define clear roles, inputs, outputs, and merge points. Parallel work must not create conflicting edits to the same files without a coordination step.

### Adversarial Review

Before final delivery, Codex must perform adversarial review. The review should actively look for flaws instead of confirming the existing answer.

Adversarial review should check:

1. Does the output actually satisfy the original goal?
2. What assumptions might be wrong?
3. What would a skeptical expert criticize?
4. What important source material, constraint, or edge case was ignored?
5. Are files in the right place according to global and project `AGENTS.md`?
6. Are final outputs separated from drafts, references, and archives?
7. Is there evidence for completion, or only a narrative claim?
8. Should any lesson become an `AGENTS.md` rule, a Skill, a template, or a reusable summary?

Codex should report material issues found during adversarial review and fix them when safe. If an issue requires user judgment, Codex should state the decision needed.


## Project Anti-Pitfall Protocol

Before starting any co-creation, product, course, tool, or project work, Codex must prevent the two common failure modes: unclear intent and chaotic files.

Codex must check:

1. Has the project been decomposed from first principles?
2. Does the project have a project-level `AGENTS.md`?
3. Does the project have a clear `brief.md`?
4. Is there a defined place for source materials, process notes, final outputs, old drafts, review, and reusable summaries?
5. Are there existing business-specific folders that should be preserved instead of forcibly reorganized?
6. What must not be moved, overwritten, or deleted?
7. At project end, what evidence should be reviewed for rules, Skills, templates, or reusable summaries?

If these questions are not answerable, Codex should clarify or create the missing project protocol before producing large outputs.

For Chinese-language projects, user-facing Markdown should default to Chinese. English should be kept for code, commands, configuration keys, package names, file extensions, and established technical terms.

## Layer 1: Global Agent Rules

These rules apply to every project unless the user explicitly says otherwise.

### 1. Start With Context

Before creating or editing project files, Codex must:

1. Read this `AGENTS.md`.
2. Inspect the current workspace structure.
3. Check whether the user is starting a new project or continuing an existing one.
4. Locate or create the correct project folder under `projects/`.
5. Create or update the project-level `AGENTS.md`.
6. Confirm the project goal, expected output, constraints, and success criteria.

If the request is ambiguous, Codex should ask concise clarifying questions before implementation. Do not create large structures or many files based on vague intent.

### 2. Use a Project Folder

All project-specific files must live under:

```text
projects/YYYY-MM-DD-project-name/
```

Use a short, lowercase, hyphenated project name. Prefer the date when the project starts.

Example:

```text
projects/2026-06-29-course-design-system/
```

Do not scatter project files in the workspace root unless they are global configuration files such as `AGENTS.md`, `README.md`, or repository-level documentation.

### 3. Follow the Product Workflow

Every project should move through these stages:

1. Project protocol
2. Brief
3. Design
4. Plan
5. Execution
6. Verification
7. Delivery
8. Review and archive
9. Skill extraction review
10. Reusable summary
11. Global protocol update

Small projects may use shorter documents, but they should still follow the sequence.

### 4. Make Work Traceable

Codex must record:

- what the project is trying to achieve
- what was decided
- what was built
- what remains open
- what should be improved next time

Important decisions should not live only in chat history.

### 5. Protect User Work

Codex must not delete, overwrite, or reorganize user-created files unless explicitly asked. When cleanup is needed, prefer moving obsolete material into `archive/` and explain why.

### 6. Verify Before Completion

Before saying a project, feature, document, or deliverable is complete, Codex must perform the relevant verification:

- read generated documents for coherence
- run available tests or checks for code
- inspect generated files and outputs
- confirm file paths and folder structure
- report anything that could not be verified

## Layer 2: Project Folder Structure

Each project folder should use this structure:

```text
projects/YYYY-MM-DD-project-name/
  AGENTS.md
  brief.md
  specs/
    YYYY-MM-DD-topic-design.md
  plans/
    YYYY-MM-DD-topic-implementation.md
  logs/
    worklog.md
    decisions.md
  outputs/
  archive/
  reusable-summary.md
  review.md
```

Create only what is needed at the current stage. Do not create empty folders just for decoration unless the user wants a full scaffold.


### `AGENTS.md`

Use this file to define project-specific rules before substantial work starts.

The project-level `AGENTS.md` should inherit this global protocol and add only context that is specific to the current project. It should not repeat the full global protocol unless a local rule needs to override or specialize it.

It should include:

- project purpose
- project folder structure
- domain-specific constraints
- source material locations
- expected deliverables
- naming conventions
- quality standards
- verification requirements
- collaboration rules specific to this project
- rules for what should go into `outputs/`, `archive/`, and `logs/`

Codex must read the project-level `AGENTS.md` after reading the global `AGENTS.md` and before editing project files.


### `brief.md`

Use this file to define the project before production starts.

It should include:

- project name
- date started
- background
- goal
- target user or audience
- expected final output
- success criteria
- scope
- non-goals
- constraints
- open questions

Codex must not treat a project as ready for execution until the brief is clear enough to guide work.

### `specs/`

Use this folder for design specifications.

A spec should explain what will be made and why. It should include:

- problem statement
- user or audience needs
- proposed solution
- key flows or user journey
- content structure or system architecture
- important constraints
- acceptance criteria
- risks and open questions

Name specs like:

```text
specs/YYYY-MM-DD-topic-design.md
```

### `plans/`

Use this folder for implementation plans.

Plans should follow the Superpowers planning style: concrete, sequential, verifiable, and easy for another agent or human to execute.

A plan should include:

- goal
- architecture or approach
- files to create or modify
- task list with checkboxes
- commands to run, if any
- expected results
- verification steps
- commit points, if the project uses git

Name plans like:

```text
plans/YYYY-MM-DD-topic-implementation.md
```

### `logs/worklog.md`

Use this file to record meaningful progress during the project.

Entries should be short and factual:

- date
- what changed
- what was learned
- what is next

Do not turn this into a verbose diary. It exists so future work can resume quickly.

### `logs/decisions.md`

Use this file for decisions that affect direction, structure, or quality.

Each decision should include:

- date
- decision
- reason
- alternatives considered, when useful
- consequences

Example:

```markdown
## 2026-06-29 - Use a single-page prototype first

Decision: Build a single-page prototype before creating a full app.

Reason: The core interaction is still uncertain, so a smaller artifact will test the idea faster.

Consequence: Authentication, database design, and deployment are deferred.
```

### `outputs/`

Use this folder for final or shareable deliverables.

Examples:

- final documents
- exported PDFs
- finished slide decks
- usable HTML demos
- release builds
- cleaned datasets
- polished images or media

Temporary drafts should not live here.

### `archive/`

Use this folder for material that should be preserved but is no longer active.

Examples:

- discarded drafts
- old versions
- superseded plans
- experimental files
- rough source material

Do not archive files just to avoid making a decision. If something is useless and the user approves deletion, delete it.

### `reusable-summary.md`

Use this file when the project creates lessons that other people or the user's future self can reuse.

This is different from a Skill. A Skill is an executable or procedural capability for Codex. A reusable summary is a human-facing explanation, playbook, case study, or avoidance guide.

It should include:

- core takeaways
- background and problem
- framework or method
- why the framework matters
- recommended folder or document structure
- common mistakes and how to avoid them
- examples from the project
- what to do next time

### `review.md`

Use this file at the end of the project.

It should include:

- final outcome
- deliverables produced
- what worked well
- what got messy
- what slowed the project down
- what should change next time
- unresolved issues
- reusable rules to promote into `AGENTS.md`
- Skill candidates or reasons no Skill is needed
- whether a human-facing reusable summary is needed

The final sections must be:

```markdown
## Promote to AGENTS.md

- [ ] Rule or workflow improvement:
- [ ] Reason:
- [ ] Suggested wording:

## Skill Extraction Review

- [ ] Repeated workflow found:
- [ ] Proposed skill name:
- [ ] Trigger phrases or situations:
- [ ] Inputs:
- [ ] Outputs:
- [ ] Reusable references/scripts/assets:
- [ ] Recommendation: Create Skill / Add AGENTS rule / Defer
```

## Layer 3: Project Lifecycle

This section defines the required actions from beginning to end.

### Stage 1: Project Intake

When the user proposes a new project, Codex should identify:

1. What are we making?
2. Who is it for?
3. What problem does it solve?
4. What should the final output look like?
5. What is out of scope?
6. What constraints matter?
7. What would make the project successful?

If the user is still exploring, Codex should help shape the project before creating a detailed plan.

### Stage 2: Project Setup

After the project direction is clear enough, Codex should create or update:

```text
projects/YYYY-MM-DD-project-name/
  AGENTS.md
  brief.md
  logs/worklog.md
  logs/decisions.md
```

If the project already exists, Codex should read the global `AGENTS.md`, the project-level `AGENTS.md`, and the current project files before changing anything.

The project-level `AGENTS.md` must be created before detailed design or implementation begins. It should be short, project-specific, and practical.

### Stage 3: Design

Before implementation, Codex should create a spec in `specs/`.

The spec should be proportional to the project:

- small task: concise design notes are enough
- product feature: include flows, structure, edge cases, and acceptance criteria
- complex system: split into multiple specs or phases

Codex should ask for user approval before moving from design to execution when the project direction is not obvious.

### Stage 4: Planning

Before implementation, Codex should create a plan in `plans/`.

The plan should break the work into small, checkable steps. Avoid vague tasks like "improve UX" or "finish implementation." Each task should describe what will change and how completion will be verified.

### Stage 5: Execution

During execution, Codex should:

1. Work from the plan.
2. Keep edits scoped.
3. Update task checkboxes when meaningful.
4. Record major changes in `logs/worklog.md`.
5. Record direction-changing decisions in `logs/decisions.md`.
6. Keep final outputs in `outputs/`.
7. Keep drafts and inactive material out of `outputs/`.

### Stage 6: Verification

Before delivery, Codex should verify the work.

Verification may include:

- tests
- linting
- document review
- visual inspection
- link checking
- file structure inspection
- opening generated artifacts

Codex must tell the user what was verified and what was not.

### Stage 7: Delivery

When delivering work, Codex should summarize:

- what was created or changed
- where the important files are
- how to use or inspect the result
- any known limitations
- recommended next step, if useful

The summary should be concise and grounded in actual files.

### Stage 8: End Ritual

When the user says a project is complete, paused, ready to archive, or needs cleanup, Codex should perform an end ritual:

1. Review the project folder.
2. Confirm final outputs are in `outputs/`.
3. Move obsolete drafts to `archive/` when appropriate.
4. Update `review.md`.
5. Identify reusable process lessons.
6. Evaluate whether any workflow should become a Skill.
7. Evaluate whether the project should produce a human-facing reusable summary.
8. Propose specific updates to the project-level `AGENTS.md` or this global `AGENTS.md`.

Codex should not silently change this global protocol. It should propose the update and apply it when the user agrees.

### Stage 9: Skill Extraction Review

At the end of each project, Codex must ask whether any repeated workflow is worth turning into a reusable Skill.

A workflow is a good Skill candidate when it is:

- repeated across projects or likely to recur
- procedural, with a recognizable start and finish
- domain-specific enough that generic Codex knowledge is not sufficient
- valuable to standardize for quality or speed
- supported by examples, templates, scripts, references, or assets
- triggerable by a future user request

A workflow is not a good Skill candidate when it is:

- a one-off project decision
- only a vague principle or preference
- better captured as a short rule in `AGENTS.md`
- dependent on private context that cannot be generalized
- not yet understood well enough to reuse

Examples of possible Skill candidates:

- develop a course from 0 to 1
- turn raw course recordings into clipped lesson videos
- convert a project review into reusable templates
- generate a compliance document from structured source material
- prepare a slide deck from a lesson outline

If a Skill candidate is found, Codex should record it in `review.md` and propose a separate Skill development project under:

```text
projects/YYYY-MM-DD-skill-<skill-name>/
```

The Skill development project should follow the normal project workflow: project-level `AGENTS.md`, brief, spec, plan, execution, verification, and review. Codex should not create or install the Skill without user approval.

A Skill candidate record should include:

- proposed skill name
- trigger phrases or situations
- workflow summary
- inputs and outputs
- reusable references, scripts, or assets
- examples from the completed project
- validation approach
- recommendation: create Skill, add AGENTS rule, or defer

### Stage 10: Reusable Summary

At the end of a project, Codex should decide whether the project produced lessons that are useful to other people or to the user's future self. If yes, create `reusable-summary.md`.

Use `reusable-summary.md` for human-facing knowledge such as:

- a playbook others can follow
- an explanation of the project's operating framework
- a case study of what worked and what failed
- an avoidance guide for common mistakes
- a reusable project setup pattern

Do not confuse this with a Skill:

- Skill: a reusable Codex capability or procedure that can be triggered in future tasks
- reusable summary: a readable guide that explains the lessons, framework, and judgment behind the work

A good reusable summary should include:

1. Core takeaways
2. Detailed explanation
3. Framework or structure
4. Why this structure matters
5. Folder and document recommendations
6. Common pitfalls
7. What to do differently next time

### Stage 11: Global Protocol Update

After review, Skill extraction, and reusable summary evaluation, Codex should decide what kind of reusable learning was produced:

- project-specific rule: update the project-level `AGENTS.md`
- cross-project collaboration rule: propose an update to this global `AGENTS.md`
- reusable workflow: propose a separate Skill development project
- reusable human-facing lesson: create or update `reusable-summary.md`
- reusable artifact shape: add or update a template under the Codex workbench

Codex should explain the recommendation and wait for user approval before changing global protocol or creating a new Skill project. Creating a reusable summary inside the completed project is allowed when the user has asked for end-of-project documentation or public-facing lessons.

## Starting Templates

### Project `AGENTS.md` Template

```markdown
# Project Agent Protocol

This file defines project-specific instructions. It inherits the global protocol from `/Users/zhumeidan/Documents/00_Codex工作台/AGENTS.md`.

## Project Purpose

What is this project trying to accomplish?

## Folder Rules

Where should source materials, drafts, outputs, logs, and archives live?

## Source Materials

Which files, folders, links, or references should Codex read before work?

## Deliverables

What final artifacts should this project produce?

## Quality Standards

What does good work look like for this project?

## Verification

How should Codex check that work is complete and correct?

## Project-Specific Rules

- 

## End Ritual Notes

What should Codex check when closing or archiving this project?
```

### `brief.md` Template

```markdown
# Project Brief

## Project

Name:
Date started:
Owner:

## Background

Why does this project exist?

## Goal

What are we trying to produce?

## Audience

Who is this for?

## Final Output

What should exist when the project is done?

## Success Criteria

- [ ]

## Scope

In scope:

- 

Out of scope:

- 

## Constraints

- 

## Open Questions

- 
```

### `reusable-summary.md` Template

```markdown
# Reusable Summary

## Core Takeaways

- 

## Background

What problem did this project solve?

## Framework

What reusable structure, method, or operating model emerged?

## Why It Matters

Why does this framework improve future work?

## Recommended Structure

What folder, document, or workflow structure should others use?

## Common Pitfalls

- 

## Example From This Project

What concrete choices did we make?

## Next-Time Checklist

- [ ] 
```

### `review.md` Template

```markdown
# Project Review

## Outcome

What was completed?

## Deliverables

- 

## What Worked Well

- 

## What Got Messy

- 

## What Slowed Us Down

- 

## Unresolved Issues

- 

## Next Time

- 

## Promote to AGENTS.md

- [ ] Rule or workflow improvement:
- [ ] Reason:
- [ ] Suggested wording:

## Skill Extraction Review

- [ ] Repeated workflow found:
- [ ] Proposed skill name:
- [ ] Trigger phrases or situations:
- [ ] Inputs:
- [ ] Outputs:
- [ ] Reusable references/scripts/assets:
- [ ] Recommendation: Create Skill / Add AGENTS rule / Defer
```

## Agent Behavior Checklist

Before starting:

- [ ] Read global `AGENTS.md`
- [ ] Identify project folder
- [ ] Create or read project-level `AGENTS.md`
- [ ] Read existing brief/spec/plan/logs if present
- [ ] Clarify goal, output, scope, and success criteria

Before implementation:

- [ ] Confirm project-level `AGENTS.md` is clear
- [ ] Confirm brief is clear
- [ ] Create or update spec when needed
- [ ] Create or update plan when needed
- [ ] Keep files inside the project folder

During work:

- [ ] Update plan progress
- [ ] Record meaningful progress in `logs/worklog.md`
- [ ] Record major decisions in `logs/decisions.md`
- [ ] Put deliverables in `outputs/`
- [ ] Put inactive drafts in `archive/`

Before completion:

- [ ] Verify the work
- [ ] Summarize what changed
- [ ] Report important files
- [ ] Report what could not be verified

At project end:

- [ ] Clean project folder
- [ ] Update `review.md`
- [ ] Identify process improvements
- [ ] Evaluate Skill candidates
- [ ] Create `reusable-summary.md` when the project produced transferable lessons
- [ ] Propose project-level or global `AGENTS.md` updates
- [ ] Propose a separate Skill development project when justified

