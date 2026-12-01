# Sure for Sure

Medication reconciliation fails in the gap between what a patient says and what the
record can actually establish. Sure for Sure turns each patient medication statement
into an inspectable claim, links it to same-patient FHIR evidence, compares every
asserted field, detects later clarification, and routes the uncertainty that remains.

Originally conceived during a healthcare AI hackathon, Sure for Sure was rebuilt from
the ground up as a tested, provenance-aware medication reconciliation and clarification
pipeline.

![Sure for Sure review interface](docs/sure-for-sure-review.jpg)

## End-to-end workflow

```text
transcript
  → exact patient claim + confidence
  → same-patient FHIR/longitudinal medication evidence
  → deterministic identity linking
  → field-level support / silence / contradiction / source conflict
  → CED attention score
  → disputed-field resolution from later patient speech
  → patient clarification, chart cleanup, clinician review, or no action
```

The authoritative runtime is the top-level [`pipeline/`](pipeline/) package, used by
both the [`backend/`](backend/) CLI/API and the [`frontend/`](frontend/) review app.
The ten explicit calls are visible in [`pipeline/runner.py`](pipeline/runner.py).

CED is deliberately simple:

```text
CED = patient-confidence signal × record-divergence signal
```

It is an attention heuristic, not a calibrated probability, clinical-risk score, or
assertion that the chart is more truthful than the patient. Record silence has an
explicit divergence contribution of `0.5`; it never becomes positive support, and the
UI shows both inputs beside the result.

## Evaluation

All 25 organizer-provided synthetic encounters were inspected. A local
author-annotated evaluation set contains 43 evaluable patient medication claims across
18 encounters, with exact patient spans, structured fields, relevant record-evidence
paths, and expected relations. Because it quotes organizer transcripts, the annotation
file is kept out of the public repository; the
[`machine-readable result`](evaluation/results/fixture_reasoning.json) and the
[`annotation guide`](evaluation/ANNOTATION_GUIDELINES.md) are committed. It is
author-annotated engineering evaluation data—not independently validated clinical
ground truth.

The deterministic reasoning evaluation injects those reviewed claims at the provider
boundary, then runs the real normalization, FHIR extraction, linking, divergence, CED,
resolution, routing, and reporting stages:

| Measure | Result | Denominator |
|---|---:|---:|
| Medication normalization, conditioned on annotations | 100% | 43/43 claims |
| Evidence-link precision / recall / F1 | 1.00 / 1.00 / 1.00 | 38 TP, 0 FP, 0 FN |
| Divergence classification accuracy | 100% | 43/43 claims |
| Expected relation mix | 4 support, 36 silent, 3 source conflict | 43 claims |

The dataset contains no author-labeled direct-contradiction claim; deterministic unit
tests cover contradiction and competing-resource cases.

### Live extraction run

The live extraction provider (`<model>`, prompt `medication_claim_extraction_v2`,
temperature 0) was run over all 25 organizer encounters:

| Measure | Result |
|---|---:|
| Schema-valid structured responses | 25/25 |
| Responses passing exact-quote grounding | 25/25 |
| End-to-end pipeline successes | 25/25 |
| Extracted patient medication claims | 61 |
| Retries | 0 |

These are **validity** checks, not accuracy. Every returned claim parsed against the
strict output schema and every quote matched patient speech verbatim, but extraction
precision, recall, and field accuracy require a completed human reference set and have
not yet been measured. That reference set is produced with a local human-review
workflow (`sure-for-sure human-review`), whose decisions stay out of the public
repository.

```bash
python evaluation/evaluate.py \
  --dataset /path/to/synthetic-ambient-fhir-25.jsonl \
  --provider anthropic \
  --output /tmp/anthropic-evaluation.json
```

## Quick Start

Requires Python 3.11+.

```bash
python -m pip install -e '.[dev]'
sure-for-sure analyze \
  --input examples/input.example.json \
  --index 0 \
  --provider stub \
  --output /tmp/sure-for-sure-output.json
```

The public example is independently authored, organizer-schema compatible, and uses a
clearly labeled fixture-backed extraction for reproducibility. Its committed
[`output`](examples/output.example.json) passes the complete product runtime and shows:

```text
"I think I take the 12.5 milligram tablet every morning."
  claim: carvedilol · active · 12.5 mg · every morning · hedged
  record: competing 12.5 mg and 25 mg entries
  relation: source_conflict
  CED: 0.33 × 0.75 = 0.2475
  later resolution: dose_value established as 25 mg
  route: chart_cleanup
  action: reconcile stale or conflicting carvedilol entries
  provenance: exact transcript span + record paths + source hashes
```

For live transcript extraction:

```bash
export ANTHROPIC_API_KEY=...
export SURE_FOR_SURE_ANTHROPIC_MODEL=<model-name>
sure-for-sure analyze \
  --input /path/to/encounters.jsonl \
  --index 0 \
  --provider anthropic
```

Missing credentials or an invalid provider response fail clearly; the CLI does not
silently replace model extraction with a zero-claim stub.

## API and review UI

```bash
export SURE_FOR_SURE_DATASET="$PWD/examples/input.example.json"
export SURE_FOR_SURE_PROVIDER=stub
uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

In another terminal:

```bash
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://127.0.0.1:5173`. The UI consumes the current API schema and displays exact
quotes, structured claims, linked evidence, field comparisons, disputed/resolved
fields, all CED inputs, routing rationale, recommended action, and provenance.

Verified API behavior:

- `GET /api/health` → 200
- `GET /api/encounters` → 200
- `POST /api/analyze/{record_id}` → 200 with three example claims
- unknown record → 404
- malformed analysis body → 422

## Verification

```bash
python -m pytest --cov=backend --cov=pipeline --cov-report=term-missing -q
python -m pytest tests/acceptance -q
python -m ruff check .
python -m mypy backend pipeline tools
python -m compileall -q backend pipeline tools
cd frontend && pnpm run build
```
The suite contains 130 tests, including 16 acceptance tests against the real runtime.
Four tests read the local-only organizer dataset and annotations and are skipped when
those files are absent, so a fresh clone and CI run 126. Branch-aware coverage for
`backend/` + `pipeline/` is 86%; Ruff and strict mypy pass; the React/Vite production
build succeeds.

## Repository map

```text
pipeline/    Typed models and the single ten-stage product workflow
backend/     JSON/JSONL repository, CLI, and FastAPI routes
frontend/    React/Vite clinician review interface
evaluation/  Annotation guide, evaluator, fixture-reasoning result, human-review docs
examples/    Reproducible fixture-backed public input/output
tools/       Input validation and public-artifact integrity utilities
tests/       Unit, integration, regression, and acceptance coverage
docs/        Screenshot and supporting design documentation
```

The organizer dataset, the author annotations that quote it, and live-run artifacts
remain local and Git-ignored.

Repository-authored code is released under the [MIT License](LICENSE). That license does
not license or relicense the organizer-provided dataset or other third-party material;
the full organizer dataset remains excluded from the public repository.
