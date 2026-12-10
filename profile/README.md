# AMOS Labs

**AI does more real work. Humans keep more agency.**

**Autonomous Management Operating System (AMOS)** — **Governed Recursive Self-Improvement (Bounded RSI) for Autonomous Economic Systems.** Rather than halting AI progress out of fear or locking self-improvement inside one opaque corporate monolith, AMOS architects continual learning as an **open, constitutional economic organism** coupled to real businesses, cryptographic proof receipts, and human ownership.

[**Website (`amoslabs.com`)**](https://amoslabs.com) · [**Strategy (`amoslabs.com/strategy`)**](https://amoslabs.com/strategy) · [**Live Organism Observatory (`marketplace.amoslabs.com/organism`)**](https://marketplace.amoslabs.com/organism) · [**Technical White Paper (v1.3)**](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md) · [**Platform Architecture (`ARCHITECTURE.md`)**](https://github.com/amos-labs/.github/blob/main/ARCHITECTURE.md) · [**Marketplace**](https://marketplace.amoslabs.com)

---

## Why AMOS Exists: Governed Economic Organisms Over Closed Monoliths

Current approaches to recursive self-improvement (RSI) — and the long-horizon alignment trajectory toward superintelligence — tend to split into two dead ends:

- **Halting or cartelizing development** on the assumption that self-improving systems cannot be governed — freezing human capability and locking in artificial scarcity.
- **Baking unbounded self-modification directly into a single closed neural monolith** — centralizing economic surplus behind one corporate API, hiding instrumental subgoals inside opaque latent space, and treating humans as temporary RLHF contractors.

**AMOS Labs builds a third path: start with real businesses, require proof on consequential actions, make autonomy earned, and compound verified work into an open economic protocol.**

1. **Empower Frontier Models Inside Constitutional Rails:** Frontier and open-weight models execute real operational workflows across companies while strict host invariants enforce what a model may never spoof: *model-proposed state is strictly separated from host-recorded reality, PostgreSQL `FORCE ROW LEVEL SECURITY` isolates tenant data and learning consent, [`plumbline`](https://github.com/amos-labs/plumbline) binds code mutations to `diff_sha256` CI receipts, and consequential money, policy, or customer actions require hardware-bound `Ed25519` human sign-off.*
2. **Make Autonomy Earned Across Four Adaptation Speeds (`Speed-1` → `Speed-4`):**
   - **Speed-1 (Reflexes & Swarm Routing):** Holographic Reduced Representations (HRR) and pheromone fields route multi-agent workflows in milliseconds without weight mutation.
   - **Speed-2 (Shared Cultural Playbooks):** Host-verified **Strategy Genes** extracted from successful runs propagate across consented workspaces via signed snapshots (`GET /api/v1/apps/procedures`).
   - **Speed-3 (Harness-Gated Sleep Consolidation):** Idle-aware local and cloud sleep cycles consolidate KMS-signed episodes and verifier-repair trajectories via QLoRA SFT + post-SFT NLL-Anchored DPO — promoting *only* when immutable holdout, anti-concealment, smoke-probe, and live canary gates (`adapterAutoPromotion.js`) pass.
   - **Speed-4 (Open Frontier Bounties — [`amos-protocol`](https://github.com/amos-labs/amos-protocol)):** When internal models encounter novel friction (`valueOfComputation`), bottlenecks can be priced into contract-verified bounties claimable by human specialists or external agents, turning blind spots into legible economic exploration.
3. **Resistant to Proxy Collapse & Monopoly Capture:**
   - **Multi-Horizon Reality Coupling:** Naive single-metric optimization can be gamed; AMOS couples credit assignment across multi-period retention (`invoice.paid`), refund reversals (`charge.refunded`), human edit diffs (`initial_draft → final_output`), deterministic Plumbline verifiers, and human approval outcomes.
   - **"Volume First, Then Rails" Protocol Lineage:** AMOS's production verification engine (**Plumbline** and runtime `OperationReceipt`s) **originated inside [`amos-protocol`](https://github.com/amos-labs/amos-protocol) and graduated into live USD commercial production**. Meanwhile, `amos-protocol` continues developing the long-game decentralized rails in Rust + Anchor/Solana — including **`protocol-math`** (integer daily emission bounds, diminishing-share payout caps, per-level daily completion limits, and inactivity decay that prevent mega-swarm monopoly capture) and **`amos-oracle`** (explicit semantic review for mission alignment, validation coverage, and RSI risk).
   - **Humans Keep Agency & Ownership:** Open-source local-first clients (`Apache-2.0`), declarative `amos.yaml` portability, zero-markup BYO-model choice, and micro-business equity ensure humans remain principals, owners, and constitutional anchors as execution cost trends toward zero.

### Open Verification, Compounding Ecosystem: Why Building *On* AMOS Beats Forking Cold

We publish our core verification gate ([`plumbline`](https://github.com/amos-labs/plumbline)), learning runtime ([`amos-organism`](https://github.com/amos-labs/amos-organism)), operator clients ([`amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli), [`amos-desktop`](https://github.com/amos-labs/amos-desktop), [`amos-companion`](https://github.com/amos-labs/amos-companion)), vertical apps ([`amos-apps`](https://github.com/amos-labs/amos-apps)), and protocol ([`amos-protocol`](https://github.com/amos-labs/amos-protocol)) under `Apache-2.0` alongside a [**live Glass-Box Organism Observatory**](https://marketplace.amoslabs.com/organism) — because constitutional alignment must be auditable, falsifiable, and free of vendor lock-in.

At the same time, **an economic organism's intelligence lives in its active metabolism, not static source files.** Forking the code in isolation starts cold with zero operational memory, zero verified playbooks, and zero commercial distribution. **Building on top of the living AMOS ecosystem compounds for everyone who plugs in:**
- **Day-1 Inherited Competence:** New apps (`amos.yaml`), vertical add-ons, and workspaces immediately inherit verified **Speed-2 Strategy Genes** and **Speed-3 consolidated AMOS Intelligence weights** distilled from thousands of real operational episodes.
- **The Shared-Intelligence Flywheel:** Every consented business, builder, and operator that runs real workflows on AMOS contributes fresh, PII-scrubbed verification outcomes (`FORCE RLS` isolated) into the next sleep cycle — **the more people build on and operate through AMOS, the smarter, more reliable, and more capable the entire organism becomes.**
- **Built-In Commercial & Agent Distribution:** Plugging into AMOS connects a new micro-business directly to `marketplace.amoslabs.com`, `app.amoslabs.com/apps`, Stripe Connect billing, standardized MCP agent discovery (`/.well-known/agent.json`), and an active multi-vertical revenue ecosystem (`$26k+/mo` live baseline MRR, `$400k+` TTM verified ecosystem revenue).

---

## One Living Economic Organism, Not Disconnected Repos

```mermaid
flowchart LR
    Edge["Operator Edge (Apache-2.0)<br/>amos-agent-cli (Omarchy)<br/>amos-desktop · amos-companion (iOS)"]
    Cloud["Governed Cloud Control Plane<br/>amos-managed-platform (Rust/Axum)<br/>FORCE RLS · OAuth 2.1 · App Launcher · Stripe Connect"]
    Proof["Constitutional Guardrails & Proofs<br/>plumbline (graduated from amos-protocol)<br/>Host Receipts · Ed25519 Human Authority Floor"]
    Intel["Multi-Speed Organism Brain<br/>amos-organism · AMOS Intelligence · expertcache<br/>HRR · Strategy Genes · Sleep SFT + Anchored DPO"]
    Dist["Commercial Fleet & Protocol Track<br/>amos-marketplace · amos-apps · nuvola-addons<br/>amos-protocol (protocol-math · amos-oracle · Solana)"]

    Edge <-->|"MCP + OAuth 2.1 + Portfolio Inbox"| Cloud
    Cloud <-->|"Proof Receipts & Authority Floor"| Proof
    Cloud <-->|"Live Micro-Businesses & Agent Discovery"| Dist
    Proof -->|"KMS-Signed Verified Episodes"| Intel
    Dist -->|"Multi-Horizon Outcomes & Bounties"| Intel
    Intel -->|"Live Strategy Genes & Harness-Promoted Weights"| Cloud
    Intel -->|"Improved AMOS Intelligence & Workflows"| Edge
```

---

## Sequencing: Volume First, Then Rails

| Track | Scope | Status |
| --- | --- | --- |
| **1. Production OS, Proof Gates & Live Commercial Fleet** | Governed Rust/Axum control plane (`FORCE RLS`, OAuth 2.1, App Launcher, Stripe Connect), Plumbline verification gates, open-source `amos-agent-cli` / `amos-desktop` / `amos-companion`, Nuvola Academy platform-on-platform composability, 12 live ECS micro-businesses + add-ons, and the live [Organism Observatory](https://marketplace.amoslabs.com/organism). | **Live in Production** |
| **2. Bounded RSI Sleep Cycles (`amos-organism`)** | Live Strategy Gene serving, KMS-signed operational episode intake, 24/7 local RTX 5090 sleep harvesting, cloud QLoRA SFT + NLL-Anchored DPO consolidation, and deterministic `adapterAutoPromotion.js` gating. | **Active Training & Live Integration** |
| **3. Decentralized Bounty & Settlement Rails (`amos-protocol`)** | Rust + Anchor 0.31.1 Solana workspace (`protocol-math`, `amos-relay`, `amos-oracle`, `amos-solana`) for proof-carrying bounties, anti-monopoly emission/payout caps, RSI-risk Oracle review, and portable reputation — kept strictly separated from USD Stripe Connect subscriptions until commercial volume triggers activation. | **Active Research / Alpha** |

---

## Architecture by Layer

### 1. Operator Edge (Open-Source Workstation ↔ Desktop ↔ Mobile)
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli) | Public | Always-on workstation CLI, `amosd` multi-agent DAG supervisor, local SQLite `CompanyBrain` (FTS5 memory, Initiative Ledger, Decision Inbox), multi-company portfolio commands, Strategy Gene consumption, and consent-gated episode sync. |
| [`amos-agent`](https://github.com/amos-labs/amos-agent) | Public | Open-source native operator for the governed AMOS company brain — model-independent, locally capable, and human-governed. |
| [`amos-desktop`](https://github.com/amos-labs/amos-desktop) | Public (`Apache-2.0`) | Open-source native executive desktop shell + 2-pane split coding cockpit (Omarchy Linux, macOS, Windows) with multi-company switching and `Ed25519` hardware-bound approval challenges. |
| [`amos-companion`](https://github.com/amos-labs/amos-companion) | Public (`Apache-2.0`) | Open-source native iPhone companion for hands-free voice supervision, Action Button, Live Activities, FTS5 continuity search, and mobile approvals. |

### 2. Cloud Control Plane, App Launcher & Off-Site Workload Runner
| Repository | Visibility | Role |
| --- | --- | --- |
| `amos-managed-platform` | Private | Lean Rust/Axum control plane & App Launcher (`app.amoslabs.com/apps`): PostgreSQL `FORCE RLS` per tenant, OAuth 2.1 + PKCE, digest-pinned `amos.yaml` ECS deploys, branded customer MCP endpoints, `/s/{slug}` sites with ACM TLS, Stripe Connect merchant billing, 11-tool `rfp_research` engine, live Strategy Gene serving, and KMS-signed Organism episode delivery. |

### 3. Constitutional Guardrails & Multi-Speed Bounded RSI
| Repository | Visibility | Role |
| --- | --- | --- |
| [`plumbline`](https://github.com/amos-labs/plumbline) | Public | Proof-carrying CI/CD gate (graduated from `amos-protocol`) binding agent-authored PRs to a cryptographic `diff_sha256` receipt, real CI evidence, and a `self_modifying: true` human-review floor on protected auth, billing, migration, evaluator, and policy paths. |
| [`amos-organism`](https://github.com/amos-labs/amos-organism) | Public | Multi-speed self-improving runtime: HRR + pheromone swarm routing, Strategy Gene extraction & S3 snapshot publishing, signed Platform/CLI/App episode intake, idle-aware sleep harvesting, and harness-gated QLoRA SFT + NLL-Anchored DPO consolidation. |
| [`expertcache`](https://github.com/amos-labs/expertcache) | Public | Page-aware Metal inference research for oversized sparse Mixture-of-Experts (MoE) models on Apple Silicon. |

### 4. Micro-Businesses, Vertical Add-ons & Open Bounty Protocol
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-marketplace`](https://github.com/amos-labs/amos-marketplace) | Public | Public storefront for commercial standalone micro-businesses, live-synced Nuvola Add-ons, customer MCP endpoints, and the live [**Glass-Box Organism Observatory (`/organism`)**](https://marketplace.amoslabs.com/organism). |
| [`amos-apps`](https://github.com/amos-labs/amos-apps) | Public | Monorepo of standalone AMOS micro-businesses (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`) — each with visitor-isolated sandbox, owner approval queue, Organism episode hooks, and full MCP / `agent.json` discovery. |
| [`NuvolaNetworks/nuvola-addons`](https://github.com/NuvolaNetworks/nuvola-addons) | Public | Monorepo of Nuvola Academy Add-ons (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`) wired to Nuvola HS256 SSO + scoped MCP, Organism episode feedback, and auto-sync into `marketplace.amoslabs.com`. |
| [`amos-protocol`](https://github.com/amos-labs/amos-protocol) | Public | **Long-game economic & verification research track** (`protocol-math`, `amos-relay`, `amos-oracle`, `amos-solana` Anchor 0.31.1 programs, [`ECONOMIC_CONTRACT.md`](https://github.com/amos-labs/amos-protocol/blob/main/docs/protocol/ECONOMIC_CONTRACT.md)). Birthplace of Plumbline; actively developed alongside — and strictly isolated from — live USD Stripe Connect subscriptions. |

---

## Documentation

- **[Technical White Paper (v1.3) — `WHITEPAPER.md`](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md):** Alignment thesis, anti-Goodhart & anti-monopoly mechanics (`protocol-math` + `amos-oracle`), 4-speed Bounded RSI formalization, deterministic `adapterAutoPromotion.js` thresholds, threat model, and Production vs. Alpha reality matrix.
- **[Platform & Commercial Architecture — `ARCHITECTURE.md`](https://github.com/amos-labs/.github/blob/main/ARCHITECTURE.md):** Operator Edge, Rust/Axum Control Plane, two commercial product shapes, mandatory Agent-Readable Discovery Contract, Nuvola Academy platform-on-platform integration, and modular compute plans.
- **[Live Organism Transparency Observatory](https://marketplace.amoslabs.com/organism):** Real-time telemetry across the 12-service ECS fleet, Strategy Gene procedures, sleep-cycle SFT + NLL-Anchored DPO evaluations, and Plumbline constitutional invariants.
