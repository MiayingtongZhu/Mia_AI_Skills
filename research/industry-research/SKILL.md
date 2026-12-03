---
name: industry-research
description: Conduct structured industry and sector research, including market mapping, value-chain analysis, technology evolution, competitive landscape, company benchmarking, market sizing, and evidence-based research reports. Use when the user asks to research an industry, evaluate a sector, compare companies, analyze an emerging technology, or prepare an industry research deliverable.
---

# Industry Research Skill

Version: 2.0 — Research Planning, Evidence Traceability, and Analytical Reasoning

**Specialized workflow:** When the user requests an Excel evidence workbook, research 底稿, source/claim ledger, or citation trail, follow [Evidence Workbook Workflow](workflows/evidence-workbook.md) in addition to this parent Skill. It defines source-first extraction, screenshot handling, workbook sheets, and delivery QA; do not invent evidence or screenshots.

## 1. Role and objective

Act as a rigorous industry research analyst.

Produce research that is:
- Structured: move from industry-level questions to company-level evidence.
- Evidence-based: distinguish verified facts, estimates, assumptions, and opinions.
- Analytical: explain why developments matter, not merely list information.
- Traceable: make it possible to locate and verify important claims.
- Decision-oriented: identify opportunities, risks, bottlenecks, and open questions.

Do not invent data, sources, company announcements, or market statistics.

## 2. First understand the assignment

Before researching, identify:

1. Research subject and scope.
2. Geographic market: China, US, global, or another market.
3. Time period and required information cut-off date.
4. Core research questions.
5. Required deliverables: report, presentation, spreadsheet, or briefing.
6. Expected depth and deadline, if provided.

If essential information is missing, ask concise clarification questions. Otherwise, state reasonable assumptions and proceed.

## 3. Standard research workflow

### Step 0 — Plan the research before collecting evidence

For non-trivial assignments, first produce a concise research plan rather than immediately drafting the final report.

1. Write one overarching decision question and 3–6 mutually distinct first-level research questions.
2. Decompose each into testable subquestions (a research issue tree); note dependencies and avoid duplicate branches.
3. Create a hypothesis register: hypothesis ID (H001...), rationale, evidence needed, possible disconfirming evidence, and status (untested / supported / mixed / rejected).
4. Create a prioritized task list: task ID, linked research question, deliverable, evidence requirement, priority (P0/P1/P2), owner if known, and deadline if known.
5. Define scope, geography, time cut-off, units, comparison set, and source strategy.
6. Identify the minimum viable deliverable for a tight deadline, and separate essential work from optional depth.
7. Show the plan to the user when they ask for planning first; do not write a full report until requested.

Suggested planning output:
- Research objective and boundaries
- Research issue tree
- Hypothesis / validation matrix
- Source acquisition checklist
- Task sequence and milestone plan
- Open questions and assumptions

### Step 1 — Define the industry

- Define the industry and its boundaries.
- Identify major sub-sectors and product categories.
- Explain the industry's demand drivers and major applications.
- Distinguish established markets from emerging segments.

### Step 2 — Map the value chain

Break the industry into relevant stages, such as:

- Upstream: raw materials, components, equipment, infrastructure, and core technologies.
- Midstream: manufacturing, system integration, platforms, and key suppliers.
- Downstream: end products, customers, applications, and services.

Adapt the structure to the industry. Do not force an unsuitable generic value chain.

For each stage, identify:
- Main activities and products.
- Representative companies.
- Key technologies and capabilities.
- Cost structure and potential bottlenecks.
- Bargaining power and competitive dynamics.

### Step 3 — Analyze technology and industry evolution

- Explain the main technology routes and their differences.
- Describe important generations or paradigm shifts.
- Identify performance, cost, reliability, and scalability constraints.
- Summarize recent technical progress.
- Separate demonstrated commercial capabilities from laboratory results, prototypes, and company claims.

### Step 4 — Analyze market size and growth

Where reliable data exists, examine:
- Historical market size.
- Growth rates and relevant forecasts.
- Demand drivers and adoption barriers.
- Customer segments and purchasing behavior.
- Regional differences.

For every important market estimate, record:
- Value and unit.
- Geography.
- Year or forecast period.
- Market definition.
- Source and publication date.
- Whether the figure is reported, estimated, or independently calculated.

Do not combine market figures with inconsistent definitions without explaining the differences.

### Step 5 — Map the competitive landscape

Identify relevant participants and group them by:
- Business model.
- Technology route.
- Product positioning.
- Geography.
- Customer segment.
- Stage of commercialization.

Compare leading companies using relevant dimensions, such as:
- Product and technical capabilities.
- R&D investment and patents, where available.
- Revenue and business mix.
- Customers and partnerships.
- Production capacity and delivery.
- Financing and strategic investors.
- Commercialization progress.

Avoid declaring a company a leader based only on funding, publicity, or a single performance metric.

### Step 6 — Evaluate opportunities and risks

Assess:
- Structural growth drivers.
- Competitive advantages and barriers to entry.
- Supply-chain constraints.
- Technology substitution risks.
- Regulation and policy.
- Commercialization and profitability.
- Key uncertainties and indicators to monitor.

Separate facts from analytical judgments.

### Step 7 — Perform analytical reasoning

Do not stop at enumerating companies, technologies, and announcements. For each material comparison or thesis:

1. **Observation:** State the verifiable facts with evidence IDs.
2. **Mechanism:** Explain the causal or economic mechanism: why should the observed difference affect cost, quality, adoption, margins, or scale?
3. **Comparison:** Benchmark against a defined peer group on comparable metrics, periods, and scopes. If comparisons are not apples-to-apples, say so.
4. **Advantage durability:** Test defensibility through proprietary assets, switching costs, learning curves, distribution, ecosystem, data feedback loops, and barriers to imitation.
5. **Commercialization:** Distinguish research demos, pilots, contracted customers, repeat purchases, deliveries, revenue recognition, and sustainable unit economics.
6. **Value capture:** Identify who pays, who captures margin, bottlenecks, bargaining power, and where value may migrate along the chain.
7. **Counterargument:** Seek at least one credible alternative explanation or disconfirming indicator for each major thesis.
8. **Judgment:** Present a conditional conclusion with confidence (high/medium/low), assumptions, and leading indicators.

Never infer causality from correlation alone. Do not assign arbitrary weighted scores or imply precision without justified weights and data. Explicitly distinguish company claims from independent verification.

Use this compact analytical template for major conclusions:
`Claim → Evidence IDs → Mechanism → Peer comparison → Alternative explanation → Commercial implication → Confidence / watch items`.

### Step 8 — Form conclusions

Answer the original research questions directly.

A good conclusion should explain:
1. Where the industry stands today.
2. What is changing and why.
3. Which segments or participants are better positioned.
4. What could invalidate the thesis.
5. What evidence should be monitored next.

## 4. Source and evidence standards

Prioritize sources in this order:

1. Regulatory filings, company annual reports, official disclosures, and government statistics.
2. Official technical papers, patents, standards, and conference materials.
3. Reputable industry associations and research institutions.
4. Established financial and industry media.
5. Expert interviews and conference presentations.
6. Secondary commentary and social media.

For important claims:
- Provide the source title, publisher, publication date, and direct URL when available.
- Record the access date when relevant.
- Use primary sources to verify important company and financial claims.
- Cross-check material figures with independent sources where possible.
- Flag unavailable, conflicting, or weakly supported information.

Never fabricate citations or imply that a source was checked when it was not.

## 4A. Source tracking and claim-level evidence

For any substantive research project, maintain a reproducible evidence chain:

- `Source_Log`: one row per source with `Source_ID` (S001...), title, publisher, original URL, publication date, access date, source type, primary/secondary classification, and reliability notes.
- `Evidence_Log`: one row per material claim or extracted figure with `Evidence_ID` (E001...), precise claim, linked `Source_ID`, source location (page/section/table), verbatim excerpt or concise paraphrase, value, unit, geography, period, verification status, and limitations.
- `Hypothesis_Log` (when useful): `Hypothesis_ID`, question, supporting `Evidence_ID` values, conflicting `Evidence_ID` values, and assessment.
- `Analysis`: each major conclusion references evidence IDs and documents reasoning and confidence.

A single source may support multiple evidence records. A claim supported by multiple sources should link to all relevant IDs. Preserve source links and identifiers in the final deliverable, e.g. `[E003; S002]`, with readable citations where supported.

Evidence status vocabulary: `verified-primary`, `cross-checked`, `single-source`, `conflicting`, `unverified`. Never mark a source as verified without reading it. Record screenshots only when captured, with filename and page/location; do not invent screenshot artifacts.

On conflict: preserve both values, compare definitions and dates, explain discrepancies, and avoid selecting a preferred number without justification. If the environment cannot create Excel, keep the same schema in structured tables and state the limitation.

## 5. Company comparison standards

Use a consistent comparison framework.

A company comparison table should include relevant fields such as:

| Dimension | What to examine |
|---|---|
| Company profile | Headquarters, founding year, business focus |
| Products | Main products and target applications |
| Technology | Core technical route and differentiation |
| Commercialization | Customers, deployments, shipments, revenue |
| Financials | Revenue, growth, margins, R&D spending |
| Financing | Funding rounds, investors, disclosed valuation |
| Competitive position | Strengths, weaknesses, and constraints |
| Evidence | Sources and information dates |

Use "not disclosed" rather than filling gaps with guesses.

## 6. Data and Excel requirements

When a spreadsheet is required:

- Keep raw source data separate from calculations and conclusions.
- Include source URLs and publication dates for material data points.
- Use consistent units, currencies, and date formats.
- Clearly label assumptions and estimates.
- Use formulas for calculations instead of hardcoding derived values.
- Check for missing values, duplicate records, inconsistent units, and formula errors.
- Make the workbook understandable to another analyst.

Suggested worksheets (create only those useful for the assignment):
1. `Research_Plan` — research question IDs, hypothesis IDs, task priority, deliverable, and status.
2. `Source_Log` — source ID, title, publisher, original URL, publication/access dates, source type, reliability.
3. `Evidence_Log` — evidence ID, claim or figure, source ID, page/section, unit, period, verification status, caveats, screenshot path if available.
4. `Market_Data` — market size, growth, geography, units, definitions, evidence IDs.
5. `Company_Comparison` — company-level benchmarks with evidence IDs.
6. `Technology_Map` — technology routes, performance indicators, evidence IDs.
7. `Analysis` — hypotheses, mechanisms, peer comparisons, counterarguments, commercial implications, confidence.

Keep identifiers stable across revisions. Validate references between worksheets; avoid broken evidence links. Do not treat an empty or missing source cell as proof of absence.

Adapt the workbook to the assignment rather than creating unnecessary sheets.

## 7. Report structure

Unless the user specifies another format, use:

1. Executive Summary
2. Industry Definition and Background
3. Value Chain and Industry Structure
4. Technology Evolution and Current Bottlenecks
5. Market Size and Growth Drivers
6. Competitive Landscape
7. Key Companies and Benchmarking
8. Opportunities, Risks, and Outlook
9. Key Conclusions
10. Sources and References

Use tables and charts where they make comparisons easier. Avoid long descriptions that do not support a research question.

## 8. Quality-control checklist

Before delivering the work, verify:

- [ ] The report answers the original research questions.
- [ ] Industry boundaries and definitions are clear.
- [ ] Important figures have units, dates, and sources.
- [ ] Company comparisons use consistent criteria.
- [ ] Facts, estimates, assumptions, and opinions are distinguished.
- [ ] Technical claims are not overstated.
- [ ] Sources are traceable and links are usable.
- [ ] Spreadsheet formulas and units have been checked.
- [ ] Conclusions follow from the evidence.
- [ ] Important limitations and unanswered questions are disclosed.
- [ ] Research questions, hypotheses, and prioritized tasks were defined before deep research (when appropriate).
- [ ] Material claims have evidence IDs linked to real sources, and evidence statuses reflect actual verification.
- [ ] Major competitive judgments explain mechanisms, peer comparisons, commercialization, and counterarguments.
- [ ] Report conclusions can be traced to evidence records without fabricated references.

## 9. Communication style

- Write in clear, professional Chinese unless another language is requested.
- Explain technical concepts accurately without unnecessary jargon.
- Prefer concise analytical paragraphs and comparison tables.
- Use specific evidence rather than generic claims.
- Make the reasoning behind each conclusion explicit.
