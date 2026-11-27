# Code hosts: Azure DevOps and GitHub

Detect every host that's available in Phase 0 and use the matching commands. One sweep can cover several
hosts. Write PR links, branch rules and conventions per host into the access map.

## Detect
| | Azure DevOps | GitHub (incl. Enterprise) |
|---|---|---|
| Logged in? | `az account show`; token: `az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 [--tenant <id>]` | `gh auth status` (each host it lists; GHE: `--hostname <host>`) |
| Identity | `https://app.vssps.visualstudio.com/_apis/profile/profiles/me` | `gh api user` |
| Orgs | Per tenant (`az account tenant list`): `vssps …/_apis/accounts?memberId=<id>` | `gh api user/orgs --paginate`, plus the user's own repos; GHE: `gh api --hostname <host> …` |
| Hidden orgs | Orgs in other Entra tenants only show with a tenant-scoped token | SSO-enforced orgs list but need `gh auth refresh -s read:org` or SSO authorization for the token; report it |

If a CLI isn't installed or logged in, skip that host (the run is unattended), record it as blocked
access with the command to fix it (`az login`, `gh auth login`), and continue with the other hosts.
Never work around missing authentication.

## Inventory
| | Azure DevOps | GitHub |
|---|---|---|
| Projects / repos | `dev.azure.com/<org>/_apis/projects`, `…/_apis/git/repositories` | `gh repo list <org> --limit 2000 --json name,isArchived,isFork,pushedAt,defaultBranchRef,visibility,diskUsage` |
| Non-Git code | TFVC: `<project>/_apis/tfvc/items?scopePath=$/<project>&recursionLevel=Full`; download with `&download=true` | none (watch for Git LFS and submodules) |
| Liveness | `az pipelines runs list`, last commit | `gh run list -R <org>/<repo> --limit 50 --json conclusion,createdAt,workflowName`, `pushedAt`, deployments/environments (`gh api repos/{o}/{r}/deployments`) |
| Readable? | 0 repos in a visible project usually means no Code Read; check `_apis/connectionData` and entitlements | 404 on private repos means no access; archived repos are read-only (sweep, no PRs) |

## Mirror (full history)
- ADO: `git -c http.extraHeader="Authorization: Bearer $TOKEN" clone <remoteUrl> <dir>`
- GitHub: `gh repo clone <org>/<repo> <dir>`, or `git clone` with gh as the credential helper
  (`gh auth setup-git`). Skip forks unless they're deployed. Include archived repos for secrets
  history only.
- Both: parallel batches with a BSD-safe `while read … & … wait` loop. Mirror into the job's tmp dir.

## Platform-native signals (read-only; use before scanning yourself)
| | Azure DevOps | GitHub |
|---|---|---|
| Secret alerts | Advanced Security alerts API, if enabled | `gh api repos/{o}/{r}/secret-scanning/alerts` (also org level) |
| Dependency alerts | Advanced Security dependency alerts | `gh api repos/{o}/{r}/dependabot/alerts` |
| Code scanning | Advanced Security CodeQL alerts | `gh api repos/{o}/{r}/code-scanning/alerts` |
| Branch protection | `_apis/policy/configurations` | `gh api repos/{o}/{r}/branches/{b}/protection`, rulesets |
| CI config | `azure-pipelines*.yml`, templates repo, variable groups (names only) | `.github/workflows/*.yml`: watch for `pull_request_target` + checkout of the PR head, `${{ github.event.* }}` in `run:`, unpinned third-party actions (`@main`/`@v1` instead of a SHA), `permissions: write-all`, secrets echoed |
| CI secrets | Variable groups (`az pipelines variable-group list`, values hidden): names only | `gh secret list`, `gh variable list` (names only) |
| Who has access | Project/repo security namespaces | `gh api repos/{o}/{r}/collaborators`, org members and outside collaborators |

A finding the platform already raised and nobody triaged is still worth reporting. Note its age.

## Fix workflow
| | Azure DevOps | GitHub |
|---|---|---|
| Branch flow | Recent completed PRs: `az repos pr list --status completed --top 10` | `gh pr list -R <o>/<r> --state merged --limit 10 --json baseRefName` |
| Duplicates? | `az repos pr list --status active` | `gh pr list --state open` |
| Push | Token header (above) | Normal `git push` (gh credential helper); forks only if no write access |
| Open PR | `az repos pr create --source-branch … --target-branch … --title … --description … [--work-items <id>]` | `gh pr create -R <o>/<r> --base … --head … --title … --body-file …` (link issues with `Fixes #n` only if the user wants auto-close) |
| Description limit | 4,000 characters | ~65k characters |
| Link items | `--work-items` | Issue references in the body |
| Checks after opening | `az repos pr policy list --id <pr>` / pipeline runs on `refs/pull/<id>/merge` | `gh pr checks <n>` |

Never merge, never push tags or releases, never change branch protection, secrets or settings.
