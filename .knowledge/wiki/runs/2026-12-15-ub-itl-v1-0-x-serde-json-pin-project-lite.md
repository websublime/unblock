---
name: 2026-12-15-ub-itl-v1-0-x-serde-json-pin-project-lite
description: This run lands the release/v1.0.x half of the serde_json 1.0.157 and pin-project-lite 0.2.19 lock bump for RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659 (tracker ub-itl) as a Cargo.lock-only change on the v1.0.4 release commit; none of the three advisories is reachable in the shipped binary, no 1.0.x release is cut for it, and the lock commit's message was amended once after Verify to name the precise trigger of RUSTSEC-2026-0659.
type: run
date: 2026-12-15
branch: ub-itl-v1-0-x-serde-json-pin-project-lite
pr: '489'
issues: [ub-itl]
---

# Run — the v1.0.x line's serde_json 1.0.157 and pin-project-lite 0.2.19 lock bump (ub-itl)

## Context

Bug `ub-itl` reports that three serde_json 1.0.150 advisories and the yanked pin-project-lite 0.2.17
fail `cargo audit` and `cargo deny` on the locks of `main` and `release/v1.0.x`. A local pre-flight
for `ub-c77` found it on 2026-12-14. This report covers the 1.0 line. The branch is
`ub-itl-v1-0-x-serde-json-pin-project-lite`, cut by SHA from `430752ce`. That commit was the tip of
`origin/release/v1.0.x` when the branch was cut, and it is the `v1.0.4` release commit (`git
rev-parse v1.0.4^{commit}`, measured by the 1.0 dependency lens). The pull request is #489 against
`release/v1.0.x`. The sibling `main` line is #488 on `d2e9926d`, with its own report
`2026-12-15-ub-itl-serde-json-pin-project-lite`, which lands on `main` through #488.

Every phase ran, and each outcome is a comment on `ub-itl`.

| Phase | Comment |
|---|---|
| Understand map (three lenses, coordinator re-checks) | 550 |
| Decide, Miguel's rulings on the ten forks | 551 |
| Plan v1, a short plan per line | 552 |
| Implement | 553 |
| Verify verdict (three lenses per line) | 554 |
| Miguel's ruling on the Verify fork, and the message-only amend | 555 |
| CI re-read of the amended heads | 556 |
| Track | this commit and the Track comment |

The three Understand lenses were the dependency lens for `main`, the dependency lens for the 1.0
line and the research and exposure lens. The three Verify lenses were supply chain, CI and release,
and security. No design Review ran, because no docs edit lands in either pull request (ruling 551
item 6). Implement committed the lock with its planned message, and the coordinator pushed it as a
draft pull request, so Verify read CI on the tree that lands. After the message-only amend of
comment 555 the lock commit is `4d075f7e` with that tree, and Track adds one commit on top of it.

## What & why

**The advisories.** The advisory database lists three ids against serde_json 1.0.150.

| Advisory | Title | Patched |
|---|---|---|
| RUSTSEC-2026-0649 | Deserializing RawValue from Map skips JSON validation | `>= 1.0.157` |
| RUSTSEC-2026-0650 | Parsing Value from untrusted input can overflow stack | `>= 1.0.157` |
| RUSTSEC-2026-0659 | Deserialization of `bool` in a map key can produce non-UTF-8 error message | `>= 1.0.156` |

The patched ranges are the ones in the advisory files at database commit `6413a361`, read by the
supply chain lens. The advisory files are dated 2026-12-06. Their ids reached the database on
2026-12-07 for the first two and on 2026-12-08 for the third (comment 550). pin-project-lite has no
RustSec advisory. crates.io marks every release from 0.2.7 to 0.2.18 as yanked, so 0.2.19 is the
only release above 0.2.6 that is not yanked (crates.io versions API, supply chain lens). The 0.2.19
changelog says each of those releases was yanked due to a bug fixed in 0.2.19. `deny.toml:22` on
release/v1.0.x sets `yanked = "deny"`.

**Why now.** At `430752ce`, `ci.yml:45-48` on release/v1.0.x triggered on `pull_request` and on
`push`, with no `schedule`. The last push run on this line before the bump, 45202123248 on
`430752ce`, predates the advisories. Any new pull request or push to the line would have failed
`deny` and `audit` on these ids. `ub-c77` could not meet its own first criterion before this bump
landed (comment 550).

**The command.** Ruling 551 item 1 fixes the command on this line's own base. The release line's
lock is generated on `430752ce` and not cherry-picked from `main`, because the offsets, the package
count and the edge count differ.

```
cargo update -p serde_json --precise 1.0.157
cargo update -p pin-project-lite --precise 0.2.19
```

The witness is the plain `cargo update -p serde_json -p pin-project-lite` in a fresh `git archive`
tree of `430752ce`. Its lock is byte-identical to the committed one (`cmp` exit 0). Implement ran
the witness, and the supply chain lens repeated both commands on fresh archives.

**The release rules on this line.** `RELEASING.md:222-224` on release/v1.0.x says "1.0.x work
branches off `release/v1.0.x` (not `main`); its run-report and `.unblock/issues.jsonl` re-export
land in that pull request and again in the record pull request on `main`." `RELEASING.md:248-250`
on release/v1.0.x says "Once a v1.1.0 is published, a later stable v1.0.x would take the latest
marker from it. This section does not cover that case, and no v1.0.x release may be cut after a
v1.1.0 until its handling is specified." No `v1.1*` tag existed when the Understand map was written
(comment 550). No sentence of `RELEASING.md` on release/v1.0.x obliges a release because of an
advisory (1.0 dependency lens, CI and release lens).

## Outcome

**The measured lock diff.** The diff touches `Cargo.lock` on release/v1.0.x only, +4/−4, in four
one-line hunks. Implement measured it, and the supply chain lens re-measured it from git objects.

| Line | Before | After |
|---|---|---|
| 1700 | pin-project-lite `0.2.17` | `0.2.19` |
| 1702 | checksum `a89322df9ebe1c1578d689c92318e070967d1042b512afbe49518723f4e6d5cd` | `f120c8d5021b34abd2f2ffd7ee96687cbcd6c54a3e68d86b6169f4a5cd480ffe` |
| 2419 | serde_json `1.0.150` | `1.0.157` |
| 2421 | checksum `e8014e44b4736ed0538adeecded0fce2a272f22dc9578a7eb6b2d9993c74cfb9` | `debc07d7854b58dfc9e9b75c1ed833dbc8fa7e5a1458fc0c7e33d217567eb9cc` |

The lock sha256 moves from `a05829d9c717503731cbffb3c5a7cb8337ffddea98f9148fcd3fd993e36aa461` to
`911aa81d469c8749e449d17cda2f4a3d45c886d1608819abdac1399e46a57bdc`. The two new checksums equal the
crates.io API value and the sha256 of the downloaded `.crate` files (supply chain lens). The lock
holds 381 `[[package]]` entries on both sides. A `tomllib` record compare by the supply chain lens
finds exactly two differing records, each only in `version` and `checksum`, and every
`dependencies` array is unchanged. No other package moved, and none was added or removed.

**No edge is re-pointed, cfg(windows) included (criterion 3).** The re-pointed edge list is empty.
The 1.0 dependency lens, Implement and the supply chain lens each ran `cargo metadata
--format-version 1 --locked` on the base and head trees. The edge rows, split by kind and target,
number 1122 on each side. After the two version strings are rewritten to a placeholder and the
tree path is normalised, the sorted edge lists are identical (`cmp` exit 0, supply chain lens). The
supply chain lens counted 42 edge rows that touch either crate. Two of them carry a target, and
both are unchanged.

| From | To | Target |
|---|---|---|
| reqwest 0.13.4 | pin-project-lite | `cfg(not(all(target_arch = "wasm32", any(target_os = "unknown", target_os = "none"))))` |
| serde_json | serde 1.0.228 | `cfg(any())` |

The head graph has 37 `cfg(windows)` edge rows, and none touches either crate (supply chain lens).

**The counterfactual.** The supply chain lens ran cargo-audit 0.22.2 and cargo-deny 0.19.9 in fresh
archive trees. `cargo audit` read `~/.cargo/advisory-db` at `6413a361` (1644 advisories). `cargo
deny` read its own database clone at `6413a3611`. The ignores are the two that this line's workflow
passes at `ci.yml:586` on release/v1.0.x, `RUSTSEC-2026-0462,RUSTSEC-2026-0543`.

| Run | Base `430752ce` | Head |
|---|---|---|
| `cargo audit --ignore RUSTSEC-2026-0462 --ignore RUSTSEC-2026-0543` | exit 1, the three serde_json ids, pin-project-lite 0.2.17 yanked as an allowed warning | exit 0, nothing after the four status lines, 381 crate dependencies |
| plain `cargo audit` | exit 1, four vulnerabilities (RUSTSEC-2026-0462 and the three serde_json ids), measured by the 1.0 dependency lens | exit 1, RUSTSEC-2026-0462 (rmcp 1.7.0) as its only vulnerability, the chrono RUSTSEC-2026-0543 warning |
| `cargo deny check` | exit 1, three `error[vulnerability]` rows, one `error[yanked]` for pin-project-lite 0.2.17, `advisories FAILED, bans ok, licenses ok, sources ok` | exit 0, `advisories ok, bans ok, licenses ok, sources ok` |

The 14 `warning[duplicate]` rows are the same list at base and head (`cmp`, supply chain lens).
The 1.0 dependency lens measured the same base results at Understand, with the deny database at
`c06d9eda0`. On 2026-12-15 the coordinator re-ran both tools on the head against database
`e38d1f95`. `cargo audit` with the two ignores exits 0 and prints no finding, and `cargo deny check
advisories` prints `advisories ok` (comment 556).

**The exposure verdict.** None of the three advisories is reachable in the shipped `unblock`
binary. The research lens derived it at Understand, and the security lens re-derived it at Verify
on the head and at `v1.0.4`. serde_json resolves with `alloc`, `default` and `std` only (`cargo tree
--locked --workspace --all-features -e features -i serde_json --target all`, and on the shipped `-p
unblock-cli` resolution).

| Advisory | Condition for the code to run | Verdict |
|---|---|---|
| RUSTSEC-2026-0649 | the `raw_value` feature, and a `RawValue` deserialized from a `Map` | not compiled. `mod raw` is gated at `serde_json-1.0.150/src/lib.rs:440-441`, and no build turns `raw_value` on |
| RUSTSEC-2026-0650 | the `raw_value` feature, and a parse into `Value` | not compiled. The raw-value re-parse arm is gated at `src/value/de.rs:131-135`, and the 128-level depth limit holds on every other path |
| RUSTSEC-2026-0659 | a map deserialized from JSON text whose key type calls `deserialize_bool` (`bool`, `Option<bool>`, a newtype over `bool`, or a custom key type) | compiled in every build, never run. The security lens found no such key type in `crates/`, `xtask/` or the dependents on an input path |

- The security lens probed serde_json 1.0.150 with default features in a standalone crate. The
  advisory's 400-layer payload parsed without overflow, and 1,000,000 nested arrays stopped at
  "recursion limit exceeded". With `raw_value` on as a positive control, the same payload overflowed
  the stack. `HashMap<bool, i32>` produced a non-UTF-8 error string on 1.0.150 and a valid one on
  1.0.157.
- The only crate that can forward `serde_json/raw_value` is schemars 1.2.1
  (`schemars-1.2.1/Cargo.toml:50`), and nothing enables its `raw_value` feature.
- pin-project-lite 0.2.19 fixes four compile-time acceptance bugs. None of the 13 locked users puts
  `project_replace` and `PinnedDrop` in one `pin_project!` call (security lens source search).
- The verdict stops holding if a build from a 1.0.150 lock turns on `serde_json/raw_value`, or if a
  type deserialized from JSON text on an input path gets a map key that calls `deserialize_bool`
  (security lens).

**The release ruling.** No 1.0.x release is cut for this change (ruling 551 item 3). The reason is
the exposure verdict above. Every tag from `v1.0.0` to `v1.0.4` was built from a lock with
serde_json 1.0.150 and pin-project-lite 0.2.17 (research lens, from each tag's lock). v1.0.4 users
keep those versions until the next 1.0.x cut, if one happens. The verdict is recorded in both
run-reports, in comment 551 and in the close reason. The roadmap was not edited, because no 1.0.x
slot was open (ruling 551 item 4).

**Local gates on the lock commit.** The table lists each local gate on the lock commit and who ran
it.

| Gate | Result | Who ran it |
|---|---|---|
| `cargo check -p unblock-cli --locked` on the host | exit 0 | 1.0 dependency lens, Implement |
| `cargo check -p serde_json@1.0.157 -p pin-project-lite@0.2.19 --target x86_64-pc-windows-msvc --locked` | exit 0 | 1.0 dependency lens, Implement |
| the 12 `scripts/checks/*.sh` under `/bin/sh` with the system grep | 12/12 exit 0, no `regex parse error` line | Implement, CI and release lens |
| `cargo xtask doc-lint` | `doc-lint OK: 19 docs, 6 classes clean` | Implement, CI and release lens |
| `cargo xtask knowledge-lint` | `knowledge-lint OK: 94 pages, 6 checks clean` | Implement, CI and release lens |
| `scripts/knowledge/run-report-gate.sh` | `pure manifest diff — pass` | Implement, CI and release lens |

On the 1.0 Track tree, with this report, its index line and the re-export in place, Track ran the
12 claims scripts (12/12 exit 0, no `regex parse error` line), `doc-lint` (`doc-lint OK: 19 docs, 6
classes clean`), `knowledge-lint` (`knowledge-lint OK: 95 pages, 6 checks clean`) and
`scripts/knowledge/knowledge-layer-invariants.sh` (exit 0). The fresh export brings `ub-b9z`
comments 526 to 535 onto this line, and knowledge-lint stays clean with no new glossary row.

**The targeted tests.** The CI and release lens ran each command in an archive tree of the head,
one cargo process at a time. Every filter matched tests, and every command exits 0.

| `cargo test` arguments | Passed |
|---|---|
| `-p unblock-mcp --lib args` | 14 |
| `-p unblock-mcp --lib deny_guard` | 19 |
| `-p unblock-mcp --lib wire` | 33 |
| `-p unblock-mcp --lib envelope_id` | 15 |
| `-p unblock-mcp --lib server` | 10 |
| `-p unblock-error --lib dup_key` | 30 |
| `-p unblock-sync --test bd_contract bd_import_refuses` | 2 |
| `-p unblock-fuzz --test regression` | 19 |

**The gate verdicts.** Verify, comment 554, gave PASS-WITH-NITS for the gate with 0 must-fix on
either line. This line is PASS-WITH-NITS. Supply chain is PASS, CI and release is PASS, and
security is PASS-WITH-NITS with 1 nit. The nit says that the recorded trigger of RUSTSEC-2026-0659
was narrower than the code (`MapKey::deserialize_bool`, `serde_json-1.0.150/src/de.rs:2243-2275`).
Miguel ruled to amend both lock commit messages to the precise trigger (comment 555). The
coordinator made a message-only amend from `69eeeae5` to `4d075f7e`, with the identical tree
`05d96426`, and force-pushed with a lease. Everything the lenses measured was measured on that tree.

**CI on the lock commit.** Run 49327130355 on `4d075f7e` concluded `success` with 20 of 20 jobs
(coordinator, comment 556).

| Attempt | Date | Result |
|---|---|---|
| 1 | 2026-12-14 | 19 jobs `success`, the macOS exclusivity check `cancelled` by GitHub with no runner |
| 2, failed jobs only | 2026-12-15 | the macOS exclusivity check `success` (job 152397241745) |

On attempt 1, `audit` (cargo-audit 0.23.0, database `6413a361`) scanned 381 dependencies with the
two ignores and logged "No vulnerabilities were found" and "No warnings were found". `deny` logged
`advisories ok, bans ok, licenses ok, sources ok` with 14 duplicate warnings. `run-report-gate`
logged `pure manifest diff — pass`. `windows-check` finished from a restored cache, so it compiled
nothing new on this run.

The CI and release lens read run 49322336773 on the first head `69eeeae5`, which has the same tree,
in its raw logs, and the coordinator read its job list (comment 554). It concluded `success` with 20
of 20 jobs.

- `audit` (job 151768800883, cargo-audit 0.23.0, database `6413a361`) ran with the two ignores.
  It scanned 381 dependencies and logged "No vulnerabilities were found" and "No warnings were
  found".
- `deny` (job 151768800652, cargo-deny 0.19.8) logged `advisories ok, bans ok, licenses ok, sources
  ok` and 14 duplicate warnings.
- `windows-check` (job 151768800588) ran `cargo check -p unblock-cli --locked --target
  x86_64-pc-windows-msvc`. It logged `Compiling serde_json v1.0.157` and `Checking
  pin-project-lite v0.2.19`.
- `run-report-gate` logged `pure manifest diff — pass`. `bench-gate` passed on the first attempt.

**The commits.** These are pull-request branch SHAs. "Rebase and merge" rewrites them on landing,
and the tracker comments carry the landed tips.

1. `fix(deps): bump serde_json to 1.0.157 and pin-project-lite to 0.2.19 (RUSTSEC-2026-0649,
   RUSTSEC-2026-0650, RUSTSEC-2026-0659) (ub-itl)` at `4d075f7e`. It touches `Cargo.lock` only,
   and its tree is the one Verify certified.
2. `chore(tracker): land the ub-itl run-report and re-export the record on the 1.0 line (ub-itl)`.
   It carries this report, its index line and the whole-tracker re-export. Outside `.knowledge/`
   and `.unblock/` its tree equals the lock commit's.

**The merge order.** `main` merges first, then `release/v1.0.x`, both by "Rebase and merge" (ruling
551 item 8). The 1.0 pull request stays draft until `main` has merged. The final-head CI run and
the post-merge push run come after this commit, so their results go in tracker comments and not
here.

**The follow-ups.** Ruling 551 item 5 opened `ub-f8h` for the two citations of serde_json 1.0.150
source lines. Ruling 551 item 10 opened `ub-4w1` for the missing scheduled advisory check. Ruling
551 item 9 gave `ub-c77` a `blocks` edge on `ub-itl`, and its plan is re-pinned after both merges.

## Gotchas

- GitHub cancelled the macOS exclusivity check on attempt 1 of both amended-head runs with the
  annotation "The job was not acquired by Runner of type hosted even after multiple attempts". It
  was a macOS arm64 runner capacity outage, with no runner and no step. One re-run of the
  failed job passed on each run (comment 556).
- `windows-check` on the amended-head run hit the cache of the unchanged tree. The Windows compile
  of serde_json 1.0.157 and pin-project-lite 0.2.19 is in run 49322336773 of the first head.
- The recorded trigger of RUSTSEC-2026-0659 in comments 550 and 551 was narrower than the code. The
  amended lock message, comment 554 section 4 and comment 555 carry the precise trigger.
- Comment 553 says the audit with the two ignores "prints only the two header lines". A run that
  fetches the database prints four status lines, and the fact is that it prints no finding (comment
  554 section 5).
- The Implement brief compared `git log -1 --format=%B` with the message file. That form appends a
  newline. `git log -1 --pretty=format:%B` is the byte-exact form (comment 553).
- On this line the first Implement `cargo check` pair ran with a scratch target directory left
  exported from the witness step. Implement re-ran both in the worktree's own `target/` (comment
  553).
- The `deny` job does not print its advisory database commit, so the CI and release lens could not
  record one beside the CI `deny` result (comment 554, section 6).
- The advisory database moved during Understand, from `c06d9eda` to `6413a361`. The one added file
  is for s2n-quic, which is in neither lock (comment 550).
- Nothing in CI looked for new advisories between pull requests, so these advisories sat unseen for
  a week (`ub-4w1`).

## Glossary

No session-local ids were used in this run.

## Links

- `ub-itl` reports that three serde_json 1.0.150 advisories and the yanked pin-project-lite 0.2.17
  fail `cargo audit` and `cargo deny` on both lines (this run).
- `ub-c77` is the fix for main's red push `audit`, and it waits on this bump.
- `ub-f8h` is the follow-up that re-anchors the two citations of serde_json 1.0.150 source lines.
- `ub-4w1` is the follow-up for the missing scheduled advisory check.
- The pull requests are https://github.com/websublime/unblock/pull/489 (this line) and
  https://github.com/websublime/unblock/pull/488 (`main`).
- The advisories are https://rustsec.org/advisories/RUSTSEC-2026-0649,
  https://rustsec.org/advisories/RUSTSEC-2026-0650 and
  https://rustsec.org/advisories/RUSTSEC-2026-0659. The pin-project-lite unsoundness is
  taiki-e/pin-project-lite issue 100.
- The key files on release/v1.0.x are `Cargo.lock` (the only file the fix touches),
  `.github/workflows/ci.yml:586` (the audit ignores), `deny.toml:22` (the yanked policy), and
  `RELEASING.md:222-224` and `:248-250`.
- The sibling report is `2026-12-15-ub-itl-serde-json-pin-project-lite`, which lands on `main`
  through #488.
- The prior report of the same shape on this line is
  [2026-11-23-ub-c0t-v1-0-x-url-rustsec-2026-0592](2026-11-23-ub-c0t-v1-0-x-url-rustsec-2026-0592.md),
  the url lock bump.
