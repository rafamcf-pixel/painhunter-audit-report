# PainHunter — Founder Decision Clarification v1

> [!IMPORTANT]
> **DOCUMENTATION ONLY — NO IMPLEMENTATION AUTHORIZED**
> - **Status:** Recorded Binding Founder Clarification (`v1`)
> - **Scope:** Clarifies internal evaluation versus user-facing display rules for counterarguments, risk analysis, automatic disclosures, and evidence/confidence integrity — complementing [painhunter_global_market_intelligence_addendum.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_global_market_intelligence_addendum.md) without modifying it, Rev. 5, or any prior report.
> - **Strict Compliance:** Zero modifications to `rafamcf-pixel/Painhunter` application code, database files, migrations, configuration, sample data, or the existing **68-test Phase 1 specification** (`tests/confidence.test.ts`).
> - **`src/lib/scoring/confidence.ts`:** Remains **absent**.
> - **Phase 2 Status:** **NOT STARTED** and **NOT authorized**.

---

## 1. Recorded Founder Decisions (`v1`)

| # | Binding Decision | Exact Rule |
| :-: | :--- | :--- |
| **1** | **Mandatory Internal Evaluation** | **Counterarguments and risk analysis must remain mandatory internally** when evaluating opportunities. Internal evaluation cannot skip identifying failure modes, hidden costs, assumptions, or disconfirming factors. |
| **2** | **Hidden by Default in UI** | **Counterarguments must NOT be displayed by default.** On initial opportunity view, the general counterargument/risk analysis panel remains collapsed/hidden rather than expanded automatically. |
| **3** | **User-Requested Action** | Users must be able to request the counterarguments and risk analysis on demand through an optional action named **`"Explore Risks & Challenges"`**. |
| **4** | **Mandatory Automatic Disclosures** | **Serious legal risks, material contradictions, and important inaccuracies must be disclosed automatically.** These critical disclosures are **never** gated behind `"Explore Risks & Challenges"`. |
| **5** | **Strict Non-Misrepresentation** | **Never hide important evidence or misrepresent confidence** to make an opportunity look more attractive. All DNA scores, completeness ratios, `Evidence Confidence`, `demand_proof_level`, and multi-country scope disclosures remain fully visible and honest. |

---

## 2. Boundary Between Hidden-by-Default & Automatically Disclosed Items

To prevent ambiguity during future authorized UI and API design *(not implemented yet)*:

| Item Category | Stored & Reviewed Internally? | Displayed by Default? | Access Mechanism |
| :--- | :---: | :---: | :--- |
| **General counterarguments, strategic challenges, market objections & downside scenarios** *(e.g., competitive friction, execution trade-offs, alternative interpretations, non-critical risks)* | **YES (Mandatory)** | **NO (Hidden by default)** | Revealed when the user clicks **`"Explore Risks & Challenges"`** |
| **Serious legal risks** *(e.g., licensing restrictions, regulatory prohibitions, compliance exposure, legal-terms blockers)* | **YES (Mandatory)** | **YES (Automatic)** | Always visible without user interaction |
| **Material contradictions** *(e.g., Rev. 5 `unresolved_conflict` between material sources, conflicting statutory claims)* | **YES (Mandatory)** | **YES (Automatic)** | Always visible without user interaction |
| **Important inaccuracies** *(e.g., `claim_refuted`, confirmed broken primary material source, stale/missing critical disclosures, misclassified spend claims)* | **YES (Mandatory)** | **YES (Automatic)** | Always visible without user interaction |
| **Important evidence, confidence, completeness & scope metadata** *(DNA scores, `N/6` completeness, `Evidence Confidence`, `demand_proof_level`, `coveredTargetMarkets` / `uncoveredTargetMarkets`)* | **YES (Mandatory)** | **YES (Automatic)** | Always visible without user interaction |

---

## 3. Relationship to Prior Documents *(Zero Retroactive Edits)*

- **Rev. 5 ([painhunter_pre_scale_remediation_plan_v5.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_pre_scale_remediation_plan_v5.md)):** Unchanged. Conflict/refutation penalties, hard publish gates, Verified Spend Applicability Guard, `Evidence Confidence`, and exact ranking transparency remain fully preserved.
- **Global Market Intelligence Addendum ([painhunter_global_market_intelligence_addendum.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_global_market_intelligence_addendum.md)):** Unchanged on disk. When that addendum is referenced for future implementation planning, **this clarification (`v1`) supersedes any default-expanded display wording** for general `counterargument` items while **keeping internal creation mandatory** and **keeping automatic disclosure of serious legal risks, material contradictions, and important inaccuracies mandatory**.
- **Phase 1 68-Test Baseline ([painhunter_phase1_final_test_source.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_phase1_final_test_source.md)):** Unchanged (`tests/confidence.test.ts`, `85,629` bytes, SHA-256 `bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`).

---

## 4. Strict Restrictions Confirmed

- [x] Documentation only — published exclusively as a new file `painhunter_founder_decision_clarification_v1.md` in `rafamcf-pixel/painhunter-audit-report`.
- [x] Zero modifications to PainHunter application code or repository (`rafamcf-pixel/Painhunter`).
- [x] Zero modifications to database files, SQL, migrations, or configuration.
- [x] Zero modifications to Rev. 5 or any previously published reports.
- [x] Zero changes to the existing 68-test specification or `tests/confidence.test.ts`.
- [x] `src/lib/scoring/confidence.ts` remains absent.
- [x] Phase 2 has **not** started; no implementation work was executed.
- [x] All 16 opportunity dossiers remain drafts; Sample Slots 1 & 2 remain inactive; permanent `$0` external data/API policy unchanged.

---

*Stopped here. Waiting for further founder authorization.*
