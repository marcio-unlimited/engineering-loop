# Spec: <feature name>

Status: draft | approved | implemented
Author: <name/agent> | Date: <date>

## Problem

<One paragraph: what is broken or missing, for whom, and why it matters now.>

## Acceptance criteria (verifiable)

Each criterion must be mechanically checkable — a test, a command, an observable behavior.

- [ ] <e.g. "POST /users with a duplicate email returns 409 with code EMAIL_TAKEN">
- [ ] <e.g. "`npm test -- users` passes, including the new conflict cases">

## Non-goals

<What this feature explicitly does not do. This is where scope creep goes to die.>

## Constraints

<Performance budgets, compatibility requirements, denylisted paths, dependencies that may not be added.>

---

## Plan (gate 2 — fill after spec approval)

<Slices, order, risks, existing code each slice touches.>

## Tasks (gate 3 — fill after plan approval)

<Bounded tasks with done-conditions. These get copied into .loop/STATE.md under `Next`.>

- [ ] <task> — done when: <checkable condition>
