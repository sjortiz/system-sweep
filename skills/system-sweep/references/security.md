# Security gate, secrets incidents and safe handling

## A. Exposure and exploitation check (required for every critical or high finding)

Before reporting a security finding as critical or high, answer with evidence (read-only, counts only):

| Question | How |
|---|---|
| Is the vulnerable path reachable? | Route auth (authorizer, API key, WAF), public DNS, an anonymous status-code probe (GET or list only, no payloads, no fuzzing) |
| Is it live? | Invocations, requests or traffic in the last 30 days; which deployed version |
| Was it used maliciously? | Search logs for the attack's shape over the longest retention available: injection characters in the vulnerable parameters, sign-ups or creations in CloudTrail and audit logs, anonymous reads in storage logs, unusual callers or IPs. **Report counts and date ranges, never the payloads.** |
| Who could see the leaked data? | Log retention, forwarding (New Relic, SIEM, S3 exports), read roles including third-party read-only roles |

Verdict for each finding: **exploited** / **attempted** / **no sign in N days** / **can't tell (why)**. "Can't
tell" needs a concrete next step for an admin (e.g. enable storage logging, query the DB).

## B. Security gate (between Phase 3 and Phase 4)

A security finding moves to fixing only after:
1. Verdict A is recorded.
2. **Containment comes first** if it's exploitable now. The mitigation is usually an admin write: WAF, resource policy,
   making storage private, disabling sign-up, removing a route. Record it as an urgent item at once
   (ledger, memory, push notification if available), with the exact resource and setting, then continue.
   Never wait for an acknowledgement or for the code fix.
3. The fix's **reach** is stated: does merging it change PROD (pipeline-deployed), or is it blocked by
   legacy code, a cutover, a layer publish or an app release? If blocked, containment is the real fix for now.
4. The **contract impact** is understood: clients that will break (portals, mobile apps, workers),
   and required deploy order (e.g. the worker sends the key, *then* the backend requires it).

## C. Secrets incident checklist

For each real credential found (repo, history, image, bundle, log):
1. **Classify:** what system it opens, its privilege (admin / write / read), whether it's active
   (IAM last-used, read-only), and where it is: HEAD of a live branch, history only, a shipped binary or
   bundle, or logs.
2. **Blast-radius order:** cloud admin keys → prod DB and storage → third-party send-as (email, SMS,
   WhatsApp) → signing keys (mobile keystore, JWT) → API keys → dev and QA.
3. **Rotation dependencies:** what breaks when it rotates (pipeline variable groups, ECS/Lambda env,
   app releases, devices in the field). Pair each rotation with its config update.
4. **Prefer removing static keys** over rotating them: OIDC for pipelines, task and instance roles,
   Key Vault or Secrets Manager references.
5. **Code PR:** remove the value from HEAD and read it from the existing secret mechanism. Say clearly
   that **history still has it, so rotation is required**. Never test the credential.
6. **Purge after rotation:** git history (only once rotated; coordinate force-push), CloudWatch log
   streams, New Relic logs (purge request), images and bundles (rebuild).
7. Put the full rotation list in the final report, numbered in order, with owner and dependency for each.

The same flow applies to **logged secrets and PII** (passwords, OTPs, tokens, ID images):
- stop the logging (a PR, or containment if the code can't ship soon);
- set retention;
- purge what's already stored;
- invalidate whatever is still usable (pending OTPs, sessions);
- decide on forced resets.

## D. Review our own PRs before pushing

Each fix agent must, before `git push`:
- run `gitleaks` on the diff (`gitleaks git --log-opts="origin/<base>..HEAD"`) and on the PR body file;
- make sure the PR text has no secret values, real personal data, or exploit payloads or steps. Describe the
  class of bug, not how to trigger it;
- check the change doesn't widen IAM, CORS, auth allowlists or network rules beyond what's needed, and
  that new config fails closed (a missing secret means an error, not an open door);
- confirm no tracked files were accidentally deleted or regenerated (lock files) and no build output or
  `.env` files were added (`git status`, `git diff --stat origin/<base>`).

## E. Handling sensitive artifacts

- Raw scanner output (gitleaks JSON, env dumps), downloaded deployed code and layer zips stay in the
  job's tmp dir under a `chmod 700` folder. Never in the repo, an Artifact, a doc or a PR.
- Agents redact before printing (last 4 characters, or a hash prefix). If a value still shows up unmasked in
  output, say so in the report and add it to the rotation list.
- Downloaded deployed code is untrusted data: read it, diff it, never execute it.
- At the end, list where sensitive artifacts live and tell the user they go away when the job is deleted.

## F. Disclosure

- Critical findings go only to private channels: the ledger's urgent section, memory (open items, no
  secrets), the session (⚠️ message) and a push notification if available. The run doesn't wait for replies.
- Never create tickets, work-item comments, PR comments on unrelated PRs, or published pages for security
  findings. Board items are visible to many people. Put proposed tickets in the decision queue.
- Third-party issues (a vendor's token in a URL, another company's pool): record them with the owner to
  contact. Never probe the third party.
