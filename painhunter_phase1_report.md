# PainHunter — Phase 1 Report *(TDD RED Baseline)*

> **Status:** **Phase 1 Complete — STOPPED pending founder review before Phase 2.**
> No source files, `package.json`, SQL migrations, seeds, docs, or commits/pushes were made to `rafamcf-pixel/Painhunter`.

---

## 1. Exact Changed-File List (`rafamcf-pixel/Painhunter`)

- **Created (1 file only):** `tests/confidence.test.ts` (`38,756` bytes)
  - **`43` `it(...)` test cases** total:
    - `1` strict 8-value `demand_proof_level` enum export check (`verified_private_spend`, `public_procurement_only`, `obligation_and_pain_no_spend`, `obligation_only`, `pain_signal_only`, `offered_price_only`, `interest_or_macro_only`, `no_evidence`).
    - **`24` individual Verified Spend Applicability Guard tests (`VSG-01` – `VSG-24`)**: 4 positive `direct_match` cases (`DZ→DZ`, `GB→GB`, `DZ→DZ`, `MENA→MENA`) and 20 negative/fallback cases testing completed spend, unspent budget/grant, forecast, announced investment, aggregate payment volume/GMV, buyer-segment applicability, **`MENA→DZ` / `GLB→DZ` / `US→DZ` / `EU→GB` geography rejections**, period applicability, public-sector non-conversion, `claim_verified` check, effective licensing check, and strict approved-enum fallbacks (`obligation_only`, `obligation_and_pain_no_spend`).
    - **`14` Rev. 5 worked examples (`EX-01` – `EX-14`)**: law only (`67`), price page (`63`), procurement (`69` cap), 2-origin verified spend (`88`), law+pain no spend (`77`), 1-source spend (`69` cap), 4-site syndication (`59`), undated (`59` cap), contradictory law (`29`), preliminary `5/6` (`62` separate from `5/6`), insufficient `3/6` (`null`), `contradicted_no_support` (`null`, `I=0`), `claim_refuted` (`null`, `I=0`), `no_supporting_evidence` (`null`).
    - **`4` edge-case / governance tests**: weak Tier 4 averaging pull-down (no best-fit hiding), non-overlapping Tier 1–4 bands (`90–98` / `75–89` / `55–74` / `25–54`) + `>5`-pt deviation rationale, `provisional_uncalibrated` `6×9` matrix metadata (`mandate_or_spend` absent), and downgrade-only override validation.
- **Modified existing files:** **None (`0`)**
- **Enum scan (`rg`):** **0** invented `demand_proof_level` strings (`indirect_spend_proxy`, `obligation_and_indirect_spend_proxy`, `no_applicable_spend`) present in `tests/confidence.test.ts`.
- **Commits / pushes to `rafamcf-pixel/Painhunter`:** **None**

---

## 2. Test Command & Complete Output

- **Command executed:** `npm test` (`node --import tsx --test tests/*.test.ts`)
- **Exit code:** `1` (**expected RED**)

```text
npm notice run painhunter@0.1.0 test
npm notice run node --import tsx --test tests/*.test.ts
TAP version 13
# Subtest: Strict Sample Slot 1 & 2 Health Check
    # Subtest: passes ONLY when BOTH slot 1 and slot 2 are published, evaluated, and verified
    ok 1 - passes ONLY when BOTH slot 1 and slot 2 are published, evaluated, and verified
      ---
      duration_ms: 1.553304
      type: 'test'
      ...
    # Subtest: fails when only slot 1 is populated (slot 2 empty)
    ok 2 - fails when only slot 1 is populated (slot 2 empty)
      ---
      duration_ms: 0.338223
      type: 'test'
      ...
    # Subtest: fails when slot 2 is a draft or lacks verified sources
    ok 3 - fails when slot 2 is a draft or lacks verified sources
      ---
      duration_ms: 0.384714
      type: 'test'
      ...
    1..3
ok 1 - Strict Sample Slot 1 & 2 Health Check
  ---
  duration_ms: 4.081016
  type: 'suite'
  ...
# Subtest: Opportunity Data-Quality Analyzer
    # Subtest: blocks opportunities with zero evidence or <4 DNA scores
    ok 1 - blocks opportunities with zero evidence or <4 DNA scores
      ---
      duration_ms: 0.453082
      type: 'test'
      ...
    # Subtest: warns on undated or aging sources without blocking
    ok 2 - warns on undated or aging sources without blocking
      ---
      duration_ms: 1.119564
      type: 'test'
      ...
    1..2
ok 2 - Opportunity Data-Quality Analyzer
  ---
  duration_ms: 1.826065
  type: 'suite'
  ...
# Subtest: Admin Mutation Zod Guards
    # Subtest: rejects invalid sample slot values (like 3)
    ok 1 - rejects invalid sample slot values (like 3)
      ---
      duration_ms: 3.263101
      type: 'test'
      ...
    # Subtest: requires strictly 6 unique dimensions in EvaluationSaveSchema
    ok 2 - requires strictly 6 unique dimensions in EvaluationSaveSchema
      ---
      duration_ms: 10.674813
      type: 'test'
      ...
    1..2
ok 3 - Admin Mutation Zod Guards
  ---
  duration_ms: 14.334513
  type: 'suite'
  ...
# node:internal/modules/cjs/loader:1430
#   const err = new Error(message);
#               ^
# Error: Cannot find module '../src/lib/scoring/confidence'
# Require stack:
# - /home/antigravity/rafamcf-pixel/Painhunter/tests/confidence.test.ts
#     at node:internal/modules/cjs/loader:1430:15
#     at nextResolveSimple (/home/antigravity/rafamcf-pixel/Painhunter/node_modules/tsx/dist/register-CoShJPhK.cjs:22:6471)
#     at /home/antigravity/rafamcf-pixel/Painhunter/node_modules/tsx/dist/register-CoShJPhK.cjs:22:4616
#     at /home/antigravity/rafamcf-pixel/Painhunter/node_modules/tsx/dist/register-CoShJPhK.cjs:22:2934
#     at resolveTsPaths (/home/antigravity/rafamcf-pixel/Painhunter/node_modules/tsx/dist/register-CoShJPhK.cjs:22:6223)
#     at /home/antigravity/rafamcf-pixel/Painhunter/node_modules/tsx/dist/register-CoShJPhK.cjs:22:6712
#     at I._resolveFilename (file:///home/antigravity/rafamcf-pixel/Painhunter/node_modules/tsx/dist/register-BY6L5-Vh.mjs:2:19410)
#     at defaultResolveImpl (node:internal/modules/cjs/loader:1040:19)
#     at defaultResolve (node:internal/modules/cjs/loader:1075:31)
#     at nextStep (node:internal/modules/customization_hooks:189:26) {
#   code: 'MODULE_NOT_FOUND',
#   requireStack: [
#     '/home/antigravity/rafamcf-pixel/Painhunter/tests/confidence.test.ts'
#   ]
# }
# Node.js v22.23.5
# Subtest: tests/confidence.test.ts
not ok 2 - tests/confidence.test.ts
  ---
  duration_ms: 989.121721
  type: 'test'
  location: '/home/antigravity/rafamcf-pixel/Painhunter/tests/confidence.test.ts:1:1'
  failureType: 'testCodeFailure'
  exitCode: 1
  signal: ~
  error: 'test failed'
  code: 'ERR_TEST_FAILURE'
  ...
# Subtest: PainHunter Domain Invariants
    # Subtest: enforces strictly 6 DNA dimensions and exact 14 target markets
    ok 1 - enforces strictly 6 DNA dimensions and exact 14 target markets
      ---
      duration_ms: 2.056451
      type: 'test'
      ...
    # Subtest: rejects 7th DNA dimension or duplicate dimensions in Zod schema
    ok 2 - rejects 7th DNA dimension or duplicate dimensions in Zod schema
      ---
      duration_ms: 8.232766
      type: 'test'
      ...
    # Subtest: rejects javascript: URLs and accepts https:// URLs
    ok 3 - rejects javascript: URLs and accepts https:// URLs
      ---
      duration_ms: 1.151836
      type: 'test'
      ...
    # Subtest: enforces exact sample_slot pairing (1 or 2 only)
    ok 4 - enforces exact sample_slot pairing (1 or 2 only)
      ---
      duration_ms: 2.369727
      type: 'test'
      ...
    1..4
ok 5 - PainHunter Domain Invariants
  ---
  duration_ms: 15.850875
  type: 'suite'
  ...
# Subtest: DNA Scoring Engine
    # Subtest: computes equal-weighted average when all 6 dimensions are scored
    ok 1 - computes equal-weighted average when all 6 dimensions are scored
      ---
      duration_ms: 5.184932
      type: 'test'
      ...
    # Subtest: flags preliminary score when 1–2 dimensions lack data
    ok 2 - flags preliminary score when 1–2 dimensions lack data
      ---
      duration_ms: 0.408545
      type: 'test'
      ...
    # Subtest: refuses to publish an overall score when 3+ dimensions lack data
    ok 3 - refuses to publish an overall score when 3+ dimensions lack data
      ---
      duration_ms: 0.395446
      type: 'test'
      ...
    # Subtest: detects aging sources older than 18 months
    ok 4 - detects aging sources older than 18 months
      ---
      duration_ms: 0.881824
      type: 'test'
      ...
    1..4
ok 6 - DNA Scoring Engine
  ---
  duration_ms: 7.827515
  type: 'suite'
  ...
# Subtest: Commercial Access & Exact 2 Sample Rules
    # Subtest: allows guests to open only sample slots 1 and 2
    ok 1 - allows guests to open only sample slots 1 and 2
      ---
      duration_ms: 0.5817
      type: 'test'
      ...
    # Subtest: restricts guest comparison strictly to the 2 public samples
    ok 2 - restricts guest comparison strictly to the 2 public samples
      ---
      duration_ms: 0.598512
      type: 'test'
      ...
    # Subtest: validates exact 2 public sample slots
    ok 3 - validates exact 2 public sample slots
      ---
      duration_ms: 0.374937
      type: 'test'
      ...
    1..3
ok 7 - Commercial Access & Exact 2 Sample Rules
  ---
  duration_ms: 1.912389
  type: 'suite'
  ...
# Subtest: Deterministic Requirement Finder Matching
    # Subtest: matches by country, budget, industry, type, and keywords with plain-English reasons
    ok 1 - matches by country, budget, industry, type, and keywords with plain-English reasons
      ---
      duration_ms: 1.979977
      type: 'test'
      ...
    # Subtest: filters hallucinated AI URLs against retrieved source list
    ok 2 - filters hallucinated AI URLs against retrieved source list
      ---
      duration_ms: 1.424719
      type: 'test'
      ...
    1..2
ok 8 - Deterministic Requirement Finder Matching
  ---
  duration_ms: 3.579222
  type: 'suite'
  ...
1..8
# tests 21
# suites 7
# pass 20
# fail 1
# cancelled 0
# skipped 0
# todo 0
# duration_ms 1094.820079
```

---

## 3. Expected vs. Actual Result

| Check | Expected (Phase 1 TDD RED) | Actual | Match? |
| :--- | :--- | :--- | :---: |
| `tests/admin.test.ts` | 7/7 pass | 7/7 pass | **Yes** |
| `tests/core.test.ts` | 13/13 pass | 13/13 pass | **Yes** |
| `tests/confidence.test.ts` | Fail with `MODULE_NOT_FOUND` for `../src/lib/scoring/confidence` (not implemented yet) | `Error: Cannot find module '../src/lib/scoring/confidence'` (`exitCode: 1`) | **Yes** |
| Existing source/config files | 0 modified | 0 modified | **Yes** |

---

## 4. Blockers & Safety Confirmation

- **Blockers:** None for Phase 2a/2b/3. Note: individual assertions inside `tests/confidence.test.ts` will execute for the first time in **Phase 3** once `src/lib/scoring/confidence.ts` exists (module-load RED is expected in Phase 1).
- **Safety boundaries upheld:** Zero Supabase connection, zero Docker SQL / migrations run, `R4` deferred, all 16 dossiers remain drafts, Sample Slots 1 & 2 inactive, **`\$0`** paid services/APIs, zero commits/pushes to `rafamcf-pixel/Painhunter`, and all prior audit/plan reports preserved unchanged.
