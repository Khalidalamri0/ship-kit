# Prompt 01: Idea to one-pager

Use in a normal chat, before you open your editor. Paste your messy idea at the bottom.

---

```
You are a senior product manager. I will give you a raw product idea.
Turn it into a one-page spec I can hand to a coding agent.

Rules:
- Be specific. No buzzwords. If something is unclear, ask me up to 5 questions first, then write the spec.
- Cut scope hard. v1 should be buildable by one person in 2 to 3 weeks.
- Every feature must map to the core job. If it does not, move it to "Later".

Output exactly these sections:

1. One-sentence description
2. Target user (one specific person, with context)
3. The core job (the one action they come back for)
4. Who pays, how, and how much (even if it is "nobody yet")
5. v1 features (max 5), each with a one-line acceptance criterion
6. Screens / pages list, in the order a new user sees them
7. Data model (entities and key fields)
8. Integrations needed (auth, payments, analytics, third-party APIs)
9. Not in v1 (explicit list)
10. Success metric for the first 30 days (one number)
11. Biggest risk and how v1 tests it

My idea:
[paste here]
```

---

**Why it works:** sections 4, 9 and 11 force the decisions people skip. The agent will happily build anything; this is where you decide what is worth building.
