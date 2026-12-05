# Prompt 03: The feature loop

Use for every feature. One thin slice at a time: one screen, one flow, or one endpoint.

---

```
Read CLAUDE.md. We are building: [feature name]

What it does: [2 to 3 sentences]
Acceptance criteria:
- [ ] [observable outcome 1]
- [ ] [observable outcome 2]
- [ ] [edge case: empty state / error / slow network]
Design reference: [screenshot, link, or description]

Step 1. Plan only. List:
- files you will create or change
- API changes and database changes
- states this screen needs (loading, empty, error, success)
- anything ambiguous in my description
Do not write code yet.

Step 2. After I approve, build it.
- Match existing patterns in the codebase.
- Handle loading, empty and error states.
- Add the analytics event(s) for the key action.
- Arabic and English text, RTL-safe layout.

Step 3. Verify.
- Run the type check and any tests. Fix what fails.
- Tell me exactly how to test it by hand, step by step.
- Note anything you were unsure about.
```

---

**Why it works:** the plan step catches misunderstandings while they are cheap. The verify step stops you from discovering bugs three features later, when they are tangled with everything else.

**My rule:** if the plan touches more than 5 files, the slice is too big. Split it.
