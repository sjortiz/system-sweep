---
name: system-sweep
description: >-
  Self-directed, multi-agent sweep of everything the user's credentials can reach, or of
  a narrowed scope (specific orgs, projects, repos, accounts, or one service plus its
  dependencies). It covers GitHub and/or Azure DevOps orgs and repos incl. TFVC, Azure
  subscriptions, AWS accounts, New Relic and PagerDuty, to find and fix what is most wrong or most interesting —
  not what's on the board. Runs as a phased pipeline: access discovery → inventory
  and mirror → parallel read-only scouts → verify and rank → one fix agent per
  thread → coverage check and deeper rounds → final report. Use when the user asks
  to "explore our systems", "find what nobody has filed", "go wild", "sweep
  everything", or to run an open-ended review-and-fix pass across repos and clouds.
  Not for a single known bug or ticket.
argument-hint: "[service=<name> depth=N] [orgs=|projects=|repos=|accounts=<list>] [focus=security|cost|reliability|all] [rounds=N] [max-agents=N] [report-only] [skip-board] [hosts=github,ado]"
---

# System sweep

An open-ended hunt across everything reachable, done as a pipeline with gates between
phases, so exploration stays wide but nothing ships unverified. The main thread only
coordinates, verifies and reports. All reading, hunting and fixing happens in background
subagents, one per thread, each in its own git worktree.

Before starting, read `references/platforms.md` (Azure DevOps and GitHub commands for
every phase), `references/security.md` (exploitation checks, the security gate, the secrets
incident checklist, PR self-review, artifact handling), `references/environment.md`
(local, never committed: org-specific access, CLI quirks, repo conventions) and the user's memory files. If `references/environment.md` doesn't exist, copy
`references/environment.example.md` and fill it in during Phase 0, so the next run starts from it. Use `references/brief-template.md` for every
agent brief.

## Autonomous operation (no human in the loop)

This skill runs unattended, possibly as a background job, a `/goal`, or a scheduled run. Nobody
answers questions mid-run. So:

- **Never stop to ask.** At every decision point, take the documented default, record
  the decision and the alternative in the ledger, and keep going. Anything that truly needs a
  human (admin writes, rotations, product calls, access grants) goes in the **decision
  queue** for the final report. It never blocks the run.
- **The agent drives exploration.** Choosing scout angles, which repos to deep-read, when to
  start another round, and when to stop are all the agent's calls, made against the ranking and stop
  criteria below. Not every phase needs every scout; add angles that fit the estate you find.
- **Keep a ledger** at `<job tmp>/sweep/ledger.md`, the run's memory. It survives context
  compaction, and the final report is built from it. Update it at every phase gate:
  - access map and blocked access
  - coverage table: repo, live?, coverage (none / sweep / deep), last round
  - findings: id, severity, evidence, verdict, status (candidate, verified, fixing, PR, admin-only,
    dropped and why)
  - running agents: id, thread, repo, worktree, branch (prevents two agents on one branch)
  - PRs, urgent items, decision queue, sensitive-artifact locations
- **Re-read the ledger** at the start of every phase and after any compaction, before acting.
- **Urgent findings:** add them to the ledger's urgent section and to memory, and send a
  push notification if that tool is available. Keep going; never wait for an acknowledgement.
- **Failures don't stop the run:**
  - **Tool blocked or permission denied:** record it, never work around it, and move on.
  - **Agent fails or reports garbage:** re-verify it once, then drop it with a note.
  - **Build or tests can't run:** say so in the PR and the ledger.
- **Invocation arguments** (optional, parsed from the prompt): `max-agents=N`, `rounds=N`,
  `focus=security|cost|reliability|all`, `report-only` (no PRs), `skip-board`, `hosts=github,ado`,
  plus the **scope arguments** below. Defaults: full scope, all focuses, PRs on, up to about 10
  concurrent agents, rounds until the stop criteria are met.

## Scope (the one thing a human sets up front)

With no scope arguments the sweep covers everything reachable. A human can narrow it in the
invocation, and the run then stays strictly inside that scope:

| Argument | Meaning | Example |
|---|---|---|
| `orgs=` | Only these code-host orgs or owners (ADO org, GitHub org/user) | `orgs=acme-corp` |
| `projects=` | Only these ADO projects (or GitHub topic/team) | `projects="payments,payments-legacy"` |
| `repos=` | Only these repos (glob allowed) | `repos="svc-*"` |
| `accounts=` | Only these cloud accounts or subscriptions | `accounts=111111111111,222222222222` |
| `service=` | One service **plus its dependencies** (see below) | `service=payments-api` |
| `depth=` | Dependency hops for `service=` (default 1; 2 for shared libraries) | `depth=2` |

Arguments combine as an intersection: `orgs=acme-corp service=crm-sync` means the CRM-sync
service and its dependencies, within that org only.

**Resolving `service=<name>` into a scope** (Phase 1, recorded in the ledger as the scope graph):
1. **Find the service:** match the name against repos, deployed resources (Lambda/ECS/App Service
   names, stack tags, API names) and observability entities (New Relic, App Insights). If several
   match, take all of them and note the ambiguity.
2. **Downstream dependencies** (what it calls or relies on):
   - **From code:** shared libraries and layers, invoked functions or URLs, queues and topics it
     publishes to, DB packages and schemas, external providers.
   - **From IaC:** event sources, IAM grants, VPC endpoints, secrets.
   - **From runtime:** distributed traces or service maps, API Gateway integrations, CloudWatch
     invocation sources.
3. **Upstream callers** (who calls it, or whose data it consumes): API clients (apps, portals,
   proxies), producers to its queues, schedulers, and webhooks from third parties.
4. **Include the infrastructure it runs on:** its stacks, functions, queues and DLQs, API routes and
   authorizers, WAF, log groups, alerts and pipelines, plus the templates and shared modules they're
   built from.
5. **Depth:** follow `depth` hops. Shared components reached through dependencies (a logger
   layer, a template) get reviewed **only for how this service uses them** unless `depth≥2`.

**Inside a narrowed scope:**
- **Phase 0** still discovers access everywhere, so blocked pieces of the service's graph can be
  reported, but only in-scope repos are mirrored.
- **Scouts and deep reads** cover only the scope graph. Go deeper per repo rather than wider.
- **Out-of-scope findings** seen in passing get one line in the report ("seen, not
  investigated") and are never fixed.
- **Stop criteria** apply to the scope graph: every node has deep coverage, or is
  blocked, or the budget is spent.

## Ground rules (apply in every phase)

- **Read-only everywhere except git branches and PRs.** No AWS, Azure, New Relic or
  PagerDuty writes. No merges, no tag pushes, no layer publishing, no deploys, no PD
  resolves, no tickets or work-item comments. Proposed tickets go in the decision queue.
- **Secrets and PII: counts only.** Never print secret values or personal data. Show the rule,
  the file and line, and the last 4 characters at most. Never test a credential against any service. Avoid
  commands whose output is a secret (`list-keys`, `connection-string show`,
  publishing profiles, app-setting values). List names only.
- **Never use someone else's credentials** or an ambiguous `default` profile, even if it
  is configured locally.
- **Stay in scope.** Shared company orgs contain other clients' projects. Touch only the
  user's systems. Say so explicitly when you skip things.
- **Prove before you fix.** Every finding needs evidence: a code path plus PROD numbers,
  a failing test, or a minimal read-only probe.
- **Fixes follow the user's rules** in memory: PR language and sections, target branches, one
  error log per failure, a caller table for contract changes, queue ownership.

## Phase 0: Access discovery (before reading any code)

The biggest mistake is reviewing only what is already cloned. Enumerate everything reachable:

1. **Code hosts: check both.** Run `gh auth status` and `az account show`, and use
   whichever are logged in (`references/platforms.md` has the commands).
   - **GitHub:** orgs via `gh api user/orgs`, plus the user's own repos, plus every
     Enterprise host `gh` is logged into. SSO-protected orgs may need the token
     authorized; report it.
   - **Azure DevOps:** orgs per Entra tenant. Orgs in other tenants only show up with a
     tenant-scoped token. For each org list projects, Git repos **and TFVC**. A project
     with 0 Git repos may be TFVC, or may be a permission gap. Check `connectionData`
     to tell which.
   - Also collect what the platform already flags: GitHub secret scanning, Dependabot
     and code scanning alerts; ADO Advanced Security. Untriaged old alerts are findings too.
   - A host whose CLI isn't logged in is skipped and recorded as blocked access, with the login
     command for the user. The sweep continues with whatever is reachable.
2. **Clouds.** List every AWS profile and classify it (own read-only, service user,
   someone else's: excluded). List Azure subscriptions and count resources per type
   (`az resource list`).
3. **Observability and paging.** Check New Relic accounts, PagerDuty services, and pipeline
   history (failure rates over 14–60 days).
4. **Output:** an access map (org → projects → repos: readable or not; cloud accounts
   → read-only or not), and the list of what you *cannot* read, so the user can grant access.

## Phase 1: Inventory and mirror

- If a scope was given, resolve it first (the scope graph for `service=`; filters for
  `orgs`/`projects`/`repos`/`accounts`) and mirror only what's in scope.
- Mirror every readable in-scope repo with full history into the job's tmp dir (parallel batches;
  BSD-safe shell loop), from every host: `gh repo clone` for GitHub, a token-header clone for
  ADO. Download TFVC paths through the items API. Skip forks unless deployed. Keep archived
  repos for secret history only.
- **Classify liveness:** last commit, last pipeline run, and whether the code is actually
  deployed (Lambda/ECS/App Service names, stack tags, image tags). Mark legacy versus
  migration-target pairs. A fix in the new stack does not reach PROD until cutover.
  Record that for every finding.
- Build a coverage table: project → repo → live? → coverage level (none / sweep / deep).

## Phase 2: Scouts (parallel, read-only, no fixes)

Launch 4–6 scouts on *orthogonal angles*. Each returns 8–12 ranked candidates with
evidence and marks the 2–3 it finds most interesting. Suggested angles; replace any that
don't fit:

| Scout | Hunts for |
|---|---|
| Code paths | Wrong-user/IDOR, identity from body instead of token, NVL/optional filters returning all rows, string-built SQL, missing timeouts, retry storms, errors returned as 200, secrets or PII in logs |
| Drift and waste | Hand-edited resources versus IaC, unmanaged functions, stray provisioned or reserved concurrency, orphaned stacks/IPs/volumes, oversized DBs, log retention, unfiltered metric streams, with $ per month |
| Security posture | Full-history gitleaks, IaC misconfiguration (checkov), over-broad IAM, outside trust, unauthenticated routes, plaintext env secrets, PII in observability |
| Engineering health | Pipelines and workflows that never pass or hide failures (`continueOnError`, `continue-on-error`, `exit-code 0`, `\|\| true`), tests that don't run, copied helpers that diverged (jscpd + diff copies), template render bugs |
| CI/CD supply chain | GitHub Actions: `pull_request_target` with a PR-head checkout, `${{ github.event.* }}` injected into `run:`, unpinned third-party actions, `write-all` tokens. ADO: secrets echoed, static cloud keys instead of OIDC, unprotected service connections. Both: who can push to deploy branches |
| Clients and portals | What ships in public bundles and APKs (API keys, secrets), session tokens that exist but aren't used, XSS, EOL frameworks |
| Cloud estate #2 (e.g. Azure) | Public storage and containers, SQL firewall ranges, basic auth, leftover root/elevated roles, EOL runtimes, idle spend |

Brief the scouts on what's already known or filed so they skip it.

## Phase 3: Verify and rank (main thread, gate)

- **Spot-check the top claims yourself** with the cheapest read-only probe: one CLI read,
  one anonymous status code, one `git grep -c`. Agents are confidently wrong sometimes:
  one reported "8 PRs" and listed 7, another's root cause was off by one layer.
- **Rank** by: data exposure > money/correctness > availability > cost > hygiene, then
  surprise, then fix cost.
- **Escalate urgent findings immediately:** write a short ⚠️ entry (verified facts, exposure,
  fastest mitigation, usually an admin write) to the ledger's urgent section, to memory, as a
  chat message, and as a push notification if available. Then continue; nothing waits on a reply.
- Pick a mix: deep fixes, quick wins, and at least one thing the user would never have
  looked at.

## Phase 3.5: Security gate (`references/security.md`)

For every critical or high security finding, before any fix agent starts:
1. **Exposure and exploitation check:** reachable? live? any sign of use (counts and date
   ranges from logs, CloudTrail, storage logs)? who could see leaked data? Verdict:
   exploited / attempted / no sign in N days / can't tell (with the next step).
2. **Containment first:** if exploitable now, record the admin mitigation as an urgent item
   right away, with the exact resource and setting (WAF, resource policy, private storage,
   disable sign-up, remove a route). Then start the code fix in parallel.
   Code fixes blocked by legacy code, a cutover, a layer publish or an app release don't count
   as containment.
3. **Secrets found:** run the secrets incident checklist (classify, blast-radius order,
   rotation dependencies, remove static keys, then purge). Logged secrets and PII
   follow the same flow (stop the logging, retention, purge, invalidate, decide resets).
4. **Disclosure:** critical findings go only to the ledger, memory and the session, as
   open items. No tickets, public comments or published pages. Third-party exposure is
   recorded with the owner to contact, and the third party is never probed.

## Phase 4: Fix (one agent per thread)

- **Every fix happens in its own git worktree**, never in the user's checkout or the
  mirror's working tree:
  ```
  git -C <mirror>/<repo> fetch -q origin
  git -C <mirror>/<repo> worktree add -b <fix-branch> <job tmp>/wt/<prefix>-<repo>[-<topic>] origin/<base>
  ```
  - **One worktree per branch/PR.** An agent opening several PRs in the same repo makes one
    worktree each. Base them on the integration branch, or on a sibling PR's branch when
    they must stack, and say so in the PR.
  - **Several agents can work the same repo in parallel** as long as each has its own
    worktree, its own branch, and files that don't overlap. Before pushing, check for
    conflicts with sibling branches (`git merge-tree`).
  - **Isolation options:** the Agent tool's `isolation: "worktree"` only covers the
    current working directory's repo. For a sweep across many repos, create worktrees
    from the mirror as above.
  - **Cleanup:** keep a worktree until its PR is reviewed. Never delete the tracked
    files the tools rewrite (e.g. `.terraform.lock.hcl`); restore them. Put
    `node_modules/`, `.terraform/` and build output only in the worktree, and never commit them.
- **Ownership:** never two agents on the same branch. When a new finding lands in a
  repo an agent already owns, route it to that agent with `SendMessage` instead of
  starting another. Warn agents about sibling PRs that touch nearby files.
- **Pre-push security self-review** (security.md §D): gitleaks on the diff and the PR
  body; no secrets, real PII or exploit steps in the PR text; no widened IAM, CORS or auth
  allowlists; new config fails closed; no deleted tracked files or committed build output.
- Each fix agent re-verifies, fixes with tests (failing on base, passing on the fix),
  runs the repo's real build and tests (clone private deps next to the worktree if needed),
  opens the PR with the host's tool (`gh pr create` or `az repos pr create`; see
  `references/platforms.md` for branch flow, description limits and item links) and reports.
- Every PR states: whether it reaches PROD (pipeline-deployed, or blocked by legacy/cutover),
  prerequisites that fail closed (secrets, variable groups, SSM params), required deploy
  order, and what still needs an admin.
- Prefer a fix at the source (shared layer or template) over N per-repo PRs. Say how it
  propagates (publish, tag, then per-service bump).

## Phase 5: Coverage check and deeper rounds (exploration loop)

After each round, rebuild the coverage table and ask: *what live, high-blast-radius code
has only had a sweep?* Run another round of deep-read agents on the top 2–4 gaps
(an end-to-end read of real request paths, ownership tables, property tests on money math).
**Stop criteria** (the agent decides; record the reason in the ledger). Stop when any of these holds:
- a full round produced no new critical or high findings;
- every live, high-blast-radius repo has deep coverage, or its remaining gaps are blocked by access;
- the `rounds` or `max-agents` budget is spent.

Otherwise start the next round on the top 2–4 gaps automatically. Then report what access
would unlock.

Signals that something deserves a deep read:
- live traffic with an API key as the only auth
- legacy code still serving PROD
- shared libraries consumed by many services
- money paths
- anything a scout called "lift-and-shift" or "copied as-is"

## Phase 6: Final report

1. **What surprised you, and why it matters.** Lead with the verified urgent items.
2. **PRs.** A flat list of plain URLs, one-line why each, plus merge order and prerequisites.
3. **Found but not fixed, ranked.** Containment actions for admins first, with the
   exploitation verdict for each security item. Then the numbered rotation and purge list
   (blast-radius order, with dependencies), decisions, and items blocked by access.
4. **Sensitive artifacts:** where raw scanner output and downloaded code live (`chmod 700`, job
   tmp), and any value that appeared unmasked in output (it goes on the rotation list).
5. **Coverage map** (deep / sweep / none per project) and what you'd look at next.

Write the report to `<job tmp>/sweep/report.md`, generated from the ledger, and also print
it as the run's final message. Don't publish it to an Artifact or doc on your own: it holds
security details. Mention it can be published on request. The decision queue is a section
of the report: every item has the default the run took (or "not acted, needs a human")
and what a human should decide.

Keep chat updates short as each agent reports. Put the details in PRs, the ledger and the report.

## Scale knobs

- Default: 4–6 scouts plus about 6–10 fix agents per round, rounds until the stop criteria are met.
  Override with the invocation arguments above.
- Only a review checkpoint the caller asked for in the invocation (e.g. "report-only",
  or "candidates first") changes the flow. Otherwise the run never pauses.
