# OSS contribution tracking

Upstream: https://github.com/zulip/zulip

Tracking only; never merge this branch or base contribution PRs on it.

## Rules
- Verify upstream contribution and AI policies, instructions, PR template, CI and historical rejected PRs. Disclose AI assistance truthfully; respect assignment and approval rules.
- Select open, unassigned issues regardless of author association, without active competing PRs or claimed work; check timelines, comments, linked PRs and current code. Recheck before submission.
- One active upstream PR per organization. Independently base fixes on current upstream target; no stacked PRs. Minimal cohesive change with regression tests, no unrelated refactoring.
- Reproduce, run relevant tests and check fork CI without adding secrets. Record exact SHAs, commands, results and limitations. Do not claim unrun checks passed or submit if validation cannot be established.
- Review diff for scope, compatibility, style, test quality and security. Leave approval/merge to maintainers. Monitor own PR comments and CI and address substantive feedback; do not spam.
- Record issue selection, exclusions, PR links, reviews, CI, blockers and next steps here; no secrets or private details. Pursue an interview through appropriate hiring channels after accepted work.

## Log
- 2026-12-04: Upstream parent verified; tracking initialized. No new contribution submitted.

## 2026-12-04 — initial screening
- Initial open unassigned issue search identified member-authored #40597, #40595, #40594, and others. Review current AI and contributor policies, claimed work and testing requirements before considering any implementation.
- No implementation or PR submitted; initial scan only.

## 2026-12-04 — revised workflow
- User removed the maintainer-authorship eligibility restriction; all issue authors may qualify. Repository-specific approval, no duplicate/claimed work, independent PR base, tests and CI gates remain unchanged.
- The hourly schedule is read-only PR status notification; no repository writes, implementation, CI triggers, reviews or tracking updates from the schedule. Implementation, validation and PR creation are separate interactive work.

## 2026-12-04 — cycle 77
- #39179: open/unassigned at previous scan; issue timeline has no linked PRs. Exact-number PR search empty; related search found merged #37583 (fixes failure logging, not backoff). Current zerver/worker/missedmessage_mobile_notifications.py consumes registration and notification events via the same retry_event; zerver/lib/queue.py increments failed_tries and immediately republishes up to MAX_REQUEST_RETRIES=3. Existing zerver/tests/test_queue_worker.py expects 4 calls for each event. A longer retry/backoff needs registration-specific delayed requeue semantics; avoid blocking shared worker or changing normal notification retry behavior. Must read linked community design discussion before choosing policy. No actual runtime reproduction or test run. AGENTS.md and contributor guide require personal understanding/testing by contributor, lint and relevant tests before commits; local git ls-remote failed DNS. No implementation or upstream submission; hold until prerequisites met.
- #35084: search returned related #34990 (linked discussion); low priority per issue, not approved. #35536: no exact-number PR results, depends on Starlight title/sidebar support and linked community design discussion. Not selected.
- Account inventory refreshed (23 accessible repos, no new names); Optics #1603 remains open at 0810a9b. Schedule untouched.

## 2026-12-05 — interactive eligibility verification
- Parent confirmed zulip/zulip, default main. #40624 email MIME body selection: prior assignee unassigned due to inactivity, two other contributors explicitly requested work and discussed priority. Do not overlap. #40884 OIDC invalid provider: zulipbot explicitly rejected a contributor claim because help wanted label absent; maintainer requested expected behavior. #40852 SCIM logging: previous PR closed per discussion, other contributor requested work, help wanted still required. #40261 Patreon integration: rejected claim without help wanted; maintainer directed design/decision to community thread, another contributor proposed implementation. Exclude until eligible and coordinated.
- Actual help wanted/unassigned search returned 17 issues; inspected timeline of #24044, #29028, #8170: each has competing recent claim or ongoing contributor discussion; #8170 has earlier PR #38501. No independent candidate selected, no source patch or CI run. Direct git DNS resolution remains blocked; no automatic engineering task used.

## 2026-12-05 — interactive help-wanted recheck
- Verified direct upstream zulip/zulip, main a33a3a58753c403ebdc16a9bccdd30c64e17ce90. Search yielded 17 open unassigned help-wanted issues. Reviewed issue histories: #34985 cites active #37967; #16040 cites #37194 under review; #38839 has contributor handoff and #40137; #29469 previous #30225 and later claimed PR; #33276 competing claims and dependency #30644; #23380 multiple claims, broad scope; #14991 contributor coordination on generated uploads. Some timelines reached 100-event page cap, so not complete histories; do not assume latest ownership from those excerpts alone.
- #19278 rate limiting: current send_to_push_bouncer treats 429 as generic 4xx; existing open #40792 addresses it, prior #39617 closed. #33267 open #35400 and closed #40220; #10744 open #16899/#38908; #158 open #40044; #34006 open #38105. Exclude duplicates. AGENTS.md requires native lint/tests before commit, personal contributor understanding/testing, [ai] title, and no AI-generated community posts. No issue claim or production changes; no native tests; no upstream PR. No implementation automation.
