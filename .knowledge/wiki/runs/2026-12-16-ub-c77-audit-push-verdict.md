---
name: 2026-12-16-ub-c77-audit-push-verdict
description: Making main's push and pull request runs share one audit verdict (tracker ub-c77) — the pinned rustsec/audit-check action rethrew its refused check-run write on push only, so every main push run since 2026-11-17 had a red audit on a warning-only lock; the job now installs cargo-audit 0.23.0 with --locked and runs a plain cargo audit, a D59 amendment dated 2026-11-23 corrects the clause (1) premise with new d59 rows that pin the job block and fail closed, a scratch-branch push run printed the same normalised audit output as the pull request run, and the report corrects ub-9ov's lesson that the action fails only on critical advisories.
type: run
date: 2026-12-16
branch: ub-c77-audit-push-verdict
pr: '490'
issues: [ub-c77]
---

# Run — one audit verdict for push and pull request on main (ub-c77)

## Context

Issue `ub-c77` (bug, P2, `discovered-from` `ub-c0t`, blocked by `ub-itl`) fixes the `audit` job of
`ci.yml` on both maintained lines. This report covers the main line.

| Fact | Value |
|---|---|
| Branch | `ub-c77-audit-push-verdict`, in the isolated worktree `../unblock-c77` |
| Base | `origin/main` at `f5ddffacc69bd88eb27f3fda01dc042b35a01111`, the landed tip of ub-itl's main pull request |
| Pull request | #490, opened as a draft on 2026-12-16 |
| Verify head | `537c28811381800e5955346615626b116f53265e` |
| Sibling line | release/v1.0.x, branch `ub-c77-v1-0-x-audit-push-verdict`, base `ed98692d`, PR #491 |
| Sibling report | `2026-12-16-ub-c77-v1-0-x-audit-push-verdict`, whose main copy a later commit on this branch adds |

The team had one implementer per line, three lenses at each design Review round (CI, claims and
spec, delivery and process), three plan writers for plans v2.3 and v2.4 (claims, proof and
delivery), three Verify lenses per line (CI and supply chain, claims and spec, security), the
Track agents and the coordinator. The phases are tracker comments on `ub-c77`.

| Comment | Phase |
|---|---|
| 536 | Understand map, merged from three lenses |
| 537 | Decide, Miguel's rulings on the Understand forks |
| 538, 539 | plan v1 |
| 540 | Miguel's rulings on the plan v1 forks |
| 541 to 543, 544 | design Review round 1, then Miguel's rulings |
| 545 | Miguel's rulings on plan v2, which was not posted to the tracker |
| 546 to 548 | plan v2.1 |
| 549 | the pre-flight stop of 2026-12-14, after which ub-itl bumped both locks and ub-itl comment 551, item 9 ruled the re-pin |
| 561 to 563 | plan v2.2, re-pinned to `f5ddffac` and `ed98692d` |
| 564 to 566, 567 | design Review round 2, then the coordinator verdict |
| 568 | Miguel's round 2 rulings |
| 569 to 573 | plan v2.3 |
| 574 to 576, 577 | design Review round 3, then the coordinator verdict |
| 578 | Miguel's round 3 rulings |
| 579 to 584 | plan v2.4 |
| 585 to 587, 588 | the closing check of plan v2.4, then the coordinator verdict |
| 589, 590 | Implement, main and 1.0 |
| 591, 592, 593 | the push proof, main and 1.0, then the clean-up of both scratch branches |
| 594 to 596, 597 | Verify, the three lens reports, then the coordinator verdict |

This report is the Track phase. Miguel approved three departures from `docs/PROCESS.md`.

- A scratch push branch per line gave a real `push` run before merge (ruling 537 item 5). It
  departs from `PROCESS.md:188`, where CI runs only on a pull request or on a push to `main`.
- Implement wrote the final commit subjects and bodies (ruling 540 item 7), so the proof and
  Verify certified the commits that land. It departs from the Track re-cut of `PROCESS.md:190`.
- The coordinator opened both draft pull requests from its own tool shell, where the pr-create
  hook does not run (ruling 568 item 4). It departs from the hard enforcement of
  `PROCESS.md:235`. The same ruling keeps ub-odd as the durable fix.

No job of pull request run 49791515341 or of scratch push run 49791560026 lost its runner
(comments 591 and 594), so no re-run was made up to Verify. No certified commit message changed
between Verify and Track, and on 2026-12-16 `origin/main` was still at `f5ddffac`, so the base did
not move before Track.

Main merges first, then release/v1.0.x (ruling 537 item 9). ub-1k3 edits the same claims script,
so it rebases onto ub-c77 (ruling 537 item 4).

## What & why

### The mechanism

Until this change the `audit` job ran `rustsec/audit-check` at `69366f33` (v2.0.0). On any
finding the action tried to create a check run. The workflow grants `contents: read`, so the
create was refused with a 403. The action caught that error and forgave it only when
`GITHUB_HEAD_REF` was set, which is true on every `pull_request` run and false on `push`. On a
pull request run it then failed only on a critical advisory. On a push run it rethrew the error,
so any warning turned `audit` red. The Understand lenses read this in the action's source
(comment 536), and the Verify security lens read it again at that SHA (comment 596).

### The history

The dated chrono ignore for RUSTSEC-2026-0543 (`4c1152d3`) reached main on 2026-11-17 in the push
whose tip is `469d7041`. Every `ci.yml` push run of main from then on audited a lock with one
warning, the chrono notice, and no vulnerability. The `audit` job failed on every `ci.yml` push
run of main from 44107723526 (`469d7041`) to 49513923969 (`f5ddffac`), and it was the only failed
job in each. The Understand map read these runs up to `d2e9926d` (comment 536).
The claims lens of design Review round 2 (comment 565) and the Verify claims lens (comment 595)
read all ten. A pull request run on the same warning-only lock stayed green. Pull request run
45184853598 passed `audit`, and push run 45188279526 on `main` failed it 20 minutes later (claims
lens, comment 565).

### The premise and its amendment

PRD D59 clause (1) said that `cargo audit` needed no change. That held for the CLI, not for the
action the job ran. Commit 1 adds the `[D59 amendment, 2026-11-23]` to the D59 row
(`docs/PRD.md:149`, still one physical line). The amendment date is the day of Miguel's ruling
(ruling 540 item 10). The amendment states the fix. The job installs cargo-audit 0.23.0 with
`--locked`, then runs a plain `cargo audit`, with no `--ignore` and no `-D` flag.

Miguel chose the plain CLI over granting `checks: write` (ruling 537 item 1). The Understand map
weighed both (comment 536). With `checks: write`, a failure of the Checks API would still turn
push red and leave pull requests green. That option would also hand a write scope to an action
whose newest release on 2026-11-23 was v2.0.0 of 2024-09-23, and it would keep the action's
deprecated Node 20 runtime. On 2026-11-23 the action's issue #28, which reports this error, was
open, and issue #54 had been closed as not planned (comment 536).

The replaced action ran `cargo install cargo-audit` with no version and no `--locked`. The new
step pins 0.23.0 and builds it from the lock that the `.crate` ships. On main the step carries no
`--ignore`, because N20 forbids any CI workflow to pass an advisory ignore to the audit or deny
step, and the one dated ignore stays in `deny.toml`. Without `-D`, cargo-audit exits 1 on a
vulnerability that is not informational and exits 0 when the only findings are warnings, on every
event. A failure to fetch the advisory database exits 1 on both events (CI lens and security lens,
comments 594 and 596).

### The new d59 rows

`scripts/checks/d59-rmcp3-claims.sh` gains these rows.

| Row | What it checks | Commit |
|---|---|---|
| Q299 | the amendment is in the D59 row | 1 |
| N21 | `.cargo/audit.toml` holds no non-comment line, where a TOML comment is a line whose first non-blank character is `#` | 1 |
| N22, N23 | no `if:` and no `continue-on-error` on the `audit` job or any of its steps | 1 |
| P9 | exactly one plain `cargo audit` step line in the job | 2 |
| P10 | exactly one `cargo install cargo-audit --version 0.23.0 --locked` line | 2 |
| P11, P12 | exactly one line that runs cargo audit in any spelling, and exactly one that runs cargo install | 2 |
| N24 | the job does not use `rustsec/audit-check` | 2 |
| Q300 | every `uses:` line of the job names `actions/checkout`, `dtolnay/rust-toolchain` or `Swatinem/rust-cache` | 2 |
| Q301 | every non-comment line of the job is one of the lines the job is made of | 2 |
| N25 | no non-comment line of `ci.yml` names `rustsec/audit-check` in any letter case, and none carries a YAML `\x`, `\u` or `\U` escape that could spell it | 2 |

The block rows read only the `audit` job's lines in `ci.yml`. The block code fails closed (rulings
545 and 578). An `awk`, `grep` or `git grep` stage that exits above 1, a missing header, a job key
written twice in any of its spellings, or an empty block makes the script exit 2. The script reads
these lines as text, not as parsed YAML (ruling 578 item 1), so a bypass that needs a YAML form
which actionlint accepts and no row reads is a recorded limit. The floors move from P 8, N 20 and
Q 298 at the base to P 12, N 25 and Q 301 at commit 2.

### The drift fixed in the same change

- Comment 419, not 420, is Miguel's chrono ruling. The PRD clause (1) header, the `deny.toml`
  comment and the Q291 reason now cite 419.
- Neither `audit` nor `deny` is a required status check. The word "required" leaves 10 phrases
  about them on main, and the 1.0 pull request removes 11 on its line (ruling 545 item 1).
- The script header, the ci-cd section 2.1 paragraph and the `ci.yml` doc-lint comment no longer
  count the negative rows. The paragraph names every d59 row it had missed.

The green-push precondition of main's `RELEASING.md` is unchanged (ruling 537 item 6). With this
fix, a red `audit` on a push run again means a vulnerability or a failed fetch of the advisory
database.

## Outcome

### Commits

The list names PR-branch commits, because "Rebase and merge" rewrites every SHA on landing.

1. `aa069d9d` is `docs(d59): correct the clause (1) cargo audit premise, forbid .cargo/audit.toml
   lines and audit job gates, drop "required" (ub-c77)`. It touches 8 files, +129 −27.
2. `537c2881` is `ci(audit): run cargo-audit 0.23.0 as a plain step so push and pull_request share
   one verdict (ub-c77)`. It touches `ci.yml` and the d59 script, +50 −7.
3. `chore(tracker): re-export the record for ub-c77 Track` touches `.unblock/issues.jsonl` only.
4. `docs(wiki): run-report for the audit push verdict on main (ub-c77)` adds this report and its
   wiki index line.

A later commit by the coordinator adds the main copy of the 1.0 report (ruling 540 item 4).
Commits 1 and 2 are the commits that Implement made and Verify certified. Neither changed between
Implement and Track.

The implementer and the coordinator recorded these facts of commits 1 and 2 (comment 589). The
blob ids and diffstats equal the plan's. The PRD D59 row is 57,565 characters and 57,713 bytes,
with the amendment once. At commit 2 the d59 script has 711 lines. In `ci.yml` the `audit:` block
is lines 642 to 661, with the install at 659 and the run step at 660, and the file has no
`secrets.` reference left. The Verify claims lens re-measured every one of these values (comment
595).

### Lints and claims at every commit

- At commits 1 and 2 the implementer measured 16 of 16 claims scripts green under `env -i
  PATH=/usr/bin:/bin`, with no `regex parse error`, d59 green under `/bin/dash`, `doc-lint OK: 19
  docs, 6 classes clean`, `knowledge-lint OK: 108 pages, 6 checks clean`, verify-pins and
  actionlint (comment 589). The Verify claims lens measured the same in its own archive trees
  except actionlint, which the CI lens ran at commit 2 (comments 595 and 594).
- At commit 3 the Track agent measured `knowledge-lint OK: 108 pages, 6 checks clean`, and with
  this report added, `knowledge-lint OK: 109 pages, 6 checks clean`. Track ran knowledge-lint,
  doc-lint and the 16 claims scripts at every commit of the branch, and the run-report gate at its
  head.

### The push proof

The proof coordinator compared the pull request run of the Verify head with a real `push` run of
the same content (comment 591). The scratch tip `241cb4e4` on `ub-c77-push-proof` changed only
`ci.yml:47`, which added the scratch branch to `on.push.branches`. The Verify CI lens redid all
five checks from the API in two shells and got the same values (comment 594).

| Value | Pull request run | Scratch push run |
|---|---|---|
| Run, attempt | 49791515341, 1 | 49791560026, 1 |
| Event | `pull_request` | `push` |
| Commit checked out | merge commit `e96e3416`, parents `f5ddffac` and `537c2881` | `241cb4e4` |
| `Cargo.lock` blob | `10a111aaf4791d6fce6bfdbd76049714f521b3ce` | the same |
| `audit` job | 153400058418 | 153400204471 |
| Install | ``Installed package `cargo-audit v0.23.0` `` | the same |
| Advisories loaded | 1651 | 1651 |
| Database fetch time | `T1=2026-12-16T12:03:45.2727181Z` | `T2=2026-12-16T12:05:36.0954257Z` |
| `audit` conclusion | `success` | `success` |

- No advisory-db commit landed between `T1` and `T2`. The CI lens found the database's `main` tip
  at `6ec1da01` for all five audit jobs of both lines (comment 594).
- The `audit:` block (20 lines) and the workflow header (59 lines) are equal between the two
  commits. `rust-toolchain.toml` and `.cargo/` do not differ.
- The `cargo audit` step exited 0 in both jobs. Both normalised logs hold the same 14 lines, and
  their `diff` prints nothing. They show the scan of 390 crate dependencies, `warning: 1 allowed
  warning found` and the chrono block (`chrono` 0.4.45, `unmaintained`, RUSTSEC-2026-0543).
- Neither log holds a line of the old action (`Resource not accessible by integration`, `Unable to
  publish audit check`, `Node.js 20`).
- The coordinator cancelled the scratch run after its `audit` job, as planned. The scratch branch
  and its caches were deleted afterwards (comment 593). The Verify CI and security lenses found
  the branch and its caches gone and the scratch commit absent from the PR branch (comments 594
  and 596).

### CI of the Verify head

Pull request run 49791515341 on `537c2881`, attempt 1, ran 20 jobs. The proof coordinator
(comment 591) and the three Verify lenses (comments 594 to 596) read it.

| Job | Conclusion |
|---|---|
| `test (workspace)`, `toolchain`, `rate-limit`, `storage testkit`, `bench-gate`, `windows-check`, `scale`, `snapshots`, `fmt`, `clippy (pedantic)`, `layering`, `doc-lint`, `no-network`, `stress-integrity`, `verify-pins`, `deny`, `feature-matrix` and the macOS exclusivity job | `success` |
| `audit`, job 153400058418, read in its raw log | `success` |
| `run-report-gate`, job 153400058059 | `failure`, the expected pending state |

The `run-report-gate` job printed `always-substantive path: .github/workflows/ci.yml`, then the
`BLOCKED` line, because the report and the export belong to Track. The coordinator recorded the
same gate output locally at Implement (comment 589). No job of this run lost its runner. `audit`
and `deny` are not required checks on main.

### Local runs and the mutant table

- cargo-audit 0.23.0, built `--locked` under the cargo wrapper, exits 0 on main's lock. It reads
  1651 advisories at advisory-db `6ec1da01`, scans 390 crate dependencies, prints the chrono
  RUSTSEC-2026-0543 block and `warning: 1 allowed warning found`. The implementer measured this
  (comment 589), and the CI and security lenses repeated it (comments 594 and 596).
- The security lens pointed cargo-audit at an unreachable database URL. It printed `error:
  couldn't fetch advisory database` and exited 1 (comment 596).
- The implementer ran the 13 non-vacuity controls of plan 3.6 on a commit-2 archive tree (comment
  589). The five ruled mutants turn the script red, and so do an ignore in `.cargo/audit.toml`
  (N21), the amendment removed (Q299), a `taiki-e/install-action` step (Q300), a `needs:` key
  (Q301) and a second job that runs or escapes the action name (N25). A broken `awk` and a
  swallowed job header each exit 2.
- The Verify claims lens re-ran the 134 controls of plan 11.2 on main trees of commit 2, commit 1
  and the base, as the table places them. Every exit code, row and line number it checked matched
  the plan, and it approximated the two v2.3 controls (comment 595).

### cargo-audit 0.23.0

These facts are recorded and not enforced. No claims row and no checksum step checks them,
because either would change the install line that ruling 537 item 2 fixed. `cargo install`
checks the `.crate` against the index `cksum` itself.

| Fact | Value |
|---|---|
| `cksum` (SHA-256 of the `.crate`) | `956f85aedfb64db887ec38466f982fc2b1ae55de726d4a12f2fddd5b812c6446` |
| Yanked | no |
| `rust_version` | 1.88, at or below the pinned 1.96.0 |
| Newest release on 2026-12-16 | 0.23.0, published 2026-11-10 |
| Shipped `Cargo.lock` | 363 packages, 362 of them checksummed |

The implementer re-read these from crates.io on 2026-12-16 (comment 589). The CI lens and the
security lens read them again, and both found that the SHA-256 of the downloaded `.crate` equals
the `cksum` (comments 594 and 596). The one package without a checksum is cargo-audit itself
(security lens).

### Gate verdicts

| Gate | Lens | Verdict | Counts as the lens gave them |
|---|---|---|---|
| design Review round 1 (plan v1) | CI | REVISE | 1 blocker, 7 minor (comment 541) |
| | claims | REVISE | 3 major, 3 minor (comment 542) |
| | delivery | REVISE | 6 major, 10 minor (comment 543) |
| design Review round 2 (plan v2.2) | CI | REVISE | 1 blocker, 3 must-fix, 3 nits (comment 564) |
| | claims and spec | REVISE | 2 blockers, 3 must-fix, 4 nits (comment 565) |
| | delivery and process | REVISE | 12 must-fix, 2 nits (comment 566) |
| design Review round 3 (plan v2.3) | CI | REVISE | 1 blocker, 1 must-fix, 3 nits (comment 574) |
| | claims and spec | REVISE | 3 must-fix, 3 nits (comment 575) |
| | delivery and process | REVISE | 3 must-fix, 4 nits (comment 576) |
| closing check (plan v2.4) | CI | PASS | 5 of 5 round 3 findings fixed (comment 585) |
| | claims and spec | PASS | 6 of 6 round 3 findings fixed (comment 586) |
| | delivery and process | FAIL on one value, then PASS | 7 of 7 round 3 findings fixed, 1 stale row count corrected (comment 587) |
| Verify, main | CI and supply chain | PASS WITH NOTES | 0 must-fix (comment 594) |
| | claims and spec | PASS WITH NOTES | 0 must-fix (comment 595) |
| | security | PASS WITH NOTES | 0 must-fix (comment 596) |

The coordinator returned REVISE after rounds 2 and 3 (comments 567 and 577), and each time the
forks went to Miguel (comments 568 and 578). Ruling 578 item 2 replaced a fourth adversarial round
with the closing check, which passed (comment 588). The Verify coordinator verdict is PASS on both
lines with 0 must-fix (comment 597).

### After the merge

The push run of the landed tip starts after this report. Its `audit` job, read in its raw log, and
the final-head pull request run are recorded in tracker comments on `ub-c77`.

## Gotchas

- **The ub-9ov lesson was wrong for push runs.** The Gotchas section of
  [2026-11-17-ub-9ov-rmcp3-advisories](2026-11-17-ub-9ov-rmcp3-advisories.md) says that
  audit-check fails only on critical advisories. That held only on a `pull_request` run, where the
  action forgave its refused check-run write and then failed only on a critical advisory. On a
  `push` run it rethrew the refusal on any warning (comment 536). ub-9ov took the lesson from a
  pull request run that went through that fallback (ub-9ov comment 422) and never checked a push
  run (comment 536). Main's push runs went red from `469d7041` on. The ub-9ov report is not edited
  (ruling 537 item 7).
- **The cargo-audit install runs build scripts beside the checkout's token.** `cargo install`
  builds the locked packages of cargo-audit 0.23.0 (363 packages, 362 of them checksummed) and runs
  their build scripts. The checkout step persists the job's read-only token in `.git/config`, and
  the token's scope is `Contents: read` and `Metadata: read` (security lens, comment 596). This is
  unchanged from `snapshots`, which uses the same checkout step.
- **The pinned tool's own lock carries advisories.** The CI lens ran `cargo audit -f` on the
  `Cargo.lock` that cargo-audit 0.23.0 ships (comment 594, finding 1). It exited 1 with 7
  vulnerabilities in serde_json 1.0.151, url 2.5.8, quinn-proto 0.11.18 and quinn-udp 0.5.15, and
  with 14 warnings, four of them yanked crates. Every `audit` install log that the CI lens read
  carries four `warning: package … is yanked` lines. Ruling 537 item 2 fixed the install line, and
  0.23.0 was the newest release on 2026-12-16, so ub-z9y records the re-check for a later release
  (comment 597).
- **The scratch caches evicted the lines' caches.** The two scratch branches saved 3 cache entries
  (1,043,719,142 bytes) on main's and 16 (5,497,660,064 bytes) on the 1.0 one. GitHub then evicted
  older entries. After the clean-up, `gh cache list` counted 6 entries on `refs/heads/main`
  against 14 on 2026-12-15, and 5 on `refs/heads/release/v1.0.x` against 16 (proof coordinator,
  comment 593). Before the clean-up, the four proof `audit` jobs had found no cache and built
  cargo-audit cold in 2m59s to 3m36s, and main's pull request job ran above the plan's estimate of
  2m35s to 3m13s (CI lens, comment 594, finding 3).
- **New advisories stopped the work before Implement began.** On 2026-12-14 the pre-flight found
  three serde_json advisories and the yanked pin-project-lite 0.2.17 on both locks, so `cargo
  audit` exited 1 at both bases (comment 549). ub-itl bumped both locks first, and plan v2.2
  re-pinned to the new bases.
- **`gh run view --log` and the coloured raw log both hid the `audit` output.** Plan v1 read the
  `audit` lines through `gh run view --log`, whose step column read `UNKNOWN STEP` on six of the
  eight latest audit jobs, so the proof could pass on two empty logs (CI lens round 1, comment 541,
  finding 1). Plan v2.2 then took two times out of the raw log with `grep`, where colour codes
  split the text, so both times came out empty (CI lens round 2, comment 564, finding 1). Every log
  read since then decolours the raw job log first and refuses an empty slice (plan 6.4).
- **`flock` exists only in the agents' tool shell.** The coordinator's measurements for plan v2.1
  found every xtask call inside a `#!/bin/bash` script dying on `flock: command not found`
  (comment 546). Plan v2.2's per-commit lint loop still called `flock` inside `git rebase -x`
  (delivery lens round 2, comment 566). Plan v2.3 replaced it with a loop that runs in the tool
  shell.
- **The tool shell's builtin grep, not GNU grep, voids the claims rows.** Plan v1 blamed GNU grep
  for the vacuous negative rows of ub-1k3 (comment 538). Plan v2.1 corrected it (comment 546). The
  agents' builtin grep rejects `COMMENT_LINE_RE` with "unclosed character class", and the rows then
  test nothing. Every recorded claims run in this run used `env -i PATH=/usr/bin:/bin` with
  `/bin/sh`, or `/bin/dash` for d59.

## Glossary

No session-local ids were used in this run.

## Links

- `ub-c77` is this run.
- `ub-c0t` is the url 2.5.9 lock bump that ub-c77 was discovered from.
- `ub-9ov` moved the MCP server to rmcp 3.10 and recorded the lesson that this report corrects.
- `ub-kpe` is the v1.0.3 maintenance patch, and its ruling in comment 446 keeps the two dated
  advisory ignores on release/v1.0.x.
- `ub-4db` tracks the move off chrono, which removes the dated `deny.toml` ignore once rmcp drops
  chrono.
- `ub-1k3` tracks making the claims scripts fail closed on grep errors. It edits the d59 script,
  so ruling 537 item 4 has it rebase onto ub-c77.
- `ub-8f4` is the `bench-gate` noise that can also block the green-push precondition.
- `ub-odd` tracks exempting `gh pr create --draft` from the pr-create run-report hook.
- `ub-z9y` tracks the re-check of the lock that a later cargo-audit release ships.
- PR #490 carries this line, and PR #491 carries the release/v1.0.x line.
- The ub-9ov report is
  [2026-11-17-ub-9ov-rmcp3-advisories](2026-11-17-ub-9ov-rmcp3-advisories.md).
- The main copy of the 1.0 report is
  [2026-12-16-ub-c77-v1-0-x-audit-push-verdict](2026-12-16-ub-c77-v1-0-x-audit-push-verdict.md).
- The upstream issues are https://github.com/rustsec/audit-check/issues/28 and
  https://github.com/rustsec/audit-check/issues/54.
- The key files are `.github/workflows/ci.yml` (the `audit` job),
  `scripts/checks/d59-rmcp3-claims.sh` and the D59 row of `docs/PRD.md`.
