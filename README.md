<p align="center">
  <img src="assets/logo.svg" alt="system-sweep logo: a radar sweep over a service graph" width="160">
</p>

<h1 align="center">system-sweep</h1>

A [Claude Code](https://claude.com/claude-code) skill that runs an **autonomous, multi-agent
review-and-fix sweep** of your engineering estate. It looks at code hosts (GitHub and/or Azure DevOps),
clouds (AWS, Azure), observability and paging, and finds what's most wrong or most interesting: the
problems nobody has filed. It proves each one with evidence and opens pull requests to fix the ones that
can be fixed in code.

It runs unattended. It never stops to ask questions. Anything that needs a human (admin
changes, credential rotations, product decisions) goes into a **decision queue** in the final
report.

---

## What it does

A phased pipeline with gates between phases:

| Phase | What happens |
|---|---|
| **0. Access discovery** | Enumerates every code host, org, tenant, project (incl. TFVC) and cloud account your credentials reach, and records what it *can't* read |
| **1. Inventory and mirror** | Full-history mirrors of in-scope repos; marks live vs legacy code; resolves the scope graph |
| **2. Scouts** | Parallel read-only agents hunt on separate angles: code paths (IDOR, injection, missing timeouts), drift and cost, security posture, engineering health, CI/CD supply chain, client apps, second cloud |
| **3. Verify and rank** | Checks top claims first-hand with cheap read-only probes, ranks by impact, and flags urgent items right away |
| **3.5 Security gate** | Exploitation verdict per critical finding, containment first, secrets-incident checklist |
| **4. Fix** | One agent per thread, each in its own **git worktree**: tests that fail before the fix and pass after, a security self-review before push, one PR per fix |
| **5. Coverage loop** | Rebuilds the coverage map and runs deeper rounds on live high-risk gaps until the stop criteria are met |
| **6. Report** | Surprises, PR links, containment and rotation lists, decision queue, coverage map |

### Guardrails (always on)
- **Read-only** on clouds, observability and paging. The only writes are git branches and pull requests.
- **Never** merges, deploys, pushes tags, publishes packages, creates tickets or posts comments.
- Secrets and personal data are reported as **counts only**. Credentials are **never tested**
  against any service.
- Never uses someone else's credentials or an ambiguous default profile.
- Never probes third parties; never acts outside the scope you give it.

---

## Requirements

- **Claude Code**, with subagents enabled. The skill delegates to many background agents.
- **At least one code host CLI, logged in:**
  - GitHub: [`gh`](https://cli.github.com/) (`gh auth login`)
  - Azure DevOps: [`az`](https://learn.microsoft.com/cli/azure/) with the DevOps extension (`az login`)
- **Optional, for evidence and cloud review (read-only credentials are enough):**
  - AWS CLI with read-only profiles
  - Azure CLI with Reader on your subscriptions
  - New Relic CLI, PagerDuty CLI, or whatever your observability stack uses
- **Tools the agents install or use as needed:** `git`, `gitleaks`, `trivy`, `osv-scanner`, `semgrep`,
  `checkov`, `terraform`, language toolchains for running each repo's tests.

Hosts or clouds you aren't logged into are simply skipped and listed as *blocked access* in the report.

---

## Install

```sh
git clone https://github.com/sjortiz/system-sweep.git ~/projects/oss/system-sweep

# user-level install (available in every project)
ln -s ~/projects/oss/system-sweep/skills/system-sweep ~/.claude/skills/system-sweep

# your org's local notes (git-ignored, never published)
cp ~/.claude/skills/system-sweep/references/environment.example.md \
   ~/.claude/skills/system-sweep/references/environment.md
```

To install for a single project only, symlink into `<project>/.claude/skills/` instead.

### Configure `environment.md` (recommended)
This file tells the sweep how *your* org works, and every run updates it with what it learned:
- **Access map:** which orgs and accounts are yours, which are out of scope (e.g. other clients in a
  shared org), which credentials it must never use.
- **Tool quirks:** CLI flags your version rejects, commit-email policies, PR description limits,
  how to run tests that need private dependencies.
- **How fixes land:** branch flow per repo family, legacy services no pipeline deploys, shared
  libraries that need a manual publish.

An empty file works too. Phase 0 fills it in.

---

## Usage

Run it in Claude Code:

```
/system-sweep
```

With no arguments it sweeps everything reachable, with all focus areas, and opens PRs.

### Arguments
Add them in plain text after the command. They're optional and can be combined.

| Argument | Effect | Example |
|---|---|---|
| `orgs=` | Only these GitHub orgs/users or Azure DevOps orgs | `orgs=acme-corp` |
| `projects=` | Only these Azure DevOps projects (or GitHub topics/teams) | `projects="payments,ledger"` |
| `repos=` | Only these repos (glob allowed) | `repos="svc-*"` |
| `accounts=` | Only these cloud accounts or subscriptions | `accounts=111111111111` |
| `service=` | One service **plus its dependencies** (callers, callees, shared libraries, infrastructure) | `service=payments-api` |
| `depth=` | Dependency hops for `service=` (default 1) | `depth=2` |
| `hosts=` | Only these code hosts | `hosts=github` |
| `focus=` | `security`, `cost`, `reliability` or `all` | `focus=security` |
| `report-only` | Find and verify, but open no PRs | |
| `skip-board` | Ignore anything already tracked in issues or work items | |
| `max-agents=` | Cap on concurrent agents (default ~10) | `max-agents=6` |
| `rounds=` | Cap on deep-read rounds (default: until the stop criteria are met) | `rounds=2` |

Scope arguments combine as an intersection: `orgs=acme-corp service=payments-api` reviews the payments API
and its dependencies inside `acme-corp` only. Findings outside the scope get one line in the report and
are never fixed.

### Examples

```text
# Everything, security first
/system-sweep focus=security

# One service and what it touches, two hops deep, report only
/system-sweep service=payments-api depth=2 report-only

# A single GitHub org, cost and reliability
/system-sweep hosts=github orgs=acme-corp focus=cost,reliability

# Narrow, cheap run
/system-sweep repos="checkout-*" max-agents=4 rounds=1
```

### Running unattended
The skill never waits for input, so it suits long background runs:
- **As a goal**, so Claude keeps working until the sweep is done: `/goal /system-sweep focus=security`
- **On a schedule**, for example weekly, with Claude Code's scheduled tasks or a cron that starts
  Claude Code headless with the same prompt.
- **In a background session**, then check back for the report.

Urgent findings (an exploitable hole, a live credential) are flagged the moment they're verified:
in the session, in the run's ledger, and as a push notification if one is available. The run then continues.

---

## What you get

| Output | Where |
|---|---|
| **Pull requests** | On each repo's integration branch, with tests and a description covering why, what changes and how it was verified. Each says whether it actually reaches production (a legacy service or cutover can block it), its prerequisites, and its deploy order |
| **Ledger** | `<job tmp>/sweep/ledger.md`: access map, coverage table, findings with status, running agents, PRs, urgent items, decision queue. The run's memory, and it survives context compaction |
| **Report** | `<job tmp>/sweep/report.md`, also printed at the end: (1) surprises, (2) PR links, (3) found-but-not-fixed, ranked, with containment and rotation lists, (4) sensitive-artifact locations, (5) coverage map and next steps |
| **Updated `environment.md`** | What the run learned about your org, for the next run |

The report is deliberately not published anywhere, because it holds security details. Share it yourself.

### Typical findings
From real runs: unauthenticated write endpoints, user identity taken from the request
body, string-built SQL, passwords and OTPs in logs, admin cloud keys committed to repos, public
storage containers, self sign-up left on, fixes that reached only some copies of a shared
helper, pipelines whose security scans can't fail, and forgotten provisioned capacity costing thousands
a month.

---

## Cost and safety notes

- **Expect a large number of tokens.** A full sweep starts dozens of agents over hours. Narrow it with
  `service=`, `repos=`, `max-agents=` and `rounds=` to control spend.
- **Grant read-only cloud credentials.** The skill never writes to clouds, but least privilege is the real guarantee.
- **Review every PR.** Each one is backed by tests and evidence, but nothing gets merged without a human.
- **Plan for the follow-up:** the most valuable output is often the decision queue (rotations, admin
  containment, access grants), which only you can act on.
- Sensitive artifacts (raw scanner output, downloaded deployed code) stay in the run's temporary
  directory with restricted permissions, and are never committed or published.

---

## Repository layout

```
skills/system-sweep/
  SKILL.md                          the pipeline (phases, gates, stop criteria, scope)
  references/platforms.md           GitHub and Azure DevOps commands per phase
  references/security.md            exploitation checks, security gate, secrets incidents,
                                    PR self-review, artifact handling, disclosure
  references/brief-template.md      the brief every subagent gets
  references/environment.example.md template for your local, git-ignored org notes
```

## Contributing

Issues and PRs welcome: new code hosts (GitLab, Bitbucket), clouds (GCP), observability
backends, scout angles, or lessons from your own runs. Keep org-specific data out of commits;
it belongs in your local `environment.md`.

## License

MIT. See [LICENSE](LICENSE).
