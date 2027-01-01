# PainHunter — Global Market Intelligence & Opportunity Discovery Addendum

> [!IMPORTANT]
> **DOCUMENTATION & ARCHITECTURE REVIEW ONLY — NO CODE OR REPOSITORY CHANGES AUTHORIZED**
> - **Status:** Strategic Addendum Proposal — **Awaiting Founder Review & Approval**
> - **Baseline Preserved:** Rev. 5 ([painhunter_pre_scale_remediation_plan_v5.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_pre_scale_remediation_plan_v5.md)) + Approved Phase 1 68-Test Baseline ([painhunter_phase1_final_test_source.md](https://github.com/rafamcf-pixel/painhunter-audit-report/blob/main/painhunter_phase1_final_test_source.md)).
> - **PainHunter Application Repository (`rafamcf-pixel/Painhunter`):** **UNTOUCHED.** Zero source files, SQL migrations, tests, configuration, sample data, dossiers, or deployments were modified.
> - **Phase 2 Status:** **NOT STARTED** and **NOT authorized** by this addendum.
> - **Permanent Policy:** Strict **`$0` external data/API budget** permanently. Zero paid APIs, paid ad-spy tools, paid product-research SaaS, or paid LLM APIs as required or planned dependencies.
> - **Dossiers & Sample Slots:** All **16 opportunity dossiers remain drafts**; **Sample Slots 1 & 2 remain inactive**.

---

## 1. Strategic Identity & Product Evolution

### 1.1 Updated Strategic Identity
**PainHunter is a Global Market Intelligence & Opportunity Discovery Platform.**

Originally framed primarily around identifying customer pain points and underserved problems, this addendum formally broadens PainHunter's discovery lens to encompass the **full commercial ecosystem** — covering products already selling, offers actively advertised, real capital and procurement flows, documented customer friction, emerging macro/regulatory trends, and structured cross-domain opportunity synthesis.

### 1.2 Why This Broadening Strengthens Commercial Value *(Without Breaking MVP Discipline)*
- **Better opportunity discovery:** Many durable businesses emerge from supply gaps, cross-market product arbitrage, regulatory transitions, procurement tenders, or validated ad-supported offers — not solely from vocal customer complaints.
- **Stronger buyer trust & willingness to pay:** Serious entrepreneurs paying for Founding Pass (`$39` / 90 days), Starter (`$19/mo`), or Pro (`$49/mo`) need a **complete 360-degree commercial briefing** showing *evidence, real market voices, analytical hypotheses, and reasons the idea could fail* — cleanly separated rather than blended into opaque AI prose.
- **Preserved commercial discipline:** Broadening intelligence domains does **not** expand PainHunter into a bloated analytics suite, live scraping engine, or paid-API reseller. Existing Rev. 5 safeguards, zero-dollar external data rules, and human-in-the-loop review remain binding.

---

## 2. The Six Intelligence Domains

All six domains feed PainHunter's discovery and dossier system across the 14 approved target markets (`GLB`, `MENA`, `EU`, `US`, `GB`, `DZ`, `MA`, `TN`, `EG`, `SA`, `AE`, `TR`, `IN`, `CN`). Every source entering any domain remains subject to Rev. 5's **deny-always-wins effective licensing** (`data_source_configs` + `evidence_sources`), **non-overlapping Tier 1–4 classification**, and **permanent `$0` external data/API policy**.

### 2.1 Domain 1 — Product Intelligence
| Dimension | Specification |
| :--- | :--- |
| **Scope** | Best-selling product categories, observed product demand proxies, emerging launches, published pricing tiers, public customer reviews, repeat-purchase indicators, feature/service gaps, and cross-market adaptation opportunities (e.g., proven US/EU/CN model adapted for MENA/emerging markets). |
| **Potential Signals** | Rank position/movement in public charts, public pricing & packaging structures, review counts/themes/recurring complaints, stockout or waitlist notes, public catalog breadth, product launch velocity, cross-country availability gaps. |
| **Free & Legal `$0` Data Sources** | Official vendor/merchant public pricing & product pages *(terms-reviewed)*; open datasets (e.g., Open Food Facts, public e-commerce benchmarks where CC/ODbL allows); manual observation of public marketplaces (Amazon, Etsy, Gumroad, Shopify stores, App Store / Google Play — **manual reading & permitted link/summary only, NO unauthorized scraping**); official annual/quarterly shareholder reports of public product companies (SEC EDGAR, Companies House). *(Note: Product Hunt API v2 is non-commercial by default — excluded from automated commercial ingestion unless terms explicitly permit.)* |
| **Limitations & Legal Risks** | **Best-seller ranks, star ratings, and review counts do NOT equal verified unit sales, revenue, or profit margin.** Affiliate APIs (e.g., Amazon PA-API) require active sales and impose restrictive caching/display rules. Most marketplaces prohibit automated scraping and bulk review storage. |
| **Outputs & DNA Relevance** | Product benchmark cards, pricing ladders, feature-gap tables, cross-market parity matrix. Maps primarily to `pricing_benchmark`, `competition_proxy`, and `pain_signal` *(only audited realized revenue/completed purchases qualify as `verified_spend`)*. |

### 2.2 Domain 2 — Advertising Intelligence
| Dimension | Specification |
| :--- | :--- |
| **Scope** | Frequently advertised products and services, visible creative formats, messaging hooks, stated offers/guarantees, landing page structure, observed campaign longevity (active start dates), and competitor positioning across target regions. |
| **Potential Signals** | Number of active creatives per advertiser, repeated ad run duration (`days_active`), recurring headline/hook patterns, offer mechanics (free trial, COD, bundle, B2B demo), landing page funnel type, seasonal campaign recurrence, regional localization. |
| **Free & Legal `$0` Data Sources** | Manual curated inspection of **official public ad transparency portals** — Meta Ad Library *(web UI; API covers political/social broadly and EU/UK DSA commercial ads with strict terms)*, Google Ads Transparency Center *(public web UI; no unrestricted `$0` bulk commercial API)*, TikTok Commercial Content Library *(eligible regions/DSA scope)* — plus direct inspection of public landing pages *(terms-reviewed)*. **Paid ad-spy SaaS tools (AdSpy, BigSpy, PiPiADS, Sensor Tower, SimilarWeb, etc.) are permanently excluded under the `$0` policy.** |
| **Limitations & Legal Risks** | **Ad frequency and campaign longevity do NOT prove profitability, conversion rate, ROAS, or actual revenue** (companies often burn cash testing creatives, or run brand-awareness/retargeting/subsidized ads). Public transparency APIs are region-limited, rate-limited, and often restrict automated commercial archiving/redistribution of creative media. Never store copied copyrighted ad images/videos without explicit permission; store metadata, link, and brief analytical description only. |
| **Outputs & DNA Relevance** | Observed positioning summaries, hook/offer taxonomy, active-campaign duration logs, landing-page tear-down notes. Maps to `competition_proxy`, `pricing_benchmark` *(if price stated)*, and `interest_only` / `pain_signal` *(hooks reflect claimed pain, not verified demand)*. |

### 2.3 Domain 3 — Money Flow Intelligence
| Dimension | Specification |
| :--- | :--- |
| **Scope** | Documented commercial spending, completed purchases, paid subscriptions, issued invoices, realized revenue, public procurement awards, investment flows, bilateral trade flows, business expansion filings, recurring sector expenses, and sector-level financial activity. |
| **Potential Signals** | Audited customer/segment revenue, verified contract awards, tender values and buyer identities, HS-code import/export trends, FDI/sector expansion announcements *(distinguished from realized spend!)*, corporate capex disclosures, recurring compliance/software line items in public filings. |
| **Free & Legal `$0` Data Sources** | Official public procurement portals (US SAM.gov public API, UK Contracts Finder / Find a Tender, EU TED, national MENA/Algeria tender bulletins where publicly permitted); World Bank Open Data; IMF / OECD open data; UN Comtrade *(free preview tier within strict limits)*; SEC EDGAR (US) & Companies House (UK) public filings; national central bank & statistics bureaus *(macro payment stats strictly tagged as aggregate, NOT product WTP)*. |
| **Limitations & Legal Risks** | Most private SME transactions are **non-public**. Public announcements, MoUs, budgets, forecasts, unspent grants, and aggregate payment volumes/GMV are **strictly disqualified** from `verified_private_spend` under the Rev. 5 **Verified Spend Applicability Guard**. Public-sector tenders remain isolated as `public_procurement_only`. Country-level trade data reveals aggregate flow, not single-product WTP or margin. |
| **Outputs & DNA Relevance** | Structured spend ledger (`spend_kind`, `spend_buyer_segment`, `spend_buyer_tags`, `spend_amount_display`, `spend_geography`, `spend_period_start/end`), trade-flow snapshots, procurement award cards. Maps to `verified_spend`, `public_procurement`, and `market_size_only`. |

### 2.4 Domain 4 — Pain & Demand Intelligence
| Dimension | Specification |
| :--- | :--- |
| **Scope** | Documented customer complaints, unmet needs, explicit purchasing requests / RFPs, operational bottlenecks, recurring B2B workflow difficulties, service-quality gaps, and underserved customer/geographic segments. |
| **Potential Signals** | Recurring complaint themes, explicit "looking for / willing to buy" RFPs or procurement specs, SLA failure reports, regulator enforcement/sanction notices highlighting market failure, open-source feature requests with workarounds, trade-association bottleneck surveys. |
| **Free & Legal `$0` Data Sources** | Official public consumer complaint databases (e.g., US CFPB Consumer Complaint Database — public domain); public RFP/tender specifications; regulator enforcement & Ombudsman reports; peer-reviewed / empirical studies (OpenAlex free access); public GitHub issues/discussions for open-source/dev tools *(ToS/license respected)*; trade association publications; manual reading of permitted public reviews/forums *(strict link/summary/short-excerpt & privacy rules)*. |
| **Limitations & Legal Risks** | **Complaints prove friction, NOT willingness to pay** (vocal users often reject paid solutions). Self-selection bias distorts online reviews and forums. Scraping Reddit/X/Facebook/G2/Trustpilot or retaining reviewer PII violates platform ToS and/or privacy laws (GDPR, national data protection laws). Never treat 3 angry posts as representative market consensus. |
| **Outputs & DNA Relevance** | Categorized pain-point cards (frequency qualifier, segment, workaround observed, severity), explicit purchasing-request records, Real Opinion entries *(strictly separated from Evidence)*. Maps primarily to `pain_signal` and `execution_or_regulatory_spec` *(RFPs with committed public budgets link separately to `public_procurement`)*. |

### 2.5 Domain 5 — Trend Intelligence
| Dimension | Specification |
| :--- | :--- |
| **Scope** | Emerging technologies, shifting consumer/buyer behaviors, regulatory and legal deadlines, tax/compliance reforms, demographic shifts, growing sectors, and early-stage market inflection signals. |
| **Potential Signals** | Enacted laws & compliance effective dates, draft legislation, academic publication velocity, search-interest trajectories, technology adoption curves, import/export shift rates, official sector census growth rates. |
| **Free & Legal `$0` Data Sources** | Official government gazettes & regulatory agencies (GOV.UK/HMRC, EUR-Lex, ZATCA, GİB, ETA, MeitY, CMS, national official journals); OpenAlex free API; Google Trends *(free web UI — manual/permitted snapshot only; no official unrestricted `$0` bulk API)*; World Bank / OECD / national statistics releases; public standards bodies & open RFCs. |
| **Limitations & Legal Risks** | **Search interest ≠ purchase intent. Regulatory obligation ≠ commercial willingness to pay. Sector growth ≠ profitable unit economics for a new entrant.** Draft bills may be delayed, diluted, or repealed. Early signals frequently produce false positives ("hype cycles"). |
| **Outputs & DNA Relevance** | Regulatory timeline cards (with effective date & status: `enacted` vs `proposed`), trend trajectories with baseline period disclosure, sector inflection briefs. Maps to `regulatory_mandate`, `execution_or_regulatory_spec`, `market_size_only`, and `interest_only`. |

### 2.6 Domain 6 — AI Opportunity Intelligence
| Dimension | Specification |
| :--- | :--- |
| **Scope** | Cross-domain pattern detection (connecting signals across Domains 1–5), structured opportunity hypotheses, multi-perspective strategic analysis (e.g., *Bull Case*, *Bear Case*, *Operator Reality*, *Skeptic*), explicitly labeled forecasts, mandatory counterarguments, and alternative interpretations. |
| **Potential Signals** | *Synthesized internal signals only — NOT external raw evidence!* Examples: cross-domain convergence (e.g., `regulatory_mandate` + `pain_signal` + `pricing_benchmark`), cross-market gap (e.g., proven US/UK offering absent in DZ/MA/TN), mismatch between high ad longevity and weak review satisfaction, underserved segment adjacent to strong public procurement. |
| **Free & Legal `$0` Data Sources** | **Strictly PainHunter's own curated internal records from Domains 1–5** + human curator reasoning. Under the **permanent `$0` external data/API policy**, **NO paid LLM API may be made a required runtime dependency.** Optional drafting assistance may occur offline/manually via local models or founder-run tools, subject to full provenance tagging (`ai_model_or_author`, `generation_mode`, `source_record_ids`) and **mandatory human review before display**. |
| **Limitations & Legal Risks** | **Highest hallucination and false-authority risk of all six domains.** AI outputs are **never** external evidence, **never** independent analysts, and **never** consensus. Generating multiple "personas" from one model must be disclosed explicitly as *structured viewpoints from one analytical pass*, NOT independent expert opinions. Zero automatic publication. |
| **Outputs & DNA Relevance** | Opportunity hypotheses, cross-domain synthesis memos, structured multi-perspective briefs, explicit assumption lists, testable validation experiments (`"How to validate for <$100"`), mandatory counterarguments, and alternative interpretations. **Does NOT alter `Evidence Confidence`, `demand_proof_level`, or DNA scores.** |

### 2.7 Six-Domain Summary Matrix
| # | Domain | Primary Rev. 5 `signal_scope` Mapping | `$0` Data Feasibility | ToS / Legal Risk | Default Information Class |
| :-: | :--- | :--- | :---: | :---: | :--- |
| 1 | **Product Intelligence** | `pricing_benchmark`, `competition_proxy`, `pain_signal` *(rarely `verified_spend`)* | **Medium** *(manual catalogs & public filings)* | **Medium–High** *(marketplace scraping limits)* | `evidence` + `real_opinion` *(reviews)* |
| 2 | **Advertising Intelligence** | `competition_proxy`, `pricing_benchmark`, `interest_only` | **Low–Medium** *(manual ad transparency libraries)* | **High** *(media copyright & API geo limits)* | `evidence` *(metadata only)* + `ai_insight` *(hook analysis)* |
| 3 | **Money Flow Intelligence** | `verified_spend`, `public_procurement`, `market_size_only` | **High** *(gov. tenders, World Bank, EDGAR, trade)* | **Low–Medium** *(open licenses; check attribution)* | `evidence` |
| 4 | **Pain & Demand Intelligence** | `pain_signal`, `execution_or_regulatory_spec` | **Medium–High** *(CFPB, RFPs, OpenAlex, OSS)* | **Medium–High** *(PII & review-platform ToS)* | `evidence` + `real_opinion` |
| 5 | **Trend Intelligence** | `regulatory_mandate`, `market_size_only`, `interest_only` | **High** *(gazettes, OpenAlex, stats, manual Trends)* | **Low** *(official public portals)* | `evidence` |
| 6 | **AI Opportunity Intelligence** | *None — cross-domain synthesis layer (never feeds `S` or `R`)* | **High** *(internal DB + human/offline synthesis)* | **Low legal / High trust risk** *(hallucination)* | `ai_insight` + `counterargument` |

---

## 3. Four Strictly Distinguishable Information Classes

Every substantive item stored, linked, or rendered on a PainHunter opportunity dossier MUST belong to **exactly one** of four immutable information classes — never mixed in the same prose block without clear labeling and provenance:

| Class Code | Label | Definition | Attribution & Storage Requirements | Allowed to Feed Rev. 5 `Evidence Confidence`? |
| :--- | :--- | :--- | :--- | :---: |
| **`evidence`** | **Evidence** | Observable, verifiable, attributable information grounded in a specific external record (law, tender award, audited filing, published pricing schedule, complaint count, ad library metadata, statistical dataset). | `source_url`, `publisher`, `source_tier`, `reliability_score`, `published_date`, `date_disclosure`, `last_verified_at`, `factual_verification_status`, effective licensing (`effective_commercial_ok`). | **YES** *(only when active, material, legally cleared, and `claim_verified` / eligible per Rev. 5)* |
| **`real_opinion`** | **Real Opinions** | Actual statements, reviews, quotes, field observations, or lived experiences from identifiable or appropriately characterized sources (e.g., *"verified public G2/store reviewer, anonymized role"* or *"named trade-association president in public interview"*). | `source_url`, speaker/role characterization, date, context/sample disclosure (e.g., *"1 of 12 observed public reviews — not statistically representative"*), PII stripped where required, `storage_permission` checked (`link_only` / `summary_only` / `short_excerpt`). | **NO** *(unless specifically elevated & verified as a structured `pain_signal` record under Rev. 5 rules; even then, labeled as qualitative opinion, never representative demand)* |
| **`ai_insight`** | **AI Insights** | Generated analysis, cross-domain pattern syntheses, opportunity hypotheses, structured multi-perspective interpretations, scenario forecasts, and proposed validation experiments. | `generation_mode` (`human_authored` / `ai_assisted_human_reviewed` / `local_model_draft`), `model_or_author`, `referenced_evidence_ids[]`, `assumptions[]`, `analytical_confidence`, `reviewed_by`, `reviewed_at`. Mandatory UI badge: **"AI-Generated Insight — Not External Evidence"**. | **NEVER** |
| **`counterargument`** | **Counterarguments** | Specific, falsifiable reasons an opportunity might fail, stall, carry hidden cost/risk, face incumbent lock-in, or be misinterpreted (including disconfirming evidence links, regulatory traps, channel economics, and weak-evidence warnings). | `origin_class` (`evidence_backed` vs `analyst_risk` vs `ai_generated`), `severity` (`high` / `medium` / `low`), `linked_evidence_ids[]`, `mitigation_or_kill_criterion`, `status` (`open` / `mitigated` / `accepted_risk`). | **NO direct boost** *(if `origin_class = 'evidence_backed'` and represents an unresolved material contradiction/refutation, the underlying `evidence` row triggers Rev. 5 conflict/refutation rules!)* |

### 3.1 Hard Integrity Rules Across the Four Classes
1. **Never present AI-generated opinions or insights as external evidence.**
2. **Never fabricate independent analysts, mock quotes, review counts, or "consensus."** When showing multiple perspectives (e.g., *Bull / Bear / Operator*), explicitly display: *"Structured perspectives from one analysis pass — not independent analyst opinions."*
3. **Never allow `ai_insight` records to create fake `independentSupportingOrigins` (`I`) or upgrade `demand_proof_level`.**
4. **Never store identifiable consumer PII in `real_opinion` records** unless explicitly public figures in official statements and legally permitted.
5. **Every published opportunity dossier should display at least one `counterargument`** *(recommended quality rule — mandatory for `Evidence-Supported` and `Commercially Validated` dossiers when moving beyond MVP, proposed for founder decision in §9.2)*.

---

## 4. Three Separate Evaluation Concepts

PainHunter MUST keep **Source Reliability**, **Claim Support**, and **Analytical Confidence** strictly distinct — in schema, API contracts, and user-facing badges.

| Concept | Question It Answers | Scope | What Determines It | Stored / Computed Status |
| :--- | :--- | :--- | :--- | :--- |
| **1. Source Reliability** | *How trustworthy and editorially rigorous is this publisher/source **in general**?* | **Per Source** (`evidence_sources`) | Institutional `source_tier` (`1–4`) + independent human-assigned `reliability_score` (`90–98` / `75–89` / `55–74` / `25–54`) + mandatory `reliability_rationale` on `>5`-pt midpoint deviation. | **Existing in Rev. 5** *(unchanged!)* |
| **2. Claim Support** | *How strongly does this specific piece of information prove **this specific claim**?* | **Per Claim–Source Link** (`score_evidence_links` / claim mapping) | `factual_verification_status` (`claim_verified` vs `unverified`/`claim_refuted`), `signal_scope` relevance (`S` in `6×9` matrix), **Verified Spend Applicability Guard** (completed spend + 3-facet buyer match + exact target geography + profile-aligned recency), `freshness` (`F`), `stance` (`supporting`/`contradicting`/`contextual`), `conflict_status`, and `demand_proof_level`. | **Partially explicit in Rev. 5** *(currently aggregated with `R` and `I` inside `Evidence Confidence`; proposed explicit UI/field label in future Stage G1 without changing Rev. 5 math!)* |
| **3. Analytical Confidence** | *How sound is the **reasoning** behind a hypothesis, synthesis, or forecast — given its assumptions, gaps, and uncertainty?* | **Per `ai_insight` / Cross-Domain Hypothesis** | Completeness of underlying facts cited, explicitness & testability of key assumptions, sensitivity to missing variables (e.g., unit economics, CAC, retention), presence of counterarguments, and stability under alternative interpretations. Rated qualitatively (`high` / `medium` / `low` / `speculative`) with mandatory `uncertainty_notes` and `key_assumptions[]`. | **NEW Concept** *(strictly separate from Rev. 5 `Evidence Confidence` — never averaged together!)* |

### 4.1 Why Source Reliability ≠ Claim Support (Mandatory Concrete Example)
> **Scenario:** Algeria's central bank / GIE Monétique (Tier 1 official issuer, **`Source Reliability = 94/100`**) publishes that annual national online payment volume reached `391B DZD`.
> - **Claim A:** *"National online payment volume in Algeria reached 391B DZD in the reported period."* → **`Claim Support = High`** (exact match to verified official primary figure).
> - **Claim B:** *"Algerian bakery SMEs will pay `$29/month` for an AI loyalty app."* → **`Claim Support = None / Disqualified`** (`aggregate_payment_volume_not_product_wtp`, `buyer_segment_mismatch`). **High Source Reliability NEVER automatically proves an unrelated or stronger claim!**

### 4.2 Keeping Existing `Evidence Confidence` Intact
- **Rev. 5 `Evidence Confidence` (`0–100` + `high | medium | low | none`)** continues to govern DNA dimension backing using the approved `R (25%) + S (25%) + F (20%) + I (30%)` formula, caps, zero-support states, and all **68 Phase 1 tests** unchanged.
- **Analytical Confidence** applies **strictly** to `ai_insight` / synthesis blocks and uses **qualitative bands** (`high`, `medium`, `low`, `speculative`) rather than a pseudo-precise `0–100` score so users never mistake AI reasoning confidence for empirical evidence confidence!
- **Opportunity Maturity** (§5) describes **where the opportunity sits in validation**, NOT how well-written the analysis is.

---

## 5. Opportunity Maturity Lifecycle (4 Stages)

**Core Product Rule:** *Commercial validation (`verified_private_spend`) is **NOT** required before an opportunity can be discovered or displayed.* Users benefit from seeing early signals — provided PainHunter honestly discloses how mature each opportunity is and **never disguises a hypothesis as validated demand**.

| Maturity Stage | Code | Definition | Typical Evidence & `demand_proof_level` | DNA & Confidence Minimum *(Proposed)* | Public Display Eligibility *(See Conflict `CONF-01`!)* | Sample Slot `1`/`2` Eligible? |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Hypothesis** | `hypothesis` | Plausible business opportunity synthesized from cross-domain reasoning, analogy, or limited observation, with little or no verified external proof yet. | `no_evidence` or `interest_or_macro_only` only; relies primarily on `ai_insight` + `counterargument` + explicit validation plan. | May have `<4/6` scored DNA dims; `Evidence Confidence` typically `none` or `low`; `Analytical Confidence` labeled explicitly. | **Human-reviewed only** — *proposed as separate **Discovery Radar** tab/badge, NOT mixed with `Evidence-Supported` default feed.* **See `CONF-01`.** | **NEVER** |
| **2. Emerging Signal** | `emerging_signal` | Early, observable external signals exist (e.g., recurring complaints, growing ad activity, regulatory draft/mandate, search lift, product rank movement), but commercial willingness to pay is **unproven**. | `offered_price_only`, `pain_signal_only`, `obligation_only`, `obligation_and_pain_no_spend`, or `interest_or_macro_only`. `>= 1` active licensed source (`claim_verified` preferred). | May have `>= 4/6` *(fits Rev. 5 publish gate)* OR `2–3/6` preliminary *(conflicts w/ Rev. 5 publish gate — see `CONF-01`)*. | **Yes** *(clearly badged **"Emerging Signal — Commercial Demand Unproven"**; no unresolved `claim_refuted` / broken primary material source).* | **NEVER** |
| **3. Evidence-Supported** | `evidence_supported` | Strong, multi-faceted external evidence supports the problem, market context, competitive landscape, execution requirements, or public-sector demand — **without** yet having qualifying direct private-sector spend proof. | `public_procurement_only`, `obligation_and_pain_no_spend`, or strong multi-domain mix (`>= 2` independent `claim_verified` origins, `Evidence Confidence >= 50`). Zero unresolved material conflicts. | **`>= 4/6`** scored DNA dims (`6/6` preferred); `Evidence Confidence = medium` or `high`. | **Yes** *(meets full Rev. 5 ordinary publish gate!)* | **Eligible only if** `6/6` (or approved 6-condition `5/6` exception) + `>= 2` independent verified origins + all Rev. 5 Sample rules |
| **4. Commercially Validated** | `commercially_validated` | Direct, qualifying private-sector commercial spending is verified for the **specific target buyer segment, exact target geography, and current recency window** via Rev. 5's **Verified Spend Applicability Guard**. | **`demand_proof_level = 'verified_private_spend'`** (`coveredTargetMarkets.length >= 1` — **strictly scoped** to covered markets with `scopedClaimDisclosure` if partial!). Zero unresolved conflicts / refuted claims. | **`>= 4/6`** scored DNA dims (`6/6` preferred); `Evidence Confidence >= 69` *(or `high >= 75` for full market coverage)*; multi-country scope explicitly displayed! | **Yes** *(meets full Rev. 5 ordinary publish gate + highest tier badge!)* | **Preferred Tier** *(still requires full Rev. 5 Sample Slot rules + founder approval)* |

### 5.1 Non-Negotiable Maturity Guardrails
- **Automatic Demotion / Re-evaluation:** If a qualifying `verified_spend` source expires past its Option A profile recency ceiling, fails licensing review, gets flagged `needs_reverification`, or becomes `claim_refuted`, the opportunity **automatically downgrades** from `commercially_validated` (e.g., back to `evidence_supported` or `emerging_signal`, or unpublished if blocked by Rev. 5 conflict/refutation gates!).
- **Multi-Country Scoping:** A multi-country opportunity (`["DZ", "MA", "TN"]`) with verified private spend in `DZ` only is **`commercially_validated` for `DZ` ONLY** — displaying an explicit scope badge (`"Commercially Validated (1/3 markets: DZ)"`) while `MA` and `TN` remain at their own per-market maturity (`hypothesis` or `emerging_signal`).
- **Orthogonal to DNA Score:** A `commercially_validated` opportunity can still have a **low DNA score** (e.g., brutal competition + high startup cost + low profit potential). Conversely, a `hypothesis` can describe a high-upside concept whose DNA remains mostly `null`. **Never conflate Maturity, DNA Score, DNA Completeness, Evidence Confidence, and Analytical Confidence.**
- **Zero Auto-Promotion:** AI/automation may *suggest* a maturity stage; only deterministic server/DB checks + human approval can assign or publish it.

---

## 6. Seven Critical Commercial Distinctions

These seven boundaries are **permanent product invariants** enforced across data entry, scoring, API contracts, UI copy, and analyst review:

| # | Concept A *(What People Often Assume)* | ≠ | Concept B *(What Actually Matters)* | Concrete Example | Required Enforcement / UI Tag |
| :-: | :--- | :-: | :--- | :--- | :--- |
| **1** | **Product popularity** *(rank, stars, downloads, views, social buzz)* | **≠** | **Verified sales** *(paid units, net revenue, retained subscriptions)* | A #1 free/discounted app with 100k downloads and 4.8 stars may generate `$0` net revenue or massive churn. | Tag rank/review metrics as `competition_proxy` / `pain_signal` / `interest_only` — **never** `verified_spend`. UI badge: *"Popularity Proxy — Not Verified Sales"*. |
| **2** | **Advertising frequency** *(many active ads, long run time)* | **≠** | **Actual revenue / profitability** *(profitable CAC, real orders)* | A funded startup can run 40 creatives for 90 days burning VC cash at negative unit economics. | Store ad library observations as `competition_proxy` / `interest_only` with UI caption: *"Active Ad Signal — Spend & Profit Unverified"*. |
| **3** | **Search interest** *(Google Trends spikes, keyword volume)* | **≠** | **Purchasing intent** *(active budget & willingness to buy)* | A news story or school homework wave spikes searches for `"e-invoicing"` without buyers opening wallets. | Map Google Trends strictly to `interest_only` (`demand = 20`, `market_trend = 55`). UI label: *"Curiosity / Awareness Signal"*. |
| **4** | **Market growth** *(sector CAGR, GDP expansion, population growth)* | **≠** | **Willingness to pay** *(margin-positive buyer spend for this offer)* | Global AI spend grows 30%/yr while 90% of undifferentiated micro-SaaS wrappers fail to retain paying users. | Map sector/macro stats strictly to `market_size_only` (`demand = 30`). Never permit macro growth to trigger `verified_private_spend`. |
| **5** | **Public procurement** *(gov. tenders, ministry RFPs, contract awards)* | **≠** | **Private-sector spending** *(SME or consumer self-serve WTP)* | A `$1.2M` ministry software tender proves a government buyer with a 12-month RFP cycle — not that SMEs will buy a `$29/mo` SaaS. | Strictly isolated as `public_procurement_only` (`demand = 70`). **Verified Spend Applicability Guard** blocks conversion to `verified_private_spend`. |
| **6** | **Regulatory obligations** *(laws, mandates, filing deadlines, fines)* | **≠** | **Commercial demand** *(willingness to pay a 3rd-party startup)* | Tax authorities may mandate e-filing while providing a free official portal — compressing commercial WTP. | Strictly isolated as `regulatory_mandate` (`demand = 50`, `obligation_only` / `obligation_and_pain_no_spend`). Never marks `verified_private_spend`. |
| **7** | **AI predictions** *(forecasts, TAM guesses, generated scenarios)* | **≠** | **Observed facts** *(verifiable, attributable historical records)* | An LLM estimating `"$4M ARR potential in Morocco"` is a speculative hypothesis — not an external market statistic. | Strictly separated into `ai_insight` with **"AI-Generated Insight — Not External Evidence"** badge + qualitative `Analytical Confidence` + mandatory assumptions. |

---

## 7. Preservation of Rev. 5 & Phase 1 Constraints + Conflict Register

### 7.1 Preserved Rev. 5 & Phase 1 Decisions *(Zero Alterations)*
- [x] **Verified Private Spend Applicability Guard** preserved verbatim (completed spend, 3-facet deterministic `{ model, size, domain }` buyer tags, exact target-market match, Option A profile-aligned recency ceilings `12 / 6 / 18 / 9 / 12 / 24` mo with no hidden default).
- [x] **Evidence Confidence methodology** preserved verbatim (`R 25% + S 25% + F 20% + I 30%`, zero-safe states, caps, rounding-before-penalty, `claim_refuted` precedence, `needs_reverification` handling, non-overlapping Tier 1–4 bands).
- [x] **Six DNA dimensions unchanged** (`demand`, `competition`, `profit_potential`, `startup_cost`, `difficulty`, `market_trend`); Market Size & Risk remain supporting analytical factors only; raw unweighted DNA mean + exact-score completeness tie-break preserved.
- [x] **Source licensing & permanent `$0` external data/API policy** preserved (deny-always-wins across `data_source_configs` & `evidence_sources`; no paid data/API/LLM dependencies).
- [x] **Human review before publication** preserved; **zero fabricated metrics/sources**; **zero automatic publication of AI-generated opportunities**.
- [x] **Exact 2 unlocked public Sample Slots** (`6/6` preferred; strict 6-condition `5/6` exception only; currently inactive).
- [x] **Option A pricing caps** preserved (Founding Pass `$39`/90d `2` priority requests; Starter `$19/mo` `0` custom requests; Pro `$49/mo` `2` priority requests/mo; zero `"custom AI evaluations"` promises).
- [x] **All 16 existing dossiers remain drafts.**
- [x] **All 68 Phase 1 tests in `tests/confidence.test.ts` remain untouched** (byte size `85,629`, SHA-256 `bfac0255b3c4d445f7ad411f4dbb70457051d526bff802fd2b79143011c98cb8`).

### 7.2 Honest Conflict & Tension Register *(Rev. 5 / Phase 1 vs. Strategic Addendum)*

| ID | Conflict / Tension | Exact Conflict Description | Severity | Recommended Resolution *(Needs Founder Approval)* |
| :--- | :--- | :--- | :---: | :--- |
| **`CONF-01`** | **Rev. 5 Publish Gate vs. `Hypothesis` / `Emerging Signal` Display** | Rev. 5 §7 requires **`>= 4/6` scored DNA dims AND `>= 1` `claim_verified` supporting source** before an opportunity can be `published`. This addendum states **commercial validation is not required** before discovery/display and defines `hypothesis` (`<4/6`, possibly `0` verified sources) and early `emerging_signal`. | **HIGH** | **Keep Rev. 5's `published` gate strictly unchanged** for `evidence_supported` and `commercially_validated` (and `emerging_signal` rows that satisfy `>=4/6 + >=1 claim_verified`). Add a **separate, explicitly labeled status** (e.g., `radar_listed` / `"Discovery Radar — Early Signal"`) for human-reviewed `hypothesis` and pre-threshold `emerging_signal` items, visually segregated from the core ranked catalogue and **excluded** from Sample Slots 1 & 2. |
| **`CONF-02`** | **Permanent `$0` Policy vs. "AI Opportunity Intelligence"** | Domain 6 calls for cross-domain pattern detection, multi-perspective analysis, and forecasts. Paid LLM APIs (OpenAI, Anthropic, Gemini paid tiers, etc.) would **violate** the permanent `$0` external data/API policy and **contradict** Option A pricing (*no automated `"custom AI evaluations"` promises*). | **HIGH** | Treat AI Opportunity Intelligence as **offline/manual curator-assisted structured synthesis stored in DB** (human-authored or drafted using free/local tooling outside runtime) with zero runtime dependency on paid LLM APIs. Never promise automated on-demand AI generation in pricing copy unless founder formally changes the `$0` policy. |
| **`CONF-03`** | **`Signal-Scope` Taxonomy vs. Locked 54-Cell `6×9` Matrix** | New domains (Product, Advertising, Money Flow trade/investment) introduce signals such as ad longevity, review volume, trade flows, and repeat purchases. Adding new `signal_scope` keys would alter `SIGNAL_SCOPE_WEIGHTS_V1` (currently **locked at 9 scopes / 54 cells** and asserted by `MATRIX-01`!). | **MEDIUM** | **Do NOT mutate `signal_scope_weights_v1` in Phase 1–3.** Map new domain signals into the existing 9 approved scopes first (ad longevity → `competition_proxy`; rank/catalog → `competition_proxy`/`pricing_benchmark`; trade/sector stats → `market_size_only`; complaints → `pain_signal`). Only introduce `signal_scope_weights_v2` later if real dossiers justify distinct weights. |
| **`CONF-04`** | **Advertising & Product Data Availability Under `$0` Legal Rules** | Many entrepreneurs expect Meta/Google ad counts, Amazon unit-sales estimates, and SimilarWeb traffic. Under **`$0` + strict ToS/licensing**, **none** of those bulk datasets are freely and legally automatable globally. | **MEDIUM** | Position Domains 1 & 2 honestly as **curated, source-linked manual observations** from official public transparency portals and public pricing pages — never promise live bulk ad-spy or sales-estimation feeds. |
| **`CONF-05`** | **Real Opinions vs. Privacy, Copyright & Storage Rules** | Storing verbatim customer reviews or forum quotes conflicts with `link_only`/`summary_only` storage permissions, marketplace ToS, and GDPR/privacy obligations if reviewer names/usernames or full text are retained. | **MEDIUM** | Enforce Rev. 5's `effective_storage_permission` on `real_opinions` too: default to `link_only` or `summary_only`; strip consumer PII; never scrape platforms forbidding commercial reuse; require explicit representativeness disclaimer (*"Individual statement — not representative sample"*). |
| **`CONF-06`** | **Claim Support vs. Blended Rev. 5 `Evidence Confidence`** | Rev. 5 blends `R` (Source Reliability), `S` (relevance), `F` (freshness), and `I` (independence) into one composite `Evidence Confidence` score. Splitting `Claim Support` conceptually is good, but creating a competing 0–100 score alongside `Evidence Confidence` risks confusing users. | **LOW** | Keep Rev. 5's `Evidence Confidence` formula **unchanged**; expose `Claim Support` as a **structured breakdown label** inside the existing link/dimension card (showing `factual_verification_status` + `signal_scope` + `demand_proof_level` + VSG pass/fail reasons), rather than introducing a conflicting duplicate numeric score. |
| **`CONF-07`** | **6-Level Ranking Order vs. Maturity Stages** | Rev. 5 ranks results by `(match_score, is_public_sample, overall_dna_score, scored_dimensions_count, overall_confidence_score, evaluated_at)`. Showing `hypothesis` items with `DNA = null` in the same feed could clutter results or imply false parity if not segregated. | **LOW** | Keep Rev. 5's 6-level `ORDER BY` **unchanged** for core opportunities (`NULLS LAST` already places unscored items last!). Place `hypothesis` / `radar_listed` items either behind an explicit filter/tab (`"Early Radar"`) or clearly below validated opportunities with a distinct maturity pill. |

### 7.3 Phase 1 68-Test Baseline Protection & Proposed *Future* Extensions Only
- **ZERO** of the existing 68 tests in `tests/confidence.test.ts` are rewritten, removed, or replaced.
- Below are **proposed FUTURE test extensions ONLY** (to be added in a separate test file, e.g., `tests/intelligence.test.ts`, **after** Phase 1–3 complete and **only** when the founder authorizes Stage G1+):

| Proposed Future ID | Area | Justification | Target Stage |
| :--- | :--- | :--- | :---: |
| **`EXT-01`** | Information Class separation | Reject `ai_insight` or `real_opinion` rows from entering `computeDimensionConfidence()` / `independentSupportingOrigins` / `demandProofLevel`. | Stage G1 |
| **`EXT-02`** | AI insight provenance & non-consensus guard | Require `generation_mode`, `model_or_author`, `assumptions[]`, `analytical_confidence`, and `reviewed_by` before display; block copy claiming `"independent analysts"` from single-model perspectives. | Stage G1 |
| **`EXT-03`** | Analytical Confidence vs. Evidence Confidence isolation | Verify qualitative `Analytical Confidence` never mutates, averages with, or overrides numeric `Evidence Confidence` or `demand_proof_level`. | Stage G1 |
| **`EXT-04`** | Opportunity Maturity derivation | Verify deterministic assignment of `hypothesis`, `emerging_signal`, `evidence_supported`, `commercially_validated` — including per-market maturity on multi-country targets (`DZ` validated ≠ `MA`/`TN` validated). | Stage G1 |
| **`EXT-05`** | Automatic Maturity Demotion | Verify expired `spendPeriodEnd`, revoked `effectiveCommercialOk`, `needs_reverification`, or `claim_refuted` demotes `commercially_validated` cleanly without silent staleness. | Stage G1 |
| **`EXT-06`** | Sample Slot Maturity Guard | Confirm `hypothesis` and `emerging_signal` opportunities are **always** blocked from Sample Slots `1` & `2` regardless of DNA/admin flag. | Stage G1 |
| **`EXT-07`** | `real_opinion` PII & storage permission guard | Reject non-null quote text when `effective_storage_permission ∈ {'prohibited', 'link_only', 'summary_only'}`; require representativeness disclosure. | Stage G1 |
| **`EXT-08`** | Ad & product proxy isolation | Verify ad longevity/count and product best-seller rank/review counts cannot resolve `demand_proof_level` to `verified_private_spend` or `public_procurement_only`. | Stage G1 |
| **`EXT-09`** | `counterargument` linkage & conflict bridge | Verify `counterargument` with `origin_class = 'evidence_backed'` pointing to a `claim_refuted` / `unresolved_conflict` evidence row surfaces the Rev. 5 hard publish blocker. | Stage G1 |
| **`EXT-10`** | Zero auto-publish of AI drafts | Confirm any `ai_insight` or AI-drafted `opportunity_candidate` defaults to `status = 'draft'` / `reviewed_by = NULL` and cannot transition to published/radar without human admin action. | Stage G2/G3 |

---

## 8. Practical Phased Implementation Recommendations *(No Overengineering, `$0` Data)*

### 8.1 Recommended Rollout Sequence
```mermaid
flowchart LR
    G0["Stage G0 (NOW): Finish Rev.5 R1–R3 + R5 MVP<br/>68 Phase 1 Tests Unchanged"] --> G1["Stage G1: Additive Intelligence Schema & UI Badges<br/>4 Info Classes · 6 Domains · Maturity · Zero Paid APIs"]
    G1 --> G2["Stage G2: Manual & Official Free Ingestion (Deferred R4)<br/>CSV/Manual · World Bank · EDGAR · Gov Tenders · OpenAlex"]
    G2 --> G3["Stage G3: Human-Reviewed Synthesis & Discovery Radar<br/>Cross-Domain Briefs · Counterarguments · Multi-Perspective"]
```

- **Stage G0 *(Current Approved Remediation — Keep Unchanged)*:** Execute Rev. 5 `R1–R3 + R5` cleanly first. Do **not** fold this addendum into Phase 1–3! Ship a rock-solid, legally sound, confidence-verified foundation with the 68 tests passing.
- **Stage G1 *(Minimal Additive Schema & UI Separation — ~12–18 hrs `[Assumption]`, `$0`)*:** Add lightweight, strictly additive metadata & tables so curated dossiers can showcase all 6 domains, 4 information classes, 3 evaluation concepts, and 4 maturity stages — **without** touching the `6×9` matrix or `confidence.ts` math.
- **Stage G2 *(Aligned with Deferred `R4` — ~10–14 hrs `[Assumption]`, `$0`)*:** Add staged curation tables (`source_observations`, `pain_points`, `opportunity_candidates`) + CSV importer for permitted free/open datasets (World Bank, OpenAlex, SAM.gov, UK Contracts Finder, EU TED, CFPB) + human dedupe/review queue.
- **Stage G3 *(Cross-Domain Synthesis & Early Radar — ~8–12 hrs `[Assumption]`, `$0`)*:** Enable structured `ai_insight` briefs (curator/offline-drafted, multi-perspective labeled honestly), mandatory `counterargument` checklists, and an optional segregated `"Early Radar"` view for `hypothesis` / pre-threshold `emerging_signal` opportunities once approved by the founder.

### 8.2 Minimal Additive Data Models *(Stage G1 — Conceptual Only, Zero SQL Created)*
Keep additions **lean and PostgreSQL-native**:
- **Extend `evidence_sources` (optional additive columns):**
  - `intelligence_domain TEXT` (`'product' | 'advertising' | 'money_flow' | 'pain_demand' | 'trend'`) — nullable during backfill. *(Note: `'ai_opportunity'` is NOT allowed on `evidence_sources`!)*
  - `information_class TEXT NOT NULL DEFAULT 'evidence' CHECK (information_class IN ('evidence'))` *(structural guarantee that `ai_insight` and `real_opinion` cannot accidentally enter `evidence_sources`!)*
  - `signal_metadata JSONB` *(domain-specific structured facts: e.g., `days_active`, `creative_count`, `bsr_rank`, `hs_code`, `effective_date`, `bill_status` — validated by Zod per domain).*
- **Extend `opportunities`:**
  - `opportunity_maturity TEXT NOT NULL DEFAULT 'hypothesis'` (`'hypothesis' | 'emerging_signal' | 'evidence_supported' | 'commercially_validated'`) — derived/gated server-side, plus `per_market_maturity JSONB`.
  - `primary_intelligence_domain TEXT` + `supporting_domains TEXT[]`.
- **New table `real_opinions`** *(isolated from `evidence_sources`!)*:
  - `id`, `opportunity_id`, `intelligence_domain`, `source_url`, `publisher_domain`, `speaker_role_label` *(no consumer PII)*, `opinion_date`, `excerpt_or_summary`, `representativeness_note`, `storage_permission`, `effective_commercial_ok`, `data_source_config_id`, `is_active`, `reviewed_by`, `created_at`.
- **New table `opportunity_insights`** *(stores `ai_insight` strictly separated from `evidence`!)*:
  - `id`, `opportunity_id`, `insight_type` (`'cross_domain_pattern' | 'hypothesis' | 'perspective_bull' | 'perspective_bear' | 'perspective_operator' | 'perspective_skeptic' | 'forecast' | 'alternative_interpretation' | 'validation_experiment'`), `title`, `body`, `generation_mode` (`'human_authored' | 'ai_assisted_human_reviewed' | 'local_model_draft'`), `model_or_author`, `referenced_evidence_ids UUID[]`, `referenced_opinion_ids UUID[]`, `assumptions TEXT[]`, `uncertainty_notes`, `analytical_confidence` (`'high' | 'medium' | 'low' | 'speculative'`), `is_single_model_perspective BOOLEAN`, `human_reviewed_by`, `human_reviewed_at`, `visibility_status` (`'draft' | 'approved' | 'rejected'`).
- **New table `opportunity_counterarguments`**:
  - `id`, `opportunity_id`, `origin_class` (`'evidence_backed' | 'analyst_risk' | 'ai_generated'`), `category` (`'market' | 'competition' | 'unit_economics' | 'regulatory' | 'execution' | 'evidence_gap'`), `statement`, `severity` (`'high' | 'medium' | 'low'`), `linked_evidence_ids UUID[]`, `kill_criterion`, `status` (`'open' | 'mitigated' | 'accepted_risk'`), `human_reviewed_by`, `created_at`.

### 8.3 Deduplication & Signal Aggregation *(Zero Extra Paid Services)*
- **Source-level dedupe:** Reuse Rev. 5's `safe_normalize_url()` + `origin_group_key` + `source_relationship` (collapsing syndicated copies, ad creative duplicates of the same offer, and reprinted press releases).
- **Signal-level aggregation (Stage G2 / deferred `R4`):** Group repeated complaints, reviews, or ad observations under structured cluster keys (`normalized_cluster_slug` + `target_market` + `intelligence_domain` + optional `pg_trgm` title similarity inside PostgreSQL — **`$0` extra API cost**). **Never** inflate `independentSupportingOrigins` (`I`) by counting 50 similar ads or 50 reviews from one marketplace as 50 independent origins!
- **Freshness tracking:** Apply domain-aligned freshness profiles (fast-changing ad observations & live pricing: `6 mo` current window; statutes/pain trends: `12 mo`; macro/trade/academic: `18–24 mo`).

### 8.4 Opportunity Generation & Human-Review Flow
```mermaid
flowchart TD
    S["Domains 1–5: Legal $0 Sources<br/>(Manual · CSV · Official Free APIs)"] --> C{"Classify & License Gate<br/>(Deny Always Wins)"}
    C -->|"Observable & Attributable"| EV["evidence_sources<br/>(information_class = 'evidence')"]
    C -->|"Quoted/Summarized Voice"| RO["real_opinions<br/>(PII-stripped · Representativeness Note)"]
    C -->|"Denied / Paid / Unclear"| X["Excluded / Archived"]
    EV --> SYN["Domain 6: Cross-Domain Synthesis<br/>(Human or Offline AI-Assisted Draft)"]
    RO --> SYN
    SYN --> AI["opportunity_insights<br/>(Analytical Confidence + Assumptions)"]
    SYN --> CA["opportunity_counterarguments<br/>(Falsifiable Risks + Kill Criteria)"]
    EV --> ENG["Rev. 5 Deterministic Scoring Engine<br/>(6 DNA · Evidence Confidence · VSG · demand_proof_level)"]
    ENG --> MAT["Maturity Classification<br/>(Hypothesis → Emerging → Evidence-Supported → Commercially Validated)"]
    AI --> REV{"MANDATORY HUMAN REVIEW<br/>(No Auto-Publish)"}
    CA --> REV
    MAT --> REV
    REV -->|"Meets Rev. 5 Gate"| PUB["Published Opportunity<br/>(or Sample Slot 1/2 w/ Extra Gate)"]
    REV -->|"Early / Approved Hypothesis"| RAD["Optional Discovery Radar View<br/>(Explicitly Badged — If Approved)"]
    REV -->|"Incomplete / Unverified / Blocked"| DRF["Draft / Internal Queue"]
```

### 8.5 User-Facing Presentation Principles *(High Trust, Zero Clutter)*
- **Top Dossier Strip (At-a-Glance Honesty):** Always render five clearly separated pills — never merge them:
  1. `Opportunity Maturity` *(e.g., **Emerging Signal — Demand Unproven**)*
  2. `Overall DNA` *(unweighted average + `Completeness`, e.g., **71 · Complete 6/6**)*
  3. `Evidence Confidence` *(e.g., **Medium 67/100**)*
  4. `Demand Proof` *(e.g., **Legal Obligation Only**)*
  5. `Markets Covered` *(e.g., **DZ validated; MA, TN unverified**)*
- **Four Clear Dossier Tabs** *(preventing prose mixing!)*:
  1. **Evidence** *(Domain badges: Product · Ads · Money Flow · Pain · Trend; Source Reliability + Claim Support breakdown + direct dated links)*
  2. **Real Opinions** *(Attributed statements with explicit non-representativeness banner)*
  3. **Analysis & Perspectives** *(AI Insights clearly watermarked, qualitative `Analytical Confidence`, assumptions, validation plan, single-model disclosure)*
  4. **Risks & Counterarguments** *(Open failure modes, disconfirming evidence, kill criteria)*
- **Discovery Feed Separation:** Keep core `/` and `/explore` discovery results focused on Rev. 5–compliant opportunities (`Evidence-Supported` / `Commercially Validated` / qualifying `Emerging Signal`), with an explicit toggle/tab for **`Early Signal Radar`** if the founder approves displaying `hypothesis` items (`CONF-01`).

### 8.6 Cost & Scalability Risks
| Risk | Impact | Mitigation (`$0` External Data Policy) |
| :--- | :---: | :--- |
| **Founder / curator research hours** *(biggest real bottleneck!)* | **High** | Manual curation across 6 domains multiplies work per dossier (`~2–4×` time if every domain is mandatory). **Mitigation:** Do *not* require all 6 domains per opportunity; require only relevant evidence + ≥1 counterargument, and prioritize high-signal free sources (gov. tenders, statutes, public pricing, CFPB, OpenAlex). |
| **ToS changes / blocked public pages (`403`/WAF/CAPTCHA)** | **Medium** | Zero CAPTCHA bypassing, zero aggressive scraping. Rev. 5's `needs_manual_check` workflow already preserves human-verified sources when automated checks hit `403`/`429`/WAF. |
| **Signal noise & low-quality hypotheses** | **Medium** | Strict separation into `Early Radar` + mandatory counterarguments + `Analytical Confidence` prevents flooding paying users with weak AI ideas that erode trust and trigger churn. |
| **Storage growth at `1,000+` opportunities** | **Low–Medium** | Store links/metadata/concise structured JSON rather than scraped HTML/ad videos/full review dumps — keeps PostgreSQL compact inside free dev limits and affordable launch hosting later (Vercel Pro + Supabase Pro only when founder approves commercial launch). |
| **Database query complexity** | **Low** | Keep `evidence_sources`, `real_opinions`, `opportunity_insights`, and `opportunity_counterarguments` normalized with indexed `opportunity_id` foreign keys; reuse Rev. 5 SQL-side pagination. |

---

## 9. Summary of Architectural Implications & Founder Decisions Required

### 9.1 Concise Summary of Architectural Implications
1. **Identity shifts, math doesn't:** PainHunter gains a **6-domain taxonomy**, **4 strict information classes**, **3 distinct evaluation axes**, and a **4-stage maturity lifecycle** — while keeping Rev. 5's **6 DNA dimensions**, **54-cell `6×9` matrix**, **Verified Spend Applicability Guard**, **`Evidence Confidence` formula**, and **68 Phase 1 tests** completely intact.
2. **Clean table isolation prevents evidence contamination:** Keeping `real_opinions`, `opportunity_insights`, and `opportunity_counterarguments` in separate tables from `evidence_sources` guarantees structurally (via DB constraints, not just UI warnings) that opinions, AI hypotheses, and personas can never inflate `I`, `R`, `S`, or `demand_proof_level`.
3. **Permanent `$0` reality shapes Domains 1, 2 & 6:** Product and Advertising Intelligence rely on legal manual observation of public transparency/pricing pages (no paid ad-spy/scraping feeds). AI Opportunity Intelligence relies on human-reviewed, provenance-tagged offline/curator synthesis (no required paid LLM API dependency).
4. **Honesty at every maturity stage protects willingness to pay:** Early signals become discoverable *without* pretending they are commercially validated — preserving customer trust and keeping Sample Slots `1` & `2` strictly high-standard.
5. **No overengineering before launch:** Execute Rev. 5 `R1–R3 + R5` (**Stage G0**) first; add minimal G1 schema/UI extensions only *after* G0 works end-to-end.

### 9.2 Consolidated List of Conflicts With Rev. 5 or Phase 1
- **`CONF-01` (HIGH):** Rev. 5 publish gate (`>=4/6` dims + `>=1` `claim_verified` source) vs. displaying `hypothesis` / pre-threshold `emerging_signal` opportunities.
- **`CONF-02` (HIGH):** Permanent `$0` external data/API policy & Option A pricing copy (no `"custom AI evaluations"`) vs. AI Opportunity Intelligence expectations.
- **`CONF-03` (MEDIUM):** New Product/Ad/Money-Flow signal types vs. locked 9-scope / 54-cell `SIGNAL_SCOPE_WEIGHTS_V1` matrix (asserted by `MATRIX-01`).
- **`CONF-04` (MEDIUM):** Limited legal `$0` bulk availability of ad-spend and unit-sales data in Domains 1 & 2.
- **`CONF-05` (MEDIUM):** `real_opinions` quoting vs. `storage_permission`, marketplace ToS, and consumer PII/privacy rules.
- **`CONF-06` (LOW):** Presenting `Claim Support` distinctly without introducing a confusing second 0–100 score alongside Rev. 5 `Evidence Confidence`.
- **`CONF-07` (LOW):** Keeping Rev. 5's 6-level ranking order uncluttered if `hypothesis` items with `DNA = null` are displayed.

### 9.3 Explicit Founder Decisions Needed *(Before Any Addendum Code or Rev. 6 Migration)*
1. **`CONF-01` Display Gate:** Keep Rev. 5's `published` gate strict (`>=4/6` + `>=1 claim_verified`) and add a **separate human-reviewed `radar_listed` / `"Early Signal Radar"` view** for `hypothesis` and pre-threshold `emerging_signal` items *(Recommended)* — OR loosen the main `published` gate?
2. **`CONF-02` AI Synthesis Model:** Confirm **offline/manual curator-assisted `opportunity_insights`** under the permanent `$0` external API rule (zero runtime paid LLM APIs; zero automated `"custom AI evaluations"` pricing promises).
3. **`CONF-03` Signal-Scope Matrix:** Confirm keeping `signal_scope_weights_v1` (`6×9`, 54 cells) locked for Stages G0–G1, mapping new domain signals onto existing scopes until dossier volume justifies a `v2` calibration.
4. **Mandatory Counterargument Rule:** Require `>= 1` human-reviewed `counterargument` on every `evidence_supported` and `commercially_validated` dossier in Stage G1+?
5. **Minimum Domain Breadth:** Confirm **no mandatory 6/6 domain requirement** per opportunity (require only relevant legal `$0` evidence for that opportunity's thesis) so curation effort stays sustainable.
6. **Next Execution Gate:** Confirm **Phase 1–3 (`Stage G0`) remains strictly scoped to Rev. 5** before authorizing any `Stage G1` schema/test extensions (`EXT-01`–`EXT-10`).

---

*Stopped here. Documentation & architecture review only. Zero PainHunter files, tests, SQL, migrations, databases, dossiers, Sample Slots, or deployments were modified. Phase 2 remains unauthorized.*
