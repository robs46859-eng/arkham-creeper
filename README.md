# Cthulhu Daemon

A Python service that reviews signed GitHub events without running the code under review. A reviewer can trace a finding back to the delivery, commit and source hash.

## How I check the reviewer

A passing test against a well-behaved service can hide a weak check. I run the same 13 probes against a trusted fictional HTTP service and two deliberately faulty variants. The [rehearsal tests](tests/test_rehearse.py) compare probe IDs across runs and require the expected violations to appear.

| Fixture | Observed behavior in the saved run |
| --- | --- |
| Reference service | All 13 probes passed |
| Tenant checks bypassed | 3 tenant violations detected |
| Consent checks bypassed | 2 consent violations detected |

[Inspect the saved JSON](docs/demo/report.json) · [Read the submission](docs/SUBMISSION.md) · [View the measured report](https://cthulhu.arkhamprison.com/) · [CI runs](https://github.com/robs46859-eng/arkham-creeper/actions)

## From webhook to report

1. [Intake](creeper/ingress.py) checks the signature, repository and delivery identity before acknowledging durable storage in SQLite.
2. The worker [retrieves source at a specific commit](creeper/source.py) and [analyzes it as data](creeper/digest.py). Queue leases, retries and dead letters bound the work.
3. [Contract rehearsal](creeper/rehearse.py) runs separately against the trusted fixture. Optional local Gemma summaries cannot apply patches or lower rule-based findings.

[Design notes](docs/BIOMIMETIC_DESIGN.md) explain the role names. The [architecture guide](docs/ARCHITECTURE.md) covers trust boundaries.

## Measured evidence

**69 tests and 18 simulation checks passed locally** on Python 3.13 at `5f7b879` using the pinned dependencies and default simulation. The separate saved demonstration includes four fictional scenarios and local Gemma inference.

The report preserves model false positives and distinguishes saved results from live telemetry. This is not an accuracy benchmark, production security certification, or a measurement of human time saved.

## Run locally

Use Python 3.13 to reproduce the pinned run. For other supported Python versions, use `requirements.txt` to resolve compatible dependencies.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-verified.txt
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python -m creeper.simulate
```

Open `report.html` in the printed evidence directory; `report.json` contains the complete record. Each simulation needs a fresh directory. The default simulation uses IsolationForest only and requires no internet after dependency installation.

For measured Gemma reviews, install and start Ollama locally, then run:

```sh
ollama pull gemma3:1b
.venv/bin/python -m creeper.simulate --gemma-model gemma3:1b
```

Inference stays on `127.0.0.1:11434`; no hosted LLM API is used.

![Saved report with source review and rehearsal evidence](docs/assets/cthulhu-daemon-preview.jpg)

## Connect a repository

Set `CREEPER_REPOSITORIES` to exact comma-separated repository names and `CREEPER_WEBHOOK_SECRET` to a high-entropy secret of at least 32 characters. Keep credentials outside Git. Private repositories require a narrowly scoped read-only `CREEPER_GITHUB_TOKEN`. Set `CREEPER_GEMMA_MODEL=gemma3:1b` to enable Gemma in the worker.

Run the listener and worker separately against the same persistent state:

```sh
.venv/bin/python -m creeper listen --state .creeper --port 8787
.venv/bin/python -m creeper digest --state .creeper
```

Place the loopback listener behind an HTTPS reverse proxy. Configure a JSON GitHub webhook at `/webhooks/github` with the matching secret, subscribing to `push` and `pull_request`. Live delivery and source retrieval require network access. An acknowledgement confirms durable intake, not completed analysis.

## Safety boundaries

Captured source is examined as text, never imported or executed. The queue is not an OS sandbox, Gemma opinions are advisory, and no automatic patches or complete vulnerability detection are claimed. Virtual rehearsals execute only the trusted fictional fixture, not incoming code.

Keep private integrations, source snapshots, operational reports, and credentials outside the public repository. Separate installations need separate identities, secrets, allowlists, state, and report destinations.

## Documentation

- [Executive summary](docs/EXECUTIVE_SUMMARY.md) and [demo script](docs/DEMO_SCRIPT.md)
- [Architecture and limits](docs/ARCHITECTURE.md)
- [Beyond observability](docs/BEYOND_OBSERVABILITY.md)
- [Deployment](deploy/README.md) and [isolated Azure host](deploy/azure/README.md)

The report's basalt, teal, and violet theme uses embedded Cinzel, JetBrains Mono, and Space Mono fonts. It needs no JavaScript, analytics, or external font requests; [font licenses and source details](docs/fonts/README.md) accompany the assets.

## License

Application code is [MIT licensed](LICENSE). Scikit-learn retains its BSD license, embedded fonts retain the SIL Open Font License, and Gemma weights are governed separately by [Google's Gemma terms](https://ai.google.dev/gemma/terms).

The repository, package, and service identifiers retain `arkham-creeper` or `creeper` for compatibility; the project brand is **Cthulhu Daemon**.
