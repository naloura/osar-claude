# Changelog

All notable changes to this toolkit will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.0.0-claude] — 2026-05-02

### Added

- **Claude Edition fork** of the model-agnostic v1 toolkit, tailored for Anthropic Claude across three surfaces — Skill (primary, Claude Code / Cowork / Agent SDK), claude.ai Project (Pro / Team / Enterprise), and Agent SDK / API (programmatic with prompt caching).
- `SKILL.md` — the Anthropic Skill manifest with YAML frontmatter (name, description, allowed-tools) and orchestration body. Activates on requests to "review", "assess", "audit", or "evaluate" an asset. Single Skill folder works in Claude Code, Cowork mode, and the Agent SDK with no changes.
- `Project_System_Prompt.md` — ready-to-paste system prompt for claude.ai Projects on Pro / Team / Enterprise. Includes the four conversation starters and adapts the Skill's logic for the Project surface (no programmatic tool access).
- `Deployment_Guide.md` — end-to-end deployment guide for all three paths: Skill via Claude Code / Cowork / Agent SDK (Path 1, primary); claude.ai Project (Path 2, user-friendly); Agent SDK / API with prompt caching (Path 3, programmatic). Includes the Python loading recipe with `cache_control` breakpoints.
- `Claude_Data_Handling_Notes.md` — tier-by-tier reference (Free / Pro / Team / Enterprise / API) mapping the Step 0 attestation gate to Anthropic's no-training commitments, zero-data-retention (ZDR) options, and BAA-eligibility for HIPAA workloads.
- Prompt-caching cost methodology in `Module_Cost_Analysis.md` — `cache_control: ephemeral` breakpoint after the spec + modules, ~10% cache-read rate on subsequent requests in the cache window, ~90% input-token savings at scale.
- Code-execution affordances reintroduced via `Bash` + Python: file-size and gzip measurement (Module_Source_Code_Analysis), contrast-ratio checks (Module_WCAG_Accessibility), POA&M XLSX export via `openpyxl` (Module_POAM), cover-page PDF rendering via `reportlab` (Step 3 of the spec).
- `WebSearch` / `WebFetch` affordance callouts in NIST Controls (revision currency at csrc.nist.gov), Vendor Compliance (FedRAMP marketplace + vendor trust portals), WCAG (w3.org version check), and Cost Analysis (anthropic.com/pricing).
- `Grep` / `Glob` callouts for source-tree analysis in Analysis Task A and Task B of the spec.

### Changed

- `Security_Impact_Report_AI_Instructions.md` rewritten for Claude (v14.0): Skill-aware orchestration (this file is referenced by `SKILL.md`, not the entry point itself); first-class tool affordances documented inline; prompt-caching cache_control breakpoints flagged in Step 5; Memory protocol section *removed* (Claude is stateless per session, so it was redundant); Step −1 Session Config Bootstrap simplified — `config.yaml` adjacent to `SKILL.md` is the canonical config source.
- `Module_Cost_Analysis.md` — added a full prompt-caching cost methodology with token rates and cache-write/cache-read accounting. Reintroduced token-level cost tracking that was removed from the Copilot variant.
- `Module_Source_Code_Analysis.md`, `Module_POAM.md`, `Module_WCAG_Accessibility.md` — re-added programmatic execution recipes using `Bash` + `python3`.
- `Module_Vendor_Compliance.md`, `Module_NIST_800-53_Controls.md` — added `WebSearch` / `WebFetch` source verification callouts.
- All seven module files updated to reference the parent spec by exact filename.
- `README.md` rewritten to lead with the Claude Skill as the primary deployment path; sibling model-agnostic folder (`OSAR v1/`) called out for adopters who prefer the model-agnostic baseline.

### Security

- Step 0 attestation gate language updated for Claude's tenancy model and ZDR option on the API path.
- Default behavior on disputed regulated-data findings remains **refuse-and-escalate**.
- `Claude_Data_Handling_Notes.md` documents BAA-eligibility for HIPAA workloads on Team / Enterprise / API tiers — relevant for state Medicaid agencies and any healthcare-adjacent adopter.

## [1.0.0] — 2026-05-02

### Added

- Initial open-source release.
- Main AI Instructions file (`Security_Impact_Report_AI_Instructions.md`) — orchestrates a hub-and-spoke prompt system that produces a decision-grade security and impact report.
- Six analysis modules under `modules/`:
  - Cost Analysis
  - Infrastructure Impact
  - NIST 800-53 Controls (with control inheritance worked example)
  - Plan of Action and Milestones (POA&M)
  - Source Code Analysis
  - Vendor Compliance
  - WCAG Accessibility
- Configuration token system (`config.example.yaml`) so adopters can localize organization name, policy library, vendor stack, applicable laws, and brand assets without editing source files.
- Helper script (`configure.sh`) that applies a `config.yaml` to a working copy of the source files.
- Neutral placeholder cover-page logo (`assets/Cover_Logo_Base64.txt`).
- Fully-rendered example report (`examples/Example_Report_AcmeStateCyber.md`) against a fictional organization, plus a styled PDF rendering (`examples/Example_Report_AcmeStateCyber.pdf`) so adopters can see the finished output without configuring the toolkit.
- OSS hygiene files: `LICENSE` (Apache-2.0), `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.

### Security

- Step 0 attestation gate documented as a *procedural* control, not authentication. Adopters are explicitly warned that the model cannot cryptographically verify the attestation block and that the gate must be paired with their own governance.
- Default behavior on disputed regulated-data findings is **refuse-and-escalate**, not proceed.
