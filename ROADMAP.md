# Personal AI Architecture — Blueprint Roadmap

> **What the PAA open blueprint delivers across each of the five phases of the user-owned AI network.**

**The Personal AI Architecture (PAA) is an open blueprint—not an app, not a framework you install, and not a company's product.** It is an MIT-licensed collection of architecture specifications, open contracts, conformance checks, and starter templates that anyone can use to build a personal AI system without lock-in.

### PAA's Role in the Bigger Picture

Rebuilding an open, user-owned AI network filters down across three layers:

1. **The Big-Picture Vision & Five-Phase Roadmap** (*Own → Benefit → Connect → Earn → Decentralize*) — how the open user-owned AI network gets built (see **[The 5-Phase Roadmap](https://davewaring.com/roadmap/)**).
2. **The Open Blueprint (PAA — this repo)** — the lock-in-free architectural foundation. PAA never builds end-user apps, never runs a cloud, and never invents a proprietary format where a strong open standard exists. At every phase, PAA's sole job is to define the **minimum architectural boundaries, user-owned adapter patterns, and conformance checks** needed so implementations can execute that phase without re-introducing lock-in or breaking interoperability.
3. **Implementations (such as [BrainDrive](https://github.com/BrainDriveAI/BrainDrive))** — real products built *from* this blueprint for owners. For BrainDrive's concrete near-term product stages, see **[BrainDrive's Roadmap](https://github.com/BrainDriveAI/BrainDrive/blob/main/ROADMAP.md)**.

### How Open Standards Move Through PAA

- **Explore & debate candidate open standards** → [PAA Community Forum](https://github.com/Personal-AI-Architecture/the-architecture/discussions) *(open standards research, protocol comparisons, and flagging better emerging open protocols)*.
- **Prove in working code** → BrainDrive and other independent PAA implementations test candidate open standards in practice and report findings back to the forum.
- **Graduate into the blueprint** → Once proven, PAA documents only the **user-owned adapter pattern and conformance boundary** in this repo—keeping the blueprint small and high-signal.

---

## Blueprint Roadmap by Phase

| Big-Picture Phase | What the **PAA Blueprint** Delivers | Blueprint Status |
|---|---|---|
| **1. Own** | Lock-in-free core foundation: 4 components, 2 APIs behind user-owned adapters, open-format Memory, conformance checks, TypeScript reference starter | **v1.1 Shipped** |
| **2. Benefit** | Portable capability boundaries: adapter patterns & Memory rules for MCP, Agent Plugins, and Agent Skills open standards | **In Progress** |
| **3. Connect** | Safe external-action boundaries: sandbox isolation for interactive apps, owner-controlled OAuth/credential broker spec, scoped agent permissions | **Next** |
| **4. Earn** | Open interoperability profiles: capability discovery/verification, cross-system shared state with attribution, direct open commerce adapters | **Vision** |
| **5. Decentralize** | Independent stewardship: open RFC governance and community-run conformance certification across competing implementations | **Vision** |

---

## Phase 1: Own *(Blueprint v1.1 — Shipped)*

**The problem PAA solves here:** Today's AI systems trap your context and workflows inside a vendor platform or a monolithic open-source codebase. Without durable individual ownership of the core system, nothing built on top stays free.

**What PAA v1.1 delivers:**
- **Four isolated components:** *Your Memory*, *Agent Loop*, *Gateway*, and *Auth*.
- **Your Memory at the center:** Stored in open formats with zero dependencies, readable and movable with ordinary tools even if you turn the AI off. Everything depends on Your Memory; Your Memory depends on nothing.
- **Two open APIs behind user-owned adapters:** *Gateway API* and *Model API*—plus adapter conformance checks (`ARCH-23`) guaranteeing zero lock-in to any platform, vendor, open standard, or the architecture itself.
- **Language-neutral contracts & conformance suite:** OpenAPI/JSON Schema contracts and automated tests proving an implementation swaps parts without code rewrites.
- **Reference starter template:** Active TypeScript starter ([ts-architecture-template](https://github.com/Personal-AI-Architecture/ts-architecture-template)) with conformance checks and coding-agent workflow (earlier Python, Go, Rust, and Java v1.0 starters are currently private while development focuses on TypeScript).
- **Reference proof:** [BrainDrive](https://github.com/BrainDriveAI/BrainDrive) (MIT-licensed, proving the blueprint in a working system).

**Outside PAA's scope:** UI design, model opinions, hosting businesses, or end-user features.

**Open questions to challenge:**
- Are there hidden coupling points in v1.1's contracts or conformance checks that could still create subtle lock-in in real-world implementations?
- What is the cleanest multi-device sync boundary for Your Memory without forcing a proprietary cloud backend?

---

## Phase 2: Benefit *(In Progress)*

**The problem PAA solves here:** Ownership fails if user-owned AI is harder to extend or less useful than closed platforms. Capabilities must plug into Your Memory cleanly and run across *any* compatible AI system—so open-source effort compounds for one open network instead of splintering across isolated platforms.

**What PAA delivers in Phase 2:**
- **Open-standard adapter profiles:** Reference patterns and conformance guidance for integrating **MCP**, **Agent Plugins**, and **Agent Skills** open standards behind user-owned adapters.
- **Memory-native portability rules:** Clear boundaries for how portable packages (skills, tools, scripts, workflows) live inside Your Memory without tying an owner to one implementation's internals.
- **Portability checks:** Conformance criteria verifying that a capability installed or built in one PAA system moves cleanly to another compatible system.

**Outside PAA's scope:** Building domain-specific skills/Experts (implementations and independent builders own those) or inventing a proprietary PAA plugin format.

**Open questions to challenge:**
- Where do MCP, Agent Plugins, and Agent Skills still fall short on **Memory access, permissions, and secrets**—and what minimum contract gap should PAA or upstream open standards close?
- How should portable capabilities declare what parts of Your Memory they touch without coupling to one product's folder conventions?
- What other emerging open protocols should we be evaluating alongside MCP and Agent Plugins?

---

## Phase 3: Connect *(Next)*

**The problem PAA solves here:** Interactive apps, external accounts (email, calendar, web, APIs), and autonomous or scheduled agents unlock massive value—but they are also where both **security failures** and **new forms of lock-in** (non-portable OAuth tokens, opaque permissions, cloud-only runtimes) creep back in.

**What PAA delivers in Phase 3:**
- **Sandboxed app boundaries:** Architectural isolation rules and contracts for running focused interactive apps (such as MCP Apps) safely alongside Your Memory.
- **Owner-controlled connection broker spec:** Auth and credential boundary patterns where owners hold their own keys and OAuth grants—revocable anytime and portable when switching implementations.
- **Cross-system AI connections:** Open protocol boundaries allowing independent personal AI systems and external agents to discover, authenticate, and communicate safely without surrendering owner control.
- **Autonomous & scheduled execution contracts:** Enforceable least-privilege permission boundaries, sub-agent delegation rules, owner approval hooks, and hard spending caps for unattended work.

**Outside PAA's scope:** Specific SaaS integrations, hosted runtime services, or app UIs.

**Open questions to challenge:**
- **Connections as the new lock-in:** How should owner-held credential/OAuth brokers be specified so moving your personal AI doesn't require rebuilding every external integration from scratch?
- **Scoped agent permissions:** What is the simplest enforceable boundary when an agent delegates work to another agent or runs on a schedule while you're away?
- **Sandboxed UI boundaries:** What exact contract should sit between an untrusted interactive app and Your Memory / external network access?

---

## Phase 4: Earn *(Vision)*

**The problem PAA solves here:** Closed platforms win long-term if builders can't earn directly from serving AI owners. Once individual ownership (Phase 1) and safe, portable capabilities (Phases 2–3) exist across multiple implementations, the open network needs interoperability patterns so owners and builders can discover, collaborate, and transact without a centralized gatekeeper or 30% platform toll.

**What PAA delivers in Phase 4:**
- **Open discovery & verification profiles:** Patterns for discovering and verifying portable capabilities without creating a centralized app-store bottleneck.
- **Cross-system collaboration contracts:** Open protocol profiles allowing independently built personal AI systems to share state deliberately with clear owner authority, attribution, and revocation.
- **Open commerce adapter patterns:** Adapter-backed integration with emerging open payment and agent-to-agent negotiation protocols.

**Outside PAA's scope:** Operating a centralized marketplace, setting prices, or taking tolls.

**Open questions to challenge:**
- Which emerging open discovery, identity, and direct-payment protocols are mature enough to target—and which are still premature?
- How do we design open discovery so it never quietly re-centralizes into a new gatekeeper?

---

## Phase 5: Decentralize *(Vision)*

**The problem PAA solves here:** An open network cannot rely indefinitely on the team that first wrote its blueprint. MIT licensing starts in Phase 1, but lasting independence requires governance and conformance stewardship that outlive any single company.

**What PAA delivers in Phase 5:**
- **Open RFC governance:** Transparent community process for proposing, reviewing, and versioning architecture specs and open protocol profiles.
- **Distributed stewardship:** Independent maintainers across multiple conforming implementations stewarding the blueprint and conformance suite together.

**Open questions to challenge:**
- What lightweight governance structure keeps PAA fast and practical early on while credibly handing off stewardship as independent implementations grow?
- Which conformance guarantees are essential for real multi-implementation interoperability without burying builders in bureaucracy?

---

## Challenge This Blueprint Roadmap

The open network is the project—and no single team has all the answers.

- **Point your AI at this repo and roadmap** and tell us where our blueprint boundaries are wrong, what open standards or lock-in risks we missed, or what order you would change.
- **Join the community & open standards research:** [personalaiarchitecture.org](https://personalaiarchitecture.org) · [PAA Community Forum](https://github.com/Personal-AI-Architecture/the-architecture/discussions)
- **Explore the v1.1 blueprint:** [Architecture Overview](architecture/overview.md) · [Contracts](contracts/) · [Conformance Checks](conformance/) · [Language Templates](README.md#language-templates) · [Contributing Guide](CONTRIBUTING.md)
- **See the first reference implementation's concrete product roadmap:** [BrainDrive Roadmap](https://github.com/BrainDriveAI/BrainDrive/blob/main/ROADMAP.md)

---

*An open blueprint for a future where the power of AI belongs to the people.*
