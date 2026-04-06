# Implementation Plan — <Feature name>

## Execution Protocol for AI Agents

1. **Execute One Phase at a Time:** Complete all steps within a single phase before moving to the next.
2. **Stop and Request Review:** After completing all steps in a phase, you **must stop** and ask for a human review of the changes.
3. **Update Progress:** Before requesting a review, update the checkboxes `[ ]` to `[x]` for the completed steps in this document. State clearly what has been completed and what the next step is.
4. **Verify Each Step:** After executing a command, verify its success by checking exit codes and inspecting the file system as described in the "Verify" sections. If a step fails, stop and report the error.
5. **Handle Unexpected Errors:** If you encounter an unexpected error not covered by the plan, you **must stop**, explain the situation clearly, and ask the human for advice or approval on how to proceed.
6. **Adhere Strictly to the Plan:** Do not deviate from the commands or steps outlined below unless you encounter an unexpected error.

## Goal

- What will be delivered in this iteration?
- What does "done" mean?

## Phases

### Phase 0 — Prep

- [ ] Validate the spec is Accepted.
- [ ] Identify impacted projects/services.
- [ ] Confirm rollout constraints and environments.

### Phase 1 — Implementation

- [ ] Implement the core changes.
- [ ] Add/adjust unit tests.
- [ ] Add/adjust integration tests (if needed).
- [ ] Update docs as part of DoD.

### Phase 2 — Validation

- [ ] Run relevant build and test commands.
- [ ] Validate in feature environment (if applicable).
- [ ] Confirm acceptance criteria.

## Task breakdown

List concrete tasks in an execution order that an AI agent can follow.

- [ ] Task 1
  - [ ] Subtask
- [ ] Task 2

## Acceptance checklist

- [ ] Spec acceptance criteria met.
- [ ] Tests updated.
- [ ] Docs updated.
- [ ] Rollback plan documented (if needed).
