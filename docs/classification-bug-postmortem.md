# Postmortem: kitchen jobs classified as AI

## Summary

On a single day, the classifier sorted roughly fourteen restaurant and kitchen-staff job postings into the AI category. The pipeline then ran the full research, selector, and writer stages on each one, producing fourteen cover letters that pitched an analyst with finance and business analytics degrees for kitchen and front-of-house roles. The letters were detected during the human review step before any were sent. Zero went out. The root cause was a missing category, not a broken prompt. The fix added a fourth category (`temp`) and changed how out-of-domain roles flow through the pipeline.

## Impact

- About fourteen letter generations consumed for unusable output. Wasted tokens, wasted scrape calls, wasted research-stage web searches.
- Roughly forty minutes of operator time spent diagnosing why letters about restaurant work were filled with claims about analytics projects and Python.
- No external impact. Nothing was sent. The human-in-the-loop review step caught every misclassified letter.

The cost was real but bounded. The reason it was bounded is the manual review step, not anything the pipeline did on its own. If the pipeline had been wired to auto-send, this would have been a much worse incident.

## Timeline

All times are local, single day.

- Morning. The operator queues a batch of postings from a job board. Mix includes the usual analytical roles plus, for the first time, a set of hospitality and restaurant postings sourced through a different feed.
- Mid-morning. The pipeline runs in the background. Letters start landing in the review queue.
- Around noon. The operator opens the first letter and notices the role is "Kitchen Assistant" but the letter discusses a Python analysis project. Confusion. Initial assumption: a single bad classification.
- Early afternoon. The operator opens the next several letters. Same pattern. Hospitality role, analytics-flavored letter. Counts the misclassifications: roughly fourteen out of the morning batch, all of them hospitality, all routed as AI.
- Afternoon. Diagnosis: the classifier had three valid bins (finance, data, ai-tech) and no bin for "this role does not fit any of those." The hospitality postings did not match finance or data on surface keywords, and the ai-tech category description happened to be the loosest, so the model defaulted there. The word "AI" in unrelated contexts in the postings (one mentioned an automated POS system, another mentioned scheduling software) reinforced the mismatch.
- Late afternoon. Fix shipped: a fourth `temp` category, plus a CV-only application path that skips the letter pipeline entirely.

## Root cause analysis

Three things lined up.

**No fallback bin.** The classifier had only three categories, all of which matched a specific analytical positioning. Anything outside those three had nowhere to go. The model is trained to pick from the options it is given, so it picked. That is a prompt-design failure, not a model failure.

**The ai-tech category description was the most general.** Because "AI" is a broad word, the description of the ai-tech category mentioned product, technology, and analytical work loosely. When the classifier was uncertain, it leaned on the looser description. The other two categories had tighter language and were more likely to reject borderline roles.

**Surface keywords misled the model.** Hospitality postings sometimes contain the word "AI" in unrelated ways. Self-checkout systems, scheduling software, AI-driven menus. The classifier picked up on these as signal when they were noise.

The combination meant a mismatched job got to the writer instead of getting kicked out at stage 2.

## Fix applied

A fourth category was added: `temp`. Roles that do not fit the analytical positioning (hospitality, retail, manual labor, anything where the existing fact bank cannot support the letter) get sorted into `temp`. The pipeline treats `temp` differently from the three letter categories. Specifically, `temp` applications are CV-only. The pipeline logs the application, stores the URL and metadata, and skips the research, selector, and writer stages entirely. The operator then submits a CV without a generated cover letter, or writes one by hand if the role is worth the effort.

The classifier prompt was also updated. The category descriptions are now mutually exclusive in their language, and `temp` is described explicitly as the bin for any role outside the analytical track. The model now has a place to put roles that do not belong in the letter pipeline at all.

The validator that gates the writer was tightened. If the category is `temp`, the writer is structurally not callable. This prevents the same bug from regressing if the classifier misroutes again.

## Lessons

- A classifier without a fallback bin is a forced-choice classifier. The model will always pick one of the options given to it, even when none of them fit. If the operator does not want a forced choice, the prompt must include "none of the above" as an explicit option.
- Category descriptions need to be tight. The most general description wins on edge cases, which means the model will overuse it. Every category needs language that is specific enough to reject roles that do not actually belong.
- The pipeline co-evolves with the operator's job search. The temp category was added the day the operator started applying for hospitality roles. The system did not predict this. It was added retroactively. Anyone building a pipeline like this should plan for the categories to grow over time and design the schema so adding one is cheap.

## Prevention

The current pipeline relies on the human review step to catch misclassifications. That worked here because the operator opens every letter before sending. It would not work if the pipeline ran unattended.

The next layer of prevention, not yet implemented, is a confidence threshold on the classifier output. The classifier would emit a category and a confidence score. Below a threshold, the application would route to a held-back review queue where a human confirms the category before research runs. This would catch the next ambiguous batch (whatever it turns out to be) without spending the rest of the pipeline's tokens on a doomed letter.

A second prevention layer is a small evaluator step after the writer. It would compare the generated letter against the role title and flag any letter whose claims do not match the role. If a letter for a kitchen job mentions Python and analytics, the evaluator would refuse to surface it for review and instead flag it as a likely classification error. This is cheap to add and would have caught the entire fourteen-letter batch before the operator's lunch.
