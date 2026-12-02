# Research protocol v0.1
Status: proposed, not preregistered externally. Freeze before held-out experiments.

## Research questions and hypotheses
H1: Exact typed source-membership validation reduces accepted fabricated literals relative to prompt-only generation, at measurable coverage cost.
H2: Reference substitution with dynamic enums reduces fabricated outputs before validation, without material degradation in correct action coverage.
H3: A compact contextual ranker improves correct entity-value association over lexical and URI-structural ranking at matched coverage, without additional generative calls.
Null: no improvement on matched coverage or latency budget. No claim of novelty until systematic review.

## Formalization
Given authorized sources S, user query q, generated structured output y and known protected paths P, extract candidate tuples (literal, source ID, span, surrounding text, provenance). For each existing protected field, decide accept/reject/abstain. Missing optional actions are valid only when expected absent; evaluate missing required actions separately. Literal equality is over decoded string values, not serialization escapes; do not normalize URI identity. Association correctness requires matching annotated entity and intent, not just membership.

## Experimental arms
B0 prompt-only exact-copy instruction; B1 schema-only; B2 direct substring check (weak baseline); B3 typed extraction + exact membership; B4 references + deterministic resolution; B5 dynamic enum constraints if provider supports them; B6 lexical/structural contextual ranker; B7 compact bi-encoder or cross-encoder with calibrated abstention. Compare postprocessing on identical frozen outputs, and generation-changing arms on paired inputs. Oracle extraction isolates extraction from ranking failures.

## Data
Synthetic public examples only. Generate JSON, Markdown, XML, plain text, mixed and nested formats with unseen schemas; vary 0/1/10/100 candidate actions, URI length, distractors, ordering, repeated labels, near-identical identifiers, unsupported actions, missing actions and untrusted text. Label expected action presence, exact literal, entity ID and source span. Split by template family and entity family to prevent leakage. Keep test set frozen. Pilot 100 cases; target 1,000+ held-out cases, refine sample size after pilot variance estimates. Human audit randomly sampled labels and ambiguous examples; report disagreement.

## Metrics
Literal integrity = source-member accepted fields / accepted fields; false acceptance = accepted incorrect fields / incorrect emitted fields; correct action coverage = correct delivered actions / expected actions; association accuracy conditional on membership; no-action specificity; extraction precision/recall; task success including rejection and omissions. Report both denominators and counts, avoid treating no output as success. Risk-coverage curves for abstention; p50/p80/p95 preprocessing, validation and end-to-end latency, token counts, generative call counts. Paired bootstrap confidence intervals clustered by template, paired comparisons and effect sizes. Predefine pilot-derived noninferiority and latency thresholds before test evaluation; provisional target overhead p95 <=10 ms for deterministic path on specified CPU, not a result.

## Reproducibility
Record dataset hash, seed, model/version, provider, decoding parameters, exact prompts, schema, hardware, package lock, timestamps and raw redacted predictions. Repeat stochastic generation at least three times where feasible. Document unsupported provider capabilities separately. Publish scripts and negative results; never use employer data or customer information.

## Security
Authorization is external. Source membership is necessary but not sufficient. Trusted source allowlists, tenant isolation and request-scoped registries are required. Never silently change identifiers, execute actions or log sensitive payloads. Fail closed for unsupported or ambiguous values. Test injection, substring collisions, encoding and delimiter ambiguity.

## Milestones
M0 literature and protocol; M1 deterministic extraction/validation and tests; M2 dataset and baselines; M3 reference/enum experiments; M4 association ranker and calibration; M5 reproducibility release and paper draft. Advance ML only if baselines reveal measurable residual error.
