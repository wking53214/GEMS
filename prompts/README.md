# Prompt Evidence

The supplied forensic package explicitly contains the GEMS-FER-1.0 extraction prompt, but does not provide complete production prompts for the individual Gems. Therefore this directory intentionally contains **references, not invented production prompts**.

Recovered prompt artifacts:
- GEMS-FER-1.0 — supplied by the user
- TIE-FRR-1.0 — referenced, source incomplete in the supplied package
- CCC — referenced, source incomplete
- H1–H62 — referenced, source incomplete

## Recovered from chat history (2026-12-03)

On 2026-10-06 the owner pasted their existing Gem instructions into a Gemini chat. That paste survives in the owner's
Gemini history, and its prompt texts are stored verbatim in `recovered/` (em dashes replaced with hyphens). Each file
header gives its source lines and the SHA-256 of the unmodified text. Original authorship and deployment dates are not
recorded in that chat, so these are "as pasted on 2026-10-06", not a confirmed production release.

| File | Source lines |
|---|---|
| `01_testing_validation_engineer.md` | 58 to 195 |
| `02_ai_workflow_governance.md` | 201 to 333 |
| `03_ai_workflow_router_v2_6.md` | 336 to 2177 |
| `04_transcript_extraction_gem.md` | 2180 to 2707 |
| `05_tie_single_operating_instruction.md` | 2710 to 3057 |
| `06_prompt_engineering_architect.md` | 3062 to 3241 |
| `07_product_strategy_architect.md` | 3244 to 3451 |
| `08_knowledge_architect.md` | 3454 to 3637 |
| `09_technical_documentation_knowledge_architect.md` | 3641 to 3877 |
| `10_software_integration_engineer.md` | 4020 to 4228 |
| `11_security_governance_auditor.md` | 4231 to 4404 |
| `12_code_review_sentinel.md` | 4408 to 4602 |
| `13_refactoring_guardian.md` | 4606 to 4803 |
| `14_software_systems_architect_safe_implementation.md` | 4807 to 4904 |
| `15_systems_architect.md` | 4908 to 5138 |
| `16_research_analyst.md` | 5142 to 5291 |
| `17_requirements_analyst.md` | 5295 to 5445 |
| `18_ai_workflow_coordinator.md` | 5449 to 5630 |

Left out on purpose: the owner's own side remarks inside the paste, and a second copy of the Testing & Validation
Engineer prompt (lines 3880 to 4018), which is byte-identical to file 01. The assistant's replies in that chat (proposed
new Gems) are not included.

These texts bear on `FORENSIC_GEMS_RECONSTRUCTION.md` red-team Hypothesis 2: of the 15 Gem names in
`src/gems/default_catalog.py`, 8 match a recovered prompt's role exactly and 3 closely (Integration Guardian,
Technical Documentation Specialist, Workflow Coordinator). Engineering Architecture & Evolution, Deletion Authority,
BP (Banana Peel) and Archeologist have no clearly matching prompt in this paste. The catalog's capability lists were not checked against the
prompt texts.
