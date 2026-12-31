# PainHunter — Pre-Scale Remediation Implementation Plan *(Rev. 3 — Founder-Aligned MVP-First Specification)*

> [!IMPORTANT]
> **PLANNING ONLY — IMPLEMENTATION NOT AUTHORIZED**
> - Zero application code, SQL files, migrations, configuration, or repository documents have been modified.
> - **Rev. 2** ([painhunter_pre_scale_remediation_plan.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_pre_scale_remediation_plan.md)) is preserved untouched for reference.
> - All **16 existing opportunity dossiers** remain **DRAFT ONLY** (not seeded, not published).
> - **Public Sample Slots 1 & 2** remain **inactive**.
> - No Supabase connection has been made, no migrations have been executed, and **zero paid APIs, hosting, or services** have been purchased or enabled.
> - **Permanent Policy:** Strict **`\$0` budget for external data sources and APIs** (not merely an MVP preference).
> - **Awaiting founder review and approval of Rev. 3** before any implementation begins.

---

## 1. Executive Summary

This **Rev. 3** plan updates Rev. 2 to reflect every **Founder Decision (1–8)** and **Technical Correction (A–I)** while keeping full traceability to [PAINHUNTER_READ_ONLY_AUDIT_FULL.md](file:///home/antigravity/rafamcf-pixel/Painhunter/PAINHUNTER_READ_ONLY_AUDIT_FULL.md):

1. **MVP-First Scope (`R1–R3 + R5`):** Implements high-value security, data-integrity, licensing, confidence, publish-gate, pagination, Admin UI, and live RLS verification fixes **first**. **Defers `R4`** (the full 5-stage pipeline tables, `pg_trgm`, CSV batch importer, and `/admin/pipeline` dashboard) until operationally justified — while keeping the schema forward-compatible.
2. **Redesigned Evidence Confidence (Separate from DNA Completeness):** Replaces the Rev. 2 formula so **Evidence Confidence** and **DNA Completeness** are strictly separate metrics, missing data is never turned into an invented number, weak or contradicting evidence is never hidden by best-fit selection, syndicated republications of one original source collapse cleanly to **1** independent origin, freshness varies by claim/source profile, undated sources are explicitly disclosed, and contradictions stay permanently visible.
3. **Modified Option A DNA Ranking:** Keeps the raw unweighted DNA average untouched, displays completeness prominently (`Complete 6/6`, `Preliminary 5/6`), and uses completeness **strictly as a secondary tie-breaker** so a materially weaker opportunity can never outrank a stronger one.
4. **Nuanced, Materiality-Based Publish & Sample-Slot Gates:** Enforces server-side **and** DB-level gates for unresolved material conflicts, confirmed broken primary material sources, and unclear/restricted/missing effective licensing — while preventing temporary HTTP errors (`403`, `429`, timeouts) from falsely flagging sources as broken, and separating ordinary published criteria from stricter Sample Slot 1 & 2 criteria.
5. **Pricing Option A (`\$0`-Compatible):** Removes all promises of `"custom AI evaluations"` (`5 / 15 / 25`) and reframes plans around verified dossier access, side-by-side comparisons, saved workspaces, clearly capped structured research requests, and free-open-data checks.
6. **Zero-Cost Data Policy & Infrastructure Separation:** Permanently enforces **`\$0` external data/API cost** in schema and code, clearly separated from PainHunter's own optional hosting/infrastructure costs (none activated without explicit approval).
7. **Revised Effort (`R1–R3 + R5` MVP-First):** **~46–66 engineering hours** (~6–8.5 working days, `[Assumption]`), **`\$0` external data/API cost**. *(Deferred `R4` adds ~10–14 hours later only when justified.)*

---

## 2. Updated Decision Matrix (Rev. 2 → Rev. 3)

| # | Area | Founder Decision (Locked for Rev. 3) | Status |
| :---: | :--- | :--- | :---: |
| **1** | **Remediation Scope** | **MVP-first: `R1–R3 + R5`.** Defer full `R4` (5-stage pipeline, staging tables, `pg_trgm`, CSV importer, `/admin/pipeline`) until justified. Preserve forward compatibility. | **Locked** |
| **2** | **Confidence System** | **Complete redesign:** separate `Evidence Confidence` from `DNA Completeness`; no invented confidence for missing data; claim+dimension-level; no best-fit masking; syndication-aware independence; profile-based freshness; explicit missing-date disclosure; visible contradictions. | **Locked** |
| **3** | **DNA Ranking** | **Option A (modified):** raw unweighted DNA mean preserved; completeness displayed prominently; completeness used **strictly as a secondary tie-breaker** (never lifts a materially weaker score above a stronger one); never impute `0` or `50`. | **Locked** |
| **4** | **Publish Gates** | **Strict server + DB gates on material problems:** block unresolved material conflicts, confirmed broken material primary sources, and unclear/restricted/unreviewed effective licensing; do **not** treat `403`/`429`/timeouts as broken; allow soft-retire/exclusion of unnecessary broken sources; stricter separate gate for Sample Slots 1 & 2. | **Locked** |
| **5** | **Pricing Copy** | **Option A:** remove `"custom AI evaluations"` promises; reframe plans around verified dossier access, comparisons, saved workspaces, clearly limited research requests, and free-open-data checks. | **Locked** |
| **6** | **Dossiers & Samples** | All **16 dossiers remain drafts**. **Sample Slots 1 & 2 remain inactive**. Zero seeding, publishing, or activation authorized. | **Locked** |
| **7** | **Supabase** | Build & test **locally first**. Optional free Supabase dev project later for `R5`. **Zero paid Supabase plan or paid hosting authorized.** | **Locked** |
| **8** | **External Data Budget** | **Permanent `\$0` external data/API policy.** No paid APIs, subscriptions, commercial research DBs, or paid providers as current or future dependencies. | **Locked** |

---

## 3. Exact Scope Separation: MVP-First (`R1–R3 + R5`) vs. Deferred (`R4`) vs. Future

| Tier | Included | Explicitly Deferred / Excluded |
| :--- | :--- | :--- |
| **MVP-First Remediation (`R1–R3 + R5`)** *(In Scope Upon Approval)* | • **R1:** Safe URL normalization, pre-migration audit/backfill, `data_source_configs` zero-cost & effective licensing resolution (`commercial_ok DEFAULT false`), `evidence_sources` upgrades (`origin_group_key`, `source_relationship`, `date_disclosure`, `freshness_profile`, `reachability_status` vs `factual_verification_status`, `signal_scope`, `market_coverage` taxonomy check, `conflict_status`, soft-retire + `evidence_source_versions`), `score_evidence_links` claim+materiality+stance columns, `search_path` pins, legacy paid adapters retired (`paid_excluded`).<br>• **R2:** Redesigned `src/lib/scoring/confidence.ts` (separate from DNA Completeness), DB total-sync trigger/check, nuanced materiality publish & Sample Slot gates, 4 atomic PostgreSQL RPCs (incl. atomic audit logging), redacted `get_public_sample_status()`.<br>• **R3:** SQL-side `search_discovery_preview_opportunities(...)` + paginated `admin_list_opportunities(...)`, full `opportunity-editor.tsx` & `opportunities-manager.tsx` upgrades, Option A `/pricing` & `COMMERCIAL_PLANS` copy update, `/analyze` `\$0` update, Option A-modified ranking.<br>• **R5:** Expanded `rls_security.sql` negative tests (all checks in Section 10) executed locally/on free Supabase dev project once connected. | `R4` staging tables, `pg_trgm`, CSV importer, `/admin/pipeline`, automated ingestion workers, live external API syncs, payment processing, seeding any of the 16 dossiers, activating Sample Slots 1 & 2 |
| **Deferred Pre-Scale (`R4`)** *(Build Only When Catalog Growth Justifies It)* | • `ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates` (admin-only RLS)<br>• `pg_trgm` near-duplicate detection (`GIN` trigram index)<br>• Admin CSV bulk importer (`csv_import`) into Stage 1<br>• `/admin/pipeline` review dashboard<br>• Optional `'in_review'` workflow status *(can stay deferred or move up if multiple editors join)* | Automated scrapers violating ToS, any paid data source, automated publishing or Sample Slot mutation |
| **Future Enhancements (Strictly `\$0` Data Only)** | • Free `world_bank_v2` & free `openalex` open-data lookup adapters (cached, zero billing keys)<br>• Free open-data portal dataset importers (Eurostat, UN Data, national portals)<br>• Free non-aggressive HTTP reachability monitor (respecting `403`/`429` as manual-check, never auto-broken)<br>• Optional `pgvector` semantic dedupe inside PostgreSQL (zero external API cost)<br>• Multi-reviewer roles & approved MoR checkout when founder is ready | **ALL paid APIs, commercial SEO/traffic APIs, paid research databases, non-commercial APIs (Product Hunt v2), unauthorized app-store scraping** |

### Cost Separation (Correction I)
| Category | Policy | Current Spend | Activation Rule |
| :--- | :--- | :---: | :--- |
| **External Data Sources & APIs** | **`\$0 / month` permanently** (manual research, CSV imports, World Bank, OpenAlex free access, official gov/open-data portals, permitted public pages). | **`\$0`** | Permanent ban on paid APIs/providers. |
| **Own Hosting & Infrastructure** *(Separate budget)* | Free local development during `R1–R3`. Optional free Supabase dev project for `R5`. Future commercial hosting (e.g., Vercel Pro `\$20/mo/seat`, Supabase Pro `\$25/mo/org` when launching commercially). | **`\$0`** *(nothing purchased)* | **Requires explicit founder approval before any purchase or activation.** |

### Forward Compatibility Hook for Deferred `R4`
Without creating `R4` tables yet, `R1` includes two lightweight, zero-overhead columns so future `R4` attaches cleanly with zero table redesign:
- `evidence_sources.collection_method` (`'manual_research' | 'csv_import' | 'official_free_api' | 'open_dataset_download'`)
- `evidence_sources.external_observation_id UUID NULL` *(plain nullable UUID, **no FK yet**; `R4` adds FK to `source_observations(id)` later if/when created).*
- `opportunities.origin` already exists (`'curated_research' | 'external_api'`).

---

## 4. Technical Corrections A–G (Detailed Specifications)

### A. Complete Signal-Scope Relevance Matrix (ALL 6 DNA Dimensions)

Every `score_evidence_links` link connects a specific `evidence_source` to a specific `dimension_score` (`demand`, `competition`, `profit_potential`, `startup_cost`, `difficulty`, `market_trend`) with a specific `supports_claim` and `is_material` flag.

The table below gives the deterministic **Relevance Score (`S`, `0–100`)** for **every** `(signal_scope × dimension)` combination — no dimension is left undefined:

| `signal_scope` (What the source actually measures) | `demand` | `competition` | `profit_potential` | `startup_cost` | `difficulty` | `market_trend` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`mandate_or_spend`** *(laws, deadlines, tenders, verified buyer spending/revenues)* | **100** | **30** | **70** | **40** | **65** | **90** |
| **`pricing_benchmark`** *(public vendor/competitor pricing, fee schedules, rate cards)* | **80** | **85** | **95** | **95** | **40** | **55** |
| **`competition_proxy`** *(incumbent listings, registered vendors, directory counts)* | **35** | **95** | **55** | **35** | **55** | **45** |
| **`pain_signal`** *(documented customer/B2B complaints, bottlenecks, SLA gaps)* | **75** | **50** | **50** | **20** | **55** | **60** |
| **`execution_or_regulatory_spec`** *(licensing rules, API specs, certification steps, logistics/import requirements)* | **30** | **40** | **45** | **85** | **100** | **40** |
| **`market_size_only`** *(macro population, GDP, total sector stats — no WTP proof)* | **35** | **25** | **40** | **15** | **15** | **60** |
| **`interest_only`** *(Google Trends relative search curiosity, research paper counts, media buzz)* | **25** | **15** | **10** | **5** | **10** | **55** |

*Usage rule:* If a source has low relevance for a dimension (e.g., World Bank population `market_size_only` on `demand` = `35`), attach it as **`is_material = false` (`stance = 'contextual'`)** so it informs Market Size context without artificially lowering or inflating Demand evidence confidence. If an editor *does* mark a weak-fit source `is_material = true` for `demand`, its `35` **honestly pulls down** `S` (no best-fit hiding!).

---

### B. Approved Market Taxonomy Validation (Includes `GLB`, `EU`, `MENA` & Countries)

Current `public.countries` stores both individual countries and regional/global codes (`GLB`, `EU`, `MENA`). To avoid validating `market_coverage` as "countries only":
1. **Extend `public.countries` cleanly (preserving existing FK `opportunity_countries.country_code`):**
   - `market_scope_type TEXT NOT NULL DEFAULT 'country' CHECK (market_scope_type IN ('global', 'region', 'country'))`
   - `is_active BOOLEAN NOT NULL DEFAULT true`
   - Backfill: `GLB → 'global'`, `MENA` & `EU → 'region'`, remaining 11 ISO-2 codes (`US`, `GB`, `DZ`, `MA`, `TN`, `EG`, `SA`, `AE`, `TR`, `IN`, `CN`) → `'country'`.
2. **Add validation helper `public.is_valid_market_coverage(p_codes TEXT[]) RETURNS BOOLEAN`:**
   - Rejects empty-string entries or duplicate codes.
   - Verifies **every** element exists in `public.countries` with `is_active = true` — **explicitly accepting `GLB`, `MENA`, `EU`, and all 11 approved countries**.
   - Attached as a `BEFORE INSERT OR UPDATE` trigger on `evidence_sources.market_coverage` (PostgreSQL cannot put subqueries in `CHECK`).
3. **Note on Hierarchy:** In search/matching, `DZ/MA/TN/EG/SA/AE/TR` match direct + `MENA` + `GLB`; `GB` matches direct + `GLB` (and optional `EU` only if explicitly tagged); `US/IN/CN` match direct + `GLB`.

---

### C. Pre-Migration Audit, Backfill & Rollback Procedure (Zero Silent Deletion)

Before introducing `NOT NULL` fields, `UNIQUE` indexes, or strict `CHECK` constraints on any table containing existing `evidence_sources` or `data_source_configs` rows:

1. **Step 0 — Read-Only Pre-Migration Audit Query (Save Output Before Any DDL):**
   - Count total `evidence_sources` rows.
   - Flag **invalid URLs** (missing `http://`/`https://`, whitespace, malformed host).
   - Flag **duplicate candidate `(opportunity_id, normalized_url)` pairs** (exact and normalized collisions).
   - Flag **missing dates**, **broken statuses**, **null `license_note`**, and **existing `data_source_configs` rows with `commercial_ok = true` and null `last_terms_verified_at`**.
2. **Step 1 — Expand (Nullable / Defaulted Columns Only):**
   - Add all new columns **nullable** (or with safe non-failing defaults like `is_active = true`, `reachability_status = 'unchecked'`, `factual_verification_status = 'unverified'`, `date_disclosure = 'missing_undated'`).
   - Do **NOT** create `UNIQUE` index or set `NOT NULL` yet.
3. **Step 2 — Deterministic Backfill (Zero Deletions):**
   - Compute `original_url = COALESCE(original_url, url)` (preserve verbatim!).
   - Compute `normalized_url = public.safe_normalize_url(url)` and `normalization_status` (`'normalized' | 'preserved_exact' | 'invalid_needs_review'`).
   - Backfill `date_disclosure`: `'known_exact'` if `published_date IS NOT NULL`, else `'missing_undated'`.
   - Map legacy `verification_status` safely: `'verified' → factual_verification_status='claim_verified'`, `'partial' → 'partially_verified'`, `'unverified' → 'unverified'`, `'broken' → factual='needs_reverification', reachability='confirmed_broken'` *(flagging legacy `'broken'` rows for manual re-check against Correction F!)*.
   - **Collision Resolution (NEVER Delete):** If two existing active rows share `(opportunity_id, normalized_url)`:
     - Keep the row with highest `verification_status` / newest `retrieved_at` as `is_active = true`.
     - Mark colliding duplicate(s) as `is_active = false`, `retired_reason = 'pre_migration_url_collision_review_required'`, snapshot them into `evidence_source_versions`, and write a record in `admin_audit_logs` so a human can inspect/merge them!
   - **Invalid URLs:** Do **not** delete — set `reachability_status = 'invalid_url'`, `is_active = false` (only if required) or keep `is_active = true` with `needs_manual_check = true` and block publishing until fixed!
   - **Existing `data_source_configs` licensing:** Reset `commercial_ok = false`, `license_status = 'unreviewed'` (except explicitly reviewed `curated_research` **after** founder sign-off) and disable unreviewed automated adapters (`is_enabled = false`) so **no** row violates the new zero-cost/legal CHECK constraint!
4. **Step 3 — Contract / Enforce:**
   - Assert zero rows have `normalized_url IS NULL` or unresolved active collisions.
   - Apply `ALTER COLUMN normalized_url SET NOT NULL`.
   - Create partial unique index: `UNIQUE (opportunity_id, normalized_url) WHERE is_active = true`.
   - Apply `data_source_zero_cost_and_legal_gate` CHECK and publish-gate triggers.
5. **Rollback Strategy:**
   - Every migration runs inside a single PostgreSQL transaction (`BEGIN; ... COMMIT;`). Any failed assertion aborts cleanly with zero partial schema change.
   - Before live migration runs, take a full `pg_dump` / Supabase snapshot.
   - Because Step 1–2 never drop legacy columns (`url`, `verification_status`, `license_note`) or delete rows, rolling back application code works immediately while preserving all data.

*(Note: Currently zero opportunities/evidence exist in the live DB, so the audit will return `0` rows on a fresh dev DB — the procedure is still built right into the migration playbook for safety on any seeded/staging DB later.)*

---

### D. Safe URL Normalization Rules

**Always preserve `url` (the exact original URL as submitted) verbatim!** Store the deduplication key separately in `normalized_url`:

| Transform | Rule | Why |
| :--- | :--- | :--- |
| Trim whitespace | **YES** | Never semantically meaningful. |
| Lowercase scheme & hostname | **YES** | RFC 3986 case-insensitive (`HTTPS://GOV.UK` = `https://gov.uk`). |
| Remove default ports (`:80` HTTP, `:443` HTTPS) | **YES** | Identical endpoint. |
| Strip **exact known tracking params ONLY** | **YES:** `utm_*`, `fbclid`, `gclid`, `dclid`, `msclkid`, `mc_cid`, `mc_eid`, `igshid`, `ref_src` | Pure analytics tags; preserve **all** other params in **sorted key order** (preserving repeated keys). |
| Strip plain `#fragment` | **CONDITIONAL:** Strip `#section` anchors, **EXCEPT** preserve hash-routed paths starting with `#/` or `#!` | Hash anchors don't change server resource; SPA routes do! |
| Trailing slash `/` | **DO NOT blindly strip!** Preserve trailing slash on non-root paths (`/docs` vs `/docs/` can differ on strict portals/CMS servers). Only normalize bare origin `https://example.org` → `https://example.org/`. | Avoids false merges of distinct resources. |
| Other query parameters (`?id=`, `?page=`, `?lang=`, `?indicator=`, `?v=`, `?tab=`) | **DO NOT strip!** Keep verbatim (sorted only for stable key order). | Semantically defines the resource! |
| Path case / percent-encoding | **DO NOT lowercase path!** Only normalize uppercase hex digits in percent escapes. | Linux/API paths are case-sensitive. |
| Fallback on parse error | Set `normalized_url = trim(url)` and `normalization_status = 'preserved_exact'` (flag for review). | Never corrupt an unusual URL. |

---

### E. Effective Licensing Permission Resolution (Deny-by-Default)

**Core Rule:** **Missing (`NULL`) or inherited unreviewed permission NEVER equals commercial approval.**

Define a single deterministic SQL function (mirrored in TypeScript):
`public.resolve_effective_source_license(p_source evidence_sources, p_config data_source_configs)`

| Effective Field | Resolution Logic (Strictly Fail-Closed) |
| :--- | :--- |
| **`effective_is_paid`** | `COALESCE(p_config.is_paid, false)` — if `true` → **hard excluded**. |
| **`effective_license_status`** | Precedence: `p_source.license_status` if non-null; else `p_config.license_status` if `p_config.id IS NOT NULL`; else **`'unreviewed'`**! |
| **`effective_commercial_ok`** | **`true` ONLY IF:**<br>1. `effective_is_paid = false`<br>2. `COALESCE(p_source.commercial_ok, p_config.commercial_ok, false) = true`<br>3. `effective_license_status IN ('cleared_commercial', 'cleared_with_attribution')`<br>4. `COALESCE(p_source.terms_verified_at, p_config.last_terms_verified_at) IS NOT NULL`<br>**In ALL other cases → `false` (blocked from published evidence)!** |
| **`effective_attribution_required`** | `COALESCE(p_source.attribution_required, p_config.attribution_required, true)` *(default `true` = safest!)*. If `true` and `effective_attribution_text` is empty, emit warning/require citation text (`publisher + title + URL`). |
| **`effective_storage_permission`** | **Most restrictive wins** if both exist, or fallback to **`'link_only'`**:<br>Order: `prohibited` > `link_only` > `summary_only` > `short_excerpt` > `full_text_allowed`.<br>*If `prohibited` or `link_only`, storing a non-null `excerpt` is blocked!* |
| **`effective_terms_verified_at`** | `COALESCE(p_source.terms_verified_at, p_config.last_terms_verified_at)` *(null = unreviewed = blocked!)*. |

**Re-Review Workflow for Existing / Draft Sources Before Publication:**
1. Every source starts at `license_status = 'unreviewed'`, `commercial_ok = NULL` (inherits parent config — which itself defaults to `false`).
2. Reviewer opens the source's official license/ToS page (`license_url` / `tos_url`), checks commercial reuse, attribution, and excerpt storage rules, records `access_conditions` + `collection_method` + `terms_verified_at`, and sets explicit `license_status`.
3. Sources whose terms require payment, forbid commercial SaaS reuse, or remain unclear are marked `paid_excluded` or `unclear_excluded` and **cannot** appear in published dossiers.
4. Any `terms_verified_at` older than **12 months** triggers an Admin re-review warning (`terms_review_aging`).

---

### F. Separate HTTP Reachability vs. Factual Verification

Replace the single conflated `verification_status` column (while keeping it temporarily for backward-compatible reads during transition) with **two strictly separate fields**:

| Field | Allowed Values | Meaning |
| :--- | :--- | :--- |
| **`reachability_status`** *(Technical access)* | `unchecked`, `reachable_2xx`, `redirected_2xx`, `restricted_or_blocked` *(401/403/WAF/captcha)*, `rate_limited` *(429)*, `temporary_error` *(5xx/timeout/DNS)*, `not_found_404_410`, `confirmed_broken` *(confirmed dead after retry + manual check)*, `invalid_url` | **Only** tells you whether an HTTP client reached the URL. **403, 429, and timeouts NEVER auto-set `confirmed_broken`!** They set `needs_manual_check = true`. |
| **`factual_verification_status`** *(Human evidence check)* | `unverified`, `partially_verified`, `claim_verified`, `claim_refuted`, `needs_reverification` | **HTTP 200 NEVER sets `claim_verified`!** Only a human verifying that the page actually supports the cited `supports_claim` sets `claim_verified`. |

*(Additional columns: `http_status SMALLINT`, `last_checked_at TIMESTAMPTZ`, `last_verified_at TIMESTAMPTZ`, `verified_by UUID`, `needs_manual_check BOOLEAN DEFAULT false`, `reachability_fail_count SMALLINT DEFAULT 0`.)*

---

### G. Evidence Independence Rules (Syndication, Press Releases & Shared-Origin Studies)

Two different domain names do **not** automatically equal two independent sources!

- **`origin_group_key TEXT`:** Canonical identifier for the underlying original fact/release/study (e.g., `dz-pm-payments-2026-11`, `hmrc-mtd-aug-2026-stats`, `wb-dza-pop-2025`).
- **`source_relationship TEXT NOT NULL DEFAULT 'independent_secondary'`:**
  - `original_primary` — the issuing regulator, court, dataset, or primary research author.
  - `independent_secondary` — genuinely separate organization with independent reporting/analysis/data.
  - `republication_syndication` — wire pickup or verbatim/near-verbatim republish of another outlet's article or press release.
  - `citing_same_origin` — different article/blog that cites the **same** original study/statement without adding independent primary data.
  - `derived_summary` — aggregator/summary page restating another source.

**Counting Rule for Independence (`I`):**
1. Collapse all sources sharing the same non-null `origin_group_key` into **1 canonical origin group** (preferring `original_primary` > `independent_secondary` > highest `reliability_score` > newest `last_verified_at`).
2. `republication_syndication`, `citing_same_origin`, and `derived_summary` rows **remain visible** in the dossier audit trail with an explicit badge (e.g., `"Repeats origin: dz-pm-payments-2026-11"`), **never** inflating `independent_origin_count` AND **never** unfairly diluting the primary source's reliability score!
3. If `origin_group_key` is `NULL`, fall back to `publisher_domain` **only** for `original_primary` / `independent_secondary` rows. Otherwise count as `0` additional independent origins until reviewed.
4. **Example:** 1 PM statement reported by Radio Algérienne, republished verbatim by Daily News Egypt, and summarized by 2 startup blogs — all share `origin_group_key = 'dz-pm-payments-2026-11'` → **`independent_origin_count = 1`** (NOT 4!).

---

## 5. Redesigned Deterministic Confidence Methodology (With 7 Worked Examples)

### 5.1 Two Strictly Separate Metrics
1. **Evidence Confidence (`0–100` + `high | medium | low | none`):** Measures the strength, relevance, freshness, and independence of **active, legally cleared, material evidence** supporting the **scored** dimensions.
2. **DNA Completeness (`scored_dimensions_count / 6`, e.g., `6/6 Complete`, `5/6 Preliminary`, `3/6 Needs more evidence`):** Measures how many of the 6 DNA dimensions currently have a score.
- **Neither metric is ever folded into the other!**
- **Missing dimensions** have `confidence_score = null`, `confidence = 'none'`, and are **excluded** from the mean (never treated as `0` or `50`).

### 5.2 Profile-Based Freshness Decay (`F`, `0–100`)

Measured strictly from `published_date` *(checking an old page today does NOT reset its publication age!)*:

| `freshness_profile` | Fresh (`100`) | Current (`75`) | Aging (`40`) | Stale (`15`) | Undated (`missing_undated`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`statute_or_mandate`** *(laws, tax rules, deadlines)* | `<= 12 mo` *(or confirmed in-force `<= 12 mo`)* | `12–24 mo` | `24–36 mo` | `> 36 mo` | **`25`** *(disclosed)* |
| **`official_pricing`** *(live pricing, fees, tariffs)* | `<= 6 mo` | `6–12 mo` | `12–18 mo` | `> 18 mo` | **`20`** *(disclosed)* |
| **`macro_economic`** *(World Bank, OECD, GDP, pop.)* | `<= 18 mo` | `18–30 mo` | `30–48 mo` | `> 48 mo` | **`25`** *(disclosed)* |
| **`competition_landscape`** *(incumbents, directories)* | `<= 9 mo` | `9–15 mo` | `15–24 mo` | `> 24 mo` | **`20`** *(disclosed)* |
| **`consumer_pain_trend`** *(reviews, forums, trends)* | `<= 12 mo` | `12–18 mo` | `18–24 mo` | `> 24 mo` | **`20`** *(disclosed)* |
| **`academic_research`** *(OpenAlex, peer-reviewed)* | `<= 24 mo` | `24–48 mo` | `48–72 mo` | `> 72 mo` | **`25`** *(disclosed)* |

*Date Disclosure Values:* `date_disclosure` ∈ `{'known_exact', 'known_month', 'known_year', 'missing_undated', 'ongoing_living_doc'}`. For `'known_year'`, compute age conservatively from **Jan 1** of that year and disclose `"Year only"`. For `'ongoing_living_doc'`, require `last_verified_at` and use `75` if verified `<= 6 mo`, else `40`, always labeled `"Living doc (no fixed pub. date)"`.

### 5.3 Per-Dimension Evidence Confidence Formula

Consider **only** linked rows (`score_evidence_links`) on dimension `d` where:
- `is_active = true`
- `is_material = true` *(contextual non-material notes excluded from scoring)*
- `effective_commercial_ok = true` *(unclear/restricted/paid sources excluded)*
- `reachability_status <> 'confirmed_broken'`

Group those rows by `origin_group_key` (Section 4G) into canonical **origin representatives** `G_1 .. G_k` (separating supporting vs contradicting origins):

- **`R` (Reliability, weight `25%`):** Mean effective reliability across **ALL** supporting canonical origin groups *(never best-fit!)*:
  - `claim_verified`: `1.0 × reliability_score`
  - `partially_verified`: `0.6 × reliability_score`
  - `unverified`: `min(20, 0.25 × reliability_score)`
  - `claim_refuted`: `0`
- **`S` (Claim-Dimension Relevance, weight `25%`):** Mean matrix score (Section 4A) across **ALL** supporting canonical origin groups *(weak material sources visibly pull `S` down!)*.
- **`F` (Freshness, weight `20%`):** Mean profile-based freshness score (Section 5.2) across **ALL** supporting canonical origin groups.
- **`I` (Independence, weight `30%`):** Based on `independent_supporting_origins` = count of supporting canonical origin groups with `factual_verification_status IN ('claim_verified', 'partially_verified')` and `source_relationship IN ('original_primary', 'independent_secondary')`:
  - `0` → **`0`**
  - `1` → **`35`**
  - `2` → **`70`**
  - `3+` → **`100`**

```text
if dimension is null / insufficient_data OR count(active_material_sources) == 0:
    dim_conf_score = NULL
    dim_conf_level = 'none'       -- NO invented numerical value!
else:
    raw_dim_conf = round(0.25 * R + 0.25 * S + 0.20 * F + 0.30 * I)
```

**Visible Contradiction Penalties & Hard Caps (Never Hidden by Averaging):**
1. **`minor_variance`:** subtract **`10`** points; surface `"Minor variance noted"` badge.
2. **`material_unresolved_conflict`** *(any active material `conflict_status = 'unresolved_conflict'` OR unresolved `stance = 'contradicting'` link)*: subtract **`30`** points **AND cap at `49` (`low`)**; set `has_unresolved_material_conflict = true` *(blocks publication!)*.
3. **Zero verified material sources:** cap at **`49` (`low`)**.
4. **Single independent origin (`independent_supporting_origins <= 1`):** cap at **`69` (`medium`)**.
5. **All material sources undated (`missing_undated`):** cap at **`59` (`medium`)** and disclose `"All material dates missing"`.
6. **`data_status = 'qualitative_estimate'`:** cap at **`69` (`medium`)**.

**Score → Label:** `75–100` = `high` · `50–74` = `medium` · `1–49` = `low` · `null` = `none`.

### 5.4 Evaluation-Level Evidence Confidence (Separate from Completeness!)

```text
if scored_dimensions_count < 4:
    overall_dna_score             = NULL
    overall_confidence_score      = NULL     -- Refuse overall score & overall confidence!
    overall_confidence            = 'none'
else:
    overall_dna_score             = round(mean(non-null favorability_scores))   -- Unweighted, untouched
    evidenced_dims                = scored dims with non-null dim_conf_score
    if count(evidenced_dims) == 0:
        overall_confidence_score  = NULL
        overall_confidence        = 'none'
    else:
        overall_confidence_score  = round(mean(dim_conf_score for d in evidenced_dims))
        -- Never mix completeness_pct into this number!
```

- **Evaluation-Level Disclosure & Conflict Cap:**
  - Always display **both** separately: e.g. `Evidence Confidence: 62/100 (Medium · 5/5 scored dims backed)` **AND** `DNA Completeness: 5/6 (Preliminary)`.
  - If **any** dimension has `has_unresolved_material_conflict = true` → cap `overall_confidence` label at **`medium`** (even if the 5 other dimensions are `90`), display red **`Unresolved Conflict (N)`** banner, and **block publishing**!
  - **Admin Override:** Downgrade-only with mandatory `override_reason` logged in `admin_audit_logs`.

### 5.5 All 7 Required Worked Examples (Exact Arithmetic)

| # | Scenario | Inputs (Active, Material, Licensed Sources) | Step-by-Step Math | Final Result & Disclosures |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Strong Official Evidence** *(e.g. UK MTD `demand`)* | • Source 1: GOV.UK HMRC mandate (`origin='hmrc-mtd-2026'`, Tier 1, `R=90`, `claim_verified`, `mandate_or_spend` → `S=100`, `statute_or_mandate` 4 mo old → `F=100`)<br>• Source 2: Independent accountancy body report (`origin='icaew-mtd-2026'`, Tier 2, `R=85`, `claim_verified`, `pain_signal` / `mandate` → `S=90`, 3 mo old → `F=100`)<br>• No conflicts | `R = (90+85)/2 = 87.5`<br>`S = (100+90)/2 = 95.0`<br>`F = (100+100)/2 = 100.0`<br>`I = 70` (2 independent origins)<br>`0.25(87.5)+0.25(95)+0.20(100)+0.30(70)` = `21.875+23.75+20+21 = 86.625` | **`87/100` (`high`)**<br>2 independent origins · Fresh · Zero conflicts |
| **2** | **One-Source Evidence** *(e.g. single GOV.UK page)* | • Source 1: GOV.UK page (`origin='gov-only'`, Tier 1, `R=90`, `claim_verified`, `S=100`, `F=100`)<br>• No second origin | `R=90, S=100, F=100, I=35` (1 origin)<br>`raw = 22.5+25+20+10.5 = 78` → **Single-origin cap `69`** | **`69/100` (`medium`)**<br>Discloses `"Single independent origin — verify with 2nd source"` |
| **3** | **Multiple Sites Repeating ONE Original Source** *(4 sites quoting 1 PM press release)* | • Canonical Source A (`original_primary`, `origin='dz-pm-2026-11'`, `R=65`, `claim_verified`, `S=80`, `F=100`)<br>• Sites B, C, D (`republication_syndication`, **same `origin_group_key`**, visible in audit trail, collapsed for scoring) | Collapsed to 1 origin group!<br>`R=65, S=80, F=100, I=35` (NOT `100`!)<br>`raw = 16.25+20+20+10.5 = 66.75 → 67` | **`67/100` (`medium`)**<br>Discloses `"1 independent origin (3 syndication copies collapsed)"` |
| **4** | **Missing Publication Dates** *(2 independent sources, both undated)* | • Source 1: `R=80, S=85`, `date_disclosure='missing_undated'` → `F=25`<br>• Source 2: `R=70, S=75`, `date_disclosure='missing_undated'` → `F=25` | `R=75, S=80, F=25, I=70`<br>`raw = 18.75+20+5+21 = 64.75 → 65` → **All-undated cap `59`** | **`59/100` (`medium`)**<br>Discloses `"All material dates missing (2/2 undated)"` |
| **5** | **Contradictory Sources** *(TRY 2M vs TRY 3M statutory threshold)* | • Source A (`supporting`, `origin='taxten-2026'`, `R=65`, `claim_verified`, `S=100`, `F=100`)<br>• Source B (`contradicting`, `origin='steasoft-2026'`, `conflict_status='unresolved_conflict'`) | `R=65, S=100, F=100, I=35` *(1 supporting origin)*<br>`raw = 16.25+25+20+10.5 = 71.75 → 72`<br>Apply conflict penalty: `72 - 30 = 42` (**capped `<=49`**) | **`42/100` (`low`)**<br>`has_unresolved_material_conflict = true` · **PUBLISH BLOCKED** |
| **6** | **Preliminary 5/6 Opportunity** | • Scored dims: `demand=67`, `profit=52`, `startup_cost=60`, `difficulty=55`, `market_trend=78` (all 5 backed)<br>• `competition = null` (`insufficient_data` → `conf = null`) | `mean_conf = (67+52+60+55+78)/5 = 312/5 = 62.4 → 62`<br>*`competition` NOT imputed as `0` or `50`; `83.3%` NOT mixed in!* | **Evidence Confidence: `62/100` (`medium`)**<br>**DNA Completeness: `5/6` (`Preliminary`)** |
| **7** | **Insufficient Data (3/6 Scored)** | • Scored dims: `demand=62`, `startup_cost=58`, `market_trend=70`<br>• Missing: `competition`, `profit_potential`, `difficulty` | `scored_dimensions_count = 3 < 4` → refuse overall DNA & overall confidence! *(Keep per-dim `62, 58, 70` visible for curators.)* | **Overall DNA: `null`** · **Overall Conf: `null` (`none`)**<br>**DNA Completeness: `3/6` (`Needs more evidence`)** · **PUBLISH BLOCKED** |

### 5.6 Edge Cases Documented
- **Zero material sources on a scored dimension:** `dim_conf_score = NULL`, `confidence = 'none'`, triggers Admin warning (`"Scored without material evidence"`) and excludes dimension from `evidenced_dims` while displaying `confidence_coverage` (e.g. `4/5 scored dims backed`).
- **Two contradicting origins + zero supporting origins:** `I = 0`, `R/S/F = 0`, `dim_conf_score = 0` (`low`), `has_unresolved_material_conflict = true`, **publish blocked**.
- **Adding a weak Tier 4 material source alongside a Tier 1 source:** Both independent origins are **averaged** in `R`, `S`, and `F` — e.g. `R` drops from `90` to `(90+45)/2 = 67.5`, honestly revealing mixed evidence quality (no best-fit hiding!).
- **Single `minor_variance` (non-material rounding):** `−10` penalty, does **not** block publishing, displays `"Minor variance"` note.

---

## 6. DNA Ranking Rule (Option A Modified)

```sql
ORDER BY
  match_score DESC,
  is_public_sample DESC,
  overall_dna_score DESC NULLS LAST,
  scored_dimensions_count DESC,     -- Strict secondary tie-breaker ONLY!
  overall_confidence_score DESC NULLS LAST,
  evaluated_at DESC NULLS LAST
```

- **Preserves raw unweighted DNA mean** (`overall_dna_score` unchanged).
- **Never** lets a materially weaker complete dossier (e.g., `62`, `6/6`) outrank a stronger preliminary one (e.g., `74`, `5/6`).
- **Exact ties** (e.g., both `70`) resolve deterministically in favor of **`6/6` Complete** over **`5/6` Preliminary**, then higher Evidence Confidence.
- **Unscored rows (`overall_dna_score IS NULL`)** sort **last** (`NULLS LAST`) — replaces the ambiguous `50` fallback in `finder.ts:186`.
- **UI Display:** Every card shows `DNA Completeness` pill prominently (`Complete 6/6`, `Preliminary 5/6`, `Preliminary 4/6`) beside `Overall DNA` and `Evidence Confidence`.

---

## 7. Nuanced Publish & Public Sample-Slot Gates (Server + DB)

### 7.1 Ordinary Published Opportunities vs. Public Sample Slots 1 & 2

| Check | Ordinary `published` Opportunity | Public Sample Slots `1` & `2` *(Stricter)* |
| :--- | :---: | :---: |
| `>= 1` approved target market in `opportunity_countries` | **Required (Block)** | **Required (Block)** |
| Current DNA evaluation (`is_current = true`) | **Required (Block)** | **Required (Block)** |
| Scored DNA dimensions (`scored_dimensions_count`) | **`>= 4/6`** (Block) | **`>= 5/6`** (Block) *(6/6 preferred)* |
| Active legally cleared evidence (`effective_commercial_ok = true`, `storage <> 'prohibited'`) | **`>= 1`** verified (Block) | **`>= 2` independent verified origins** (Block) |
| Any active source with unclear/restricted/paid effective license | **Blocks that source & blocks publish if linked/active** | **Hard Block** |
| Material `unresolved_conflict` | **Hard Block** | **Hard Block** |
| Confirmed broken **primary** source supporting a **material** claim (`reachability_status = 'confirmed_broken'`, `source_tier = 1`, `is_material = true`) | **Hard Block** | **Hard Block** |
| Temporary HTTP error (`403`, `429`, `5xx`, timeout, WAF) | **Do NOT block** *(flag `needs_manual_check`)* | **Warn + require manual verification check before initial slotting** |
| Irrelevant / unnecessary broken source | May be **soft-retired** (`is_active = false`) → **does not block** | Same (must be retired first) |
| All material sources `missing_undated` | **Warn** (capped at `medium`) | **Hard Block** *(samples must showcase dated evidence)* |
| `overall_confidence` | Any except `none` | **`>= medium`** *(zero `low` samples)* |
| `minor_variance` notes | Allowed with badge | Allowed only with explicit `review_note` |
| Unpublishing / archiving behavior | Auto-clears sample slot atomically | Same (triggers `get_public_sample_health()` unhealthy alert) |

*Enforcement:* Implemented in `public.get_opportunity_publish_blockers(p_opp_id UUID, p_for_sample BOOLEAN)` and enforced **both** inside API handlers (`422 Unprocessable Entity` with structured blocker list) **and** inside `BEFORE INSERT OR UPDATE` trigger `trg_opportunities_enforce_publish_and_slots` on `public.opportunities` — unbypassable even via direct SQL!

---

## 8. Complete Audit Finding → Fix Traceability Matrix

| Audit Ref | Severity | Finding | Fix ID | Phase |
| :--- | :---: | :--- | :---: | :---: |
| **§1.1** | Important | No DB-level sync check on `overall_dna_score` & `scored_dimensions_count` | **FIX-01** (`recompute_evaluation_dna_totals`) | **R2** |
| **§1.2** | Important | 5/6 vs 6/6 ranking bias | **FIX-02** (Option A modified secondary tie-break) | **R2 / R3** |
| **§1.3** | Optional | Missing axes plot at `0` on `DnaHexagonChart` | **FIX-03** (dashed/hollow `N/A` marker) | **R3** |
| **§1.4** | Info | `finder.ts:186` `50` fallback for null DNA | **FIX-04** (`NULLS LAST` + `"Unscored"`) | **R3** |
| **§2.1** | **Critical** | Hardcoded `overallConfidence: "medium"` in `opportunity-editor.tsx:96-100` | **FIX-05** (Redesigned Section 5 engine) | **R2** |
| **§2.2** | **Critical** | Weak/outdated/conflicting/duplicated sources ignored by confidence | **FIX-06** (Weighted origins + profile freshness + conflicts) | **R2** |
| **§3.1** | **Critical** | No unique URL dedupe on `evidence_sources` | **FIX-07** (Safe `normalized_url` + partial unique index) | **R1** |
| **§3.2** | **Critical** | Missing `last_verified_at` / `http_status` / split reachability vs factual | **FIX-08** (Correction F columns) | **R1** |
| **§3.3** | **Critical** | Missing `reliability_score` / `source_tier` | **FIX-09** | **R1** |
| **§3.4** | **Critical** | Missing `market_coverage` | **FIX-10** (Correction B taxonomy validation) | **R1** |
| **§3.5** | **Critical** | Missing source-level `evidence_classification` / `signal_scope` | **FIX-11** (Correction A 6×7 matrix) | **R1** |
| **§3.6** | **Critical** | No contradictory evidence tracking | **FIX-12** (`stance` + `conflict_status` + `is_material`) | **R1** |
| **§3.7** | **Critical** | No historical source versions; hard delete cascades | **FIX-13** (`evidence_source_versions` + soft-retire) | **R1** |
| **§3.8** | Important | No Admin UI for claim links, edit, licensing, country notes; `z.string()` | **FIX-14** (`DnaDimensionSchema` + full editor UI) | **R3** |
| **§4.1** | **Critical** | `commercial_ok DEFAULT true` unsafe | **FIX-15** (`DEFAULT false` + `is_paid = false` CHECK) | **R1** |
| **§4.2** | **Critical** | Missing licensing, access, collection, terms dates | **FIX-16** (Correction E deny-by-default resolution) | **R1** |
| **§5.1** | Pre-Scale | 5-stage discovery pipeline tables & `pg_trgm` | **FIX-17** (**DEFERRED to `R4`** — hooks preserved!) | **Deferred (`R4`)** |
| **§5.2** | **Critical** | Missing server + DB publish & sample-slot gates | **FIX-18** (Section 7 nuance matrix + DB trigger) | **R2** |
| **§5.3** | Optional | `'in_review'` workflow state | **FIX-19** (**Deferred to `R4`** unless multi-editor needed) | **Deferred (`R4`)** |
| **§6.1** | **Critical** | Non-atomic Admin multi-step writes | **FIX-20** (4 atomic PostgreSQL RPCs) | **R2** |
| **§6.2** | Important | `get_public_sample_health()` leaks slugs / breaks anon `/api/health` | **FIX-21** (Admin-only full + redacted anon RPC) | **R2** |
| **§6.3** | Important | `recordAdminAudit` swallows errors | **FIX-22** (Audit inside RPC tx + loud standalone failure) | **R2** |
| **§6.4** | Important | Triggers missing `SET search_path = public`; `DELETE` missing UUID Zod | **FIX-23** | **R1** |
| **§6.5** | **Critical** | Unpaginated discovery RPC & Admin list | **FIX-24** (`search_discovery_preview_opportunities` + Admin pagination) | **R3** |
| **§6.6** | **Critical** | Live Supabase RLS unexecuted; missing negative tests | **FIX-25** (Section 10 checklist) | **R5** |
| **§7.1** | Info | 16 draft dossiers untouched; Sample Slots inactive | **PRESERVE** | **Locked** |
| **POLICY** | **Critical** | Paid adapter placeholders (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) | **ZERO-01** (`paid_excluded`, removed as planned deps) | **R1 / R3** |
| **POLICY** | Pre-Scale | `\$0` bulk CSV import mechanism | **ZERO-02** (**Deferred to `R4`**) | **Deferred (`R4`)** |
| **POLICY** | Important | `COMMERCIAL_PLANS` `"custom AI evaluations"` copy | **ZERO-03** (Option A reframed copy — no paid AI promises) | **R3** |

---

## 9. Updated Migration Order & Dependencies (`R1–R3` Only; `R4` Deferred)

```mermaid
flowchart TD
    E1["Existing: 20261231180000_initial_schema.sql"] --> E2["Existing: 20261231180100_rls_policies.sql"]
    E2 --> E3["Existing: 20261231180200_hardening_and_sample_health.sql"]
    E3 --> PRE["Pre-Migration Audit SQL (Read-Only Check)"]
    PRE --> M1["M1: Zero-Cost Policy, Safe URLs, Market Taxonomy, Licensing, Split Verification & Versioning"]
    M1 --> M2["M2: Separate Confidence & Completeness, DNA Total Sync & Nuanced Publish/Slot Gates"]
    M2 --> M3["M3: Atomic Admin RPCs & Redacted Health Status"]
    M3 --> M4["M4: SQL-Side Filtering, Option A Modified Ranking & Paginated RPCs"]
    M4 --> T["R5: Expanded rls_security.sql (Local Dry Run + Optional Free Supabase Dev)"]
    M4 -.->|"Deferred until justified"| M5["Deferred R4: 5-Stage Pipeline, pg_trgm & CSV Import"]
```

| Order | Planned Migration | Key Contents | Depends On |
| :---: | :--- | :--- | :---: |
| **M1** | `*_zero_cost_licensing_evidence_integrity.sql` | `countries.market_scope_type` + `is_active` + `is_valid_market_coverage()`, `safe_normalize_url()`, `data_source_configs` (`commercial_ok DEFAULT false`, `is_paid = false` gate, `access_conditions`, `collection_method`, `license_status`, `license_url`, `tos_url`, `attribution_*`, `content_storage_permission`, `max_cache_days`, `last_terms_verified_at`), `evidence_sources` (all Corrections A–G columns + `external_observation_id` hook + partial `UNIQUE` active normalized URL + storage trigger), `resolve_effective_source_license()`, `evidence_source_versions` (immutable, `ON DELETE RESTRICT`), `score_evidence_links` (`stance`, `is_material`, `claim_key`), `search_path` pins | `20261231180200` + Pre-Migration Audit |
| **M2** | `*_confidence_completeness_and_publish_gates.sql` | `dna_evaluations` & `dimension_scores` confidence/completeness/conflict/coverage columns, `recompute_evaluation_dna_totals()`, `get_opportunity_publish_blockers(opp_id, for_sample)`, `trg_opportunities_enforce_publish_and_slots` | **M1** |
| **M3** | `*_atomic_admin_rpcs_and_health_split.sql` | `admin_save_dna_evaluation`, `admin_assign_sample_slot`, `admin_update_opportunity_countries`, `admin_transition_opportunity_status`, admin-lock `get_public_sample_health()`, redacted `get_public_sample_status()` | **M2** |
| **M4** | `*_paginated_discovery_and_admin_search.sql` | `search_discovery_preview_opportunities(...)` (FTS + `GLB`/`MENA`/`EU`/country + budget + Option A modified sort + pagination + `total_count`), `admin_list_opportunities(...)`, composite indexes | **M2**, **M3** |
| *(Deferred)* **M5** | `*_five_stage_zero_cost_pipeline.sql` | **Not built in MVP-first phase.** Preserves `R4` slot (`ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates`, `pg_trgm`, `'in_review'`). | **M1** *(later)* |

---

## 10. Unit, Integration & Expanded RLS Test Requirements

### 10.1 Local Unit Tests (`npm test` — Runs Without Supabase!)
- **Safe URL Normalization:** Lowercase scheme/host, strip `utm_*`/`fbclid`/`gclid`, **preserve** trailing slashes on non-root paths, preserve `?id=`/`?lang=`/`?indicator=` & `#/` routes, fallback on malformed URLs.
- **Signal-Scope Matrix:** Verify all `6 × 7 = 42` entries are defined with valid `0–100` bounds.
- **Market Taxonomy Validation:** Accepts `GLB`, `MENA`, `EU`, and 11 countries; rejects unknown codes, blanks, and duplicates.
- **Effective Licensing Resolution:** Verify deny-by-default truth table (`NULL` parent + `NULL` source = `false`; `is_paid = true` = `false`; `short_excerpt` vs `link_only` most-restrictive wins; `unreviewed` = blocked; `excerpt` rejected under `link_only`).
- **Confidence Engine (All 7 Worked Examples + Edge Cases):** Exact assertions matching Section 5.5 (`87`, `69` cap, `67` collapsed syndication, `59` undated cap, `42` conflict cap, `62` separate from `5/6`, `null` at `3/6`, zero-material-sources = `null`, weak Tier 4 averaging drop, downgrade-only override).
- **Option A Modified Ranking:** Confirm `74 (5/6)` beats `62 (6/6)`, `70 (6/6)` beats `70 (5/6)`, `null` sorts last (never `50`).
- **Reachability vs Factual Separation:** Confirm `403`, `429`, `503`, timeout → **never** `confirmed_broken` and **never** trigger publish block; `200` → **never** auto-`claim_verified`.
- **Publish & Sample-Slot Rules:** Ordinary vs stricter Sample Slot matrix checks (`2+` independent verified origins, dated evidence, `>=5/6`, `>=medium`).
- **Pricing Copy Check:** Confirm `COMMERCIAL_PLANS` contains zero promises of paid `"custom AI evaluations"`.
- **UUID Validation:** Reject invalid UUIDs on all `[id]` params and `evidenceId` `DELETE` query param.

### 10.2 API Integration Tests (Local Mocked/Harness + Optional Free Dev Supabase)
- `/api/health` returns redacted booleans/count with zero slugs or titles.
- `/api/match` returns paginated `matches`, `totalCount`, `aiApiCalled: false`, separated `overallConfidence` & `completeness`.
- `PATCH /api/admin/opportunities/[id]` returns `422` with structured blocker array when publishing blocked drafts.
- `PUT .../sample-slot` returns `422` for ineligible drafts or `401`/`403` for non-admins.
- `POST/PATCH/DELETE .../evidence` returns `409` on normalized duplicate active URL, soft-retires instead of hard deleting, and writes `evidence_source_versions`.
- `GET /api/admin/opportunities` honors `page`/`pageSize`/`status`/`readiness`.
- Browser QA (`1280×800` & `390×844`): `/pricing`, `/analyze`, `/admin/opportunities`, `/admin/opportunities/[id]` (confidence breakdown, claim links, syndication `origin_group_key`, licensing overrides, soft-retire, country notes), and `DnaHexagonChart` missing-axis marker.

### 10.3 Expanded `supabase/tests/rls_security.sql` Negative Tests (`R5`)
1. `get_public_sample_health()` returns `is_healthy = false` when Slot 2 is empty, draft, or lacks 2 independent verified sources.
2. `anon` & ordinary `authenticated` **blocked** from `get_public_sample_health()`; `anon` succeeds on `get_public_sample_status()` with zero slugs/titles.
3. `data_source_zero_cost_and_legal_gate` rejects enabling any row with `is_paid = true`, `commercial_ok = false`, `license_status = 'unclear_excluded'`, or `last_terms_verified_at IS NULL`.
4. `trg_opportunities_enforce_publish_and_slots` rejects publishing/slotting with `<4/6` dims, `0` verified sources, material `unresolved_conflict`, confirmed broken primary material source, or unclear/restricted effective license (even for `admin`).
5. Publishing/slotting **succeeds** when a `non-material` broken source is retired or when a source has temporary `403`/`429` (`restricted_or_blocked`/`rate_limited`) with `claim_verified`? *(Confirmed: `403`/`429` alone never blocks!)*
6. Unpublishing a Slot 1 row auto-clears `is_public_sample = false, sample_slot = NULL`.
7. `trg_score_evidence_same_opp` rejects cross-opportunity `score_evidence_links`.
8. `evidence_source_versions` & `admin_audit_logs` block `UPDATE` and `DELETE` even for `admin`.
9. Unpaid `authenticated` blocked from writes on `saved_opportunities`, `comparison_sets`, `entitlements`, `usage_counters`, `evidence_sources`, `dna_evaluations`, `opportunities`.
10. Active duplicate normalized URL rejected; non-null `excerpt` rejected under `link_only`/`prohibited`.
11. `is_valid_market_coverage` accepts `['GLB','MENA','EU','DZ']` and rejects `['ZZ']` or `['DZ','DZ']`.
12. Atomic rollback: failing `admin_save_dna_evaluation` midway preserves previous `is_current = true` evaluation untouched.
13. Paid user receives `0` `draft` rows via direct query & `search_discovery_preview_opportunities()`.
14. GoTrue `auth.users` fixture compatibility verified on hosted Supabase PostgreSQL.

---

## 11. Revised Effort Estimates (`[Assumption]`, `\$0` External Data Cost)

| Phase | Scope | Estimated Effort | External Data Cost |
| :---: | :--- | :---: | :---: |
| **R1** | Safe URL norm, pre-migration audit/backfill script, market taxonomy, zero-cost & deny-by-default licensing, split reachability/factual verification, versioning, `search_path` pins, UUID checks, clean `ADAPTER_REGISTRY` | **12–18 hrs** | **`\$0`** |
| **R2** | Redesigned confidence engine (incl. 7 worked-example unit tests), DNA total sync, nuanced publish/sample gates, 4 atomic RPCs, redacted health split, `audit.ts` loud failure | **14–20 hrs** | **`\$0`** |
| **R3** | SQL-side paginated search/Admin RPCs, Option A modified ranking, full Admin editor/manager UI, Option A `/pricing` & `COMMERCIAL_PLANS` copy, `/analyze` `\$0` update, missing-axis chart polish | **16–22 hrs** | **`\$0`** |
| **R5** | Expanded 14-check `rls_security.sql` + local verification + ready checklist for optional free Supabase dev project | **4–6 hrs** | **`\$0`** |
| **MVP-First Total (`R1–R3 + R5`)** | **Everything required before seeding approved dossiers & live dev test** | **46–66 hrs** *(~6–8.5 days)* | **`\$0` (permanent)** |
| *Deferred `R4`* | *5-stage pipeline tables, `pg_trgm`, CSV importer, `/admin/pipeline`, `'in_review'` status* | *+10–14 hrs (later, when justified)* | *`\$0` (permanent)* |

---

## 12. Remaining Actions Requiring Explicit Founder Approval

Nothing below will be executed until you explicitly approve it:

1. **Authorize Local Implementation of `R1–R3` + Local `R5` Test Prep:** Confirm approval of this Rev. 3 plan so we can write Migrations `M1–M4`, `confidence.ts`, updated RPC wrappers, Admin UI upgrades, Option A pricing copy, and the expanded `rls_security.sql` **locally** (no Supabase connection yet).
2. **Confirm Option A Pricing Copy Details:** Approve the exact replacement wording/limits for `COMMERCIAL_PLANS` (proposed starting point — confirm or adjust):
   - **Founding Pass (`\$39` / 90 days):** Full verified dossier library + 4-way compare + saved workspace + `2` priority dossier research requests (90-day total) + free open-data checks.
   - **Starter (`\$19/mo`):** Full verified dossier library + 4-way compare + saved workspace + `0` custom requests (voting on research queue) + free open-data checks.
   - **Pro (`\$49/mo`):** Everything in Starter + `2` priority dossier research requests/month + saved multi-market workspaces.
3. **Confirm Sample Slot Completeness Bar:** Should Public Sample Slots 1 & 2 require **`>= 5/6`** scored dimensions (Section 7.1 table) or strict **`6/6`**?
4. **Confirm Secondary Tie-Break Band:** Confirm **exact DNA score tie** (`0`-point band) for `scored_dimensions_count DESC` so a stronger preliminary score always ranks higher.
5. **Later, Separate Approvals (Not Needed Now):**
   - Connecting a **free** Supabase development project to run live `R5` tests.
   - Approving/editing individual dossiers from the 16 drafts and choosing Sample Slots 1 & 2.
   - Ever enabling `R4` (5-stage pipeline + CSV importer).
   - Ever activating **any** hosting, subscription, or paid infrastructure (Vercel Pro, Supabase Pro, etc.).
   - *(Optional)* Whether `PainHunter_Execution_Roadmap.xlsx` will be uploaded later or dropped.
