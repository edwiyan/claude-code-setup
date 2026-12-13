# claude-code-setup

The Claude Code setup I reuse across my Laravel projects.

I use Claude Code every day. What I've learned is that the AI is only as good
as the context it starts with. Without it, every new session works the
project out again, "simplifies" things that were done on purpose, and brings
back bugs we already fixed. This repo is how I stop that.

## What's here

| File | What it's for |
|---|---|
| [`CLAUDE.template.md`](CLAUDE.template.md) | The CLAUDE.md template I start every project with |
| [`examples/laravel-kiosk-CLAUDE.md`](examples/laravel-kiosk-CLAUDE.md) | A shortened, real one from a Laravel 13 system in production |
| [`.claude/commands/kickoff.md`](.claude/commands/kickoff.md) | `/kickoff`: starts a new project. Research, questions, plan, small tasks |
| [`.claude/commands/deploy-note.md`](.claude/commands/deploy-note.md) | `/deploy-note`: writes a release runbook from the diff |
| [`.claude/commands/handoff.md`](.claude/commands/handoff.md) | `/handoff`: updates project state and CLAUDE.md before a session ends |

## The ideas behind it

**Research before planning, plan before code.** Every project starts with
`/kickoff`. The AI plays back the business process in its own words, then
researches existing systems, especially their flaws from real user complaints,
and how we'd do better. It suggests features with reasons and asks me the
decisions that are mine to make. Only then does it write a plan.

**Small tasks, so context never gets lost.** The plan is split into numbered
tasks that each fit in one session and say how to verify them. Anything a later
task needs is written into PLAN.md, CLAUDE.md or PROJECT-STATE.md. Nothing
depends on the AI remembering a conversation.

**Three documents, each with one job.** `CLAUDE.md` is quick orientation and
rules. `PROJECT-STATE.md` holds what's done, what's verified and what's
still owed. `TECHNICAL-PLAN.md` holds the reasons, as a numbered decision log.
CLAUDE.md points to the other two instead of repeating them.

**"Rules that look wrong until you know why."** This is the section that does
the most work. Every rule says why it exists and, where there was one, the bug
behind it. An AI will happily remove a check that looks redundant. It's much
less likely to once the file says "this shipped once and crashed the page."

**Verified versions and real test counts.** The stack table lists the versions
actually installed, because the model's defaults are often a version or two
behind. Test counts are recorded so that a drop gets noticed.

**Code that can remove data has to prove it can't do more than intended.**
On one project, a sync hid most of a live org chart. Its own tests
passed. The fix wasn't a better heuristic. I removed the capability and added
a test asserting that no run can even propose a removal. That's now a rule in
the template.

**Deploys are written down before they happen.** Each release gets a runbook:
what ships, whether it can be rolled back, the order that keeps production
up, and how to check it worked.

## Using it

```bash
# in a new project
cp CLAUDE.template.md <project>/CLAUDE.md
mkdir -p <project>/.claude/commands
cp .claude/commands/*.md <project>/.claude/commands/
```

Or put the commands in `~/.claude/commands/` so every project has them.
