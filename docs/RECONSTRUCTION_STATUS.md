# Reconstruction Status

## Source
GEMS-FER-1.0 package supplied by the user on 2026-08-19.

## Status labels
- EXPLICIT — directly established by the supplied evidence.
- INFERRED — strongly implied.
- PROPOSED — implementation choice made here because the historical implementation is missing.
- UNKNOWN — not established by the evidence.

## Important boundary
This repository is **not** presented as the recovered historical GEMS repository. The forensic package explicitly states that the canonical repository, production code, exact APIs, transport, schemas, prompts, and deployment details were not recovered.

Update 2026-12-03: Gem prompt texts pasted by the owner on 2026-10-06 were recovered from chat history into
`prompts/recovered/` (see `prompts/README.md`). Code, APIs, transport and schemas remain not recovered.

## Reconstruction choices in this baseline
- Python package layout: PROPOSED.
- In-memory registry: PROPOSED.
- Deterministic capability router: PROPOSED.
- Sequential workflow coordinator: PROPOSED.
- Typed Python handoff envelope: PROPOSED implementation of the recovered typed-handoff concept.
- Generic TIE package adapter: PROPOSED implementation boundary.
- Constitutional guardrails: implementation of explicit governance constraints.
