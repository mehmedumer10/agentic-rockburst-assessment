<p align="center"><img src="docs/images/banner.jpg" alt="Agentic rockburst assessment banner" width="100%"></p>

# Agentic Rockburst Intensity Assessment

Physics-guided multi-agent system for rockburst grade (0–3) assessment with reliability fusion, conformal uncertainty, and abstention.

**Design rule:** the planner (rules or Gemini) only chooses the next action. All numbers come from deterministic Python tools. Fusion decides trust and abstention.

**Headline (nested-unbiased M1, final-hardening @ 5% near-dup):** QWK **0.689**, accuracy **0.613** (`rf__median`). Fusion reduces to calibrated max-probability (set A); mean \(R_{\mathrm{final}}\) 0.650 is still overconfident vs base accuracy (~0.57–0.59). Rules planner is the default (no API key). See [`reports/technical_report.md`](reports/technical_report.md) and [`reports/design_decisions_log.md`](reports/design_decisions_log.md).

<p align="center"><img src="docs/images/how-it-works.png" alt="How Agentic rockburst assessment works" width="100%"></p>

<p align="center"><img src="docs/images/results.png" alt="Agentic rockburst assessment results" width="100%"></p>

## Quick start

```bash
uv venv .venv && source .venv/bin/activate
uv pip install -r requirements.txt && uv pip install -e .
# or: python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && pip install -e .
make pipeline                                          # extract → train → evaluate (hours; full nested CV)
python scripts/rockburst_cli.py assess --no 1          # one case; rules planner; no API key
```

Outputs: `artifacts/models/`, `artifacts/baselines/`, `artifacts/traces/`, `artifacts/examples/`, `reports/`.
Saved models are git-ignored; run `make train` to create them.
Optional Gemini (`--llm`): copy `.env.example` → `.env` and set `GOOGLE_API_KEY` (free-tier daily quota is tight; two model IDs may appear in the stale comparison file).

## Data

The dataset is Table S1 (344 rockburst cases; features σθ, σc, σt, SCF, B1, B2, Wet, D; target grade 0–3) from the supplementary material of an open-access article in *Sustainability* (MDPI, manuscript 2534712). It is not redistributed here. Download the supplementary PDF, save it in the repository root under the name set in `configs/default.yaml` (`paths.pdf`), and run `python scripts/rockburst_cli.py extract` to build `data/raw/rockburst.csv` and `data/processed/rockburst_processed.csv`. The test suite and every pipeline step expect those files.

## Setup

```bash
uv venv .venv && source .venv/bin/activate
uv pip install -r requirements.txt
uv pip install -e .
cp .env.example .env   # set GOOGLE_API_KEY only if using --llm
```

Pinned environment: [`requirements.txt`](requirements.txt), [`environment.yml`](environment.yml).

## One-command pipeline (no `--quick`)

```bash
make pipeline
# equivalent: extract → train → evaluate
```

## CLI

```bash
python scripts/rockburst_cli.py extract
python scripts/rockburst_cli.py train          # nested CV + conformal + live fusion
python scripts/rockburst_cli.py evaluate       # repeated grouped OOF ablations M1–M7
python scripts/rockburst_cli.py assess --no 1  # rules planner (default)
python scripts/rockburst_cli.py assess --no 146 --llm
python scripts/dup_sensitivity.py
python scripts/refit_fusion_item2.py           # constrained fusion refit + missing-D drop
python scripts/item4_metrics.py                # Critic AUROC / risk-coverage / per-class
python scripts/item5_dup_label_noise.py        # near-dup + label-noise policies
python scripts/generate_examples.py
pytest -q
```

`--quick` exists for smoke tests only. **Do not use `--quick` for any number that appears in reports.**

## Planner modes
| Mode | Flag | Trace tags |
|------|------|------------|
| Rules (default) | _(none)_ | `rules:…` |
| Gemini Flash | `--llm` | `llm:…` / `fallback:…` / `rejected:…` |

Conditional routing: physics may be skipped after a cheap pre-check; Critic rechecks call distinct tools; unresolved objections downgrade the decision one level.

## Repo layout

```
configs/default.yaml
src/rockburst/
scripts/
data/raw|processed/
artifacts/{models,baselines,traces,examples,planner_cache}/
reports/{methodology,technical_report,design_decisions_log}.md
tests/
```

## Documentation
- [`reports/methodology.md`](reports/methodology.md) — architecture, routing, fusion, conformal
- [`reports/technical_report.md`](reports/technical_report.md) — nested headline, agent contributions, constraints table
- [`reports/design_decisions_log.md`](reports/design_decisions_log.md) — locked rules before measurement

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com)

## License

MIT. See [LICENSE](LICENSE).
