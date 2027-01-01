# PainHunter — Phase 2 Final Clarification (`SPEND_RECENCY_CEILINGS_V1`)

> [!IMPORTANT]
> **READ-ONLY CLARIFICATION — NO CODE, TEST, OR PHASE CHANGES**
> - **Status:** Focused technical provenance clarification before Phase 3.
> - **Scope Honored:** Zero modifications to `src/lib/scoring/confidence.ts`, `tests/confidence.test.ts`, any other PainHunter file, database, migration, dossier, or Sample Slot. Phase 3 has **NOT** started.

---

## Direct Answers to the Five Questions

### 1. Where in approved Rev. 5 are the `12 / 6 / 18 / 9 / 12 / 24`-month spend-period ceilings defined?
**Nowhere as spend-period recency ceilings.**
- In **Rev. 5 §5.2 (`L230`)**, those exact six numbers are defined strictly as the **"Current" publication-date freshness (`F`)** upper brackets:
  > `statute_or_mandate` (`<=12/24/36/>36 mo`, undated `25`), `official_pricing` (`<=6/12/18/>18 mo`, undated `20`), `macro_economic` (`<=18/30/48/>48 mo`, undated `25`), `competition_landscape` (`<=9/15/24/>24 mo`, undated `20`), `consumer_pain_trend` (`<=12/18/24/>24 mo`, undated `20`), `academic_research` (`<=24/48/72/>72 mo`, undated `25`).
- In **Rev. 5 §4.3 (`L181–L185`)**, `evidence_sources` adds `spend_period TEXT` for `verified_spend` / `public_procurement`, but **defines no numeric spend-period expiration cutoff**.
- `painhunter_phase1_final_test_specification.md` (`L53`) explicitly recorded this gap: *"Rev. 5 §5.2 specifies profile-based freshness decay (`F`) and **does not establish `maxSpendAgeMonths = 18`** for spend applicability."*

### 2. Why were publication-date freshness thresholds also applied to completed-spend period applicability?
- Because Rev. 5 left the spend-period recency threshold unspecified, the pre-edit Phase 1 final specification (`L68–L71`, `L261–L264`) offered three explicit options for founder selection: **Option A** (*mirror Rev. 5 §5.2 "Current" windows per `freshness_profile`*), Option B (*uniform `18 mo`*), or Option C (*uniform `12 mo`*).
- **Important separation preserved in code:** The *same six numbers* are reused as initial cutoffs, **not** the same date field and **not** the same calculation:
  - **Spend-period applicability** (`evaluateSpendPeriodApplicability`, `confidence.ts L977–L1011`): compares `spendPeriodEnd` against `evaluationDate` → binary eligibility (`current_relevant` vs. `historical_stale`).
  - **Publication-date freshness (`F`)** (`computeSourceFreshness`, `confidence.ts L772–L818`): compares `publishedDate` against `evaluationDate` → graduated decay (`100 / 70 / 40 / 15`).
- Reusing the six `freshness_profile` "Current" numbers was a pragmatic **initial proxy** (pricing/competitive signals age faster than macro/academic series) — **not** an empirically calibrated rule distinguishing completed-spend validity from publication age.

### 3. Were these rules explicitly included in the Phase 1 founder-approved 68-test specification?
**Partially — with exact provenance split below:**

| Element | In Rev. 5? | In Pre-Edit Spec (`painhunter_phase1_final_test_specification.md`)? | In Founder Phase 1 Approval Prompt? | In Verbatim Accepted 68-Test File (`tests/confidence.test.ts`)? |
| :--- | :---: | :---: | :---: | :---: |
| The six initial ceilings (`12 / 6 / 18 / 9 / 12 / 24` mo) | **No** *(only as `F` pub-date brackets, §5.2 `L230`)* | **No exact map** *(prose `L69` gave illustrative `12 mo` / `30 mo`)* | **YES** *(explicitly approved as Decision #2 — Option A)* | **YES** (`L163–L173`, `REC-01` `L1074–L1118`) |
| Exact exported constant name `SPEND_RECENCY_CEILINGS_V1` | **No** | **No** | **No** *(not named in prompt)* | **YES** (`REC-01`, `L1075`) |
| Object shape `ceilingsByProfile: Record<FreshnessProfile, number>` | **No** | **No** *(spec `L56–L59` showed single `maxCurrentAgeMonths`)* | **No** *(implied by per-profile Option A)* | **YES** (`L163–L173`) |
| Throwing when `policy` is omitted | **No** | **No** *(spec `L54` said "no silent hidden default")* | **No** *(prompt said "No hidden defaults", not `throw` specifically)* | **YES** (`REC-01`, `L1121–L1129`, `assert.throws(...)`) |

- **Bottom line:** Phase 2 (`src/lib/scoring/confidence.ts L148–L155`, `L506–L522`, `L977–L1011`) **did not invent these rules independently** — it faithfully implemented the accepted, verbatim 68-test contract in `tests/confidence.test.ts` (SHA-256 `bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`), which itself encoded the founder's Phase 1 Option A approval. However, the **mapping from Rev. 5 `F` brackets to binary spend disqualification** and the **`throw`-on-omit / constant naming details** originated during Phase 1 test authoring — **not** from Rev. 5 itself.

### 4. Are these rules implementation safeguards, or new business/scoring assumptions?
**Both — and they should be categorized separately:**
1. **Explicit `SpendRecencyPolicy` parameter + `throw` when omitted (`assertExplicitSpendRecencyPolicy`, `confidence.ts L506–L522`):** **Engineering/implementation safeguard.** Guarantees zero hidden hardcoded defaults and prevents silent drift if a caller forgets to pass an approved policy.
2. **Reusing `12 / 6 / 18 / 9 / 12 / 24` as *hard binary disqualifiers* for completed-spend eligibility:** **New business/scoring policy assumption** (explicitly selected via Phase 1 Option A, **NOT** empirically calibrated, and **NOT** derived from Rev. 5's original `F` decay intent). *Note:* the pre-edit spec prose (`L69`) explicitly noted `30 mo` as an example for slower annual macroeconomic/audited filings, whereas Rev. 5's `"Current"` bracket for `macro_economic` is `18 mo` (`30 mo` is its `"Aging"` bracket!).

### 5. Could these rules incorrectly reject legitimate historical spending evidence that remains commercially relevant?
**Yes — concrete false-rejection risk.** Examples evaluated against `2027-01-01`:
- **Audited annual reports (`statute_or_mandate` / `consumer_pain_trend` = `12 mo`):** A legitimate, audited **FY 2025** revenue filing (`spendPeriodEnd = 2025-12-31`, published May 2026) is `12` months + 1 day old on `2027-01-01` → **disqualified from `verified_private_spend`** even though FY 2026 is not yet audited.
- **Completed B2B invoice cohorts (`official_pricing` = `6 mo`):** If a source carrying completed paid-invoice data is tagged `official_pricing`, a `2026-Q1` cohort (`spendPeriodEnd = 2026-03-31`) is rejected at `9` months old even though annual B2B contract cycles still apply.
- **Official macro/trade spend releases (`macro_economic` = `18 mo`):** National statistical bodies routinely publish completed annual data with 12–24 month lag; a `2024` audited series is disqualified at month `19` even when it is the newest authoritative dataset available.
- **Long-cycle or seasonal markets** (annual renewals, tax seasons, agricultural harvests, municipal tenders) naturally have completed spend periods older than `6–12` months that remain commercially informative.

---

## Transparency Recommendation *(Not Implemented — Requires Founder Decision)*

**No code or test changes are requested or made here.** Before wiring `confidence.ts` into APIs/UI/DB in Phase 3+, the founder should explicitly decide whether to:
1. **Keep Option A strict ceilings (`12 / 6 / 18 / 9 / 12 / 24`) unchanged** as currently encoded in Phase 1 tests & `confidence.ts`; **OR**
2. **Adopt a separate spend-period eligibility window** (e.g., aligning binary spend disqualification with Rev. 5's **"Aging" window `24 / 12 / 30 / 15 / 18 / 48` mo**, while flagging `13–24`/`19–30`-month completed spend visibly as `aging_spend_period` rather than rejecting it silently as `no_evidence`, and keeping `assertExplicitSpendRecencyPolicy` as a safeguard). *(Would require explicit founder authorization to revise `REC-01` & `confidence.ts`.)*

---

## Verification & Restrictions Confirmed
- **Files modified in `rafamcf-pixel/Painhunter`:** **None.**
- **`src/lib/scoring/confidence.ts`:** Unchanged (`48,750` bytes · SHA-256 `d9c764d5e62e72c2450c081fcb268b092538861f1d87cbc5a4640795ecdd47d8`).
- **`tests/confidence.test.ts`:** Unchanged (`85,629` bytes · SHA-256 `bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`).
- **Phase 3:** **NOT started.**

*Stopped here. Awaiting founder review and authorization.*
