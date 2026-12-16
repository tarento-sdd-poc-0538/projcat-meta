# INIT-PROJCAT-001-prd-quality

| Field | Value |
|-------|-------|
| Initiative | INIT-PROJCAT-001 |
| Date | 2026-12-16 |
| Files | C1 `prd/reports/INIT-PROJCAT-001-prd-think.md` / C2 `prd/reports/INIT-PROJCAT-001-prd-think-2.md` / C3 `prd/reports/INIT-PROJCAT-001-prd-think-3.md` / C4 `prd/reports/INIT-PROJCAT-001-prd-think-4.md` |
| Brief | conversation (`/prd-think` arguments, 2026-12-16) |
| Companions | none (`/prd-critic` not installed) |
| **Handover** | C1: no; C2: no; C3: no; C4: yes |
| Rank | C4-wins — **not** the validate signal |

## Handover

`yes` = zero material FAILs on that file → may promote **that named
file**, then `/validate-requirements`. `no` = keep looping `/prd-think`.

| File | Material FAILs | Handover | Blocking bars |
|------|----------------|----------|---------------|
| C1 `INIT-PROJCAT-001-prd-think.md` | 1 | no | B9 (4 unparked guess points) |
| C2 `INIT-PROJCAT-001-prd-think-2.md` | 1 | no | B9 (5 unparked guess points) |
| C3 `INIT-PROJCAT-001-prd-think-3.md` | 1 | no | B9 (2 unparked guess points) |
| C4 `INIT-PROJCAT-001-prd-think-4.md` | 0 | **yes** | — |

C1 has a different job from C2–C4. C2–C4 share one job: capture knowledge
at handover. The human names the file to promote.

## Independent scores

### C1 `INIT-PROJCAT-001-prd-think.md`

Material FAIL count: 1 · Handover: no · Unchanged since the previous scoring run.

| Bar | Result | Material FAIL? | Evidence (id + quote) |
|-----|--------|----------------|------------------------|
| B1 Job | PASS | | §1 Job: "Any employee … can answer 'what projects have we done / are we doing, and what may *I* know about each?'" |
| B2 CAP→REQ | PASS | | CAP-01→REQ-01–05; CAP-02→06–09, 20; CAP-03→10–11; CAP-04→12–13; CAP-05→14–17; CAP-06→18–19 |
| B3 Observable | PASS | | e.g. REQ-13: "Project is not returned on that term; no snippet of hidden content shown" |
| B4 Negative paths | PASS | | §7; §4 "Cannot … Edit other projects' records" |
| B5 Actors | PASS | | §4; leadership as OQ-02 |
| B6 Seams | PASS | | §8: "None — no cross-repo boundary." |
| B7 NFR | PASS | | §9: all eight areas |
| B8 Assumptions | PASS | | §10 rows 1–4 complete |
| B9 OQ | **FAIL** | **Yes** | Unparked guesses: Team access after closure (REQ-07 "active member"); whether tiers nest, and the admin's tier (REQ-08); filter vocabularies (REQ-12); coverage denominator (REQ-17 vs REQ-02 mandatory fields) |
| B10 Non-goals | PASS | | §3 Non-goals with reasons |
| B11 WHAT not HOW | PASS | | No mechanism in any REQ |
| B12 Whole-product | PASS | | §12 "Paths not in the brief: J-05 …, J-06 …" |
| B13 Impact-map ready | N/A | | Catalog lists only `projcat-meta` |
| B14 CAP ↔ journey | PASS | | §5 / §12 bound |
| B15 Live-prove shaped | PASS | | e.g. REQ-04 "unit; live J-05" |

### C2 `INIT-PROJCAT-001-prd-think-2.md`

Material FAIL count: 1 · Handover: no · Unchanged since the previous scoring run.

| Bar | Result | Material FAIL? | Evidence (id + quote) |
|-----|--------|----------------|------------------------|
| B1 Job | PASS | | §1 Job: "holds on to project knowledge when the people who carry it move on" |
| B2 CAP→REQ | PASS | | CAP-01→REQ-01–04 … CAP-07→REQ-21–22 |
| B3 Observable | PASS | | e.g. REQ-12 "Close succeeds only when …" |
| B4 Negative paths | PASS | | §7 incl. close without handover, PM exit |
| B5 Actors | PASS | | §4; OQ-04 |
| B6 Seams | PASS | | §8 "None — no cross-repo boundary." |
| B7 NFR | PASS | | §9 all areas |
| B8 Assumptions | PASS | | §10 IDs 1–5 |
| B9 OQ | **FAIL** | **Yes** | Unparked guesses: Team access after closure; whether tiers nest, and the admin's tier; closure-measure denominator (REQ-20 vs REQ-12); filter vocabularies (REQ-15); coverage denominator (REQ-20 vs REQ-02) |
| B10 Non-goals | PASS | | §3 Non-goals 1–6 |
| B11 WHAT not HOW | PASS | | No mechanism in any REQ |
| B12 Whole-product | PASS | | §12 "Paths not in the brief: J-04 … J-07" |
| B13 Impact-map ready | N/A | | Catalog lists only `projcat-meta` |
| B14 CAP ↔ journey | PASS | | §5 / §12 bound |
| B15 Live-prove shaped | PASS | | e.g. REQ-14 "unit; live J-06" |

### C3 `INIT-PROJCAT-001-prd-think-3.md`

Material FAIL count: 1 · Handover: no · Unchanged since the previous scoring run.

| Bar | Result | Material FAIL? | Evidence (id + quote) |
|-----|--------|----------------|------------------------|
| B1 Job | PASS | | §1 Job: "holds on to project knowledge at the moments the people carrying it move on" |
| B2 CAP→REQ | PASS | | CAP-01→REQ-01–05 … CAP-07→REQ-22–23 |
| B3 Observable | PASS | | e.g. REQ-09 "Those people still see the project at Team tier after closure" |
| B4 Negative paths | PASS | | §7 (12 rows) |
| B5 Actors | PASS | | §4 access matrix + actions |
| B6 Seams | PASS | | §8 "None — no cross-repo boundary." |
| B7 NFR | PASS | | §9 all areas |
| B8 Assumptions | PASS | | §10 IDs 1–6 |
| B9 OQ | **FAIL** | **Yes** | Unparked guesses: filter vocabularies (REQ-15 "filter by domain, industry, tech stack"); coverage denominator (REQ-21 (b) vs REQ-02 "A record cannot be saved with a mandatory field missing") |
| B10 Non-goals | PASS | | §3 Non-goals 1–7 |
| B11 WHAT not HOW | PASS | | No mechanism in any REQ |
| B12 Whole-product | PASS | | §12 "Paths not in the brief: J-04 to J-09 …" |
| B13 Impact-map ready | N/A | | Catalog lists only `projcat-meta` |
| B14 CAP ↔ journey | PASS | | §5 / §12 bound |
| B15 Live-prove shaped | PASS | | e.g. REQ-21 "unit; live CAP-06, J-08" |

### C4 `INIT-PROJCAT-001-prd-think-4.md`

Material FAIL count: 0
Handover: yes

| Bar | Result | Material FAIL? | Evidence (id + quote) |
|-----|--------|----------------|------------------------|
| B1 Job | PASS | | §1 Job: "The register holds on to project knowledge at the moments the people carrying it move on — project closure and roll-off"; If we do nothing stated; Lock 3 aligns solution with job |
| B2 CAP→REQ | PASS | | CAP-01→REQ-01–05, 24; CAP-02→06–09; CAP-03→10–11; CAP-04→09, 11–14; CAP-05→15–16; CAP-06→17–21; CAP-07→22–23; CAP-08→25–28. Every REQ cites a CAP |
| B3 Observable | PASS | | Every REQ has Condition, Observable result and Evidence. REQ-21 defines both measures, including "closing early counts as on time". REQ-27: "every affected project now carries the replacement, and filtering by the replacement returns them". Open values go to OQs (REQ-25 → OQ-15, REQ-17 → OQ-01, REQ-12 → OQ-11) |
| B4 Negative paths | PASS | | §7 (16 rows): link and search leakage, revocation, final-team exit, close without handover, owner exit, date gaming, unclosed ended project, stale, missing descriptor, closed-project membership, non-owner edit, missing list value, rejected request, retire without replacement, duplicate value |
| B5 Actors | PASS | | §4 access matrix + actions table; admin edit now a REQ (REQ-24); value requests (REQ-28) owner → admin; leadership parked as OQ-04 |
| B6 Seams | PASS | | §8: "None — no cross-repo boundary. The service catalog lists only `projcat-meta`." |
| B7 NFR | PASS | | §9 all eight areas, incl. "list retirements and merges … are audit-logged" and "A merge cannot be undone automatically in v1" |
| B8 Assumptions | PASS | | §10 IDs 1–8 each with Status, Dependent REQs, Default. ID 7 "accepted risk" names the follow-up measure |
| B9 OQ | PASS | | Every spec-lane guess point found is an OQ with owner, blocking, required-by and default (see the simulation below). The kill criterion has two measures, and both can be computed from the system's own data (REQ-21). The dropped coverage measure is explicit (lock 12, non-goal 8, assumption 7), not silent |
| B10 Non-goals | PASS | | §3 Non-goals 1–8 with reasons, incl. "Measuring whether every real project has been entered" |
| B11 WHAT not HOW | PASS | | No route, payload, framework or module in any REQ |
| B12 Whole-product | PASS | | §12: "Paths not in the brief: J-04 to J-10, final-team access after closure, and confidential masking in J-02" |
| B13 Impact-map ready | N/A | | Catalog lists only `projcat-meta`. Not material |
| B14 CAP ↔ journey | PASS | | §5: every CAP lists journeys (CAP-08 → J-10); §12: every J-* cites Caps exercised |
| B15 Live-prove shaped | PASS | | Every `live` cites a CAP or J, e.g. REQ-24 "unit; live CAP-01", REQ-28 "unit; live CAP-08, J-10" |

#### Spec-lane simulation

| # | Row | Status |
|---|-----|--------|
| 1 | Tier per viewer per project | Specified (§4 matrix, REQ-06, REQ-09) |
| 2 | Team access after closure | Specified (lock 8, REQ-09) |
| 3 | Kill measures and how they are computed | Specified (REQ-21); thresholds and grace period OQ-01 |
| 4 | Filter vocabularies | Specified (REQ-25–28); starting values OQ-14; values per field OQ-15 |
| 5 | Handover fields | OQ-11 (default given) |
| 6 | Commercial fields; leadership roles | OQ-06; OQ-04 (blocking, default given) |
| 7 | Confidential listing | OQ-02 (blocking, fallback given) |
| 8 | Reopen a closed project | OQ-13 (default: no) |

No unparked guess remains. `/spec-draft` can proceed on the stated
defaults. The two OQs marked blocking (OQ-02, OQ-04) still need a PM
decision before spec-draft.

Observations for `/validate-requirements` (not delivery-bar FAILs):

- **Multi-value filters.** REQ-15 says "filters combine with AND". It doesn't say whether picking two values in the *same* filter (e.g. two technologies) means AND or OR.
- **CAP ↔ journey asymmetry.** J-01 lists CAP-08 under Caps exercised, but CAP-08 lists only J-10 under Journeys covered.
- **Retained planned end date.** REQ-21 relies on the planned end date of closed projects. It should say that closing keeps the last planned end date alongside the actual end date.

## Comparison

| Bar | C1 | C2 | C3 | C4 |
|-----|----|----|----|----|
| B1 | PASS | PASS | PASS | PASS |
| B2 | PASS | PASS | PASS | PASS |
| B3 | PASS | PASS | PASS | PASS |
| B4 | PASS | PASS | PASS | PASS |
| B5 | PASS | PASS | PASS | PASS |
| B6 | PASS | PASS | PASS | PASS |
| B7 | PASS | PASS | PASS | PASS |
| B8 | PASS | PASS | PASS | PASS |
| B9 | FAIL | FAIL | FAIL | PASS |
| B10 | PASS | PASS | PASS | PASS |
| B11 | PASS | PASS | PASS | PASS |
| B12 | PASS | PASS | PASS | PASS |
| B13 | N/A | N/A | N/A | N/A |
| B14 | PASS | PASS | PASS | PASS |
| B15 | PASS | PASS | PASS | PASS |
| **Material FAILs** | 1 | 1 | 1 | 0 |
| **Handover** | no | no | no | yes |

Rank rule: fewer material FAILs on B3/B4/B6/B9/B11/B14/B15, B12 PASS
(or same N/A), B2 equal or better. C4 has 0 material FAILs against 1
for each of the others, B12 PASS, and B2 equal → **C4-wins**. Rank does
not grant handover; C4's `yes` comes from its own independent score.

## Secondary (prd-critic)

Skipped — `/prd-critic` not installed.

## Next (human)

- **C4 is `handover: yes`.** If you authorize it, promote **`prd/reports/INIT-PROJCAT-001-prd-think-4.md`** to `prd/INIT-PROJCAT-001.md`, then run `/validate-requirements`.
- C1–C3 are `handover: no`. Leave them as experiment evidence.
- Get the PM decisions on OQ-02 (Legal on confidential listing) and OQ-04 (leadership roles) before spec-draft.
- The three C4 observations above are for `/validate-requirements` and `/review-findings`, not another think round.
