# Security Impact Report (SIR) — Claude Edition

An open-source, organization-agnostic toolkit for producing decision-grade **security and impact reports** on technology assets — applications, vendor SaaS, infrastructure changes, source-code releases — deployed on Anthropic Claude. Three deployment paths are supported, sharing the same Skill folder: Claude Skill (primary, runs in Claude Code / Cowork mode / Agent SDK), claude.ai Project (Pro / Team / Enterprise), and Claude Agent SDK / API (programmatic with prompt caching).

This is the Claude-tailored fork of the model-agnostic SIR toolkit. The architecture is the same hub-and-spoke prompt system: a Main Instructions file orchestrates the report and seven specialized analysis modules cover cost, infrastructure impact, NIST 800-53 control inheritance, plan-of-action-and-milestones (POA&M), source-code analysis, vendor compliance, and WCAG accessibility. The output is a defensible, decision-grade report suitable for security review boards, change-advisory boards, and risk committees.

## What's different in the Claude Edition

- **Skill folder is the canonical packaging.** The same `sir-skill/` folder works in Claude Code, Cowork mode, and the Claude Agent SDK with no changes — drop it in and the Skill activates on requests to "review", "assess", "audit", or "evaluate" an asset. `SKILL.md` is the entry point; the spec and seven modules are referenced and read on demand via the `Read` tool.
- **First-class tool access.** `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `WebSearch`, `WebFetch`. This reintroduces the programmatic affordances (gzip, contrast checks, POA&M XLSX export via `openpyxl`, styled PDF render via `reportlab`/`weasyprint`) that the ChatGPT and Copilot variants could only partially support.
- **Prompt caching as the headline cost optimization.** Place a `cache_control: ephemeral` breakpoint after loading the spec + modules; subsequent reports in the same cache window pay ~10% of standard input rates on that prefix. Significant savings at scale — documented end-to-end in `Module_Cost_Analysis.md` Section 5.2.
- **No Memory protocol.** Claude is stateless per session; there is no persistent Memory feature equivalent to ChatGPT Memory or M365 Copilot Memory. The Step 0 attestation gate is correspondingly simpler.
- **Three Claude surfaces, three deployment paths.** Same Skill folder, three runtimes — engineer-friendly Claude Code / Agent SDK on one side, user-friendly claude.ai Project on the other, programmatic Agent SDK / API in the middle for security-platform integrations.
- **Tier-aware data handling** including Anthropic-specific zero-data-retention (ZDR) and BAA options for HIPAA workloads on the API path.

The model-agnostic v1 baseline of the toolkit lives in the sibling `OSAR v1/` folder.

## Who this is for

CISOs, GRC teams, and security platform engineers who run on Anthropic Claude. The Skill path serves engineers comfortable with Claude Code, Cowork, or the Agent SDK. The Project path serves analysts who interact with Claude through claude.ai. The API path serves teams integrating SIR-Agent into a broader security platform.

## What's in the box

```
OSAR v1 - Claude/
├── SKILL.md                                   # Anthropic Skill manifest — the orchestration entry point
├── Project_System_Prompt.md                   # ready-to-paste system prompt for claude.ai Projects
├── Deployment_Guide.md                        # all three deployment paths (Skill / Project / Agent SDK)
├── Claude_Data_Handling_Notes.md              # tier-by-tier data handling reference
├── Security_Impact_Report_AI_Instructions.md  # the spec — referenced by SKILL.md
├── modules/
│   ├── Module_Cost_Analysis.md
│   ├── Module_Infrastructure_Impact.md
│   ├── Module_NIST_800-53_Controls.md
│   ├── Module_POAM.md
│   ├── Module_Source_Code_Analysis.md
│   ├── Module_Vendor_Compliance.md
│   └── Module_WCAG_Accessibility.md
├── assets/
│   └── Cover_Logo_Base64.txt                  # neutral placeholder — replace with your own
├── examples/
│   ├── Example_Report_AcmeStateCyber.md       # fully-rendered sample using a fictional org
│   └── Example_Report_AcmeStateCyber.pdf      # styled PDF render of the same
├── config.example.yaml                        # full token list — copy to config.yaml and edit
├── configure.sh                               # power-user tool for pre-baking tokens (optional)
├── LICENSE                                    # Apache-2.0
├── SECURITY.md                                # vulnerability disclosure
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── CHANGELOG.md
```

## How it works

1. The user (or orchestrating script) invokes the Skill — typically by asking Claude to "run a Security Impact Report on [asset]".
2. The Skill's `SKILL.md` activates based on its frontmatter description. Claude reads the spec via the `Read` tool, then consults applicable modules.
3. The user provides source material on the asset — a SOC 2 report, an architecture diagram, a vendor questionnaire, source code, etc. The Skill reads files via `Read`, scans source via `Grep`, runs measurements via `Bash`.
4. The Skill runs Step 0 (sensitive-data gate), Step 1 (intake), Step 2 (analysis tasks A–G), then writes the full report in Step 3.
5. After delivery, the Skill offers seven follow-ups: styled PDF render, write to disk, exec brief, NIST checklist, POA&M XLSX export, cost-comparison summary, re-run with different Session Config.

## Quick start

1. Read `Deployment_Guide.md` end-to-end — it's the canonical install instructions for all three paths.
2. Pick your primary path (Skill recommended for engineers; Project recommended for analyst-facing deployments).
3. **Path 1 (Skill):** copy the folder into `~/.claude/skills/sir-skill/` (Claude Code) or your Cowork skills folder.
4. **Path 2 (Project):** create a Project on claude.ai, paste `Project_System_Prompt.md` into Custom Instructions, upload the spec / modules / assets / examples as Project Knowledge.
5. **Path 3 (Agent SDK):** see the loading recipe in `Deployment_Guide.md` Path 3.
6. Run `configure.sh` once to pre-bake your Session Config, OR run the in-chat configurator on first invocation.
7. Smoke-test with the example asset.

## Configuration tokens

The source files use curly-brace tokens for every value an adopter is expected to localize. The full list lives in `config.example.yaml`. Selected examples:

| Token | What it replaces |
|---|---|
| `{ORGANIZATION}` | Full agency or company name |
| `{ORG_SHORT}` | Short label used in headers, footers, IDs |
| `{DIVISION}` | Sub-org (e.g., "Cyber Security Division") |
| `{MAINTAINER_NAME}`, `{MAINTAINER_TITLE}`, `{MAINTAINER_EMAIL}` | Document maintainer metadata |
| `{IR_CONTACT_EMAIL}` | Incident-response inbox |
| `{POLICY_REF:<topic>}` | Your internal policy number for that topic |
| `{STANDARD_REF:<topic>}` | Your internal standard number |
| `{IDP}`, `{MDM}`, `{EDR}`, `{VULN_SCANNER}`, `{TENANCY}`, `{HOSTING_ENV}` | Your security-tool stack |
| `{STATE_PRIVACY_LAW}`, `{STATE_ACCESSIBILITY_LAW}`, `{STATE_PUBLIC_RECORDS_LAW}` | Applicable jurisdictional statutes |
| `{VENDOR_SECURITY_ADDENDUM}` | Your procurement security exhibit |
| `{COLOR_PRIMARY}`, `{COLOR_ACCENT}` | Your brand colors |

Three paths to apply these:

- **Recommended for Skill deployments:** save your filled-in values as `config.yaml` adjacent to `SKILL.md`. The Skill reads it via the `Read` tool at session start.
- **Recommended for Project deployments:** include the `## SIR Session Config` block in the Project's pinned messages or paste it at the start of every conversation.
- **Power-user path:** edit `config.yaml` locally and run `configure.sh` to produce a pre-substituted copy of the source files. Useful for maintainers who want to ship a pre-baked variant.

## Important security notes for adopters

The spec includes a **Step 0 attestation gate** that asks the Skill to refuse processing of regulated data unless the user uploads a signed authorization block. This is a **procedural control, not authentication**. Pair the gate with:

- Tier-appropriate Anthropic tenancy (Team / Enterprise for any organizational deployment)
- Zero-data-retention (ZDR) on the API path if your contract supports it
- BAA with Anthropic for any HIPAA workload
- An AI Acceptable Use Policy that names this Skill by reference
- Audit logs (Team / Enterprise admin console)

The default behavior on a *disputed* regulated-data finding is **refuse-and-escalate**, not proceed. Adjust this default only if your organization's governance explicitly permits.

See `Claude_Data_Handling_Notes.md` for the full tier-by-tier breakdown.

## Origin and design philosophy

This toolkit was extracted from a working public-sector CISO program and generalized for the open-source community. The hub-and-spoke structure is deliberate: it lets you adopt the modules you need, swap in your own, and keep the orchestrator stable across reports. The Claude Edition is a tailored fork of the model-agnostic baseline — every change here is in service of Claude's Skill model, prompt-caching cost story, and tool-first architecture.

## Contributing

See `CONTRIBUTING.md`. New analysis modules, jurisdictional law mappings, additional fully-rendered example reports, MCP server recipes (Qualys, CrowdStrike, Sentinel/Defender), and Agent SDK integration examples are especially welcome.

## License

Apache-2.0 — see `LICENSE`.
