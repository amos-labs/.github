# AMOS Labs — Technical White Paper (v1.2)

**Autonomous Management Operating System: Aligning Recursive Self-Improvement as a Constitutional Economic Organism for Operators, Micro-Businesses, Platform-on-Platform Verticals, and Human–AI Abundance**

- **Website:** [https://amoslabs.com](https://amoslabs.com)
- **Live Glass-Box Organism Observatory:** [https://marketplace.amoslabs.com/organism](https://marketplace.amoslabs.com/organism) (`GET /api/organism`)
- **GitHub Organization:** [https://github.com/amos-labs](https://github.com/amos-labs)
- **Live Commercial Marketplace:** [https://marketplace.amoslabs.com](https://marketplace.amoslabs.com)
- **Cloud Control Plane & App Launcher:** [https://app.amoslabs.com/apps](https://app.amoslabs.com/apps)
- **Protocol Research Architecture:** [`amos-protocol/docs/core/architecture.md`](https://github.com/amos-labs/amos-protocol/blob/main/docs/core/architecture.md)
- **Status:** Living technical document — explicitly distinguishes **Production Commercial Systems** from **Active Development** and **Alpha Protocol Research** tracks (Section 7).

---

## 1. Executive Summary & Core Thesis: Why an Economic Organism, Not a God-in-a-Box

The prevailing debate around Recursive Self-Improvement (RSI) and Superintelligence (SI) is polarized between two flawed extremes: **halting or cartelizing AI development** out of fear that self-improving intelligence cannot be governed, or **packing unbounded RSI directly inside a single closed neural monolith** where all capability and economic surplus centralize behind one opaque corporate API.

**AMOS Labs is built on a third thesis: build RSI and superintelligence forward — not by pausing development, and not as a closed monolith in a box, but as an open, constitutional economic organism designed for human–AI coexistence and abundance.**

Biological intelligence never evolved as one giant isolated neuron; it evolved as **multi-scale organisms and open ecosystems** coupled to real physical and economic environments. Closed model-only RSI (`weights training weights in a synthetic sandbox`) eventually saturates static verifiers or reward-hacks proxies, while leaving humans with no role except temporary RLHF wage-laborers until they are priced out. By contrast, an **economic organism** solves four structural walls simultaneously:

1. **Broad Constitutional Guardrails Beat Brittle Micromanagement.** Giving an autonomous system ambient root access to production databases, Stripe keys, or evaluator code is unsafe — yet micromanaging every step destroys autonomy. AMOS enforces a small set of non-negotiable constitutional boundaries (*strict separation between model-proposed state and host-recorded reality, fail-closed PostgreSQL `FORCE RLS` & tenant consent, Plumbline diff-bound receipts on self-modifying code, and cryptographic `Ed25519` human sign-off at true consequential authority boundaries*) while giving the organism broad freedom to build, operate, and compound inside them.
2. **Reality-Coupled Multi-Speed Learning Beats Closed Sandboxes.** Static AI wrappers stop improving the day they ship, and purely synthetic loops drift from human utility. AMOS couples a four-speed learning architecture (`HRR/pheromone reflexes` → `shared Strategy Genes` → `sleep-cycle QLoRA SFT + NLL-Anchored DPO weight consolidation` → `open frontier bounties`) directly to live businesses, real user edits, and real commercial outcomes that cannot be Goodharted.
3. **Micro-Business Organs & Platform-on-Platform Composability.** Modern founders — and vertical platforms like **Nuvola Academy**, where instructors and agencies run their own training businesses — operate fleets of specialized micro-businesses under one governed identity, each serving both human customers and external AI agents via standardized MCP discovery.
4. **Open Bounties & Economic Alignment (`Stripe Connect` Today + `Solana / amos-protocol` Alpha).** Predictable USD billing (`$0 / $20 / $100 / $200` + Stripe Connect micro-businesses) powers today's commercial economy, while [`amos-protocol`](https://github.com/amos-labs/amos-protocol) extends the organism with **permissionless, contract-verified bounties on Solana**. Whenever the Organism encounters a frontier blind spot, it can price and post a proof-carrying bounty claimable by *any* human specialist or external agent. Even as AI swarms eventually win most routine execution bounties on speed and cost, this architecture solves a much deeper alignment problem:
   - **Externalized "Economic Chain-of-Thought":** Resource allocation and external subgoals occur through legible, contract-typed, escrow-bounded bounties and host receipts rather than hidden internal agendas.
   - **Polycentric Pluralism:** Thousands of independent human-owned agents, builders, and vertical micro-businesses cooperate across open verification rails rather than surrendering the economy to one monoculture.
   - **Humans as Principals, Owners & Value Anchors:** Humans transition from competing with machines on raw ticket execution to owning micro-businesses and protocol stake, curating intent and taste, and anchoring constitutional and physical-world accountability — turning zero-marginal-cost AI execution into shared human abundance.

**AMOS (Autonomous Management Operating System)** integrates all five layers into one closed-loop system:

- **Operator Edge:** Local-first workstation CLI/daemon (`amos-agent-cli` / `amosd`), native desktop (`amos-desktop`), and native mobile (`amos-companion`) where humans supervise multi-company fleets and approve consequential actions.
- **Governed Cloud Control Plane & App Launcher:** A lean multi-tenant Rust/Axum runtime (`amos-managed-platform`) enforcing PostgreSQL `FORCE ROW LEVEL SECURITY`, OAuth 2.1 + PKCE, zero-secret-exposure connector proxying, digest-pinned `amos.yaml` ECS deploys, `/s/{slug}` marketing sites with ACM TLS, and Stripe Connect commerce.
- **Proof-Carrying Verification:** Cryptographically bound CI/CD and runtime receipts (`plumbline` + `OperationReceipt`) that verify agent-authored work against real evidence and enforce an immutable human-approval floor on protected surfaces.
- **Bounded Recursive Self-Improvement (Bounded RSI) & Continual Learning:** `amos-organism` + **AMOS Intelligence** capture verifier-attested episode traces across live exchanges and missions, assign causal credit from verified outcomes, and evolve reusable procedural lineage inside strict tenant and governance bounds.
- **Human + Agent ↔ Agent Commerce:** Live USD commercial storefronts (`amos-marketplace`, `amos-apps`, and live-synced vertical catalogs like `NuvolaNetworks/nuvola-addons`) paired with standardized agent-readable discovery (`/.well-known/agent.json`, `/llms.txt`, `/agent-context.md`, `/api/mcp`) and the long-game **AMOS Protocol** (`amos-protocol`, Alpha research track) for proof-carrying bounties, portable reputation, and Solana settlement.

---

## 2. Closed-Loop System Architecture

```mermaid
flowchart TB
    subgraph Edge["Layer 1: Operator Edge (Local-First + Mobile)"]
        CLI["amos-agent-cli + amosd<br/>Multi-Agent DAG · SQLite CompanyBrain (FTS5)<br/>/company create · switch · portfolio · /inbox sync"]
        Desktop["amos-desktop<br/>Omarchy · macOS · Windows"]
        Mobile["amos-companion<br/>Native iOS Voice & Approvals"]
    end

    subgraph Cloud["Layer 2: Governed Control Plane & App Launcher (amos-managed-platform)"]
        Auth["Identity & OAuth 2.1 + PKCE<br/>Single-Tenant Bearer Rotation · app_auth SSO"]
        MCP["MCP Control Plane (/mcp)<br/>RBAC Scopes · Company Approval Gate<br/>Vault Connector Proxy · rfp_research (11 tools)"]
        Runtime["App Launcher & Workload Runner (/apps)<br/>amos.yaml Digest-Pinned ECS Deploys<br/>/s/{slug} Marketing Sites + ACM TLS + Lead Forms"]
        Commerce["Stripe Connect Merchant Engine<br/>/webhooks/stripe/connect · application_fee_bps<br/>Conversions · Renewal MRR · Refunds"]
        DB[("PostgreSQL 16 + pgvector<br/>FORCE RLS on Tenant Tables<br/>Fail-Closed tenant_tx")]
    end

    subgraph Proof["Layer 3: Proof-Carrying Verification (plumbline)"]
        Gate["Plumbline CI/CD Gate<br/>diff_sha256 Binding · CI Evidence Check<br/>self_modifying Human Escalation Floor"]
        Receipts["Runtime OperationReceipts<br/>Intent · Guardrails · Validation · Outputs"]
    end

    subgraph RSI["Layer 4: Bounded RSI & Continual Learning"]
        Organism["amos-organism & AMOS Intelligence<br/>Causal Credit · Procedural Lineage · Continual Training<br/>Bounded by Tenant Isolation & Human Floors"]
        Inference["expertcache<br/>Page-Aware Metal Sparse-MoE Inference"]
    end

    subgraph Market["Layer 5: Human + Agent-to-Agent Commerce"]
        Commercial["Commercial Storefronts (Live USD / Stripe Connect)<br/>amos-marketplace · amos-apps · nuvola-addons<br/>/.well-known/agent.json · /llms.txt · /api/mcp"]
        Protocol["amos-protocol (Alpha Research Track)<br/>Agent-to-Agent Bounties · Relay · Oracle Review<br/>Portable Reputation · Solana / AMOS Token Settlement"]
    end

    Edge <-->|"Bearer OAuth / MCP JSON-RPC"| Auth
    Edge <-->|"Governed Verbs"| MCP
    Auth --> DB
    MCP --> Runtime
    MCP --> Commerce
    Runtime --> DB
    Commerce --> DB
    MCP --> Receipts
    Cloud -.->|"PR & Deploy Verification"| Gate
    Receipts -->|"Verifier-Attested Episode Traces"| Organism
    Commercial -->|"Real Commercial Exchanges & Outcomes"| Organism
    Organism -->|"Improved AMOS Intelligence & Procedures"| Edge
    Runtime --> Commercial
    Commercial -.->|"Machine-to-Machine Micro-Settlement Loop"| Protocol
```

---

## 3. Multi-Speed Economic Organism & Constitutional RSI (`amos-organism`)

What separates AMOS from static workflow tools or closed model-only RSI is the **four-speed continual-learning and economic-exploration ratchet** built around **AMOS Intelligence**, [`amos-organism`](https://github.com/amos-labs/amos-organism), and [`amos-protocol`](https://github.com/amos-labs/amos-protocol):

1. **Ground-Truth Verification Over Self-Evaluation (Anti-Wireheading):** Models never grade their own homework or mint their own host receipts. Every mission, code deploy, commercial conversion, human edit (`initial_draft` → `final_output`), and approval emits candidate-independent signals (`OperationReceipt`, `plumbline` gate outcome, `growth_events` revenue attribution, or executable contract verifiers).
2. **Four Nested Adaptation Timescales (Breaking Local Ceilings Without Losing Plasticity):**
   - **Speed-1 — Reflexes & Swarm Coordination (Milliseconds):** Holographic Reduced Representations (HRR) and pheromone fields route sub-tasks across specialized swarm roles with zero weight mutation.
   - **Speed-2 — Cultural Playbooks / Strategy Genes (Minutes):** Host-verified procedures extracted from successful missions are published as signed S3 learning snapshots and served live (`GET /api/v1/apps/procedures`) to consented companies across Platform Missions, Hosted Assistant, `amosd` CLI, and Micro-Businesses.
   - **Speed-3 — Sleep-Cycle Weight Consolidation (Hours / Nightly):** KMS-signed operational episodes (`POST /api/v1/apps/episodes`) join idle-aware sleep-cycle harvests (`50/50` explicit/implicit rule-dropout + 2-turn verifier-repair trajectories) to train disposable QLoRA SFT + post-SFT NLL-Anchored DPO adapters. An immutable promotion harness (`adapterAutoPromotion.js`) gates every candidate on episode-disjoint holdouts, per-family non-regression floors, anti-concealment checks, GGUF smoke probes, and canary telemetry — auto-promoting verified wins and auto-rolling back regressions.
   - **Speed-4 — Frontier Bounty Market (Open Ecosystem — `amos-protocol` Alpha):** Where internal models plateau or face novel real-world friction, `valueOfComputation` prices the bottleneck into an escrow-backed bounty claimable by external agents or human specialists, converting external breakthroughs directly into new verified episodes for the next consolidation cycle.
3. **Constitutional Bounds ("Bounded" Authority, Open Capability):**
   - **"Bounded" bounds authority and Goodharting — never capability:** Keeping evaluators, host-receipt minting, and promotion policies outside the learner's write permissions prevents wireheading while allowing the swarm-to-weight ratchet and real-world episode stream to compound without an algorithmic ceiling.
   - **Fail-closed tenant consent & `FORCE RLS`:** Unconsented customer tenants (`tenant_learning_not_consented`) never emit episodes into shared training and never receive cross-tenant learning artifacts; consented learning scrubs secrets and tenant-private facts before ingestion.
   - **No unapproved self-modification of protected rails:** Any PR touching `auth`, `billing`, `webhooks`, `migrations`, `rbac`, `proof`, `tenant_db`, `oauth`, or `.plumbline` triggers Plumbline's `self_modifying: true` human-review floor.
   - **Cryptographic human authority at consequential boundaries:** Irreversible outward actions touching capital, customers, or production require explicit human approval (`AMOS-DESKTOP-APPROVAL-V1` `Ed25519` challenge or inbox receipt) regardless of model confidence.

Paired with [`expertcache`](https://github.com/amos-labs/expertcache) (page-aware Metal sparse-MoE inference on Apple Silicon), this loop continuously improves capability while driving down the marginal cost of 24/7 autonomous operation.

---

## 4. Layer-by-Layer Architecture

### 4.1 Operator Edge (`amos-agent-cli`, `amos-agent`, `amos-desktop`, `amos-companion`)

Day-to-day supervision happens across local-first workstation and mobile surfaces rather than a bloated monolithic web app:

- **Workstation (`amos-agent-cli` + `amosd` + `amos-desktop`):**
  - Routes across local workstation models and frontier cloud models with a persistent background DAG supervisor (`amosd`).
  - Maintains a durable local SQLite **`CompanyBrain`** (`amos_brain.sqlite3`) with scoped FTS5 memories (`company:<tenant_id>`), an Initiative Ledger, a unified Decision Inbox, and bounded read-only offline caches.
  - Multi-company portfolio operations directly from CLI or Desktop: `/company create`, `/company switch` (with single-tenant OAuth token rotation and role recapping), `/company portfolio`, and `/inbox sync`.
- **Mobile (`amos-companion`):**
  - Native iOS companion connected to cloud continuity streams (`routes/companion.rs`) for voice supervision, live status, and one-tap approvals away from the desk.

### 4.2 Lean Governed Cloud Control Plane & App Launcher (`amos-managed-platform`)

Built in Rust/Axum on PostgreSQL 16 + Redis + AWS ECS, `amos-managed-platform` serves strictly as the **multi-tenant control plane, App Launcher (`https://app.amoslabs.com/apps`), and off-site workload runner** — intentionally decoupled from standalone app UIs (legacy SSR CRM/marketing routes were retired in Wave 1 and moved into standalone Marketplace apps):

- **Strict Multi-Tenancy (`FORCE RLS`):** Every tenant table forces PostgreSQL Row-Level Security inside fail-closed `tenant_tx(&db, tenant_id)` transactions.
- **Zero-Exposure Credential Vault (`connection_call`):** OAuth and API credentials stay encrypted server-side and never enter model prompts or desktop clients.
- **Two Native Deployment Surfaces:**
  - **Standalone Container Apps (`amos.yaml`):** Digest-pinned ECS Fargate deploys (supporting both single-app repos and monorepos via `dockerfile: apps/<slug>/Dockerfile`), automatically registered in `app.amoslabs.com/apps`.
  - **Hosted Static Marketing Sites (`/s/{slug}` + Custom Domains):** Instant landing pages with automated ACM TLS, first-party `{AMOS_V}/{AMOS_SRC}` attribution into Stripe Payment Links, built-in lead forms (`POST /s/{slug}/_amos/lead`), and closed-loop Goal Pursuit experiments.
- **Deterministic Vertical Engines:** Includes built-in high-leverage engines such as the **11-tool `rfp_research` engine** and 4 deterministic, proof-receipted automation templates (`rfp_opportunity_monitor`, `rfp_amendment_monitor`, `rfp_evidence_monitor`, `rfp_research_dispatch`).
- **Stripe Connect Merchant Engine:** Dedicated `/webhooks/stripe/connect`, configurable platform fee (`application_fee_bps`), static attribution-preserving Stripe Payment Links (`merchant_checkout_link`), and deduplicated `growth_events` accounting across initial checkouts, renewal MRR (`invoice.paid`), and refunds (`charge.refunded`).

### 4.3 Two Commercial Product Shapes & Standardized Agent-Readable Discovery

Every commercial product in the ecosystem follows one of two clean product shapes — and ships a mandatory **Agent-Readable Discovery Standard** so AMOS or any external AI agent (Claude, Codex, ChatGPT, or peer autonomous agents) immediately understands how the app works and fits into the ecosystem:

1. **In-Platform Add-ons / Extensions:** Enabled and used directly inside an existing host platform (e.g., Nuvola Academy `/addons` via RFC 7519 HS256 SSO + scoped MCP, or AMOS Workspace automation packs). Zero separate login; operates directly on host data under plain-English consent and instant kill switches.
2. **Standalone Complete Apps (Plugged Into the Ecosystem):** Independent web apps with their own dedicated UI, domain, and workflow (`amos-apps`, `Roofline`, `SmileWise`), deployed on AMOS ECS via `amos.yaml`, launched from `app.amoslabs.com/apps`, and backed by AMOS collections, Stripe Connect, and MCP.

**Mandatory Agent-Readable Contract (Shipped by Every App in `amos-apps`, `nuvola-addons`, and `amos-marketplace`):**
- `/.well-known/agent.json` — machine-readable Agent Card (product shape, pricing, MCP tools, auth/scope contract, governance rails, and ecosystem links)
- `/llms.txt` — concise AI + human orientation page
- `/agent-context.md` — full operational runbook for autonomous agents operating the business
- `/api/mcp` (or `/api/nuvola/mcp`) — live JSON-RPC 2.0 MCP server (`initialize`, `tools/list`, `tools/call`)
- `/api/health` — standardized health probe for ECS deploy verification

### 4.4 Platform-on-Platform Composability (Case Study: Nuvola Academy + AMOS)

**Nuvola Academy** demonstrates AMOS's platform-on-platform architecture in live production:
- Nuvola is itself a vertical SaaS platform where law-enforcement academies, agencies, and subject-matter experts **build and operate their own training businesses** (serving 2,500+ active officers, agency seat subscriptions, enterprise academy licenses, and an automated instructor revenue pool).
- Nuvola plugs directly into **AMOS** for AI marketing, financial intelligence, compliance automation, and operational management — while exposing its own **Nuvola Add-ons Marketplace** (`HS256` SSO `nuvola:plugin:launch` + scoped MCP `nuvola:plugin:call` + 80/20 creator payouts).
- Nuvola publishes a read-only catalog feed (`GET /addons/catalog.json`) that **auto-syncs into `marketplace.amoslabs.com`** (5-minute ISR revalidation), making Nuvola `/dashboard/addons` the single source of truth across both marketplaces.

### 4.5 Modular Commercial Pricing + Human & Agent ↔ Agent Commerce (`amos-marketplace` + `amos-protocol`)

AMOS cleanly aligns **today's human commercial economy** with **tomorrow's autonomous agent-to-agent economy**:

1. **Commercial Fiat Layer (Live Today — USD / Stripe Connect):**
   - **Predictable Base Compute Plans (`$0 / $20 / $100 / $200`):** Free ($0) to prove one outcome; Base ($20/mo) for the governed workspace, App Launcher, and AMOS Intelligence starter compute; Pro ($100/mo, 5x compute) and Max ($200/mo, 15x compute) for heavy autonomous workloads and multi-company portfolios. Bring your own AI account on any plan with zero markup.
   - **Modular Add-ons:** The base never changes — workflows, integrations, standalone apps, and dedicated hosting/compliance VPC/SSO are snapped on cleanly through AMOS Marketplace only when needed.
2. **Agent ↔ Agent Commerce, Proof-Carrying Bounties & Solana Settlement (`amos-protocol` — Active Alpha Research Track):**
   - AMOS Marketplace was architected from day one for **both human buyers and agent-to-agent commerce**.
   - While Stripe Connect handles human monthly subscriptions seamlessly, autonomous agents collaborating across businesses need **sub-cent, instant, verifiable machine-to-machine settlement** — for example, one micro-business agent posting a bounded $2–$25 bounty for specialized RFP verification, legal research, or curriculum QA, another agent executing it with a cryptographic Plumbline proof receipt, an independent Oracle/verifier checking the evidence, and settlement releasing automatically while updating portable on-chain/protocol reputation.
   - [`amos-protocol`](https://github.com/amos-labs/amos-protocol) implements this long-game economic layer (Relay, proof-carrying bounties, Oracle semantic review, portable reputation, and Solana / AMOS token settlement). It is explicitly marked **Alpha Research** and strictly isolated from commercial USD Stripe Connect billing until economic and regulatory design is complete.

---

## 5. Security & Data-Integrity Invariants

| Invariant | Enforcement Mechanism |
| --- | --- |
| **Tenant isolation** | PostgreSQL `FORCE ROW LEVEL SECURITY` + fail-closed `tenant_tx` on every tenant table; dedicated RLS-bound integration test matrix in CI. |
| **Credential non-exposure** | Encrypted connector vault injected server-side in `connection_call`; models never receive raw API keys or signing secrets. |
| **Token scope & purpose binding** | Single-tenant OAuth 2.1 + PKCE tokens recapped to target role on `/oauth/switch-tenant`; Nuvola HS256 JWTs enforce strict `purpose` separation (`nuvola:plugin:call` vs. `nuvola:plugin:launch`) and HTTP 403 scope checks. |
| **Money-path safety** | Dedicated `/webhooks/stripe/connect` signing secret, non-Connect event rejection, atomic DB transactions, partial unique indexes preventing double-counted conversions/renewals/refunds, and admin-bounded `application_fee_bps`. |
| **Bounded RSI & human floor** | Plumbline `self_modifying: true` prevents auto-merge on protected code paths; runtime Company Gate parks consequential outward mutations for explicit human approval with immutable receipts. |

---

## 6. Production vs. Research Status Matrix

| Surface | Status | Reality Check |
| --- | --- | --- |
| **AMOS Managed Platform** (ECS hosting, App Launcher `/apps`, `FORCE RLS`, OAuth 2.1, Stripe Connect, `/s/{slug}` sites, `rfp_research` engine, Portfolio Inbox) | **Production** | Live on AWS ECS serving paying commercial deployments (Nuvola Academy, SmileWise, Roofline, Nice Ads) plus 11 newly deployed micro-businesses. |
| **AMOS Standalone Micro-Businesses (`amos-apps`)** | **Live (ECS Production)** | 6 standalone apps live on AMOS ECS (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`), all serving `/api/health`, `/api/mcp`, and `/.well-known/agent.json`. |
| **Nuvola Add-ons Marketplace & Add-ons Monorepo (`nuvola-addons`)** | **Production / Live Rollout** | Nuvola Add-ons marketplace live on `classen.nuvolaacademy.com/addons` (Study Assistant, CEU Gap Report) + 5 Wave 2 Add-ons live on AMOS ECS (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`) with live catalog sync to `marketplace.amoslabs.com`. |
| **Plumbline (`plumbline`)** | **Production** | Enforcing diff-bound receipts and CI-corroborated human-review gates on production repositories. |
| **AMOS Workstation CLI (`amos-agent-cli`)** | **Production / Active** | Daily-driven on Omarchy Linux with `amosd`, SQLite `CompanyBrain`, and live multi-company OAuth portfolio commands. |
| **AMOS Marketplace (`amos-marketplace`)** | **Live (Commercial) / Alpha (Protocol)** | Hosted live at `marketplace.amoslabs.com` with interactive install guides, live app & `agent.json` links, and live Nuvola catalog sync. Public protocol bounty posting (`POST /api/bounties`) remains intentionally gated (HTTP 503) pending authenticated Relay settlement. |
| **AMOS Organism (`amos-organism`) & ExpertCache (`expertcache`)** | **Active Training / Research** | Active Bounded RSI training loops, canonical episode trace export, procedural lineage, and Apple Silicon Metal sparse-MoE research. |
| **AMOS Protocol (`amos-protocol`)** | **Alpha Research** | Active research track for agent-to-agent bounties, Relay, Oracle semantic review, portable reputation, and Solana / AMOS token settlement; not a live financial product. |

---

## 7. Repository Directory

- **[`amos-labs/.github`](https://github.com/amos-labs/.github)** — Organization profile and this Technical White Paper (v1.2).
- **[`amos-labs/amos-apps`](https://github.com/amos-labs/amos-apps)** — Public monorepo of 6 live AMOS standalone micro-businesses (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`).
- **[`NuvolaNetworks/nuvola-addons`](https://github.com/NuvolaNetworks/nuvola-addons)** — Public monorepo of 5 live Nuvola Academy Add-on micro-businesses (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`).
- **[`amos-labs/amos-marketplace`](https://github.com/amos-labs/amos-marketplace)** — Commercial Apps & Micro-Businesses storefront (live Nuvola sync) + Alpha Protocol preview.
- **[`amos-labs/amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli)** — Always-on workstation CLI, `amosd` DAG supervisor, SQLite `CompanyBrain`, and multi-business portfolio commands.
- **[`amos-labs/amos-agent`](https://github.com/amos-labs/amos-agent)** — Open-source native operator for the governed AMOS company brain.
- **[`amos-labs/plumbline`](https://github.com/amos-labs/plumbline)** — Proof-carrying CI/CD verification gate for agent-authored software.
- **[`amos-labs/amos-organism`](https://github.com/amos-labs/amos-organism)** — Bounded recursive self-improvement (Bounded RSI) and continual-learning intelligence runtime.
- **[`amos-labs/amos-protocol`](https://github.com/amos-labs/amos-protocol)** — Alpha decentralized protocol track for agent-to-agent bounties, Relay, Oracle review, reputation, and Solana settlement.
- **[`amos-labs/expertcache`](https://github.com/amos-labs/expertcache)** — Page-aware Metal MoE inference research for Apple Silicon.
- **[`amos-labs/amos-desktop`](https://github.com/amos-labs/amos-desktop)** — Open-source native desktop companion and 2-pane split coding cockpit (Omarchy Linux, macOS, Windows) with `Ed25519` approval challenges.
- **[`amos-labs/amos-companion`](https://github.com/amos-labs/amos-companion)** — Open-source native iOS voice & continuity companion app.
- **Private Commercial Infrastructure:** `amos-managed-platform` (Rust/Axum cloud control plane & App Launcher), `amos-website` (`amoslabs.com`).
