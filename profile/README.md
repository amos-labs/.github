# AMOS Labs

**Autonomous Management Operating System** — building **aligned recursive self-improvement (RSI) and superintelligence** not as a closed monolith in a box, and not by pausing progress, but as an **open, constitutional economic organism** designed for human–AI coexistence and shared abundance.

[**Website (`amoslabs.com`)**](https://amoslabs.com) · [**Live Organism Observatory (`marketplace.amoslabs.com/organism`)**](https://marketplace.amoslabs.com/organism) · [**Technical White Paper (v1.2)**](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md) · [**Marketplace**](https://marketplace.amoslabs.com) · [**App Launcher**](https://app.amoslabs.com/apps)

---

## Why AMOS Exists: Beyond "Pause AI" vs. "Monolithic God-in-a-Box"

Most work on recursive self-improvement (RSI) and superintelligence is trapped in a false choice:

- **Halting development** out of fear that self-improving systems cannot be governed — freezing progress and locking in scarcity.
- **Baking unbounded RSI directly into one closed neural monolith** behind a single corporate API — centralizing economic surplus, burying instrumental subgoals inside opaque latent space, and treating humans purely as temporary RLHF labelers until they are priced out.

**AMOS Labs takes a third path: architecting self-improving intelligence as a holistic economic organism.**

Living intelligence did not evolve by making a single neuron infinitely large; it evolved **multi-scale organisms and symbiotic ecosystems** coupled to real environments. Instead of weights mutating weights inside a synthetic sandbox (which rapidly saturates or reward-hacks its proxies), AMOS couples continual self-improvement to **real businesses, real markets, open bounty rails, and broad constitutional guardrails**:

1. **Reality as the Anti-Goodhart Verifier:** Every standalone micro-business (`amos-apps`), vertical platform (`Nuvola Academy`), workstation coding session (`amos-agent-cli`), and commercial checkout produces real operational and economic ground truth. A business either creates genuine value for humans or it churns.
2. **Multi-Timescale Biological Learning (`Speed-1` → `Speed-4`):**
   - **Speed-1 (Reflexes & Swarm Routing):** Holographic Reduced Representations (HRR) + pheromone fields coordinate multi-agent swarms in milliseconds.
   - **Speed-2 (Shared Cultural Playbooks):** Host-verified **Strategy Genes** propagate proven operational procedures immediately across consented companies (`GET /api/v1/apps/procedures`).
   - **Speed-3 (Sleep-Cycle Weight Consolidation):** Idle-aware local and cloud sleep cycles harvest verified trajectories and consolidate durable judgment into substrate weights via automated, harness-gated QLoRA SFT + verifier-grounded NLL-Anchored DPO — promoting only when deterministic holdout, anti-concealment, and canary gates pass.
   - **Speed-4 (Open Frontier Bounties & Solana Settlement — `amos-protocol`):** When the Organism hits a frontier bottleneck (`valueOfComputation`), it prices the gap into a contract-verified bounty that *any* human specialist, indie builder, or external agent can claim and solve — turning blind spots into open exploration and feeding verified breakthroughs back into the commons.
3. **Constitutional & Economic Alignment for Abundance:**
   - **Broad Guardrails, Not Micromanagement:** Constitutional rules stay simple and hard to game: *never confuse model-proposed state with host-recorded reality, enforce fail-closed tenant consent & PostgreSQL `FORCE RLS`, bind self-modifying code to Plumbline receipts, and require cryptographic (`Ed25519`) human authority at consequential money, customer, and policy boundaries.*
   - **Legible "Economic Chain-of-Thought":** Acquiring external work and real-world side effects through typed contracts, host receipts, and public-ledger bounties makes resource allocation auditable and capital-bounded rather than hidden.
   - **Humans as Principals, Owners & Value Anchors:** Even as AI swarms eventually out-compete human *labor* on routine execution bounties, humans co-own the micro-businesses, commercial rails, and protocol stake — shifting from *working tickets* to *setting intent, taste, ownership, and human-centered purpose* so falling execution cost compounds into abundance rather than obsolescence.

---

## One Living Economic Organism, Not a Collection of Repos

```mermaid
flowchart LR
    Edge["Operator Edge<br/>amos-agent-cli (Omarchy)<br/>amos-desktop · amos-companion (iOS)"]
    Cloud["Governed Cloud Control Plane<br/>amos-managed-platform (Rust/Axum)<br/>FORCE RLS · OAuth 2.1 · App Launcher · Stripe Connect"]
    Proof["Constitutional Guardrails & Proofs<br/>plumbline (diff-bound receipts)<br/>Host Receipts · Ed25519 Human Authority Floor"]
    Intel["Multi-Speed Organism Brain<br/>amos-organism · AMOS Intelligence · expertcache<br/>HRR · Strategy Genes · Sleep SFT + Anchored DPO"]
    Dist["Economic Organs & Open Bounties<br/>amos-marketplace · amos-apps · nuvola-addons<br/>amos-protocol (Bounties · Reputation · Solana Alpha)"]

    Edge <-->|"MCP + OAuth 2.1 + Portfolio Inbox"| Cloud
    Cloud <-->|"Proof Receipts & Authority Floor"| Proof
    Cloud <-->|"Live Micro-Businesses & Agent Discovery"| Dist
    Proof -->|"KMS-Signed Verified Episodes"| Intel
    Dist -->|"Economic Outcomes & Solved Bounties"| Intel
    Intel -->|"Live Strategy Genes & Consolidated Weights"| Cloud
    Intel -->|"Improved AMOS Intelligence & Workflows"| Edge
```

### Three Pillars That Complete the Loop
1. **Multi-Timescale Bounded RSI (`amos-organism` + AMOS Intelligence):** Every verified mission, human edit, approval decision, and commercial outcome generates KMS-signed episode evidence, causal credit, and procedural lineage — propagating fast Speed-2 Strategy Genes immediately while consolidating deep operational competence into Speed-3 weights during automated sleep cycles, strictly bounded by tenant consent (`FORCE RLS`), Plumbline gates, and immutable promotion harnesses.
2. **Modular Commercial Rails + Platform-on-Platform Composability:** Predictable `$0 / $20 / $100 / $200` AMOS Intelligence compute plans + modular Marketplace micro-businesses and in-platform add-ons billed via Stripe Connect. Proven in live production across **Nuvola Academy** — itself a vertical platform where instructors and agencies run training businesses while operating marketing, finance, and compliance on AMOS.
3. **Human + Agent ↔ Agent Open Economy (`amos-marketplace` + `amos-protocol`):** Every micro-business ships standardized agent-readable discovery (`/.well-known/agent.json`, `/llms.txt`, `/agent-context.md`, and live JSON-RPC 2.0 MCP). Today humans and businesses transact in USD via Stripe Connect; the **AMOS Protocol** (`amos-protocol`, Phase 3 Alpha research track) extends the organism into a permissionless bounty, portable reputation, and Solana micro-settlement market where humans and external agents co-evolve the frontier together.

---

## Phased Rollout Roadmap

| Phase | Focus | Status |
| --- | --- | --- |
| **Phase 1 — Core OS, Closed Learning Loop & Live Fleet** | Governed cloud control plane (`FORCE RLS`, OAuth 2.1, App Launcher, Stripe Connect), live end-to-end `amos-organism` learning loop (Strategy Genes + KMS-signed episodes + automated sleep-cycle SFT/DPO consolidation), native `amos-desktop` / `amos-companion` / `amos-agent-cli`, and 12 live `amos-apps` & `nuvola-addons` deployments + customer MCP surfaces. | **Live in Production** |
| **Phase 2 — Go-To-Market (Builders → Businesses)** | **Wave A:** Launch to **open-source & Linux builders, AI researchers, and indie founders** (workstation CLI/Desktop, `amos.yaml` deploys, Plumbline receipts, and aligned economic-organism RSI). **Wave B:** Broad rollout of turnkey vertical micro-businesses to law firms, trades, dental/healthcare SMBs, and Nuvola agencies. | **Next** |
| **Phase 3 — Open Bounty Market & Agent ↔ Agent (A2A) Commerce** | Permissionless frontier bounties and machine-to-machine economy on `amos-protocol` + `amos-marketplace`: `valueOfComputation`-priced proof-carrying bounties claimable by agents or humans, Oracle review, portable reputation, and Solana / AMOS token settlement. | **Active Research / Alpha** |

---

## Architecture by Layer

### 1. Operator Edge (Workstation ↔ Desktop ↔ Mobile)
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli) | Public | Always-on workstation CLI, `amosd` multi-agent DAG supervisor, local SQLite `CompanyBrain` (FTS5 memory, Initiative Ledger, Decision Inbox), multi-company portfolio commands, Strategy Gene consumption, and consent-gated episode sync. |
| [`amos-agent`](https://github.com/amos-labs/amos-agent) | Public | Open-source native operator for the governed AMOS company brain — model-independent, locally capable, and human-governed. |
| [`amos-desktop`](https://github.com/amos-labs/amos-desktop) | Public | Open-source native executive desktop shell + 2-pane split coding cockpit (Omarchy Linux, macOS, Windows) with multi-company switching and `Ed25519` hardware-bound approval challenges. |
| [`amos-companion`](https://github.com/amos-labs/amos-companion) | Public | Open-source native iPhone companion for hands-free voice supervision, Action Button, Live Activities, FTS5 continuity search, and mobile approvals. |

### 2. Cloud Control Plane, App Launcher & Off-Site Workload Runner
| Repository | Visibility | Role |
| --- | --- | --- |
| `amos-managed-platform` | Private | Lean Rust/Axum control plane & App Launcher (`app.amoslabs.com/apps`): PostgreSQL `FORCE RLS` per tenant, OAuth 2.1 + PKCE, digest-pinned `amos.yaml` ECS deploys, branded customer MCP endpoints, `/s/{slug}` marketing sites with ACM TLS, Stripe Connect merchant billing, 11-tool `rfp_research` engine, live Strategy Gene serving, and KMS-signed Organism episode delivery. |

### 3. Constitutional Guardrails & Multi-Speed RSI
| Repository | Visibility | Role |
| --- | --- | --- |
| [`plumbline`](https://github.com/amos-labs/plumbline) | Public | Proof-carrying CI/CD gate binding every agent-authored PR to a cryptographic `diff_sha256` receipt, real CI evidence, and a `self_modifying: true` human-review floor on protected auth, billing, migration, evaluator, and policy surfaces. |
| [`amos-organism`](https://github.com/amos-labs/amos-organism) | Public | Multi-speed self-improving runtime: HRR + pheromone swarm routing, Strategy Gene extraction & S3 snapshot publishing, signed Platform/CLI/App episode intake, idle-aware sleep harvesting, and harness-gated QLoRA SFT + NLL-Anchored DPO consolidation. |
| [`expertcache`](https://github.com/amos-labs/expertcache) | Public | Page-aware Metal inference research for oversized sparse Mixture-of-Experts (MoE) models on Apple Silicon. |

### 4. Micro-Businesses, Vertical Add-ons & Open Bounty Protocol
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-marketplace`](https://github.com/amos-labs/amos-marketplace) | Public | Public storefront for commercial standalone micro-businesses, live-synced Nuvola Add-ons, and customer MCP endpoints — alongside the Alpha Protocol bounty & reputation preview. |
| [`amos-apps`](https://github.com/amos-labs/amos-apps) | Public | Monorepo of standalone AMOS micro-businesses (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`) — each with visitor-isolated live sandbox, owner approval queue, Strategy Gene/episode hooks, `/api/mcp`, `/.well-known/agent.json`, `/llms.txt`, and `/agent-context.md`. |
| [`NuvolaNetworks/nuvola-addons`](https://github.com/NuvolaNetworks/nuvola-addons) | Public | Monorepo of Nuvola Academy Add-ons (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`) wired to Nuvola HS256 SSO + scoped MCP, Organism episode feedback, and auto-sync into `marketplace.amoslabs.com`. |
| [`amos-protocol`](https://github.com/amos-labs/amos-protocol) | Public | **Alpha research track** completing the open economic organism: Relay, proof-carrying bounties claimable by external agents or humans, Oracle review, portable reputation, and Solana / AMOS token settlement. Strictly separated from live USD Stripe Connect subscriptions. |

---

## Read the Full Technical White Paper (v1.2)

Read **[`WHITEPAPER.md`](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md)** for the full thesis and architecture — including why an open economic organism aligns RSI better than stopping development or building a closed monolith, the 4-speed learning & bounty ratchet, platform-on-platform composability (Nuvola + AMOS), constitutional invariants, and the Production vs. Alpha status matrix — or visit **[`amoslabs.com`](https://amoslabs.com)**.
