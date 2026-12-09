# `transport/` — enforced conservation gateway (salvaged, unwired)

An earlier, **independent** GEMS direction: instead of reconstructing the
Gem infrastructure from evidence (`../src/gems/`), this builds the one thing
`conservation_kernel` says a library cannot provide for itself — an enforced
transport boundary.

See [`PROVENANCE.md`](PROVENANCE.md) for where it came from, what was changed
to land it, and its gaps (not wired into the package; its tests are in `../tests/`, which put `transport/` on `sys.path` and skip when `conservation_kernel` is not installed).

## The idea

`conservation_kernel` verifies typed transformations but cannot stop a
downstream process from ignoring a rejection. `ConservationGateway`
(`gems_transport/transport.py`) is that missing choke point:

- a Gem's output is an untrusted **proposal**, never an accepted artifact;
- the gateway resolves the input artifact from **its own** accepted-artifact
  map, not from whatever the request claims;
- only `submit()` can promote a candidate, and only if the kernel accepts it;
- everything downstream (`Pipeline`) only ever sees accepted artifacts.

`experiments/` is a deterministic corpus of 20 attack types
(`AttackType`, `AdversarialGem`) that each try to smuggle an unauthorized
status/origin/authority change past the gateway, plus a control path that
bypasses it.

## Layout

```text
gems_transport/
  transport.py       ConservationGateway, GatewayReconstruction
  pipeline.py        Pipeline — only forwards accepted artifacts
  contracts.py       GEMS/0.1 wire contracts (proposal/record/decision/result)
  registry.py        GemRegistry allow-list, append-only TransformationLedger
  artifact.py        re-exports the kernel Artifact model + lineage refs
  tie_adapter.py     TIE source interface; require_tie_adapter still raises TIEIntegrationMissing
  tie_package_source.py  TIEPackageSource: a TIE package becomes a kernel Artifact (TIE is its own repo)
  cns_connector.py   optional: gateway verdicts as CNS gate results (root README, section 8)
  reference_gems/    BaseGem + researcher/reviewer/summarizer/requirements/
                     architecture + AdversarialGem
experiments/
  corpus.py          synthetic TIE source, human-approval fixture
  attacks.py         run_hostile_corpus, control_outcomes
```

## Run

There is no longer a runnable experiment script. `experiments/run_experiment.py` stopped with an `AttributeError` in its reference
pipeline (EXECUTED 2026-11-17) and was moved to the Graveyard repo (`GEMS/2026-11-19-transport-run-experiment`). The hostile-corpus
tests in `tests/` run the attack cases.
