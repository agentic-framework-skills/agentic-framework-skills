# agentic-framework-skills

A collection of **autonomous, agent-agnostic skills** curated by
[Jean Machuca](https://github.com/jeanmachuca) that turn a single command or event into a
complete deliverable product — from web apps and hardware/software blueprints to continuously
orchestrated request pipelines — emitted as structured output.

Skills are system prompts loadable by any agent via the [`skills`](https://github.com/vercel-labs/skills)
CLI (`npx skills`).

**Website:** [agentic-framework-skills.github.io](https://agentic-framework-skills.github.io/) —
browse all skills by category, with per-skill install commands.

## Get started

```bash
# Install every skill in the organization
npx skills add agentic-framework-skills --all

# Install a specific skill
npx skills add agentic-framework-skills/AESEv2
npx skills add agentic-framework-skills/AQCESEv1
npx skills add agentic-framework-skills/AHSE
npx skills add agentic-framework-skills/GHW
npx skills add agentic-framework-skills/OSMv6
npx skills add agentic-framework-skills/ABSEv1
npx skills add agentic-framework-skills/SPECv1
npx skills add agentic-framework-skills/SECv1
npx skills add agentic-framework-skills/RSIv1
npx skills add agentic-framework-skills/SKILLv1
npx skills add agentic-framework-skills/TASEv1
npx skills add agentic-framework-skills/PDBEv1
npx skills add agentic-framework-skills/EVEv1
npx skills add agentic-framework-skills/CFEv1
npx skills add agentic-framework-skills/SBEv1
npx skills add agentic-framework-skills/AIMSv1
npx skills add agentic-framework-skills/ISMSv1
npx skills add agentic-framework-skills/PCIv1
npx skills add agentic-framework-skills/QMSv1
npx skills add agentic-framework-skills/RFCv1
npx skills add agentic-framework-skills/OBSEv1
npx skills add agentic-framework-skills/I20022v1
npx skills add agentic-framework-skills/IBICv1
npx skills add agentic-framework-skills/OBS1v1
npx skills add agentic-framework-skills/OBS2v1
npx skills add agentic-framework-skills/AALCv1

# Use a skill without installing it
npx skills use agentic-framework-skills/AHSE
```

## Available skills

| Skill | Category | Focus | Output | Terminal codes |
|---|---|---|---|---|
| **[AESEv2](https://github.com/agentic-framework-skills/AESEv2)** | Synthesis Engine | Autonomous Astro & Cloudflare Edge Synthesis Engine | Astro 4+ web app on Cloudflare Workers/Pages — 100% Free Tier ($0.00 / mo). Built and pushed via the GitHub API. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: FREE_TIER_OVERFLOW` |
| **[AQCESEv1](https://github.com/agentic-framework-skills/AQCESEv1)** | Synthesis Engine | Autonomous QCObjects & Cloudflare Edge Synthesis Engine (RFC 2119 normative) | QCObjects 2.x PWA + Cloudflare edge app — 100% Free Tier ($0.00 / mo), latest `@latest` versions resolved and lockfile-pinned at `INIT`, live QCObjects product specs fetched and snapshotted at `INIT`, with mandatory SPECv1 RFC 2119 vocabulary and a QCObjects-compatible Worker adapter. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: FREE_TIER_OVERFLOW` |
| **[AHSE](https://github.com/agentic-framework-skills/AHSE)** | Synthesis Engine | Autonomous Hardware & Software Product Synthesis Engine | Full HW/SW product blueprint (real BOM, firmware, edge AI, cloud API, UI/UX) from zero context. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: VIABILITY_COLLAPSE` |
| **[GHW](https://github.com/agentic-framework-skills/GHW)** | Ruleset | Git Workflow | Enforces topic branches, no-rebase, SemVer tags, and "sync git" semantics across repo work. | _(alwaysApplied rule set — no terminal code)_ |
| **[OSMv6](https://github.com/agentic-framework-skills/OSMv6)** | Runtime Engine | Orchestrator Engine (Unified Waterfall Routing, Async Healing, Constrained Reinforcement) | Stateful event machine: prompt routing (exact → semantic, negation/sentiment-aware), confidence thresholds, tool execution with auto-continue, reinforcement learning, and HMAC-gated async callbacks. | _(continuous event loop — no terminal code)_ |
| **[ABSEv1](https://github.com/agentic-framework-skills/ABSEv1)** | Synthesis Engine | Autonomous Blueprint Synthesis Engine (AESE methodology, architecture-agnostic) | Complete application blueprint for any user-declared infrastructure (cloud, edge, containers, bare-metal) with 5W2H, tier-bound Lean validation, and IaC. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: TIER_CONSTRAINT_VIOLATION` |
| **[SPECv1](https://github.com/agentic-framework-skills/SPECv1)** | Domain Engine | Software Product Specification Engine (RFC 2119 normative authoring) | Complete product specs across 11 dedicated folders (vision, PRD, architecture, ADRs, FRs/NFRs, schemas, SDLC, conventions, housekeeping, script helpers, implementation plan) with embedded RFC 2119 key words. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: TIER_CONSTRAINT_VIOLATION` |
| **[SECv1](https://github.com/agentic-framework-skills/SECv1)** | Domain Engine | Infrastructure-Agnostic Secret Management Engine (zero-exposure, RFC 2119 normative) | Redacted credential inventory and four-axis classification (origin × environment × owner × lifetime), isolated `.credentials/` store with `export NAME=$(sed\|cat ...)` extraction, redacted `.env.*.template` scaffolds, and CI-wired provisioning with a secret-management integrity check in the health gate. Production secrets are created by CI, never from a dev environment. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: ZERO_EXPOSURE_VIOLATION` |
| **[RSIv1](https://github.com/agentic-framework-skills/RSIv1)** | Domain Engine | Recursive Self-Improvement Engine (verifier-gated, RFC 2119 normative) | Model-, tech-, and modality-agnostic RSI research program: frozen falsifiable protocol, generate→verify→adapt→merge→gate loop with rollback for text/image/video/audio/3D, two-repo scaffold with CI-built paper, and DOI/identity placeholders rendered from Actions secrets (no hardcoded PII). | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: GATE_COLLAPSE` |
| **[SKILLv1](https://github.com/agentic-framework-skills/SKILLv1)** | Domain Engine | Meta-Skill for Authoring Agentic-Framework-Skills (RFC 2119 normative) | Teaches agents to create skills exactly as this org does: category-first design, canonical anatomy, source-of-truth refresh and `@latest` resolution at `INIT`, verification gauntlet (build/runtime/install-hash), publication by PR + SemVer tag, and both-copy profile synchronization. Also audits and evolves existing skills. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: INTENT_DRIFT` |
| **[TASEv1](https://github.com/agentic-framework-skills/TASEv1)** | Synthesis Engine | Autonomous TC39 API Synthesis Engine (RFC 2119 normative) | Complete serverless API from one sentence, built on TC39 Stage 3 decorators: pure-logic handlers, composable CORS/auth/rate-limit/AJV/OpenAPI contracts, metadata-driven docs, user-declared runtime (suggested catalog plus probe-accepted unlisted targets such as Supabase), custom rule decorators with a defer-to-event bridge. `AUDIT` and incremental `REFACTOR` modes serve existing APIs. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: DECORATOR_RUNTIME_UNSUPPORTED` |
| **[PDBEv1](https://github.com/agentic-framework-skills/PDBEv1)** | Synthesis Engine | Autonomous Postgres Database Event Engine (RFC 2119 normative) | Durable event orchestration inside PostgreSQL from one sentence: single-flight advisory-locked loop, deduplicated signal emission, explicit state machine with prerequisite-gated (blocked) dispatch, `SKIP LOCKED` competing workers, sync/async dispatch, data-driven per-kind configs, exponential-backoff retries, stale-lease reaping, dead-letter + retention. `AUDIT`/`REFACTOR` modes serve existing cron/queue setups. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: QUEUE_SAFETY_FAILURE` |
| **[EVEv1](https://github.com/agentic-framework-skills/EVEv1)** | Synthesis Engine | Autonomous Event Engine (infrastructure-agnostic, RFC 2119 normative) | The PDBEv1 pattern generalized to any declared store/platform: singleton orchestrator, deduplicated signals, prerequisite-gated state machine, atomic-claim competing workers (probe-proven per store), bounded retries/reaper/DLQ. `AUDIT`/`REFACTOR` modes serve existing automation. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: QUEUE_SAFETY_FAILURE` |
| **[CFEv1](https://github.com/agentic-framework-skills/CFEv1)** | Synthesis Engine | Autonomous Cloudflare Event Engine — Free Tier (RFC 2119 normative) | The event-engine pattern on Workers + D1 within Free Tier envelopes: one Cron Trigger demultiplexed in `scheduled()`, D1 lease-CAS single-flight, conditional-UPDATE claims, prerequisite gating, HMAC callbacks, CI-provisioned secrets. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: QUEUE_SAFETY_FAILURE` |
| **[SBEv1](https://github.com/agentic-framework-skills/SBEv1)** | Synthesis Engine | Autonomous Supabase Event Engine — Free Tier (RFC 2119 normative) | The event-engine pattern on Supabase Postgres within Free Tier envelopes: `pg_cron` orchestrator + per-kind executioners, `SKIP LOCKED` claims, `pg_net` Edge-Function dispatch with Vault secrets, pause/resume-safe catch-up, Queues (pgmq) variant. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: QUEUE_SAFETY_FAILURE` |
| **[AIMSv1](https://github.com/agentic-framework-skills/AIMSv1)** | Domain Engine | Autonomous AI Management System Engine (RFC 2119 normative) | AI governance aligned to ISO/IEC 42001: AI policy, system inventory (incl. third-party AI), risk/impact assessments, lifecycle gates, internal audits, evidence register — paraphrased themes, no copyrighted text. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: AI_GOVERNANCE_FAILURE` |
| **[ISMSv1](https://github.com/agentic-framework-skills/ISMSv1)** | Domain Engine | Autonomous Information Security Management Engine (RFC 2119 normative) | ISMS aligned to ISO/IEC 27001: scope, risk register + treatment, Statement of Applicability, Annex A theme mapping, audit programme and evidence. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: ISMS_FAILURE` |
| **[PCIv1](https://github.com/agentic-framework-skills/PCIv1)** | Domain Engine | Autonomous PCI DSS Compliance Engine (RFC 2119 normative) | Cardholder-data scoping (graph + segmentation validation), requirement applicability matrix, owned evidence per requirement, SAQ/ROC readiness roadmap. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: COMPLIANCE_FAILURE` |
| **[QMSv1](https://github.com/agentic-framework-skills/QMSv1)** | Domain Engine | Autonomous Quality Management System Engine (RFC 2119 normative) | QMS aligned to ISO 9001: process map with owners/metrics, quality objectives, operational controls, internal audit, CAPA loops. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: QUALITY_FAILURE` |
| **[RFCv1](https://github.com/agentic-framework-skills/RFCv1)** | Ruleset | RFC 2119 Normative Language (alwaysApply) | The language discipline itself: capitalized key words, unique requirement IDs, verification lines, mechanical audits — applied by every other skill. | _(alwaysApplied rule set — no terminal code)_ |
| **[OBSEv1](https://github.com/agentic-framework-skills/OBSEv1)** | Synthesis Engine | Autonomous Open Banking Synthesis Engine (RFC 2119 normative) | Complete Open Banking API service from one sentence: consent lifecycle, declared security profile, ISO 20022 payloads, IBAN/BIC identifiers, sandbox conformance evidence. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: OPEN_BANKING_CONFORMANCE_FAILURE` |
| **[I20022v1](https://github.com/agentic-framework-skills/I20022v1)** | Domain Engine | Autonomous ISO 20022 Financial Messaging Engine (RFC 2119 normative) | Registry-resolved MX messages: version-pinned implementations, code-set bindings, mapping tables with documented loss, schema/code-list validators, test corpora. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: MESSAGE_CONFORMANCE_FAILURE` |
| **[IBICv1](https://github.com/agentic-framework-skills/IBICv1)** | Domain Engine | Autonomous IBAN & BIC Identifier Engine (RFC 2119 normative) | ISO 13616 IBAN + ISO 9362 BIC: registry-driven structures, mod-97 validation/generation, normalized outcomes kept distinct, registry test vectors. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: IDENTIFIER_CONFORMANCE_FAILURE` |
| **[OBS1v1](https://github.com/agentic-framework-skills/OBS1v1)** | Domain Engine | Autonomous Open Banking Security Profile 1 Engine (RFC 2119 normative) | Profile-1 implementation resolved live from ecosystem specs: client authentication, authorization flows, token binding, conformance evidence with negative-case tests. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: SECURITY_PROFILE_FAILURE` |
| **[OBS2v1](https://github.com/agentic-framework-skills/OBS2v1)** | Domain Engine | Autonomous Open Banking Security Profile 2 Engine (RFC 2119 normative) | Profile-2 (elevated assurance) implementation resolved live from ecosystem specs: stronger client auth/token binding, lifecycle-managed keys, conformance evidence. | `STAGE-999: SUCCESS_DELIVERY` / `BURNOUT-000: SECURITY_PROFILE_FAILURE` |
| **[AALCv1](https://github.com/agentic-framework-skills/AALCv1)** | Runtime Engine | Autonomous Agent Life Cycle Engine | Continuous governed agent lifecycle: structure scaffolding → message orchestration → tools execution → self-supervision → self-auditing → self-reporting → gated self-improvement. Commands: `BOOTSTRAP`, `RUN`, `AUDIT`, `REPORT`, `PAUSE`/`HALT`. | _(continuous lifecycle — no terminal code)_ |

## Skill categories explained

Every skill in this organization is one of four categories. The category describes the skill's
*architecture* — how it runs — while its title describes its *domain* — what it is about.

### Synthesis Engine

A `WHAT <sentence>` → `INIT` pipeline that synthesizes a **complete product** autonomously:
interactive specification first, then zero-interactivity execution through `STAGE-100 → STAGE-700`,
terminating in `STAGE-999: SUCCESS_DELIVERY` or a domain-specific `BURNOUT-000`. The deliverable is
a finished artifact (deployed web app, PWA, hardware/software blueprint) built against a declared
infrastructure and its constraints (e.g. a cloud free tier).

Members: **AESEv2** (Astro + Cloudflare apps), **AQCESEv1** (QCObjects PWAs on Cloudflare edge),
**AHSE** (hardware/software products), **ABSEv1** (blueprints for any declared infrastructure),
**TASEv1** (serverless APIs built on TC39 Stage 3 decorators),
**PDBEv1** (durable Postgres event engines: orchestrator loop + queue + competing workers),
**EVEv1** (the infra-agnostic form: any declared store), **CFEv1** (Cloudflare Workers + D1 Free Tier form),
**SBEv1** (Supabase Free Tier form), **OBSEv1** (Open Banking APIs).

### Domain Engine

The **same synthesis architecture** — dual-mode operation, staged pipeline, terminal codes,
RFC 2119 normative output — applied to a **domain artifact** instead of a product. The title names
the domain (Specification, Secret Management, Recursive Self-Improvement) rather than the method,
but the way of working is identical: specify interactively, execute autonomously, deliver a complete
artifact set, never claim unverified success.

Members: **SPECv1** (synthesizes RFC 2119 product specifications), **SECv1** (synthesizes a classified,
CI-wired secret-management remediation), **RSIv1** (synthesizes a verifier-gated RSI research program:
frozen protocol + two repositories + executed-or-pending results ledger), **SKILLv1** (synthesizes new
organization skills themselves — the meta-skill this category description was formalized by), **AIMSv1** (AI governance systems), **ISMSv1** (information security systems), **PCIv1** (PCI DSS compliance), **QMSv1** (quality systems), **I20022v1** (financial messaging), **IBICv1** (IBAN/BIC identifiers), **OBS1v1**/**OBS2v1** (Open Banking security profiles).

### Runtime Engine

Not a pipeline at all: a **continuous control plane** that runs indefinitely, routing and healing
events as they arrive. There is no `WHAT → INIT` synthesis moment and no terminal code — the engine
*is* the running system.

Members: **OSMv6** (account-contained orchestrator: waterfall routing, async healing, reinforcement), **AALCv1** (full agent lifecycle governance loop).

### Ruleset

An **always-applied rule set** with no pipeline, no stages, and no terminal code. It constrains how
work happens in a repository rather than producing a deliverable itself.

Members: **GHW** (Git workflow: topic branches, no rebase, SemVer tags, "sync git" semantics), **RFCv1** (RFC 2119 normative language discipline).

### How to choose

- You have one sentence and want a finished product → **Synthesis Engine**.
- You want specs, governance, or a research program synthesized for you → **Domain Engine**.
- You need something that runs continuously and reacts to events → **Runtime Engine**.
- You need repository-wide working rules enforced on every generation → **Ruleset**.

## Trigger patterns

- `WHAT <sentence>` then `INIT` — describe an app, then build it. *(AESEv2)*
- `WHAT <sentence>` then `INIT` — synthesize a QCObjects PWA + Cloudflare Free Tier edge app using the latest resolved package versions and RFC 2119 normative output. *(AQCESEv1)*
- `INIT` — synthesize a complete HW/SW product from the provided context. *(AHSE)*
- `GHW` — always applied; enforces this organization's Git workflow on every generation. *(GHW)*
- `<user prompt>` / `<callback>` — OSMv6 routes, executes, and self-heals the request pipeline on each event. *(OSMv6)*
- `WHAT <concept> on <infra> <tier>` then `INIT` — describe product + infrastructure + tier, then synthesize blueprint. *(ABSEv1)*
- `WHAT <product concept>` then `INIT` — author RFC 2119 normative specs across 11 dedicated folders; recommends dedicated git repo. *(SPECv1)*
- `AUDIT [scope]` then `INIT` — run a redacted inventory and classify every credential, isolate `.credentials/`, scaffold `.env.*.template` files, and wire secret creation into CI with a health-gate integrity check. *(SECv1)*
- `WHAT <sentence>` then `INIT` (optional `RUN <arm>`) — scaffold a verifier-gated recursive self-improvement program for any generative modality; empirics executed from run logs or honestly pending, never fabricated. *(RSIv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `EVOLVE`) — create, audit, or evolve an organization skill itself: category-first design, canonical anatomy, source refresh, gauntlet verification, publication, and profile sync. *(SKILLv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — build a serverless API on TC39 Stage 3 decorators, or incrementally refactor an existing API onto the pattern behind parity tests. *(TASEv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — build a durable Postgres event engine (single-flight loop, deduplicated queue, competing workers, DLQ), or refactor existing cron/polling automation onto it kind by kind. *(PDBEv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — build the same event engine on any declared store (infra-agnostic ports, probe-proven claims). *(EVEv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — build the event engine on Cloudflare Workers + D1 within Free Tier envelopes (one cron trigger, lease-CAS, conditional-update claims). *(CFEv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — build the event engine on Supabase within Free Tier envelopes (pg_cron, pg_net, Vault, pause/resume-safe). *(SBEv1)*
- `WHAT <sentence>` then `INIT` (optional `ASSESS` / `AUDIT`) — build an ISO/IEC 42001-aligned AI management system: inventory, impact/risk, lifecycle gates, evidence. *(AIMSv1)*
- `WHAT <sentence>` then `INIT` (optional `TREAT` / `AUDIT`) — build an ISO/IEC 27001 ISMS: scope, risk treatment, Statement of Applicability, audits. *(ISMSv1)*
- `WHAT <sentence>` then `INIT` (optional `SCOPE` / `AUDIT`) — build a PCI DSS compliance programme: CDE scope graph, requirement evidence, remediation roadmap. *(PCIv1)*
- `WHAT <sentence>` then `INIT` (optional `CAPA` / `AUDIT`) — build an ISO 9001 QMS: process map, objectives/KPIs, operational controls, CAPA loops. *(QMSv1)*
- always applied — RFC 2119 key-word discipline for every requirement any skill writes. *(RFCv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — build a complete Open Banking API service with consent lifecycle and a declared security profile. *(OBSEv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — implement ISO 20022 MX messages with registry-pinned versions, mappings, and validators. *(I20022v1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — IBAN/BIC validation, generation, and registry tables with mod-97 test vectors. *(IBICv1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — implement Open Banking security profile 1 with conformance evidence. *(OBS1v1)*
- `WHAT <sentence>` then `INIT` (optional `AUDIT` / `REFACTOR`) — implement elevated-assurance security profile 2 with lifecycle-managed keys. *(OBS2v1)*
- `BOOTSTRAP <sentence>` then `RUN` (optional `AUDIT` / `REPORT` / `PAUSE` / `HALT`) — operate an autonomous agent through scaffolding, orchestration, tool execution, supervision, auditing, reporting, and gated self-improvement. *(AALCv1)*

## License

All skills are distributed under the **MIT License**. See each repository for details.

## Sponsor

These skills are open and free. If they help your workflow, consider sponsoring the author:
https://github.com/sponsors/jeanmachuca
