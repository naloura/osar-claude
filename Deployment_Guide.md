# SIR-Agent Deployment Guide — Claude Edition

This guide walks you through deploying the Security Impact Report toolkit on Anthropic Claude. Three deployment paths are supported. They share the same Skill folder — the differences are in how that folder is loaded and what tool affordances are available.

1. **Path 1 — Claude Skill** (primary, recommended)
   - Same `sir-skill/` folder works in **Claude Code**, **Cowork mode**, and the **Claude Agent SDK**.
   - Full tool access: `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `WebSearch`, `WebFetch`.
2. **Path 2 — claude.ai Project** (Pro / Team / Enterprise)
   - User-friendly chat surface. No programmatic tool access — markdown output only.
   - Best for non-developer adopters.
3. **Path 3 — Claude Agent SDK / API** (programmatic)
   - Same Skill, loaded via the Anthropic Python or TypeScript SDK.
   - Full tool access plus **prompt caching** for substantial cost savings.
   - Best for engineers integrating SIR into a broader security platform.

---

## Prerequisites

- An Anthropic account with one of the following:
  - **Claude Pro** ($20/user/month consumer) — supports Projects, Claude Code via personal API key
  - **Claude Team** ($30/user/month) — no-training contractual commitments, SSO available
  - **Claude Enterprise** — SSO, audit logs, BAA-eligible, custom data residency
  - **Anthropic API** account — for Path 3
- For Path 1: the Claude Code CLI installed (`npm install -g @anthropic-ai/claude-code`) OR Cowork desktop app OR the Anthropic Agent SDK.
- For Path 3: the Anthropic Python SDK (`pip install anthropic`) or TypeScript SDK (`npm install @anthropic-ai/sdk`).
- A copy of this folder (`OSAR v1 - Claude/`) downloaded locally or pulled from your fork.

## Choosing the right path

| Path | Use when... | Watch out for |
|---|---|---|
| **Path 1 — Claude Skill** | You want full tool access (gzip, PDF render, POA&M XLSX export) and the same artifact across multiple Claude surfaces. The natural deployment for engineers and security teams comfortable with a CLI or desktop app. | Tooling required: Claude Code, Cowork, or the Agent SDK. Not appropriate for non-technical users who only know claude.ai. |
| **Path 2 — claude.ai Project** | The end users are CISOs / GRC analysts who interact with claude.ai through the browser. No CLI, no SDK. The Project surface gives them familiar chat UX. | No programmatic Bash / Grep / Python — the report is markdown only; user runs gzip / contrast / XLSX export themselves. |
| **Path 3 — Agent SDK / API** | Programmatic deployment, batch processing, integration into a broader security platform (e.g., a Sentinel hunt → SIR-Agent pipeline). | Requires development effort. Anthropic API token required. Prompt-caching configuration is yours to manage. |

For most state CISOs, **Path 1 + Path 2 in parallel** is the right answer: technical users get the Skill via Claude Code or Cowork, non-technical users get the Project on claude.ai.

---

# Path 1 — Claude Skill (primary)

The Skill folder is the canonical packaging. The same folder works in three runtimes.

## Step 1 — Place the Skill folder

The Skill folder is the entire `OSAR v1 - Claude/` directory (or, after publishing to GitHub, your cloned copy of it). The key files are `SKILL.md` (entry point) plus the spec, modules, assets, and examples.

For **Claude Code**:

```bash
# User-level (available in all your Claude Code sessions)
mkdir -p ~/.claude/skills
cp -r OSAR\ v1\ -\ Claude/ ~/.claude/skills/sir-skill

# OR project-level (scoped to a specific repo)
mkdir -p .claude/skills
cp -r OSAR\ v1\ -\ Claude/ .claude/skills/sir-skill
```

For **Cowork mode** (the desktop app):

The Skill goes into your Cowork skills folder. Path varies by platform — check Settings → Skills in the Cowork app for the exact path. Drop the `sir-skill/` folder there.

For **Claude Agent SDK**:

The Skill folder lives wherever your Agent SDK script can read it. See Path 3 below for the programmatic loading recipe.

## Step 2 — Configure your organization

Run the configurator once and save the output as `config.yaml` inside the Skill folder. This pre-bakes your Session Config so it doesn't have to be entered every session.

```bash
# Copy the template
cp OSAR\ v1\ -\ Claude/config.example.yaml OSAR\ v1\ -\ Claude/config.yaml

# Edit with your organization's values
$EDITOR OSAR\ v1\ -\ Claude/config.yaml
```

OR run the in-chat configurator on your first SIR-Agent session and tell Claude to write the resulting block to `config.yaml` via the `Write` tool.

## Step 3 — Verify the Skill activates

In Claude Code, Cowork, or the Agent SDK, prompt:

```
Use sir-agent to run a Security Impact Report on a fictional internal training app called PhishTrainer 2. It uses Entra ID SSO, runs in our Azure Gov subscription, and is internal-only.
```

The Skill should:

1. Load `SKILL.md`, then read the spec via the `Read` tool.
2. Acknowledge Session Config (or run the configurator).
3. Execute Step 0 — no regulated data → no challenge required, but a Session Log entry is generated.
4. Read applicable modules.
5. Produce the full report with frozen section names.
6. Offer the seven follow-ups.

If any of those fail, double-check the Skill folder layout and the `allowed-tools` line in `SKILL.md` frontmatter.

## Step 4 — Pair with platform controls

For Skills running on Claude Code or Cowork against organizational data, pair the Skill with:

- Anthropic **API key scoping** — use a Team or Enterprise key, not a personal Pro key, when handling org data.
- **Audit logging** at the Anthropic admin console (Team / Enterprise only).
- An **AI Acceptable Use Policy** that names this Skill explicitly and references the Step 0 attestation gate.
- **Zero-data-retention (ZDR)** if your contract supports it — applies to API calls; ask Anthropic.

See `Claude_Data_Handling_Notes.md` for the full tier-by-tier breakdown.

---

# Path 2 — claude.ai Project (consumer / Team / Enterprise)

For end users who interact with Claude through the claude.ai web app.

## Step 1 — Create the Project

1. Sign in to claude.ai.
2. Open **Projects → New Project**.
3. Name it `SIR-Agent — Security Impact Report` (or your org's preferred label).
4. Add a description: `Generates decision-grade Security and Impact Reports for applications, vendor SaaS, and source-code releases.`

## Step 2 — Paste the system prompt

1. Open `Project_System_Prompt.md` from this folder.
2. Copy the system prompt text (everything below the `## System Prompt` heading).
3. Paste into the Project's **Custom Instructions** field.

## Step 3 — Upload knowledge files

In the Project's **Knowledge** section, upload these 11 files:

1. `Security_Impact_Report_AI_Instructions.md`
2. `modules/Module_NIST_800-53_Controls.md`
3. `modules/Module_Cost_Analysis.md`
4. `modules/Module_Infrastructure_Impact.md`
5. `modules/Module_POAM.md`
6. `modules/Module_Source_Code_Analysis.md`
7. `modules/Module_Vendor_Compliance.md`
8. `modules/Module_WCAG_Accessibility.md`
9. `assets/Cover_Logo_Base64.txt` *(swap with your tenant logo if desired)*
10. `config.example.yaml`
11. `examples/Example_Report_AcmeStateCyber.md`

## Step 4 — Set conversation starters

Claude.ai Projects support conversation starters via the Custom Instructions field. The system prompt already lists four — they will surface in the new-conversation UI.

## Step 5 — Validate against the example asset

Same smoke test as Path 1:

1. Open a new conversation in the Project.
2. When Claude asks "First-time setup or paste a saved block?" — paste a fictional Session Config or run the configurator.
3. Ask: `Run a Security Impact Report on a fictional internal training app called PhishTrainer 2.`
4. Verify the report is produced with frozen section names.

## Step 6 — Share

For **Pro:** the Project is yours; share by giving people a copy of the system prompt and knowledge files.

For **Team / Enterprise:** publish the Project to your workspace. Workspace admins control who can see it.

---

# Path 3 — Claude Agent SDK / API (programmatic)

Programmatic access via the Anthropic SDK. This is where prompt caching produces the biggest cost wins.

## Setup

```bash
pip install anthropic
export ANTHROPIC_API_KEY=sk-ant-...
```

## Reference loading recipe (Python)

```python
"""
Load the SIR-Agent Skill into a Claude Agent SDK session with prompt caching.
Run this once per session; subsequent reports in the cache window pay
~10% of standard input rates on the cached prefix.
"""
import anthropic
from pathlib import Path

SKILL_ROOT = Path("./OSAR v1 - Claude")  # adjust to your local checkout

# Build the cached system prefix from SKILL.md + spec + modules
def load_skill_prefix():
    files = [
        SKILL_ROOT / "SKILL.md",
        SKILL_ROOT / "Security_Impact_Report_AI_Instructions.md",
        *(SKILL_ROOT / "modules").glob("Module_*.md"),
    ]
    parts = []
    for f in files:
        parts.append(f"--- File: {f.name} ---\n\n{f.read_text()}\n\n")
    return "\n".join(parts)

# Optional: load Session Config
config_path = SKILL_ROOT / "config.yaml"
session_config = config_path.read_text() if config_path.exists() else ""

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-6",  # or claude-opus-4-6 for highest-quality reports
    max_tokens=8192,
    system=[
        # Skill prefix — cacheable
        {
            "type": "text",
            "text": load_skill_prefix(),
            "cache_control": {"type": "ephemeral"}
        },
        # Session Config — cacheable, separate breakpoint
        {
            "type": "text",
            "text": session_config,
            "cache_control": {"type": "ephemeral"}
        }
    ],
    messages=[
        {
            "role": "user",
            "content": "Run a Security Impact Report on a vendor SaaS solution. Here is the SOC 2 report: ..."
        }
    ]
)

print(response.content[0].text)
print(f"Cache write tokens: {response.usage.cache_creation_input_tokens}")
print(f"Cache read tokens:  {response.usage.cache_read_input_tokens}")
print(f"Standard input:     {response.usage.input_tokens}")
print(f"Output:             {response.usage.output_tokens}")
```

## Tool use

Pass the same `allowed-tools` from `SKILL.md` frontmatter to your Agent SDK session as the tool list. The SDK provides bash, file_editor, web_search, and web_fetch tools out of the box; map them to the Skill's expectations.

## Cost watching

Track:
- `cache_creation_input_tokens` — paid once when the cache is written
- `cache_read_input_tokens` — paid at ~10% rate on subsequent requests
- `input_tokens` — non-cached input (varies per report)
- `output_tokens` — generated report content

After the first report in a cache window, cached tokens dominate the input side, and your per-report cost approaches `(intake input × $3/MTok) + (cached prefix × $0.30/MTok) + (output × $15/MTok)`.

See `Module_Cost_Analysis.md` Section 5.2 for the full pricing methodology and the cost tables that go in Section 9.2 of every report.

## Production deployment

For production deployments wrapping this Skill in a service:

- Use a **Team or Enterprise** API key, not a personal one
- Configure **zero-data-retention** if your contract supports it
- Log every Step 0 attestation event to your SIEM (the Skill writes Session Log entries; pipe them to your audit system)
- Wrap the Agent SDK call in your own auth layer (Entra ID, Okta, etc.) — Anthropic API keys are the only credential at the SDK layer
- Consider MCP (Model Context Protocol) integrations if you want the Skill to also reach Qualys, CrowdStrike, ServiceNow, or Sentinel/Defender data — beyond the current scope of this toolkit but a natural extension

---

## Updating the Skill across all paths

When you change the spec or any module:

1. Edit the file locally.
2. **Path 1 (Skill):** push the change to `~/.claude/skills/sir-skill/` (Claude Code) or your Cowork skills folder. Existing sessions reload the Skill on the next activation.
3. **Path 2 (Project):** in claude.ai, delete the old version of the file from the Project knowledge and upload the new one. Existing conversations continue with their cached version; new conversations retrieve the updated file.
4. **Path 3 (Agent SDK):** the next call invalidates the prompt cache (cache key changes when the cached content changes); you pay the cache-write cost once and cached reads resume from the next call.
5. Bump the version in `Security_Impact_Report_AI_Instructions.md` and add a CHANGELOG entry.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Skill doesn't activate | `SKILL.md` frontmatter description doesn't include the user's trigger phrase | Edit the description to include phrases like "security review", "security impact report", "SIR", "vendor compliance assessment" |
| Skill activates but can't find modules | `Read` tool can't resolve relative paths | Confirm the Skill folder is intact (SKILL.md at root, modules/ subdirectory) and that `Read` is in `allowed-tools` |
| Step 0 gate skipped | A small upload's content classifier returned a false negative | Re-share the file and explicitly ask the Skill to run the Step 0 gate |
| Cover page renders without the logo | Inline base64 doesn't render in chat surfaces | Ask the Skill to render a styled PDF via `Bash` + Python (Path 1 / Path 3 only) |
| Skill produces a control outside the 27 in the NIST module | Spec violation — Rule 6 ignored | Tell the Skill to re-read `Module_NIST_800-53_Controls.md` and revise |
| Prompt cache miss on every request (Path 3) | Cache content is varying between requests | Confirm the cached system content is byte-identical between calls — even whitespace changes invalidate the cache |
| `WebSearch` returns no result | Tool not in `allowed-tools`, or the URL is gated | Check `SKILL.md` frontmatter; or supply the source manually |

---

## Where to go from here

- Add custom modules for your org (privacy impact, threat modeling). Drop them into `modules/` and add cross-references in `Security_Impact_Report_AI_Instructions.md` Module Loading Directives.
- Wire MCP servers into the Skill (Qualys, CrowdStrike, Sentinel) for live security telemetry during analysis. The Anthropic Agent SDK supports MCP natively; declare the relevant tools in `allowed-tools`.
- Pre-bake a localized version of the Skill using `configure.sh` (still works for power users who want to ship a pre-substituted variant).
- Contribute back: see `CONTRIBUTING.md`. Vendor stack examples beyond the Microsoft + CrowdStrike + Qualys pattern, jurisdictional law mappings, additional fully-rendered example reports, and MCP server recipes are especially welcome.

---

*SIR-Agent Deployment Guide — Claude Edition | v1.0 | 2026-05-02*
