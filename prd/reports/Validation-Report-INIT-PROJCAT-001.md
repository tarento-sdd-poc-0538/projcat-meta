# Requirements Review

**Document:** `prd/INIT-PROJCAT-001.md`
**Initiative:** INIT-PROJCAT-001
**Validated on:** 2026-12-16
**report_revision:** 2
**previous_revision:** 1
**Sources checked:** 1 source document, `prd/sources/INIT-PROJCAT-001-brief.md` (SRC-1, new since revision 1). Supporting: `prd/reports/Resolution-INIT-PROJCAT-001.md` (decision record for CHG-01–CHG-24) and the PM's ad-hoc decisions ND-1–ND-3 recorded by `update-documents`.
**Checks run:** 15 (11 semantic + 4 structural). Check 5 was SKIPPED; Checks 1 and 4 now run because SRC-1 exists.
**Mode:** Incremental (prior report: `prd/reports/Validation-Report-INIT-PROJCAT-001.md`, revision 1, 2026-12-16)
**Changes detected:** 13 sections modified (header, § 1–§ 7, § 9–§ 13, Stress test); 33 REQ changed or added (REQ-02–REQ-06, 09, 12–16, 20–24, 27; new REQ-29–REQ-34); 3 CAP changed (CAP-02, CAP-07, CAP-08); 1 source added (SRC-1)
**Checks re-run:** 1, 2, 3, 4, 6, 7, 8, 9, 10, 11, S1, S2, S3, S4. The edits reached almost every section and a source was added, so the conservative rule applied.
**Checks carried forward:** none
**Prior findings resolved:** 24 of 24 (VF-01 to VF-24)
**Prior findings carried forward:** 0
**New findings:** 17 (0 Critical, 10 Should Fix, 3 Verify, 4 Gaps)

### Change manifest (Phase 0.2)

| Change | What changed | Sections affected | REQ/CAP affected |
|---|---|---|---|
| Resolution CHG-01–CHG-24 | Applied by `update-documents` | Header, § 1–§ 13, Stress test | REQ-02–06, 09, 12–16, 20–24, 27, 29–34; CAP-02, CAP-07, CAP-08 |
| ND-1 (PM, ad hoc) | Overdue flag shown to every viewer (Basic tier) | REQ-20, § 4 field-to-tier table | REQ-20 |
| ND-2 (PM, ad hoc) | Planned-end-date history visible at Team tier | REQ-05, § 7, J-08, § 4 table | REQ-05 |
| ND-3 (PM, ad hoc) | Actual end date placed at Basic tier | § 4 table | REQ-06, REQ-15, REQ-16 |
| CHG-14 | Brief saved verbatim as SRC-1 | Header, `prd/sources/` | — |

### Semantic Checks (content accuracy)

| Check | Findings | Status | Mode |
|-------|----------|--------|------|
| 1. Source Accuracy | 3 | FAIL | Re-run (SRC-1 new) |
| 2. Inference Detection | 1 | FAIL | Re-run |
| 3. Requirement Purity | 0 | PASS | Re-run |
| 4. Over-Generalization | 0 | PASS | Re-run (SRC-1 new) |
| 5. Scope Boundary | 0 | SKIPPED: no sibling requirements docs | — |
| 6. Testability | 4 | FAIL | Re-run |
| 7. Ambiguity | 2 | FAIL | Re-run |
| 8. Assumption-Req Dependency | 1 | FAIL | Re-run |
| 9. Negative Path Coverage | 2 | FAIL | Re-run |
| 10. Actor Capability | 2 | FAIL | Re-run |
| 11. Intra-Document Consistency | 6 | FAIL | Always re-run |

### Structural Checks (document integrity)

| Check | Findings | Status | Mode |
|-------|----------|--------|------|
| S1. Staleness | 1 | FAIL | Always re-run |
| S2. Contradictions | 5 | FAIL | Always re-run |
| S3. Cross-References | 1 | FAIL | Always re-run |
| S4. Completeness | 1 | FAIL | Always re-run |

A finding that fails several checks is listed once, under its highest severity.

---

## Resolved (fixed since prior report)

| VF | Prior Location | Prior Check | Prior Finding | Resolution |
|----|----------------|-------------|---------------|------------|
| VF-01 | § 4 Admin row; matrix; REQ-14 | 10, S2 | An admin could give themselves Commercial access through owner or custodian assignment | CHG-01: REQ-29 (Team-only until leadership approves), REQ-30 (general reassignment), matrix footnote ¹, § 7 row, Custodian term |
| VF-02 | Header | S1 | Header described an unpromoted candidate | CHG-02: title, Status `promoted`, "Promoted from" row, Score row |
| VF-03 | REQ-03/24 vs § 7 | S2 | Closed-project membership was both fixed and editable | CHG-03: § 7 row replaced; audit log in REQ-03/24/09; lock 8 and OQ-13 aligned |
| VF-04 | REQ-21 (a); § 1 | 6, 11 | Measure (a) could not be computed | CHG-04: REQ-12 keeps the last planned end date; *pending* exclusion; § 1 window. Follow-ups: VF-27, VF-36 |
| VF-05 | REQ-15 | 7 | Rule within one filter and date-range basis undefined | CHG-05: OR within a filter, AND across filters, active-span overlap |
| VF-06 | REQ-20; lock 10; term | 6, 7 | "Rescheduled" undefined | CHG-06: flag from the day after the planned end date; clears only while the date is today or later |
| VF-07 | REQ-22/23, CAP-07, § 1 | 8 | Hidden dependency on OQ-02 | CHG-07: "Depends on OQ-02" marks; § 1 note |
| VF-08 | REQ-02/04, OQ-07 | S2 | Unknown back-fill dates conflicted with the mandatory start date | CHG-08: approximate / unknown marker satisfies REQ-02. Follow-ups: VF-28, VF-34 |
| VF-09 | § 5 vs § 12 | S3 | One-way CAP↔J links | CHG-09: J-01 added to CAP-08, J-04 added to CAP-02 |
| VF-10 | J-01 | S3 | J-01 cited REQ-04 for custodian | CHG-10: now cites REQ-14 |
| VF-11 | § 9 Performance | 2, 6 | Search target not testable | CHG-11: p95 ≤ 2 s, 10,000 projects, 100 concurrent users |
| VF-12 | J-02 Abandon | 3 | UI prescription | CHG-12: reworded as a user need |
| VF-13 | REQ-21 (a) | 8 | Rescheduling dropped projects from the denominator | CHG-13: date as recorded at the start of the period; § 7, assumption 3 and Stress test #2 updated |
| VF-14 | Header "Brief" | 2 | Brief existed only in the conversation | CHG-14: `prd/sources/INIT-PROJCAT-001-brief.md` (SRC-1). Checks 1 and 4 now run |
| VF-15 | § 9 Rollback vs REQ-03 | S2 | Owner could blank a submitted handover | CHG-15: REQ-12 non-empty and audit-log rule. Follow-up for the admin path: VF-29 |
| VF-16 | REQ-06/16 | 6, S4 | No field-to-tier mapping | CHG-16 + ND-1/2/3: § 4 field-to-tier table. Residual gaps: VF-40 |
| VF-17 | § 3 Links | 11, S4 | Links had no REQ | CHG-17: REQ-31 |
| VF-18 | § 4 role admin | 10, S4 | Role administration had no REQs | CHG-18: REQ-32, REQ-33, § 7 row |
| VF-19 | REQ-14; coverage view | 9 | Exited owners not surfaced | CHG-19: REQ-34; § 3 updated |
| VF-20 | REQ-13 | 9, 10 | Previous-owner access undefined | CHG-20: REQ-13/14 extended. Follow-up: VF-37 |
| VF-21 | REQ-01/05/12 | 9 | No impossible-date rules | CHG-21: three § 7 rows |
| VF-22 | REQ-03/24 | 9 | Concurrent edits not covered | CHG-22: § 7 row |
| VF-23 | REQ-27 | 9 | Merge could leave duplicate values | CHG-23: "keeps it once" |
| VF-24 | REQ-04 vs REQ-12 | 11 | Handover and measure (a) undefined for back-fill | CHG-24: optional handover; excluded from measure (a) |

---

## Critical (MUST FIX — factually wrong or misleading)

*None.*

## Should Fix (reframe, relocate, or make precise)

| VF | Type | Location | Target | Check | Finding | Recommendation |
|----|------|----------|--------|-------|---------|----------------|
| VF-25 | Structural | REQ-30; REQ-13; § 4 footnote ¹ | REQ-30, REQ-13 | S2, 11 | REQ-13 (owner-initiated handover) says the previous owner "loses Commercial access and keeps Team access only while still an active member" and is "kept in team history". REQ-30 (owner or admin reassigns "at any time") says neither. Footnote ¹ ties the Commercial loss only to "a handover". Example: an admin reassigns project P from owner A to B under REQ-30. Nothing says that A loses Commercial or appears in team history. | Add REQ-13's previous-owner consequences to REQ-30's result, or cite them ("previous owner as in REQ-13"). |
| VF-26 | Semantic | § 10 Assumption 1 "Dependent REQs" | REQ-13, REQ-30, REQ-34 | 8 | Assumption 1 (the SSO/directory reflects exits) lists REQ-06, 08, 09, 14 and 33. Three REQs also depend on it without being listed: REQ-34 detects exits, and REQ-13 and REQ-30 restrict successors to "a current employee". | Add REQ-13, REQ-30 and REQ-34 to Assumption 1's dependent REQs. |
| VF-27 | Semantic | REQ-21 (a) | REQ-21, CAP-06 | 6, 7 | The denominator now uses the planned end date "as recorded at the **start** of the period". Two cases are undefined. (1) A project created, or first given a planned end date, during the period has no start-of-period date. (2) A project whose date is moved *earlier* into the period, during the period, falls outside the denominator. Example: project P is created on day 10 with a planned end on day 40, and nobody closes it. Is P counted in measure (a)? | State a rule for projects with no start-of-period planned end date, e.g. "use the first planned end date recorded during the period". Also say whether dates moved earlier into the period are counted. |
| VF-28 | Semantic | REQ-15 vs REQ-04; § 7 row "REQ-12 / Actual end date before the start date" | REQ-15, REQ-04 | 6, 11 | REQ-04 allows any date of a back-filled record to be *approximate* or *unknown*. REQ-15's date range uses the "active span (start date to actual end date …)". It does not say how an unknown start or end date matches a range. Example: is a back-filled project with an unknown end date included in or excluded from a "2023" filter? Also, the § 7 "actual end date before the start date" row cites only REQ-12 (closure). REQ-04 (back-fill) sets an actual end date too. | Specify how date-range filters treat approximate and unknown dates, e.g. "unknown dates never match a date range; approximate dates match as recorded". Add REQ-04 to the § 7 actual-end-date row. |
| VF-29 | Structural | REQ-12 vs REQ-24; § 9 Rollback | REQ-12, REQ-24 | S2 | REQ-12 limits post-submission handover edits by "the owner": a mandatory handover field cannot be emptied, and edits are audit-logged. REQ-24 lets an admin edit all Team fields of any project, and handover content is Team tier (§ 4 table). The non-empty limit is not stated for admins. § 9 Rollback still says "cannot be deleted *by the owner*". | Extend the REQ-12 limit to anyone who edits (owner or admin), or cross-reference it from REQ-24. Change § 9 Rollback to "cannot be deleted". |
| VF-30 | Semantic | § 3 In scope | REQ-29, REQ-30, REQ-32, REQ-33 | 11 | The in-scope list was not updated for the new capabilities. It does not mention ownership reassignment, leadership approval of Commercial access for admin owners, or role administration (leadership grant and revoke, SSO-provisioned admins). Links (REQ-31) and the coverage view (REQ-34) are listed. | Add in-scope bullets for ownership reassignment with Commercial approval (REQ-29, REQ-30) and role administration (REQ-32, REQ-33). |
| VF-31 | Structural | § 12 Journeys vs REQ-29, REQ-30, REQ-34 Evidence; § 5 | REQ-29, REQ-30, REQ-31, REQ-32, REQ-33, REQ-34; J-06; CAP-02; CAP-06 | S3, S4, 11 | REQ-29 (CAP-02), REQ-30 and REQ-34 (CAP-06) cite "live … J-06". J-06 does not describe an admin custodian awaiting leadership approval, an admin reassignment, or the coverage view listing exited owners. J-06's Caps exercised lists only CAP-04. CAP-02 and CAP-06 do not list J-06 under Journeys covered. REQ-31, REQ-32 and REQ-33 are not exercised by any journey. | Extend J-06 (edges: admin custodian → Commercial withheld until approval; exited owner listed in the coverage view). Add CAP-02 and CAP-06 to J-06 and J-06 to those CAPs. Either add a journey for role administration and links, or change those REQs' evidence to "unit" only. |
| VF-32 | Structural | § 13 Domain terms "Final team" | REQ-09, REQ-03, REQ-24 | S2 | The term still reads "People who were active members when the project closed". Lock 8, REQ-09 and § 7 now allow the owner and admin to add people to the final team after closure, and those people were not active members at closure. | Reword, e.g. "People who were active members when the project closed, as corrected afterwards by the owner or admin (audit-logged)". |
| VF-33 | Semantic | § 12 line "Paths not in the brief: J-04 to J-10 …" | J-01 | 1 | This can now be checked against SRC-1. The brief covers browsing by an intern, project detail for a joiner, commercial information for a PM, pre-sales search by domain or industry, and HR/Ops joining (a non-goal). It says nothing about an admin creating or back-filling records, so J-01 is also not in the brief. Partially accurate. | Add J-01 (record creation and back-fill by Ops/PMO) to the "not in the brief" list, and tag J-01's Trigger "(not in brief)". |
| VF-34 | Structural | OQ-07 vs REQ-04 | OQ-07, REQ-04 | S1 | OQ-07 still asks "May back-filled records carry approximate or unknown dates?". REQ-04 now states the answer as settled behaviour without citing OQ-07. Other REQs that rely on an OQ default cite it (e.g. REQ-25 → OQ-15). | Either cite "(OQ-07 default)" in REQ-04, or close OQ-07 as decided by CHG-08. |

## Verify (needs user confirmation)

| VF | Type | Location | Target | Check | Finding | Question for User |
|----|------|----------|--------|-------|---------|-------------------|
| VF-35 | Semantic | § 1 Why now; lock 2 | — | 1, 2 | SRC-1 says the aim is to "maintain all the projects in the organisation. This can benefit the organization as a whole." It does not say that knowledge leaves with people, or that it "lives in scattered spreadsheets and in individual PMs' and delivery heads' heads". That framing comes from the grill (lock 2) and is not in the brief. The current-state claim about spreadsheets, also used by the OQ-14 default, has no source. | Is lock 2 (the grill on 2026-12-16) the accepted source for the "Why now"? If so, cite it in § 1 ("lock 2"). Is the "scattered spreadsheets" current state confirmed? |
| VF-36 | Semantic | § 1 Kill assumption; REQ-21 (a); OQ-01 | REQ-21 | 6, 11 | The kill check runs "90 days after launch" over "the 90-day window that starts at go-live", with a 30-day grace period. Under REQ-21 (a), projects whose grace period has not ended are *pending* and excluded. At day 90, projects with a planned end in days 61–90 are therefore pending, so measure (a) covers only projects ending in roughly the first 60 days. | Is that intended? If not: evaluate measure (a) at day 120 (window + grace), or define the window as the 90 days of planned end dates and evaluate once their grace periods end. |
| VF-37 | Semantic | REQ-13; lock 8; § 4 matrix | REQ-13, REQ-09 | S2, 10 | Under REQ-13, the previous owner keeps Team access "only while still an active member". A closed project has no active members: its people are the final team (REQ-09). An owner who hands over a **closed** project therefore loses Team access entirely, unless they are also in the final team. This looks inconsistent with lock 8, where the people who ran a project keep Team access to it while employed. | When ownership of a closed project changes, should the previous owner keep Team access (e.g. as a final-team member)? Or is losing access intended? |

## Gaps (missing coverage)

| VF | Type | Location | Target | Check | Finding | Suggested Addition |
|----|------|----------|--------|-------|---------|-------------------|
| VF-38 | Semantic | § 4 Field-to-tier mapping, Team row; OQ-11 | REQ-06, CAP-02 | 1, 7, 11 | SRC-1: "A new joinee to the project can see more details on the **high level architecture**, team members, **roles and responsibilities**". The Team row has members, roles and handover content, but no architecture description and no responsibilities. No field, OQ or non-goal covers them, so a persona need from the brief is dropped without a decision. The row also ends in "outcome summary **etc.**", which leaves the field list open. | Decide one of: (a) add a Team-tier "architecture summary" field and "responsibilities" alongside the role; (b) state that architecture is reached through links (REQ-31) and record that as a decision; (c) add an OQ. Replace "etc." with a reference to the OQ-11 field list. |
| VF-39 | Semantic | REQ-29; § 4 Leadership row; non-goal 7 | REQ-29, CAP-02, OQ-06 | 9, 10 | (1) Nothing says where leadership finds pending approvals. There are no outbound notifications (non-goal 7), and the coverage view is admin-only. (2) While approval is pending or after a denial, the project's Commercial fields have no editor. The admin-owner cannot see them. Leadership "cannot edit records they do not own". Admins cannot edit Commercial (REQ-24). Example: an admin becomes custodian of P under REQ-14, approval is denied, and P's contract details can never be corrected. | Add a REQ for a surface where leadership sees pending approval requests. Define the denied or pending state: who maintains the Commercial fields (e.g. leadership may edit Commercial on such projects, or ownership must move to a non-admin), and whether the request can be raised again. |
| VF-40 | Semantic | § 4 Field-to-tier mapping vs REQ-17, REQ-19, REQ-03, REQ-24, REQ-29 | REQ-06, REQ-16 | 6, S2 | REQ-06 requires "exactly the fields of their tier", so the table must be complete. It omits: the last-confirmed date (REQ-19 shows it with the stale flag "to every viewer"); the next review due date (REQ-17: "shown to owner and admin", a visibility the tiers cannot express); last-edited-by and time (REQ-03, REQ-24); the last planned end date kept at closure (REQ-12); and the approval state for an admin owner (REQ-29). | Add these fields to the table. Decide whether REQ-17's owner-and-admin-only visibility stays outside the tiers (as an exception) or moves to a tier. |
| VF-41 | Semantic | REQ-09; § 7 row "REQ-03 / REQ-24 / REQ-09"; lock 8 | REQ-09, REQ-03, REQ-24 | 9 | After closure the owner and admin can now change the final team. REQ-09 covers only additions ("grants them Team access"). It does not say that removing a person from the final team revokes their Team access, or whether that is audit-logged as an access change. | Add to REQ-09: "Removing someone from the final team after closure revokes their Team access on their next view; the change is audit-logged". Mirror it in the § 7 row. |

## Clean (no issues found)

- **Check 3 (Requirement Purity):** the new and changed REQs (REQ-29–REQ-34, REQ-12, REQ-15, REQ-20, REQ-21) and § 7 rows state needs, not UI or implementation. CHG-12 removed the only prior instance. The SSO-group provisioning in REQ-33 is recorded as an ownership decision (CHG-18), not a design prescription.
- **Check 4 (Over-Generalization):** against SRC-1, "every employee sees Basic" generalizes the brief's intern example. The grill recorded this in lock 4 and assumption 5, so it is not a silent broadening. The PM → Commercial rule is consistent with the brief, and the extensions to custodian and leadership are grill decisions (lock 4, OQ-04).

Verified without findings:

- Every `REQ-*` (01–34), `CAP-*` (01–08), `OQ-*` (01–15), `J-*` (01–10), lock (1–12) and assumption (1–8) reference resolves. The new references (§ 4 field-to-tier table, footnote ¹, "lock 9", "assumption 1") resolve too.
- Every REQ cites an existing CAP, and every CAP has REQs and journeys. Every `live` Evidence cell cites a CAP or J id.
- Kill thresholds are consistent between § 1 and OQ-01 (75% / 40% / 30-day grace / 90 days).
- No `[TBD]` or `[PENDING]` markers.
- ND-1 to ND-3 are applied consistently: REQ-20, REQ-05, § 7, J-08 and the § 4 table agree.
- The blocking OQ-02 and OQ-04 are still open. That is outside this validation, but they must be decided before spec-draft.

---

## Recommended Next Steps

1. **Fix VF-39 first.** It is the most consequential gap: a project whose admin custodian is denied Commercial access has no one who can maintain its Commercial fields. It needs a product decision.
2. **Answer the three Verify items** (VF-35 to VF-37). They are quick yes/no decisions on the kill-window timing, previous-owner access on closed projects, and the source for the "Why now".
3. **Decide VF-38.** The brief's "high level architecture" for joiners is currently dropped without a decision.
4. **Review interactively.** Run `/review-findings prd/reports/Validation-Report-INIT-PROJCAT-001.md` to produce resolution_revision 2 of `Resolution-INIT-PROJCAT-001.md`. Then run `/update-documents` and re-run this check incrementally against the same path.
5. **Decide the blocking OQ-02 (Legal) and OQ-04 (leadership roles)** before spec-draft.
6. Optional: `/commit-workspace` to save the updated PRD, the source brief, the resolution and this report on `chore/INIT-PROJCAT-001-prd` (the pin sets `commit_workspace: optional`).

---

```yaml
handoff:
  contract: sdd-delivery/v2
  stage: validate-requirements
  outcome: findings
  artifact:
    path: prd/reports/Validation-Report-INIT-PROJCAT-001.md
  blockers:
    - VF-25
    - VF-26
    - VF-27
    - VF-28
    - VF-29
    - VF-30
    - VF-31
    - VF-32
    - VF-33
    - VF-34
    - VF-35
    - VF-36
    - VF-37
    - VF-38
    - VF-39
    - VF-40
    - VF-41
  signals:
    mode: incremental
    report_revision: 2
    previous_revision: 1
    prior_resolved: 24
    prior_carried_forward: 0
    new_findings: 17
    critical: 0
    should_fix: 10
    verify: 3
    gaps: 4
    checks_skipped: [5]
    sources: [SRC-1]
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
      - prd/sources/INIT-PROJCAT-001-brief.md
      - prd/reports/
```
