# INIT-PROJCAT-001: Project Catalogue — register that captures project knowledge at handover

| Field | Value |
|-------|-------|
| Initiative | INIT-PROJCAT-001 |
| Status | promoted |
| Brief | `prd/sources/INIT-PROJCAT-001-brief.md` (SRC-1) + gap list from `prd/reports/INIT-PROJCAT-001-prd-quality.md` |
| Promoted from | `prd/reports/INIT-PROJCAT-001-prd-think-4.md` on 2026-12-16 |
| Score | `prd/reports/INIT-PROJCAT-001-prd-quality.md` (C4: 0 material FAILs, handover: yes) |
| Context consulted | `config/programme.yaml`, `config/service-catalog-tarento-sdd-poc-0538.yaml` (meta only; no app repo yet), quality report gaps. Skipped (absent): `planning/`, sibling PRDs, ADRs, outline file |
| Companions | `/grilling`, `/domain-modeling`, `/opportunity-solution-tree`, `/strategy-red-team` not installed — inline protocol used |

## 1. Job and outcome

- **Job:** Every employee can find any current or past project of the company in one register and see the detail their relationship to *that* project entitles them to. The register holds on to project knowledge at the moments the people carrying it move on — project closure and roll-off — instead of relying on someone remembering to update it.
- **Why now** (lock 2)**:** Project knowledge leaves with people. What was done, for whom, with what stack, by whom and on what commercial terms lives in scattered spreadsheets `(Source: User-confirmed)` and in individual PMs' and delivery heads' heads. When they roll off, leave, or a project ends, it is lost.
- **If we do nothing:** Past projects become progressively unfindable; questions like "have we done core banking?" or "who knew this system?" become "ask around"; pre-sales misses references; joiners depend on whoever is still around.
- **Kill assumption:** Fails if, 90 days after launch, **either** of:
  - (a) fewer than **75%** of projects whose planned end date fell in the period were closed with a completed closure handover on or before **30 days** after that date;
  - (b) more than **40%** of active project records are past their review due date.

  The kill check uses the 90-day window that starts at go-live; measure (a) is computed over that window (REQ-21). At day 90, measure (a) covers roughly the first 60 days of planned end dates: projects whose planned end date falls in days 61–90 are still in their grace period and are listed as *pending* (REQ-21). `(Source: User-confirmed)` Thresholds and grace period are tunable (OQ-01). Usage volume is a supporting signal, not a kill criterion. Whether every project gets entered at all is **not measured in v1** — accepted risk, see assumption 7.

Built on the register and judged as such: pre-sales reference discovery (v1 via search and filters), HR/Ops onboarding (non-goal for v1).

## 2. Locked decisions

Confirmed in this session's grill (2026-12-16):

1. **The primary job is the tiered org-wide register.** Pre-sales discovery and HR/Ops onboarding are judged as uses on top of it.
2. **Why now = knowledge leaves with people.** Success is measured by handover capture and freshness, not traffic.
3. **The register captures knowledge at the moments it leaves.** Project closure and roll-off cannot complete without the handover. A light periodic review covers long-running projects.
4. **Access split.** Every employee sees Basic; identity comes from the organization's SSO/directory, and access ends on exit. Owner-managed membership unlocks Team for that project. Rolling a member off revokes it and records their history. Ops/PMO admin creates records, assigns the owner, back-fills, maintains value lists, and grants and revokes the leadership role. Resourcing-system sync is deferred (OQ-05).
5. **Non-goals** as listed in §3.
6. **Kill criterion** is closure capture plus freshness, as in §1.
7. **Confidential projects stay listed.** At Basic tier the client name is replaced by an admin-set generic descriptor, including in search. Legal accepted (OQ-02 resolved) `(Source: User-confirmed 2026-12-16; POC, no Legal ticket)`.
8. **The final team keeps Team access after closure.** People who are members when a project closes become final-team members and keep Team-tier access to it for as long as they are employed. People who rolled off before closure lose it at roll-off. The owner remains owner of a closed project. The owner and admin can correct the final team after closure; each change is audit-logged (REQ-03, REQ-24).
9. **Tiers are cumulative** (Commercial ⊇ Team ⊇ Basic). Each viewer gets the highest tier they are entitled to for that project, per the matrix in §4.
10. **Overdue closure is measured against a planned end date.** Every active project has a planned end date that its owner can change; each change records who and when. From the day after its planned end date, a project that is not closed is flagged overdue for closure; the flag clears only while the planned end date is today or later (REQ-20). Closing before the planned end date counts as on time.
11. **Domain, industry and tech stack are chosen from lists the Ops/PMO admin maintains.** Owners request missing values and the admin approves them. Retiring or merging a value moves its projects to the replacement value.
12. **No coverage measure in v1.** The register does not try to count projects that were never entered. This is an accepted risk (assumption 7), not an oversight.

## 3. In scope / non-goals

### In scope

- Project record with three cumulative visibility tiers (Basic / Team / Commercial), enforced per project on every surface.
- Record lifecycle: create, edit, back-fill, close; planned end date with change history; overdue-closure flag; periodic review with a stale flag.
- **Closure handover**, required to close a project.
- **Roll-off handover.** An outgoing owner names a successor. A rolling-off member's role and dates go into team history.
- **Final-team access** after closure.
- **Admin completion of handovers** on behalf of people who left without doing them.
- **Ownership reassignment** by the owner or an admin, with leadership approval of Commercial access for an admin owner or custodian (REQ-29, REQ-30, REQ-35).
- Team membership per project, managed by the owner, driving Team-tier access.
- **Maintained value lists** for domain, industry and tech stack, with an owner request / admin approval flow.
- Confidential-client masking at Basic tier.
- Search and filters (domain, industry, tech stack, status, dates) respecting the viewer's tier.
- Links out to wiki, repositories and CRM as plain references.
- **Role administration:** an Ops/PMO admin grants and revokes the leadership role; admin rights follow an SSO group, not an in-app control (REQ-32, REQ-33).
- Admin coverage view showing the two kill-criterion measures, the overdue lists, and records whose owner or active members exited without handover (REQ-34).

### Non-goals (load-bearing)

1. **Joiner checklists, induction tasks, HR joining formalities.** Follow-up initiative built on the register; it would compete with getting records filled in.
2. **Hosting documents or wiki pages.** The catalogue links out and does not replace those tools.
3. **Automatic sync from CRM, finance, HR or resourcing systems.** v1 uses manual entry and admin back-fill (OQ-05).
4. **Per-field configurable permission matrix.** Three fixed cumulative tiers in v1.
5. **Producing case-study collateral or publishing externally.**
6. **Resource allocation, timesheets, billing.** Not a PSA tool.
7. **Outbound notifications** (email or chat reminders). v1 shows overdue items and value-request status in the app only (OQ-12).
8. **Measuring whether every real project has been entered.** No reference count of engagements in v1 (lock 12).

## 4. Actors

### Access matrix (per project)

| Viewer | Basic | Team | Commercial |
|--------|:-----:|:----:|:----------:|
| Any employee | ✓ | — | — |
| Active member, or final-team member of a closed project | ✓ | ✓ | — |
| Ops/PMO admin | ✓ | ✓ (all projects) | — |
| Owner (PM or custodian) of the project | ✓ | ✓ | ✓¹ |
| Leadership | ✓ | ✓ (all projects) | ✓ (all projects) |

An admin who also holds the leadership role gets the leadership row.

¹ An Ops/PMO admin without the leadership role who is owner or custodian of a project, whether made owner while an admin or made an admin while owner, gets Team-tier rights only; Commercial is withheld until leadership approves it (REQ-29). If they stop being an admin, the restriction lifts (REQ-29, REQ-33). After a handover or reassignment the previous owner loses Commercial (REQ-13, REQ-30).

### Field-to-tier mapping

Tiers are cumulative (lock 9): each tier also delivers every field of the tiers below it.

| Tier | Fields |
|------|--------|
| Basic | The REQ-01 fields (name, client — or descriptor for a confidential project, domain, industry, tech stack, start date, status, owner, planned end date); actual end date of a past project; any approximate / unknown date marker (REQ-04); stale flag; last-confirmed date (REQ-19); overdue-for-closure flag; "reusable as reference"; confidential flag (shown to those who can see the project) |
| Team | Members and roles, with responsibilities (optional); architecture summary (optional; SRC-1); team history; final team; closure and roll-off handover content (field list per OQ-11); links (REQ-31); planned-end-date history; last planned end date kept at closure (REQ-12); last-edited-by and time (REQ-03, REQ-24); approval state of Commercial access for an admin owner or custodian (REQ-29) |
| Commercial | Fields per OQ-06 |

Exception: the next review due date (REQ-17) sits outside the tiers. It is shown only to the project's owner and to admins.

### Actions

| Actor | Can actually | Cannot / OQ |
|-------|--------------|-------------|
| Employee (any, incl. intern) | Search and view every project at Basic tier | See Team or Commercial of projects they are not entitled to; see a confidential client's real name |
| Member / final-team member | View Team tier of that project | Edit the record (OQ-03) |
| Owner (PM, or custodian assigned by admin) | Edit own project at all tiers; set and change the planned end date; add and roll off members; complete closure handover; hand or reassign ownership to a current employee (REQ-13, REQ-30); confirm the record current; request a new list value | Edit other projects; close without a closure handover; leave ownership without naming a successor; add list values directly |
| Leadership (role granted by admin) | View all tiers of every project; approve or deny Commercial access for an admin owner or custodian (REQ-29, REQ-35); edit Commercial fields of a project whose admin owner's approval is pending or denied (REQ-29) | Edit records they do not own, except as in REQ-29. Held by delivery heads and finance (OQ-04) |
| Ops/PMO admin | Create records; edit Basic and Team fields of any project; assign or reassign owner; back-fill past projects; set confidential flag and descriptor; maintain value lists and decide value requests; grant and revoke leadership role; complete handovers for people who exited; view coverage view; be made owner or custodian of a project (REQ-29) | View or edit Commercial fields unless also leadership, or approved by leadership for that project (REQ-29); grant or remove admin rights in-app (REQ-33) |
| Pre-sales | Search and filter at their own tier; contact the owner shown on the record | Unmask confidential clients beyond their tier |
| HR/Ops (onboarding) | Use the register as any employee | Checklists and induction — non-goal |

## 5. Capabilities

| ID | Capability | Journeys covered | Notes |
|----|------------|------------------|-------|
| CAP-01 | Maintain project records (create, edit, back-fill, planned end date) | J-01, J-04, J-08 | Admin creates; owner maintains |
| CAP-02 | Per-project cumulative tiered visibility | J-02, J-03, J-04, J-05, J-06, J-09 | Every surface, incl. search |
| CAP-03 | Team membership management | J-03, J-05 | Drives Team tier |
| CAP-04 | Handover capture at closure and roll-off | J-04, J-05, J-06 | Core of the job |
| CAP-05 | Search and filter the register | J-02 | Tier-respecting |
| CAP-06 | Freshness and overdue-closure tracking | J-06, J-07, J-08 | Computes the kill criterion |
| CAP-07 | Confidential-client masking | J-02 | Basic tier only |
| CAP-08 | Maintained value lists for domain, industry and tech stack | J-01, J-10 | Makes filters reliable |

## 6. Requirements

| ID | CAP | Requirement (WHAT) | Condition / event | Observable result | Evidence |
|----|-----|--------------------|-------------------|-------------------|----------|
| REQ-01 | CAP-01 | An admin can create a project record with mandatory Basic fields and an owner | Admin saves a record with name, client (or descriptor), domain, industry and tech stack (from the maintained lists, REQ-25), start date, status, owner, and — for an active project — planned end date | Record listed for all employees at Basic tier; an architecture summary (Team tier) may be recorded; it is optional, not checked by REQ-02, and not part of the closure gate (REQ-12) | unit; live CAP-01, J-01 |
| REQ-02 | CAP-01 | A record cannot be saved with a mandatory field missing | Save with a missing mandatory field | Save rejected; missing fields identified; a back-filled date marked approximate or unknown counts as present (REQ-04) | unit |
| REQ-03 | CAP-01 | The owner can edit their project at all tiers, including after closure | Owner edits own project | Change visible to entitled viewers; last-edited-by and time recorded; post-closure changes to membership, final team or team history are audit-logged (who, when, before/after); closure handover edits are limited per REQ-12 | unit; live CAP-01 |
| REQ-04 | CAP-01 | An admin can back-fill a past project with an owner, Basic and Team fields | Admin creates a record with status past | Record listed as past with an end date and owner; final team recorded; any date may be marked *approximate* or *unknown* (OQ-07 default), and the marker satisfies the mandatory-field check (REQ-02); closure handover fields (including "reusable as reference") are optional; the record is not subject to the closure gate (REQ-12); an optional architecture summary may be recorded | unit; live J-01 |
| REQ-05 | CAP-01 | The owner can change the planned end date of an active project; every change is kept | Owner sets a new planned end date | New date shown; previous date, who changed it and when visible at Team tier (members, owner, admin and leadership; §4 field-to-tier table) | unit; live CAP-01, J-08 |
| REQ-06 | CAP-02 | Each viewer gets the highest tier the access matrix and the field-to-tier table (§4) give them for that project, and every lower tier with it | Any authenticated employee views any project | Exactly the fields of their tier and the tiers below are delivered; higher-tier fields are not delivered | unit; live CAP-02, J-02, J-09 |
| REQ-07 | CAP-02 | Entitlement is evaluated per project at each view | User is a member of A, not of B | A at Team tier, B at Basic tier | unit; live CAP-02, J-03 |
| REQ-08 | CAP-02 | Only current employees can access the catalogue | Unauthenticated or exited person attempts access | Access denied; no project data shown | unit; live CAP-02 |
| REQ-09 | CAP-02, CAP-04 | When a project closes, its active members become final-team members and keep Team-tier access | Owner closes a project with active members | Those people still see the project at Team tier after closure and appear as the final team. Adding someone to the final team after closure grants them Team access; that grant is audit-logged (REQ-03, REQ-24). Removing someone from the final team after closure revokes their Team access on their next view; the change is audit-logged | unit; live CAP-02, J-04 |
| REQ-10 | CAP-03 | The owner can add a member with a role and responsibilities to an active project | Owner adds a person with a role and, optionally, responsibilities | Person listed as an active member with their role and any responsibilities given (optional); sees Team tier on next view | unit; live CAP-03, J-03 |
| REQ-11 | CAP-03, CAP-04 | Rolling a member off an active project records their history and revokes Team access | Owner rolls off a member | Member appears in team history with role and start/end dates; their next view of that project is at the tier the matrix still gives them | unit; live CAP-04, J-05 |
| REQ-12 | CAP-04 | A project cannot be closed without a completed closure handover | Owner closes a project | Close succeeds only when the closure handover fields (OQ-11) are present; status becomes past with an end date; the last planned end date is kept alongside the actual end date; project stays listed and searchable. After submission the owner or an admin may edit closure handover fields; for anyone who edits, a mandatory handover field cannot be emptied, and every edit is audit-logged (who, when, before/after), as for Commercial changes | unit; live CAP-04, J-04 |
| REQ-13 | CAP-04 | An owner cannot leave ownership without naming a successor owner | Owner hands over ownership | Successor shown as owner; previous owner kept in team history; the successor must be a current employee; after handover the previous owner loses Commercial access and keeps Team access only while still an active member; if the project is closed, the previous owner loses Team access unless they are in the final team `(Source: User-confirmed)` | unit; live CAP-04, J-06 |
| REQ-14 | CAP-04 | An admin can assign a custodian and complete a closure or roll-off handover for a person who exited without doing it | Owner or member has exited the company, or the owner of a **closed** project has exited | Handover recorded as completed by the admin on that person's behalf; record keeps an owner (an admin assigns a custodian); an admin custodian gets Commercial only after leadership approval (REQ-29) | unit; live J-06 |
| REQ-15 | CAP-05 | Users can search by free text and filter by domain, industry, tech stack, status and date range | User enters a query and/or picks filter values from the maintained lists | Matching projects listed; values selected within one filter combine with OR, and different filters combine with AND; the date range matches projects whose active span (start date to actual end date, or to today if active) overlaps the range; a project whose start date or actual end date is unknown never matches a date range, even when its other date is known, and approximate dates match as recorded; a tech-stack filter matches projects that include that value | unit; live CAP-05, J-02 |
| REQ-16 | CAP-05 | Search never matches on, or shows, content above the viewer's tier (field-to-tier table, §4) | Viewer searches a term that occurs only in fields above their tier for a project, or in a masked client name | That project is not returned on that term; no hidden snippet shown | unit; live CAP-05, J-02 |
| REQ-17 | CAP-06 | Each active record has a review due date per the review cycle | Record created or confirmed current | Next review due date shown to owner and admin (cycle: OQ-01) | unit |
| REQ-18 | CAP-06 | The owner can confirm the record is current | Owner confirms | Last-confirmed date updates; stale flag cleared | unit; live J-07 |
| REQ-19 | CAP-06 | Active records past their review due date are flagged stale to every viewer | Review due date passes unconfirmed | Stale indicator with last-confirmed date on the record and in search results; record stays visible | unit; live CAP-06, J-07 |
| REQ-20 | CAP-06 | Active projects past their planned end date are flagged overdue for closure | From the day after the planned end date while the project is not closed | Overdue-for-closure indicator shown to every viewer on the record and in search results, and listed in the coverage view; the flag clears only while the planned end date is today or later; it is independent of the kill-measure grace period | unit; live CAP-06, J-08 |
| REQ-21 | CAP-06 | Admins can see the two kill-criterion measures for a chosen period | Admin opens the coverage view and picks a period | Shows (a): of projects whose planned end date (as recorded at the **start** of the period; rescheduling during the period does not remove a project from the denominator; a project with no planned end date at the start of the period uses the first planned end date recorded during the period; a project whose date is moved earlier into the period, during the period, is counted using its new date) falls in the period, the % closed with a completed closure handover on or before the end of the grace period after that date — closing early counts as on time; projects whose grace period has not ended by the end of the measurement period are excluded from the denominator and listed as *pending*; back-filled records are excluded from measure (a); and (b): % of active records stale at the end of the period. Each measure lists the projects behind it | unit; live CAP-06, J-08 |
| REQ-22 | CAP-07 | An admin can mark a project confidential with a generic client descriptor | Admin sets the flag | Saved only when a descriptor is provided | unit |
| REQ-23 | CAP-07 | Viewers at Basic tier only see the descriptor of a confidential project, never the client name | Basic-only viewer lists, views or searches a confidential project | Descriptor shown; real client name absent on every surface | unit; live CAP-07, J-02 |
| REQ-24 | CAP-01 | An admin can edit Basic and Team fields of any project, active or past | Admin edits a project they do not own | Change saved and visible to entitled viewers; last-edited-by and time recorded; post-closure changes to membership, final team or team history are audit-logged (who, when, before/after); closure handover edits are limited per REQ-12; Commercial fields not available to the admin | unit; live CAP-01 |
| REQ-25 | CAP-08 | Domain, industry and tech stack values can only be chosen from the admin-maintained lists | Admin or owner sets these fields | Only values on the current lists can be chosen; how many values each field takes per project: OQ-15 | unit; live CAP-08 |
| REQ-26 | CAP-08 | An admin can add, rename, retire and merge list values | Admin changes a list | Added value becomes choosable; renamed value shows its new name on every project using it; duplicate names rejected | unit; live CAP-08, J-10 |
| REQ-27 | CAP-08 | Retiring or merging a value in use moves its projects to a replacement value | Admin retires or merges a value used by one or more projects | Admin must name a replacement; every affected project now carries the replacement (a project that already carries the replacement value keeps it once), and filtering by the replacement returns them; the retired value can no longer be chosen | unit; live CAP-08 |
| REQ-28 | CAP-08 | An owner can request a missing value; the admin approves or rejects it | Owner submits a value request for a list | Request visible to admins with the requester; on approval the value is added to the list; the requester sees the request's status (pending, approved, rejected) in the app | unit; live CAP-08, J-10 |
| REQ-29 | CAP-02 | An owner or custodian who is an admin without the leadership role has Team-tier rights only on that project until leadership approves Commercial access | An admin who is not leadership is assigned as owner or custodian (REQ-14, REQ-30), or an existing owner or custodian becomes an admin (REQ-33), or an admin owner or custodian has the leadership role revoked (REQ-32) | The admin sees and edits Basic and Team fields of that project; Commercial fields are not delivered until a leadership user approves; approval and denial are audit-logged (who, when); approver: a leadership user (delivery heads and finance, OQ-04); while approval is pending or after a denial, leadership may edit that project's Commercial fields; a denied request can be raised again by the admin owner; the restriction follows the owner's current admin status: it applies from their next view after they become an admin, and lifts when they stop being an admin (REQ-33), after which they have Commercial as owner | unit; live CAP-02, J-06 |
| REQ-30 | CAP-04 | An owner or an admin can reassign ownership at any time to a current employee | Owner or admin names a new owner | New owner shown; only current employees can be chosen; the change is audit-logged; if the new owner is an admin who is not leadership, REQ-29 applies; the previous owner loses Commercial access, keeps Team access only while an active member, and is kept in team history (as in REQ-13) | unit; live CAP-04, J-06 |
| REQ-31 | CAP-01 | The owner or an admin can add, edit and remove labelled links (wiki, repository, CRM) on a project | Owner or admin saves, changes or removes a link | Link shown at Team tier; the catalogue stores the link only; access to the target is governed by the target system | unit |
| REQ-32 | CAP-02 | An Ops/PMO admin can grant and revoke the leadership role | Admin grants or revokes leadership for a user | The user's next view reflects the new tier; each change is audit-logged (who, when) | unit |
| REQ-33 | CAP-02 | Ops/PMO admins are provisioned and removed through an SSO group (assumption 1), not in-app | A user is added to or removed from the admin SSO group | Admin rights follow the group; no in-app control grants or removes admin rights | unit |
| REQ-34 | CAP-04, CAP-06 | Records whose owner has exited, and active members who exited without being rolled off, are surfaced in the coverage view | Owner or active member exits the company | Record listed in the coverage view until a custodian is assigned; an exited active member is listed until rolled off | unit; live CAP-06, J-06 |
| REQ-35 | CAP-02 | Leadership can see pending Commercial-access approval requests from admin owners or custodians, and approve or deny them | An admin who is not leadership is assigned as owner or custodian, an existing owner or custodian becomes an admin (REQ-33), an admin owner or custodian has the leadership role revoked (REQ-32), or an admin owner raises a denied request again | Pending requests are listed in the app for leadership users with the project and the requesting admin; leadership approves or denies each; the outcome and audit log follow REQ-29. A pending request is withdrawn when the requesting admin stops being owner or custodian of the project (reassignment under REQ-30, or exit), stops being an admin (REQ-33), or is granted the leadership role (REQ-32); the withdrawal is audit-logged (who, when, reason) and the request leaves leadership's list. A withdrawn request cannot be approved | unit; live CAP-02, J-06 |

## 7. Negative and failure paths

| REQ | Condition | Required behavior | Why it matters |
|-----|-----------|-------------------|----------------|
| REQ-06 | Viewer opens a project via a shared link above their tier | Only their tier's fields and lower are delivered | Commercial leakage is the highest-impact failure |
| REQ-16 / REQ-23 | Search term matches only hidden fields or a masked client name | No result on that term, no snippet | Search is the most likely leak route |
| REQ-11 | Member rolled off while browsing | Next view of that project is at their remaining tier | Revocation must take effect, not wait for session expiry |
| REQ-09 / REQ-08 | Final-team member exits the company | All access ends (REQ-08), whatever final-team status says | Final-team access lasts only while employed (lock 8) |
| REQ-12 | Owner tries to close without the handover | Close rejected; missing handover fields identified | Closure is the moment knowledge leaves |
| REQ-13 / REQ-14 | Owner exits without handing over | Admin assigns a custodian and completes the handover; record never ownerless | Otherwise the record dies with the owner |
| REQ-05 / REQ-20 | Owner keeps pushing the planned end date to avoid the overdue flag | Allowed; every change is kept and visible at Team tier, including to admin and leadership; changes during a measurement period do not remove the project from measure (a) (REQ-21) | Extensions are real; gaming must be visible, not blocked |
| REQ-20 | Project ended in reality but nobody closed it | Flagged overdue for closure; counts against kill measure (a) | This is the failure the handover approach exists to catch |
| REQ-19 | Owner never confirms a long-running record | Record stays visible, flagged stale | Hiding stale records would hide the problem |
| REQ-22 | Confidential flag without a descriptor | Save rejected | Prevents a blank or accidentally real client label |
| REQ-03 / REQ-24 / REQ-09 | Owner or admin changes membership, final team or team history of a closed project | Allowed; every change is audit-logged (who, when, before/after); adding someone to the final team grants Team access, and removing someone revokes it on their next view (REQ-09) (reopen: OQ-13) | Corrections (e.g. a wrong back-filled final team) must be possible; the audit trail keeps access grants visible |
| REQ-03 / REQ-24 | Non-owner, non-admin attempts to edit a record | Edit not available; record unchanged | Only owners and admins change records |
| REQ-28 | Owner needs a value that isn't on the list yet | Owner submits a request and saves the project with the closest existing value; changes it after approval | The list must never block entering a project |
| REQ-28 | Admin rejects a value request | Request shows rejected to the requester; project keeps its existing value | Owner knows the outcome without asking |
| REQ-27 | Admin retires a value in use without naming a replacement | Retirement rejected | Prevents projects silently dropping out of filters |
| REQ-26 | Admin adds a value that already exists (same name) | Rejected; existing value identified | Duplicates are what the lists exist to prevent |
| REQ-29 / REQ-35 | Admin made owner or custodian, or owner made admin | Commercial hidden until leadership approval; the restriction follows current admin status (REQ-33); while pending or after a denial, leadership may edit Commercial fields; a denied request can be raised again; a pending request is withdrawn if the admin stops being owner or custodian, stops being an admin, or becomes leadership (REQ-35); approval, denial and withdrawal are audit-logged | Admin custody must not become a Commercial leak |
| REQ-32 | Leadership revoked | The user's next view drops to their matrix tier; an admin owner or custodian falls under REQ-29 and a request is raised (REQ-35) | Revocation must take effect, not wait for session expiry |
| REQ-01 / REQ-05 | Planned end date before the start date | Save rejected | A date before the project began cannot be real |
| REQ-04 / REQ-12 | Actual end date before the start date | Rejected | A date before the project began cannot be real |
| REQ-05 / REQ-20 | New planned end date already in the past | Allowed; the project stays overdue for closure | Owners can record the true date without clearing the flag |
| REQ-03 / REQ-24 | Two people edit the same record at once | The second save does not silently overwrite the first; the person saving is told and can review the change before saving | Silent overwrites would lose captured knowledge |

## 8. Contract seeds (semantic)

None — no cross-repo boundary. The service catalog lists only `projcat-meta`. Employee identity and exit status come from the organization's SSO/directory (assumption 1), which is an external dependency, not a seam between programme repos. Re-check when app repos are added.

## 9. NFR applicability

| Area | Requirement or N/A rationale |
|------|------------------------------|
| Security | Tier enforcement on every read and search surface (REQ-06, 07, 16, 23); current-employees-only access (REQ-08). Changes to Commercial fields, confidential flags, leadership role grants, owner reassignments, leadership role revocations, leadership approvals, denials and withdrawals of Commercial access requests for admin owners or custodians, planned-end-date changes, post-closure membership changes, closure handover edits, list retirements and merges, and admin-completed handovers are audit-logged (who, when, what). |
| Reliability | Internal business-hours tool; standard internal-app availability. Specific target: OQ-08 (non-blocking). |
| Performance / capacity | Search returns results at **p95 ≤ 2 s** with **10,000 projects** and **100 concurrent users**. (Proposal; engineering may challenge.) |
| Observability | Kill-criterion measures (REQ-21) are product metrics. Denied attempts to reach Team or Commercial tiers are logged for review. |
| Privacy / data handling | Team tier and team history hold employee names and roles (internal personal data). Commercial fields are confidential business data. Client names are NDA-bound (CAP-07). Former members stay in team history; retention: OQ-09. Field-level tiers: §4 field-to-tier table. |
| Migration / compatibility | Greenfield. Back-fill is manual admin entry; bulk import: OQ-05. Starting value lists are seeded by Ops/PMO before launch (OQ-14). |
| Rollback / recovery | Last-edited-by and time kept; owner or admin can correct an accidental edit. Planned-end-date history is kept (REQ-05). Submitted handovers cannot be deleted; mandatory handover fields cannot be emptied, and edits are audit-logged (REQ-12). A merge cannot be undone automatically in v1; the admin can re-add a value and reassign projects. Full version history: OQ-10. |
| Operations / support | Ops/PMO owns the register, maintains the value lists, decides value requests, administers the leadership role, and works the overdue lists in the coverage view. |

## 10. Assumptions

| ID | Assumption | Status | Dependent REQs | Default if false |
|----|------------|--------|----------------|------------------|
| 1 | One SSO/directory identifies employees and reflects exits | unverified | REQ-06, REQ-08, REQ-09, REQ-13, REQ-14, REQ-30, REQ-33, REQ-34, REQ-35 | Admin-maintained user list; exits become a manual admin step |
| 2 | Owners accept a short mandatory handover at closure and roll-off | unverified (kill measure a tests it) | REQ-11–13 | Admin completes on their behalf (REQ-14); handover field set reduced |
| 3 | Owners set a realistic planned end date and update it on extension | unverified | REQ-05, REQ-20, REQ-21 | Admin sets or corrects dates from delivery heads' plans; measure (a) reviewed manually; measure (a) uses the planned end date rule in REQ-21 |
| 4 | Ops/PMO can back-fill recent past projects before or shortly after launch | unverified | REQ-04 | Launch with active projects; back-fill tracked outside the kill criterion |
| 5 | Three cumulative tiers fit the brief's personas (intern / joiner / PM) | accepted in grill | REQ-06 | Revisit in a follow-up; per-field matrix stays a non-goal |
| 6 | Owners are a reliable source of membership | unverified | REQ-10, REQ-11 | Pursue resourcing sync (OQ-05) |
| 7 | Ops/PMO enters every new project when it is won, so unentered projects are rare (not measured — lock 12) | accepted risk | REQ-01, REQ-21 | Add a reference-count coverage measure in a follow-up (admin records the authoritative count of active engagements each period) |
| 8 | Ops/PMO will decide value requests promptly enough that owners don't stay on a "closest value" for long | unverified | REQ-28 | Admin's pending-request queue added to the coverage view as a supporting indicator |

## 11. Open questions

| ID | Question | Owner | Blocking | Required-by | Default if deferred |
|----|----------|-------|----------|-------------|---------------------|
| OQ-01 | Final kill thresholds, closure grace period and review cycle length | PM | no | spec-draft | 75% / 40% at 90 days; 30-day closure grace; 90-day review cycle |
| OQ-02 | Does Legal accept listing confidential projects with a generic descriptor? | PM / Legal | no (resolved) | spec-draft | **Resolved 2026-12-16:** Legal accepts the descriptor approach (lock 7) `(Source: User-confirmed; POC, no Legal ticket)` |
| OQ-03 | Can members (not only the owner) edit Team-tier fields? | PM | no | spec-draft | No — owner and admin only in v1 |
| OQ-04 | Which roles hold "leadership"? | PM | no (resolved) | spec-draft | **Resolved 2026-12-16:** delivery heads and finance, granted per person by an Ops/PMO admin (REQ-32) `(Source: User-confirmed)` |
| OQ-05 | Bulk import for back-fill, and membership sync from a resourcing system? | PM / PE | no | feasibility | Neither in v1 |
| OQ-06 | Exact Commercial-tier field list | PM / finance | no | spec-draft | Contract type, contract value band (not exact value), billing model, commercial contact |
| OQ-07 | May back-filled records carry approximate or unknown dates? | PM | no | spec-draft | Yes, dates only: any date may be marked approximate or unknown (REQ-04) |
| OQ-08 | Availability target | PE | no | tech-review | Standard internal-app target |
| OQ-09 | Retention of past projects and former members' names | PM / Legal | no | later | Keep indefinitely |
| OQ-10 | Is full version history of records needed? | PM | no | later | No; last-edited-by + time, plus planned-end-date history |
| OQ-11 | Exact field set for the closure and member roll-off handovers | PM | no | spec-draft | Closure: outcome summary, confirmed tech stack, confirmed final team, reusable as reference (yes / no / ask client). Member roll-off: role and dates, optional notes |
| OQ-12 | Outbound reminders for overdue reviews, closures, handovers and value requests? | PM | no | later | None in v1; in-app flags, request status and the coverage view only |
| OQ-13 | Can a closed project be reopened? | PM | no | spec-draft | No in v1; the owner can still edit a closed record's fields (REQ-03), and the owner and admin can correct membership and the final team, audit-logged (REQ-03, REQ-24) |
| OQ-14 | Starting values for the domain, industry and tech stack lists | Ops/PMO | no | launch | Ops/PMO seeds them before launch from existing project spreadsheets |
| OQ-15 | How many values each list field takes per project | PM | no | spec-draft | Industry: exactly one. Domain: one or more. Tech stack: one or more |

## 12. Journeys

| ID | Actor | Trigger | Main flow | Primary edge | Abandon | Caps exercised |
|----|-------|---------|-----------|--------------|---------|----------------|
| J-01 | Ops/PMO admin | Project won, or past project to back-fill (not in brief) | Create record → fill Basic (and, for back-fill, Team) fields, picking list values → assign owner → listed | Original PM has left → custodian assigned (REQ-14) | Mandatory field missing → not saved | CAP-01, CAP-08 |
| J-02 | Employee / pre-sales | Wants to know what the company has done in a domain or tech | Search and pick filter values → open project → sees own tier | Confidential project → descriptor instead of client | No match → the user can tell which filters produced no results and can change them | CAP-02, CAP-05, CAP-07 |
| J-03 | Joiner + owner | Person joins a project | Owner adds person with role and responsibilities → person opens project → Team tier | Member of two projects → Team on both, Basic elsewhere | Owner never adds them → stays at Basic | CAP-02, CAP-03 |
| J-04 | Owner + final team | Project ends (not in brief) | Owner fills closure handover → closes → status past; active members become final team and keep Team access | Handover incomplete → close rejected | Owner leaves before closing → J-06 | CAP-01, CAP-02, CAP-04 |
| J-05 | Owner + rolling-off member | Member leaves an active project (not in brief) | Owner rolls member off → role and dates into team history → member's next view at Basic | Member exits the company → all access ends (REQ-08) | — | CAP-02, CAP-03, CAP-04 |
| J-06 | Outgoing owner / admin | Owner moves on or exits (not in brief) | Outgoing owner names successor → successor owns record | Owner exited without handover → admin assigns custodian and completes handover (REQ-14); admin custodian without leadership → Commercial withheld until leadership approves (REQ-29); exited owner listed in the coverage view until a custodian is assigned (REQ-34) | — | CAP-02, CAP-04, CAP-06 |
| J-07 | Owner | Review due date reached on a long-running project (not in brief) | Owner reviews → updates → confirms current | Owner ignores → flagged stale to everyone | — | CAP-06 |
| J-08 | Owner / admin | Planned end date passes (not in brief) | Project flagged overdue → owner either closes it (J-04) or sets a new planned end date | Owner keeps moving the date → each change visible at Team tier, including to admin and leadership | Nobody acts → stays overdue and counts against measure (a) in the coverage view | CAP-01, CAP-06 |
| J-09 | Leadership / admin | Needs a view of a project they are not on (not in brief) | Opens project → leadership sees all tiers; admin sees Basic + Team | Admin without leadership opens Commercial content → not delivered | — | CAP-02 |
| J-10 | Owner + admin | Owner's project uses a technology, domain or industry not yet on the list (not in brief) | Owner saves with closest value and requests the new value → admin approves → value added → owner updates the project | Admin rejects → owner sees rejected; project keeps existing value | Admin never decides → request stays pending, visible to admins | CAP-08 |

Paths not in the brief: J-01, J-04 to J-10, final-team access after closure, and confidential masking in J-02.

## 13. Domain terms

| Term | Meaning in this INIT | Collision with existing product? |
|------|----------------------|----------------------------------|
| Register / catalogue | The full set of project records, current and past | Programme name "Project Catalogue" — same meaning |
| Project record | One entry for one client engagement | none known |
| Status | Active or past (closed) | none |
| Tier | Cumulative level of detail for a specific project: Basic ⊂ Team ⊂ Commercial | none |
| Owner | The project's PM, or a custodian assigned by an admin when no PM is available | none |
| Custodian | Owner assigned by an admin when the PM has left or is unknown; same rights as a PM, except that an admin custodian without the leadership role gets Commercial only after leadership approval (REQ-29) | none |
| Active member | Person currently assigned to an active project, with a role and start date | none |
| Final team | People who were active members when the project closed, as corrected afterwards by the owner or admin (audit-logged); they keep Team access while employed | none |
| Team history | Members who rolled off before closure, plus previous owners, with role and dates | none |
| Handover | Required knowledge capture at closure (closure handover) or at roll-off | none |
| Planned end date | Owner-maintained expected end of an active project; changes are kept | none |
| Overdue for closure | A project is overdue for closure from the day after its planned end date while it is not closed. The flag clears only while the planned end date is today or later. The flag is independent of the kill-measure grace period | none |
| Stale | Active record past its review due date | none |
| Value list | Admin-maintained set of allowed values for domain, industry or tech stack | none |
| Value request | Owner's request to add a value to a list; pending, approved or rejected | none |
| Leadership | Admin-granted role, held by delivery heads and finance, with all tiers on every project (OQ-04) | none |
| Confidential project / descriptor | Project whose client may not be named at Basic tier / the generic label shown instead | none |

## Stress test (T3, inline)

| # | Load-bearing claim | Fails if | Cheapest test | Outcome |
|---|--------------------|----------|---------------|---------|
| 1 | A mandatory handover captures knowledge owners would otherwise lose | Owners fill handovers with junk to get past the gate | Review 10 pilot closure handovers for usefulness | Survives with REQ-12; OQ-11 keeps the field set small |
| 2 | The planned end date catches projects that end quietly | Owners never set real dates, or push them indefinitely | Compare the overdue list with delivery heads' list of ended projects after one month of pilot | Survives as assumption 3; date-change history (REQ-05) makes gaming visible; measure (a) uses the planned end date rule in REQ-21 |
| 3 | Maintained lists keep filters reliable without blocking owners | Admins don't keep up with requests, and owners stay on wrong values | Track pending-request age in the pilot | Survives as assumption 8 with the request flow (REQ-28) and closest-value fallback |
| 4 | Not measuring coverage is acceptable for v1 | Many won projects never get entered, and nobody notices | Compare register against a finance list of active engagements once, at 90 days | Casualty accepted as risk → assumption 7, lock 12, non-goal 8; follow-up measure named |
| 5 | Anonymised listing of confidential clients is acceptable | Legal treats even existence as disclosure | One question to Legal | Survives — Legal accepted (OQ-02 resolved 2026-12-16) |
