# Project Brief — Merit Aid Finder

A briefing for Claude Cowork (or any agent) picking this project up to **test, analyze, and improve** it. Read this first; it explains what the project is, how it's built, what's uncertain, and where to focus.

This doc absorbed the former `GOTCHAS.md` (§9). It also absorbed `FORMULAS.md` once — **that no longer holds.** `FORMULAS.md` exists again and is the system of record for the arithmetic; `CLAUDE.md` requires it to be updated in the same change that alters a formula. §5–§6 here are the narrative version and must not contradict it. For *what's left to do*, see `PROJECT_STATE.md` — §5 for the phases, §9 for deferred items.

| | |
|---|---|
| §1 | [What the project is](#1-what-the-project-is) |
| §2 | [IMPORTANT context — this is a reconstruction](#2-important-context--this-is-a-reconstruction) |
| §3 | [Architecture](#3-architecture) |
| §4 | [The data](#4-the-data) |
| §5 | [Metrics & scoring](#5-metrics--scoring) |
| §6 | [Scoring status — resolved and still open](#6-scoring-status--resolved-and-still-open) |
| §7 | [API contract](#7-api-contract) |
| §8 | [How to run](#8-how-to-run) |
| §9 | [Environment gotchas](#9-environment-gotchas) |
| §10 | [Known gaps, risks & things to verify](#10-known-gaps-risks--things-to-verify) |
| §11 | [Suggested tasks](#11-suggested-tasks) |
| §12 | [Where to change things](#12-where-to-change-things) |
| §13 | [File map](#13-file-map) |

---

## 1. What the project is

**Merit Aid Finder** helps middle-class families (household income ~$75k–$110k) find 4-year colleges that offer the best *all-around value* — generous institutional grant aid relative to a high sticker price, balanced against affordability and graduation outcomes.

The core insight: some colleges have scary sticker prices but give large institutional grants, so the price a family actually pays can be lower than at a "cheaper" school. This app surfaces those hidden deals from official U.S. Department of Education **IPEDS** data — 2022-23 for everything institutional, 2021-22 for every dollar figure, because IPEDS publishes student financial aid a year behind — ranks colleges by a composite value metric, and visualizes the trade-offs. It has **no AI feature**: the RAG panel that answered over "mission statements" was removed in Phase 3.5, because IPEDS has published no mission file since 2007 and the one in this repo was sample-generator output.

Audience/context: this began as a student data project (a Python pipeline) and was rebuilt as a web app.

---

## 2. IMPORTANT context — this is a reconstruction

This codebase is a **from-scratch functional reconstruction** that matches the *observable behavior* of a deployed reference app (same API endpoints, same data schema, same charts, same described scoring). It is **not** the original author's source code — that was never available. Practical implications for you:

- The **scoring formulas** in `backend/app/scoring.py` are a best-effort reconstruction from the app's on-screen descriptions. They are plausible and self-consistent but may differ from the original's internal weighting. **Treat scoring as a prime candidate for verification and improvement.**
- Anywhere behavior is inferred rather than confirmed, prefer making it correct and well-documented over matching an unknown original.

See `ANALYSIS.md` and `observed-api-contract.md` for what was actually observed on the reference app.

---

## 3. Architecture

```
frontend/  React + Vite + Plotly single-page app (Financial Dashboard theme)
backend/   FastAPI (Python) — data pipeline, scoring, JSON API
deploy/    Terraform (GCP: VPC, GKE, Artifact Registry, Cloud Storage) + K8s manifests
docker-compose.yml   runs frontend + backend together locally
```

- **Frontend** calls same-origin `/api/*`. In dev, Vite proxies to the backend; in prod, nginx proxies to the backend service.
- **Backend** loads **6** IPEDS CSVs, cleans + merges them on `UNITID`, computes metrics, and serves ranked results. There is no vector index and no model: the mission-statement retrieval was removed in Phase 3.5 along with its data file.
- **Deployment target** is GCP (GKE behind a Google Cloud Load Balancer), mirroring the reference app.

### Key backend files
- `app/data.py` — load, clean (IPEDS missing-value sentinels −1/−2/−3/−9 → NaN), filter to 4-year degree-granting, merge the 6 files, build the analysis table.
- `app/scoring.py` — all derived metrics and the ranking/filtering logic. **Audit here.**
- `app/merit_policy.py` — the curated need-only roster and the `MERIT_POLICY` column. The one thing IPEDS cannot tell us; see §5.1.
- `app/education.py` — percentile breakpoints + histograms for the education section, so the browser can re-score a hypothetical college without a request per slider drag.
- `app/main.py` — the `/api/*` endpoints.
- `scripts/make_sample_data.py` — generates 7 realistic sample CSVs so the app runs without the real dataset.

### Key frontend files
- `src/education/glossary.js` — the plain-English definitions. Deliberately terse; each term is one line of *what*, one of *how*, one of the mistake people make with it.
- `src/education/valueScore.js` — the Value Score, re-derived in the browser from the shipped breakpoints. **Mirrors `scoring.add_metrics()` — change them together.**
- `src/components/Sandbox.jsx` — "Build a College": drag the inputs, watch the ranking move.
- `src/components/TradeOffs.jsx` — the parallel-coordinates chart, hand-built from scatter traces because Plotly's `parcoords` exposes no line width, no per-series colour and no legend. **Only three hues clear the all-pairs colour gates**, so the top three are coloured and identity for everything else comes from the legend's hover-to-isolate.
- `src/components/Explain.jsx` / `DistStrip.jsx` — the inline `?` affordance and its distribution strip.
- `src/components/Compare.jsx` — two colleges, metric by metric.
- `src/components/MeritNote.jsx` — the §5.1 disclosure, rendered above the charts.

---

## 4. The data

### The 6 IPEDS files

Placed in `backend/data/` with **exact** names, and listed in `app/config.py` (`FILES`):

| File | Survey year | Supplies |
|---|---|---|
| HD2022.csv | 2022-23 | College directory + filter (name, state, control, level) |
| SFA2122.csv | **2021-22** | Avg institutional grant (`IGRNT_A`) + net price (`NPT442` private / `NPIS442` public) |
| IC2022_AY.csv | 2022-23 | Sticker price / cost-of-attendance components (`TUITION2`, charges) |
| ADM2022.csv | 2022-23 | SAT 75th percentile scores |
| DRVADM2022.csv | 2022-23 | Admissions rate (`DVADM01`) |
| DRVGR2022.csv | 2022-23 | Graduation rate (`GBA4RTT`) |

Six, not seven. `IC2022Mission.csv` was removed in Phase 3.5 — it has never existed in
IPEDS and the copy here was sample-generator output. See §9 Data.

The app runs on generated **sample data** out of the box; real IPEDS files drop in by the same names.

### Columns the app reads

| Column | Meaning | Source file |
|---|---|---|
| `TUITION2` | Tuition sticker (in-state/published) | IC2022_AY.csv |
| `CHG4AY3`, `CHG5AY3` | Room & board / other charge components | IC2022_AY.csv |
| `COA` | Total sticker (cost of attendance) — **derived**, see §5 | IC2022_AY.csv |
| `IGRNT_A` | Average institutional grant per student | SFA2122.csv |
| `NET_PRICE_MID` | Net price, $75k–$110k band — **derived**, coalesces `NPT442` (private) and `NPIS442` (public), see below | SFA2122.csv |
| `ADMISSIONS_RATE` | Admit rate (IPEDS `DVADM01`) | DRVADM2022.csv |
| `GRAD_RATE` | 4-year graduation rate (IPEDS `GBA4RTT`) | DRVGR2022.csv |
| `SATVR75`, `SATMT75` | SAT 75th percentile, verbal + math | ADM2022.csv |

### Cleaning applied first (`data.py`)

- **Net price is coalesced from two variables.** IPEDS splits it into `NPT442` (private institutions) and `NPIS442` (public, in-state). The two share an identical dictionary title and are mutually exclusive, so reading `NPT442` alone looks correct while silently dropping **726 of 1907** public universities. `data.net_price()` combines them. See §6 Resolved.
- IPEDS missing sentinels `-1, -2, -3, -9` → `NaN`. In the real 2022-23 files **no negative sentinels appear** in any column this app reads — IPEDS leaves those cells blank — so this replacement is inert for this dataset. Kept for other years/columns.
- Universe filter: `ICLEVEL == 1` **and** `HDEGOFR1 >= 3` (4-year, degree-granting).
- All 6 files joined on `UNITID` (left joins onto the directory table).
- Rows missing **any** of `TUITION2`, `IGRNT_A`, `NET_PRICE_MID` are dropped — no financial basis to analyze.
- `ADMISSIONS_RATE` and `GRAD_RATE` are divided by 100 **by declaration**, from `config.RATE_COLUMNS`, because each variable's IPEDS dictionary entry says it is a percentage. `load_rates()` converts and then **verifies the result lands in 0..1**, raising if not. This replaced a `max > 1.5` heuristic in Phase 3 — that test read the data to decide what the data meant, and 7.4% of `GBA4RTT` values are already ≤ 1.5, so a filtered subset could have been left 100× too low with no error. See §6 Resolved and `FORMULAS.md` §7.

> **Column-name case matters.** `data.py` uppercases headers only for `HD2022`; the other five files are read with exact uppercase column names and will raise `KeyError` if the real headers differ. Verify before swapping in real data. `_read()` strips a UTF-8 BOM from every header and `_resolve()` matches filenames case-insensitively — both ported from the Phase 7 branch, which hit `HD2023.csv` shipped alongside `adm2023.csv` in one IPEDS archive.

---

## 5. Metrics & scoring

The definitive reference for every number the app computes. All of it lives in `backend/app/scoring.py` (metrics + ranking) and `backend/app/data.py` (inputs). **If you change a formula, update this section in the same turn.**

> **Status:** these formulas are a *reconstruction* of the reference app's described behavior, not a verified copy of an original implementation. They are internally consistent and defensible, but "matches the original" is unproven. §6 lists what is still open.

### COA (total sticker)

```
COA = TUITION2 + CHG4AY3 + CHG5AY3     # summed with min_count=1
COA = TUITION2                          # fallback if charge columns absent
COA_COMPLETE = every charge component used to build COA was present
```

`min_count=1` means the sum is non-NaN if *at least one* component exists — so a college with tuition but no room/board figure still gets a COA, equal to tuition alone. That understates its sticker and therefore understates its Discount and inflates its Aid Share, which is why `COA_COMPLETE` is false for it and `incomplete_coa` is flagged. See §6.

### The metrics

All computed in `add_metrics()`.

**Discount**
```
DISCOUNT = COA - NET_PRICE_MID
```
Dollars the sticker price overstates what a middle-income family actually pays. Bigger = better deal. This is what the dumbbell chart draws.

**MGI — grant ÷ tuition** *(the original brief called this the "Merit Generosity Index")*
```
MGI = IGRNT_A / TUITION2
```
The original project's metric. Grant relative to **tuition only**. Used by the `mgi_at_least_median` filter, not by Value Score.

> ⚠️ **It does not measure merit.** `IGRNT_A` is *total* institutional grant aid — need-based and merit awards added together — and no IPEDS variable splits them (verified across all 663 columns of `SFA2122` — 331 variables, each paired with its `X` imputation flag, plus `UNITID`). Both `MGI` and `AID_SHARE` therefore measure **generosity**, not merit. The UI labels this "Grant ÷ Tuition" for exactly that reason. See §5.1.

**Aid Share**
```
AID_SHARE = IGRNT_A / COA
```
Grant relative to the **full** sticker. The headline generosity measure, and the generosity input to Value Score.

> Note the denominators differ: `MGI` divides by tuition, `AID_SHARE` by total COA. Both are reported; they are not interchangeable and `AID_SHARE` is always the smaller of the two when charge components exist.

**Net Price Ratio**
```
NET_PRICE_RATIO = NET_PRICE_MID / COA
```
Fraction of sticker the family still pays. **Lower is better.**

### Value Score (0–100) — the primary ranking metric

```
affordability = percentile_rank(NET_PRICE_MID, higher_is_better=False)
quality       = percentile_rank(GRAD_RATE,     higher_is_better=True)
generosity    = percentile_rank(AID_SHARE,     higher_is_better=True)

VALUE_SCORE = (affordability + quality + generosity) / 3 * 100
```

- `percentile_rank` is pandas `Series.rank(pct=True)`; for "lower is better" it returns `1 - rank`.
- Three components, **equal weight** (⅓ each). Weights are hard-coded, not configurable.
- **Scope:** percentiles are computed over the *entire cleaned dataset*, before any user filter is applied. So a Value Score of 90 means "top 10% of all 4-year colleges", not "top 10% of the colleges currently shown". This is deliberate — scores stay stable as the user moves the filters — but it surprises people.
- **A missing component makes the college unscoreable**, and `rank_and_filter()` excludes it (see the ranking order below). It is not imputed and not scored on the components that happen to be present — see §6 Resolved for why.

**Legacy Score**
```
COMPOSITE_LEGACY = (MGI + GRAD_RATE) / NET_PRICE_RATIO
```
The original assignment's composite, retained for comparison only. Never used for ranking. Note it is **not** a faithful reproduction of the original: the original divided by a tuition-based ratio, whereas `NET_PRICE_RATIO` here is COA-based. Unbounded and heavily skewed — don't treat it as comparable to Value Score.

### Filtering & ranking order

`rank_and_filter()` applies steps **in this order** — the order matters:

1. Drop rows missing `COA`, `NET_PRICE_MID`, or `IGRNT_A`.
2. Drop rows with no `VALUE_SCORE` (any of the three components missing). These are excluded unconditionally — independent of `exclude_flagged` — because an unscoreable college cannot be ranked honestly.
3. `NET_PRICE_MID <= max_net_price` (default 25000).
4. If `mgi_at_least_median`: keep `MGI >= median(MGI)`, where the median is taken over the **whole cleaned dataset**, so the threshold does not move when the user changes the other filters.
5. If `exclude_flagged`: keep only rows where `RISK_FLAGS == ""`.
6. Sort by `VALUE_SCORE` descending; assign `RANK` starting at 1.
7. Truncate to `top_n` (default 20).

**Defaults** (`config.DEFAULTS`, echoed by `/api/meta`): `max_net_price=25000`, `mgi_at_least_median=True`, `top_n=20`, `exclude_flagged=True`.

### Data-quality bookkeeping

Three columns, split by whether the missing field actually affects the result:

- `COMPONENTS_USED` — which inputs were present for that row.
- `RISK_FLAGS` — problems that make the **ranking** untrustworthy: `incomplete_coa`, `no_grad_rate`. `exclude_flagged` gates on this column and nothing else.
- `DATA_GAPS` — missing fields that affect **display only**: `no_sat`, `no_admit_rate`. These never remove a college from the ranking.

In practice `no_grad_rate` can never appear on a *returned* row, because step 2 drops unscoreable rows before step 5 — so `exclude_flagged` is gated by `incomplete_coa` alone. The flag still counts in `/api/meta`'s `flagged_count`, which is computed over the whole dataset.

### 5.1 Merit aid vs institutional aid — the app's central caveat

**The problem.** `IGRNT_A` is one figure covering *all* grant money an institution awards: need-based and merit combined. All 663 columns of `SFA2122` were searched; no variable splits them, and NCES does not require institutions to report the split. Yet the app is named for merit aid and its headline metric was called the *Merit* Generosity Index.

**Why it matters.** The two kinds of aid work by opposite mechanisms. Need-based aid is awarded on the family's finances; merit aid is awarded on the student's record. A college can be extremely generous and still offer nothing a strong student can *earn*. Measured against the live rankings, **11 of the top 23 colleges award no merit aid at all** — Stanford, Williams, MIT, Princeton, Yale, Columbia, Caltech, Colby, Harvard, Duke, Dartmouth.

**What is and isn't wrong.** The rankings and net prices are correct — for a $75–110k family, Stanford's net price really is about $7,332. The *attribution* was wrong, and that is what broke actionability: a family hunting for scholarships they could win was being pointed at colleges where no such scholarship exists.

**What was done** (2026-10-28):

1. **Relabelled honestly.** Every user-facing "merit" claim on a generosity metric is gone. The sidebar filter reads "Grant ÷ Tuition ≥ median"; `/api/meta` carries `metric_notes` so the correction travels with the data; a disclosure panel sits above the charts. The wire field stays `MGI` for contract compatibility.
2. **Per-institution CDS sourcing** — `backend/app/merit_policy.py`, keyed on UNITID. Adds `MERIT_POLICY` (`need_only` / `awards_merit` / `unknown`), `MERIT_POLICY_YEAR`, `MERIT_POLICY_STATUS` and the opt-in `exclude_no_merit` filter. This began as a hand-compiled list of 26 institutions "that publicly award no merit scholarships"; reading all 26 against their own CDS H2A line n proved **5 of them wrong**, Stanford at rank 1 among them, so the list was replaced by verified records with provenance.

**The invariants** (pinned by `backend/tests/test_merit_policy.py`):

- **`unknown` is not a claim.** It means *unchecked*, or checked and unreadable. The column is a string rather than a bool precisely so there is no value that could be read as "offers merit aid" — 24 of 1,907 are resolved and a `False` on the other 1,883 would convert a known gap into an invented answer. `MERIT_POLICY_STATUS` separates the 32 we attempted and could not read from the 1,851 nobody has looked at.
- **The flag touches no score.** It is a fact about the college, not a measurement of it, so it belongs in neither `RISK_FLAGS` nor `DATA_GAPS` and never moves a ranking.
- **The filter is opt-in.** Defaulting it on would imply the other **1,883** colleges had been checked and cleared (1,907 minus the 24 resolved — the old figure of 1,881 was 1,907 minus the 26-entry hand roster that Phase 4 replaced).

**Status: provisional.** The list is compiled from well-documented institutional policy, *not* yet verified line-by-line against each institution's current Common Data Set. Verify before treating `need_only` as authoritative.

**The real fix** is CDS **section H2A**, which splits need-based from non-need-based institutional aid per institution. There is no bulk download, so covering all 1,907 is a scraping project — planned as Phase 4 in `PROJECT_STATE.md`.

---

## 6. Scoring status — resolved and still open

### Resolved (2026-10-28)

- **Unscoreable colleges were ranked, not excluded.** `Series.add(other, fill_value=np.nan)` was a no-op, so a college missing `GRAD_RATE` scored `NaN` and sorted last silently. Now `rank_and_filter()` drops rows without a `VALUE_SCORE` outright. Two alternatives were rejected deliberately: *partial averaging* (scoring on the components present) rewards non-reporting, because the missing field is almost always the graduation rate that would have pulled a cheap, generous school down; and *median imputation* (what the original pipeline did via `fillna`) credits a college with outcomes it never reported, letting it outrank one that reported honestly.
- **Median MGI was computed post-filter.** It now uses the whole cleaned dataset. The old behavior took the median of the net-price-filtered subset, which (a) moved the bar whenever the user changed the slider and (b) set it far above "more generous than typical", because low net price is largely *caused* by large grants. On a test fixture the post-filter median was 0.691 against a dataset median of 0.596.
- **`exclude_flagged` dropped colleges over fields that don't affect the score.** `RISK_FLAGS` now holds only scoring-relevant problems (`incomplete_coa`, `no_grad_rate`); `no_sat` and `no_admit_rate` moved to a new `DATA_GAPS` column. Neither feeds Value Score, so neither removes a college from the ranking any more. On the reference app 1352 of 1907 colleges were flagged while SAT coverage was only 985, meaning the default view was likely discarding most of the dataset — and hiding good-value colleges — for cosmetic reasons. Confirmed on a gapped fixture: **11 of the top 20 colleges were missing SAT data and would previously have been dropped.**
- **`COA_COMPLETE` was always true.** It tested `COA.notna()`, but COA is built with `min_count=1` and falls back to tuition, so it was never null and `incomplete_coa` never fired. It now means *every* charge component was present. Without this, splitting the flags would have left `exclude_flagged` with nothing to do.
- **`/api/meta` reported a median the filter doesn't use.** It exposed `median_aid_share` (grant ÷ COA) while `mgi_at_least_median` applies a median of `MGI` (grant ÷ tuition). `median_mgi` is now reported alongside it, plus `data_gap_count` and `unscoreable_count`.

- **Net price dropped every public university.** The app read `NPT442` only, which covers private institutions; `NPIS442` carries the public (in-state) figure. Both have the same dictionary title, so nothing about the data looks wrong — the universe is just half missing. Coalescing the two reproduces the reference app's `colleges_in_dataset` (1907) and `sat_coverage` (985) **exactly**, from 1181/605 before. For a tool about affordability for middle-income families, publics were the wrong half to lose.

All six are covered by `backend/tests/test_scoring.py`.

### Resolved (2026-11-10, Phase 3)

Measurements, candidate comparisons and accepted trade-offs live in **`FORMULAS.md`**,
created by this phase — `CLAUDE.md` had always referenced it but it did not exist.

- **COA vs net price comparability — closed.** The two were never apples-to-apples:
  the hand-summed `TUITION2 + CHG4AY3 + CHG5AY3` omitted required fees and on-campus
  other expenses, and measured 2022-23 charges against a 2021-22 net price. It put
  **459 of 1,907 colleges (24%) at a negative discount** — net price above their entire
  cost of attendance, impossible by definition.

  The fix was *not* `DRVIC2022`, which the plan had assumed. IPEDS defines net price as
  *total cost of attendance − average grant and scholarship aid* for one cohort, and
  publishes that average grant for the **same** cohort, band and year (`GIS4A42`
  public / `GRN4A42` private). Adding it back recovers the exact basket:
  `COA = NET_PRICE_MID + BAND_GRANT`. Comparable by construction, not by assumption.

  Verified against an independent reconstruction of IPEDS' own weighted formula from
  the 2021-22 charge columns and living-arrangement counts: **1,543 of 1,544 agree to
  under \$1, median difference \$0**. Negative discounts **459 → 0**, coverage still
  1,907, `incomplete_coa` retired.

  *Accepted trade-off:* COA is a cohort-weighted basket, not an on-campus published
  sticker — about 6% under `CINSON`. The UI says "Total Cost of Attendance" for that
  reason. `DISCOUNT` is now identically the published band grant.

- **Percent-scaling heuristic — replaced.** `config.RATE_COLUMNS` declares each rate
  column's unit from its dictionary entry, and `load_rates()` verifies the converted
  values land in 0..1 and raises otherwise. The old `max > 1.5` test fired correctly on
  the full universe but read the data to decide what the data meant; 7.4% of `GBA4RTT`
  values are already ≤ 1.5, so a filtered subset could have been left 100× too low
  silently.

- **Equal weighting — tested, and kept, but it is not neutral.** Each component carries
  a near-identical share of variance (32.1 / 34.9 / 33.0%), yet influence on the final
  ordering is very unequal: Spearman against the final score is **+0.107**
  affordability, +0.667 graduation, **+0.803** generosity. Affordability correlates
  *negatively* with the other two (−0.447, −0.234) so it largely cancels, while
  graduation and generosity reinforce (+0.510). **Pre-existing** — the old COA gave
  +0.152 / +0.615 / +0.797. The top 20 is robust to moderate reweighting (15–18 of 20
  retained at ×2 / ×0.5) but not to single-component scoring (2–12 retained), so the
  blend is real rather than one component in disguise.

- **Weights are configurable.** `config.VALUE_WEIGHTS`, overridable per deployment by
  env var, normalised to sum to 1, and reported through `/api/meta` as `value_weights`.

### Still open

Nothing in scoring. One **accepted limitation** is now recorded with its size measured
rather than left implicit:

- **`AID_SHARE` divides two different cohorts.** `IGRNT_A` is institution-only, all
  incomes, averaged over grant recipients; the `BAND_GRANT` inside `COA` is all-source,
  $75k–$110k, averaged over the whole Title IV band. SFA2122 publishes no variable that
  is both institution-only *and* band-specific — all 331 substantive variables were
  checked (the file's 663 columns are those plus one `X` imputation flag each, plus
  `UNITID`), and none mentions need, non-need or merit. Institution-only aid exceeds all-source aid at **527 of 1,907
  colleges (27.6%)**, which is impossible if the cohorts matched, so that is a lower
  bound on the disagreement. Using `BAND_GRANT` instead would be cleaner but would
  measure federal and state generosity rather than the college's own. `FORMULAS.md` §4.

Two items are tracked elsewhere and are **not** scoring questions:

- Splitting merit aid from need-based aid — `PROJECT_STATE.md` Phase 4, deferred by
  decision. `IGRNT_A` conflates them and IPEDS publishes no split.
- Merit-aid sourcing — `PROJECT_STATE.md` Phase 4, closed 2026-11-17. CDS-sourced
  across the default top 50 (50 attempted, 23 resolved); 24 of 1,907 dataset-wide, with
  provenance; a full crawl was measured and recommended against (38% end-to-end success
  on the 26 best-documented institutions in the country).

---

## 7. API contract

- `GET /api/meta` — dataset stats (including `median_mgi`, the threshold `mgi_at_least_median` actually applies), default filter values, and the list of toggleable data dimensions.
- `GET /api/colleges?max_net_price=&mgi_at_least_median=&top_n=&exclude_flagged=` — ranked shortlist; each row has **27** fields, pinned by `test_api_row_schema_is_additive_only` (see `observed-api-contract.md`).
- `GET /api/merit-policy` — the per-institution CDS records and their coverage.
- `GET /api/education/distributions` — 101 percentile breakpoints for the browser-side sandbox.
- `GET /api/health` — liveness.

**Five endpoints, not seven.** `GET /api/rag/status` and `POST /api/rag/query` were removed in Phase 3.5 and `/api/rag/*` now returns 404; `test_the_removed_rag_endpoints_stay_removed` asserts it stays that way.

---

## 8. How to run

**Docker (whole stack):**
```bash
cd merit-aid-app/backend && pip install -r requirements.txt && python scripts/make_sample_data.py && cd ..
docker compose up --build     # → http://localhost:8080
# No .env, no API key, no secret — the only consumer of one was the removed RAG panel.
```

**Direct:**
```bash
cd backend && pip install -r requirements.txt && python scripts/make_sample_data.py
uvicorn app.main:app --reload          # http://localhost:8000
cd ../frontend && npm install && npm run dev   # http://localhost:5173
```

**Tests:**
```bash
cd backend && pip install -r requirements.txt -r requirements-dev.txt
pytest                                 # 90 tests, no data files needed
ruff check .                           # lint; config in backend/ruff.toml
python scripts/smoke_test.py           # boots real uvicorn over sample data
```
The suite builds its fixtures in memory, or reads the synthetic CSVs in `backend/tests/fixtures/`, rather than reading `backend/data/` — the generated sample data has no missing values and so exercises none of the flag/degradation logic. Don't "fix" a test by pointing it at the real CSVs.

> **Windows + old PowerShell:** `&&` is rejected — run the commands one per line. See §9.

---

## 9. Environment gotchas

Things that have actually broken this project, and the fix. Check here before debugging a setup problem from scratch. Local machine: **Windows**, project at `C:\Users\amatu\Downloads\merit-aid-app`.

### Windows / PowerShell

**`&&` is not a valid statement separator.** The installed PowerShell predates `&&` support, so chained commands fail with `The token '&&' is not a valid statement separator in this version`.

Run them one per line:
```powershell
cd backend
pip install pandas numpy
python scripts/make_sample_data.py
cd ..
docker compose up --build
```
(`;` also works as a separator, but it ignores failures — one-per-line is safer.)

### Python versions

Re-measured 2026-11-28; all three figures this section used to carry were wrong.

**Local `python` is 3.14.3; the project targets 3.12.** The old warning here was that
`pip install -r requirements.txt` died compiling **scikit-learn**. That is moot:
scikit-learn was only ever needed for the RAG index, and `requirements.txt` is now
`fastapi`, `uvicorn[standard]`, `pandas`, `numpy` — four packages with wheels
everywhere.

What does still bite: **3.14 has no pytest installed**, so `python -m pytest` fails with
`No module named pytest`. Use the venv.

**`backend/myenv/` is a Python 3.12.10 venv** — the project's target version, not a
stale one. It is gitignored and holds `pandas`, `numpy`, `fastapi`, `pytest` and `ruff`,
so it is the right interpreter for the suite and for uvicorn:
```powershell
backend\myenv\Scripts\python.exe -m pytest
backend\myenv\Scripts\python.exe -m ruff check .
```
Docker builds on `python:3.12-slim`.

### Docker

**Docker Desktop must be running before any `docker` command.** Otherwise:
```
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
```
That is not a project error — open Docker Desktop, wait for the whale icon to report running (~30s), then retry.

**`frontend/nginx.conf` is required by the frontend image.** It has gone missing once (lost in a cleanup) and the build failed with:
```
COPY nginx.conf /etc/nginx/conf.d/default.conf: "/nginx.conf": not found
```
If you see that, the file is absent — recreate it. It serves the built SPA and proxies `/api/` to `http://backend:8000`. `frontend/.dockerignore` went missing the same way.

**The large-bundle warning on build is expected** — Plotly is ~4.8 MB minified (1.4 MB gzipped). Not an error; cosmetic only.

**`docker compose up --build` is for local development, not production.** It builds the same images you'd deploy, which makes it a good rehearsal, but it runs only on this machine with no load balancer or scaling. Production is the Terraform + GKE path in `DEPLOYMENT.md`.

### Ports

| Service | URL |
|---|---|
| Frontend (Docker) | http://localhost:8080 |
| Backend API | http://localhost:8000 |
| Frontend (Vite dev) | http://localhost:5173 |

In Docker the frontend proxies `/api` to the backend container by service name (`backend:8000`). In Vite dev mode the proxy is configured in `vite.config.js`. Either way the browser only ever calls same-origin `/api/*` — don't hard-code `localhost:8000` in frontend code.

### Data

**The 6 IPEDS filenames are exact.** Drop them in `backend/data/`:
```
HD2022.csv  SFA2122.csv  IC2022_AY.csv  ADM2022.csv
DRVADM2022.csv  DRVGR2022.csv
```
Six, not seven: `IC2022Mission.csv` was removed in Phase 3.5 — it never existed in IPEDS and the copy in this repo was sample-generator output.

A missing file raises `data.DatasetUnavailable` naming the file and the directory — that error means a name mismatch, not corrupt data. So does a directory of files that are *found* but yield no usable rows (wrong release, renamed columns), which is reported with the row counts rather than surfacing later as a numpy error on an empty slice. The API answers both with **503** and the message; `/api/health` stays 200, because the process is fine and the data is not.

**`build_dataset()` is `lru_cache`d.** The dataset loads once per process, so swapping CSVs has **no effect until the backend restarts.** If your numbers don't change after replacing the data, that's why.

**`IC2022Mission.csv` does not exist.** IPEDS published `IC{year}Mission` for **2004–2007 only**; there is no 2022 equivalent anywhere in the catalog, and the only "mission" hits in the IC2022/HD2022 dictionaries are substrings of "admission". The reference app's claim to index official mission statements from this file therefore cannot be literally true. This repo's copy was sample-generator output, and **the feature that read it was deleted in Phase 3.5** rather than left running on fabricated text.

**Use the revised files.** IPEDS archives carry both provisional and revised releases (`adm2022.csv` and `adm2022_rv.csv`). Prefer `_rv` (revised September 2024). For the columns this app reads the counts are identical either way.

**Sample vs real data.** `scripts/make_sample_data.py` writes 300 synthetic colleges so the app runs without the real dataset. Sample data will produce plausible-looking but meaningless rankings — check which one you're on before drawing any conclusion from the output. Real files overwrite the samples (same names).

**Sample data cannot validate the pipeline.** It has no missing values, and its net price is constructed from the same components the app sums into `COA` — so it is circular with the formula it is meant to test. To exercise the flag paths, generate a dataset with realistic missingness.

### There is no AI feature — removed 2026-11-17

This section used to document the RAG panel's API key, its `sentence-transformers`
→ TF-IDF fallback, its dead-end on zero similarity and its startup index. **All of it
is gone.** `app/rag.py`, `backend/index/`, `IC2022Mission.csv` and both `/api/rag/*`
endpoints were deleted in Phase 3.5; `scikit-learn` and `sentence-transformers` are not
in `requirements.txt`; `/api/rag/*` returns 404 and a test keeps it that way.

Kept here because the *reason* outlives the code: the panel's only data source was
generated text, and presenting it beside real IPEDS figures was the worst bug this
project has had. `CLAUDE.md` §2 is the rule that came out of it.

The practical consequence for anyone picking this up: **the app needs no API key and the
deploy needs no secret.** `secretmanager.googleapis.com` is deliberately absent from
Terraform and there is no `secretKeyRef` in any manifest.

### Secrets & ignored paths

Never commit or log: `.env`, `backend/data/`, `backend/index/`, `backend/myenv/`,
`frontend/node_modules/`, `*.tfstate`, `tfplan*`. All are already in `.gitignore` — keep
it that way, and remember the repo is **public**. `backend/index/` no longer gets
generated, but the ignore rule stays. There is no `ANTHROPIC_API_KEY` in this project any
more; if one ever returns it comes from the environment or a Kubernetes secret, never
source.

### Git

**Only Claude Code commits.** Claude Cowork has equal file and console access but runs no git write commands, and Claude Code owns `.gitignore`, hooks, and CI config. See "Who works on this" in `HANDOFF.md`.

The repo exists and is pushed to github.com/HasanZaidi1980/merit-aid-app on `main`.

### Cloud — deployed and exercised since 2026-11-20

This used to read "nothing has been deployed yet." It has been live for eight days:
`https://merit-aid-finder.com/` on GKE with a Google-managed certificate, and
`http://136.81.186.158/` still serving as a certificate-free fallback. `DEPLOYMENT.md`
owns the steps; what the old warnings turned into:

- **The `emptyDir` problem was real and is solved by an init container**, which copies
  the six CSVs out of `gs://merit-aid-ipeds-2026/` on every pod start. A deleted backend
  pod comes back serving data — verified.
- **It bills continuously, and the figure is now measured, not modelled:** $17.71 over
  2026-11-01→27, about $2.53/day. Teardown is `kubectl delete -f deploy/k8s/` then
  `terraform destroy`, **never** a billing change — five-plus projects share that billing
  account.
- **Teardown order is still written from the resource graph, not from having run it.**
  Stated as untested in `DEPLOYMENT.md` and tracked in `PROJECT_STATE.md` §9.
- **The health check must point at an `/api/` path.** nginx's SPA catch-all answers 200
  for anything else, so a probe on `/` is green with the backend dead. This cost real
  time twice — once as a 502 on first deploy, once as an uptime check that could not
  fail.

---

## 10. Known gaps, risks & things to verify

1. **Scoring fidelity** — the Value Score/percentile logic is reconstructed; confirm it's statistically sound (NaN handling in percentile ranks, ties, whether equal weighting is defensible) and matches the intended definition. §6 tracks resolved vs open.
2. ~~**COA construction**~~ — **closed in Phase 3.** `COA` is no longer hand-summed: it is recovered from the identity IPEDS itself nets against, by adding the published average grant for the $75k–$110k Title IV cohort back onto that cohort's net price. Negative discounts went **459 → 0**. §6 has no open items left; `FORMULAS.md` §3 is the system of record.
3. **Reference app showed intermittent `502`s** on `/api/*` — still not reproduced under load against the reference app. The hypothesis was half right: **this** app's own 502 on `/api/*` came from the manifests, and Phase 8 fixed it with a `BackendConfig` health check on `/api/health` plus NEGs on a VPC-native cluster. See §9 Cloud and `PROJECT_STATE.md` **Phase 8** (Phase 7 is the IPEDS 2023-24 upgrade; this reference went stale when the phases were renumbered).
4. ~~**Test coverage is partial**~~ — **closed in Phase 6.** 90 tests now: `test_scoring.py`
   (scoring, the flag split, net-price coalescing), `test_phase3.py`, `test_merit_policy.py`,
   `test_data_pipeline.py` (the real `data.py` read path against synthetic fixture CSVs) and
   `test_api.py` (27 tests over all five endpoints, including malformed params). `ruff` and
   `pytest` run in CI on every push.
5. ~~**RAG fallback**~~ and ~~**the RAG feature has no real data source**~~ — both moot: the
   feature was deleted in Phase 3.5. The measurement that killed it is worth keeping, since
   it is the reason not to resurrect it from the 2007 file: `IC2007Mission` reaches only
   **36.2%** of the 2022 universe (690/1,907), skewed against publics (26.9% vs 41.5%
   private nonprofit), with just **36 of the top 100** by Value Score carrying any text.
6. **Frontend bundle is large** (Plotly, 4.8 MB / 1.4 MB gzipped). Fine for a demo; could be
   code-split. Deferred on purpose — `PROJECT_STATE.md` §9 carries the cost/benefit.
7. ~~**No error states in the UI**~~ — **closed in Phase 5** (2026-11-25). Both fetches now
   distinguish *nothing answered* from *answered and said no*, quote the server's own
   message and offer retry; a filter matching nothing says so separately. Verified on the
   live site by scaling the backend to zero.
8. ~~**Percentage scaling**~~ — **closed in Phase 3.** The `max > 1.5` heuristic is gone; scaling is declared per column from the dictionary and the result is verified into 0..1. §4 Cleaning and `FORMULAS.md` §7 have it.

---

## 11. Suggested tasks

Task *ideas*, not a sequenced plan — `PROJECT_STATE.md` owns the roadmap.

**Test**
- ~~Add a `pytest` suite for `scoring.py`~~ — done, `backend/tests/test_scoring.py`.
- ~~Extend it to `data.py` (load/merge/clean, sentinel handling, empty-result handling)~~ — done in Phase 6, `backend/tests/test_data_pipeline.py`, against the synthetic fixture dataset in `backend/tests/fixtures/`.
- ~~Add API tests (FastAPI `TestClient`) for all endpoints, including malformed query params~~ — done in Phase 6, `backend/tests/test_api.py`. The RAG half is moot: `/api/rag/*` was removed, and the test now asserts it stays removed.
- ~~Add a smoke test that boots the stack and hits `/api/health`, `/api/meta`, `/api/colleges`~~ — done in Phase 6, `backend/scripts/smoke_test.py`.

**Analyze**
- Validate the scoring statistically; report whether Value Score behaves sensibly across the real dataset (distribution, sensitivity to each component, correlation between Value Score and Legacy Score).
- Profile backend load time and the 502 risk; recommend probe/resource tuning.
- Review data cleaning against the real IPEDS schema for silent mismatches (column names, units, sentinels).

**Improve**
- Make scoring weights configurable and documented; expose them in `/api/meta`.
- Harden error handling and input validation on the API; return helpful messages instead of 500s.
- Add caching / precomputation so filtering is instant on the full dataset.
- Code-split the frontend bundle; add loading/empty/error states everywhere.
- Add CI (lint + tests) and a Makefile / task runner.

**Guardrails**
- Keep the API contract in `observed-api-contract.md` stable unless there's a clear reason to change it (the frontend depends on it).
- Don't commit real IPEDS data, Terraform state or plans (all already git-ignored). The repo is **public**: anything committed is visible permanently, including in history.
- No secret exists in this project any more — see §9. Don't reintroduce one casually.

---

## 12. Where to change things

| Change | File |
|---|---|
| Any formula, the weights, the ranking order | `backend/app/scoring.py` |
| Inputs, cleaning, COA construction, scaling | `backend/app/data.py` |
| Default filter values | `backend/app/config.py` (`DEFAULTS`) |
| Fields exposed by the API | `backend/app/main.py` (`ROW_FIELDS`) |
| The 6 expected filenames (e.g. a data-year upgrade) | `backend/app/config.py` (`FILES`) **and** `backend/scripts/make_sample_data.py` |

Changing `ROW_FIELDS` or renaming a column is a **breaking API change** — the frontend reads these names directly. See `observed-api-contract.md`.

Changing a formula means updating §5 in the same turn, and moving the entry in §6 if it resolves an open item.

---

## 13. File map

```
merit-aid-app/
  PROJECT_BRIEF.md          ← this file. Architecture, data, formulas, gotchas, tasks
  PROJECT_STATE.md          status at a glance + phased roadmap, incl. the 2023-24 data upgrade
  HANDOFF.md                current status + how Claude Code and Cowork split the work
  README.md                 how to run
  ANALYSIS.md               what the live reference app is + cloud/hosting findings
  observed-api-contract.md  exact endpoints + the 27-field schema this app returns
  FORMULAS.md               every derived number and why — the system of record
  CLAUDE.md                 working rules for both agents
  DEPLOYMENT.md             GCP deploy steps, cost, monitoring, domain + HTTPS, teardown
  docker-compose.yml
  backend/
    app/{config,data,scoring,merit_policy,education,main}.py
    scripts/{make_sample_data,smoke_test}.py
    tests/test_scoring.py        scoring + flag-split tests (in-memory fixtures)
    tests/test_phase3.py         COA identity, rate scales, Value Score weights
    tests/test_merit_policy.py   merit-policy flagging + education summaries
    tests/test_data_pipeline.py  the real data.py read path, over tests/fixtures/
    tests/test_api.py            all five endpoints via TestClient
    conftest.py  requirements.txt  requirements-dev.txt  ruff.toml  Dockerfile
  frontend/
    src/{App.jsx,Plot.jsx,api.js,main.jsx,styles.css}
    src/education/{glossary,valueScore,format}.js
    src/components/{Sandbox,Compare,Explain,DistStrip,MeritNote,TradeOffs}.jsx
    package.json  vite.config.js  index.html  nginx.conf  Dockerfile
  deploy/
    terraform/{main,variables,outputs}.tf   + terraform.tfvars (tracked; no secrets)
    k8s/{backend,frontend,ingress,pdb,certificate}.yaml
```
