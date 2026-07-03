# ask-yourself

A Claude Code skill that runs an end-of-task self-audit. At the end of any lengthy or multi-step task, Claude answers four hard questions about the work it just delivered — as a blunt third-party reviewer, with no filler, no hedging, and no excuses.

## The four questions

1. **What are you least confident about right now?**
2. **What's the biggest thing the user is missing about the situation? What don't they realize?**
3. **Did the explanation cover everything the user must be told, at a level they can absorb?**
4. **Is the outcome polished enough to compete with professional work in the industry? Could it ship right away?**

The goal: surface what a satisfied-sounding completion summary hides — unverified assumptions, silently-made trade-offs, explanations pitched at the wrong level, and mediocre output dressed as finished work.

## Install

In Claude Code:

```
/plugin marketplace add sttsspjy/ask-yourself-skill
/plugin install ask-yourself@ask-yourself-marketplace
```

Restart or `/reload-plugins`, and the skill is active.

### Manual install (no plugin system)

Copy `skills/ask-yourself/` into your personal skills directory:

```
~/.claude/skills/ask-yourself/SKILL.md
```

## Usage

- **Automatic** — Claude invokes it by itself at the end of substantial multi-step tasks.
- **Manual** — type `/ask-yourself`, or say "self-review" / "audit your own work".

Output is a fixed `## Self-audit` block with one concrete answer per question. Trivial one-step answers are deliberately skipped — forced self-critique on small tasks is noise.

## Example output

```
## Self-audit

**1. Least confident:** The migration script was only tested against the staging schema; the production DB has two legacy columns the script never saw.
**2. What the user is missing:** The refactor silently changed retry behavior from 3 attempts to 1 — acceptable for the stated use case, but a behavior change nobody asked for.
**3. Explanation coverage & pitch:** The retry-behavior change was never surfaced in the summary — the user should have been told. The rest assumed familiarity with idempotency keys; that section may need re-explaining.
**4. Ship-ready vs. professional work?** Comparable to a mid-level engineer's PR, but not shippable yet: a specialist would have added a rollback path, and this lacks one.

Push on any of these — e.g. "explain point 1 further" or "fix what point 4 raised."
```

Each answer is a thread you can pull — ask Claude to expand on a point or fix what it raised.

## License

MIT
