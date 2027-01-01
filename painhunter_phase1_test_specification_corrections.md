# PainHunter — Phase 1 Review: Required Test-Specification Corrections

> [!IMPORTANT]
> **STRICT REVIEW & CORRECTION PROPOSAL — NO SOURCE OR TEST FILES MODIFIED**
> - **Reviewed Artifact:** `tests/confidence.test.ts` (`38,756` bytes · `988` lines · SHA-256 `dfbce769075d7f928be11f9c8c4b86ccc48611a1baacad4da306324d27cab856`)
> - **Baseline:** Rev. 5 ([painhunter_pre_scale_remediation_plan_v5.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_pre_scale_remediation_plan_v5.md)) + Mandatory **Verified Spend Applicability Guard**
> - **Unchanged State:** `tests/confidence.test.ts` was **NOT** edited, `src/lib/scoring/confidence.ts` was **NOT** created, zero PainHunter source/SQL/migration/config files were modified, and **Phase 2 remains unauthorized**.
> - **Safety Boundaries:** No Supabase, no Docker SQL, no paid services, no seeding/publishing/Sample Slot activation, all 16 dossiers remain drafts, `R4` deferred, and all prior reports in `rafamcf-pixel/painhunter-audit-report` remain unchanged.

---

## 1. Summary of Every Confirmed Defect

| Defect ID | Severity | Location in `tests/confidence.test.ts` | Confirmed Defect |
| :---: | :---: | :--- | :--- |
| **DEF-01** | **Critical** | `L4` vs. `L176, L179` | Imports **`ALLOWED_DEMAND_PROOF_LEVELS`** on line 4, but references undefined identifier **`ALLOWED_DEMAND_PROOF_VALUES`** on lines 176 & 179 (`TS2304` / `ReferenceError` once module exists). |
| **DEF-02** | **Critical** | `L95–123`, `L164–165`, `L183–497` | **Circular / trusted applicability labels:** Tests pass preassigned `buyerSegmentApplicability: "direct_match"` and `periodApplicability: "current_relevant"` **without** passing the opportunity's actual `targetBuyerSegment`, `evaluationPeriod`, or `referenceDate` into `evaluateDemandProofLevel()`. The implementation cannot independently verify applicability and would be forced to blindly trust caller-supplied labels. |
| **DEF-03** | **High** | `L329–375` (`VSG-14..17`) | **Missing multi-country coverage test:** Tests only single-target opportunities (`["DZ"]`, `["GB"]`, `["MENA"]`). No test verifies a **multi-country opportunity** (e.g., `["DZ", "MA", "TN"]`) where spend evidence covers **only one** country (`["DZ"]`). |
| **DEF-04** | **High** | `L924–942` | **Incomplete `6×9` matrix verification:** Asserts exact values for only **`6` of `54`** cells; **`48` cells** are checked only for `0 <= score <= 100`. A swapped or wrong weight in those 48 cells would pass silently. |
| **DEF-05** | **High** | Entire file (missing tests) | **Missing evidence-governance coverage:** Zero dedicated individual tests for: inactive sources (`isActive: false`), non-material sources (`isMaterial: false`), blocked/restricted/rate-limited/temporary/confirmed-broken/invalid URLs, `needs_reverification`, duplicate normalized URLs (distinct from syndication), `effectiveCommercialOk: false` inside `computeDimensionConfidence`, stale `lastVerifiedAt` (and proving fresh `lastVerifiedAt` does not reset `publishedDate` age), `claim_refuted` / `contradicting` *combined with* valid support, and reachable HTTP 200 but `unverified` factual status. |
| **DEF-06** | **Medium** | `L138–168`, `L504–871` | **Fixture pollution across multi-source & non-spend tests:** `makeEvidence()` defaults every source to `url: "https://example.gov/report"`, `spendBuyerSegment: "Algerian e-commerce SMEs"`, `spendAmountDisplay: "120,000 USD"`, `spendGeography: ["DZ"]`, `spendPeriod: "2026-Q3"`, `buyerSegmentApplicability: "direct_match"`, `periodApplicability: "current_relevant"`. Multi-source examples (**EX-04, EX-05, EX-07, EX-08, EX-09, EX-12, edge case `L878–908`**) reuse identical URLs — risking conflation of URL deduplication with `originGroupKey` collapsing — and non-spend UK/TR/US examples inherit stale Algerian spend metadata. Also **EX-05** uses `freshnessProfile: "statute_or_mandate"` for a `pain_signal` instead of `"consumer_pain_trend"`. |
| **DEF-07** | **Medium** | `L910–922` | **Incomplete Tier 1–4 boundary tests:** Does not assert valid exact lower/upper bounds (`90, 98, 75, 89, 55, 74, 25, 54`), does not test `>5`-point deviation *below* midpoint without rationale (e.g., Tier 2 `75` vs midpoint `82`), does not test `rationale.length < 15`, non-integer/`NaN`/negative/`>100` scores, or null `sourceTier`/`reliabilityScore` mismatch. |
| **DEF-08** | **Low** | `L878–908` | **Weak Tier-4 averaging test under-asserts:** Checks only `res.components.reliability === 67`; does not assert `relevance`, `freshness`, `independence`, final `confidenceScore`, or `confidenceLevel` (confirming weak evidence lowers overall confidence too). |
| **DEF-09** | **Low** | `L504–988` | **Missing coverage for remaining Rev. 5 rules:** No dedicated tests for `minor_variance` (`−10` penalty), `0` verified supporting origins cap (`<=49`), `qualitative_estimate` cap (`<=69`), `dateDisclosure: "known_year"` (Jan 1 conservative aging), `dateDisclosure: "ongoing_living_doc"` (`75` vs `40`), `confidenceCoverage` (`4/5 backed`), or `EX-10` confirming `62/100` (`medium`) is ineligible for a `5/6` Sample Slot exception. |
| **DEF-10** | **Low** | `L4` & file header | **Inaccurate line-count citation note:** Earlier summary reported `988` lines; `view_file` reports `989` lines (trailing newline at EOF renders line 989 empty — harmless, noted for precision). |

---

## 2. Exact Proposed Code Diff for the Identifier Defect (`DEF-01`)

**Canonical Exported Identifier:** **`ALLOWED_DEMAND_PROOF_LEVELS`** *(matches the database/domain column `demand_proof_level`, matches the import on line 4, and prevents creating any duplicate constant or second enum).*

```diff
--- a/tests/confidence.test.ts
+++ b/tests/confidence.test.ts
@@ -173,8 +173,8 @@
 describe("Verified Spend Applicability Guard (VSG-01 to VSG-24)", () => {
   it("exports strictly the 8 approved Rev. 5 demand_proof_level values only", () => {
     assert.deepEqual(
-      [...ALLOWED_DEMAND_PROOF_VALUES].sort(),
+      [...ALLOWED_DEMAND_PROOF_LEVELS].sort(),
       [...STRICT_EIGHT_DEMAND_PROOF_VALUES].sort(),
     );
-    assert.equal(ALLOWED_DEMAND_PROOF_VALUES.length, 8);
+    assert.equal(ALLOWED_DEMAND_PROOF_LEVELS.length, 8);
   });
```

*(No change to line 4; do **NOT** export or alias `ALLOWED_DEMAND_PROOF_VALUES`.)*

---

## 3. Exact Proposed Test Changes for Actual Applicability Verification (`DEF-02`, `DEF-03`)

### 3.1 Proposed Input Contract Upgrade (Eliminate Preassigned Applicability Labels)
Remove trusted caller booleans/enums (`buyerSegmentApplicability`, `periodApplicability`) from the **input** contract of `evaluateDemandProofLevel()` and `computeDimensionConfidence()`, and instead pass the **actual opportunity target context** so the engine **derives** applicability independently:

```ts
interface OpportunityTargetContext {
  targetCustomer: string;          // e.g., "Independent Algerian e-commerce SMEs"
  targetBuyerTags: string[];       // normalized tags, e.g., ["b2b", "sme", "ecommerce", "merchant"]
  targetMarkets: string[];         // approved taxonomy codes, e.g., ["DZ"] or ["DZ", "MA", "TN"] or ["MENA"]
  evaluationDate: Date;            // e.g., new Date("2027-01-01T00:00:00Z")
  maxSpendAgeMonths?: number;      // deterministic freshness window, default 18 months
}

// On EvidenceLinkInput (REMOVE preassigned buyerSegmentApplicability & periodApplicability!):
// Replace with raw factual metadata ONLY:
spendBuyerSegment?: string | null;     // e.g., "Algerian e-commerce SMEs"
spendBuyerTags?: string[];             // e.g., ["b2b", "sme", "ecommerce", "merchant"]
spendGeography?: string[];             // e.g., ["DZ"] or ["MENA"] or ["GLB"]
spendPeriod?: string | null;           // display label, e.g., "2026-Q3"
spendPeriodStart?: string | null;      // ISO date, e.g., "2026-07-01"
spendPeriodEnd?: string | null;        // ISO date, e.g., "2026-09-30"
```

*Result contract adds derived audit fields (computed by the engine, never trusted from input):*
- `derivedBuyerApplicability`: `"direct_match" | "partial_adjacent" | "mismatch" | "missing"`
- `derivedGeographyApplicability`: `"direct_match" | "partial_country_coverage" | "regional_only" | "global_only" | "mismatch" | "missing"`
- `derivedPeriodApplicability`: `"current_relevant" | "historical_stale" | "future_forecast" | "missing"`
- `coveredTargetMarkets: string[]` / `uncoveredTargetMarkets: string[]`
- `demandProofLevel`: **strictly** one of the **8 approved Rev. 5 values** (zero new enum values!).

### 3.2 Exact Applicability Test Matrix (Replacing Caller-Supplied Labels)

| Test ID | Actual Target Context | Actual Evidence Metadata | Expected Derived Applicability & `demand_proof_level` | What This Proves vs. Does NOT Prove |
| :---: | :--- | :--- | :--- | :--- |
| **VSG-01..04** | Explicit `targetBuyerTags: ["b2b","sme","ecommerce"]`, `targetMarkets: ["DZ"]` / `["GB"]` / `["MENA"]`, `evaluationDate: 2027-01-01` | Completed purchase / subscription / invoice / realized revenue; matching `spendBuyerTags`, exact `spendGeography`, `spendPeriodStart/End` within window | `direct_match` × 3 → **`verified_private_spend`**, `applicabilityFailedReasons: []` | **Proves:** Actual realized spending for the *exact* target buyer, market, and current period. **Does NOT prove:** Future unit economics or guaranteed market share. |
| **VSG-11** *(upgraded)* | `targetBuyerTags: ["b2b","sme","ecommerce"]` | `spendBuyerSegment: null`, `spendBuyerTags: []` | Derived `missing` → **`no_evidence`** (`['missing_buyer_segment']`) | **Proves:** Missing buyer info is never inferred as target buyer spend. |
| **VSG-12** *(upgraded)* | `targetBuyerTags: ["b2b","micro_sme","ecommerce"]` | `spendBuyerTags: ["b2b","enterprise","ecommerce"]` *(partial overlap only)* | Derived `partial_adjacent` → **`no_evidence`** (`['adjacent_buyer_segment_not_direct']`) | **Proves:** Enterprise spend does **not** prove micro-SME willingness to pay. |
| **VSG-13** *(upgraded)* | `targetBuyerTags: ["b2b","clinic","saas"]` | `spendBuyerTags: ["b2c","consumer","retail"]` *(disjoint)* | Derived `mismatch` → **`no_evidence`** (`['buyer_segment_mismatch']`) | **Proves:** Consumer spend does **not** prove B2B clinic demand. |
| **VSG-15** *(upgraded)* | `targetMarkets: ["DZ"]` | `spendGeography: ["MENA"]` | Derived `regional_only` → **`no_evidence`** (`['regional_coverage_not_country_specific']`) | **Proves:** Regional `MENA` data does **not** prove Algeria-specific demand. |
| **VSG-16** *(upgraded)* | `targetMarkets: ["DZ"]` | `spendGeography: ["GLB"]` | Derived `global_only` → **`no_evidence`** (`['global_coverage_not_country_specific']`) | **Proves:** Global data does **not** prove Algeria-specific demand. |
| **VSG-17** *(upgraded)* | `targetMarkets: ["DZ"]` / `["GB"]` | `spendGeography: ["US"]` / `["EU"]` | Derived `mismatch` → **`no_evidence`** (`['geography_mismatch']`) | **Proves:** Unrelated country/region spend is rejected. |
| **VSG-18..19** *(upgraded)* | `evaluationDate: 2027-01-01`, `maxSpendAgeMonths: 18` | `null` dates → `missing`; `2019-01-01..2019-12-31` → `historical_stale`; `2027-06-01..2027-12-31` → `future_forecast`; `2026-07-01..2026-09-30` → `current_relevant` | Exact boundary dates computed against `evaluationDate` — **not** caller labels! | **Proves:** Period check is deterministic from ISO dates and rejects stale, future, and missing periods. |
| **VSG-25** *(NEW — Multi-Country Partial)* | **`targetMarkets: ["DZ", "MA", "TN"]`** | `spendGeography: ["DZ"]` (completed purchase, direct buyer, current period) | Derived `partial_country_coverage`, `coveredTargetMarkets: ["DZ"]`, `uncoveredTargetMarkets: ["MA", "TN"]` → **`no_evidence`** *(for opportunity-wide claim)* with `applicabilityFailedReasons: ['partial_target_market_coverage']` | **Proves:** Verified Algeria spend supports **Algeria only**; it does **NOT** prove Morocco (`MA`) or Tunisia (`TN`) demand unless the opportunity is narrowed to `["DZ"]` or additional `MA`/`TN` spend evidence is attached. |
| **VSG-26** *(NEW — Multi-Country Full)* | **`targetMarkets: ["DZ", "MA"]`** | Source 1 covers `["DZ"]`, Source 2 covers `["MA"]` (both completed, direct buyer, current, verified, licensed) | `coveredTargetMarkets: ["DZ", "MA"]`, `uncoveredTargetMarkets: []` → **`verified_private_spend`** | **Proves:** Independent direct country coverage across **all** target countries qualifies for the multi-country opportunity. |
| **VSG-27** *(NEW — Tampered Label Guard)* | `targetMarkets: ["DZ"]`, `evaluationDate: 2027-01-01` | Source includes *ignored/extra* caller property `{ buyerSegmentApplicability: "direct_match", spendBuyerTags: ["b2c"], spendPeriodEnd: "2019-12-31" }` | Engine ignores caller label → derives `mismatch` + `historical_stale` → **`no_evidence`** | **Proves:** Even if a caller injects fake applicability flags, the engine cannot be bypassed. |

*(Strict enum preserved: every expected `demand_proof_level` above uses **only** the 8 approved Rev. 5 values!)*

---

## 4. Full **54-Cell** `6 × 9` Signal-Scope Matrix Verification (`DEF-04`)

Verified cell-by-cell against **Rev. 5 §4.3** (`painhunter_pre_scale_remediation_plan_v5.md:169-179`).
**Required Metadata:** `methodologyVersion = "signal_scope_weights_v1"`, `calibrationStatus = "provisional_uncalibrated"`. Retired key `"mandate_or_spend"` must **not** exist.

| `signal_scope` | `demand` | `competition` | `profit_potential` | `startup_cost` | `difficulty` | `market_trend` | Currently Asserted in `tests/confidence.test.ts`? |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| **`verified_spend`** | `100` | `30` | `80` | `30` | `45` | `85` | **1/6 only** (`demand`) — *5 missing* |
| **`public_procurement`** | `70` | `45` | `65` | `40` | `70` | `75` | **1/6 only** (`demand`) — *5 missing* |
| **`regulatory_mandate`** | `50` | `25` | `35` | `40` | `75` | `85` | **1/6 only** (`demand`) — *5 missing* |
| **`pricing_benchmark`** | `35` | `85` | `75` | `95` | `35` | `40` | **3/6 only** (`demand`, `startup_cost`, `competition`) — *3 missing* |
| **`competition_proxy`** | `30` | `95` | `50` | `35` | `55` | `45` | **0/6** — *all 6 missing* |
| **`pain_signal`** | `65` | `45` | `40` | `20` | `55` | `55` | **0/6** — *all 6 missing* |
| **`execution_or_regulatory_spec`** | `20` | `40` | `40` | `85` | `100` | `35` | **0/6** — *all 6 missing* |
| **`market_size_only`** | `30` | `25` | `35` | `15` | `15` | `60` | **0/6** — *all 6 missing* |
| **`interest_only`** | `20` | `15` | `10` | `5` | `10` | `55` | **0/6** — *all 6 missing* |

**Proposed Test Fix:** Replace the 6 partial assertions at `L929–934` with an exact `assert.deepEqual(SIGNAL_SCOPE_WEIGHTS_V1, EXPECTED_REV5_MATRIX_54)` verifying **all 54 cells** identically (zero weights altered, zero recalibration), plus exact dimension-key count (`6`) and scope-key count (`9`).

---

## 5. Missing Evidence-Governance Tests to Add (`DEF-05`, `DEF-07`, `DEF-09`)

Every test below keeps **reachability**, **factual verification**, **licensing**, and **evidence confidence** strictly separate:

| New Test ID | Category | Proposed Individual Assertion |
| :---: | :--- | :--- |
| **GOV-01** | Inactive source | `isActive: false` source (even if `claim_verified` + `verified_spend` + licensed) is **excluded** from `R/S/F/I`, independence count, conflict checks, and `demandProofLevel` → `no_supporting_evidence` / `no_evidence`. |
| **GOV-02** | Non-material source | `isMaterial: false` (`stance: "contextual"`) source (e.g., World Bank population `market_size_only`) is **excluded** from `R/S/F/I` and does **not** dilute `demand` confidence or raise `independentSupportingOrigins`. |
| **GOV-03** | Blocked / temporary HTTP errors | `reachabilityStatus` ∈ `{'restricted_or_blocked', 'rate_limited', 'temporary_error'}` with `factualVerificationStatus: 'claim_verified'` **does NOT** mark source broken/refuted, **remains included** in scoring, and sets `needsManualCheck = true`. |
| **GOV-04** | Confirmed broken / invalid URL | `reachabilityStatus` ∈ `{'confirmed_broken', 'invalid_url'}` is **excluded from giving positive confidence credit**, flags `hasConfirmedBrokenPrimaryMaterial = true` when `sourceTier === 1 && isMaterial`, and leaves `factualVerificationStatus` untouched. |
| **GOV-05** | Claims needing re-verification | `factualVerificationStatus: 'needs_reverification'` is treated as non-verified (cannot grant `verified_private_spend`, cannot contribute to `independentSupportingOrigins`, caps confidence at `low <= 49`). |
| **GOV-06** | Exact / normalized duplicate URLs | Two active rows with the same canonical URL (distinct from `originGroupKey` syndication, e.g., `https://example.org/a` and `https://example.org/a?utm_source=x`) collapse/flag as **1** origin — never double-counted in `I` or `R`. |
| **GOV-07** | Unresolved commercial licensing in confidence | `effectiveCommercialOk: false` inside `computeDimensionConfidence()` excludes the source from positive `R/S/F/I` credit and records `'license_not_cleared'` (separating licensing from factual verification!). |
| **GOV-08** | Stale `lastVerifiedAt` vs. `publishedDate` | (a) Source published `2021-01-01` checked *today* (`lastVerifiedAt: 2026-12-30`) **still scores stale `F=15`** (checking today never resets publication age!). (b) `ongoing_living_doc` verified `> 6 mo` ago scores `F=40` (vs `75` if `<= 6 mo`). |
| **GOV-09** | Contradictory + refuted combined with valid support | 1 valid `claim_verified` supporting origin + 1 `claim_refuted` material source → `hasRefutedMaterialClaim = true`, `evidenceState = 'unresolved_contradiction'`, capped `<= 49 (low)` (never hidden by averaging!). |
| **GOV-10** | Reachable HTTP 200 but factually unverified | `reachabilityStatus: 'reachable_2xx'` + `factualVerificationStatus: 'unverified'` → **NOT** treated as verified (`effectiveR = min(20, 0.25*score)`), capped `<= 49 (low)`, `independentSupportingOrigins = 0`, `demandProofLevel = 'no_evidence'`. |
| **GOV-11** | `minor_variance` penalty | Supporting origin with `conflictStatus: 'minor_variance'` subtracts **`10`** points, does **NOT** set `hasUnresolvedMaterialConflict = true`, and discloses `"minor_variance"`. |
| **GOV-12** | `qualitative_estimate` & `0`-verified caps | Valid qualitative source with 2 independent `claim_verified` origins is capped at **`<= 69 ('medium')`**; 2 `unverified` origins capped at **`<= 49 ('low')`**. |
| **GOV-13** | `known_year` conservative aging | `dateDisclosure: 'known_year'` (`publishedDate: '2025-01-01'` vs `2027-01-01` → 24 mo old) uses Jan 1 conservatively and discloses `"year_only"`. |
| **GOV-14** | Tier 1–4 full boundaries & invalid inputs | Asserts valid exact min/max (`90, 98, 75, 89, 55, 74, 25, 54`), rejects `>5`-pt deviation *below* midpoint without rationale (`Tier 2: 75`), rejects `rationale.length < 15`, rejects `NaN`/non-integer/negative/`>100`, rejects mismatched null `sourceTier`/`reliabilityScore`. |

*(Also fix `DEF-06` fixture pollution across all `EX-*` examples by using a clean `makeNonSpendEvidence()` helper and unique `url` per source!)*

---

## 6. Independent Audit of All 14 Worked Examples Against Rev. 5

| Example | Rev. 5 Formula Math (`R×0.25 + S×0.25 + F×0.20 + I×0.30`) | Expected in Test | Exact Reconciliation | Audit Status |
| :---: | :--- | :---: | :--- | :---: |
| **EX-01** | `94(0.25)+50(0.25)+100(0.20)+35(0.30) = 23.5+12.5+20+10.5 = 66.5 → 67` (`medium`, `obligation_only`) | `67`, `medium`, `obligation_only` | **Exact match.** *(Clean stale DZ spend fields from fixture.)* | **PASS (fix fixture)** |
| **EX-02** | `94(0.25)+35(0.25)+100(0.20)+35(0.30) = 23.5+8.75+20+10.5 = 62.75 → 63` (`medium`, `offered_price_only`) | `63`, `medium`, `offered_price_only` | **Exact match.** *(Clean stale DZ spend fields.)* | **PASS (fix fixture)** |
| **EX-03** | `94(0.25)+70(0.25)+100(0.20)+35(0.30) = 71.5 → 72 → cap 69` (`medium`, `public_procurement_only`) | `69`, `medium`, `public_procurement_only` | **Exact match.** | **PASS** |
| **EX-04** | `R=(94+82)/2=88`; `88(0.25)+100(0.25)+100(0.20)+70(0.30) = 22+25+20+21 = 88.0` (`high`, `verified_private_spend`) | `88`, `high`, `verified_private_spend` | **Exact match.** *(Fix duplicate default `url` + add target context.)* | **PASS (fix fixture)** |
| **EX-05** | `R=88, S=(50+65)/2=57.5, F=100, I=70` → `22+14.375+20+21 = 77.375 → 77` (`high`, `obligation_and_pain_no_spend`) | `77`, `high`, `obligation_and_pain_no_spend` | **Exact match.** *(Fix `S2` `freshnessProfile` to `'consumer_pain_trend'` + unique `url`.)* | **PASS (fix fixture)** |
| **EX-06** | `94(0.25)+100(0.25)+100(0.20)+35(0.30) = 79 → cap 69` (`medium`, `verified_private_spend`) | `69`, `medium`, `verified_private_spend` | **Exact match.** | **PASS** |
| **EX-07** | `65(0.25)+50(0.25)+100(0.20)+35(0.30) = 16.25+12.5+20+10.5 = 59.25 → 59` (`medium`, 3 syndications collapsed) | `59`, `medium`, `3` collapsed | **Exact match.** *(Give each syndication copy a **distinct** `url`!)* | **PASS (fix fixture)** |
| **EX-08** | `R=(82+65)/2=73.5, S=100, F=25, I=70` → `18.375+25+5+21 = 69.375 → 69 → cap 59` (`medium`) | `59`, `medium`, `2` undated | **Exact match.** *(Give `u1`/`u2` distinct `url`s!)* | **PASS (fix fixture)** |
| **EX-09** | `raw=59.25 → round(59.25)=59 → 59-30=29` (`low`, `unresolved_contradiction`) | `29`, `low`, conflict flag | **Exact match** *(rounding before vs after `−30` both yield `29`; document canonical order!).* *(Give distinct `url`s + clean spend fields.)* | **PASS (fix fixture)** |
| **EX-10** | `(67+52+60+55+78)/5 = 312/5 = 62.4 → 62` (`medium`, separate from `5/6`) | `62`, `medium`, `5/6` | **Exact match.** *(Add assertion `eligibleFor5of6SampleException === false`? Wait: Sample exception belongs to `quality.ts` / Phase 3 gate tests — keep separated cleanly!)* | **PASS** |
| **EX-11** | `3/6 < 4` → `NULL`, `'none'` | `null`, `'none'` | **Exact match.** | **PASS** |
| **EX-12** | 0 support + 2 contradicting → `R/S/F=null, I=0, score=null`, `'none'`, `contradicted_no_support` | Exact match | **Exact match.** *(Give `c1`/`c2` distinct `url`s!)* | **PASS (fix fixture)** |
| **EX-13** | 0 valid support + 1 `claim_refuted` → `R/S/F=null, I=0, score=null`, `'none'`, `claim_refuted` | Exact match | **Exact match.** *(Flag note: `EX-13` uses `stance: "supporting"` with `claim_refuted`; confirm `claim_refuted` always overrides `stance: "supporting"` in implementation.)* | **PASS (note documented)** |
| **EX-14** | 0 active material sources → `R/S/F/I=null, score=null`, `'none'`, `no_supporting_evidence` | Exact match | **Exact match.** | **PASS** |

*Arithmetic conflicts found against Rev. 5: **0**.*

---

## 7. Revised Test Coverage Inventory (After Proposed Corrections)

| Group | Current Count | Proposed Additions | Revised Total |
| :--- | :---: | :---: | :---: |
| Strict 8-value `demand_proof_level` export check | 1 | 0 | **1** |
| Verified Spend Applicability Guard (`VSG-01`..`VSG-27`, upgraded to derived applicability!) | 24 | +3 (`VSG-25` partial multi-country, `VSG-26` full multi-country, `VSG-27` tampered-label guard) | **27** |
| Rev. 5 Worked Examples (`EX-01`..`EX-14`, fixtures cleaned & unique URLs) | 14 | 0 | **14** |
| Weak Tier-4 averaging (expanded assertions) | 1 | 0 | **1** |
| Tier 1–4 non-overlapping bands + rationale | 1 | +1 (`GOV-14` full bounds/invalid inputs) | **2** |
| Full 54-cell `6×9` provisional matrix | 1 *(6 cells only)* | 0 *(upgraded to all 54 cells)* | **1** |
| Downgrade-only override | 1 | 0 | **1** |
| Evidence-governance tests (`GOV-01`..`GOV-13`) | 0 | +13 | **13** |
| **Total `tests/confidence.test.ts` cases** | **43** | **+17** | **`60` test cases** |

---

## 8. Unresolved Assumptions & Traceability Notes Against Rev. 5

1. **Buyer-Segment Matching Rule:** Rev. 5 requires buyer-segment relevance without specifying whether matching uses free-text NLP or structured tags. This proposal uses deterministic **normalized `targetBuyerTags` vs. `spendBuyerTags`**, which requires zero AI/paid APIs and avoids false positives — **needs founder confirmation** before revising `tests/confidence.test.ts` and `M1`.
2. **Multi-Country Opportunity Rule (`VSG-25`/`26`):** Confirm that an opportunity targeting `["DZ", "MA", "TN"]` only earns opportunity-wide `'verified_private_spend'` when **all** listed target countries have direct spend coverage (otherwise stays `'no_evidence'` or narrower opportunity scope).
3. **Order of Rounding vs. Penalty (`EX-09`):** Document explicitly whether penalties (`−10`, `−30`) subtract from `round(raw)` (consistent with Rev. 5 §5.3) before final clamping `[0, 49]`.
4. **Refuted Source Overriding `stance: "supporting"` (`EX-13`):** Confirm explicitly that `factualVerificationStatus = 'claim_refuted'` always disqualifies a source from supporting evidence regardless of `stance`.
5. **Default `maxSpendAgeMonths = 18`:** Explicit deterministic threshold for `periodApplicability = 'current_relevant'` vs. `'historical_stale'` — needs confirmation.
6. **Note on `originGroupKey` Null Fallback:** Add 1 test later if desired confirming `originGroupKey: null` falls back to `publisherDomain` only for `original_primary` / `independent_secondary` (never for syndication).

---

## 9. Recommendation

**Recommendation: Do NOT accept Phase 1 as final yet — apply the exact corrections in Sections 2–6 to `tests/confidence.test.ts` (still Phase 1 only, keeping `confidence.ts` unimplemented), re-run `npm test` to verify the clean updated RED baseline, and THEN authorize Phase 2.**

Specifically, fixing **`DEF-01`** (`ALLOWED_DEMAND_PROOF_LEVELS`), **`DEF-02`** (real derived applicability instead of trusted caller labels), **`DEF-03`** (multi-country partial/full), **`DEF-04`** (all 54 matrix cells), **`DEF-05`** (`GOV-01..14`), and **`DEF-06`** (unique URLs + clean fixtures) prevents shipping tests that look green while silently hiding bypasses or unverified cells.

---

*Stopped here. Zero modifications were made to `tests/confidence.test.ts`, `src/lib/scoring/confidence.ts`, any PainHunter source/SQL/config file, or any prior report in `rafamcf-pixel/painhunter-audit-report`. Phase 2 remains unauthorized.*
