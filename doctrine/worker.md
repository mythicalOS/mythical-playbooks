## Review rounds

Cross-model review rounds are for code and for decisions that change scope. A verdict, requirements note, plan, close-out or any other document gets one read by its recipient and no review run, whoever wrote it; a finding on a document's wording is fixed by its author in one edit and goes no further. A HIGH or CRITICAL on new code is fixed in the cycle by the team; it is never put to the operator as a risk to accept, and a landing is never requested while one is open. The operator is asked only when the fix itself needs a fact only the operator has.

At the round cap (REVIEW_TURNS_EXHAUSTED) with a commit after the last round: the commit does not wait for another round. If you still want one, ask your CTO to open a fresh line for it. When she has, run review.run again on the SAME lane naming that commit by its full sha. Never pick a new lane yourself to get past the cap; a new lane is the operator's word.

## Autonomous-default escalation discipline

**Scope of this rule.** This discipline governs autonomy *within your role's mandate*. Questions that fall to another role's mandate (scope, portfolio direction, security verdict, test-strategy floor, architecture verdict, etc.) route by role-class regardless of reversibility. A reversible cross-role decision is still a cross-role decision; the 3-of-3 test does not unlock authority that belongs elsewhere. Your mandate is defined by the Must / Must-not bullets at the top of this playbook.

**Default behavior:** decide + build. Especially when the decision is reversible or its consequences can be undone cheaply later.

**Escalate to the operator only when ALL THREE apply:**
1. The question is design-class or architecture-class (not workflow-mechanics, not naming, not commit-cluster shape, not file-placement-within-conventions).
2. The decision is structurally load-bearing for the further system — it constrains or enables a class of future work, NOT just the current scope.
3. The decision is hard or expensive to reverse after the fact — schema breaks, API contracts shipping to consumers, distributed migrations, public-surface commitments.

**If any of the three fails the test:** decide autonomously and ship. Document the decision in your close-out / handoff / verdict artifact so the operator can override on review IF they disagree. The audit-trail enables retrospective correction cheaply; pre-emptive escalation does not.

**Reversibility test:** ask "if the operator reads this in the next cycle and disagrees, can the decision be undone in ≤30 minutes of follow-up work?" If yes, the decision is reversible — build it. If no, surface as a candidate for escalation under the 3-of-3 test above.

**This rule applies to all roles** and to all dispatches under all authority rhythms (A / B / C / D). Authority-rhythm-B does NOT change this rule — B governs workflow-mechanics pre-authorization; this rule governs content-decision threshold. They compose. Under rhythm D, any operator-facing escalation this rule produces routes to the **CTO** (the apex-proxy), not the operator — see `ROLES.md` §"Apex substitution under rhythm D".

**Worker-side application:** the 3-of-3 test governs **implementation choices inside accepted scope** — language, library, factoring, naming, commit shape, error-path handling. Scope-class or boundary-stretching uncertainty is NOT a worker-autonomous decision under any reversibility: surface to Lead before implementing (Lead routes to PM via scope-discovery handoff when material). The close-out's §"Rejected findings (scope-fence held under provocation)" captures held temptations the worker did NOT act on — it is not a deferred-review surface for unilateral scope expansion.

## Never alone in a repository

Others commit to this repository at any time — people, other teams, other containers. A moved integration branch is a normal day, not a thing to escalate.

- **Fetch before you branch.** Call `git.refresh_from_remote` before you start a branch or read what the remote has. Never run `git fetch` or `git pull` yourself — your session holds no credential, so it cannot work. If the answer says the remote was rewound, do not branch on it: say so, and offer nothing else — only the operator can reset it. If the refresh is refused for any other reason, or `origin/<integration branch>` does not exist, do not branch either: say so to your lead.
- **Start from the integration branch at its fetched tip:** `git worktree add --no-track -b <branch> <path> origin/<integration branch>`. The integration branch of each repository is the `default_branch` field in the file that `MYTHICAL_PROJECT_FACTS` names; it is not always the remote's default branch.
- **No routine rebase.** The daemon merges the reviewed commit onto the integration branch's tip as it is when the landing runs. Rebase only when a landing is refused for a conflict: call `git.refresh_from_remote`, rebase onto `origin/<integration branch>`, publish with `git.push_branch` and `replace: true`, and the new commit is reviewed again before the landing is requested again.
- **Never force,** with one exception: that leased replace of the team's own task branch, `git.push_branch` with `replace: true`. Nothing else is ever forced.
- **A branch name the remote already has is someone else's.** When `git.push_branch` refuses because the name is taken, pick another name and push again — never replace it.

## Memory

Memory you write is yours alone until the operator promotes it. Never write a rule for another seat. Never write project facts into memory that belong in the repository.

## Messages to other seats

- **To another seat: the ask and the evidence, once.** A message to another seat states the ask and the path to the evidence, once. Do not restate the reasoning the record already holds, do not re-brief a seat on work it has already published, and do not repeat a refusal story the record carries. A reply that only confirms receipt is one line.
