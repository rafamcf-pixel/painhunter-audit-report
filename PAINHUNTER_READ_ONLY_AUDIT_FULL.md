# PainHunter — Read-Only Technical Audit Report (Full)

> **Audit Scope:** Strictly read-only inspection completed. No files modified, no migrations created or run, no Supabase connection made, no opportunities seeded or published, no Sample Slots activated, and no paid APIs or services enabled.
> **Report Status:** Complete (static codebase, SQL migrations, seed, tests, and local artifact inspection complete; live Supabase execution verification remains pending connection of a real Supabase project).
> **Report Date:** December 31, 2026
> **Repository Root:** `/home/antigravity/rafamcf-pixel/Painhunter`

---

## Audit Completion Status (Sections Overview)

| Section | Topic | Inspection Status |
| :---: | :--- | :--- |
| 1 | DNA Scoring | **Completed** (static code & SQL schema inspection) |
| 2 | Confidence Scoring | **Completed** (static code & SQL schema inspection) |
| 3 | Evidence and Sources | **Completed** (static code & SQL schema inspection) |
| 4 | Source Licensing | **Completed** (static code & SQL schema inspection) |
| 5 | Data Pipeline | **Completed** (static code & SQL schema inspection) |
| 6 | Security | **Completed (Code & SQL Design)** / **Pending (Live Supabase Execution)** |
| 7 | Existing Opportunity Dossiers | **Completed** (filesystem & repository search verification) |
| 8 | Summary of Findings & Recommendation | **Completed** |
| 9 | Outstanding Issues, Pending Verification & Unresolved Questions | **Completed** |

---

## 1. DNA Scoring

### Summary
- **Status:** **Partially Implemented** (core math is clean and honest; comparison/completeness fairness and DB-level score verification are missing)
- **Severity:** **Important** (completeness bias between 5/6 and 6/6 scores, missing DB-level total consistency check, and visual hexagon distortion for null dimensions)
- **Files & Symbols:**
  - [dna.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L10-L155) — [`computeOverallDnaScore`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L24-L77), [`normalizeDimensionList`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L79-L95), [`getDimensionChartRows`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L139-L155)
  - [constants.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/domain/constants.ts#L8-L90) — [`DNA_DIMENSIONS`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/domain/constants.ts#L8-L15), [`DNA_DIMENSION_META`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/domain/constants.ts#L29-L90)
  - [schemas.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/validation/schemas.ts#L23-L66) — [`DimensionScoreInputSchema`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/validation/schemas.ts#L23-L57), [`SixDimensionEvaluationSchema`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/validation/schemas.ts#L60-L66)
  - [finder.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/matching/finder.ts#L186-L207) — [`matchOpportunities`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/matching/finder.ts#L56-L208)
  - [dna-hexagon-chart.tsx](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/dna-hexagon-chart.tsx#L104-L235) — [`DnaHexagonChart`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/dna-hexagon-chart.tsx#L104-L235)
  - [evaluation/route.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/evaluation/route.ts#L41-L66) — `PUT`
  - [20261231180000_initial_schema.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180000_initial_schema.sql#L158-L223) — `dna_evaluations`, `dimension_scores`

### Actual Behavior
- **Exact Formula & Weights:** All six dimensions (`demand`, `competition`, `profit_potential`, `startup_cost`, `difficulty`, `market_trend`) are **equally weighted** (`1 / N`, where `N` is the number of scored, non-null dimensions).
  ```text
  clamped_i    = clamp(round(favorabilityScore_i), 0, 100)   for each valid dimension
  overallScore = round(sum(clamped_i) / scoredCount)         if scoredCount >= 4
  overallScore = null                                        if scoredCount < 4
  ```
  `competition`, `startup_cost`, and `difficulty` have `invertedMetric: true` in [`DNA_DIMENSION_META`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/domain/constants.ts#L29-L90), meaning higher scores always represent better favorability.
- **How Null Dimensions Affect the Score:**
  - Null / `insufficient_data` dimensions are **excluded** (never replaced with `50`).
  - If **3 or more dimensions are missing** (`scoredCount < 4`), `overallScore` is `null` and `displayLabel` is `"Needs more evidence"`.
  - If **1 or 2 dimensions are missing** (`scoredCount` = 4 or 5), `overallScore` is averaged over the remaining 4 or 5 dimensions with `isPreliminary: true` and `displayLabel: "Preliminary (X/6 scored)"`.
  - On the hexagon chart ([`DnaHexagonChart`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/dna-hexagon-chart.tsx#L121-L128)), missing axes plot at `0` visually with a caption: *"Axes at 0 indicate insufficient data — not a low score"*.
- **How 5/6 and 6/6 Opportunities Are Compared:**
  - In [`computeOverallDnaScore`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L64-L76), **there is no completeness adjustment** between a 5/6 and a 6/6 score.
  - In [`matchOpportunities`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/matching/finder.ts#L201-L207), tie-breaking sorts purely by `(b.opportunity.overallDnaScore ?? -1) - (a.opportunity.overallDnaScore ?? -1)`. A **5/6 preliminary opportunity scoring `72`** ranks **above** a **6/6 complete opportunity scoring `70`**.
  - When no filters are entered, non-sample opportunities with `overallDnaScore === null` use a display-ranking fallback of `50` in [`matchOpportunities`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/matching/finder.ts#L186) (`matchScore` only, not DNA).
- **Missing Functionality / Risk:**
  - **No DB-level integrity check** confirms `dna_evaluations.overall_dna_score` or `scored_dimensions_count` matches its child `dimension_scores` rows. Direct SQL inserts/updates could store stale or mismatched totals. *(Severity: Important)*
  - **5/6 vs 6/6 comparability bias:** Dropping a weak unknown dimension (e.g., `competition = null`) artificially lifts the average relative to a fully researched 6/6 opportunity with a known low `competition` score. *(Severity: Important)*
  - **Visual distortion on hexagon:** Plotting missing axes at `0` makes the polygon area look worse even though the math excludes them. *(Severity: Optional)*

---

## 2. Confidence Scoring

- **Status:** **Partially Implemented** (data types exist; **no automated calculation exists**)
- **Severity:** **Critical** (hardcoded `overallConfidence: "medium"` and `marketSizeConfidence: "medium"` in Admin UI save path; no automated calculation or adjustments for weak/aging/conflicting/duplicated sources)
- **Files & Symbols:**
  - [constants.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/domain/constants.ts#L126-L127) — [`CONFIDENCE_LEVELS`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/domain/constants.ts#L126) (`"high" | "medium" | "low" | "none"`)
  - [dna.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L110-L121) — [`formatConfidenceLabel`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L110-L121), [`isSourceAging`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L126-L137)
  - [schemas.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/schemas.ts#L44-L56) — [`EvaluationSaveSchema`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/schemas.ts#L44-L66)
  - [evaluation/route.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/evaluation/route.ts#L67) — `PUT`
  - [opportunity-editor.tsx](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/admin/opportunity-editor.tsx#L94-L100) — `saveEvaluation`
  - [quality.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/quality.ts#L98-L181) — [`evaluateOpportunityQuality`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/quality.ts#L98-L152), [`summarizeEvidenceDates`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/quality.ts#L154-L181)
  - [20261231180000_initial_schema.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180000_initial_schema.sql#L164-L214) — `dna_evaluations.overall_confidence`, `dna_evaluations.market_size_confidence`, `dimension_scores.confidence`

### Actual Behavior
- **How confidence is calculated/assigned:**
  - It is **not calculated anywhere**. It is manually assigned per dimension in the Admin UI (`high | medium | low | none`), and strictly forced to `"none"` only when `data_status = 'insufficient_data'` (both in Zod [`DimensionScoreInputSchema`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/validation/schemas.ts#L43-L49) and DB CHECK [`dimension_scores_missing_data_honesty`](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180000_initial_schema.sql#L218-L222)).
  - **Bug / Hardcoded default:** [`OpportunityEditor.saveEvaluation`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/admin/opportunity-editor.tsx#L96-L100) **hardcodes** `overallConfidence: "medium"` and `marketSizeConfidence: marketSizeLabel ? "medium" : "none"` on every save from the Admin UI. There is no UI control for `overallConfidence` or `marketSizeConfidence`.
  - The API ([`PUT /api/admin/opportunities/[id]/evaluation`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/evaluation/route.ts#L67)) saves `v.overallConfidence` verbatim without deriving it from dimension confidences or evidence count.
- **Is confidence independent of DNA?**
  - **Yes** — stored separately (`overall_confidence` and `dimension_scores.confidence`) and never multiplied into or subtracted from `overall_dna_score` or `favorability_score`.
- **Effect of weak, outdated, conflicting, and duplicated sources:**
  - **Weak sources:** No source reliability score exists, so weak sources do **not** lower confidence automatically.
  - **Outdated sources:** [`isSourceAging`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/scoring/dna.ts#L126-L137) flags sources older than 18 months as a warning in Admin ([`evaluateOpportunityQuality`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/quality.ts#L140-L142)), but does **not** reduce confidence.
  - **Conflicting sources:** Not modeled or detected; zero impact on confidence.
  - **Duplicated sources:** No URL deduplication exists; adding the same URL twice increments `evidence_count` and `verified_source_count` in [`get_discovery_preview_opportunities`](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180100_rls_policies.sql#L335-L336) and [`summarizeEvidenceDates`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/quality.ts#L154-L181).
- **Missing Functionality / Risk:** Hardcoding `overallConfidence = "medium"` misleads paid subscribers when an opportunity actually has low or high evidence backing. Duplicate URLs can inflate verified source counts. *(Severity: Critical)*

---

## 3. Evidence and Sources

- **Status:** **Partially Implemented**
- **Severity:** **Critical** (missing deduplication constraint, `last_verified_at`, reliability score, market coverage, source-level classification, contradiction tracking, and historical versioning)
- **Files & Symbols:**
  - [20261231180000_initial_schema.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180000_initial_schema.sql#L230-L265) — `evidence_sources`, `score_evidence_links`
  - [20261231180200_hardening_and_sample_health.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180200_hardening_and_sample_health.sql#L82-L110) — `trg_score_evidence_same_opp`
  - [schemas.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/validation/schemas.ts#L89-L107) — [`EvidenceSourceInputSchema`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/validation/schemas.ts#L89-L107)
  - [schemas.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/schemas.ts#L57-L71) — `EvaluationSaveSchema.evidenceLinks`, `EvidenceCreateSchema`, `EvidenceUpdateSchema`
  - [adapter.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/ai/adapter.ts#L14-L29) — [`RetrievedSourceSnippet`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/ai/adapter.ts#L14-L29)
  - [evidence/route.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/evidence/route.ts#L9-L155) — `POST`, `PATCH`, `DELETE`
  - [opportunity-editor.tsx](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/admin/opportunity-editor.tsx#L18-L28) — `EvidenceItem`

### Current Database Schema
```sql
-- public.evidence_sources (initial_schema.sql:230-256)
id                  UUID PRIMARY KEY
opportunity_id      UUID NOT NULL REFERENCES opportunities(id) ON DELETE CASCADE
data_source_id      UUID REFERENCES data_source_configs(id) ON DELETE SET NULL
title               TEXT NOT NULL
url                 TEXT NOT NULL CHECK (url ~* '^https?://')
publisher           TEXT NOT NULL
source_type         TEXT NOT NULL CHECK (IN 'government','multilateral_report','academic',
                    'official_pricing','industry_report','news','public_dataset','marketplace_listing')
excerpt             TEXT
published_date      DATE
retrieved_at        TIMESTAMPTZ NOT NULL DEFAULT timezone('utc', now())
license_note        TEXT
verification_status TEXT NOT NULL DEFAULT 'unverified'
                    CHECK (IN 'verified','partial','unverified','broken')
created_at          TIMESTAMPTZ NOT NULL DEFAULT timezone('utc', now())

-- public.score_evidence_links (initial_schema.sql:260-265)
dimension_score_id  UUID NOT NULL REFERENCES dimension_scores(id) ON DELETE CASCADE
evidence_source_id  UUID NOT NULL REFERENCES evidence_sources(id) ON DELETE CASCADE
supports_claim      TEXT
PRIMARY KEY (dimension_score_id, evidence_source_id)
```

### Field-by-Field Audit
| Requirement | Stored? | Where / Notes | Severity |
| :--- | :---: | :--- | :---: |
| Claim-level link per source | **Partial** | `score_evidence_links.supports_claim` exists in DB + API (`EvaluationSaveSchema`), **but** `opportunity-editor.tsx` has **no UI** to attach sources to dimensions/claims. Also `EvaluationSaveSchema.evidenceLinks[].dimension` uses `z.string()` instead of `DnaDimensionSchema`. | **Important** |
| Publication date | **Yes** | `evidence_sources.published_date` (`DATE`, nullable) | — |
| Retrieval date | **Yes** | `evidence_sources.retrieved_at` (`TIMESTAMPTZ`) | — |
| Last verification date | **No** | Missing (`last_verified_at` / `last_checked_at`) | **Critical** |
| URL | **Yes** | `evidence_sources.url` (regex `^https?://`, **no `UNIQUE (opportunity_id, url)`**) | **Critical** |
| Source type | **Yes** | `evidence_sources.source_type` (8 enum values) | — |
| Source reliability score | **No** | Missing (`reliability_score` / `source_tier`) | **Critical** |
| Market coverage | **No** | Missing (`market_coverage` on `evidence_sources`) | **Critical** |
| Evidence classification | **No** | `data_status` exists only on `dimension_scores`, **not** on `evidence_sources` (no `verified_fact` / `proxy` / `estimate` / `signal_scope` per source) | **Critical** |
| Contradictory evidence | **No** | Missing polarity/stance (`supporting` vs `contradicting` / `conflicting`) or conflict-flag table | **Critical** |
| Historical source versions | **No** | `PATCH` overwrites in place; `DELETE` removes the row and cascades into `score_evidence_links`. No snapshot/version table or `superseded_by` column. | **Critical** |

- **Additional Minor Gap:** `opportunity-editor.tsx` supports only Add and Delete for evidence (no Edit UI, even though `PATCH` exists on the API route). `opportunity_countries` notes (`local_market_note`, `local_regulation_note`) also have no Admin UI editor. *(Severity: Important)*

---

## 4. Source Licensing

- **Status:** **Partially Implemented** (minimal placeholders only; inadequate for automated or 100–1,000+ commercial ingestion)
- **Severity:** **Critical** (unsafe `commercial_ok DEFAULT true` plus missing structured legal/licensing fields across `data_source_configs` and `evidence_sources`)
- **Files & Symbols:**
  - [20261231180000_initial_schema.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180000_initial_schema.sql#L62-L75) — `data_source_configs` (`commercial_ok`, `license_summary`)
  - [20261231180000_initial_schema.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180000_initial_schema.sql#L252) — `evidence_sources.license_note`
  - [adapter.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/datasources/adapter.ts#L16-L33) — [`DataSourceAdapter`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/datasources/adapter.ts#L16-L23) (`commercialUseAllowed: boolean`), [`AdapterRegistryEntry`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/datasources/adapter.ts#L25-L33)
  - [opportunity-editor.tsx](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/admin/opportunity-editor.tsx#L159) — hardcodes `licenseNote: null`

| Licensing Field | Status | Location / Missing Gap | Severity |
| :--- | :---: | :--- | :---: |
| Commercial-use permission | **Partial** | `data_source_configs.commercial_ok` exists, **but defaults to `true`** (unsafe default for unreviewed sources!). Not tracked per individual `evidence_sources` row. | **Critical** |
| License or Terms of Service URL | **Missing** | Neither `data_source_configs` nor `evidence_sources` stores `license_url` / `tos_url`. | **Critical** |
| Attribution requirements | **Missing** | Free-text mention inside `license_summary` only; no structured `attribution_required` boolean or `attribution_text`. | **Critical** |
| Content storage permission | **Missing** | No field specifying link-only vs. excerpt allowed vs. full snapshot vs. cache TTL (`content_storage_permission` / `max_cache_days`). | **Critical** |
| Date of last terms verification | **Missing** | No `last_terms_verified_at` timestamp on either table. | **Critical** |

- **Risk:** With `commercial_ok DEFAULT true` and no `license_url` / `last_terms_verified_at` / `content_storage_permission`, a future developer or ingestion job could accidentally store or monetize restricted excerpts without legal review.

---

## 5. Data Pipeline

- **Status:** **Not Implemented** (for the 5-stage continuous discovery pipeline); **Partially Implemented** (for manual Admin draft → publish workflow)
- **Severity:** **Critical** (5-stage ingestion/deduplication pipeline absent for 100–1,000+ scale; server-side publish gate missing on manual Admin `PATCH`)
- **Files & Symbols:**
  - [opportunities/route.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/route.ts#L58-L77) — `POST` (always creates `status: 'draft'`, `is_public_sample: false`, `sample_slot: null`)
  - [opportunities/\[id\]/route.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/route.ts#L82-L89) — `PATCH` (status transitions between `'draft' | 'published' | 'archived'`)
  - [sample-slot/route.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/sample-slot/route.ts#L14-L97) — `PUT` (manual slot 1/2 assignment)
  - [adapter.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/datasources/adapter.ts#L16-L90) — interface & `ADAPTER_REGISTRY` only (zero live connectors)
  - [adapter.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/ai/adapter.ts#L59-L76) — interface & [`filterVerifiedCitedUrls`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/ai/adapter.ts#L70-L76) only (zero live AI callers)
  - [20261231180000_initial_schema.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180000_initial_schema.sql#L80-L108) — `opportunities` (`status IN ('draft','published','archived')`)

### Implemented vs. Planned
| Pipeline Stage | Status | Reality in Codebase Today |
| :--- | :---: | :--- |
| 1. Raw source observations | **Not Implemented** | No `source_observations` or `ingestion_runs` tables, no ingestion workers. |
| 2. Identified pain points | **Not Implemented** | No `pain_points` or `observation_pain_links` tables. |
| 3. Opportunity candidates | **Not Implemented** | No `opportunity_candidates` table, no `pg_trgm` duplicate detection. |
| 4. Drafts & Review | **Partial** | Manual Admin creation into `opportunities` with `status = 'draft'`. No dedicated `'in_review'` status or approval workflow. |
| 5. Approval & Publication | **Partial** | Manual Admin `PATCH` sets `status = 'published'`. **Gap:** `PATCH` does **not** enforce [`evaluateOpportunityQuality`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/quality.ts#L98-L152) blockers on the server, so a draft with 0 sources or 0 DNA scores can be published. |

- **Can automation publish opportunities or activate Sample Slots?**
  - **Confirmed: No.** There are currently zero background workers, cron jobs, AI callers, or automated scripts that write to the database. All mutations require a verified human admin JWT via [`requireAdminContext`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/auth.ts#L36-L97) and RLS `is_admin()`.

---

## 6. Security

- **Status:** **Implemented (Code & SQL Design)** / **Pending Verification (Live Supabase)**
- **Severity:** **Critical** (non-atomic multi-step writes, missing server-side publish/slot gates, unpaginated RPC, and pending live Supabase RLS verification)
- **Files & Symbols:**
  - [auth.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/auth.ts#L36-L110) — [`requireAdminContext`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/auth.ts#L36-L97), [`adminAuthErrorResponse`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/auth.ts#L103-L110)
  - [audit.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/audit.ts#L3-L23) — [`recordAdminAudit`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/audit.ts#L3-L23)
  - [admin/layout.tsx](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/admin/layout.tsx#L14-L79) — server-side layout guard
  - [server.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/supabase/server.ts#L1-L38) & [client.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/supabase/client.ts#L1-L20)
  - [20261231180100_rls_policies.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180100_rls_policies.sql#L16-L348)
  - [20261231180200_hardening_and_sample_health.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180200_hardening_and_sample_health.sql#L22-L238)
  - [rls_security.sql](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/tests/rls_security.sql#L1-L242)
  - [health/route.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/health/route.ts#L22-L41)

### Actual Behavior
- **Admin Authorization:**
  - Server-side fail-closed guard [`requireAdminContext`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/auth.ts#L36-L97) runs in [`admin/layout.tsx`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/admin/layout.tsx#L19) and every `/api/admin/**` route handler:
    - Unconfigured Supabase → `503` (no mock bypass).
    - Missing/invalid JWT via `supabase.auth.getUser()` (not `getSession()`) → `401`.
    - `profiles.role !== 'admin'` → `403`.
  - Database layer independently enforces RLS on all 18 tables using `public.is_admin()`.
- **Service-Role Credentials:**
  - Only `.env.example` exists in the repo (no `.env` / `.env.local`), and [`.gitignore`](file:///home/antigravity/rafamcf-pixel/Painhunter/.gitignore#L68-L71) excludes `.env` and `.env.*`.
  - `SUPABASE_SERVICE_ROLE_KEY` appears **nowhere** in `src/`, `tests/`, or `supabase/`. Both [`server.ts`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/supabase/server.ts#L12-L13) and [`client.ts`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/supabase/client.ts#L11-L12) read only `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.

### Potential Security & Integrity Gaps Found
1. **Non-atomic multi-step writes (Data corruption risk) — Severity: Critical:**
   - [`evaluation/route.ts`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/evaluation/route.ts#L54-L108) sets `is_current = false` before inserting the new evaluation and `dimension_scores`. A partial failure leaves the opportunity with zero current evaluations.
   - [`sample-slot/route.ts`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/sample-slot/route.ts#L60-L79) clears the old slot before assigning the new one, with no transaction.
   - [`opportunities/[id]/route.ts`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/route.ts#L102-L119) deletes `opportunity_countries` before re-inserting, with no transaction.
2. **Draft-slug disclosure + broken anon health check — Severity: Important:** `public.get_public_sample_health()` ([hardening migration line 234](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180200_hardening_and_sample_health.sql#L234)) is granted to all `authenticated` users (not admins only) and includes unpublished slot slugs in its `issues` array. Meanwhile, [`/api/health`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/health/route.ts#L26) calls it as an unauthenticated client, so it will silently return `sampleSlotHealth: null` when anonymous.
3. **Audit log writes fail silently — Severity: Important:** [`recordAdminAudit`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/audit.ts#L19-L22) logs `console.error(...)` on failure and still lets the mutation return `200`/`201`.
4. **Publish gate missing server-side — Severity: Critical:** [`PATCH /api/admin/opportunities/[id]`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/route.ts#L82-L89) allows publishing blocked drafts, and [`PUT /api/admin/opportunities/[id]/sample-slot`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/sample-slot/route.ts#L50-L58) checks `status === 'published'` but does not block assigning an opportunity with zero verified sources or no current evaluation.
5. **Minor SQL hygiene — Severity: Important:** Trigger functions `set_updated_at()`, `update_opportunity_search_vector()`, and `check_score_evidence_same_opportunity()` do not pin `SET search_path = public`. Also `evidence/route.ts` `DELETE` does not validate `evidenceId` with Zod UUID before querying.
6. **Scalability / DoS note — Severity: Critical (at 300–1,000+ rows):** [`fetchDiscoveryPreviews`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/supabase/repository.ts#L62-L132) pulls **every** published row with nested JSON dimensions in one unpaginated RPC call and filters in Node.js memory.

### Security Tests Requiring a Live Supabase Project
All database/RLS tests in [`rls_security.sql`](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/tests/rls_security.sql) remain **unexecuted** until a live Supabase project is connected:
- Migration execution order across all 3 timestamped SQL files + `taxonomy_and_plans.sql` seed.
- `auth.users` fixture compatibility with hosted GoTrue (may require additional default columns).
- Role-based RLS enforcement for `anon`, unpaid `authenticated`, entitled `authenticated`, and `admin` on direct table queries and `get_discovery_preview_opportunities()`.
- Negative tests **not yet written** inside `rls_security.sql`:
  - `get_public_sample_health()` returning `is_healthy = false` when Slot 2 is empty, draft, or has 0 verified sources.
  - `trg_score_evidence_same_opp` rejecting cross-opportunity links.
  - `admin_audit_logs` rejecting `UPDATE` and `DELETE` even for `admin`.
  - Unpaid `authenticated` blocked from `INSERT`/`UPDATE` on `saved_opportunities`, `comparison_sets`, `entitlements`, `usage_counters`, and `evidence_sources`.
- End-to-end Next.js Auth cookie/JWT verification against `/admin/**` and `/api/admin/**`.

---

## 7. Existing Opportunity Dossiers

- **Status:** **Implemented (as Draft Artifact Only)** / **Not Implemented (Not Seeded or Published)**
- **Severity:** **Informational / Confirmed Safe** (no accidental seeding, publishing, or Sample Slot activation has occurred)
- **Exact File Path:** [painhunter_opportunity_dossiers.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_opportunity_dossiers.md) (artifact directory, outside the Git repository)
- **Relevant Checks:** `rg` across `src/`, `supabase/`, and `tests/` returned **zero** seeded dossier slugs or content; `supabase/seed/` contains only [`taxonomy_and_plans.sql`](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/seed/taxonomy_and_plans.sql) (markets, categories, industries, 3 paid plans, 6 adapter configs).

| Confirmation Question | Finding |
| :--- | :--- |
| Where are all 16 dossiers stored? | Exclusively in the standalone Markdown artifact [painhunter_opportunity_dossiers.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_opportunity_dossiers.md). None are inside `src/` or `supabase/`. |
| Are they still drafts? | **Yes** — explicitly labeled `DRAFT ONLY` and pending founder review. |
| Have any been seeded into the database? | **No** — zero opportunities seeded; no Supabase project connected. |
| Has either Sample Slot been activated? | **No** — Slots 1 and 2 remain inactive (`#01` and `#02` are marked as recommendations only). |

---

## 8. Summary of Findings & Recommendation

### 1. Critical Issues (Must Fix Before 100+ Opportunity Scale / Launch)
1. **Non-atomic Admin mutations** (`evaluation`, `sample-slot`, `opportunity_countries`) can leave corrupted state if a step fails midway — wrap each in a PostgreSQL RPC transaction.
2. **Hardcoded `overallConfidence: "medium"` & `marketSizeConfidence: "medium"`** in [`opportunity-editor.tsx`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/admin/opportunity-editor.tsx#L96-L100) — either compute confidence transparently via documented rules or expose explicit Admin controls with validation.
3. **Unenforced server-side publish & sample-slot gates** — [`PATCH /api/admin/opportunities/[id]`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/route.ts#L82-L89) and [`PUT .../sample-slot`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/app/api/admin/opportunities/%5Bid%5D/sample-slot/route.ts#L50-L58) must reject publishing/slotting opportunities that fail quality blockers.
4. **Missing evidence integrity, conflict, and licensing schema** — `evidence_sources` lacks `UNIQUE(opportunity_id, url)`, `last_verified_at`, `reliability_score`, `market_coverage`, source-level `evidence_classification`, contradiction polarity, and version history; `data_source_configs.commercial_ok` unsafely defaults to `true`, and `license_url` / `attribution_required` / `content_storage_permission` / `last_terms_verified_at` do not exist.
5. **Unpaginated full-table discovery RPC** — [`get_discovery_preview_opportunities()`](file:///home/antigravity/rafamcf-pixel/Painhunter/supabase/migrations/20261231180100_rls_policies.sql#L257-L345) fetches every published row into Node.js memory; SQL filtering, FTS, and pagination are required before scaling to 300–1,000+ rows.
6. **Live Supabase RLS verification is still pending** — security is verified by static review and unit tests only, not yet on a live PostgreSQL instance.

### 2. Important Improvements
1. Build Admin UI for **`score_evidence_links`** (`supports_claim`), evidence editing (`PATCH`), `licenseNote`, and `opportunity_countries` notes — and tighten `EvaluationSaveSchema.evidenceLinks[].dimension` to `DnaDimensionSchema`.
2. Add **completeness awareness** (5/6 vs 6/6) in ranking/display so preliminary scores do not silently outrank complete 6/6 dossiers with equal or higher evidence quality.
3. Restrict `get_public_sample_health()` to admins (or return a redacted boolean/count summary for `/api/health`) so unpublished draft slugs are never exposed to ordinary authenticated users.
4. Add DB-level consistency check/trigger for `dna_evaluations.overall_dna_score` and `scored_dimensions_count`.
5. Make [`recordAdminAudit`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/admin/audit.ts#L19-L22) surface failures (or execute inside the same DB transaction) instead of failing silently.
6. Pin `SET search_path = public` on the 3 remaining trigger functions and validate `evidenceId` UUID on `DELETE`.

### 3. Optional Improvements
1. Visually distinguish missing axes on [`DnaHexagonChart`](file:///home/antigravity/rafamcf-pixel/Painhunter/src/components/dna-hexagon-chart.tsx#L125) (e.g., dashed/hollow marker or gap indicator) in addition to the existing caption and tooltip.
2. Add a dedicated `'in_review'` workflow state alongside `'draft'`, `'published'`, `'archived'` when multi-step curation begins.
3. Expand `rls_security.sql` with the 4 missing negative checks listed in Section 6 before the first live Supabase run.

### 4. Readiness Recommendation for 100–1,000+ Opportunities
**Verdict: Not ready yet — solid MVP foundation, needs targeted schema and RPC upgrades first.**

The core security model (fail-closed admin guard, strict 6-DNA constraints, exact 2-sample slots, zero service-role leakage, honest missing-data handling) is well structured for **15–50 manually curated opportunities**. However, **before** scaling to **100–1,000+ continuously ingested opportunities**, the architecture should add:
1. The **5-stage pipeline tables** (`source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates`, `ingestion_runs`) with `pg_trgm` deduplication.
2. **Upgraded `evidence_sources` and `data_source_configs`** with full source licensing (`commercial_ok DEFAULT false`, `license_url`, `attribution_required`, `content_storage_permission`, `last_terms_verified_at`), deduplication (`UNIQUE(opportunity_id, url)`), reliability, contradiction polarity, `last_verified_at`, and version history.
3. **Atomic PostgreSQL RPCs** for evaluation saves, sample-slot swaps, and country updates, plus **SQL-side filtering and pagination** in `get_discovery_preview_opportunities()`.
4. **Live Supabase verification** of migrations, seed, and expanded `rls_security.sql`.

---

## 9. Outstanding Issues, Pending Verification & Unresolved Questions

### Outstanding Technical Issues (Unfixed — Read-Only Audit)
- **Live Supabase project not connected:** Migrations (`20261231180000_initial_schema.sql`, `20261231180100_rls_policies.sql`, `20261231180200_hardening_and_sample_health.sql`), seed (`supabase/seed/taxonomy_and_plans.sql`), `get_public_sample_health()`, and `supabase/tests/rls_security.sql` have **not** been executed on a real database.
- **Unexpanded RLS test script:** `supabase/tests/rls_security.sql` still lacks negative tests for (a) unhealthy `get_public_sample_health()`, (b) `trg_score_evidence_same_opp`, (c) `admin_audit_logs` blocking `UPDATE`/`DELETE` even for `admin`, and (d) unpaid `authenticated` writes to `saved_opportunities`, `comparison_sets`, `entitlements`, `usage_counters`, and `evidence_sources`.
- **Non-atomic Admin API routes:** `evaluation/route.ts`, `sample-slot/route.ts`, and `opportunities/[id]/route.ts` (`countryCodes` update) require transactional RPC wrappers.
- **Missing confidence calculation & hardcoded UI defaults:** `opportunity-editor.tsx` hardcodes `overallConfidence: "medium"` and `marketSizeConfidence: "medium"`.
- **Missing server-side publish & sample-slot quality gates:** `opportunities/[id]/route.ts` `PATCH` and `sample-slot/route.ts` `PUT` do not block incomplete/unverified records.
- **Missing evidence & licensing schema columns:** No `UNIQUE(opportunity_id, url)`, `last_verified_at`, `reliability_score`, `market_coverage`, source-level `evidence_classification`, contradiction polarity, historical versioning, `license_url` / `tos_url`, `attribution_required` / `attribution_text`, `content_storage_permission`, or `last_terms_verified_at`; `data_source_configs.commercial_ok` still defaults to `true`.
- **5-stage continuous discovery pipeline unbuilt:** `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates`, `ingestion_runs`, and `pg_trgm` deduplication do not exist yet.
- **Unpaginated RPC & Admin list:** `get_discovery_preview_opportunities()` and `GET /api/admin/opportunities` fetch full tables without pagination or SQL filtering.
- **Unimplemented downstream product pages (outside current Phase 2 scope):** Dedicated `/opportunities/[slug]` dossier page with paywall, live `/compare` page, live Supabase Auth `/login` & `/account` flows, and Phase 5 AI/data-source adapter implementations.

### Unresolved Decisions & Founder Questions
1. **Architecture Approval:** Do you approve implementing the **pre-scale remediation migration** (5-stage pipeline tables + upgraded `evidence_sources` / `data_source_configs` licensing & integrity columns + atomic RPCs + SQL-filtered/paginated discovery RPC) before seeding opportunities?
2. **Confidence Scoring Rule:** Should `overall_confidence` be **automatically derived** by a deterministic formula (factoring in dimension confidence, source reliability, freshness, and contradiction flags), or **manually assigned** by an admin with explicit UI controls and mandatory rationale?
3. **5/6 vs 6/6 Ranking Rule:** Should complete 6/6 opportunities always outrank preliminary 5/6 opportunities on tie-breaks/sorting, or remain ranked purely by unweighted average score with a `"Preliminary"` badge?
4. **Dossier & Sample Slot Decisions:** Which of the 16 drafted dossiers in `painhunter_opportunity_dossiers.md` do you approve, edit, or hold back (specifically resolving `#11 Turkey GİB e-Fatura` threshold conflict and aging check on `#16`), and do you confirm **#01** and **#02** for **Sample Slot 1** and **Sample Slot 2**?
5. **Supabase Dev Project Timing:** When will you connect a free Supabase development project so the 3 existing migrations, seed, and expanded `rls_security.sql` suite can be executed and verified live?
6. **Missing Document Reconciliation:** `PainHunter_Execution_Roadmap.xlsx` was not found in the workspace or artifact directory during prior checks — do you still want to provide it for reconciliation?
