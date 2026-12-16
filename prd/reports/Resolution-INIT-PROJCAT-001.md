# Resolution Summary

**Report:** `prd/reports/Validation-Report-INIT-PROJCAT-001.md` (report_revision 3)
**Document:** `prd/INIT-PROJCAT-001.md`
**Initiative:** INIT-PROJCAT-001
**Reviewed on:** 2026-12-16
**resolution_revision:** 3
**previous_resolution_revision:** 2 (CHG-25–CHG-41, all applied and confirmed resolved in report_revision 3)
**Review mode:** Bulk-approve. Every recommendation was accepted. Where a finding offered more than one option (VF-42, VF-43, VF-44, VF-45), the first suggested option was taken.
**Findings reviewed:** 4 of 4

**Decisions:** 4 recommended option · 0 alternative · 0 confirmed · 0 rejected · 0 added as OQ · 0 skipped

CHG numbering continues from revision 2 (CHG-42 onward), so ids already cited in the PRD stay unique. In this revision, each CHG number matches its VF number.

## Decisions

| CHG | VF | Severity | Target | Chosen option | Rationale | Action to apply |
|-----|-----|----------|--------|---------------|-----------|-----------------|
| CHG-42 | VF-42 | Should Fix | REQ-15 (result), REQ-04 | A (first option: exclude) | Bulk-approve. First suggested option. Matches the existing rule "unknown dates never match a date range" | In REQ-15's result, replace "unknown dates never match a date range" with "a project whose start date or actual end date is unknown never matches a date range, even when its other date is known". The rule "approximate dates match as recorded" stays. |
| CHG-43 | VF-43 | Should Fix | REQ-10, J-03, REQ-01, REQ-04, REQ-03, REQ-24, § 4 Team row | A | Bulk-approve. Uses the report's mechanical default: both fields are optional and editable by owner and admin | (1) REQ-10: "add a member with a role and responsibilities" in the requirement and the trigger. J-03 happy path: "Owner adds person with role and responsibilities". (2) Architecture summary: optional Team-tier field. It may be recorded when the record is created (REQ-01) or back-filled (REQ-04), and edited later by the owner (REQ-03) or an admin (REQ-24). Add "optional architecture summary" to REQ-01's and REQ-04's results. State that it is not checked by REQ-02 (mandatory fields) and is not part of the closure gate (REQ-12). (3) Responsibilities are optional per member. (4) Add "(optional)" after both fields in the § 4 Team row. |
| CHG-44 | VF-44 | Should Fix | § 10 Assumption 3 "Default if false"; Stress test #2 Outcome | A | Bulk-approve. A pointer to REQ-21 avoids restating its rules and keeps the two summaries from going stale | In both places, replace "measure (a) uses the date recorded at the start of the period (REQ-21)" with "measure (a) uses the planned end date rule in REQ-21". |
| CHG-45 | VF-45 | Gap | REQ-35, REQ-29, § 7 row "REQ-29 / Admin made owner or custodian"; REQ-30, REQ-32 | add-requirement (first suggested option) | Bulk-approve. First suggested option. The report marked this as needing a product decision; see Notes for the PM | (1) Add to REQ-35's result: "A pending request is withdrawn when the requesting admin stops being owner or custodian of the project (reassignment under REQ-30, or exit) or is granted the leadership role (REQ-32). The withdrawal is audit-logged (who, when, reason) and the request leaves leadership's list. A withdrawn request cannot be approved." (2) Update the § 7 REQ-29 row: "Commercial hidden until leadership approval; while pending or after a denial, leadership may edit Commercial fields; a denied request can be raised again; a pending request is withdrawn if the admin stops being owner or custodian or becomes leadership (REQ-35); approval, denial and withdrawal are audit-logged". |

## Approved Fixes (ready to apply)

| CHG | VF | Type | Location | Original Finding | Decision | Action |
|-----|-----|------|----------|------------------|----------|--------|
| CHG-42 | VF-42 | Semantic | REQ-15 result | No rule for a project with only one end of its span unknown | Option A (exclude) | See Decisions |
| CHG-43 | VF-43 | Structural | § 4 Team row vs REQ-10, REQ-01/04, J-03 | No REQ covers the new "responsibilities" and "architecture summary" fields | Option A (optional, editable by owner and admin) | See Decisions |
| CHG-44 | VF-44 | Structural | § 10 Assumption 3; Stress test #2 | Summaries of REQ-21 do not include the CHG-27 rules | Option A (point to REQ-21) | See Decisions |
| CHG-45 | VF-45 | Semantic | REQ-29, REQ-35; § 7 REQ-29 row | Pending request when the admin stops being owner or becomes leadership is undefined; § 7 row does not include CHG-39 | Add requirement (withdraw and audit-log) | See Decisions |

## Confirmed Items (add source tags)

*None.*

## Rejected Items (remove or rewrite)

*None.*

## Added as Open Questions

*None.*

## Skipped (no action)

*None.*

## Modified / custom recommendations

*None.* Each finding offered several options, and the first suggested option was taken under bulk-approve. Details are in the Decisions table.

## Notes for the PM (decided under bulk-approve; worth a second look)

- **CHG-45 (VF-45):** the report said this needs a product decision. The default taken is that a pending Commercial-access request is withdrawn, and audit-logged, when the admin stops being owner or custodian or becomes leadership. The alternative is to keep the request pending and re-check ownership when leadership approves it.
- **CHG-43 (VF-43):** the report asked for a one-line confirmation that both new fields are optional. They are recorded here as optional and editable by the owner and an admin. If the architecture summary should be part of the closure handover (OQ-11), change this before `/update-documents`.
- **CHG-42 (VF-42):** excluding partially unknown spans means a back-filled project with a known start but an unknown end never appears in date-filtered search. The alternative is to match it on its known date.
- Still open from earlier revisions: CHG-36, CHG-37 and CHG-39 (see resolution_revision 2). OQ-02 and OQ-04 still block spec-draft.

To change any of these, re-run `/review-findings` before `/update-documents`.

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
    source_report_revision: 3
    resolution_revision: 3
    review_mode: bulk-approve
    findings_reviewed: 4
    findings_total: 4
    approved: 4
    alternative: 0
    confirmed: 0
    rejected: 0
    added_oq: 0
    skipped: 0
    changes: [CHG-42, CHG-43, CHG-44, CHG-45]
    pm_review_suggested: [CHG-42, CHG-43, CHG-45]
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
