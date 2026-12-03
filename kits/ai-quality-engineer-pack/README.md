# AI Quality Engineer Pack: 4 Claude Code QA Skills

**Language:** Python + pytest  
**Works with:** Claude Code (fully tested), Codex CLI and Antigravity (tested), Gemini CLI, Cursor and Copilot (Agent Skills format, not fully tested). Install steps: [main README](../../README.md#install).  
**Demo before you buy:** [live demo reports](https://masud-dot.github.io/qa-agent-skills/#ai-quality-engineer-pack)
**Note:** deepeval-pytest-suite (default judge), promptfoo-ci-gate (recording) and mcp-server-test-suite (tool-selection evals) call the `claude` CLI, so use Claude Code for those parts.

## Title and tagline
**Title:** AI Quality Engineer Pack: 4 Claude Code QA Skills

**Tagline:** Check AI-written tests, evaluate LLM and RAG apps, gate prompt changes, and test MCP servers, all from pytest and CI.


## Long description

**Early access (v0.4.0).** The pack is still growing. All future skills added to this pack are included free. Planned, per the README: RAG golden sets, chatbot acceptance tests, agent trajectory tests and more. These are not built yet.

### The problem
AI writes tests fast, but green tests are not the same as good tests. And once your product contains an LLM, a RAG bot, a prompt or an MCP server, ordinary assertions do not tell you whether a change made things worse.

### What's inside
- **ai-test-verifier**: finds tests that cannot fail or check almost nothing (no assertion, `x == x`, mocking the code under test, swallowed exceptions), runs in-memory mutation testing that never edits your files, and gives a 0-100 trust score with a CI gate.
- **deepeval-pytest-suite**: builds a golden dataset for your LLM or RAG app and scores each answer with free deterministic checks plus DeepEval metrics (faithfulness, relevancy, contextual recall, hallucination, correctness), with a judge cache, a drift baseline and a CI workflow.
- **promptfoo-ci-gate**: compares your production prompt with a candidate on every model you ship, and blocks on critical-test failures, regressions, baseline drops, flaky results and cost, instead of one pass rate.
- **mcp-server-test-suite**: tests an MCP server through a real MCP client: smoke check, tool-definition lint, breaking-change snapshot, negative probes, an MCP Inspector cross-check and tool-selection evals.

Each skill ships with a runnable demo under `examples/` (verifierdemo, evaldemo, gatedemo, mcpdemo).

### Who it's for
QA engineers, SDETs and developers who review AI-generated tests, or who ship a feature built on an LLM, a prompt or an MCP server. It works on any pytest project and needs no other kit.

### Requirements
- Python 3.11+, pytest 8.3+, a Claude plan with skills enabled; Windows, macOS, Linux
- ai-test-verifier: standard library only. Optional: mutmut 3 (Linux, macOS or WSL)
- deepeval-pytest-suite: DeepEval 4.3+ and a judge (Claude Code itself with no API key, or an Anthropic, OpenAI, Azure, Gemini, Ollama, LiteLLM or Bedrock model)
- promptfoo-ci-gate: Node.js 20+ (promptfoo 0.126 via npm or npx) and PyYAML
- mcp-server-test-suite: official MCP Python SDK 2.3+ and jsonschema; Node.js 22+ for the Inspector cross-check; Claude Code to record tool-selection evals (CI replays them)

### How it was verified
From the README and CHANGELOG, measured on the bundled demos:
- ai-test-verifier: the AI-written demo suite (12 tests, all passing) scores trust 36/100 (D); the reviewed suite (31 tests) scores 99/100 (A). 101 verifier tests pass on Python 3.11 (Linux) and 3.12 (Windows, Linux).
- deepeval-pytest-suite: 88 of 88 checks pass on the clean demo app, and the README shows each of the 5 planted bugs being caught. 113 tests pass on Windows (Python 3.12); on Linux (3.11) 112 pass and 1 skips.
- promptfoo-ci-gate: 48/48 on the final candidate run. 100 tests pass on both Windows (Python 3.12, Node 26) and Linux (Python 3.11, Node 22).
- mcp-server-test-suite: 212 tests pass on both Windows and Linux (45 MCP, 136 unit, 31 end-to-end). Clean server: pytest 45/45, smoke 33/33, Inspector 14/14, tool selection 25/25 on both models.
- Judge and model answers are recorded, so the demos replay in CI with no key. The README gives list-price costs for first recordings (for example about $0.03 for the eval demo).


## What's in the zip
- `README.md`, `QUICKSTART.md`, `CHANGELOG.md`
- `SUPPORT.md` and `LICENSE.md`
- `.claude-plugin/plugin.json` (version 0.4.0)
- `skills/` with 4 folders: ai-test-verifier, deepeval-pytest-suite, mcp-server-test-suite, promptfoo-ci-gate
- `scripts/` (`doctor.py`, `package.py`)
- `examples/` with 4 demos (verifierdemo, evaldemo, gatedemo, mcpdemo; gatedemo and mcpdemo need one `npm ci`)


## Tags / keywords
ai-testing, llm-evaluation, deepeval, promptfoo, mcp, rag, mutation-testing, pytest, claude-code, qa, prompt-regression, ci-gate


## FAQ
**Do I need an API key?**
Not necessarily. The README says judges and models can run through Claude Code with your login (no API key), or through other providers you configure. Recorded answers let CI replay without a key.

**Which skills are planned but not built?**
The README names RAG golden sets, chatbot acceptance tests and agent trajectory tests. They are not in v0.4.0. Early-access buyers get them free when released.

**Do you offer refunds?**
Refund terms are in SUPPORT.md inside the zip. Read it before you buy; this listing does not add to or change it. License terms are in LICENSE.md.

**Which Claude Code version do I need?**
The README does not state a minimum Claude Code version. It says you need a Claude plan with skills enabled, and it installs through the `/plugin marketplace add` and `/plugin install` commands. For the Claude app (claude.ai) it describes another route: run `python scripts/package.py`, then upload each zip from `dist/skills/`. Some features call `claude -p` (headless Claude Code) as the judge or host, so Claude Code must be installed and logged in for those. If `/plugin` is not available, update Claude Code first.

**How do I get support?**
SUPPORT.md covers support and updates. Contact details and terms are whatever that file says.


## Get it

Available on Agensi (link coming soon). Questions: open an issue in this repo.
