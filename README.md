# DProvenanceKit regression gate — GitHub Action

[![smoke](https://github.com/Therealdk8890/dprovenancekit-action/actions/workflows/smoke.yml/badge.svg?branch=main)](https://github.com/Therealdk8890/dprovenancekit-action/actions/workflows/smoke.yml)
[![Release evidence verifier tests](https://github.com/Therealdk8890/dprovenancekit-action/actions/workflows/release-evidence-tests.yml/badge.svg?branch=main)](https://github.com/Therealdk8890/dprovenancekit-action/actions/workflows/release-evidence-tests.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

DProvenanceKit records each AI agent execution as a queryable, diffable trace.
This action gates your pull requests on that record in two complementary modes:

1. **Path gate** (`gate-mode: path`, default) — compare a candidate run against a
   golden baseline; fail when the agent's **instrumented decision path**
   regresses (dropped verification step, looping tool, reordered path).
2. **Verification Receipt gate** (`gate-mode: receipt`) — evaluate a
   `VerificationReceipt` against the shared `claim-path-v1` invariant; fail when
   status is `incomplete` or `tampered`.

Both modes can post a sticky verdict on `pull_request` events when the token
has write permission. Set `comment: "false"` for a read-only job.
See the [working gate demo](https://github.com/Therealdk8890/dpk-gate-demo)
for matching and deliberately regressed traces. The path gate wraps the
server-less `dprovenancekit gate` CLI (**no hosted DProvenanceKit backend**).
The receipt gate is **stdlib-only** and vendors Phase 0/1C golden vectors and
schemas from
[DProvenanceKit](https://github.com/Therealdk8890/DProvenanceKit) (evaluator
aligned to Phase 1C `VerificationReceiptProjector`). It is an
**attestation / provenance** gate that complements tracing and observability
tools such as LangSmith or OpenTelemetry rather than replacing them.

<!-- observability-contrast-quickstart -->
## 60-second instrumented-path regression proof

**Category:** Local release-assurance and provenance gate, complementary to observability and evaluation tools.

The synthetic example deliberately removes an instrumented `verify` step. Its output/LLM-evaluation/OTel-style checks are **mocks**, not actual LangSmith, Braintrust, Langfuse, or production OpenTelemetry integrations. A passing mock does not show that those products cannot detect the regression; they support custom deterministic checks.

| Check | Baseline | Regressed (verify dropped) |
| --- | --- | --- |
| Synthetic output test | PASS | PASS |
| Mock LLM evaluation | PASS | PASS |
| Mock OTel-style check | PASS | PASS |
| **DPK path gate** | PASS | **FAIL** |
| **DPK Verification Receipt** | PASS | **FAIL (incomplete)** |

1. From a checkout of this repository with Python 3.9+, run `python -m pip install 'dprovenancekit==0.11.0' && python examples/observability-contrast/run_scoreboard.py`
2. CI: **Actions → “Observability contrast demo”** — the log shows the mock checks passing and the DPK gates reporting `passed=false` on the regressed run; the workflow asserts that contrast and stays green.
3. Read [the synthetic example](examples/observability-contrast/) and [the evidence-based proof plan](docs/RELEASE_ASSURANCE_PROOF_PLAN.md).

The Verification Receipt is the secondary evidence layer for the same missing-`verify` case. Sister green meta-demo: [`examples/synthetic-regression/`](examples/synthetic-regression/).

**Trust boundary:** The gate evaluates the events the application instruments. It does not prove capture completeness, the correctness of the AI answer, or that other tools would miss the regression. For a blocking required check, use a workflow with `fail-on-regression: true` (see **Actions → “Blocking regression proof”**; [recorded run](https://github.com/Therealdk8890/dprovenancekit-action/actions/runs/44997217501): control job passes, regression job blocked); a green meta-test that asserts an expected negative verdict is not the same as a blocked PR.

<!-- /observability-contrast-quickstart -->

## Verification Receipt gate (Phase 1B + 1C sync)

Same status vocabulary and golden vectors as DProvenanceKit Phase 1C
(`claim-path-v1` projector) and CaseClarity Phase 1A. Precedence:
**tampered > incomplete > verified**.

| Status | Meaning | Default CI |
| --- | --- | --- |
| `verified` | Required steps in order **and** integrity pass | PASS |
| `incomplete` | Missing invariant evidence (e.g. no `verify` step) | FAIL |
| `tampered` | Integrity / attestation failure | FAIL |

**Verified ≠ claim objectively true.** Cryptography protects integrity of a
recorded path; it does not certify factual truth of the claim text.

JSON Schema validates structure only. The Action recomputes status from
integrity flags + invariant evaluation (`required_steps` / `must_include` /
`ordering`) — it does not trust a receipt's `status` field blindly. Only JSON
`true` counts as a passing integrity flag, and an invariant that declares no
constraints (or a malformed receipt/invariant) is rejected with an error
instead of passing.

### Scoreboard (vendored fixtures from DPK Phase 1C)

| Fixture | Gate |
| --- | --- |
| `fixtures/verification-receipt/verified.json` | PASS |
| `fixtures/verification-receipt/incomplete.json` | FAIL |
| `fixtures/verification-receipt/tampered.json` | FAIL |

Vectors and schemas are re-synced from `Therealdk8890/DProvenanceKit` main
(Phase 1C merge #119); see `fixtures/verification-receipt/SYNC_SOURCE.md`.

Workflow: **Actions → “Verification Receipt gate demo”** (also runs on PRs).

### Usage

```yaml
name: verification-receipt
on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  receipt:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Verification Receipt gate
        uses: Therealdk8890/dprovenancekit-action@v1   # v1.2.0+ (or pin a commit SHA)
        with:
          gate-mode: receipt
          receipt-path: path/to/verification-receipt.json
          # invariant-path: optional; defaults to vendored claim-path-v1
          # fail-on-receipt-statuses: incomplete,tampered
```

Local check (no Action runner required):

```bash
DPROV_RECEIPT_PATH=fixtures/verification-receipt/verified.json python receipt_gate.py
DPROV_RECEIPT_PATH=fixtures/verification-receipt/incomplete.json python receipt_gate.py
DPROV_RECEIPT_PATH=fixtures/verification-receipt/tampered.json python receipt_gate.py

python -m unittest tests.test_receipt_gate -v
```

Fixtures and schemas under `fixtures/verification-receipt/` are vendored from
`Therealdk8890/DProvenanceKit` main (Phase 1C goldens) — see
`fixtures/verification-receipt/SYNC_SOURCE.md`.
Do not invent a second status vocabulary or expand step types beyond
`evidence | extract | verify | claim`.

The receipt gate **complements** the path-regression gate (`gate-mode: path`);
it does not replace it.

## Recommended pins

- **Action:** pin to a **commit SHA** (preferred for supply-chain review) or a
  release tag. Avoid floating `@main`.
  ```yaml
  uses: Therealdk8890/dprovenancekit-action@93555e4e05ebd9bdbb181eebcc7163528fa70d08   # v1.2.2
  # uses: Therealdk8890/dprovenancekit-action@v1.2.2      # exact release
  # uses: Therealdk8890/dprovenancekit-action@v1          # floating major, can move
  ```
- `v1.2.0` is the first release with `gate-mode: receipt`, the Regression
  Intelligence outputs, and the `dprovenancekit==0.10.0` default. `v1.1.2` and
  earlier support path mode only.
- **PyPI package:** the Action default `install-spec` is
  **`dprovenancekit==0.11.0`** (core gate; crypto extra not required for gating).
  Override only for deliberate upgrades.

## Usage

```yaml
name: decision-path-regression
on: pull_request

permissions:
  contents: read
  pull-requests: write   # required for the PR comment

jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Produce a SQLite trace database with your golden + candidate runs.
      # (Record the candidate from this PR; restore/fetch the golden baseline.)
      - name: Record traces
        run: python scripts/record_traces.py   # your script; writes traces.sqlite

      - name: Regression gate
        uses: Therealdk8890/dprovenancekit-action@v1
        with:
          db-path: traces.sqlite
          golden-context: golden        # newest run recorded with this context id
          candidate-context: candidate  # (or pass golden-run-id / candidate-run-id)
          max-level: none          # strict: any divergence fails
          # allow-divergent: true  # tolerate per-step changes, gate only on severity
          # install-spec: dprovenancekit==0.11.0   # already the Action default
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `gate-mode` | `path` | `path` (decision-path regression) or `receipt` (Verification Receipt). |
| `receipt-path` | `""` | Path to a VerificationReceipt JSON. Required when `gate-mode=receipt`. |
| `invariant-path` | vendored `claim-path-v1` | Path to a VerificationInvariant JSON (receipt mode). |
| `fail-on-receipt-statuses` | `incomplete,tampered` | Receipt statuses that fail the job (receipt mode). |
| `fail-on-receipt` | `true` | Fail the job when receipt status is in `fail-on-receipt-statuses`. |
| `db-path` | `""` (required for `path`) | SQLite trace database holding both runs. |
| `golden-db` | `db-path` | SQLite db holding the golden run, if separate (e.g. a restored baseline). |
| `candidate-db` | `db-path` | SQLite db holding the candidate run, if separate. |
| `golden-run-id` | `""` | Run id of the golden (known-good) trace. Provide this **or** `golden-context`. |
| `candidate-run-id` | `""` | Run id of the candidate trace to gate. Provide this **or** `candidate-context`. |
| `golden-context` | `""` | Select the newest run with this context id as the golden — no run-id extraction needed. A context with no matching run fails the gate step loudly instead of silently passing. |
| `candidate-context` | `""` | Select the newest run with this context id as the candidate. Anomaly rules resolve it the same way. |
| `max-level` | `none` | Worst severity that still passes: `none` \| `low` \| `medium` \| `high`. |
| `allow-divergent` | `false` | Tolerate per-step changes; gate only on severity. |
| `fail-on-regression` | `true` | Fail the job when a regression is detected. |
| `comment` | `true` | Post a sticky summary comment on the PR. |
| `anomaly-rules` | `""` | Path to a JSON rules config. When set, runs the out-of-the-box anomaly rules over the candidate run. |
| `fail-on-anomaly` | `false` | Fail the job when an anomaly rule fires. |
| `install-spec` | `dprovenancekit==0.11.0` | pip requirement to install the gate from (pin a version or point at a VCS URL). |
| `python-version` | `3.x` | Python to set up. |
| `cloud-mode` | `off` | Customer **BYO** cloud ingest only: `off` \| `optional` \| `required`. There is **no** DProvenanceKit-hosted service. |
| `cloud-url` | `""` | Customer-supplied cloud base URL. **Required** when `cloud-mode` is not `off` (fail closed if empty — no default host). Must be `https://` (plain `http://` is accepted only for `localhost`). |
| `cloud-api-key` | `""` | API key for BYO cloud ingestion. Pass it via a GitHub Actions secret, never a literal value. The action masks it before other steps run. |
| `project-id` | `""` | Project ID for BYO cloud ingest. |
| `promote-baseline` | `false` | If true and the gate passes, attempt BYO baseline promotion (still requires `cloud-url` + key + project). |
| `default-branch` | `main` | Default branch name used to enforce baseline promotion eligibility. |
| `artifacts` | `[]` | JSON array of artifacts to attach to an ingested run. |
| `artifact-paths` | `[]` | JSON array of paths to upload to the BYO cloud endpoint. |
| `upload-trace-database` | `false` | Upload the SQLite trace database as a CI artifact. |
| `github-token` | `${{ github.token }}` | Token used to post the comment. |

### Cloud credential handling

When cloud ingest is enabled, pass the API key through the calling workflow's secret context:

```yaml
with:
  cloud-mode: required
  cloud-url: ${{ vars.DPROV_CLOUD_URL }}
  cloud-api-key: ${{ secrets.DPROV_CLOUD_API_KEY }}
  project-id: ${{ vars.DPROV_PROJECT_ID }}
```

Do not hard-code credentials in workflow YAML or pass them as ordinary literal inputs. The composite action registers a non-empty key with GitHub Actions masking before its other steps run. Masking is a defense-in-depth log safeguard, not a substitute for storing the key as a secret.

## Outputs

| Output | Description |
| --- | --- |
| `passed` | `true` when the active gate passed. |
| `regression-level` | Engine-assessed severity (`none` \| `low` \| `medium` \| `high`) in path mode. |
| `summary` | Human-readable gate summary. |
| `report-json` | Full gate report as a JSON string, including `regression_intelligence` when path mode runs. |
| `finding-count` | Number of engine-reported divergences in path mode. |
| `findings-json` | Versioned `dpk.regression-intelligence.v1` findings, reason codes, counts, and review flag. |
| `anomaly-count` | Number of anomalies the rules fired on (`0` when `anomaly-rules` is unset). |
| `anomalies-json` | Anomaly findings as a JSON string (`{}` when `anomaly-rules` is unset). |
| `receipt-status` | Recomputed status (`verified` \| `incomplete` \| `tampered`) in receipt mode. |
| `receipt-reason` | Short reason for the recomputed status. |
| `receipt-invariant-id` | Invariant id used for evaluation. |

## Cloud ingest (customer BYO only)

Public DProvenanceKit docs do **not** offer a hosted cloud control plane. The
optional `cloud-*` inputs exist only so a customer can point the Action at
**their own** ingest endpoint.

- Default: `cloud-mode=off` — local gate only.
- If you set `cloud-mode` to `optional` or `required`, you **must** also set
  `cloud-url` to your endpoint. An empty/missing URL **fails closed** (exit 1);
  the Action will not invent `https://api.dprovenance.dev` or any other host.
- `cloud-url` must use `https://` because the API key is sent as a bearer
  token; `http://` is accepted only for `localhost` / loopback testing, and
  URLs with embedded credentials are rejected.
- `optional` still skips on missing API key / project id / transport errors
  (warn only); `required` fails the job on those failures.

## Regression Intelligence v1

Path mode adds a versioned `regression_intelligence` object to `report-json` and exposes
`finding-count` / `findings-json`. It normalizes the SDK gate's structured
`steps_by_change` output into stable reason codes (`STEP_REMOVED`, `STEP_ADDED`,
`STEP_REORDERED`, `AMBIGUOUS_ALIGNMENT`, and
`SEMANTIC_EQUIVALENCE_ACCEPTED`). It does not compare traces again, infer truth, or
override the SDK's verdict. Unknown future change kinds are retained as
`UNCLASSIFIED_CHANGE` and set `review_required=true`.

## Anomaly rules

Set `anomaly-rules` to a JSON config to also run the out-of-the-box rule library over the
candidate run. Findings surface as inline `::warning::` annotations and a job summary; set
`fail-on-anomaly: true` to also fail the job.

```json
{
  "rules": [
    { "type": "tool_drop", "required_step": "safety_check" },
    { "type": "looping", "step": "web_search", "max_repeats": 5 }
  ]
}
```

```yaml
      - uses: Therealdk8890/dprovenancekit-action@v1
        with:
          db-path: traces.sqlite
          golden-run-id: ${{ env.GOLDEN_RUN_ID }}
          candidate-run-id: ${{ env.CANDIDATE_RUN_ID }}
          anomaly-rules: .github/dprov-rules.json
          fail-on-anomaly: true
```

The same rules run anywhere without the action via `dprovenancekit anomalies --db traces.sqlite --rules rules.json [--run <id>] [--json]`.

## Baseline selection

The golden run usually comes from `main` and the candidate from the PR. Restore a baseline
database (built on `main`, cached or committed), record the PR's run into a separate database,
and select both by context id — no run-id extraction:

```yaml
      - uses: Therealdk8890/dprovenancekit-action@v1
        with:
          golden-db: baseline.sqlite
          candidate-db: candidate.sqlite
          db-path: candidate.sqlite      # still required; used as the shared default
          golden-context: my-agent       # newest my-agent run in baseline.sqlite
          candidate-context: my-agent    # newest my-agent run in candidate.sqlite
```

A context with no matching run fails the gate step loudly (exit 2) instead of silently passing.
For explicit id selection, `dprovenancekit runs --db <db> [--context <id>] [--latest]
[--format id | --json]` still lists or selects runs.

## Notes

- **Fork PRs:** `GITHUB_TOKEN` is read-only on pull requests from forks, so the comment step
  is skipped with a notice rather than failing the job. The gate verdict (and job
  pass/fail) is unaffected.
- The action reads databases in the standard type-erased format the library's stores produce.
