# PainHunter — Pre-Scale Remediation Implementation Plan *(Rev. 5 — Final Approval Candidate)*

> [!IMPORTANT]
> **PLANNING ONLY — IMPLEMENTATION NOT AUTHORIZED**
> - Zero application code, SQL files, migrations, configuration, database state, or existing repository documents have been modified.
> - All prior documents are preserved **unchanged**: [PAINHUNTER_READ_ONLY_AUDIT_FULL.md](file:///home/antigravity/rafamcf-pixel/Painhunter/PAINHUNTER_READ_ONLY_AUDIT_FULL.md), **Rev. 2** ([painhunter_pre_scale_remediation_plan.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_pre_scale_remediation_plan.md)), **Rev. 3** ([painhunter_pre_scale_remediation_plan_v3.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_pre_scale_remediation_plan_v3.md)), and **Rev. 4** ([painhunter_pre_scale_remediation_plan_v4.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_pre_scale_remediation_plan_v4.md)).
> - All **16 existing opportunity dossiers** remain **DRAFT ONLY** (not seeded, not published).
> - **Public Sample Slots 1 & 2** remain **inactive**.
> - **Live database state is UNVERIFIED** and **hosted Supabase RLS verification has NOT run** — no Supabase project has been connected, and no migrations are authorized by this request.
> - **Permanent Policy:** Strict **`\$0` budget for external data sources and APIs** (no paid APIs, subscriptions, commercial research databases, or paid data providers as current or future dependencies).
> - **Hosting / Infrastructure Cost Separation:** Kept strictly separate from data costs; zero paid hosting or services purchased or activated without explicit founder approval.
> - **Stop after review:** Do **NOT** begin implementation until the founder explicitly approves **Rev. 5**.

---

## Rev. 4 → Rev. 5 Change Log

| # | Required Correction | What Changed From Rev. 4 | Exact Fix in Rev. 5 |
| :-: | :--- | :--- | :--- |
| **1** | **Separate Regulatory Mandates from Verified Commercial Demand (Critical)** | Rev. 4 grouped laws, deadlines, tenders, and actual spend under one `mandate_or_spend` value (`demand = 100`) and scored `pricing_benchmark` at `demand = 80`. | Split `mandate_or_spend` into **3 distinct scopes**: **`regulatory_mandate`** (`demand = 50` — legal obligation only, NOT commercial WTP), **`public_procurement`** (`demand = 70` — institutional/public budget, NOT SME/consumer WTP), and **`verified_spend`** (`demand = 100` — actual documented purchases/contracts/revenue). Reassessed **`pricing_benchmark`** on `demand` from `80 → 35` *(and `profit_potential` `95 → 75`)* because asking price ≠ sales or WTP. Added structured spend metadata (`spend_buyer_segment`, `spend_amount_display`, `spend_geography`, `spend_period`), a public **`demand_proof_level`** tag so high urgency is never misread as proven demand, and **4 new worked examples** (14 total exact calculations). |
| **2** | **Non-Overlapping Source-Tier Classification** | Rev. 4 Tier 1 (`85–95`) and Tier 2 (`75–89`) overlapped across `85–89`. | Replaced with **strictly non-overlapping bands**: **Tier 1 (`90–98`, default `94`)**, **Tier 2 (`75–89`, default `82`)**, **Tier 3 (`55–74`, default `65`)**, **Tier 4 (`25–54`, default `40`)**. Explicitly separated **institutional classification** (`source_tier`) from **numeric reliability** (`reliability_score`), kept mandatory `reliability_rationale`, human review, and `provisional_uncalibrated` disclosures. Added band-enforcement DB checks & unit tests. |
| **3** | **3-State RLS Test Verification Status** | Rev. 4 grouped local test preparation and hosted verification under a single `R5` label. | Defined **3 strictly separate verification states**: **State A — Local Test Preparation** (files written, 0 SQL run), **State B — Local SQL Execution** (isolated local Docker Postgres), **State C — Hosted Supabase RLS Verification** (connected free dev project with real GoTrue Auth/PostgREST). Current status explicitly shown as **State A (partial legacy draft); State B = Not Run; State C = Not Run**. |
| **4** | **Ranking Transparency & UI Clarity** | Rev. 4 showed the SQL `ORDER BY` snippet but did not fully explain pairwise interaction of all ranking fields or required UI disclosures. | Documented the **exact 6-level ranking order**, field-by-field interaction table, 5 concrete pairwise examples (preserving the approved exact-score completeness tie-break rule), and **mandatory UI transparency elements** so users immediately see why one opportunity ranks above another. |

---

## 1. Executive Summary

This **Rev. 5 — Final Approval Candidate** addresses every audit finding from [PAINHUNTER_READ_ONLY_AUDIT_FULL.md](file:///home/antigravity/rafamcf-pixel/Painhunter/PAINHUNTER_READ_ONLY_AUDIT_FULL.md), preserves all Rev. 4 safeguards (deny-always-wins licensing, zero-safe confidence states, `6/6` Sample Slot standard with strict `5/6` exception, split HTTP reachability vs. factual verification, unverified live DB honesty, permanent `\$0` data policy, `R4` deferred), and closes the final 4 precision issues identified in founder review:

1. **Demand-Evidence Honesty (Critical):** Laws (`regulatory_mandate`), competitor price pages (`pricing_benchmark`), public-sector awards (`public_procurement`), and verified customer spending (`verified_spend`) are now **strictly separated** — eliminating any path for a law or asking price to masquerade as proven commercial demand. All **6 DNA dimensions remain unchanged**.
2. **Non-Overlapping Source Tiers:** Institutional `source_tier` classification is defined independently from numeric `reliability_score`, with non-overlapping ranges (`90–98` | `75–89` | `55–74` | `25–54`) enforced in validation and DB checks.
3. **Clear 3-State RLS Status:** Strictly separates local test file preparation (`State A`), local SQL execution (`State B`), and hosted Supabase verification (`State C`). Hosted RLS is **never** claimed verified until executed against a connected dev Supabase project.
4. **Transparent Ranking:** Documents exact 6-level sort interaction (preserving exact-score completeness tie-break) and mandatory UI disclosures explaining why one card ranks above another.
5. **Revised Effort (`R1–R3 + R5` MVP-First):** **~50–70 engineering hours** (~6.5–9 working days, `[Assumption]`), **`\$0` permanent external data/API cost**.

---

## 2. Locked Founder Decision Matrix

| # | Area | Locked Decision | Status |
| :---: | :--- | :--- | :---: |
| **1** | **Remediation Scope** | **MVP-first: `R1–R3 + R5`.** Defer full `R4` (5-stage pipeline, staging tables, `pg_trgm`, CSV importer, `/admin/pipeline`, `'in_review'`) until operationally justified. Keep forward-compatible hooks. | **Locked** |
| **2** | **Demand Evidence Integrity** | Strictly split `regulatory_mandate`, `public_procurement`, and `verified_spend`; `pricing_benchmark` = offered price (not sales/WTP); expose explicit `demand_proof_level` tag. **Six DNA dimensions unchanged.** | **Locked** |
| **3** | **Confidence System** | Strictly separate `Evidence Confidence` from `DNA Completeness`; no invented numerical confidence for missing/zero-support evidence; claim+dimension-level; no best-fit masking; syndication-aware independence; profile-based freshness; explicit missing-date disclosure; visible contradictions. | **Locked** |
| **4** | **Source Tiers & Reliability** | Non-overlapping Tier 1–4 bands (`90–98` / `75–89` / `55–74` / `25–54`). Institutional tier classified independently from numeric score; provisional `6×9` matrix explicitly marked `provisional_uncalibrated`. | **Locked** |
| **5** | **DNA Ranking & Transparency** | **Option A (modified):** raw unweighted DNA mean preserved; completeness displayed prominently; completeness used **strictly as a secondary tie-breaker on exact DNA score tie**; never impute `0` or `50`; UI exposes full ranking reasons. | **Locked** |
| **6** | **Sample Slot Standard** | **`6/6` preferred standard.** `5/6` allowed **only** via explicit 6-condition audited exception (Section 7.2) — never automatic default. | **Locked** |
| **7** | **Publish Gates** | Server-side + DB-level gates on material issues: unresolved material conflict, confirmed broken material primary source, refuted material claim, missing spend metadata on `verified_spend`/`public_procurement`, or unclear/restricted/unreviewed/paid effective license. Temporary HTTP errors (`403`/`429`/`5xx`/timeout/WAF) never auto-mark broken or refuted. Irrelevant/superseded broken sources may be soft-retired. | **Locked** |
| **8** | **Effective Licensing** | **Deny always wins.** Source-level permission can never override parent prohibition/unreviewed/paid/unclear status. Most restrictive permission wins across parent & source. | **Locked** |
| **9** | **Pricing Copy (Option A)** | Remove all `"custom AI evaluations"` promises. Preserved approved request caps: **Founding Pass (`\$39` / 90 days): `2` priority research requests / 90 days** · **Starter (`\$19/mo`): `0` custom requests** (queue voting only) · **Pro (`\$49/mo`): `2` priority research requests / month**. | **Locked** |
| **10** | **Dossiers, Samples & RLS** | All **16 dossiers remain drafts**; **Sample Slots 1 & 2 remain inactive**; zero seeding/publishing/activation. **Hosted RLS not yet verified** (no Supabase connection authorized). | **Locked** |
| **11** | **Permanent Data Budget** | **`\$0` external data/API budget permanently.** No paid APIs, paid research providers, paid data subscriptions, or paid data services as current or future dependencies. | **Locked** |

---

## 3. Scope Separation & Cost Separation

### 3.1 MVP-First (`R1–R3 + R5`) vs. Deferred (`R4`) vs. Future (`\$0` Data Only)

| Tier | Included Items | Explicitly Deferred / Excluded |
| :--- | :--- | :--- |
| **MVP-First (`R1–R3 + R5`)** *(Only after Rev. 5 approval)* | • **R1:** Pre-migration audit SQL & safe backfill, `countries.market_scope_type` + `is_valid_market_coverage()`, `safe_normalize_url()`, deny-always-wins licensing (`data_source_configs` & `evidence_sources` + `is_paid`), non-overlapping Tier 1–4 + `reliability_rationale`, split `regulatory_mandate` / `public_procurement` / `verified_spend` + spend metadata columns + provisional `6×9` matrix config, split `reachability_status` vs. `factual_verification_status`, `origin_group_key`/`source_relationship`, `date_disclosure`/`freshness_profile`, `conflict_status`, soft-retire + `evidence_source_versions`, `score_evidence_links` (`stance`, `is_material`, `claim_key`), `search_path` pins, legacy paid adapter placeholders flagged `paid_excluded`.<br>• **R2:** Zero-safe `src/lib/scoring/confidence.ts` (14 worked examples + `demand_proof_level`), DB total-sync helper, nuanced ordinary publish gate vs. stricter Sample Slot gate (`6/6` standard + 6-condition `5/6` exception), 4 atomic PostgreSQL RPCs (incl. atomic audit logs), redacted `get_public_sample_status()`.<br>• **R3:** SQL-side `search_discovery_preview_opportunities(...)` + paginated `admin_list_opportunities(...)`, Option A modified ranking + full UI ranking transparency disclosures, Admin UI upgrades (incl. spend metadata form, `demand_proof_level`, `5/6` exception form, manual-access checkbox, reliability rationale), Option A `/pricing` & `COMMERCIAL_PLANS` copy with locked request caps, `/analyze` `\$0` update, missing-axis hexagon polish.<br>• **R5:** Expanded `rls_security.sql` negative tests (Section 10.3 — explicitly tracking States A / B / C separately). | `R4` staging tables, `pg_trgm`, CSV importer, `/admin/pipeline`, `'in_review'` status, live external API syncs, payment gateways, seeding any of the 16 dossiers, activating Sample Slots 1 & 2, connecting hosted Supabase without separate founder authorization |
| **Deferred Pre-Scale (`R4`)** | • `ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates` (admin-only RLS)<br>• `pg_trgm` near-duplicate detection<br>• Admin CSV bulk importer (`csv_import`) into Stage 1<br>• `/admin/pipeline` review dashboard & optional `'in_review'` status | Unauthorized scraping, paid data sources, automated publishing or Sample Slot activation |
| **Future Enhancements (Strictly `\$0` External Data Only)** | • Free `world_bank_v2` & free `openalex` open-data lookup adapters (cached, zero billing keys)<br>• Free open-data portal CSV/JSON importers (Eurostat, UN Data, national portals)<br>• Non-aggressive HTTP reachability monitor (`403`/`429`/timeout → `needs_manual_check`)<br>• Optional `pgvector` semantic dedupe inside existing PostgreSQL (`\$0` extra API cost)<br>• Multi-reviewer roles & approved MoR checkout once founder authorizes | **ALL paid APIs, paid research providers, paid data subscriptions, commercial SEO/traffic APIs, non-commercial APIs (Product Hunt v2), unauthorized app-store scraping** |

### 3.2 Cost Separation: External Data vs. Hosting / Infrastructure
| Category | Policy | Current Spend | Activation Rule |
| :--- | :--- | :---: | :--- |
| **External Data Sources & APIs** | **`\$0 / month` permanently** (manual research, CSV imports, World Bank, OpenAlex free access, official gov/open-data portals, permitted public pages). | **`\$0`** | Permanent ban — no paid data dependencies allowed now or in the future. |
| **Own Hosting & Infrastructure** *(Separate budget)* | Free local dev during `R1–R3`. Optional free Supabase dev project later for `R5` State C. Future commercial launch hosting (e.g., Vercel Pro `\$20/mo/seat`, Supabase Pro `\$25/mo/org` when launching commercially). | **`\$0`** *(nothing purchased)* | **Requires explicit founder approval before any purchase or activation.** |

### 3.3 Forward-Compatibility Hooks for Deferred `R4`
- `evidence_sources.collection_method` (`'manual_research' | 'csv_import' | 'official_free_api' | 'open_dataset_download'`)
- `evidence_sources.external_observation_id UUID NULL` *(plain nullable UUID, **no FK yet**; `R4` adds FK to `source_observations(id)` later)*
- `opportunities.origin` already exists (`'curated_research' | 'external_api'`).

---

## 4. Core Technical Specifications

### 4.1 Effective Licensing Resolution — Deny Always Wins *(Preserved From Rev. 4)*

- **Hard Rule:** A child `evidence_sources` row can **never** override a parent `data_source_configs` prohibition, paid-source status, unreviewed terms, or unclear commercial permission. **Any explicit prohibition, paid status, unreviewed terms, missing required approval/terms date, or unclear commercial permission produces `effective_commercial_ok = false`.**
- **Schema:** Add `is_paid BOOLEAN NOT NULL DEFAULT false` to `evidence_sources` as well as `data_source_configs`. Change `data_source_configs.commercial_ok` default to **`false`**, `license_status` default to **`'unreviewed'`**.
- **Restrictiveness Order (higher wins):** `6: paid_excluded` > `5: unclear_excluded` > `4: unreviewed` > `3: restricted_no_auto` > `2: cleared_with_attribution` > `1: cleared_commercial`.
- **Storage Permission Order (higher wins):** `5: prohibited` > `4: link_only` > `3: summary_only` > `2: short_excerpt` > `1: full_text_allowed`. *(Non-null `excerpt` rejected when effective ∈ `{'prohibited', 'link_only'}`.)*
- **Resolution Function `resolve_effective_source_license(p_source, p_config)`:**
  - `effective_is_paid`: `COALESCE(p_config.is_paid, false) OR COALESCE(p_source.is_paid, false)`.
  - `effective_license_status`: if `p_config` exists, take more restrictive of `COALESCE(p_config.license_status, 'unreviewed')` and `COALESCE(p_source.license_status, COALESCE(p_config.license_status, 'unreviewed'))`; if orphan, `COALESCE(p_source.license_status, 'unreviewed')`.
  - `effective_terms_verified_at`: if `p_config` exists and `p_config.last_terms_verified_at IS NULL` → `NULL`; else `LEAST(p_config.last_terms_verified_at, COALESCE(p_source.terms_verified_at, p_config.last_terms_verified_at))`; if orphan, `p_source.terms_verified_at`.
  - `effective_commercial_ok`: **`true` ONLY IF** `effective_is_paid = false` AND (`p_config IS NULL` ? `p_source.commercial_ok = true` : `p_config.commercial_ok = true AND p_source.commercial_ok IS NOT FALSE`) AND `effective_license_status IN ('cleared_commercial', 'cleared_with_attribution')` AND `effective_terms_verified_at IS NOT NULL`. Otherwise **`false`**.
  - `effective_attribution_required`: `COALESCE(p_config.attribution_required, true) OR COALESCE(p_source.attribution_required, false)` when parent exists; else `COALESCE(p_source.attribution_required, true)`.
  - `effective_attribution_text`: deduped concatenation of parent + source attribution texts (default citation required if empty when `effective_attribution_required = true`).
  - `effective_storage_permission`: most restrictive across parent & source, defaulting to `'link_only'`.

**Conflict Truth Table (All 14 Mandatory Unit & SQL Test Cases):**

| # | `parent.is_paid` | `parent.commercial_ok` | `parent.license_status` | `parent.terms_date` | `source.is_paid` | `source.commercial_ok` | `source.license_status` | `source.terms_date` | Expected `effective_commercial_ok` | Expected `effective_license_status` |
| :-: | :-: | :-: | :--- | :-: | :-: | :-: | :--- | :-: | :-: | :--- |
| 1 | `false` | **`false`** | `cleared_commercial` | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(deny wins)* | `cleared_commercial` |
| 2 | `false` | `true` | **`paid_excluded`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(deny wins)* | `paid_excluded` |
| 3 | **`true`** | `true` | `cleared_commercial` | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(paid blocks)* | `cleared_commercial` |
| 4 | `false` | `true` | **`unreviewed`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(unreviewed blocks)* | `unreviewed` |
| 5 | `false` | `true` | **`unclear_excluded`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(unclear blocks)* | `unclear_excluded` |
| 6 | `false` | `true` | **`restricted_no_auto`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(restricted blocks)* | `restricted_no_auto` |
| 7 | `false` | `true` | `cleared_commercial` | **`NULL`** | `false` | `true` | `cleared_commercial` | set | **`false`** *(parent undated)* | `cleared_commercial` |
| 8 | `false` | `true` | `cleared_commercial` | set | `false` | **`false`** | `cleared_commercial` | set | **`false`** *(source denies)* | `cleared_commercial` |
| 9 | `false` | `true` | `cleared_commercial` | set | **`true`** | `true` | `cleared_commercial` | set | **`false`** *(source paid)* | `cleared_commercial` |
| 10 | `false` | `true` | `cleared_with_attribution` | set | `false` | `NULL` | `NULL` | `NULL` | **`true`** *(valid inherit)* | `cleared_with_attribution` |
| 11 | `false` | `true` | `cleared_commercial` | set | `false` | `true` | **`unclear_excluded`** | set | **`false`** *(source restricts)* | `unclear_excluded` |
| 12 | `NULL` | `NULL` | `NULL` *(orphan)* | `NULL` | `false` | `true` | `cleared_commercial` | **`NULL`** | **`false`** *(missing date)* | `cleared_commercial` |
| 13 | `NULL` | `NULL` | `NULL` *(orphan)* | `NULL` | `false` | `NULL` | `NULL` | `NULL` | **`false`** *(default deny)* | `unreviewed` |
| 14 | `NULL` | `NULL` | `NULL` *(orphan)* | `NULL` | `false` | `true` | `cleared_with_attribution` | set | **`true`** *(explicitly cleared)* | `cleared_with_attribution` |

**`data_source_configs` Zero-Cost & Legal Enablement Gate:**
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

---

### 4.2 Non-Overlapping Source-Tier Classification & Reliability Methodology *(Correction 2)*

**Strict Independence Between Classification & Numeric Score:**
- **`source_tier` (Institutional Classification):** Determined **solely** by *who issued the source and its editorial relationship to the original fact* — **never** reverse-assigned from a numeric score.
- **`reliability_score` (Numeric Dependability Within Tier):** Assigned **independently** by a human reviewer based on methodology transparency, citation traceability, correction/revision record, specificity, and scope accuracy. **Must fall inside its tier's strictly non-overlapping range.**

| Tier | Institutional Classification (`source_tier`) | **Non-Overlapping** `reliability_score` Band | Default Midpoint | Concrete Examples | Minimum Evidence Requirement | Reviewer | Audit Cadence |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **Tier 1** | **Primary Official / Authoritative Issuer** | **`90 – 98`** | **`94`** | Official government portals, statutes, regulators (GOV.UK/HMRC, ZATCA, EC, CMS, MeitY, GİB, ETA), official vendor pricing pages *(for their own fees only)* | Direct URL to issuing body's official page/PDF; publication or in-force date checked | Founder / Lead Curator | Every 12 mo *(6 mo for live pricing)* |
| **Tier 2** | **Multilateral, Academic & Professional Body** | **`75 – 89`** | **`82`** | World Bank Open Data, OECD, FAO, IEA, peer-reviewed papers (OpenAlex), chartered accounting/trade associations | Named institution, published methodology/citations, license/CC terms recorded | Founder / Lead Curator | Every 12–18 mo |
| **Tier 3** | **Reputable Secondary / Industry / Trade Press** | **`55 – 74`** | **`65`** | Industry reports (public summaries), established financial/trade press citing named primary sources, B2B market guides | Named author/publisher; original primary source linked via `origin_group_key` | Curator | Every 12 mo |
| **Tier 4** | **Community, Directory & Marketplace Observation** | **`25 – 54`** | **`40`** | Public product catalogues, marketplace listings, B2B directories, public forum pain notes *(only where ToS permits)* | Strictly scoped as `pain_signal`, `competition_proxy`, or `pricing_benchmark` — **never** macro WTP proof | Curator | Every 6–9 mo |

*(Scores `99–100` are intentionally unused to preserve analytical humility; scores `0–24` are reserved for rejected/invalid/unusable sources and blocked from active material use.)*

- **DB Check (Non-Overlapping Band Enforcement):**
  ```sql
  CONSTRAINT evidence_source_tier_reliability_band CHECK (
    (source_tier IS NULL AND reliability_score IS NULL) OR
    (source_tier = 1 AND reliability_score BETWEEN 90 AND 98) OR
    (source_tier = 2 AND reliability_score BETWEEN 75 AND 89) OR
    (source_tier = 3 AND reliability_score BETWEEN 55 AND 74) OR
    (source_tier = 4 AND reliability_score BETWEEN 25 AND 54)
  )
  ```
- **Mandatory Rationale:** Deviating `> 5` points from tier midpoint requires non-empty `reliability_rationale` (`length >= 15`) logged in `evidence_source_versions` and `admin_audit_logs`.
- **Missing Methodology Guard:** Published opportunities cannot have active material sources with `source_tier IS NULL` or `reliability_score IS NULL`.

---

### 4.3 Demand-Separated Signal-Scope Matrix — **PROVISIONAL METHODOLOGY v1** *(Correction 1)*

> [!NOTE]
> **Explicit Calibration Disclosure (`calibration_status = 'provisional_uncalibrated'`):**
> The `6 × 9` relevance weights below are **provisional expert-judgment defaults**, **NOT** empirically calibrated or objectively established facts. They are stored in versioned config (`signal_scope_weights_v1`), surfaced on `/methodology`, and recorded on every evaluation via `methodology_version`. Future recalibrations publish `v2` without mutating historical snapshots.

**Critical Change:** `mandate_or_spend` is **permanently retired** and replaced by **3 distinct scopes** (`regulatory_mandate`, `public_procurement`, `verified_spend`), and `pricing_benchmark` demand relevance is reduced (`80 → 35`) so offered prices never masquerade as proven sales or willingness to pay:

| `signal_scope` (Exact Meaning) | Proves vs. **Does NOT Prove** | `demand` | `competition` | `profit_potential` | `startup_cost` | `difficulty` | `market_trend` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`verified_spend`** *(actual private customer purchases, invoices, verified revenue/GMV, paid subscriptions)* | Proves **real buyer WTP & spend**. *(Requires `spend_buyer_segment`, `spend_geography`, `spend_period`; amount where available.)* | **100** | 30 | 80 | 30 | 45 | 85 |
| **`public_procurement`** *(published gov. tenders, contract awards, appropriated budgets)* | Proves **public-sector / institutional budget**. *Does NOT prove SME or consumer WTP.* | **70** | 45 | 65 | 40 | 70 | 75 |
| **`regulatory_mandate`** *(laws, tax deadlines, compliance statutes, statutory filings)* | Proves **legal obligation & deadline urgency**. *Does NOT independently prove commercial WTP or paid-solution demand!* | **50** | 25 | 35 | 40 | 75 | 85 |
| **`pricing_benchmark`** *(public competitor pricing pages, fee schedules, rate cards)* | Proves **offered/asking price**. *Does NOT prove actual sales volume, margin, or WTP!* | **35** | 85 | 75 | 95 | 35 | 40 |
| **`competition_proxy`** *(incumbent listings, registered vendors, directory counts)* | Proves **supply-side density**. *Does NOT prove buyer demand.* | 30 | **95** | 50 | 35 | 55 | 45 |
| **`pain_signal`** *(documented customer/B2B complaints, bottlenecks, SLA gaps)* | Proves **friction / unmet need**. *Does NOT yet prove paid spend.* | 65 | 45 | 40 | 20 | 55 | 55 |
| **`execution_or_regulatory_spec`** *(licensing rules, API specs, certification steps, import rules)* | Proves **build/ops complexity & compliance steps**. | 20 | 40 | 40 | 85 | **100** | 35 |
| **`market_size_only`** *(macro pop., GDP, total sector stats)* | Proves **macro scale only**. *No WTP proof.* | 30 | 25 | 35 | 15 | 15 | 60 |
| **`interest_only`** *(Google Trends curiosity, paper counts, media buzz)* | Proves **awareness/curiosity only**. *No demand proof.* | 20 | 15 | 10 | 5 | 10 | 55 |

**New Spend Metadata Columns on `evidence_sources`** *(required when `signal_scope IN ('verified_spend', 'public_procurement')`)*:
- `spend_buyer_segment TEXT` *(who actually paid — e.g., `"UK landlords"`, `"Ministry of Health"`, `"Algerian online merchants"`)*
- `spend_amount_display TEXT` *(verbatim amount & currency if published, e.g., `"391B DZD"`, `"£1.2M award"`, nullable if undisclosed)*
- `spend_geography TEXT[]` *(validated via `is_valid_market_coverage()`)*
- `spend_period TEXT` *(e.g., `"9M 2026"`, `"FY 2026–27"`, `"2026-Q3"`)*

**Explicit `demand_proof_level` Badge (Computed & Displayed Beside `demand`):**
To prevent **anyone** from misreading high confidence on a legal obligation as proven customer spending, every evaluated `demand` dimension stores a derived `demand_proof_level`:
- `'verified_private_spend'` — ≥1 active `claim_verified` `verified_spend` supporting origin.
- `'public_procurement_only'` — ≥1 `public_procurement` supporting origin (no private `verified_spend`).
- `'obligation_and_pain_no_spend'` — `regulatory_mandate` + `pain_signal` (no spend proof).
- `'obligation_only'` — `regulatory_mandate` only (no pain/spend proof).
- `'offered_price_only'` — `pricing_benchmark` only (no sales/WTP proof).
- `'pain_signal_only'` — `pain_signal` only.
- `'interest_or_macro_only'` — `market_size_only` or `interest_only` only.
- `'no_evidence'` — zero active material supporting sources.

*(Note: Zero new DNA dimensions are added! All 6 DNA dimensions remain strictly `demand`, `competition`, `profit_potential`, `startup_cost`, `difficulty`, `market_trend`.)*

---

### 4.4 HTTP Reachability vs. Factual Verification *(Preserved From Rev. 4)*
- **`reachability_status`:** `unchecked`, `reachable_2xx`, `redirected_2xx`, `restricted_or_blocked` (`401`/`403`/WAF/CAPTCHA), `rate_limited` (`429`), `temporary_error` (`5xx`/timeout/DNS), `not_found_404_410`, `confirmed_broken`, `invalid_url`. **`403`/`429`/`5xx`/timeout/WAF NEVER auto-sets `confirmed_broken` or `claim_refuted`!** Sets `needs_manual_check = true`.
- **`factual_verification_status`:** `unverified`, `partially_verified`, `claim_verified`, `claim_refuted`, `needs_reverification`. **HTTP 200 NEVER auto-sets `claim_verified`!**
- **5-step human workflow:** direct browser/PDF check (no bypassing CAPTCHAs/paywalls) → match title/publisher/date → verify exact `supports_claim` (excerpt only if storage permits) → record `factual_verification_status`, `last_verified_at`, `verified_by` (plus `manual_access_confirmed` + `manual_access_note` if automated check hit `403`/`429`/WAF) → flag any conflict.

### 4.5 Approved Market Taxonomy, Safe URL Normalization, Independence & Migration Safety *(Preserved From Rev. 4)*
- **Market Taxonomy:** `countries.market_scope_type` (`'global' | 'region' | 'country'`) + `is_active`; `is_valid_market_coverage(TEXT[])` explicitly validates `GLB`, `MENA`, `EU`, and 11 approved countries (rejects blanks, duplicates, unknown codes).
- **Safe URL Normalization:** `url` preserved verbatim; `normalized_url` strips only tracking params (`utm_*`, `fbclid`, `gclid`, `dclid`, `msclkid`, `mc_cid`, `mc_eid`, `igshid`, `ref_src`), plain `#section` anchors (keeping `#/`/`#!`), default ports, and lowercases scheme/host; **preserves** non-root trailing slashes, semantic query params, and path case; malformed fallback = `'preserved_exact'`.
- **Evidence Independence:** `origin_group_key` + `source_relationship` collapses syndications/republications/same-origin citations into **1** canonical representative (visible in audit trail, never inflating `I` or diluting primary reliability).
- **Live DB State & Pre-Migration Audit:** **Live database state is UNVERIFIED** (no Supabase project connected or inspected). Step 0 read-only audit SQL inspects existing rows (fresh empty dev DB vs. unknown pre-existing DB), followed by Expand → Deterministic Backfill (legacy `'broken'` → `temporary_error` + `needs_reverification`, zero deletions, collisions soft-retired + versioned) → Contract/Enforce (`NOT NULL`, partial unique active normalized URL, zero-cost/legal CHECK, publish triggers). Single-transaction rollback + pre-migration `pg_dump`/snapshot on non-empty DBs.

---

## 5. Redesigned Zero-Safe Confidence Engine & 14 Worked Examples

### 5.1 Strictly Separate Metrics & Zero-Support Taxonomy
- **Evidence Confidence** (`0–100` + `high | medium | low | none` + `evidence_state` + `demand_proof_level` on Demand)
- **DNA Completeness** (`scored_dimensions_count / 6`: `6/6 Complete`, `5/6 Preliminary`, `4/6 Preliminary`, `<=3/6 Needs more evidence`)
- **Zero-support states (no divide-by-zero; no invented `0`/`50`):**
  - `insufficient_evidence` (dim score is `null`) → `R/S/F/I = NULL`, `dim_conf = NULL` (`'none'`)
  - `no_supporting_evidence` (scored, 0 active material sources) → `R/S/F/I = NULL`, `dim_conf = NULL` (`'none'`), warn
  - `claim_refuted` (0 support + `>=1` refuted material source) → `R/S/F = NULL, I = 0`, `dim_conf = NULL` (`'none'`), **HARD BLOCK**
  - `contradicted_no_support` (0 support + `>=1` contradicting source) → `R/S/F = NULL, I = 0`, `dim_conf = NULL` (`'none'`), **HARD BLOCK**
  - `unresolved_contradiction` (`>=1` support + unresolved contradicting/refuted) → `min(49, max(0, raw - 30))` (`'low'`), **HARD BLOCK**
  - `supported` (`>=1` support, no unresolved material conflict) → `raw` (−10 if `minor_variance`), capped per §5.2

### 5.2 Formula, Freshness Profiles & Caps
- **Weights (`count(supporting_origins) >= 1`):** `R` **`25%`** (effective reliability across all supporting canonical origins) + `S` **`25%`** (provisional `6×9` relevance across all supporting canonical origins) + `F` **`20%`** (profile-based freshness from `published_date`) + `I` **`30%`** (independent verified/partial supporting origins: `0→0`, `1→35`, `2→70`, `3+→100`).
- **Freshness Profiles (`F`):** `statute_or_mandate` (`<=12/24/36/>36 mo`, undated `25`), `official_pricing` (`<=6/12/18/>18 mo`, undated `20`), `macro_economic` (`<=18/30/48/>48 mo`, undated `25`), `competition_landscape` (`<=9/15/24/>24 mo`, undated `20`), `consumer_pain_trend` (`<=12/18/24/>24 mo`, undated `20`), `academic_research` (`<=24/48/72/>72 mo`, undated `25`). `'known_year'` uses Jan 1 conservatively; `'ongoing_living_doc'` uses `75` (`<=6 mo`) or `40`.
- **Caps:** `minor_variance` (`−10`); `unresolved_contradiction` (`−30`, cap `<=49` `'low'`); `0` verified supporting origins (`<=49` `'low'`); `<=1` independent supporting origin (`<=69` `'medium'`); **all** material supporting sources `missing_undated` (`<=59` `'medium'`); `qualitative_estimate` (`<=69` `'medium'`).
- **Evaluation Level:** `<4/6` scored dims → `overall_dna_score = NULL`, `overall_confidence_score = NULL`, `'none'`. Otherwise `mean(non-null dim_conf_score)` (disclosing `confidence_coverage` `X/Y scored dims backed`). Refuted claim caps overall label at **`low`**; unresolved conflict caps at **`medium`** (both block publish). Admin override = **downgrade-only** with mandatory `override_reason`.
- **Labels:** `75–100` = `high` · `50–74` = `medium` · `1–49` = `low` · `null` = `none`.

### 5.3 All 14 Worked Examples (Exact Arithmetic — Including Law, Price Page, Procurement & Spend!)

| # | Scenario (`demand` unless noted) | Active, Material, Licensed Inputs | Step-by-Step Math (`R / S / F / I`) | Result & Explicit Disclosures |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Law / Regulatory Mandate Only** | 1 GOV.UK HMRC statute (`Tier 1`, `R=94`, `claim_verified`, `regulatory_mandate` → `S=50`, `F=100`) | `R=94, S=50, F=100, I=35`<br>`23.5 + 12.5 + 20 + 10.5 = 66.5 → 67` | **`67/100` (`medium`)** · `demand_proof_level = 'obligation_only'`<br>*"Legal urgency only — does NOT prove commercial WTP"* |
| **2** | **Competitor Price Page Only** | 1 official SaaS pricing page (`Tier 1` for own price, `R=94`, `claim_verified`, `pricing_benchmark` → **`S=35`** on `demand`, `F=100`) | `R=94, S=35, F=100, I=35`<br>`23.5 + 8.75 + 20 + 10.5 = 62.75 → 63` | **`63/100` (`medium`)** · `demand_proof_level = 'offered_price_only'`<br>*"Offered price only — does NOT prove actual sales or WTP"* *(Note: same page scores `S=95` on `startup_cost`, `S=85` on `competition`!)* |
| **3** | **Public Procurement Award** | 1 official gov. tender award (`Tier 1`, `R=94`, `claim_verified`, `public_procurement` → `S=70`, `F=100`, buyer/amount/geo/period filled) | `R=94, S=70, F=100, I=35`<br>`23.5 + 17.5 + 20 + 10.5 = 71.5 → 72` → **cap `69`** (1 origin) | **`69/100` (`medium`)** · `demand_proof_level = 'public_procurement_only'`<br>*"Public-sector spend proven — private SME/consumer WTP separate"* |
| **4** | **Verified Customer Spending** | • S1: Tier 1 official payment/revenue stats (`R=94`, `verified_spend` → `S=100`, `F=100`)<br>• S2: Tier 2 audited association spend dataset (`R=82`, `verified_spend` → `S=100`, `F=100`), distinct origins, spend metadata filled | `R=88, S=100, F=100, I=70`<br>`22 + 25 + 20 + 21 = 88.0` | **`88/100` (`high`)** · `demand_proof_level = 'verified_private_spend'`<br>*"Real customer spending proven across 2 independent origins"* |
| **5** | **Law + Independent Pain Report (No Spend)** | • S1: GOV.UK `regulatory_mandate` (`Tier 1`, `R=94`, `S=50`, `F=100`)<br>• S2: ICAEW `pain_signal` (`Tier 2`, `R=82`, `S=65`, `F=100`), distinct origins | `R=88, S=57.5, F=100, I=70`<br>`22 + 14.375 + 20 + 21 = 77.375 → 77` | **`77/100` (`high`)** · **`demand_proof_level = 'obligation_and_pain_no_spend'`**<br>*"High confidence in legal obligation & pain — commercial spend NOT yet verified!"* |
| **6** | **One-Source Verified Spend** | 1 Tier 1 official spend report (`R=94, S=100, F=100`, 1 origin) | `R=94, S=100, F=100, I=35`<br>`raw=79` → **single-origin cap `69`** | **`69/100` (`medium`)** · `verified_private_spend` · *"Add 2nd independent origin for `high`"* |
| **7** | **Syndicated Echo (4 sites, 1 law)** | 1 primary press report (`Tier 3`, `R=65`, `regulatory_mandate` → `S=50`, `F=100`) + 3 `republication_syndication` copies sharing `origin_group_key` | Collapsed to 1 origin!<br>`16.25 + 12.5 + 20 + 10.5 = 59.25 → 59` | **`59/100` (`medium`)** · `obligation_only` · *"1 origin (3 syndications collapsed)"* |
| **8** | **Missing Publication Dates** | 2 independent `verified_spend` sources (`Tier 2 R=82`, `Tier 3 R=65`), both `missing_undated` (`F=25`) | `R=73.5, S=100, F=25, I=70`<br>`18.375 + 25 + 5 + 21 = 69.375 → 69` → **cap `59`** | **`59/100` (`medium`)** · *"All material dates missing (2/2 undated)"* |
| **9** | **Contradictory Law Sources (With Support)** | S1 supporting (`Tier 3`, `R=65`, `regulatory_mandate` → `S=50`, `F=100`, 1 origin) + unresolved contradicting origin | `raw=59.25 → 59 - 30 = 29` (`<=49`) | **`29/100` (`low`)** · `unresolved_contradiction` · **PUBLISH BLOCKED** |
| **10** | **Preliminary 5/6 Opportunity** | 5 backed dims (`67, 52, 60, 55, 78`); `competition = null` | `(67+52+60+55+78)/5 = 62.4 → 62` *(no blending!)* | **Conf: `62/100` (`medium`)** · **Completeness: `5/6`** *(Ineligible for `5/6` Sample exception)* |
| **11** | **Insufficient Data (3/6 Scored)** | 3 scored (`62, 58, 70`), 3 missing | `3 < 4` → refuse overall DNA & overall conf | **DNA: `null`** · **Conf: `null` (`none`)** · **Completeness: `3/6`** · **BLOCKED** |
| **12** | **Contradicted, Zero Support** | 0 supporting; 2 contradicting origins | `R=NULL, S=NULL, F=NULL, I=0` *(no ÷0!)* | **`NULL` (`none`)** · `contradicted_no_support` · **HARD BLOCK** |
| **13** | **Refuted Material Claim** | 0 supporting; 1 `claim_refuted` source | `R=NULL, S=NULL, F=NULL, I=0` *(no ÷0!)* | **`NULL` (`none`)** · `claim_refuted` · **HARD BLOCK** |
| **14** | **Scored Dim, Zero Material Sources** | Scored qualitatively, 0 active material links | `R=NULL, S=NULL, F=NULL, I=NULL` | **`NULL` (`none`)** · `no_supporting_evidence` · Admin warning, excluded from mean |

---

## 6. Ranking Order, Interaction Rules & UI Transparency *(Correction 4)*

### 6.1 Exact 6-Level Deterministic Ranking Order
```sql
ORDER BY
  match_score DESC,                 -- 1. Requirement Finder relevance (0–100; NOT DNA)
  is_public_sample DESC,            -- 2. Public Samples #1 & #2 pin on exact match ties
  overall_dna_score DESC NULLS LAST,-- 3. Raw unweighted DNA average (0–100; NULL last)
  scored_dimensions_count DESC,     -- 4. Exact-score completeness tie-break ONLY (0-pt band)
  overall_confidence_score DESC NULLS LAST, -- 5. Evidence Confidence tie-break
  evaluated_at DESC NULLS LAST      -- 6. Most recently evaluated (deterministic final order)
```

### 6.2 How All Fields Interact (Concrete Pairwise Examples)

| Pair Comparison | Winner | Exact Reason |
| :--- | :---: | :--- |
| **`match 90%` (`DNA 66`)** vs. **`match 75%` (`DNA 82`)** | **A (`match 90%`)** | Requirement Finder prioritizes user's actual filters (country, budget, industry, type, keywords) first. |
| **Same `match 100%`:** Sample #1 (`DNA 70`) vs. Locked (`DNA 75`) | **Sample #1** | When relevance ties identically, unlocked public Sample Showcases surface first so unpaid visitors can immediately inspect full proof. *(Note: browsing with zero filters gives samples `match_score = 100` — documented explicitly as `"Featured Sample"`.)* |
| **Same `match 85%`, non-samples:** `DNA 74 (5/6)` vs. `DNA 62 (6/6)` | **`DNA 74 (5/6)`** | Materially stronger DNA score wins — completeness **never** lets a weaker `6/6` overtake a stronger `5/6`. |
| **Same `match 85%`, non-samples:** `DNA 70 (6/6, conf 65)` vs. `DNA 70 (5/6, conf 82)` | **`DNA 70 (6/6)`** | Exact-score completeness tie-break (**approved rule**): `6/6 Complete` beats `5/6 Preliminary` when DNA score ties identically. |
| **Same `match 85%`, same `DNA 70 (6/6)`:** `conf 84` vs. `conf 62` | **`conf 84`** | Stronger Evidence Confidence breaks exact DNA + completeness ties. |
| **Any `DNA NULL` (unscored / `<4/6`)** vs. `DNA 40` | **`DNA 40`** | `NULLS LAST` ensures incomplete opportunities never use a fake `50` fallback. |

### 6.3 Mandatory UI Ranking Transparency Disclosures
Every opportunity card in `/` and `/explore` (and `/compare` header) must visibly expose:
1. **`% Match` pill** + `"Why this matches"` bullet list (clearly separated from DNA).
2. **`Sample #1 / #2` badge** (`"Featured Unlocked Sample"`) vs. `Preview only` lock.
3. **`Overall DNA` (`0–100` or `Needs evidence`)** labeled *unweighted average*.
4. **`DNA Completeness` pill** (`Complete 6/6`, `Preliminary 5/6`, `Preliminary 4/6`, `3/6 Needs more evidence`).
5. **`Evidence Confidence` badge** (`High / Medium / Low / None` + numeric score) **plus `demand_proof_level` tag** (`Verified Spend`, `Public Procurement`, `Legal Obligation Only`, `Offered Price Only`, etc.).
6. **Compact `"How results are ranked"` info tooltip/caption** right above the results list stating the exact 6-level order in plain English (plus a subtle row tag such as *"Tie-break: Complete 6/6"* when adjacent cards tie on `match_score` and `overall_dna_score`).

---

## 7. Ordinary Publish Gate vs. Public Sample Slot Gate *(Preserved From Rev. 4 + Spend Check)*

- **Ordinary `published` Opportunity:** `>= 1` approved market, current DNA eval (`is_current = true`), **`>= 4/6`** scored dims, `>= 1` active legally cleared `claim_verified` supporting source, valid non-overlapping `source_tier` + `reliability_score` on all active material sources, required spend fields (`spend_buyer_segment`, `spend_geography`, `spend_period`) on `verified_spend` / `public_procurement`, zero `claim_refuted` / material `unresolved_conflict`, zero confirmed broken primary (`source_tier = 1`) material source. Temporary `403`/`429`/`5xx`/timeout/WAF does **NOT** block if human already verified (`claim_verified`), only sets `needs_manual_check = true`. Irrelevant/superseded broken sources may be soft-retired (`is_active = false`).
- **Public Sample Slots `1` & `2` *(Stricter)*:** **`6/6` preferred standard**; `5/6` allowed **only** via explicit 6-condition audited exception (`(a)` missing dim non-material, `(b)` **`overall_confidence = 'high'` (`>= 75`)**, `(c)` `>= 2` independent verified supporting origins, `(d)` zero unresolved conflicts/refuted claims, `(e)` prominent public disclosure, `(f)` mandatory admin justification `>= 30` chars stored in `sample_exception_*` + `admin_audit_logs`). Additionally requires `>= 2` independent verified supporting origins, zero all-undated material sets, and every material primary source either `reachable_2xx`/`redirected_2xx` **or** `manual_access_confirmed = true` with `manual_access_note`.
- Unpublishing/archiving auto-clears `is_public_sample = false, sample_slot = NULL` atomically.

---

## 8. Migration Order & Dependencies (`R1–R3` Only; `R4` Deferred)

```mermaid
flowchart TD
    E1["Existing: 20261231180000_initial_schema.sql"] --> E2["Existing: 20261231180100_rls_policies.sql"]
    E2 --> E3["Existing: 20261231180200_hardening_and_sample_health.sql"]
    E3 --> PRE["Step 0: Read-Only Pre-Migration Audit SQL (Live DB Unverified)"]
    PRE --> M1["M1: Zero-Cost, Deny-Wins Licensing, Non-Overlapping Tiers, Split Spend Scopes, Split Verification & Versioning"]
    M1 --> M2["M2: Zero-Safe Confidence, demand_proof_level, DNA Sync & Publish/Sample Gates (6/6 + 5/6 Exc.)"]
    M2 --> M3["M3: Atomic Admin RPCs & Redacted Health Status"]
    M3 --> M4["M4: SQL-Side Filtering, Documented 6-Level Ranking & Paginated RPCs"]
    M4 --> T["R5 Tests — State A (Local Prep) → State B (Local SQL) → State C (Hosted Free Dev Supabase, Unrun)"]
    M4 -.->|"Deferred until justified"| M5["Deferred R4: 5-Stage Pipeline, pg_trgm & CSV Import"]
```

*(Note: M1–M4 are **planned only** — zero migration files created yet. Legacy `mandate_or_spend` rows in any pre-existing DB backfill to `'regulatory_mandate'` with `needs_manual_check = true` so no law is ever silently upgraded into `verified_spend`!)*

---

## 9. RLS Verification Status Model (`State A` / `State B` / `State C`) *(Correction 3)*

| Verification State | Definition | Current Status (Dec 31, 2026) | Can Claim "Hosted RLS Verified"? |
| :--- | :--- | :---: | :---: |
| **State A — Local Test Preparation** | Unit tests & `supabase/tests/rls_security.sql` written/expanded locally (0 SQL executed). | **In Progress (legacy script exists; 19-check expansion planned)** | **NO** |
| **State B — Local SQL Execution** | Migrations + seed + `rls_security.sql` (`BEGIN; ... ROLLBACK;`) run against an isolated **local** Docker Postgres / Supabase CLI instance (no hosted GoTrue/PostgREST guarantees). | **NOT RUN** | **NO** |
| **State C — Hosted Supabase RLS Verification** | Migrations + seed + `rls_security.sql` + real Auth/JWT/PostgREST checks run against a **connected free hosted dev Supabase project**. | **NOT RUN** *(no Supabase project connected; NOT authorized by Rev. 5)* | **YES — ONLY when State C passes 100%** |

---

## 10. Test & Acceptance Criteria

### 10.1 Local Unit Tests (`npm test` — No Supabase Needed)
1. **Deny-Always-Wins Licensing:** All **14 truth-table rows** (Section 4.1).
2. **Non-Overlapping Tiers & Band Enforcement:** Tier 1 (`90–98`), Tier 2 (`75–89`), Tier 3 (`55–74`), Tier 4 (`25–54`); reject overlaps, `89` in Tier 1, `90` in Tier 2, `99`/`100`, `<0`/`>100`, null tier, and `>5`-pt deviation without `reliability_rationale`.
3. **Provisional `6×9` Signal-Scope Matrix:** All `54` entries defined (`0–100`); `mandate_or_spend` rejected; `regulatory_mandate.demand = 50`, `public_procurement.demand = 70`, `verified_spend.demand = 100`, `pricing_benchmark.demand = 35`; `calibration_status = 'provisional_uncalibrated'` exposed; spend metadata required for `verified_spend`/`public_procurement`.
4. **Confidence Engine (All 14 Worked Examples + Edge Cases):** Exact assertions (`67` law, `63` price page, `69` procurement cap, `88` verified spend, `77` law+pain tagged `obligation_and_pain_no_spend`, `69` 1-source spend, `59` syndication, `59` undated, `29` conflict, `62` prelim `5/6`, `null` `3/6`, `null` `contradicted_no_support`, `null` `claim_refuted`, `null` `no_supporting_evidence`, zero divide-by-zero, downgrade-only override).
5. **Safe URL Normalization, Market Taxonomy (`GLB`/`EU`/`MENA`/11 countries), Reachability vs. Factual Separation (`403`/`429`/`timeout` ≠ broken, `200` ≠ verified), Option A Modified Ranking (all 6 pairwise cases), Publish vs. Sample Slot (`6/6` + 6-condition `5/6` exception), Option A Pricing Caps (`2/90d`, `0`, `2/mo`), and UUID validation.**

### 10.2 API & Browser Integration Tests
- `/api/health` redacted (no slugs/titles).
- `/api/match` paginated, `aiApiCalled: false`, returns `overallConfidence`, `completeness`, `demandProofLevel`, and ranking metadata.
- Admin `422` structured blockers, `409` active URL dupe, soft-retire into `evidence_source_versions`, `401`/`403` non-admin rejections.
- Browser QA (`1280×800` & `390×844`): card ranking transparency disclosures (`% match`, `Sample`, `DNA`, `Completeness`, `Confidence`, `demand_proof_level`, `"How results are ranked"` note), `/pricing`, `/analyze`, Admin editor (spend metadata, `reliability_rationale`, `origin_group_key`, manual-access toggle, `5/6` exception form, licensing overrides), and `DnaHexagonChart`.

### 10.3 Expanded `supabase/tests/rls_security.sql` (19 Checks — Executed in State B / State C Only!)
All 17 Rev. 4 checks **plus**:
- **#18:** Non-overlapping `evidence_source_tier_reliability_band` rejects `source_tier = 1, reliability_score = 89` and `source_tier = 2, reliability_score = 90`.
- **#19:** `verified_spend` / `public_procurement` source missing `spend_buyer_segment` or `spend_period` triggers publish blocker; retired `mandate_or_spend` value rejected by CHECK constraint.

---

## 11. Revised Effort Estimates (`[Assumption]`, `\$0` External Data Cost)

| Phase | Scope | Est. Effort | External Data Cost |
| :---: | :--- | :---: | :---: |
| **R1** | Pre-migration audit/backfill, deny-wins licensing, non-overlapping Tier 1–4 + `reliability_rationale`, split `regulatory_mandate`/`public_procurement`/`verified_spend` + spend metadata + provisional `6×9` matrix, market taxonomy, safe URL norm, split verification, `evidence_source_versions`, `search_path` pins, UUID checks, clean `ADAPTER_REGISTRY` | **14–20 hrs** | **`\$0`** |
| **R2** | Zero-safe confidence engine (14 worked examples + `demand_proof_level`), DNA total sync, ordinary publish gate + `6/6` / `5/6`-exception Sample gate, 4 atomic RPCs, redacted health split, loud `audit.ts` | **15–21 hrs** | **`\$0`** |
| **R3** | Paginated SQL search/Admin RPCs, 6-level ranking + UI transparency disclosures, Admin UI upgrades, Option A `/pricing` (locked caps), `/analyze` `\$0` update, missing-axis chart polish | **17–23 hrs** | **`\$0`** |
| **R5** | Expanded 19-check `rls_security.sql` (**State A** local prep; optional **State B** local Docker SQL if available; **State C** hosted Supabase **only later when separately authorized**) | **4–6 hrs** | **`\$0`** |
| **Total (`R1–R3 + R5`)** | **MVP-First Pre-Scale Remediation** | **50–70 hrs** *(~6.5–9 days)* | **`\$0` (permanent)** |
| *Deferred `R4`* | *5-stage pipeline, `pg_trgm`, CSV importer, `/admin/pipeline`, `'in_review'`* | *+10–14 hrs (later)* | *`\$0` (permanent)* |

---

## 12. Remaining Unresolved Technical Questions

1. **Unverified Live Database State:** No Supabase project connected or inspected yet; Step 0 pre-migration audit SQL must run before enforcing `NOT NULL`/`UNIQUE` on any existing database.
2. **State B Local Postgres Availability:** Whether Docker/Supabase CLI is desired for **State B** local SQL execution before connecting a free hosted dev project (**State C**).
3. **Hosted GoTrue `auth.users` Fixture Columns:** To be confirmed only during **State C** hosted Supabase execution.
4. **Provisional `6×9` Signal-Scope Weights:** Explicitly `provisional_uncalibrated` (`v1`); recalibration (`v2`) awaits accumulated real approved dossiers.
5. **Regional `public_procurement` Nuance:** Whether a public-sector tender serving a *B2B government-contractor* opportunity should stay at `demand = 70` or be flagged differently when targeting *SME/consumer* buyers (currently handled transparently via `demand_proof_level = 'public_procurement_only'` + `spend_buyer_segment`).
6. **`origin_group_key` Multilingual Convention:** Exact slug format for deduplicating Arabic/French/English reports of one announcement (documented in curator guide during `R3`).
7. **Future Automated Link-Check Timeouts / Retry Count:** Deferred beyond `R1–R3`.
8. **Optional `PainHunter_Execution_Roadmap.xlsx`:** Still absent from workspace; confirm later if reconciling or dropping.

---

## 13. Final Founder Approval Checklist

Stop here — **no implementation starts until you explicitly reply to approve:**

- [ ] **Approve Rev. 5** (`R1–R3 + R5` MVP-first; `R4` deferred; all prior files preserved).
- [ ] **Authorize local `R1–R3` + State A `R5` test prep ONLY** (no hosted Supabase connection, no migrations executed against Supabase, no seeding of the 16 dossiers, no Sample Slot activation, **`\$0`** paid APIs/hosting/subscriptions).
- *(Optional separate approval later:)* State B local Docker SQL run, or State C free hosted Supabase dev project connection.
