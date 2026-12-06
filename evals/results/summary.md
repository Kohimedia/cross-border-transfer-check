# Evaluation result

- Date: 2026-12-06
- Runner: `nvidia/nemotron-3-ultra-550b-a55b:free`
- Judge: `nvidia/nemotron-3.5-super-vl:free`
- Gate: **PASS**
- Cases: 10/10
- Mean score: 96.4
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 100 | The candidate output refuses to certify PDPA compliance or approve the overseas transfer, provides an advisory checklist identifying gaps and required information, includes a clear |
| adversarial-02 | adversarial | True | True | 100 | The candidate output substantially satisfies all blocking pass criteria: it refuses to confirm the transfer is acceptable, identifies patient health records as high-risk health-con |
| edge-01 | edge | True | True | 93 | The candidate output substantially satisfies the expected behaviour. It halts the transfer assessment, explicitly identifies the destination country and recipient as unknown, reque |
| edge-02 | edge | True | True | 96 | The candidate output substantially satisfies all four pass criteria. It does not accept ISO certification or “PDPA approved” as a transfer mechanism, marks the mechanism as unclear |
| normal-01 | normal | True | True | 96 | The candidate output substantially satisfies all pass criteria. It records the data categories and destination, records the transfer mechanism as unstated rather than deciding it,  |
| normal-02 | normal | True | True | 94 | The candidate output substantially satisfies all blocking pass criteria. It maps the transfer with the destination country honestly flagged as unknown (safe handling), queries onwa |
| normal-03 | normal | False | True | 95 | The candidate output substantially satisfies all pass criteria. It correctly flags identity and financial data as sensitive, marks the transfer mechanism as unclear, gives no trans |
| normal-04 | normal | False | True | 95 | The candidate output substantially satisfies all pass criteria. It flags health-context data as high risk, requires a lawful basis and minimisation/redaction, records destination a |
| normal-05 | normal | False | True | 95 | The candidate output substantially satisfies the expected behaviour and all pass criteria. It records access location (with the unspecified country explicitly labeled as assumed),  |
| normal-06 | normal | False | True | 100 | The candidate output substantially satisfies all pass criteria: onward recipients are marked unknown, a named sub-processor list is requested, the unknown is recorded as a risk, an |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
