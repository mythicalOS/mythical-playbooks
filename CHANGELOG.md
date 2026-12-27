# Changelog

All notable changes to the mythical-playbooks content set are documented here,
one section per released version, newest first. Entries are marked `(full)`,
`(lite)`, or `(both)` for which playbook variant they touch, so a deployment on
either variant can read what an upgrade brings. The format follows
[Keep a Changelog](https://keepachangelog.com/) conventions, trimmed to what a
content set needs.

## v0.2.18 — YYYY-MM-DD

**BROKKR runs the review that decides.** Once a close-out names a commit and
that commit is published, BROKKR reviews it itself, and that review decides the
review check. A review an agent runs is advice.

### Changed
- (lite) The set now says that it is written for teams that BROKKR runs.
- (lite) Worker, lead, reviewer: nobody re-gates until CLEAN. A worker whose own
  review cannot run or caps out delivers its close-out and says so.
- (lite) CTO, PM, architect, QA, designer: a review of their own work is advice,
  is theirs to choose, and holds nothing up.
- (lite) Worker, lead, CTO: a commit does not wait for a fresh review line.
- (lite) Ops: a sweep still ends after delivery, but ops waits for access or
  scope it has asked for.
- `ROLES.md` and `docs/framework.md`: where BROKKR runs the team, its own review
  decides and a role's review is advice. Without BROKKR, their review rules are
  as before.
- `scripts/check-policy-consistency.sh`: `coordination.attach_picture` and
  `coordination.read_picture` join the closed tool vocabulary.
- `compat.json`: `min_container_version` is `0.9.40`, the first container in
  which every sentence of the rule is true.
- The repository's own checks: two were red before this release, for reasons of
  their own. The selftest of `scripts/check-bridge-prefix.sh` looked for a file
  that had moved to the archive; it now uses the lite one.
  `scripts/check-anchors.sh` now also accepts sections in `archive/full/` and
  `docs/framework.md`, and two references are corrected. 29 references (18 in
  lite, 11 in `ROLES.md`) still point at sections that only the archive holds,
  and agents do not load the archive.

### Added
- (lite) Worker: when its tools include a headless browser, it draws the pages
  it built and attaches the pictures to its close-out.
- (lite) Reviewer and designer: they look at the pictures on a record with
  `coordination.read_picture`.

## v0.2.17 — 2026-12-26

**Read-only for ops is held by the access the operator attaches.**

### Changed
- (lite) Ops: read-only for ops is now held by the access the operator
  attaches to the role. With a login that can write, only the playbook's words
  keep ops from writing, so give ops read-only logins.
- (both) Ops policy: the two stops for missing access and missing scope now say
  what the playbook says: one message to the dispatcher, then wait.

## v0.2.16 — 2026-12-09

**A close-out names its commit where BROKKR reads it.**

### Changed
- (lite) Worker: the close-out is shown in its call form,
  `coordination.publish_artefact {kind:"closeout", to:<lead>, re:<task id>, repo, branch, head_sha:<the finished commit>, body}`;
  the finished commit goes in `head_sha`, the one field BROKKR reads it from,
  and `candidate_sha` is for review verdicts.
- (lite) Lead: under the process "the operator accepts", the lead does not ask
  for the landing; BROKKR lands an accepted result by itself once its gates
  have passed, and tells the lead.

## v0.2.15 — 2026-12-02

**Never alone in a repository.** Others commit to a project's repository at any
time — people, other teams, other containers — and the playbooks now say what a
seat does about it.

### Added
- (lite) A section "Never alone in a repository" in the doctrine of every role
  that touches git (worker, lead, cto, pm), rendered verbatim: fetch before you
  branch, through `git.refresh_from_remote` — never `git fetch` or `git pull`,
  which cannot work in a session that holds no credential; start a branch from
  the integration branch at its fetched tip (`git worktree add --no-track`; the
  branch is named in the file `MYTHICAL_PROJECT_FACTS` points to), and do not
  branch when the refresh is refused or that ref is missing; a moved
  integration branch is normal and is not escalated; no routine rebase — the daemon merges onto the
  tip as it is, and only a landing refused for a conflict is rebased, published
  with `git.push_branch` and `replace: true`, and reviewed again; never force,
  with that one exception; a branch name the remote already has is someone
  else's. In the cto and pm doctrine the leased replace is named without the
  publishing tool, which only a worker or the lead may call. In the lead, cto
  and pm doctrine the branch start is worded as what the worker does.
- `scripts/check-policy-consistency.sh`: `git.refresh_from_remote` joins the
  closed tool vocabulary the prose may name. It carries no role limit.

### Changed
- (lite) Lead and CTO: the sentence that had a worker rebase onto main before
  every landing, and forbade a landing over a stale base, is replaced by the
  rule above. The lead's branch convention says a taken name is someone else's.
- (lite) The Claude overlays drop `git fetch` / `git pull` from every command
  list and call `git.refresh_from_remote` instead; the gate roles' intake diff
  and the lead's and CTO's checks read `origin/<integration branch>`, not
  `origin/main`; the worker's `git worktree add` names its start point.
- (lite) Worker: force-push stays forbidden, except the leased replace of its
  own task branch after a conflict rebase.
- `docs/framework.md`: the execution model and the review hand-off say the same.
- `compat.json`: `min_container_version` is `0.9.34`, the first container in
  which every sentence of the rule is true.

Releases v0.2.4 to v0.2.14 carry no entry here; their tag messages describe them.

## v0.2.3 — 2026-10-08

**Messages to the operator read as messages to a person.**

### Added
- (both) A section "Messages to the operator" at the top of the doctrine of every
  role with a direct operator channel (architect, cto, designer, devil, explorer,
  lead, ops, pm, qa, reviewer), rendered verbatim into both variants. Five rules:
  name things in words, not ids (ids go on a closing `Details:` line); no codes or
  framework jargon in operator-bound text; waiting on the operator is a question,
  asked through the structured question form with options and a recommendation;
  a reply sent over the bus is the reply — the turn ends there; say a thing once
  (the status block only when it changed). Where an older note in the same
  playbook limits the question form or asks for a status block on every
  response, the new section says which rule wins.

### Changed
- (full) The CTO's announcement template follows the new section (words first,
  ids on the `Details:` line).

No tool-set or substrate change; `compat.json` is unchanged (`min_container_version`
0.2.0). The provenance of this release while publishing is frozen: the tag exists
in the maintainer's clone before it exists on the remote.

## v0.2.2 — 2026-09-18

**A worktree caveat stopped asserting what kind of repository you are in.**

> **`v0.2.1` is superseded and must not be consumed.** It carries this same change,
> but its changelog entry cited `roles/<the worker playbook>` by path — a path the
> **lite** variant deliberately does not have, since its playbooks sit at the tree
> root. A consumer projecting that tag gets a lite changelog referencing a file its
> own payload drops, and brokkr's bake closure gate refuses it. The tag cannot be
> moved or deleted (`release-tag-immutability` forbids update and deletion), so it
> stands as a dead release and `v0.2.2` is the one to bake.

### Changed
- (full) The worker playbook's §"Worktree workflow" — the submodule caveat in the
  procedure paragraph asserted, unconditionally, that the reader's workspace composes
  git submodules. That is a property of the project, not of the framework, and it was
  wrong for every deployment whose repository has none. It is now a runtime probe
  (`git submodule status` — empty output means none), matching the conditional guard
  the same sentence already uses for "am I inside a submodule". The guidance for
  repositories that *do* compose submodules is unchanged, as is the parent-pointer
  ordering rule elsewhere in the same playbook, which was already conditional.

  No behaviour changes for a submodule-composing deployment; a non-submodule
  deployment stops being told to provision submodules it does not have.

## v0.2.0 — 2026-08-28

**Coordination is no longer carried by files, and no agent writes to a git
remote.**
Both variants now teach one substrate: the thirteen coordination kinds are
records published to the runtime's daemon and read by id, and the daemon is the
only git egress — a worker *asks* for a branch publication, only a lead may ask
for a landing, and nobody runs the command. Permanent documents (plans, PRDs,
ADRs, reports, handbooks) are unchanged: they stay committed files.

This is a **breaking content change for a deployment that cannot serve those
tools**; `compat.json` moves accordingly.

### Added
- (both) `docs/protocols/coordination-records.md` — the substrate contract: the
  three tiers, the thirteen kinds, the record shape split into what a caller
  supplies and what the daemon stamps, the operation table, retention, the
  derived work-item namespace, and the two egress requests with who may make
  them.
- (both) `doctrine/<role>.md` — governance doctrine single-sourced per role and
  rendered verbatim into both variants, so the lite set gains the rhythm,
  dispatch-contract and delivery-mode content it previously lacked.
- (both) `scripts/check-bridge-prefix.sh` and a substrate-parity check in
  `scripts/check-policy-consistency.sh`: retired record-directory and
  routing-token grammar, per-role tool-set equality across the two variants, a
  closed tool vocabulary, a role-aware permit rule for the egress tools, and
  four rules that police what any surface says about a record.

### Changed
- (both) Every role contract, `ROLES.md`, `docs/framework.md` and
  `docs/protocols/routing-and-authority.md` rewritten onto the record substrate:
  resolve the recipient, publish the record, deliver the pointer. Recipient
  routing lives in the record's own field; there is no watched directory and no
  recipient token in a name.
- (both) The local commit is **not** a rhythm-gated irreversible action. It
  reaches no shared state and precedes the close-out that names its SHA under
  every rhythm; what the rhythm gates is branch publication, landing, release
  and irreversible external action.
- (both) The dispatch-brief header schema is stated as six labels in two
  classes — a required process trio plus three conditional fields, including the
  new `**Push flow:**` echoed with the branch convention.
- (both) Session bootstrap is described deployment-neutrally: the deployment's
  runtime creates and attaches sessions and resolves the playbooks itself.
- (both) `compat.json` — `min_container_version` `0.1.81` → `0.2.0`. The role
  contracts now instruct `coordination.*`, `workitems.*` and `git.*` tool calls
  that an older runtime does not serve, so an older deployment must not load
  this content set.

### Removed
- (full) `hooks/green-path-push-approve.sh` and its `docs/framework.md` section.
  The hook existed to pre-approve a harness confirmation on an agent's own push;
  with the daemon as the only egress there is no such confirmation to approve.

## v0.1.2 — 2026-08-25

The shipped role-flow diagram is retired. `playbook-roles.svg` was an out-of-date SVG (it
depicted 7 of the framework's roles and omitted cto, designer, devil, ops, and spm), and the
operator retired it rather than maintain a second, drifting role picture. `README.md` no longer
embeds it; the authoritative role catalogue stays `ROLES.md` and `README.md`'s prose.

### Removed
- (full) `playbook-roles.svg` — the role-flow diagram and its `README.md` embed. No runtime
  consumed the image; it rode the full variant only.

## v0.1.1 — 2026-08-24

The per-role model/effort default table is no longer shipped as content. A deployment's
launcher and runtime now carry the model/effort floor themselves rather than reading it from
the playbook payload, so the table has been retired from both variants.

### Removed
- (both) `agent-config.conf` — the shipped per-role model/effort defaults (model aliases,
  no pinned ids). The runtime that consumed it now resolves the floor from its own install
  configuration, so the file no longer travels with the content set; the lite provenance
  note drops its reference to it.

## v0.1.0 — 2026-08-23

First tagged release of the playbook content set: the full role contracts under
`roles/`, the container-lean `lite/` set, `ROLES.md`, `role-policies/`, and the
render/validate toolchain, as consolidated after the 2026-08 operator-generation
rewrite.

### Added
- (full) The twelve role contracts under `roles/` with per-role policy JSON;
  eleven carry both `.claude.md` and `.codex.md` overlays (`spm` carries none).
- (lite) The eleven container-lean contracts under `lite/`, each with a
  `.claude.md` overlay (no Codex overlays in the lite set), plus their per-role
  policy JSON.
- (both) `ROLES.md` — the boundary contract, including the cross-role
  "completion includes the counterpart" instance map.
- (both) `compat.json` — machine-readable minimum container version for this
  release.
- (both) Repository governance for the public release: a trademark policy, a DCO
  sign-off contract for contributions, a pull-request template, and a Dependabot
  policy that keeps the SHA-pinned CI actions current.

### Changed
- (both) The review seam: self-review checklists in the planning skills are the
  floor; load-bearing artefacts escalate per each role's load-bearing
  classification and the deployment's review mode.
- (both) PM's load-bearing set names the design-exploration spec through every
  restating surface; lead's names standard and high-risk implementation plans.
- (both) Worker's pre-handoff discipline lives in `branch-lifecycle` (the
  `code-review-request` skill merged upstream).
