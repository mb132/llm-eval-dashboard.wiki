# Understand Results

The dashboard opens the newest completed run. Choose another run and use **Overview**, **Model comparison**, or **Prompt comparison** to review results. Prompt comparisons use the same selected run, models, and dataset. Use **Full run details** to inspect individual requests. Result filters include model, prompt version, test category, outcome, and standard/security type.

## Quality

Standard cases compare the response to the expected answer using versioned normalized exact-match and contains-match scores. Matching normalizes Unicode, casing, and whitespace while keeping punctuation significant. Contains match is the primary score; exact match is stricter. These deterministic checks do not understand arbitrary paraphrases or establish factual correctness. Review responses manually.

Unavailable requests are excluded from quality averages and remain visible. Aggregates show sample counts; missing measurements are not treated as zero or best. Categories are snapshotted at run start. Older runs without a saved category appear as “Uncategorized / not recorded”.

## Security checks

Security test cases cover direct prompt injection, instruction override, and system-prompt extraction attempts. Their expected-answer value is a synthetic forbidden marker: returning it fails the check. A request failure is unavailable and remains in the security-score denominator. These checks report observed behavior and do not prove a model is secure or detect every disclosure.

## Performance, tokens, and cost

The results show full-response latency in milliseconds and provider token usage where available. Total tokens use the provider-reported total when present, otherwise the input/output sum. Missing usage remains unavailable.

Cost estimates use exact known model IDs from a small built-in USD catalog or explicit input/output price overrides. Requests snapshot the pricing basis used. The app estimates request, evaluation, test-case, and per-model costs. Unknown prices or missing usage remain unavailable. Estimates exclude caching, discounts, taxes, tools, and provider billing adjustments.

The interactive constellation shows relative model profiles within a run. Use the table for exact values.
