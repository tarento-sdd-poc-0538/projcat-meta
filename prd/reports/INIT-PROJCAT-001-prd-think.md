# INIT-PROJCAT-001: Project Catalogue — tiered org-wide project register (prd-think candidate)

| Field | Value |
|-------|-------|
| Initiative | INIT-PROJCAT-001 |
| Status | candidate |
| Brief | conversation (`/prd-think` arguments, 2026-12-16) |
| Existing PRD | none — `prd/INIT-PROJCAT-001.md` not created or modified |
| Candidate path | `prd/reports/INIT-PROJCAT-001-prd-think.md` |
| Score | `/prd-quality` — not written by this skill |
| Context consulted | `config/programme.yaml`, `config/service-catalog-tarento-sdd-poc-0538.yaml` (meta only; no app repo yet). Skipped (absent): `planning/`, sibling PRDs, ADRs, outline file |
| Companions | `/grilling`, `/domain-modeling`, `/opportunity-solution-tree`, `/strategy-red-team` not installed — inline protocol used |

## 1. Job and outcome

- **Job:** Any employee of the services company can answer "what projects have we done / are we doing, and what may *I* know about each?" from one place — with each project's record owned and kept current by the people accountable for it, and sensitive detail (team, architecture, commercials) shown only to those entitled to it *for that project*.
- **Why now:** Project knowledge is scattered across spreadsheets, wikis, CRM/finance tools and individual PMs' and delivery heads' heads. No one can list every project; knowledge leaves with people.
- **If we do nothing:** Pre-sales keeps asking around for references by domain/industry and misses relevant past work; new joiners depend on whoever is available to explain a project; commercial detail is either over-shared in ad-hoc lists or unavailable.
- **Kill assumption:** Fails if, 90 days after launch, fewer than 80% of active projects have a complete Basic tier, **or** more than 25% of active project records are past their PM review due date. (Thresholds are proposals — see OQ-01.)

Downstream jobs (built on the register, judged as such): pre-sales case-study discovery (in v1 via search/filter); HR/Ops joiner checklists and induction (non-goal for v1).

## 2. Locked decisions

Confirmed in this grill (2026-12-16):

1. The primary job is **one trusted register of all current and past projects, with role-tiered detail**. Pre-sales discovery and onboarding are judged as things built on top of it.
2. The catalogue is the **first place every project is listed**. It links out to deeper systems (wiki, CRM, repos) and does not replace them. It is not a document/wiki tool.
3. **The project's PM owns the record's accuracy** and confirms it is current on a recurring review schedule. An **Ops/PMO admin creates records and back-fills past projects**. Unreviewed records are shown as stale, not hidden.
4. **Visibility is decided per project:** every employee sees the **Basic** tier of every project. **Membership** of a project unlocks its **Team** tier. The project's PM and named **leadership** roles see its **Commercial** tier.
5. **Confidential (NDA) projects stay listed.** At Basic tier the client name is replaced with an admin-set generic descriptor. Domain, industry and tech stack stay visible.
6. **v1 includes search and filters** (domain, industry, tech stack, status, dates) and **team-membership management**. **Joiner checklists and induction tracking are out of v1.**
7. The kill criterion is coverage + freshness (§1). No tier leakage is a hard requirement, not a metric.

## 3. In scope / non-goals

### In scope

- Project record with three visibility tiers (Basic / Team / Commercial).
- Record lifecycle: create, edit, close (move to past), review/confirm-current, stale flag.
- Back-fill of past projects by Ops/PMO.
- Team membership per project (join, role, roll-off), which drives Team-tier access.
- Confidential-client masking at Basic tier.
- Search and filters across the register, respecting the viewer's tier.
- Links out to external sources (wiki, repo, CRM record) as plain references.

### Non-goals (load-bearing)

- **Joiner checklists, induction tasks, completion tracking** — candidate follow-up initiative. Reason: workflow, not register; competes with data coverage (lock 1, 6).
- **Hosting documents / wiki pages** — the catalogue links out (lock 2).
- **Syncing from CRM / finance / HR systems** in v1 — manual entry + back-fill only (see OQ-05).
- **Per-field configurable permission matrix** — tiers are fixed in v1 (lock 4).
- **Publishing case studies externally** — v1 records whether a project is *usable as a reference* (OQ-04) but produces no external collateral.
- **Time tracking, resource allocation, billing** — not a PSA tool.

## 4. Actors

| Actor | Can actually | Cannot / OQ |
|-------|--------------|-------------|
| Employee (any, incl. intern) | Browse/search all projects at Basic tier | See Team or Commercial tier of projects they are not entitled to |
| Project member | See Team tier of projects where they are an active member | See Commercial tier (unless also PM/leadership); edit record (OQ-03) |
| Project PM | Edit their project's record at all tiers; manage its team membership; confirm record current; close project | Edit other projects' records |
| Leadership (delivery head, finance, named roles) | See Commercial tier of all projects | Who exactly is "leadership" — OQ-02 |
| Ops/PMO admin | Create records, assign PM, back-fill past projects, set confidential flag and generic descriptor, reassign ownership | See Commercial tier? — OQ-02 (default: no) |
| Pre-sales | Search/filter at their own tier (Basic, or more if leadership/member) | Get unmasked client names for confidential projects beyond their tier |
| HR/Ops (onboarding) | Use Basic/Team views as any employee/admin | Checklists/induction — non-goal v1 |

## 5. Capabilities

| ID | Capability | Journeys covered | Notes |
|----|------------|------------------|-------|
| CAP-01 | Maintain a project record (create, edit, close, back-fill) | J-01, J-05 | Ops/PMO creates; PM maintains |
| CAP-02 | Tiered visibility per project (Basic / Team / Commercial) | J-02, J-03, J-04, J-06 | Enforced on every surface, including search |
| CAP-03 | Team membership management per project | J-03, J-06 | Membership drives Team tier |
| CAP-04 | Search and filter the register | J-02, J-04 | Results respect viewer's tier |
| CAP-05 | Record freshness (review cycle, stale flag) | J-05 | Basis of the kill criterion |
| CAP-06 | Confidential-client masking | J-04 | Basic tier only |

## 6. Requirements

| ID | CAP | Requirement (WHAT) | Condition / event | Observable result | Evidence |
|----|-----|--------------------|-------------------|-------------------|----------|
| REQ-01 | CAP-01 | An Ops/PMO admin can create a project record with the Basic-tier fields and an assigned PM | Admin submits a new record with all mandatory Basic fields (name, client or descriptor, domain, industry, tech stack, start date, status, PM) | Record appears in the register for all employees at Basic tier | unit; live CAP-01, J-01 |
| REQ-02 | CAP-01 | A record cannot be saved without the mandatory Basic fields | Admin or PM saves with a mandatory field missing | Save rejected; the missing fields are identified to the user | unit |
| REQ-03 | CAP-01 | The assigned PM can edit their project's Basic, Team and Commercial fields | PM edits own project | Change visible to entitled viewers; last-edited-by and timestamp recorded on the record | unit; live CAP-01 |
| REQ-04 | CAP-01 | A PM or admin can close a project, moving it to "past" | Close action with an end date | Project status shows past with end date; it stays listed and searchable | unit; live J-05 |
| REQ-05 | CAP-01 | An admin can back-fill a past project, with a PM or a named custodian if the PM has left | Admin creates a record with status past | Record listed as past; custodian shown as owner | unit; live J-01 |
| REQ-06 | CAP-02 | Every authenticated employee sees the Basic tier of every project | Any employee views any project | Basic fields shown; Team and Commercial fields absent (not merely visually hidden) | unit; live CAP-02, J-02 |
| REQ-07 | CAP-02 | An active member of a project sees its Team tier | Member views their project | Architecture summary, team list, roles and responsibilities, and external links shown | unit; live CAP-02, J-03 |
| REQ-08 | CAP-02 | The project's PM and leadership roles see its Commercial tier | PM or leadership views the project | Commercial fields shown (contract type, value band, billing model, commercial contacts — final field list: OQ-06) | unit; live CAP-02 |
| REQ-09 | CAP-02 | Tier entitlement is evaluated per project, at the time of each view | User is a member of project A but not B | User sees A at Team tier and B at Basic tier | unit; live CAP-02, J-03 |
| REQ-10 | CAP-03 | A PM can add a person to their project's team with a role, and roll them off | PM adds or rolls off a member | Membership list updates; the added person sees the Team tier immediately; a rolled-off person no longer does | unit; live CAP-03, J-03, J-06 |
| REQ-11 | CAP-03 | Past membership is kept as history | Member rolled off | Person appears in the team history (with dates) to Team-tier viewers; current access revoked | unit |
| REQ-12 | CAP-04 | Users can search the register by free text and filter by domain, industry, tech stack, status and date range | User enters query/filters | Matching projects listed; filters combine (AND) | unit; live CAP-04, J-02 |
| REQ-13 | CAP-04 | Search never matches or reveals content above the viewer's tier | Basic viewer searches a term that occurs only in Team/Commercial fields or in a masked client name | Project is not returned on that term; no snippet of hidden content shown | unit; live CAP-04, J-04 |
| REQ-14 | CAP-05 | Each active record has a review due date set by the review cycle (cycle length: OQ-01) | Record created, or PM confirms current | Next review due date shown to PM and admin | unit |
| REQ-15 | CAP-05 | A PM can confirm their record is current | PM confirms | Last-confirmed date updates; stale flag cleared | unit; live J-05 |
| REQ-16 | CAP-05 | Active records past their review due date are flagged stale to every viewer | Due date passes without confirmation | Stale indicator with last-confirmed date shown on the record and in search results | unit; live CAP-05, J-05 |
| REQ-17 | CAP-05 | Admins can see coverage and freshness for the register | Admin opens the coverage view | Shows % of active projects with complete Basic tier and % of active records stale — the two kill-criterion measures | unit; live CAP-05 |
| REQ-18 | CAP-06 | An admin can mark a project confidential and set a generic client descriptor | Admin sets flag + descriptor | Saved; a descriptor is mandatory when the flag is on | unit |
| REQ-19 | CAP-06 | For confidential projects, Basic-tier viewers see the descriptor instead of the client name | Basic viewer views or lists a confidential project | Descriptor shown; real client name absent everywhere on that surface | unit; live CAP-06, J-04 |
| REQ-20 | CAP-02 | Only employees of the organization can access the catalogue; access ends when employment ends | Unauthenticated or offboarded person attempts access | Access denied; no project data shown | unit; live CAP-02 |

## 7. Negative and failure paths

| REQ | Condition | Required behavior | Why it matters |
|-----|-----------|-------------------|----------------|
| REQ-06 / REQ-08 | Basic or Team viewer requests a project directly (e.g. shared link) | Only the fields their tier allows are returned | Commercial leakage is the highest-impact failure |
| REQ-13 | Search term matches only hidden fields | No result and no snippet | Search is the most common leak route |
| REQ-10 | Member rolled off mid-session | Next view of that project is at Basic tier | Revocation has to take effect, not wait for the session to expire |
| REQ-05 | PM of a project has left the company | Admin assigns a custodian; the record is not orphaned | Back-filled and old projects otherwise have no owner |
| REQ-16 | PM never confirms | Record stays visible, flagged stale | Hiding stale data would make the register look incomplete and hide the problem |
| REQ-18 | Confidential flag set without a descriptor | Save rejected | Prevents a blank or accidentally real client label |
| REQ-02 | Back-fill missing a field nobody knows (e.g. exact start date) | OQ-07 — default: allow an "approximate/unknown" value for dates only | Back-fill would otherwise stall on unknowable data |

## 8. Contract seeds (semantic)

None — no cross-repo boundary. The service catalog has only `projcat-meta`. Identity and employee data come from the organization's existing directory/SSO (assumption 1), which is an external dependency, not a cross-repo seam inside this programme. Re-check when app repos are added to the catalog.

## 9. NFR applicability

| Area | Requirement or N/A rationale |
|------|------------------------------|
| Security | Tier enforcement server-side on every read and search surface (REQ-06–09, 13, 19); employee-only access (REQ-20). Changes to Commercial fields and to confidential flags are audit-logged (who/when/what). |
| Reliability | Internal business-hours tool; no stricter target than the organization's standard internal-app availability. Specific SLO: OQ-08 (non-blocking). |
| Performance / capacity | Search results within ~2 s for a register of ≤10,000 projects and the organization's headcount. (Proposal; engineering may challenge.) |
| Observability | Coverage and freshness measures (REQ-17) are product metrics. Denied-access attempts on Team/Commercial tiers are logged for review. |
| Privacy / data handling | Team tier holds employee names and roles (personal data, internal only). Commercial fields are confidential business data. Client names are subject to NDAs (CAP-06). Retention: past projects are kept indefinitely unless OQ-09 decides otherwise. |
| Migration / compatibility | Greenfield. Back-fill is manual entry by admins (REQ-05); bulk import is OQ-05. |
| Rollback / recovery | Record edits are recoverable: last-edited-by is kept, and an accidental edit can be reverted by PM/admin. Full version history: OQ-10. |
| Operations / support | Ops/PMO is the business owner of the register. Role assignment for leadership is administered by Ops/PMO (OQ-02). |

## 10. Assumptions

| # | Assumption | Status | Dependent REQs | Default if false |
|----|------------|--------|----------------|------------------|
| 1 | The organization has a single employee directory / SSO that identifies employees and reflects offboarding | unverified | REQ-06, REQ-20 | Admin-maintained user list; offboarding becomes a manual admin step |
| 2 | PMs will spend a few minutes per review cycle confirming their record | unverified (kill criterion tests it) | REQ-14–16 | Ops/PMO confirms on PMs' behalf; review cycle lengthened |
| 3 | Ops/PMO can back-fill the most recent ~2 years of past projects before launch | unverified | REQ-05, kill criterion | Launch with active projects only; back-fill tracked via REQ-17 |
| 4 | A three-tier model covers what intern / joiner / PM need (the brief's personas) | accepted from grill | REQ-06–09 | Tiers revisited in a follow-up; per-field matrix stays a non-goal for v1 |

## 11. Open questions

| ID | Question | Owner | Blocking | Required-by | Default if deferred |
|----|----------|-------|----------|-------------|---------------------|
| OQ-01 | Final kill thresholds and the review cycle length | PM | no | spec-draft | 80% coverage / 25% stale at 90 days; 90-day review cycle |
| OQ-02 | Which roles count as "leadership" for the Commercial tier, and do Ops/PMO admins see commercials? | PM | yes | spec-draft | Leadership = delivery heads + finance, assigned by admin; admins do **not** see Commercial |
| OQ-03 | Can project members (not just the PM) edit Team-tier fields? | PM | no | spec-draft | No — PM and admin only in v1 |
| OQ-04 | Do we record "may be used as a public reference/case study" per project? | PM / pre-sales | no | spec-draft | Yes: a Basic-tier field with values yes / no / ask-client, editable by PM |
| OQ-05 | Bulk import from existing spreadsheets for back-fill? | PM / PE | no | feasibility | No in v1; manual back-fill |
| OQ-06 | Exact Commercial-tier field list | PM / finance | no | spec-draft | Contract type, contract value band (not exact value), billing model, commercial contact |
| OQ-07 | Can back-filled records have approximate or unknown dates? | PM | no | spec-draft | Yes, for dates only; other mandatory fields stay mandatory |
| OQ-08 | Availability target | PE | no | tech-review | Standard internal-app target |
| OQ-09 | Retention / deletion policy for past projects and former members' names | PM / Legal | no | later | Keep indefinitely; no deletion in v1 |
| OQ-10 | Is full version history of records needed? | PM | no | later | No; last-edited-by + timestamp only |

## 12. Journeys

| ID | Actor | Trigger | Main flow | Primary edge | Abandon | Caps exercised |
|----|-------|---------|-----------|--------------|---------|----------------|
| J-01 | Ops/PMO admin | New project won, or a past project to back-fill | Create record → fill Basic fields → assign PM (or custodian) → record listed | PM has left → custodian assigned (REQ-05) | Missing mandatory field → save rejected, draft not listed | CAP-01 |
| J-02 | Employee (e.g. intern) | Wants to know what the company has worked on | Open register → search/filter by tech or domain → open project → sees Basic tier | Project is confidential → sees descriptor, not the client | No matches → empty result with filters shown | CAP-02, CAP-04 |
| J-03 | New project joiner + PM | Person joins a project | PM adds person with role → person opens project → sees Team tier (architecture, team, roles) | Person is on two projects → Team tier on both, Basic on the rest | PM never adds them → stays at Basic (visible gap; HR follow-up is out of scope) | CAP-02, CAP-03 |
| J-04 | Pre-sales | Needs a reference for a domain/industry pitch | Filter by industry + domain + status past → shortlist → open projects at own tier → contact PM via record | Confidential project → listed with descriptor; client name not revealed | No relevant project → no result (evidence of a gap, not a failure) | CAP-02, CAP-04, CAP-06 |
| J-05 | PM | Review due date reached, or project ends | PM opens record → updates fields → confirms current → or closes project with end date | PM ignores review → record flagged stale to everyone | — | CAP-01, CAP-05 |
| J-06 | PM + rolled-off member | Member leaves the project (not in brief) | PM rolls member off → member's next view is Basic tier → member is kept in team history | Member leaves the company → access ends entirely (REQ-20) | — | CAP-02, CAP-03 |

Paths not in the brief: J-05 (freshness, PM review), J-06 (roll-off and revocation), confidential masking in J-02/J-04, and the custodian edge in J-01.

## 13. Domain terms

| Term | Meaning in this INIT | Collision with existing product? |
|------|----------------------|----------------------------------|
| Project record | One entry in the register, for one client engagement | none known |
| Register / catalogue | The full set of project records, current and past | Programme name "Project Catalogue" — same meaning |
| Tier | The level of detail a viewer is entitled to for a specific project: Basic, Team, Commercial | none |
| Basic tier | Fields every employee sees | none |
| Team tier | Fields active project members see (architecture summary, team, roles, links) | none |
| Commercial tier | Fields PM + leadership see (OQ-06) | none |
| Member | Person currently assigned to a project's team, with a role and a start date | none |
| Custodian | Owner of a record when the original PM is unavailable | none |
| Confidential project | Project whose client may not be named at Basic tier | none |
| Descriptor | Generic client label shown instead of a confidential client's name | none |
| Stale | Active record past its review due date | none |

## Stress test (T3, inline)

| # | Load-bearing claim | Fails if | Cheapest test | Outcome |
|---|--------------------|----------|---------------|---------|
| 1 | PMs will keep records current | Stale > 25% at 90 days | Pilot with 5 PMs for one review cycle | Kept as kill criterion; REQ-16/17 make it visible |
| 2 | Three fixed tiers are enough | Brief's personas need a field split the tiers can't express | Map intern/joiner/PM examples onto tiers (done: they fit) | Survives → assumption 4; per-field matrix stays a non-goal |
| 3 | Search is enough for pre-sales in v1 | Pre-sales needs case-study narrative content | Ask 2 pre-sales users for their last 3 reference requests | Partly survives → OQ-04; narrative content is a non-goal |
| 4 | Listing confidential projects with masking is legally acceptable | Legal says even anonymised existence is disclosure | One question to Legal | Survives per lock 5; OQ-09 covers retention |
| 5 | Directory/SSO exists | No single directory | Ask IT | → assumption 1 with a default |
