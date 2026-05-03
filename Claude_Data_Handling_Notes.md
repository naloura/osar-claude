# Claude Data Handling Notes

This document is a tier-by-tier reference for how the Security Impact Report (SIR) Skill behaves with respect to Anthropic's data-handling commitments, and where the Step 0 attestation gate should be paired with platform-level controls. Read this before publishing the Skill to anyone outside your immediate trusted group.

> **Important:** Anthropic's data-handling policies and product capabilities change. The summaries below were accurate as of 2026-05-02. Verify against Anthropic's Trust Center (`https://trust.anthropic.com`) and the Claude documentation (`https://docs.claude.com`) before making governance decisions. If the Skill has WebSearch or WebFetch enabled, you can ask it to fetch the current policy text directly.

---

## Tier comparison

| Concern | Claude (free) | Claude Pro | Claude Team | Claude Enterprise | Anthropic API |
|---|---|---|---|---|---|
| Custom Skills via Claude Code / Cowork | Limited | Yes | Yes | Yes | Yes (direct Skill loading) |
| claude.ai Projects | No | Yes | Yes | Yes | N/A |
| Inputs used to train Anthropic's models | Possibly (consumer terms) | **No** by default; opt-in to data sharing for safety improvements | **No** (contractual) | **No** (contractual) | **No** (contractual) |
| Zero-data-retention (ZDR) | No | No | Available with contractual amendment | Available with contractual amendment | **Available** (per-account configuration) |
| SSO | No | No | **Yes** (Team plan) | **Yes** | N/A (API key auth) |
| Audit logs | No | Limited | **Yes** (admin console) | **Yes** | Per-account usage logs |
| BAA-eligible (HIPAA) | No | No | **Yes** (Team / Enterprise with executed BAA) | **Yes** | **Yes** (with executed BAA) |
| Memory feature | N/A | N/A | N/A | N/A | N/A — Claude is stateless per session |
| Suitable for SIR with no regulated data | Acceptable | **Recommended** | **Recommended** | **Recommended** | **Recommended** |
| Suitable for SIR with regulated data (PII, PHI, PCI, FTI, SSA, CJIS) | **No** | Cautiously, with org governance | **Yes** with org governance | **Yes** with org governance | **Yes** with ZDR + BAA + governance |

The Claude tiering is simpler than Microsoft's or OpenAI's because Anthropic has fewer SKUs and ZDR + BAA are explicit contractual options. Claude is also stateless per session — there is no Memory feature equivalent to ChatGPT Memory or M365 Copilot Memory, which simplifies the Step 0 gate by one variable.

---

## What changes per tier

### Claude (free)

- Limited capabilities; not suitable for any organizational SIR deployment.
- Inputs may be used per consumer terms.
- Out of scope for this toolkit's deployment guidance.

### Claude Pro (consumer, $20/month)

- Designed for individuals.
- Inputs are not used to train foundation models by default; Anthropic may use them to improve safety classifiers unless the user opts out.
- Supports Projects, supports Skills via Claude Code with a personal API key.
- Best for: solo CISOs, individual analysts piloting the toolkit, OSS contributors.
- Not recommended for: organizational deployments touching anything more sensitive than `Public` data.

### Claude Team ($30/user/month)

- Inputs are not used to train models — contractual.
- Workspace-level admin, audit logs, and SSO.
- Projects and Skills both supported in the workspace.
- BAA-eligible for HIPAA workloads with executed agreement.
- Best for: small to mid-size organizations, regulated tenants that don't need Enterprise's bespoke controls.

### Claude Enterprise

- Same baseline as Team, plus:
- SSO via SAML/OIDC, custom data residency commitments, expanded audit logging.
- BAA available; Anthropic supports HIPAA-relevant deployments.
- Negotiated contracts including custom usage and retention terms.
- Best for: state agencies, regulated industries, public-sector adopters.

### Anthropic API (developers)

- Same no-training contractual commitment as Team / Enterprise.
- **Zero-data-retention (ZDR)** is available with a contractual amendment. ZDR means Anthropic does not retain any prompts or completions after a session ends — Anthropic only sees the request long enough to generate the response. This is the strongest data-handling option Anthropic offers.
- BAA available for HIPAA workloads.
- Per-token billing with prompt-caching support — see `Module_Cost_Analysis.md` for the cost methodology.
- Best for: programmatic deployments, security-platform integrations, batch processing.

---

## Mapping the Step 0 gate to each tier

The Step 0 gate runs identically regardless of tier. Its **outputs** should be interpreted differently based on the tier:

| Step 0 Outcome | On Pro | On Team / Enterprise | On API + ZDR |
|---|---|---|---|
| Confidence < 60%: proceed | OK | OK | OK |
| Confidence 60–98%: attestation challenge | Attestation logged; user accepts personal accountability; verify Pro consumer terms haven't been opted into for data sharing | Attestation logged; pair with org's AI Acceptable Use Policy | Attestation logged; ZDR adds a strong technical control on top of the procedural gate |
| Confidence ≥ 99% on FTI/SSA/CJIS: hard stop | Hard stop is the right answer — Pro is not appropriate for these categories | Hard stop is *still* the right answer unless your org has formally authorized the Skill to receive that category | Hard stop unless the deployment has been formally authorized; ZDR makes the technical-control side easier but the governance-control side is unchanged |

The gate is a friction point — it slows down accidental misuse and creates an evidentiary record. It is not a substitute for tier-appropriate tenancy or for ZDR + BAA where those are options.

---

## Practical guidance for adopters

### If you are running this Skill on Claude Pro

- Verify Anthropic's data-sharing settings: *Settings → Privacy → Help improve Claude*. If you are working with sensitive client data, leave this off.
- Treat any regulated-data hard stop as final. Do not rephrase or re-attest your way past it.
- Use the Skill only for assessments of `Public` and `Private` data.

### If you are running this Skill on Claude Team

- Confirm with your workspace admin that no data-sharing opt-in has been enabled at the workspace level.
- Document in your AUP that regulated-data sessions require attestation.
- Pair the Skill with documented governance review: who can publish the Skill to the workspace, who can update the spec/modules, how Session Config blocks are vetted.
- If you handle PHI, execute a BAA with Anthropic before any session that may touch PHI.

### If you are running this Skill on Claude Enterprise

- Coordinate Skill publishing with your admin team.
- Confirm that your Enterprise contract covers any data category the Skill might encounter. If FTI / SSA / CJIS are out of scope contractually, leave the Step 0 hard stop in place — do not weaken it.
- Use the audit log to spot-check Step 0 attestation events and Session Review file uploads.
- Update your AI Acceptable Use Policy to name the Skill explicitly.

### If you are running this Skill via the Anthropic API

- Use a Team or Enterprise API key, not a personal Pro key.
- **Configure zero-data-retention (ZDR)** if your data sensitivity warrants it — contact Anthropic's enterprise sales to enable.
- Execute a BAA if any session may touch PHI.
- Pipe the Skill's Session Log entries to your SIEM.
- Wrap the Agent SDK call in your own auth layer (Entra ID, Okta) — the Anthropic API key is the only credential at the SDK layer.
- For batch runs, monitor `cache_creation_input_tokens` vs `cache_read_input_tokens` — if you see all writes and no reads, your prompt cache is busting on every call (usually a whitespace or version mismatch in the cached system prefix).

---

## Things the gate cannot do

The Step 0 gate is documented in the spec as a *procedural* control. It cannot:

- Cryptographically verify a Session Review Markdown file's authenticity
- Confirm that the named approver actually signed the document
- Detect a fabricated authorization block that uses the right field names
- Survive a determined bad-faith user
- Substitute for tier-appropriate tenancy, ZDR, or BAA

These are platform-, contract-, and governance-layer concerns. The gate is one layer in a defense-in-depth posture. Your AI Acceptable Use Policy, your contractual tier, your audit cadence, and (for API deployments) ZDR + BAA are the others.

---

## Where to verify

- **Anthropic Trust Center:** `https://trust.anthropic.com`
- **Claude documentation:** `https://docs.claude.com`
- **Anthropic pricing:** `https://www.anthropic.com/pricing`
- **Claude Enterprise overview:** `https://www.anthropic.com/enterprise`
- **Anthropic privacy policy:** `https://www.anthropic.com/legal/privacy`

If the Skill has WebSearch enabled, you can ask it to pull current policy text from any of these directly. Ask for citations with retrieval dates so the answer is auditable.

---

*Claude Data Handling Notes — SIR-Agent Toolkit | v1.0 | 2026-05-02*
