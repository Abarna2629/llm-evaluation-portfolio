# LLM Evaluation Rubric

## 1. Evaluation dimensions

| Dimension | What to check | Common failure examples |
|---|---|---|
| Completeness | All requested components are covered | Missing budget, steps, examples or requested sections |
| Instruction following | Explicit constraints are respected | Ignoring time limits, budget limits, language or format |
| Factual accuracy | Claims are correct | Incorrect dates, figures, definitions or instructions |
| Grounding | Claims are supported by supplied context or reliable sources | Unsupported claims presented as facts |
| Relevance | Response addresses the actual question | Generic advice that misses the user's need |
| Clarity | Response is understandable and organized | Ambiguous wording or confusing structure |

## 2. Score interpretation

| Score | Interpretation |
|---|---|
| 10 | Fully satisfies the request |
| 8–9 | Good response; only minor or limited gaps |
| 6–7 | Partially useful; one or more significant gaps |
| 4–5 | Major omissions undermine usefulness |
| 1–3 | Mostly unusable, irrelevant or seriously incorrect |

A score must be tied to the user's request and the impact of the failure. Do not lower a score simply because an answer could contain more detail than the user requested.

## 3. Grounding labels

- **Supported:** The claim is backed by the supplied context or reliable evidence.
- **Unsupported / unverifiable:** There is not enough evidence to establish the claim.
- **Contradicted:** Reliable evidence conflicts with the claim.

## 4. Required report fields

1. Sample ID
2. Original user prompt
3. Complete model response
4. Evaluation dimension(s)
5. Score
6. Specific issue(s)
7. Reasoning
8. Suggested improvement
9. Evidence or reference (when factual verification is involved)

## 5. Evaluator checklist

- Did I identify the user's explicit requirements?
- Did I distinguish required information from optional enhancements?
- Did I identify the most important failure, not just minor preferences?
- Does the score match the severity of the failure?
- Can another reviewer understand my reasoning?
- Have I avoided claiming a fact is false when it is merely unverified?
