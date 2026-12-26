# Module — Cost Analysis and Comparative Assessment (Claude Edition)
**Module Type:** Required for all assessments
**Parent Document:** `Security_Impact_Report_AI_Instructions.md`
**Module Reference:** SIR-MOD-COST-001

---

## Step 5 — Cost Analysis Methodology

After all analysis and report sections are complete, append Section 9.2 (project resource usage) and Section 9.3 (comparative assessment model). Both are **[REQUIRED]**.

Claude offers two distinct cost methodologies depending on the deployment surface:

- **Claude Pro / Team / Enterprise (claude.ai Project):** subscription-based, per-seat. Use the **wall-clock + analyst-hour + license-allocation** model.
- **Claude API / Agent SDK (programmatic):** pay-per-token, with substantial savings via **prompt caching**. Use the **token-cost model with cache breakpoints**.

Both methodologies are documented below. Pick the one that matches your deployment.

### 5.1 Subscription / Wall-Clock Model (Claude Pro / Team / Enterprise)

For analysts running this Skill in claude.ai (a Project on Pro / Team / Enterprise) or via the Claude desktop / Cowork app, the relevant cost is the per-seat license amortized across the analyst's monthly usage:

- **Claude Pro:** $20 per user per month (consumer)
- **Claude Team:** $30 per user per month (no-training contractual, SSO available)
- **Claude Enterprise:** Variable by contract (no-training, SSO, audit logs, custom data residency, BAA-eligible)

Capture for Section 9.2:

- **Active session duration:** From the user's first message to the final report delivery, in hours and minutes.
- **Analyst review time:** Time the analyst spent providing context, validating output, and making edits.
- **Total elapsed calendar time:** The wall-clock span from kickoff to delivery, in business days.

Allocate a fraction of the analyst's monthly seat cost to each report based on how many reports the seat produces in a typical month. Verify current pricing at `https://www.anthropic.com/pricing`.

### 5.2 Token-Cost Model with Prompt Caching (Claude API / Agent SDK)

For programmatic deployments via the Claude API or the Anthropic Agent SDK, prompt caching is the headline cost optimization. The spec + 7 modules + Skill assets are stable across reports — exactly the workload prompt caching is designed for.

**Cache strategy:**

1. Place a `cache_control: {"type": "ephemeral"}` breakpoint after loading `Security_Impact_Report_AI_Instructions.md` and the seven module files.
2. Subsequent requests in the same session reuse the cached prefix — the user's intake content, attached files, and conversational turns vary, but the spec corpus does not.
3. Cache TTL is 5 minutes by default (or 1 hour for the extended-cache beta on supported models). Reports completed within the cache window pay ~10% of standard input rates for the cached prefix.

**Pricing (verify at `https://www.anthropic.com/pricing` before publishing — these change):**

| Token Type | Approximate Rate (per million, current Sonnet tier) |
|---|---|
| Standard input | $3.00 |
| Cached input read | $0.30 (10% of standard) |
| Cache write (5-minute TTL) | $3.75 (1.25× standard) |
| Cache write (1-hour TTL extended beta) | $6.00 (2× standard) |
| Output | $15.00 |

The spec + seven modules total approximately 60–80K tokens of cacheable content. After the first session pays the cache-write cost, every subsequent report in the cache window pays only the cache-read rate on that prefix — a roughly 90% savings on the spec-corpus portion of input tokens.

**Token estimation pathway:** if Code Execution (`Bash` with `python3`) is in `allowed-tools`, you can count input tokens with the official tokenizer:

```python
# Approximate via character count: ~4 chars/token for English markdown
# For Anthropic's tokenizer, use the Anthropic SDK's count_tokens endpoint
import anthropic
client = anthropic.Anthropic()
result = client.messages.count_tokens(
    model="claude-sonnet-4-6",
    system=[
        {"type": "text", "text": spec_text, "cache_control": {"type": "ephemeral"}},
        {"type": "text", "text": modules_concat, "cache_control": {"type": "ephemeral"}},
    ],
    messages=[{"role": "user", "content": user_intake}]
)
print(f"Input tokens: {result.input_tokens:,}")
```

This is the most accurate path for a billing-grade Section 9.2.

### 5.3 Required Tables in Section 9.2

For subscription deployments:
- **Wall-Clock and Effort Summary**
- **Subscription Cost Allocation**

For API / Agent SDK deployments:
- **Token Usage by Type** (with cached read vs cache write vs standard input vs output)
- **Cache Efficiency** (actual cost vs hypothetical no-cache cost, percentage savings)
- **Wall-Clock and Effort Summary** (analyst time still dominates)

Include a paragraph identifying the largest cost driver (almost always analyst time on the subscription path; the cached spec corpus on the API path).

---

## Report Section 9.2 — Project Resource Usage and Cost Analysis [REQUIRED]

This section documents the cost of AI-assisted report generation for transparency and budget accountability. Use the methodology that matches your deployment surface.

**Wall-Clock and Effort Summary:**

| Metric | Value | Notes |
|---|---|---|
| Active session duration | [HH:MM] | Wall-clock from kickoff to report delivery, per analyst |
| Analyst review hours | [N hours] | Time spent providing context, validating, and editing AI output |
| Calendar elapsed | [N business days] | Includes review cycles |
| Total analyst effort | [N hours] | Sum of active + review time |
| Method | Claude ([surface]) | Skill via Claude Code / Cowork / Agent SDK / claude.ai Project — see Session Config |

**Subscription Cost Allocation (Pro / Team / Enterprise paths):**

| Metric | Value | Notes |
|---|---|---|
| Claude tier | [Pro / Team / Enterprise] | Per Session Config / user attestation |
| Seat cost (monthly) | $[X] | Verify at anthropic.com/pricing |
| Reports per month per seat | [N] | Adopter estimate |
| Allocated cost per report | $[X.XX] | Seat cost / reports per month |
| Pricing reference date | [YYYY-MM-DD] | Date pricing was confirmed |

**Token Usage with Prompt Caching (API / Agent SDK paths only):**

| Token Type | Count | Unit Price | Cost (USD) | Notes |
|---|---|---|---|---|
| Cache write (spec + modules, first session) | [N] | $3.75/MTok | $[X.XX] | One-time per cache window |
| Cache read (spec + modules, subsequent sessions) | [N] | $0.30/MTok | $[X.XX] | Per session within cache TTL |
| Standard input (user intake + uploads) | [N] | $3.00/MTok | $[X.XX] | Varies per report |
| Output (generated report) | [N] | $15.00/MTok | $[X.XX] | Typically 8–20K tokens |
| **Total** | **[N]** | — | **$[X.XX]** | All token types combined |

**Cache Efficiency (API / Agent SDK paths only):**

| Scenario | Total Cost (USD) | Notes |
|---|---|---|
| Actual cost with prompt caching | $[X.XX] | As billed |
| Hypothetical cost without caching | $[X.XX] | If all input tokens billed at standard rates |
| Savings | $[X.XX] ([XX]% reduction) | Driven by cached spec + modules |

[Include a brief paragraph identifying the largest cost driver. On subscription paths it is almost always analyst time. On API paths it depends on session volume — for organizations producing >2 reports per cache window, the cached spec corpus dominates and prompt caching produces ~90% savings on input tokens. Cite the pricing reference date.]

---

## Report Section 9.3 — Comparative Assessment Model — AI-Assisted vs Alternative Delivery [REQUIRED]

This section compares the cost, timeline, and competency profile of the AI-assisted report generation approach against two alternative delivery models: third-party contractor engagement and in-house FTE execution. This data supports executive decision-making and budget justification for the AI-assisted security review program.

**Assumptions and Methodology:**

The comparison below uses the following baseline assumptions. Adjust rates to reflect current {ORGANIZATION} procurement rates and labor agreements when populating the table.

- **AI-Assisted (current model):** The CISO or designated analyst interacts with this Claude Skill (or claude.ai Project, or programmatic Agent SDK pipeline) to generate the complete Security and Impact Report. The analyst provides subject matter context, reviews AI output, and validates findings. Claude handles research, NIST mapping, formatting, and report assembly. Total human effort is review and validation time. License or token cost is allocated per Section 9.2.
- **Third-Party Contractor:** An external cybersecurity consulting firm is engaged to perform the equivalent security assessment and produce the report. Assumes SOW scoping, vendor selection, kickoff, delivery, and review cycles. Typical rate range: $175–$350/hour depending on firm tier and clearance requirements.
- **In-House FTE:** An existing {ORGANIZATION} staff member performs the assessment. Assumes the FTE is approximately 50% capable for the scope of work but would need to engage SME contractors for 25–50% of the specialized analysis (NIST 800-53 mapping, FedRAMP assessment, regulated data framework evaluation, WCAG compliance) depending on the complexity of the asset under review.

**Cost and Effort Comparison:**

| Delivery Model | Estimated Hours | Hourly Rate | Estimated Cost | Timeline | Competency Coverage | Key Assumptions |
|---|---|---|---|---|---|---|
| **AI-Assisted** (analyst + Claude) | [X] hrs analyst review + Skill execution | Analyst: $[RATE]/hr / Claude: $[X.XX] (token or seat allocation from 9.2) | **$[TOTAL]** | [X hours / X days] | Full scope — Skill covers NIST mapping, data framework scan, WCAG, formatting; analyst validates | Analyst provides context and validates; Skill performs bulk analysis with full tool access |
| **Third-Party Contractor** | [X–X] hrs | $[175–350]/hr | **$[X,XXX–$X,XXX]** | [X–X weeks] | Full scope with SME depth | Includes SOW, kickoff, analysis, draft, revision, final delivery; assumes contractor has relevant certifications |
| **In-House FTE** | [X–X] hrs FTE + [X–X] hrs SME | FTE: $[RATE]/hr / SME: $[RATE]/hr | **$[X,XXX–$X,XXX]** | [X–X weeks] | FTE: ~50% capable; SME backfill: 25–50% of specialized work | FTE handles general assessment, asset intake, report structure; SMEs engaged for NIST deep-dive, FedRAMP, regulated data frameworks, WCAG |

**Competency Gap Analysis (In-House FTE Model):**

| Assessment Area | FTE Competency | SME Required? | Estimated SME Hours | Notes |
|---|---|---|---|---|
| Asset intake and architecture review | High | No | 0 | FTE familiar with {ORGANIZATION} environment |
| NIST 800-53 Rev 5 control mapping | Medium | Yes — 25–50% | [X–X] hrs | Requires deep familiarity with control applicability and evidence standards |
| Regulated data framework assessment (FTI, SSA, CJIS, HIPAA, PCI) | Low–Medium | Yes — 50% | [X–X] hrs | Requires specialized knowledge of federal data handling agreements and jurisdictional requirements |
| FedRAMP/StateRAMP vendor evaluation | Low | Yes — 50% | [X–X] hrs | Requires familiarity with authorization packages and continuous monitoring |
| WCAG 2.1/2.2 accessibility compliance | Low | Yes — 50% | [X–X] hrs | Requires accessibility testing expertise and WCAG criterion-level knowledge |
| Report formatting and delivery | High | No | 0 | FTE capable with template |
| **Total SME estimate** | — | — | **[X–X] hrs** | Engagement model: hourly contractor or T&M task order |

**Value Summary:**

[One paragraph comparing the three models on cost, speed, consistency, and scalability. Highlight that the AI-assisted Claude model produces reports at a fraction of the cost and timeline. For API / Agent SDK deployments, prompt caching of the spec corpus produces an additional ~90% savings on input tokens after the first session — meaning at high report volume the marginal cost approaches output-tokens-only. Acknowledge limitations: AI output requires human validation, cannot replace professional judgment for novel or ambiguous findings, and the cost comparison is most favorable for standardized assessments rather than bespoke engagements.]

---

*Module — Cost Analysis (Claude Edition) | Parent: Security_Impact_Report_AI_Instructions.md*
