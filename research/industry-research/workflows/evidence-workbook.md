# Evidence Workbook Workflow — 研究底稿制作工作流

**Purpose:** Produce a source-traceable, analyst-ready Excel research evidence workbook (研究底稿) from an industry research assignment. This is a reusable **workflow under** `industry-research`, not a separate Skill.

**Trigger:** User requests 研究底稿, Excel 留痕, source tracking, claim ledger, evidence workbook, 引用底稿, or asks to preserve research sources and evidence for a Word/PPT report.

**Relationship to parent:** Follow `../SKILL.md` for research planning, analytical reasoning, source standards, and quality control. This workflow specializes in **evidence capture and workbook delivery**. Do not generate a full report unless requested.

## 1. Confirm scope and choose delivery mode

Capture: research topic, geography, time cut-off, required report sections, source list supplied by user, deadline, workbook format, and whether screenshots are mandatory. Reuse information already supplied; ask only for blocking ambiguities.

Choose:
- **Evidence-only:** source register + claim ledger + topic-specific matrices; no unsupported market sizing.
- **Evidence + calculations:** add assumptions, raw data, formula-driven market sizing and sensitivity tables only when requested.
- **Time-critical:** prioritize P0 claims and source traceability; mark incomplete verification explicitly. Never pretend a rushed workbook is fully audited.

Create a `README` stating scope, research cut-off, status, definitions, how to navigate the workbook, and known limitations.

## 2. Source-first acquisition

Start with user-provided materials, then seek primary sources: official papers, technical reports, company product pages, filings, datasets, government/standards documentation. Use secondary reports to discover leads and clearly label them secondary. Never fabricate URLs, titles, publication dates, page numbers, quotes, screenshots, data, or verification.

Create `Source_Log` **before** extracting conclusions. Stable `Source_ID` format: S001, S002, ... . If the user already has original source numbering, retain it in `Original_ID` alongside the new ID.

**Required Source_Log columns:**
`Source_ID | Original_ID | Title | Publisher | Source_Type | Primary_or_Secondary | Publication_Date | Access_Date | Original_URL | Relevant_Section | Screenshot_Path | Priority | Verification_Status | Notes`

- Keep direct original URLs, not fabricated or generic homepages.
- Source status: `verified-primary`, `cross-checked`, `single-source`, `conflicting`, `unverified`; status describes **actual work done**, not presumed credibility.
- If link is inaccessible, mark inaccessible/unverified and retain the original URL; do not imply it was read.
- If source conflicts exist, keep both records and explain different definitions, units, geography, and periods.

## 3. Extract atomic claims and evidence

Build `Claim_Ledger` (equivalent to `Evidence_Log` in the parent Skill). Use stable `Claim_ID` / `Evidence_ID` e.g. C001 / E001, with a **single canonical Evidence_ID** for cross-sheet references; do not create competing independent IDs.

**Required Claim_Ledger columns:**
`Evidence_ID | Claim_Type | Atomic_Claim | Value | Unit | Geography | Period | Source_ID | Source_Location | Exact_Excerpt_or_Paraphrase | Verification_Status | Confidence | Caveat | Screenshot_Path | Used_In_Section`

Claim types: `Fact`, `Estimate`, `Calculation`, `Assumption`, `Judgment`. Separate facts and company assertions from analyst judgments. One row = one material claim/figure; split multi-part claims into rows. Link multiple source IDs where corroboration exists (e.g. S003;S009) and record contradictions. No fake precision.

For each major report assertion: trace `Report Claim → Evidence_ID → Source_ID → Original_URL / exact section`. For each analytical judgment, add mechanism, alternatives, and evidence gaps in `Research_Analysis`.

## 4. Screenshot evidence protocol

If screenshots are requested and capture is technically supported, store files under `02_Screenshots/` and name `S001_E001_short-description.png`. Preserve source title/publisher, date, section/table heading, full figure, unit, footnotes and context; avoid cropped numbers without provenance. Put **real relative file paths or accessible links** in both logs. A screenshot is supplementary, not a substitute for a source URL.

If capture is unavailable or not performed, leave `Screenshot_Path` empty and mark `Screenshot_Status = Not captured` where appropriate. **Never claim screenshots were embedded or collected unless they exist.** If only links are available, deliver a clearly labeled links-only evidence workbook.

Recommended working directory:
```text
Research_Project/
  01_Sources/
  02_Screenshots/
  03_Papers/
  04_Company/
  05_Excel/
  06_Report/
```
Only create directories actually needed; a standalone XLSX is acceptable.

## 5. Topic-specific matrices (select, don't force)

Always include `README`, `Source_Log`, `Claim_Ledger`, `Research_Analysis`. Add only relevant matrices, each with `Evidence_ID`:
- `Model_Matrix`: company, model, release date, architecture, training paradigm, training data, generalization, benchmark definition, deployment, licensing, limitations.
- `Dataset_Matrix`: dataset, owner, modality, task coverage, embodiment, hours/episodes, access/license, source.
- `Data_Collection`: method (leader-follower teleoperation, VR/AR, exoskeleton/mocap, ego/UMI, simulation), hardware, labor, advantages, drawbacks, scalability, cost definition, source.
- `Company_Matrix`: business model, technology route, products, customers, partnerships, commercialization stage, revenue if disclosed, competitive position, source.
- `Market_Data` / `Market_Sizing` **only when in scope**: market definition, raw assumptions, formulas, sensitivity, source, and calculation check.
- Other research topics: replace robot-specific matrices with fit-for-purpose comparison tables.

For robot-model and training-data assignments **excluding market sizing**, do not insert market-size estimates or create a speculative `Market_Sizing` sheet.

## 6. Build and format Excel

- Prefer a genuine `.xlsx` workbook with clickable original-URL hyperlinks; use the spreadsheet-capable tools available in the current environment.
- Freeze header row, apply autofilter, wrap long excerpts, set readable column widths, consistent dates and units, and use distinct header styling.
- Add data validation for `Claim_Type` and `Verification_Status` where supported.
- Keep source data, analyst assumptions, and calculations in separate columns/sheets; derived numbers should use spreadsheet formulas.
- Check `Evidence_ID` uniqueness, `Source_ID` foreign keys, broken URLs when access is available, duplicates, missing units/periods, formula errors, and unexplained conflicting figures.
- Never fill unavailable information with invented estimates; use `Not disclosed`, `Not verified`, or blank with an explanatory note.

## 7. Research_Analysis and report linkage

Use `Research_Analysis` columns:
`Question_ID | Hypothesis_ID | Finding | Supporting_Evidence_IDs | Conflicting_Evidence_IDs | Mechanism | Peer_Comparison | Commercial_Implication | Confidence | Missing_Evidence | Next_Action`

Do not merely list companies. Distinguish demonstrations from pilots, customer contracts, deployment, revenue, and profitability. Avoid asserting a company is the leader based on funding, one benchmark, or marketing claims.

**Reading order for a report author:** `README → Source_Log → Claim_Ledger → topic matrices → Research_Analysis`. When writing Word/PPT, cite evidence IDs and map them back to original URLs. Do not silently remove unsupported claims.

## 8. Final delivery / acceptance checks

Deliver the actual workbook if file creation is available, not just a suggested structure. State what was actually produced, number of sources/claims/sheets, verification and screenshot completion status, and unresolved gaps.

Checklist:
- [ ] Every material claim has `Evidence_ID` and a resolvable `Source_ID`.
- [ ] Source_Log URLs are real and original when available.
- [ ] Dates, geographic scope, units, source locations and market definitions are recorded.
- [ ] Fact / Estimate / Calculation / Assumption / Judgment are differentiated.
- [ ] Source claims are not misrepresented as independent validation.
- [ ] No invented screenshots, quotes, metrics or commercial deployments.
- [ ] Matrices cite evidence IDs and are internally consistent.
- [ ] Formulas and workbook navigation have been checked.
- [ ] Report limitations and verification backlog are explicit.
- [ ] Deliverable respects requested scope and deadline.

## 9. Example user commands

- “调用 industry-research 下的 evidence-workbook workflow，按我给的资料做机器人模型与训练数据研究底稿；不做市场规模测算，保留原始链接、Claim ID 和 Source ID。”
- “根据已完成的行业研究，生成 Excel 引用底稿，标记待核验来源；截图无法取得时不要虚构。”
- “先建立 Source_Log 和 Claim_Ledger，再填 Model_Matrix、Dataset_Matrix、Data_Collection 和 Company_Matrix；暂时不写 Word 正文。”
