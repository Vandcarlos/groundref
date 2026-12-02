# GroundRef

Schema-agnostic referential grounding for structured LLM outputs.

**Status: research proposal.** No implementation or experimental results yet.

## Problem
Agents synthesize heterogeneous JSON, Markdown and text into known output contracts. An optional action.value may contain a fabricated URI or a real URI associated with the wrong item. Input schemas are unknown; output paths and authorized source boundaries are known.

## Hypothesis
Can source-grounded extraction, exact validation and selective semantic association improve referential correctness without additional generative inference?

## Proposed architecture
Authorized sources → typed candidate extraction → provenance registry → LLM structured output → exact validation → optional contextual association → accept or abstain.

The initial use case is navigation URI integrity. Literal membership, entity association and task correctness are separate properties. Source membership does not grant authorization.

## Research and implementation
- [Research protocol](research/PROTOCOL.md): hypotheses, baselines, dataset design, metrics, statistical analysis and milestones.
- [Related work](research/REFERENCES.md): initial literature and review plan.
- [Agent instructions](AGENTS.md): engineering and research guardrails.

The intended deliverable is a provider-independent Python package, reproducible benchmark and paper draft. Start with deterministic baselines, compare reference encoding and constrained decoding, and introduce learned ranking only when residual errors justify it.

All data must be synthetic or public. Do not silently repair identifiers or execute actions. Novelty, performance and production readiness remain to be established.
