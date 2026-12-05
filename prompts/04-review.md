# Prompt 04: Make the agent attack its own work

Run after each feature and before every release. Best in a fresh session, so the agent is not defending what it just wrote.

---

```
Read CLAUDE.md. You did not write this code. Your job is to find what is wrong with it.

Review [feature / files / the last N commits] for:

1. Bugs: logic errors, unhandled promises, race conditions, wrong assumptions about data.
2. Security: secrets in code, missing auth checks on API routes, user A reading user B's data, unvalidated input.
3. Money and data: rounding, currency, time zones, anything that could store wrong numbers.
4. Mobile reality: small screens, slow network, app backgrounded mid-flow, keyboard covering inputs, RTL layout.
5. Missing states: loading, empty, error, offline.
6. Analytics: is the key action tracked, with the right properties?

For each issue: file and line, what breaks, how a real user would hit it, and the fix.
Rank by severity. Do not pad the list. If something is fine, say so.
Then fix the top issues one by one, running the type check after each.
```

---

**Why it works:** agents are much better critics than they are first drafts. A separate review pass catches the security and data bugs that a "build it" prompt never looks for.
