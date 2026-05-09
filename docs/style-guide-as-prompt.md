# The style guide is the prompt

A common pattern for "make the LLM write in our voice" is to generate the text first and then run filters or rewriters on the output. The pipeline does the opposite. The full style guide lives inside the writer's system prompt. The model sees the rules before it generates a token, and most of the failure modes never appear in the output.

## What the style guide actually contains

The writing rules fall into four buckets.

**Forbidden words.** A list of corporate buzzwords and AI-tells that the model is told never to produce. Things like "leverage," "synergy," "cutting-edge," "innovative solutions," "robust," "seamless." If a sentence sounds like it could appear in a LinkedIn ad, it is wrong.

**Punctuation rules.** No em-dashes, no en-dashes, anywhere. Commas, periods, parentheses, or rewrites. Percents written with the symbol, not spelled out. Avoid colons and semicolons, default to periods and commas. These rules exist because the operator finds the LLM-typical punctuation distinctive and unwanted.

**Structural rules.** Length floor and ceiling at the letter level (~600 words). Sentence count per paragraph (5-6 sentences for paragraph one, 5-6 for paragraph two with longer word target, 5-6 for paragraph three). No three-line sentences anywhere. The greeting and the sign-off are fixed strings.

**Content rules.** Paragraph two only uses content from the selected fact bank, never the personal-anchor section. Paragraph three only uses one personal-anchor item, tied to a quote or named value from the company brief. Paragraph one introduces the candidate and the role through one storyline, not a list of facts. No claims about tools or experience that are not in the fact bank.

## Example rules in placeholder form

```
Forbidden phrases. Never use any of: "leverage," "synergy," "cutting-edge,"
"innovative solutions," "seamless," "robust." If a sentence sounds like a
LinkedIn ad, rewrite it.
```

```
No dashes. No em-dashes. No en-dashes. Use commas, periods, parentheses,
or rewrite. Dashes are an LLM tell.
```

```
Paragraph 2 structure. 5 to 6 sentences, target [WORD_RANGE] words.
Use only content from the [FACT_BANK_SELECTION] block. Do not use
PERSONAL WORK content. Connect candidate's projects to the role's
requirements through actions and outcomes, not adjective claims.
```

```
Paragraph 3 anchor. Open with one alignment to either:
  (a) a short mission or slogan from the brief, quoted verbatim in
      double quotes; or
  (b) one Named Value from the brief's COMPANY CULTURE zone, no quotes.
Pick whichever cleanly matches one [PERSONAL_ANCHOR] item's tags.
```

```
Honest claims only. Do not claim experience with any tool not listed
in [POSITIONING] or named in the [FACT_BANK_SELECTION]. If the candidate
has not used a thing, do not say they have.
```

## Why this beats post-generation filtering

Three reasons.

**The model never produces the bad output.** Post-generation filters either delete violating phrases (which leaves holes that need rewriting) or trigger a regeneration (which costs another full call and may produce a new violation). When the rule is in the system prompt, the model treats it as a constraint on the search and avoids the violating phrasing in the first place. Banned-word hits in generated drafts are near zero on the categories where the rules are mature.

**Constraints compose.** "5-6 sentences" and "no three-line sentences" and "use only content from the selection" all push the model in different directions. A filter pipeline would need separate passes for each, with reconciliation logic when they conflict. In a single prompt, the model balances them itself. The cost of an extra rule is one more line in the prompt, not one more pass.

**The rules become explainable.** When a generated letter goes wrong, the failure is almost always traceable to a rule that was missing or under-specified. The post-generation-filter approach hides the rules in code, which makes the failure mode opaque. With the rules in the prompt, a regression is fixed by editing the prompt and rerunning, and the diff is the documentation.

## What this pattern does not do

The style guide as prompt does not catch every violation. The model still occasionally slips a banned word past, especially in paragraphs three and one where the content rules are looser. A separate metrics function runs over each draft and reports banned-word hits, sentence-per-paragraph counts, and structural violations. That output is logged for the operator. It is not used to gate the draft today, but it could be wired into a regenerate-on-violation loop or a held-back review queue. The current pattern is "rules in prompt, metrics on output, human in loop." The next iteration would close the loop by feeding metrics back into a regeneration trigger.

## A note on tradeoffs

Putting a long style guide in every system prompt costs tokens. For a pipeline that runs ~100 letters per month with three or four LLM calls per letter, the token cost is small. The same approach would be expensive if the pipeline scaled to a million letters per month. At that scale, a fine-tuned model or a rule-based post-filter starts to make sense. The choice between them is a function of volume and cost, not a question of which approach is intrinsically better.
