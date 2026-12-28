# Code review — procedure and report format

Read this when the task is a review, an audit or an opinion on existing code,
and whenever you report violations. It is the single report format: stack
skills (PHP, Laravel…) add what to look for, not how to report it.

## Procedure

1. Go through the code once per area: security, correctness, design, then the
   criteria of each stack skill loaded for the project.
2. **Security comes first and is always covered.** Follow external input from
   where it enters to where it is used, and check at least: injection (SQL,
   shell, HTML), authentication and authorization on every entry point, exposed
   secrets and personal data, deserialization, file uploads and paths.
3. Classify every finding with the severity scale in `SKILL.md`. When the
   severity depends on the production configuration, look it up in the
   repository first (compose files, Dockerfile, deploy scripts, example
   environment files); leave the condition open only if it is not there, and
   say so.
4. Collect all findings before reporting: a blocking one does not end the
   review.
5. Leave style to the project's formatter.

The review is done when every file in scope has been checked against every area.
Say which files or areas you did not cover.

## Report

Order findings by severity; within the same severity, security first. For each:

```markdown
### [Severity] Violated principle or rule — `file:line`
**Problem:** what is wrong, in one or two sentences.
**Impact:** what it costs in security, correctness, evolution or maintenance.
For a vulnerability: who can exploit it, and how.
**Proposed fix:** the concrete intervention, with code when it helps.
**Trade-offs:** what is lost or risked. Omit this item if there are none.
```

- The proposed fix must **reduce** overall complexity. If it adds layers,
  interfaces or indirection, justify it explicitly or do not propose it.
- State the real trade-offs: breaking public APIs, impact on existing tests,
  increased structural complexity, data migration cost.
- Report only violations of current requirements. A finding based on an
  undeclared future need is a YAGNI violation disguised as a review.
- When a secret is exposed, give its location, never its value.

Close with the blocking findings that need a decision and the three options of
`SKILL.md` (act now, defer, ignore).
