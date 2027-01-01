# PainHunter — Phase 1 Final Test Specification *(Pre-Edit Baseline)*

> [!IMPORTANT]
> **SPECIFICATION & TEST-PLAN REVISION ONLY — NO PROJECT FILES MODIFIED**
> - **Baseline:** Accepted Rev. 5 ([painhunter_pre_scale_remediation_plan_v5.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_pre_scale_remediation_plan_v5.md)) + Mandatory **Verified Spend Applicability Guard**.
> - **Unchanged Repository State:** `tests/confidence.test.ts` (`38,756` bytes · SHA-256 `dfbce769075d7f928be11f9c8c4b86ccc48611a1baacad4da306324d27cab856`) was **NOT** modified. `src/lib/scoring/confidence.ts` was **NOT** created. Zero PainHunter source, SQL, migration, configuration, or database files were touched.
> - **Safety Boundaries:** No Supabase, no Docker SQL, no paid services (`\$0` permanent external data/API policy), no seeding/publishing/Sample Slot activation, all **16 dossiers remain drafts**, **Sample Slots 1 & 2 remain inactive**, **`R4` remains deferred**, and **Phase 2 remains unauthorized**.
> - **Stop Gate:** Wait for explicit founder approval of Section 8 decisions before editing `tests/confidence.test.ts`.

---

## 1. Refinement Summary (Corrections Report → Final Specification)

| # | Refinement | Exact Design in This Final Specification |
| :-: | :--- | :--- |
| **1** | **Multi-country evidence applicability** | Partial coverage **preserves** `'verified_private_spend'` **explicitly scoped to `coveredTargetMarkets`** while listing `uncoveredTargetMarkets` and a mandatory per-market proof map — **never** downgrading valid `DZ` evidence to `'no_evidence'` solely because `MA`/`TN` lack evidence, and **never** implying `DZ` proves `MA` or `TN`. |
| **2** | **Spend recency (no silent `18`-month hardcode)** | Rev. 5 does **not** define `maxSpendAgeMonths = 18`. Replaced with an **explicit, injected `SpendRecencyPolicy` parameter** derived strictly from ISO dates (`spendPeriodStart`, `spendPeriodEnd`) and `evaluationDate`. Proposed threshold options are marked **`PROVISIONAL — REQUIRES FOUNDER APPROVAL`**. |
| **3** | **Deterministic 3-facet buyer-segment matching** | Zero AI / paid APIs. Uses structured `model:*`, `size:*`, and `domain:*` tags. A **single overlapping tag** (e.g., `"b2b"` only) is **never** sufficient for `direct_match`. |
| **4** | **`needs_reverification` handling** | Excluded from verified counts and `independentSupportingOrigins` (`I`). **Does NOT penalize or cap unrelated valid verified evidence.** Dimension cap `<= 49 ('low')` applies **only** when `verifiedSupportingOrigins === 0` (exact Rev. 5 rule). |
| **5** | **Strict Rev. 5 reconciliation & exact count** | Removed unsupported caps/thresholds; kept **strictly the 8 approved `demand_proof_level` values**; `'no_evidence'` emitted **only** when the *complete* qualifying evidence set is empty; exact non-duplicated inventory = **`68` unique test cases**; clear split between **Rev. 5 locked rules** and **newly proposed founder decisions**. |

---

## 2. Core Contracts & Rules (No Invented Enums, No Hidden Defaults)

### 2.1 Strict 8-Value `demand_proof_level` Enum *(Locked by Rev. 5)*
Canonical exported constant: **`ALLOWED_DEMAND_PROOF_LEVELS`** *(resolves `DEF-01` — do **not** export or alias `ALLOWED_DEMAND_PROOF_VALUES`)*:
1. `'verified_private_spend'`
2. `'public_procurement_only'`
3. `'obligation_and_pain_no_spend'`
4. `'obligation_only'`
5. `'pain_signal_only'`
6. `'offered_price_only'`
7. `'interest_or_macro_only'`
8. `'no_evidence'` *(used **only** when the complete set of active, legally cleared, qualifying supporting origins yields none of values 1–7!)*

*Disqualification tracking:* Failed applicability checks populate **`applicabilityFailedReasons: string[]`** and **`disqualifiedSpendSourceCount: number`** separately — never inventing new enum strings.

### 2.2 Multi-Country Evidence Applicability Rules *(Refinement 1 — `NEW PROPOSAL`)*
- Evaluate every target code `m ∈ targetMarkets` independently:
  - A qualifying `verified_spend` source covers `m` **only** when `m ∈ spendGeography` (**exact match**: regional `MENA`/`EU` or global `GLB` never covers an individual country like `DZ` or `GB`! A `MENA`-wide source covers `MENA` **only** when `targetMarkets` itself contains `MENA`).
- Resulting output fields:
  - `coveredTargetMarkets: string[]` — subset of `targetMarkets` with ≥1 qualifying `verified_spend` origin.
  - `uncoveredTargetMarkets: string[]` — remaining target markets lacking qualifying `verified_spend`.
  - `marketCoverageStatus: "full_coverage" | "partial_coverage" | "no_coverage"`.
  - `perMarketDemandProof: Record<string, DemandProofLevel>` — uses **only** the strict 8-value enum per target market (e.g., `{ DZ: "verified_private_spend", MA: "no_evidence", TN: "no_evidence" }`).
  - `scopedClaimDisclosure: string | null` — mandatory non-null warning on `partial_coverage` (e.g., `"Verified private spend covers DZ only (1/3 target markets). Does NOT prove demand in MA, TN."`).
- Opportunity-level `demandProofLevel`:
  - `coveredTargetMarkets.length >= 1` → **`'verified_private_spend'`** *(strictly scoped via `coveredTargetMarkets` + `scopedClaimDisclosure`!)*.
  - `coveredTargetMarkets.length === 0` → resolved from the **complete remaining qualifying evidence set** using the 8-value precedence ladder (`public_procurement_only` → `obligation_and_pain_no_spend` → `obligation_only` → `pain_signal_only` → `offered_price_only` → `interest_or_macro_only` → `no_evidence`).

### 2.3 Configurable Spend Recency Rule *(Refinement 2 — `PROVISIONAL`, No Hardcoded `18`)*
- **Fact:** Rev. 5 §5.2 specifies profile-based freshness decay (`F`) and **does not establish `maxSpendAgeMonths = 18`** for spend applicability.
- **Rule:** Pass an explicit **`SpendRecencyPolicy`** into `evaluateDemandProofLevel()` and `computeDimensionConfidence()` — **no silent hidden default**:
  ```ts
  interface SpendRecencyPolicy {
    maxCurrentAgeMonths: number; // Explicit approved threshold (no silent hardcode!)
    thresholdStatus: "approved" | "provisional_unapproved";
  }
  ```
- **Deterministic ISO-date derivation against `evaluationDate`:**
  1. `spendPeriodStart == null || spendPeriodEnd == null` → **`'missing'`** (`missing_period`).
  2. `spendPeriodEnd < spendPeriodStart` → **`'invalid_date_range'`** (`invalid_spend_period_range`).
  3. `spendPeriodStart > evaluationDate` → **`'future_forecast'`** (`future_forecast_period`).
  4. `spendPeriodEnd > evaluationDate` → **`'partial_in_progress'`** (`in_progress_period_not_complete`).
  5. Elapsed calendar months `(evaluationDate - spendPeriodEnd) <= policy.maxCurrentAgeMonths` → **`'current_relevant'`**.
  6. Elapsed calendar months `> policy.maxCurrentAgeMonths` → **`'historical_stale'`** (`stale_evaluation_period`).
- **Implication & Options for Founder Approval (Section 8):**
  - *Option A (Recommended — Profile-Aligned):* Mirror Rev. 5 §5.2 "Current" windows per `freshness_profile` (e.g., `12 mo` fast-moving pricing/consumer trends; `30 mo` slower annual macroeconomic/audited filings). *Best semantic fit, slightly more config.*
  - *Option B (Uniform `18 mo`):* Simple single number; risks disqualifying valid FY 2025 annual reports published late in 2026.
  - *Option C (Uniform `12 mo`):* Strictest freshness; higher risk of flagging valid annual data as stale.

### 2.4 Deterministic 3-Facet Buyer-Segment Matching *(Refinement 3 — `NEW PROPOSAL`)*
Zero AI / zero paid APIs. Every opportunity and every `verified_spend` / `public_procurement` source uses **3 structured tag facets** (lowercased canonical slugs):
- **`model`**: e.g., `b2b`, `b2c`, `b2g`, `d2c` *(exclusive commercial buyer type — mandatory)*.
- **`size`**: e.g., `solo`, `micro_sme`, `sme`, `mid_market`, `enterprise`, `consumer`, `public_agency` *(buyer scale — mandatory)*.
- **`domain`**: e.g., `ecommerce`, `clinic`, `landlord`, `logistics`, `solar`, `accounting`, `bakery` *(specific vertical/role — ≥1 required on target)*.

**Exact Deterministic Precedence (1 overlapping tag is NEVER enough!):**
1. **`'missing'`:** `spendBuyerSegment` blank/null **OR** `spendBuyerTags.model.length === 0` **OR** `spendBuyerTags.size.length === 0` **OR** `spendBuyerTags.domain.length === 0` *(any missing required facet = `'missing'`, never inferred!)*.
2. **`'mismatch'`:** `intersection(target.model, source.model).length === 0` **OR** (`intersection(target.size, source.size).length === 0` AND `intersection(target.domain, source.domain).length === 0`).
3. **`'direct_match'`:** **ALL 3 hold simultaneously:**
   - `intersection(target.model, source.model).length >= 1`
   - `target.size.every(s => source.size.includes(s))` *(exact coverage of target buyer size — `enterprise` ≠ `micro_sme`!)*
   - `target.domain.every(d => source.domain.includes(d))` *(100% coverage of target required domain tags!)*
4. **`'partial_adjacent'`:** Same `model`, does **not** meet `'mismatch'`, and misses ≥1 target `size` or `domain` tag. *(Rejected for `'verified_private_spend'`!)*

*(Extra descriptive tags on the evidence source do not break a `direct_match`, as long as no conflicting exclusive `model` tag is present. Input caller-supplied `buyerSegmentApplicability` / `periodApplicability` labels are **removed** from the input contract so tampering is impossible!)*

### 2.5 `needs_reverification` Handling *(Refinement 4 — Reconciled With Rev. 5)*
Strict separation of **verified counts**, **penalties**, and **warnings** (zero invented caps beyond Rev. 5!):
- A source with `factualVerificationStatus === 'needs_reverification'`:
  - **Does NOT** count as `claim_verified` or `partially_verified`.
  - **Does NOT** grant `'verified_private_spend'`.
  - **Does NOT** increment `independentSupportingOrigins` (`I`).
  - Increments `reverificationPendingCount` and emits warning code `'reverification_pending'`.
- **When unrelated valid `claim_verified` origins exist (`verifiedSupportingOrigins >= 1`):**
  - The valid verified origins are **NOT** penalized or capped merely because another source needs re-verification.
  - **Non-primary / superseded** pending source → warning only (`needs_reverification_non_primary`).
  - **Primary (`source_tier = 1`) material** pending source → explicit **`material_evidence_warning`** (`primary_material_needs_reverification`) surfaced prominently in Admin & dossier header; **no invented numeric cap** beyond Rev. 5.
- **When `verifiedSupportingOrigins === 0`:**
  - Exact **Rev. 5 §5.2 rule** applies: `0` verified supporting origins caps the dimension at **`<= 49 ('low')`**. *(No new rule invented!)*
- **Contradiction / refutation:** If a `needs_reverification` source also carries unresolved `conflict_status = 'unresolved_conflict'` or `stance = 'contradicting'`, existing Rev. 5 conflict rules apply (`−30`, cap `<= 49`, publish-blocked).

### 2.6 Concept Separation Guardrail *(Locked by Rev. 5)*
Four independent axes — **never conflated**:
1. **HTTP Reachability** (`reachabilityStatus`): `403`/`429`/`5xx`/timeout/WAF → `needsManualCheck = true`, **never** broken/refuted; `200` → **never** verified.
2. **Factual Verification** (`factualVerificationStatus`): Human verification of `supports_claim` only.
3. **Effective Licensing** (`effectiveCommercialOk`): Deny-always-wins across parent config & source (`false` excludes from positive scoring with `'license_not_cleared'`).
4. **Evidence Confidence** (`confidenceScore`, `confidenceLevel`, `evidenceState`): Strictly separate from DNA Completeness (`N/6`), zero-safe (no `÷0`, no invented `0`/`50`).

---

## 3. Exact Full 54-Cell `6 × 9` Signal-Scope Matrix *(Unchanged Rev. 5 Baseline)*

**Metadata:** `methodologyVersion = "signal_scope_weights_v1"` · `calibrationStatus = "provisional_uncalibrated"` *(expert-judgment defaults, NOT empirically calibrated; retired key `"mandate_or_spend"` must NOT exist).*

| `signal_scope` | `demand` | `competition` | `profit_potential` | `startup_cost` | `difficulty` | `market_trend` |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **`verified_spend`** | 100 | 30 | 80 | 30 | 45 | 85 |
| **`public_procurement`** | 70 | 45 | 65 | 40 | 70 | 75 |
| **`regulatory_mandate`** | 50 | 25 | 35 | 40 | 75 | 85 |
| **`pricing_benchmark`** | 35 | 85 | 75 | 95 | 35 | 40 |
| **`competition_proxy`** | 30 | 95 | 50 | 35 | 55 | 45 |
| **`pain_signal`** | 65 | 45 | 40 | 20 | 55 | 55 |
| **`execution_or_regulatory_spec`** | 20 | 40 | 40 | 85 | 100 | 35 |
| **`market_size_only`** | 30 | 25 | 35 | 15 | 15 | 60 |
| **`interest_only`** | 20 | 15 | 10 | 5 | 10 | 55 |

`MATRIX-01` asserts **exact deep equality** for all **`54`** cells (not just 6 selected cells!).

---

## 4. Exact Minimal Diff for `DEF-01` (`ALLOWED_DEMAND_PROOF_LEVELS`)

```diff
--- a/tests/confidence.test.ts
+++ b/tests/confidence.test.ts
@@ -173,8 +173,8 @@
 describe("Verified Spend Applicability Guard (VSG-01 to VSG-28)", () => {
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

---

## 5. Exact Non-Duplicated Test-Count Inventory — **`68` Unique `it(...)` Tests**

Every single test appears **once** in **one** group (zero double-counting!):

| Group | IDs | Count | Basis |
| :--- | :--- | :---: | :--- |
| Strict 8-value enum export | `ENUM-01` | **1** | Rev. 5 locked |
| Verified Spend Applicability Guard | `VSG-01` – `VSG-28` *(see §5.1)* | **28** | Rev. 5 + Guard + Refinements 1–3 |
| Structured 3-facet buyer-tag boundaries | `BUY-01` – `BUY-04` *(see §5.2)* | **4** | Refinement 3 *(proposal)* |
| Spend-recency date & policy boundaries | `REC-01` – `REC-03` *(see §5.3)* | **3** | Refinement 2 *(proposal)* |
| Rev. 5 worked examples (clean fixtures, unique URLs) | `EX-01` – `EX-14` *(see §6)* | **14** | Rev. 5 locked |
| Weak Tier-4 averaging (full component + final score checks) | `EDGE-01` | **1** | Rev. 5 locked |
| Non-overlapping Tier 1–4 bands, bounds & invalid inputs | `TIER-01`, `TIER-02` | **2** | Rev. 5 locked |
| Full 54-cell `6×9` provisional matrix | `MATRIX-01` | **1** | Rev. 5 locked |
| Downgrade-only override validation | `OVR-01` | **1** | Rev. 5 locked |
| Evidence-governance & separation tests | `GOV-01` – `GOV-13` *(see §5.4)* | **13** | Rev. 5 reconciled |
| **EXACT TOTAL** | — | **`68`** | `1+28+4+3+14+1+2+1+1+13 = 68` |

### 5.1 All `28` Verified Spend Applicability Guard Tests (`VSG-01` – `VSG-28`)
- **Positive single/region direct matches (`4`):** `VSG-01` (`completed_purchase`, `DZ→DZ`), `VSG-02` (`paid_subscription`, `GB→GB`), `VSG-03` (`issued_invoice`, `DZ→DZ`), `VSG-04` (`realized_revenue`, `MENA→MENA`) → `'verified_private_spend'`, `marketCoverageStatus: 'full_coverage'`.
- **Non-completed / unspent / aggregate (`6`):** `VSG-05` (`budget_allocation`), `VSG-06` (`forecast`), `VSG-07` (`announced_investment`), `VSG-08` (`unspent_grant`), `VSG-09` (`aggregate_payment_volume`), `VSG-10` (`aggregate_gmv`) → `'no_evidence'` *(complete set has no other qualifying proof)* + exact reason code.
- **Buyer-segment applicability (`3`):** `VSG-11` (`missing`), `VSG-12` (`partial_adjacent` — enterprise vs micro-SME), `VSG-13` (`mismatch` — B2C vs B2B) → `'no_evidence'` + reason.
- **Geography applicability (`4`):** `VSG-14` (`missing`), `VSG-15` (`MENA → DZ`), `VSG-16` (`GLB → DZ`), `VSG-17` (`US → DZ`, `EU → GB`) → `'no_evidence'`, `coveredTargetMarkets: []`, `marketCoverageStatus: 'no_coverage'`.
- **Period applicability (`2`):** `VSG-18` (`null` dates → `missing`), `VSG-19` (`2019` vs `2027` → `historical_stale` under injected policy) → `'no_evidence'` + reason.
- **Public-sector, verification & licensing (`3`):** `VSG-20` (`public_procurement` → **`'public_procurement_only'`**, never private spend), `VSG-21` (`unverified` / `partially_verified` → `'no_evidence'`), `VSG-22` (`effectiveCommercialOk: false` → `'no_evidence'`).
- **Complete-set fallback (`2`):** `VSG-23` (valid `regulatory_mandate` + disqualified `aggregate_payment_volume` → **`'obligation_only'`** + reason), `VSG-24` (valid `regulatory_mandate` + valid `pain_signal` + disqualified spend → **`'obligation_and_pain_no_spend'`** + reason). *(Proves `'no_evidence'` is NOT emitted when other valid proof exists!)*
- **Multi-country coverage (`3` — Refined!):**
  - `VSG-25` (**Partial:** `targetMarkets: ["DZ","MA","TN"]`, spend covers `["DZ"]` only) → **`'verified_private_spend'`**, `marketCoverageStatus: 'partial_coverage'`, `coveredTargetMarkets: ['DZ']`, `uncoveredTargetMarkets: ['MA','TN']`, `perMarketDemandProof: { DZ: 'verified_private_spend', MA: 'no_evidence', TN: 'no_evidence' }`, non-null `scopedClaimDisclosure`.
  - `VSG-26` (**Full:** `targetMarkets: ["DZ","MA"]`, `S1` covers `["DZ"]`, `S2` covers `["MA"]`) → **`'verified_private_spend'`**, `marketCoverageStatus: 'full_coverage'`, `coveredTargetMarkets: ['DZ','MA']`, `uncoveredTargetMarkets: []`, `scopedClaimDisclosure: null`.
  - `VSG-28` (**Regional-only on multi-country:** `targetMarkets: ["DZ","MA"]`, spend covers `["MENA"]`) → **`'no_evidence'`**, `marketCoverageStatus: 'no_coverage'`, `coveredTargetMarkets: []`, `uncoveredTargetMarkets: ['DZ','MA']` (`regional_coverage_not_country_specific`).
- **Tampered-label immunity (`1`):** `VSG-27` (extra injected `buyerSegmentApplicability: 'direct_match'` ignored when actual `spendBuyerTags` mismatch and `spendPeriodEnd` is stale) → `'no_evidence'`.

### 5.2 Buyer-Tag Boundary Tests (`BUY-01` – `BUY-04`)
- `BUY-01`: Single shared tag `"b2b"` only (`b2b/enterprise/banking` vs `b2b/micro_sme/bakery`) → **`'mismatch'`** (NOT `direct_match`!).
- `BUY-02`: Missing `model` facet (or empty `size` / `domain`) → **`'missing'`**.
- `BUY-03`: Matching `model` + `size`, missing 1 of 2 required `domain` tags (`["ecommerce"]` vs `["ecommerce","cold_chain"]`) → **`'partial_adjacent'`**.
- `BUY-04`: Disjoint exclusive model (`b2g` vs `b2b`, or `b2c` vs `b2b`) → **`'mismatch'`**.

### 5.3 Spend-Recency Boundary Tests (`REC-01` – `REC-03`)
- `REC-01`: Exact boundary check against injected `policy.maxCurrentAgeMonths` (`age === max` → `current_relevant`; `age > max` → `historical_stale`).
- `REC-02`: In-progress period (`spendPeriodStart <= evaluationDate < spendPeriodEnd`) → `partial_in_progress` (rejected).
- `REC-03`: Inverted date range (`spendPeriodEnd < spendPeriodStart`) → `invalid_date_range` (rejected).

### 5.4 Reconciled Evidence-Governance Tests (`GOV-01` – `GOV-13` — Zero Duplicate Count!)
- `GOV-01`: Inactive source (`isActive: false`) excluded from `R/S/F/I`, independence, conflicts, and `demandProofLevel`.
- `GOV-02`: Non-material source (`isMaterial: false`, `stance: 'contextual'`) excluded from `R/S/F/I` and independence count.
- `GOV-03`: Temporary HTTP errors (`restricted_or_blocked`/`rate_limited`/`temporary_error`) with `claim_verified` remain scored, set `needsManualCheck = true`, and never mark broken/refuted.
- `GOV-04`: `confirmed_broken` / `invalid_url` excluded from positive credit, flags `hasConfirmedBrokenPrimaryMaterial` when Tier 1 + material, leaves `factualVerificationStatus` unchanged.
- `GOV-05` *(Refined!)*: `needs_reverification` excluded from verified counts & `I`:
  - **(a)** Alone (`0` verified origins) → caps at **`<= 49 ('low')`** (existing Rev. 5 rule).
  - **(b)** Alongside **2 valid `claim_verified` origins** → valid origins **NOT penalized or capped**; emits `'reverification_pending'` warning (and `'primary_material_needs_reverification'` if Tier 1 + material).
- `GOV-06`: Duplicate normalized URLs (`?utm_source=x` vs clean URL, distinct from `originGroupKey` syndication) collapse to **1** origin — no double counting.
- `GOV-07`: `effectiveCommercialOk: false` inside `computeDimensionConfidence()` excludes source from positive credit (records `'license_not_cleared'`), keeping other valid cleared origins intact *(so `demandProofLevel` falls back to remaining valid proof, NOT blindly `'no_evidence'`)*.
- `GOV-08`: Checking an old `2021-01-01` source today (`lastVerifiedAt: '2026-12-30'`) still scores stale `F=15`; `ongoing_living_doc` verified `>6 mo` ago scores `F=40` (vs `75` if `<=6 mo`); stale `lastVerifiedAt` on a dated source emits a warning only (**no invented Rev. 5 confidence cap**).
- `GOV-09`: `claim_refuted` material source **combined with** 1 valid `claim_verified` supporting origin → `hasRefutedMaterialClaim = true`, `evidenceState = 'unresolved_contradiction'`, capped `<= 49 ('low')`.
- `GOV-10`: Reachable HTTP `200` (`reachable_2xx`) + `factualVerificationStatus: 'unverified'` → **NOT** verified (`effectiveR = min(20, 0.25*score)`), `I = 0`, capped `<= 49 ('low')`, `demandProofLevel = 'no_evidence'` *(when sole source)*.
- `GOV-11`: `minor_variance` subtracts `10` points without setting `hasUnresolvedMaterialConflict = true`.
- `GOV-12`: `qualitative_estimate` with 2 verified origins capped at `<= 69 ('medium')`; 2 `unverified` origins capped at `<= 49 ('low')`.
- `GOV-13`: `dateDisclosure: 'known_year'` ages conservatively from Jan 1 and discloses `"year_only"`.

*(Note: Full Tier 1–4 bounds/invalid checks live in **`TIER-02`**, NOT duplicated as a `GOV-14` row!)*

---

## 6. All 14 Worked Examples (Exact Rev. 5 Arithmetic + Clean Fixture Rules)

All multi-source fixtures must use **unique `url` values per source**, **separate `makeNonSpendEvidence()` / `makeSpendEvidence()` builders** (eliminating stale Algerian spend metadata from UK/TR/US examples), and `freshnessProfile: 'consumer_pain_trend'` on `EX-05`'s pain report:

| ID | Expected Score / Level / State / Proof | Rev. 5 Arithmetic Verified | Fixture Cleanup Required |
| :-: | :--- | :---: | :--- |
| **EX-01** | `67`, `medium`, `supported`, `obligation_only` | `23.5+12.5+20+10.5 = 66.5 → 67` | Remove DZ spend defaults; pass `targetMarkets: ["GB"]`. |
| **EX-02** | `63`, `medium`, `supported`, `offered_price_only` | `23.5+8.75+20+10.5 = 62.75 → 63` | Remove DZ spend defaults; pass `targetMarkets: ["GB"]`. |
| **EX-03** | `69` *(cap from `72`)*, `medium`, `public_procurement_only` | `23.5+17.5+20+10.5 = 71.5 → 72 → 69` | Clean procurement builder with structured target context. |
| **EX-04** | `88`, `high`, `verified_private_spend` | `22+25+20+21 = 88.0` | Unique URLs for S1 & S2 + explicit target context + policy. |
| **EX-05** | `77`, `high`, `obligation_and_pain_no_spend` | `22+14.375+20+21 = 77.375 → 77` | Unique URLs; S2 uses `freshnessProfile: 'consumer_pain_trend'`. |
| **EX-06** | `69` *(cap from `79`)*, `medium`, `verified_private_spend` | `23.5+25+20+10.5 = 79 → 69` | Clean spend builder + explicit target context + policy. |
| **EX-07** | `59`, `medium`, `obligation_only`, `3` collapsed | `16.25+12.5+20+10.5 = 59.25 → 59` | **4 distinct URLs** sharing `originGroupKey`. |
| **EX-08** | `59` *(cap from `69`)*, `medium`, `2` undated | `18.375+25+5+21 = 69.375 → 69 → 59` | **2 distinct URLs** + explicit target context + policy. |
| **EX-09** | `29`, `low`, `unresolved_contradiction` | `round(59.25)=59 → 59-30 = 29` | **2 distinct URLs**; remove DZ spend defaults (`TR`). |
| **EX-10** | `62`, `medium`, completeness `5/6` (`5` backed) | `(67+52+60+55+78)/5 = 62.4 → 62` | None needed *(Sample exception check stays in `quality.ts` tests)*. |
| **EX-11** | `null`, `none` (`3/6 < 4`) | Refuse overall score & conf | None needed. |
| **EX-12** | `R/S/F=null, I=0, score=null`, `none`, `contradicted_no_support` | Zero-safe guard | **2 distinct URLs**. |
| **EX-13** | `R/S/F=null, I=0, score=null`, `none`, `claim_refuted` | Zero-safe guard | Confirm `claim_refuted` overrides `stance: 'supporting'`. |
| **EX-14** | `R/S/F/I=null, score=null`, `none`, `no_supporting_evidence` | Zero-safe guard | None needed. |

---

## 7. Distinction: Rev. 5 Locked Requirements vs. Newly Proposed Decisions

| Item | Origin | Status |
| :--- | :---: | :---: |
| Strict 8-value `demand_proof_level` enum, `ALLOWED_DEMAND_PROOF_LEVELS` (`DEF-01`) | **Rev. 5** | Locked |
| Exact `54`-cell `6×9` matrix (`provisional_uncalibrated`, `signal_scope_weights_v1`) | **Rev. 5** | Locked |
| Non-overlapping Tier 1–4 bands (`90–98` / `75–89` / `55–74` / `25–54`) + `>5`-pt rationale | **Rev. 5** | Locked |
| Separate Reachability / Factual / Licensing / Confidence; zero-support states; `EX-01..14` | **Rev. 5** | Locked |
| Partial multi-country `verified_private_spend` scoping (`coveredTargetMarkets` + `uncoveredTargetMarkets` + `perMarketDemandProof`) | **New Proposal** | **Awaiting Approval (§8 #1)** |
| Configurable `SpendRecencyPolicy` (no silent `18`-month hardcode) — choose Option A / B / C | **New Proposal** | **Awaiting Approval (§8 #2)** |
| Deterministic 3-facet structured buyer-tag matching (`model`, `size`, `domain`) | **New Proposal** | **Awaiting Approval (§8 #3)** |
| `needs_reverification` warning-only when other verified origins exist (cap `<=49` only when `0` verified) | **New Proposal (Reconciled w/ Rev. 5)** | **Awaiting Approval (§8 #4)** |
| Rounding order (`round(raw)` before subtracting penalties `−10`/`−30`, then clamp) | **New Clarification** | **Awaiting Approval (§8 #5)** |
| `claim_refuted` always overrides `stance: 'supporting'` | **New Clarification** | **Awaiting Approval (§8 #6)** |

---

## 8. Exact Decisions Still Requiring Founder Approval Before Editing `tests/confidence.test.ts`

1. **Multi-country scoping (§2.2):** Approve preserving `'verified_private_spend'` **scoped explicitly to `coveredTargetMarkets`** while disclosing `uncoveredTargetMarkets` and `perMarketDemandProof` (never implying uncovered countries are proven)?
2. **Spend recency policy (§2.3):** Choose the initial `maxCurrentAgeMonths` threshold for `SpendRecencyPolicy`:
   - **Option A (Recommended):** Profile-aligned (matches Rev. 5 §5.2 `Current` ceilings per `freshness_profile`).
   - **Option B:** Uniform `18` months *(explicitly approved, not silently hardcoded)*.
   - **Option C:** Uniform `12` months *(strictest)*.
3. **Structured 3-facet buyer tags (§2.4):** Approve deterministic `model` / `size` / `domain` tag matching (requiring `model` + exact target `size` + 100% required `domain` tags; rejecting single-tag overlaps like `"b2b"` only)?
4. **`needs_reverification` rule (§2.5):** Approve excluding it from verified counts & `I` and emitting a warning (`material_evidence_warning` if Tier 1 + material) **without** penalizing or capping unrelated valid verified origins (keeping Rev. 5's `<=49` cap strictly for `0` verified origins)?
5. **Rounding order (§6 `EX-09`):** Confirm `round(raw)` *before* subtracting `−10` / `−30` penalties, then clamping `[0, 100]` (or `[0, 49]` on conflict).
6. **`claim_refuted` precedence (§6 `EX-13`):** Confirm `claim_refuted` always disqualifies a source from supporting evidence even if `stance = 'supporting'`.
7. **Authorization to update `tests/confidence.test.ts` (Phase 1 finish ONLY):** Confirm greenlight to apply this exact `68`-test specification to `tests/confidence.test.ts` and re-run `npm test` (expected RED — still **without** creating `confidence.ts` or starting Phase 2).

---

*Stopped here. Zero PainHunter project files were modified. Phase 2 remains unauthorized.*
