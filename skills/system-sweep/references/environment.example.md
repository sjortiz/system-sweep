# Environment notes (template)

Copy to `environment.md` in this folder (git-ignored) and fill it in. The skill reads it at the start
of every run and updates it in Phase 0, so later runs start with what earlier runs learned.

## Access map
- Code hosts: <GitHub orgs / Enterprise hosts>, <Azure DevOps orgs and the tenant each lives in>.
  Note TFVC projects and projects you can see but can't read.
- Out of scope: <orgs/projects that belong to other clients or teams>.
- Clouds: <AWS profiles: which are read-only and yours>, <Azure subscriptions>, <GCP projects>.
  Never use: <someone else's profiles, an ambiguous `default`>.
- Observability and paging: <New Relic / Datadog account ids>, <PagerDuty CLI and how to load it>.

## CLI and tool quirks
- <e.g. CLI flags your version rejects; shell differences (BSD vs GNU); auth header patterns>
- <files tools rewrite that must be restored (lock files)>
- <commit author or email policies; PR description limits>
- <private dependencies and how to make tests run locally>

## Structural facts that change how fixes land
- <legacy services still serving PROD that no pipeline deploys; cutovers pending>
- <shared libraries, layers or templates that need a manual publish or tag, and how consumers pin them>
- <branch flow per repo family (dev → qa → main, release/x.y, develop…)>
- <whether PR builds run, and which scans only run after merge>

## Recurring patterns worth hunting first
<add them as runs find them>
