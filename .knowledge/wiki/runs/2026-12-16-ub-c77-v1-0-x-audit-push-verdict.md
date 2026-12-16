---
name: 2026-12-16-ub-c77-v1-0-x-audit-push-verdict
description: This run replaces rustsec/audit-check in the release/v1.0.x audit job with a pinned, plain cargo-audit 0.23.0 step that keeps ub-kpe's two dated ignores as --ignore flags (tracker ub-c77, with ub-kpe), so push and pull_request give one verdict on this line; a scratch push run matched the pull request run of the same head, and a red-direction push run without the ignores failed on RUSTSEC-2026-0462.
type: run
date: 2026-12-16
branch: ub-c77-v1-0-x-audit-push-verdict
pr: '491'
issues: [ub-c77]
---

# Run — one audit verdict for push and pull_request on the v1.0.x line (ub-c77, ub-kpe)

## Context

Bug `ub-c77` (P2, discovered from `ub-c0t`) reports that main's push `audit` job is red on a
warning-only lock while pull requests on the same lock stay green. It asks for the same treatment
on release/v1.0.x. This report covers the release/v1.0.x line. The branch is
`ub-c77-v1-0-x-audit-push-verdict`, cut by SHA from `ed98692d`. That commit is the tip that the
ub-itl lock bump left on top of the v1.0.4 release commit `430752ce`. The pull request is #491
against `release/v1.0.x`. The main line is #490 on `f5ddffac`, with its own report
`2026-12-16-ub-c77-audit-push-verdict`. A copy of this report, with only `branch:` and `pr:`
changed, lands on main through #490 (ruling 540 item 4). Main merges first (ruling 537 item 9), and
#491 stays a draft until main's pull request has merged (comment 590). On 2026-12-16 the Track agent
read `origin/release/v1.0.x` at `ed98692d`, so the base did not move before Track.

Every phase ran, and each outcome is a comment on `ub-c77`.

| Phase | Comment |
|---|---|
| Understand map (three lenses, coordinator re-checks) | 536 |
| Decide, Miguel's rulings on the Understand forks | 537 |
| Plan v1 | 538 and 539 |
| Miguel's rulings on the plan v1 forks | 540 |
| Design Review round 1 (three lenses), then Miguel's rulings | 541 to 543, then 544 |
| Plan v2, not posted to the tracker, and Miguel's rulings on it | 545 |
| Plan v2.1 | 546 to 548 |
| Pre-flight stop before Implement, because new advisories needed the ub-itl lock bump first; the re-pin was ruled in ub-itl comment 551, item 9 | 549 |
| Plan v2.2, re-pinned to the bases that ub-itl left | 561 to 563 |
| Design Review round 2, then the coordinator verdict | 564 to 566, then 567 |
| Miguel's round 2 rulings | 568 |
| Plan v2.3 | 569 to 573 |
| Design Review round 3, then the coordinator verdict | 574 to 576, then 577 |
| Miguel's round 3 rulings | 578 |
| Plan v2.4 | 579 to 584 |
| Closing check of plan v2.4 (three lenses), then the coordinator verdict | 585 to 587, then 588 |
| Implement, main line and 1.0 line | 589 and 590 |
| Push proof, main line and 1.0 line (with the red direction) | 591 and 592 |
| Proof clean-up, both lines | 593 |
| Verify, three lens reports, then the coordinator verdict | 594 to 596, then 597 |
| Track | this commit and the Track comment |

The three Understand lenses were the CI and GitHub Actions lens, the spec and claims lens, and the
history and precedent lens. Each design Review round and the closing check had three lenses (CI,
claims and spec, delivery and process). Round 1 went straight to Miguel's rulings (544), and round
2, round 3 and the closing check each ended with a coordinator verdict (567, 577, 588). Three
writers (claims, proof and delivery) wrote plans v2.3 and v2.4 and measured what they wrote. On
this line one implementer, a `task` agent, wrote the two work commits in the worktree
`../unblock-c77-v1.0.x`. The coordinator reviewed them, pushed the branch, opened the draft and ran
the push proof (comments 590 and 592).
The three Verify lenses were CI and supply chain, claims and spec, and security (ruling 540 item
11). A Track agent wrote this commit.

Three approved departures from `docs/PROCESS.md` shaped the run. The citations name main's copy of
that file, because the copy on release/v1.0.x differs. Its `:188` is the heading of section 8, and
it has no Verify-CI draft exception.

- A scratch push branch per line proved the push half of criterion (2) before merge (ruling 537
  item 5). `docs/PROCESS.md:188` on main describes CI as triggered by pull requests and by pushes
  to main. On this line the scratch branch was `ub-c77-v1-0-x-push-proof`. Its tip `71964fb1` added
  the branch's own name to the push trigger, and a second tip `b8f8e040` carried the red direction.
  The coordinator deleted the branch and its caches after the proof (comments 592 and 593).
- Implement wrote the final commits with their final messages (ruling 540 item 7), so the proof and
  Verify certified the commits that land. This replaces the Track re-cut of `docs/PROCESS.md:190`
  on main.
- The coordinator opened both drafts from its own tool shell, where the pr-create hook does not run
  (ruling 568 item 4). This departs from the hard enforcement of `docs/PROCESS.md:235` on main. The
  run-report gate blocks commit 2 by design, because the report belongs to Track.

No job of pull request run 49791638070 or of the scratch push runs 49791693335 and 49793430792 lost
its runner (comments 592 and 594), so no re-run under ruling 568 item 3 was made up to Verify. No
certified commit message changed between Verify and Track.

## What & why

**The defect.** The `audit` job ran `rustsec/audit-check` at `69366f33`, with the token input and
the two dated ignores. The action reports any finding through a check run, and the workflow's
read-only token cannot create one. The action's catch block swallows that refusal only when
`GITHUB_HEAD_REF` is set, which is every `pull_request` run, and rethrows it on `push` (Understand
map, comment 536; security lens, comment 596). When the Understand map was written on 2026-11-23,
main's push `audit` was red on a warning-only lock for that reason (comment 536). This line's
pushes stayed green under the action only because its two ignores left it nothing to report. A new
warning on this lock would have turned push red and left pull requests green.

**The push history.** On 2026-12-16 the Track agent counted the `push` runs of `ci.yml` on
`release/v1.0.x` with read-only `gh api` calls. There were 10 push runs up to 2026-12-16, from run
44494548224 on 2026-11-19 to run 49559595676 on 2026-12-15. Each run concluded `success`. Two of
them have a second attempt, so there are 12 `audit` jobs across the attempts, and each concluded
`success`. Each of the 12 raw job logs holds "No vulnerabilities were found" and "No warnings were
found".

**The change.** Ruling 537 item 3 gives this line main's mechanism and keeps both ignores as
`--ignore` flags. Commit 2 replaces the action with the cargo-audit CLI, laid out like the
`snapshots` job. It uses the same SHA-pinned `actions/checkout`, `dtolnay/rust-toolchain` on
1.96.0 and `Swatinem/rust-cache`. Then it runs `cargo install cargo-audit --version 0.23.0
--locked` and `cargo audit --ignore RUSTSEC-2026-0462 --ignore RUSTSEC-2026-0543`, with no `-D`
flag. On release/v1.0.x the job is at `ci.yml:576-594`, with the install at `:591`, the ub-kpe
comment at `:592` and the run step at `:593`. The step exits 1 on a vulnerability that is neither
informational nor ignored, and a failure to fetch the advisory database also exits 1. A warning
prints and exits 0. The verdict is the same on push and on pull_request. The token input, the
workflow's only secret reference, is gone, and the permissions are unchanged.

**The two ignores.** RUSTSEC-2026-0462 (rmcp 1.7) is mandatory on this lock. Without it `cargo
audit` exits 1, measured locally by Implement, the CI lens and the security lens, and on the runner
by the red-direction run. RUSTSEC-2026-0543 (chrono unmaintained) stays under ub-kpe's ruling in
comment 446, the two dated 1.0-line ignores. `deny.toml:23-28` on release/v1.0.x holds the same two
ids and cites only that comment, and this run leaves it unchanged.

**The install.** The replaced action installed cargo-audit unpinned. It ran `cargo install
cargo-audit` with no `--version` and no `--locked` (security lens, read at the action's SHA). The
Track agent found that command in the raw log of `audit` job 152595353856 of push run 49559595676,
which installed cargo-audit 0.23.0. The new step pins 0.23.0 with `--locked`. On 2026-12-16 the
crates.io index gave 0.23.0 the `cksum`
`956f85aedfb64db887ec38466f982fc2b1ae55de726d4a12f2fddd5b812c6446`, `yanked: false` and
`rust_version` 1.88. Its shipped `Cargo.lock` holds 363 packages, and 362 of them carry a checksum
(CI lens and security lens).

**The docs.** Commit 1 rewords the `audit` and `deny` rows at
`docs/plans/ci-cd-and-distribution.md:38-39` on release/v1.0.x. After it, both rows say that the
dated ignores live in `deny.toml` and in the `audit` job's `--ignore` flags. The `audit` row also
describes the new job and why it replaced the action. Neither `audit` nor `deny` is a required
status check on this line, so commit 1 also makes 11 "required" edits. Ten repeat main's drift
edits at the release/v1.0.x lines: `docs/plans/01-design-spine.md:2040`, `docs/PRD.md:91`, `:141`
(three phrases), `:379` and `:451`, `docs/plans/00-roadmap.md:765` and `:767`, and
`docs/plans/crates/unblock-storage.md:113`. The eleventh is the note on the remote feature leg at
`docs/plans/ci-cd-and-distribution.md:61` on release/v1.0.x. The claims lens replayed every edit
and found each "before" text once at its line (comment 595). This line has no claims row for the
advisory job, so the Verify security lens checked the job's lines by hand against main's rules.

## Outcome

**The commits.** These are pull-request branch SHAs. "Rebase and merge" rewrites them on landing,
and the tracker comments carry the landed tips.

1. `docs(ci-cd): the 1.0 audit job's dated ignores become cargo audit flags; audit and deny are not
   required checks (ub-c77, ub-kpe)` at `942b435a`, 5 files, +11 −11.
2. `ci(audit): run cargo-audit 0.23.0 as a plain step with the two dated ignores on the 1.0 line
   (ub-c77, ub-kpe)` at `94b316d1`, 1 file, +11 −4. Verify read this head.
3. `chore(tracker): land the ub-c77 run-report and re-export the record on the 1.0 line (ub-c77,
   ub-kpe)`. It carries this report, its index line and the whole-tracker re-export. Outside
   `.knowledge/` and `.unblock/` its tree equals the tree of `94b316d1`.

Both work commits are signed, and each message equals its plan text byte for byte (Implement,
comment 590; claims lens, comment 595). Neither commit changed between Implement and Track.

**Local checks on the work commits.** Each row holds at commit 1 and at commit 2 unless it names
one commit.

| Check | Result | Who ran it |
|---|---|---|
| the 12 `scripts/checks/*.sh` under `/bin/sh` with the system grep | 12/12 exit 0, no `regex parse error` line | Implement, claims lens |
| `cargo xtask doc-lint` | `doc-lint OK: 19 docs, 6 classes clean` | Implement, claims lens |
| `cargo xtask knowledge-lint` | `knowledge-lint OK: 95 pages, 6 checks clean` | Implement, claims lens |
| `cargo xtask verify-pins` | `verify-pins OK: 5 workflow file(s), all third-party uses: SHA-pinned` | Implement, claims lens; CI lens at commit 2 |
| `actionlint -shellcheck= .github/workflows/ci.yml` | exit 0 | Implement; CI lens at commit 2 |
| cargo-audit 0.23.0 with the two ignores, at commit 2 | exit 0, 381 crate dependencies, nothing after the header lines | Implement, CI lens, security lens |
| plain `cargo audit`, at commit 2 | exit 1, RUSTSEC-2026-0462 on rmcp 1.7.0 the only vulnerability, the chrono advisory a warning | Implement, CI lens, security lens |

On the Track tree, with this report, its index line and the re-export in place, the Track agent ran
the 12 claims scripts (12/12 exit 0, no `regex parse error` line), `doc-lint` (`doc-lint OK: 19
docs, 6 classes clean`) and `knowledge-lint` (`knowledge-lint OK: 96 pages, 6 checks clean`). The
run-report gate against `origin/release/v1.0.x` passed and named this report. The re-export brings
`ub-c77` comments 561 to 597, `ub-itl` comments 557 to 560 with its close, and the new follow-up
`ub-z9y` onto this line.

**One head, two events.** The coordinator ran the proof (comment 592), and the CI lens re-measured
every value (comment 594).

| Item | Pull request run | Scratch push run |
|---|---|---|
| Run, attempt | 49791638070, 1 | 49791693335, 1 |
| Event | `pull_request` | `push` |
| Commit checked out | merge commit `22147c5c`, parents `ed98692d` and `94b316d1` | scratch tip `71964fb1` |
| `audit` job | 153400458439, `success` | 153400643433, `success` |
| `Cargo.lock` blob | `003e51ef` | `003e51ef` |
| Install | ``Installed package `cargo-audit v0.23.0` `` | the same |
| Advisories loaded | 1651 | 1651 |
| Scan | 381 crate dependencies, no finding after the header lines | the same |

The `audit` job block (19 lines) and the workflow header (60 lines) are equal between the merge
commit and the scratch tip. No advisory-db commit landed between `T1=2026-12-16T12:07:13.0352944Z`
and `T2=2026-12-16T12:09:07.9313955Z`. The normalised logs are 4 lines each, and their diff is
empty. Neither log holds a line of the old action.

**The red direction.** The scratch tip `b8f8e040` changed `ci.yml:593` on release/v1.0.x to the
plain `cargo audit`. Apart from comments, its job is then main's job byte for byte. Its push run
49793430792 ran `audit` job 153406609375, which concluded `failure` with `error: 1 vulnerability
found!` on RUSTSEC-2026-0462 (rmcp 1.7.0, severity 6.5, medium). The chrono RUSTSEC-2026-0543
block printed as `warning: 1 allowed warning found`. The last line of the step's normalised log is
`##[error]Process completed with exit code 1.`. The coordinator cancelled the run after the job
failed (comment 592), and the CI lens re-measured the job (comment 594).

**CI of the Verify head.** Pull request run 49791638070 ran on `94b316d1`, attempt 1. The
coordinator read it (comment 592), and each Verify lens read it again. No job lost its runner.

| Job | Job id | Conclusion |
|---|---|---|
| `audit` | 153400458439 | `success` |
| `bench-gate` | 153400458940 | `success` |
| `clippy` | 153400457750 | `success` |
| `deny` | 153400459491 | `success` |
| `doc-lint` | 153400458811 | `success` |
| the macOS exclusivity check | 153400458277 | `success` |
| `feature-matrix` | 153400458077 | `success` |
| `fmt` | 153400458492 | `success` |
| `layering` | 153400458689 | `success` |
| `no-network` | 153400458774 | `success` |
| `rate-limit` | 153400458475 | `success` |
| `run-report-gate` | 153400458685 | `failure`, the expected pending state |
| `scale` | 153400458658 | `success` |
| `snapshots` | 153400458783 | `success` |
| `storage testkit` | 153400458091 | `success` |
| `stress-integrity` | 153400459016 | `success` |
| `test` | 153400458385 | `success` |
| `toolchain` | 153400458775 | `success` |
| `verify-pins` | 153400458429 | `success` |
| `windows-check` | 153400458220 | `success` |

`run-report-gate` printed `always-substantive path: .github/workflows/ci.yml` and then the
`BLOCKED` line (CI lens). The run-report and the export belong to Track, so that failure was the
expected pending state at the Verify head. The final head's run comes after this commit, and the
Track comment records it.

**The gate verdicts.** Every round without a pass went to Miguel.

| Gate | Comments | Verdict | Findings |
|---|---|---|---|
| Design Review round 1 | 541 to 543, rulings 544 | REVISE from all three lenses | CI 1 blocker and 7 minor; claims and spec 3 major and 3 minor; delivery and process 6 major and 10 minor |
| Design Review round 2 | 564 to 567, rulings 568 | REVISE | blockers and must-fix: CI 1 and 3; claims and spec 2 and 3; delivery and process 0 and 12 |
| Design Review round 3 | 574 to 577, rulings 578 | REVISE | blockers and must-fix: CI 1 and 1; claims and spec 0 and 3; delivery and process 0 and 3 |
| Closing check of plan v2.4 | 585 to 588 | PASS | CI and claims and spec PASS; delivery and process PASS after one corrected value |
| Verify | 594 to 597 | PASS | each lens PASS WITH NOTES on this line, 0 must-fix |

**The follow-up.** The CI lens found that the lock which cargo-audit 0.23.0 ships carries advisories
(comment 594, finding 1). The follow-up `ub-z9y` records the re-check of the pin when a newer
cargo-audit ships.

## Gotchas

- The main report, `2026-12-16-ub-c77-audit-push-verdict`, corrects the lesson in the Gotchas
  section of the ub-9ov report, `2026-11-17-ub-9ov-rmcp3-advisories`. That lesson said audit-check
  fails only on critical advisories. It held only for pull_request, and on push the action rethrew
  its refusal on any warning. Neither report is on release/v1.0.x, so both are named without a link.
- `RELEASING.md:229-230` on release/v1.0.x asks for a green push CI run on the branch head before a
  release candidate. With the plain step, that push verdict equals the pull request verdict for the
  same lock and advisory database.
- The job name of the macOS exclusivity check carries its D29 clause token. Job lists pasted from
  `gh run view` or `gh pr checks` name that job by description.
- The scratch push runs saved 16 cache entries of 5,497,660,064 bytes on this line's scratch ref.
  The coordinator recorded that the scratch saves pushed the repository over its cache limit and
  that GitHub evicted older entries (comment 593). After the clean-up the coordinator's `gh cache
  list` counted 5 entries on `refs/heads/release/v1.0.x`, against 16 on 2026-12-15. Deleting the
  scratch entries brought no evicted entry back, so later runs on this line can build cold. Both
  proof jobs found no cache and compiled cargo-audit cold in 3m06s and 3m33s (CI lens; job times
  read by the Track agent).
- The CI lens ran `cargo audit -f` on the `Cargo.lock` that cargo-audit 0.23.0 ships. It exited 1
  with 7 vulnerabilities (serde_json 1.0.151, url 2.5.8, quinn-proto 0.11.18 and quinn-udp 0.5.15)
  and 14 warnings, four of them yanked crates (comment 594, finding 1). The CI lens found four
  yanked-package warnings in every `audit` install log. 0.23.0 was the newest release on 2026-12-16,
  and the job holds a read-only token. The follow-up `ub-z9y` records the re-check when a newer
  cargo-audit ships.
- The ub-kpe comment at `ci.yml:592` on release/v1.0.x says the ignores have the same ids and
  reasons as `deny.toml`. The ids are the same, but a `--ignore` flag carries no reason, so the
  reasons live in `deny.toml` only. The plan moved the comment verbatim (security lens, comment 596,
  finding 3; comment 597, note 4).
- On the runner, `error: 1 vulnerability found!` and `warning: 1 allowed warning found` print before
  the advisory blocks, and locally they print after them. It showed in the red-direction job
  153406609375 (CI lens, comment 594, finding 4). A comparison of CI output with local output must
  not assume the order.
- The plan's diffs print 7-character blob ids, and git prints 8 in this repository. The commit-2
  diff (`4ed8eba..dd3c406` in the plan) compares equal only with `--abbrev=7` (claims lens, comment
  595, finding 2; CI lens, comment 594).

## Glossary

No session-local ids were used in this run.

## Links

- `ub-c77` makes the `audit` job give the same verdict on push and on pull_request on both lines
  (this run).
- `ub-kpe` is the v1.0.3 doctor fix on release/v1.0.x, and its ruling in comment 446 dated the two
  ignores that this step keeps.
- `ub-c0t` is the url lock bump from which `ub-c77` was discovered.
- `ub-itl` is the serde_json and pin-project-lite lock bump that came before Implement.
- `ub-z9y` is the follow-up for the advisories in cargo-audit 0.23.0's own lock.
- The pull requests are https://github.com/websublime/unblock/pull/491 (this line) and
  https://github.com/websublime/unblock/pull/490 (`main`).
- The main report is `2026-12-16-ub-c77-audit-push-verdict`, which lands on `main` through #490.
- The key files on release/v1.0.x are `.github/workflows/ci.yml:576-594` (the `audit` job),
  `docs/plans/ci-cd-and-distribution.md:38-39` and `:61`, `deny.toml:23-28` and
  `RELEASING.md:229-230`.
