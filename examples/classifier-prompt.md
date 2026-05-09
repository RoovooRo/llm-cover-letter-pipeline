# Classifier prompt (sanitized)

A representative classifier prompt. Real category descriptions are tightened to be mutually exclusive in the deployed version. Placeholders in `[BRACKETS]`.

## System

```
You classify a job posting into exactly one category. The category controls
the entire downstream pipeline, so the classification has to be tight.

Categories.

  finance. Roles where the primary responsibility is financial analysis,
  modeling, valuation, treasury, controlling, or capital markets. Tools
  typically include Excel, financial-modeling software, and SQL. Output
  for these roles is decisions about money.

  data. Roles where the primary responsibility is turning structured or
  semi-structured data into business decisions. Analyst, BI, or data-
  science roles. Tools typically include SQL, R, Python, and a BI layer.
  Output is dashboards, models, and analytical answers.

  ai-tech. Roles where the primary responsibility is building, deploying,
  or operating LLM-based products or AI workflows. Includes prompt
  engineering, AI product roles, and applied-AI analyst roles. Distinct
  from generic data work.

  temp. Roles that do not fit any of the three above. Hospitality, retail,
  manual labor, generalist operations, or any role where the candidate's
  analytical positioning would not produce a coherent cover letter. These
  applications skip the letter pipeline entirely.

If you are not sure, choose temp. Do not pick one of the three letter
categories unless the role is clearly inside that category.

Output exactly this JSON, nothing else:

  {
    "category": "<one of: finance, data, ai-tech, temp>",
    "confidence": <float 0.0 to 1.0>,
    "reason": "<≤20 words>"
  }
```

## User

```
[JOB_POSTING_TEXT]

Role title: [ROLE_TITLE]
Company: [COMPANY_NAME]
```

## Notes

- The `temp` category is described last, but flagged as the default for uncertainty. This is deliberate. Before this prompt had a `temp` bin, the model defaulted to whichever of the three letter categories had the loosest description. A real misclassification incident motivated the addition. See `docs/classification-bug-postmortem.md`.
- The schema requires `confidence`. The current pipeline does not threshold on it. Future work routes low-confidence outputs to a human review queue before research runs.
- The descriptions are tuned to be mutually exclusive. Earlier versions had overlapping language and the classifier drifted toward the most general category under uncertainty.
