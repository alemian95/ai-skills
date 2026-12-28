---
name: planning
description: Turn a spec or a request into a confirmed technical plan of small, verifiable, committable steps, then hand each step to the right developer agent. Use before any non-trivial implementation or refactoring that has no confirmed plan yet, when a spec is ready to be built, or when the user asks for a plan, a technical design or how to split the work ("plan this", "how would you build it?", "break this into steps"). Not for deciding what to build (use brainstorming), nor for reviews and trivial changes.
---

# Planning

From *what* to *how*: a plan the user confirms before any code is written, precise enough that an agent who has not seen the conversation can carry out one step of it.

**Trivial changes skip the plan.** A change is trivial when it is one coherent edit with an obvious solution, no choice for the user to make, and nothing irreversible. Everything else gets a plan, as short as the work allows: two steps are a valid plan.

## 1. Understand

Read-only: no file changes until the plan is confirmed.

- List the requirements from the spec or the request: atomic, each functional, non-functional or a constraint.
- Read the code the change touches: its callers, tests, conventions, and existing patterns to reuse. Load the architecture skill of the project's stack, if there is one: it decides where things go.
- Check what is already in production: data, public APIs, jobs in the queue, configuration.
- Separate facts you can look up (look them up) from decisions that belong to the user (ask).

Done when every requirement is either mapped to the code it affects or listed as an open question. Ask the questions that change the plan now, in one batch, each with your recommendation; the others go in the plan.

## 2. Design

Choose the simplest approach that meets the requirements. When there is a real alternative, give 2–3 options with their trade-offs and recommend one. Point out the weak spots of the request itself, including decisions the user already made.

## 3. Write the plan

Present it in the conversation:

```markdown
## Plan: <title>

**Goal:** what is true when the work is done.
**Approach:** the choice and why; discarded alternatives and why.
**Out of scope:** what this plan leaves out on purpose.

### Step 1 — <outcome>
- **Change:** what changes and in which files or modules
- **Requirements:** the ones it covers
- **Check:** the tests to write and the command that proves the step works
- **Depends on:** earlier steps, if any

### Risks and deploy
Security, irreversible or destructive operations, compatibility with the
version running in production, manual steps at deploy (environment variables,
migrations, queues, cache). Omit what does not apply.

### Open questions
```

Rules for the steps:

- **One step, one coherent change** that can be tested and committed alone and leaves the project working.
- **Tests belong to the step** that introduces the behavior, not to a final "add tests" step.
- **The riskiest assumption comes first**, so that a wrong plan fails early.
- **Schema and contract changes stay compatible** with the code in production: add, migrate, and remove in a later release.
- Describe outcomes and boundaries, not code: signatures only when other steps depend on them.

Done when every requirement is covered by a step or explicitly out of scope, and every step has a check.

## 4. Confirm

Stop and ask the user to confirm. Changes to the plan are discussed and the updated plan is confirmed again. Offer to save it to a file only if the work will outlive the session; act only on a yes.

If the plan settles an architectural choice that is expensive to reverse, propose recording it as an ADR (skill `adr-writer`).

## 5. Execute

Once confirmed, carry out one step at a time, in order.

**Delegate** each step to the most specific developer agent available for the project's stack: a framework agent before a language agent, a language agent before the generic `developer`. If no agent is available, do the step yourself with the `clean-code` skill and the stack's skills. When you delegate, leave the coding skills to the agent: loading them here too only fills this conversation.

Pass the agent, which does not see the conversation:

- the step, complete, marked as **confirmed by the user**, and the goal of the plan;
- the requirements it covers and the decisions taken, with their reasons;
- the files to look at, and what the earlier steps already changed;
- what is out of scope.

**After each step**, read the diff and the check result yourself before moving on, then report in a few lines. When the agent returns a question, bring it to the user and resume the agent with the answer.

**Go back to the user** when a step shows that the plan is wrong, needs a decision the plan does not cover, or requires a destructive or irreversible action: update the plan and have the change confirmed.

Commit only if the user asks: each step is a natural commit.

The work is done when every step passed its check and every requirement is met. Close with what was built, what was left out, and the manual steps at deploy.
