# PainHunter — Pre-Scale Remediation Implementation Plan *(Rev. 4 — Final Approval Candidate)*

> [!IMPORTANT]
> **PLANNING ONLY — IMPLEMENTATION NOT AUTHORIZED**
> - Zero application code, SQL files, migrations, configuration, database state, or existing repository documents have been modified.
> - **Rev. 2** ([painhunter_pre_scale_remediation_plan.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_pre_scale_remediation_plan.md)) and **Rev. 3** ([painhunter_pre_scale_remediation_plan_v3.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/cca11a87-c80f-4d7e-9670-2fc0c0141b9f/painhunter_pre_scale_remediation_plan_v3.md)) are preserved **unchanged**.
> - All **16 existing opportunity dossiers** remain **DRAFT ONLY** (not seeded, not published).
> - **Public Sample Slots 1 & 2** remain **inactive**.
> - **Live database state is UNVERIFIED** — no Supabase project has been connected or inspected, and no migrations have been executed.
> - **Permanent Policy:** Strict **`\$0` budget for external data sources and APIs** (no paid APIs, subscriptions, commercial research databases, or paid data providers as current or future dependencies).
> - **Hosting / Infrastructure Cost Separation:** Kept separate from data costs; zero paid hosting or services purchased or enabled without explicit founder approval.
> - **Do NOT begin implementation** until founder reviews and explicitly approves **Rev. 4**.

---

## Rev. 3 → Rev. 4 Change Log

| # | Mandatory Correction | What Was Wrong / Ambiguous in Rev. 3 | Exact Fix in Rev. 4 |
| :-: | :--- | :--- | :--- |
| **1** | **Effective Licensing — Deny Always Wins** | `COALESCE(p_source.commercial_ok, p_config.commercial_ok, false)` and source-first `license_status` allowed `source = true` to override `parent = false` or `parent = paid_excluded / unreviewed`. | Replaced with strict **most-restrictive / deny-always-wins** precedence across `is_paid`, `license_status`, `commercial_ok`, `attribution_required`/`attribution_text`, `content_storage_permission`, and `terms_verified_at`. Added `evidence_sources.is_paid` + full **14-row conflict truth table** & unit/SQL tests. |
| **2** | **Confidence Engine — Zero-Support Cases** | `R`, `S`, `F` divided by supporting-origin count without guarding `0`; §5.6 listed `dim_conf_score = 0` when 2 contradicting origins existed with 0 support. | Explicitly separated `insufficient_evidence`, `no_supporting_evidence`, `claim_refuted`, `contradicted_no_support`, and `unresolved_contradiction`. **Zero divide-by-zero; zero invented `0` or `50` averages.** Added exact `R/S/F/I` rules + Examples **8, 9, 10**. |
| **3** | **Sample Slot Completeness (`6/6` Preferred)** | §7.1 listed `>= 5/6` as a default threshold and §12 left `5/6` vs `6/6` open. | Locked **`6/6` as the preferred standard**. **`5/6` allowed only as an explicit, audited 6-condition exception** (`a–f`) with mandatory justification fields in DB + prominent UI disclosure. |
| **4** | **HTTP Reachability vs. Factual Verification** | Contradictory/ambiguous wording in §7.1 (`403`/`429` before initial slotting), §10.3 #5 (leftover question mark), and §4C (mapping legacy `'broken'` straight to `confirmed_broken`). | Removed all ambiguity. Defined 5-step independent human verification process. Separated **ordinary publishing** vs. **initial Sample Slot assignment** rules for temporary access errors (`403`/`429`/`5xx`/timeout/WAF). Updated legacy backfill so `'broken'` goes to `needs_manual_check` instead of auto-`confirmed_broken`. |
| **5** | **Reliability, Source-Tier & Provisional Matrix** | Numeric scores (`90`, `88`, `65`, `45`) and the `6×7` Signal-Scope matrix lacked criteria, reviewer ownership, audit process, and provisional status disclosure. | Defined full **Tier 1–4 criteria table** (allowed ranges, examples, evidence requirements, reviewer, audit cadence), mandatory `reliability_rationale` rules, and labeled the `6×7` Signal-Scope matrix **`PROVISIONAL METHODOLOGY v1 (calibration_status = 'provisional_uncalibrated')`**. Added validation tests. |
| **6** | **Database-State Claim** | §4C line 135 claimed *"Currently zero opportunities/evidence exist in the live DB."* | **Removed.** Explicitly states **live database state is UNVERIFIED** (Supabase not connected/inspected) and distinguishes a fresh empty dev DB from any unknown existing DB. |
| **7** | **Final Consistency Audit** | Pricing request caps were still marked as open confirmation items; minor reference drift (`original_url` vs `url`). | Locked approved pricing request caps (`Founding Pass: 2/90d`, `Starter: 0`, `Pro: 2/mo`). Standardized `url` (verbatim) + `normalized_url`. Verified zero paid dependencies, `R4` deferred, 16 drafts untouched, Slots 1–2 inactive, and all tests match actual rules. Added **Final Founder Decision Checklist** & **Remaining Unresolved Technical Questions**. |

---

## 1. Executive Summary

This **Rev. 4 — Final Approval Candidate** completes the planning specification addressing every **Critical**, **Important**, and **Optional** finding from [PAINHUNTER_READ_ONLY_AUDIT_FULL.md](file:///home/antigravity/rafamcf-pixel/Painhunter/PAINHUNTER_READ_ONLY_AUDIT_FULL.md), incorporating all founder decisions and all Rev. 3 review corrections:

1. **MVP-First Scope (`R1–R3 + R5`):** Implements licensing, evidence integrity, safe URL normalization, confidence/completeness separation, DNA total sync, materiality-based publish/Sample Slot gates, atomic PostgreSQL RPCs, SQL-side pagination, Option A pricing copy, Admin UI upgrades, and expanded RLS tests first. **`R4`** (5-stage pipeline tables, `pg_trgm`, CSV bulk importer, `/admin/pipeline`, `'in_review'` status) remains **deferred** until operationally justified, with lightweight forward-compatible hooks preserved.
2. **Deny-Always-Wins Licensing & Permanent `\$0` Data Policy:** Hard-blocks paid sources, unreviewed terms, missing required approvals, or unclear commercial reuse at the **database layer**. Parent restrictions can **never** be overridden by a child source record.
3. **Zero-Safe Confidence Engine (Separate from DNA Completeness):** Strictly separates `Evidence Confidence` from `DNA Completeness`, never invents `0` or `50` for missing or zero-support evidence, distinguishes `no_supporting_evidence`, `claim_refuted`, `contradicted_no_support`, `unresolved_contradiction`, and `insufficient_evidence`, collapses syndicated copies of one origin, uses provisional claim-dimension relevance weights clearly labeled as uncalibrated, and applies profile-based freshness decay with explicit missing-date disclosures.
4. **`6/6` Preferred Sample Slot Standard + Strict `5/6` Exception:** Enforces separate gates for ordinary published opportunities vs. Sample Slots 1 & 2 (`6/6` preferred; `5/6` permitted only when all 6 documented exception conditions pass).
5. **Unverified Live DB Honesty:** Live Supabase database state is **unverified** (not connected or inspected). Pre-migration audit SQL handles both a fresh empty dev database and any pre-existing database without deleting evidence.
6. **Revised Effort (`R1–R3 + R5`):** **~48–68 engineering hours** (~6–8.5 working days, `[Assumption]`), **`\$0` permanent external data/API cost**. *(No scope expansion introduced.)*

---

## 2. Locked Founder Decision Matrix

| # | Area | Locked Decision | Status |
| :---: | :--- | :--- | :---: |
| **1** | **Remediation Scope** | **MVP-first: `R1–R3 + R5`.** Defer full `R4` (5-stage pipeline, staging tables, `pg_trgm`, CSV importer, `/admin/pipeline`, `'in_review'`) until operationally justified. Keep forward-compatible hooks. | **Locked** |
| **2** | **Confidence System** | Strictly separate `Evidence Confidence` from `DNA Completeness`; no invented numerical confidence for missing or zero-support evidence; claim+dimension-level; no best-fit masking; syndication-aware independence; profile-based freshness; explicit missing-date disclosure; visible contradictions. | **Locked** |
| **3** | **DNA Ranking** | **Option A (modified):** preserve raw unweighted DNA mean; display completeness prominently; completeness (`scored_dimensions_count DESC`) used **strictly as a secondary tie-breaker** on exact DNA score tie (never lets a materially weaker score outrank a stronger one); never impute `0` or `50`. | **Locked** |
| **4** | **Sample Slot Standard** | **`6/6` preferred standard.** `5/6` allowed **only** via explicit 6-condition audited exception (Section 7.2) — never automatic default. | **Locked** |
| **5** | **Publish Gates** | Server-side + DB-level gates on material issues: unresolved material conflict, confirmed broken material primary source, refuted material claim, or unclear/restricted/unreviewed/paid effective license. Temporary HTTP errors (`403`/`429`/`5xx`/timeout/WAF) never auto-mark broken or refuted. Irrelevant/superseded broken sources may be soft-retired. | **Locked** |
| **6** | **Effective Licensing** | **Deny always wins.** Source-level permission can never override parent prohibition/unreviewed/paid/unclear status. Most restrictive permission wins across parent & source. | **Locked** |
| **7** | **Pricing Copy (Option A)** | Remove all `"custom AI evaluations"` promises. Preserved approved request caps: **Founding Pass (`\$39` / 90 days): `2` priority research requests / 90 days** · **Starter (`\$19/mo`): `0` custom requests** (queue voting only) · **Pro (`\$49/mo`): `2` priority research requests / month**. All plans include verified dossier library access, 4-way comparisons, saved workspaces, and free open-data checks. | **Locked** |
| **8** | **Dossiers & Samples** | All **16 dossiers remain drafts**. **Sample Slots 1 & 2 remain inactive**. Zero seeding, publishing, or activation authorized. | **Locked** |
| **9** | **Supabase & Hosting** | Build & test **locally first**. Optional free Supabase dev project later for `R5`. **Zero paid Supabase plan or paid hosting authorized.** | **Locked** |
| **10** | **Permanent Data Budget** | **`\$0` external data/API budget permanently.** No paid APIs, paid research providers, paid data subscriptions, or paid data services as current or future dependencies. | **Locked** |

---

## 3. Scope Separation & Cost Separation

### 3.1 MVP-First (`R1–R3 + R5`) vs. Deferred (`R4`) vs. Future (`\$0` Data Only)

| Tier | Included Items | Explicitly Deferred / Excluded |
| :--- | :--- | :--- |
| **MVP-First (`R1–R3 + R5`)** *(Authorized only after Rev. 4 approval)* | • **R1:** Pre-migration audit SQL & safe backfill playbook, `countries.market_scope_type` + `is_valid_market_coverage()`, `safe_normalize_url()`, `data_source_configs` & `evidence_sources` deny-always-wins licensing + `is_paid` + terms-review dates, source-tier/reliability rationale methodology, split `reachability_status` vs. `factual_verification_status`, `origin_group_key`/`source_relationship`, `date_disclosure`/`freshness_profile`, `signal_scope` (provisional v1), `conflict_status`, soft-retire + `evidence_source_versions`, `score_evidence_links` (`stance`, `is_material`, `claim_key`), `search_path` pins, legacy paid adapter placeholders flagged `paid_excluded`.<br>• **R2:** Zero-safe `src/lib/scoring/confidence.ts` (separate from DNA Completeness, 10 worked examples), DB total-sync helper, nuanced ordinary publish gate vs. stricter Sample Slot gate (`6/6` standard + explicit `5/6` exception), 4 atomic PostgreSQL RPCs (incl. atomic audit logs), redacted `get_public_sample_status()`.<br>• **R3:** SQL-side `search_discovery_preview_opportunities(...)` + paginated `admin_list_opportunities(...)`, Option A modified ranking, full `opportunity-editor.tsx` & `opportunities-manager.tsx` upgrades (incl. Sample Slot `5/6` exception form, manual-access-confirmed checkbox, reliability rationale), Option A `/pricing` & `COMMERCIAL_PLANS` copy with locked request caps, `/analyze` `\$0` update, missing-axis hexagon polish.<br>• **R5:** Expanded `rls_security.sql` negative tests (all checks in Section 10.3) verified locally & ready for optional free Supabase dev project. | `R4` staging tables, `pg_trgm`, CSV bulk importer, `/admin/pipeline`, `'in_review'` workflow status, live external API connectors, automated ingestion, payment gateways, seeding any of the 16 dossiers, activating Sample Slots 1 & 2 |
| **Deferred Pre-Scale (`R4`)** *(Only when catalog volume justifies it)* | • `ingestion_runs`, `source_observations`, `pain_points`, `observation_pain_links`, `opportunity_candidates` (admin-only RLS)<br>• `pg_trgm` near-duplicate detection<br>• Admin CSV bulk importer (`csv_import`) into Stage 1<br>• `/admin/pipeline` review dashboard<br>• Optional `'in_review'` workflow status | Unauthorized scraping, paid data sources, automated publishing or Sample Slot activation |
| **Future Enhancements (Strictly `\$0` External Data Only)** | • Free `world_bank_v2` & free `openalex` open-data lookup adapters (cached, zero billing keys)<br>• Free open-data portal CSV/JSON importers (Eurostat, UN Data, national portals)<br>• Non-aggressive HTTP reachability monitor (`403`/`429`/timeout → `needs_manual_check`, never auto-broken)<br>• Optional `pgvector` semantic dedupe inside existing PostgreSQL (zero external API cost)<br>• Multi-reviewer roles & approved MoR checkout once founder authorizes | **ALL paid APIs, paid research providers, paid data subscriptions, commercial SEO/traffic APIs, non-commercial APIs (Product Hunt v2), unauthorized app-store scraping** |

### 3.2 Cost Separation: External Data vs. Hosting / Infrastructure

| Category | Policy | Current Spend | Activation Rule |
| :--- | :--- | :---: | :--- |
| **External Data Sources & APIs** | **`\$0 / month` permanently** — manual research, CSV imports, World Bank Open Data, OpenAlex free access, official government/open-data portals, permitted public pages (terms-checked). | **`\$0`** | Permanent ban — no paid data dependencies allowed now or in the future. |
| **Own Hosting & Infrastructure** *(Separate budget)* | Free local dev during `R1–R3`. Optional free Supabase dev project for `R5`. Future commercial launch hosting (e.g., Vercel Pro `\$20/mo/seat`, Supabase Pro `\$25/mo/org` when launching commercially). | **`\$0`** *(nothing purchased)* | **Requires explicit founder approval before any purchase or activation.** |

### 3.3 Forward-Compatibility Hooks for Deferred `R4`
- `evidence_sources.collection_method` (`'manual_research' | 'csv_import' | 'official_free_api' | 'open_dataset_download'`)
- `evidence_sources.external_observation_id UUID NULL` *(plain nullable UUID, **no FK yet**; `R4` attaches FK to `source_observations(id)` later if/when created)*
- `opportunities.origin` already exists (`'curated_research' | 'external_api'`).

---

## 4. Core Technical Specifications (Corrections 1–6 & A–G)

### 4.1 Effective Licensing Resolution — Deny Always Wins *(Correction 1 & E)*

**Hard Policy Rule:**
- **Deny always wins.** A child `evidence_sources` row can **never** grant permission that its parent `data_source_configs` row denies, marks paid, leaves unreviewed, or marks unclear.
- Any **explicit prohibition**, **paid-source status**, **unreviewed terms**, **missing required approval/verification date**, or **unclear commercial permission** yields **`effective_commercial_ok = false`**.

**Schema Preconditions:**
- Add `is_paid BOOLEAN NOT NULL DEFAULT false` to **`evidence_sources`** as well as `data_source_configs`.
- Change `data_source_configs.commercial_ok` default from `true` to **`false`**.
- `data_source_configs.license_status` default: **`'unreviewed'`**.
- `evidence_sources.commercial_ok`: nullable `BOOLEAN` (where `NULL` = **not approved** unless parent explicitly approves and all other conditions pass!).
- `evidence_sources.license_status`: nullable `TEXT` (same 6-value enum: `'cleared_commercial' | 'cleared_with_attribution' | 'restricted_no_auto' | 'unclear_excluded' | 'paid_excluded' | 'unreviewed'`).

**Restrictiveness Ranking (Higher Number = More Restrictive = WINS):**
```text
6: paid_excluded
5: unclear_excluded
4: unreviewed
3: restricted_no_auto
2: cleared_with_attribution
1: cleared_commercial
```

**Storage Permission Ranking (Higher Number = More Restrictive = WINS):**
```text
5: prohibited
4: link_only
3: summary_only
2: short_excerpt
1: full_text_allowed
```

**Deterministic Resolution Function:** `public.resolve_effective_source_license(p_source, p_config)` *(mirrored identically in TypeScript)*:

| Effective Field | Exact Fail-Closed Rule |
| :--- | :--- |
| **`effective_is_paid`** | `COALESCE(p_config.is_paid, false) OR COALESCE(p_source.is_paid, false)`. If `true` → **hard excluded**. |
| **`effective_license_status`** | • **If `p_config` exists (`data_source_id IS NOT NULL`):** take the **more restrictive** of `COALESCE(p_config.license_status, 'unreviewed')` and `COALESCE(p_source.license_status, 'unreviewed')` *(if source leaves it `NULL`, inherit parent only if parent is NOT `'unreviewed'`? No — fail closed: if source explicitly adds a more restrictive status, it wins; if source is `NULL`, take parent status — so `parent='paid_excluded'` + `source='cleared_commercial'` → **`paid_excluded`**; `parent='unreviewed'` + `source='cleared_commercial'` → **`unreviewed`**; `parent='cleared_commercial'` + `source='unclear_excluded'` → **`unclear_excluded`**; `parent='cleared_commercial'` + `source=NULL` → **`cleared_commercial`**)*.<br>• **If `p_config` is `NULL` (orphan source):** `COALESCE(p_source.license_status, 'unreviewed')`. |
| **`effective_terms_verified_at`** | • **If `p_config` exists:** if `p_config.last_terms_verified_at IS NULL` → **`NULL`** *(parent terms unverified = fail closed!)*. If source overrides any license/permission field, `p_source.terms_verified_at` must also be non-null; effective date = `LEAST(p_config.last_terms_verified_at, COALESCE(p_source.terms_verified_at, p_config.last_terms_verified_at))` *(oldest applicable date drives aging alerts!)*.<br>• **If `p_config` is `NULL`:** `p_source.terms_verified_at`. |
| **`effective_commercial_ok`** | **`true` ONLY IF ALL 5 hold:**<br>1. `effective_is_paid = false`<br>2. **If `p_config` exists:** `p_config.commercial_ok = true` **AND** `p_source.commercial_ok IS NOT FALSE` *(so `parent=false, source=true` → **`false`**; `parent=true, source=false` → **`false`**; `parent=true, source=NULL` → allowed if checks 1, 3, 4, 5 pass!)*<br>3. **If `p_config` is `NULL`:** `p_source.commercial_ok = true`<br>4. `effective_license_status IN ('cleared_commercial', 'cleared_with_attribution')`<br>5. `effective_terms_verified_at IS NOT NULL`<br>**Otherwise → `false` (strictly blocked from published evidence!).** |
| **`effective_attribution_required`** | `COALESCE(p_config.attribution_required, true) OR COALESCE(p_source.attribution_required, false)` when `p_config` exists *(note: if parent is `true` and source is `false`, result is **`true`** — cannot strip parent attribution!)*; if `p_config` is `NULL`, `COALESCE(p_source.attribution_required, true)`. |
| **`effective_attribution_text`** | Concatenate non-empty `p_config.attribution_text` and `p_source.attribution_text` (deduped) so parent attribution clauses are never erased. If `effective_attribution_required = true` and both are empty, auto-warn and require default citation (`publisher + title + url`). |
| **`effective_storage_permission`** | **Most restrictive** of `COALESCE(p_config.content_storage_permission, 'link_only')` and `COALESCE(p_source.content_storage_permission, ...)` *(if source is `NULL`, inherit parent; if parent is `NULL`, default **`'link_only'`**)*. Example: `parent='short_excerpt'` + `source='full_text_allowed'` → **`short_excerpt`**; `parent='link_only'` + `source='short_excerpt'` → **`link_only`**. Non-null `excerpt` is **rejected** when effective permission ∈ `{'prohibited', 'link_only'}`. |

**Conflict Truth Table (Mandatory Unit & SQL Test Cases):**

| # | `parent.is_paid` | `parent.commercial_ok` | `parent.license_status` | `parent.terms_date` | `source.is_paid` | `source.commercial_ok` | `source.license_status` | `source.terms_date` | Expected `effective_commercial_ok` | Expected `effective_license_status` |
| :-: | :-: | :-: | :--- | :-: | :-: | :-: | :--- | :-: | :-: | :--- |
| 1 | `false` | **`false`** | `cleared_commercial` | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(deny wins!)* | `cleared_commercial` |
| 2 | `false` | `true` | **`paid_excluded`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(deny wins!)* | `paid_excluded` |
| 3 | **`true`** | `true` | `cleared_commercial` | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(paid blocks!)* | `cleared_commercial` |
| 4 | `false` | `true` | **`unreviewed`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(unreviewed blocks!)* | `unreviewed` |
| 5 | `false` | `true` | **`unclear_excluded`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(unclear blocks!)* | `unclear_excluded` |
| 6 | `false` | `true` | **`restricted_no_auto`** | set | `false` | **`true`** | `cleared_commercial` | set | **`false`** *(restricted blocks!)* | `restricted_no_auto` |
| 7 | `false` | `true` | `cleared_commercial` | **`NULL`** | `false` | `true` | `cleared_commercial` | set | **`false`** *(parent undated!)* | `cleared_commercial` |
| 8 | `false` | `true` | `cleared_commercial` | set | `false` | **`false`** | `cleared_commercial` | set | **`false`** *(source denies!)* | `cleared_commercial` |
| 9 | `false` | `true` | `cleared_commercial` | set | **`true`** | `true` | `cleared_commercial` | set | **`false`** *(source paid!)* | `cleared_commercial` |
| 10 | `false` | `true` | `cleared_with_attribution` | set | `false` | `NULL` | `NULL` | `NULL` | **`true`** *(valid inherit)* | `cleared_with_attribution` |
| 11 | `false` | `true` | `cleared_commercial` | set | `false` | `true` | **`unclear_excluded`** | set | **`false`** *(source restricts!)* | `unclear_excluded` |
| 12 | `NULL` | `NULL` | `NULL` *(orphan)* | `NULL` | `false` | `true` | `cleared_commercial` | **`NULL`** | **`false`** *(missing date!)* | `cleared_commercial` |
| 13 | `NULL` | `NULL` | `NULL` *(orphan)* | `NULL` | `false` | `NULL` | `NULL` | `NULL` | **`false`** *(default deny!)* | `unreviewed` |
| 14 | `NULL` | `NULL` | `NULL` *(orphan)* | `NULL` | `false` | `true` | `cleared_with_attribution` | set | **`true`** *(explicitly cleared)* | `cleared_with_attribution` |

**`data_source_configs` Zero-Cost & Legal Enablement Gate (CHECK Constraint):**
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

**Re-Review Workflow for Existing / Draft Sources Before Publication:**
1. Reviewer opens the official license / ToS URL (`license_url` / `tos_url`) and verifies commercial reuse, attribution, storage, and zero-cost access (`access_conditions` + `collection_method`).
2. Reviewer logs `terms_verified_at` and sets explicit `license_status` (`cleared_commercial`, `cleared_with_attribution`, `restricted_no_auto`, `unclear_excluded`, or `paid_excluded`).
3. If parent config is unreviewed or prohibits commercial use, **no source under it may be published** until the parent config itself is formally reviewed & cleared (or the source is properly reassigned to a cleared config such as `curated_research` with its own explicit review).
4. Any effective `terms_verified_at` older than **12 months** triggers an Admin `terms_review_aging` warning.

---

### 4.2 Reliability Scale, Source-Tier Criteria & Provisional Signal-Scope Matrix *(Correction 5 & A)*

#### A. Source-Tier Criteria, Allowed Reliability Ranges & Audit Process

| Tier | Classification | Allowed `reliability_score` Range | Default Midpoint | Concrete Examples | Minimum Evidence Requirement | Responsible Reviewer | Audit Cadence |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **Tier 1** | **Primary Official / Authoritative** | **`85 – 95`** | **`90`** | Official government portals, statutes, regulators (GOV.UK/HMRC, ZATCA, EC, CMS, MeitY, GİB, ETA), official vendor pricing pages (for *their own* prices) | Direct link to issuing body's official page/PDF; publication or in-force date checked | Founder / Lead Curator | Every 12 mo *(6 mo for live pricing)* |
| **Tier 2** | **Multilateral, Academic & Professional Body** | **`75 – 89`** | **`82`** | World Bank Open Data, OECD, FAO, IEA, peer-reviewed papers (OpenAlex), chartered accounting/trade associations | Named institution, methodology or citation trail visible, license/CC terms recorded | Founder / Lead Curator | Every 12–18 mo |
| **Tier 3** | **Reputable Secondary / Industry / Trade Press** | **`55 – 74`** | **`65`** | Industry reports (public summaries), established financial/trade press citing named primary sources, B2B market guides | Named author/publisher + clear distinction of what comes from a primary source (`origin_group_key` set!) | Curator | Every 12 mo |
| **Tier 4** | **Community, Directory & Marketplace Observation** | **`25 – 54`** | **`40`** | Public product catalogues, marketplace listings, B2B directories, public forum pain notes *(only where ToS permits)* | Explicitly scoped as `pain_signal`, `competition_proxy`, or `pricing_benchmark` — **never** `verified_fact` for macro demand | Curator | Every 6–9 mo |

**Assignment & Audit Rules:**
- **DB Checks:** `source_tier BETWEEN 1 AND 4` AND `reliability_score BETWEEN 0 AND 100`.
- **Mandatory Band Consistency & Rationale:** Default value = tier midpoint. Any score **outside** its tier's allowed band is **rejected** unless the curator changes `source_tier` appropriately. Any deviation from tier default by **`> 5` points** requires a non-empty **`reliability_rationale`** (`length >= 15`) logged in `evidence_source_versions` and `admin_audit_logs`.
- **Null / Missing Methodology Guard:** Published opportunities cannot contain active material sources with `source_tier IS NULL` or `reliability_score IS NULL` — blocked at publish gate.
- **No Unreviewed Elevation:** Automated tools/future scripts cannot assign `Tier 1` or raise `reliability_score` above the tier default without human confirmation.

#### B. Signal-Scope Relevance Matrix — **PROVISIONAL METHODOLOGY v1**

> [!NOTE]
> **Explicit Calibration Disclosure (`calibration_status = 'provisional_uncalibrated'`):**
> The `6 × 7` relevance weights below are **provisional expert-judgment defaults**, **NOT** empirically calibrated or objectively established facts. They are stored in versioned configuration (`signal_scope_weights_v1`), tagged with `calibration_status = 'provisional_uncalibrated'`, surfaced on `/methodology`, and recorded on every evaluation via `methodology_version`. Future empirical calibration will publish `signal_scope_weights_v2` without mutating historical snapshots.

| `signal_scope` (What the source measures) | `demand` | `competition` | `profit_potential` | `startup_cost` | `difficulty` | `market_trend` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`mandate_or_spend`** *(laws, deadlines, tenders, verified spend)* | 100 | 30 | 70 | 40 | 65 | 90 |
| **`pricing_benchmark`** *(public pricing, fee schedules, rate cards)* | 80 | 85 | 95 | 95 | 40 | 55 |
| **`competition_proxy`** *(incumbent listings, vendor counts)* | 35 | 95 | 55 | 35 | 55 | 45 |
| **`pain_signal`** *(documented customer/B2B complaints, bottlenecks)* | 75 | 50 | 50 | 20 | 55 | 60 |
| **`execution_or_regulatory_spec`** *(licensing rules, API specs, import rules)* | 30 | 40 | 45 | 85 | 100 | 40 |
| **`market_size_only`** *(macro pop., GDP, sector stats — no WTP proof)* | 35 | 25 | 40 | 15 | 15 | 60 |
| **`interest_only`** *(Google Trends curiosity, paper counts, buzz)* | 25 | 15 | 10 | 5 | 10 | 55 |

*Usage rule:* Weak-fit context belongs under `is_material = false` (`stance = 'contextual'`). If marked `is_material = true`, its low provisional score **honestly pulls down** `S` — **never** hidden by best-fit selection.

---

### 4.3 HTTP Reachability vs. Factual Verification *(Correction 4 & F)*

Two strictly separate columns replace the conflated `verification_status` (legacy column retained read-only temporarily during migration transition):

| Column | Allowed Values | Non-Negotiable Rule |
| :--- | :--- | :--- |
| **`reachability_status`** | `unchecked`, `reachable_2xx`, `redirected_2xx`, `restricted_or_blocked` *(401/403/WAF/CAPTCHA)*, `rate_limited` *(429)*, `temporary_error` *(5xx/timeout/DNS)*, `not_found_404_410`, `confirmed_broken` *(confirmed dead after retry + human check)*, `invalid_url` | **HTTP 403, 429, 5xx, timeout, WAF, or restricted access NEVER auto-sets `confirmed_broken` and NEVER sets `claim_refuted`.** Sets `needs_manual_check = true`. |
| **`factual_verification_status`** | `unverified`, `partially_verified`, `claim_verified`, `claim_refuted`, `needs_reverification` | **HTTP 200 (or 3xx→2xx) NEVER auto-sets `claim_verified`.** Only an independent human review sets `claim_verified` or `claim_refuted`. |

*Supporting columns:* `http_status SMALLINT`, `last_checked_at TIMESTAMPTZ`, `last_verified_at TIMESTAMPTZ`, `verified_by UUID`, `needs_manual_check BOOLEAN NOT NULL DEFAULT false`, `reachability_fail_count SMALLINT NOT NULL DEFAULT 0`, `manual_access_confirmed BOOLEAN NOT NULL DEFAULT false`, `manual_access_note TEXT`.

**5-Step Independent Human Verification Workflow:**
1. Open the source directly in a standard browser (or official public PDF/dataset download) — **never** bypass CAPTCHAs or paywalls.
2. Confirm the resource matches the recorded title, publisher, URL, and publication date (`date_disclosure`).
3. Verify the exact cited claim (`supports_claim`) against the text/table inside the source (record short excerpt **only** if `effective_storage_permission` allows!).
4. Record `factual_verification_status` (`claim_verified` / `partially_verified` / `claim_refuted`), `last_verified_at`, `verified_by`, and — if automated checks returned `403`/`429`/WAF but browser access worked — set `manual_access_confirmed = true` with `manual_access_note`.
5. Check whether any other active source contradicts this claim; if so, record `conflict_status` & `stance = 'contradicting'` explicitly.

---

### 4.4 Approved Market Taxonomy Validation *(Correction B)*
- Extend `public.countries` (preserving FK `opportunity_countries.country_code`):
  - `market_scope_type TEXT NOT NULL DEFAULT 'country' CHECK (market_scope_type IN ('global', 'region', 'country'))`
  - `is_active BOOLEAN NOT NULL DEFAULT true`
  - Backfill: `GLB → 'global'`, `MENA` & `EU → 'region'`, 11 ISO-2 codes (`US`, `GB`, `DZ`, `MA`, `TN`, `EG`, `SA`, `AE`, `TR`, `IN`, `CN`) → `'country'`.
- Trigger helper `public.is_valid_market_coverage(p_codes TEXT[])` rejects blanks, duplicates, and unknown/inactive codes — explicitly accepting `GLB`, `MENA`, `EU`, and all 11 approved countries.

---

### 4.5 Safe URL Normalization *(Correction D)*
- Store **`url` verbatim** as submitted (never overwritten!). Store the dedupe key separately in **`normalized_url`**.
- **DO:** Trim whitespace; lowercase scheme & host; remove default ports (`:80`, `:443`); strip **exact known tracking params only** (`utm_*`, `fbclid`, `gclid`, `dclid`, `msclkid`, `mc_cid`, `mc_eid`, `igshid`, `ref_src`) while sorting remaining query params; strip plain `#section` fragments (preserving `#/` and `#!` hash routes); uppercase hex digits in percent-escapes.
- **DO NOT:** Blindly strip trailing `/` on non-root paths; strip semantic query params (`?id=`, `?page=`, `?lang=`, `?indicator=`, `?v=`, `?tab=`); lowercase path segments.
- **Fallback:** On parse error, set `normalized_url = trim(url)` and `normalization_status = 'preserved_exact'` (flagged for manual review).

---

### 4.6 Evidence Independence & Syndication *(Correction G)*
- **`origin_group_key TEXT`** identifies the canonical underlying release/study/statement (e.g., `dz-pm-payments-2026-11`).
- **`source_relationship`:** `'original_primary' | 'independent_secondary' | 'republication_syndication' | 'citing_same_origin' | 'derived_summary'`.
- Collapse sources sharing a non-null `origin_group_key` into **1 canonical representative** (`original_primary` > `independent_secondary` > highest `reliability_score` > newest `last_verified_at`). Syndications remain visible in the audit trail with `"Repeats origin: ..."` badges — never inflating `independent_supporting_origins` and never unfairly diluting the original primary source's reliability score.
- If `origin_group_key` is `NULL`, fall back to normalized `publisher_domain` **only** when `source_relationship IN ('original_primary', 'independent_secondary')`.

---

### 4.7 Pre-Migration Audit, Backfill & Rollback Safety *(Correction 6 & C)*

> [!WARNING]
> **Live Database State Is UNVERIFIED.**
> No Supabase project has been connected or inspected during this planning cycle. Do **not** assume any live database contains zero opportunities or evidence.
> - **Fresh empty development database:** Expected to contain `0` rows in `opportunities` and `evidence_sources` after baseline migrations + taxonomy-only seed.
> - **Any pre-existing / staging / production database:** Row counts, URL validity, collisions, legacy `'broken'` tags, and licensing states are **unknown** until Step 0 below executes against it.

1. **Step 0 — Read-Only Pre-Migration Audit SQL (Save Output First):** Inspect total rows, invalid URLs, duplicate `(opportunity_id, safe_normalize_url(url))` collisions, null `published_date`, legacy `verification_status = 'broken'`, null `license_note`, and `data_source_configs` rows with `commercial_ok = true` + null `last_terms_verified_at`.
2. **Step 1 — Expand (Nullable/Safe Defaults Only):** Add all new columns nullable or with non-failing defaults (`is_active = true`, `is_paid = false`, `reachability_status = 'unchecked'`, `factual_verification_status = 'unverified'`, `date_disclosure = 'missing_undated'`). No `NOT NULL` or `UNIQUE` yet.
3. **Step 2 — Deterministic Backfill (Zero Silent Deletion):**
   - Preserve `url` verbatim; populate `normalized_url` + `normalization_status`.
   - `date_disclosure`: `'known_exact'` if `published_date IS NOT NULL`, else `'missing_undated'`.
   - Legacy `verification_status`: `'verified' → factual='claim_verified'`, `'partial' → 'partially_verified'`, `'unverified' → 'unverified'`, **`'broken' → reachability='temporary_error', factual='needs_reverification', needs_manual_check=true`** *(never auto-confirm broken without verifying it wasn't a temporary `403`/`429`!)*.
   - **URL Collisions (NEVER delete):** Keep best-verified/newest row active; mark colliding duplicate(s) `is_active = false`, `retired_reason = 'pre_migration_url_collision_review_required'`, snapshot in `evidence_source_versions`, and log to `admin_audit_logs`.
   - **Invalid URLs (NEVER delete):** Set `reachability_status = 'invalid_url'`, `needs_manual_check = true`, blocks publish until fixed or soft-retired.
   - **Parent Configs:** Reset `commercial_ok = false`, `license_status = 'unreviewed'`, `is_enabled = false` for unreviewed configs; mark legacy paid entries (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) `is_paid = true`, `is_enabled = false`, `license_status = 'paid_excluded'`.
4. **Step 3 — Contract / Enforce:** Assert zero `NULL` `normalized_url` or active collisions → `SET NOT NULL` → create partial unique index `UNIQUE (opportunity_id, normalized_url) WHERE is_active = true` → enable zero-cost/legal CHECK + publish/sample triggers.
5. **Rollback:** Single-transaction migrations (`BEGIN; ... COMMIT;`), pre-migration `pg_dump`/snapshot on any non-empty DB, zero dropped legacy columns (`url`, `verification_status`, `license_note`).

---

## 5. Redesigned Zero-Safe Confidence Engine *(Correction 2 & H)*

### 5.1 Strictly Separate Metrics
- **Evidence Confidence** (`0–100` + `high | medium | low | none`, plus explicit `evidence_state`)
- **DNA Completeness** (`scored_dimensions_count / 6`: `6/6 Complete`, `5/6 Preliminary`, `4/6 Preliminary`, `<=3/6 Needs more evidence`)
- **Never blended.** Missing dimensions (`null`) are **never** converted into `0` or `50`.

### 5.2 Explicit Zero-Support & Evidence-State Taxonomy (No Divide-by-Zero Ever!)

| `evidence_state` | Condition (Active, Material, Legally Cleared, Not `confirmed_broken`) | `R`, `S`, `F` | `I` | `dim_conf_score` | `dim_conf_level` | Publish Gate |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`insufficient_evidence`** | Dimension score is `null` (`data_status = 'insufficient_data'`) | `NULL` | `NULL` | **`NULL`** | `'none'` | Counts as missing dim |
| **`no_supporting_evidence`** | Dimension scored, **0** active material supporting sources (and no contradicting/refuted sources) | `NULL` | `NULL` | **`NULL`** | `'none'` | Warn (`"Scored without material evidence"`) |
| **`claim_refuted`** | **0** supporting origins **and** `>= 1` `claim_refuted` material source | `NULL` | **`0`** | **`NULL`** | `'none'` | **HARD BLOCK** (`has_refuted_material_claim = true`) |
| **`contradicted_no_support`** | **0** supporting origins **and** `>= 1` contradicting material source | `NULL` | **`0`** | **`NULL`** | `'none'` | **HARD BLOCK** (`has_unresolved_material_conflict = true`) |
| **`unresolved_contradiction`** | **`>= 1`** supporting origin **and** `>= 1` unresolved contradicting/refuted material source | Computed across supporting origins | Counts supporting origins | `min(49, max(0, raw - 30))` | `'low'` | **HARD BLOCK** (`has_unresolved_material_conflict = true`) |
| **`supported`** | **`>= 1`** supporting origin, no unresolved material conflict | Computed across ALL supporting origins | Counts independent verified/partial supporting origins | `raw` (−10 if `minor_variance`), capped per §5.4 | `high/medium/low` | Allowed (if other gates pass) |

*(Notice: **`R`, `S`, `F` are NEVER computed by dividing by `0`.** Whenever `count(supporting_origins) == 0`, `R/S/F` and `dim_conf_score` are strictly **`NULL`** — never fabricated as `0` or `50`!)*

### 5.3 Profile-Based Freshness Decay (`F`, `0–100`)

Measured strictly from `published_date` *(checking a link today does NOT make old data fresh!)*:

| `freshness_profile` | Fresh (`100`) | Current (`75`) | Aging (`40`) | Stale (`15`) | Undated (`missing_undated`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`statute_or_mandate`** | `<= 12 mo` | `12–24 mo` | `24–36 mo` | `> 36 mo` | **`25`** *(disclosed)* |
| **`official_pricing`** | `<= 6 mo` | `6–12 mo` | `12–18 mo` | `> 18 mo` | **`20`** *(disclosed)* |
| **`macro_economic`** | `<= 18 mo` | `18–30 mo` | `30–48 mo` | `> 48 mo` | **`25`** *(disclosed)* |
| **`competition_landscape`** | `<= 9 mo` | `9–15 mo` | `15–24 mo` | `> 24 mo` | **`20`** *(disclosed)* |
| **`consumer_pain_trend`** | `<= 12 mo` | `12–18 mo` | `18–24 mo` | `> 24 mo` | **`20`** *(disclosed)* |
| **`academic_research`** | `<= 24 mo` | `24–48 mo` | `48–72 mo` | `> 72 mo` | **`25`** *(disclosed)* |

*`date_disclosure`:* `'known_exact' | 'known_month' | 'known_year' | 'missing_undated' | 'ongoing_living_doc'`. `'known_year'` uses Jan 1 conservatively (`"Year only"`). `'ongoing_living_doc'` uses `75` if `last_verified_at <= 6 mo`, else `40` (`"Living doc — no fixed pub. date"`).

### 5.4 Formula & Caps (When `count(supporting_origins) >= 1`)
- **`R` (`25%`):** Mean effective reliability across **all** supporting canonical origin groups (`claim_verified`: `1.0 × score`, `partially_verified`: `0.6 × score`, `unverified`: `min(20, 0.25 × score)`).
- **`S` (`25%`):** Mean provisional `6×7` Signal-Scope relevance score across **all** supporting canonical origin groups.
- **`F` (`20%`):** Mean profile-based freshness score across **all** supporting canonical origin groups.
- **`I` (`30%`):** Independent supporting canonical origin count (`original_primary` / `independent_secondary` with `claim_verified` or `partially_verified`): `0 → 0`, `1 → 35`, `2 → 70`, `3+ → 100`.
- `raw_dim_conf = round(0.25 * R + 0.25 * S + 0.20 * F + 0.30 * I)`
- **Penalties & Caps:** `minor_variance` (`−10`); `unresolved_contradiction` (`−30`, cap `<= 49` `'low'`); `0` verified supporting origins (cap `<= 49` `'low'`); `<= 1` independent supporting origin (cap `<= 69` `'medium'`); **all** material supporting sources `missing_undated` (cap `<= 59` `'medium'`); `data_status = 'qualitative_estimate'` (cap `<= 69` `'medium'`).
- **Evaluation Level:** If `scored_dimensions_count < 4` → `overall_dna_score = NULL`, `overall_confidence_score = NULL`, `overall_confidence = 'none'`. Otherwise `overall_confidence_score = round(mean(non-null dim_conf_score))` (or `NULL` if zero dims have non-null confidence), **disclosing `confidence_coverage` (`X/Y scored dims backed`)**. If any dim has `has_refuted_material_claim` → cap `overall_confidence` label at **`low`**; else if any dim has `has_unresolved_material_conflict` → cap at **`medium`** (and block publishing!). Admin override = **downgrade-only** with mandatory `override_reason`.
- **Labels:** `75–100` = `high` · `50–74` = `medium` · `1–49` = `low` · `null` = `none`.

### 5.5 Ten Worked Examples (Exact Arithmetic, Including Zero-Support Cases)

| # | Scenario | Inputs | Step-by-Step Math (`R / S / F / I`) | Result & Disclosures |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Strong Official Evidence** | GOV.UK Tier 1 (`R=90, S=100, F=100`) + ICAEW Tier 2 (`R=85, S=90, F=100`), both `claim_verified`, distinct origins | `R=87.5, S=95, F=100, I=70`<br>`21.875+23.75+20+21 = 86.625` | **`87/100` (`high`)** · `supported` · 2 independent origins |
| **2** | **One-Source Evidence** | Single GOV.UK Tier 1 (`R=90, S=100, F=100`), `claim_verified` | `R=90, S=100, F=100, I=35`<br>`raw=78` → **cap `69`** (1 origin) | **`69/100` (`medium`)** · `"Single independent origin"` |
| **3** | **Syndicated Echo (4 sites, 1 origin)** | 1 primary (`R=65, S=80, F=100`) + 3 `republication_syndication` sharing `origin_group_key` | Collapsed to 1 origin!<br>`R=65, S=80, F=100, I=35` → `66.75` | **`67/100` (`medium`)** · `"1 origin (3 syndications collapsed)"` |
| **4** | **Missing Publication Dates** | 2 independent sources (`R=80/70, S=85/75`), both `missing_undated` (`F=25`) | `R=75, S=80, F=25, I=70` → `64.75` → **cap `59`** | **`59/100` (`medium`)** · `"All material dates missing (2/2)"` |
| **5** | **Contradictory Sources (With Support)** | Supporting (`R=65, S=100, F=100`, 1 origin) + unresolved contradicting origin | `raw=71.75 → 72 - 30 = 42` (`<=49`) | **`42/100` (`low`)** · `unresolved_contradiction` · **PUBLISH BLOCKED** |
| **6** | **Preliminary 5/6 Opportunity** | 5 backed dims (`67, 52, 60, 55, 78`); `competition = null` | `(67+52+60+55+78)/5 = 62.4` *(no `0`/`50`, no blending!)* | **Conf: `62/100` (`medium`)** · **Completeness: `5/6`** *(NOT eligible for 5/6 Sample exception — conf < `high`!)* |
| **7** | **Insufficient Data (3/6 Scored)** | 3 scored (`62, 58, 70`), 3 missing | `3 < 4` → refuse overall DNA & overall confidence | **DNA: `null`** · **Conf: `null` (`none`)** · **Completeness: `3/6`** · **BLOCKED** |
| **8** | **Contradicted, Zero Support** | 0 supporting origins; 2 contradicting origins | `R=NULL, S=NULL, F=NULL, I=0` *(NO ÷0, NO fake `0` avg!)* | **`NULL` (`none`)** · `contradicted_no_support` · **HARD BLOCK** |
| **9** | **Refuted Material Claim** | 0 supporting origins; 1 `claim_refuted` material source | `R=NULL, S=NULL, F=NULL, I=0` *(NO ÷0!)* | **`NULL` (`none`)** · `claim_refuted` · **HARD BLOCK** |
| **10** | **Scored Dim, Zero Material Sources** | Dimension scored qualitatively, 0 active material links | `R=NULL, S=NULL, F=NULL, I=NULL` | **`NULL` (`none`)** · `no_supporting_evidence` · Admin warning, excluded from mean |

---

## 6. DNA Ranking Rule (Option A Modified)

```sql
ORDER BY
  match_score DESC,
  is_public_sample DESC,
  overall_dna_score DESC NULLS LAST,
  scored_dimensions_count DESC,     -- Strict secondary tie-breaker ONLY (0-pt band)
  overall_confidence_score DESC NULLS LAST,
  evaluated_at DESC NULLS LAST
```
Raw unweighted DNA mean unchanged; completeness displayed prominently (`Complete 6/6`, `Preliminary 5/6`); materially weaker scores can never outrank stronger ones; unscored rows (`NULL`) always sort last (replaces `finder.ts:186` `50` fallback).

---

## 7. Ordinary Publish Gate vs. Public Sample Slot Gate *(Correction 3 & 4)*

### 7.1 Side-by-Side Eligibility Matrix

| Criterion | Ordinary `published` Opportunity | Public Sample Slots `1` & `2` *(Stricter)* |
| :--- | :---: | :---: |
| Target markets in `opportunity_countries` | `>= 1` approved market (Block) | `>= 1` approved market (Block) |
| Current DNA evaluation (`is_current = true`) | Required (Block) | Required (Block) |
| DNA Completeness | **`>= 4/6`** (Block) | **`6/6` PREFERRED STANDARD** (`5/6` only via §7.2 exception — **never default!**) |
| Legally cleared active evidence (`effective_commercial_ok = true`, `storage <> 'prohibited'`) | `>= 1` verified supporting source (Block) | **`>= 2` independent verified supporting origins** (Block) |
| Unclear / restricted / paid / unreviewed effective license | **Blocks source & publish if active** | **Hard Block** |
| Source missing `source_tier` or `reliability_score` | **Hard Block** (if active & material) | **Hard Block** |
| `claim_refuted` or material `unresolved_conflict` | **Hard Block** | **Hard Block** |
| Confirmed broken **primary** (`source_tier = 1`) **material** source (`reachability_status = 'confirmed_broken'`) | **Hard Block** | **Hard Block** |
| **Temporary HTTP error (`403`/`429`/`5xx`/timeout/WAF)** | **Does NOT block** *if* human set `claim_verified` (flags `needs_manual_check = true`). Unverified sources remain blocked because they are **unverified**, not because of HTTP `403`/`429`! | **Initial slot assignment:** requires every material primary source to be **either** `reachable_2xx`/`redirected_2xx` **OR** `manual_access_confirmed = true` with `manual_access_note`. Never marks `403`/`429` as broken or false! |
| Irrelevant / superseded broken source | Soft-retire (`is_active = false`) → **does not block** | Same (must be retired first) |
| All material sources `missing_undated` | Warn (cap `medium`) | **Hard Block** *(samples must showcase dated evidence)* |
| `overall_confidence` | Any except `none` *(and no refuted/conflict)* | **`>= medium`** for `6/6` · **`high` (`>= 75`)** required for `5/6` exception |
| `minor_variance` notes | Allowed with badge | Allowed only with explicit `review_note` |
| Unpublishing / archiving | Auto-clears sample slot atomically | Same (triggers `get_public_sample_health()` unhealthy alert) |

### 7.2 Strict `5/6` Public Sample Slot Exception (ALL 6 Mandatory)
A `5/6` opportunity may occupy Slot 1 or Slot 2 **only** when **all 6 conditions** are verified in DB trigger + Admin RPC (`admin_assign_sample_slot`):
- **(a)** Missing dimension is **not materially necessary** for evaluating that opportunity.
- **(b)** **`overall_confidence = 'high'`** (`>= 75/100`) across the 5 scored dimensions.
- **(c)** **`>= 2` independent verified supporting origins** back the material claims.
- **(d)** **Zero unresolved material conflicts** and **zero refuted material claims**.
- **(e)** Missing dimension is **prominently disclosed** in public UI (`"5/6 — Exception: [dimension] unavailable"`).
- **(f)** Founder/admin reviewer records mandatory justification (`sample_exception_approved = true`, `sample_exception_missing_dim`, `sample_exception_reason` `length >= 30`, `sample_exception_approved_by`, `sample_exception_approved_at`) logged immutably in `admin_audit_logs`.

*(DB check: `5/6` in Sample Slot without all 6 fields → `RAISE EXCEPTION`.)*

---

## 8. Complete Audit Finding → Fix Traceability Matrix

| Audit Ref | Severity | Finding | Fix ID | Phase |
| :--- | :---: | :--- | :---: | :---: |
| **§1.1** | Important | No DB sync check on `overall_dna_score` / `scored_dimensions_count` | **FIX-01** | **R2** |
| **§1.2** | Important | 5/6 vs 6/6 ranking bias | **FIX-02** (Option A modified) | **R2 / R3** |
| **§1.3** | Optional | Missing axes plot at `0` on `DnaHexagonChart` | **FIX-03** | **R3** |
| **§1.4** | Info | `finder.ts:186` `50` fallback for null DNA | **FIX-04** | **R3** |
| **§2.1** | **Critical** | Hardcoded `overallConfidence: "medium"` (`opportunity-editor.tsx:96-100`) | **FIX-05** (Section 5 engine) | **R2** |
| **§2.2** | **Critical** | Weak/outdated/conflicting/duplicated/zero-support ignored | **FIX-06** (10-example engine) | **R2** |
| **§3.1** | **Critical** | Missing unique normalized URL dedupe | **FIX-07** | **R1** |
| **§3.2** | **Critical** | Missing split reachability vs. factual verification & `last_verified_at` | **FIX-08** | **R1** |
| **§3.3** | **Critical** | Missing `source_tier` / `reliability_score` / rationale methodology | **FIX-09** | **R1** |
| **§3.4** | **Critical** | Missing `market_coverage` taxonomy check (`GLB`/`EU`/`MENA`/countries) | **FIX-10** | **R1** |
| **§3.5** | **Critical** | Missing `signal_scope` (provisional v1) & `evidence_classification` | **FIX-11** | **R1** |
| **§3.6** | **Critical** | Missing contradiction tracking (`stance`, `is_material`, `conflict_status`) | **FIX-12** | **R1** |
| **§3.7** | **Critical** | Missing `evidence_source_versions` & soft-retire | **FIX-13** | **R1** |
| **§3.8** | Important | Missing Admin UI for claim links/edit/licensing/notes; `z.string()` | **FIX-14** | **R3** |
| **§4.1** | **Critical** | `commercial_ok DEFAULT true` unsafe | **FIX-15** | **R1** |
| **§4.2** | **Critical** | Missing deny-always-wins effective licensing, access, collection, terms dates | **FIX-16** | **R1** |
| **§5.1** | Pre-Scale | 5-stage discovery pipeline & `pg_trgm` | **FIX-17** (**Deferred `R4`**) | **Deferred** |
| **§5.2** | **Critical** | Missing server + DB publish & Sample Slot gates | **FIX-18** (Section 7) | **R2** |
| **§5.3** | Optional | `'in_review'` workflow status | **FIX-19** (**Deferred `R4`**) | **Deferred** |
| **§6.1** | **Critical** | Non-atomic Admin multi-step writes | **FIX-20** (4 atomic RPCs) | **R2** |
| **§6.2** | Important | `get_public_sample_health()` leaks slugs / breaks anon `/api/health` | **FIX-21** | **R2** |
| **§6.3** | Important | `recordAdminAudit` swallows errors | **FIX-22** | **R2** |
| **§6.4** | Important | Triggers missing `SET search_path = public`; `DELETE` missing UUID Zod | **FIX-23** | **R1** |
| **§6.5** | **Critical** | Unpaginated discovery RPC & Admin list | **FIX-24** | **R3** |
| **§6.6** | **Critical** | Live Supabase RLS unexecuted; missing negative tests | **FIX-25** | **R5** |
| **§7.1** | Info | 16 draft dossiers untouched; Sample Slots inactive | **PRESERVE** | **Locked** |
| **POLICY** | **Critical** | Paid adapter placeholders (`gemini_grounding`, `tavily_search`, `commercial_seo_placeholder`) | **ZERO-01** (`paid_excluded`) | **R1 / R3** |
| **POLICY** | Pre-Scale | `\$0` CSV bulk import | **ZERO-02** (**Deferred `R4`**) | **Deferred** |
| **POLICY** | Important | `COMMERCIAL_PLANS` `"custom AI evaluations"` copy | **ZERO-03** (Option A + locked caps) | **R3** |

---

## 9. Migration Order & Dependencies (`R1–R3` Only; `R4` Deferred)

```mermaid
flowchart TD
    E1["Existing: 20261231180000_initial_schema.sql"] --> E2["Existing: 20261231180100_rls_policies.sql"]
    E2 --> E3["Existing: 20261231180200_hardening_and_sample_health.sql"]
    E3 --> PRE["Step 0: Read-Only Pre-Migration Audit SQL (Live DB State Unverified)"]
    PRE --> M1["M1: Zero-Cost, Deny-Wins Licensing, Safe URLs, Market Taxonomy, Tiers, Split Verification & Versioning"]
    M1 --> M2["M2: Zero-Safe Confidence, Completeness, DNA Sync & Nuanced Publish/Sample Gates (6/6 + 5/6 Exc.)"]
    M2 --> M3["M3: Atomic Admin RPCs & Redacted Health Status"]
    M3 --> M4["M4: SQL-Side Filtering, Option A Modified Ranking & Paginated RPCs"]
    M4 --> T["R5: Expanded rls_security.sql (Local Ready + Optional Free Supabase Dev)"]
    M4 -.->|"Deferred until justified"| M5["Deferred R4: 5-Stage Pipeline, pg_trgm & CSV Import"]
```

- **M1 (`*_zero_cost_deny_wins_licensing_and_evidence.sql`):** `countries.market_scope_type` + `is_active` + `is_valid_market_coverage()`, `safe_normalize_url()`, `data_source_configs` (`commercial_ok DEFAULT false`, `license_status DEFAULT 'unreviewed'`, `data_source_zero_cost_and_legal_gate`, licensing/access/collection/terms columns), `evidence_sources` (all Corrections 1, 4, 5, A–G columns + `is_paid` + `manual_access_confirmed`/`note` + `reliability_rationale` + `external_observation_id` hook + partial unique active normalized URL + storage trigger), `resolve_effective_source_license()`, `evidence_source_versions` (immutable, `ON DELETE RESTRICT`), `score_evidence_links` (`stance`, `is_material`, `claim_key`), `search_path` pins.
- **M2 (`*_zero_safe_confidence_and_publish_gates.sql`):** `dna_evaluations` & `dimension_scores` (`confidence_score`, `confidence_breakdown`, `evidence_state`, `confidence_coverage`, `has_unresolved_material_conflict`, `has_refuted_material_claim`, `methodology_version`, `calibration_status`), `opportunities.sample_exception_*` columns, `recompute_evaluation_dna_totals()`, `get_opportunity_publish_blockers(opp_id, for_sample)`, `trg_opportunities_enforce_publish_and_slots`.
- **M3 (`*_atomic_admin_rpcs_and_health_split.sql`):** `admin_save_dna_evaluation`, `admin_assign_sample_slot` (incl. `5/6` exception args), `admin_update_opportunity_countries`, `admin_transition_opportunity_status`, admin-locked `get_public_sample_health()`, redacted `get_public_sample_status()`.
- **M4 (`*_paginated_discovery_and_admin_search.sql`):** `search_discovery_preview_opportunities(...)` + `admin_list_opportunities(...)` + supporting indexes.
- *(Deferred)* **M5 (`*_five_stage_zero_cost_pipeline.sql`):** Not built now; attaches cleanly to **M1** later.

---

## 10. Test & Acceptance Criteria

### 10.1 Unit Tests (`npm test` — Runs Locally Without Supabase)
- **Deny-Always-Wins Licensing Truth Table:** Assert all **14 rows** in Section 4.1 (explicitly including `parent=false, source=true → false`, `parent=paid_excluded, source=cleared → false`, `parent=unreviewed, source=cleared → false`, `parent=short_excerpt, source=full_text → short_excerpt`, `parent=attribution=true, source=false → true`).
- **Confidence Engine (All 10 Worked Examples + Edge Cases):** Exact assertions matching Section 5.5 (`87`, `69`, `67`, `59`, `42`, `62` separate from `5/6`, `null` at `3/6`, `contradicted_no_support → NULL`, `claim_refuted → NULL`, `no_supporting_evidence → NULL`, weak Tier 4 averaging drop, downgrade-only override, zero divide-by-zero).
- **Reliability & Provisional Matrix Validation:** Reject `reliability_score < 0` / `> 100`, invalid `source_tier`, out-of-band tier/score pairing, missing `reliability_rationale` on `>5`-point deviation, missing/unknown `signal_scope` key; assert `calibration_status = 'provisional_uncalibrated'` is exposed.
- **Safe URL Normalization:** Tracking params stripped, trailing slashes on non-root paths preserved, semantic query params & `#/` routes preserved, malformed URL fallback.
- **Market Taxonomy:** Accepts `GLB`, `MENA`, `EU`, 11 countries; rejects blanks, duplicates, unknown codes.
- **Reachability vs. Factual Separation:** `403`, `429`, `5xx`, timeout, WAF **never** set `confirmed_broken` or `claim_refuted`; `200` **never** sets `claim_verified`.
- **Option A Modified Ranking:** `74 (5/6)` beats `62 (6/6)`; `70 (6/6)` beats `70 (5/6)`; `NULL` sorts last.
- **Publish vs. Sample Slot Rules:** Verify ordinary (`>=4/6`, temporary `403` allowed if `claim_verified`) vs. Sample Slot (`6/6` standard; `5/6` rejected unless all 6 exception fields pass incl. `high` conf + `>=2` independent verified origins + justification `>=30` chars).
- **Pricing Copy:** Confirm locked request caps (`2/90d`, `0`, `2/mo`) and zero `"custom AI evaluations"` promises.
- **UUID Validation:** Reject malformed UUIDs on all `[id]` params & `DELETE evidenceId`.

### 10.2 API & Browser Integration Tests
- `/api/health` returns redacted booleans/count (zero slugs/titles).
- `/api/match` returns paginated results, `totalCount`, `aiApiCalled: false`, separated `overallConfidence` & `completeness`.
- `PATCH /api/admin/opportunities/[id]` & `PUT .../sample-slot` return `422` with exact blocker list when blocked; `401`/`403` for non-admins.
- `POST/PATCH/DELETE .../evidence` returns `409` on active normalized URL dupe, enforces storage permission, soft-retires into `evidence_source_versions`.
- Browser QA (`1280×800` & `390×844`): `/pricing` (Option A caps), `/analyze` (`\$0` adapters), `/admin/opportunities`, `/admin/opportunities/[id]` (confidence/state breakdown, `reliability_rationale`, `origin_group_key`, manual-access-confirmed toggle, `5/6` Sample exception form, licensing overrides, soft-retire, country notes), `DnaHexagonChart`.

### 10.3 Expanded `supabase/tests/rls_security.sql` Negative Tests (`R5`)
1. `get_public_sample_health()` returns `is_healthy = false` when Slot 2 is empty, draft, lacks 2 independent verified origins, or lacks `6/6` / valid `5/6` exception.
2. `anon` & ordinary `authenticated` blocked from `get_public_sample_health()`; `anon` succeeds on `get_public_sample_status()` with zero slugs/titles.
3. `data_source_zero_cost_and_legal_gate` rejects enabling paid, `commercial_ok = false`, `unreviewed`, `unclear_excluded`, or null-terms-date configs.
4. `resolve_effective_source_license()` SQL tests pass all 14 truth-table rows (incl. `parent=false, source=true → false`).
5. Publish/slot trigger rejects `<4/6`, `0` verified, `claim_refuted`, `contradicted_no_support`, material `unresolved_conflict`, confirmed broken primary material source, missing `source_tier`/`reliability_score`, or `effective_commercial_ok = false`.
6. **Ordinary publish SUCCEEDS** when a source is `claim_verified` with temporary `reachability_status = 'restricted_or_blocked'` (`403`) or `'rate_limited'` (`429`); **initial Sample Slot assignment** blocks that same source **until** `manual_access_confirmed = true` + note is recorded (and succeeds once confirmed).
7. **Unnecessary non-material broken source** soft-retired (`is_active = false`) does NOT block publishing or Sample Slots.
8. **`5/6` Sample Slot assignment** rejected without all 6 exception fields; succeeds when all 6 pass (`high` conf, `>=2` independent verified origins, justification `>=30` chars).
9. Unpublishing Slot 1 auto-clears `is_public_sample = false, sample_slot = NULL`.
10. `trg_score_evidence_same_opp` rejects cross-opportunity `score_evidence_links`.
11. `evidence_source_versions` & `admin_audit_logs` block `UPDATE` and `DELETE` even for `admin`.
12. Unpaid `authenticated` blocked from writes on `saved_opportunities`, `comparison_sets`, `entitlements`, `usage_counters`, `evidence_sources`, `dna_evaluations`, `opportunities`.
13. Active duplicate normalized URL rejected; non-null `excerpt` rejected under `link_only`/`prohibited`.
14. `is_valid_market_coverage` accepts `['GLB','MENA','EU','DZ']` and rejects `['ZZ']`, `['DZ','DZ']`.
15. Atomic rollback: failing `admin_save_dna_evaluation` midway preserves previous `is_current = true` evaluation untouched.
16. Paid user receives `0` `draft` rows via direct query & `search_discovery_preview_opportunities()`.
17. GoTrue `auth.users` fixture compatibility checked on hosted Supabase PostgreSQL.

---

## 11. Revised Effort Estimates (`[Assumption]`, `\$0` External Data Cost)

| Phase | Scope | Est. Effort | External Data Cost |
| :---: | :--- | :---: | :---: |
| **R1** | Pre-migration audit/backfill SQL, deny-wins licensing + truth table, reliability/tier methodology, provisional 6×7 matrix config, market taxonomy, safe URL norm, split reachability/factual verification, `evidence_source_versions`, `search_path` pins, UUID checks, clean `ADAPTER_REGISTRY` | **13–19 hrs** | **`\$0`** |
| **R2** | Zero-safe confidence engine (10 worked examples), DNA total sync, ordinary publish gate + `6/6` / `5/6`-exception Sample Slot gate, 4 atomic RPCs, redacted health split, loud `audit.ts` | **15–21 hrs** | **`\$0`** |
| **R3** | Paginated SQL search/Admin RPCs, Option A modified ranking, Admin UI upgrades (incl. `5/6` exception & manual-access confirmation), Option A `/pricing` & `COMMERCIAL_PLANS` (locked caps), `/analyze` `\$0` update, missing-axis chart polish | **16–22 hrs** | **`\$0`** |
| **R5** | Expanded 17-check `rls_security.sql` + local prep + live checklist when free dev Supabase connected | **4–6 hrs** | **`\$0`** |
| **Total (`R1–R3 + R5`)** | **MVP-First Pre-Scale Remediation** | **48–68 hrs** *(~6–8.5 days)* | **`\$0` (permanent)** |
| *Deferred `R4`* | *5-stage pipeline, `pg_trgm`, CSV importer, `/admin/pipeline`, `'in_review'`* | *+10–14 hrs (later)* | *`\$0` (permanent)* |

---

## 12. Remaining Unresolved Technical Questions

These do **not** block starting local `R1–R3 + R5` code/SQL preparation once Rev. 4 is approved, but should be noted before live deployment:

1. **Unverified Live Database State:** No Supabase project has been connected or inspected yet; Step 0 pre-migration audit SQL must run before enforcing `NOT NULL` / `UNIQUE` on any existing database.
2. **Hosted GoTrue `auth.users` Fixture Columns:** Whether `INSERT INTO auth.users (id, email)` in `rls_security.sql` needs additional default columns on the founder's hosted Supabase PostgreSQL version will be confirmed during the first live `R5` run.
3. **Provisional `6×7` Signal-Scope Weights:** Defaults in `signal_scope_weights_v1` are explicitly uncalibrated; empirical recalibration (`v2`) waits until real approved dossiers accumulate feedback.
4. **`origin_group_key` Naming Convention for Multilingual Releases:** Standardized slug format (e.g., `<country>-<issuer>-<topic>-<YYYY-MM>`) for deduplicating Arabic/French/English reports of the same announcement should be documented in the curator guide during `R3`.
5. **Future Automated Link-Check Timeouts / Retry Cadence:** Exact HTTP timeout and retry thresholds (`N` consecutive failures before flagging `not_found_404_410` for human review) belong to a later future enhancement — not needed for `R1–R3`.
6. **Optional `PainHunter_Execution_Roadmap.xlsx`:** Still absent from the workspace; confirm later if you want it reconciled or dropped.

---

## 13. Final Founder Decision Checklist

Review and reply with explicit sign-off to authorize **local** implementation only:

- [ ] **Approve Rev. 4** (`R1–R3 + R5` MVP-first; `R4` deferred; zero code/SQL changes beyond this specification).
- [ ] **Authorize local implementation only** (no Supabase connection, no live migrations, no seeding of the 16 dossiers, no Sample Slot activation, **`\$0`** paid APIs/hosting/subscriptions).
- *(Already locked — no further decision needed unless changing:)*
  - ✅ Permanent `\$0` external data/API policy
  - ✅ Deny-always-wins effective licensing
  - ✅ Zero-safe Confidence Engine separate from DNA Completeness
  - ✅ `6/6` Sample Slot standard with explicit 6-condition `5/6` exception
  - ✅ Option A modified DNA ranking (exact tie-break)
  - ✅ Option A pricing copy & caps (`Founding Pass: 2/90d`, `Starter: 0`, `Pro: 2/mo`)
  - ✅ 16 dossiers remain drafts; Sample Slots 1 & 2 remain inactive
