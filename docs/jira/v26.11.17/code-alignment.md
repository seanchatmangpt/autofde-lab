# code-alignment — autofde-lab v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/autofde-lab`
- Branch at generation: vince-os-solver-fixes
- HEAD: d22f61dc8f64af1cc9c1c1394df2ace6d3b6ed5d
- Tracked files: 6448
- Tracked docs markdown: 262

## Build manifests (tracked at the commit above)
- `package.json`
- `pyproject.toml`
- `Justfile`
- `ggen.toml`
- `.tool-versions`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 34
- `.claude`: 20
- `.cursor`: 2
- `.github`: 65
- `.sa2a`: 1
- `.validation`: 21
- `TEMP_RLlib`: 4
- `agentgateway`: 1
- `apps`: 11
- `archive`: 752
- `authority`: 5
- `benchmarks`: 11
- `binder`: 5
- `books`: 47
- `case_studies`: 1
- `cpp`: 537
- `docs`: 1049
- `ecosystem`: 2
- `examples`: 172
- `fanout`: 3
- `ggen`: 13
- `ggen-sync`: 20
- `gymact`: 33
- `infra`: 19
- `integrations`: 8
- `k8s`: 1
- `logs`: 58
- `mcp`: 1
- `notebooks`: 44
- `ontology`: 59
- `packs`: 3
- `plan`: 264
- `planner-packs`: 32
- `planning`: 4
- `queries`: 14
- `rddl_movies`: 1
- `receipts`: 62
- `release`: 1
- `reports`: 38
- `research`: 68
- `schemas`: 9
- `scripts`: 57
- `semantic`: 1
- `src`: 1262
- `templates`: 5
- `tests`: 792
- `tools`: 2
- `utils`: 1
- `vendor`: 820
- `verification`: 4
- `wasm`: 9

## Prior doc waves
- `docs/jira/v26.11.11`
- `docs/jira/v26.11.12`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/autofde-lab
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
