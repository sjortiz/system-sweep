# system-sweep

A Claude Code skill for an **autonomous, multi-agent review-and-fix sweep** across everything
your credentials can reach (GitHub and/or Azure DevOps, AWS, Azure, observability, paging),
or a narrowed scope (orgs, projects, repos, accounts, or one service plus its dependencies).

It runs as a phased pipeline with no human in the loop:

0. **Access discovery:** every code host, org, tenant, TFVC project and cloud account; records what it can't read.
1. **Inventory and mirror:** full-history mirrors; marks live vs legacy code; resolves the scope graph.
2. **Scouts:** parallel read-only hunts on separate angles (code paths, drift and cost, security posture,
   engineering health, CI/CD supply chain, clients, second cloud).
3. **Verify and rank:** cheap first-hand probes before trusting any agent; urgent items flagged right away.
3.5 **Security gate:** exploitation verdicts, containment first, a secrets-incident checklist.
4. **Fix:** one agent per thread, each in its own git worktree, with tests and a security self-review before push.
5. **Coverage loop:** deeper rounds on live high-risk gaps until the stop criteria are met.
6. **Report:** surprises, PR links, a decision queue for humans, rotation and containment lists, coverage map.

Guardrails: read-only on clouds; no merges, deploys, tickets or published pages; secrets and PII
reported as counts only; credentials are never tested; other people's credentials are never used.

## Install

```sh
git clone <this repo> ~/projects/oss/system-sweep
ln -s ~/projects/oss/system-sweep/skills/system-sweep ~/.claude/skills/system-sweep
cp ~/.claude/skills/system-sweep/references/environment.example.md \
   ~/.claude/skills/system-sweep/references/environment.md   # git-ignored; fill in your org's details
```

## Use

```
/system-sweep
/system-sweep orgs=acme-corp focus=security
/system-sweep service=payments-api depth=2 report-only
```

Long unattended runs work well with `/goal /system-sweep …` or a scheduled run.

## Files

- `skills/system-sweep/SKILL.md`: the pipeline
- `references/platforms.md`: GitHub and Azure DevOps commands per phase
- `references/security.md`: exploitation checks, security gate, secrets incidents, PR self-review, artifact handling
- `references/brief-template.md`: the subagent brief
- `references/environment.example.md`: template for your local, org-specific notes

## License

MIT. See [LICENSE](LICENSE).
