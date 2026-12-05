# Ship Kit

How I go from idea to a live product, solo, with AI coding agents.

Everyone talks about AI. Few people show the actual process. This is mine: the files, prompts and checklists I use to ship mobile apps, web products and stores on my own, next to a full-time product job.

It is not a list of tools. It is a loop.

## The loop

```
1. One-pager      Decide what you are building and what you are not.
2. Memory file    Give the agent a brain that survives every session.
3. Scaffold       Stand up the whole skeleton in one sitting.
4. Feature loop   Plan, build, test. One thin slice at a time.
5. Ship           Run the checklists. Release. Measure.
```

Steps 1 and 2 take an evening. They decide whether steps 3 to 5 take two weeks or two months.

## What is in here

| Folder | What it is | When to use it |
| --- | --- | --- |
| `CLAUDE.md.template` | The memory file the agent reads at the start of every session | Day 1, before any code |
| `prompts/01-one-pager.md` | Turns a messy idea into a scoped one-page spec | Before you open the editor |
| `prompts/02-scaffold.md` | Stands up the project skeleton end to end | Day 1 |
| `prompts/03-feature.md` | The plan, build, test loop for every feature | Every feature |
| `prompts/04-review.md` | Makes the agent attack its own work | After every feature, before every release |
| `prompts/05-launch.md` | Store listing, copy, analytics and release notes | Launch week |
| `checklists/before-you-build.md` | Five questions to answer before writing code | Before the one-pager |
| `checklists/pre-launch.md` | Everything I check before real users touch it | Every release |
| `checklists/app-store.md` | What gets iOS apps rejected and how to avoid it | Before submitting |
| `stacks/mobile-app.md` | My mobile stack and why | Choosing a stack |
| `stacks/web-product.md` | My web stack and why | Choosing a stack |
| `templates/analytics-events.md` | A starter event plan so you can see where users drop | Before launch |

## How to use it

1. Copy `CLAUDE.md.template` into your project root as `CLAUDE.md`. Fill in the blanks.
2. Run `prompts/01-one-pager.md` in a chat. Paste the result into `CLAUDE.md`.
3. Open your coding agent in the project folder. Run `prompts/02-scaffold.md`.
4. For each feature, run `prompts/03-feature.md`, then `prompts/04-review.md`.
5. Before release, go through `checklists/pre-launch.md`.

The prompts work with any capable coding agent. I use Claude Code.

## Five rules that matter more than any tool

1. **The spec is the product.** The agent builds exactly what you describe, including your vague parts. Vague in, vague out.
2. **Thin slices.** One screen or one endpoint per loop. Big asks produce big messes that are hard to review.
3. **Plan before code.** Ask for the plan first. Fixing a plan costs a sentence. Fixing code costs an afternoon.
4. **You own judgment, it owns typing.** Scope, taste, trade-offs and saying no are still your job.
5. **Test like a stranger.** On a phone, on mobile data, logged out, from the app your users actually come from.

## License

MIT. Use it, fork it, improve it.
