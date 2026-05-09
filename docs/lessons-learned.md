# Lessons learned

Notes from running the pipeline at ~100 applications per month over an extended period. Roughly equal mix of what worked, what did not, and what changed the way the operator thinks about LLM workflows.

## What worked

**Category routing.** Splitting the fact bank by role category was the single highest-leverage decision in the design. The writer never sees facts that do not apply to the role, and the prompts for each category can be tuned independently. When the finance category needed tighter language about analytical positioning, the change did not affect ai-tech letters at all. This kind of isolation is hard to get from a single big prompt with conditional branches.

**Structured selector output.** Asking the model for JSON instead of prose for the fact-selection step made the pipeline reliable in a way it was not before. The selector picks two facts and three bullets per fact, validates the output against a schema, retries once on failure, and only then hands off to the writer. The writer never has to interpret which facts to use. It receives a small, validated context and writes against it. The validate-and-retry loop catches almost every off-by-one or out-of-range error the selector produces.

**Voice anchor as a separate input.** A short prose sample in the operator's natural register, included alongside the brief and the facts, anchors the model's tone without telling it explicitly to "write in a casual style." Tone instructions in prose ("write professionally but warmly") are vague and the model interprets them inconsistently. A 380-word sample is concrete and the model matches its rhythm and register reliably.

**Style guide in the prompt.** Forbidden words and structural rules in the system prompt prevent the worst failure modes before generation, instead of trying to fix them after. See [style-guide-as-prompt.md](style-guide-as-prompt.md).

## What did not work

**LLMs are bad at edge-case categorization without a fallback bin.** This is the lesson the production bug taught. Forced-choice classification across N categories will always pick one of the N, even when none of them fit. The fix is structural, not prompt tuning. A "none of the above" category is not optional, it is required for any classifier in a real workflow.

**The looser the category description, the more it gets used.** When one category was described in more general terms than the others, the model defaulted to it under uncertainty. Tight, mutually exclusive descriptions are necessary. Generic catch-all language is actively harmful.

**Evaluating letter quality is harder than generating letters.** This was a surprise. Writing a draft that passes the style rules is now near-routine. Deciding whether a draft is actually good for a specific company and role still requires the operator. The model can satisfy structural rules without producing a letter that connects to the company. Post-generation evaluators have not closed this gap, and it is not clear they can without a much richer signal than the model has access to.

**Manual polish is still required.** The pipeline does not produce send-ready letters. Every draft needs a human pass. The operator's role shifted from writing to editing, which is faster, but the human did not get removed. Anyone planning a similar system should expect to keep the reviewer step indefinitely.

**Scrapers fail more than expected.** Job posting sites use heavy JavaScript, paywalls, and bot-detection. The scraper succeeds maybe two thirds of the time. The operator pasting the posting text manually is the fallback that keeps the pipeline running. Treating the scraper as best-effort and the manual paste as the contract was the right call.

## What changed the way the operator thinks

**The pipeline co-evolves with the user.** When the operator started applying for hospitality roles, the categorization broke. The fix was to add a fourth category. There is no version of "design the categories upfront and freeze them" that survives a real-world job search. The schema and the prompts have to be cheap to extend, because they will be extended.

**Prompts are code, and prompts deserve version control.** Every meaningful pipeline change in this project is a prompt change. The instructions files, the selector schemas, the writer rules. The generated letters are downstream of prompt versions. Tracking those edits in git, and writing a real commit message when they change, has been more useful than any other process discipline.

**A human-in-the-loop step is a structural feature, not a stopgap.** The operator review at the end is what makes the rest of the pipeline safe to be aggressive. Because the human is in the loop, the categorization can be loose, the writer can take risks on phrasing, and the system can ship. Removing the human would require the rest of the pipeline to be much more conservative, which would lower the quality ceiling of the letters that do get sent. The review step is not a bug to be optimized away.

**Forbidden-word lists are a poor proxy for taste.** The model does avoid banned phrases. It then finds different phrases that are equally bland. Maintaining the forbidden list is whack-a-mole. A better long-term approach is probably an evaluator LLM that reads each draft and grades it against a rubric, then asks for a regeneration if the grade is low. That is the unfinished part of this project.
