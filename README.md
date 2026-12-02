# QA Agent Skills

Claude Code skill kits for QA engineers working in Python: Playwright + pytest UI and API testing, migration, contract and performance testing, and AI/LLM quality engineering.

Each skill is checked against a real demo project before it ships. That includes negative checks: bugs planted on purpose that the skill has to catch.

**Live demo reports:** https://masud-dot.github.io/qa-agent-skills/

This repo is the showcase: sales pages and the real demo reports. The skills themselves are sold on Agensi (links coming soon).

## Available now

| Kit | Skills | Status |
|---|---|---|
| [QA Playwright Pytest Kit](kits/qa-playwright-pytest-kit-v1.0.0/README.md) | qa-setup-framework, qa-page-objects, qa-ui-tests, qa-api-tests, qa-flaky-fix, qa-test-review, qa-ci-pipeline | v1.0.0, complete |
| [QA Playwright Pytest Kit Pro](kits/qa-playwright-pytest-kit-pro/README.md) | qa-auth-state, qa-test-data-factory, qa-network-mocking, qa-visual-regression, qa-a11y-axe-pytest, qa-trace-triage, qa-reporting-allure, qa-parallel-sharding, qa-playwright-agents-python | v0.9.0, early access |
| [AI Quality Engineer Pack](kits/ai-quality-engineer-pack/README.md) | ai-test-verifier, deepeval-pytest-suite, promptfoo-ci-gate, mcp-server-test-suite | v0.4.0, early access |
| [QA Migration Pack](kits/qa-migration-pack/README.md) | selenium-to-playwright | v0.1.0, early access |
| [QA API & Contract Pack](kits/qa-api-contract-pack/README.md) | pact-contract-tests | v0.1.0, early access |
| [QA Performance & Release Pack](kits/qa-performance-release-pack/README.md) | k6-script-generator | v0.1.0, early access |

Early access: if you buy a pack now, every skill added to it later is included free.

## How each skill was verified (demo runs)

| Skill | Demo result |
|---|---|
| qa-auth-state | 41 passed; cold/warm login, parallel workers, revoked session, wrong password checked |
| qa-test-data-factory | 37 passed; crash cleanup, lost ledger, PII checks |
| qa-network-mocking | 91 passed; backend down, chaos faults, HAR record and replay with secrets redacted |
| qa-visual-regression | 84 passed on Windows and in Docker; 6 planted CSS bugs all caught |
| qa-a11y-axe-pytest | 102 passed; 13 planted accessibility bugs each caught by the expected rule |
| qa-trace-triage | 31 passed; 10 failure drills, each classified as app bug, test bug or environment |
| qa-reporting-allure | 82 passed; Allure 2 and 3 history, flaky tests named, Slack/Teams summaries |
| qa-parallel-sharding | 42-test suite from 23 s serial to 10 s; balanced shards, unsafe tests isolated |
| qa-playwright-agents-python | Real planner/generator/healer runs; generated tests pass and catch planted changes |
| ai-test-verifier | Weak suite scores trust 36 (D), reviewed suite 99 (A); mutation testing included |
| deepeval-pytest-suite | 113 passed; 5 planted answer bugs (hallucination, bad retrieval, ...) caught |
| promptfoo-ci-gate | 100 passed; gate blocks a regression that promptfoo's own pass-rate threshold lets through |
| mcp-server-test-suite | 212 passed; 4 test layers incl. MCP Inspector, 8 planted server bugs |
| selenium-to-playwright | 144 passed incl. real Selenium run; migrated suite 71 s to 9 s with same results |
| pact-contract-tests | 71 passed; real Pact Broker, can-i-deploy blocks a breaking provider change |
| k6-script-generator | 75 passed with k6; slow endpoint and error spike drills fail the thresholds |

## Upcoming

Planned skills, added to their packs as they are finished:

- **Pro kit:** qa-bdd-pytest-bdd, ci-pipeline-variants (Jenkins, GitLab CI, Azure DevOps)
- **Migration pack:** cypress-to-playwright, postman-to-pytest, manual-cases-to-automation, locator-modernizer
- **API & contract pack:** openapi-schema-tests, graphql-api-tests, grpc-api-tests, db-validation-tests, api-security-smoke, service-virtualization
- **Performance & release pack:** jmeter-to-k6, locust-load-tests, perf-results-analyzer, web-vitals-budget, xray-testrail-sync, bug-report-writer, release-readiness-report, flake-quarantine-manager, test-impact-selection
- **AI quality engineer pack:** rag-golden-set-builder, llm-red-team-basics, chatbot-acceptance-tests, agent-trajectory-tests, playwright-mcp-explorer
- **Mobile pack (new):** appium-python-framework, appium-flaky-fix, cloud-grid-config, mobile-web-emulation
- **Test design pack (new):** story-to-test-cases (free), risk-based-test-plan, exploratory-charters (free), suite-health-audit

Watch or star this repo to hear when they land.

## Questions

Open an issue in this repo.

Copyright (c) 2026 Masud Mondal. The demo reports and sales pages are here for evaluation only. The skills are sold under the license that ships in each kit.
