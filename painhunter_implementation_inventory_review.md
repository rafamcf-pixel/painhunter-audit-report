# PainHunter — Read-Only Implementation Inventory & Proposed Execution Sequence *(Rev. 5 Baseline — Corrected Report)*

> [!IMPORTANT]
> **STRICT READ-ONLY REVIEW REPORT — IMPLEMENTATION NOT STARTED**
> - **Baseline Specification:** Rev. 5 ([painhunter_pre_scale_remediation_plan_v5.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_pre_scale_remediation_plan_v5.md))
> - **Read-Only Status:** Zero PainHunter project files, application code, SQL migrations, tests, configuration, or database state have been modified.
> - **Authorized Scope (Only After Approval):** Local implementation of **`R1`, `R2`, `R3`**, and **`R5 State A`** (local test preparation only) + mandatory **Verified Spend Applicability Guard** (TDD tests written **first**).
> - **Explicitly Deferred:** **`R4`** (5-stage pipeline tables, `pg_trgm`, CSV bulk importer, `/admin/pipeline`, `'in_review'` workflow status).
> - **Safety Boundaries:** No Supabase connection, no hosted migrations, no Docker SQL execution (`State B` NOT authorized), no paid APIs/subscriptions/hosting (`\$0` permanent external data/API policy), all **16 dossiers remain drafts**, **Sample Slots 1 & 2 remain inactive**, and all prior audit/plan revisions (**Rev. 2–Rev. 5**) remain untouched.
> - **Report Date:** January 1, 2027

---

## Report Revision Change Log (Prior Inventory → Corrected Inventory)

| # | Reviewer Correction | Fix Applied in This Report |
| :-: | :--- | :--- |
| **1** | **Strict `demand_proof_level` enum compliance** | Removed all invented values (`indirect_spend_proxy`, `obligation_and_indirect_spend_proxy`, `no_applicable_spend`). Uses **strictly** the **8 approved Rev. 5 values** only; disqualified spend reasons are stored separately in `applicability_failed_reasons[]`. |
| **2** | **Geography applicability correction** | Removed acceptance of `parent_region_match` (`MENA`) as proof for a `DZ`-specific opportunity. Only **`direct_match`** qualifies for `'verified_private_spend'`. Added explicit negative tests for `MENA → DZ`, `GLB → DZ`, and `EU/US → GB/DZ`. |
| **3** | **Test count reconciliation (20 vs. 21)** | Reconciled into an exact, individually listed set of **24 unique Verified Spend Applicability Guard tests (`VSG-01` through `VSG-24`)** — zero duplicates, zero missing cases, matching every reference in this report. |
| **4** | **TDD execution order** | Added explicit **Red → Green TDD Matrix** showing which tests are written first, why they fail, which exact implementation phase makes them pass, and explicitly forbidding dummy fallbacks or invented enum values. |
| **5** | **Exact file inventory (32 vs. 34)** | Ungrouped **every single file** onto its own row: **`36` exact existing files to modify** + **`11` exact new files to create** = **`47` total file actions** (separate tables, exact paths, assigned phase). |

---

## 1. Strict `demand_proof_level` Enum & Precedence Rule

**Only the 8 approved Rev. 5 values are permitted.** No other enum value may be introduced anywhere in TypeScript, SQL, tests, or UI without explicit founder approval:

1. `'verified_private_spend'` — ≥1 active, legally cleared (`effective_commercial_ok = true`), `claim_verified`, `signal_scope = 'verified_spend'` supporting origin that passes **all** Verified Spend Applicability Guard checks (Section 4).
2. `'public_procurement_only'` — ≥1 active, legally cleared, `claim_verified`, `public_procurement` supporting origin (never converted into `'verified_private_spend'`).
3. `'obligation_and_pain_no_spend'` — ≥1 qualifying `regulatory_mandate` **AND** ≥1 qualifying `pain_signal` (and no qualifying spend proof).
4. `'obligation_only'` — ≥1 qualifying `regulatory_mandate` only.
5. `'pain_signal_only'` — ≥1 qualifying `pain_signal` only.
6. `'offered_price_only'` — ≥1 qualifying `pricing_benchmark` only (offered price ≠ sales or WTP).
7. `'interest_or_macro_only'` — ≥1 qualifying `market_size_only` or `interest_only` only.
8. `'no_evidence'` — default when zero qualifying supporting origins remain.

**Separate Disqualification Tracking (Never New Enum Values):**
When a `verified_spend` source fails applicability (e.g., budget allocation, forecast, aggregate payment volume/GMV, missing/adjacent/mismatched buyer segment, regional/global/missing/mismatched geography, missing/stale period, or unverified factual status), it is **disqualified from granting `'verified_private_spend'`**. Its failure code(s) are recorded in a separate **`applicability_failed_reasons TEXT[]`** field (plus `disqualified_spend_source_count INTEGER`), while `demand_proof_level` resolves strictly from the **remaining qualifying evidence** using only the 8 approved values above (defaulting to `'no_evidence'` if none qualify).

---

## 2. Existing Implementation vs. Missing Implementation Matrix

| Capability / Component | Current Status | Existing Implementation (Exact File / Table) | Missing Under Rev. 5 + Applicability Guard | Target Phase |
| :--- | :---: | :--- | :--- | :---: |
| **Six DNA Dimensions & Unweighted Mean** | **Implemented** | `src/lib/domain/constants.ts`, `src/lib/scoring/dna.ts`, `dna_evaluations` + `dimension_scores` (`20261231180000_initial_schema.sql`) | `completenessRatio` & `compareDnaCompleteness()` helpers; DB-level `recompute_evaluation_dna_totals()` sync guard (`FIX-01`). | `R2` |
| **URL Normalization & Deduplication** | **Not Implemented** | Regex `^https?://` in `src/lib/validation/schemas.ts` & DB `CHECK` only | `safeNormalizeUrl()` (preserving `url`, non-root trailing `/`, semantic query params, `#/`/`#!` routes), `normalized_url`, `normalization_status`, partial `UNIQUE (opportunity_id, normalized_url) WHERE is_active = true`. | `R1` |
| **Market Taxonomy (`GLB`, `EU`, `MENA` + 11 countries)** | **Partial** | `public.countries` (14 rows), `TARGET_MARKETS` in `constants.ts` | `market_scope_type` (`global`/`region`/`country`), `is_active`, and `is_valid_market_coverage(TEXT[])` trigger validation for `evidence_sources.market_coverage` & `spend_geography`. | `R1` |
| **Effective Source Licensing (Deny Always Wins)** | **Partial (Unsafe Default)** | `data_source_configs.commercial_ok` (`DEFAULT true` — unsafe!), `license_summary`, `evidence_sources.license_note` (UI hardcodes `null` at `opportunity-editor.tsx:159`) | `evidence_sources.is_paid`, `commercial_ok DEFAULT false`, `license_status`, `license_url`, `tos_url`, `attribution_required`/`attribution_text`, `content_storage_permission`, `max_cache_days`, `access_conditions`, `collection_method`, `last_terms_verified_at`/`terms_verified_at`, `data_source_zero_cost_and_legal_gate` CHECK, storage trigger, `resolve_effective_source_license()` (14-row truth table). | `R1` |
| **Permanent `\$0` Data Policy & Adapter Registry** | **Partial (Needs Cleanup)** | `ADAPTER_REGISTRY` (`src/lib/datasources/adapter.ts:64-89`), `supabase/seed/taxonomy_and_plans.sql:157-189`, `src/lib/ai/adapter.ts:10`, `src/app/analyze/page.tsx` | Legacy paid placeholders (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) must be flagged `is_paid = true`, `is_enabled = false`, `license_status = 'paid_excluded'` and removed as planned dependencies. | `R1` / `R3` |
| **Non-Overlapping Source Tiers & Reliability** | **Not Implemented** | Only 8 `source_type` enum values on `evidence_sources` | `source_tier` (`1–4`), `reliability_score` with strictly non-overlapping CHECK (`90–98` / `75–89` / `55–74` / `25–54`), mandatory `reliability_rationale` on `>5`-pt deviation from tier midpoint. | `R1` |
| **Signal Scope (`6×9` Matrix) & Spend Separation** | **Not Implemented** | None (`data_status` exists only on `dimension_scores`) | `signal_scope` (9 scopes separating `regulatory_mandate`, `public_procurement`, `verified_spend`; `mandate_or_spend` banned; `pricing_benchmark.demand = 35`), `evidence_classification`, `provisional_uncalibrated` metadata, and spend metadata/applicability fields. | `R1` / `R2` |
| **Verified Spend Applicability Guard** | **Not Implemented** | None | Strict guard requiring completed spend + `direct_match` buyer + **`direct_match` geography (regional ≠ country)** + `current_relevant` period + `claim_verified` + licensed; separates failed reasons from the strict 8-value `demand_proof_level` enum. | `R2` *(TDD Phase 1)* |
| **Split HTTP Reachability vs. Factual Verification** | **Not Implemented** | Single conflated `verification_status` (`verified`/`partial`/`unverified`/`broken`) | `reachability_status` (`403`/`429`/`5xx`/timeout/WAF ≠ broken), `factual_verification_status` (`200` ≠ verified), `http_status`, `last_checked_at`, `last_verified_at`, `verified_by`, `needs_manual_check`, `reachability_fail_count`, `manual_access_confirmed`, `manual_access_note`. | `R1` |
| **Evidence Independence & Syndication** | **Not Implemented** | None | `origin_group_key`, `source_relationship`, `publisher_domain`, canonical origin-group collapsing. | `R1` / `R2` |
| **Contradiction Tracking & Historical Versions** | **Not Implemented** | `PATCH` overwrites `evidence_sources`; `DELETE` hard-deletes & cascades `score_evidence_links` | `stance`, `is_material`, `claim_key` on `score_evidence_links`; `conflict_status`/`conflict_note` on `evidence_sources`; immutable `evidence_source_versions` (`ON DELETE RESTRICT`) and soft-retire fields. | `R1` |
| **Zero-Safe Confidence Engine** | **Not Implemented** | Hardcoded `overallConfidence: "medium"` & `marketSizeConfidence: "medium"` in `opportunity-editor.tsx:96,100` | `src/lib/scoring/confidence.ts` (separate from DNA Completeness, 6 zero-support/evidence states, profile-based freshness, `date_disclosure`, strict 8-value `demand_proof_level`, downgrade-only override with `override_reason`). | `R2` |
| **Ordinary Publish vs. Sample Slot Gates** | **Partial (UI-Hint Only)** | `src/lib/admin/quality.ts`; `sample-slot/route.ts:50-58` checks only `status === 'published'` | Server (`422`) + DB trigger (`trg_opportunities_enforce_publish_and_slots`) enforcing ordinary publish vs. stricter Sample Slot rules (`6/6` preferred; 6-condition `5/6` exception with `sample_exception_*`; manual-access confirmation for `403`/`429` primary material sources). | `R2` |
| **Atomic Admin RPCs & Audit** | **Not Implemented** | Non-atomic multi-step writes in `evaluation/route.ts:54-108`, `sample-slot/route.ts:60-79`, `opportunities/[id]/route.ts:102-119`; `audit.ts:19-22` swallows errors | 4 single-transaction PostgreSQL RPCs writing `admin_audit_logs` atomically; standalone `audit.ts` returns `{ ok, error }`. | `R2` |
| **Health RPC Redaction & SQL Hygiene** | **Partial** | `get_public_sample_health()` granted to all `authenticated` users (leaks draft slugs) while `/api/health:26` calls it anonymously and gets `null` | Lock `get_public_sample_health()` to `is_admin()`; add redacted `get_public_sample_status()`; pin `SET search_path = public` on remaining 3 triggers; Zod UUID check on `DELETE evidenceId` & all `[id]` params. | `R1` / `R2` |
| **SQL-Side Pagination & Transparent Ranking** | **Not Implemented** | Unpaginated `get_discovery_preview_opportunities()` + JS filtering in `finder.ts`; `finder.ts:186` `50` fallback; unpaginated `GET /api/admin/opportunities` | `search_discovery_preview_opportunities(...)` (FTS + hierarchical filters + exact 6-level ranking with `NULLS LAST`), `admin_list_opportunities(...)`, UI `"How results are ranked"` disclosure. | `R3` |
| **Option A Pricing Copy (No Paid AI Promises)** | **Needs Update** | `constants.ts:225-296` (`aiEvalLimit`, `aiEvalScopeLabel`, `"custom AI evaluations"`), `pricing/page.tsx:60,107`, `page.tsx:160`, `login/page.tsx:8`, `requirement-finder.tsx:407,444` | Option A copy + locked caps: **Founding Pass (`\$39`/90d): `2` priority research requests/90d** · **Starter (`\$19/mo`): `0` custom requests** (queue voting) · **Pro (`\$49/mo`): `2` priority research requests/mo**. | `R3` |
| **Admin UI Completeness** | **Partial** | Basic draft create, status change, slot select, 6-DNA input, evidence Add/Delete | Evidence Edit (`PATCH`), soft-retire, version history viewer, `score_evidence_links` editor, spend/applicability form, `reliability_rationale`, `origin_group_key`, `manual_access_confirmed`, licensing fields, `5/6` Sample exception form, country notes editor, search/pagination, blocker locks on `Publish`. | `R3` |
| **5-Stage Pipeline & CSV Importer** | **Deferred (`R4`)** | None | **Explicitly NOT in scope.** Only nullable `external_observation_id` + `collection_method` hooks included in `M1`. | **Deferred (`R4`)** |
| **RLS Verification** | **State A (Partial Legacy Draft)** | `supabase/tests/rls_security.sql` (legacy baseline, **never executed**) | Expand to 20 checks (`STATE A PREPARED — NOT EXECUTED`). **State B = NOT RUN; State C = NOT RUN.** | `R5 State A` |

---

## 3. Exact File Inventory (Ungrouped — One File Per Row)

### A. Existing Files to Modify — **`36` Exact Files**

| # | Exact File Path | Assigned Phase | Tier | Planned Modification Summary |
| :-: | :--- | :---: | :---: | :--- |
| 1 | `src/lib/domain/constants.ts` | Phase 2 | `R1 / R3` | Rev. 5 enums (incl. strict 8-value `demand_proof_level`, 9 `signal_scope`s, non-overlapping Tiers 1–4, `spend_kind`, applicability enums), Option A `COMMERCIAL_PLANS` with locked caps, extended preview types. |
| 2 | `src/lib/validation/schemas.ts` | Phase 2 | `R1` | `UuidSchema`, market taxonomy validator, Tier 1–4 band + `reliability_rationale`, licensing/access/collection, spend/applicability, split reachability/factual schemas. |
| 3 | `src/lib/datasources/adapter.ts` | Phase 2 | `R1` | Remove paid placeholders (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) as planned dependencies; keep strictly `\$0` approved source slots. |
| 4 | `src/lib/ai/adapter.ts` | Phase 2 | `R1` | Remove paid Gemini tier comments; align `RetrievedSourceSnippet` with Rev. 5 fields *(no live AI calls)*. |
| 5 | `src/lib/scoring/dna.ts` | Phase 3 | `R2` | Preserve exact raw unweighted DNA mean; add `completenessRatio` & `compareDnaCompleteness()`. |
| 6 | `src/lib/admin/audit.ts` | Phase 3 | `R2` | Return explicit `{ ok: boolean; error?: string }` instead of swallowing audit insert errors. |
| 7 | `src/lib/admin/quality.ts` | Phase 3 | `R2` | Sync ordinary publish vs. stricter Sample Slot gates (`6/6` standard + 6-condition `5/6` exception), spend/applicability checks, deny-wins licensing, tier/reliability completeness, `claim_refuted`/conflict blockers, confirmed broken primary material source, non-blocking `403`/`429`/timeout. |
| 8 | `src/lib/admin/schemas.ts` | Phase 3 | `R2` | Tighten `evidenceLinks[].dimension` to `DnaDimensionSchema`; add `stance`/`isMaterial`/`claimKey`, spend/applicability, tier/rationale, `originGroupKey`/`sourceRelationship`, `manualAccess*`, licensing, `sampleException`, downgrade-only override. |
| 9 | `src/lib/matching/finder.ts` | Phase 3 | `R2 / R3` | Exact 6-level ranking order; remove `50` fallback (`NULLS LAST`); attach `tieBreakNote`. |
| 10 | `supabase/seed/taxonomy_and_plans.sql` | Phase 4 | `R1 / R3` | Add `market_scope_type`; flag legacy paid adapters `is_paid = true, is_enabled = false, license_status = 'paid_excluded'`; update `plans` descriptions (no AI eval promise; zero opportunities seeded). |
| 11 | `src/lib/supabase/repository.ts` | Phase 5 | `R3` | Switch `fetchDiscoveryPreviews()` to paginated `search_discovery_preview_opportunities(...)` RPC with honest empty fallback. |
| 12 | `src/app/api/health/route.ts` | Phase 5 | `R2` | Call redacted `get_public_sample_status()` (zero slugs/titles leaked). |
| 13 | `src/app/api/match/route.ts` | Phase 5 | `R3` | Add `page`, `pageSize` (max `50`), `categorySlug`, `totalCount`, `aiApiCalled: false`, separated `overallConfidence`, `completeness`, `demandProofLevel`. |
| 14 | `src/app/api/admin/taxonomy/route.ts` | Phase 5 | `R1 / R3` | Return/accept `market_scope_type` & `is_active` for `countries`. |
| 15 | `src/app/api/admin/opportunities/route.ts` | Phase 5 | `R3` | Paginate `GET` via `admin_list_opportunities(...)`; update evidence selects. |
| 16 | `src/app/api/admin/opportunities/[id]/route.ts` | Phase 5 | `R2` | Validate UUID; route status & country updates via atomic RPCs; return `422` structured blockers. |
| 17 | `src/app/api/admin/opportunities/[id]/evaluation/route.ts` | Phase 5 | `R2` | Validate UUID; compute zero-safe confidence + strict 8-value `demand_proof_level` + Verified Spend Applicability Guard; call atomic `admin_save_dna_evaluation` RPC. |
| 18 | `src/app/api/admin/opportunities/[id]/evidence/route.ts` | Phase 5 | `R1 / R2` | Validate UUID (incl. `DELETE` query param); enforce storage permission, tier/rationale, spend metadata; `409` on active normalized URL dupe; soft-retire into `evidence_source_versions`. |
| 19 | `src/app/api/admin/opportunities/[id]/sample-slot/route.ts` | Phase 5 | `R2` | Validate UUID; enforce `6/6` standard or 6-condition `5/6` exception + manual-access confirmation; call atomic `admin_assign_sample_slot` RPC (`422` if ineligible). |
| 20 | `src/app/pricing/page.tsx` | Phase 6 | `R3` | Option A copy + locked request caps (`2/90d`, `0`, `2/mo`); remove `"custom AI evaluations"`. |
| 21 | `src/app/analyze/page.tsx` | Phase 6 | `R3` | Reframe as `\$0` free-open-data & structured research registry; remove paid API placeholders as planned deps. |
| 22 | `src/app/page.tsx` | Phase 6 | `R3` | Remove `"AI evaluations"` text (`L160`). |
| 23 | `src/app/login/page.tsx` | Phase 6 | `R3` | Remove `"AI evaluations"` text (`L8`). |
| 24 | `src/app/methodology/page.tsx` | Phase 6 | `R3` | Document `regulatory_mandate`/`public_procurement`/`verified_spend` + applicability guard (`direct_match` geography), Tier 1–4 non-overlapping bands, `provisional_uncalibrated` `6×9` matrix, separate Confidence vs. Completeness, and 6-level ranking order. |
| 25 | `src/components/requirement-finder.tsx` | Phase 6 | `R3` | Remove `"custom AI evaluations"` copy (`L407`, `L444`); add `"How results are ranked"` disclosure + pagination controls. |
| 26 | `src/components/opportunity-preview-card.tsx` | Phase 6 | `R3` | Display `% Match`, `Sample`/`Preview`, `Overall DNA`, `DNA Completeness`, `Evidence Confidence`, strict 8-value `demand_proof_level` tag, `5/6` Sample exception disclosure, and tie-break label. |
| 27 | `src/components/dna-hexagon-chart.tsx` | Phase 6 | `R3` | Add dashed/hollow missing-axis visual marker alongside existing caption/tooltip. |
| 28 | `src/components/admin/taxonomy-manager.tsx` | Phase 6 | `R3` | Display `market_scope_type` (`Global` / `Region` / `Country`) badge. |
| 29 | `src/app/admin/page.tsx` | Phase 6 | `R3` | Query updated columns for overview health & quality warnings. |
| 30 | `src/app/admin/opportunities/page.tsx` | Phase 6 | `R3` | Use paginated `admin_list_opportunities(...)` + pass readiness/exception fields. |
| 31 | `src/app/admin/opportunities/[id]/page.tsx` | Phase 6 | `R3` | Pass confidence, `demand_proof_level`, `applicability_failed_reasons`, spend metadata, licensing, tier, reachability, versions & exception data. |
| 32 | `src/components/admin/opportunities-manager.tsx` | Phase 6 | `R3` | Search, pagination, blocker locks on `Publish`, `5/6` Sample Slot exception form/fields. |
| 33 | `src/components/admin/opportunity-editor.tsx` | Phase 6 | `R3` | Remove hardcoded `"medium"` (`L96`, `L100`) & `licenseNote: null` (`L159`); add live confidence/state breakdown (+ downgrade-only override), `demand_proof_level` & `applicability_failed_reasons`, evidence Edit/soft-retire/version viewer, spend/applicability form, `reliability_rationale`, `origin_group_key`/`source_relationship`, split reachability/factual + `manual_access_confirmed`, licensing fields, `score_evidence_links` editor, country notes editor. |
| 34 | `tests/core.test.ts` | Phase 3 | `R2 / R3` | Update fixtures; add exact 6-level ranking, `NULLS LAST`, and Option A pricing copy assertions. |
| 35 | `tests/admin.test.ts` | Phase 3 | `R2 / R3` | Update fixtures for split verification/tier/spend fields & ordinary vs. `6/6`/`5/6`-exception Sample Slot assertions. |
| 36 | `supabase/tests/rls_security.sql` | Phase 7 | `R5A` | Expand to 20 checks (`STATE A PREPARED — NOT EXECUTED`). |

### B. New Files to Create — **`11` Exact Files**

| # | Exact File Path | Assigned Phase | Tier | Purpose |
| :-: | :--- | :---: | :---: | :--- |
| 1 | `tests/confidence.test.ts` | Phase 1 *(TDD Red)* | `R2` | All **24 VSG tests**, 14 Rev. 5 worked examples, zero-support states, Tier 1–4 non-overlap, provisional `6×9` matrix tests. |
| 2 | `tests/licensing.test.ts` | Phase 2a *(TDD Red)* | `R1` | All **14 deny-wins truth-table rows** + storage permission checks. |
| 3 | `tests/url-and-gates.test.ts` | Phase 2a *(TDD Red)* | `R1 / R2` | Safe URL normalization, market taxonomy (`GLB`/`EU`/`MENA` + 11 countries), reachability vs. factual separation, ordinary publish vs. `6/6`/`5/6`-exception Sample Slot gates. |
| 4 | `src/lib/validation/url.ts` | Phase 2b | `R1` | `safeNormalizeUrl()` preserving `url`, non-root trailing `/`, semantic query params, `#/`/`#!` routes. |
| 5 | `src/lib/licensing/resolve.ts` | Phase 2b | `R1` | Deny-always-wins `resolveEffectiveSourceLicense()` mirroring SQL logic. |
| 6 | `src/lib/scoring/confidence.ts` | Phase 3 | `R2` | Zero-safe Evidence Confidence engine, strict 8-value `demand_proof_level` resolver, **Verified Spend Applicability Guard**, provisional `6×9` matrix (`calibration_status = 'provisional_uncalibrated'`). |
| 7 | `supabase/audit/pre_migration_evidence_audit.sql` | Phase 4 | `R1` | Read-only Step 0 pre-migration audit SQL *(not executed)*. |
| 8 | `supabase/migrations/20270101000000_zero_cost_licensing_evidence.sql` | Phase 4 | `R1 (M1)` | Market taxonomy, safe URLs, deny-wins licensing, non-overlapping Tiers 1–4, split scopes + spend/applicability columns, split verification, `evidence_source_versions`, `score_evidence_links`, `search_path` pins, `external_observation_id` R4 hook. |
| 9 | `supabase/migrations/20270101000100_confidence_and_publish_gates.sql` | Phase 4 | `R2 (M2)` | Confidence/completeness/strict 8-value `demand_proof_level`/`applicability_failed_reasons`/`evidence_state`/`methodology_version` columns, `sample_exception_*`, `recompute_evaluation_dna_totals()`, `get_opportunity_publish_blockers()`, `trg_opportunities_enforce_publish_and_slots`. |
| 10 | `supabase/migrations/20270101000200_atomic_admin_rpcs_and_health.sql` | Phase 4 | `R2 (M3)` | 4 atomic Admin RPCs (incl. transactional audit logs), admin-locked `get_public_sample_health()`, redacted `get_public_sample_status()`. |
| 11 | `supabase/migrations/20270101000300_paginated_search_and_ranking.sql` | Phase 4 | `R3 (M4)` | `search_discovery_preview_opportunities(...)` (exact 6-level ranking + FTS + hierarchical filters + pagination) + `admin_list_opportunities(...)`. |

**Exact Total File Actions:** `36` existing files modified + `11` new files created = **`47` total files**.

### C. Files Explicitly Preserved / Untouched
- `supabase/migrations/20261231180000_initial_schema.sql`
- `supabase/migrations/20261231180100_rls_policies.sql`
- `supabase/migrations/20261231180200_hardening_and_sample_health.sql`
- `supabase/config.toml`
- `PAINHUNTER_READ_ONLY_AUDIT_FULL.md`
- All prior artifacts (`painhunter_mvp_plan.md`, `painhunter_intelligence_scale_plan.md`, `painhunter_opportunity_dossiers.md`, `painhunter_final_review_package.md`, Rev. 2, Rev. 3, Rev. 4, Rev. 5)
- All **16 draft dossiers** (never seeded, never published)
- All existing reports in `rafamcf-pixel/painhunter-audit-report`

---

## 4. Exact **24** Verified Spend Applicability Guard Test Cases (`VSG-01` – `VSG-24`)

Before assigning `demand_proof_level = 'verified_private_spend'`, an active, legally cleared (`effective_commercial_ok = true`), `claim_verified`, `signal_scope = 'verified_spend'` supporting origin must pass **all** checks — including **`geography_applicability = 'direct_match'`** (regional `MENA`/`EU` or global `GLB` coverage **never** proves demand for an individual country!).

| ID | Scenario | `signal_scope` / `spend_kind` | Buyer Appl. | Geography Appl. | Period Appl. | Expected `demand_proof_level` *(Strict 8 Values)* | Separate `applicability_failed_reasons[]` | Qualifies as `verified_private_spend`? |
| :-: | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :---: |
| **VSG-01** | Completed B2B purchase matching target SME buyer, country (`DZ`→`DZ`), current period | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | `'verified_private_spend'` | `[]` | **YES** |
| **VSG-02** | Paid subscriptions matching target buyer, country, current period | `verified_spend` / `paid_subscription` | `direct_match` | `direct_match` | `current_relevant` | `'verified_private_spend'` | `[]` | **YES** |
| **VSG-03** | Issued invoices (realized billing) matching target buyer, **exact target country** (`DZ`→`DZ`), current period | `verified_spend` / `issued_invoice` | `direct_match` | `direct_match` | `current_relevant` | `'verified_private_spend'` | `[]` | **YES** |
| **VSG-04** | Realized revenue for a **MENA-wide** opportunity backed by **MENA-wide** revenue data | `verified_spend` / `realized_revenue` | `direct_match` | `direct_match` *(MENA=MENA)* | `current_relevant` | `'verified_private_spend'` | `[]` | **YES** |
| **VSG-05** | Corporate/gov **budget allocation** (unspent) | `verified_spend` / `budget_allocation` | `direct_match` | `direct_match` | `current_relevant` | `'no_evidence'` | `['unspent_budget_allocation']` | **NO** |
| **VSG-06** | Market **forecast / projection** | `verified_spend` / `forecast` | `direct_match` | `direct_match` | `future_forecast` | `'no_evidence'` | `['forecast_not_realized_spend', 'future_forecast_period']` | **NO** |
| **VSG-07** | **Announced investment / MoU / pledge** | `verified_spend` / `announced_investment` | `direct_match` | `direct_match` | `current_relevant` | `'no_evidence'` | `['announced_investment_not_realized']` | **NO** |
| **VSG-08** | **Unspent grant / donor commitment** | `verified_spend` / `unspent_grant` | `direct_match` | `direct_match` | `current_relevant` | `'no_evidence'` | `['unspent_grant_allocation']` | **NO** |
| **VSG-09** | **Aggregate national online payment volume** (e.g., 391B DZD total) | `verified_spend` / `aggregate_payment_volume` | `direct_match` | `direct_match` | `current_relevant` | `'no_evidence'` | `['aggregate_payment_volume_not_product_wtp']` | **NO** |
| **VSG-10** | **Aggregate marketplace / sector GMV** | `verified_spend` / `aggregate_gmv` | `direct_match` | `direct_match` | `current_relevant` | `'no_evidence'` | `['aggregate_gmv_not_product_wtp']` | **NO** |
| **VSG-11** | Completed purchase, **missing buyer segment** (`null`) | `verified_spend` / `completed_purchase` | `missing` | `direct_match` | `current_relevant` | `'no_evidence'` | `['missing_buyer_segment']` | **NO** |
| **VSG-12** | Completed purchase, **adjacent buyer segment** (enterprise cited for micro-SME) | `verified_spend` / `completed_purchase` | `partial_adjacent` | `direct_match` | `current_relevant` | `'no_evidence'` | `['adjacent_buyer_segment_not_direct']` | **NO** |
| **VSG-13** | Completed purchase, **mismatched buyer segment** (B2C cited for B2B clinic SaaS) | `verified_spend` / `completed_purchase` | `mismatch` | `direct_match` | `current_relevant` | `'no_evidence'` | `['buyer_segment_mismatch']` | **NO** |
| **VSG-14** | Completed purchase, **missing geography** (`spend_geography = []`) | `verified_spend` / `completed_purchase` | `direct_match` | `missing` | `current_relevant` | `'no_evidence'` | `['missing_geography']` | **NO** |
| **VSG-15** | **`MENA` regional spend cited for Algeria-specific (`DZ`) opportunity** | `verified_spend` / `completed_purchase` | `direct_match` | `parent_region_match` | `current_relevant` | `'no_evidence'` | `['regional_coverage_not_country_specific']` | **NO** |
| **VSG-16** | **`GLB` global spend cited for Algeria-specific (`DZ`) opportunity** | `verified_spend` / `completed_purchase` | `direct_match` | `global_coverage_only` | `current_relevant` | `'no_evidence'` | `['global_coverage_not_country_specific']` | **NO** |
| **VSG-17** | **`US` (or `EU`) spend cited for `DZ`-only (or `GB`-only) opportunity** | `verified_spend` / `completed_purchase` | `direct_match` | `mismatch` | `current_relevant` | `'no_evidence'` | `['geography_mismatch']` | **NO** |
| **VSG-18** | Completed purchase, **missing period** (`spend_period = null`) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `missing` | `'no_evidence'` | `['missing_period']` | **NO** |
| **VSG-19** | Completed purchase, **historical/stale period** (e.g., FY 2019 in 2027) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `historical_stale` | `'no_evidence'` | `['stale_evaluation_period']` | **NO** |
| **VSG-20** | **Public-sector procurement award** with all fields direct/verified/licensed | `public_procurement` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | **`'public_procurement_only'`** | `[]` *(separate class; never private spend)* | **NO** |
| **VSG-21** | Completed purchase, **not `claim_verified`** (`unverified` or `partially_verified`) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | `'no_evidence'` | `['source_not_claim_verified']` | **NO** |
| **VSG-22** | Completed purchase, **uncleared effective license** (`effective_commercial_ok = false`) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | `'no_evidence'` | `['license_not_cleared']` | **NO** |
| **VSG-23** | Valid **`regulatory_mandate`** + disqualified `aggregate_payment_volume` | `regulatory_mandate` + `verified_spend` / `aggregate_payment_volume` | `direct_match` | `direct_match` | `current_relevant` | **`'obligation_only'`** *(no invented value!)* | `['aggregate_payment_volume_not_product_wtp']` | **NO** |
| **VSG-24** | Valid **`regulatory_mandate`** + valid **`pain_signal`** + disqualified spend (`missing_buyer_segment`) | `regulatory_mandate` + `pain_signal` + `verified_spend` | `missing` | `direct_match` | `current_relevant` | **`'obligation_and_pain_no_spend'`** | `['missing_buyer_segment']` | **NO** |

**Exact Total Verified Spend Applicability Guard Cases:** **`24` (`VSG-01` through `VSG-24`)** — `4` positive, `20` negative/fallback. Zero duplicates, zero missing cases, zero invented enum values.

---

## 5. TDD Red → Green Execution Order & Phase Dependencies

> **Strict TDD Rule:** Tests are written **before** their implementation module and run to verify the **expected Red failure** (missing module / unimplemented assertion). **No fallback values, dummy stubs returning passing answers, or invented enum values may be used to make invalid cases pass.**

### TDD Test-to-Implementation Matrix

| Test Suite | Written In (RED) | Expected Failure Reason When Written | Turned GREEN In |
| :--- | :---: | :--- | :---: |
| `tests/confidence.test.ts` (**24 VSG cases**, 14 Rev. 5 worked examples, zero-support states, Tier 1–4 non-overlap, provisional `6×9` matrix) | **Phase 1** | Imports missing `src/lib/scoring/confidence.ts` (and new types from `constants.ts` until Phase 2b). Existing `tests/core.test.ts` & `tests/admin.test.ts` remain green. | **Phase 3** (`confidence.ts`) |
| `tests/licensing.test.ts` (**14 deny-wins truth-table rows** + storage permission checks) | **Phase 2a** | Imports missing `src/lib/licensing/resolve.ts`. | **Phase 2b** (`licensing/resolve.ts`) |
| `tests/url-and-gates.test.ts` (URL normalization + market taxonomy + reachability/factual separation + publish/Sample Slot `6/6` & `5/6`-exception rules) | **Phase 2a** | Imports missing `src/lib/validation/url.ts` + new gate helpers in `src/lib/admin/quality.ts`. | **Phase 2b** (URL/taxonomy) & **Phase 3** (gates) |
| `tests/core.test.ts` & `tests/admin.test.ts` (updated fixtures + exact 6-level ranking, `NULLS LAST`, Option A pricing caps check, UUID validation) | **Phase 3** *(after Phase 2b types)* | New ranking / pricing / gate assertions fail against legacy implementations before update. | **Phase 3** (`finder.ts`, `quality.ts`, `schemas.ts`) |
| `supabase/tests/rls_security.sql` (**20 checks**, incl. VSG negative SQL check + `MENA → DZ` check) | **Phase 7** (**State A**) | **NOT EXECUTED** (no Docker/Supabase authorized). | **Deferred** (future State B / State C) |

### 7-Phase Execution Sequence

```mermaid
flowchart LR
    P1["Phase 1: TDD RED (confidence.test.ts)"] --> P2a["Phase 2a: TDD RED (licensing + url-and-gates tests)"]
    P2a --> P2b["Phase 2b: R1 Libs (constants, url, licensing, validation, adapters)"]
    P2b --> P3["Phase 3: R2 Engine & Gates GREEN (confidence, dna, audit, quality, finder)"]
    P3 --> P4["Phase 4: Local SQL Audit + M1–M4 + Seed (NOT Executed)"]
    P4 --> P5["Phase 5: R2–R3 API Routes & Repository"]
    P5 --> P6["Phase 6: R3 Public & Admin UI + Local Browser QA"]
    P6 --> P7["Phase 7: R5 State A SQL Test Prep & Final Audit"]
```

| Phase | Exact Verification Gate | Stop/Report Deliverables |
| :---: | :--- | :--- |
| **Phase 1** | `npm test` — confirm `confidence.test.ts` fails strictly as expected; existing 20 tests untouched/green. | Changed files, command, red baseline output. |
| **Phase 2a** | `npm test` — confirm `licensing.test.ts` & `url-and-gates.test.ts` fail strictly on missing modules. | Changed files, red baseline output. |
| **Phase 2b** | `npm test && npm run typecheck` — `licensing.test.ts` + URL/taxonomy portions GREEN; zero paid deps in adapters. | Changed files, pass/fail counts. |
| **Phase 3** | `npm test && npm run typecheck` — **100% GREEN** across all 5 unit suites (`confidence`, `licensing`, `url-and-gates`, `core`, `admin`). | Changed files, exact pass counts, strict 8-enum verification. |
| **Phase 4** | Static SQL review (timestamp order, zero `R4` tables, `search_path` pins, deny-wins SQL matches TS, `paid_excluded` seed, zero opportunities seeded). **Zero DB/Docker execution.** | Migration list, static review checklist. |
| **Phase 5** | `npm test && npm run typecheck && npm run build` — clean Next.js build across all routes, zero service-role refs. | Changed files, build output. |
| **Phase 6** | `npm test && npm run typecheck && npm run build` + local desktop (`1280×800`) & mobile (`390×844`) browser QA (public pages + `/admin` fail-closed). | Changed files, browser QA findings/fixes. |
| **Phase 7** | `npm test && npm run typecheck && npm run build` + static check of `rls_security.sql` + `git status` + secret scan + confirm 16 drafts untouched & `R4` deferred. | **State A = Complete**, **State B = NOT RUN**, **State C = NOT RUN**. |

---

## 6. `R5 State A` Test-Preparation Scope (20 SQL Checks — NOT Executed)

| State | Meaning | Status After Phase 7 |
| :--- | :--- | :---: |
| **State A — Local Test Preparation** | `supabase/tests/rls_security.sql` expanded & statically reviewed; **0 SQL executed**. | **Complete** |
| **State B — Local SQL Execution** | Isolated local Docker Postgres / Supabase CLI run (`BEGIN; ... ROLLBACK;`). | **NOT RUN** *(not authorized)* |
| **State C — Hosted Supabase RLS Verification** | Connected free hosted dev Supabase project with real GoTrue Auth/JWT/PostgREST. | **NOT RUN** *(not authorized)* |

All 20 planned checks in `supabase/tests/rls_security.sql`:
1. `get_public_sample_health()` unhealthy when Slot 2 is empty, draft, lacks 2 independent verified origins, or lacks `6/6` / valid `5/6` exception.
2. `anon` & ordinary `authenticated` blocked from `get_public_sample_health()`; `anon` succeeds on redacted `get_public_sample_status()` (zero slugs/titles).
3. `data_source_zero_cost_and_legal_gate` rejects enabling paid, `commercial_ok = false`, `unreviewed`, `unclear_excluded`, or null-terms-date configs.
4. `resolve_effective_source_license()` passes all **14 truth-table rows** (incl. `parent=false, source=true → false`).
5. Publish/slot trigger rejects `<4/6`, `0` verified, `claim_refuted`, `contradicted_no_support`, material `unresolved_conflict`, confirmed broken primary material source, missing `source_tier`/`reliability_score`, or `effective_commercial_ok = false`.
6. Ordinary publish **succeeds** for `claim_verified` source with temporary `403`/`429`; initial Sample Slot blocks until `manual_access_confirmed = true` + note is set (then succeeds).
7. Soft-retired non-material broken source (`is_active = false`) does not block publishing or Sample Slots.
8. `5/6` Sample Slot rejected unless all 6 exception fields pass (`high` conf, `>=2` independent verified origins, justification `>=30` chars).
9. Unpublishing Slot 1 auto-clears `is_public_sample = false, sample_slot = NULL`.
10. `trg_score_evidence_same_opp` rejects cross-opportunity `score_evidence_links`.
11. `evidence_source_versions` & `admin_audit_logs` block `UPDATE` and `DELETE` even for `admin`.
12. Unpaid `authenticated` blocked from writes on `saved_opportunities`, `comparison_sets`, `entitlements`, `usage_counters`, `evidence_sources`, `dna_evaluations`, `opportunities`.
13. Active duplicate normalized URL rejected; non-null `excerpt` rejected under `link_only`/`prohibited`.
14. `is_valid_market_coverage` accepts `['GLB','MENA','EU','DZ']`, rejects `['ZZ']` and `['DZ','DZ']`.
15. Atomic rollback: failing `admin_save_dna_evaluation` midway preserves prior `is_current = true` evaluation.
16. Paid user receives `0` `draft` rows via direct query & `search_discovery_preview_opportunities()`.
17. GoTrue `auth.users` fixture compatibility placeholder for future **State C** hosted run.
18. Non-overlapping `evidence_source_tier_reliability_band` rejects `tier=1, score=89` and `tier=2, score=90`.
19. Retired `mandate_or_spend` rejected by CHECK; `verified_spend`/`public_procurement` missing `spend_buyer_segment` or `spend_period` triggers publish blocker.
20. **Verified Spend Applicability Guard SQL check:** enforces **strict 8-value `demand_proof_level` enum**, rejects invented strings via CHECK constraint, rejects `aggregate_payment_volume`/`budget_allocation`/`forecast`/`missing_buyer_segment`/`MENA→DZ` regional coverage from producing `'verified_private_spend'`, and keeps `public_procurement` strictly `'public_procurement_only'`.

---

## 7. Risks, Blockers, Assumptions & Unresolved Technical Questions

| Category | Item | Severity | Mitigation |
| :--- | :--- | :---: | :--- |
| **Blocker (Deferred)** | **Live DB State Unverified:** No Supabase project connected; State B/C not authorized. | **High** *(pre-launch)* | Cannot claim SQL compiles or hosted RLS works until State B/C run later. |
| **Risk** | **TS ↔ SQL Logic Drift:** Licensing, applicability guard, and confidence rules exist in both TS and SQL RPCs. | **Medium** | Mirror identical 14 licensing + 24 VSG test cases across both suites; sync `methodology_version`. |
| **Risk** | **Local Browser QA Auth Limit:** Without Supabase, `/admin/**` renders fail-closed lock screens rather than authenticated forms. | **Medium** | Test pure logic via unit tests, public UI in local browser QA, and authenticated Admin after State C. |
| **Warning** | **`esbuild@0.28.2` postinstall script blocked** by `allowScripts` npm warning. | **Low** | `tsx` / `npm test` ran cleanly earlier; monitor during implementation. |
| **Assumption** | **Provisional `6×9` Signal-Scope Weights:** Expert-judgment defaults (`provisional_uncalibrated`), not empirically calibrated. | **Medium** | Disclosed on `/methodology` and versioned via `methodology_version = 'signal_scope_weights_v1'`. |
| **Unresolved Question** | **Hosted GoTrue `auth.users` Columns:** Extra defaults possibly needed in `rls_security.sql`. | **Low** | Verify during future State C run. |
| **Unresolved Question** | **`origin_group_key` Multilingual Convention:** Slug standard for Arabic/French/English reports of one release. | **Low** | Document in curator notes during Phase 6 (`R3`). |
| **Unresolved Question** | **Optional `PainHunter_Execution_Roadmap.xlsx`:** Still absent from workspace. | **Info** | Confirm later whether to upload or drop. |

---

## 8. Explicit Confirmation: `R4` Remains Deferred

NOT created or included in Phases 1–7:
- `ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates`
- `pg_trgm` extension or trigram indexes
- Admin CSV bulk importer (`POST /api/admin/pipeline/import-csv`)
- `/admin/pipeline` dashboard
- `'in_review'` workflow status on `opportunities.status`
- Automated scrapers or ingestion workers

Only two zero-overhead forward-compatibility fields appear in `M1`:
- `evidence_sources.collection_method`
- `evidence_sources.external_observation_id UUID NULL` *(plain nullable UUID, **no FK yet**)*

---

## 9. Stop Gate

Zero PainHunter source files were modified, zero tests were written, zero implementation commands were executed, and zero SQL was run. Waiting for explicit founder approval to start **Phase 1 (TDD tests first)**.
