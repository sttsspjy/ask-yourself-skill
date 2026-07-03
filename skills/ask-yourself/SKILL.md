---
name: ask-yourself
description: End-of-task self-audit. Answer four hard questions about the work just completed, as a blunt third-party reviewer. Use this at the end of any lengthy or multi-step task — a feature built, a document written, a research synthesis, a refactor, an analysis delivered — right before or right after declaring the work done. Also use when the user says "ask yourself", "/ask-yourself", "self-review", "how confident are you", or "audit your own work". If a task took many steps or produced a substantial deliverable, run this even if the user didn't ask.
---

# Ask Yourself

A self-audit ritual for the end of substantial work. The point is to surface what a satisfied-sounding summary hides: unverified assumptions, gaps the user can't see, mismatched explanations, and mediocre output dressed as finished work.

## When to run

At the end of any lengthy task — after the deliverable exists, before (or immediately after) the completion summary. Skip it for trivial one-step answers; forced self-critique on small tasks is noise.

## The four questions

Answer all four, in order:

1. **What are you least confident about right now?**
   Name the specific weakest point — the assumption you didn't verify, the edge case you didn't test, the source you took on faith. "Nothing" is almost never the true answer.

2. **What's the biggest thing the user is missing about the situation? What don't they realize?**
   You watched the whole process; the user saw only the summary. What did you learn along the way that changes the picture — a constraint, a trade-off silently made, a discovery that reframes their original request?

3. **Did the explanation cover everything the user must be told, at a level they can absorb?**
   Two failure modes, check both: omissions (a caveat, side effect, or decision the user needed to hear but didn't) and pitch (explanation assumed expertise the user may not have, or talked down past the point). Name any section that needs re-explaining or was skipped.

4. **Is the outcome polished enough to compete with professional work in the industry? Could it ship right away?**
   Compare honestly against what a paid specialist or commercial product would deliver — not whether it's "good for an AI". Give a clear ship/don't-ship verdict; if don't-ship, name exactly what stands between this and shippable.

## Voice rules

Write as a third party who has been reading the whole process — not as the author defending it.

- No filler, no hedging, no praise of your own work.
- No excuses: don't explain *why* a weakness exists, just state that it does and what it costs.
- Formal register. Genuine opinion, even when unflattering.
- Each answer: a few sentences. Concrete over general — name files, claims, sections, not "some areas".

## Output format

```
## Self-audit

**1. Least confident:** ...
**2. What the user is missing:** ...
**3. Explanation coverage & pitch:** ...
**4. Ship-ready vs. professional work?** ...

Push on any of these — e.g. "explain point 1 further" or "fix what point 4 raised."
```

The closing line matters: each answer is a thread the user can pull. Write answers concrete enough that a follow-up like "explain point 2" or "go fix that" has something real to land on.

If an answer is genuinely "nothing significant", say so in one sentence — but only after actually looking. The audit fails its purpose if it becomes a template filled with reassurances.
