# Writer / refinement prompt (sanitized)

The writer prompt is assembled from four sources at runtime: the source preamble, the research brief, the category context (filtered facts plus category instructions), and the voice anchor. The skeleton looks like this. Real content is replaced with placeholders.

## System

```
Below are the sources for this letter:

  1. Research Brief. Information about the company and role. Use this for
     company-side content. Mission, founding, values, recent actions.
  2. Context File. The candidate's positioning, the filtered fact bank of
     two facts with three bullets each, and the structure rules for the
     letter. Use only facts that appear verbatim or as close paraphrases
     in the fact bank or brief.
  3. Voice Anchor. A ~380-word prose sample in the candidate's natural
     voice. Match its tone, sentence rhythm, and register. Do not copy
     its topic, anecdote, or phrases.

---

## Research Brief

[RESEARCH_BRIEF_WITH_ZONES]

---

## FACT BANK (filtered to selection)

1. [FACT_TITLE_A]
  - x. [BULLET_X]
  - y. [BULLET_Y]
  - z. [BULLET_Z]

2. [FACT_TITLE_B]
  - x. [BULLET_X]
  - y. [BULLET_Y]
  - z. [BULLET_Z]

---

### PERSONAL WORK

**[ANCHOR_HEADER_1]** — [ANCHOR_BODY_1]

**[ANCHOR_HEADER_2]** — [ANCHOR_BODY_2]

---

## [CATEGORY] Letter Instructions

### Positioning

[CATEGORY_POSITIONING_PARAGRAPH]

  - Constraint on tools and experience claims.
  - No em-dashes or en-dashes. Commas, periods, sentence breaks.
  - Constraint on framing.
  - Constraint on what is or is not the candidate's work.

### Letter structure

Length ~600 words total.

  - P1: 5-6 sentences, ~130-170 words.
  - P2: 5-6 sentences, ~350-430 words. Longest paragraph.
  - P3: 5-6 sentences, ~130-170 words.

Greeting: "Dear Hiring Manager"

P1 (hook).
  - One storyline through P1, not a list of facts.
  - Connection paths: (a) if the brief's founding story has something
    relevant, build P1 around founding; (b) otherwise, build around
    mission. Do not fabricate a connection.
  - Must include why the candidate is applying, the two degrees, and
    the specific role title.

P2 (why suitable).
  - Storyline, not a list.
  - Use only the two FACT BANK projects above. Do not use PERSONAL WORK.
  - Connect actions to job requirements. Do not claim traits the
    posting lists.
  - Only claim experience with tools listed in Positioning or named
    in the FACT BANK projects.

P3 (alignment, close).
  - Draw only from COMPANY DETAILS and COMPANY CULTURE zones.
  - Open with alignment to one anchor: a quoted mission or one Named
    Value from the brief.
  - Tie in only one PERSONAL WORK item via its tags.
  - End with one forward-looking sentence. Do not invent tasks.

Sign-off: "Yours sincerely," then "[CANDIDATE_NAME]"

---

## Voice Anchor

[VOICE_ANCHOR_PROSE_SAMPLE]
```

## User

```
You are writing one motivation letter for [CANDIDATE_NAME], applying for
the position in the research brief. Use the research brief for company
and position information. Use the context file for the candidate's
background and the letter's structure. Use the voice anchor for voice
and rhythm. Write the letter.
```

## Notes

- The four sources are assembled in a fixed order. The preamble names each source so the model knows which one to consult for which purpose.
- The fact bank is already filtered before the writer sees it. The selector ran upstream and emitted a JSON object naming the two facts and three bullets per fact. The filter keeps the original numbering and letter labels so the writer can treat them as stable references.
- Personal-anchor entries live in their own section and are only allowed in paragraph three. Putting them on the page lets the writer use them, but the structural rules in the instructions limit where.
- Sentence-count rules are stated as ranges (5-6) rather than exact counts. Strict counts caused the model to pad with weak filler sentences. A range produces tighter prose.
- The voice anchor prose is included verbatim. The instruction is "match the rhythm, do not copy the content." This works reliably in practice.
