# QA API & Contract Pack: Pact Contract Testing

**Language:** Python + pytest (tests any API/app)  
**Works with:** Claude Code (fully tested), Codex CLI and Antigravity (tested), Gemini CLI, Cursor and Copilot (Agent Skills format, not fully tested). Install steps: [main README](../../README.md#install).  
**Demo before you buy:** [live demo reports](https://masud-dot.github.io/qa-agent-skills/#qa-api-contract-pack)

## Title and tagline
**Title:** QA API & Contract Pack: Pact Contract Testing

**Tagline:** Consumer-driven contract tests, a pact linter, field-usage impact and a can-i-deploy gate for Python and JS services.


## Long description

**Early access (v0.1.0).** The pack is still growing. All future skills added to this pack are included free. Planned, per the README: OpenAPI schema tests, GraphQL, gRPC, DB validation, API security smoke and service virtualization. These are not built yet.

### The problem
Teams ship API changes that break a consumer nobody remembered, and integration environments are too slow and flaky to catch it. Pact solves this, but the setup, the broker plumbing and the deploy gate are where teams give up.

### What's inside
- **pact-contract-tests**:
  - Consumer tests with pact-python 4 and pact-js v17: matchers and provider states.
  - Provider verification from files or a Pact Broker (selectors, pending pacts, WIP pacts, results published from CI).
  - A contract linter with 13 rules (real tokens, snapshot bodies, exact timestamps, missing states) that also lists the provider states you need to implement.
  - Field-usage impact: which consumers read a field, checked before you change it.
  - `publish`, `can-i-deploy` and `record-deployment` from a standard-library CLI, with no Ruby or Docker needed.
  - A local broker compose file and a GitHub Actions pipeline.

The demo, `examples/contractdemo/`, has a provider, a Python and a JavaScript consumer, planted breaking and safe changes, and a deliberately bad pact.

### Who it's for
QA engineers, SDETs and backend developers on microservices, where consumers can be tested in Python or JavaScript.

### Requirements
- Python 3.11+, pact-python 4.2+, pytest 8.3+
- A Claude plan with skills enabled
- JS consumers: Node 22+ and @pact-foundation/pact 17
- Broker: PactFlow, a self-hosted Pact Broker, or the included docker compose file. Everything except can-i-deploy works from files.
- Windows, macOS or Linux

### How it was verified
From the README and CHANGELOG, measured on the bundled demo:
- Python consumer: 6 interactions. JavaScript consumer: 3 interactions. Provider verification passes for both.
- A renamed field fails and names only checkout-web; a dropped field fails and names only admin-web; an additive field passes.
- `lint` on the demo pacts: 0 findings. On the bad pact: exit 1 with 4 high, 5 medium and 4 low findings.
- Against a real Pact Broker: can-i-deploy returns UNKNOWN before verification, YES after it, NO for the breaking provider version (`checkout-web -> orders-service: FAILED`) and YES for the additive one.
- 71 tests in the demo, including the full broker flow.


## What's in the zip
- `README.md`, `QUICKSTART.md`, `CHANGELOG.md`
- `SUPPORT.md` and `LICENSE.md`
- `.claude-plugin/plugin.json` (version 0.1.0)
- `skills/pact-contract-tests/`
- `scripts/` (`doctor.py`, `package.py`)
- `examples/contractdemo/` (provider, Python and JS consumers, bad pact, 71 tests)
- The local broker compose file and GitHub Actions workflow that the skill provides (see README)


## Tags / keywords
pact, contract-testing, api-testing, microservices, can-i-deploy, pact-broker, pytest, claude-code, qa, consumer-driven-contracts, pactflow, javascript


## FAQ
**Do I need a Pact Broker?**
No. The README says everything except can-i-deploy works from pact files. For can-i-deploy you need PactFlow, a self-hosted broker, or the included docker compose file.

**Does it need Ruby or Docker?**
Not for the CLI: publish, can-i-deploy and record-deployment run from a standard-library Python CLI. Docker is only needed if you use the included local broker compose file.

**Do you offer refunds?**
Refund terms are in SUPPORT.md inside the zip. Read it before you buy; this listing does not add to or change it. License terms are in LICENSE.md.

**Which Claude Code version do I need?**
The README does not state a minimum Claude Code version. It says you need a Claude plan with skills enabled, and it installs through the `/plugin marketplace add` and `/plugin install` commands. For the Claude app (claude.ai) it describes another route: run `python scripts/package.py`, then upload each zip from `dist/skills/`. If `/plugin` is not available in your Claude Code, update Claude Code first.

**How do I get support?**
SUPPORT.md covers support and updates. Contact details and terms are whatever that file says.


## Get it

Available on Agensi (link coming soon). Questions: open an issue in this repo.
