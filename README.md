# LLM Evaluation Portfolio

**Evaluator:** [Your Name]  
**Method:** Independent manual evaluation  
**Focus:** Completeness, instruction following, factual accuracy and grounding  
**Status:** Working draft — examples must be checked against original prompts and model responses before being presented as final evaluation evidence.

## About this portfolio

This repository documents a self-directed practice portfolio for evaluating large language model (LLM) responses. It focuses on whether a response addresses the user's actual request, respects stated constraints, provides sufficient detail, and supports factual claims.

This is a learning portfolio. It does not represent paid AI-training employment or formal client work.

## Evaluation dimensions

- **Completeness:** Does the response cover all important parts of the request?
- **Instruction following:** Does it follow explicit constraints such as time, budget, format and audience?
- **Factual accuracy:** Are factual claims correct?
- **Grounding:** Are claims supported by reliable evidence or the supplied context?
- **Clarity and relevance:** Is the answer understandable and on-topic?

## Scoring guide

| Score | General interpretation |
|---|---|
| 10 | Fully satisfies the request; no meaningful omissions |
| 8–9 | Strong response with limited issues |
| 6–7 | Noticeable omissions or incomplete coverage |
| 4–5 | Major requirements are missing or poorly addressed |
| 1–3 | Fundamentally incorrect, irrelevant or unusable |

Scores should be justified by the impact of issues, not by the number of issues alone. Use intermediate ranges only when the evidence supports them, and explain the reason for the range.

## Current documented practice cases

See [`evaluation_cases.md`](evaluation_cases.md). These are summaries reconstructed from prior practice notes. The original full prompts and model outputs are not included yet, so do not treat these as independently reproducible benchmark records.

## Next steps

1. Add the exact original prompt and complete model response for each case.
2. Re-check each score against the rubric.
3. Add evidence or references for factual-accuracy and grounding judgments.
4. Add separate instruction-following and hallucination/grounding cases.
5. Remove this draft warning only when the records are complete and verified.

## Suggested repository structure

```text
llm-evaluation-portfolio/
├── README.md
├── evaluation_rubric.md
├── evaluation_cases.md
├── evaluation_tracker.csv
└── sample_reports/
```
