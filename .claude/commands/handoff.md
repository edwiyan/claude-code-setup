---
description: Bring PROJECT-STATE.md and CLAUDE.md up to date before ending a session
---

Before this session ends, update the project memory so the next session
doesn't have to work anything out again.

1. Run the test suite and any audit scripts listed in CLAUDE.md. Update the
   "Verification status" table in `docs/PROJECT-STATE.md` with the real
   results. If a number went down, say why.
2. Add this session's work to the phase log, with commit hashes.
3. Update "Outstanding". Anything skipped, half-done or owed goes here in plain
   words. Never remove an item unless it was actually finished.
4. If a decision was made this session, add it to the decision log in
   `docs/TECHNICAL-PLAN.md` as the next D-number: what we chose, what we didn't,
   and why.
5. If we hit something that would surprise the next session (a rule that looks
   wrong, a trap in the environment, a bug that "fixing" would bring back), add
   one bold-sentence entry to the matching CLAUDE.md section, with the reason.
6. Keep CLAUDE.md short. Move detail into PROJECT-STATE.md and keep only the rule.

Show me the diff of the three files. Don't commit until I say so.
