# INIT-PROJCAT-001: Project Catalogue — register that captures project knowledge at handover (prd-think candidate)

| Field | Value |
|-------|-------|
| Initiative | INIT-PROJCAT-001 |
| Status | candidate |
| Brief | conversation (`/prd-think` arguments, 2026-12-16) |
| Existing PRD | none — `prd/INIT-PROJCAT-001.md` not created or modified |
| Candidate path | `prd/reports/INIT-PROJCAT-001-prd-think-2.md` |
| Score | `/prd-quality` — not written by this skill |
| Context consulted | `config/programme.yaml`, `config/service-catalog-tarento-sdd-poc-0538.yaml` (meta only; no app repo yet). Skipped (absent): `planning/`, sibling PRDs, ADRs, outline file. Earlier candidate `INIT-PROJCAT-001-prd-think.md` exists and was not used as input (independent grill) |
| Companions | `/grilling`, `/domain-modeling`, `/opportunity-solution-tree`, `/strategy-red-team` not installed — inline protocol used |

## 1. Job and outcome

- **Job:** Every employee can find any current or past project of the company in one register and see the detail their relationship to *that* project entitles them to. The register holds on to project knowledge when the people who carry it move on — at project closure and at roll-off — instead of relying on someone remembering to update it.
- **Why now:** Project knowledge leaves with people. What was done, for whom, with what stack, by whom, and on what commercial terms lives in scattered spreadsheets and in individual PMs' and delivery heads' heads. When they roll off, leave, or a project closes, it is lost.
- **If we do nothing:** Past projects become progressively unfindable; every question ("have we done core banking?", "who knew this system?") becomes "ask around"; pre-sales misses references; joiners depend on whoever is still around.
- **Kill assumption:** Fails if, 90 days after launch, **any** of: (a) fewer than **75%** of projects closed in that period have a completed closure handover; (b) fewer than **60%** of active projects have a complete Basic tier; (c) more than **40%** of active project records are past their review due date. (Thresholds tunable — OQ-01.) Usage volume is a supporting signal, not a kill criterion.

Built on the register and judged as such: pre-sales reference discovery (v1 via search/filter), HR/Ops onboarding (non-goal for v1).

## 2. Locked decisions

Confirmed in this grill (2026-12-16):

1. **Primary job is the tiered org-wide register** (brief option a). Pre-sales discovery and HR/Ops onboarding are judged as uses on top of it.
2. **Why now = knowledge leaves with people.** Success is coverage + freshness + handover capture, not traffic.
3. **The register captures knowledge at the moments it leaves:** project closure and roll-off cannot complete without the handover fields. A light periodic review still covers long-running projects.
4. **Access split:** every employee sees Basic (identity from the organization's SSO/directory; access ends on exit). PM-managed membership unlocks Team for that project only; rolling a member off revokes it and records their handover. Ops/PMO admin creates records, assigns the PM, back-fills past projects, and grants the leadership role. Commercial is visible to the project's PM and leadership only; admins do not see it by default. Resourcing-system sync is deferred (OQ-05).
5. **Non-goals accepted** as listed in §3 (checklists/induction, document hosting, system sync, per-field permissions, external collateral, PSA functions). Search + filters that respect each viewer's tier stay in v1.
6. **Kill criterion** = the three loosened thresholds in §1.
7. **Confidential (NDA) projects stay listed**; at Basic tier the client name is replaced by an admin-set generic descriptor, including in search. Legal sign-off: OQ-02.

## 3. In scope / non-goals

### In scope

- Project record with three visibility tiers (Basic / Team / Commercial), enforced per project on every surface.
- Record lifecycle: create, edit, back-fill, close; periodic review with stale flag.
- **Closure handover** (outcome summary, final team, confirmed tech stack) required to close a project.
- **Roll-off handover**: a rolling-off PM must name a successor or custodian; a rolling-off member's role and dates go into team history.
- **Admin completion** of a handover on behalf of someone who left without doing it.
- Team membership per project, managed by the PM, driving Team-tier access.
- Confidential-client masking at Basic tier.
- Search and filters (domain, industry, tech stack, status, dates) respecting the viewer's tier.
- Links out to wiki, repositories and CRM as plain references.
- Admin view of the kill-criterion measures.

### Non-goals (load-bearing)

1. **Joiner checklists, induction tasks, HR joining formalities** — follow-up initiative built on the register.
2. **Hosting documents or wiki pages** — links out only.
3. **Automatic sync from CRM, finance, HR or resourcing systems** — manual entry and admin back-fill in v1 (OQ-05).
4. **Per-field configurable permission matrix** — three fixed tiers in v1.
5. **Producing case-study collateral or publishing externally.**
6. **Resource allocation, timesheets, billing** — not a PSA tool.

## 4. Actors

| Actor | Can actually | Cannot / OQ |
|-------|--------------|-------------|
| Employee (any, incl. intern) | Search and view every project at Basic tier | See Team/Commercial of projects they are not entitled to; see a confidential client's real name |
| Project member | View Team tier of projects where they are an active member | Edit the record (OQ-03); see Commercial unless also PM/leadership |
| Project PM | Edit own project at all tiers; add/roll off members with roles; complete closure handover; hand over to a successor; confirm record current | Edit other projects; close own project without the closure handover |
| Leadership (named role) | View Commercial tier of all projects | Who holds the role — OQ-04 |
| Ops/PMO admin | Create records, assign/reassign PM or custodian, back-fill past projects, set confidential flag + descriptor, grant leadership role, complete handovers for people who left, view coverage measures | View Commercial tier unless also granted leadership |
| Pre-sales | Search/filter at their own tier; contact the PM shown on the record | Unmask confidential clients beyond their tier |
| HR/Ops (onboarding) | Use the register as any employee | Checklists/induction — non-goal |

## 5. Capabilities

| ID | Capability | Journeys covered | Notes |
|----|------------|------------------|-------|
| CAP-01 | Maintain project records (create, edit, back-fill) | J-01, J-04 | Admin creates; PM maintains |
| CAP-02 | Per-project tiered visibility (Basic / Team / Commercial) | J-02, J-03, J-05 | Enforced on every surface incl. search |
| CAP-03 | Team membership management | J-03, J-05 | Membership drives Team tier |
| CAP-04 | Handover capture at closure and roll-off | J-04, J-05, J-06 | Core of the job (lock 3) |
| CAP-05 | Search and filter the register | J-02 | Tier-respecting |
| CAP-06 | Freshness and coverage tracking | J-07 | Measures the kill criterion |
| CAP-07 | Confidential-client masking | J-02 | Basic tier only |

## 6. Requirements

| ID | CAP | Requirement (WHAT) | Condition / event | Observable result | Evidence |
|----|-----|--------------------|-------------------|-------------------|----------|
| REQ-01 | CAP-01 | An admin can create a project record with mandatory Basic fields and an assigned PM | Admin saves a record with name, client (or descriptor), domain, industry, tech stack, start date, status, PM | Record listed for all employees at Basic tier | unit; live CAP-01, J-01 |
| REQ-02 | CAP-01 | A record cannot be saved with a mandatory Basic field missing | Save with a missing mandatory field | Save rejected; missing fields identified | unit |
| REQ-03 | CAP-01 | The assigned PM can edit their project at all tiers | PM edits own project | Change visible to entitled viewers; last-edited-by and time recorded | unit; live CAP-01 |
| REQ-04 | CAP-01 | An admin can back-fill a past project with a PM or a named custodian | Admin creates a record with status past | Record listed as past with owner shown; approximate dates allowed per OQ-07 | unit; live J-01 |
| REQ-05 | CAP-02 | Every authenticated employee sees the Basic tier of every project | Any employee views any project | Basic fields shown; Team and Commercial fields not delivered to the viewer | unit; live CAP-02, J-02 |
| REQ-06 | CAP-02 | An active member sees that project's Team tier | Member views their project | Architecture overview, team, roles and responsibilities, team history, external links shown | unit; live CAP-02, J-03 |
| REQ-07 | CAP-02 | The project's PM and holders of the leadership role see its Commercial tier | PM or leadership views the project | Commercial fields shown (field list: OQ-06) | unit; live CAP-02 |
| REQ-08 | CAP-02 | Entitlement is evaluated per project at each view | User is a member of A, not of B | A at Team tier, B at Basic tier | unit; live CAP-02, J-03 |
| REQ-09 | CAP-02 | Only current employees can access the catalogue | Unauthenticated or exited person attempts access | Access denied; no project data shown | unit; live CAP-02 |
| REQ-10 | CAP-03 | A PM can add a member with a role | PM adds a person | Person listed as member; sees Team tier on next view | unit; live CAP-03, J-03 |
| REQ-11 | CAP-03, CAP-04 | Rolling a member off records their handover and revokes Team access | PM rolls off a member | Member appears in team history with role and start/end dates; their next view is Basic tier | unit; live CAP-04, J-05 |
| REQ-12 | CAP-04 | A project cannot be closed without a completed closure handover | PM closes a project | Close succeeds only when outcome summary, final team and confirmed tech stack are present; status shows past with end date; project stays listed and searchable | unit; live CAP-04, J-04 |
| REQ-13 | CAP-04 | A PM cannot roll off their own project without naming a successor PM or custodian | PM hands over ownership | New owner shown on the record; outgoing PM moves to team history | unit; live CAP-04, J-06 |
| REQ-14 | CAP-04 | An admin can complete a closure or roll-off handover for a person who left without doing it | Owner or member has exited the company | Handover recorded as completed by admin on behalf of the person; record keeps an owner | unit; live J-06 |
| REQ-15 | CAP-05 | Users can search by free text and filter by domain, industry, tech stack, status and date range | User enters query/filters | Matching projects listed; filters combine with AND | unit; live CAP-05, J-02 |
| REQ-16 | CAP-05 | Search never matches on, or shows, content above the viewer's tier | Basic viewer searches a term that occurs only in Team/Commercial fields or a masked client name | Project not returned on that term; no hidden snippet shown | unit; live CAP-05, J-02 |
| REQ-17 | CAP-06 | Each active record has a review due date per the review cycle | Record created or confirmed current | Next due date shown to PM and admin (cycle length: OQ-01) | unit |
| REQ-18 | CAP-06 | A PM can confirm the record is current | PM confirms | Last-confirmed date updates; stale flag cleared | unit; live J-07 |
| REQ-19 | CAP-06 | Active records past their review due date are flagged stale to every viewer | Due date passes unconfirmed | Stale indicator with last-confirmed date on the record and in search results; record stays visible | unit; live CAP-06, J-07 |
| REQ-20 | CAP-06 | Admins can see the three kill-criterion measures | Admin opens the coverage view | Shows % closed projects with completed closure handover, % active projects with complete Basic tier, % active records stale, for a chosen period | unit; live CAP-06 |
| REQ-21 | CAP-07 | An admin can mark a project confidential with a generic client descriptor | Admin sets the flag | Saved only when a descriptor is provided | unit |
| REQ-22 | CAP-07 | Basic-tier viewers of a confidential project see the descriptor, never the client name | Basic viewer lists, views or searches a confidential project | Descriptor shown; real client name absent on every surface | unit; live CAP-07, J-02 |

## 7. Negative and failure paths

| REQ | Condition | Required behavior | Why it matters |
|-----|-----------|-------------------|----------------|
| REQ-05 / REQ-07 | Basic or Team viewer opens a project via a shared link | Only their tier's fields are delivered | Commercial leakage is the highest-impact failure |
| REQ-16 / REQ-22 | Search term matches only hidden fields or a masked client name | No result, no snippet | Search is the most likely leak route |
| REQ-11 | Member rolled off while browsing | Next view of that project is Basic tier | Revocation must take effect, not wait for session expiry |
| REQ-12 | PM tries to close without handover fields | Close rejected; missing handover fields identified | Closure is the moment knowledge leaves (lock 3) |
| REQ-13 / REQ-14 | PM exits the company without handing over | Admin assigns custodian and completes handover; record never ownerless | Otherwise the record dies with the PM — the exact failure this INIT exists to prevent |
| REQ-19 | PM never confirms a long-running record | Record stays visible, flagged stale | Hiding stale records would hide the problem |
| REQ-21 | Confidential flag without a descriptor | Save rejected | Prevents a blank or accidentally real client label |
| REQ-02 / REQ-04 | Back-fill missing an unknowable value (e.g. exact start date) | OQ-07 default: approximate/unknown allowed for dates only | Back-fill would otherwise stall |

## 8. Contract seeds (semantic)

None — no cross-repo boundary. The service catalog lists only `projcat-meta`. Employee identity and exit status come from the organization's SSO/directory (assumption 1), an external dependency rather than a programme seam. Re-check when app repos are added.

## 9. NFR applicability

| Area | Requirement or N/A rationale |
|------|------------------------------|
| Security | Tier enforcement on every read and search surface (REQ-05–08, 16, 22); current-employees-only access (REQ-09). Changes to Commercial fields, confidential flags, leadership role grants and admin-completed handovers are audit-logged (who, when, what). |
| Reliability | Internal business-hours tool; standard internal-app availability. Specific target: OQ-08 (non-blocking). |
| Performance / capacity | Search results in about 2 s for up to 10,000 projects at organization headcount. Proposal; engineering may challenge. |
| Observability | Kill-criterion measures (REQ-20) are product metrics. Denied attempts to reach Team/Commercial tiers are logged for review. |
| Privacy / data handling | Team tier and team history hold employee names and roles (internal personal data). Commercial fields are confidential business data. Client names are NDA-bound (CAP-07). Former members stay in team history; retention: OQ-09. |
| Migration / compatibility | Greenfield. Back-fill is manual admin entry; bulk import from spreadsheets: OQ-05. |
| Rollback / recovery | Last-edited-by and time kept; PM/admin can correct an accidental edit. Full version history: OQ-10. Handover records cannot be deleted by the PM once submitted (they are the captured knowledge). |
| Operations / support | Ops/PMO owns the register, administers the leadership role and chases overdue handovers. |

## 10. Assumptions

| ID | Assumption | Status | Dependent REQs | Default if false |
|----|------------|--------|----------------|------------------|
| 1 | One SSO/directory identifies employees and reflects exits | unverified | REQ-05, REQ-09, REQ-14 | Admin-maintained user list; exits become a manual admin step |
| 2 | PMs accept a short mandatory handover at closure and roll-off | unverified (kill criterion a tests it) | REQ-11–13 | Admin completes on their behalf (REQ-14); handover field set reduced |
| 3 | Ops/PMO can back-fill recent past projects before or shortly after launch | unverified | REQ-04 | Launch with active projects; back-fill tracked separately from the kill criterion |
| 4 | Three fixed tiers fit the brief's personas (intern / joiner / PM) | accepted in grill | REQ-05–08 | Revisit in follow-up; per-field matrix stays a non-goal |
| 5 | PMs (not a resourcing system) are a reliable source of membership | unverified | REQ-10, REQ-11 | Pursue resourcing sync (OQ-05) |

## 11. Open questions

| ID | Question | Owner | Blocking | Required-by | Default if deferred |
|----|----------|-------|----------|-------------|---------------------|
| OQ-01 | Final kill thresholds and review cycle length | PM | no | spec-draft | 75% / 60% / 40% at 90 days; 90-day review cycle |
| OQ-02 | Does Legal accept listing confidential projects with a generic descriptor? | PM / Legal | yes | spec-draft | Accepted as locked (lock 7); if refused, confidential projects are visible only to members and leadership |
| OQ-03 | Can members (not only the PM) edit Team-tier fields? | PM | no | spec-draft | No — PM and admin only in v1 |
| OQ-04 | Which roles hold "leadership" for Commercial access? | PM | yes | spec-draft | Delivery heads and finance, granted by admin |
| OQ-05 | Bulk import for back-fill, and sync of membership from a resourcing system? | PM / PE | no | feasibility | Neither in v1 |
| OQ-06 | Exact Commercial-tier field list | PM / finance | no | spec-draft | Contract type, contract value band (not exact value), billing model, commercial contact |
| OQ-07 | May back-filled records carry approximate or unknown dates? | PM | no | spec-draft | Yes, dates only |
| OQ-08 | Availability target | PE | no | tech-review | Standard internal-app target |
| OQ-09 | Retention of past projects and former members' names | PM / Legal | no | later | Keep indefinitely |
| OQ-10 | Is full version history of records needed? | PM | no | later | No; last-edited-by + time only |
| OQ-11 | Exact field set for closure and member roll-off handovers | PM | no | spec-draft | Closure: outcome summary, final team, confirmed tech stack, reusable-as-reference (yes / no / ask client). Member roll-off: role, dates, optional free-text notes |
| OQ-12 | Should admins be notified of overdue handovers (closed-date passed, exited owner)? | PM | no | spec-draft | Yes, visible in the coverage view (REQ-20); no outbound messages in v1 |

## 12. Journeys

| ID | Actor | Trigger | Main flow | Primary edge | Abandon | Caps exercised |
|----|-------|---------|-----------|--------------|---------|----------------|
| J-01 | Ops/PMO admin | Project won, or past project to back-fill | Create record → fill Basic fields → assign PM or custodian → listed | Original PM has left → custodian assigned (REQ-04) | Mandatory field missing → not saved | CAP-01 |
| J-02 | Employee / pre-sales | Wants to know what the company has done in a domain or tech | Search/filter → open project → sees own tier | Confidential project → descriptor instead of client | No match → empty result with active filters shown | CAP-02, CAP-05, CAP-07 |
| J-03 | Joiner + PM | Person joins a project | PM adds person with role → person opens project → Team tier | Member of two projects → Team on both, Basic elsewhere | PM never adds them → stays at Basic | CAP-02, CAP-03 |
| J-04 | PM | Project ends (not in brief) | PM fills closure handover → closes → project listed as past with outcome | Handover incomplete → close rejected | PM leaves before closing → J-06 | CAP-01, CAP-04 |
| J-05 | PM + rolling-off member | Member leaves the project (not in brief) | PM rolls off member → role and dates go to team history → member's next view is Basic | Member exits the company → access ends entirely (REQ-09) | — | CAP-02, CAP-03, CAP-04 |
| J-06 | Outgoing PM / admin | PM moves on or exits (not in brief) | Outgoing PM names successor → successor owns record | PM exited without handover → admin assigns custodian and completes handover (REQ-14) | — | CAP-04 |
| J-07 | PM | Review due date reached on a long-running project (not in brief) | PM reviews → updates → confirms current | PM ignores → record flagged stale to everyone | — | CAP-06 |

Paths not in the brief: J-04 (closure handover), J-05 (roll-off and revocation), J-06 (owner exit), J-07 (freshness review), and confidential masking in J-02.

## 13. Domain terms

| Term | Meaning in this INIT | Collision with existing product? |
|------|----------------------|----------------------------------|
| Register / catalogue | The full set of project records, current and past | Programme name "Project Catalogue" — same meaning |
| Project record | One entry for one client engagement | none known |
| Tier | Level of detail a viewer is entitled to for a specific project: Basic, Team, Commercial | none |
| Member | Person currently assigned to a project with a role and start date | none |
| Team history | Past members with role and dates, kept after roll-off | none |
| Handover | Required knowledge capture when a project closes or a person rolls off | none |
| Closure handover | Outcome summary, final team, confirmed tech stack (OQ-11) required to close | none |
| Custodian | Owner of a record when no PM is available | none |
| Leadership | Role granted by admin that unlocks Commercial tier on all projects (OQ-04) | none |
| Confidential project | Project whose client may not be named at Basic tier | none |
| Descriptor | Generic client label shown instead of a confidential client's name | none |
| Stale | Active record past its review due date | none |

## Stress test (T3, inline)

| # | Load-bearing claim | Fails if | Cheapest test | Outcome |
|---|--------------------|----------|---------------|---------|
| 1 | Mandatory handover captures knowledge PMs would otherwise lose | PMs fill handovers with junk to get past the gate | Review 10 closure handovers from a pilot for usefulness | Survives with REQ-12; OQ-11 keeps the field set small to reduce junk |
| 2 | PMs will close projects in the app at all | Projects silently end without a close action | Compare app status with delivery heads' list of ended projects monthly | Partly survives: admin coverage view (REQ-20) plus admin-completed handover (REQ-14) |
| 3 | PM-managed membership is accurate enough to gate Team tier | Joiners can't see their project; leavers keep access | Pilot with 3 projects; count mismatches against actual staffing | Survives as assumption 5; resourcing sync parked as OQ-05 |
| 4 | Anonymised listing of confidential clients is acceptable | Legal treats even existence as disclosure | One question to Legal | Open — OQ-02 (blocking) with a stated fallback |
| 5 | Three fixed tiers fit the brief's personas | A persona needs a field split the tiers can't express | Map intern / joiner / PM examples onto tiers (done: they fit) | Survives → assumption 4 |
