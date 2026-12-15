---
name: 2026-12-15-ub-itl-serde-json-pin-project-lite
description: Clearing RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659 (serde_json 1.0.150) and the yanked pin-project-lite 0.2.17 on main with a Cargo.lock-only bump to serde_json 1.0.157 and pin-project-lite 0.2.19 (tracker ub-itl) — none of the three advisories is reachable in the shipped binary, no dependency edge was re-pointed, cfg(windows) included, no 1.0.x release is cut, and this pull request merges before the release/v1.0.x one.
type: run
date: 2026-12-15
branch: ub-itl-serde-json-pin-project-lite
pr: '488'
issues: [ub-itl]
---

# Run — the serde_json and pin-project-lite lock bump on main (ub-itl)

## Context

Issue `ub-itl` (bug, P1, `discovered-from` `ub-c77`, and it blocks `ub-c77`) bumps serde_json and
pin-project-lite in the `Cargo.lock` of both maintained lines. This report covers the main line.

| Fact | Value |
|---|---|
| Branch | `ub-itl-serde-json-pin-project-lite`, in the isolated worktree `../unblock-itl` |
| Base | `origin/main` at `d2e9926d0db1556f408eb98c7b810cc1b8311a67` |
| Pull request | #488, draft until Track ends |
| Lock commit | `91001adb9465ff17f31337238225ec457f420042` |
| Sibling line | release/v1.0.x, branch `ub-itl-v1-0-x-serde-json-pin-project-lite`, base `430752ce` (the `v1.0.4` tag commit), PR #489 |
| Sibling report | `2026-12-15-ub-itl-v1-0-x-serde-json-pin-project-lite`, whose main copy lands on this branch in a later commit by the coordinator |

The phases are tracker comments on `ub-itl`.

| Comment | Phase |
|---|---|
| 550 | Understand map, merged from three lenses (dependency lens for main, dependency lens for the 1.0 line, research and exposure lens) |
| 551 | Decide, Miguel's rulings on the ten Understand forks |
| 552 | plan v1, a short plan per line |
| 553 | Implement, one lock commit per line |
| 554 | Verify verdict, three lenses per line (supply chain, CI and release, security) |
| 555 | Miguel's ruling on the Verify fork and the message-only amend of both lock commits |
| 556 | the coordinator's CI re-read of the amended heads |

This report is the Track phase. No design Review ran, because no docs edit lands in either pull
request (comment 551, item 6). The run used the draft-PR flow of the Verify-CI exception
(`docs/PROCESS.md:187-191`). Implement wrote the lock commit with its planned subject and body, and
Verify certified that commit's tree. After Miguel's ruling in comment 555 the coordinator amended
the message only, so the commit that lands is `91001adb` with the certified tree. Track adds the
re-export and this report on top.

## What & why

Three serde_json advisories cover 1.0.150, which both locks carry. pin-project-lite 0.2.17 is
yanked. Each makes `cargo audit` or `cargo deny` fail on main's lock.

| Advisory | Title | Patched | Upstream |
|---|---|---|---|
| RUSTSEC-2026-0649 | Deserializing RawValue from Map skips JSON validation | `>= 1.0.157` | serde-rs/json issue 1382, pull request 1384 |
| RUSTSEC-2026-0650 | Parsing Value from untrusted input can overflow stack | `>= 1.0.157` | serde-rs/json issue 1383, pull request 1384 |
| RUSTSEC-2026-0659 | Deserialization of `bool` in a map key can produce non-UTF-8 error message | `>= 1.0.156` | serde-rs/json issue 1364, pull request 1371 |

pin-project-lite 0.2.7 to 0.2.18 are yanked for an unsound case that 0.2.19 fixes. The macro
accepted `project_replace` together with `PinnedDrop` (taiki-e/pin-project-lite issue 100). No
RustSec advisory exists for it. `cargo audit` only warns on the yank, and `cargo deny` fails on it
because `deny.toml:22` sets `yanked = "deny"`.

A manual pre-flight for `ub-c77` found the advisories on 2026-12-14 (ub-c77 comment 549). No CI run
had looked since 2026-11-23, because `ci.yml` has no `schedule` trigger and no pull request ran
after that date. That gap is `ub-4w1`. The pre-flight stopped `ub-c77`, because its plan v2.1
expects `cargo audit` to exit 0 on main's lock. Local `cargo audit` and `cargo deny check` failed
at both bases (comment 550), so the `audit` and `deny` jobs of any new pull request to either line
were expected to fail.

### Exposure verdict

None of the three advisories is reachable in the shipped `unblock` binary. The research lens
derived the verdict (comment 550), and the security lens re-derived it on the head (comment 554).

| Advisory | Condition for the vulnerable code to run | State on main |
|---|---|---|
| RUSTSEC-2026-0649 | the `raw_value` feature, and a `RawValue` deserialized from a `Map` | not compiled. `raw_value` is off in every build, and the `raw` module is gated at `serde_json-1.0.150/src/lib.rs:440-441` |
| RUSTSEC-2026-0650 | the `raw_value` feature, and any parse into `Value` | not compiled. The re-parse arm is gated at `src/value/de.rs:131-135`, so the 128-level depth limit holds |
| RUSTSEC-2026-0659 | a map deserialized from JSON text whose key type calls `deserialize_bool` (`bool`, `Option<bool>`, a newtype over `bool`, or a custom key type) | compiled in every build. No such key type exists in `crates/`, `xtask/` or the dependents on an input path, so the code does not run |

- `cargo tree --locked --workspace --all-features -e features -i serde_json --target all` prints
  only `alloc`, `default` and `std`. All three Understand lenses and the coordinator measured this
  (comment 550). The security lens repeated it on the head and on the shipped `-p unblock-cli`
  resolution (comment 554).
- The security lens ran a standalone probe on serde_json 1.0.150 with default features. The
  advisory's 400-layer payload parsed without overflow. With `raw_value` turned on as a positive
  control, the same payload overflowed the stack. `HashMap<bool, i32>` produced a non-UTF-8 error
  string, so the RUSTSEC-2026-0659 code is present.
- None of the 13 locked users of pin-project-lite puts `project_replace` and `PinnedDrop` in one
  `pin_project!` call (security lens, comment 554).
- The verdict stops holding if a build from a 1.0.150 lock turns on `serde_json/raw_value`, or if
  a type deserialized from JSON text on an input path gets a map key that calls `deserialize_bool`
  (comment 554, section 3).
- No text that unblock pins changes between 1.0.150 and 1.0.157 (research lens, comment 550).

### No release

No 1.0.x release is cut for this change (comment 551, item 3). v1.0.4 users keep serde_json
1.0.150 and pin-project-lite 0.2.17 until the next 1.0.x cut, if one happens. The roadmap is not
edited, because no 1.0.x slot is open (comment 551, item 4).

### The lock command

Implement ran the two commands of ruling 551, item 1, on `d2e9926d` (comment 553).

```sh
cargo update -p serde_json --precise 1.0.157
cargo update -p pin-project-lite --precise 0.2.19
```

The plain `cargo update -p serde_json -p pin-project-lite` on a fresh archive of `d2e9926d` gives a
byte-identical lock (`cmp` exit 0). Implement ran this witness (comment 553). The supply chain lens
regenerated the lock both ways and compared bytes with the commit (comment 554).

## Outcome

The Verify lenses measured the first head `bc3e3a39`. The lock commit `91001adb` has the same tree
(comment 555), so their measurements apply to it.

### The lock diff

The diff touches `Cargo.lock` only, +4/−4, and changes version and checksum lines only (Implement,
comment 553; supply chain lens, comment 554).

| Line | Before | After |
|---|---|---|
| 1752 | pin-project-lite `0.2.17` | `0.2.19` |
| 1754 | `a89322df9ebe1c1578d689c92318e070967d1042b512afbe49518723f4e6d5cd` | `f120c8d5021b34abd2f2ffd7ee96687cbcd6c54a3e68d86b6169f4a5cd480ffe` |
| 2474 | serde_json `1.0.150` | `1.0.157` |
| 2476 | `e8014e44b4736ed0538adeecded0fce2a272f22dc9578a7eb6b2d9993c74cfb9` | `debc07d7854b58dfc9e9b75c1ed833dbc8fa7e5a1458fc0c7e33d217567eb9cc` |

- The lock sha256 moves from `f0fb5035befa5710fac9219ff4c7d604c5babb6f121738b16ec36959e8712160`
  to `95772f9dfbafbffe45e3a68f498ea59fb79d513b8596ffc8b890d45b7f9331c9`.
- The lock holds 390 `[[package]]` entries before and after. Exactly two records differ, each in
  version and checksum only, and every `dependencies` array is unchanged (supply chain lens).
- Both new checksums equal the crates.io checksum and the sha256 of the downloaded `.crate` file
  (supply chain lens). serde_json 1.0.157 is the newest release. pin-project-lite 0.2.19 is the
  only release above 0.2.6 that is not yanked.

### Re-pointed edges for criterion (3)

No edge is re-pointed, cfg(windows) included. The list is empty as measured. The supply chain lens
ran `cargo metadata --format-version 1 --locked` on archive trees of the base and the head and
counted 1151 edge rows on each side. The main dependency lens wrote one row per `dep_kinds` entry,
with kind and target, and counted 201 target-specific rows on each side (comment 550). After the
supply chain lens normalised the `/private/tmp` prefix, the tree path and the two version strings,
its sorted edge lists were identical (`cmp` exit 0). Implement measured the same equality (comment
553), and so did the main dependency lens (comment 550).

| Target-specific edge touching either crate | Target | Moved |
|---|---|---|
| reqwest 0.13.4 to pin-project-lite | `cfg(not(all(target_arch = "wasm32", any(target_os = "unknown", target_os = "none"))))` | no |
| serde_json to serde 1.0.228 | `cfg(any())` | no |

The head graph has 37 `cfg(windows)` edge rows, and none touches either crate (supply chain lens).

### Counterfactual at base and head

The supply chain lens ran both tools at the base and the head (comment 554). `cargo audit` read
`~/.cargo/advisory-db` at `6413a361`, 1644 advisories. `cargo deny` read its own clone at
`6413a3611`, the same commit.

| Run | Exit | Result |
|---|---|---|
| base `cargo audit` | 1 | RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659, "3 vulnerabilities found", and two allowed warnings (chrono RUSTSEC-2026-0543, pin-project-lite 0.2.17 yanked) |
| head `cargo audit` | 0 | only the chrono RUSTSEC-2026-0543 warning, "1 allowed warning found" |
| base `cargo deny check` | 1 | three `error[vulnerability]`, one `error[yanked]`, `advisories FAILED, bans ok, licenses ok, sources ok` |
| head `cargo deny check` | 0 | `advisories ok, bans ok, licenses ok, sources ok`, the same 21 duplicate warnings as the base |

The coordinator re-checked the head against the database of 2026-12-15, `e38d1f95` (comment 556).
`cargo audit` exits 0 with only the chrono warning, and `cargo deny check advisories` prints
`advisories ok`. No advisory ignore was added, and `deny.toml` and `ci.yml` are byte-identical
between base and head (security lens).

### Other local checks at the lock commit

- `cargo check -p unblock-cli --locked` exits 0 on the host, and the Windows-target check of the two
  bumped crates exits 0 (Implement, comment 553).
- The CI lens ran the targeted tests one at a time on an archive tree of the head (comment 554).
  Every command exits 0.

| `cargo test` arguments | Passed |
|---|---|
| `-p unblock-mcp --lib args` | 14 |
| `-p unblock-mcp --lib deny_guard` | 19 |
| `-p unblock-mcp --lib wire` | 34 |
| `-p unblock-mcp --lib envelope_id` | 15 |
| `-p unblock-mcp --lib server` | 12 |
| `-p unblock-error --lib dup_key` | 30 |
| `-p unblock-sync --test bd_contract bd_import_refuses` | 2 |
| `-p unblock-fuzz --test regression` | 22 |

- The doc-lint job steps pass at the lock commit (Implement, comment 553, and the CI lens, comment
  554). The 16 claims scripts exit 0 with no `regex parse error`, doc-lint prints `doc-lint OK: 19
  docs, 6 classes clean`, and knowledge-lint prints `knowledge-lint OK: 106 pages, 6 checks clean`.
- `scripts/knowledge/run-report-gate.sh` on the lock commit alone prints `pure manifest diff — pass`.

### CI of the lock commit

The CI and release lens read run 49322308010 on the first head `bc3e3a39` in its raw logs, and the
coordinator read its job list (comment 554). The run concluded `success` with 20 of 20 jobs. The
message-only amend (comment 555) produced `91001adb` with the identical tree `457cada5`. The
coordinator read its run 49327121739 (comment 556).

| Attempt | Result |
|---|---|
| 1 (2026-12-14) | 19 jobs `success`, the macOS exclusivity check `cancelled` by a runner outage |
| 2 (2026-12-15), failed jobs only | the macOS exclusivity check `success`, job 152397233497 |
| Conclusion | `success`, 20 of 20 jobs |

The 20 jobs are `test (workspace)`, `toolchain`, `rate-limit`, `storage testkit`, `bench-gate`,
`windows-check`, `scale`, `snapshots`, `fmt`, `clippy (pedantic)`, `layering`, `doc-lint`,
`no-network`, `stress-integrity`, `verify-pins`, `run-report-gate`, `deny`, `audit`,
`feature-matrix` and the macOS exclusivity check. The coordinator read four jobs in their raw logs
on attempt 1 (comment 556).

| Job | Raw log on run 49327121739 |
|---|---|
| `audit` | cargo-audit 0.23.0, 1644 advisories, database `6413a361`, 390 dependencies, 0 vulnerabilities, 1 warning (chrono, unmaintained), then "No critical vulnerabilities were found, not marking check as failed" |
| `deny` | `advisories ok, bans ok, licenses ok, sources ok`, 21 duplicate warnings |
| `windows-check` | `Finished`, from a restored cache |
| `run-report-gate` | `pure manifest diff — pass` |

- Main's `audit` is green on the pull request through the action's fallback path. The log also
  prints "Unable to publish audit check!". The earlier pull request run 45211087847 printed the
  same line and passed, so this change did not cause it (CI lens, comment 554).
- `windows-check` compiled nothing new on run 49327121739, because the cache key of the unchanged
  tree hit. The fresh compile is in run 49322308010 (job 151768691302), which logged `Compiling
  serde_json v1.0.157` and `Checking pin-project-lite v0.2.19` for `x86_64-pc-windows-msvc` (CI
  lens).
- `audit` and `deny` are not required checks on main. Neither is listed in the main ruleset.

### Gate verdicts

Verify on this line was PASS-WITH-NITS with 0 must-fix and 1 nit (comment 554).

| Lens | Verdict | Must-fix | Nits |
|---|---|---|---|
| Supply chain | PASS | 0 | 0 |
| CI and release | PASS | 0 | 0 |
| Security | PASS-WITH-NITS | 0 | 1 |

The nit said that the RUSTSEC-2026-0659 trigger recorded in the commit message was narrower than
the code, because `MapKey::deserialize_bool` is also reached by an `Option<bool>` key, by a newtype
over `bool` and by any custom key type that calls `deserialize_bool` (comment 554, section 4).
Miguel ruled that both lock commit messages are amended (comment 555, item 1). The coordinator
amended them, message only, and re-read CI on the new heads (comment 556). This report, comment 554
and comment 555 carry the precise trigger.

### Track's own checks

- Before the re-export commit, knowledge-lint printed `knowledge-lint OK: 106 pages, 6 checks
  clean`. After it, the 16 claims scripts exit 0 with no `regex parse error`, and doc-lint prints
  `doc-lint OK: 19 docs, 6 classes clean`.
- Before this report's commit, knowledge-lint printed `knowledge-lint OK: 107 pages, 6 checks
  clean`, doc-lint printed `doc-lint OK: 19 docs, 6 classes clean`, and the 16 claims scripts
  exited 0 with no `regex parse error`.

### Commits

The list names PR-branch commits, because "Rebase and merge" rewrites every SHA on landing.

1. `91001adb` is `fix(deps): bump serde_json to 1.0.157 and pin-project-lite to 0.2.19
   (RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659) (ub-itl)` and touches `Cargo.lock`
   only.
2. `chore(tracker): re-export the record for ub-itl Track` touches `.unblock/issues.jsonl` only.
3. `docs(wiki): run-report for the serde_json and pin-project-lite lock bump on main (ub-itl)` adds
   this report and its wiki index line.

A later commit by the coordinator adds the main copy of the 1.0 report (comment 551, item 2). The
re-export comes before this report because the base export holds no `ub-itl` record. A report
first would fail the knowledge-lint check that every `issues:` id resolves in the export.

### Merge order

Miguel ruled the order in comment 551, item 8. This pull request merges first, then the
release/v1.0.x one, both by "Rebase and merge". The 1.0 pull request stays draft until main has
merged. After both merges, `ub-c77`'s plan is re-pinned to the new bases (comment 551, item 9).

### After the merge

Main's push `audit` is expected to stay red on the chrono warning with 0 vulnerabilities (comment
550). That is the `ub-c77` mechanism and no regression, because main's last push run before this
change, 45219859120, failed on `audit` alone. The push run of the landed tip and the final-head
pull request run start after this commit. Their results are recorded in tracker comments on
`ub-itl`.

## Gotchas

- GitHub cancelled the macOS exclusivity check on attempt 1 of run 49327121739 (and of the 1.0
  run 49327130355). The job sat for 15 minutes with no runner and no step, and the annotation said
  "The job was not acquired by Runner of type hosted even after multiple attempts". This was a macOS
  arm64 capacity outage and no verdict. One re-run of the failed job passed (comment 556).
- `git log -1 --format=%B` appends a newline, so a byte comparison with a message file cannot
  pass. `git log -1 --pretty=format:%B` is byte-identical. It bit in the Implement brief (comment
  553).
- `gh api repos/websublime/unblock/actions/jobs/<id>/logs` refused to print a job's raw log without
  `--allow-escape-sequences`. It bit on the coordinator's raw-log reads for the CI re-read of the
  amended heads on 2026-12-15 (comment 556).
- On macOS `/tmp` resolves to `/private/tmp`, so the `cargo metadata` ids of an archive tree carry
  `/private/tmp`. Each implementer's first edge comparison of base and head came out unequal until
  that prefix was normalised as well (Implement, both lines).
- `cargo audit` fetches the advisory database on every run, so the database moves during a run.
  During Understand, `~/.cargo/advisory-db` moved from `c06d9eda` to `6413a361` (comment 550). The
  re-check of 2026-12-15 read `e38d1f95` (comment 556). `cargo deny` keeps its own clone, and the
  `deny` job does not print its database commit.
- On the 1.0 line, the witness step left `CARGO_TARGET_DIR` exported, so the first `cargo check`
  pair ran in a scratch target directory. The implementer re-ran both in the worktree's own
  `target/` (comment 553).
- The commit message wording was corrected before merge, because a commit message cannot be
  corrected after it. The security lens flagged the narrow RUSTSEC-2026-0659 trigger (comment 554,
  section 4), and Miguel ruled a message-only amend (comment 555). The amend changed both SHAs and
  re-ran CI, and those re-runs hit the runner outage above.

## Glossary

No session-local ids were used in this run.

## Links

- `ub-itl` is this run.
- `ub-c77` is the fix for main's push `audit`, which is red on every push since 2026-11-17. ub-itl
  blocks it, and its plan is re-pinned after both ub-itl merges.
- Two follow-ups are `discovered-from` `ub-itl` and are not fixed here. `ub-f8h` re-anchors the PRD
  D54 row and the `envelope_id_corpus.rs` doc comment, which cite serde_json 1.0.150 source lines.
  `ub-4w1` adds a check for new advisories between pull requests.
- PR #488 carries this line, and PR #489 carries the release/v1.0.x line.
- The sibling report is `2026-12-15-ub-itl-v1-0-x-serde-json-pin-project-lite` (release/v1.0.x).
- The precedent is `ub-c0t`, the url 2.5.9 lock bump, in
  [2026-11-23-ub-c0t-url-rustsec-2026-0592](2026-11-23-ub-c0t-url-rustsec-2026-0592.md).
- The key file is `Cargo.lock`, the only file the fix touches.
- The advisories are https://rustsec.org/advisories/RUSTSEC-2026-0649,
  https://rustsec.org/advisories/RUSTSEC-2026-0650 and
  https://rustsec.org/advisories/RUSTSEC-2026-0659.
- The pin-project-lite fix is tracked in https://github.com/taiki-e/pin-project-lite/issues/100.
