# PainHunter — Pre-Scale Remediation Implementation Plan *(Rev. 2 — Zero-Cost Data Policy)*

> [!IMPORTANT]
> **PLANNING ONLY — NO IMPLEMENTATION AUTHORIZED**
> - Zero application code, SQL files, migrations, configuration, or repository documents have been modified.
> - All **16 existing opportunity dossiers** remain **DRAFT ONLY** (not seeded, not published).
> - **Public Sample Slots 1 & 2** remain **inactive**.
> - No Supabase connection has been made, no migrations have been executed, and **zero paid APIs, hosting, or services** have been purchased or enabled.
> - **Permanent Policy Applied:** **Strict `\$0` budget for external data sources and APIs** is now embedded across schema, adapters, pipeline, roadmap, and acceptance criteria.
> - **Awaiting explicit founder approval** before any code or migration work begins.

---

## 1. Executive Summary

The read-only technical audit ([PAINHUNTER_READ_ONLY_AUDIT_FULL.md](file:///home/antigravity/rafamcf-pixel/Painhunter/PAINHUNTER_READ_ONLY_AUDIT_FULL.md)) confirmed that PainHunter has a **solid MVP security foundation** (fail-closed server-side Admin auth, zero service-role leakage, strict 6-DNA constraints, exact 2-sample slot design, honest missing-data handling) — **but is not yet ready to scale from 16 draft dossiers to 100–1,000+ opportunities**.

This **Revision 2** plan incorporates PainHunter's **permanent `\$0` external data & API policy** alongside every **Critical**, **Important**, and **Optional** finding across **Sections 1–9** of the audit:

1. **Permanent `\$0` External Data & API Policy (NEW — Enforced in DB & Code):** No paid APIs, commercial data providers, or paid research databases — now or as future dependencies. Legacy paid adapter placeholders (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) are **excluded from planned dependencies** and blocked at the database layer (`is_paid = false` CHECK constraint required to enable any adapter).
2. **Data Integrity & Atomicity (Critical):** Replace multi-step non-atomic Admin API writes with single-transaction PostgreSQL RPCs that write data **and** append `admin_audit_logs` atomically.
3. **Hard Publish & Sample-Slot Gates (Critical):** Enforce readiness rules server-side **and** at the database layer so incomplete, unverified, legally unclear, or blocked drafts cannot be published or placed in Sample Slots 1 or 2.
4. **Transparent Confidence Scoring (Critical):** Replace the hardcoded `overallConfidence: "medium"` default in the Admin editor with a **deterministic, reproducible confidence engine** (independent of the DNA score) factoring in evidence quality, source reliability, relevance (`signal_scope`), freshness, publisher independence, contradictions, and completeness.
5. **Complete Evidence Integrity & Source Licensing (Critical):** Upgrade `data_source_configs` and `evidence_sources` with `access_conditions`, `collection_method`, `license_status`, `commercial_ok DEFAULT false`, license/ToS URLs, attribution requirements, storage permissions, terms-review dates, normalized URL dedupe, `last_verified_at`, reliability, market coverage, classification, contradiction stance, and immutable version history.
6. **`\$0` Scale-Ready Search, CSV Import & 5-Stage Pipeline (Pre-Scale):** Replace the unpaginated full-table discovery RPC with SQL-side full-text search, hierarchical market filtering (`GLB` / `MENA` / country), budget filtering, and pagination; add admin-only **5-stage staging tables** fed strictly by **manual research, CSV imports, official free APIs, and permitted open datasets** — scaling to 1,000+ opportunities without buying any data APIs.
7. **Live Supabase Verification (Critical):** Expand `rls_security.sql` with all missing negative tests and execute the full clean-database verification checklist once the founder connects a free Supabase development project.

**Estimated total pre-scale remediation effort:** **~52–78 engineering hours** (~6.5–10 focused working days, `[Assumption]`) at **`\$0` external data/API cost (permanent)**.

---

## 2. Mandatory Zero-Cost Data Policy & Cost Separation

### 2.1 Approved Permanent Data Sourcing Rules
- **Hard Budget:** **`\$0` permanently** for external data sources, research databases, and data APIs.
- **No Paid Dependencies:** Paid APIs, subscriptions, commercial data vendors, and paid research databases must **never** be added as required or planned dependencies.
- **Public ≠ Free for Commercial Reuse:** Every single source (even a free public webpage) must undergo documented legal/terms review before commercial display or automated collection. Unclear licensing or paywalls result in **exclusion from automated ingestion**.

### 2.2 Source Eligibility Classification (Approved vs. Excluded)

| Source / Category | Approved Method (`collection_method`) | Legal / Access Check Required | Allowed in Automated Ingestion? | Status Under `\$0` Policy |
| :--- | :--- | :--- | :---: | :---: |
| **Official government & regulatory portals** *(GOV.UK, ZATCA, EC, CMS, MeitY, FAO, ETA, GİB, national stats)* | `manual_research`, `csv_import`, `open_dataset_download`, `official_free_api` | Check reuse terms, attribution, and storage rules per portal | **Yes** *(only once `license_status` cleared)* | **Approved — Priority 1** |
| **World Bank Open Data API v2** | `official_free_api` / `open_dataset_download` | CC BY 4.0 attribution; verify third-party indicator metadata inside Data360 | **Yes** *(once terms date logged)* | **Approved — Priority 1** |
| **OpenAlex (free access)** | `official_free_api` / `open_dataset_download` | CC0 public domain; respect published free rate/usage limits without paid plan | **Yes** *(free tier only; no paid billing)* | **Approved — Priority 1** |
| **Official open-data portals & public datasets** *(UN Data, OECD open tables, Eurostat, national open-data hubs)* | `csv_import`, `open_dataset_download`, `official_free_api` | Verify license URL, attribution & commercial reuse per dataset | **Yes** *(only once cleared)* | **Approved — Priority 2** |
| **Google Trends (free access only)** | `manual_research` / `csv_import` *(manual CSV export only; alpha API only if free & approved)* | Verify current Google terms; **no unauthorized scraping**; label `interest_only` | **No scraping** *(manual CSV import only)* | **Approved (Conditional / Free Only)** |
| **Public company sites, product catalogues & pricing pages** | `manual_research` / `csv_import` | Check ToS / robots / copyright; link-only or short factual note as permitted | **No** *(manual spot-check; no scraping unless explicitly permitted)* | **Approved (Terms-Dependent)** |
| **Freely accessible papers & reports** | `manual_research` / `csv_import` | Confirm reuse/license (e.g., CC BY / CC0 / public gov); cite & paraphrase, never copy paywalled text | **Only CC/open-licensed feeds** | **Approved (Compatible License Only)** |
| **Product Hunt API v2** | — | Commercial use **prohibited** without written permission | **NO — Excluded** | **Excluded (License Restriction)** |
| **Apple App Store / Google Play review scrapers** | — | Official APIs cover only owned apps; 3rd-party scrapers carry ToS risk | **NO — Excluded** | **Excluded (ToS / Access Restriction)** |
| **Paid APIs & Commercial Databases** *(Gemini Paid Grounding, Tavily, DataForSEO, Similarweb, paid industry databases)* | — | Requires payment / subscription / unclear commercial rights | **NO — Hard Blocked in DB** | **Excluded Permanently (`paid_excluded`)** |

### 2.3 Explicit Cost Separation: Data Collection vs. Hosting / Infrastructure

| Cost Category | Policy & Cost | Current State (Dec 31, 2026) | Approval Required? |
| :--- | :--- | :--- | :---: |
| **External Data Sources & Data APIs** | **`\$0 / month` permanently** — manual research, CSV imports, World Bank, OpenAlex free access, official open-data portals, permitted public pages. | **`\$0`** | Permanent rule (no paid APIs allowed) |
| **PainHunter's Own Hosting & Infrastructure** *(Separate from data costs)* | Free local dev during build/remediation. Planned commercial launch stack (Vercel Pro `\$20/mo/seat` + Supabase Pro `\$25/mo/org` for backups, non-pausing DB & commercial Vercel hosting). | **`\$0`** *(nothing purchased or activated)* | **Yes — explicit founder approval required before activating** |

---

## 3. Preserved Product & Architecture Decisions (Unchanged)

| Decision | Locked Rule |
| :--- | :--- |
| **Business Model** | Commercial paid SaaS from launch — **no permanent free tier**. |
| **Initial Launch Pricing** *(not implemented yet)* | Founding Pass `\$39` / 90 days; Starter `\$19/mo`; Pro `\$49/mo`. *(Note: see Founder Decision #7 regarding the `"custom AI evaluations"` quota wording under the permanent `\$0` API policy.)* |
| **Discovery Preview vs. Paid** | Free homepage Requirement Finder (curated DB, zero external API calls) + **exact 2** unlocked Sample Showcases (`sample_slot IN (1, 2)`). Everything else preview-only for unpaid visitors. |
| **Stack** | Next.js (App Router, TypeScript, Tailwind CSS v4) + Supabase + PostgreSQL + Recharts + Zod. Planned commercial launch host: **Vercel Pro** (not purchased yet). |
| **Six DNA Dimensions (Strictly 6)** | `demand`, `competition`, `profit_potential`, `startup_cost`, `difficulty`, `market_trend`. **Larger hexagon = always better.** |
| **Supporting Factors** | **Market Size** and **Risk** stay separate on `dna_evaluations` — **never** added to the DNA hexagon. |
| **Missing-Data Honesty** | Missing dimensions stored as `null` (`insufficient_data`, `confidence = 'none'`). Never invent `50`. Refuse overall score if `>= 3` dimensions missing. |
| **Exact 14 Target Markets** | `GLB`, `US`, `GB`, `EU`, `MENA`, `DZ`, `MA`, `TN`, `EG`, `SA`, `AE`, `TR`, `IN`, `CN`. |
| **Language** | English-only MVP. |
| **16 Draft Dossiers & Sample Slots** | All 16 stay **draft-only** inside `painhunter_opportunity_dossiers.md`; **Slots 1 & 2 stay inactive**. |

---

## 4. Complete Audit Finding → Remediation Traceability Matrix

Every finding from **Sections 1–9** of [PAINHUNTER_READ_ONLY_AUDIT_FULL.md](file:///home/antigravity/rafamcf-pixel/Painhunter/PAINHUNTER_READ_ONLY_AUDIT_FULL.md) **plus** the new permanent `\$0` data policy controls (`ZERO-01` to `ZERO-03`) are mapped below.

| Audit Ref | Severity | Finding (Exact File / Table) | Fix ID | Proposed Fix | Phase | Tier |
| :--- | :---: | :--- | :---: | :--- | :---: | :---: |
| **§1.1** | Important | No DB-level check that `dna_evaluations.overall_dna_score` & `scored_dimensions_count` match child `dimension_scores` (`initial_schema.sql:158-223`) | **FIX-01** | Add `recompute_evaluation_dna_totals(eval_id)` + RPC/trigger recomputation so stored totals can never drift from `dimension_scores`. | R2 | Pre-Scale |
| **§1.2** | Important | 5/6 vs 6/6 comparability bias: equal mean with no completeness tie-break (`dna.ts:64-76`, `finder.ts:201-207`) | **FIX-02** | Keep raw DNA mean **unpenalized** for mathematical honesty, store `completeness_ratio`, show `"Preliminary (X/6)"` badge prominently, and rank complete `6/6` ahead of preliminary `5/6` on ties/close band (Decision #3). | R2 | MVP |
| **§1.3** | Optional | Missing axes plot at `0` on `DnaHexagonChart` (`dna-hexagon-chart.tsx:121-128`) | **FIX-03** | Render distinct dashed/hollow missing-axis marker and `N/A` tag alongside existing caption and tooltip. | R4 | Optional |
| **§1.4** | Info | `finder.ts:186` uses `50` fallback for `matchScore` (relevance only, not DNA) when no filters entered | **FIX-04** | Sort unscored non-sample rows below scored rows (`0` fallback with `"Unscored"` label) so `50` is never mistaken for a neutral DNA score. | R4 | Optional |
| **§2.1** | **Critical** | `overallConfidence: "medium"` & `marketSizeConfidence: "medium"` hardcoded in `opportunity-editor.tsx:96-100`; no confidence engine exists | **FIX-05** | Implement deterministic `computeConfidenceProfile()` (Section 5) in `src/lib/scoring/confidence.ts` + DB storage columns; compute server-side inside `admin_save_dna_evaluation` RPC; remove hardcoded UI strings; allow downgrade-only admin override with mandatory reason. | R2 | MVP / Pre-Scale |
| **§2.2** | **Critical** | Weak, outdated (>18 mo), conflicting, and duplicated sources do not affect confidence | **FIX-06** | Feed `reliability_score`, `published_date` freshness, `stance = 'contradicting'`, `signal_scope`, and normalized-URL/domain deduplication directly into `computeConfidenceProfile()`. | R2 | Pre-Scale |
| **§3.1** | **Critical** | No `UNIQUE(opportunity_id, url)` on `evidence_sources` — duplicate URLs inflate counts | **FIX-07** | Add `normalized_url TEXT NOT NULL` + `UNIQUE (opportunity_id, normalized_url)` partial index on active rows (`WHERE is_active = true`). | R1 | MVP |
| **§3.2** | **Critical** | Missing `last_verified_at` / `http_status` on `evidence_sources` | **FIX-08** | Add `last_verified_at TIMESTAMPTZ`, `last_checked_at TIMESTAMPTZ`, and `http_status SMALLINT`. | R1 | Pre-Scale |
| **§3.3** | **Critical** | Missing `reliability_score` / `source_tier` on `evidence_sources` | **FIX-09** | Add `reliability_score SMALLINT CHECK (0..100)` and `source_tier SMALLINT CHECK (1..4)`. | R1 | Pre-Scale |
| **§3.4** | **Critical** | Missing `market_coverage` on `evidence_sources` | **FIX-10** | Add `market_coverage TEXT[] NOT NULL DEFAULT '{}'` validated against `countries.code`. | R1 | Pre-Scale |
| **§3.5** | **Critical** | Missing source-level `evidence_classification` / `signal_scope` on `evidence_sources` | **FIX-11** | Add `evidence_classification` (`verified_fact`, `official_pricing`, `calculated_estimate`, `secondary_report`, `anecdotal_signal`) and `signal_scope` (`mandate_or_spend`, `pricing_benchmark`, `pain_signal`, `competition_proxy`, `market_size_only`, `interest_only`). | R1 | Pre-Scale |
| **§3.6** | **Critical** | No contradictory evidence tracking (`supporting` vs `contradicting`) | **FIX-12** | Add `stance` (`supporting`, `contradicting`, `contextual`, `inconclusive`) on `score_evidence_links` and `conflict_status` + `conflict_note` on `evidence_sources` & `dna_evaluations`. | R1 | Pre-Scale |
| **§3.7** | **Critical** | No historical source versions (`PATCH` overwrites; `DELETE` destroys + cascades into `score_evidence_links`) | **FIX-13** | Add immutable `evidence_source_versions` snapshot table + `is_active`, `version`, `superseded_by_id`, `retired_reason` on `evidence_sources`; convert Admin delete to **soft-retire** (`ON DELETE RESTRICT` on history). | R1 | Pre-Scale |
| **§3.8** | Important | No Admin UI for `score_evidence_links`, evidence Edit (`PATCH`), `licenseNote`, or `opportunity_countries` notes; `evidenceLinks[].dimension` uses `z.string()` (`admin/schemas.ts:60`) | **FIX-14** | Tighten `EvaluationSaveSchema.evidenceLinks[].dimension` to `DnaDimensionSchema`; build full UI controls in `opportunity-editor.tsx` for claim linking, stance, editing sources, licensing/access/collection fields, and country notes. | R3 | MVP |
| **§4.1** | **Critical** | `data_source_configs.commercial_ok` defaults to `true` (`initial_schema.sql:69`) | **FIX-15** | Change default to **`false`**; add `license_status` (`unreviewed` default) and DB CHECK requiring `is_paid = false AND commercial_ok = true AND license_status IN ('cleared_commercial','cleared_with_attribution') AND last_terms_verified_at IS NOT NULL` before enabling. | R1 | MVP |
| **§4.2** | **Critical** | Missing `license_url`, `tos_url`, `attribution_required`/`attribution_text`, `content_storage_permission`, `last_terms_verified_at` | **FIX-16** | Add all structured licensing fields **plus** `access_conditions` and `collection_method` to both `data_source_configs` and `evidence_sources`; remove hardcoded `licenseNote: null` in `opportunity-editor.tsx:159`. | R1 | MVP / Pre-Scale |
| **§5.1** | **Critical** | 5-stage discovery pipeline not implemented | **FIX-17** | Create additive 5-stage staging schema (`ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates` + `pg_trgm`) fed by **manual research, CSV imports & free official APIs only**. | R4 | Pre-Scale |
| **§5.2** | **Critical** | Server-side publish & sample-slot gates missing (`opportunities/[id]/route.ts:82-89`, `sample-slot/route.ts:50-58`) | **FIX-18** | Enforce publish/sample eligibility in **both** API layer **and** PostgreSQL triggers/RPCs (`get_opportunity_publish_blockers`), blocking missing evidence, broken URLs, `unresolved_conflict`, `commercial_ok = false`, `prohibited` storage, or unclear `license_status`. | R1 / R2 | MVP |
| **§5.3** | Optional | No `'in_review'` workflow status | **FIX-19** | Expand `opportunities.status` CHECK to `('draft', 'in_review', 'published', 'archived')`. | R4 | Pre-Scale |
| **§6.1** | **Critical** | Non-atomic Admin multi-step writes (`evaluation`, `sample-slot`, `opportunity_countries`) | **FIX-20** | Replace with 4 atomic PostgreSQL RPCs wrapping validation + multi-table writes + `admin_audit_logs` insert in one transaction. | R2 | MVP |
| **§6.2** | Important | `get_public_sample_health()` exposes draft slugs to all `authenticated` users while `/api/health` calls it anonymously and gets `null` | **FIX-21** | Restrict full `get_public_sample_health()` to `is_admin()`; add minimal redacted `get_public_sample_status()` (booleans + count only) for `/api/health`. | R2 | MVP |
| **§6.3** | Important | `recordAdminAudit` swallows insert errors (`audit.ts:19-22`) | **FIX-22** | Move audit inserts inside atomic PostgreSQL RPCs; make standalone helper return `{ ok, error }` and fail loudly (`500`). | R2 | MVP |
| **§6.4** | Important | Remaining triggers lack `SET search_path = public`; `evidence/route.ts` `DELETE` lacks UUID Zod validation | **FIX-23** | Pin `SET search_path = public` on all triggers/helpers; validate `evidenceId` and all `[id]` params as UUID. | R1 | MVP |
| **§6.5** | **Critical** | Unpaginated full-table `get_discovery_preview_opportunities()` & `GET /api/admin/opportunities` | **FIX-24** | Build SQL-side `search_discovery_preview_opportunities(...)` RPC with FTS + hierarchical market/budget/industry/type filters + pagination, plus paginated `admin_list_opportunities(...)`. | R3 | Pre-Scale |
| **§6.6** | **Critical** | Live Supabase migrations, seed & `rls_security.sql` not yet executed; negative tests missing | **FIX-25** | Expand `rls_security.sql` with all missing negative tests (Section 10) and run live checklist once free dev Supabase project is connected. | R5 | MVP Gate |
| **§7.1** | Info | 16 dossiers draft-only outside repo; Slots 1–2 inactive | **PRESERVE** | Zero seeding or slot activation during remediation. | All | Locked |
| **POLICY** | **Critical** | Legacy paid adapter entries in `data_source_configs` seed (`taxonomy_and_plans.sql:157-188`) and `ADAPTER_REGISTRY` (`datasources/adapter.ts:64-89`) reference paid APIs (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) | **ZERO-01** | Reclassify legacy paid entries as `is_enabled = false`, `is_paid = true`, `license_status = 'paid_excluded'`, remove them from **planned dependencies** in `ADAPTER_REGISTRY` and `/analyze`, and enforce `is_paid = false` at DB CHECK level before enabling any source. | R1 / R3 | MVP |
| **POLICY** | **Critical** | No built-in `\$0` bulk ingestion mechanism for scaling from 16 → 100–1,000+ opportunities without APIs | **ZERO-02** | Design Admin **CSV Import** (`csv_import`) into Stage 1 `source_observations` with header validation, license/terms check, URL normalization, and `content_hash` deduplication — **\$0 cost**. | R4 | Pre-Scale |
| **POLICY** | Important | `/pricing` & `COMMERCIAL_PLANS` (`constants.ts:234-297`) reference `5 / 15 / 25 custom AI evaluations` requiring paid APIs in Phase 5 | **ZERO-03** | Flag for founder decision (Decision #7) before changing any pricing/copy — replace with `\$0`-compliant value proposition or clarify infrastructure vs. external API policy. | Decision | MVP |

---

## 5. Transparent Confidence-Scoring System Design

Confidence answers: ***"How strongly does our verified, current, independent, legally cleared evidence support this score?"***
It is **strictly independent** of the DNA favorability score.

### 5.1 Per-Dimension Confidence Score (0–100)

Computed from **only active, linked `score_evidence_links`** attached to that dimension:

| Factor | Weight | Deterministic Rule |
| :--- | :---: | :--- |
| **1. Source Reliability** (`R`) | **25%** | Average `reliability_score` (0–100) of linked active sources *(broken/unverified = `0`)*. Tier guide: Gov/Regulator `90`, Multilateral (`World Bank`, `OECD`, `FAO`) `90`, Academic `82`, Official Pricing `88`, Industry Report `72`, News citing primary `62`, Marketplace Listing `65`, Unverified blog `30`. |
| **2. Evidence Quality & Verification** (`Q`) | **20%** | `verified` primary fact = `100`, `verified` secondary = `75`, `partial` = `50`, `unverified` = `15`, `broken` = `0`. Averaged across linked active sources. |
| **3. Relevance / Signal Scope** (`S`) | **20%** | Measures fit between source type and dimension (uses **best-fit** linked source):<br>• **`demand`**: `mandate_or_spend` = `100`, `pricing_benchmark` = `85`, `pain_signal` = `75`, `market_size_only` = `35`, `interest_only` = `25`.<br>• **`competition`**: `competition_proxy` / `pricing_benchmark` = `90`, `market_size_only` = `25`.<br>• **`startup_cost`**: `official_pricing` = `95`, `calculated_estimate` = `70`, `qualitative` = `35`. |
| **4. Freshness** (`F`) | **15%** | Based on `published_date` *(checking an old URL today does not make stale data fresh)*:<br>• `<= 12 mo`: `100` · `12–18 mo`: `75` · `18–30 mo`: `40` *(Aging)* · `> 30 mo`: `15` · `NULL`: `25`. |
| **5. Independence** (`I`) | **20%** | Count **distinct normalized root domains** (`COUNT(DISTINCT publisher_domain)`) among `verified`/`partial` active linked sources:<br>• `0`: `0` · `1` source: `45` · `2`: `75` · `3+`: `100`. *(Duplicates/same site count as **1**.)* |

```text
raw_dim_conf = round(0.25*R + 0.20*Q + 0.20*S + 0.15*F + 0.20*I)
```

- **Contradiction Penalty:** `none` (`−0`), `minor_variance` (`−10`), `unresolved_conflict` (**`−30` AND cap at `low` / max `49`**).
- **Anti-Overconfidence Caps:**
  - `0` active linked `verified` sources → cap at `low` (`max 49`).
  - `data_status = 'qualitative_estimate'` → cap at `medium` (`max 74`).
  - `data_status = 'insufficient_data'` → **strictly `null` score and `confidence = 'none'`**.

### 5.2 Overall Evaluation Confidence Score (0–100)

```text
completeness_pct = (scored_dimensions_count / 6) * 100
mean_dim_conf    = mean(dim_conf for scored dimensions)
overall_conf     = round(0.80 * mean_dim_conf + 0.20 * completeness_pct)
```

- **Overall Caps:** `<4` scored dimensions → `none` (`null`); any `unresolved_conflict` → cap at **`medium`**; `<6/6` scored → cap at **`medium`**.
- **Mapping:** `75–100` = `high`, `50–74` = `medium`, `1–49` = `low`, `null` = `none`.
- **Manual Override Rule:** Admins may **downgrade** confidence only with a mandatory `override_reason` logged in `admin_audit_logs`. Silent upgrades above the formula cap are blocked.

### 5.3 Illustrative Walkthrough *(Conceptual Only — Dossiers NOT Modified)*
- **UK MTD-style dossier (6/6, fresh GOV.UK primary sources, no conflicts):** Strong primary dims with qualitative competition/cost dims capped at `medium` → honest `medium`–`high` depending on per-dimension links.
- **Algeria E-Payment-style dossier (5/6, `competition = null`):** Completeness `83.3`, capped at **`medium`** due to missing dimension.
- **Turkey e-Fatura-style dossier (conflicting TRY 2M vs TRY 3M threshold):** `−30` penalty caps Demand at **`low`** and flags `unresolved_conflict` → blocked from publishing until resolved.

---

## 6. Proposed Database Schema Changes (Blueprint — NOT Created Yet)

All migrations are **strictly additive**, timestamped **after** `20261231180200_hardening_and_sample_health.sql`. Zero destructive drops.

### 6.1 Part A — `data_source_configs` & `evidence_sources` (Zero-Cost + Full Licensing + Versioning)

**`public.data_source_configs` changes:**
- `ALTER COLUMN commercial_ok SET DEFAULT false;`
- `access_conditions TEXT` *(rate limits, login/API-key requirements, free-tier terms, robot/scrape prohibitions)*
- `collection_method TEXT NOT NULL DEFAULT 'manual_research' CHECK (collection_method IN ('manual_research', 'csv_import', 'official_free_api', 'open_dataset_download'))`
- `license_status TEXT NOT NULL DEFAULT 'unreviewed' CHECK (license_status IN ('cleared_commercial', 'cleared_with_attribution', 'restricted_no_auto', 'unclear_excluded', 'paid_excluded', 'unreviewed'))`
- `license_url TEXT CHECK (license_url IS NULL OR license_url ~* '^https?://')`
- `tos_url TEXT CHECK (tos_url IS NULL OR tos_url ~* '^https?://')`
- `attribution_required BOOLEAN NOT NULL DEFAULT true`
- `attribution_text TEXT`
- `content_storage_permission TEXT NOT NULL DEFAULT 'link_only' CHECK (content_storage_permission IN ('link_only', 'short_excerpt', 'summary_only', 'full_text_allowed', 'prohibited'))`
- `max_cache_days INTEGER CHECK (max_cache_days IS NULL OR max_cache_days >= 0)`
- `last_terms_verified_at TIMESTAMPTZ`
- `terms_verified_by UUID REFERENCES public.profiles(id) ON DELETE SET NULL`
- **Hard Zero-Cost & Legal Gate CHECK Constraint:**
  ```sql
  CONSTRAINT data_source_zero_cost_and_legal_gate CHECK (
    is_enabled = false
    OR (
      is_paid = false
      AND commercial_ok = true
      AND license_status IN ('cleared_commercial', 'cleared_with_attribution')
      AND last_terms_verified_at IS NOT NULL
    )
  )
  ```
  *Effect: It becomes **impossible** in PostgreSQL to enable any paid source, any unreviewed source, or any source with unclear/restricted licensing.*

**`public.evidence_sources` additions:**
- **Collection & Access Documentation:**
  - `collection_method TEXT NOT NULL DEFAULT 'manual_research' CHECK (collection_method IN ('manual_research', 'csv_import', 'official_free_api', 'open_dataset_download'))`
  - `access_conditions TEXT` *(e.g., `"Free public web page, no login"`, `"CC BY 4.0 JSON API, no key"`)*
- **Deduplication & Provenance:**
  - `normalized_url TEXT NOT NULL` *(lowercased scheme+host, strip UTM/fbclid/gclid/`#fragment`/trailing `/`)*
  - `publisher_domain TEXT` *(root domain for independence count)*
  - `content_hash TEXT` *(SHA-256 of normalized excerpt)*
- **Quality, Relevance, Coverage & Conflict:**
  - `source_tier SMALLINT CHECK (source_tier BETWEEN 1 AND 4)`
  - `reliability_score SMALLINT CHECK (reliability_score BETWEEN 0 AND 100)`
  - `market_coverage TEXT[] NOT NULL DEFAULT '{}'` *(validated against `countries.code`)*
  - `signal_scope TEXT NOT NULL DEFAULT 'market_size_only' CHECK (signal_scope IN ('mandate_or_spend', 'pricing_benchmark', 'pain_signal', 'competition_proxy', 'market_size_only', 'interest_only'))`
  - `evidence_classification TEXT NOT NULL DEFAULT 'secondary_report' CHECK (evidence_classification IN ('verified_fact', 'official_pricing', 'calculated_estimate', 'secondary_report', 'anecdotal_signal'))`
  - `conflict_status TEXT NOT NULL DEFAULT 'none' CHECK (conflict_status IN ('none', 'minor_variance', 'unresolved_conflict'))`
  - `conflict_note TEXT`
  - `last_verified_at TIMESTAMPTZ`, `last_checked_at TIMESTAMPTZ`, `http_status SMALLINT`
- **Per-Source Licensing Overrides:**
  - `commercial_ok BOOLEAN` *(nullable = inherit from `data_source_configs`; `false` blocks publish)*
  - `license_status TEXT CHECK (license_status IS NULL OR license_status IN ('cleared_commercial', 'cleared_with_attribution', 'restricted_no_auto', 'unclear_excluded', 'paid_excluded', 'unreviewed'))`
  - `license_url TEXT CHECK (license_url IS NULL OR license_url ~* '^https?://')`
  - `attribution_required BOOLEAN`
  - `attribution_text TEXT`
  - `content_storage_permission TEXT CHECK (content_storage_permission IS NULL OR content_storage_permission IN ('link_only', 'short_excerpt', 'summary_only', 'full_text_allowed', 'prohibited'))`
  - `terms_verified_at TIMESTAMPTZ`
- **Historical Versioning & Soft-Retire:**
  - `version INTEGER NOT NULL DEFAULT 1`
  - `is_active BOOLEAN NOT NULL DEFAULT true`
  - `superseded_by_id UUID REFERENCES public.evidence_sources(id) ON DELETE SET NULL`
  - `retired_at TIMESTAMPTZ`, `retired_reason TEXT`
- **Unique Active URL Index:**
  `CREATE UNIQUE INDEX idx_evidence_sources_opp_norm_url_active ON public.evidence_sources (opportunity_id, normalized_url) WHERE is_active = true;`
- **Storage Permission Trigger:** Reject non-null `excerpt` when effective `content_storage_permission IN ('link_only', 'prohibited')`.

**New Immutable Table `public.evidence_source_versions`:**
- `id UUID PK`, `evidence_source_id UUID NOT NULL REFERENCES evidence_sources(id) ON DELETE RESTRICT`, `version INTEGER NOT NULL`, `snapshot JSONB NOT NULL`, `change_reason TEXT`, `changed_by UUID`, `created_at TIMESTAMPTZ`, `UNIQUE (evidence_source_id, version)`.
- Auto-populated on every `UPDATE` / soft-retire via trigger. RLS: Admin `SELECT` only (append-only; no `UPDATE`/`DELETE`).

**`public.score_evidence_links` additions:**
- `stance TEXT NOT NULL DEFAULT 'supporting' CHECK (stance IN ('supporting', 'contradicting', 'contextual', 'inconclusive'))`
- `claim_key TEXT`
- `updated_at TIMESTAMPTZ NOT NULL DEFAULT timezone('utc', now())`

### 6.2 Part B — `dna_evaluations` Confidence, Completeness & Conflict Columns
- On `dna_evaluations`: `confidence_score SMALLINT CHECK (0..100)`, `confidence_version TEXT NOT NULL DEFAULT 'conf_v1'`, `confidence_breakdown JSONB NOT NULL DEFAULT '{}'`, `confidence_override_reason TEXT`, `has_unresolved_conflict BOOLEAN NOT NULL DEFAULT false`, `completeness_ratio NUMERIC(4,3) CHECK (0..1)`.
- On `dimension_scores`: `confidence_score SMALLINT CHECK (0..100)`, `confidence_breakdown JSONB NOT NULL DEFAULT '{}'`.

### 6.3 Part C — Workflow State & DB-Level Publish / Sample-Slot Gates
- Expand `opportunities.status` CHECK: `('draft', 'in_review', 'published', 'archived')`.
- Add `published_at TIMESTAMPTZ`, `approved_by_admin_id UUID`, `review_note TEXT`.
- **`get_opportunity_publish_blockers(p_opp_id UUID) RETURNS TEXT[]`** — returns `{}` **only** when:
  1. `>= 1` target market (`opportunity_countries`).
  2. Current DNA evaluation exists (`is_current = true`) with `scored_dimensions_count >= 4`.
  3. `>= 1` active `evidence_sources` row and `>= 1` active `verified` source.
  4. `0` active sources with `verification_status = 'broken'`.
  5. `0` active sources with `conflict_status = 'unresolved_conflict'`.
  6. `0` active sources marked `commercial_ok = false`, `content_storage_permission = 'prohibited'`, or `license_status IN ('paid_excluded', 'unclear_excluded')`.
- **Trigger `trg_opportunities_enforce_publish_and_slots` (`BEFORE INSERT OR UPDATE OF status, is_public_sample, sample_slot`):**
  - Blocks publishing or slotting if `get_opportunity_publish_blockers(NEW.id)` is non-empty.
  - Auto-clears `is_public_sample = false, sample_slot = NULL` whenever `NEW.status <> 'published'`.

### 6.4 Part D — Atomic Transactional RPCs (`SECURITY DEFINER`, fixed `search_path`)
1. `admin_save_dna_evaluation(p_opportunity_id, p_payload)` — verifies `is_admin()`, computes DNA totals + confidence breakdown inside the transaction, rotates `is_current = false` → inserts v(N+1) + 6 `dimension_scores` + `score_evidence_links` + `admin_audit_logs` atomically.
2. `admin_assign_sample_slot(p_opportunity_id, p_sample_slot)` — verifies `is_admin()`, locks rows `FOR UPDATE`, enforces publish blockers, clears previous occupant + assigns new slot + logs audit atomically, returns `get_public_sample_health()`.
3. `admin_update_opportunity_countries(p_opportunity_id, p_countries JSONB)` — verifies `is_admin()`, validates `>= 1` valid country codes, upserts notes + removes unselected + logs audit atomically.
4. `admin_transition_opportunity_status(p_opportunity_id, p_new_status, p_review_note)` — enforces valid transitions + publish blockers + auto-clears sample slot + stamps `published_at` / `approved_by_admin_id` + logs audit atomically.
5. **Health RPC Split:** Lock `get_public_sample_health()` to `is_admin()` (never leaks draft slugs); add redacted `get_public_sample_status()` (`anon`/`authenticated`, booleans + count only) for `/api/health`.

### 6.5 Part E — SQL-Side Filtering & Pagination RPCs
- `search_discovery_preview_opportunities(p_query, p_country_code, p_budget_band, p_industry_slug, p_type, p_category_slug, p_limit, p_offset)` — `GIN` FTS, hierarchical `GLB`/`MENA`/country matching, budget rank `<=`, `total_count`, preview-safe columns only (zero URLs/excerpts/rationales), returns `confidence_score`, `completeness_ratio`, `is_preliminary`, `has_unresolved_conflict`.
- `admin_list_opportunities(p_status, p_readiness, p_country_code, p_search, p_limit, p_offset)` — paginated Admin table query.

### 6.6 Part F — 5-Stage Continuous Discovery Pipeline (`\$0` Ingestion Only — Admin-Only RLS)
- `CREATE EXTENSION IF NOT EXISTS pg_trgm;`
- **`ingestion_runs`** — tracks manual CSV imports and free official API pulls (`adapter_key`, `collection_method`, `started_at`, `completed_at`, `status`, `items_seen`, `items_inserted`, `items_deduped`, `items_rejected_license`, `error_log`). *(No paid cost column needed for external APIs — hard-enforced `\$0` policy!)*
- **`source_observations` (Stage 1)** — raw immutable snippets from manual entry, CSV upload, or cleared free official APIs (`ingestion_run_id`, `data_source_id`, `collection_method`, `access_conditions`, `url`, `normalized_url`, `publisher_domain`, `title`, `snippet`, `published_date`, `retrieved_at`, `market_coverage[]`, `source_tier`, `reliability_score`, `signal_scope`, `content_hash`, licensing columns). `UNIQUE (normalized_url, content_hash)`.
- **`pain_points` (Stage 2)** — structured buyer/B2B problems (`title`, `description`, `segment`, `market_codes[]`, `industry_id`, `status`).
- **`observation_pain_links`** — M:N link (`observation_id`, `pain_point_id`, `stance`, `extracted_quote`).
- **`opportunity_candidates` (Stage 3)** — proposed concepts (`title`, `summary`, `type`, `proposed_country_codes[]`, `industry_id`, `category_id`, `dedupe_key`, `duplicate_of_opportunity_id`, `similarity_score`, `status`, `promoted_opportunity_id`) with `GIN (title gin_trgm_ops)`.
- **RLS:** **Admin-only** across all 5 tables. Zero `anon`, zero `authenticated` (including paid users). Zero automated path to `published` or `sample_slot`.

### 6.7 Part G — SQL Hygiene
Pin `SET search_path = public` on `set_updated_at()`, `update_opportunity_search_vector()`, `check_score_evidence_same_opportunity()`, and every new function/trigger.

---

## 7. Proposed Migration Order & Dependencies

All new migrations are sequential 14-digit Supabase CLI timestamps placed **after** `20261231180200`. **Existing 3 migrations remain untouched.**

```mermaid
flowchart TD
    E1["Existing: 20261231180000_initial_schema.sql"] --> E2["Existing: 20261231180100_rls_policies.sql"]
    E2 --> E3["Existing: 20261231180200_hardening_and_sample_health.sql"]
    E3 --> M1["M1: Zero-Cost Policy, Licensing, Evidence & Versioning"]
    M1 --> M2["M2: Confidence, DNA Totals & Publish/Slot Gates"]
    M2 --> M3["M3: Atomic Admin RPCs & Redacted Health Status"]
    M3 --> M4["M4: SQL-Side Filtering & Paginated Search RPCs"]
    M4 --> M5["M5: 5-Stage $0 Pipeline & pg_trgm (Admin-Only)"]
    M5 --> T["Expanded rls_security.sql (Live Verification)"]
```

| Order | Planned Migration | Contents | Depends On |
| :---: | :--- | :--- | :---: |
| **M1** | `*_zero_cost_licensing_evidence_versioning.sql` | `normalize_url()`, `data_source_configs` zero-cost/legal CHECK (`is_paid = false`, `commercial_ok DEFAULT false`, `license_status`, `access_conditions`, `collection_method`, `license_url`, `tos_url`, `attribution_*`, `content_storage_permission`, `last_terms_verified_at`), `evidence_sources` upgrades + `UNIQUE` active normalized URL + storage trigger, `evidence_source_versions`, `score_evidence_links.stance`, `search_path` pins | `20261231180200` |
| **M2** | `*_confidence_dna_totals_and_publish_gates.sql` | `dna_evaluations` & `dimension_scores` confidence/completeness/conflict columns, `'in_review'` status, `recompute_evaluation_dna_totals()`, `get_opportunity_publish_blockers()`, `trg_opportunities_enforce_publish_and_slots` | **M1** |
| **M3** | `*_atomic_admin_rpcs_and_health_split.sql` | 4 atomic Admin RPCs, restrict `get_public_sample_health()` to `is_admin()`, add redacted `get_public_sample_status()` | **M2** |
| **M4** | `*_paginated_discovery_and_admin_search.sql` | `search_discovery_preview_opportunities(...)`, `admin_list_opportunities(...)`, composite indexes | **M2**, **M3** |
| **M5** | `*_five_stage_zero_cost_pipeline.sql` | `pg_trgm`, `ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates`, admin-only RLS | **M1** |

*Seed note (`supabase/seed/taxonomy_and_plans.sql`):* Once approved, update `data_source_configs` rows to document `access_conditions`, `collection_method`, `license_url`, `attribution_*`, `content_storage_permission`, and `last_terms_verified_at` — explicitly setting `is_paid = true`, `is_enabled = false`, `license_status = 'paid_excluded'` on legacy placeholders (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`). **Zero opportunities seeded.**

---

## 8. Proposed API & UI Changes

### 8.1 Core Libraries (`src/lib/`)
- **New `src/lib/scoring/confidence.ts`:** Deterministic Section 5 engine + unit tests.
- **Update `src/lib/datasources/adapter.ts`:** Remove `gemini_grounding`, `tavily_search`, and `commercial_seo_placeholder` as planned dependencies; keep **only `\$0` approved sources** (`curated_research`, `world_bank_v2`, `openalex`, plus explicit `csv_import` and `official_open_data` registry entries with full license metadata & `isPaid: false`).
- **Update `src/lib/scoring/dna.ts`:** Add `completenessRatio` & `compareDnaCompleteness()` (raw DNA math unchanged).
- **Update `src/lib/validation/schemas.ts` & `src/lib/admin/schemas.ts`:** Add `UuidSchema`, `CollectionMethodSchema`, `LicenseStatusSchema`, `StoragePermissionSchema`, `SignalScopeSchema`, `EvidenceClassificationSchema`, `ConflictStatusSchema`, `StanceSchema`, `normalizeEvidenceUrl()`; tighten `evidenceLinks[].dimension` to `DnaDimensionSchema`.
- **Update `src/lib/admin/quality.ts` & `src/lib/admin/audit.ts`:** Sync publish blockers (including `license_status`, `commercial_ok = false`, `prohibited` storage, `broken`, `unresolved_conflict`); return explicit `{ ok, error }` from `recordAdminAudit`.
- **Update `src/lib/supabase/repository.ts` & `src/lib/matching/finder.ts`:** Call paginated `search_discovery_preview_opportunities(...)`; replace `50` display fallback; add completeness-aware tie-breaking (Decision #3).

### 8.2 API Routes (`src/app/api/`)
| Endpoint | Change |
| :--- | :--- |
| `GET /api/health` | Call redacted `get_public_sample_status()` (safe for anon, zero unpublished slugs). |
| `POST /api/match` | Accept `page`, `pageSize` (max `50`), `categorySlug`; delegate to `search_discovery_preview_opportunities(...)`; `aiApiCalled: false`. |
| `GET /api/admin/opportunities` | Paginated via `admin_list_opportunities(...)`. |
| `PATCH /api/admin/opportunities/[id]` | Validate UUID; route status & country changes through atomic RPCs; return `422` on publish blockers. |
| `PUT /api/admin/opportunities/[id]/evaluation` | Validate UUID; call atomic `admin_save_dna_evaluation` RPC; return server-computed DNA **and** confidence breakdown. |
| `PUT /api/admin/opportunities/[id]/sample-slot` | Validate UUID; call atomic `admin_assign_sample_slot` RPC; reject ineligible rows with `422`. |
| `POST / PATCH / DELETE /api/admin/opportunities/[id]/evidence` | Validate UUID (including `DELETE` query param!); return `409` on normalized URL dupes; store full licensing/access/collection fields; `DELETE` performs **soft-retire** with version snapshot. |
| *(New in R4 — Admin-only)* `POST /api/admin/pipeline/import-csv` | Validates & imports CSV rows into Stage 1 `source_observations` with license check (`commercial_ok`, `license_status`, `access_conditions`, `terms_verified_at`), URL normalization, and `content_hash` dedupe (**`\$0` external cost**). |

### 8.3 UI Changes (`src/components/`, `src/app/`)
- **`src/components/admin/opportunity-editor.tsx`:** Remove hardcoded `"medium"` defaults; display live computed confidence breakdown (+ downgrade-only override with reason); add **evidence Edit drawer**, **soft-retire**, **version history viewer**, **licensing/access/collection fields**, **`score_evidence_links` claim+stance selector**, and **`opportunity_countries` notes editor**.
- **`src/components/admin/opportunities-manager.tsx`:** Add pagination, search, `'in_review'` tab, and visual blocker lock on `Publish`.
- **`src/app/analyze/page.tsx`:** Update adapter registry display to reflect the **permanent `\$0` data policy** (removing paid API placeholders as planned dependencies) and clarify how custom/curated analysis works without paid APIs (pending Decision #7).
- **`src/components/dna-hexagon-chart.tsx` & `opportunity-preview-card.tsx`:** Show derived confidence badge, `"Preliminary (X/6)"` pill, public-safe conflict indicator, and optional dashed missing-axis marker.
- *(New in R4)* **`/admin/pipeline`:** Admin-only view for CSV upload, `ingestion_runs`, `source_observations`, `pain_points`, and `opportunity_candidates` (with trigram duplicate warnings).

---

## 9. Security & Transaction Design

1. **4-Layer Defense in Depth:** Fail-closed Next.js guard (`requireAdminContext()`) → Zod strict validation → **24/24 tables RLS-enabled** (18 existing + 6 new) → DB triggers & atomic RPCs.
2. **Zero Service-Role Exposure:** All routes use `NEXT_PUBLIC_SUPABASE_URL` + `NEXT_PUBLIC_SUPABASE_ANON_KEY` with caller JWTs inside RLS-aware clients.
3. **Hard DB-Level `\$0` & Licensing Guard:** `data_source_zero_cost_and_legal_gate` CHECK prevents any paid, unreviewed, or legally unclear source from ever being enabled.
4. **Hard Automation Boundary:** Future free-source scripts/CSV imports can write **only** to `ingestion_runs` and Stages 1–3 (`admin`-only). DB triggers + RLS make automated publishing or Sample Slot activation impossible.

---

## 10. Expanded RLS Negative Tests & Live Supabase Verification Plan

*(To be executed ONLY once founder connects a free Supabase development project — NOT yet executed.)*

### 10.1 Tests to Add to `supabase/tests/rls_security.sql`
1. **Unhealthy Sample Slots:** `get_public_sample_health()` returns `is_healthy = false` when Slot 2 is empty, `draft`/`in_review`, or has `0` verified sources.
2. **Redacted Health Check:** `anon` rejected on `get_public_sample_health()`, succeeds on `get_public_sample_status()` with **zero slugs/titles**.
3. **Zero-Cost & Legal DB Gate:** Attempting to set `is_enabled = true` on a `data_source_configs` row with `is_paid = true`, `commercial_ok = false`, `license_status = 'unclear_excluded'`, or `last_terms_verified_at IS NULL` → **raises check violation**.
4. **Publish & Slot Blockers:** Attempting to publish or slot an opportunity with `0` evidence, `<4` scored dims, `broken` source, `unresolved_conflict`, or `commercial_ok = false` / `prohibited` storage → **raises exception even for admin**.
5. **Auto-Clear Sample Slot on Unpublish:** Moving a Slot 1 row back to `draft`/`archived` clears `is_public_sample` and `sample_slot`.
6. **Cross-Opportunity Link Rejection:** `trg_score_evidence_same_opp` rejects cross-opportunity `score_evidence_links`.
7. **Immutable Audit & Evidence History:** Even `admin` is blocked from `UPDATE`/`DELETE` on `admin_audit_logs` and `evidence_source_versions`.
8. **Unpaid Write Blocks:** Unpaid `authenticated` blocked from writing `saved_opportunities`, `comparison_sets`, `entitlements`, `usage_counters`, `evidence_sources`, `dna_evaluations`, `opportunities`, and all 5 pipeline tables.
9. **Pipeline Admin-Only Lock:** `anon` and **paid** `authenticated` receive `0 rows` / permission denied on all 5 pipeline tables.
10. **URL Deduplication & Storage Permission:** Active duplicate normalized URL rejected (`?utm_source=x` vs trailing `/`); non-null `excerpt` rejected when `content_storage_permission = 'link_only'`.
11. **Atomic Rollback Verification:** Failing `admin_save_dna_evaluation` midway preserves prior `is_current = true` evaluation untouched.
12. **Draft / `in_review` Isolation:** Paid user gets `0` `draft`/`in_review` rows via direct query and `search_discovery_preview_opportunities()`.

### 10.2 Live Supabase Execution Checklist
1. Founder creates free Supabase dev project and stores keys locally in `.env.local` *(never paste secrets in chat)*.
2. Verify `auth.users` fixture compatibility with hosted GoTrue.
3. Run `npx supabase db push --include-seed` (3 existing migrations + M1–M5 + updated `taxonomy_and_plans.sql` — **0 opportunities seeded**).
4. Execute `supabase/tests/rls_security.sql` (`BEGIN; ... ROLLBACK;`) — require **100% PASS**.
5. Promote founder profile to `role = 'admin'`, verify `/admin/**` & `/api/admin/**` (`401` logged out, `403` ordinary user, `200` admin).
6. Confirm `GET /api/health` returns redacted `sampleSlotHealth` with `isHealthy: false` (Slots 1 & 2 remain inactive).

---

## 11. Phased Implementation Plan, Effort & Acceptance Criteria

| Phase | Scope | Est. Effort `[Assumption]` | External Data Cost | Key Acceptance Criteria |
| :---: | :--- | :---: | :---: | :--- |
| **R1 — `\$0` Licensing, Evidence & DB Hygiene** | Migration **M1** + Zod updates + `evidence/route.ts` soft-retire/UUID/dedupe + `search_path` pins + clean `ADAPTER_REGISTRY` | **12–16 hrs** | **`\$0`** | Unit tests pass for URL normalization, `is_paid = false` gate, `commercial_ok DEFAULT false`, storage permission check, UUID reject on `DELETE`; zero paid APIs listed as planned. |
| **R2 — Confidence Engine, Publish Gates & Atomic RPCs** | `src/lib/scoring/confidence.ts` + Migrations **M2 & M3** + update `evaluation`, `sample-slot`, `opportunities/[id]`, `health` APIs + `audit.ts` | **14–20 hrs** | **`\$0`** | Unit tests pass for 5-factor confidence formula, contradiction `−30` cap, `<6/6` cap, 5/6 vs 6/6 logic; DB blocks ineligible publish/slot; atomic rollback & redacted `/api/health` verified. |
| **R3 — Paginated Search & Admin UI Upgrades** | Migration **M4** + paginated `repository.ts`/`/api/match`/`GET /api/admin/opportunities` + full `opportunity-editor.tsx` & `opportunities-manager.tsx` + `/analyze` `\$0` update | **14–22 hrs** | **`\$0`** | Browser QA (`1280×800` & `390×844`) verifies confidence breakdown, evidence Edit/Link/Version/Licensing UI, publish lock, pagination, and zero paid-API claims. |
| **R4 — 5-Stage `\$0` Pipeline, CSV Importer & Optional Polish** | Migration **M5** (`pg_trgm`, 5 staging tables, `'in_review'` status) + `/admin/pipeline` CSV importer + optional chart missing-axis polish | **8–14 hrs** | **`\$0`** | CSV dry-run validates licensing/access columns, dedupes URLs+hashes, flags trigram near-duplicates; admin-only RLS confirmed; zero path to auto-publish. |
| **R5 — Expanded RLS Suite & Live Dev Verification** | Expand `rls_security.sql` (all 12 checks), execute against free Supabase dev project | **4–6 hrs** | **`\$0`** | **100% PASS** on live Supabase; real auth tests across guest/unpaid/paid/admin; **0 dossiers seeded, 0 sample slots active**. |

**Total Estimated Effort:** **~52–78 engineering hours** (~6.5–10 working days, `[Assumption]`) · **External Data/API Cost: `\$0` (permanent)**.

---

## 12. Rollback & Data-Integrity Strategy

- **Zero Destructive Drops:** Migrations **M1–M5** are strictly additive; original 3 migrations remain unchanged.
- **Transactional Migrations:** Each SQL file executes inside a transaction via Supabase CLI; any constraint/syntax error rolls back cleanly.
- **Expand-and-Contract RPCs:** Keep `get_discovery_preview_opportunities()` temporarily until all callers switch cleanly to `search_discovery_preview_opportunities()`.
- **Soft-Retire History:** `evidence_sources` uses `is_active = false` + `evidence_source_versions` (`ON DELETE RESTRICT`) so evidence history is never accidentally erased.
- **Pre-Migration Backup:** Take a Supabase snapshot / `pg_dump` before pushing to any database holding real dossiers.
- **Safe RLS Dry Runs:** `rls_security.sql` always wraps fixtures inside `BEGIN; ... ROLLBACK;`.

---

## 13. Clear Scope Separation: MVP vs. Pre-Scale vs. Future *(All `\$0` Data Budget)*

| Tier | Included Items | Explicitly Excluded |
| :--- | :--- | :--- |
| **MVP (Before First Real Dossiers & Launch)** | • Fix hardcoded `overallConfidence` (R2)<br>• Atomic RPCs + tx audit logging (R2)<br>• Server + DB publish/sample-slot gates (R2)<br>• Hard `\$0` & legal DB gate (`is_paid = false`, `commercial_ok DEFAULT false`, `license_status`, `access_conditions`, `collection_method`, terms dates) (R1)<br>• Normalized URL dedupe, redacted `/api/health`, `search_path` pins, UUID checks (R1–R2)<br>• Expanded Admin UI for evidence/licensing/claim links (R3)<br>• Expanded `rls_security.sql` + live Supabase test (R5) | **ALL paid APIs/vendors**, unauthorized scraping, automated publishing, payment webhooks |
| **Pre-Scale (Before 100 → 1,000+ Opportunities)** | • Full `evidence_source_versions`, `conflict_status`, `last_verified_at`, `http_status`, `market_coverage`, `signal_scope` (R1)<br>• SQL-side filtered & paginated discovery/Admin RPCs (R3)<br>• 5-stage pipeline tables + `pg_trgm` dedupe + **`\$0` CSV Importer** + `'in_review'` state (R4)<br>• 5/6 vs 6/6 completeness-aware ranking (R2) | Paid enrichment APIs, paid AI research tiers, `pgvector` until 1,000+ needed |
| **Future Enhancements (Strictly Free Data Only)** | • Live **free** `world_bank_v2` & **free** `openalex` open-data sync adapters (zero billing keys)<br>• Free open-data portal CSV/JSON importers (Eurostat, UN Data, national portals)<br>• Scheduled free HTTP link-status & 18-month aging checks<br>• Optional `pgvector` semantic dedupe (inside existing PostgreSQL DB at `\$0` extra API cost)<br>• Multi-reviewer roles & approved MoR billing when founder is ready | **Paid data APIs, commercial SEO/traffic APIs, paid research databases, non-commercial-license APIs (Product Hunt v2)** |

---

## 14. Decisions Requiring Founder Approval Before Any Implementation

1. **Remediation Scope:** Approve **R1–R5** together (MVP + Pre-Scale + `\$0` CSV importer, **`\$0` data cost**), or start with MVP-only (**R1–R3 + R5**) and defer **R4**?
2. **Confidence Formula (Section 5):** Approve the 5-factor weighted formula (`25% R / 20% Q / 20% S / 15% F / 20% I`, contradiction `−30` cap, `<6/6` capped at `medium`, **downgrade-only** override with reason)?
3. **5/6 vs 6/6 Ranking Rule (`FIX-02`):** Prefer **Option A (Recommended):** unpenalized raw DNA mean, complete `6/6` ranks ahead of preliminary `4/6`–`5/6` on ties/within ±5 points — or **Option B:** pure unweighted average with `"Preliminary"` badge?
4. **Publish Gate Strictness (`FIX-18`):** Should **every** `unresolved_conflict`, `broken` URL, and unclear/restricted `license_status` strictly **block** publishing across all opportunities (recommended), or only strictly block Sample Slots 1 & 2?
5. **16 Existing Dossiers & Sample Slots:** Confirm keeping all 16 untouched as drafts and Sample Slots 1 & 2 inactive throughout R1–R5.
6. **Live Supabase Timing (R5):** When will you connect a free Supabase dev project (no secrets pasted in chat) to run migrations and the expanded 12-check `rls_security.sql` suite live?
7. **Pricing Plan `"AI Evaluations"` Copy (`ZERO-03` — Important!):** Because external paid AI APIs are **permanently banned** under the `\$0` policy, how should the existing `5 / 15 / 25 custom AI evaluations` lines in `COMMERCIAL_PLANS` ([constants.ts](file:///home/antigravity/rafamcf-pixel/Painhunter/src/lib/domain/constants.ts#L234-L297)) and `/pricing` be updated later?
   - **Option A (Recommended):** Reframe plans around **verified dossier library access, 4-way comparisons, saved workspaces, custom dossier research requests, and free-open-data evaluations** (zero dependency on paid AI APIs).
   - **Option B:** Keep custom automated evaluations powered strictly by **deterministic rules + World Bank/OpenAlex free APIs** (labeled honestly as *structured open-data evaluations*, not live paid AI).
   - **Option C:** Defer wording until you evaluate whether a self-hosted open-weight model inside your own hosting budget is ever wanted.
8. *(Optional)* **Document Reconciliation:** Confirm whether `PainHunter_Execution_Roadmap.xlsx` will be uploaded later or dropped from reconciliation.
