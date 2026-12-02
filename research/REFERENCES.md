# Related work and reading map
Initial reading list, not a completed systematic review.

- Vinyals et al. (2015), [Pointer Networks](https://arxiv.org/abs/1506.03134). Selecting input positions rather than generating arbitrary output symbols.
- See et al. (2017), [Get To The Point: Summarization with Pointer-Generator Networks](https://aclanthology.org/P17-1099/). Copy/generate distinction; differs from API-level validation.
- Scholak et al. (2021), [PICARD](https://aclanthology.org/2021.emnlp-main.779/). Incremental constrained decoding; useful contrast to post-generation source validation.
- Geng et al., [JSONSchemaBench](https://openreview.net/pdf?id=FKOaJqKoio). Structured output coverage, quality and efficiency; schema validity is not source association.
- [StructureBench (IJCAI 2026)](https://ijcai.org/proceedings/2026/267). Decouples structural and semantic correctness in structured generation.
- Nagy et al. (2026), [ChopChop](https://doi.org/10.1145/3776708). Semantic constraints during decoding; investigate overlap.
- [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986). URI syntax and comparison; exact source identity remains GroundRef's default policy.
- [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html). Adjacent tool-call correctness benchmark.

## Review plan
Search ACL Anthology, arXiv, OpenReview and ACM for source-constrained decoding, exact copying, entity linking, referential integrity, tool argument grounding, dynamic enums and selective prediction. Record search dates, queries, inclusion criteria, methods, datasets, access requirements and limitations. Treat novelty as an open question; compare existing systems before asserting contribution.
