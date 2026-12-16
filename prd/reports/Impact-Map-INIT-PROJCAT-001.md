---
schema_version: 1
initiative: INIT-PROJCAT-001
map_revision: 3
source_prd: prd/INIT-PROJCAT-001.md
source_prd_digest: sha256:dbb5484d75a655e5a847e987bd357858366fcecf90bcebfb4982546874e0c789
previous_revision: 2
previous_artifact_commit: 5352cedf0f7e14b08e650ce7fddcf3497b103fec
change_reason: >-
  PRD updated by CHG-49 (OQ-02 resolved: Legal accepts descriptor listing) and
  CHG-50 (OQ-04 resolved: leadership = delivery heads and finance), validated
  in report_revision 7; PRD digest changed. IM-02 resolved: projcat-api and
  projcat-web created and bootstrapped on develop. Harness pin for
  python-backend corrected to python-services-rules@v0.5.12.
material_change: false
generated_at: 2026-12-16T08:07:41Z
---

# Impact map — INIT-PROJCAT-001 — revision 3

> This file is generated locally before PR creation and becomes the scope source
> of truth when committed. Effective approval is derived from a tech-lead
> GitHub APPROVED review on the exact current meta PR head SHA; dynamic PR state
> is not stored in this artifact's frontmatter.

**Headline:** two planned repos deliver the whole PRD. `projcat-api` owns the
data and **all** tier enforcement. `projcat-web` renders only what the API
delivers. They meet at one new contract, CTR-01. Build order: api → web.
Revision 3 changes no repo scope: both scope digests are unchanged. It records
the new PRD digest and closes IM-02, OQ-02 and OQ-04. **No blocking question is
open.** Verdict: **PR READY**, and Gate 1 is ready for PE review.

## 1. Source and revision

| Field | Value |
|-------|-------|
| PRD | `prd/INIT-PROJCAT-001.md` (CHG-49, CHG-50 applied 2026-12-16; committed with this map) |
| PRD digest | `sha256:dbb5484d75a655e5a847e987bd357858366fcecf90bcebfb4982546874e0c789` |
| Map revision | `3` |
| Previous revision | `2` (PR READY; Gate 1 open items IM-02, OQ-02, OQ-04) |
| Previous artifact commit | `5352ced` |
| Change reason | PRD digest changed (CHG-49 resolves OQ-02, CHG-50 resolves OQ-04); IM-02 resolved (repos created and bootstrapped) |
| Material change | no: affected repos, both scope digests, CTR-01 and build order are unchanged. The PRD edits close open questions to their stated defaults and leave every REQ condition and result unchanged. Approval is still required on the new head, because the PRD digest changed. |
| Service catalog | `config/service-catalog-tarento-sdd-poc-0538.yaml`, resolved through the unique `governance-tarento-sdd-poc-0538.yaml` org suffix. Exactly one match. Lists `projcat-api` and `projcat-web` (committed in `5352ced`). |
| Validation gate | `prd/reports/Validation-Report-INIT-PROJCAT-001.md` report_revision 7, outcome `pass`, 0 findings, no blocking OQ open |

### T1 — PRD capability areas

| Area | PRD refs | Nature |
|------|----------|--------|
| Project record storage and lifecycle (create, edit, back-fill, planned end date with history, close; concurrent-edit protection) | CAP-01; REQ-01–05, REQ-24, REQ-31; §7 concurrent edit | Data store, write API, UI |
| Per-project cumulative tier authorization on every read and search surface | CAP-02; REQ-06–09, REQ-29, REQ-32, REQ-33, REQ-35 | AuthZ, field-level filtering |
| Team membership, team history, final team | CAP-03; REQ-10, REQ-11 | Data, UI |
| Closure and roll-off handover; ownership handover, reassignment, custodians | CAP-04; REQ-12–14, REQ-30, REQ-34 | Workflow, UI |
| Tier-respecting search and filters (p95 ≤ 2 s at 10k projects / 100 users) | CAP-05; REQ-15, REQ-16; §9 Performance | Search |
| Review cycle, stale and overdue flags, coverage view, kill measures | CAP-06; REQ-17–21, REQ-34 | Computation, admin reporting |
| Confidential-client masking (OQ-02 resolved: Legal accepts) | CAP-07; REQ-22, REQ-23 | Field masking incl. search |
| Maintained value lists and value requests | CAP-08; REQ-25–28 | Reference data, admin UI |
| Identity, exit status and admin group from org SSO/directory | Assumption 1; REQ-08, REQ-33 | External integration |
| Audit log and denied-access logging | §9 Security, Observability | Cross-cutting |

### T2 — Catalog match

| Capability | projcat-api (`owns`) | projcat-web (`owns`) | projcat-meta |
|------------|----------------------|----------------------|--------------|
| CAP-01 | Project records and lifecycle | Record create/edit, back-fill and planned-end-date screens | — |
| CAP-02 | Per-project tier authorization and field filtering on every response; leadership role and Commercial-access approvals; SSO/directory identity and admin group | SSO sign-in and session; leadership approval screen | — |
| CAP-03 | Team membership, team history, final team | Membership and roll-off flows | — |
| CAP-04 | Handovers; ownership handover, reassignment, custodians | Closure-handover and ownership-handover flows | — |
| CAP-05 | Tier-respecting search and filters | Search and filter screens, record view | — |
| CAP-06 | Review cycle, stale/overdue flags, coverage view and kill measures | Coverage view screen; in-app stale and overdue indicators | — |
| CAP-07 | Confidential-client masking (inside search and every response) | Renders the descriptor delivered by the API | — |
| CAP-08 | Value lists and value requests | Value-list admin and request-status screens | — |

Matching is by ownership meaning, not keywords. The deciding boundary is that
**tier enforcement and masking live only in projcat-api** (PRD §7: Commercial
leakage is the highest-impact failure, and search is the most likely leak route).
projcat-web never receives a field above the viewer's tier, so it cannot leak one.

## 2. Affected repositories

| Service | Repo | Team | Scope summary | Scope digest | Spec to create | Confidence |
|---------|------|------|---------------|--------------|----------------|------------|
| projcat-api | tarento-sdd-poc-0538/projcat-api | @tarento-sdd-poc-0538/pe-team | System of record and API; server-side per-project tier enforcement on every read and search response; membership, handovers, ownership and custodians; leadership role and Commercial approvals; tier-respecting search with confidential masking; stale, overdue and coverage measures; value lists; audit log; SSO/directory identity. Provider of CTR-01. | `sha256:d358ec27359660bd8ede2caee7d50b767a22367fb74b42b0daaa21f20b760fa2` | `{product_spec_dir}/INIT-PROJCAT-001.md` in projcat-api (repo live; bootstrapped `f4ea172`) | High |
| projcat-web | tarento-sdd-poc-0538/projcat-web | @tarento-sdd-poc-0538/pe-team | Web UI with SSO sign-in that renders only what projcat-api delivers; search and record views; record, membership, closure, roll-off and ownership flows; admin and leadership screens; in-app indicators. Consumer of CTR-01. | `sha256:d0924810de42c844419c850ac0235d09e5eeb2827a851c0155b036b12ed3dba1` | `{product_spec_dir}/INIT-PROJCAT-001.md` in projcat-web (repo live; bootstrapped `80eff4a`) | High |

### H2 canonical payloads (UTF-8, LF, one final newline)

Contract identifiers are written `CTR-{nn}:{provider}->{consumer}`.

```text
repo=tarento-sdd-poc-0538/projcat-api
status=affected
capabilities=CAP-01,CAP-02,CAP-03,CAP-04,CAP-05,CAP-06,CAP-07,CAP-08
contracts=CTR-01:projcat-api->projcat-web
depends_on=
scope=System of record and API for project records with server-side per-project tier enforcement on every read and search response; membership, handovers, ownership and custodians; leadership role and Commercial-access approvals; tier-respecting search with confidential masking; stale, overdue and coverage measures; value lists and requests; audit log; SSO/directory identity and exit status
```

```text
repo=tarento-sdd-poc-0538/projcat-web
status=affected
capabilities=CAP-01,CAP-02,CAP-03,CAP-04,CAP-05,CAP-06,CAP-07,CAP-08
contracts=CTR-01:projcat-api->projcat-web
depends_on=projcat-api
scope=Web UI with SSO sign-in rendering only the fields projcat-api delivers for the viewer tier; search and record views; record, membership, closure, roll-off and ownership flows; admin screens for value lists, requests, leadership role, custodians and coverage view; leadership approval screen; in-app stale, overdue and request-status indicators
```

## 3. Deferred repositories

None. Both repos deliver v1 scope.

| Service | Repo | Reason | Revisit condition |
|---------|------|--------|-------------------|
| — | — | — | — |

## 4. Transitively affected repositories

| Service | Repo | Depends on | Potential impact | Disposition |
|---------|------|------------|------------------|-------------|
| projcat-web | tarento-sdd-poc-0538/projcat-web | projcat-api | Any change to CTR-01 (fields per tier, search semantics, approval flows) ripples to the UI | affected (already directly affected, §2) |

No other `depends_on` edges exist in the catalog.

## 5. Not affected

| Service | Repo | Reason |
|---------|------|--------|
| projcat-meta | tarento-sdd-poc-0538/projcat-meta | Control plane (`stack: meta-pm`). It hosts the PRD, reports, this map and the catalog/governance config. None of CAP-01 to CAP-08 is implemented here. |

## 6. Cross-repository contracts

| Contract ID | Provider repo | Consumer repo | Capability | Owner | Status |
|-------------|---------------|---------------|------------|-------|--------|
| CTR-01 | projcat-api | projcat-web | Catalogue API: tier-filtered project reads and search (CAP-02, CAP-05, CAP-07; REQ-06, REQ-07, REQ-16, REQ-23); record, membership, handover and ownership writes (CAP-01, CAP-03, CAP-04); value lists and requests (CAP-08); coverage view and kill measures (CAP-06; REQ-21); leadership approvals (REQ-35); conflict signalling for concurrent edits (§7). Authenticated with the viewer's SSO identity. | @tarento-sdd-poc-0538/pe-team | new |

Semantic obligations engineering must carry into the spec (not a design):

- The API never returns a field above the viewer's tier for that project. That
  includes search hits, snippets and masked client names (REQ-06, REQ-16, REQ-23).
- Revocations take effect on the next request, not at session expiry (§7 REQ-11, REQ-32).
- Exited employees are denied on every call (REQ-08).

The organization SSO/directory remains an **external** dependency of both repos
(assumption 1), not a programme-repo contract.

## 7. Dependency and build order

```text
projcat-api → projcat-web
```

| Repo | Depends on | Reason |
|------|------------|--------|
| projcat-api | none | Catalog `depends_on: []`; provider of CTR-01 |
| projcat-web | projcat-api | Catalog `depends_on: [projcat-api]`; consumer of CTR-01 |

CTR-01 should be agreed in the projcat-api spec before projcat-web's spec
relies on it. Merge order follows the arrow.

## 8. Revision diff

Against revision 2 (`5352ced`).

| Repo | Prior status | Current status | Scope digest changed? | Change |
|------|--------------|----------------|-----------------------|--------|
| projcat-api | affected | affected | no (`d358ec27…0fa2`) | unchanged |
| projcat-web | affected | affected | no (`d0924810…dba1`) | unchanged |
| projcat-meta | not affected | not affected | n/a | unchanged |

Non-scope changes: the PRD digest changed (`81b4b141…01ec` → `dbb5484d…c789`); IM-02, OQ-02 and OQ-04 are resolved.

## 9. Downstream ripple ledger

| Repo | In-flight artifact | Required action | Reason | Owner | Blocking |
|------|--------------------|-----------------|--------|-------|----------|
| projcat-api | none (bootstrap only, `f4ea172` on develop) | continue | Scope digest unchanged in revision 3; spec opens after Gate 1 approval and the meta merge | @tarento-sdd-poc-0538/pe-team | no |
| projcat-web | none (bootstrap only, `80eff4a` on develop) | continue | Scope digest unchanged; spec opens after projcat-api's CTR-01 is agreed | @tarento-sdd-poc-0538/pe-team | no |
| projcat-meta | none | continue | Not affected | @tarento-sdd-poc-0538/pm-team | no |

## 10. Open questions

| ID | Lane | Question | Owner | Blocking | Required by | Default if deferred | Status |
|----|------|----------|-------|----------|-------------|---------------------|--------|
| IM-01 | PE / PM | Which repo(s) implement CAP-01 to CAP-08? | @tarento-sdd-poc-0538/pe-team | yes | prd-impact-map | none | **resolved**: API plus web front end, `projcat-api` (python-backend) and `projcat-web` (nextjs-frontend), registered `status: planned` (revision 2) |
| IM-02 | PE | Create `projcat-api` and `projcat-web` on GitHub so spec-draft has a repo to write into. | @tarento-sdd-poc-0538/pe-team | yes | spec-draft | none | **resolved**: both repos created (public, `main` + `develop`), harness (`prayog-skills@v0.5.5`, sdd-delivery/v2) and forge templates merged to develop via projcat-api#1 (`f4ea172`) and projcat-web#1 (`80eff4a`) with pe-team approval |

Product questions carried from the PRD (registry `OQ-*`; not re-minted as `IM-*`):

| PRD ID | Question | Owner | Blocking | Status |
|--------|----------|-------|----------|--------|
| OQ-02 | Does Legal accept listing confidential projects with a generic descriptor? | PM / Legal | no (resolved) | **Resolved 2026-12-16** (CHG-49): Legal accepts; CAP-07 scope unchanged. User-confirmed; POC, no Legal ticket. |
| OQ-04 | Which roles hold "leadership"? | PM | no (resolved) | **Resolved 2026-12-16** (CHG-50): delivery heads and finance, granted per person by an Ops/PMO admin (REQ-32); no repo-scope change. |

> **Gate 1:** any row with `Blocking: yes` and `Status: open` **closes**
> coding-readiness / Gate 1 until resolved or deferred with default
> (`prayog-skills/references/id-conventions.md`). Spec-draft D1b fails closed.
> Open now: **none**.

## 11. PR readiness handoff

| Item | Value |
|------|-------|
| Verdict | **PR READY**. No blocking item; Gate 1 is ready for PE review on the new head. |
| Collision detection | no-collision |
| Collision evidence | Remote branches: `chore/INIT-PROJCAT-001-prd` (this initiative, no PR), `chore/bootstrap-meta-config`, `develop`, `main`. GitHub PRs (all states): #1 bootstrap (MERGED, unrelated). No other `INIT-PROJCAT-*` ids or `Impact-Map-*` artifacts. |
| Human resolution | none |
| Resolution completed | n/a (no collision) |
| Existing PR | https://github.com/tarento-sdd-poc-0538/projcat-meta/pull/2 (Draft, `impact-map-pending`, no reviews yet). Update it, do not open a second PR. |
| Proposed branch | `chore/INIT-PROJCAT-001-prd` (PR head currently `5352ced`) |
| Proposed base | `develop` |
| Proposed title | `[INIT-PROJCAT-001] PRD — Project Catalogue register` |
| Files to commit | `prd/INIT-PROJCAT-001.md`, `prd/reports/Validation-Report-INIT-PROJCAT-001.md`, `prd/reports/Impact-Map-INIT-PROJCAT-001.md`, `config/harness-tarento-sdd-poc-0538.yaml` |
| Reviewer | @tarento-sdd-poc-0538/pe-team |
| Initial Gate 1 label | `impact-map-pending` |
| Additional invalidation label | none: no review was submitted on revision 2, so there is no approval to invalidate. Keep `impact-map-pending`. |
| Blocking items | none |

**No GitHub side effects have occurred for revision 3.** Commit and push to the
existing PR head, then update the PR #2 body with `/open-draft-pr`, only
after explicit authorization.

Labels must exist first: `launchpad apply-gates --meta --apply`.

### Proposed Draft PR body

```markdown
## Product change
INIT-PROJCAT-001 introduces the Project Catalogue: an org-wide register of
current and past projects with three cumulative visibility tiers (Basic / Team /
Commercial), enforced per project on every surface including search. Project
knowledge is captured at closure and roll-off through mandatory handovers, and
freshness and overdue-closure tracking feed the kill criterion.

## Impact-map summary
- Revision: 3
- PRD digest: `sha256:dbb5484d75a655e5a847e987bd357858366fcecf90bcebfb4982546874e0c789`
- Affected repos: projcat-api (`sha256:d358ec27…0fa2`), projcat-web (`sha256:d0924810…dba1`), both created and bootstrapped
- Contract: CTR-01 projcat-api → projcat-web (new)
- Build order: projcat-api → projcat-web
- Deferred repos: none
- Blocking questions: none (IM-02, OQ-02, OQ-04 resolved in revision 3)
- Artifact: `prd/reports/Impact-Map-INIT-PROJCAT-001.md`
- Also in this PR: catalog, governance and harness config registering the two repos; PRD CHG-49/50; validation report revision 7

## Gate 1 — engineering handoff readiness
- [x] Product/domain blocking questions are resolved in committed artifacts (IM-02, OQ-02, OQ-04)
- [ ] Impact-map scope and dependency order are complete
- [ ] PRD digest and map revision match this PR head
- [ ] PE/tech lead has reviewed the exact current head

Requested reviewer: @tarento-sdd-poc-0538/pe-team
Initial label: `impact-map-pending`
```

## 12. Approval request (after Draft PR creation)

Tech lead must review this artifact on the meta PR and submit GitHub
**Approve** on the exact PR head SHA using:

```text
Impact map approved
initiative: INIT-PROJCAT-001
map_revision: 3
meta_pr_head_sha: {SHA after this artifact is committed}
prd_digest: sha256:dbb5484d75a655e5a847e987bd357858366fcecf90bcebfb4982546874e0c789
artifact: prd/reports/Impact-Map-INIT-PROJCAT-001.md
```

The gate remains closed until the review, current PR head SHA, PRD digest, map
revision and artifact path all match. Resolving OQ-02 or OQ-04 through a PRD
edit changes the PRD digest, which makes any earlier approval stale and needs a
re-validated PRD and a new map revision.

PE updates labels as follows:

| Decision | Remove | Add |
|----------|--------|-----|
| Pending/new revision | `impact-map-lgtm`, `impact-map-blocked` | `impact-map-pending` |
| Request changes/hold | `impact-map-pending`, `impact-map-lgtm` | `impact-map-blocked` |
| Approve current head | `impact-map-pending`, `impact-map-blocked`, `impact-map-revised`, `impact-map-stale` | `impact-map-lgtm` |

---

```yaml
handoff:
  contract: sdd-delivery/v2
  stage: prd-impact-map
  outcome: pass
  artifact:
    path: prd/reports/Impact-Map-INIT-PROJCAT-001.md
    digest: sha256:dbb5484d75a655e5a847e987bd357858366fcecf90bcebfb4982546874e0c789
  blockers: []
  signals:
    map_revision: 3
    previous_revision: 2
    previous_artifact_commit: 5352cedf0f7e14b08e650ce7fddcf3497b103fec
    material_change: false
    source_prd_digest: sha256:dbb5484d75a655e5a847e987bd357858366fcecf90bcebfb4982546874e0c789
    service_catalog: config/service-catalog-tarento-sdd-poc-0538.yaml
    collision_detection: no-collision
    existing_pr: https://github.com/tarento-sdd-poc-0538/projcat-meta/pull/2
    affected_repos: [projcat-api, projcat-web]
    deferred_repos: []
    not_affected_repos: [projcat-meta]
    scope_digests:
      projcat-api: sha256:d358ec27359660bd8ede2caee7d50b767a22367fb74b42b0daaa21f20b760fa2
      projcat-web: sha256:d0924810de42c844419c850ac0235d09e5eeb2827a851c0155b036b12ed3dba1
    scope_digests_changed: false
    contracts: [CTR-01]
    build_order: [projcat-api, projcat-web]
    gate1_blocking_open: []
    resolved: [IM-01, IM-02, OQ-02, OQ-04]
    pr_ready: true
    verdict: PR READY
  next_candidates:
    - prd-pr-action
  human_checkpoint: false
  external_action: true
  forge:
    action: open_draft_pr
    recommended_skill: open-draft-pr
    draft: true
    apply_labels:
      - impact-map-pending
    title: "[INIT-PROJCAT-001] PRD — Project Catalogue register"
    body_path: prd/reports/Impact-Map-INIT-PROJCAT-001.md
    head: chore/INIT-PROJCAT-001-prd
    base: develop
    existing_pr: 2
    reviewers:
      - tarento-sdd-poc-0538/pe-team
    commit_paths:
      - prd/INIT-PROJCAT-001.md
      - prd/reports/Validation-Report-INIT-PROJCAT-001.md
      - prd/reports/Impact-Map-INIT-PROJCAT-001.md
      - config/harness-tarento-sdd-poc-0538.yaml
```
