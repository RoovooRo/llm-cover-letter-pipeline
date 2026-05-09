# Architecture

The pipeline is four stages with a human-in-the-loop step at the end. Each stage has one job and a narrow contract with the next.

## Stage 1: Ingest

**Input.** A job posting URL, plus an optional category override from the operator.

**What it does.** A scraper fetches the posting page and extracts the visible text, the company name, and the role title. If the scrape fails or the page is rendered behind a script, the operator can paste the posting text directly.

**Output.** A new application record in a local SQLite database with the URL, scraped text, and best-guess company and role strings. Status is set to `researching`.

**Failure mode.** Many posting sites hide content behind JavaScript or paywall scrapers. The scraper succeeds maybe two thirds of the time. The fallback is the operator pasting the text. This is acceptable because the operator is in the loop on every application anyway.

## Stage 2: Classify

**Input.** The job posting text and any operator-provided category hint.

**What it does.** The role gets sorted into one of four categories: finance, data, ai-tech, or temp. The classifier is a single LLM call with the category labels and a short description of what fits each. The category drives every downstream prompt and determines which fact bank gets loaded.

**Output.** A category label written into the application record.

**Failure mode.** This is the stage that produced the production bug described in the postmortem. Edge cases (a kitchen role at a tech company, a data role at a bank, a hybrid product/research role) are exactly where the classifier overfits to surface keywords. The four-category design exists because of a real misclassification incident, not theory. See [classification-bug-postmortem.md](classification-bug-postmortem.md).

## Stage 3: Research and Retrieve

This is two substeps that share a contract.

**3a. Research.** A separate LLM call with web search enabled produces a zone-structured brief about the company. Zones are explicit named sections in the brief, currently `SHARED CORE`, `ROLE`, `COMPANY DETAILS`, and `COMPANY CULTURE`. The zones exist so that downstream stages can pull only the slice they need. The writer prompt for paragraph 3 wants the company-culture zone. The selector wants the role zone. The brief becomes a structured retrieval target instead of a wall of text.

**3b. Select.** Once the brief exists and the category is fixed, a third LLM call (the selector) takes the brief plus the full category fact bank and emits a JSON object naming exactly two facts and exactly three bullets per fact. The output is parsed and validated. If validation fails, the call retries once with the prior error included as feedback. If the second attempt fails too, the writer does not run and the application is marked as failed for human review.

**Output of stage 3.** A filtered fact bank containing only the two selected facts (with their three chosen bullets) plus a small personal-anchor section that paragraph 3 of the letter can use.

**Failure mode.** The selector occasionally returns four bullets when asked for three, or picks a fact whose number is out of range. The retry-with-feedback loop catches most of these. The validator is strict on purpose. A bad selection leaks into the letter as a mismatched claim, which is much worse than a regeneration.

## Stage 4: Generate

**Input.** The research brief, the filtered fact bank from the selector, the category-specific writing instructions, and a voice anchor (a short prose sample in the operator's natural register).

**What it does.** The writer call assembles all four sources into a system prompt with explicit rules about which source to use for which purpose. Brief for company-side content. Filtered facts for the candidate's project work. Voice anchor for tone and rhythm. The prompt enforces structural constraints on each paragraph (sentence count, what may and may not appear). The model produces a single draft.

**Output.** A draft letter, saved as markdown and converted to docx and pdf for sending.

**Failure mode.** The most common drift is paragraph 3 over-quoting from the company brief. The mitigation is a hard rule in the prompt that paragraph 3 is framed from the candidate's side, with at most one mission quote and one personal-anchor reference. Generic "I am excited to join your innovative team" output is suppressed by an explicit banned-phrase list inside the prompt itself.

## Human review

The operator opens the draft, verifies the company name, role title, and any specific JD claims against the live company site, kills any remaining buzzwords, and tightens phrasing. Average polish time is under ten minutes per letter. The pipeline is expected to produce drafts good enough to polish, not good enough to send unread.

## Why category routing instead of one big context

A single fact bank with everything in it would force the model to filter at generation time. That filter is the failure-prone step. By category-routing at stage 2 and selecting at stage 3b, the writer in stage 4 sees a tight, role-relevant context with no temptation to pull in finance-specific framing for an ai-tech letter or vice versa. The cost is more prompt design and more LLM calls per letter. The benefit is fewer cross-contamination errors and shorter, more focused writer context.

## Storage

SQLite, local file. One row per application. Letters and briefs live as files on disk with a numbered prefix matching the application ID. Chat-message history per pipeline call is stored so regenerations can include prior context. Nothing leaves the machine except the API requests to the LLM provider.
