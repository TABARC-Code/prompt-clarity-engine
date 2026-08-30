# Prompt Clarity Engine

A Claude skill that takes a rough, vague prompt and rebuilds it into something a language model
can actually act on.

Most prompts that don't work aren't wrong, exactly — they're just written the way one human would
write to another, who fills in the missing context automatically. A model can't do that. Tell it
to "process this document" or "improve this text" and it has to guess what you meant by both
halves of the sentence. Sometimes it guesses right. Often it doesn't.

This skill diagnoses that gap and closes it, using a categorised taxonomy of instruction verbs
rather than generic advice about "being clearer."

## What it does

Give it a prompt. It will:

1. Check the wording against a list of common weak, catch-all verbs (*ingest*, *process*,
   *understand*, *improve*, *optimise*, *fix*, *continue*, *expand*, *research*) and work out what
   each one is probably standing in for.
2. Run the request against six completeness questions — what material, what operation, what to
   preserve, what to exclude, what the output should look like, and how it should be checked.
3. Rebuild the prompt in a fixed order (input action → reasoning action → transformation action →
   constraints → output form → validation), pulling precise verbs from a 200-plus-term categorised
   reference.
4. Hand back the rewritten prompt, plus a short note on what changed — nothing longer than that
   unless the original method itself is what's being asked about.

It won't pad a prompt that's already clear. A one-line factual question doesn't need six clauses
bolted on for the sake of following the template; matching output complexity to input complexity
is part of the job.

## Installation

This is a Claude skill (a `SKILL.md` file plus a bundled reference). Drop the
`prompt-clarity-engine/` folder into wherever your Claude setup reads skills from, or install the
packaged `.skill` file directly if your client supports that route.

No dependencies, no configuration, no API keys. It's pure instruction content — there's nothing to
build.

## Usage

Paste a rough prompt and ask for it to be tightened, clarified, or made "LLM-friendly." A few
phrasings that will trigger it:

- "Make this prompt more specific: *[your rough prompt]*"
- "Why isn't Claude doing what I want when I ask it to *[task]*?"
- "Turn this into something a model will actually understand: *[rough instruction]*"

You'll get the rewritten prompt back first, followed by a brief note on what was fixed. If the
original prompt was already reasonably clear, expect a light-touch response rather than an
enforced rewrite.

## What's in the folder

```
prompt-clarity-engine/
├── SKILL.md                                   — the skill itself: workflow, weak-verb table,
│                                                 instruction order, output rules
├── README.md                                  — this file
├── description.md                             — rationale and design notes
└── references/
    └── instruction-keyword-taxonomy.md        — the full 20-category verb reference,
                                                  compound patterns and prompt formula
```

`SKILL.md` stays short on purpose. The full taxonomy lives in the reference file and is only
pulled in when a specific category is needed — the workflow doesn't require reading all twenty
sections for every prompt that comes through.

## Limitations

- It works from a fixed, categorised vocabulary. Genuinely novel task types that don't map onto
  any of the twenty categories will get a best-effort treatment, not a perfect one.
- It sharpens the request that's there. It won't notice that you've asked for the wrong thing
  entirely — that's a different kind of help.
- English-language prompts only, at present. The taxonomy itself was built for UK English, though
  the verb choices translate reasonably well.

## Provenance

The verb taxonomy, the six questions, and the instruction-order progression are all drawn
directly from an internal reference document, *LLM Instruction Keywords*, condensed into a
skill-ready form.

## Author

TABARC-Code
