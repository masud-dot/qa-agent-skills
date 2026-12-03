# QA Migration Pack: Selenium to Playwright (Python)

**Language:** Python + pytest  
**Works with:** Claude Code (fully tested), Codex CLI and Antigravity (tested), Gemini CLI, Cursor and Copilot (Agent Skills format, not fully tested). Install steps: [main README](../../README.md#install).  
**Demo before you buy:** [live demo reports](https://masud-dot.github.io/qa-agent-skills/#qa-migration-pack)

## Title and tagline
**Title:** QA Migration Pack: Selenium to Playwright (Python)

**Tagline:** Convert a Selenium Python suite to Playwright + pytest in slices, and prove the new suite catches the same bugs.


## Long description

**Early access (v0.1.0).** The pack is still growing. All future skills added to this pack are included free. Planned, per the README: Cypress to Playwright, Postman to pytest, manual test cases to automation, and a locator modernizer. These are not built yet.

### The problem
Moving a legacy Selenium suite to Playwright is risky. Rewriting by hand is slow, a big-bang switch can silently lose coverage, and nobody can say whether the new suite still catches what the old one did.

### What's inside
- **selenium-to-playwright**:
  - `scan` inventories Python and Java suites and produces a migration plan: blockers, file order, percent automatic, effort.
  - `convert` rewrites Selenium 3/4 Python into Playwright sync API in a new folder (your sources are never edited): locators, waits to `expect()`, asserts to web-first assertions, `Select`, `ActionChains`, sleeps removed. It leaves `# TODO(migrate)` where a person must decide (iframes, windows, dialogs, Grid).
  - `check` is a CI gate for leftovers (TODO markers, selenium imports, sleeps).
  - `parity` compares old and new tests one by one from JUnit XML and flags tests that stopped catching failures.

The demo, `examples/migrationdemo/`, has a shop with a real Selenium suite, the converted and finished Playwright versions, and a Java/TestNG sample.

### Who it's for
QA engineers and SDETs with a Selenium Python suite (pytest or unittest) to retire, and teams that need to plan a Java (TestNG/JUnit) migration. Java suites are planned, not converted.

### Requirements
- Python 3.11+
- Playwright 1.56+ with pytest-playwright for the new suite
- A Claude plan with skills enabled
- Windows, macOS or Linux
- The migrator uses only the standard library. Keep Selenium installed until the last slice is retired.

### How it was verified
From the README and CHANGELOG, measured on the bundled demo:
- Legacy Selenium 4 suite: 16 passed in 72 s.
- `convert`: 86 conversions and 8 TODOs. The converted code with no manual edits passes 13 of 16, and the 3 failures are exactly the 3 TODO places.
- Finished Playwright suite: 16 passed in 9 s; `check --strict` reports 0 findings.
- `parity`: same-pass 16, exit 0. With a planted bug in both suites: same-fail 1, same-pass 15. With a deliberately weakened migrated test: `missed-failure`, exit 1.
- `scan`: 17 tests (15 Python + 2 Java), 91% automatic.
- 144 tests for the migrator itself, including both suites end to end.


## What's in the zip
- `README.md`, `QUICKSTART.md`, `CHANGELOG.md`
- `SUPPORT.md` and `LICENSE.md`
- `.claude-plugin/plugin.json` (version 0.1.0)
- `skills/selenium-to-playwright/`
- `scripts/` (`doctor.py`, `package.py`)
- `examples/migrationdemo/` (Selenium suite, converted and finished Playwright suites, Java/TestNG sample)


## Tags / keywords
selenium, playwright, migration, pytest, test-automation, claude-code, qa, selenium-grid, page-objects, webdriver, python, test-parity


## FAQ
**Does it convert Java Selenium tests?**
No. The README says it plans Java suites (TestNG/JUnit) and converts Selenium Python.

**Will it convert everything automatically?**
No. It leaves TODO markers where a person must decide (iframes, new windows, dialogs). On the demo, unedited output passed 13 of 16 tests, and the 3 failures were exactly the TODO places.

**Do you offer refunds?**
Refund terms are in SUPPORT.md inside the zip. Read it before you buy; this listing does not add to or change it. License terms are in LICENSE.md.

**Which Claude Code version do I need?**
The README does not state a minimum Claude Code version. It says you need a Claude plan with skills enabled, and it installs through the `/plugin marketplace add` and `/plugin install` commands. For the Claude app (claude.ai) it describes another route: run `python scripts/package.py`, then upload each zip from `dist/skills/`. If `/plugin` is not available in your Claude Code, update Claude Code first.

**How do I get support?**
SUPPORT.md covers support and updates. Contact details and terms are whatever that file says.


## Get it

Available on Agensi (link coming soon). Questions: open an issue in this repo.
