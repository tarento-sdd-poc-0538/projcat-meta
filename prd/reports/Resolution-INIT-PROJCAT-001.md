# Resolution Summary

**Report:** `prd/reports/Validation-Report-INIT-PROJCAT-001.md` (report_revision 1)
**Document:** `prd/INIT-PROJCAT-001.md`
**Initiative:** INIT-PROJCAT-001
**Reviewed on:** 2026-12-16
**resolution_revision:** 1
**Review mode:** All findings, interactive
**Findings reviewed:** 24 of 24

**Decisions:** 21 recommended option · 3 alternative · 0 rejected · 0 added as OQ · 0 skipped

## Decisions

| CHG | VF | Severity | Target | Chosen option | Rationale | Action to apply |
|-----|-----|----------|--------|---------------|-----------|-----------------|
| CHG-01 | VF-01 | Critical | REQ-06, REQ-14, CAP-02, § 4, § 7 | B (alternative) | The user wants admins to remain usable as owner or custodian for handovers. Withholding Commercial access until leadership approves closes the leak without blocking operations. | See "Modified / custom recommendations". |
| CHG-02 | VF-02 | Should Fix | Header | A | Recommended | Update the header to the promoted state. |
| CHG-03 | VF-03 | Should Fix | REQ-03, REQ-24, § 7, § 9 | B (alternative) | The user prefers correctability over a hard lock, made safe with an audit trail. | See "Modified / custom recommendations". |
| CHG-04 | VF-04 | Should Fix | REQ-12, REQ-21, § 1 | A | Recommended | Keep the last planned end date at closure, exclude projects still in their grace period, and name the period. |
| CHG-05 | VF-05 | Should Fix | REQ-15 | A | Recommended | OR within a filter; the date range matches by overlap with the active span. |
| CHG-06 | VF-06 | Should Fix | REQ-20, Domain terms | A | Recommended | Define "rescheduled" and when the flag appears. |
| CHG-07 | VF-07 | Should Fix | REQ-22, REQ-23, CAP-07, § 1 | A | Recommended | Mark the dependency on OQ-02 and add a § 1 caveat. |
| CHG-08 | VF-08 | Should Fix | REQ-02, REQ-04, OQ-07 | A | Recommended | Add a date-unknown / approximate marker for back-filled records. |
| CHG-09 | VF-09 | Should Fix | CAP-08, CAP-02 | A | Recommended | Add the journey back-links. |
| CHG-10 | VF-10 | Should Fix | J-01 | A | Recommended | Cite REQ-14 instead of REQ-04. |
| CHG-11 | VF-11 | Should Fix | § 9 Performance | A, with N = 100 | Recommended; the user set the load figure | Restate as a p95 target with a load. |
| CHG-12 | VF-12 | Should Fix | J-02 | A | Recommended | Reword as a user need. |
| CHG-13 | VF-13 | Verify | REQ-21, § 7, Assumption 3 | A | Prevents extensions from inflating the kill measure | Base the denominator on the planned end date at the start of the period. |
| CHG-14 | VF-14 | Verify | Header "Brief", § 1, Assumption 5 | A | Enables Checks 1 and 4 on the next pass | Save the brief to `prd/sources/` (**the user supplies the text**). |
| CHG-15 | VF-15 | Verify | REQ-03, REQ-12, § 9 | A | Allows corrections without bypassing "cannot be deleted" | Handover fields stay editable but cannot be blanked; every edit is audit-logged. |
| CHG-16 | VF-16 | Gap | REQ-06, REQ-16, CAP-02, § 9 | add-requirement | Highest-priority gap; makes REQ-06 and REQ-16 testable | Add the field-to-tier table. |
| CHG-17 | VF-17 | Gap | CAP-01, § 3 | add-requirement | Recommended | Add a REQ for links. |
| CHG-18 | VF-18 | Gap | § 4, § 7, § 9, CAP-02 | add-requirement | Recommended | Add REQs for role administration. |
| CHG-19 | VF-19 | Gap | REQ-14, REQ-21, CAP-04, CAP-06 | add-requirement | Recommended | Surface exited owners and members in the coverage view. |
| CHG-20 | VF-20 | Gap | REQ-13, REQ-14 | add-requirement | Recommended | Previous-owner access, successor eligibility, exit of a closed project's owner. |
| CHG-21 | VF-21 | Gap | REQ-01, REQ-05, REQ-12, § 7 | alternative (allow past, stay overdue) | Owners can record a realistic date even if it has already passed. Consistent with CHG-06, the flag stays. | See "Modified / custom recommendations". |
| CHG-22 | VF-22 | Gap | REQ-03, REQ-24, § 7 | add-requirement | Recommended | Add a § 7 row for concurrent edits. |
| CHG-23 | VF-23 | Gap | REQ-27 | add-requirement | Recommended | De-duplicate values on merge. |
| CHG-24 | VF-24 | Gap | REQ-04, REQ-21, CAP-04 | add-requirement (optional + excluded) | Recommended | Handover fields are optional on back-fill; back-filled records are excluded from measure (a). |

## Approved Fixes (ready to apply)

| CHG | VF | Type | Location | Original Finding | Decision | Action |
|-----|-----|------|----------|------------------|----------|--------|
| CHG-02 | VF-02 | Structural | Header table, lines 1–12 | The header still describes an unpromoted prd-think candidate. | Option A | Remove the "(prd-think candidate)" title suffix. Set **Status: promoted**. Replace the "Existing PRD" and "Candidate path" rows with "Promoted from `prd/reports/INIT-PROJCAT-001-prd-think-4.md` on 2026-12-16". Point Score at `prd/reports/INIT-PROJCAT-001-prd-quality.md` (C4: 0 material FAILs, handover: yes). |
| CHG-04 | VF-04 | Semantic | REQ-12; REQ-21 (a); § 1 Kill assumption (a) | Measure (a) cannot be computed. | Option A | **REQ-12:** add "Closing keeps the last planned end date alongside the actual end date." **REQ-21 (a):** add "Projects whose grace period has not ended by the end of the measurement period are excluded from the denominator and listed as *pending*." **§ 1:** state that the kill check uses the 90-day window that starts at go-live, and that measure (a) is computed over that window. |
| CHG-05 | VF-05 | Semantic | REQ-15 | The rule within one filter and the date used by the range are undefined. | Option A | **REQ-15:** add "Values selected within one filter combine with OR, and different filters combine with AND. The date range matches projects whose active span (start date to actual end date, or to today if active) overlaps the range." |
| CHG-06 | VF-06 | Semantic | REQ-20; Lock 10; Domain terms "Overdue for closure" | "Rescheduled" is undefined, and the timing of the flag is unstated. | Option A | **REQ-20 / Domain terms:** "A project is overdue for closure from the day after its planned end date while it is not closed. The flag clears only while the planned end date is today or later. The flag is independent of the kill-measure grace period." |
| CHG-07 | VF-07 | Semantic | REQ-22, REQ-23, CAP-07; § 1 Job | There is a hidden dependency on blocking OQ-02. | Option A | Mark REQ-22, REQ-23 and CAP-07 "**Depends on OQ-02.**" **§ 1:** add the note "If Legal rejects OQ-02, the 'any current or past project' claim excludes confidential projects, which become visible only at Team tier or above." |
| CHG-08 | VF-08 | Structural | REQ-02; REQ-04; OQ-07 | Unknown back-filled dates conflict with the mandatory start date. | Option A | **REQ-04:** "A back-filled record may mark any date as *approximate* or *unknown*. The marker satisfies the mandatory-field check in REQ-02." **OQ-07:** align the default text with this marker. **REQ-02:** add a cross-reference to the REQ-04 exception. |
| CHG-09 | VF-09 | Structural | § 5 CAP-08, CAP-02 | The CAP↔J links are not two-way. | Option A | Add **J-01** to CAP-08 "Journeys covered", and **J-04** to CAP-02 "Journeys covered". |
| CHG-10 | VF-10 | Structural | J-01 Primary edge | J-01 cites REQ-04 for custodian assignment. | Option A | In J-01, change "custodian assigned (REQ-04)" to "custodian assigned (REQ-14)". |
| CHG-11 | VF-11 | Semantic | § 9 Performance / capacity | The search target cannot be tested. | Option A, with N = 100 | Replace with: "Search returns results at **p95 ≤ 2 s** with **10,000 projects** and **100 concurrent users**. (Proposal; engineering may challenge.)" |
| CHG-12 | VF-12 | Semantic | J-02 Abandon column | The text prescribes UI. | Option A | Replace "No match → empty result with active filters shown" with "No match → the user can tell which filters produced no results and can change them." |
| CHG-13 | VF-13 | Semantic | REQ-21 (a); § 7 row REQ-05 / REQ-20; Assumption 3; Stress test #2 | Rescheduling removes projects from the denominator. | Option A | **REQ-21 (a):** replace "(as recorded at the end of the period)" with "(as recorded at the **start** of the period). Rescheduling during the period does not remove a project from the denominator." Update the § 7 row and Assumption 3 to match. |
| CHG-14 | VF-14 | Semantic | Header "Brief"; § 1 Why now; Assumption 5 | The brief exists only in the conversation. | Option A | Create `prd/sources/INIT-PROJCAT-001-brief.md` from the **brief text the user supplies** (verbatim, registered as SRC-1). Change the header "Brief" line to cite that file. `update-documents` must ask the user for the text and must not reconstruct it. |
| CHG-15 | VF-15 | Structural | REQ-03; REQ-12; § 9 Rollback | An owner could blank a submitted handover. | Option A | **REQ-12:** "After submission, the owner may edit closure handover fields, but a mandatory handover field cannot be emptied. Every edit is audit-logged (who, when, before/after), as for Commercial changes." **REQ-03:** add a cross-reference to this limit. |
| CHG-16 | VF-16 | Semantic | REQ-06; § 9 Privacy; new table (e.g. § 4 or § 9) | No field-to-tier mapping. | Add requirement | Add a **field-to-tier table**. **Basic:** the REQ-01 fields, stale flag, overdue flag, and "reusable as reference". **Team:** members, roles, team history, final team, closure and roll-off handover content (outcome summary etc.), links (CHG-17), and planned-end-date history. **Commercial:** per OQ-06. The confidential flag is shown at Basic tier to those who can see the project (subject to OQ-02). Make REQ-06 and REQ-16 reference the table. |
| CHG-17 | VF-17 | Semantic | § 3 In scope; CAP-01 | Links out have no REQ. | Add requirement | New **REQ under CAP-01**: "The owner or an admin can add, edit and remove labelled links (wiki, repository, CRM) on a project. Links are shown at Team tier. The catalogue stores the link only; access to the target is governed by the target system." |
| CHG-18 | VF-18 | Semantic | § 4 Actions; Lock 4; OQ-04; § 7; § 9 | Role administration has no REQs. | Add requirement | New REQs: (1) "An Ops/PMO admin can grant and revoke the leadership role. Each change is audit-logged." (2) "Ops/PMO admins are provisioned and removed through an SSO group (Assumption 1), not in-app." **§ 7 row:** "Leadership revoked → the user's next view drops to their matrix tier." Keep OQ-04 for *which* roles hold leadership. |
| CHG-19 | VF-19 | Semantic | REQ-14; REQ-21 coverage view; § 7 | Exited owners are not surfaced. | Add requirement | New REQ (CAP-04 / CAP-06): "Records whose owner has exited are listed in the coverage view until a custodian is assigned. Active members who exited without being rolled off are listed in the same way until rolled off." |
| CHG-20 | VF-20 | Semantic | REQ-13; REQ-14; § 4 matrix | Previous-owner access after handover is undefined. | Add requirement | **REQ-13:** "After handover the previous owner loses Commercial access and keeps Team access only while they are still an active member. The successor must be a current employee." **REQ-14:** extend it to cover "the owner of a **closed** project exits → an admin assigns a custodian". Keep consistent with CHG-01 (an admin custodian has no Commercial access until leadership approves). |
| CHG-22 | VF-22 | Semantic | REQ-03, REQ-24; § 7 | Concurrent edits are not covered. | Add requirement | **§ 7 row:** "Two people edit the same record at once → the second save does not silently overwrite the first. The person saving is told and can review the change before saving." |
| CHG-23 | VF-23 | Semantic | REQ-27 | A merge can leave duplicate values. | Add requirement | **REQ-27 result:** add "A project that already carries the replacement value keeps it once." |
| CHG-24 | VF-24 | Semantic | REQ-04; REQ-12; REQ-21 | The handover and measure (a) are undefined for back-filled records. | Add requirement | **REQ-04:** "A back-filled record may include closure handover fields (optional, including 'reusable as reference'). It is not subject to the closure gate." **REQ-21 (a):** "Back-filled records are excluded from measure (a)." |

## Confirmed Items (add source tags)

*None. All three Verify findings (VF-13, VF-14, VF-15) were resolved with a change (see Approved Fixes) rather than confirmed as written.*

## Rejected Items (remove or rewrite)

*None.*

## Added as Open Questions

*None.*

## Skipped (no action)

*None.*

## Modified / custom recommendations

| CHG | VF | Original Recommendation | User's Alternative | Rationale |
|-----|-----|-------------------------|-------------------|-----------|
| CHG-01 | VF-01 | (a) An admin cannot assign themselves as owner or custodian | **(b)** An admin who is made owner or custodian of a project gets **Team-level rights only**. Commercial access is withheld until **leadership approves** it. **Apply:** add a new REQ under CAP-02 stating this rule. Add a new **general owner-reassignment REQ**: an owner or admin may reassign ownership at any time to a current employee, and the change is audit-logged; the same Commercial withholding applies when the new owner is an admin who is not leadership. Update the § 4 admin row and the access matrix with a footnote on Owner → Commercial. Add a **§ 7 negative path**: "Admin made owner/custodian → Commercial hidden until leadership approval; approval and denial are audit-logged." Cross-reference REQ-14 for custodian. The approver role depends on OQ-04. | Admins stay usable as owner and custodian for exit handovers, and Commercial leakage is closed by an approval gate. |
| CHG-03 | VF-03 | Exclude membership, final team and team history from post-closure edits | **(B)** Membership, final team and team history **remain editable after closure** by the owner (REQ-03) and admin (REQ-24), and **every such change is audit-logged** (who, when, before/after). **Apply:** remove or reword the § 7 phrase "membership of a closed project is fixed". Add to REQ-03 and REQ-24 that post-closure membership changes are audit-logged. Note under REQ-09 that adding someone to a final team grants them access, so that grant is audit-logged too. | The user prefers correctability (e.g. a wrong back-filled final team) over a hard lock. The audit trail mitigates the access risk. |
| CHG-21 | VF-21 | Reject a planned end before start, and reject a new planned end in the past | A planned end date before the start date is **rejected**, and so is an actual end date before the start date. A **new planned end date in the past is allowed**, but the project **stays overdue** (consistent with CHG-06). **Apply:** add § 7 rows for these three cases. | Owners can record the true date even when it has already passed, without clearing the overdue flag. |

## Notes for `update-documents`

- **Consistency to keep while applying:** CHG-01 ↔ CHG-20 (Commercial access after a handover or admin custody). CHG-03 ↔ CHG-16 (Team-tier history stays editable post-closure, with an audit log). CHG-06 ↔ CHG-21 (a past planned date keeps the flag). CHG-04 ↔ CHG-13 ↔ CHG-24 (all three change the denominator of measure (a)).
- **CHG-14 needs user input.** Ask for the verbatim brief text. Do not reconstruct it from the PRD.
- The OQ-02 and OQ-04 blocking questions remain open, outside this resolution. They must be decided before spec-draft.

---

```yaml
handoff:
  contract: sdd-delivery/v2
  stage: review-findings
  outcome: pass
  artifact:
    path: prd/reports/Resolution-INIT-PROJCAT-001.md
  blockers: []
  signals:
    source_report: prd/reports/Validation-Report-INIT-PROJCAT-001.md
    source_report_revision: 1
    resolution_revision: 1
    findings_reviewed: 24
    findings_total: 24
    approved: 21
    alternative: 3
    confirmed: 0
    rejected: 0
    added_oq: 0
    skipped: 0
    changes: [CHG-01, CHG-02, CHG-03, CHG-04, CHG-05, CHG-06, CHG-07, CHG-08, CHG-09, CHG-10, CHG-11, CHG-12, CHG-13, CHG-14, CHG-15, CHG-16, CHG-17, CHG-18, CHG-19, CHG-20, CHG-21, CHG-22, CHG-23, CHG-24]
    awaiting_user_input: [CHG-14]
    blocking_oqs_open: [OQ-02, OQ-04]
  next_candidates:
    - update-documents
  human_checkpoint: false
  external_action: false
  forge:
    action: commit_workspace
    recommended_skill: commit-workspace
    paths:
      - prd/reports/Resolution-INIT-PROJCAT-001.md
```
