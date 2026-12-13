---
description: Write a deploy runbook for the changes since the last release
argument-hint: "[short-release-name]"
---

Write `docs/DEPLOY-<today's date>-$ARGUMENTS.md` for the changes since the last
release tag or the last DEPLOY note (check `git log` and `git diff`).

Start with a table:

| | |
|---|---|
| Archives | which files or archives ship |
| Schema | migrations, in order, or **None** |
| Data | any one-off SQL, and whether it runs before or after the upload |
| Downtime | expected downtime |
| Reversible | how to roll back, precisely |
| Needs a shell | yes/no. If yes, give a way to do it without one |

Then:

1. **What's in it.** Numbered, in plain language. Say what each change does to
   real users, not which files changed.
2. **What this deliberately doesn't do**, and the trade-off we accepted.
3. **Steps in the order that keeps production up.** Explain why the order
   matters wherever the obvious order would break something (for example,
   switching on a gate before the device it protects has been approved).
4. **How to check it worked.** Concrete checks a person can do in a browser
   or in SQL, with the expected result.
5. **Rollback.**

Rules:
- Read every migration and queued job in the diff. Flag anything that deletes,
  hides or moves data, or that re-runs a payment or webhook side effect.
- If a patch archive only carries part of a directory, say "merge, do not replace".
- Don't invent test counts. Run the suite and report the real numbers.
