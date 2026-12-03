# QA Playwright Pytest Kit Pro: 9 Advanced Skills

**Language:** Python + pytest  
**Works with:** Claude Code (fully tested), Codex CLI and Antigravity (tested), Gemini CLI, Cursor and Copilot (Agent Skills format, not fully tested). Install steps: [main README](../../README.md#install).  
**Demo before you buy:** [live demo reports](https://masud-dot.github.io/qa-agent-skills/#qa-playwright-pytest-kit-pro)
**Note:** qa-playwright-agents-python needs Claude Code (it runs `claude -p --agent`).

## Title and tagline
**Title:** QA Playwright Pytest Kit Pro: 9 Advanced Skills

**Tagline:** Auth state, test data, trace triage, mocking, visual and a11y tests, reporting, sharding and Playwright agents for Python.


## Long description

**Early access (v0.9.0).** The kit is still growing. All future skills added to this kit are included free.

### The problem
A basic Playwright + Pytest suite works until it meets real conditions: every test logs in, tests share data and collide in parallel, nobody can tell an app bug from a test bug in a red CI run, screenshots are flaky, accessibility is untested, CI takes 40 minutes. Each of those is its own project.

### What's inside
- **qa-auth-state**: logs in once per role and reuses the session across tests and xdist workers, with MFA (TOTP), API tokens with refresh, and re-login when a session expires.
- **qa-test-data-factory**: creates synthetic, PII-safe data per test through your API, cleans it up in the right order, and sweeps records left by crashed runs.
- **qa-trace-triage**: reads Playwright traces and classifies each failure as app bug, test bug, environment or flaky, with evidence, a file:line fix or a bug draft.
- **qa-network-mocking**: one `net` fixture for stubs, errors, latency and offline cases, scrubbed HAR record/replay with drift checks, and chaos runs of an unchanged suite.
- **qa-visual-regression**: screenshot baselines per browser and OS (Python has no `toHaveScreenshot`), masks, tolerances, failures that name the changed element, and an approve/update workflow.
- **qa-a11y-axe-pytest**: axe-core WCAG 2.2 AA scans of every frame plus keyboard-trap, focus and reflow checks, a ticketed known-issues baseline with expiry dates, and a CI gate.
- **qa-reporting-allure**: screenshots, videos, traces and console errors of failed tests in Allure and pytest-html, failures labelled product/test/environment, run history, trends on GitHub Pages, Slack and Teams summaries.
- **qa-parallel-sharding**: CI shards balanced by recorded durations, a check that every test ran exactly once, shard plans for a time budget, and a lint and isolation runner for parallel-unsafe tests.
- **qa-playwright-agents-python**: Playwright's planner, generator and healer agents for pytest and page objects (an MCP server plus 3 Claude Code agents), with a heal guard that blocks deleted assertions, skips and sleeps.

Each skill ships with a runnable local demo under `examples/`. The demos need no internet or accounts.

### Who it's for
QA engineers and SDETs who already run Playwright + Pytest and are hitting one of the problems above. The README says it works best on a project created with the QA Playwright Pytest Kit, but each skill also explains how to fit an existing suite.

### Requirements
- Python 3.11+
- Playwright for Python 1.56+
- pytest 8.3+
- A Claude plan with skills enabled
- Windows, macOS or Linux

### How it was verified
All figures are from the kit's README and CHANGELOG, measured on its bundled demos:
- Demo test counts: authdemo 42, triagedemo 31, datademo 39, netdemo 92, visualdemo 84, a11ydemo 102, reportdemo 84, agentsdemo 85 kit tests, and sharddemo with a 42-test worker-safe suite plus 185 kit tests.
- qa-auth-state: 41 passed, 1 skipped on a cold run, with 4 xdist workers, and on a warm run with 0 real logins.
- qa-test-data-factory: with 4 workers, created 31, deleted 31, leaked 0. With every test run 3 times: 87 records, 0 duplicate-key errors.
- qa-trace-triage: 10 of 10 verdicts right on the demo's 10 failure drills.
- qa-visual-regression: all 6 planted CSS bugs caught; 30 of 30 screenshots identical across 4 workers x 3 repeats on a deliberately noisy page.
- qa-a11y-axe-pytest: each of 13 planted accessibility bugs fails the expected checks while the 7 functional tests still pass.
- qa-parallel-sharding: 42 tests took 23.3 s serial and 9.9 s with `-n 4`.
- qa-playwright-agents-python: real Claude Code runs on the demo, recorded in `examples/agentsdemo/agent_runs/`. For example, the planner produced 9 scenarios in 58 s at a stated $0.19, and the generator's 9 tests passed with 0 lint errors.
- Several CI workflows were run in the `playwright/python:v1.65.3-noble` Docker image and checked with actionlint, per the README.


## What's in the zip
- `README.md`, `QUICKSTART.md`, `CHANGELOG.md`
- `SUPPORT.md` and `LICENSE.md`
- `.claude-plugin/plugin.json` (version 0.9.0)
- `skills/` with 9 folders: qa-a11y-axe-pytest, qa-auth-state, qa-network-mocking, qa-parallel-sharding, qa-playwright-agents-python, qa-reporting-allure, qa-test-data-factory, qa-trace-triage, qa-visual-regression
- `scripts/` (`doctor.py`, `package.py`)
- `examples/` with 9 runnable demos (authdemo, triagedemo, datademo, netdemo, visualdemo, a11ydemo, reportdemo, sharddemo, agentsdemo)


## Tags / keywords
playwright, pytest, qa, claude-code, visual-regression, accessibility, axe-core, allure, test-sharding, flaky-tests, test-data, playwright-agents


## FAQ
**What does early access mean here?**
The kit is at v0.9.0 and still growing. Everything added later is included free. This listing names no unreleased skills because the README and CHANGELOG name none.

**Do I need the base kit?**
No, but the README says the skills work best on a project created with it (`qa-setup-framework`). Each skill also explains how to fit an existing suite.

**Do you offer refunds?**
Refund terms are in SUPPORT.md inside the zip. Read it before you buy; this listing does not add to or change it. License terms are in LICENSE.md.

**Which Claude Code version do I need?**
The README does not state a minimum Claude Code version. It says you need a Claude plan with skills enabled, and it installs through the `/plugin marketplace add` and `/plugin install` commands. For the Claude app (claude.ai) it describes another route: run `python scripts/package.py`, then upload each zip from `dist/skills/`. The agents skill uses an MCP server and Claude Code subagents, so use a current Claude Code. If `/plugin` is not available, update Claude Code first.

**How do I get support?**
SUPPORT.md covers support and updates. Contact details and terms are whatever that file says.


## Get it

Available on Agensi (link coming soon). Questions: open an issue in this repo.
