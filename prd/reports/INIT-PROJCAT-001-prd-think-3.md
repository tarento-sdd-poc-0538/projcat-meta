# INIT-PROJCAT-001: Project Catalogue — register that captures project knowledge at handover (prd-think candidate)

| Field | Value |
|-------|-------|
| Initiative | INIT-PROJCAT-001 |
| Status | candidate |
| Brief | conversation (`/prd-think` arguments, 2026-12-16) + gap list from `prd/reports/INIT-PROJCAT-001-prd-quality.md` |
| Existing PRD | none — `prd/INIT-PROJCAT-001.md` not created or modified |
| Candidate path | `prd/reports/INIT-PROJCAT-001-prd-think-3.md` |
| Score | `/prd-quality` — not written by this skill |
| Context consulted | `config/programme.yaml`, `config/service-catalog-tarento-sdd-poc-0538.yaml` (meta only; no app repo yet), quality report gaps. Skipped (absent): `planning/`, sibling PRDs, ADRs, outline file |
| Companions | `/grilling`, `/domain-modeling`, `/opportunity-solution-tree`, `/strategy-red-team` not installed — inline protocol used |

## 1. Job and outcome

- **Job:** Every employee can find any current or past project of the company in one register and see the detail their relationship to *that* project entitles them to. The register holds on to project knowledge at the moments the people carrying it move on — project closure and roll-off — instead of relying on someone remembering to update it.
- **Why now:** Project knowledge leaves with people. What was done, for whom, with what stack, by whom and on what commercial terms lives in scattered spreadsheets and in individual PMs' and delivery heads' heads. When they roll off, leave, or a project ends, it is lost.
- **If we do nothing:** Past projects become progressively unfindable; questions like "have we done core banking?" or "who knew this system?" become "ask around"; pre-sales misses references; joiners depend on whoever is still around.
- **Kill assumption:** Fails if, 90 days after launch, **any** of:
  - (a) fewer than **75%** of projects whose planned end date fell in the period were closed with a completed closure handover within **30 days** of that date;
  - (b) fewer than **60%** of active projects have a complete Basic tier;
  - (c) more than **40%** of active project records are past their review due date.

  Thresholds and grace period are tunable (OQ-01). Usage volume is a supporting signal, not a kill criterion.

Built on the register and judged as such: pre-sales reference discovery (v1 via search and filters), HR/Ops onboarding (non-goal for v1).

## 2. Locked decisions

Confirmed in this session's grill (2026-12-16):

1. **The primary job is the tiered org-wide register.** Pre-sales discovery and HR/Ops onboarding are judged as uses on top of it.
2. **Why now = knowledge leaves with people.** Success is measured by handover capture, coverage and freshness, not traffic.
3. **The register captures knowledge at the moments it leaves.** Project closure and roll-off cannot complete without the handover. A light periodic review covers long-running projects.
4. **Access split.** Every employee sees Basic; identity comes from the organization's SSO/directory, and access ends on exit. PM-managed membership unlocks Team for that project. Rolling a member off revokes it and records their history. Ops/PMO admin creates records, assigns the PM or custodian, back-fills, and grants the leadership role. Resourcing-system sync is deferred (OQ-05).
5. **Non-goals** as listed in §3.
6. **Kill criterion** as in §1.
7. **Confidential projects stay listed.** At Basic tier the client name is replaced by an admin-set generic descriptor, including in search. Legal sign-off: OQ-02.
8. **The final team keeps Team access after closure.** People who are members when a project closes become final-team members and keep Team-tier access to it for as long as they are employed. People who rolled off before closure lose it at roll-off. The PM or custodian remains the owner of a closed project.
9. **Tiers are cumulative** (Commercial ⊇ Team ⊇ Basic). Each viewer gets the highest tier they are entitled to for that project, per the matrix in §4.
10. **Overdue closure is measured against a planned end date.** Every active project has a planned end date that its owner can change. Each change records who changed it and when. A project past its planned end date that is neither closed nor rescheduled is flagged overdue for closure.

## 3. In scope / non-goals

### In scope

- Project record with three cumulative visibility tiers (Basic / Team / Commercial), enforced per project on every surface.
- Record lifecycle: create, edit, back-fill, close; planned end date with change history; overdue-closure flag; periodic review with a stale flag.
- **Closure handover**, required to close a project.
- **Roll-off handover.** An outgoing PM names a successor or custodian. A rolling-off member's role and dates go into team history.
- **Final-team access** after closure.
- **Admin completion of handovers** on behalf of people who left without doing them.
- Team membership per project, managed by the owner, driving Team-tier access.
- Confidential-client masking at Basic tier.
- Search and filters (domain, industry, tech stack, status, dates) respecting the viewer's tier.
- Links out to wiki, repositories and CRM as plain references.
- Admin coverage view showing the three kill-criterion measures and lists of overdue items.

### Non-goals (load-bearing)

1. **Joiner checklists, induction tasks, HR joining formalities.** Follow-up initiative built on the register; it would compete with getting records filled in.
2. **Hosting documents or wiki pages.** The catalogue links out and does not replace those tools.
3. **Automatic sync from CRM, finance, HR or resourcing systems.** v1 uses manual entry and admin back-fill (OQ-05).
4. **Per-field configurable permission matrix.** Three fixed cumulative tiers in v1.
5. **Producing case-study collateral or publishing externally.**
6. **Resource allocation, timesheets, billing.** Not a PSA tool.
7. **Outbound notifications** (email or chat reminders for overdue reviews, closures or handovers). v1 shows them in the app only (OQ-12).

## 4. Actors

### Access matrix (per project)

| Viewer | Basic | Team | Commercial |
|--------|:-----:|:----:|:----------:|
| Any employee | ✓ | — | — |
| Active member, or final-team member of a closed project | ✓ | ✓ | — |
| Ops/PMO admin | ✓ | ✓ (all projects) | — |
| Owner (PM or custodian) of the project | ✓ | ✓ | ✓ |
| Leadership | ✓ | ✓ (all projects) | ✓ (all projects) |

An admin who also holds the leadership role gets the leadership row.

### Actions

| Actor | Can actually | Cannot / OQ |
|-------|--------------|-------------|
| Employee (any, incl. intern) | Search and view every project at Basic tier | See Team or Commercial of projects they are not entitled to; see a confidential client's real name |
| Member / final-team member | View Team tier of that project | Edit the record (OQ-03) |
| Owner (PM, or custodian assigned by admin) | Edit own project at all tiers; set and change the planned end date; add and roll off members; complete closure handover; hand ownership to a successor; confirm the record current | Edit other projects; close without a closure handover; leave ownership without naming a successor |
| Leadership (role granted by admin) | View all tiers of every project | Edit records they do not own; which roles hold it: OQ-04 |
| Ops/PMO admin | Create records; assign or reassign owner; back-fill past projects (Basic and Team fields); set confidential flag and descriptor; grant leadership role; complete handovers for people who exited; view coverage view | View or edit Commercial fields unless also leadership |
| Pre-sales | Search and filter at their own tier; contact the owner shown on the record | Unmask confidential clients beyond their tier |
| HR/Ops (onboarding) | Use the register as any employee | Checklists and induction — non-goal |

## 5. Capabilities

| ID | Capability | Journeys covered | Notes |
|----|------------|------------------|-------|
| CAP-01 | Maintain project records (create, edit, back-fill, planned end date) | J-01, J-04, J-08 | Admin creates; owner maintains |
| CAP-02 | Per-project cumulative tiered visibility | J-02, J-03, J-05, J-09 | Every surface, incl. search |
| CAP-03 | Team membership management | J-03, J-05 | Drives Team tier |
| CAP-04 | Handover capture at closure and roll-off | J-04, J-05, J-06 | Core of the job |
| CAP-05 | Search and filter the register | J-02 | Tier-respecting |
| CAP-06 | Freshness, overdue closure and coverage tracking | J-07, J-08 | Computes the kill criterion |
| CAP-07 | Confidential-client masking | J-02 | Basic tier only |

## 6. Requirements

| ID | CAP | Requirement (WHAT) | Condition / event | Observable result | Evidence |
|----|-----|--------------------|-------------------|-------------------|----------|
| REQ-01 | CAP-01 | An admin can create a project record with mandatory Basic fields and an owner | Admin saves a record with name, client (or descriptor), domain, industry, tech stack, start date, status, owner, and — for an active project — planned end date | Record listed for all employees at Basic tier | unit; live CAP-01, J-01 |
| REQ-02 | CAP-01 | A record cannot be saved with a mandatory field missing | Save with a missing mandatory field | Save rejected; missing fields identified | unit |
| REQ-03 | CAP-01 | The owner can edit their project at all tiers, including after closure | Owner edits own project | Change visible to entitled viewers; last-edited-by and time recorded | unit; live CAP-01 |
| REQ-04 | CAP-01 | An admin can back-fill a past project with an owner, Basic and Team fields | Admin creates a record with status past | Record listed as past with an end date and owner; final team recorded; approximate dates allowed per OQ-07 | unit; live J-01 |
| REQ-05 | CAP-01 | The owner can change the planned end date of an active project; every change is kept | Owner sets a new planned end date | New date shown; previous date, who changed it and when visible to owner, admin and leadership | unit; live CAP-01, J-08 |
| REQ-06 | CAP-02 | Each viewer gets the highest tier the access matrix (§4) gives them for that project, and every lower tier with it | Any authenticated employee views any project | Exactly the fields of their tier and the tiers below are delivered; higher-tier fields are not delivered | unit; live CAP-02, J-02, J-09 |
| REQ-07 | CAP-02 | Entitlement is evaluated per project at each view | User is a member of A, not of B | A at Team tier, B at Basic tier | unit; live CAP-02, J-03 |
| REQ-08 | CAP-02 | Only current employees can access the catalogue | Unauthenticated or exited person attempts access | Access denied; no project data shown | unit; live CAP-02 |
| REQ-09 | CAP-02, CAP-04 | When a project closes, its active members become final-team members and keep Team-tier access | Owner closes a project with active members | Those people still see the project at Team tier after closure and appear as the final team | unit; live CAP-02, J-04 |
| REQ-10 | CAP-03 | The owner can add a member with a role to an active project | Owner adds a person | Person listed as an active member; sees Team tier on next view | unit; live CAP-03, J-03 |
| REQ-11 | CAP-03, CAP-04 | Rolling a member off an active project records their history and revokes Team access | Owner rolls off a member | Member appears in team history with role and start/end dates; their next view of that project is Basic tier (unless entitled otherwise by the matrix) | unit; live CAP-04, J-05 |
| REQ-12 | CAP-04 | A project cannot be closed without a completed closure handover | Owner closes a project | Close succeeds only when the closure handover fields (OQ-11) are present; status becomes past with an end date; project stays listed and searchable | unit; live CAP-04, J-04 |
| REQ-13 | CAP-04 | An owner cannot leave ownership without naming a successor owner | Owner hands over ownership | Successor shown as owner; previous owner kept in team history | unit; live CAP-04, J-06 |
| REQ-14 | CAP-04 | An admin can assign a custodian and complete a closure or roll-off handover for a person who exited without doing it | Owner or member has exited the company | Handover recorded as completed by the admin on that person's behalf; record keeps an owner | unit; live J-06 |
| REQ-15 | CAP-05 | Users can search by free text and filter by domain, industry, tech stack, status and date range | User enters a query and/or filters | Matching projects listed; filters combine with AND | unit; live CAP-05, J-02 |
| REQ-16 | CAP-05 | Search never matches on, or shows, content above the viewer's tier | Viewer searches a term that occurs only in fields above their tier for a project, or in a masked client name | That project is not returned on that term; no hidden snippet shown | unit; live CAP-05, J-02 |
| REQ-17 | CAP-06 | Each active record has a review due date per the review cycle | Record created or confirmed current | Next review due date shown to owner and admin (cycle: OQ-01) | unit |
| REQ-18 | CAP-06 | The owner can confirm the record is current | Owner confirms | Last-confirmed date updates; stale flag cleared | unit; live J-07 |
| REQ-19 | CAP-06 | Active records past their review due date are flagged stale to every viewer | Review due date passes unconfirmed | Stale indicator with last-confirmed date on the record and in search results; record stays visible | unit; live CAP-06, J-07 |
| REQ-20 | CAP-06 | Active projects past their planned end date are flagged overdue for closure | Planned end date passes; project neither closed nor rescheduled | Overdue-for-closure indicator shown to owner and admin, and listed in the coverage view | unit; live CAP-06, J-08 |
| REQ-21 | CAP-06 | Admins can see the three kill-criterion measures for a chosen period | Admin opens the coverage view and picks a period | Shows: (a) of projects whose planned end date (as recorded at the end of the period) falls in the period, the % closed with a completed closure handover within the grace period of that date; (b) % active projects with a complete Basic tier; (c) % active records stale. Each measure lists the projects behind it | unit; live CAP-06, J-08 |
| REQ-22 | CAP-07 | An admin can mark a project confidential with a generic client descriptor | Admin sets the flag | Saved only when a descriptor is provided | unit |
| REQ-23 | CAP-07 | Viewers at Basic tier only see the descriptor of a confidential project, never the client name | Basic-only viewer lists, views or searches a confidential project | Descriptor shown; real client name absent on every surface | unit; live CAP-07, J-02 |

## 7. Negative and failure paths

| REQ | Condition | Required behavior | Why it matters |
|-----|-----------|-------------------|----------------|
| REQ-06 | Viewer opens a project via a shared link above their tier | Only their tier's fields and lower are delivered | Commercial leakage is the highest-impact failure |
| REQ-16 / REQ-23 | Search term matches only hidden fields or a masked client name | No result on that term, no snippet | Search is the most likely leak route |
| REQ-11 | Member rolled off while browsing | Next view of that project is at their remaining tier | Revocation must take effect, not wait for session expiry |
| REQ-09 / REQ-08 | Final-team member exits the company | All access ends (REQ-08), whatever final-team status says | Final-team access lasts only while employed (lock 8) |
| REQ-12 | Owner tries to close without the handover | Close rejected; missing handover fields identified | Closure is the moment knowledge leaves |
| REQ-13 / REQ-14 | Owner exits without handing over | Admin assigns a custodian and completes the handover; record never ownerless | Otherwise the record dies with the owner |
| REQ-05 / REQ-20 | Owner keeps pushing the planned end date to avoid the overdue flag | Allowed; every change is kept and visible to admin and leadership | Extensions are real; gaming must be visible, not blocked |
| REQ-20 | Project ended in reality but nobody closed it | Flagged overdue for closure; counts against kill measure (a) | This is the failure the handover approach exists to catch |
| REQ-19 | Owner never confirms a long-running record | Record stays visible, flagged stale | Hiding stale records would hide the problem |
| REQ-22 | Confidential flag without a descriptor | Save rejected | Prevents a blank or accidentally real client label |
| REQ-10 / REQ-11 | Owner tries to add or roll off a member on a closed project | Not allowed; membership of a closed project is fixed (reopen: OQ-13) | Keeps the final team meaningful |
| REQ-03 / REQ-06 | Non-owner attempts to edit a record | Edit not available; record unchanged | Only owners (and admins for Basic/Team) change records |

## 8. Contract seeds (semantic)

None — no cross-repo boundary. The service catalog lists only `projcat-meta`. Employee identity and exit status come from the organization's SSO/directory (assumption 1), which is an external dependency, not a seam between programme repos. Re-check when app repos are added.

## 9. NFR applicability

| Area | Requirement or N/A rationale |
|------|------------------------------|
| Security | Tier enforcement on every read and search surface (REQ-06, 07, 16, 23); current-employees-only access (REQ-08). Changes to Commercial fields, confidential flags, leadership role grants, owner reassignments, planned-end-date changes and admin-completed handovers are audit-logged (who, when, what). |
| Reliability | Internal business-hours tool; standard internal-app availability. Specific target: OQ-08 (non-blocking). |
| Performance / capacity | Search results in about 2 s for up to 10,000 projects at organization headcount. Proposal; engineering may challenge. |
| Observability | Kill-criterion measures (REQ-21) are product metrics. Denied attempts to reach Team or Commercial tiers are logged for review. |
| Privacy / data handling | Team tier and team history hold employee names and roles (internal personal data). Commercial fields are confidential business data. Client names are NDA-bound (CAP-07). Former members stay in team history; retention: OQ-09. |
| Migration / compatibility | Greenfield. Back-fill is manual admin entry; bulk import: OQ-05. |
| Rollback / recovery | Last-edited-by and time kept; owner or admin can correct an accidental edit. Planned-end-date history is kept (REQ-05). Submitted handovers cannot be deleted by the owner. Full version history: OQ-10. |
| Operations / support | Ops/PMO owns the register, administers the leadership role, and works the overdue lists in the coverage view. |

## 10. Assumptions

| ID | Assumption | Status | Dependent REQs | Default if false |
|----|------------|--------|----------------|------------------|
| 1 | One SSO/directory identifies employees and reflects exits | unverified | REQ-06, REQ-08, REQ-09, REQ-14 | Admin-maintained user list; exits become a manual admin step |
| 2 | Owners accept a short mandatory handover at closure and roll-off | unverified (kill measure a tests it) | REQ-11–13 | Admin completes on their behalf (REQ-14); handover field set reduced |
| 3 | Owners set a realistic planned end date and update it on extension | unverified | REQ-05, REQ-20, REQ-21 | Admin sets or corrects dates from delivery heads' plans; measure (a) reviewed manually |
| 4 | Ops/PMO can back-fill recent past projects before or shortly after launch | unverified | REQ-04 | Launch with active projects; back-fill tracked outside the kill criterion |
| 5 | Three cumulative tiers fit the brief's personas (intern / joiner / PM) | accepted in grill | REQ-06 | Revisit in a follow-up; per-field matrix stays a non-goal |
| 6 | Owners are a reliable source of membership | unverified | REQ-10, REQ-11 | Pursue resourcing sync (OQ-05) |

## 11. Open questions

| ID | Question | Owner | Blocking | Required-by | Default if deferred |
|----|----------|-------|----------|-------------|---------------------|
| OQ-01 | Final kill thresholds, closure grace period and review cycle length | PM | no | spec-draft | 75% / 60% / 40% at 90 days; 30-day closure grace; 90-day review cycle |
| OQ-02 | Does Legal accept listing confidential projects with a generic descriptor? | PM / Legal | yes | spec-draft | Accepted as locked (lock 7); if refused, confidential projects are visible only to people at Team tier or above on that project |
| OQ-03 | Can members (not only the owner) edit Team-tier fields? | PM | no | spec-draft | No — owner and admin only in v1 |
| OQ-04 | Which roles hold "leadership"? | PM | yes | spec-draft | Delivery heads and finance, granted by admin |
| OQ-05 | Bulk import for back-fill, and membership sync from a resourcing system? | PM / PE | no | feasibility | Neither in v1 |
| OQ-06 | Exact Commercial-tier field list | PM / finance | no | spec-draft | Contract type, contract value band (not exact value), billing model, commercial contact |
| OQ-07 | May back-filled records carry approximate or unknown dates? | PM | no | spec-draft | Yes, dates only |
| OQ-08 | Availability target | PE | no | tech-review | Standard internal-app target |
| OQ-09 | Retention of past projects and former members' names | PM / Legal | no | later | Keep indefinitely |
| OQ-10 | Is full version history of records needed? | PM | no | later | No; last-edited-by + time, plus planned-end-date history |
| OQ-11 | Exact field set for the closure and member roll-off handovers | PM | no | spec-draft | Closure: outcome summary, confirmed tech stack, confirmed final team, reusable as reference (yes / no / ask client). Member roll-off: role and dates, optional notes |
| OQ-12 | Outbound reminders for overdue reviews, closures and handovers? | PM | no | later | None in v1; in-app flags and the coverage view only |
| OQ-13 | Can a closed project be reopened? | PM | no | spec-draft | No in v1; the owner can still edit a closed record's fields (REQ-03), but membership is fixed |

## 12. Journeys

| ID | Actor | Trigger | Main flow | Primary edge | Abandon | Caps exercised |
|----|-------|---------|-----------|--------------|---------|----------------|
| J-01 | Ops/PMO admin | Project won, or past project to back-fill | Create record → fill Basic (and, for back-fill, Team) fields → assign owner → listed | Original PM has left → custodian assigned (REQ-04) | Mandatory field missing → not saved | CAP-01 |
| J-02 | Employee / pre-sales | Wants to know what the company has done in a domain or tech | Search and filter → open project → sees own tier | Confidential project → descriptor instead of client | No match → empty result with active filters shown | CAP-02, CAP-05, CAP-07 |
| J-03 | Joiner + owner | Person joins a project | Owner adds person with role → person opens project → Team tier | Member of two projects → Team on both, Basic elsewhere | Owner never adds them → stays at Basic | CAP-02, CAP-03 |
| J-04 | Owner + final team | Project ends (not in brief) | Owner fills closure handover → closes → status past; active members become final team and keep Team access | Handover incomplete → close rejected | Owner leaves before closing → J-06 | CAP-01, CAP-02, CAP-04 |
| J-05 | Owner + rolling-off member | Member leaves an active project (not in brief) | Owner rolls member off → role and dates into team history → member's next view at Basic | Member exits the company → all access ends (REQ-08) | — | CAP-02, CAP-03, CAP-04 |
| J-06 | Outgoing owner / admin | Owner moves on or exits (not in brief) | Outgoing owner names successor → successor owns record | Owner exited without handover → admin assigns custodian and completes handover (REQ-14) | — | CAP-04 |
| J-07 | Owner | Review due date reached on a long-running project (not in brief) | Owner reviews → updates → confirms current | Owner ignores → flagged stale to everyone | — | CAP-06 |
| J-08 | Owner / admin | Planned end date passes (not in brief) | Project flagged overdue → owner either closes it (J-04) or sets a new planned end date | Owner keeps moving the date → each change visible to admin and leadership | Nobody acts → stays overdue and counts against measure (a) in the coverage view | CAP-01, CAP-06 |
| J-09 | Leadership / admin | Needs a view of a project they are not on (not in brief) | Opens project → leadership sees all tiers; admin sees Basic + Team | Admin without leadership opens Commercial content → not delivered | — | CAP-02 |

Paths not in the brief: J-04 to J-09, final-team access after closure, and confidential masking in J-02.

## 13. Domain terms

| Term | Meaning in this INIT | Collision with existing product? |
|------|----------------------|----------------------------------|
| Register / catalogue | The full set of project records, current and past | Programme name "Project Catalogue" — same meaning |
| Project record | One entry for one client engagement | none known |
| Tier | Cumulative level of detail for a specific project: Basic ⊂ Team ⊂ Commercial | none |
| Owner | The project's PM, or a custodian assigned by an admin when no PM is available | none |
| Custodian | Owner assigned by an admin when the PM has left or is unknown; same rights as a PM | none |
| Active member | Person currently assigned to an active project, with a role and start date | none |
| Final team | People who were active members when the project closed; they keep Team access while employed | none |
| Team history | Members who rolled off before closure, plus previous owners, with role and dates | none |
| Handover | Required knowledge capture at closure (closure handover) or at roll-off | none |
| Planned end date | Owner-maintained expected end of an active project; changes are kept | none |
| Overdue for closure | Active project past its planned end date, neither closed nor rescheduled | none |
| Stale | Active record past its review due date | none |
| Leadership | Admin-granted role with all tiers on every project (OQ-04) | none |
| Confidential project / descriptor | Project whose client may not be named at Basic tier / the generic label shown instead | none |

## Stress test (T3, inline)

| # | Load-bearing claim | Fails if | Cheapest test | Outcome |
|---|--------------------|----------|---------------|---------|
| 1 | A mandatory handover captures knowledge owners would otherwise lose | Owners fill handovers with junk to get past the gate | Review 10 pilot closure handovers for usefulness | Survives with REQ-12; OQ-11 keeps the field set small |
| 2 | The planned end date catches projects that end quietly | Owners never set real dates, or push them indefinitely | Compare overdue list with delivery heads' list of ended projects after one month of pilot | Survives as assumption 3; date-change history (REQ-05) makes gaming visible |
| 3 | Final-team access after closure doesn't widen exposure unacceptably | A security or client review objects to past members keeping architecture access | One question to the security/compliance owner | Survives per lock 8; exit still ends all access (REQ-08) |
| 4 | Anonymised listing of confidential clients is acceptable | Legal treats even existence as disclosure | One question to Legal | Open — OQ-02 (blocking) with a stated fallback |
| 5 | Admins need Team but not Commercial access to run the register | Back-fill or handover completion requires Commercial fields | Walk through a back-fill of one past project with Ops/PMO | Survives: Commercial fields are entered by the owner or custodian (REQ-03); admins never need them |
