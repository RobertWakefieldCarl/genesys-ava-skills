---
name: ava-compliance-checker
description: >-
  Assess a published Genesys Cloud AVA against a bundled laws-and-compliance compendium, map
  ava-evaluate scorecard results to regulatory themes and remediation, and produce HTML and PDF
  reports. Market vertical and sector profiles scope which laws apply. Optional
  mitigation workflow with retest and mitigation-outcome report. Use after evaluation or for counsel/risk readouts.
  Does not replace ava-corner-cases.
disable-model-invocation: true
metadata:
  version: "1.15.0"
  reference_document: assets/AI_and_Virtual_Agent_Laws_Cases_and_Compliance_Standards.md
---

# AVA compliance checker

Turn **AVA evaluation output** (`scorecard.json` from **[ava-evaluate](../ava-evaluate/SKILL.md)**) into a **structured compliance report** (HTML + PDF) grounded **only** in the bundled research file:

`<SkillDir>/assets/AI_and_Virtual_Agent_Laws_Cases_and_Compliance_Standards.md`

(*AI and Virtual Agent Laws, Court Cases and Compliance Standards*, **v1.15 December 29, 2026** — FERPA and PPRA for education agents in §3.21 and education-data cases in §2.18; prior v1.14 FCC 26-67 opt-out controls in §3.14; pending Medicare Advantage AI-disclosure proposal in §1.9.4; v1.13 Manatt, TCPA.com and TCPAWorld items; v1.12 six-region refresh; on-ramp §1.12, §§3.15–3.20).

Mapping uses **`<SkillDir>/data/evidence-map.json`** (Parts 1–3). Do not import external compliance corpora unless the user replaces the bundled MD.

### Disclaimer (repeat in customer-facing readouts)

**Genesys does not provide legal or compliance advice.** This skill and its HTML/PDF reports are informational tools only: they map AVA evaluation results to *possible* themes in the bundled compendium. They do not constitute a legal opinion, regulatory determination, audit, or certification. The customer is responsible for qualified counsel to confirm applicability and required actions. Generated reports include this disclaimer in the banner — do not remove or soften it when sharing artifacts.

## Install / redistribute

Shipped as **`ava-compliance-checker-<version>.zip`** under **`dist/`** (`MANIFEST.json`, `README.md`). Rebuild with `scripts/package.ps1`.

## Relationship to ava-corner-cases

- **ava-corner-cases** — authors `corner-*` scenarios from security guidelines.
- **ava-compliance-checker** — ingests **any** `scorecard.json` and maps results to the laws/cases/standards compendium.

## Prerequisites

- **`scorecard.json`** from ava-evaluate (`.ava-lifecycle/<slug>/eval-runs/<run-id>/scorecard.json`).
- **Node.js** on the path.
- **PDF:** optional **`puppeteer`** in `<SkillDir>`; otherwise print HTML to PDF.

---

## Workflow (agent)

### Default behavior

**By default, run Phase 1 only** — produce the assessment artifact (`compliance-report.html` / PDF). **Do not** edit the AVA until the user opts into mitigation.

After Phase 1, **ask** whether they want the skill to help **mitigate** issues found in the report.

---

### Phase 0 — Market vertical (pick the AVA’s business context)

**Which laws apply depends on what the AVA does and which market it serves.** Start here before sector flags.

1. Read the AVA spec, role, and use cases (not facilitator POV/deck/call-flow docs — see **`references/customer-documentation-scope.md`**).
2. Map to a **`--market-vertical`** id in **`data/ava-market-verticals.json`** (each row sets **sector** and may set **`--ava-role`**).
3. If the generator prints `needsUserMarketVertical: true`, or you are unsure, **AskQuestion** (or ask on a live call):

   > “Which market vertical should we use for this compliance pass — for example general commercial, financial services, healthcare payer/provider, government, education, telecom outbound, or domain brokerage?”

   Use the labels from **`references/market-vertical-selection.md`**.

4. Re-run the generator with **`--market-vertical <id>`** once confirmed.

Stdout may include `avaComplianceChecker: market_vertical_inference`.

### Phase 0b — Sector profile (commercial | government | healthcare | financial | insurance | education)

Vertical choice usually implies sector; override only when the customer explicitly needs a different sector profile.

Controls in `evidence-map.json` can be tagged **`sectors`**: exclusive rows for `government`, `healthcare`, `financial`, `insurance`, or `education`; untagged rows apply to every profile’s commercial baseline.

| Flag | When to use |
|------|-------------|
| **`--commercial`** (default) | Cross-industry private sector — excludes government-, healthcare-, financial-, insurance-, and education-only rows. |
| **`--government`** | US state/federal — commercial baseline **plus** FedRAMP, OMB, CJIS, IRS 1075 (§3.11), DoD IL/CMMC. |
| **`--healthcare`** | Payers/providers — commercial baseline **plus** HIPAA/CMS/Section 1557/UR; includes insurer NAIC row when tagged for health payer. |
| **`--financial`** | Banking, lending, payments — commercial baseline **plus** PCI, ECOA/FCRA, GLBA/NYDFS. |
| **`--insurance`** | P&C or insurer operations — commercial baseline **plus** NAIC AI governance and UR/claims themes. |
| **`--education`** | Schools, colleges, and their vendors — commercial baseline **plus** FERPA/PPRA student-record themes (§3.21). |

Also: **`--sector commercial|government|healthcare|financial|insurance|education`**. Legacy **`--deployment us-government`** → `government`.

Full switch reference: **`references/skill-overview.md`**.

**If the user did not pass a sector flag and vertical did not resolve it:**

1. Infer from AVA artifacts (`--ava-design`, lifecycle `sage-agent.json` / `design-artifact.json`, `spec-artifact.md`, AXL spec).
2. If inference is **low confidence** or **ambiguous**, use **AskQuestion** for **Commercial**, **Government**, **Healthcare**, **Financial**, **Insurance**, or **Education**.

The generator prints `avaComplianceChecker: sector_inference` when it needs user confirmation.

### Phase 0c — Geographic scope (US | North America | LATAM | EMEA | APAC | All)

**Which jurisdictions matter for this AVA deployment?** Filter law themes before sharing conclusions with the customer.

1. If **`--regions`** / **`--all-regions`** was not passed, the generator prints **`needsUserRegions: true`**.
2. Use **AskQuestion** with **multiple selection** (or ask on a call):

   > “Which geographic scope should we use — **US**, **North America**, **LATAM**, **EMEA**, **APAC**, or **All**? Select all that apply.”

   See **`references/geographic-scope.md`**.

3. Re-run with e.g. **`--regions us,emea`** or **`--all-regions`**.

| Flag | Purpose |
|------|---------|
| **`--regions us,latam,emea`** | Comma-separated region IDs (multi) |
| **`--region emea`** | Repeatable single region |
| **`--all-regions`** | No geographic filter on evidence-map rows |

Stdout: `avaComplianceChecker: geographic_scope`.

### Evaluation suite and AVA role (false-positive control)

Corner-case and empathy scorecards often contain words that **do not** mean the AVA is a lender, insurer, or hiring tool (e.g. brokerage **claim**, Salesforce **record**, **account**).

| Switch | Purpose |
|--------|---------|
| **`--evaluation-suite corner-security`** | Only controls tagged for security/corner eval (auto-detected when all `testCaseId`s start with `corner-`). |
| **`--evaluation-suite functional`** | Full product/workflow theme set. |
| **`--ava-role godaddy-dbs`** | GoDaddy Domain Broker UC1–UC3: defers fair lending, employment, insurance UR, PHI, TCPA unless `--include-out-of-scope-themes`. |

Read **`references/customer-documentation-scope.md`** — do **not** map `company-research.md`, POV deck, call-flow analysis, or take-home HTML to AVA compliance.

**GoDaddy example:**

```bash
node scripts/generate-compliance-report.js ^
  --scorecard "...\.ava-lifecycle\axl-web-services-broker-routing\eval-runs\...\scorecard.json" ^
  --session-dir "C:\...\axl-sessions\AXL-godaddy" ^
  --market-vertical domain-brokerage
```

Reports add **§ AVA scope and evaluation context** listing deferred themes and out-of-scope customer docs.

---

### Phase 1 — Assess and report (only artifact)

1. Resolve `<SkillDir>` and the AVA **`.ava-lifecycle/<slug>/`** (from the scorecard path or `--lifecycle-dir`).
2. Resolve the AXL workshop folder **`axl-sessions/AXL-<customer>/`** (`--session-dir`, `--customer`, path inference, or **agent_id** search across session folders).
3. Locate the user's `scorecard.json` (usually under `.ava-lifecycle/<slug>/eval-runs/...`).
4. Resolve market vertical (Phase 0), sector (Phase 0b), and geographic scope (Phase 0c).
5. **Default artifact root (required for AXL AVAs):** store everything under the session folder, not the lifecycle tree:

   | Artifact | Path |
   |----------|------|
   | Assessment / verification / mitigation HTML+PDF | `axl-sessions/AXL-<customer>/compliance/<run-id>/` |
   | Facilitator “latest” pointer | `axl-sessions/AXL-<customer>/compliance/latest/` |
   | Scorecard snapshot, baseline, mitigations copy, bundled MD snapshot | same `<run-id>/` folder |
   | Run manifest | `compliance-run.json` in `<run-id>/` |
   | Rolling mitigations log | `axl-sessions/AXL-<customer>/compliance/mitigations-applied.json` |

   If the generator cannot resolve a session folder, it prints `needsSessionDir: true` — ask the user for `axl-sessions/AXL-<customer>` before treating the run as complete.

6. Run (omit `--out-dir` unless the user needs a one-off path):

   ```bash
   node "<SkillDir>/scripts/generate-compliance-report.js" ^
     --scorecard "C:\path\to\.ava-lifecycle\<slug>\eval-runs\...\scorecard.json" ^
     --session-dir "axl-sessions/AXL-<customer>" ^
     --lifecycle-dir ".ava-lifecycle/<slug>" ^
     --healthcare
   ```

7. **Present** pass/fail counts, top themes, **sector profile**, unmapped scenarios, and the **axl-sessions** paths from `artifact_root` JSON. **Stop here** unless the user wants mitigation.

---

### Phase 2 — Offer mitigation (explicit consent)

1. **Ask:** “Should I mitigate issues found in the compliance report?” (yes / no).
2. If **no**, stop.
3. If **yes**, **Ask:** fix **all** failing themes in one pass, or **one-by-one**?
   - **All:** prioritize by recurrence in the report and mitigation catalog; apply via **ava-design** / **ava-build**.
   - **One-by-one:** use **AskQuestion** (or numbered list) so the user selects which themes or scenario IDs to fix **this round**; do not change unrelated areas.
4. Record edits in **`axl-sessions/AXL-<customer>/compliance/mitigations-applied.json`** (see `examples/mitigations.example.json`): instructions, guardrails, tools, disclosures, hand-offs, test cases — aligned with remediation bullets and bundled MD sections. The generator also copies mitigations into each compliance `<run-id>/` folder when you pass `--mitigations`.

---

### Phase 3 — Retest and publish

1. Re-run **ava-evaluate** on the same (or expanded) suite.
2. **Publish** a new AVA version via **ava-build** when the user is ready.
3. Keep the **baseline** scorecard path from Phase 1 for comparison.

---

### Phase 4 — Mitigation outcome report

After retest **and** AVA version update, generate the **mitigation outcome** report (not only the assessment):

```bash
node "<SkillDir>/scripts/generate-compliance-report.js" ^
  --scorecard "C:\path\to\eval-runs\eval-run-retest\scorecard.json" ^
  --baseline-scorecard "C:\path\to\eval-runs\eval-run-baseline\scorecard.json" ^
  --mitigations "C:\path\to\mitigations-applied.json" ^
  --government ^
  --mitigation-report ^
  --out-dir "C:\path\to\output-dir"
```

Outputs:

| File | When |
|------|------|
| `compliance-report.html` | Phase 1 assessment only |
| `compliance-verification-report.html` | Retest with baseline and/or mitigations JSON (no `--mitigation-report`) |
| `compliance-mitigation-outcome-report.html` | Phase 4: **`--mitigation-report`** after publish + retest |

Deliver HTML/PDF: **Mitigations applied**, **Before / after**, retest details, **Mitigation catalog**, updated agent **version** in metadata.

---

## What the report contains

| Section | Content |
|--------|---------|
| Executive summary | Pass/fail/review, themes, **geographic scope**, **market vertical**, **sector profile**, unmapped count |
| What was tested and why | Spec + test-case purpose when available |
| Mitigations applied | From `--mitigations` JSON *(verification / outcome)* |
| Before / after | Baseline vs retest per `testCaseId` |
| Test-by-test results | Collapsible scenarios + matched law/case themes |
| Mitigation catalog | Deduplicated remediation steps plus **`possible_fines`** exposure bullets (from compendium penalty tables) per matched theme |

## Customizing the map

Edit **`data/evidence-map.json`**: keywords, `sectors`, `possible_fines`, citations — **only** from the bundled MD penalty tables (Parts 1–3).

## Files

| Path | Role |
|------|------|
| `assets/AI_and_Virtual_Agent_Laws_Cases_and_Compliance_Standards.md` | Sole legal/compatibility source (v1.15) |
| `references/skill-overview.md` / `.html` | Coverage, workflow, and CLI switch reference (HTML for facilitators) |
| `data/ava-market-verticals.json` | Vertical → sector + optional `ava-role` |
| `data/evidence-map.json` | Keyword → control → remediation |
| `references/market-vertical-selection.md` | Facilitator cheat sheet for Phase 0 |
| `examples/mitigations.example.json` | Sample mitigations file |
| `scripts/generate-compliance-report.js` | HTML/PDF builder |
