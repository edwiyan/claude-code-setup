# CLAUDE.md — <Project name>

Read this before exploring. It's here so a new session can start working
straight away instead of working the project out again from scratch.
Detailed status is in `docs/PROJECT-STATE.md`. The reasons behind decisions
are in `docs/TECHNICAL-PLAN.md`, which has a numbered decision log (D1, D2, ...).

Be concise. Do what I ask and nothing extra. If a task is unclear, ask before
you start.

---

## What this is

<Two or three sentences: who uses it, where it runs, and why it exists.>

<The one framing that drives most of the odd decisions below. For example:
"Treat `payments` as a financial record, not app data.">

**Out of scope:** <the things people keep asking for that we said no to>.

---

## Stack (verified versions; some are newer than you may assume)

| | |
|---|---|
| PHP | **8.x.x** |
| Laravel | **xx.x** |
| Database | **MySQL / MariaDB / Postgres x.x** |
| Queue | <driver> |
| Frontend | <React / Inertia / Blade, versions> |
| Tests | **Pest x** |

---

## Commands

```bash
php artisan serve                 # API + admin
php artisan queue:work            # needed for <what>
php artisan test                  # <N> tests / <M> assertions. If this number drops, find out why
npm run build                     # type-check + build
```

<Project-specific artisan commands, one line each, saying what they do.>

---

## Architecture

<Trust zones, or the main parts of the system and who can reach each one.
Name the only public write endpoints and the order their defences run in.>

---

## Rules that look wrong until you know why

<This is the most important section. Each rule is one bold sentence,
followed by the reason and, where it happened, the bug it came from.
Link the decision: "See D12.">

**Never mass-assign `<column>`.** It's left out of `$fillable` on purpose.
Use `<Model>::<method>()`. A plain `->update()` drops it without any error,
and that has already caused <bug>.

**<Record type> can't be deleted by anyone, super admin included.** It gets
flagged instead. <Why: audit, legal, money.>

**<A cache, sync or webhook behaviour that looks like a bug but isn't>.**
<Why, and what happens if someone "fixes" it.>

---

## Deploy constraints

<What production does and doesn't allow: shell access, how migrations get
applied, how `.env` changes take effect, what a patch archive can break.
Don't add a deploy step that production can't run.>

---

## Environment traps (each of these cost real time)

**<Trap>.** <What happened, and the fix that's now in place.>

---

## Working agreement

- Work one phase at a time, and verify each one before moving on.
- Commit messages explain *why*, not what.
- Don't run `migrate:fresh` or anything destructive on the dev database without asking.
- When something is owed or skipped, say so plainly. Add it to "Outstanding" in
  `PROJECT-STATE.md` instead of letting it disappear.
- A change that can delete, hide or move data has to come with a test proving
  it can't do more than intended.
