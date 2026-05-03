# Contributing

Thanks for your interest in contributing. This toolkit is meant to be improved by the community of practitioners who actually use it. The most valuable contributions are the ones that make the toolkit more portable, more accurate, and more useful to a wider range of organizations.

## Especially welcome

- **New analysis modules** that follow the same hub-and-spoke pattern (e.g., privacy impact, threat-modeling, data-residency). Modules should reference the parent spec by exact filename and use the `SIR-MOD-*-001` reference ID convention.
- **Jurisdictional law mappings** — adding `{STATE_PRIVACY_LAW}` / `{STATE_ACCESSIBILITY_LAW}` examples for additional U.S. states, EU member states, Canadian provinces, etc.
- **Vendor-stack examples** beyond the Microsoft + CrowdStrike + Qualys pattern shown in the included examples.
- **Fully-rendered example reports** in `examples/` against fictional organizations — showing what a finished report looks like is one of the highest-leverage things you can contribute.
- **MCP server recipes** — Anthropic's Model Context Protocol enables the Skill to reach Qualys, CrowdStrike, ServiceNow, Sentinel, or other security tools at runtime. Documented MCP integrations are a natural extension of this toolkit.
- **Agent SDK loading recipes** — Python or TypeScript examples that load the Skill with optimal prompt-caching configuration for specific deployment patterns (batch, streaming, multi-tenant).
- **Bug fixes** in the configuration substitution, helper scripts, or `SKILL.md` schema compliance.

## Before you submit

1. Open an issue first if your change is non-trivial, so we can align on direction.
2. Keep the source files org-agnostic — every value an adopter would reasonably want to change should be a `{TOKEN}`, not a hard-coded string.
3. Add or update the entry in `config.example.yaml` for any new tokens you introduce.
4. Grep your changes for any organization-specific values (your own org name, internal policy numbers, real `.gov` or `.com` email addresses, IP addresses, hostnames, API keys) before pushing. The repository is meant to be org-agnostic. Pay particular attention to `SKILL.md` frontmatter — `name` and `description` should not contain org-specific phrasing.

## Pull request checklist

- [ ] No hard-coded organization, person, or jurisdictional values (use `{TOKEN}`s)
- [ ] No secrets, credentials, internal hostnames, or PII
- [ ] `config.example.yaml` updated for any new tokens
- [ ] Examples directory unaffected, or updated consistently if structure changed
- [ ] CHANGELOG.md updated under "Unreleased"
- [ ] If you added a new module: cross-reference added in `Security_Impact_Report_AI_Instructions.md` Module Loading Directives, and the new file is mentioned by name in `SKILL.md` if relevant
- [ ] If you changed `SKILL.md` frontmatter: validated YAML frontmatter parses, and that `allowed-tools` lists are minimal (only the tools the Skill actually needs)

## Code of conduct

See `CODE_OF_CONDUCT.md`. Be kind, assume good faith, and remember that other contributors may be working in very different organizational contexts than yours.
