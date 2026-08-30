# Description

## Why this exists

I kept running into the same problem across other skills in this library: a request would go in
sounding perfectly clear to me, and come back having solved a slightly different problem than the
one I meant. Nine times out of ten, tracing it back, the cause was a verb doing too much work —
"process this," "improve that" — carrying an intent I hadn't actually written down anywhere.

There's a reference document I'd already put together cataloguing instruction verbs by function —
twenty categories, from plain reading through to output modifiers — along with a six-question
completeness check and a fixed ordering for how the pieces should be assembled. That document was
useful to read. It wasn't useful to *use*, in the moment, mid-prompt. This skill is that document
turned into something that runs.

## Design decisions

**Router-light, not router-heavy.** Most skills in this library route through sub-skills or a
staged pipeline. This one doesn't need to — it's a single, bounded transformation (rough prompt
in, clarified prompt out), so it's a single `SKILL.md` plus one reference file. Adding pipeline
machinery here would be solving a problem this skill doesn't have.

**The taxonomy lives outside `SKILL.md`, deliberately.** The full verb reference runs to twenty
categories and would push the main file well past a comfortable working size if it were inlined.
Keeping it in `references/instruction-keyword-taxonomy.md` means the skill only pulls in the
categories actually relevant to whichever prompt it's rewriting, rather than loading the whole
thing every time.

**The weak-verb table lives in `SKILL.md`, not the reference file.** Those nine verbs are the
entry point for almost every job this skill does, so they need to be visible without a file read
on the critical path. The reference file's section 20 names the same verbs and points straight
back to that table rather than repeating it — one copy, not two.

**Output is bounded to two things.** The rewritten prompt, and a short note on what changed. Early
drafting considered a fuller diagnostic report — every weak spot, every category consulted, a
running commentary — and it was cut. The taxonomy is a tool for building the answer, not part of
the answer itself; showing the working by default would turn a quick rewrite into an essay nobody
asked for.

## Known trade-offs

A fixed, categorised vocabulary is precise but not infinitely elastic. A request that doesn't map
cleanly onto any of the twenty categories will still get handled — the six questions and the
instruction-order progression are general enough to cover most cases — but the verb suggestions
will be looser than for a request that sits squarely inside one category.

There's also a judgement call built into Step 4 of the workflow (handling genuine ambiguity):
where to draw the line between "ask one targeted question" and "make a reasonable assumption and
proceed." That line is deliberately left to judgement rather than a hard rule, because a fixed
threshold would either interrogate people over trivial gaps or silently guess through important
ones, and neither failure mode is better than the other.

## Maintenance notes

If the source taxonomy document is ever revised — new categories added, verbs reclassified — the
change belongs in `references/instruction-keyword-taxonomy.md` first. Only promote a verb or
category into the `SKILL.md` weak-verb table if it turns out to be one of the handful that shows
up on nearly every job; that table is meant to stay short.

## Future direction

Nothing committed yet. If real use turns up categories of prompt this doesn't handle well, the
right fix is very likely a new row in the weak-verb table or a refinement to the six questions,
not a restructure — the shape of the skill (diagnose, reconstruct, present) has no obvious reason
to change.

## Author

TABARC-Code
