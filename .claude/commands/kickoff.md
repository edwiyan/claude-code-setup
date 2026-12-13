---
description: Start a new project. Research, ask, plan, then split into small tasks
argument-hint: "<what we're building, or paste the brief>"
---

We're starting a new project: $ARGUMENTS

Don't write any code yet. Work through these steps in order, and stop where I say to.

## 1. Play back the business process

In plain words, describe the flow as you understand it, step by step,
from the user's point of view. End with: "Tell me if any step doesn't match
what you meant."

## 2. Research before planning

Use subagents in parallel if you can. Cite sources.

- **Existing systems.** Find 3–5 products or open-source projects that do the
  same job. For each one: what it does well, and its **flaws**. Look at reviews,
  GitHub issues, forum complaints and app-store reviews, not just its marketing.
- **How we do better.** For each flaw that matters, say how our system will
  avoid it.
- **Features worth adding.** List features that would help these users,
  marked **must-have / nice-to-have / skip**, with one line of reasoning each.
  Don't add one just because a competitor has it.
- **Rules and risks.** Any laws, compliance needs, security issues or data
  privacy concerns for this domain.

## 3. Ask clarifying questions

List the decisions only I can make: scope, users, hosting, integrations, and
which features to keep. **Stop here and wait for my answers.**

## 4. Write PLAN.md

After I answer:
- Architecture and tech stack, with a short reason for each choice.
- Data model.
- What's in scope and what isn't, stated plainly.
- Phases, each of which ends in something I can run and check.

## 5. Split it into small, manageable tasks

Break every phase into tasks small enough that **one task fits easily in one
session without losing context**:
- Each task touches only a few files and has one clear outcome.
- Each task says how to verify it (a test, a command, or a screen to check).
- Tasks are numbered and ordered so each builds on what's already working.
- No task depends on remembering a conversation. Anything a later task needs
  goes into PLAN.md, CLAUDE.md or PROJECT-STATE.md.

Then create `CLAUDE.md` from the template and `docs/PROJECT-STATE.md` with
every task listed as "not started". **Stop and wait for my go-ahead before
task 1.**
