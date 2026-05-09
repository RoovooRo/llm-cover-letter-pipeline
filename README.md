# LLM Cover Letter Pipeline

A case study on running ~100 personalized cover letters per month through a local LLM workflow, including a real classification bug and the postmortem that fixed it.

## The problem

Job applicants who target many roles end up writing the same letter over and over with small variations. The first few are crafted. By number 30 they read like templates because the writer is tired and the underlying claims about the candidate stop being curated. Quality decays at the exact moment volume matters.

This project is the operator's answer to that decay. The goal was not to write a perfect letter, but to make the floor of every letter higher than what a tired human would produce at the 80th application of the month, and then keep human polish for the final 10 percent.

## What it does

The pipeline ingests a job posting URL, scrapes and stores the posting text, classifies the role into one of four categories (finance, data, ai-tech, temp), retrieves the relevant slice of a category-specific fact bank, runs a research step that produces a zone-structured brief about the company, picks two facts and three supporting bullets per fact through a constrained-output selector, then generates a draft letter under a strict style guide. The operator reviews and polishes the draft before it is sent. Letters are saved as markdown and converted to docx and pdf for the actual application.

The whole thing runs locally against an LLM API. There is no cloud orchestration, no vector database, no fine-tuning. The interesting work is in the prompt design and the routing logic, not the infrastructure.

## Architecture

```mermaid
flowchart LR
    A[Job posting URL] --> B[Scrape posting text]
    B --> C[Classify role]
    C --> D{Category}
    D -->|finance| E1[Finance fact bank]
    D -->|data| E2[Data fact bank]
    D -->|ai-tech| E3[AI-tech fact bank]
    D -->|temp| E4[Skip letter, log only]
    E1 --> F[Research brief]
    E2 --> F
    E3 --> F
    F --> G[Selector: pick 2 facts, 3 bullets each]
    G --> H[Generate letter]
    H --> I[Human review and polish]
    I --> J[Send]
```

See [docs/architecture.md](docs/architecture.md) for stage-by-stage detail.

## Key design decisions

- Category-routed fact banks instead of one giant context. Each category has its own fact file with its own positioning, tools, and project examples. The model never sees facts that do not apply to the role it is writing for.
- A meta style guide is part of the prompt, not a post-generation filter. Forbidden words, dash rules, sentence-length rules, and structural rules are written into the system prompt so the model never produces a banned phrase in the first place. See [docs/style-guide-as-prompt.md](docs/style-guide-as-prompt.md).
- Selector outputs structured JSON, not prose. A separate small call picks which two fact-bank entries to use and which three bullets per entry, validates the output against a schema, retries once on failure, and only then hands the filtered facts to the writer. The writer never sees the full bank.

## Results

The operator runs roughly 100 applications per month through the pipeline. Per-letter time fell from around one to two hours of writing and editing to under ten minutes of polish on a generated draft. Banned-word and dash-rule violations in generated drafts are near zero on the categories where the style guide is mature. Letters still need a human pass before sending. The pipeline is good enough to draft, not good enough to publish.

## Featured case study

In one day the classifier put roughly fourteen kitchen and restaurant jobs into the AI category. The fix required adding a fourth category, not improving the prompt. Full writeup in [docs/classification-bug-postmortem.md](docs/classification-bug-postmortem.md).

## Stack

Claude as the LLM. Python for orchestration, scraping, and storage. SQLite for application state. Markdown and docx for letter outputs. All execution is local. No background queue, no cloud functions.

## What would be built differently

- A held-back review queue with a confidence threshold on the classifier. The day-of-the-bug fix was reactive. The next version of this should never let the writer run on a low-confidence classification without a human checking the category first.
- A small evaluator LLM that grades each draft against the style guide before the human sees it, and asks the writer to regenerate if the grade is below a threshold. Cheap to add. Would catch the long tail of style violations the static rules miss.
- A fact-bank diff tool. The operator currently edits the fact files by hand. When a project gets added, it is easy to forget to update the bullets in the same numbered slot across categories. A small CLI that reports drift would prevent this.
- Better separation between "facts" and "framings." Today the fact bank mixes raw facts (what was built, what was the result) with category-specific framings (how to talk about it for finance vs ai-tech). Splitting these would let the same fact be reused without rewriting.
- Letter-grading metrics over time, stored. The current metrics function runs but the results are not aggregated. A dashboard of banned-word hits and structural violations per week would make regressions in the prompts visible.

## License

MIT. See [LICENSE](LICENSE).

For questions or comments, please open a GitHub issue.
