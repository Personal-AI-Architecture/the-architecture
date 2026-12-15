# Personal AI Architecture

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Own your AI.** An open blueprint for building personal AI systems you own. Keep your memory, swap everything else.

We will soon rely on personal AI systems in every area of our lives. We should own them, so they always work in our interest, and the wealth AI creates flows far and wide instead of to a few Big Tech platforms.

<p align="center">
  <img src="assets/readme-hero.svg" alt="Your Memory (conversations, settings, skills, agent instructions and tool preferences, in files you own) stays under your control, while models, interfaces and tools can be swapped freely." width="680">
</p>

<p align="center">
  <a href="https://personalaiarchitecture.org">Website</a> · <a href="ROADMAP.md">Roadmap</a> · <a href="https://github.com/Personal-AI-Architecture/ts-architecture-template">Starter template</a> · <a href="https://github.com/Personal-AI-Architecture/the-architecture/discussions">Discussions</a>
</p>

## What this is

The Personal AI Architecture (PAA) is a blueprint and starter kit for building user-owned AI systems, not an app or installable framework.

It includes:

- **Specification** ([`personal-ai-architecture-spec.md`](spec/personal-ai-architecture-spec.md)): Defines what every PAA system must deliver, with [known gaps](spec/personal-ai-architecture-gaps.md) tracked separately.
- **Architecture** ([`overview.md`](architecture/overview.md)): Defines how PAA systems are structured — components, principles, and design decisions.
- **Contracts** ([`contracts/`](contracts/)): Standard OpenAPI and JSON Schema definitions for interoperability.
- **Conformance** ([`conformance/`](conformance/)): Tests and [evidence requirements](conformance/acceptance-criteria.md) for verifying compliance.
- **Adapters** ([`ARCH-23`](conformance/arch-tests.md#arch-23-outside-connections-cross-owned-adapters)): Owner-controlled connections to external providers, clients, and tools.
- **Reference Starter:** [TypeScript reference starter](https://github.com/Personal-AI-Architecture/ts-architecture-template) verified with the [shared conformance validator](https://github.com/Personal-AI-Architecture/paa-conformance-validator).

**Getting started:** Start from the [TypeScript template](https://github.com/Personal-AI-Architecture/ts-architecture-template) (or inspect the worked example in [chat-with-my-docs-example](https://github.com/Personal-AI-Architecture/chat-with-my-docs-example)), verify its `paa.lock.json` against the latest release ([`v1.1`](https://github.com/Personal-AI-Architecture/the-architecture/releases/tag/v1.1)), and run the conformance tests.

## How a PAA system works

<p align="center">
  <img src="assets/readme-how-it-works.svg" alt="Interfaces connect through the Gateway API to the Gateway, which hands off to the Agent Loop. The Agent Loop calls models through the Model API and reaches Your Memory and other tools through tools. Auth checks every request." width="900">
</p>

Every system built on this blueprint separates into four components and two APIs:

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
| Build from a tested starter | [ts-architecture-template](https://github.com/Personal-AI-Architecture/ts-architecture-template) (TypeScript reference starter) |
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

[BrainDrive](https://github.com/BrainDriveAI/BrainDrive) ([braindrive.ai](https://www.braindrive.ai)) is an MIT-licensed personal AI system (currently in Developer Beta, extensible with Agent Plugins 1.0) built following this blueprint by the team that wrote it. Built something on PAA? [Share it in Discussions](https://github.com/Personal-AI-Architecture/the-architecture/discussions).

## Contributing

We welcome pull requests for documentation, contracts and specification improvements. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
