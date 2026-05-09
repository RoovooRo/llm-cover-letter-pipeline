# System flow

End-to-end view of one application moving through the pipeline.

```mermaid
flowchart TD
    A[Job posting URL] --> B[Scrape posting text]
    B --> C{Scrape ok?}
    C -->|yes| E[Classify role]
    C -->|no| D[Operator pastes posting text]
    D --> E
    E --> F{Category}
    F -->|finance| G1[Load finance fact bank]
    F -->|data| G2[Load data fact bank]
    F -->|ai-tech| G3[Load ai-tech fact bank]
    F -->|temp| T[Log application, skip letter]
    G1 --> H[Research stage with web search]
    G2 --> H
    G3 --> H
    H --> I[Zone-structured brief]
    I --> J[Selector LLM call]
    J --> K{Validates?}
    K -->|no, attempt 1| J
    K -->|no, attempt 2| FAIL[Fail to operator review]
    K -->|yes| L[Filtered fact bank]
    L --> M[Writer LLM call]
    I --> M
    M --> N[Letter draft saved as markdown]
    N --> O[Convert to docx and pdf]
    O --> P[Operator reviews and polishes]
    P --> Q[Send application]
    T --> Q
```

## Notes on the flow

- The scrape step is best-effort. If it fails, the operator pastes the posting text and the pipeline continues. Treating manual paste as a first-class fallback keeps the failure rate of the pipeline low.
- Classification happens before any expensive call. A `temp` classification short-circuits the whole letter pipeline and only logs the application. This is the structural fix from the misclassification incident.
- The selector call is the only place in the pipeline with a retry-on-validation-failure loop. The schema is strict on purpose. A bad selection that escapes validation would produce mismatched claims in the final letter.
- The writer call receives both the brief and the filtered fact bank. The brief drives company-side content (paragraph one and three). The filtered facts drive the candidate-side content (paragraph two).
- The human review step is unconditional. Every letter, every time. This is what keeps the rest of the pipeline safe to be aggressive on phrasing and tone.

## Where the failure modes show up

- Scrape failures land at step C. Mitigation: manual paste.
- Misclassifications land at step F. Mitigation: a `temp` bin that absorbs roles that do not fit the analytical positioning. Future mitigation: a confidence threshold and a held-back review queue.
- Selector validation failures land at step K. Mitigation: retry once with prior error fed back as feedback. Second failure routes the application to operator review.
- Writer drift (banned phrases, structural violations) is caught by the metrics function after the writer runs. Mitigation today: rules in the system prompt prevent most violations before generation. Future mitigation: a regenerate-on-violation loop driven by the metrics output.
- Bad letter content that satisfies all rules but does not actually fit the company is caught at step P by the human reviewer. There is no automated mitigation for this today.
