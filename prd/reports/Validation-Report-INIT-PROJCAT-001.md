# Requirements Review

**Document:** `prd/INIT-PROJCAT-001.md`
**Initiative:** INIT-PROJCAT-001
**Validated on:** 2026-12-16
**report_revision:** 3
**previous_revision:** 2
**Sources checked:** 1 source document, `prd/sources/INIT-PROJCAT-001-brief.md` (SRC-1, unchanged since revision 2). Supporting: `prd/reports/Resolution-INIT-PROJCAT-001.md` (resolution_revision 2, CHG-25–CHG-41), the decision record for the `(Source: User-confirmed)` tags.
**Checks run:** 15 (11 semantic + 4 structural). Check 5 was SKIPPED.
**Mode:** Incremental (prior report: `prd/reports/Validation-Report-INIT-PROJCAT-001.md`, revision 2, 2026-12-16)
**Changes detected:** 10 sections modified (§ 1, § 3, § 4, § 5, § 6, § 7, § 9, § 10, § 12, § 13); 13 REQ changed or added (REQ-04, 09, 12, 13, 15, 21, 24, 29, 30, 31, 32; new REQ-35; REQ-33 unchanged, already "unit"); 2 CAP changed (CAP-02, CAP-06); 0 sources changed
**Checks re-run:** 8, 9, 10, 11, S1, S2, S3, S4 in full. Checks 1, 2, 3, 4, 6 and 7 were re-run scoped to the changed sections and REQs.
**Checks carried forward:** none. All prior findings are resolved, so there was nothing to carry.
**Prior findings resolved:** 17 of 17 (VF-25 to VF-41)
**Prior findings carried forward:** 0
**New findings:** 4 (0 Critical, 3 Should Fix, 0 Verify, 1 Gap)

### Change manifest (Phase 0.2)

| Change | What changed | Sections affected | REQ/CAP affected |
|---|---|---|---|
| Resolution CHG-25–CHG-34, CHG-38–CHG-41 | Applied by `update-documents` (30-item manifest, approved 2026-12-16) | § 3, § 4 (footnote, field-to-tier table, Leadership action row), § 5, § 6, § 7, § 9, § 10, § 12, § 13 | REQ-04, 09, 12, 13, 15, 21, 24, 29, 30, 31, 32, 35 (new); CAP-02, CAP-06 |
| Resolution CHG-35–CHG-37 (confirmed) | `(Source: User-confirmed)` tags; lock 2 cited | § 1, REQ-13 | REQ-13 |

The PRD has no Change History section. Changes were detected from `git diff` against the last commit and by spot-checking each prior finding.

### Semantic Checks (content accuracy)

| Check | Findings | Status | Mode |
|-------|----------|--------|------|
| 1. Source Accuracy | 0 | PASS | Scoped (new SRC-1 and User-confirmed citations) |
| 2. Inference Detection | 0 | PASS | Scoped |
| 3. Requirement Purity | 0 | PASS | Scoped |
| 4. Over-Generalization | 0 | PASS | Scoped (§ 4 Team row now cites SRC-1) |
| 5. Scope Boundary | 0 | SKIPPED: no sibling requirements docs | — |
| 6. Testability | 1 | FAIL | Scoped |
| 7. Ambiguity | 1 | FAIL | Scoped |
| 8. Assumption-Req Dependency | 0 | PASS | Re-run (Assumptions table changed) |
| 9. Negative Path Coverage | 1 | FAIL | Re-run |
| 10. Actor Capability | 0 | PASS | Re-run (Leadership actions changed) |
| 11. Intra-Document Consistency | 3 | FAIL | Always re-run |

### Structural Checks (document integrity)

| Check | Findings | Status | Mode |
|-------|----------|--------|------|
| S1. Staleness | 0 | PASS | Always re-run |
| S2. Contradictions | 1 | FAIL | Always re-run |
| S3. Cross-References | 0 | PASS | Always re-run |
| S4. Completeness | 1 | FAIL | Always re-run |

A finding that fails several checks is listed once, under its highest severity.

---

## Resolved (fixed since prior report)

| VF | Prior Location | Prior Check | Prior Finding | Resolution |
|----|----------------|-------------|---------------|------------|
| VF-25 | REQ-30; REQ-13; footnote ¹ | S2, 11 | REQ-30 lacked REQ-13's previous-owner consequences | CHG-25: REQ-30 result extended "(as in REQ-13)"; footnote ¹ says "handover or reassignment" |
| VF-26 | § 10 Assumption 1 | 8 | REQ-13/30/34 not listed as dependent | CHG-26: added |
| VF-27 | REQ-21 (a) | 6, 7 | No rule for projects without a start-of-period date, or for dates moved earlier | CHG-27: both rules added to REQ-21. Follow-up: VF-44 |
| VF-28 | REQ-15; § 7 | 6, 11 | Unknown or approximate dates in date filters; § 7 row missing REQ-04 | CHG-28: rule added to REQ-15; § 7 row cites REQ-04 / REQ-12. Follow-up: VF-42 |
| VF-29 | REQ-12/24; § 9 | S2 | Non-empty limit not stated for admins | CHG-29: REQ-12 "owner or an admin … for anyone who edits"; REQ-24 cross-reference; § 9 "cannot be deleted" |
| VF-30 | § 3 In scope | 11 | New capabilities missing | CHG-30: two in-scope bullets |
| VF-31 | § 12 / § 5; Evidence | S3, S4, 11 | J-06 did not exercise REQ-29/30/34; REQ-31/32/33 had no journey | CHG-31: J-06 edges and caps; CAP-02 and CAP-06 now list J-06; REQ-31/32 Evidence "unit" (REQ-33 already "unit") |
| VF-32 | § 13 Final team | S2 | Term contradicted post-closure corrections | CHG-32: reworded |
| VF-33 | § 12; J-01 | 1 | J-01 not in the brief | CHG-33: J-01 tagged and listed |
| VF-34 | OQ-07 / REQ-04 | S1 | REQ-04 stated OQ-07's answer uncited | CHG-34: "(OQ-07 default)" |
| VF-35 | § 1 Why now | 1, 2 | Framing from lock 2, not SRC-1 | CHG-35: "(lock 2)" cited; spreadsheets claim tagged `(Source: User-confirmed)` |
| VF-36 | § 1 Kill assumption | 6, 11 | Measure (a) at day 90 covers about 60 days | CHG-36: coverage stated in § 1, `(Source: User-confirmed)` |
| VF-37 | REQ-13 | S2, 10 | Previous owner of a closed project loses Team access | CHG-37: stated explicitly in REQ-13, `(Source: User-confirmed)` |
| VF-38 | § 4 Team row | 1, 7, 11 | Brief's architecture and responsibilities dropped; "etc." | CHG-38: "responsibilities" and "architecture summary (SRC-1)" added; "field list per OQ-11". Follow-up: VF-43 |
| VF-39 | REQ-29 | 9, 10 | No approval surface; no Commercial editor while pending or after denial | CHG-39: REQ-35 added; REQ-29 extended; § 4 Leadership row updated. Follow-up: VF-45 |
| VF-40 | § 4 table | 6, S2 | Fields missing from the field-to-tier table | CHG-40: four fields added; REQ-17 exception noted under the table |
| VF-41 | REQ-09; § 7 | 9 | Removal from the final team undefined | CHG-41: REQ-09 and § 7 row updated |

---

## Critical (MUST FIX — factually wrong or misleading)

*None.*

## Should Fix (reframe, relocate, or make precise)

| VF | Type | Location | Target | Check | Finding | Recommendation |
|----|------|----------|--------|-------|---------|----------------|
| VF-42 | Semantic | REQ-15 result | REQ-15, REQ-04 | 6, 7 | The new rule, "unknown dates never match a date range", does not say what happens when only *one* end of a project's span is unknown. The range rule uses the active span "start date to actual end date". Example: a back-filled project has a known start (March 2021) and an unknown actual end date, and the user filters on 2021. One reading excludes the project entirely, because a date is unknown. The other reading matches it on its known start, because only the end is unknown. A QA engineer cannot write the acceptance test without asking. | State the rule for partially unknown spans, e.g. "a project with an unknown start or end date is excluded from date-range results", or "it matches when its known date falls in the range". |
| VF-43 | Structural | § 4 Team row vs REQ-10, REQ-01/04, J-03 | REQ-10, REQ-03, REQ-24, CAP-03 | 11, S4 | CHG-38 added two Team-tier fields: "responsibilities" alongside each member's role, and "architecture summary". No requirement captures either one. REQ-10 and J-03 add a member "with a role" only. REQ-01 and REQ-04 do not list the architecture summary, and nothing says whether it is mandatory, optional, or part of the closure handover. REQ-03 and REQ-24 make both fields editable, but no REQ says when they are first recorded. | Mention responsibilities in REQ-10 (and J-03), e.g. "with a role and responsibilities". State where the architecture summary is recorded and whether it is optional. Both are mechanical if the PM confirms "optional, editable by owner and admin". |
| VF-44 | Structural | § 10 Assumption 3 "Default if false"; Stress test #2 Outcome | REQ-21 | S2, 11 | Both still say "measure (a) uses the date recorded at the start of the period (REQ-21)". After CHG-27, REQ-21 also counts projects with no start-of-period date, using the first date recorded during the period, and projects whose date is moved earlier into the period, using the new date. The summaries are incomplete rather than contradictory. A reader of Assumption 3 alone could conclude that projects created mid-period are excluded. (Deliberately left unchanged by `update-documents`, because the Resolution did not cover these lines.) | Shorten both to "measure (a) uses the planned end date rule in REQ-21", or add "(or, if none, the first date recorded during the period)". |

## Verify (needs user confirmation)

*None.* The three items decided under bulk-approve (CHG-36, CHG-37, CHG-39) are flagged for a second look in the Resolution's "Notes for the PM". They are recorded decisions, not open findings.

## Gaps (missing coverage)

| VF | Type | Location | Target | Check | Finding | Suggested Addition |
|----|------|----------|--------|-------|---------|-------------------|
| VF-45 | Semantic | REQ-29, REQ-35; § 7 row "REQ-29 / Admin made owner or custodian" | REQ-29, REQ-35, REQ-30, REQ-32 | 9, 11 | (1) Nothing defines what happens to a **pending** Commercial-access request when the requesting admin stops being the owner (reassigned under REQ-30, or exits) or is granted the leadership role (REQ-32). Example: admin A is made custodian of P, the request is pending, and P is reassigned to B. Does A's request stay in leadership's list (REQ-35), and if leadership approves it, does A get Commercial access to a project they no longer own? (2) The § 7 REQ-29 row still says only "Commercial hidden until leadership approval; approval and denial are audit-logged". It does not reflect CHG-39: leadership may edit Commercial while a request is pending or denied, and a denied request can be raised again. | Add to REQ-35 (or REQ-29): a pending request is withdrawn when the admin stops being owner or gains leadership, and the withdrawal is audit-logged. This needs a product decision. Mirror the pending and denied behaviour in the § 7 REQ-29 row. |

## Clean (no issues found)

- **Check 1 (Source Accuracy):** the new "architecture summary (SRC-1)" citation is ACCURATE: SRC-1 says "A new joinee to the project can see more details on the high level architecture, team members, roles and responsibilities". The three `(Source: User-confirmed)` tags (§ 1 spreadsheets, § 1 day-90 coverage, REQ-13) are backed by the Resolution's Confirmed Items (CHG-35–37).
- **Check 2 (Inference Detection):** § 1 "Why now" now cites lock 2. The new day-90 statement follows from REQ-21 (a) and the OQ-01 defaults (30-day grace).
- **Check 3 (Requirement Purity):** REQ-35 ("listed in the app for leadership users") and the other changed REQs state needs, not UI or implementation.
- **Check 4 (Over-Generalization):** architecture and responsibilities are placed at Team tier, matching the brief's "new joinee to the project" persona.
- **Check 8 (Assumption-Req Dependency):** Assumption 1 now lists REQ-13, 30 and 34. REQ-35 depends on the leadership role (OQ-04, cited via REQ-29), not on an unlisted assumption.
- **Check 10 (Actor Capability):** the § 4 Leadership row ("edit Commercial fields of a project whose admin owner's approval is pending or denied"; "except as in REQ-29") matches REQ-29. The Admin row ("view or edit Commercial … unless … approved") and REQ-24 stay consistent.
- **S1 (Staleness):** no `[TBD]` or `[PENDING]` markers. OQ-07 is now cited as a default, not restated as settled.
- **S3 (Cross-References):** every `REQ-*` (01–35), `CAP-*` (01–08), `OQ-*` (01–15), `J-*` (01–10), lock and assumption reference resolves, including the new REQ-35 references in § 3 and § 4. CAP↔J links are bidirectional: CAP-02 and CAP-06 now list J-06, and J-06 lists CAP-02, CAP-04 and CAP-06. Every `live` Evidence cell cites a CAP or J id.

Verified without findings:

- Kill thresholds are consistent between § 1 and OQ-01 (75% / 40% / 30-day grace / 90 days). The day-90 coverage statement depends on the 30-day grace default.
- The closure handover edit limit (REQ-12) is consistent across REQ-03, REQ-24 and § 9 Rollback.
- Final-team corrections are consistent across lock 8, REQ-09, § 7 and the § 13 term.
- The blocking OQ-02 and OQ-04 are still open. That is outside this validation, but they must be decided before spec-draft.

---

## Recommended Next Steps

1. **Decide VF-45.** It is the only item that needs a product decision: what happens to a pending Commercial-access request when the admin stops being owner or becomes leadership.
2. **Batch-approve VF-42 to VF-44.** They are precision and consistency fixes. VF-43 needs a one-line confirmation that both new fields are optional.
3. **Review interactively.** Run `/review-findings prd/reports/Validation-Report-INIT-PROJCAT-001.md` to produce resolution_revision 3. Then run `/update-documents` and re-run this check incrementally against this same path.
4. **Decide the blocking OQ-02 (Legal) and OQ-04 (leadership roles)** before spec-draft.
5. Optional: `/commit-workspace` to save the updated PRD, the resolution and this report on `chore/INIT-PROJCAT-001-prd` (the pin sets `commit_workspace: optional`).

---

```yaml
handoff:
  contract: sdd-delivery/v2
  stage: validate-requirements
  outcome: findings
  artifact:
    path: prd/reports/Validation-Report-INIT-PROJCAT-001.md
  blockers:
    - VF-42
    - VF-43
    - VF-44
    - VF-45
  signals:
    mode: incremental
    report_revision: 3
    previous_revision: 2
    prior_resolved: 17
    prior_carried_forward: 0
    new_findings: 4
    critical: 0
    should_fix: 3
    verify: 0
    gaps: 1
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
      - prd/reports/Resolution-INIT-PROJCAT-001.md
      - prd/reports/Validation-Report-INIT-PROJCAT-001.md
```
