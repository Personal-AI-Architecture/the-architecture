# Personal AI Architecture — Roadmap

**An open blueprint for building personal AI systems you own and control, without lock-in.**

The Personal AI Architecture (PAA) is an MIT-licensed collection of specifications, open contracts, conformance tests, and a starter template that anyone can use to build a user-owned AI system.

## Where PAA Fits In

Building an open, user-owned AI network requires three layers:

1. **The [Five-Phase Roadmap](https://davewaring.com/roadmap/)** defines the vision and how we get there.
2. **The Personal AI Architecture** defines the minimum architectural requirements needed at each phase to preserve ownership, interoperability, and freedom from lock-in.
3. **Implementations like [BrainDrive](https://github.com/BrainDriveAI/BrainDrive)** turn the blueprint into working products. See [BrainDrive's Roadmap](https://github.com/BrainDriveAI/BrainDrive/blob/main/ROADMAP.md).

PAA stays focused on architecture. Products, interfaces, hosting, and end-user features belong to implementations.

## How We Adopt Open Standards

We build on existing open standards wherever possible, while ensuring owners remain free to replace them.

1. **Explore** — Research and debate emerging standards in [PAA GitHub Discussions](https://github.com/Personal-AI-Architecture/the-architecture/discussions).
2. **Prove** — Test them in BrainDrive and other independent implementations.
3. **Adopt** — Document the minimum adapter patterns and conformance requirements needed to support them without lock-in.

## The Five-Phase Roadmap

| Phase | What PAA Delivers | Status |
|---|---|---|
| **1. Own** | A personal AI foundation free from lock-in | ✅ v1.1 Shipped |
| **2. Benefit** | Portable skills, tools, and capabilities | 🟡 In Progress |
| **3. Connect** | Secure connections, interactive apps, and autonomous agents | Next |
| **4. Earn** | Open discovery, collaboration, and direct commerce | Vision |
| **5. Decentralize** | Independent, community-led governance | Vision |

## Phase 1 — Own

**Own your AI. Keep your data. Replace everything else.**

*v1.1 Shipped*

Ownership starts with an architecture that keeps you free to change any part of your AI system, including the architecture itself.

- **Four independent components** — Your Memory, Agent Loop, Gateway, and Auth.
- **Your Memory at the center** — Stored in open formats, readable and portable even when your AI is offline. Everything depends on Your Memory. Your Memory depends on nothing.
- **Two open APIs** — Gateway API and Model API, with user-owned adapters that prevent lock-in to vendors, platforms, or protocols.
- **Contracts and conformance tests** — Language-independent specifications and checks that verify components can be replaced independently.
- **Working code** — A [TypeScript starter template](https://github.com/Personal-AI-Architecture/ts-architecture-template) and [BrainDrive](https://github.com/BrainDriveAI/BrainDrive), the first working implementation.

**Open questions**

- Where could hidden dependencies still create lock-in?
- How can owners sync Your Memory across devices without depending on a proprietary cloud?

## Phase 2 — Benefit

**Build a capability once. Use it across any compatible AI system.**

*In Progress*

User-owned AI must be as useful and easy to extend as closed platforms. Every capability built for one system should strengthen the entire open network.

- **Open standards** — User-owned adapters for MCP, Agent Plugins, and Agent Skills.
- **Portable capabilities** — Rules for storing skills, tools, scripts, and workflows in Your Memory independently of any implementation.
- **Portability tests** — Verify that capabilities move between compatible systems.

Builders create the capabilities. PAA defines how they remain portable.

**Open questions**

- Where do existing standards fall short on memory access, permissions, and credentials?
- How can capabilities declare what they need from Your Memory across different implementations?
- Which emerging standards should we evaluate next?

## Phase 3 — Connect

**Give your AI the power to act on your behalf while keeping you in control.**

*Next*

Connecting AI to apps, accounts, and other agents creates enormous value. It also introduces new security risks and opportunities for lock-in.

- **Interactive apps** — Sandboxing rules for safely running apps such as MCP Apps alongside Your Memory.
- **Owner-controlled connections** — Portable, revocable credentials and OAuth permissions that remain under your control.
- **AI-to-AI communication** — Open protocols for independent AI systems and agents to discover, authenticate, and communicate with each other.
- **Autonomous agents** — Enforceable permissions, delegation rules, approvals, and spending limits for scheduled and unattended work.

**Open questions**

- How can owners switch AI systems without rebuilding every connection?
- How should permissions work when agents act independently or delegate tasks?
- How do we safely isolate interactive apps from private data and external networks?

## Phase 4 — Earn

**Let builders earn directly from the people they serve.**

*Vision*

An open AI network needs an open economy where owners and builders can find each other, collaborate, and transact without centralized gatekeepers or mandatory platform fees.

- **Open discovery** — Find and verify capabilities without relying on a centralized app store.
- **Cross-system collaboration** — Share information across independent AI systems with clear ownership, attribution, and revocable access.
- **Direct commerce** — Support open payment and agent-to-agent negotiation protocols through user-owned adapters.

PAA will neither operate a marketplace nor set prices or collect transaction fees.

**Open questions**

- Which open discovery, identity, and payment protocols are ready for adoption?
- How do we prevent discovery from becoming another centralized point of control?

## Phase 5 — Decentralize

**Ensure the open AI network outlives any individual company, founder, or team.**

*Vision*

Open licensing is the first step. Lasting independence requires shared governance and stewardship.

- **Open governance** — A transparent community process for proposing, reviewing, and evolving the architecture.
- **Distributed stewardship** — Independent maintainers across competing implementations jointly manage the blueprint, conformance tests, and certification.

**Open questions**

- How do we transition to independent governance without slowing development?
- How do we ensure interoperability without burdening builders with unnecessary bureaucracy?

---

## Challenge This Roadmap

**The open network is the project. No single team has all the answers.**

Point your AI at this repository and roadmap. Tell us where we're wrong, what standards we've overlooked, where lock-in could creep back in, or what you would do differently.

- **Join the conversation** — [Personal AI Architecture](https://personalaiarchitecture.org) · [GitHub Discussions](https://github.com/Personal-AI-Architecture/the-architecture/discussions)
- **Explore the blueprint** — [Architecture Overview](architecture/overview.md) · [Contracts](contracts/) · [Conformance Tests](conformance/)
- **Start building** — [TypeScript Template](https://github.com/Personal-AI-Architecture/ts-architecture-template) · [Contributing Guide](CONTRIBUTING.md)
- **Follow the first implementation** — [BrainDrive Roadmap](https://github.com/BrainDriveAI/BrainDrive/blob/main/ROADMAP.md)

---

*An open blueprint for a future where the power of AI belongs to the people.*
