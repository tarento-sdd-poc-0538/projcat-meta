# Resolution Summary

**Report:** `prd/reports/Validation-Report-INIT-PROJCAT-001.md` (report_revision 2)
**Document:** `prd/INIT-PROJCAT-001.md`
**Initiative:** INIT-PROJCAT-001
**Reviewed on:** 2026-12-16
**resolution_revision:** 2
**previous_resolution_revision:** 1 (CHG-01–CHG-24, all applied and confirmed resolved in report_revision 2)
**Review mode:** Bulk-approve. Every recommendation was accepted. Verify items are confirmed as written. For the product-decision gaps (VF-38, VF-39), the first suggested option was taken.
**Findings reviewed:** 17 of 17

**Decisions:** 14 recommended option · 0 alternative · 3 confirmed · 0 rejected · 0 added as OQ · 0 skipped

CHG numbering continues from revision 1 (CHG-25 onward), so ids already cited in the PRD stay unique.

## Decisions

| CHG | VF | Severity | Target | Chosen option | Rationale | Action to apply |
|-----|-----|----------|--------|---------------|-----------|-----------------|
| CHG-25 | VF-25 | Should Fix | REQ-30, REQ-13, § 4 footnote ¹ | A | Bulk-approve | REQ-30's result gets REQ-13's previous-owner consequences: the previous owner loses Commercial, keeps Team access only while an active member, and is kept in team history. Footnote ¹ says "a handover or reassignment". |
| CHG-26 | VF-26 | Should Fix | § 10 Assumption 1 | A | Bulk-approve | Add REQ-13, REQ-30 and REQ-34 to Assumption 1's dependent REQs. |
| CHG-27 | VF-27 | Should Fix | REQ-21 (a), CAP-06 | A | Bulk-approve | A project with no start-of-period planned end date uses the first planned end date recorded during the period. A project whose date is moved earlier into the period, during the period, is counted using its new date. |
| CHG-28 | VF-28 | Should Fix | REQ-15, REQ-04, § 7 | A | Bulk-approve | REQ-15: unknown dates never match a date range, and approximate dates match as recorded. Add REQ-04 to the § 7 row "Actual end date before the start date". |
| CHG-29 | VF-29 | Should Fix | REQ-12, REQ-24, § 9 Rollback | A | Bulk-approve | REQ-12's limit applies to anyone who edits (owner or admin): a mandatory handover field cannot be emptied and every edit is audit-logged. REQ-24 cross-references REQ-12. § 9 Rollback reads "cannot be deleted". |
| CHG-30 | VF-30 | Should Fix | § 3 In scope | A | Bulk-approve | Add in-scope bullets for ownership reassignment with leadership approval of Commercial access for admin owners (REQ-29, REQ-30), and for role administration (REQ-32, REQ-33). |
| CHG-31 | VF-31 | Should Fix | J-06, CAP-02, CAP-06, REQ-31/32/33 Evidence | A | Bulk-approve | Extend J-06 with two edge cases: an admin custodian has Commercial withheld until approval, and an exited owner is listed in the coverage view. Add CAP-02 and CAP-06 to J-06's Caps exercised, and J-06 to those CAPs' Journeys covered. Change REQ-31, REQ-32 and REQ-33 Evidence to "unit". |
| CHG-32 | VF-32 | Should Fix | § 13 Domain term "Final team" | A | Bulk-approve | Reword: "People who were active members when the project closed, as corrected afterwards by the owner or admin (audit-logged)." |
| CHG-33 | VF-33 | Should Fix | § 12 "Paths not in the brief"; J-01 | A | Bulk-approve | Add J-01 to the "not in the brief" list. Tag J-01's Trigger "(not in brief)". |
| CHG-34 | VF-34 | Should Fix | REQ-04, OQ-07 | A | Bulk-approve | Cite "(OQ-07 default)" in REQ-04. |
| CHG-35 | VF-35 | Verify | § 1 Why now; lock 2 | confirm | Bulk-approve, confirmed as written | Cite "lock 2" as the source of § 1's Why now. Tag the "scattered spreadsheets" current-state claim `(Source: User-confirmed)`. |
| CHG-36 | VF-36 | Verify | § 1 Kill assumption; REQ-21 (a); OQ-01 | confirm | Bulk-approve, confirmed as written | Keep the day-90 evaluation. At day 90, measure (a) covers roughly the first 60 days of planned end dates. State this in § 1 next to the kill assumption, tagged `(Source: User-confirmed)`. |
| CHG-37 | VF-37 | Verify | REQ-13; lock 8 | confirm | Bulk-approve, confirmed as written | Keep REQ-13. A previous owner of a closed project loses Team access unless they are in the final team. State this explicitly in REQ-13, tagged `(Source: User-confirmed)`. |
| CHG-38 | VF-38 | Gap | § 4 field-to-tier table (Team row), REQ-06, CAP-02, OQ-11 | add-requirement (option a) | Bulk-approve. First suggested option. Covers the brief's joiner need (SRC-1) | Add two Team-tier fields: "architecture summary", and "responsibilities" alongside each member's role. Replace "etc." in the Team row with a reference to the OQ-11 field list. Cite SRC-1. |
| CHG-39 | VF-39 | Gap | REQ-29, § 4 Leadership row, CAP-02 | add-requirement | Bulk-approve. First suggested option | New REQ: leadership has a place in the product where they see pending Commercial-access approval requests from admin owners and approve or deny them. Extend REQ-29: while approval is pending or after a denial, leadership may edit that project's Commercial fields. A denied request can be raised again by the admin owner. |
| CHG-40 | VF-40 | Gap | § 4 field-to-tier table; REQ-06, REQ-16, REQ-17 | add-requirement | Bulk-approve | Add these fields to the table: last-confirmed date (Basic, with REQ-19); last-edited-by and time (Team); the last planned end date kept at closure (Team, per REQ-12); approval state for an admin owner (Team). The next review due date (REQ-17) stays outside the tiers, as an explicit owner-and-admin exception noted under the table. |
| CHG-41 | VF-41 | Gap | REQ-09, § 7 row "REQ-03 / REQ-24 / REQ-09" | add-requirement | Bulk-approve | Add to REQ-09: "Removing someone from the final team after closure revokes their Team access on their next view; the change is audit-logged." Mirror this in the § 7 row. |

## Approved Fixes (ready to apply)

| CHG | VF | Type | Location | Original Finding | Decision | Action |
|-----|-----|------|----------|------------------|----------|--------|
| CHG-25 | VF-25 | Structural | REQ-30; REQ-13; footnote ¹ | REQ-30 lacks REQ-13's previous-owner consequences | Option A | See Decisions |
| CHG-26 | VF-26 | Semantic | § 10 Assumption 1 | REQ-13/30/34 not listed as dependent | Option A | See Decisions |
| CHG-27 | VF-27 | Semantic | REQ-21 (a) | No rule for projects without a start-of-period date, or for dates moved earlier | Option A | See Decisions |
| CHG-28 | VF-28 | Semantic | REQ-15; § 7 | Unknown or approximate dates in range filters; § 7 row missing REQ-04 | Option A | See Decisions |
| CHG-29 | VF-29 | Structural | REQ-12/24; § 9 | Non-empty handover limit not stated for admins | Option A | See Decisions |
| CHG-30 | VF-30 | Semantic | § 3 In scope | New capabilities missing from the in-scope list | Option A | See Decisions |
| CHG-31 | VF-31 | Structural | § 12 / § 5 | J-06 does not exercise REQ-29/30/34; REQ-31/32/33 have no journey | Option A | See Decisions |
| CHG-32 | VF-32 | Structural | § 13 Final team | Term contradicts post-closure corrections | Option A | See Decisions |
| CHG-33 | VF-33 | Semantic | § 12; J-01 | J-01 is not in the brief | Option A | See Decisions |
| CHG-34 | VF-34 | Structural | OQ-07 / REQ-04 | REQ-04 states OQ-07's answer without citing it | Option A (cite default) | See Decisions |
| CHG-38 | VF-38 | Semantic | § 4 Team row | The brief's architecture and responsibilities are dropped; the row ends in "etc." | Option a | See Decisions |
| CHG-39 | VF-39 | Semantic | REQ-29 | No approval surface; no Commercial editor while pending or after denial | First suggested option | See Decisions |
| CHG-40 | VF-40 | Semantic | § 4 table | Fields missing from the field-to-tier table | Add fields; REQ-17 kept as an exception | See Decisions |
| CHG-41 | VF-41 | Semantic | REQ-09; § 7 | Removing someone from the final team is undefined | Add requirement | See Decisions |

## Confirmed Items (add source tags)

| CHG | VF | Type | Location | Finding | Action |
|-----|-----|------|----------|---------|--------|
| CHG-35 | VF-35 | Semantic | § 1 Why now | Framing comes from lock 2, not SRC-1 | Cite lock 2; add `(Source: User-confirmed)` to the spreadsheets claim |
| CHG-36 | VF-36 | Semantic | § 1 Kill assumption; REQ-21 (a) | At day 90, measure (a) covers about 60 days | Keep as is; state the effective coverage; add `(Source: User-confirmed)` |
| CHG-37 | VF-37 | Semantic | REQ-13 | Previous owner of a closed project loses Team access | Keep as is; make it explicit in REQ-13; add `(Source: User-confirmed)` |

## Rejected Items (remove or rewrite)

*None.*

## Added as Open Questions

*None.*

## Skipped (no action)

*None.*

## Modified / custom recommendations

*None.* Where a finding offered several options (VF-38, VF-39, VF-40), the first suggested option was taken under bulk-approve. Details are in the Decisions table.

## Notes for the PM (decided under bulk-approve; worth a second look)

- **CHG-36:** confirming VF-36 keeps the day-90 kill check, which in practice measures only about the first 60 days of planned end dates. The alternative is to evaluate at day 120.
- **CHG-37:** confirming VF-37 means an owner who hands over a closed project loses Team access unless they are in the final team. That may conflict with the spirit of lock 8.
- **CHG-39:** "leadership may edit Commercial fields while pending or after a denial" and "a denied request can be raised again" are defaults taken from the report's first example, not decisions you stated.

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
    source_report_revision: 2
    resolution_revision: 2
    review_mode: bulk-approve
    findings_reviewed: 17
    findings_total: 17
    approved: 14
    alternative: 0
    confirmed: 3
    rejected: 0
    added_oq: 0
    skipped: 0
    changes: [CHG-25, CHG-26, CHG-27, CHG-28, CHG-29, CHG-30, CHG-31, CHG-32, CHG-33, CHG-34, CHG-35, CHG-36, CHG-37, CHG-38, CHG-39, CHG-40, CHG-41]
    pm_review_suggested: [CHG-36, CHG-37, CHG-39]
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
