# 0006. Planning skill as the step before delegation

Date: 2026-12-28

## Status

Accepted

## Context

[ADR 0004](0004-code-work-delegated-to-subagents-with-preloaded-skills.md) delegates code work to subagents, which stop when a non-trivial implementation comes without a confirmed plan step. No skill produces that plan: `brainstorming` ends at the specification, before any technical design. In practice the plan depends on the user's own CLAUDE.md, which [ADR 0001](0001-mechanically-checkable-safety-rules-enforced-by-guardrails.md) rules out as a requirement.

Nothing tells the main conversation to delegate either. The coding skills and the agents are triggered by the same requests, so the rules can be loaded in the main conversation and again in the subagent, losing the benefit ADR 0004 aims for.

Instructing only the agents on which skill to use does not solve this: an agent's instructions apply after it has been called, not to the conversation that has to call it.

## Decision

We will make planning a skill of `engineering`, `planning`, which runs in the main conversation between `brainstorming` and the developer agents. It turns a specification or a request into small, verifiable, committable steps and waits for the user's confirmation before any code is written. Trivial changes skip it.

Once the plan is confirmed, the main conversation delegates one step at a time to the most specific developer agent available (framework, then language, then the generic `developer`) and checks the result before the next step. It leaves the coding skills to the agent. `planning` describes this order without naming the agents of other plugins, so that `engineering` does not depend on them.

An agent called for a non-trivial implementation without a confirmed step returns a proposed plan instead of only stopping.

The plan stays in the conversation and is saved to a file only if the user agrees.

## Consequences

The path from idea to code is complete within the plugins: specification, plan, confirmation, delegated steps.

Every non-trivial implementation needs a confirmation from the user before code is written, and each delegated step costs a round trip between agent and main conversation.

A new stack agent needs no change in `engineering`: it is chosen from its description, which must state its stack clearly.

Skipping the plan depends on the model's judgement of what is trivial, and planning and delegation still depend on skill activation: no hook enforces them.

A plan that is not saved to a file is lost with the conversation.
