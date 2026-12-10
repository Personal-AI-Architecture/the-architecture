# Personal AI Architecture

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Own your AI.** An open blueprint for building personal AI systems you own. Keep your memory, swap everything else.

We will soon rely on personal AI systems in every area of our lives. We should own them, so they always work in our interest, and the wealth AI creates flows far and wide instead of to a few Big Tech platforms.

<p align="center">
  <img src="assets/readme-hero.svg" alt="Your Memory (conversations, settings, skills, agent instructions and tool preferences, in files you own) stays under your control, while models, interfaces and tools can be swapped freely." width="680">
</p>

<p align="center">
  <a href="https://personalaiarchitecture.org">Website</a> · <a href="ROADMAP.md">Roadmap</a> · <a href="#language-templates">Language templates</a> · <a href="https://github.com/Personal-AI-Architecture/the-architecture/discussions">Discussions</a>
</p>

## What this is

Not an app, and not a framework you install. A blueprint, plus a starter kit to build from.

- **The specification** ([`personal-ai-architecture-spec.md`](spec/personal-ai-architecture-spec.md)): what every PAA system must promise, including product stories, with [known gaps](spec/personal-ai-architecture-gaps.md) tracked separately.
- **The architecture** ([`overview.md`](architecture/overview.md)): how the system works, its principles, decisions, component specifications, and explanatory background.
- **Contracts** ([`contracts/`](contracts/)): the interoperable OpenAPI and JSON Schema shapes, plus canonical examples. Adapters translate other formats at the PAA boundary.
- **Conformance** ([`conformance/`](conformance/)): language-neutral checks and [proof routes by criterion](conformance/acceptance-criteria.md). Pin the specification revision and record what passed, failed or still needs proof.
- **Outside adapters:** D201 requires an owned adapter, including a pass-through, for each active outside provider, foreign client format and external tool source. Native Gateway API clients and owner-controlled internal boundaries need no extra adapter; [ARCH-23](conformance/arch-tests.md#arch-23-outside-connections-cross-owned-adapters) states the check.
- **Language templates:** active development focuses on **[ts-architecture-template](https://github.com/Personal-AI-Architecture/ts-architecture-template)** (TypeScript reference starter) with earlier v1.0 starters in Python, Go, Rust and Java, all passing the [shared conformance validator](https://github.com/Personal-AI-Architecture/paa-conformance-validator) and native checks. Check each template's `paa.lock.json` against the latest release ([`v1.1`](https://github.com/Personal-AI-Architecture/the-architecture/releases/tag/v1.1)) before starting a new build; see [template readiness](maintainers/template-readiness-2026-10-23-followup.md) for exact verified commits and limits.

### Language templates

| Language | Starter | Status |
| --- | --- | --- |
| TypeScript | [ts-architecture-template](https://github.com/Personal-AI-Architecture/ts-architecture-template) | **Active reference template** |
| Python | [python-architecture-template](https://github.com/Personal-AI-Architecture/python-architecture-template) | v1.0 starter (community / paused) |
| Go | [go-architecture-template](https://github.com/Personal-AI-Architecture/go-architecture-template) | v1.0 starter (community / paused) |
| Rust | [rust-architecture-template](https://github.com/Personal-AI-Architecture/rust-architecture-template) | v1.0 starter (community / paused) |
| Java | [java-architecture-template](https://github.com/Personal-AI-Architecture/java-architecture-template) | v1.0 starter (community / paused) |

These are implementation starters, not qualified products. Each repository names the paths its tests exercise and the work needed for a complete deployment. Check its pin against PAA main before starting a new build.

Want to see a full worked example first? See [chat-with-my-docs-example](https://github.com/Personal-AI-Architecture/chat-with-my-docs-example) for an end-to-end local app built on the TypeScript template (with recorded interview, spec, build plan, source, and walkthrough). Historical v1.0 release verification notes live in [template readiness](maintainers/template-readiness-2026-10-23-followup.md).

## How it works

<p align="center">
  <img src="assets/readme-how-it-works.svg" alt="Interfaces connect through the Gateway API to the Gateway, which hands off to the Agent Loop. The Agent Loop calls models through the Model API and reaches Your Memory and other tools through tools. Auth checks every request." width="900">
</p>

Four components and two APIs:

| Part | What it does |
|------|--------------|
| [Your Memory](architecture/memory-spec.md) | All your data, in files you own. Everything else depends on it; it depends on nothing. |
| [Agent Loop](architecture/agent-loop-spec.md) | Calls the model, runs the tools it asks for, and repeats until the job is done. |
| [Gateway](architecture/gateway-spec.md) | One front door for every interface. Start on the web, pick up on your phone. |
| [Auth](architecture/auth-spec.md) | Controls who and what gets in. It checks every request and every tool call. |
| [Gateway API](contracts/openapi/gateway-api.yaml) | How interfaces connect. Anything that speaks it plugs in. |
| [Model API](contracts/openapi/model-api.yaml) | How models connect. Which model and provider to use is your preference; a failure never quietly switches either choice. |

## Start here

| I want to... | Start here |
|--------------|------------|
| Understand the architecture | [Architecture overview](architecture/overview.md) |
| See where PAA is headed | [Blueprint roadmap](ROADMAP.md) (five phases, open questions, and how open standards move through PAA) |
| Explore open standards research | [open-standards-research](https://github.com/Personal-AI-Architecture/open-standards-research) (94-entry neutral catalog of open protocols and frameworks) |
| Look up an unfamiliar term | [Decision glossary](maintainers/decision-glossary.md) |
| Build from a tested starter | [Choose a language template](#language-templates) ([current-main status](maintainers/template-readiness-2026-10-23-followup.md)) |
| Follow a worked example | [chat-with-my-docs-example](https://github.com/Personal-AI-Architecture/chat-with-my-docs-example) (end-to-end local build on the TypeScript starter) |
| Build with an AI coding agent | [AGENT.md](AGENT.md), [ts-architecture-template/AGENT.md](https://github.com/Personal-AI-Architecture/ts-architecture-template/blob/main/AGENT.md), and the [5-step agent prompt workflow](https://github.com/Personal-AI-Architecture/ts-architecture-template/blob/main/prompts/README.md) |
| Build one component | Its [architecture spec](architecture/), [contracts](contracts/) and [conformance checks](conformance/) |
| See what every system must promise | [Product spec](spec/personal-ai-architecture-spec.md) |
| Check my system conforms | [Conformance guide](conformance/) |
| Check for lock-in | [Lock-in gate](conformance/lockin-gate.md) |

To run this repository's Python contract and conformance checks, install the
declared dependencies first. The [conformance guide](conformance/README.md)
also provides a compatible dependency set for package indexes missing the
primary pin.

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r requirements-ci.txt
python3 scripts/check-contracts.py
python3 conformance/runner.py
```

## Built on PAA

[BrainDrive](https://braindrive.ai) is a personal AI assistant you own and control, built on all four PAA components by the team that wrote this architecture. Built something on PAA? [Share it in Discussions](https://github.com/Personal-AI-Architecture/the-architecture/discussions).

## Contributing

We welcome pull requests for documentation, contracts and specification improvements. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
