# Requirements Review

**Document:** `prd/INIT-PROJCAT-001.md`
**Initiative:** INIT-PROJCAT-001
**Validated on:** 2026-12-16
**report_revision:** 1
**previous_revision:** none
**Mode:** Full (no prior report)
**Sources checked:** 2 supporting documents (`prd/reports/INIT-PROJCAT-001-prd-quality.md`, `prd/reports/INIT-PROJCAT-001-prd-think.md` … `-prd-think-4.md` as provenance). The primary brief exists only as `/prd-think` conversation arguments and was not saved to disk.
**Checks run:** 15 (11 semantic + 4 structural). Checks 1, 4 and 5 were SKIPPED; reasons below.
**Findings:** 24 total (1 Critical, 11 Should Fix, 3 Verify, 9 Gaps)

### Input inventory

| Input | Status |
|-------|--------|
| Requirements doc `prd/INIT-PROJCAT-001.md` | Read in full (263 lines). Byte-identical to `prd/reports/INIT-PROJCAT-001-prd-think-4.md` (C4) |
| Source documents (SRC-N) | None. The PRD has no `(Source: SRC-N)` citations, and the brief was not saved |
| Quality report `INIT-PROJCAT-001-prd-quality.md` | Read. It contains 3 observations for this stage, and all 3 are covered below (VF-05, VF-09, VF-04) |
| Sibling requirements docs | None in `prd/` (C1–C3 are earlier drafts of this PRD, not siblings) |
| Stage4 Scenario Matrix / Stage6 User Flows | Not present in this workspace. § 12 Journeys is the only flow artifact |
| Config | `config/programme.yaml`, `config/service-catalog-tarento-sdd-poc-0538.yaml` (one live service: `projcat-meta`) |

### Semantic Checks (content accuracy)

| Check | Findings | Status |
|-------|----------|--------|
| 1. Source Accuracy | 0 | SKIPPED: no `SRC-N` citations, and the brief is not on disk (see VF-14) |
| 2. Inference Detection | 2 | FAIL |
| 3. Requirement Purity | 1 | FAIL |
| 4. Over-Generalization | 0 | SKIPPED: no sourced statements to compare against a source's scope |
| 5. Scope Boundary | 0 | SKIPPED: no sibling requirements docs |
| 6. Testability | 4 | FAIL |
| 7. Ambiguity | 2 | FAIL |
| 8. Assumption-Req Dependency | 2 | FAIL |
| 9. Negative Path Coverage | 5 | FAIL |
| 10. Actor Capability | 3 | FAIL |
| 11. Intra-Document Consistency | 3 | FAIL |

### Structural Checks (document integrity)

| Check | Findings | Status |
|-------|----------|--------|
| S1. Staleness | 1 | FAIL |
| S2. Contradictions | 4 | FAIL |
| S3. Cross-References | 2 | FAIL |
| S4. Completeness | 3 | FAIL |

A finding that fails several checks is listed once, under its highest severity.

---

## Critical (MUST FIX — factually wrong or misleading)

| VF | Type | Location | Target | Check | Finding | Source Says | Doc Claims | Example | Recommendation |
|----|------|----------|--------|-------|---------|-------------|------------|---------|----------------|
| VF-01 | Semantic | § 4 Actions (Ops/PMO admin row); § 4 Access matrix; REQ-14; Domain terms "Custodian" | REQ-06, REQ-14, CAP-02 | 10, S2 | An admin can get Commercial access in two steps, although the access split says they cannot. The admin can "assign or reassign owner" of any project. The owner sees Commercial, and a custodian has "same rights as a PM". Nothing stops an admin from naming themselves, or anyone else, as owner or custodian. Neither the admin row nor REQ-14 limits who can be named. | § 4 Admin "Cannot": "View or edit Commercial fields unless also leadership"; § 7: "Commercial leakage is the highest-impact failure" | § 4 Admin "Can": "assign or reassign owner … complete handovers for people who exited"; § 4 matrix: Owner → Commercial ✓ | An admin without leadership reassigns project P's owner to themselves. They now see P's contract value band and billing model. The audit log records the reassignment but does not prevent it. | Decide the rule and write it as a REQ. Options: (a) an admin cannot assign themselves as owner or custodian; (b) when an admin is made owner or custodian, they get Team-level rights only, and Commercial is withheld until leadership approves; (c) admin reassignment of an owner needs leadership confirmation. Add a § 7 negative path either way. Also add an explicit REQ for general owner reassignment: today only REQ-01 (at creation) and REQ-14 (after an exit) cover it. |

## Should Fix (reframe, relocate, or make precise)

| VF | Type | Location | Target | Check | Finding | Recommendation |
|----|------|----------|--------|-------|---------|----------------|
| VF-02 | Structural | Header table, lines 1–12 | — | S1 | The header still describes an unpromoted draft. Title "(prd-think candidate)"; "Status: candidate"; "Existing PRD: none — `prd/INIT-PROJCAT-001.md` not created or modified"; "Candidate path: `prd/reports/INIT-PROJCAT-001-prd-think-4.md`"; "Score: … not written by this skill". The file is now the promoted PRD, and the quality report gave it handover: yes. | Change the title suffix, set Status to "promoted", replace "Existing PRD" and "Candidate path" with "Promoted from `…-prd-think-4.md` on 2026-12-16", and point Score at `INIT-PROJCAT-001-prd-quality.md` (C4: 0 material FAILs). |
| VF-03 | Structural | REQ-03; REQ-24; § 7 row "REQ-10 / REQ-11"; § 9 Privacy | REQ-03, REQ-24, REQ-10, REQ-11 | S2 | The PRD contradicts itself on whether a closed project's membership can be changed. REQ-03: "The owner can edit their project at all tiers, including after closure". REQ-24: an admin "can edit Basic and Team fields of any project, active or past". § 9 counts team and team history as Team-tier data. But § 7 says "membership of a closed project is fixed". Final-team membership also grants access (REQ-09), so this affects security. | State that membership, final team and team history are not covered by REQ-03 and REQ-24 edits once a project is closed. If admins need to correct a back-filled final team (REQ-04), add that as an explicit, audit-logged admin action. |
| VF-04 | Semantic | REQ-21 measure (a); § 1 Kill assumption (a); REQ-01 | REQ-21, REQ-12, CAP-06 | 6, 11 | Measure (a) cannot be computed or tested as written. (1) It relies on the planned end date of closed projects, but no REQ says closing keeps the last planned end date next to the actual end date (REQ-12 only says "status becomes past with an end date"). (2) It does not say how to count a project whose grace period is still running when the period ends. Example: planned end on day 80 of a 90-day period, grace until day 110. Is it a failure, excluded, or pending? (3) "the period" is not tied to the 90-day kill window in § 1. The quality report raised point (1). | Add to REQ-12: "closing keeps the last planned end date alongside the actual end date". In REQ-21, state the treatment of projects still inside their grace period (suggested: exclude them from the denominator and list them as "pending"). In § 1, say which period the 90-day kill check uses. |
| VF-05 | Semantic | REQ-15 | REQ-15, CAP-05, OQ-15 | 7 | "filters combine with AND" applies across filters. It does not say what happens when a user picks several values within one filter, for example two technologies. That case matters because OQ-15 makes domain and tech stack multi-valued. "date range" also does not name the date: start, planned end, actual end, or overlap with the project's active span. The quality report raised the first point. | Specify both rules, e.g. "values within one filter combine with OR; date range matches projects whose active span overlaps the range". Or park them as an OQ with a default. |
| VF-06 | Semantic | REQ-20; Lock 10; Domain terms "Overdue for closure" | REQ-20, REQ-05 | 6, 7 | "neither closed nor rescheduled" does not define rescheduled. An owner could reschedule to another date that is already past, or to today. The REQ also does not say when the flag appears: the day after the planned end date, or after the grace period. | Define it: "flag clears only while the planned end date is today or later". State that the flag appears from the day after the planned end date, independent of the kill-measure grace period. |
| VF-07 | Semantic | REQ-22, REQ-23, CAP-07, J-02; § 1 Job; OQ-02 | REQ-22, REQ-23, OQ-02 | 8 | OQ-02 is blocking, and its fallback is "confidential projects are visible only to people at Team tier or above". That fallback would replace REQ-23 and break the Job's "Every employee can find any current or past project". REQ-22, REQ-23 and CAP-07 depend on OQ-02 without saying so. | Mark REQ-22, REQ-23 and CAP-07 "depends on OQ-02". Add a note in § 1 that the "any project" claim excludes confidential projects if Legal refuses. |
| VF-08 | Structural | REQ-02; REQ-01; REQ-04; OQ-07 | REQ-02, REQ-04, OQ-07 | S2 | OQ-07 asks whether back-filled records may carry "approximate **or unknown** dates" and defaults to "Yes". REQ-01 makes start date mandatory, and REQ-02 rejects a save with a mandatory field missing. If a back-filled date can be unknown, REQ-02 blocks the save. | Either let back-filled records carry a "date unknown" or "approximate" marker that satisfies REQ-02, or narrow the OQ-07 default to "approximate only, never blank". |
| VF-09 | Structural | § 5 Capabilities vs § 12 Journeys | CAP-08 ↔ J-01; CAP-02 ↔ J-04 | S3 | The links between capabilities and journeys are not two-way. J-01 lists CAP-08 under Caps exercised, but CAP-08 lists only J-10. J-04 lists CAP-02, but CAP-02 lists J-02, J-03, J-05 and J-09, not J-04. The quality report raised the first pair; this check found the second. | Add J-01 to CAP-08's Journeys covered, and J-04 to CAP-02's. |
| VF-10 | Structural | J-01 Primary edge | REQ-04, REQ-14 | S3 | J-01 says "Original PM has left → custodian assigned (REQ-04)". REQ-04 says only "with an owner". Custodian assignment is in REQ-14, which covers exits on existing records, not back-fill. | Cite REQ-14, or add to REQ-04 that the owner of a back-fill may be a custodian when the PM has left or is unknown. |
| VF-11 | Semantic | § 9 Performance / capacity | — | 2, 6 | "Search results in about 2 s for up to 10,000 projects at organization headcount" cannot be tested as written. "About" sets no limit. No percentile is given. "At organization headcount" gives no concurrency figure. No source is cited; the line says "Proposal; engineering may challenge". | Restate it as a measurable target with a percentile and a load, e.g. "p95 ≤ 2 s with 10,000 projects and N concurrent users". Or move it to an OQ owned by PE with that default. |
| VF-12 | Semantic | J-02 Abandon column | CAP-05 | 3 | "No match → empty result with active filters shown" tells the UI what to display. The need underneath is that the user can see why nothing matched and can widen the search. | Reword as the need ("user can tell which filters produced no results and change them"). Leave the presentation to design. |

## Verify (needs user confirmation)

| VF | Type | Location | Target | Check | Finding | Question for User |
|----|------|----------|--------|-------|---------|-------------------|
| VF-13 | Semantic | REQ-21 "(as recorded at the end of the period)"; § 7 row "REQ-05 / REQ-20"; Assumption 3; Stress test #2 | REQ-21, REQ-05 | 8 | Measure (a) uses the planned end date as recorded at the end of the period. An owner who moves the date past the period removes the project from the denominator. Repeated extensions therefore raise measure (a) rather than lower it. The PRD makes extensions visible (REQ-05) but does not feed them into the kill measure. | Is it acceptable for rescheduling to remove a project from measure (a)? If not, base the denominator on the planned end date at the start of the period, or report "rescheduled ≥ N times" next to measure (a). |
| VF-14 | Semantic | Header "Brief: conversation (`/prd-think` arguments, 2026-12-16)"; § 1 Why now; Assumption 5 | — | 2 (blocks 1, 4) | The brief exists only in the `/prd-think` conversation, so nothing in the PRD can be traced to a source. Example: § 1 "lives in scattered spreadsheets and in individual PMs' and delivery heads' heads"; Assumption 5 "the brief's personas (intern / joiner / PM)". | Can the original brief be saved (e.g. `prd/sources/INIT-PROJCAT-001-brief.md`) so that Checks 1 and 4 can run on the next pass? Or do you accept the grill locks (§ 2) as the source of truth? |
| VF-15 | Structural | § 9 Rollback "Submitted handovers cannot be deleted by the owner" vs REQ-03 | REQ-03, REQ-12 | S2 | REQ-03 lets the owner edit everything "at all tiers, including after closure". Could the owner empty the content of a submitted closure handover by editing it, which would work around the "cannot be deleted" rule? | Can owners edit submitted handover fields after closure? If not, add that to REQ-03 or REQ-12. If they can, should the edits be audit-logged like Commercial changes? |

## Gaps (missing coverage)

| VF | Type | Location | Target | Check | Finding | Suggested Addition |
|----|------|----------|--------|-------|---------|-------------------|
| VF-16 | Semantic | REQ-06 "Exactly the fields of their tier"; REQ-04; § 9 Privacy; OQ-06, OQ-11 | REQ-06, CAP-02 | 6, S4 | REQ-06 requires "exactly the fields of their tier", but the PRD does not say which fields make up each tier. Basic is implied by REQ-01. Commercial is parked in OQ-06. The Team-tier field list is not stated and has no OQ. Also unassigned: the closure handover fields (outcome summary, "reusable as reference" — which pre-sales needs), final team, team history, planned-end-date history, stale/overdue flags and the confidential flag. REQ-06 and REQ-16 cannot be tested until this is fixed. **Highest-priority gap.** | Add a field-to-tier table (or an OQ with a default). Suggested default: Basic = REQ-01 fields + stale flag + "reusable as reference"; Team = members, roles, team history, final team, closure/roll-off handover content, links; Commercial = OQ-06. |
| VF-17 | Semantic | § 3 In scope "Links out to wiki, repositories and CRM as plain references" | — | 11, S4 | This in-scope item has no CAP, REQ or journey. Nothing says who adds links, at which tier they appear, or how a broken or restricted link is handled. | Add a REQ under CAP-01, e.g. "owner or admin can add labelled links; shown at [tier]". Or drop the item from scope. |
| VF-18 | Semantic | § 4 Actions (admin "grant leadership role"); Lock 4; OQ-04 | — | 10, S4 | Role administration has no REQs. Granting or revoking leadership, and deciding who becomes an Ops/PMO admin and how that is revoked, appear only in § 4 prose. OQ-04 asks which roles hold leadership, not how the role is granted or removed. | Add REQs: an admin grants and revokes leadership (audit-logged, as § 9 already says); say who provisions admins (e.g. the SSO group, per Assumption 1). Add a § 7 row: "revoked leadership → next view drops to the matrix tier". |
| VF-19 | Semantic | REQ-14; § 7 row "REQ-13 / REQ-14"; REQ-21 coverage view | REQ-14, CAP-04, CAP-06 | 9 | Nothing tells an admin that a project's owner has exited. § 7 says the "record [is] never ownerless", but until an admin acts, the owner is an exited person. Overdue and stale flags go only to that person and the admin, and nobody can close the project. The coverage view lists overdue items, not records with an exited owner. | Add a REQ: "Records whose owner has exited are listed in the coverage view until a custodian is assigned". Do the same for active members who exited without being rolled off. |
| VF-20 | Semantic | REQ-13; § 4 matrix | REQ-13, REQ-06 | 9, 10 | REQ-13 does not say what access the previous owner keeps after handing over: Team (as a member?), Basic, or Commercial. It also does not say whether the successor must be a current employee, or what happens when the owner of a **closed** project exits. REQ-14 covers closure and roll-off handovers only. | Specify: the previous owner loses Commercial and keeps Team only if still an active member; the successor must be a current employee; when a closed project's owner exits, an admin assigns a custodian (extend REQ-14). |
| VF-21 | Semantic | REQ-01, REQ-05, REQ-12 | REQ-05, REQ-12 | 9 | There is no rule for impossible dates: a planned end date before the start date, a newly set planned end date in the past (see VF-06), or an actual end date before the start date. | Add § 7 rows: planned end date before start date → rejected; new planned end date in the past → rejected (or allowed but still overdue). |
| VF-22 | Semantic | REQ-03, REQ-24 | REQ-03, REQ-24 | 9 | The owner (REQ-03) and the admin (REQ-24) can both edit the same record, but the PRD does not say what happens when they edit it at the same time. Recovery is "last-edited-by and time" only (§ 9), so one person's change could silently overwrite the other's. | Add a § 7 row: "Two people edit the same record at once → the second save does not silently overwrite the first; the person saving is told". |
| VF-23 | Semantic | REQ-27; OQ-15 | REQ-27, CAP-08 | 9 | OQ-15 makes domain and tech stack multi-valued. If a project already carries both the merged value and its replacement (e.g. "ReactJS" and "React"), REQ-27 does not say whether it ends up with one value or a duplicate. | Add to REQ-27's result: "a project that already has the replacement value keeps it once". |
| VF-24 | Semantic | REQ-04 vs REQ-12; § 3 "Closure handover, required to close a project" | REQ-04, REQ-12, CAP-04 | 11 | A back-filled record (REQ-04) is created as "past" and never goes through closure. The PRD does not say whether back-filled projects need a closure handover, or whether they are left out of measure (a) and the closure gate. Without that, pre-sales may find back-filled projects without the "reusable as reference" field. | State whether REQ-04 requires the closure handover fields (perhaps optionally) and say that back-filled records are excluded from measure (a). |

## Clean (no issues found)

None of the checks that ran came back clean. Checks 1, 4 and 5 were SKIPPED as shown in the summary table, so their results are not a PASS.

Verified without findings:

- All `OQ-*` (01–15), lock (1–12) and assumption (1–8) references resolve.
- Every REQ cites an existing CAP, and every CAP has at least one REQ.
- Every `live` Evidence cell cites a CAP or J id.
- Kill thresholds match between § 1 and OQ-01 (75% / 40% / 30 days / 90 days).
- No `[TBD]` or `[PENDING]` markers remain.
- No REQ prescribes a route, payload or framework.

---

## Recommended Next Steps

1. **Fix VF-01 first.** It is the only Critical finding, and it touches the PRD's highest-impact failure mode (Commercial leakage). It needs a product decision on what admins may do with owner assignment.
2. **Close VF-16 (field-to-tier mapping) next.** REQ-06 and REQ-16 cannot be tested until each tier's fields are defined.
3. **Review findings interactively.** Run `/review-findings prd/reports/Validation-Report-INIT-PROJCAT-001.md` to go through each `VF-*` and produce `Resolution-INIT-PROJCAT-001.md`. Suggested order: Verify (VF-13–15), then Should Fix, then Gaps, with the Critical finding handled first as above.
4. **Apply fixes** with `/update-documents` using the resolution file.
5. **Re-run** `/validate-requirements prd/INIT-PROJCAT-001.md` (incremental mode, same canonical report path).
6. Separately, as the quality report already says: get PM decisions on the blocking **OQ-02** (Legal) and **OQ-04** (leadership roles) before spec-draft.
7. Optional: `/commit-workspace` to save the promoted PRD and this report on `chore/INIT-PROJCAT-001-prd` (the pin sets `commit_workspace: optional`).

---

```yaml
handoff:
  contract: sdd-delivery/v2
  stage: validate-requirements
  outcome: findings
  artifact:
    path: prd/reports/Validation-Report-INIT-PROJCAT-001.md
  blockers:
    - VF-01
    - VF-02
    - VF-03
    - VF-04
    - VF-05
    - VF-06
    - VF-07
    - VF-08
    - VF-09
    - VF-10
    - VF-11
    - VF-12
    - VF-13
    - VF-14
    - VF-15
    - VF-16
    - VF-17
    - VF-18
    - VF-19
    - VF-20
    - VF-21
    - VF-22
    - VF-23
    - VF-24
  signals:
    mode: full
    report_revision: 1
    critical: 1
    should_fix: 11
    verify: 3
    gaps: 9
    checks_skipped: [1, 4, 5]
    blocking_oqs_open: [OQ-02, OQ-04]
  next_candidates:
    - review-findings
  human_checkpoint: false
  external_action: false
  forge:
    action: commit_workspace
    recommended_skill: commit-workspace
    paths:
      - prd/INIT-PROJCAT-001.md
      - prd/reports/
```
