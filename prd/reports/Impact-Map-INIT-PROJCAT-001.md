---
schema_version: 1
initiative: INIT-PROJCAT-001
map_revision: 2
source_prd: prd/INIT-PROJCAT-001.md
source_prd_digest: sha256:81b4b141365fef8b11548ca43408b4a678f7feab068eccbb632e9b23fb1e01ec
previous_revision: 1
previous_artifact_commit: null
change_reason: >-
  IM-01 resolved (API plus web front end). projcat-api and projcat-web were
  added to the service catalog and governance as status planned. Both are now
  affected, a CTR-01 contract is minted, and a build order is derived.
  Revision 1 was never committed, so previous_artifact_commit is null.
material_change: true
generated_at: 2026-12-16T06:37:14Z
---

# Impact map — INIT-PROJCAT-001 — revision 2

> This file is generated locally before PR creation and becomes the scope source
> of truth when committed. Effective approval is derived from a tech-lead
> GitHub APPROVED review on the exact current meta PR head SHA; dynamic PR state
> is not stored in this artifact's frontmatter.

**Headline:** two planned repos deliver the whole PRD. `projcat-api` owns the
data and **all** tier enforcement. `projcat-web` renders only what the API
delivers. They meet at one new contract, CTR-01. Build order: api → web.
Verdict: **PR READY** for a Draft PR. Gate 1 stays closed until OQ-02, OQ-04
and IM-02 are resolved (§10).

## 1. Source and revision

| Field | Value |
|-------|-------|
| PRD | `prd/INIT-PROJCAT-001.md` (committed at `8f76321`; unchanged since revision 1) |
| PRD digest | `sha256:81b4b141365fef8b11548ca43408b4a678f7feab068eccbb632e9b23fb1e01ec` |
| Map revision | `2` |
| Previous revision | `1` (PR BLOCKED on IM-01) |
| Previous artifact commit | none. Revision 1 was written locally and never committed. |
| Change reason | IM-01 resolved: API plus web front end, registered as `status: planned` |
| Material change | yes: affected repos added, contract minted, build order derived |
| Service catalog | `config/service-catalog-tarento-sdd-poc-0538.yaml`, resolved through the unique `governance-tarento-sdd-poc-0538.yaml` org suffix. Exactly one match. **Uncommitted edits** add `projcat-api` and `projcat-web` and must ride on the same meta PR head as this map. |
| Validation gate | `prd/reports/Validation-Report-INIT-PROJCAT-001.md` report_revision 6, outcome `pass`, 0 findings |

### T1 — PRD capability areas

| Area | PRD refs | Nature |
|------|----------|--------|
| Project record storage and lifecycle (create, edit, back-fill, planned end date with history, close; concurrent-edit protection) | CAP-01; REQ-01–05, REQ-24, REQ-31; §7 concurrent edit | Data store, write API, UI |
| Per-project cumulative tier authorization on every read and search surface | CAP-02; REQ-06–09, REQ-29, REQ-32, REQ-33, REQ-35 | AuthZ, field-level filtering |
| Team membership, team history, final team | CAP-03; REQ-10, REQ-11 | Data, UI |
| Closure and roll-off handover; ownership handover, reassignment, custodians | CAP-04; REQ-12–14, REQ-30, REQ-34 | Workflow, UI |
| Tier-respecting search and filters (p95 ≤ 2 s at 10k projects / 100 users) | CAP-05; REQ-15, REQ-16; §9 Performance | Search |
| Review cycle, stale and overdue flags, coverage view, kill measures | CAP-06; REQ-17–21, REQ-34 | Computation, admin reporting |
| Confidential-client masking (depends on OQ-02) | CAP-07; REQ-22, REQ-23 | Field masking incl. search |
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
| projcat-api | tarento-sdd-poc-0538/projcat-api | @tarento-sdd-poc-0538/pe-team | System of record and API; server-side per-project tier enforcement on every read and search response; membership, handovers, ownership and custodians; leadership role and Commercial approvals; tier-respecting search with confidential masking; stale, overdue and coverage measures; value lists; audit log; SSO/directory identity. Provider of CTR-01. | `sha256:d358ec27359660bd8ede2caee7d50b767a22367fb74b42b0daaa21f20b760fa2` | `{product_spec_dir}/INIT-PROJCAT-001.md` in projcat-api | High |
| projcat-web | tarento-sdd-poc-0538/projcat-web | @tarento-sdd-poc-0538/pe-team | Web UI with SSO sign-in that renders only what projcat-api delivers; search and record views; record, membership, closure, roll-off and ownership flows; admin and leadership screens; in-app indicators. Consumer of CTR-01. | `sha256:d0924810de42c844419c850ac0235d09e5eeb2827a851c0155b036b12ed3dba1` | `{product_spec_dir}/INIT-PROJCAT-001.md` in projcat-web | High |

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

| Repo | Prior status | Current status | Scope digest changed? | Change |
|------|--------------|----------------|-----------------------|--------|
| projcat-api | (not in catalog) | affected | n/a, first digest | added |
| projcat-web | (not in catalog) | affected | n/a, first digest | added |
| projcat-meta | not affected | not affected | n/a | unchanged |

## 9. Downstream ripple ledger

| Repo | In-flight artifact | Required action | Reason | Owner | Blocking |
|------|--------------------|-----------------|--------|-------|----------|
| projcat-api | none (repo not yet created) | open | Added in revision 2; spec opens after the latest approval and repo creation (IM-02) | @tarento-sdd-poc-0538/pe-team | no |
| projcat-web | none (repo not yet created) | open | Added in revision 2; spec opens after approval, sequenced after projcat-api's CTR-01 | @tarento-sdd-poc-0538/pe-team | no |
| projcat-meta | none | continue | Not affected in either revision | @tarento-sdd-poc-0538/pm-team | no |

## 10. Open questions

| ID | Lane | Question | Owner | Blocking | Required by | Default if deferred | Status |
|----|------|----------|-------|----------|-------------|---------------------|--------|
| IM-01 | PE / PM | Which repo(s) implement CAP-01 to CAP-08? | @tarento-sdd-poc-0538/pe-team | yes | prd-impact-map | none | **resolved**: API plus web front end, `projcat-api` (python-backend) and `projcat-web` (nextjs-frontend), registered `status: planned` (revision 2) |
| IM-02 | PE | Create `projcat-api` and `projcat-web` on GitHub (`launchpad init-client --repo <name> --apply`; optional scaffold and harness) so spec-draft has a repo to write into. | @tarento-sdd-poc-0538/pe-team | yes | spec-draft | none | open |

Blocking product questions carried from the PRD (registry `OQ-*`; not
re-minted as `IM-*`):

| PRD ID | Question | Owner | Blocking | Required by | Map impact if answered against the default |
|--------|----------|-------|----------|-------------|--------------------------------------------|
| OQ-02 | Does Legal accept listing confidential projects with a generic descriptor? | PM / Legal | yes | spec-draft | If refused, CAP-07 changes from masking to visibility restriction. That changes the PRD digest and both scope summaries, so the map needs revision 3 (material). |
| OQ-04 | Which roles hold "leadership"? | PM | yes | spec-draft | Likely no repo-scope change, unless the answer requires a directory-group sync instead of an admin grant (REQ-32). |

> **Gate 1:** any row with `Blocking: yes` and `Status: open` **closes**
> coding-readiness / Gate 1 until resolved or deferred with default
> (`prayog-skills/references/id-conventions.md`). Spec-draft D1b fails closed.
> Open now: **IM-02, OQ-02, OQ-04**.

## 11. PR readiness handoff

| Item | Value |
|------|-------|
| Verdict | **PR READY** (Draft PR; Gate 1 closed until IM-02, OQ-02, OQ-04 resolve) |
| Collision detection | no-collision |
| Collision evidence | Remote branches: `chore/INIT-PROJCAT-001-prd` (this initiative, no PR), `chore/bootstrap-meta-config`, `develop`, `main`. GitHub PRs (all states): #1 bootstrap (MERGED, unrelated). No other `INIT-PROJCAT-*` ids or `Impact-Map-*` artifacts. |
| Human resolution | none |
| Resolution completed | n/a (no collision) |
| Existing PR | none |
| Proposed branch | `chore/INIT-PROJCAT-001-prd` (exists, pushed at `8f76321`) |
| Proposed base | `develop` |
| Proposed title | `[INIT-PROJCAT-001] PRD — Project Catalogue register` |
| Files to commit | `prd/reports/Impact-Map-INIT-PROJCAT-001.md`, `config/service-catalog-tarento-sdd-poc-0538.yaml`, `config/governance-tarento-sdd-poc-0538.yaml`, `config/harness-tarento-sdd-poc-0538.yaml` (PRD already committed) |
| Reviewer | @tarento-sdd-poc-0538/pe-team |
| Initial Gate 1 label | `impact-map-pending` |
| Additional invalidation label | none |
| Blocking items | None for opening the Draft PR. For Gate 1 approval: IM-02, OQ-02, OQ-04. |

**No GitHub side effects have occurred.** Commit the workspace, then open the
Draft PR with `/open-draft-pr`, only after explicit authorization.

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
- Revision: 2
- PRD digest: `sha256:81b4b141365fef8b11548ca43408b4a678f7feab068eccbb632e9b23fb1e01ec`
- Affected repos: projcat-api (`sha256:d358ec27…0fa2`), projcat-web (`sha256:d0924810…dba1`), both planned
- Contract: CTR-01 projcat-api → projcat-web (new)
- Build order: projcat-api → projcat-web
- Deferred repos: none
- Blocking questions: IM-02 (create repos), OQ-02 (Legal: confidential listing), OQ-04 (leadership roles)
- Artifact: `prd/reports/Impact-Map-INIT-PROJCAT-001.md`
- Also in this PR: catalog, governance and harness config registering the two repos

## Gate 1 — engineering handoff readiness
- [ ] Product/domain blocking questions are resolved in committed artifacts (IM-02, OQ-02, OQ-04)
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
map_revision: 2
meta_pr_head_sha: {SHA after this artifact is committed}
prd_digest: sha256:81b4b141365fef8b11548ca43408b4a678f7feab068eccbb632e9b23fb1e01ec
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
    digest: sha256:81b4b141365fef8b11548ca43408b4a678f7feab068eccbb632e9b23fb1e01ec
  blockers: []
  signals:
    map_revision: 2
    previous_revision: 1
    material_change: true
    source_prd_digest: sha256:81b4b141365fef8b11548ca43408b4a678f7feab068eccbb632e9b23fb1e01ec
    service_catalog: config/service-catalog-tarento-sdd-poc-0538.yaml
    collision_detection: no-collision
    affected_repos: [projcat-api, projcat-web]
    deferred_repos: []
    not_affected_repos: [projcat-meta]
    scope_digests:
      projcat-api: sha256:d358ec27359660bd8ede2caee7d50b767a22367fb74b42b0daaa21f20b760fa2
      projcat-web: sha256:d0924810de42c844419c850ac0235d09e5eeb2827a851c0155b036b12ed3dba1
    contracts: [CTR-01]
    build_order: [projcat-api, projcat-web]
    gate1_blocking_open: [IM-02, OQ-02, OQ-04]
    resolved: [IM-01]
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
    reviewers:
      - tarento-sdd-poc-0538/pe-team
    commit_paths:
      - prd/reports/Impact-Map-INIT-PROJCAT-001.md
      - config/service-catalog-tarento-sdd-poc-0538.yaml
      - config/governance-tarento-sdd-poc-0538.yaml
      - config/harness-tarento-sdd-poc-0538.yaml
```
