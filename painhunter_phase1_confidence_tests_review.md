# PainHunter — Phase 1 Review Copy: `tests/confidence.test.ts`

> **Read-only verbatim copy for independent review — Phase 2 NOT authorized.**
> - **Source path:** `tests/confidence.test.ts` (`rafamcf-pixel/Painhunter`)
> - **Original byte size:** `38,756` bytes (`988` lines)
> - **Original SHA-256:** `dfbce769075d7f928be11f9c8c4b86ccc48611a1baacad4da306324d27cab856`
> - **Status:** Unmodified original file; complete source embedded verbatim below.

---

```ts
import assert from "node:assert/strict";
import { describe, it } from "node:test";
import {
  ALLOWED_DEMAND_PROOF_LEVELS,
  SIGNAL_SCOPE_MATRIX_META,
  SIGNAL_SCOPE_WEIGHTS_V1,
  SOURCE_TIER_BANDS,
  computeDimensionConfidence,
  computeEvaluationConfidence,
  evaluateDemandProofLevel,
  validateTierReliability,
} from "../src/lib/scoring/confidence";

// ---------------------------------------------------------------------------
// Phase 1 TDD Specification (Rev. 5 Baseline + Verified Spend Applicability Guard)
//
// EXPECTED STATE: RED until Phase 3 implements `src/lib/scoring/confidence.ts`.
// No dummy implementations, fallback values, or invented demand_proof_level
// enum strings are permitted.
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
  // Structured spend metadata & target-market applicability
  spendKind?: SpendKind | null;
  spendBuyerSegment?: string | null;
  spendAmountDisplay?: string | null;
  spendGeography?: string[];
  spendPeriod?: string | null;
  buyerSegmentApplicability?: "direct_match" | "partial_adjacent" | "mismatch" | "missing";
  periodApplicability?: "current_relevant" | "historical_stale" | "future_forecast" | "missing";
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

function makeEvidence(overrides: Partial<EvidenceLinkInput> = {}): EvidenceLinkInput {
  return {
    id: "ev-1",
    url: "https://example.gov/report",
    publisherDomain: "example.gov",
    originGroupKey: "origin-1",
    sourceRelationship: "original_primary",
    sourceTier: 1,
    reliabilityScore: 94,
    signalScope: "verified_spend",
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
    spendBuyerSegment: "Algerian e-commerce SMEs",
    spendAmountDisplay: "120,000 USD",
    spendGeography: ["DZ"],
    spendPeriod: "2026-Q3",
    buyerSegmentApplicability: "direct_match",
    periodApplicability: "current_relevant",
    ...overrides,
  };
}

// ===========================================================================
// 1. Strict 8-Value demand_proof_level Enum & 24 VSG Test Cases (VSG-01..24)
// ===========================================================================
describe("Verified Spend Applicability Guard (VSG-01 to VSG-24)", () => {
  it("exports strictly the 8 approved Rev. 5 demand_proof_level values only", () => {
    assert.deepEqual(
      [...ALLOWED_DEMAND_PROOF_VALUES].sort(),
      [...STRICT_EIGHT_DEMAND_PROOF_VALUES].sort(),
    );
    assert.equal(ALLOWED_DEMAND_PROOF_VALUES.length, 8);
  });

  // --- Positive Qualifying Cases (VSG-01..04) ---
  it("VSG-01: completed B2B purchase with direct buyer, direct country (DZ->DZ), current period -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendKind: "completed_purchase", spendGeography: ["DZ"] })],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-02: paid subscriptions with direct buyer, direct country, current period -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["GB"],
      sources: [makeEvidence({ spendKind: "paid_subscription", spendGeography: ["GB"] })],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-03: issued invoices with direct buyer, exact target country (DZ->DZ), current period -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendKind: "issued_invoice", spendGeography: ["DZ"] })],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-04: realized revenue for a MENA-wide opportunity backed by MENA-wide revenue -> verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["MENA"],
      sources: [makeEvidence({ spendKind: "realized_revenue", spendGeography: ["MENA"] })],
    });
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  // --- Non-Completed / Unspent / Aggregate Spend Rejections (VSG-05..10) ---
  it("VSG-05: unspent budget_allocation -> no_evidence with unspent_budget_allocation", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendKind: "budget_allocation" })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("unspent_budget_allocation"));
  });

  it("VSG-06: market forecast -> no_evidence with forecast_not_realized_spend and future_forecast_period", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({ spendKind: "forecast", periodApplicability: "future_forecast" }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("forecast_not_realized_spend"));
    assert.ok(res.applicabilityFailedReasons.includes("future_forecast_period"));
  });

  it("VSG-07: announced_investment / MoU / pledge -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["SA"],
      sources: [
        makeEvidence({ spendKind: "announced_investment", spendGeography: ["SA"] }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("announced_investment_not_realized"));
  });

  it("VSG-08: unspent_grant / donor commitment -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["TN"],
      sources: [makeEvidence({ spendKind: "unspent_grant", spendGeography: ["TN"] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("unspent_grant_allocation"));
  });

  it("VSG-09: aggregate_payment_volume (e.g., 391B DZD national online payments) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({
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
      targetMarkets: ["EG"],
      sources: [makeEvidence({ spendKind: "aggregate_gmv", spendGeography: ["EG"] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("aggregate_gmv_not_product_wtp"));
  });

  // --- Buyer-Segment Applicability Rejections (VSG-11..13) ---
  it("VSG-11: missing buyer segment -> no_evidence with missing_buyer_segment", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({ spendBuyerSegment: null, buyerSegmentApplicability: "missing" }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("missing_buyer_segment"));
  });

  it("VSG-12: partial_adjacent buyer segment (enterprise cited for micro-SME) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({
          spendBuyerSegment: "Large enterprises",
          buyerSegmentApplicability: "partial_adjacent",
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(
      res.applicabilityFailedReasons.includes("adjacent_buyer_segment_not_direct"),
    );
  });

  it("VSG-13: mismatched buyer segment (B2C consumer cited for B2B clinic SaaS) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({
          spendBuyerSegment: "Retail consumers",
          buyerSegmentApplicability: "mismatch",
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("buyer_segment_mismatch"));
  });

  // --- Geography Applicability Rejections (VSG-14..17) ---
  it("VSG-14: missing spend geography -> no_evidence with missing_geography", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendGeography: [] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("missing_geography"));
  });

  it("VSG-15: MENA regional spend MUST NOT qualify for DZ-specific opportunity", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendGeography: ["MENA"] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(
      res.applicabilityFailedReasons.includes("regional_coverage_not_country_specific"),
    );
  });

  it("VSG-16: GLB global spend MUST NOT qualify for DZ-specific opportunity", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendGeography: ["GLB"] })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(
      res.applicabilityFailedReasons.includes("global_coverage_not_country_specific"),
    );
  });

  it("VSG-17: mismatched country/region spend (US for DZ, EU for GB) -> no_evidence", () => {
    const usForDz = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendGeography: ["US"] })],
    });
    assert.equal(usForDz.demandProofLevel, "no_evidence");
    assert.ok(usForDz.applicabilityFailedReasons.includes("geography_mismatch"));

    const euForGb = evaluateDemandProofLevel({
      targetMarkets: ["GB"],
      sources: [makeEvidence({ spendGeography: ["EU"] })],
    });
    assert.equal(euForGb.demandProofLevel, "no_evidence");
    assert.ok(euForGb.applicabilityFailedReasons.includes("geography_mismatch"));
  });

  // --- Period Applicability Rejections (VSG-18..19) ---
  it("VSG-18: missing spend period -> no_evidence with missing_period", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ spendPeriod: null, periodApplicability: "missing" })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("missing_period"));
  });

  it("VSG-19: historical_stale spend period (FY 2019 in 2027) -> no_evidence", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({ spendPeriod: "FY 2019", periodApplicability: "historical_stale" }),
      ],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("stale_evaluation_period"));
  });

  // --- Public-Sector Isolation, Verification & Licensing (VSG-20..22) ---
  it("VSG-20: public_procurement stays public_procurement_only and never converts to verified_private_spend", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({
          signalScope: "public_procurement",
          spendKind: "completed_purchase",
          spendBuyerSegment: "Ministry of Health",
          spendGeography: ["DZ"],
          spendPeriod: "2026-Q3",
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "public_procurement_only");
    assert.deepEqual(res.applicabilityFailedReasons, []);
  });

  it("VSG-21: unverified or partially_verified spend source cannot grant verified_private_spend", () => {
    for (const status of ["unverified", "partially_verified"] as const) {
      const res = evaluateDemandProofLevel({
        targetMarkets: ["DZ"],
        sources: [makeEvidence({ factualVerificationStatus: status })],
      });
      assert.equal(res.demandProofLevel, "no_evidence");
      assert.ok(res.applicabilityFailedReasons.includes("source_not_claim_verified"));
    }
  });

  it("VSG-22: spend source with uncleared effective license (effectiveCommercialOk=false) is disqualified", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [makeEvidence({ effectiveCommercialOk: false })],
    });
    assert.equal(res.demandProofLevel, "no_evidence");
    assert.ok(res.applicabilityFailedReasons.includes("license_not_cleared"));
  });

  // --- Combined Fallback Proof-Level Tests (VSG-23..24) ---
  it("VSG-23: valid regulatory_mandate + disqualified aggregate_payment_volume -> obligation_only", () => {
    const res = evaluateDemandProofLevel({
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({
          id: "law-1",
          signalScope: "regulatory_mandate",
          spendKind: null,
          spendBuyerSegment: null,
          spendGeography: ["DZ"],
        }),
        makeEvidence({
          id: "agg-1",
          originGroupKey: "origin-2",
          publisherDomain: "bank.dz",
          signalScope: "verified_spend",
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
      targetMarkets: ["DZ"],
      sources: [
        makeEvidence({
          id: "law-1",
          signalScope: "regulatory_mandate",
          spendKind: null,
          spendBuyerSegment: null,
        }),
        makeEvidence({
          id: "pain-1",
          originGroupKey: "origin-2",
          publisherDomain: "association.dz",
          sourceTier: 2,
          reliabilityScore: 82,
          signalScope: "pain_signal",
          spendKind: null,
          spendBuyerSegment: null,
        }),
        makeEvidence({
          id: "bad-spend-1",
          originGroupKey: "origin-3",
          publisherDomain: "news.dz",
          signalScope: "verified_spend",
          spendKind: "completed_purchase",
          spendBuyerSegment: null,
          buyerSegmentApplicability: "missing",
        }),
      ],
    });
    assert.equal(res.demandProofLevel, "obligation_and_pain_no_spend");
    assert.ok(res.applicabilityFailedReasons.includes("missing_buyer_segment"));
  });
});

// ===========================================================================
// 2. All 14 Rev. 5 Worked Examples (Exact Arithmetic & Zero-Support States)
// ===========================================================================
describe("Rev. 5 Confidence Engine — All 14 Worked Examples", () => {
  it("EX-01: law / regulatory_mandate only -> 67/100 (medium), obligation_only", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetMarkets: ["GB"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          originGroupKey: "hmrc-mtd-2026",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "regulatory_mandate",
          spendKind: null,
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
      targetMarkets: ["GB"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          originGroupKey: "vendor-pricing-2026",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "pricing_benchmark",
          freshnessProfile: "official_pricing",
          publishedDate: "2026-11-01",
          spendKind: null,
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
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          originGroupKey: "tender-2026-01",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "public_procurement",
          spendKind: "completed_purchase",
          spendBuyerSegment: "Ministry of Health",
          spendAmountDisplay: "1.2M USD",
          spendGeography: ["DZ"],
          spendPeriod: "2026-Q3",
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
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          id: "s1",
          originGroupKey: "spend-origin-1",
          publisherDomain: "issuer-a.dz",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "verified_spend",
          spendGeography: ["DZ"],
        }),
        makeEvidence({
          id: "s2",
          originGroupKey: "spend-origin-2",
          publisherDomain: "assoc-b.org",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
          signalScope: "verified_spend",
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
      targetMarkets: ["GB"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          id: "s1",
          originGroupKey: "hmrc-law-2026",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "regulatory_mandate",
          spendKind: null,
          spendGeography: ["GB"],
        }),
        makeEvidence({
          id: "s2",
          originGroupKey: "icaew-pain-2026",
          publisherDomain: "icaew.com",
          sourceRelationship: "independent_secondary",
          sourceTier: 2,
          reliabilityScore: 82,
          signalScope: "pain_signal",
          spendKind: null,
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
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
      sources: [makeEvidence({ originGroupKey: "solo-spend", sourceTier: 1, reliabilityScore: 94 })],
    });
    assert.equal(res.confidenceScore, 69);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.demandProofLevel, "verified_private_spend");
    assert.ok(res.capsApplied.includes("single_independent_origin"));
  });

  it("EX-07: syndicated echo (4 sites, 1 regulatory origin) -> 59/100 (medium), 3 syndications collapsed", () => {
    const primary = makeEvidence({
      id: "p1",
      originGroupKey: "dz-pm-2026-11",
      publisherDomain: "radioalgerie.dz",
      sourceTier: 3,
      reliabilityScore: 65,
      signalScope: "regulatory_mandate",
      spendKind: null,
    });
    const copies = ["copy1.com", "copy2.com", "copy3.com"].map((domain, i) =>
      makeEvidence({
        id: `c-${i}`,
        originGroupKey: "dz-pm-2026-11",
        publisherDomain: domain,
        sourceRelationship: "republication_syndication",
        sourceTier: 3,
        reliabilityScore: 60,
        signalScope: "regulatory_mandate",
        spendKind: null,
      }),
    );
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
      sources: [primary, ...copies],
    });
    assert.equal(res.confidenceScore, 59);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.independentSupportingOrigins, 1);
    assert.equal(res.syndicationCopiesCollapsed, 3);
    assert.equal(res.demandProofLevel, "obligation_only");
  });

  it("EX-08: 2 independent undated verified_spend sources -> capped 59/100 (medium), all-undated disclosed", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          id: "u1",
          originGroupKey: "orig-u1",
          publisherDomain: "a.org",
          sourceTier: 2,
          reliabilityScore: 82,
          publishedDate: null,
          dateDisclosure: "missing_undated",
        }),
        makeEvidence({
          id: "u2",
          originGroupKey: "orig-u2",
          publisherDomain: "b.com",
          sourceRelationship: "independent_secondary",
          sourceTier: 3,
          reliabilityScore: 65,
          publishedDate: null,
          dateDisclosure: "missing_undated",
        }),
      ],
    });
    assert.equal(res.confidenceScore, 59);
    assert.equal(res.confidenceLevel, "medium");
    assert.equal(res.undatedMaterialSourceCount, 2);
    assert.ok(res.capsApplied.includes("all_material_dates_missing"));
  });

  it("EX-09: contradictory law sources with support -> 29/100 (low), unresolved_contradiction, publish-blocking", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetMarkets: ["TR"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          id: "sup-1",
          originGroupKey: "taxten-2026",
          publisherDomain: "taxten.tr",
          sourceTier: 3,
          reliabilityScore: 65,
          signalScope: "regulatory_mandate",
          spendKind: null,
          spendGeography: ["TR"],
          stance: "supporting",
        }),
        makeEvidence({
          id: "con-1",
          originGroupKey: "steasoft-2026",
          publisherDomain: "steasoft.tr",
          sourceRelationship: "independent_secondary",
          sourceTier: 3,
          reliabilityScore: 65,
          signalScope: "regulatory_mandate",
          spendKind: null,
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
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          id: "c1",
          originGroupKey: "c1",
          stance: "contradicting",
          conflictStatus: "unresolved_conflict",
        }),
        makeEvidence({
          id: "c2",
          originGroupKey: "c2",
          publisherDomain: "other.org",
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

  it("EX-13: refuted material claim with zero support -> R/S/F null, I=0, score null, claim_refuted", () => {
    const res = computeDimensionConfidence({
      dimension: "demand",
      dataStatus: "verified_data",
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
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
      targetMarkets: ["DZ"],
      referenceDate: REFERENCE_DATE,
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
// 3. Zero-Support Edge Cases, Non-Overlapping Tiers & Provisional 6x9 Matrix
// ===========================================================================
describe("Edge Cases, Non-Overlapping Tier 1–4 Bands & Provisional 6×9 Matrix", () => {
  it("averages weak Tier 4 source with Tier 1 source (no best-fit hiding)", () => {
    const res = computeDimensionConfidence({
      dimension: "competition",
      dataStatus: "verified_data",
      targetMarkets: ["US"],
      referenceDate: REFERENCE_DATE,
      sources: [
        makeEvidence({
          id: "t1",
          originGroupKey: "orig-t1",
          sourceTier: 1,
          reliabilityScore: 94,
          signalScope: "competition_proxy",
          spendKind: null,
          spendGeography: ["US"],
        }),
        makeEvidence({
          id: "t4",
          originGroupKey: "orig-t4",
          publisherDomain: "directory.example",
          sourceRelationship: "independent_secondary",
          sourceTier: 4,
          reliabilityScore: 40,
          signalScope: "competition_proxy",
          spendKind: null,
          spendGeography: ["US"],
        }),
      ],
    });
    assert.equal(res.components.reliability, 67);
  });

  it("enforces strictly non-overlapping Tier 1–4 bands and rationale on >5pt deviation", () => {
    assert.deepEqual(SOURCE_TIER_BANDS[1], { min: 90, max: 98, defaultScore: 94 });
    assert.deepEqual(SOURCE_TIER_BANDS[2], { min: 75, max: 89, defaultScore: 82 });
    assert.deepEqual(SOURCE_TIER_BANDS[3], { min: 55, max: 74, defaultScore: 65 });
    assert.deepEqual(SOURCE_TIER_BANDS[4], { min: 25, max: 54, defaultScore: 40 });

    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 89, rationale: "test rationale text" }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 90, rationale: "test rationale text" }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 1, reliabilityScore: 99, rationale: "test rationale text" }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 4, reliabilityScore: 24, rationale: "test rationale text" }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 89, rationale: null }).valid, false);
    assert.equal(validateTierReliability({ sourceTier: 2, reliabilityScore: 89, rationale: "Documented independent methodology and audit history." }).valid, true);
  });

  it("exposes provisional_uncalibrated metadata and exact demand relevance weights for 6×9 matrix", () => {
    assert.equal(SIGNAL_SCOPE_MATRIX_META.methodologyVersion, "signal_scope_weights_v1");
    assert.equal(SIGNAL_SCOPE_MATRIX_META.calibrationStatus, "provisional_uncalibrated");
    assert.equal("mandate_or_spend" in SIGNAL_SCOPE_WEIGHTS_V1, false);
    assert.equal(Object.keys(SIGNAL_SCOPE_WEIGHTS_V1).length, 9);
    assert.equal(SIGNAL_SCOPE_WEIGHTS_V1.verified_spend.demand, 100);
    assert.equal(SIGNAL_SCOPE_WEIGHTS_V1.public_procurement.demand, 70);
    assert.equal(SIGNAL_SCOPE_WEIGHTS_V1.regulatory_mandate.demand, 50);
    assert.equal(SIGNAL_SCOPE_WEIGHTS_V1.pricing_benchmark.demand, 35);
    assert.equal(SIGNAL_SCOPE_WEIGHTS_V1.pricing_benchmark.startup_cost, 95);
    assert.equal(SIGNAL_SCOPE_WEIGHTS_V1.pricing_benchmark.competition, 85);

    for (const row of Object.values(SIGNAL_SCOPE_WEIGHTS_V1)) {
      assert.equal(Object.keys(row).length, 6);
      for (const score of Object.values(row)) {
        assert.ok(score >= 0 && score <= 100);
      }
    }
  });

  it("allows downgrade-only evaluation override with mandatory reason and rejects silent upgrades", () => {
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
        overrideReason: "",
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
```
