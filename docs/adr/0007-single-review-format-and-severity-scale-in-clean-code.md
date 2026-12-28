# 0007. Single review format and severity scale in clean-code

Date: 2026-12-28

## Status

Accepted

## Context

`clean-code`, `modern-php` and `laravel-architecture` each define how to report a review: a severity scale with a report template, an order of areas, and a list of fields per finding. `laravel-developer` preloads all three ([ADR 0004](0004-code-work-delegated-to-subagents-with-preloaded-skills.md)) and nothing says which one applies.

The severity scale of `clean-code` never mentions security, so it does not say that an SQL injection is blocking. The subagent protocol stops at a blocking violation without distinguishing reviews, where all findings are needed.

The report format sits in the body of `clean-code`, so it is loaded even when the task is writing code. Two alternatives were considered:

- leaving it there costs no work but keeps that load;
- separate skills for reviews and for the subagent protocol give a clean split, but add skills that compete for activation and more preloading.

## Decision

We will keep one review procedure, one report format and one severity scale, all in `clean-code`. The procedure and the format are a reference read only for reviews; the scale stays in the body of the skill, because it is also needed while writing code.

Stack skills state only what to look for in their stack and point to `clean-code` for how to report it.

Security is the first area of every review and is always covered. An exploitable vulnerability is blocking; missing hardening with no known way to exploit it is significant. A missing limit on a costly operation is significant, and blocking when anyone who can sign up can run up unlimited cost. A malfunction in normal use (an operation that fails, lost data, a wrong result) is blocking.

A review collects all findings before reporting. Stopping at a blocking violation applies only while implementing.

## Consequences

Reviews have the same shape and the same severities in every stack, and a change to the format is made in one place.

Writing code no longer loads the report format; a review has one more file to read, and depends on the model opening it.

`modern-php` and `laravel-architecture` no longer describe a report on their own: their reviews need `clean-code`, which their plugins already declare as a dependency through `engineering`.

A new stack skill must add only its own criteria and must not redefine the format or the scale.

Covering security in every review makes reviews longer, even when the request is only about design.
