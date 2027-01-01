# PainHunter — Read-Only Implementation Inventory & Proposed Execution Sequence *(Rev. 5 Baseline)*

> [!IMPORTANT]
> **STRICT READ-ONLY REVIEW REPORT — IMPLEMENTATION NOT STARTED**
> - **Baseline Specification:** Rev. 5 ([painhunter_pre_scale_remediation_plan_v5.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_pre_scale_remediation_plan_v5.md))
> - **Read-Only Status:** Zero PainHunter project files, application code, SQL migrations, configuration, or database state have been modified.
> - **Authorized Scope (Pending Approval to Start Phase 1):** Local implementation of **`R1`, `R2`, `R3`**, and **`R5 State A`** (local test preparation only) + mandatory **Verified Spend Applicability Guard** (TDD tests written **first**).
> - **Explicitly Deferred:** **`R4`** (5-stage pipeline tables, `pg_trgm`, CSV bulk importer, `/admin/pipeline`, `'in_review'` workflow status).
> - **Safety Boundaries:** No Supabase connection, no hosted migrations, no Docker SQL execution (`State B` NOT authorized), no paid APIs/subscriptions/hosting (`\$0` permanent external data/API policy), all **16 dossiers remain drafts**, **Sample Slots 1 & 2 remain inactive**, and all prior audit/plan revisions remain untouched.
> - **Report Date:** January 1, 2027 *(prepared for independent technical review)*

---

## 1. Existing Implementation vs. Missing Implementation Matrix

| Capability / Component | Current Status in Repo | Existing Implementation (Exact File / Table) | Missing Under Rev. 5 Baseline + Applicability Guard | Target Phase |
| :--- | :---: | :--- | :--- | :---: |
| **Six DNA Dimensions & Unweighted Mean** | **Implemented** | `src/lib/domain/constants.ts`, `src/lib/scoring/dna.ts`, `dna_evaluations` + `dimension_scores` (`20261231180000_initial_schema.sql`) | Missing `completenessRatio` & `compareDnaCompleteness()` helpers; missing DB-level `recompute_evaluation_dna_totals()` sync guard (`FIX-01`). | `R2` |
| **URL Normalization & Deduplication** | **Not Implemented** | Regex `^https?://` in `src/lib/validation/schemas.ts` & DB `CHECK` only | Missing `safeNormalizeUrl()` (preserving `url`, non-root trailing `/`, semantic query params, `#/` routes), `normalized_url`, `normalization_status`, and partial `UNIQUE (opportunity_id, normalized_url) WHERE is_active = true`. | `R1` |
| **Market Taxonomy (`GLB`, `EU`, `MENA` + 11 countries)** | **Partial** | `public.countries` (14 rows in `supabase/seed/taxonomy_and_plans.sql`), `TARGET_MARKETS` in `constants.ts` | Missing `market_scope_type` (`global`/`region`/`country`), `is_active`, and `is_valid_market_coverage(TEXT[])` trigger validation for `evidence_sources.market_coverage` & `spend_geography`. | `R1` |
| **Effective Source Licensing (Deny Always Wins)** | **Partial (Unsafe Default)** | `data_source_configs.commercial_ok` (`DEFAULT true` — unsafe!), `license_summary`, `evidence_sources.license_note` (UI hardcodes `null` at `opportunity-editor.tsx:159`) | Missing `evidence_sources.is_paid`, `commercial_ok DEFAULT false`, `license_status`, `license_url`, `tos_url`, `attribution_required`/`attribution_text`, `content_storage_permission`, `max_cache_days`, `access_conditions`, `collection_method`, `last_terms_verified_at`/`terms_verified_at`, `data_source_zero_cost_and_legal_gate` CHECK, storage trigger, and `resolve_effective_source_license()` (14-row truth table). | `R1` |
| **Permanent `\$0` Data Policy & Adapter Registry** | **Partial (Violated in Comments/Seeds)** | `ADAPTER_REGISTRY` in `src/lib/datasources/adapter.ts:64-89`, `supabase/seed/taxonomy_and_plans.sql:157-189`, `src/lib/ai/adapter.ts:10`, `src/app/analyze/page.tsx` | Legacy paid placeholders (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) still listed as planned/optional! Must be marked `is_paid = true`, `is_enabled = false`, `license_status = 'paid_excluded'` and removed as planned dependencies. | `R1` / `R3` |
| **Non-Overlapping Source Tiers & Reliability** | **Not Implemented** | Only 8 `source_type` enum values on `evidence_sources` | Missing `source_tier` (`1–4`), `reliability_score` with strictly non-overlapping CHECK (`90–98` / `75–89` / `55–74` / `25–54`), and mandatory `reliability_rationale` on `>5`-point deviation from tier midpoint. | `R1` |
| **Signal Scope (`6×9` Matrix) & Spend Separation** | **Not Implemented** | None (`data_status` exists only on `dimension_scores`) | Missing `signal_scope` (9 scopes separating `regulatory_mandate`, `public_procurement`, `verified_spend`; `mandate_or_spend` banned; `pricing_benchmark.demand = 35`), `evidence_classification`, `provisional_uncalibrated` metadata, and spend metadata (`spend_kind`, `spend_buyer_segment`, `buyer_segment_applicability`, `spend_amount_display`, `spend_geography`, `geography_applicability`, `spend_period`, `period_applicability`). | `R1` / `R2` |
| **Verified Spend Applicability Guard** | **Not Implemented** | None | Missing strict guard ensuring `'verified_private_spend'` is assigned **only** for actual completed purchases/subscriptions/invoices/realized revenue matching target buyer, geography, and period (blocking budgets, forecasts, announced investments, aggregate payment volume/GMV, public procurement, and missing buyer-segment applicability). | `R2` *(tests first!)* |
| **Split HTTP Reachability vs. Factual Verification** | **Not Implemented** | Single conflated `verification_status` (`verified`/`partial`/`unverified`/`broken`) | Missing `reachability_status` (`403`/`429`/`5xx`/timeout/WAF ≠ broken), `factual_verification_status` (`200` ≠ verified), `http_status`, `last_checked_at`, `last_verified_at`, `verified_by`, `needs_manual_check`, `reachability_fail_count`, `manual_access_confirmed`, `manual_access_note`. | `R1` |
| **Evidence Independence & Syndication** | **Not Implemented** | None | Missing `origin_group_key`, `source_relationship`, `publisher_domain`, and canonical origin-group collapsing. | `R1` / `R2` |
| **Contradiction Tracking & Historical Versions** | **Not Implemented** | `PATCH` overwrites `evidence_sources`; `DELETE` hard-deletes & cascades `score_evidence_links` | Missing `stance`, `is_material`, `claim_key` on `score_evidence_links`; missing `conflict_status`/`conflict_note` on `evidence_sources`; missing immutable `evidence_source_versions` (`ON DELETE RESTRICT`) and soft-retire (`is_active`, `superseded_by_id`, `retired_at`, `retired_reason`). | `R1` |
| **Zero-Safe Confidence Engine** | **Not Implemented** | Hardcoded `overallConfidence: "medium"` & `marketSizeConfidence: "medium"` in `opportunity-editor.tsx:96,100` | Missing `src/lib/scoring/confidence.ts` (separate from DNA Completeness, 6 zero-support/evidence states, profile-based freshness, `date_disclosure`, `demand_proof_level`, downgrade-only override with `override_reason`, 14 worked examples + guard cases). | `R2` |
| **Ordinary Publish vs. Sample Slot Gates** | **Partial (UI-Hint Only)** | `src/lib/admin/quality.ts` computes warnings; `sample-slot/route.ts:50-58` checks only `status === 'published'` | Missing server (`422`) + DB trigger (`trg_opportunities_enforce_publish_and_slots`) enforcing ordinary publish blockers vs. stricter Sample Slot rules (`6/6` preferred; 6-condition `5/6` exception with `sample_exception_*` columns; manual-access confirmation for `403`/`429` primary material sources). | `R2` |
| **Atomic Transactional Admin RPCs & Audit** | **Not Implemented** | Multi-step non-atomic writes in `evaluation/route.ts:54-108`, `sample-slot/route.ts:60-79`, `opportunities/[id]/route.ts:102-119`; `audit.ts:19-22` swallows errors | Missing 4 single-transaction PostgreSQL RPCs (`admin_save_dna_evaluation`, `admin_assign_sample_slot`, `admin_update_opportunity_countries`, `admin_transition_opportunity_status`) writing `admin_audit_logs` atomically; standalone `audit.ts` must return `{ ok, error }`. | `R2` |
| **Health RPC Redaction & SQL Hygiene** | **Partial** | `get_public_sample_health()` granted to all `authenticated` users (leaks draft slugs) while `/api/health:26` calls it anonymously and gets `null` | Lock `get_public_sample_health()` to `is_admin()`; add redacted `get_public_sample_status()` for `/api/health`; pin `SET search_path = public` on remaining 3 triggers; add Zod UUID validation to `DELETE evidenceId` and all `[id]` params. | `R1` / `R2` |
| **SQL-Side Pagination & Transparent Ranking** | **Not Implemented** | Unpaginated `get_discovery_preview_opportunities()` + JS filtering in `finder.ts`; `finder.ts:186` `50` fallback; unpaginated `GET /api/admin/opportunities` | Missing `search_discovery_preview_opportunities(...)` (FTS + `GLB`/`EU`/`MENA`/country + budget + exact 6-level ranking with `NULLS LAST`), `admin_list_opportunities(...)`, and UI `"How results are ranked"` + completeness/confidence/`demand_proof_level` disclosures. | `R3` |
| **Option A Pricing Copy (No Paid AI Promises)** | **Needs Update** | `constants.ts:225-296` (`aiEvalLimit`, `aiEvalScopeLabel`, `5 / 15 / 25 custom AI evaluations`), `pricing/page.tsx:60,107`, `page.tsx:160`, `login/page.tsx:8`, `requirement-finder.tsx:407,444` | Replace with Option A copy and locked caps: **Founding Pass (`\$39`/90d): `2` priority research requests/90d** · **Starter (`\$19/mo`): `0` custom requests (queue voting)** · **Pro (`\$49/mo`): `2` priority research requests/mo**. | `R3` |
| **Admin UI Completeness** | **Partial** | Basic draft create, status change, slot select, 6-DNA input, evidence Add/Delete | Missing evidence Edit (`PATCH`), soft-retire, version history viewer, `score_evidence_links` claim/stance/materiality editor, spend metadata & applicability form, `reliability_rationale`, `origin_group_key`, `manual_access_confirmed`, licensing fields, `5/6` Sample exception form, `opportunity_countries` notes editor, Admin search/pagination, blocker locks on `Publish`. | `R3` |
| **5-Stage Discovery Pipeline & CSV Importer** | **Deferred (`R4`)** | None | **Explicitly NOT in scope.** Only nullable `evidence_sources.external_observation_id` + `collection_method` forward-compatibility hooks included in `R1`. | **Deferred (`R4`)** |
| **RLS Verification** | **State A (Partial Legacy Draft)** | `supabase/tests/rls_security.sql` (legacy baseline script, **never executed**) | Expand to 20 checks covering all Rev. 5 rules + Verified Spend Applicability Guard negative check. **State B (local Docker SQL) = NOT RUN; State C (hosted Supabase) = NOT RUN.** | `R5 State A` |

---

## 2. Exact Project Files Affected by `R1`, `R2`, `R3`, and `R5 State A`

### A. Existing Files to Modify (32 Files)

| Phase / Tier | File Path | Exact Planned Change |
| :---: | :--- | :--- |
| **R1** | `src/lib/domain/constants.ts` | Add Rev. 5 enums/metadata (non-overlapping Tier 1–4, 9 `signal_scope`s replacing `mandate_or_spend`, `spend_kind`, applicability enums, `demand_proof_level`, `evidence_state`, `reachability_status`, `factual_verification_status`, `license_status`, `storage_permission`, `collection_method`, `freshness_profile`, `date_disclosure`, `source_relationship`, `market_scope_type`); update `COMMERCIAL_PLANS` to Option A with locked caps; extend `OpportunityPreview` & dimension score types. |
| **R1** | `src/lib/validation/schemas.ts` | Add `UuidSchema`, safe URL schema integration, market taxonomy validator, Tier 1–4 band + `reliability_rationale` checks, licensing/access/collection schemas, spend metadata & applicability schemas, split reachability/factual schemas. |
| **R1** | `src/lib/datasources/adapter.ts` | Remove `gemini_grounding`, `tavily_search`, and `commercial_seo_placeholder` as planned dependencies; keep strictly `\$0` approved source entries (`curated_research`, `world_bank_v2`, `openalex`, `official_open_data`). |
| **R1** | `src/lib/ai/adapter.ts` | Remove paid-tier Gemini references from docstrings/types; align `RetrievedSourceSnippet` with Rev. 5 fields *(no live AI calls)*. |
| **R1 / R3** | `supabase/seed/taxonomy_and_plans.sql` | Add `market_scope_type` (`global`/`region`/`country`); mark legacy paid adapters `is_paid = true, is_enabled = false, license_status = 'paid_excluded'`; update `plans` descriptions/metadata (remove AI eval promises; zero opportunities seeded). |
| **R1 / R3** | `src/app/api/admin/taxonomy/route.ts` | Return/accept `market_scope_type` and `is_active` for `countries` taxonomy (additive). |
| **R1 / R3** | `src/components/admin/taxonomy-manager.tsx` | Display `market_scope_type` (`Global` / `Region` / `Country`) badge cleanly beside the 14 approved markets. |
| **R2** | `src/lib/scoring/dna.ts` | Keep raw unweighted DNA mean unchanged; add `completenessRatio` & `compareDnaCompleteness()` helpers. |
| **R2** | `src/lib/admin/audit.ts` | Return explicit `{ ok: boolean; error?: string }` instead of swallowing audit insert failures. |
| **R2** | `src/lib/admin/quality.ts` | Sync `evaluateOpportunityQuality()` and `evaluateSampleHealthStrict()` with ordinary publish vs. stricter Sample Slot rules (`6/6` standard, 6-condition `5/6` exception), spend applicability, deny-wins licensing, tier/reliability completeness, `claim_refuted`/conflict blockers, confirmed broken primary material source, and temporary `403`/`429`/timeout non-blocking rule. |
| **R2** | `src/lib/admin/schemas.ts` | Tighten `evidenceLinks[].dimension` to `DnaDimensionSchema`; add `stance`, `isMaterial`, `claimKey`; add spend/applicability, tier/rationale, `originGroupKey`, `sourceRelationship`, `manualAccessConfirmed`/`Note`, licensing, `sampleException` (`5/6`), and downgrade-only confidence override schemas. |
| **R2 / R3** | `src/lib/matching/finder.ts` | Implement exact 6-level ranking order (`match_score`, `is_public_sample`, `overall_dna_score NULLS LAST`, `scored_dimensions_count` exact-tie only, `overall_confidence_score NULLS LAST`, `evaluated_at DESC NULLS LAST`); remove `50` fallback; attach `tieBreakNote`. |
| **R3** | `src/lib/supabase/repository.ts` | Switch `fetchDiscoveryPreviews()` to paginated `search_discovery_preview_opportunities(...)` RPC with honest empty fallback when Supabase is unconfigured. |
| **R2** | `src/app/api/health/route.ts` | Call redacted `get_public_sample_status()` (zero draft slugs/titles leaked). |
| **R3** | `src/app/api/match/route.ts` | Support `page`, `pageSize` (max `50`), `categorySlug`, paginated `totalCount`, `aiApiCalled: false`, separated `overallConfidence`, `completeness`, `demandProofLevel`. |
| **R3** | `src/app/api/admin/opportunities/route.ts` | Paginate `GET` via `admin_list_opportunities(...)`; update evidence selects. |
| **R2** | `src/app/api/admin/opportunities/[id]/route.ts` | Validate UUID; route status & country changes through atomic RPCs (`admin_transition_opportunity_status`, `admin_update_opportunity_countries`); return `422` structured blockers. |
| **R2** | `src/app/api/admin/opportunities/[id]/evaluation/route.ts` | Validate UUID; compute zero-safe confidence + `demand_proof_level` + Verified Spend Applicability Guard; call atomic `admin_save_dna_evaluation` RPC. |
| **R1 / R2** | `src/app/api/admin/opportunities/[id]/evidence/route.ts` | Validate UUID (including `DELETE` query param); enforce storage permission, tier/rationale, spend metadata; return `409` on active normalized URL dupe; soft-retire into `evidence_source_versions`. |
| **R2** | `src/app/api/admin/opportunities/[id]/sample-slot/route.ts` | Validate UUID; enforce `6/6` standard or 6-condition `5/6` exception + manual-access confirmation; call atomic `admin_assign_sample_slot` RPC (`422` if ineligible). |
| **R3** | `src/app/pricing/page.tsx` | Option A copy + locked request caps (`2/90d`, `0`, `2/mo`); remove `"custom AI evaluations"`. |
| **R3** | `src/app/analyze/page.tsx` | Reframe as `\$0` free-open-data & structured research registry; remove paid API placeholders as planned dependencies. |
| **R3** | `src/app/page.tsx` | Remove `"AI evaluations"` text (`L160`). |
| **R3** | `src/app/login/page.tsx` | Remove `"AI evaluations"` text (`L8`). |
| **R3** | `src/app/methodology/page.tsx` | Document split `regulatory_mandate` / `public_procurement` / `verified_spend` + Verified Spend Applicability Guard, non-overlapping Tier 1–4 bands, `provisional_uncalibrated` `6×9` matrix, separate Evidence Confidence vs. DNA Completeness, and exact 6-level ranking order. |
| **R3** | `src/components/requirement-finder.tsx` | Remove `"custom AI evaluations"` copy (`L407`, `L444`); add `"How results are ranked"` disclosure + pagination controls. |
| **R3** | `src/components/opportunity-preview-card.tsx` | Display `% Match`, `Sample`/`Preview`, `Overall DNA` (unweighted), `DNA Completeness`, `Evidence Confidence`, `demand_proof_level` tag, `5/6` Sample exception disclosure, and tie-break label. |
| **R3** | `src/components/dna-hexagon-chart.tsx` | Add dashed/hollow visual marker for missing axes alongside existing caption/tooltip. |
| **R3** | `src/app/admin/page.tsx`, `src/app/admin/opportunities/page.tsx`, `src/app/admin/opportunities/[id]/page.tsx` | Query updated columns / paginated RPC and pass confidence, spend, licensing, tier, reachability, and exception fields into Admin UI components. |
| **R3** | `src/components/admin/opportunities-manager.tsx` | Add search, pagination, blocker locks on `Publish`, and `5/6` Sample Slot exception form/fields. |
| **R3** | `src/components/admin/opportunity-editor.tsx` | Remove hardcoded `"medium"` (`L96`, `L100`) & `licenseNote: null` (`L159`); add live computed confidence/state breakdown (+ downgrade-only override), `demand_proof_level`, evidence Edit/soft-retire/version viewer, spend metadata & applicability fields, `reliability_rationale`, `origin_group_key`/`source_relationship`, split reachability/factual + `manual_access_confirmed`, licensing fields, `score_evidence_links` claim/stance/materiality editor, and country notes editor. |
| **R5A** | `supabase/tests/rls_security.sql` | Expand from legacy baseline to 20 checks (State A prepared — **NOT EXECUTED**). |
| **R1–R3** | `tests/core.test.ts`, `tests/admin.test.ts` | Update fixtures & add ranking, pricing-copy, and publish/sample-slot assertions. |

*(Count note: 34 existing files total if counting the 3 admin page files and 2 test files individually: 32 code/seed/SQL/UI rows with `admin/*` and `tests/*` grouped.)*

### B. New Files to Create (11 Files — Local Only)

| Phase / Tier | File Path | Purpose |
| :---: | :--- | :--- |
| **Phase 1 (TDD)** | `tests/confidence.test.ts` | Written **first** (red baseline): **all 20 Verified Spend Applicability Guard tests**, all 14 Rev. 5 worked examples, zero-support states, Tier 1–4 non-overlap, provisional `6×9` matrix tests. |
| **Phase 2 (`R1`)** | `src/lib/validation/url.ts` | Safe URL normalization (`safeNormalizeUrl`) preserving `url`, non-root trailing `/`, semantic query params, `#/`/`#!` routes. |
| **Phase 2 (`R1`)** | `src/lib/licensing/resolve.ts` | Deny-always-wins `resolveEffectiveSourceLicense()` mirroring SQL logic. |
| **Phase 2 (`R1`)** | `tests/licensing.test.ts` | All 14 deny-wins truth-table tests + storage permission checks. |
| **Phase 2 (`R1`)** | `tests/url-and-gates.test.ts` | URL normalization, market taxonomy (`GLB`/`EU`/`MENA`/11 countries), reachability vs. factual separation, ordinary publish vs. `6/6`/`5/6`-exception Sample Slot gates. |
| **Phase 3 (`R2`)** | `src/lib/scoring/confidence.ts` | Zero-safe Evidence Confidence engine, `demand_proof_level` resolver, **Verified Spend Applicability Guard**, and provisional `6×9` matrix (`calibration_status = 'provisional_uncalibrated'`). |
| **Phase 4 (`R1`)** | `supabase/audit/pre_migration_evidence_audit.sql` | Read-only Step 0 pre-migration audit SQL *(not executed)*. |
| **Phase 4 (`R1`)** | `supabase/migrations/20270101000000_zero_cost_licensing_evidence.sql` | **M1:** Taxonomy, safe URLs, deny-wins licensing, non-overlapping Tiers 1–4, split scopes + spend/applicability columns, split reachability/factual verification, `evidence_source_versions`, `score_evidence_links`, `search_path` pins, `external_observation_id` hook. |
| **Phase 4 (`R2`)** | `supabase/migrations/20270101000100_confidence_and_publish_gates.sql` | **M2:** Confidence/completeness/`demand_proof_level`/`evidence_state`/`methodology_version` columns, `sample_exception_*`, `recompute_evaluation_dna_totals()`, `get_opportunity_publish_blockers()`, `trg_opportunities_enforce_publish_and_slots`. |
| **Phase 4 (`R2`)** | `supabase/migrations/20270101000200_atomic_admin_rpcs_and_health.sql` | **M3:** 4 atomic Admin RPCs (incl. transactional audit logs), admin-locked `get_public_sample_health()`, redacted `get_public_sample_status()`. |
| **Phase 4 (`R3`)** | `supabase/migrations/20270101000300_paginated_search_and_ranking.sql` | **M4:** `search_discovery_preview_opportunities(...)` (exact 6-level ranking + FTS + hierarchical filters + pagination) + `admin_list_opportunities(...)`. |

### C. Files Explicitly Preserved / Untouched
- `supabase/migrations/20261231180000_initial_schema.sql`
- `supabase/migrations/20261231180100_rls_policies.sql`
- `supabase/migrations/20261231180200_hardening_and_sample_health.sql`
- `supabase/config.toml`
- `PAINHUNTER_READ_ONLY_AUDIT_FULL.md`
- All prior artifacts in the conversation artifact directory (`painhunter_mvp_plan.md`, `painhunter_intelligence_scale_plan.md`, `painhunter_opportunity_dossiers.md`, `painhunter_final_review_package.md`, Rev. 2, Rev. 3, Rev. 4, Rev. 5)
- All **16 draft dossiers** (never seeded, never published)
- All existing files in `rafamcf-pixel/painhunter-audit-report`

---

## 3. Complete Verified Spend Applicability Guard Test Cases *(TDD — Written First)*

Before assigning `demand_proof_level = 'verified_private_spend'`, an active, legally cleared (`effective_commercial_ok = true`), `claim_verified`, `signal_scope = 'verified_spend'` supporting origin must pass **all** applicability checks. Missing, indirect, unspent, aggregate, public-sector, or mismatched evidence **must** downgrade explicitly and attach `applicability_failed_reasons[]`.

| Test ID | Scenario | `signal_scope` / `spend_kind` | `buyer_segment` Applicability | `geography` Applicability | `period` Applicability | Expected `demand_proof_level` | Must Pass `verified_private_spend`? |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| **VSG-01** | Completed B2B purchases matching target SME buyer, market & current period | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | `'verified_private_spend'` | **YES** |
| **VSG-02** | Paid subscriptions with named buyer cohort, direct market & current period | `verified_spend` / `paid_subscription` | `direct_match` | `direct_match` | `current_relevant` | `'verified_private_spend'` | **YES** |
| **VSG-03** | Issued invoices (realized billing) matching buyer, parent region (`MENA` for `DZ`) & current period | `verified_spend` / `issued_invoice` | `direct_match` | `parent_region_match` | `current_relevant` | `'verified_private_spend'` | **YES** *(with region caveat)* |
| **VSG-04** | Realized revenue for direct target product/service, matching market & period | `verified_spend` / `realized_revenue` | `direct_match` | `direct_match` | `current_relevant` | `'verified_private_spend'` | **YES** |
| **VSG-05** | Government/corporate **budget allocation** (unspent) | `verified_spend` / `budget_allocation` | `direct_match` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: unspent budget)* | **NO** |
| **VSG-06** | Market **forecast / projection** (not completed spend) | `verified_spend` / `forecast` | `direct_match` | `direct_match` | `future_forecast` | `'interest_or_macro_only'` *(reason: forecast ≠ spend)* | **NO** |
| **VSG-07** | **Announced investment / pledge** (MoU, funding press release) | `verified_spend` / `announced_investment` | `direct_match` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: announced ≠ realized)* | **NO** |
| **VSG-08** | **Unspent grant / donor commitment** | `verified_spend` / `unspent_grant` | `direct_match` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: unspent grant)* | **NO** |
| **VSG-09** | **Aggregate national e-payment volume** (e.g., total online payments 391B DZD) | `verified_spend` / `aggregate_payment_volume` | `direct_match` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: aggregate volume ≠ product WTP)* | **NO** |
| **VSG-10** | **Aggregate marketplace / sector GMV** | `verified_spend` / `aggregate_gmv` | `direct_match` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: aggregate GMV ≠ product WTP)* | **NO** |
| **VSG-11** | Completed purchase, **missing buyer segment** (`buyer_segment = null` or `'missing'`) | `verified_spend` / `completed_purchase` | `missing` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: missing buyer segment)* | **NO** |
| **VSG-12** | Completed purchase, **partial/adjacent buyer segment** (e.g., enterprise spend cited for micro-SME opportunity) | `verified_spend` / `completed_purchase` | `partial_adjacent` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: adjacent buyer, not direct)* | **NO** |
| **VSG-13** | Completed purchase, **mismatched buyer segment** (B2C consumer cited for B2B clinic SaaS) | `verified_spend` / `completed_purchase` | `mismatch` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(or `'no_applicable_spend'`)* | **NO** |
| **VSG-14** | Completed purchase, **geography missing** (`spend_geography = []`) | `verified_spend` / `completed_purchase` | `direct_match` | `missing` | `current_relevant` | `'indirect_spend_proxy'` *(reason: missing geography)* | **NO** |
| **VSG-15** | Completed purchase, **geography mismatch** (`US` spend cited for `DZ`-only opportunity) | `verified_spend` / `completed_purchase` | `direct_match` | `mismatch` | `current_relevant` | `'indirect_spend_proxy'` *(reason: geography mismatch)* | **NO** |
| **VSG-16** | Completed purchase, **period missing** (`spend_period = null`) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `missing` | `'indirect_spend_proxy'` *(reason: missing period)* | **NO** |
| **VSG-17** | Completed purchase, **historical/stale period** (e.g., FY 2019 cited in 2027) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `historical_stale` | `'indirect_spend_proxy'` *(reason: stale period)* | **NO** |
| **VSG-18** | **Public-sector procurement award** with full buyer/amount/geo/period (attempting conversion to private spend) | `public_procurement` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | **`'public_procurement_only'`** *(never private spend!)* | **NO** |
| **VSG-19** | Completed purchase that is **`unverified`** or **`partially_verified`** (not `claim_verified`) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | `'indirect_spend_proxy'` *(reason: not claim_verified)* | **NO** |
| **VSG-20** | Completed purchase with **uncleared effective license** (`effective_commercial_ok = false`) | `verified_spend` / `completed_purchase` | `direct_match` | `direct_match` | `current_relevant` | Excluded from scoring → falls back to next valid proof or `'no_evidence'` | **NO** |

*Plus combined test:* **VSG-21** — `regulatory_mandate` + `aggregate_payment_volume` (no direct completed purchase) → resolves to `'obligation_and_indirect_spend_proxy'` (or `'obligation_only'` / `'indirect_spend_proxy'`, **never** `'verified_private_spend'`).

---

## 4. Detailed Execution Sequence & Dependencies (7 Small Verifiable Phases)

```mermaid
flowchart LR
    P1["Phase 1: TDD Tests First (tests/confidence.test.ts)"] --> P2["Phase 2: R1 Core Libs (constants, url, licensing, validation, adapters)"]
    P2 --> P3["Phase 3: R2 Confidence, Guard, Quality Gates & Ranking"]
    P3 --> P4["Phase 4: Local SQL Audit + M1–M4 + Seed (Not Executed)"]
    P4 --> P5["Phase 5: R2–R3 API Routes & Repository"]
    P5 --> P6["Phase 6: R3 Public & Admin UI + Local Browser QA"]
    P6 --> P7["Phase 7: R5 State A SQL Test Prep & Final Audit"]
```

| Phase | Scope | Exact Planned Tests & Verification Gate | Stop/Report Deliverables |
| :---: | :--- | :--- | :--- |
| **Phase 1** | Create `tests/confidence.test.ts` (**TDD red baseline**) covering **VSG-01..21**, all 14 Rev. 5 worked examples, zero-support states, Tier 1–4 non-overlap, `6×9` provisional matrix metadata. | Run `npm test` (confirm new tests fail strictly because `confidence.ts` does not exist yet; existing 20 tests remain green). | Changed files, exact command, failing baseline list. |
| **Phase 2** | Implement `src/lib/domain/constants.ts`, `src/lib/validation/url.ts`, `src/lib/licensing/resolve.ts`, `src/lib/validation/schemas.ts`, `src/lib/datasources/adapter.ts`, `src/lib/ai/adapter.ts`, plus `tests/licensing.test.ts` & `tests/url-and-gates.test.ts`. | `npm test` (licensing 14-row table + URL + taxonomy + pricing copy green) + `npm run typecheck`. | Changed files, test counts, zero paid dependencies check. |
| **Phase 3** | Implement `src/lib/scoring/confidence.ts` (turns **Phase 1 TDD tests green**), update `dna.ts`, `admin/audit.ts`, `admin/quality.ts`, `admin/schemas.ts`, `matching/finder.ts`, `tests/core.test.ts`, `tests/admin.test.ts`. | `npm test && npm run typecheck` (**100% green** across all unit suites). | Changed files, exact pass/fail counts, edge-case coverage confirmation. |
| **Phase 4** | Create `supabase/audit/pre_migration_evidence_audit.sql` + migrations **M1–M4**; update `supabase/seed/taxonomy_and_plans.sql`. **Local files only — zero DB/Docker execution.** | Static SQL review: timestamp order, zero `R4` tables, `search_path` pins, deny-wins SQL matches TS, `paid_excluded` seed flags, zero opportunities seeded. | Migration list, static review checklist, confirm unexecuted. |
| **Phase 5** | Update `src/lib/supabase/repository.ts`, `/api/health`, `/api/match`, `/api/admin/taxonomy`, and all 5 `/api/admin/opportunities/**` routes. | `npm test && npm run typecheck && npm run build` (clean Next.js Turbopack build across all routes). | Changed files, route matrix, build output, zero service-role refs. |
| **Phase 6** | Update public pages (`/`, `/pricing`, `/analyze`, `/login`, `/methodology`), `requirement-finder.tsx`, `opportunity-preview-card.tsx`, `dna-hexagon-chart.tsx`, `taxonomy-manager.tsx`, and Admin pages/editor/manager components. | `npm test && npm run typecheck && npm run build` + local desktop (`1280×800`) & mobile (`390×844`) browser QA (unconnected-DB states + `/pricing`, `/methodology`, `/analyze`, `/admin` fail-closed). | Changed files, browser QA findings & fixes, final build check. |
| **Phase 7** | Expand `supabase/tests/rls_security.sql` (**R5 State A** — 20 checks, header `STATE A PREPARED — NOT EXECUTED`). Final `git status`, secret scan, verify 16 drafts untouched & `R4` absent. | `npm test && npm run typecheck && npm run build` + static check of `rls_security.sql` + secret grep. | Final status: **State A = Complete**, **State B = NOT RUN**, **State C = NOT RUN**. |

---

## 5. `R5 State A` Test-Preparation Scope (20 SQL Checks — Prepared Only, NOT Executed)

| Verification State | Meaning | Status After Phase 7 |
| :--- | :--- | :---: |
| **State A — Local Test Preparation** | SQL test script expanded & reviewed locally; **0 SQL statements executed**. | **Complete** |
| **State B — Local SQL Execution** | Isolated local Docker Postgres / Supabase CLI run (`BEGIN; ... ROLLBACK;`). | **NOT RUN** *(not authorized)* |
| **State C — Hosted Supabase RLS Verification** | Connected free hosted dev Supabase project with real GoTrue Auth/JWT/PostgREST. | **NOT RUN** *(not authorized)* |

Planned checks inside `supabase/tests/rls_security.sql`:
1. `get_public_sample_health()` returns `is_healthy = false` when Slot 2 is empty, draft, lacks 2 independent verified origins, or lacks `6/6` / valid `5/6` exception.
2. `anon` & ordinary `authenticated` blocked from `get_public_sample_health()`; `anon` succeeds on redacted `get_public_sample_status()` (zero slugs/titles).
3. `data_source_zero_cost_and_legal_gate` rejects enabling paid, `commercial_ok = false`, `unreviewed`, `unclear_excluded`, or null-terms-date configs.
4. `resolve_effective_source_license()` passes all **14 truth-table rows** (including `parent=false, source=true → false`).
5. Publish/slot trigger rejects `<4/6`, `0` verified, `claim_refuted`, `contradicted_no_support`, material `unresolved_conflict`, confirmed broken primary material source, missing `source_tier`/`reliability_score`, or `effective_commercial_ok = false`.
6. Ordinary publish **succeeds** for a `claim_verified` source with temporary `403`/`429`; initial Sample Slot assignment blocks until `manual_access_confirmed = true` + note is set (then succeeds).
7. Soft-retired non-material broken source (`is_active = false`) does not block publishing or Sample Slots.
8. `5/6` Sample Slot assignment rejected unless all 6 exception fields pass (`high` conf, `>=2` independent verified origins, justification `>=30` chars).
9. Unpublishing Slot 1 auto-clears `is_public_sample = false, sample_slot = NULL`.
10. `trg_score_evidence_same_opp` rejects cross-opportunity `score_evidence_links`.
11. `evidence_source_versions` & `admin_audit_logs` block `UPDATE` and `DELETE` even for `admin`.
12. Unpaid `authenticated` blocked from writes on `saved_opportunities`, `comparison_sets`, `entitlements`, `usage_counters`, `evidence_sources`, `dna_evaluations`, `opportunities`.
13. Active duplicate normalized URL rejected; non-null `excerpt` rejected under `link_only`/`prohibited`.
14. `is_valid_market_coverage` accepts `['GLB','MENA','EU','DZ']`, rejects `['ZZ']` and `['DZ','DZ']`.
15. Atomic rollback: failing `admin_save_dna_evaluation` midway preserves prior `is_current = true` evaluation.
16. Paid user receives `0` `draft` rows via direct query & `search_discovery_preview_opportunities()`.
17. GoTrue `auth.users` fixture compatibility note/verification placeholder for **State C** hosted run.
18. Non-overlapping `evidence_source_tier_reliability_band` rejects `tier=1, score=89` and `tier=2, score=90`.
19. Retired `mandate_or_spend` value rejected by CHECK; `verified_spend` / `public_procurement` missing `spend_buyer_segment` or `spend_period` triggers publish blocker.
20. **Verified Spend Applicability Guard SQL check:** `verified_spend` row with `spend_kind = 'aggregate_payment_volume'`, `'budget_allocation'`, `'forecast'`, or `buyer_segment_applicability = 'missing'` (and `public_procurement` row) can **never** yield `demand_proof_level = 'verified_private_spend'`.

---

## 6. Risks, Blockers, Assumptions & Unresolved Technical Questions

| Category | Item | Severity / Impact | Mitigation / Handling |
| :--- | :--- | :---: | :--- |
| **Blocker (Deferred)** | **Live Supabase State Unverified:** No Supabase project connected; State B/C SQL execution not authorized. | **High** (before launch) | Cannot claim SQL compiles on hosted Postgres or hosted RLS works until State B/C explicitly run later. |
| **Risk** | **TS ↔ SQL Logic Drift:** `resolveEffectiveSourceLicense()` and `confidence.ts` exist in TS and SQL RPCs. | **Medium** | Mirror identical truth tables/examples in both TS unit tests and `rls_security.sql`; keep `methodology_version` synced. |
| **Risk** | **Unauthenticated Local Browser QA Limitation:** Without a connected Supabase project, `/admin/opportunities/[id]` editor form renders the fail-closed lock screen, not live DB rows. | **Medium** | Test pure logic via unit tests, public UI via desktop/mobile browser QA, and verify authenticated Admin screens once free Supabase dev project is connected (State C). |
| **Risk** | **Legacy `verification_status` Dual-Column Period:** Keeping legacy column read-only for compatibility adds slight schema verbosity until backfill completes. | **Low** | Clearly mark legacy column deprecated in M1 comments; drop only in a later approved cleanup migration after State C. |
| **Warning** | **`esbuild@0.28.2` postinstall script blocked** by `allowScripts` npm warning seen previously. | **Low** | `tsx` and `npm test` executed cleanly; monitor during Phase 1–6 runs. |
| **Assumption** | **Provisional `6×9` Signal-Scope Weights:** Expert-judgment defaults (`calibration_status = 'provisional_uncalibrated'`), not empirically calibrated. | **Medium** | Disclosed in `/methodology` and stored with `methodology_version = 'signal_scope_weights_v1'`. |
| **Assumption** | **Local `demand_proof_level` Derivation:** Adding `spend_kind`, `buyer_segment_applicability`, `geography_applicability`, and `period_applicability` as explicit curator-selected columns makes the guard deterministic with zero opaque NLP guessing. | **Low** | Easy to review and audit per source in Admin UI. |
| **Unresolved Question** | **Hosted GoTrue `auth.users` Columns:** Whether `INSERT INTO auth.users (id, email)` needs extra defaults on hosted Supabase Postgres. | **Low** | Verify during future State C run. |
| **Unresolved Question** | **`origin_group_key` Multilingual Convention:** Slug standard for grouping Arabic/French/English reports of one announcement. | **Low** | Document concise `<country>-<issuer>-<topic>-<YYYY-MM>` guideline during Phase 6 (`R3`). |
| **Unresolved Question** | **Optional `PainHunter_Execution_Roadmap.xlsx`:** Still absent from workspace. | **Info** | Confirm later whether to upload or drop from reconciliation. |

---

## 7. Explicit Confirmation: `R4` Remains Deferred

The following **`R4`** components are **NOT** included in Phases 1–7 and will **NOT** be created:
- `ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates` tables
- `pg_trgm` extension or trigram similarity indexes
- Admin CSV bulk importer (`POST /api/admin/pipeline/import-csv`)
- `/admin/pipeline` review dashboard
- `'in_review'` workflow status on `opportunities.status`
- Automated external data scrapers or ingestion workers

Only two lightweight, zero-overhead forward-compatibility fields are added in `M1`:
- `evidence_sources.collection_method` (`'manual_research' | 'csv_import' | 'official_free_api' | 'open_dataset_download'`)
- `evidence_sources.external_observation_id UUID NULL` *(plain nullable UUID, **no FK yet**)*

---

## 8. Approval Gate

No files in `rafamcf-pixel/Painhunter` have been modified and no implementation commands have been run. Once this independent technical review is complete, reply to authorize **Phase 1 (TDD tests first)** through **Phase 7 (`R5 State A`)**.
