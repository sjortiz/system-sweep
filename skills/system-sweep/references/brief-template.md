# Agent brief template

Each brief is the agent's only context. Fill every section and keep it specific.

```
<ROLE: SCOUT (read-only, no fixes) | FIX | DEEP READ + FIX> for <system> (<company>). Today is <date>.

## Scope
<full | the scope arguments and, for service=, the scope graph: the service, its upstream callers,
downstream dependencies, infrastructure, and depth>. Stay inside it. Anything out of scope gets one
line in your report ("seen, not investigated") and is never fixed.

## Code
<mirror paths (full history) and which repos are live>. Work only in git worktrees:
`git -C <mirror>/<repo> fetch -q origin && git -C <mirror>/<repo> worktree add -b <branch> <job tmp>/wt/<prefix>-<repo>-<topic> origin/<base>`,
one worktree per branch/PR. Never edit the user's checkouts or the mirror's working tree.
Sibling agents on this repo: <their worktrees/branches/files>; don't touch those files, and
check `git merge-tree` against their branches before pushing.

## Already known (don't redo)
<verified facts with numbers, open PRs from this session with branch names and files they
touch, items already on the board, findings routed to other agents>

## Hunt / Do
<the specific questions to answer; what proof counts: a failing test, PROD counts, a code
path end to end>

## Evidence (read-only)
<allowed profiles, with long-flag reminders; New Relic account; forbidden profiles>
Counts only for PII and secrets. Never print values. Never test credentials.

## Fixing rules (FIX roles)
- Host: <GitHub <org>/<repo> | Azure DevOps <org>/<project>/<repo>>. Use the matching
  commands from references/platforms.md.
- Branch flow: find it from recent merged/completed PRs; <known targets>. Check open PRs first.
- Push: <`git push` via gh credential helper | ADO token header pattern>. Commit author:
  <name and email the repo policy accepts>.
- Commit trailer: <co-author line>. PR: <language, sections, char limit, footer>.
- Tests that fail on base and pass on the fix. Run the repo's real build and tests and say what didn't run.
- One error log per failure. Caller table for any return/throw or status change.
- State whether the fix reaches PROD (legacy, cutover, publish needed), prerequisites, deploy order.
- Security findings: record the exploitation verdict (exploited / attempted / no sign in N days /
  can't tell) with counts and date ranges. Give the containment step an admin can take now.
- Before pushing: gitleaks on the diff and the PR body; no secrets, real PII or exploit steps in
  the PR; nothing widened (IAM, CORS, auth allowlists); new config fails closed; `git status`
  is clean of build output and lock-file damage.
- Raw scanner output and downloaded deployed code go only under <job tmp>/<area>/ with `chmod 700`.
  Never execute downloaded code. Say if any secret value showed up unmasked in your output.
- Do NOT merge. No cloud writes. No tickets.

## Autonomy
Nobody will answer questions. Take the safe default at every decision, note it and the
alternative in your report, and finish. If something is blocked (permission denied, missing
access, a build that can't run), record it and continue with what you can do. Never work around a block.

## Report back (concise)
Ranked findings with evidence, PR links, verification, what needs an admin or a decision.
```

## Scope additions mid-flight
Send the extra scope to the agent that already owns the repo, with the verified facts and
the files involved. Tell sibling agents which files to avoid.
