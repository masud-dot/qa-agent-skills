# QA Playwright Pytest Kit: 7 Claude Code Skills

**Language:** Python + pytest  
**Works with:** Claude Code (fully tested), Codex CLI and Antigravity (tested), Gemini CLI, Cursor and Copilot (Agent Skills format, not fully tested). Install steps: [main README](../../README.md#install).  
**Demo before you buy:** [live demo reports](https://masud-dot.github.io/qa-agent-skills/#qa-playwright-pytest-kit-v1.0.0)

## Title and tagline
**Title:** QA Playwright Pytest Kit: 7 Claude Code Skills

**Tagline:** Seven skills and a framework template that take a team from no automation to a cross-browser Playwright + Pytest pipeline.


## Long description

### The problem
Starting a Playwright + Pytest suite means a lot of small decisions: project layout, page objects, locators, fixtures, reporting, CI. Doing them ad hoc gives you tests that pass on one machine and flake in CI. Asking an AI assistant for tests without a structure gives you code nobody ran.

### What's inside
- **qa-setup-framework**: creates a running Playwright + Pytest project for your site, with page objects, UI and API tests, Allure reporting and CI.
- **qa-page-objects**: writes page classes for a page you describe, using stable, accessible locators.
- **qa-ui-tests**: turns acceptance criteria into a scenario table and independent, parametrised UI tests.
- **qa-api-tests**: writes CRUD, contract and negative API tests from an OpenAPI spec.
- **qa-flaky-fix**: finds the root cause of a test that fails only in CI, fixes it, and reports the before and after failure rate.
- **qa-ci-pipeline**: sets up a GitHub Actions pipeline: lint, a 3-browser matrix, published report.
- **qa-test-review**: reviews an existing suite and returns a prioritised fix table with file:line.

Also included: a generic framework template (POM, UI + API, Allure, pytest-html, xdist, GitHub Actions), `doctor.py` to check your machine, and `examples/saucedemo/`, a complete reference suite of 85 tests (UI + API, 3 browsers, Allure).

### How the skills behave
- Web-first assertions, no sleeps, isolated tests, secrets kept out of git.
- Every skill ends by verifying its own work (runs the tests, re-runs for flakiness) instead of handing you untested code.
- Missing config makes tests skip with a reason instead of failing with no explanation.
- `.env` files are loaded automatically (python-dotenv).

### Who it's for
QA engineers and SDETs starting or cleaning up a Python Playwright suite, and developers who own their own tests. It is the entry product: the other kits in this range build on the project it creates.

### Requirements
- Python 3.11+
- A Claude plan with skills enabled
- Windows, macOS or Linux
- The README gives no separate Playwright or pytest version minimums for this kit; they are installed into the generated project.

### How it was verified
The README and CHANGELOG state these facts, and nothing more:
- The kit ships `examples/saucedemo/`, a reference suite of 85 tests (UI + API, 3 browsers, Allure) built on the same template.
- `doctor.py` checks your environment, and `scripts/package.py` is a cross-platform packaging script.
- Each skill is written to run the tests it produces and re-run them to check for flakiness.

The README and CHANGELOG for this kit do not list pass or fail results for the 85 tests, so this listing does not either.


## What's in the zip
- `README.md`, `QUICKSTART.md`, `CHANGELOG.md`
- `SUPPORT.md` (support, updates, refund policy) and `LICENSE.md`
- `.claude-plugin/plugin.json` (Claude Code plugin manifest, version 1.0.0)
- `skills/` with 7 folders: qa-api-tests, qa-ci-pipeline, qa-flaky-fix, qa-page-objects, qa-setup-framework, qa-test-review, qa-ui-tests
- `scripts/` (`doctor.py`, `package.py`)
- `examples/saucedemo/` (85-test reference suite)


## Tags / keywords
playwright, pytest, qa, test-automation, claude-code, page-object-model, api-testing, flaky-tests, github-actions, allure, python, sdet


## FAQ
**Is this the same as the Pro kit?**
No. This kit is the base layer (framework, page objects, UI and API tests, flaky fixes, CI, review). The Pro kit is sold separately and adds advanced skills such as auth state, visual regression and accessibility. The Pro README says it works best on a project created with this kit.

**Do you offer refunds?**
Refund terms are in SUPPORT.md inside the zip. Read it before you buy; this listing does not add to or change it.

**What am I allowed to do with the files?**
See LICENSE.md in the zip for the license terms.

**Which Claude Code version do I need?**
The README does not state a minimum Claude Code version. It says you need a Claude plan with skills enabled, and it installs through the `/plugin marketplace add` and `/plugin install` commands. For the Claude app (claude.ai) it describes another route: run `python scripts/package.py`, then upload each zip from `dist/skills/` under Settings > Capabilities > Skills. If `/plugin` is not available in your Claude Code, update Claude Code first.

**How do I get support?**
SUPPORT.md covers support and updates. Contact details and terms are whatever that file says.


## Get it

Available on Agensi (link coming soon). Questions: open an issue in this repo.
