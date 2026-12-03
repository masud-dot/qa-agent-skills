# QA Performance & Release Pack: k6 Script Generator

**Language:** Python + pytest (tests any API/app)  
**Works with:** Claude Code (fully tested), Codex CLI and Antigravity (tested), Gemini CLI, Cursor and Copilot (Agent Skills format, not fully tested). Install steps: [main README](../../README.md#install).  
**Demo before you buy:** [live demo reports](https://masud-dot.github.io/qa-agent-skills/#qa-performance-release-pack)

## Title and tagline
**Title:** QA Performance & Release Pack: k6 Script Generator

**Tagline:** Generate k6 load tests from OpenAPI or a HAR file, with budgets that fail CI and name the endpoint that broke.


## Long description

**Early access (v0.1.0).** The pack is still growing. All future skills added to this pack are included free. Planned, per the README: JMeter to k6, Locust, results analysis, Web Vitals budgets, Xray/TestRail sync, bug reports, release readiness, flake quarantine and test impact selection. These are not built yet.

### The problem
Load tests are easy to write and easy to get wrong: thresholds that can never fail, averages instead of percentiles, tokens hard-coded from a recording, and a CI job that is green because k6 skipped a budget.

### What's inside
- **k6-script-generator**:
  - `openapi` and `har` commands generate k6 scripts from OpenAPI 3 / Swagger 2 or a browser HAR recording.
  - Smoke, load, stress, spike and soak profiles (open model), with per-endpoint p95 / p99 / error-rate thresholds from an SLO file.
  - Login in `setup()`, create -> read chaining, test data in SharedArray, HAR correlation of tokens and ids.
  - Secrets moved to environment variables, and a host allow-list.
  - A k6 lint with 13 rules for any script.
  - A runner that writes a Markdown verdict naming the endpoint, and fails on budgets k6 silently skips (NO DATA).
  - A pytest smoke gate and a GitHub Actions pipeline (PR smoke, nightly load).

The demo, `examples/perfdemo/`, has a Shop API with its OpenAPI spec, a checkout recorded with Playwright, planted slow and failing endpoints, and scripts with every k6 mistake.

### Who it's for
QA and performance engineers on Python teams who need load tests from an API spec or a recording, and a CI gate that can actually fail.

### Requirements
- k6 v1 or v2 (tested 1.8.3 and 2.4.0)
- Python 3.11+, pytest 8.3+, PyYAML for YAML specs
- A Claude plan with skills enabled
- Playwright only if you record HARs yourself
- Windows, macOS or Linux

### How it was verified
From the README and CHANGELOG, measured on the bundled demo with k6 2.4.0 and 1.8.3:
- Generated scripts are byte-identical to the committed ones. The HAR script keeps 5 API calls from 9 requests and leaves the password, token and email out of the script.
- Smoke and load runs pass on the healthy API.
- An endpoint slowed by 0.6 s fails and names only that endpoint (`p(95)<400 crossed (p(95)=601 ms)`). An endpoint failing 34% fails on its error-rate budget.
- A misspelled threshold tag makes k6 exit 0; the gate reports NO DATA and fails.
- `lint` on the smell scripts: 16 findings covering all 13 rules. Generated scripts: 0.
- 75 tests in the demo, including real k6 runs.


## What's in the zip
- `README.md`, `QUICKSTART.md`, `CHANGELOG.md`
- `SUPPORT.md` and `LICENSE.md`
- `.claude-plugin/plugin.json` (version 0.1.0)
- `skills/k6-script-generator/`
- `scripts/` (`doctor.py`, `package.py`)
- `examples/perfdemo/` (Shop API, OpenAPI spec, HAR, generated and smell scripts, 75 tests)
- The pytest smoke gate (`tests/perf/`), GitHub Actions workflow and `perf/slo.example.json` that the skill provides (see README)


## Tags / keywords
k6, load-testing, performance-testing, openapi, har, slo, pytest, github-actions, claude-code, qa, grafana-k6, api-testing


## FAQ
**Do I have to install k6?**
Yes. The README lists k6 v1 or v2 as a requirement (tested with 1.8.3 and 2.4.0).

**Can I turn a browser recording into a load test?**
Yes, from a HAR file. It keeps the busiest API origin, correlates tokens and ids, and moves credentials out of the script.

**Do you offer refunds?**
Refund terms are in SUPPORT.md inside the zip. Read it before you buy; this listing does not add to or change it. License terms are in LICENSE.md.

**Which Claude Code version do I need?**
The README does not state a minimum Claude Code version. It says you need a Claude plan with skills enabled, and it installs through the `/plugin marketplace add` and `/plugin install` commands. For the Claude app (claude.ai) it describes another route: run `python scripts/package.py`, then upload each zip from `dist/skills/`. If `/plugin` is not available in your Claude Code, update Claude Code first.

**How do I get support?**
SUPPORT.md covers support and updates. Contact details and terms are whatever that file says.


## Get it

Available on Agensi (link coming soon). Questions: open an issue in this repo.
