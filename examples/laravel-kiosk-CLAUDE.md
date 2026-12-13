# Example: a filled-in CLAUDE.md (excerpt)

This is a shortened version of the CLAUDE.md for a Laravel 13 + React kiosk
I built and run in production for a government office. Names, domains and
the details of the access controls have been removed. The full file is about
380 lines.

---

## What this is

A touchscreen kiosk in an office lobby, with a Filament admin console behind it.
It exists for a legal reason: a client feedback survey whose results are filed
in an annual compliance report. **Treat `feedback_submissions` as a compliance
record, not app data.** That framing drives most of the odd decisions below.

## Stack (verified versions)

PHP 8.4 · Laravel 13 · Filament 5 · React 19 · Vite 8 · Tailwind v4 · MariaDB 10.4 · Pest 4

```bash
php artisan test     # 281 tests / 838 assertions
npm run audit        # touch targets + legibility, 27 combinations, fails on any defect
npm run contrast     # WCAG AA on every text run
```

## Architecture: two trust zones

**Zone A, the public kiosk.** No authentication at all, because a lobby
terminal can't log in. Every endpoint is read-only except one.

**Zone B, the admin console.** Authenticated, network-restricted, and MFA is
required for super admins. The kiosk browser can never reach it.

`POST /api/v1/feedback` is the **only public write**. Its defences run
cheapest first: throttle → origin/device guard → FormRequest → controller.

## Rules that look wrong until you know why

**CORS is not the access control.** It's a browser hint that any scripted
client ignores. The real check is server-side middleware. Don't "simplify"
by relying on CORS.

**Feedback can't be deleted by anyone, super admin included.** The policy
always returns `false`. Suspected abuse is *flagged*: it's left out of the
statistics but the record stays. A satisfaction score that can be deleted
can't be audited.

**Never mass-assign `status`, `reference_code`, `reviewed_by` or the hash
columns.** Use `FeedbackSubmission::applyReview()`. A plain `->update()` drops
them without any error, and *that has already caused a bug where the admin
action reported success and changed nothing.*

**No raw client IP is ever stored.** Only `hash_hmac('sha256', $ip, APP_KEY)`.
A bare hash of an IPv4 address can be brute-forced in seconds. The pepper is
what stops it identifying anyone.

**The org-chart sync only adds and corrects. It can't remove or move anyone,
and that's because the capability was deleted, not because it's turned off.**
The first production run hid most of the chart: the sync took
"not found on the page" to mean "this person has left." Now no code path
unpublishes anyone, and a test asserts that no run can even *propose* a removal.

**The memoranda sync is incremental, and an empty result is not a failure.**
The watermark only moves forward on success, and every run is logged.
It once sat dead for four days looking exactly like a quiet hour.

**A cache is only cleared if the payload that embeds it is cleared too.**
Clearing the settings cache alone left the bootstrap response serving old
flags from its own copy.

**Never cache a partly resolved API Resource.** `->resolve()` only flattens
the outer collection. Nested resources come back from the cache as
`__PHP_Incomplete_Class`. Use `json_decode($resource->toJson(), true)`.
This shipped once and crashed a page.

## Deploy constraints

**Production has no shell.** Anything a deploy needs has to work from the file
manager, phpMyAdmin, the admin console or a one-off cron job. That's why
issuing a device key is a Filament action as well as an artisan command.

**A patch archive that carries part of a directory can delete the rest of it.**
That removed a middleware class, and nobody noticed for eight days because
nothing resolved it. Ship whole directories for anything resolved by name
(middleware, providers, policies).

## Environment traps

**Tests run against MariaDB, not SQLite.** SQLite doesn't enforce enums,
so it would have accepted a column-width bug that shipped.

**Playwright's default timeout is 30 seconds.** A diagnostic loop probing an
element after navigation stalled runs for minutes and made a working feature
look broken. The scripts set `page.setDefaultTimeout(5000)`.
