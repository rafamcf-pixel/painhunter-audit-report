# PainHunter — Phase 1 Final Test Source Verification

> [!IMPORTANT]
> **READ-ONLY VERIFICATION HANDOFF — NO PROJECT FILES MODIFIED**
> - **Source File:** `tests/confidence.test.ts` (unmodified since Phase 1 completion)
> - **Source Byte Size:** `85,629` bytes (`2,209` lines; trailing LF newline: `True`)
> - **Source SHA-256:** `bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`
> - **Source Git Blob SHA:** `648da7f8276720361348babbf58caf245dd40a7f`
> - **`src/lib/scoring/confidence.ts`:** **ABSENT** (`os.path.exists(...) == false`)
> - **Published Report Git Blob SHA:** *Reported externally in the handoff message and GitHub API response (cannot be self-embedded without changing the hash).*
> - **Stop Gate:** Phase 2 remains **unauthorized**. No PainHunter source, SQL, migration, config, database, dossier, or Sample Slot was touched.

---

## 1. Integrity & Machine-Verification Metadata

| Field | Value |
| :--- | :--- |
| Repository | `rafamcf-pixel/Painhunter` *(private, read-only inspected)* |
| HEAD Commit | `9f381a2 Add complete read-only technical audit report` *(no commits or pushes performed)* |
| Source Path | `tests/confidence.test.ts` |
| Source Byte Size | **`85629`** bytes |
| Source Line Count | **`2209`** lines *(ends with LF: `True`)* |
| Source SHA-256 | **`bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`** |
| Source Git Blob SHA | **`648da7f8276720361348babbf58caf245dd40a7f`** |
| `src/lib/scoring/confidence.ts` exists? | **`false`** *(intentionally absent for TDD RED)* |
| Total `it(...)` test cases | **`68`** |
| Unique test IDs | **`68` / `68`** *(zero duplicates)* |
| Round-trip extraction check | **Exact byte-for-byte match verified** *(extracted from `VERBATIM_SOURCE_BEGIN`..`VERBATIM_SOURCE_END` code block reproduces `85629` bytes and SHA-256 `bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`)* |

### Static Guard & Hygiene Checks
| Token / Check | Count | Expected / Notes |
| :--- | :---: | :--- |
| `ALLOWED_DEMAND_PROOF_VALUES` | `0` | Must be `0` (`DEF-01` uses `ALLOWED_DEMAND_PROOF_LEVELS`) |
| `indirect_spend_proxy` | `0` | Must be `0` (strict 8-value enum only) |
| `obligation_and_indirect_spend_proxy` | `0` | Must be `0` (strict 8-value enum only) |
| `no_applicable_spend` | `0` | Must be `0` (strict 8-value enum only) |
| `maxSpendAgeMonths` | `0` | Must be `0` (no hidden uniform 18-mo default) |
| `mandate_or_spend` | `1` | `1` — strictly `assert.equal("mandate_or_spend" in SIGNAL_SCOPE_WEIGHTS_V1, false)` |
| `buyerSegmentApplicability` | `2` | `2` — strictly inside `VSG-27` tamper-resistance test title & cast object |
| `periodApplicability` | `2` | `2` — strictly inside `VSG-27` tamper-resistance test title & cast object |

---

## 2. Confirmation of All 6 Approved Founder Decisions

| # | Approved Founder Decision | Reflected in `tests/confidence.test.ts`? | Covering Test IDs |
| :-: | :--- | :---: | :--- |
| **1** | **Multi-country evidence scoping** (`coveredTargetMarkets`, `uncoveredTargetMarkets`, `perMarketDemandProof`, `scopedClaimDisclosure`; never implies one country proves another) | **Yes** | `VSG-25`, `VSG-26`, `VSG-28`, `VSG-15`, `VSG-16`, `VSG-17` |
| **2** | **Spend recency — Option A** (profile-aligned ceilings `12 / 6 / 18 / 9 / 12 / 24` mo via `SPEND_RECENCY_CEILINGS_V1`; no hidden default; separate from `publishedDate` freshness `F`) | **Yes** | `REC-01`, `REC-02`, `REC-03`, `VSG-18`, `VSG-19`, `EX-08` |
| **3** | **Deterministic 3-facet buyer applicability** (`model`, `size`, `domain` tags; single shared tag like `b2b` insufficient for `direct_match`; caller labels removed from contract) | **Yes** | `BUY-01`, `BUY-02`, `BUY-03`, `BUY-04`, `VSG-11`, `VSG-12`, `VSG-13`, `VSG-27` |
| **4** | **`needs_reverification` handling** (excluded from verified counts & `I`; warns with `material_evidence_warning` for Tier 1 material; never penalizes unrelated valid verified origins; `<= 49` cap only when `0` verified) | **Yes** | `GOV-05` |
| **5** | **Rounding order** (round raw score first, apply `-10`/`-30` penalty second, then clamp) | **Yes** | `EX-09`, `GOV-11` |
| **6** | **`claim_refuted` precedence** (always disqualifies a source from supporting evidence even if `stance` is labelled `supporting`) | **Yes** | `EX-13`, `GOV-09` |

---

## 3. Repository Evidence (No Additional Phase 1 Modifications)

### `git status --short` (`rafamcf-pixel/Painhunter`, `HEAD`: `9f381a2 Add complete read-only technical audit report`)
```text
 M README.md
?? .env.example
?? next-env.d.ts
?? next.config.ts
?? package-lock.json
?? package.json
?? postcss.config.mjs
?? src/
?? supabase/
?? tests/
?? tsconfig.json
```

### Most Recently Modified Files (excluding `node_modules`, `.next`, `.git`)
| Last Modified (UTC) | Path | Bytes |
| :--- | :--- | ---: |
| `2027-01-01 01:24:12 UTC` | `tests/confidence.test.ts` | `85,629` |
| `2026-12-31 20:26:24 UTC` | `PAINHUNTER_READ_ONLY_AUDIT_FULL.md` | `39,554` |
| `2026-12-31 19:21:19 UTC` | `tsconfig.tsbuildinfo` | `177,335` |
| `2026-12-31 19:21:01 UTC` | `src/app/admin/layout.tsx` | `4,081` |
| `2026-12-31 19:21:01 UTC` | `src/app/analyze/page.tsx` | `4,417` |
| `2026-12-31 19:21:00 UTC` | `src/components/methodology-dna-demo.tsx` | `6,292` |

- **Confirmation:** Only `tests/confidence.test.ts` was updated during Phase 1 completion. No other file in `rafamcf-pixel/Painhunter` was created, modified, deleted, staged, committed, or pushed. `src/lib/scoring/confidence.ts` remains **absent**.

---

## 4. Machine-Verified Inventory of All 68 Unique Test Cases

| Group | Count | IDs |
| :--- | :---: | :--- |
| `ENUM` | `1` | `ENUM-01` |
| `VSG` | `28` | `VSG-01` – `VSG-28` *(all 28 present; `VSG-28` precedes `VSG-27` in file order)* |
| `BUY` | `4` | `BUY-01`, `BUY-02`, `BUY-03`, `BUY-04` |
| `REC` | `3` | `REC-01`, `REC-02`, `REC-03` |
| `EX` | `14` | `EX-01` – `EX-14` |
| `EDGE/TIER/MATRIX/OVR` | `5` | `EDGE-01`, `TIER-01`, `TIER-02`, `MATRIX-01`, `OVR-01` |
| `GOV` | `13` | `GOV-01` – `GOV-13` |
| **TOTAL** | **`68`** | **`68` unique IDs** |

| # | Test ID | Line | Description |
| :-: | :--- | :---: | :--- |
| 1 | `ENUM-01` | `L395` | exports strictly the 8 approved Rev. 5 demand_proof_level values only |
| 2 | `VSG-01` | `L409` | completed B2B purchase with direct buyer, direct country (DZ->DZ), current period -> verified_private_spend |
| 3 | `VSG-02` | `L428` | paid subscriptions with direct buyer, direct country (GB->GB), current period -> verified_private_spend |
| 4 | `VSG-03` | `L451` | issued invoices with direct buyer, exact target country (DZ->DZ), current period -> verified_private_spend |
| 5 | `VSG-04` | `L468` | realized revenue for a MENA-wide opportunity backed by MENA-wide revenue -> verified_private_spend |
| 6 | `VSG-05` | `L491` | unspent budget_allocation -> no_evidence with unspent_budget_allocation |
| 7 | `VSG-06` | `L502` | market forecast with future ISO dates -> no_evidence with forecast_not_realized_spend and future_forecast_period |
| 8 | `VSG-07` | `L520` | announced_investment / MoU / pledge -> no_evidence |
| 9 | `VSG-08` | `L536` | unspent_grant / donor commitment -> no_evidence |
| 10 | `VSG-09` | `L552` | aggregate_payment_volume (e.g., 391B DZD national online payments) -> no_evidence |
| 11 | `VSG-10` | `L571` | aggregate_gmv (sector/marketplace GMV) -> no_evidence |
| 12 | `VSG-11` | `L588` | missing buyer segment / missing structured buyer tags -> no_evidence with missing_buyer_segment |
| 13 | `VSG-12` | `L604` | partial_adjacent buyer segment (enterprise cited for micro_sme) -> no_evidence |
| 14 | `VSG-13` | `L633` | mismatched buyer segment (B2C retail consumer cited for B2B clinic SaaS) -> no_evidence |
| 15 | `VSG-14` | `L661` | missing spend geography -> no_evidence with missing_geography |
| 16 | `VSG-15` | `L673` | MENA regional spend MUST NOT qualify for DZ-specific opportunity |
| 17 | `VSG-16` | `L687` | GLB global spend MUST NOT qualify for DZ-specific opportunity |
| 18 | `VSG-17` | `L701` | mismatched country/region spend (US for DZ, EU for GB) -> no_evidence |
| 19 | `VSG-18` | `L722` | missing ISO spend period dates -> no_evidence with missing_period |
| 20 | `VSG-19` | `L738` | historical_stale spend period (FY 2019 in 2027) -> no_evidence under injected policy |
| 21 | `VSG-20` | `L756` | public_procurement stays public_procurement_only and never converts to verified_private_spend |
| 22 | `VSG-21` | `L771` | unverified or partially_verified spend source cannot grant verified_private_spend |
| 23 | `VSG-22` | `L788` | spend source with uncleared effective license (effectiveCommercialOk=false) is disqualified |
| 24 | `VSG-23` | `L804` | valid regulatory_mandate + disqualified aggregate_payment_volume -> obligation_only |
| 25 | `VSG-24` | `L829` | valid regulatory_mandate + valid pain_signal + disqualified spend -> obligation_and_pain_no_spend |
| 26 | `VSG-25` | `L864` | partial multi-country coverage (DZ/MA/TN, spend covers DZ only) -> scoped verified_private_spend with disclosure |
| 27 | `VSG-26` | `L896` | full multi-country coverage (DZ/MA covered by distinct sources) -> full_coverage with null disclosure |
| 28 | `VSG-28` | `L927` | regional-only spend (MENA) on multi-country target (DZ/MA) -> no_evidence and no_coverage |
| 29 | `VSG-27` | `L955` | ignores injected caller-supplied buyerSegmentApplicability/periodApplicability when real tags mismatch and period is stale |
| 30 | `BUY-01` | `L995` | single shared tag 'b2b' only (enterprise banking vs micro_sme bakery) -> mismatch |
| 31 | `BUY-02` | `L1004` | missing model, size, or domain facet -> missing |
| 32 | `BUY-03` | `L1032` | matching model and size, missing 1 of 2 required domain tags -> partial_adjacent |
| 33 | `BUY-04` | `L1049` | disjoint exclusive model (b2g vs b2b, b2c vs b2b) -> mismatch |
| 34 | `REC-01` | `L1074` | enforces exact Option A profile-aligned ceilings (12/6/18/9/12/24 mo, NO hidden default) at age===max vs age>max |
| 35 | `REC-02` | `L1132` | in-progress spend period (start <= evaluationDate < end) -> partial_in_progress |
| 36 | `REC-03` | `L1143` | inverted ISO date range (end < start) -> invalid_date_range |
| 37 | `EX-01` | `L1159` | law / regulatory_mandate only -> 67/100 (medium), obligation_only |
| 38 | `EX-02` | `L1188` | competitor price page only -> 63/100 (medium) on demand, offered_price_only |
| 39 | `EX-03` | `L1217` | single public_procurement award -> capped 69/100 (medium), public_procurement_only |
| 40 | `EX-04` | `L1238` | 2 independent verified customer spend origins -> 88/100 (high), verified_private_spend |
| 41 | `EX-05` | `L1269` | law + independent pain report (no spend) -> 77/100 (high), obligation_and_pain_no_spend |
| 42 | `EX-06` | `L1308` | one-source verified_spend -> single-origin cap 69/100 (medium) |
| 43 | `EX-07` | `L1330` | syndicated echo (4 distinct URLs, 1 regulatory origin) -> 59/100 (medium), 3 syndications collapsed |
| 44 | `EX-08` | `L1370` | 2 independent undated verified_spend sources -> capped 59/100 (medium), all-undated disclosed (separate from spendPeriodEnd) |
| 45 | `EX-09` | `L1412` | contradictory law sources with support -> round(59.25)=59 then -30 = 29/100 (low), unresolved_contradiction |
| 46 | `EX-10` | `L1455` | preliminary 5/6 opportunity keeps Evidence Confidence (62) separate from DNA Completeness (5/6) |
| 47 | `EX-11` | `L1473` | insufficient data (3/6 scored) returns null overall confidence and 'none' |
| 48 | `EX-12` | `L1489` | contradicted with zero supporting origins -> R/S/F null, I=0, score null, contradicted_no_support (no divide-by-zero) |
| 49 | `EX-13` | `L1525` | claim_refuted overrides stance='supporting' -> R/S/F null, I=0, score null, claim_refuted |
| 50 | `EX-14` | `L1550` | scored dimension with zero active material sources -> R/S/F/I null, score null, no_supporting_evidence |
| 51 | `EDGE-01` | `L1572` | averages weak Tier 4 source with Tier 1 source (asserts R, S, F, I, final score & level) |
| 52 | `TIER-01` | `L1611` | exposes strictly non-overlapping Tier 1–4 reliability bands and midpoints |
| 53 | `TIER-02` | `L1618` | enforces exact min/max boundaries, rejects invalid numbers/nulls, and requires >=15-char rationale on >5pt deviation above or below midpoint |
| 54 | `MATRIX-01` | `L1650` | validates all 54 cells of SIGNAL_SCOPE_WEIGHTS_V1, provisional_uncalibrated metadata, and retired legacy scope absence |
| 55 | `OVR-01` | `L1658` | allows downgrade-only evaluation override with mandatory reason and rejects blank reason or upgrades |
| 56 | `GOV-01` | `L1708` | inactive source (isActive=false) is excluded from R/S/F/I, independence, conflicts, and demandProofLevel |
| 57 | `GOV-02` | `L1733` | non-material source (isMaterial=false, stance='contextual') is excluded from R/S/F/I and independence count |
| 58 | `GOV-03` | `L1766` | temporary HTTP errors (403/429/5xx/timeout) with claim_verified stay scored, set needsManualCheck=true, never mark broken/refuted |
| 59 | `GOV-04` | `L1790` | confirmed_broken or invalid_url excluded from positive credit, flags Tier 1 primary broken, keeps factualVerificationStatus unchanged |
| 60 | `GOV-05` | `L1816` | needs_reverification excluded from verified counts & I; caps <=49 alone, warns without penalizing unrelated valid verified origins |
| 61 | `GOV-06` | `L1920` | duplicate normalized URLs (?utm_source=x vs clean URL) collapse to 1 origin without double counting |
| 62 | `GOV-07` | `L1947` | effectiveCommercialOk=false excludes source in computeDimensionConfidence while keeping other legally cleared proof intact |
| 63 | `GOV-08` | `L1973` | lastVerifiedAt today does NOT reset publishedDate age (2021 -> F=15); ongoing_living_doc 75 vs 40; stale lastVerifiedAt warns without cap |
| 64 | `GOV-09` | `L2048` | claim_refuted combined with 1 valid claim_verified support -> hasRefutedMaterialClaim=true, unresolved_contradiction, <=49 ('low') |
| 65 | `GOV-10` | `L2079` | reachable HTTP 200 with factualVerificationStatus='unverified' -> NOT verified (effectiveR=min(20,0.25*score)), I=0, <=49 ('low'), no_evidence |
| 66 | `GOV-11` | `L2103` | minor_variance subtracts 10 points after rounding without setting hasUnresolvedMaterialConflict=true |
| 67 | `GOV-12` | `L2138` | qualitative_estimate with 2 verified origins capped at <=69 ('medium'); 2 unverified origins capped at <=49 ('low') |
| 68 | `GOV-13` | `L2168` | dateDisclosure='known_year' ages conservatively from Jan 1 and discloses 'year_only' |

---

## 5. Complete Verbatim Source of `tests/confidence.test.ts`

To verify byte-for-byte integrity programmatically, extract the exact bytes between the newline after ```` ```typescript ```` and the closing ```` ``` ```` line inside the `VERBATIM_SOURCE_BEGIN` / `VERBATIM_SOURCE_END` markers. Expected output: **`85629` bytes**, SHA-256 **`bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`**.

<!-- VERBATIM_SOURCE_BEGIN -->
```typescript
import assert from "node:assert/strict";
import { describe, it } from "node:test";
import {
  ALLOWED_DEMAND_PROOF_LEVELS,
  SIGNAL_SCOPE_MATRIX_META,
  SIGNAL_SCOPE_WEIGHTS_V1,
  SOURCE_TIER_BANDS,
  SPEND_RECENCY_CEILINGS_V1,
  computeDimensionConfidence,
  computeEvaluationConfidence,
  evaluateBuyerSegmentApplicability,
  evaluateDemandProofLevel,
  evaluateSpendPeriodApplicability,
  validateTierReliability,
} from "../src/lib/scoring/confidence";

// ---------------------------------------------------------------------------
// Phase 1 TDD Specification — Approved 68-Test Baseline
// Baseline: Rev. 5 + Mandatory Verified Spend Applicability Guard
//           + 6 Binding Founder Decisions
//
// EXPECTED STATE: RED until Phase 3 implements `src/lib/scoring/confidence.ts`.
// No dummy implementations, fallback values, hidden defaults, or invented
// demand_proof_level enum strings are permitted.
// ---------------------------------------------------------------------------

type DemandProofLevel =
  | "verified_private_spend"
  | "public_procurement_only"
  | "obligation_and_pain_no_spend"
  | "obligation_only"
  | "pain_signal_only"
  | "offered_price_only"
  | "interest_or_macro_only"
  | "no_evidence";

type SignalScope =
  | "verified_spend"
  | "public_procurement"
  | "regulatory_mandate"
  | "pricing_benchmark"
  | "competition_proxy"
  | "pain_signal"
  | "execution_or_regulatory_spec"
  | "market_size_only"
  | "interest_only";

type SpendKind =
  | "completed_purchase"
  | "paid_subscription"
  | "issued_invoice"
  | "realized_revenue"
  | "budget_allocation"
  | "forecast"
  | "announced_investment"
  | "unspent_grant"
  | "aggregate_payment_volume"
  | "aggregate_gmv";

type FreshnessProfile =
  | "statute_or_mandate"
  | "official_pricing"
  | "macro_economic"
  | "competition_landscape"
  | "consumer_pain_trend"
  | "academic_research";

type DateDisclosure =
  | "known_exact"
  | "known_month"
  | "known_year"
  | "missing_undated"
  | "ongoing_living_doc";

type SourceRelationship =
  | "original_primary"
  | "independent_secondary"
  | "republication_syndication"
  | "citing_same_origin"
  | "derived_summary";

type FactualVerificationStatus =
  | "unverified"
  | "partially_verified"
  | "claim_verified"
  | "claim_refuted"
  | "needs_reverification";

type ReachabilityStatus =
  | "unchecked"
  | "reachable_2xx"
  | "redirected_2xx"
  | "restricted_or_blocked"
  | "rate_limited"
  | "temporary_error"
  | "not_found_404_410"
  | "confirmed_broken"
  | "invalid_url";

interface BuyerTags {
  model: string[];
  size: string[];
  domain: string[];
}

interface TargetContext {
  targetCustomer: string;
  targetBuyerTags: BuyerTags;
  targetMarkets: string[];
  evaluationDate: Date;
}

interface SpendRecencyPolicy {
  ceilingsByProfile: Record<FreshnessProfile, number>;
  thresholdStatus: "approved" | "provisional_unapproved";
}

interface EvidenceLinkInput {
  id: string;
  url: string;
  publisherDomain: string;
  originGroupKey: string | null;
  sourceRelationship: SourceRelationship;
  sourceTier: 1 | 2 | 3 | 4;
  reliabilityScore: number;
  signalScope: SignalScope;
  freshnessProfile: FreshnessProfile;
  publishedDate: string | null;
  dateDisclosure: DateDisclosure;
  lastVerifiedAt: string | null;
  factualVerificationStatus: FactualVerificationStatus;
  reachabilityStatus: ReachabilityStatus;
  effectiveCommercialOk: boolean;
  isActive: boolean;
  isMaterial: boolean;
  stance: "supporting" | "contradicting" | "contextual" | "inconclusive";
  conflictStatus: "none" | "minor_variance" | "unresolved_conflict";
  // Structured spend/procurement metadata (NO preassigned applicability labels!)
  spendKind?: SpendKind | null;
  spendBuyerSegment?: string | null;
  spendBuyerTags?: BuyerTags | null;
  spendAmountDisplay?: string | null;
  spendGeography?: string[];
  spendPeriodStart?: string | null;
  spendPeriodEnd?: string | null;
}

const REFERENCE_DATE = new Date("2027-01-01T00:00:00Z");

const STRICT_EIGHT_DEMAND_PROOF_VALUES: readonly DemandProofLevel[] = [
  "verified_private_spend",
  "public_procurement_only",
  "obligation_and_pain_no_spend",
  "obligation_only",
  "pain_signal_only",
  "offered_price_only",
  "interest_or_macro_only",
  "no_evidence",
];

// Founder Decision #2 — Option A profile-aligned spend-period recency ceilings
// (separate from publication-date freshness F; NO hidden defaults).
const APPROVED_SPEND_RECENCY_POLICY: SpendRecencyPolicy = {
  ceilingsByProfile: {
    statute_or_mandate: 12,
    official_pricing: 6,
    macro_economic: 18,
    competition_landscape: 9,
    consumer_pain_trend: 12,
    academic_research: 24,
  },
  thresholdStatus: "approved",
};

const EXPECTED_REV5_MATRIX_54: Record<
  SignalScope,
  Record<
    | "demand"
    | "competition"
    | "profit_potential"
    | "startup_cost"
    | "difficulty"
    | "market_trend",
    number
  >
> = {
  verified_spend: {
    demand: 100,
    competition: 30,
    profit_potential: 80,
    startup_cost: 30,
    difficulty: 45,
    market_trend: 85,
  },
  public_procurement: {
    demand: 70,
    competition: 45,
    profit_potential: 65,
    startup_cost: 40,
    difficulty: 70,
    market_trend: 75,
  },
  regulatory_mandate: {
    demand: 50,
    competition: 25,
    profit_potential: 35,
    startup_cost: 40,
    difficulty: 75,
    market_trend: 85,
  },
  pricing_benchmark: {
    demand: 35,
    competition: 85,
    profit_potential: 75,
    startup_cost: 95,
    difficulty: 35,
    market_trend: 40,
  },
  competition_proxy: {
    demand: 30,
    competition: 95,
    profit_potential: 50,
    startup_cost: 35,
    difficulty: 55,
    market_trend: 45,
  },
  pain_signal: {
    demand: 65,
    competition: 45,
    profit_potential: 40,
    startup_cost: 20,
    difficulty: 55,
    market_trend: 55,
  },
  execution_or_regulatory_spec: {
    demand: 20,
    competition: 40,
    profit_potential: 40,
    startup_cost: 85,
    difficulty: 100,
    market_trend: 35,
  },
  market_size_only: {
    demand: 30,
    competition: 25,
    profit_potential: 35,
    startup_cost: 15,
    difficulty: 15,
    market_trend: 60,
  },
  interest_only: {
    demand: 20,
    competition: 15,
    profit_potential: 10,
    startup_cost: 5,
    difficulty: 10,
    market_trend: 55,
  },
};

function makeTargetContext(overrides: Partial<TargetContext> = {}): TargetContext {
  return {
    targetCustomer: "Algerian e-commerce SMEs",
    targetBuyerTags: {
      model: ["b2b"],
      size: ["sme"],
      domain: ["ecommerce"],
    },
    targetMarkets: ["DZ"],
    evaluationDate: REFERENCE_DATE,
    ...overrides,
  };
}

function makeNonSpendEvidence(
  overrides: Partial<EvidenceLinkInput> = {},
): EvidenceLinkInput {
  const id = overrides.id ?? "ns-1";
  const domain = overrides.publisherDomain ?? `${id}.example.org`;
  return {
    id,
    url: overrides.url ?? `https://${domain}/evidence/${id}`,
    publisherDomain: domain,
    originGroupKey: `origin-${id}`,
    sourceRelationship: "original_primary",
    sourceTier: 1,
    reliabilityScore: 94,
    signalScope: "regulatory_mandate",
    freshnessProfile: "statute_or_mandate",
    publishedDate: "2026-10-01",
    dateDisclosure: "known_exact",
    lastVerifiedAt: "2026-12-20T00:00:00Z",
    factualVerificationStatus: "claim_verified",
    reachabilityStatus: "reachable_2xx",
    effectiveCommercialOk: true,
    isActive: true,
    isMaterial: true,
    stance: "supporting",
    conflictStatus: "none",
    spendKind: null,
    spendBuyerSegment: null,
    spendBuyerTags: null,
    spendAmountDisplay: null,
    spendGeography: [],
    spendPeriodStart: null,
    spendPeriodEnd: null,
    ...overrides,
  };
}

function makeSpendEvidence(
  overrides: Partial<EvidenceLinkInput> = {},
): EvidenceLinkInput {
  const id = overrides.id ?? "sp-1";
  const domain = overrides.publisherDomain ?? `${id}.example.org`;
  return {
    id,
    url: overrides.url ?? `https://${domain}/spend/${id}`,
    publisherDomain: domain,
    originGroupKey: `origin-${id}`,
    sourceRelationship: "original_primary",
    sourceTier: 1,
    reliabilityScore: 94,
    signalScope: "verified_spend",
    freshnessProfile: "macro_economic",
    publishedDate: "2026-10-01",
    dateDisclosure: "known_exact",
    lastVerifiedAt: "2026-12-20T00:00:00Z",
    factualVerificationStatus: "claim_verified",
    reachabilityStatus: "reachable_2xx",
    effectiveCommercialOk: true,
    isActive: true,
    isMaterial: true,
    stance: "supporting",
    conflictStatus: "none",
    spendKind: "completed_purchase",
    spendBuyerSegment: "Algerian e-commerce SMEs",
    spendBuyerTags: {
      model: ["b2b"],
      size: ["sme"],
      domain: ["ecommerce"],
    },
    spendAmountDisplay: "120,000 USD",
    spendGeography: ["DZ"],
    spendPeriodStart: "2026-07-01",
    spendPeriodEnd: "2026-09-30",
    ...overrides,
  };
}

function makeProcurementEvidence(
  overrides: Partial<EvidenceLinkInput> = {},
): EvidenceLinkInput {
  const id = overrides.id ?? "pr-1";
  const domain = overrides.publisherDomain ?? `${id}.gov.example`;
  return {
    id,
    url: overrides.url ?? `https://${domain}/tender/${id}`,
    publisherDomain: domain,
    originGroupKey: `origin-${id}`,
    sourceRelationship: "original_primary",
    sourceTier: 1,
    reliabilityScore: 94,
    signalScope: "public_procurement",
    freshnessProfile: "statute_or_mandate",
    publishedDate: "2026-10-01",
    dateDisclosure: "known_exact",
    lastVerifiedAt: "2026-12-20T00:00:00Z",
    factualVerificationStatus: "claim_verified",
    reachabilityStatus: "reachable_2xx",
    effectiveCommercialOk: true,
    isActive: true,
    isMaterial: true,
    stance: "supporting",
    conflictStatus: "none",
    spendKind: "completed_purchase",
    spendBuyerSegment: "Ministry of Health",
    spendBuyerTags: {
      model: ["b2g"],
      size: ["public_agency"],
      domain: ["healthcare"],
    },
    spendAmountDisplay: "1.2M USD award",
    spendGeography: ["DZ"],
    spendPeriodStart: "2026-07-01",
    spendPeriodEnd: "2026-09-30",
    ...overrides,
  };
}

// ===========================================================================
// 1. Strict 8-Value Enum Export (ENUM-01) — 1 test
// ===========================================================================
describe("Strict 8-Value demand_proof_level Enum (ENUM-01)", () => {
  it("ENUM-01: exports strictly the 8 approved Rev. 5 demand_proof_level values only", () => {
    assert.deepEqual(
      [...ALLOWED_DEMAND_PROOF_LEVELS].sort(),
      [...STRICT_EIGHT_DEMAND_PROOF_VALUES].sort(),
    );
    assert.equal(ALLOWED_DEMAND_PROOF_LEVELS.length, 8);
  });
});

// ===========================================================================
// 2. Verified Spend Applicability Guard (VSG-01..VSG-28) — 28 tests
// ===========================================================================
describe("Verified Spend Applicability Guard (VSG-01 to VSG-28)", () => {
  // --- Positive Single/Region Direct Matches (VSG-01..04) ---
  it("VSG-01: completed B2B purchase with direct buyer, direct country (DZ->DZ), current period -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          spendKind: "completed_purchase",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.equal(res.marketCoverageStatus, "full_coverage");
    assert.deepEqual(res.coveredTargetMarkets, ["DZ"]);
    assert.deepEqual(res.uncoveredTargetMarkets, []);
    assert.equal(res.scopedClaimDisclosure, null);
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-02: paid subscriptions with direct buyer, direct country (GB->GB), current period -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetCustomer: "UK accounting SMEs",
        targetBuyerTags: { model: ["b2b"], size: ["sme"], domain: ["accounting"] },
        targetMarkets: ["GB"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-02",
          spendKind: "paid_subscription",
          spendBuyerSegment: "UK accounting SMEs",
          spendBuyerTags: { model: ["b2b"], size: ["sme"], domain: ["accounting"] },
          spendGeography: ["GB"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.equal(res.marketCoverageStatus, "full_coverage");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-03: issued invoices with direct buyer, exact target country (DZ->DZ), current period -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-03",
          spendKind: "issued_invoice",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.equal(res.marketCoverageStatus, "full_coverage");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-04: realized revenue for a MENA-wide opportunity backed by MENA-wide revenue -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetCustomer: "MENA e-commerce SMEs",
        targetMarkets: ["MENA"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-04",
          spendKind: "realized_revenue",
          spendBuyerSegment: "MENA e-commerce SMEs",
          spendGeography: ["MENA"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.equal(res.marketCoverageStatus, "full_coverage");
    assert.deepEqual(res.coveredTargetMarkets, ["MENA"]);
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  // --- Non-Completed / Unspent / Aggregate Rejections (VSG-05..10) ---
  it("VSG-05: unspent budget_allocation -> no_evidence with unspent_budget_allocation", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext(),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [makeSpendEvidence({ id: "vsg-05", spendKind: "budget_allocation" })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.equal(res.disqualifiedSpendSourceCount, 1);
    assert.ok(res.applicabilityFailedReasons.includes("unspent_budget_allocation"));
  });

  it("VSG-06: market forecast with future ISO dates -> no_evidence with forecast_not_realized_spend and future_forecast_period", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext(),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-06",
          spendKind: "forecast",
          spendPeriodStart: "2027-02-01",
          spendPeriodEnd: "2027-12-31",
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("forecast_not_realized_spend"));
    assert.ok(res.applicabilityFailedReasons.includes("future_forecast_period"));
  });

  it("VSG-07: announced_investment / MoU / pledge -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["SA"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-07",
          spendKind: "announced_investment",
          spendGeography: ["SA"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("announced_investment_not_realized"));
  });

  it("VSG-08: unspent_grant / donor commitment -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["TN"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-08",
          spendKind: "unspent_grant",
          spendGeography: ["TN"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("unspent_grant_allocation"));
  });

  it("VSG-09: aggregate_payment_volume (e.g., 391B DZD national online payments) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-09",
          spendKind: "aggregate_payment_volume",
          spendAmountDisplay: "391B DZD",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(
      res.applicabilityFailedReasons.includes("aggregate_payment_volume_not_product_wtp"),
    );
  });

  it("VSG-10: aggregate_gmv (sector/marketplace GMV) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["EG"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-10",
          spendKind: "aggregate_gmv",
          spendGeography: ["EG"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("aggregate_gmv_not_product_wtp"));
  });

  // --- Buyer-Segment Applicability Rejections (VSG-11..13) ---
  it("VSG-11: missing buyer segment / missing structured buyer tags -> no_evidence with missing_buyer_segment", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext(),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-11",
          spendBuyerSegment: null,
          spendBuyerTags: null,
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("missing_buyer_segment"));
  });

  it("VSG-12: partial_adjacent buyer segment (enterprise cited for micro_sme) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetCustomer: "Algerian micro-SME e-commerce stores",
        targetBuyerTags: {
          model: ["b2b"],
          size: ["micro_sme"],
          domain: ["ecommerce"],
        },
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-12",
          spendBuyerSegment: "Large enterprises in e-commerce",
          spendBuyerTags: {
            model: ["b2b"],
            size: ["enterprise"],
            domain: ["ecommerce"],
          },
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(
      res.applicabilityFailedReasons.includes("adjacent_buyer_segment_not_direct"),
    );
  });

  it("VSG-13: mismatched buyer segment (B2C retail consumer cited for B2B clinic SaaS) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetCustomer: "Private dental clinics",
        targetBuyerTags: {
          model: ["b2b"],
          size: ["sme"],
          domain: ["clinic"],
        },
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-13",
          spendBuyerSegment: "Retail consumers",
          spendBuyerTags: {
            model: ["b2c"],
            size: ["consumer"],
            domain: ["retail"],
          },
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("buyer_segment_mismatch"));
  });

  // --- Geography Applicability Rejections (VSG-14..17) ---
  it("VSG-14: missing spend geography -> no_evidence with missing_geography", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [makeSpendEvidence({ id: "vsg-14", spendGeography: [] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.equal(res.marketCoverageStatus, "no_coverage");
    assert.deepEqual(res.coveredTargetMarkets, []);
    assert.ok(res.applicabilityFailedReasons.includes("missing_geography"));
  });

  it("VSG-15: MENA regional spend MUST NOT qualify for DZ-specific opportunity", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [makeSpendEvidence({ id: "vsg-15", spendGeography: ["MENA"] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.equal(res.marketCoverageStatus, "no_coverage");
    assert.deepEqual(res.coveredTargetMarkets, []);
    assert.ok(
      res.applicabilityFailedReasons.includes("regional_coverage_not_country_specific"),
    );
  });

  it("VSG-16: GLB global spend MUST NOT qualify for DZ-specific opportunity", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [makeSpendEvidence({ id: "vsg-16", spendGeography: ["GLB"] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.equal(res.marketCoverageStatus, "no_coverage");
    assert.deepEqual(res.coveredTargetMarkets, []);
    assert.ok(
      res.applicabilityFailedReasons.includes("global_coverage_not_country_specific"),
    );
  });

  it("VSG-17: mismatched country/region spend (US for DZ, EU for GB) -> no_evidence", () => {
    const usForDz = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [makeSpendEvidence({ id: "vsg-17a", spendGeography: ["US"] })],
    });
    assert.equal(usForDz.demandProofLevel, "no_evidence");
    assert.equal(usForDz.marketCoverageStatus, "no_coverage");
    assert.ok(usForDz.applicabilityFailedReasons.includes("geography_mismatch"));

    const euForGb = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["GB"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [makeSpendEvidence({ id: "vsg-17b", spendGeography: ["EU"] })],
    });
    assert.equal(euForGb.demandProofLevel, "no_evidence");
    assert.equal(euForGb.marketCoverageStatus, "no_coverage");
    assert.ok(euForGb.applicabilityFailedReasons.includes("geography_mismatch"));
  });

  // --- Period Applicability Rejections (VSG-18..19) ---
  it("VSG-18: missing ISO spend period dates -> no_evidence with missing_period", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext(),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-18",
          spendPeriodStart: null,
          spendPeriodEnd: null,
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("missing_period"));
  });

  it("VSG-19: historical_stale spend period (FY 2019 in 2027) -> no_evidence under injected policy", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext(),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-19",
          freshnessProfile: "macro_economic",
          spendPeriodStart: "2019-01-01",
          spendPeriodEnd: "2019-12-31",
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("stale_evaluation_period"));
  });

  // --- Public-Sector Isolation, Verification & Licensing (VSG-20..22) ---
  it("VSG-20: public_procurement stays public_procurement_only and never converts to verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeProcurementEvidence({
          id: "vsg-20",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "public_procurement_only");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-21: unverified or partially_verified spend source cannot grant verified_private_spend", () => {
    for (const status of ["unverified", "partially_verified"] as const) {
      const res = evaluateDemandProofLevel({
        targetContext: makeTargetContext(),
        spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
        sources: [
          makeSpendEvidence({
            id: `vsg-21-${status}`,
            factualVerificationStatus: status,
          }),
        ],
      });
      assert.equal(res.demandProofLevel, "no_evidence");
      assert.ok(res.applicabilityFailedReasons.includes("source_not_claim_verified"));
    }
  });

  it("VSG-22: spend source with uncleared effective license (effectiveCommercialOk=false) is disqualified", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext(),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-22",
          effectiveCommercialOk: false,
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("license_not_cleared"));
  });

  // --- Complete-Set Fallback Proof-Level Tests (VSG-23..24) ---
  it("VSG-23: valid regulatory_mandate + disqualified aggregate_payment_volume -> obligation_only", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "vsg-23-law",
          publisherDomain: "journal-officiel.dz",
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
        }),
        makeSpendEvidence({
          id: "vsg-23-agg",
          publisherDomain: "bank-stats.dz",
          spendKind: "aggregate_payment_volume",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "obligation_only");
    assert.ok(
      res.applicabilityFailedReasons.includes("aggregate_payment_volume_not_product_wtp"),
    );
  });

  it("VSG-24: valid regulatory_mandate + valid pain_signal + disqualified spend -> obligation_and_pain_no_spend", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "vsg-24-law",
          publisherDomain: "journal-officiel.dz",
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
        }),
        makeNonSpendEvidence({
          id: "vsg-24-pain",
          publisherDomain: "merchant-association.dz",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
          signalScope: "pain_signal",
          freshnessProfile: "consumer_pain_trend",
          spendGeography: ["DZ"],
        }),
        makeSpendEvidence({
          id: "vsg-24-bad-spend",
          publisherDomain: "news-summary.dz",
          spendKind: "completed_purchase",
          spendBuyerSegment: null,
          spendBuyerTags: null,
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "obligation_and_pain_no_spend");
    assert.ok(res.applicabilityFailedReasons.includes("missing_buyer_segment"));
  });

  // --- Multi-Country Coverage Tests (VSG-25, VSG-26, VSG-28 — Decision #1) ---
  it("VSG-25: partial multi-country coverage (DZ/MA/TN, spend covers DZ only) -> scoped verified_private_spend with disclosure", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetMarkets: ["DZ", "MA", "TN"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-25-dz",
          publisherDomain: "issuer-dz.example",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.equal(res.marketCoverageStatus, "partial_coverage");
    assert.deepEqual(res.coveredTargetMarkets, ["DZ"]);
    assert.deepEqual(res.uncoveredTargetMarkets, ["MA", "TN"]);
    assert.deepEqual(res.perMarketDemandProof, {
      DZ: "verified_private_spend",
      MA: "no_evidence",
      TN: "no_evidence",
    });
    assert.ok(
      typeof res.scopedClaimDisclosure === "string" &&
        res.scopedClaimDisclosure.length > 0 &&
        res.scopedClaimDisclosure.includes("DZ") &&
        res.scopedClaimDisclosure.includes("MA") &&
        res.scopedClaimDisclosure.includes("TN"),
    );
  });

  it("VSG-26: full multi-country coverage (DZ/MA covered by distinct sources) -> full_coverage with null disclosure", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetMarkets: ["DZ", "MA"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-26-dz",
          publisherDomain: "issuer-dz.example",
          spendGeography: ["DZ"],
        }),
        makeSpendEvidence({
          id: "vsg-26-ma",
          publisherDomain: "issuer-ma.example",
          sourceRelationship: "independent_secondary",
          spendGeography: ["MA"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.equal(res.marketCoverageStatus, "full_coverage");
    assert.deepEqual(res.coveredTargetMarkets, ["DZ", "MA"]);
    assert.deepEqual(res.uncoveredTargetMarkets, []);
    assert.deepEqual(res.perMarketDemandProof, {
      DZ: "verified_private_spend",
      MA: "verified_private_spend",
    });
    assert.equal(res.scopedClaimDisclosure, null);
  });

  it("VSG-28: regional-only spend (MENA) on multi-country target (DZ/MA) -> no_evidence and no_coverage", () => {
    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetMarkets: ["DZ", "MA"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "vsg-28-mena",
          publisherDomain: "regional-report.example",
          spendGeography: ["MENA"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.equal(res.marketCoverageStatus, "no_coverage");
    assert.deepEqual(res.coveredTargetMarkets, []);
    assert.deepEqual(res.uncoveredTargetMarkets, ["DZ", "MA"]);
    assert.deepEqual(res.perMarketDemandProof, {
      DZ: "no_evidence",
      MA: "no_evidence",
    });
    assert.ok(
      res.applicabilityFailedReasons.includes("regional_coverage_not_country_specific"),
    );
  });

  // --- Tampered Caller-Supplied Applicability Label Guard (VSG-27) ---
  it("VSG-27: ignores injected caller-supplied buyerSegmentApplicability/periodApplicability when real tags mismatch and period is stale", () => {
    const tampered = {
      ...makeSpendEvidence({
        id: "vsg-27",
        spendBuyerSegment: "Retail consumers",
        spendBuyerTags: {
          model: ["b2c"],
          size: ["consumer"],
          domain: ["retail"],
        },
        spendPeriodStart: "2019-01-01",
        spendPeriodEnd: "2019-12-31",
      }),
      buyerSegmentApplicability: "direct_match",
      periodApplicability: "current_relevant",
    } as EvidenceLinkInput;

    const res = evaluateDemandProofLevel({
      targetContext: makeTargetContext({
        targetCustomer: "Algerian e-commerce SMEs",
        targetBuyerTags: {
          model: ["b2b"],
          size: ["sme"],
          domain: ["ecommerce"],
        },
        targetMarkets: ["DZ"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [tampered],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("buyer_segment_mismatch"));
    assert.ok(res.applicabilityFailedReasons.includes("stale_evaluation_period"));
  });
});

// ===========================================================================
// 3. Deterministic 3-Facet Buyer-Tag Boundaries (BUY-01..BUY-04) — 4 tests
// ===========================================================================
describe("Structured 3-Facet Buyer-Segment Matching (BUY-01 to BUY-04)", () => {
  it("BUY-01: single shared tag 'b2b' only (enterprise banking vs micro_sme bakery) -> mismatch", () => {
    const status = evaluateBuyerSegmentApplicability({
      targetBuyerTags: { model: ["b2b"], size: ["micro_sme"], domain: ["bakery"] },
      spendBuyerSegment: "Enterprise banks",
      spendBuyerTags: { model: ["b2b"], size: ["enterprise"], domain: ["banking"] },
    });
    assert.equal(status, "mismatch");
  });

  it("BUY-02: missing model, size, or domain facet -> missing", () => {
    const target: BuyerTags = { model: ["b2b"], size: ["sme"], domain: ["ecommerce"] };
    assert.equal(
      evaluateBuyerSegmentApplicability({
        targetBuyerTags: target,
        spendBuyerSegment: "E-commerce SMEs",
        spendBuyerTags: { model: [], size: ["sme"], domain: ["ecommerce"] },
      }),
      "missing",
    );
    assert.equal(
      evaluateBuyerSegmentApplicability({
        targetBuyerTags: target,
        spendBuyerSegment: "E-commerce businesses",
        spendBuyerTags: { model: ["b2b"], size: [], domain: ["ecommerce"] },
      }),
      "missing",
    );
    assert.equal(
      evaluateBuyerSegmentApplicability({
        targetBuyerTags: target,
        spendBuyerSegment: "B2B SMEs",
        spendBuyerTags: { model: ["b2b"], size: ["sme"], domain: [] },
      }),
      "missing",
    );
  });

  it("BUY-03: matching model and size, missing 1 of 2 required domain tags -> partial_adjacent", () => {
    const status = evaluateBuyerSegmentApplicability({
      targetBuyerTags: {
        model: ["b2b"],
        size: ["sme"],
        domain: ["ecommerce", "cold_chain"],
      },
      spendBuyerSegment: "General e-commerce SMEs",
      spendBuyerTags: {
        model: ["b2b"],
        size: ["sme"],
        domain: ["ecommerce"],
      },
    });
    assert.equal(status, "partial_adjacent");
  });

  it("BUY-04: disjoint exclusive model (b2g vs b2b, b2c vs b2b) -> mismatch", () => {
    const target: BuyerTags = { model: ["b2b"], size: ["sme"], domain: ["logistics"] };
    assert.equal(
      evaluateBuyerSegmentApplicability({
        targetBuyerTags: target,
        spendBuyerSegment: "Public agency logistics",
        spendBuyerTags: { model: ["b2g"], size: ["sme"], domain: ["logistics"] },
      }),
      "mismatch",
    );
    assert.equal(
      evaluateBuyerSegmentApplicability({
        targetBuyerTags: target,
        spendBuyerSegment: "Consumer logistics users",
        spendBuyerTags: { model: ["b2c"], size: ["sme"], domain: ["logistics"] },
      }),
      "mismatch",
    );
  });
});

// ===========================================================================
// 4. Spend-Recency Date & Option A Policy Boundaries (REC-01..REC-03) — 3 tests
// ===========================================================================
describe("Spend-Period Recency Policy Boundaries (REC-01 to REC-03)", () => {
  it("REC-01: enforces exact Option A profile-aligned ceilings (12/6/18/9/12/24 mo, NO hidden default) at age===max vs age>max", () => {
    assert.deepEqual(SPEND_RECENCY_CEILINGS_V1, {
      statute_or_mandate: 12,
      official_pricing: 6,
      macro_economic: 18,
      competition_landscape: 9,
      consumer_pain_trend: 12,
      academic_research: 24,
    });

    const cases: Array<{
      profile: FreshnessProfile;
      atMaxEnd: string;
      pastMaxEnd: string;
    }> = [
      { profile: "official_pricing", atMaxEnd: "2026-07-01", pastMaxEnd: "2026-06-30" },
      { profile: "competition_landscape", atMaxEnd: "2026-04-01", pastMaxEnd: "2026-03-31" },
      { profile: "statute_or_mandate", atMaxEnd: "2026-01-01", pastMaxEnd: "2025-12-31" },
      { profile: "consumer_pain_trend", atMaxEnd: "2026-01-01", pastMaxEnd: "2025-12-31" },
      { profile: "macro_economic", atMaxEnd: "2025-07-01", pastMaxEnd: "2025-06-30" },
      { profile: "academic_research", atMaxEnd: "2025-01-01", pastMaxEnd: "2024-12-31" },
    ];

    for (const c of cases) {
      assert.equal(
        evaluateSpendPeriodApplicability({
          spendPeriodStart: "2024-01-01",
          spendPeriodEnd: c.atMaxEnd,
          freshnessProfile: c.profile,
          evaluationDate: REFERENCE_DATE,
          policy: APPROVED_SPEND_RECENCY_POLICY,
        }),
        "current_relevant",
      );
      assert.equal(
        evaluateSpendPeriodApplicability({
          spendPeriodStart: "2024-01-01",
          spendPeriodEnd: c.pastMaxEnd,
          freshnessProfile: c.profile,
          evaluationDate: REFERENCE_DATE,
          policy: APPROVED_SPEND_RECENCY_POLICY,
        }),
        "historical_stale",
      );
    }

    // Confirm policy must be explicitly supplied (no hidden hardcoded default).
    assert.throws(() =>
      evaluateSpendPeriodApplicability({
        spendPeriodStart: "2026-07-01",
        spendPeriodEnd: "2026-09-30",
        freshnessProfile: "macro_economic",
        evaluationDate: REFERENCE_DATE,
        policy: undefined as unknown as SpendRecencyPolicy,
      }),
    );
  });

  it("REC-02: in-progress spend period (start <= evaluationDate < end) -> partial_in_progress", () => {
    const status = evaluateSpendPeriodApplicability({
      spendPeriodStart: "2026-10-01",
      spendPeriodEnd: "2027-03-31",
      freshnessProfile: "macro_economic",
      evaluationDate: REFERENCE_DATE,
      policy: APPROVED_SPEND_RECENCY_POLICY,
    });
    assert.equal(status, "partial_in_progress");
  });

  it("REC-03: inverted ISO date range (end < start) -> invalid_date_range", () => {
    const status = evaluateSpendPeriodApplicability({
      spendPeriodStart: "2026-10-01",
      spendPeriodEnd: "2026-06-30",
      freshnessProfile: "macro_economic",
      evaluationDate: REFERENCE_DATE,
      policy: APPROVED_SPEND_RECENCY_POLICY,
    });
    assert.equal(status, "invalid_date_range");
  });
});

// ===========================================================================
// 5. All 14 Rev. 5 Worked Examples (EX-01..EX-14) — 14 tests
// ===========================================================================
describe("Rev. 5 Confidence Engine — All 14 Worked Examples (EX-01 to EX-14)", () => {
  it("EX-01: law / regulatory_mandate only -> 67/100 (medium), obligation_only", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({
        targetCustomer: "UK landlords",
        targetBuyerTags: { model: ["b2c"], size: ["solo"], domain: ["landlord"] },
        targetMarkets: ["GB"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "ex-01-hmrc",
          originGroupKey: "hmrc-mtd-2026",
          publisherDomain: "gov.uk",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "regulatory_mandate",
          freshnessProfile: "statute_or_mandate",
          spendGeography: ["GB"],
        }),
      ],
    });
    assert.equal(res.confidenceScore, 67);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.evidenceState, "supported");
    assert.equal(res.demandProofLevel, "obligation_only");
  });

  it("EX-02: competitor price page only -> 63/100 (medium) on demand, offered_price_only", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({
        targetCustomer: "UK accounting SMEs",
        targetBuyerTags: { model: ["b2b"], size: ["sme"], domain: ["accounting"] },
        targetMarkets: ["GB"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "ex-02-pricing",
          originGroupKey: "vendor-pricing-2026",
          publisherDomain: "vendor-a.co.uk",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "pricing_benchmark",
          freshnessProfile: "official_pricing",
          publishedDate: "2026-11-01",
          spendGeography: ["GB"],
        }),
      ],
    });
    assert.equal(res.confidenceScore, 63);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.demandProofLevel, "offered_price_only");
  });

  it("EX-03: single public_procurement award -> capped 69/100 (medium), public_procurement_only", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeProcurementEvidence({
          id: "ex-03-tender",
          originGroupKey: "tender-2026-01",
          publisherDomain: "marches-publics.dz",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.confidenceScore, 69);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.demandProofLevel, "public_procurement_only");
    assert.ok(res.capsApplied.includes("single_independent_origin"));
  });

  it("EX-04: 2 independent verified customer spend origins -> 88/100 (high), verified_private_spend", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "ex-04-s1",
          originGroupKey: "spend-origin-1",
          publisherDomain: "issuer-a.dz",
          sourceTier: 1,
          reliabilityScore: 94,
          spendGeography: ["DZ"],
        }),
        makeSpendEvidence({
          id: "ex-04-s2",
          originGroupKey: "spend-origin-2",
          publisherDomain: "assoc-b.org",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.confidenceScore, 88);
    assert.equal(res.confidenceLevel, "high");
    assert.equal(res.demandProofLevel, "verified_private_spend");
  });

  it("EX-05: law + independent pain report (no spend) -> 77/100 (high), obligation_and_pain_no_spend", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({
        targetCustomer: "UK landlords",
        targetBuyerTags: { model: ["b2c"], size: ["solo"], domain: ["landlord"] },
        targetMarkets: ["GB"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "ex-05-s1",
          originGroupKey: "hmrc-law-2026",
          publisherDomain: "gov.uk",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "regulatory_mandate",
          freshnessProfile: "statute_or_mandate",
          spendGeography: ["GB"],
        }),
        makeNonSpendEvidence({
          id: "ex-05-s2",
          originGroupKey: "icaew-pain-2026",
          publisherDomain: "icaew.com",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
          signalScope: "pain_signal",
          freshnessProfile: "consumer_pain_trend",
          spendGeography: ["GB"],
        }),
      ],
    });
    assert.equal(res.confidenceScore, 77);
    assert.equal(res.confidenceLevel, "high");
    assert.equal(res.demandProofLevel, "obligation_and_pain_no_spend");
  });

  it("EX-06: one-source verified_spend -> single-origin cap 69/100 (medium)", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "ex-06-s1",
          originGroupKey: "solo-spend",
          publisherDomain: "issuer-solo.dz",
          sourceTier: 1,
          reliabilityScore: 94,
        }),
      ],
    });
    assert.equal(res.confidenceScore, 69);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.ok(res.capsApplied.includes("single_independent_origin"));
  });

  it("EX-07: syndicated echo (4 distinct URLs, 1 regulatory origin) -> 59/100 (medium), 3 syndications collapsed", () => {
    const primary = makeNonSpendEvidence({
      id: "ex-07-p1",
      originGroupKey: "dz-pm-2026-11",
      publisherDomain: "radioalgerie.dz",
      url: "https://radioalgerie.dz/news/mandate-2026-11",
      sourceTier: 3,
      reliabilityScore: 65,
      signalScope: "regulatory_mandate",
      freshnessProfile: "statute_or_mandate",
      spendGeography: ["DZ"],
    });
    const copies = ["copy1.example", "copy2.example", "copy3.example"].map((domain, i) =>
      makeNonSpendEvidence({
        id: `ex-07-c${i}`,
        originGroupKey: "dz-pm-2026-11",
        publisherDomain: domain,
        url: `https://${domain}/reprint/mandate-2026-11`,
        sourceRelationship: "republication_syndication",
        sourceTier: 3,
        reliabilityScore: 60,
        signalScope: "regulatory_mandate",
        freshnessProfile: "statute_or_mandate",
        spendGeography: ["DZ"],
      }),
    );
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [primary, ...copies],
    });
    assert.equal(res.confidenceScore, 59);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.independentSupportingOrigins, 1);
    assert.equal(res.syndicationCopiesCollapsed, 3);
    assert.equal(res.demandProofLevel, "obligation_only");
  });

  it("EX-08: 2 independent undated verified_spend sources -> capped 59/100 (medium), all-undated disclosed (separate from spendPeriodEnd)", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "ex-08-u1",
          originGroupKey: "orig-u1",
          publisherDomain: "association-a.org",
          sourceTier: 2,
          reliabilityScore: 82,
          freshnessProfile: "macro_economic",
          publishedDate: null,
          dateDisclosure: "missing_undated",
          spendPeriodStart: "2026-07-01",
          spendPeriodEnd: "2026-09-30",
        }),
        makeSpendEvidence({
          id: "ex-08-u2",
          originGroupKey: "orig-u2",
          publisherDomain: "trade-press-b.com",
          sourceRelationship: "independent_secondary",
          sourceTier: 3,
          reliabilityScore: 65,
          freshnessProfile: "macro_economic",
          publishedDate: null,
          dateDisclosure: "missing_undated",
          spendPeriodStart: "2026-07-01",
          spendPeriodEnd: "2026-09-30",
        }),
      ],
    });
    assert.equal(res.confidenceScore, 59);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.components.freshness, 25);
    assert.equal(res.undatedMaterialSourceCount, 2);
    assert.ok(res.capsApplied.includes("all_material_dates_missing"));
    assert.equal(res.demandProofLevel, "verified_private_spend");
  });

  it("EX-09: contradictory law sources with support -> round(59.25)=59 then -30 = 29/100 (low), unresolved_contradiction", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({
        targetCustomer: "Turkish e-invoice SMEs",
        targetBuyerTags: { model: ["b2b"], size: ["sme"], domain: ["accounting"] },
        targetMarkets: ["TR"],
      }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "ex-09-sup",
          originGroupKey: "taxten-2026",
          publisherDomain: "taxten.tr",
          url: "https://taxten.tr/einvoice-2026",
          sourceTier: 3,
          reliabilityScore: 65,
          signalScope: "regulatory_mandate",
          spendGeography: ["TR"],
          stance: "supporting",
        }),
        makeNonSpendEvidence({
          id: "ex-09-con",
          originGroupKey: "steasoft-2026",
          publisherDomain: "steasoft.tr",
          url: "https://steasoft.tr/einvoice-delay-2026",
          sourceRelationship: "independent_secondary",
          sourceTier: 3,
          reliabilityScore: 65,
          signalScope: "regulatory_mandate",
          spendGeography: ["TR"],
          stance: "contradicting",
          conflictStatus: "unresolved_conflict",
        }),
      ],
    });
    assert.equal(res.confidenceScore, 29);
    assert.equal(res.confidenceLevel, "low");
    assert.equal(res.evidenceState, "unresolved_contradiction");
    assert.equal(res.hasUnresolvedMaterialConflict, true);
  });

  it("EX-10: preliminary 5/6 opportunity keeps Evidence Confidence (62) separate from DNA Completeness (5/6)", () => {
    const res = computeEvaluationConfidence({
      scoredDimensionsCount: 5,
      dimensionResults: [
        { dimension: "demand", confidenceScore: 67, confidenceLevel: "medium", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "competition", confidenceScore: null, confidenceLevel: "none", evidenceState: "insufficient_evidence", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "profit_potential", confidenceScore: 52, confidenceLevel: "medium", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "startup_cost", confidenceScore: 60, confidenceLevel: "medium", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "difficulty", confidenceScore: 55, confidenceLevel: "medium", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "market_trend", confidenceScore: 78, confidenceLevel: "high", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
      ],
    });
    assert.equal(res.overallConfidenceScore, 62);
    assert.equal(res.overallConfidenceLevel, "medium");
    assert.equal(res.completenessCount, 5);
    assert.equal(res.backedDimensionsCount, 5);
  });

  it("EX-11: insufficient data (3/6 scored) returns null overall confidence and 'none'", () => {
    const res = computeEvaluationConfidence({
      scoredDimensionsCount: 3,
      dimensionResults: [
        { dimension: "demand", confidenceScore: 62, confidenceLevel: "medium", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "competition", confidenceScore: null, confidenceLevel: "none", evidenceState: "insufficient_evidence", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "profit_potential", confidenceScore: null, confidenceLevel: "none", evidenceState: "insufficient_evidence", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "startup_cost", confidenceScore: 58, confidenceLevel: "medium", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "difficulty", confidenceScore: null, confidenceLevel: "none", evidenceState: "insufficient_evidence", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "market_trend", confidenceScore: 70, confidenceLevel: "medium", evidenceState: "supported", hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
      ],
    });
    assert.equal(res.overallConfidenceScore, null);
    assert.equal(res.overallConfidenceLevel, "none");
  });

  it("EX-12: contradicted with zero supporting origins -> R/S/F null, I=0, score null, contradicted_no_support (no divide-by-zero)", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "ex-12-c1",
          originGroupKey: "orig-c1",
          publisherDomain: "regulator-a.dz",
          url: "https://regulator-a.dz/notice-1",
          stance: "contradicting",
          conflictStatus: "unresolved_conflict",
        }),
        makeNonSpendEvidence({
          id: "ex-12-c2",
          originGroupKey: "orig-c2",
          publisherDomain: "association-b.dz",
          url: "https://association-b.dz/rebuttal-2",
          sourceRelationship: "independent_secondary",
          stance: "contradicting",
          conflictStatus: "unresolved_conflict",
        }),
      ],
    });
    assert.equal(res.components.reliability, null);
    assert.equal(res.components.relevance, null);
    assert.equal(res.components.freshness, null);
    assert.equal(res.components.independence, 0);
    assert.equal(res.confidenceScore, null);
    assert.equal(res.confidenceLevel, "none");
    assert.equal(res.evidenceState, "contradicted_no_support");
    assert.equal(res.hasUnresolvedMaterialConflict, true);
  });

  it("EX-13: claim_refuted overrides stance='supporting' -> R/S/F null, I=0, score null, claim_refuted", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "ex-13-refuted",
          originGroupKey: "orig-refuted",
          factualVerificationStatus: "claim_refuted",
          stance: "supporting",
        }),
      ],
    });
    assert.equal(res.components.reliability, null);
    assert.equal(res.components.relevance, null);
    assert.equal(res.components.freshness, null);
    assert.equal(res.components.independence, 0);
    assert.equal(res.confidenceScore, null);
    assert.equal(res.confidenceLevel, "none");
    assert.equal(res.evidenceState, "claim_refuted");
    assert.equal(res.hasRefutedMaterialClaim, true);
  });

  it("EX-14: scored dimension with zero active material sources -> R/S/F/I null, score null, no_supporting_evidence", () => {
    const res = computeDimensionConfidence({
      dimension: "profit_potential",
      dataStatus: "qualitative_estimate",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [],
    });
    assert.equal(res.components.reliability, null);
    assert.equal(res.components.relevance, null);
    assert.equal(res.components.freshness, null);
    assert.equal(res.components.independence, null);
    assert.equal(res.confidenceScore, null);
    assert.equal(res.confidenceLevel, "none");
    assert.equal(res.evidenceState, "no_supporting_evidence");
  });
});

// ===========================================================================
// 6. Weak Tier-4 Averaging, Tiers, Full 54-Cell Matrix & Override — 5 tests
// ===========================================================================
describe("Weak Tier-4 Averaging, Tier 1–4 Bands, 54-Cell Matrix & Override", () => {
  it("EDGE-01: averages weak Tier 4 source with Tier 1 source (asserts R, S, F, I, final score & level)", () => {
    const res = computeDimensionConfidence({
      dimension: "competition",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["US"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "edge-01-t1",
          originGroupKey: "orig-t1",
          publisherDomain: "census.gov",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "competition_proxy",
          freshnessProfile: "competition_landscape",
          spendGeography: ["US"],
        }),
        makeNonSpendEvidence({
          id: "edge-01-t4",
          originGroupKey: "orig-t4",
          publisherDomain: "directory.example",
          sourceRelationship: "independent_secondary",
          sourceTier: 4,
          reliabilityScore: 40,
          signalScope: "competition_proxy",
          freshnessProfile: "competition_landscape",
          spendGeography: ["US"],
        }),
      ],
    });
    assert.equal(res.components.reliability, 67);
    assert.equal(res.components.relevance, 95);
    assert.equal(res.components.freshness, 100);
    assert.equal(res.components.independence, 70);
    // 0.25*67 + 0.25*95 + 0.20*100 + 0.30*70 = 81.5 -> round = 82
    assert.equal(res.confidenceScore, 82);
    assert.equal(res.confidenceLevel, "high");
  });

  it("TIER-01: exposes strictly non-overlapping Tier 1–4 reliability bands and midpoints", () => {
    assert.deepEqual(SOURCE_TIER_BANDS[1], { min: 90, max: 98, defaultScore: 94 });
    assert.deepEqual(SOURCE_TIER_BANDS[2], { min: 75, max: 89, defaultScore: 82 });
    assert.deepEqual(SOURCE_TIER_BANDS[3], { min: 55, max: 74, defaultScore: 65 });
    assert.deepEqual(SOURCE_TIER_BANDS[4], { min: 25, max: 54, defaultScore: 40 });
  });

  it("TIER-02: enforces exact min/max boundaries, rejects invalid numbers/nulls, and requires >=15-char rationale on >5pt deviation above or below midpoint", () => {
    const validRationale = "Documented independent methodology and audit history.";

    // Exact band min/max with valid rationale pass
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 90, rationale: null }).valid, true);
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 98, rationale: null }).valid, true);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 75, rationale: validRationale }).valid, true);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 89, rationale: validRationale }).valid, true);
    assert.equal(validateTierReliability({ sourceTier: 3, reliabilityScore: 55, rationale: validRationale }).valid, true);
    assert.equal(validateTierReliability({ sourceTier: 3, reliabilityScore: 74, rationale: validRationale }).valid, true);
    assert.equal(validateTierReliability({ sourceTier: 4, reliabilityScore: 25, rationale: validRationale }).valid, true);
    assert.equal(validateTierReliability({ sourceTier: 4, reliabilityScore: 54, rationale: validRationale }).valid, true);

    // Out-of-band, overlap, invalid numbers, mismatched nulls rejected
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 89, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 90, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 99, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 4, reliabilityScore: 24, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: -5, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 105, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: Number.NaN, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 94.5, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: null, reliabilityScore: 80, rationale: validRationale }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: null, rationale: validRationale }).valid, false);

    // >5pt deviation ABOVE or BELOW midpoint requires rationale length >= 15
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 89, rationale: null }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 75, rationale: null }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 89, rationale: "Too short." }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 75, rationale: "Too short." }).valid, false);
  });

  it("MATRIX-01: validates all 54 cells of SIGNAL_SCOPE_WEIGHTS_V1, provisional_uncalibrated metadata, and retired legacy scope absence", () => {
    assert.equal(SIGNAL_SCOPE_MATRIX_META.methodologyVersion, "signal_scope_weights_v1");
    assert.equal(SIGNAL_SCOPE_MATRIX_META.calibrationStatus, "provisional_uncalibrated");
    assert.equal("mandate_or_spend" in SIGNAL_SCOPE_WEIGHTS_V1, false);
    assert.equal(Object.keys(SIGNAL_SCOPE_WEIGHTS_V1).length, 9);
    assert.deepEqual(SIGNAL_SCOPE_WEIGHTS_V1, EXPECTED_REV5_MATRIX_54);
  });

  it("OVR-01: allows downgrade-only evaluation override with mandatory reason and rejects blank reason or upgrades", () => {
    const base = {
      scoredDimensionsCount: 6,
      dimensionResults: [
        { dimension: "demand" as const, confidenceScore: 88, confidenceLevel: "high" as const, evidenceState: "supported" as const, hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "competition" as const, confidenceScore: 80, confidenceLevel: "high" as const, evidenceState: "supported" as const, hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "profit_potential" as const, confidenceScore: 76, confidenceLevel: "high" as const, evidenceState: "supported" as const, hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "startup_cost" as const, confidenceScore: 78, confidenceLevel: "high" as const, evidenceState: "supported" as const, hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "difficulty" as const, confidenceScore: 75, confidenceLevel: "high" as const, evidenceState: "supported" as const, hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
        { dimension: "market_trend" as const, confidenceScore: 82, confidenceLevel: "high" as const, evidenceState: "supported" as const, hasUnresolvedMaterialConflict: false, hasRefutedMaterialClaim: false },
      ],
    };

    const downgraded = computeEvaluationConfidence({
      ...base,
      overrideLevel: "medium",
      overrideReason: "Secondary confirmation pending updated annual filing.",
    });
    assert.equal(downgraded.overallConfidenceLevel, "medium");

    assert.throws(() =>
      computeEvaluationConfidence({
        ...base,
        overrideLevel: "medium",
        overrideReason: "   ",
      }),
    );

    const lowBase = {
      scoredDimensionsCount: 6,
      dimensionResults: base.dimensionResults.map((d) => ({
        ...d,
        confidenceScore: 55,
        confidenceLevel: "medium" as const,
      })),
    };
    assert.throws(() =>
      computeEvaluationConfidence({
        ...lowBase,
        overrideLevel: "high",
        overrideReason: "Attempted upgrade without evidence",
      }),
    );
  });
});

// ===========================================================================
// 7. Reconciled Evidence-Governance & Separation Tests (GOV-01..GOV-13) — 13 tests
// ===========================================================================
describe("Evidence Governance & Four-Axis Separation (GOV-01 to GOV-13)", () => {
  it("GOV-01: inactive source (isActive=false) is excluded from R/S/F/I, independence, conflicts, and demandProofLevel", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "gov-01-inactive",
          isActive: false,
          stance: "contradicting",
          conflictStatus: "unresolved_conflict",
        }),
      ],
    });
    assert.equal(res.components.reliability, null);
    assert.equal(res.components.relevance, null);
    assert.equal(res.components.freshness, null);
    assert.equal(res.components.independence, null);
    assert.equal(res.confidenceScore, null);
    assert.equal(res.evidenceState, "no_supporting_evidence");
    assert.equal(res.hasUnresolvedMaterialConflict, false);
    assert.equal(res.demandProofLevel, "no_evidence");
  });

  it("GOV-02: non-material source (isMaterial=false, stance='contextual') is excluded from R/S/F/I and independence count", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-02-primary",
          originGroupKey: "orig-primary",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
        }),
        makeNonSpendEvidence({
          id: "gov-02-ctx",
          originGroupKey: "orig-ctx",
          sourceTier: 4,
          reliabilityScore: 40,
          signalScope: "interest_only",
          isMaterial: false,
          stance: "contextual",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.components.reliability, 94);
    assert.equal(res.components.relevance, 50);
    assert.equal(res.independentSupportingOrigins, 1);
    assert.equal(res.confidenceScore, 67);
  });

  it("GOV-03: temporary HTTP errors (403/429/5xx/timeout) with claim_verified stay scored, set needsManualCheck=true, never mark broken/refuted", () => {
    for (const status of ["restricted_or_blocked", "rate_limited", "temporary_error"] as const) {
      const res = computeDimensionConfidence({
        dimension: "demand",
        dataStatus: "verified_data",
        targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
        spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
        sources: [
          makeNonSpendEvidence({
            id: `gov-03-${status}`,
            reachabilityStatus: status,
            factualVerificationStatus: "claim_verified",
            signalScope: "regulatory_mandate",
            spendGeography: ["DZ"],
          }),
        ],
      });
      assert.equal(res.confidenceScore, 67);
      assert.equal(res.needsManualCheck, true);
      assert.equal(res.hasConfirmedBrokenPrimaryMaterial, false);
      assert.equal(res.hasRefutedMaterialClaim, false);
    }
  });

  it("GOV-04: confirmed_broken or invalid_url excluded from positive credit, flags Tier 1 primary broken, keeps factualVerificationStatus unchanged", () => {
    for (const status of ["confirmed_broken", "invalid_url"] as const) {
      const res = computeDimensionConfidence({
        dimension: "demand",
        dataStatus: "verified_data",
        targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
        spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
        sources: [
          makeNonSpendEvidence({
            id: `gov-04-${status}`,
            sourceTier: 1,
            isMaterial: true,
            reachabilityStatus: status,
            factualVerificationStatus: "claim_verified",
            signalScope: "regulatory_mandate",
            spendGeography: ["DZ"],
          }),
        ],
      });
      assert.equal(res.hasConfirmedBrokenPrimaryMaterial, true);
      assert.equal(res.independentSupportingOrigins, 0);
      assert.equal(res.hasRefutedMaterialClaim, false);
      assert.ok(res.confidenceScore === null || res.confidenceScore <= 49);
    }
  });

  it("GOV-05: needs_reverification excluded from verified counts & I; caps <=49 alone, warns without penalizing unrelated valid verified origins", () => {
    // (a) Sole Tier 1 material source pending reverification -> 0 verified origins, <=49 ('low')
    const alone = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "gov-05-sole",
          sourceTier: 1,
          isMaterial: true,
          factualVerificationStatus: "needs_reverification",
        }),
      ],
    });
    assert.equal(alone.independentSupportingOrigins, 0);
    assert.equal(alone.reverificationPendingCount, 1);
    assert.ok(alone.warnings.includes("reverification_pending"));
    assert.ok(alone.warnings.includes("primary_material_needs_reverification"));
    assert.equal(alone.confidenceLevel, "low");
    assert.ok(alone.confidenceScore !== null && alone.confidenceScore <= 49);
    assert.ok(alone.capsApplied.includes("zero_verified_supporting_origins"));
    assert.equal(alone.demandProofLevel, "no_evidence");

    // (b) Alongside 2 valid claim_verified origins -> NO penalty/cap on valid origins; warning surfaced
    const alongsidePrimary = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "gov-05-v1",
          originGroupKey: "orig-v1",
          publisherDomain: "issuer-a.dz",
          sourceTier: 1,
          reliabilityScore: 94,
        }),
        makeSpendEvidence({
          id: "gov-05-v2",
          originGroupKey: "orig-v2",
          publisherDomain: "assoc-b.org",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
        }),
        makeSpendEvidence({
          id: "gov-05-pending-t1",
          originGroupKey: "orig-pending",
          publisherDomain: "regulator-stale.dz",
          sourceTier: 1,
          reliabilityScore: 94,
          isMaterial: true,
          factualVerificationStatus: "needs_reverification",
        }),
      ],
    });
    assert.equal(alongsidePrimary.independentSupportingOrigins, 2);
    assert.equal(alongsidePrimary.reverificationPendingCount, 1);
    assert.equal(alongsidePrimary.confidenceScore, 88);
    assert.equal(alongsidePrimary.confidenceLevel, "high");
    assert.ok(alongsidePrimary.warnings.includes("reverification_pending"));
    assert.ok(alongsidePrimary.warnings.includes("material_evidence_warning"));
    assert.ok(alongsidePrimary.warnings.includes("primary_material_needs_reverification"));

    // Non-primary Tier 3 pending source -> non-primary warning only
    const alongsideSecondary = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "gov-05-sv1",
          originGroupKey: "orig-sv1",
          publisherDomain: "issuer-a.dz",
          sourceTier: 1,
          reliabilityScore: 94,
        }),
        makeSpendEvidence({
          id: "gov-05-sv2",
          originGroupKey: "orig-sv2",
          publisherDomain: "assoc-b.org",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
        }),
        makeSpendEvidence({
          id: "gov-05-pending-t3",
          originGroupKey: "orig-pending-t3",
          publisherDomain: "blog-stale.example",
          sourceTier: 3,
          reliabilityScore: 65,
          isMaterial: true,
          factualVerificationStatus: "needs_reverification",
        }),
      ],
    });
    assert.equal(alongsideSecondary.confidenceScore, 88);
    assert.ok(alongsideSecondary.warnings.includes("needs_reverification_non_primary"));
    assert.equal(alongsideSecondary.warnings.includes("material_evidence_warning"), false);
  });

  it("GOV-06: duplicate normalized URLs (?utm_source=x vs clean URL) collapse to 1 origin without double counting", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "gov-06-clean",
          originGroupKey: "distinct-a",
          publisherDomain: "issuer.dz",
          url: "https://issuer.dz/report/2026",
        }),
        makeSpendEvidence({
          id: "gov-06-utm",
          originGroupKey: "distinct-b",
          publisherDomain: "issuer.dz",
          url: "https://issuer.dz/report/2026?utm_source=newsletter",
        }),
      ],
    });
    assert.equal(res.independentSupportingOrigins, 1);
    assert.equal(res.duplicateUrlsCollapsed, 1);
    assert.equal(res.confidenceScore, 69);
    assert.ok(res.capsApplied.includes("single_independent_origin"));
  });

  it("GOV-07: effectiveCommercialOk=false excludes source in computeDimensionConfidence while keeping other legally cleared proof intact", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "gov-07-unlicensed",
          publisherDomain: "paywalled-vendor.example",
          effectiveCommercialOk: false,
        }),
        makeNonSpendEvidence({
          id: "gov-07-law",
          publisherDomain: "journal-officiel.dz",
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "obligation_only");
    assert.equal(res.confidenceScore, 67);
    assert.equal(res.independentSupportingOrigins, 1);
    assert.ok(res.excludedReasons.includes("license_not_cleared"));
  });

  it("GOV-08: lastVerifiedAt today does NOT reset publishedDate age (2021 -> F=15); ongoing_living_doc 75 vs 40; stale lastVerifiedAt warns without cap", () => {
    const oldDated = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-08-old",
          signalScope: "regulatory_mandate",
          freshnessProfile: "statute_or_mandate",
          publishedDate: "2021-01-01",
          lastVerifiedAt: "2026-12-30T00:00:00Z",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(oldDated.components.freshness, 15);

    const livingRecent = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-08-living-new",
          signalScope: "regulatory_mandate",
          publishedDate: null,
          dateDisclosure: "ongoing_living_doc",
          lastVerifiedAt: "2026-10-15T00:00:00Z",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(livingRecent.components.freshness, 75);

    const livingStale = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-08-living-old",
          signalScope: "regulatory_mandate",
          publishedDate: null,
          dateDisclosure: "ongoing_living_doc",
          lastVerifiedAt: "2026-01-15T00:00:00Z",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(livingStale.components.freshness, 40);

    const staleCheckDated = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-08-stale-check",
          signalScope: "regulatory_mandate",
          publishedDate: "2026-01-01",
          lastVerifiedAt: "2026-02-01T00:00:00Z",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(staleCheckDated.components.freshness, 100);
    assert.equal(staleCheckDated.confidenceScore, 67);
    assert.ok(staleCheckDated.warnings.includes("stale_verification_check"));
  });

  it("GOV-09: claim_refuted combined with 1 valid claim_verified support -> hasRefutedMaterialClaim=true, unresolved_contradiction, <=49 ('low')", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-09-sup",
          originGroupKey: "orig-sup",
          publisherDomain: "regulator.dz",
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
        }),
        makeNonSpendEvidence({
          id: "gov-09-ref",
          originGroupKey: "orig-ref",
          publisherDomain: "audit-check.dz",
          factualVerificationStatus: "claim_refuted",
          stance: "supporting",
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
        }),
      ],
    });
    assert.equal(res.hasRefutedMaterialClaim, true);
    assert.equal(res.evidenceState, "unresolved_contradiction");
    assert.equal(res.confidenceLevel, "low");
    assert.ok(res.confidenceScore !== null && res.confidenceScore <= 49);
  });

  it("GOV-10: reachable HTTP 200 with factualVerificationStatus='unverified' -> NOT verified (effectiveR=min(20,0.25*score)), I=0, <=49 ('low'), no_evidence", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({
          id: "gov-10-unver",
          sourceTier: 1,
          reliabilityScore: 94,
          reachabilityStatus: "reachable_2xx",
          factualVerificationStatus: "unverified",
        }),
      ],
    });
    assert.equal(res.components.reliability, 20);
    assert.equal(res.components.independence, 0);
    assert.equal(res.independentSupportingOrigins, 0);
    assert.equal(res.confidenceLevel, "low");
    assert.ok(res.confidenceScore !== null && res.confidenceScore <= 49);
    assert.equal(res.demandProofLevel, "no_evidence");
  });

  it("GOV-11: minor_variance subtracts 10 points after rounding without setting hasUnresolvedMaterialConflict=true", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-11-s1",
          originGroupKey: "orig-mv-1",
          publisherDomain: "regulator-a.dz",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
        }),
        makeNonSpendEvidence({
          id: "gov-11-s2",
          originGroupKey: "orig-mv-2",
          publisherDomain: "assoc-b.dz",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
          signalScope: "regulatory_mandate",
          spendGeography: ["DZ"],
          conflictStatus: "minor_variance",
        }),
      ],
    });
    // raw = 0.25*88 + 0.25*50 + 0.20*100 + 0.30*70 = 75.5 -> round=76 -> 76 - 10 = 66
    assert.equal(res.confidenceScore, 66);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.hasUnresolvedMaterialConflict, false);
  });

  it("GOV-12: qualitative_estimate with 2 verified origins capped at <=69 ('medium'); 2 unverified origins capped at <=49 ('low')", () => {
    const qual = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "qualitative_estimate",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({ id: "gov-12-q1", originGroupKey: "orig-q1", sourceTier: 1, reliabilityScore: 94 }),
        makeSpendEvidence({ id: "gov-12-q2", originGroupKey: "orig-q2", sourceRelationship: "independent_secondary", sourceTier: 2, reliabilityScore: 82 }),
      ],
    });
    assert.equal(qual.confidenceScore, 69);
    assert.equal(qual.confidenceLevel, "medium");
    assert.ok(qual.capsApplied.includes("qualitative_estimate"));

    const unver = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeSpendEvidence({ id: "gov-12-u1", originGroupKey: "orig-u1", factualVerificationStatus: "unverified" }),
        makeSpendEvidence({ id: "gov-12-u2", originGroupKey: "orig-u2", sourceRelationship: "independent_secondary", factualVerificationStatus: "unverified" }),
      ],
    });
    assert.equal(unver.confidenceLevel, "low");
    assert.ok(unver.confidenceScore !== null && unver.confidenceScore <= 49);
    assert.ok(unver.capsApplied.includes("zero_verified_supporting_origins"));
  });

  it("GOV-13: dateDisclosure='known_year' ages conservatively from Jan 1 and discloses 'year_only'", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-13-year",
          signalScope: "regulatory_mandate",
          freshnessProfile: "statute_or_mandate",
          publishedDate: "2026-06-15",
          dateDisclosure: "known_year",
          spendGeography: ["DZ"],
        }),
      ],
    });
    // Conservative Jan 1, 2026 -> 12 months old as of 2027-01-01 (still <=12 mo current boundary -> 100)
    assert.equal(res.components.freshness, 100);
    assert.ok(res.dateDisclosures.includes("year_only"));

    const olderYear = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetContext: makeTargetContext({ targetMarkets: ["DZ"] }),
      spendRecencyPolicy: APPROVED_SPEND_RECENCY_POLICY,
      sources: [
        makeNonSpendEvidence({
          id: "gov-13-year-old",
          signalScope: "regulatory_mandate",
          freshnessProfile: "statute_or_mandate",
          publishedDate: "2025-11-30",
          dateDisclosure: "known_year",
          spendGeography: ["DZ"],
        }),
      ],
    });
    // Conservative Jan 1, 2025 -> 24 months old (13..24 mo bracket -> NOT 100!)
    assert.ok(olderYear.components.freshness !== null && olderYear.components.freshness < 100);
    assert.ok(olderYear.dateDisclosures.includes("year_only"));
  });
});
```
<!-- VERBATIM_SOURCE_END -->

---

*Stopped here. Read-only verification handoff only. Phase 2 remains unauthorized pending founder review.*
