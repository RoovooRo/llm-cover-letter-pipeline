# Style rules (excerpt)

A representative cut of the writing rules that live inside the system prompt. The full set is longer. These are the ones that catch the most failure modes.

## Forbidden words

The model is instructed never to produce any word in this list. The list is a curated set of corporate buzzwords and AI-typical filler.

```
Forbidden words. Never use, anywhere in the letter:

  leverage, utilize, innovative, robust, cutting-edge, seamless,
  landscape, harness, foster, transformative, delve, navigate,
  synergy, intersection, prestigious, pivotal, renowned,
  furthermore, moreover, in conclusion.

If a sentence sounds like a LinkedIn ad, rewrite it.
```

## Forbidden verbs

A second list of verbs that the model uses to make weak claims sound weighty. These are banned because they almost always produce filler.

```
Forbidden verbs. Do not use any of:

  shows, demonstrates, proves, means, reflects, illustrates,
  mirrors, parallels, matches, fits, aligns, exemplifies,
  underscores, highlights, emphasizes, signals, indicates,
  evidences, embodies.

Use the action and the result instead. "I cut runtime by 40%"
beats "this demonstrates an ability to reduce runtime."
```

## Forbidden openers

The first sentence of the letter cannot start with any of these. They produce generic, interchangeable openings.

```
Never start the letter body with:

  "I am ", "As a ", "In today's ",
  "I have always admired", "Growing up I was fascinated".
```

## Forbidden phrases anywhere

Phrases the model cannot use anywhere in the letter, regardless of position.

```
Never use, in any sentence:

  "I am excited", "I am thrilled", "I am genuinely excited",
  "I look forward to hearing", "I would welcome the chance",
  "explain why I am writing".
```

## Punctuation rules

```
No em-dashes. No en-dashes. Use commas, periods, parentheses,
or rewrite. Dashes are a tell.

Percents written with the symbol, not spelled. Write "8.6%",
not "8.6 percent".

Avoid colons and semicolons. Default to periods and commas.
A colon or semicolon is fine if it is clearly the right call,
but do not reach for them.

No three-line sentences. If a sentence runs three lines on
the page, break it.
```

## Structural rules

```
Length ~600 words total.

P1: 5-6 sentences, ~130-170 words.
P2: 5-6 sentences, ~350-430 words. Longest paragraph.
P3: 5-6 sentences, ~130-170 words.

Greeting: "Dear Hiring Manager"
Sign-off: "Yours sincerely," then "[CANDIDATE_NAME]"
```

## Honesty rules

```
Honest claims only. Do not claim experience with any tool not
named in the positioning section or in the selected fact bank.
Do not invent numbers, dates, or outcomes. If the original
draft overclaims, fix it.

Specific over generic. Every claim ties to a concrete project,
number, or outcome from the fact bank, or to something specific
about the company. Generic enthusiasm is wasted space.
```

## Why these specific rules

Each rule traces to a real failure mode the operator saw in early drafts.

- Buzzwords were the most common AI tell. Stripping them after generation left holes that needed rewriting.
- Forbidden verbs caught a subtler failure: drafts that satisfied the buzzword rule but still read like a bot summarizing itself in third person.
- Forbidden openers existed because the model defaulted to "I am writing to express my interest" three times out of four.
- The dash rules exist because the operator can spot an em-dash in a draft from across the room and finds them distracting.
- The three-line-sentence rule exists because the model loves long, comma-spliced sentences with three independent clauses, and they read like LLM output even when the content is good.

## Metrics that watch the rules

A separate metrics function runs over each generated draft and reports:

- Word count and paragraph count.
- Sentences per paragraph.
- Banned word hits.
- Banned verb hits.
- Banned-opener violation (boolean).
- Banned-phrase hits.

The metrics are logged but not currently used as a regenerate trigger. The next iteration would close that loop.
