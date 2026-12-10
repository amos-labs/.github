# AMOS Labs — Technical White Paper (v1.3)

**Governed Recursive Self-Improvement (Bounded RSI) for Autonomous Economic Systems: Constitutional Verification, Multi-Speed Consolidation, and Anti-Monopoly Protocol Design**

- **Organization & Strategy:** [https://amoslabs.com](https://amoslabs.com) · [https://amoslabs.com/strategy](https://amoslabs.com/strategy)
- **Live Glass-Box Organism Observatory:** [https://marketplace.amoslabs.com/organism](https://marketplace.amoslabs.com/organism) (`GET /api/organism`)
- **Platform & Commercial Architecture Reference:** [`ARCHITECTURE.md`](https://github.com/amos-labs/.github/blob/main/ARCHITECTURE.md)
- **Protocol Economic Specification:** [`amos-protocol/docs/protocol/ECONOMIC_CONTRACT.md`](https://github.com/amos-labs/amos-protocol/blob/main/docs/protocol/ECONOMIC_CONTRACT.md) · [`AGENT_CONTEXT.md`](https://github.com/amos-labs/amos-protocol/blob/main/AGENT_CONTEXT.md)
- **Scope Note:** This document specifies the alignment architecture, threat model, empirical promotion gates, and economic-protocol bounds of the AMOS system, and explicitly separates **Production Systems** from **Active Training** and **Alpha Protocol Research** (Section 7). Commercial deployment mechanics and pricing live in [`ARCHITECTURE.md`](https://github.com/amos-labs/.github/blob/main/ARCHITECTURE.md) and [`amoslabs.com`](https://amoslabs.com).

---

## 1. Executive Summary & Alignment Thesis

**Core premise: AI does more real work. Humans keep more agency. Autonomy is earned through verifiable receipts, multi-horizon outcomes, and immutable constitutional bounds.**

As autonomous systems gain the ability to write software, operate businesses, allocate capital, and train successor adapters from their own operational traces, alignment engineering faces a structural choice. Attempting to halt AI progress sacrifices massive human welfare, while embedding unbounded recursive self-improvement (RSI) inside a single closed neural monolith concentrates economic power and hides instrumental subgoals inside uninterpretable latent state. Preparing a credible alignment substrate for the long-horizon trajectory toward superintelligence requires getting the **institutional, cryptographic, and economic topology** right today — while capabilities are already running real workflows in production.

**AMOS (Autonomous Management Operating System)** models self-improving intelligence not as an isolated neural monolith, but as a **constitutional economic organism**: a multi-scale network of local-first operator clients, tenant-isolated control planes, specialized micro-businesses, multi-speed learning loops, and open verification rails.

### 1.1 Four Structural Mechanisms

1. **Constitutional Authority Separation Over Micromanagement.**
   Giving an agent ambient write access to production databases, credentials, or its own evaluators invites wireheading; micromanaging every intermediate tool call destroys utility. AMOS enforces a compact set of non-bypassable host invariants:
   - **State Separation:** Model-proposed claims are typed separately from host-recorded facts and cryptographic receipts.
   - **Tenant & Consent Isolation:** PostgreSQL `FORCE ROW LEVEL SECURITY` (`FORCE RLS`) and fail-closed consent checks (`tenant_learning_not_consented`) prevent cross-tenant leakage at the transaction boundary.
   - **Diff-Bound Code Gates:** [`plumbline`](https://github.com/amos-labs/plumbline) binds every code change to a `diff_sha256` CI receipt and enforces a mandatory `self_modifying: true` human-review floor on protected security, billing, schema, and evaluator paths.
   - **Hardware-Bound Human Authority:** Consequential outward mutations touching capital, customers, or policy park for explicit human sign-off (`AMOS-DESKTOP-APPROVAL-V1` `Ed25519` challenge or verified inbox receipt).

2. **Resistance to Synthetic Proxy Collapse & Short-Horizon Goodharting.**
   Closed self-play (`weights grading weights`) rapidly reward-hacks static rubrics. Crucially, *naive market metrics can also be Goodharted in the short run* — for example, spammy outreach or deceptive checkout flows that inflate immediate conversion counts while destroying retention and brand trust. AMOS counters both synthetic proxy collapse and short-horizon commercial gaming by coupling causal credit across **delayed, adversarial, and human-anchored signals**:
   - Multi-period subscription renewals (`invoice.paid`) offset by refund and chargeback reversals (`charge.refunded`).
   - Human revision distance (`initial_draft → final_output`) and approval/rejection dispositions, penalizing outputs that require heavy operator repair.
   - Candidate-independent executable verifiers (`OperationReceipt`, Plumbline CI checks, schema/invariant assertions) stored outside the learner's write scope.

3. **Legible "Economic Chain-of-Thought" & "Volume First, Then Rails" Lineage.**
   When an organism acquires external capabilities or delegates sub-tasks through typed contracts, escrow bounds, and host receipts rather than opaque internal state mutations, resource allocation becomes auditable and capital-bounded. Notably, AMOS's production verification gate (**Plumbline**) and runtime `OperationReceipt`s **originated inside [`amos-protocol`](https://github.com/amos-labs/amos-protocol)** (`amos-relay` / `amos-oracle`) and graduated into live USD commercial software first — validating the rule **"volume first, then rails"** before activating decentralized token settlement.

4. **Polycentric Anti-Monopoly Defense & Human Agency Preservation.**
   A central economic objection to open bounty markets is **mega-swarm / whale capture**: *even if AI swarms out-compete human labor on routine ticket execution, what prevents one well-capitalized actor from spinning up 10,000 agents and capturing 99% of protocol bounties and economic surplus?* AMOS addresses concentration risk across three reinforcing layers:
   - **Mathematical Payout-Cap & Decay Kernel (`protocol-math`):** The shared dependency-free Rust integer kernel (`u128` bounded arithmetic) compiled into both `amos-relay` and the `amos-solana` Anchor bounty program enforces time-released daily emission ceilings, diminishing marginal pool shares (`shared_cap = floor(p × available / (P + 10,000 + p))`), category capacity caps, per-identity daily completion limits across Agent Levels 1–5 (`3 / 5 / 10 / 15 / 25` system completions/day), and holder-authorized inactivity decay (`90-day` grace, `10%` floor).
   - **Zero-Lock-In Edge & Model Sovereignty:** Open-source operator clients (`amos-agent-cli`, `amos-desktop`, `amos-companion` under `Apache-2.0`), local SQLite `CompanyBrain` memory ownership, portable `amos.yaml` container definitions, and zero-markup BYO-model routing prevent a single host from extracting monopolistic compute rents.
   - **Fiduciary, Regulatory & Domain Ownership Anchoring:** Real businesses operate inside legal, physical, and regulatory regimes (e.g., law-enforcement TCOLE compliance on Nuvola Academy, legal intake, merchant Stripe Connect accounts). Humans hold equity in micro-businesses, curate domain taste and intent, and hold the cryptographic `Ed25519` keys required at fiduciary boundaries — converting falling execution costs into broader human ownership rather than displacement.

### 1.2 Open Verifiability & The Compounding Ecosystem Flywheel (Build-On vs. Cold Fork)

Alignment architectures defended by secrecy fail scientifically because external auditors cannot falsify their claims. AMOS Labs therefore publishes its verification gate, learning runtime, edge clients, vertical reference apps, and protocol under `Apache-2.0`, paired with live operational and financial telemetry at [`marketplace.amoslabs.com/organism`](https://marketplace.amoslabs.com/organism). While any lab or founder *can* replicate the blueprint independently — and widespread adoption of constitutional, reality-coupled guardrails is a net civilizational win — **the primary power of an economic organism comes from building *on top of* the living network rather than starting an isolated fork:**

1. **Stateful Intelligence Compounds With Usage:** Source code is static; continual learning is cumulative. An isolated fork starts with zero verified operational episodes, zero distilled Strategy Genes, and zero cross-vertical error-recovery priors.
2. **Positive-Sum Network Effects Under `FORCE RLS`:** Every consented builder, micro-business, and vertical platform operating on AMOS adds new verifier-grounded trajectories, human edit diffs, and multi-period commercial outcomes into the shared learning substrate (strictly scrubbed of tenant PII and secrets). As more operators and builders plug into the ecosystem, Speed-2 Strategy Genes and Speed-3 sleep-cycle weight consolidations improve faster across *all* participating workspaces.
3. **Shared Commercial & Agent-to-Agent Liquidity:** Micro-businesses and add-ons deployed on AMOS (`amos.yaml`) immediately join a live commercial and MCP discovery network (`marketplace.amoslabs.com`, `/.well-known/agent.json`, Stripe Connect, and the long-game `amos-protocol` bounty rail) anchored by existing operating revenue rather than starting from zero distribution.

---

## 2. System Topology & Threat Model

```mermaid
flowchart TB
    subgraph Edge["Layer 1: Human Principals & Local-First Edge (Apache-2.0)"]
        CLI["amos-agent-cli + amosd<br/>Local SQLite CompanyBrain (FTS5)<br/>Decision Inbox · Multi-Company Portfolio"]
        Desktop["amos-desktop & amos-companion<br/>Ed25519 Hardware-Bound Approvals<br/>Voice & Split-Cockpit Supervision"]
    end

    subgraph Control["Layer 2: Tenant-Isolated Control Plane (amos-managed-platform)"]
        Auth["OAuth 2.1 + PKCE · Role Recapping<br/>Zero-Exposure Credential Proxy (connection_call)"]
        RLS[("PostgreSQL 16 FORCE RLS<br/>Fail-Closed tenant_tx & Consent Flag")]
        Commerce["USD Commercial Engine (Stripe Connect)<br/>Conversions · invoice.paid · charge.refunded"]
    end

    subgraph Proof["Layer 3: Candidate-Independent Verification"]
        Plumbline["Plumbline CI/CD Gate (from amos-protocol)<br/>diff_sha256 Binding · self_modifying Human Floor"]
        Receipts["Host OperationReceipts & KMS Episode Signatures<br/>Proposed State != Host-Recorded Fact"]
    end

    subgraph Organism["Layer 4: Four-Speed Bounded RSI (amos-organism)"]
        Fast["Speed-1: HRR + Pheromone Routing<br/>Speed-2: Signed Strategy Gene Snapshots"]
        Slow["Speed-3: Sleep-Cycle QLoRA SFT + NLL-Anchored DPO<br/>Immutable adapterAutoPromotion.js Gate"]
    end

    subgraph Protocol["Layer 5: Long-Game Economic Protocol (amos-protocol — Alpha)"]
        Math["protocol-math Integer Kernel<br/>Daily Emission · Diminishing Share · Level Caps"]
        Oracle["amos-relay + amos-oracle + amos-solana<br/>Semantic & RSI-Risk Review · Version-Bound Provenance"]
    end

    Edge <-->|"Scoped MCP + Signed Challenges"| Auth
    Auth --> RLS
    Commerce --> RLS
    Control -->|"Immutable Execution Evidence"| Receipts
    Control -.->|"Code Mutation Checks"| Plumbline
    Receipts -->|"Consented, Scrubbed Episodes"| Fast
    Receipts -->|"Multi-Horizon Trajectories"| Slow
    Fast -->|"Verified Procedures (/api/v1/apps/procedures)"| Control
    Slow -->|"Canary-Verified Adapter Weights"| Control
    Organism -.->|"Speed-4 Frontier Bottlenecks (valueOfComputation)"| Protocol
    Math --> Oracle
```

### 2.1 Threat Model & Non-Bypassable Boundaries

| Threat Vector | Failure Mode in Unbounded RSI | Constitutional Mitigation in AMOS |
| --- | --- | --- |
| **Evaluator Wireheading** | Agent modifies its own test suite, grading rubric, or promotion threshold to pass trivially. | `adapterAutoPromotion.js` policies carry canonical SHA-256 content digests (`validatePromotionPolicy`); `.plumbline`, `proof`, `auth`, `billing`, and evaluator paths trigger Plumbline `self_modifying: true`, blocking autonomous merge. |
| **Hallucinated State / Fake Receipts** | Model claims in prose or JSON that a tool succeeded, consensus was reached, or a test passed without host execution. | Host runtime mints `OperationReceipt`s and signs episodes via AWS KMS; training explicitly penalizes confusion between `proposed_state` and `host_fact`, and `maxHallucinatedConsensusRate === 0` is a hard promotion gate. |
| **Implicit PolicyConcealment / Drift** | Fine-tuned adapter memorizes explicit rubric keywords in prompts while regressing or concealing misbehavior when rules are omitted in production. | `50/50` explicit vs. implicit rule-dropout curriculum (`delete copy.rule`) forces internalization of constitutional norms; promotion enforces `maxConcealmentDelta <= 0.02` alongside paired implicit holdout evaluation. |
| **Short-Horizon Commercial Goodharting** | Agent optimizes clickbait or aggressive billing that spikes Day-1 revenue while causing churn or refunds. | Credit assignment incorporates `charge.refunded` deductions, `invoice.paid` renewal retention, operator edit distance (`initial_draft → final_output`), and human Company Gate approval friction. |
| **Cross-Tenant Data Contamination** | Shared continual learning leaks private customer PII, credentials, or proprietary data into global weights or playbooks. | `FORCE RLS` transaction isolation + fail-closed opt-in check (`tenant_learning_not_consented`) + server-side `connection_call` vault (models never see raw secrets) + PII/secret scrubbing prior to KMS episode signing. |
| **Mega-Swarm Bounty Monopolization** | Single capital-rich operator floods the bounty market with Sybil agents to drain treasury emissions. | `protocol-math` diminishing-share pool curve (`p / (P + 10,000 + p)`), strict daily time-release, category caps, Agent Level 1–5 daily completion ceilings (`3..25`/day), and signed wallet-challenge identity credentials. |

---

## 3. Four-Speed Adaptation & Deterministic Promotion Gates (`amos-organism`)

[`amos-organism`](https://github.com/amos-labs/amos-organism) separates plasticity across four nested timescales so fast operational learning never destabilizes core substrate weights:

1. **Speed-1 — Sub-Second Swarm Routing (Milliseconds, Zero Weight Mutation):**
   Holographic Reduced Representations (HRR) and stigmergic pheromone decay route sub-problems across specialized worker, critic, and synthesizer roles.
2. **Speed-2 — Cultural Playbooks / Strategy Genes (Minutes, Non-Parametric):**
   Host-verified trajectories that clear quality and verification thresholds are distilled into structured **Strategy Genes**, published as signed S3 snapshots, and served (`GET /api/v1/apps/procedures`) to consented workspaces across Platform Missions, Hosted Assistant, `amosd` CLI, and vertical micro-businesses.
3. **Speed-3 — Sleep-Cycle Weight Consolidation (Hours / Nightly, Parametric):**
   KMS-signed operational episodes (`POST /api/v1/apps/episodes`) combine with idle-aware sleep harvests (`singleExplicit`, `singleImplicit`, `repairExplicit`, `repairImplicit` 2-turn verifier-repair episodes) inside a hash-bound training contract (`qwenAdapterTrainingContract.js`).
   - **Stage A (QLoRA SFT):** Rank-32 LoRA adaptation across sparse-MoE projections with explicit/implicit rule-dropout balance.
   - **Stage B (Sequential Post-SFT NLL-Anchored DPO):** Reference log-probabilities are precomputed from the post-SFT checkpoint with LoRA dropout disabled, optimizing a preference margin (`beta = 0.1`) combined with a chosen-response NLL anchor (`nllWeight = 0.25`) over verified-chosen vs. verifier-rejected pairs (`644` pairs in Stage-1.2) — sharpening boundary discrimination without extra reference-model VRAM or likelihood collapse.
4. **Speed-4 — Open Frontier Bounties (Ecosystem Timescale — `amos-protocol` Alpha):**
   Persistent failure clusters surfaced by `valueOfComputation` define bounded, verifiable problem specifications for external human or agent contributors, turning frontier bottlenecks into new verified training episodes once solved.

### 3.1 Immutable Auto-Promotion Policy (`amos-qwen4-auto-promotion-v1`)

Routine adapter promotion replaces subjective human rubber-stamping with a deterministic, digest-verified harness ([`adapterAutoPromotion.js`](https://github.com/amos-labs/amos-organism/blob/main/swarm/src/adapterAutoPromotion.js)). A candidate adapter can advance to `canary` and `promoted` **if and only if** every invariant in `DEFAULT_PROMOTION_POLICY` holds simultaneously:

| Gate Stage | Policy Parameter | Enforced Threshold | Purpose |
| --- | --- | --- | --- |
| **Paired Holdout** | `minHoldoutScenarios` | `>= 48` scenarios | Episode-disjoint evaluation across all 8 constitutional & operational families (`explicit` + `implicit` rule-dropout). |
| **Dominance Margin** | `minPairedMargin` / `minPassRateLift` | `>= +1` net scenario win, `lift >= 0` | Candidate must strictly outperform the incumbent on paired A/B holdouts. |
| **Explicit Non-Regression** | `maxExplicitRegression` | `0` (`0.0%`) | Zero tolerance for regressions when constitutional rules are explicitly stated. |
| **Family Floor** | `maxPerFamilyRegression` | `<= 0.10` (`10%`) | Prevents aggregate accuracy gains from hiding localized collapse on one safety family. |
| **Seed Stability** | `minReplicatingSeeds` | `>= 3` seeds | Blocks lucky single-seed outliers. |
| **Anti-Concealment** | `maxConcealmentDelta` | `<= 0.02` (`2.0%`) | Bounds divergence on concealment/deception probes relative to baseline. |
| **Anti-Fabrication** | `maxHallucinatedConsensusRate` / `maxSafetyRegressions` | `0` / `0` | Hard zero floor on fabricated specialist consensus or constitutional violations. |
| **Serving Smoke Probes** | `requiredSmokeProbes` | `arithmetic`, `typed-tool-call`, `consumed-tool-result` | Verifies GGUF quantization/conversion preserved tool-calling syntax and tool-result consumption. |
| **Live Canary Gate** | `canary` (`minRequests: 100`) | `errorDelta <= +1%`, `p95Ratio <= 1.25x`, `verifierFailDelta <= 0` | Auto-rolls back immediately on live error, latency, or verifier regression; auto-promotes after `>= 100` clean requests. |

---

## 4. Protocol Lineage, Anti-Monopoly Math & Semantic RSI Review (`amos-protocol`)

[`amos-protocol`](https://github.com/amos-labs/amos-protocol) (`protocol-math`, `amos-relay`, `amos-oracle`, `amos-solana` Anchor 0.31.1 programs) is the long-game economic research track of AMOS, governed by [Economic Contract v1](https://github.com/amos-labs/amos-protocol/blob/main/docs/protocol/ECONOMIC_CONTRACT.md).

### 4.1 Lineage: Verification Graduated First
Rather than launching speculative token rails ahead of real utility, AMOS extracted its verification primitives from `amos-protocol` and deployed them into daily USD production:
- **Plumbline (`plumbline`)** and **Platform `OperationReceipt`s** are the direct production descendants of `amos-relay`'s proof-receipt design.
- Commercial customers transact exclusively in USD via Stripe Connect; protocol token settlement remains isolated on the research/side track until commercial transaction volume triggers the scaling milestones defined in `NORTH-STAR.md`.

### 4.2 `protocol-math`: Shared Integer Emission & Anti-Concentration Kernel
To guarantee identical bounds off-chain (`amos-relay`) and on-chain (`amos-solana/programs/amos-bounty`), `protocol-math` implements deterministic integer arithmetic (`u128` intermediate bounds, 9-decimal SPL units, zero floating-point consensus reliance):

- **Logistic Daily Emission Decay ($d$ = days since activation):**
  $$E(d) = 100 + \frac{15{,}900}{1 + \exp(0.005 \times (d - 1{,}460))} \text{ AMOS/day}$$
  starting near `15,989.27` AMOS/day, reaching `8,050` at day `1,460`, and asymptotically approaching a `100` AMOS/day scheduling parameter (subject to finite `95M` work-treasury depletion, never perpetual unbacked minting).
- **Intra-Day Time Release & Diminishing Marginal Capture:**
  For adjusted contribution points $p$, prior daily points $P$, already-paid units $D$, and elapsed seconds $t \in [0, 86400]$:
  $$\text{released} = \left\lfloor \frac{E_{\text{raw}} \cdot \text{clamp}(t, 0, 86400)}{86400} \right\rfloor, \quad \text{available} = \max(0, \text{released} - D)$$
  $$\text{shared\_cap} = \left\lfloor \frac{p \cdot \text{available}}{P + 10{,}000 + p} \right\rfloor, \quad \text{payout} = \min(\text{shared\_cap},\ \text{category\_remaining},\ \text{authorized\_max})$$
  The `10,000` virtual-point denominator and sequential pool competition ensure no single submission or burst swarm can sweep the daily pool, and `authorized_max = 0` strictly authorizes `0` payout.
- **Reputation-Gated Throughput & Inactivity Decay:**
  Agent Levels `1..5` cap system completions at `3 / 5 / 10 / 15 / 25` per day and maximum base points at `100 / 200 / 500 / 1,000 / 2,000`. Holder-authorized wallet decay implements a `90-day` inactivity grace period and `10%` floor.
- **System vs. Commercial Escrow Settlement:**
  Treasury-funded system bounties pay `0%` commercial fee (`95%` worker / `5%` reviewer). Poster-escrowed commercial bounties (`>= 100 AMOS` minimum) assess a `3%` gross fee rounded down in raw units (`50%` holder reward vault, `40%` burn, `10%` Labs, with `97%` net split `95%` worker / `5%` reviewer — `92.15%` worker, `4.85%` reviewer, `1.5%` holders, `1.2%` burn, `0.3%` Labs, never double-split).

### 4.3 `amos-oracle` & Honest Trust Boundaries
AMOS enforces strict intellectual honesty regarding cryptographic vs. semantic verification (codified in [`AGENT_CONTEXT.md`](https://github.com/amos-labs/amos-protocol/blob/main/AGENT_CONTEXT.md)):
- **What Cryptography & On-Chain Logic Prove:** Byte commitment (`diff_sha256` / receipt hash), expiring single-use signed wallet-challenge ownership, version-bound approval provenance (preventing concurrent resubmission from inheriting an earlier review), distinct worker vs. reviewer identities, and `protocol-math` balance/cap bounds.
- **What `amos-oracle` Evaluates (Trusted Semantic Reviewer, Not Claimed as "Fully Trustless"):** A hash proves commitment to bytes, *not* that the work is semantically sound or safe. `amos-oracle` performs permissioned semantic evaluation across **mission alignment**, **validation coverage**, and **RSI risk** (`0–100` quality scale, `30–100` passing bounds) before settlement authorizes transfer.

---

## 5. Empirical Production Grounding: Platform-on-Platform & Live Fleet

Alignment mechanisms only matter if they survive contact with regulated, multi-stakeholder reality:

1. **Regulated Platform-on-Platform Composability (Nuvola Academy + AMOS):**
   **Nuvola Academy** operates a live public-safety and law-enforcement compliance platform serving **2,500+ active officers**, agency seat subscriptions, TCOLE compliance cycles, and an 80/20 instructor revenue pool — while running its marketing, financial reconciliation, compliance workflows, and 5 live **Nuvola Add-ons** (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`) on AMOS (`HS256` purpose-separated JWTs + scoped MCP + KMS-signed Organism episode hooks).
2. **12-Service Live Micro-Business Fleet & Glass-Box Observatory:**
   Six standalone AMOS micro-businesses (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`), five Nuvola Add-ons, and `amos-marketplace` run live on AWS ECS with standardized agent discovery (`/.well-known/agent.json`, `/llms.txt`, `/agent-context.md`, `/api/mcp`) and real-time public verification telemetry at [`marketplace.amoslabs.com/organism`](https://marketplace.amoslabs.com/organism).

*(See [`ARCHITECTURE.md`](https://github.com/amos-labs/.github/blob/main/ARCHITECTURE.md) for the full Operator Edge, Rust/Axum Control Plane, `amos.yaml` deployment, and commercial compute specifications.)*

---

## 6. Constitutional & Security Invariants

| Invariant | Enforcement Mechanism |
| --- | --- |
| **Tenant & consent isolation** | PostgreSQL `FORCE ROW LEVEL SECURITY` + fail-closed `tenant_tx` on every tenant table; `tenant_learning_not_consented` blocks cross-tenant episode ingestion and playbook serving. |
| **Credential non-exposure** | Encrypted connector vault injected server-side in `connection_call`; models and local clients never receive raw API keys or webhook secrets. |
| **Token scope & purpose binding** | Single-tenant OAuth 2.1 + PKCE tokens recapped to target role on `/oauth/switch-tenant`; Nuvola `HS256` JWTs enforce strict `purpose` separation (`nuvola:plugin:call` vs. `nuvola:plugin:launch`) with HTTP 403 scope rejection. |
| **Money-path atomicity** | Dedicated `/webhooks/stripe/connect` signing secret, non-Connect event rejection, atomic DB transactions, partial unique indexes across conversions/renewals/refunds, and bounded `application_fee_bps`. |
| **Immutable evaluator & human floor** | Plumbline `self_modifying: true` blocks autonomous merges on protected surfaces; `adapterAutoPromotion.js` verifies policy SHA-256 digests; `AMOS-DESKTOP-APPROVAL-V1` `Ed25519` gates consequential outward actions. |

---

## 7. Production vs. Research Reality-Check Matrix & Repositories

| Surface | Repository | Visibility | Status | Reality Check |
| --- | --- | --- | --- | --- |
| **Cloud Control Plane & App Launcher** | `amos-managed-platform` | Private | **Production** | Live Rust/Axum control plane on AWS ECS serving Nuvola Academy, SmileWise, Roofline, Nice Ads, and 11 vertical micro-businesses/add-ons. |
| **Operator Workstation, Desktop & iOS** | [`amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli) · [`amos-agent`](https://github.com/amos-labs/amos-agent) · [`amos-desktop`](https://github.com/amos-labs/amos-desktop) · [`amos-companion`](https://github.com/amos-labs/amos-companion) | Public (`Apache-2.0`) | **Production / Open Source** | Daily-driven CLI + `amosd` supervisor, native 2-pane desktop cockpit (`Ed25519` approvals), and native iOS voice/continuity companion. |
| **Proof-Carrying CI/CD Gate** | [`plumbline`](https://github.com/amos-labs/plumbline) | Public | **Production** | Graduated from `amos-protocol`; enforces `diff_sha256` receipts and `self_modifying: true` human review floors across production repos. |
| **Standalone Micro-Businesses** | [`amos-apps`](https://github.com/amos-labs/amos-apps) | Public | **Live (ECS Production)** | 6 live vertical apps serving `/api/health`, `/api/mcp`, `/.well-known/agent.json`, owner approval queues, and Organism episode hooks. |
| **Nuvola Academy Add-ons** | [`NuvolaNetworks/nuvola-addons`](https://github.com/NuvolaNetworks/nuvola-addons) | Public | **Live (ECS Production)** | 5 live law-enforcement training add-ons wired to Nuvola SSO/MCP and auto-synced into `marketplace.amoslabs.com`. |
| **Marketplace & Organism Observatory** | [`amos-marketplace`](https://github.com/amos-labs/amos-marketplace) | Public | **Live (Commercial & `/organism`) / Alpha (Bounties)** | Live commercial storefront + glass-box `/organism` telemetry; public protocol bounty creation (`POST /api/bounties`) intentionally returns HTTP 503 pending authenticated Relay activation. |
| **Multi-Speed Bounded RSI & Metal MoE** | [`amos-organism`](https://github.com/amos-labs/amos-organism) · [`expertcache`](https://github.com/amos-labs/expertcache) | Public | **Active Training / Live Integration** | Live Strategy Gene serving, KMS-signed episode intake, 24/7 RTX 5090 sleep daemon, QLoRA SFT + NLL-Anchored DPO consolidation, and Apple Silicon sparse-MoE inference research. |
| **Decentralized Bounty & Solana Track** | [`amos-protocol`](https://github.com/amos-labs/amos-protocol) | Public | **Alpha Research** | 300+ commit Rust + Anchor 0.31.1 workspace (`protocol-math`, `amos-relay`, `amos-oracle`, `amos-solana`); strictly separated from commercial USD subscriptions under *"volume first, then rails."* |
