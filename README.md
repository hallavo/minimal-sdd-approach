# Spec-Driven Development — Minimal Approach

Spec-driven development means writing down what you're building and how before the AI writes any code. You invest a few minutes in a spec and plan to avoid hours of wrong-direction implementation.

This is a minimal, tool-agnostic setup: four short commands and two templates. Use it with any AI coding assistant that can read files.

---

## Setup

1. Drop the files from `commands/` into your AI tool's commands directory:
   - Claude Code: `.claude/commands/`
   - Cursor: `.cursor/commands/`
   - Or the equivalent for whatever tool you use
2. Drop the `templates/` directory into your project root. If you put it somewhere else, update the paths referenced in the commands accordingly.
3. Restart your editor or agent so it picks up the new commands.

Or just paste this into your AI agent:

```
Clone https://github.com/hallavo/minimal-sdd-approach into a temporary directory.
Copy the files from commands/ into your commands directory (.claude/commands/ for Claude Code, .cursor/commands/ for Cursor, or whatever your tool uses).
Copy the templates/ directory into the root of the current project.
Delete the cloned repo.
Then tell me to restart to load the new commands.
```

---

## When to use this

**Use it for:**
- New features or capabilities
- Significant changes to existing behavior
- Work that touches multiple files or services
- Anything where getting it wrong costs more than 30 minutes to fix

**Skip it for:**
- Bug fixes with obvious solutions
- Dependency updates
- Single-file config changes
- Documentation-only updates

---

## The workflow

### Step 1 — Describe the work

Open a new AI session and tell the AI what you're working on. Then run:

```
/init-specification
```

The AI will read the codebase and ask you numbered clarifying questions. Answer them. Be specific — the more concrete your answers, the better the spec.

### Step 2 — Generate spec and plan

After answering the questions, run:

```
/create-spec-and-plan
```

The AI generates two files in your specified directory:
- `technical-spec.md` — what you're building: scope, design decisions, data model, acceptance criteria
- `implementation-plan.md` — how to build it: phased tasks with checkboxes

**Review both files.** Ask for corrections and improvements until you're satisfied. Then commit them.

### Step 3 — Orient a fresh context

Start a **new AI session** (new chat/context). Point it at the spec and plan, then run:

```
/init-implementation
```

The AI reads the spec and plan and summarizes its understanding. This is a sanity check — if it misunderstands something, clarify before any code is written.

### Step 4 — Implement phase by phase

Run:

```
/implement-next
```

The AI implements the first incomplete phase, then stops and asks for your approval. Review the changes, commit, then run `/implement-next` again for the next phase. Repeat until all phases are complete.

---

## What the templates contain

**`templates/technical-spec.template.md`** — 14 sections covering: purpose and scope, non-goals, current state, proposed solution, architecture, data model, APIs and contracts, integrations, security and privacy, observability, migration and rollout, testing strategy, risks and mitigations, and acceptance criteria. Plus an optional business requirements preamble.

The AI fills in the sections that apply and skips the rest. A simple feature might only use 5-6 sections.

**`templates/implementation-plan.template.md`** — Three phases (Prep, Implementation, Validation) with checkboxes, plus an Execution Protocol that tells the AI to execute one phase at a time and stop for review.

---

## Tips

- **Be specific in your answers.** "Keep it simple" is less useful than "use a database index, not a full-text search engine."
- **Review the spec before the plan.** If the spec is wrong, the plan will be wrong too.
- **Commit between phases.** Each phase checkpoint is a natural commit point. Clean git history is a side effect.
- **The fresh context matters.** Starting a new session for implementation keeps the AI focused on the spec, not on the brainstorming conversation.
- **Update the spec if the plan changes.** The spec and plan should stay in sync.
