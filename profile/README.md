# agentic-framework-skills

A collection of **autonomous, agent-agnostic skills** curated by
[Jean Machuca](https://github.com/jeanmachuca) that turn a single command or event into a
complete deliverable product — from web apps and hardware/software blueprints to continuously
orchestrated request pipelines — emitted as structured output.

Skills are system prompts loadable by any agent via the [`skills`](https://github.com/vercel-labs/skills)
CLI (`npx skills`).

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

**Categories:** **Synthesis Engine** — `WHAT → INIT` staged pipeline producing a complete product. **Domain Engine** — same synthesis architecture (dual-mode, `STAGE-100 → 700`, terminal code) applied to a domain artifact: specifications, secret governance, or research programs. **Runtime Engine** — continuous control plane with no `INIT` pipeline. **Ruleset** — always-applied rules, no pipeline.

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

## License

All skills are distributed under the **MIT License**. See each repository for details.

## Sponsor

These skills are open and free. If they help your workflow, consider sponsoring the author:
https://github.com/sponsors/jeanmachuca
