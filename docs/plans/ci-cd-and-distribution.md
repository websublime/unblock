# unblock — CI/CD & Distribution Plan

- **Status:** APPROVED (genuinely-deferred items remain in §7 Open Items)
- **Source of truth:** PRD APPROVED v1.1
- **Date:** 2026-06-19
- **Relates to:** PRD `docs/PRD.md` (NFR-9 supply-chain, NFR-11 portability, NFR-12 stable toolchain, NFR-17 self-update/signing, FR-25 self-update, D9 stable Rust), implementation plan §7 (cross-cutting CI).
- **Tooling:** [`dist`](https://github.com/axodotdev/cargo-dist) (formerly `cargo-dist`) for the release/distribution pipeline.

> **Locked decisions (this doc):** targets = mac + linux on x86_64 **and** aarch64, windows on x86_64 (5 triples);
> installers = **shell + powershell**; **self-update via `axoupdater` shipped in v1**; signing = **GitHub
> artifact attestations**. (See PRD D17.)

---

## 1. Two pipelines

unblock has two distinct GitHub Actions pipelines:

1. **CI (quality gate)** — runs on every PR/push. Hand-authored. Enforces the PRD's quality/supply-chain NFRs.
2. **Release/distribution** — runs on a version tag. **Generated and maintained by `dist`** from
   `dist-workspace.toml` `[dist]`. Builds cross-platform artifacts, installers, checksums, attestations, a GitHub
   Release, and the `axoupdater` self-update surface.

## 2. CI pipeline (quality gate) — from M0

Runs on `pull_request` and pushes to the default branch. Jobs (all on stable `1.96.0`, per D9):

| Job | Gate | NFR | Lands |
|---|---|---|---|
| `fmt` | `cargo fmt --check` | — | **M0 (T0.9)** |
| `clippy` | `cargo clippy --workspace --all-targets -- -D warnings` (pedantic; `forbid(unsafe_code)`) **plus** a targeted `cargo clippy -p unblock-storage --all-targets --features testkit -- -D warnings` step so the feature-gated testkit/contract/contention code is lint-clean | NFR-9, NFR-15 | **M0 (T0.9)** |
| `test` | `cargo test --workspace` (the always-on unit + proptest + `behaviour.rs` set; the storage files gated on `#![cfg(feature = "testkit")]` — `contract.rs`, `contention_lab.rs`, `exclusive_window.rs` with the D58 (f), (g), (h) and (n) cells including the `ub-2vp` descriptor-close lock-loss cells, `read_only.rs`, `scale.rs` — do NOT compile to 0 tests here, because `unblock-fuzz` enables `unblock-storage/testkit` as a normal dependency and Cargo unifies features across `--workspace`, so they ALSO run here [corrected, `ub-2vp`]; the engine's `testkit` is NOT unified on in `--workspace` (`cargo tree --workspace -e features -i unblock-engine`), so the engine's testkit-gated targets, `health.rs` with G3/G3p and `dangling.rs`, compile to 0 tests here; the dedicated `storage-testkit` and `exclusivity-macos` jobs below remain the named gates); **[D5 amendment, `ub-c15`, v1.1]** a named step after the workspace run re-runs the lock cells with `--show-output`, so the Linux leg's `F_GETLK` and `/proc/locks` evidence lines of PASSING cells reach the log: `cargo test -p unblock-engine --locked --test sync_target_lock_retention --test export_scan_lock_retention -- --show-output` and `cargo test -p unblock-cli --locked --test sync_target_lock_retention_cli -- --show-output` | NFR-16 | **M0 (T0.9)** |
| `storage-testkit` | `cargo test -p unblock-storage --features testkit --test contract` (the NFR-16 **contract suite**) **and** `--test contention_lab` (the M0 **contention gate**, `contention_lab_no_hot_spin_and_correct`), plus the D45 engine `--test dangling` step, the D58 storage `--test exclusive_window` (criteria (f), (g), (h) and (n), including the `ub-2vp` descriptor-close lock-loss cells fd0–fd7, fd5c and fdp) and `--test read_only` steps, and the D58 engine `--test health` step (including the `ub-2vp` Linux cells G3 and G3p) [drift corrected, `ub-2vp`]. **Requires ≥ 2 vCPU** — the contention test hard-fails on a single-vCPU runner (writers cannot genuinely contend). **Targeted features, not `--all-features`** (see §2.2). | NFR-3, NFR-16 | **M0 (T0.9)** |
| `exclusivity-macos` | **[D58] — a REQUIRED check.** `cargo test -p unblock-storage --features testkit --test exclusive_window` (the whole file: the PRD §4 D58 criterion (f), (g), (h) and (n) cells, including the (n) descriptor-close lock-loss cells of `ub-2vp`; the same file also runs in `storage-testkit` and, through feature unification, in `test`) on the PINNED `runs-on: macos-15` image (the `update-smoke.yml` precedent), with the SAME SHA-pinned `actions/checkout`, `dtolnay/rust-toolchain` and `Swatinem/rust-cache` every other cargo job uses — the cache matters, because a cold libsql-ffi C build on a macOS runner is billed at ten times the Linux rate. It MEASURES the `locking_mode=EXCLUSIVE` exclusivity proof on the second shipped OS family; `storage-testkit` runs the same file on Linux. Windows is documented in D58 as UNMEASURED. The job lands in T4.3's TEST commit with the cells it runs (the D57 precedent: a workflow change rides the commit that needs it), never in the spec commit, and becomes a required status check on `main` when Miguel adds it to the branch-protection required checks immediately AFTER the T4.3 pull request merges — never before, or every other open pull request waits on an "Expected" check (the `run-report-gate` flip precedent, ci-cd §2.3.3). **[D5 amendment, `ub-c15`, v1.1]** The job gains `timeout-minutes: 45` (a wedged holder must not bill a macOS runner for the 6 h default; 45, not `release/v1.0.x`'s 30, because this job also builds the storage testkit target) and two steps that measure the D5 rule on macOS, where `F_GETLK` is the only lock witness: `cargo test -p unblock-engine --locked --test sync_target_lock_retention --test export_scan_lock_retention -- --show-output` with `cargo test -p unblock-cli --locked --test sync_target_lock_retention_cli -- --show-output`, then the unit halves `cargo test -p unblock-sync --locked --lib --test session_files` and `cargo test -p unblock-health --locked --lib --test export_scan --test recovery_layout` (hard links, inodes and the descriptor witness on the second OS family). Its displayed name, `exclusivity (macOS, D58 criterion (f))`, is unchanged: it is the context main's ruleset requires (PRD §4 D58 clause (14)). | NFR-16 | **T4.3 (v1.1); D5 steps T4.5** |
| `windows-check` | **[D5 amendment, `ub-c15`, v1.1]** `cargo check -p unblock-cli --locked --target x86_64-pc-windows-msvc` on `windows-latest` with `timeout-minutes: 45` and the same SHA-pinned `actions/checkout`, `dtolnay/rust-toolchain` and `Swatinem/rust-cache` as every other cargo job. A compile check of the shipped package for the Windows dist target, which no other job on `main` builds: the `cfg(not(unix))` arm of `unblock_sync::SessionFiles` (the canonical-path comparison of the D5 amendment) and every other non-unix arm compile only there, so without it the first Windows compile of a change is the release's `release.yml`. Ported from `release/v1.0.x`'s job of the same id (v1.0.3). Not a required status check; a v1.1.0 release-cut precondition instead (RELEASING.md §1; §3.3 here). | NFR-12 | **T4.5 (v1.1)** |
| `snapshots` | `cargo insta test --check` (stable output shapes) | NFR-14, NFR-16 | **M0 (T0.9)** |
| `layering` | `cargo xtask check-layering` — acyclic-crate-graph assertion (no back-edges; storage = model+error only), reading the committed `Cargo.lock` so `cargo metadata --offline` resolves | NFR-15 | **M0 (T0.9)** |
| `audit` | `cargo audit` (advisories; catches e.g. an archived retry crate) **[D59 amendment, `ub-c77`, v1.1]** The job runs the CLI itself, laid out like `snapshots`: the same SHA-pinned `actions/checkout`, `dtolnay/rust-toolchain` (`1.96.0`) and `Swatinem/rust-cache`, then `cargo install cargo-audit --version 0.23.0 --locked` and plain `cargo audit`, with no `--ignore` and no `-D` flag. It fails on a vulnerability that is not informational and never on a warning, prints every warning, and gives the same verdict on `push` and `pull_request`. It replaced `rustsec/audit-check`, which reports any warning through a check run the job's read-only token cannot create and turns that refusal into a red job on `push` only (PRD §4 D59 clause (1)). The version pin sits on a `run:` line, which `verify-pins` does not read, as `cargo-insta`'s does; `d59` rows pin it and every other line of the job instead (ci-cd §2.1). Not a required status check (ci-cd §2.2). | NFR-3, NFR-9 | **M0 (T0.9)** |
| `deny` | `cargo deny check` (licenses, bans, sources, advisories; **no-git ban**: no git crate in tree; transitive budget) | NFR-6, NFR-9, NFR-10 | **M0 (T0.9)** |
| `toolchain` | pin `rust-toolchain.toml` to **stable `1.96.0`** and build the workspace with `--locked`; a green stable build (no nightly-only features) is the gate. Fails if any crate requires nightly. | NFR-12 | **M0 (T0.9)** |
| `doc-lint` | `cargo xtask doc-lint` — **doc-corpus consistency lint** (see §2.1) over the fixed 19-file corpus; catches the D-id / FR-tier / command-token / stamp / cross-ref / doc-count drift classes. Plus the knowledge-layer steps (§2.3): `cargo xtask knowledge-lint` (k1..k6, separate corpus; §2.3.2) + `scripts/knowledge/tests/run-report-gate-selftest.sh` (the gate predicate's executable proof; §2.3.3) + `scripts/knowledge/knowledge-layer-invariants.sh` (the layer's standing invariants; §2.3.6) + `scripts/knowledge/tests/knowledge-layer-invariants-selftest.sh` (that check's fixture proof; §2.3.6). | — | **M0 (T0.9)** |
| `fuzz-smoke` | short `cargo fuzz` run on the 9 ingestion targets, on a **scheduled** (nightly) workflow (`fuzz-smoke.yml`): nightly-`2026-04-01` (= rustc 1.96.0-nightly) + libFuzzer for the targets, plus a separate stable-1.96 step that runs the two `#[ignore]`d contention-lab controls (forced-spin, WAL-negative) to keep the M0 gate proven non-vacuous. Both controls are **core-independent** so they are non-flaky on the 4-vCPU runner: the forced-spin control asserts a busy-retry + CPU-burn (`cpu/wall`) hot-spin signature (not just `R > ceiling`), and the WAL-negative control drives a fixed write total — see `unblock-storage.md` and `STATUS.md` T0.8. Failure routing at M0 = just go red; `workflow_dispatch` allows a manual re-run; no issue-opening. **Repair note (post-T1.3):** this leg was effectively **DOA since T0.7/T0.9** — the former `nightly-2024-10-31` pin (cargo 1.84) predated edition 2024 (>= 1.85) + let-chains (>= 1.88) so the `unblock-*` tree could not parse, and the nested `fuzz/Cargo.toml` lacked an empty `[workspace]` table so `cargo fuzz` could not build it directly. Re-pinned to `nightly-2026-04-01` (>= the stable 1.96 target) + the `[workspace]` table added; the unwatched cron is now repaired. | NFR-16 | **M0 (T0.9)** — nightly schedule |
| `bench-gate` | HYBRID `criterion` gate (D34): a hard per-PR **generous absolute-ms** budget on a pinned ≥2-vCPU runner (`benches/storage.rs`, `benches/engine.rs` + the existing policy/render `criterion` benches wired into the SAME gate, F-7 — `cargo xtask bench-gate`) plus the **advisory/nightly 10% relative-regression report** (`cargo xtask bench-compare` vs the committed `xtask/bench-baseline.json`, homed in the `fuzz-smoke` `perf-advisory` leg, **report-only — never fails a PR/nightly**) | NFR-1 | **landed at T3.5 (P1)**; the read ceilings were **re-tightened + the advisory relative-10% leg landed at T3.5.1** (once batch hydration fixed the `collect_hydrated` N+1) |
| `scale` | 250k-issue corpus (storage-direct, validated but non-minted — D34) under the child-per-client topology (D14+D31); a **timed integration test** (`crates/unblock-storage/tests/scale.rs` + `crates/unblock-engine/tests/scale.rs`), NOT a `criterion` bench — per-PR with an explicit timeout + an `#[ignore]`-gated soak variant | NFR-2 | **owned by / lands at T3.5 (P1)** (the 250k corpus harness/`seed_corpus` is built at T3.5) |
| `no-network` | **workspace-wide no-network source-scan** — assert no networking symbols (`reqwest`, `hyper`, `std::net`, raw TLS, un-gated `axoupdater`) link into any crate except the whitelisted `self-update`-feature-gated `axoupdater` TLS path in `unblock-cli`; spot-checks the default-feature binary too. **The whitelist is a LIST and D51 makes it grow.** When REMOTE mode's client lands, `unblock-storage` gains an HTTP path behind the `remote` feature, so the scan needs a SECOND explicitly feature-gated entry or this required job fails for a reason unrelated to its own decision. Two sub-questions are open at the v1.3 lock and are named rather than answered — whether the client crate's own name joins `NETWORK_SYMBOLS` (it is not there today, so a module that names only that crate would pass the scan silently and the job's "unblock's ONLY network surface is `unblock update`" premise would go quietly false), and what the entry's path/symbol/gate triple is, mirroring the `UPDATER_PATH` + `UPDATER_EXEMPT_SYMBOL` + `assert_update_mod_gated` shape at `xtask/src/no_network.rs:41-65`, with the function itself at `:210`. | NFR-17 | **LANDS at T3.6** (workspace-wide source-scan; whitelists the `self-update` axoupdater TLS path). T3.1 already landed the crate-scoped static tripwire `tests/no_git_gate.rs` (no `Command::new("git")`/git crate/network symbol on the default build; the only network dep is behind `self-update`); T3.6 adds the workspace-wide CI `no-network` xtask job (scans all `crates/*/src` + `xtask/src`) + the default-feature binary spot-check. |
| `stress-integrity` | long-lived single-workspace stress (`crates/unblock-engine/tests/stress_longlived.rs` — a MODEST 10^3–10^4-op mixed run, NOT the 250k perf corpus, which is T3.5) + interleaved concurrent command-family integrity (`crates/unblock-engine/tests/interleaved_families.rs` — create/update/close vs export/import vs read) — INTEGRITY-only (no corruption / no partial write / linearizable; NO latency/throughput budget), with a default-CI-sized run + an `#[ignore]`-gated longer soak (NFR-5 stress/interleaving half). | NFR-5 | **DEFERRED → T3.4** (ships with the engine reliability gates + the `unblock-sync/src/atomic.rs` fault-injection seam) |
| `rate-limit` | single-MCP-server rate-limit assertions (NFR-18 rate-limit half — the `Arc<Semaphore>` chokepoint + minted `RateLimited`, D34); a cheap, **independent** `-p unblock-mcp` leg (`crates/unblock-mcp/tests/rate_limit.rs`) | NFR-18 | **LANDED at T3.5 (P2)** |
| `feature-matrix` | `cargo build -p unblock-cli --no-default-features --locked` (proves `axoupdater`/`reqwest`/`hyper` are unreachable when the `self-update` feature is off — the AUTHORITATIVE confinement proof) **plus** the default-on leg; pinned checkout/toolchain(`1.96.0`)/rust-cache | NFR-10, NFR-17 | **lands at T3.6 (P2)** |
| `verify-pins` | `cargo xtask verify-pins` — fails if any `uses:` in `.github/workflows/release.yml` (or `ci.yml`) is not pinned to a 40-char commit SHA. `dist` CLOBBERS the generated pins on every regen, so this backstops the standing NFR-9 re-pin duty; it MUST cover `actions/attest@v4` (a floating major in dist's template). | NFR-9 | **lands at T3.6 (P1)** |
| `run-report-gate` | `scripts/knowledge/run-report-gate.sh "origin/${GITHUB_BASE_REF}"` — the structural substantive-PR predicate + run-report requirement (§2.3.3); PR-only, toolchain-free; dependabot exempt by PR-author identity; required check on `main` (flip sequenced at §2.3.3) | — | knowledge-layer landing PR (post-GA) |

> **The standalone `contention` NFR-3 job is folded into `storage-testkit` at M0** — the contention lab is the M0 exit gate (T0.8) and runs as `--test contention_lab` under `storage-testkit`; the separately-owned long-lived stress half is the deferred `stress-integrity` job (T3.4).

> **DEFERRED ledger (M0 scope of T0.9).** The 11 jobs marked **M0 (T0.9)** are authored now in `.github/workflows/ci.yml` (+ the nightly `fuzz-smoke.yml`). The five genuinely-deferred jobs — **`bench-gate` (→ T3.5)**, **`scale` (→ T3.5)**, **`no-network` (→ T3.1/T3.6)**, **`stress-integrity` (→ T3.4)**, **`rate-limit` (→ T3.5)** — depend on artefacts (a `benches/` suite, the 250k corpus harness, the `unblock-cli` binary + `axoupdater`/dist surface, the fault-injection/stress-integrity harness for T3.4, the rate-limit harness for T3.5) that do not exist until their gating task lands. They are listed at the top of `ci.yml` as a comment so the gap is visible, not silent. **Landing status (as of T3.6):** `stress-integrity` landed at T3.4; `bench-gate` + `scale` landed at T3.5 (P1); `rate-limit` landed at T3.5 (P2); `no-network` + the two NEW `feature-matrix` and `verify-pins` jobs land at **T3.6** — so with T3.6 **all deferred CI jobs have landed** (the deferred ledger is empty). The per-job rows above carry the live status.

- **Action pinning (NFR-9):** every `uses:` is pinned to a 40-char commit SHA, with a trailing `# vX.Y.Z` comment. This applies to **both** the hand-authored CI and the dist-generated release workflow (post-process / pin the generated `uses:` lines; re-pin on `dist` upgrades).
- **`Cargo.lock` committed** (NFR-9); all M0 build/test jobs run `--locked`.

### 2.2 Targeted features vs `--all-features` (D15/D51/NFR-10 — the M0 gate must not link an HTTP client)

**The rule survives; its stated reason has been wrong since T0.6 and is corrected here rather than carried.** `--all-features` cannot resolve a libsql `remote` feature today, because `crates/unblock-storage/Cargo.toml` declares `remote = []` — an empty marker forwarding to nothing — and the root manifest pins `libsql` at `default-features = false, features = ["core"]`. There is no edge to resolve. What `--all-features` WILL pull once REMOTE mode lands is the storage crate's SQL-over-HTTP client and its `reqwest`/`rustls` surface (D51), which D15/NFR-10 keep **off the default path**. So the testkit clippy/test steps use **targeted features** — `-p unblock-storage --features testkit` — which is verified network-free (`testkit` pulls no deps). **Never `--all-features` in CI** until/unless remote mode is itself a tested target (v1.3). **A second, separate gap is recorded rather than closed here:** `deny.toml` sets `all-features = false` and `cargo audit` resolves the same default set, so the feature-ON leg is invisible to both supply-chain jobs (`audit` and `deny`; neither is a required status check on `main`, as PRD §4 D59 criterion (b) records; the required checks on `main` are `run-report-gate` and the macOS exclusivity job, `exclusivity (macOS, D58 criterion (f))`, per PRD §4 D58 clause (14) **[corrected, `ub-c15`]**). The spike's clean audit was measured on a scratch crate, not on these jobs. Specifying that leg is a v1.3-lock obligation.

**One thing this section has never said and should.** `crates/unblock-cli/Cargo.toml` sets `default = ["self-update"]`, so `reqwest`/`hyper`/`rustls` are ALREADY in the default workspace tree via `axoupdater` (spine §6.7 acknowledges this; this document did not). "Keep TLS off the default build" has not been literally true at WORKSPACE scope since axoupdater landed. It is true of the default STORAGE path, which is what the rule actually protects.

### 2.1 `doc-lint` — doc-corpus consistency lint

`cargo xtask doc-lint` — a mechanical, offline, sub-second lint over a **fixed 19-file corpus** (`docs/PRD.md`; the six `docs/plans/*.md` — `00-roadmap`, `01-design-spine`, `README`, `STATUS`, `ci-cd-and-distribution`, `implementation-plan`; the 12 `docs/plans/crates/unblock-*.md` incl. fuzz). `docs/PROCESS.md` and `docs/plans/templates/*` are **out of corpus**. An existence-guard FAILs on any missing **or** unexpected corpus file (a smaller-than-expected corpus is a vacuous pass). Global guards: a `CommonMark` block-fence mask (all classes skip fenced lines), an inline-code-span index (class (c) fires only in-code), a never-finding glyph set (`● ◐ — ☑ ⊘ ☐`), and an approximate-number guard (`≈`/`~`). Findings are sorted `(file, line, class)` and emitted as `path:line: [x] msg` on stderr; clean ⇒ `doc-lint OK: 19 docs, 6 classes clean` on stdout, exit 0. It checks:

- **(a) D-id coherence** — each `D-id` (D1..D59) appears with the **same** version tag, packaging, and verification scheme everywhere it is referenced (would have caught D12-vs-D17 self-update drift). *(The D-set is PRD-§4-data-driven: the lint parses the defined ids from the `| **Dx** |` rows and resolves membership against that set — the range is documentation, not a hard-coded regex; adding D59 to PRD §4 extends the set with no lint code change — as D41, D42, D43, D44, D45, D46, D47, D48, D49, D50, D51, D52, D53, D54, D55, D56, D57, D58 and D59 each did.)* **This string is one of the PROSE D-range bump sites** (the others are `CLAUDE.md`'s document map and the `xtask/src/doc_lint.rs` tokenizer comment, whose regex alternation moves with its prose) — **and the prose sites are only part of the cascade, which `docs/PROCESS.md` §3 states normatively as a LIST THAT CARRIES NO COUNT, all in the SAME commit** *(a derived count rotted here five times, the last of them into a number matching neither reading of its own enumeration; the enumeration IS the rule, and `scripts/checks/d59-rmcp3-claims.sh` pins every file the list names as carrying the live range, so the list cannot be off-by-one against itself — the reference is always the NEWEST script that carries a live-range knob, because by the self-row rule a script never pins its own knob, so the moment the list grows the previous reference stops covering it)*: the prose sites PLUS the live-range knob of each shipped required check script (`scripts/checks/d44-create-deps-claims.sh` `RANGE_RE`; `scripts/checks/ub-lp9.25-dangling-blocker-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D46 implementation commit, `scripts/checks/d46-schema-migration-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D47 implementation commit, `scripts/checks/d47-envelope-id-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D48 implementation commit, `scripts/checks/d48-stdout-channel-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D49 implementation commit, `scripts/checks/d49-startup-failure-render-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D50 implementation commit, `scripts/checks/d50-pre-handshake-gate-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D53 implementation commit, `scripts/checks/d53-request-integrity-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D54 implementation commit, `scripts/checks/d54-parse-error-id-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the `ci(d55)` commit that mints it, `scripts/checks/d55-update-refusal-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the `ci(d56)` commit that mints it, `scripts/checks/d56-organization-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the `ci(d57)` commit that mints it, `scripts/checks/d57-config-layers-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`; since the D58 SPEC commit that mints it (Miguel's ruling — the gate leads the implementation this time), `scripts/checks/d58-health-full-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`, the newest of them until D59; and, since the D59 SPEC commit that mints it (the D58 precedent), `scripts/checks/d59-rmcp3-claims.sh` `RANGE_RE` **and** `RANGE_ALT_RE`, the newest of them and so the one the reference above names). **The prose sites are PINNED by EVERY one of those scripts**, whose knobs track the LIVE range and never a frozen historical one — so a bump that stops at the prose turns those required `doc-lint` steps red for reasons unrelated to their own decisions, and a bump that moves only one script's knob turns the others red. The commit that MINTS the id carries the edit at every file in that list which ALREADY EXISTS — the **SPEC** commit, not the implementation one, because a range bump is itself normative text; a script minted later carries the live range from its own first commit, as the D46 one did. **THIS FILE'S row is ROW-ANCHORED on the class-(a) statement above, not file-level, and the reason is a defect D45 actually hit:** a file-level token check on a document that also mentions the range in explanatory prose passes even when the NORMATIVE statement still carries the retired literal — the prose satisfies the check. So the row anchors on the class-(a) line, and this document quotes the LIVE range in exactly ONE place, that normative statement; every other reference to it here is by NAME ("the live range", "the `RANGE_RE` knob"), deliberately, so no prose occurrence can ever satisfy a pin on the normative one.
- **(b) FR/NFR tier coherence** — each `FR-id`/`NFR-id` resolves to a PRD definition and carries a **consistent tier** (v1/v1.1/v1.2/v1.3/v1.4/v1.5) across all docs (would have caught the FR-25 version drift).
- **(c) command-token spelling** — every user-facing `unblock <cmd>` token is spelled identically across PRD, roadmap, README, this doc, and the cli plan (the canonical self-update token is **`unblock update`**; the `self-update` Cargo feature name is deliberately distinct, per CF-K).
- **(d) source-of-truth stamp** — the `PRD APPROVED vX.Y` stamp in every doc matches the PRD header revision (currently **v1.1**).
- **(e) cross-ref resolution** — every `§N.M` cross-reference resolves to an existing anchor.
- **(f) doc-count & RESOLVED claims** — the doc-count and "RESOLVED" claims in the README consistency report match the actual file set.

**Named sub-check (NOT a 7th class — the six above are pinned by the `doc-lint OK: 19 docs, 6 classes clean` success line):** `scripts/checks/d43-argument-boundary-claims.sh` runs as a step of the SAME required `doc-lint` job. It is the D43 cascade's **executable zero-live-hits condition**, sweeping ALL TRACKED files with `git grep` (a sweep over `*.rs` misses dotfiles and config — that is how the last live hit survives a rename). Two forbidden claim families, both case-insensitive: an **unqualified** "strictly deserialized" boundary claim with no duplicate-key qualifier on the same line, and **stale residual framing** that still says the duplicate-key class is open. Every hit must be fixed or carry an explicit allow-list entry with a reason, and the check **self-tests that every allow-list entry still matches something** — a rotted exemption silently widens the blind spot, so it fails too. Exit 0 pass / 1 block / 2 cannot-evaluate, mirroring `scripts/knowledge/run-report-gate.sh`. **There is deliberately no `expect N hits` anywhere in it:** a derived count written into prose is exactly what this repo has watched rot silently, twice.

**Named sub-check (its D44 sibling, same required `doc-lint` job, the step immediately after):** `scripts/checks/d44-create-deps-claims.sh` is the D44 cascade's **executable zero-live-hits condition** (PRD §4 D44 — the one-transaction `issue create` with implicit edge ownership). It sweeps ALL TRACKED files with `git grep`, case-insensitively, for the framing D44 retires, and it does one thing its D43 sibling does not: it also asserts the **required landings**, because a removal is only proven once its replacement is pinned. Two rule kinds, both named per row so a failure says which claim survived. **Forbidden framing** comes in three modes: `plain` (every hit blocks — these are the specific retired sentences, and they get no escape precisely because a decision row is ONE physical line, so a single `D44` on it must not excuse them); `escape` (a hit is clean when the SAME line also names `D44`, which is how a reciprocal `SUPERSEDED by D44` sentence stays legible without re-opening the claim — the escape match is case-SENSITIVE, since D-ids are uppercase); and `subject` (a generic phrase counts only on a line that is also ABOUT the create-with-deps path, so unrelated prose does not trip it). The `F15` family escapes on ANY `D4x` rather than on `D44` alone, deliberately: it targets release-scope sentences claiming no v1.0.1 work touches `unblock-engine`, and forcing each such sentence to name the DECISION it scopes is the whole repair. **The superseded D22 clause is split across two families by grammar:** `F12` keys on the verb (`paths STAY/ARE unchanged`) and therefore needs a subject regex, since `path is unchanged` on its own is a true and unrelated sentence elsewhere in the tree; `F16` keys on verbless spellings — a section header, the restatement "the bulk path is additive", and a Rust test-fn IDENTIFIER named for the retired claim, under which the suite goes green while asserting the opposite of what shipped. **Required landings** are named presence predicates over named files — the decision row, both reciprocal cross-refs, the two strengthened acceptance criteria, the retired-in-place carve-out, the spine (including the `DepInput` shape it never defined), the task DAG, both roadmaps — the markdown one twice over, once by NAME anywhere in the file (which is all that predicate proves; it does NOT pin the v1.0.1 slot) and once at the LOCATED roadmap §9 crate-impact table row marking `unblock-engine` worked in that release — and `docs/roadmap.html`, which is OUTSIDE the 19-file doc-lint corpus, so nothing else in CI can catch it — the three crate plans, the three D-range sites, the `Storage` trait doc, the contract-version literals, and this specification plus the workflow wiring (so the gate cannot be wired-but-unspecified or specified-but-unwired). **The table deliberately reaches PAST documentation, and states why rather than leaving it to inference.** (i) *The fix itself must be reached.* Those landings are almost all prose, and a prose-only table goes fully green on a tree where only prose was rewritten — the cascade would certify itself — so the table also names the **code-side teeth**: the source-less `NewDep` create-edge carrier in `crates/unblock-engine/src/session/write.rs`, and in `crates/unblock-storage/src/libsql/crud.rs` both the RESTORED create-specific duplicate guard (by code) and its `D44` marker. Each of those three had ZERO matches before the change, so none can pass vacuously. (ii) *Every removal must pin its replacement* — the same rule the forbidden families carry, applied to `crates/**`. Two files lose text, and DELETING either would clear all of its forbidden hits at once, so each has affirmative pins: `crates/unblock-mcp/tests/dep_metadata.rs` (whose deletion would remove D44's ONLY end-to-end JSON-RPC coverage) must still assert the rejection CODE **and** the created issue's hydrated edge set — the half that proves the edge landed on the MINTED id; and `crates/unblock-sync/tests/contract.rs`, whose hits are all escapable, must carry the affirmative import-leg fact naming `create_issues` as the actual entry point, so a bare `D44` token cannot clear it with the sentence still false. (iii) *One landing is keyed to a FILE, not to a spelling.* `crates/unblock-engine/tests/create_bulk.rs` carries the superseded D22 clause several times over, including one occurrence split across a line break, so the table pins that FILE affirmatively: it must name `D44`. It had ZERO matches before the change. Finally the table asserts that **`ub-lp9.25` exists in the committed tracker record `.unblock/issues.jsonl`**: PRD, spine and roadmap all cite it as a v1.0.1 **co-requisite** (Miguel's 2026-07-30 ruling that it ships in the SAME 1.0.1 cut, precisely because D44 widens the exposure it closes), and a cited-but-nonexistent id is exactly how a co-ship commitment evaporates. **This paragraph is the gate's SPECIFICATION, so it is normative over the script:** every rule kind and every landing the script enforces is named here, and a landing that exists in one and not the other is a defect to fix in the same change — a maintainer reconciling the script against an out-of-date enumeration here would legitimately delete real teeth. **Two mechanical behaviours are part of that specification and must NOT be deleted as unspecified:** the script EXCLUDES ITS OWN PATH from the sweep (its regex literals are the rules themselves, not claims about the product — without the exclusion it flags every family it defines), and the `escape` mode carries a STATED limitation rather than a hidden one: `docs/PRD.md` §4 is ONE PHYSICAL LINE per decision row, so a `D44` anywhere in a row satisfies every escapable family on that line. That is intended — a reciprocal cross-ref row IS a historical record. The contract version lives in exactly ONE knob at the top of the script. It self-tests both directions: every allow-list entry must still match a real line (a rotted exemption silently widens the blind spot) and the family table must not have shrunk (an emptied table would make every scan a vacuous pass). The only allow-listed path is the generated tracker export `.unblock/issues.jsonl`, path-keyed because `sync export` rewrites it wholesale and it necessarily quotes this very defect's own issue text. Exit 0 pass / 1 block / 2 cannot-evaluate. **Two portability rules it must keep:** every `$( … )` substitutes a FUNCTION CALL (macOS `/bin/sh` mis-parses a `case` arm's `)` inside a command substitution and still exits 0 — a vacuous pass on a developer machine), and every variable expansion uses `printf '%s\n'`, never `echo` (POSIX-mode `echo` turns a `\b` in a regex literal into a backspace, silently unmatchable). Neither is a style choice.

**Named sub-check (its D45 sibling, same required `doc-lint` job, the step immediately after the D44 one):** `scripts/checks/ub-lp9.25-dangling-blocker-claims.sh` is the D45 cascade's **executable zero-live-hits condition** (PRD §4 D45 — the dangling dependency-TARGET guard on every edge-writing path, tracked as `ub-lp9.25`). **SEQUENCING, stated first because it is the easiest thing to get wrong:** the D45 cascade lands in TWO commits — a SPEC commit carrying only normative text, then an IMPLEMENTATION commit carrying the code. The script and its workflow step belong to the SECOND, because its contract-version and action-name landings assert against the `CONTRACT_VERSION` constant and the re-blessed golden snapshots; wiring it earlier would turn a required job red for a change that has not happened yet. This paragraph is written in the FIRST commit anyway, because the specification is normative over the script and the script is reconciled against it, never the reverse. It sweeps ALL TRACKED files with `git grep`, case-insensitively, and carries FOUR rule kinds, each row named so a failure says which claim survived. **Forbidden framing** (`N` rows) uses the same three modes as its two siblings — `plain`, `escape` (clean when the SAME line also names `D45`, case-SENSITIVE, so a reciprocal `SUPERSEDED by D45` sentence stays legible) and `subject` (a generic phrase counts only on a line about this defect). The framings it retires are: the UNDERCOUNT of the edge-writing paths (D45 closes FIVE, and the two the earlier framing never named are the `issue update {parent}` reparent and `issue create_bulk`); the claim that this repair mints no decision id (it mints D45, because Miguel's 2026-07-31 ruling puts the guard in the SHARED per-record insert body and that REVERSES a shipped D44 clause, which `docs/PROCESS.md` section 3 makes ride a new id); the retracted premise that this is a class the SCHEMA should close (the column keeps no foreign key deliberately, because an external target is legitimate, so the repair is application-level and no schema change is authorised — the retired adjective is not repeated here, since that family is `plain` mode and every hit blocks, this specification included); the D44 shared-body hazard clause D45 reverses (each such family escapes on `D45`, so the historical record survives); and the two spine forward-references that declare the class OPEN. **A NEGATIVE sweep can never prove a count is gone** — a line wrapped between the numeral and the noun is unfindable in principle by any line-based regex — so every negative family is PAIRED with a positive landing, and the strongest positives are deliberately SPELLING-INDEPENDENT: they key on DURABLE IDENTIFIERS (`ub-lp9.25`, `D45`, `create_bulk`, `reparent`, `insert_issue_in_tx`, a table-row anchor) rather than on prose, because an identifier survives rewording and rewrapping while a sentence does not. **Required landings** (`P` rows, named presence predicates over named files) are: the PRD decision row and the reciprocal pointer on the D44 row; the three D-range sites at the LIVE range (named, never quoted here — quoting it in prose is exactly what made the sibling gate's own row on THIS file pass vacuously; see the class-(a) paragraph above), each pinned ROW-ANCHORED on its normative line rather than file-level, and at `xtask/src/doc_lint.rs` BOTH halves of that one line — the prose AND the tokenizer alternation — since pinning only the prose is exactly how that site rots into an undefined-D45 finding; the spine; the task DAG; the markdown roadmap by name AND at the LOCATED §9 crate-impact row marking `unblock-sync` worked in v1.0.1 (its cell is blank before D45, and the exporter repair makes that crate gain CODE); `docs/roadmap.html`, which is OUTSIDE the 19-file doc-lint corpus, so nothing else in CI can catch it; the six touched crate plans, two of them at a LOCATED row (`unblock-storage` must name `insert_issue_in_tx` on a `D45` line; `unblock-sync` must state the EDGE consequence, not merely the id); the spine's case-INSENSITIVE `external:` clause, which nothing in the tree defines before D45; the tracker record; and this specification plus the workflow wiring, so the gate cannot ship wired-but-unspecified or specified-but-unwired. **One landing is a CI STEP rather than a document, and it exists because the deliverable would otherwise be green by NON-EXECUTION:** the `dangling` findings are composed in the ENGINE, while every testkit TEST step shipped today is storage-only (`cargo test -p unblock-storage --features testkit --test contract` and `--test contention_lab`; the engine testkit lines in the workflow are a clippy step and the `scale` job). A new engine testkit cell therefore executes in NO job. This specification is normative over the wiring: the cell is hosted as `crates/unblock-engine/tests/dangling.rs` behind the engine's EXISTING `testkit` feature (which already forwards to `unblock-storage/testkit`, so no new feature surface), and the required `storage-testkit` job gains the step `cargo test -p unblock-engine --features testkit --locked --test dangling`. The workflow edit rides the IMPLEMENTATION commit — the test does not exist yet, and wiring a step for a missing target turns a required job red for a change that has not happened — and the D45 gate carries the matching landing over `.github/workflows/ci.yml` so the step cannot be quietly dropped. **Two roadmap landings are deliberately CO-OCCURRENCE predicates rather than token checks:** BEFORE this cascade, `create_bulk` and `reparent` each already appeared in that file on rows unrelated to D45 (the counts are deliberately NOT written down — a derived count in prose is exactly what this repository has watched rot, twice), so each is required to appear on a line that ALSO names this cascade — a bare token check would have passed vacuously. **Row-anchored landings** (`Q` rows — EVERY line matching the anchor must also match the requirement) are the spelling-independent core: every line in the PRD, the spine and the markdown roadmap that names `ub-lp9.25` must also name `D45`. That single shape closes both spine forward-references and every roadmap citation at once, cannot be dodged by rewrapping, and — unlike a negative family — cannot be satisfied by deleting the sentence, since a deleted anchor is no longer a claim. **Contract-version landings** (`RC` rows, one shared knob at `unblock.mcp.v1.8`) use the same three selectors as the D44 sibling — PRESENCE where a file legitimately records the whole bump chain, `EXCLUSIVE` where a file makes present-tense claims and keeps no history (`README.md`, and the GENERATED `AGENTS.md`, which publishes the id to every agent in the workspace), ROW-ANCHORED for the owning crate plan's declaring row. **One `RC` row points at another gate and is a HARD BLOCKER:** the shipped D44 sub-check hard-codes its own contract knob, and its contract table demands that literal be present in four files — so the instant D45 bumps them, THAT required job turns red for a reason having nothing to do with D44 unless its one knob moves in the SAME commit. **The D-range couples the same way but lands EARLIER, and through a live-range knob in EVERY shipped required check script, not one:** the D44 sub-check pins the three prose range sites through its `RANGE_RE` knob, and THIS script pins them through its own `RANGE_RE` **and** `RANGE_ALT_RE` — which, with the prose sites, is the cascade `docs/PROCESS.md` §3 ENUMERATES — that list is the rule and deliberately carries NO count, because a count here rotted five times, the last time into a number matching neither reading of its own enumeration. EVERY one of those knobs tracks the LIVE range, so the **SPEC** commit — the one that bumps the range to the newly-minted id — moves all of them with it, while the contract knobs wait for the implementation commit. Both are one-line edits to a sibling gate, both are enumerated here so neither is rediscovered as a mystery failure, and they ride DIFFERENT commits precisely because one guards prose and the other guards a code constant. **The table reaches PAST documentation, for the same reason its D44 sibling does:** a prose-only table goes fully green on a tree where only prose was rewritten — the cascade would certify itself — so the gate also carries **code-side teeth**, one per guarded entry point plus the exporter, the shared `external:` predicate and the new `dangling` action (whose description is contract bytes TWICE, the `#[tool(description)]` wire literal and the `capabilities()` copy, which must agree). **Two further teeth were added on 2026-08-02, when the `dangling` view's composition was amended into ONE SQL read** (PRD §4 D45 clause (6) as amended; the two-read version measured 10.72 s at 250k rows and took `doctor()` over the `scale` job's 15 s boundedness guard): they pin the new read's **join clause** and its **`ORDER BY`**, in `crates/unblock-storage/src/libsql/diagnostics.rs`. **They exist as their OWN rows rather than as a reworded rationale on the engine row, and the reason is the general one this table is built on:** the engine row keys on the composition's ONE HOME (`fn dangling_findings`), which the amendment did NOT move — only the work behind it moved — so that row would go green on a tree where the home still exists and still does the slow thing. The two new rows cannot: both matched NOTHING before the amendment, since that file carried no join over `dependencies` at all. The join row names the mutant it kills — **appending a status term to the `ON` clause**, which reports every CLOSED and TOMBSTONED blocker as dangling and is the retired fully-inclusive-filters trap returning through a new door — and the behaviour behind it is pinned by two independent cells (the engine `dangling` cell and the NFR-16 contract case), both measured RED under that mutant. The `ORDER BY` row exists because the engine-side re-sort was DELETED with the amendment (a redundant sort would mask a broken `ORDER BY`), so the snapshot-stable finding order now rests on that SQL clause alone. Those rows are **commented-out STUBS in the spec commit and are uncommented in the implementation commit** — a gate that asserts conditions over unwritten code either fails for the wrong reason or gets quietly weakened until it passes — and each stub names the MUTANT it kills, because a coverage claim is worth nothing until a mutant proves it. **Every removal must pin its replacement, applied to `crates/**` too:** the one wire cell written to anticipate this change branches on `is_error` and would therefore PASS on its other branch once the refusal lands, silently ceasing to pin anything while its docstring became false prose in a green suite — so that FILE carries an affirmative pin requiring it to name `D45`. **The allow-list has exactly TWO entries and both are path-only: the wiki run-report archive `.knowledge/wiki/runs/`, and the generated tracker export `.unblock/issues.jsonl` — the latter for the NEGATIVE families only.** Per `docs/PROCESS.md` section 8 the wiki archive is DESCRIPTIVE and never normative — a run-report records how a PAST run went, so the D44 run-report legitimately still states that run's own scope, and a later correction never rewrites it. **The tracker export is allow-listed for the same reason its D44 sibling already allow-lists it, and the earlier draft of this paragraph asserted the opposite in bold — corrected here, because a negative family on that path could never go green.** `.unblock/issues.jsonl` is ONE JSON object per LINE, so an entire issue record — description, every comment, the close reason — is a SINGLE physical line; `docs/PROCESS.md` section 6 makes that comment thread the durable per-task narrative, and the thread for `ub-lp9.25` legitimately QUOTES the framings this cascade retires, including the record's own CORRECTIVE comment ("it is NOT three edge-writing paths: there are five"), which a negative family would itself flag. The file is also regenerated WHOLESALE by `sync export` and is never hand-edited, so it is a RECORD of how the task was reasoned about, not a live claim about the product. Demanding the retired sentences vanish from it would demand deleting the history the process exists to keep.

**The teeth on that path are therefore POSITIVE and spelling-independent, not negative — and this is where the enforcement actually lives.** Three `P` rows over `.unblock/issues.jsonl` require the record to name (i) the DECISION ID `D45`; (ii) all FIVE edge-writing paths, i.e. the corrected count rather than the retired three; and (iii) the two paths the retired count never named, by their DURABLE IDENTIFIERS — `create_bulk` and `reparent`. **The wrapping hazard that forces spelling-independence everywhere else does not exist on this path, and that is why a token predicate is sound here:** a JSONL record is one physical line by construction, so no requirement can be split across a line break and become unfindable in principle. A positive row also cannot be satisfied by DELETING the sentence, which is the failure mode a negative family has; and because the file is regenerated from the live issue, the way to satisfy these rows is to update the issue over the `issue` tool and re-export in the same commit — never to hand-edit the generated file. **This paragraph is the gate's SPECIFICATION, so it is normative over the script:** every rule kind and every landing the script enforces is named here, and a landing that exists in one and not the other is a defect to fix in the same change. **The mechanical behaviours the D44 sibling specifies are part of this specification too and must NOT be deleted as unspecified:** the script excludes its own path from the sweep, the `escape` limitation on one-physical-line PRD rows is stated rather than hidden, and it self-tests both directions — every allow-list entry must still match a real line, and no rule table may have shrunk below the counts it shipped with. Exit 0 pass / 1 block / 2 cannot-evaluate, and the same two portability rules apply verbatim (every `$( … )` substitutes a FUNCTION CALL; every variable expansion uses `printf`, never `echo`).

**AMENDMENT (same v1.0.1 cut, written when the script landed — five points where the enumeration above and the shipped script had to be brought into step, recorded here rather than left as silent drift, since a maintainer reconciling the script against an out-of-date enumeration would legitimately delete real teeth).** **(i) The code-side teeth carry their OWN row prefix `PC` and their own count floor,** rather than sharing the `P` numbering: they are the only rows that make this gate unable to go green on a tree where ONLY PROSE was rewritten, and a shared floor would let a newly-added prose row mask the deletion of a code-side one. Every table is therefore floored SEPARATELY, and the shipped counts are normative: **N = 5, P = 25, PC = 12, Q = 7, RC = 6.** **(ii) The three D-range sites are counted in the `Q` table, not the `P` table** — the paragraph above already requires them row-anchored, and a row-anchored rule belongs in the row-anchored table; `xtask/src/doc_lint.rs` contributes TWO `Q` rows, one per half of its single line (the prose range and the tokenizer alternation). **(iii) The tracker record carries FOUR `P` rows, not three:** requirement (iii) above names TWO durable identifiers (`create_bulk` and `reparent`), and they are split one per row so a failure says WHICH identifier vanished — a single conjunctive row would report only that "something" was lost. **(iv) Two `PC` rows sit slightly outside a literal reading of "one per guarded path plus the exporter, the shared predicate and the new action", and both are warranted by text already in this specification:** one pins the BULK RESOLVER's call to the shared predicate (`crates/unblock-engine/src/session/bulk.rs` — the site of the retired case-SENSITIVE dialect, so "the shared predicate landed" is not proven by its definition alone), and one pins that `crates/unblock-engine/tests/dangling.rs` EXISTS, because the CI-step landing above names that exact path and a step whose target is missing turns the required job red for the wrong reason. **(v) The one contract knob tolerates an OPTIONAL BACKSLASH between the id's segments** (`unblock\\?\.mcp\\?\.v1\\?\.8`). It is still ONE knob; the tolerance is forced by the `RC` row that pins the sibling D44 gate's own knob LINE, which spells the id as a REGEX literal with real backslash bytes — a pattern demanding a literal `.` there could never match it, and that row, whose whole purpose is to stop the sibling job going red in this very commit, would fail permanently for a reason unrelated to the id being current.

**Named sub-check (its D46 sibling — and the one that is DELIBERATELY SMALL, because most of D46's teeth are not a shell gate at all):** D46 (PRD §4 — the comments forward migration, tracked as `ub-lp9.13`) enforces its own class guard in RUST, not in a script: a const-evaluated digest over the embedded DDL + `CURRENT_SCHEMA_VERSION` + the migration ladder, asserted against a hand-blessed literal, plus a ladder-contiguity assertion. Both are `const` assertions, so editing the DDL without a version bump or a forward step is a **compile error** that fires under every job that builds — `fmt` aside, that is `clippy`, `test` and the testkit steps alike — with no annotation, `cfg` or `#[ignore]` able to silence it and no ordering dependency on any lint. **What a script must still carry is the one thing a compile-time assertion cannot: its own survival.** The negative question ("did anyone edit the DDL?") is unwritable, and the positive one is trivial — so the D46 row in the `scripts/checks/` family — **`scripts/checks/d46-schema-migration-claims.sh`, named here now that it exists (it landed with the implementation, per this paragraph's own sequencing rule, after the 2026-08-03 Verify gate found it specified-but-unwritten)** — is a REQUIRED-LANDING check asserting that the two `const` assertions still exist **each in the file it actually lives in: the LADDER-CONTIGUITY one in `crates/unblock-storage/src/libsql/migrations.rs` and the CONTENT-DIGEST one beside the DDL it hashes, in `crates/unblock-storage/src/libsql/schema.rs`** (this sentence used to say "the storage migrations module" for both, which named the wrong file for one of them), **plus the THIRD `const` assertion the same Verify gate added — the one binding the sentinel's witnessed column set to the ladder's NEWEST step, which is what makes the `Storage::migrate` contract's "the newest step's own columns" true as fact rather than as prose a step 3 would falsify** (**[D57]** its `P3` row is RE-POINTED by D57's implementation commit at the step-3 assertion — the newest step's `version == CONFIG_STEP_VERSION` and its kind's discriminant equal to `Sql`'s — because step 3 took the "extend the sentinel" branch, PRD §4 D57 clause (9)) — alongside the usual positive landings (the decision id in `.unblock/issues.jsonl`, the bumped version constant (**[D57]** its `P4` row RE-POINTED by D57's implementation commit at `CURRENT_SCHEMA_VERSION: i32 = 3`), the NEW `BASELINE_SCHEMA_VERSION` constant that the frozen-baseline discipline introduces, and the step naming both post-baseline columns — the step's naming of them is the POSITIVE form of "the DDL no longer carries them", since the absence itself is unwritable as a check, and each column is pinned as the TUPLE LITERAL the ladder declares (a bare `updated_at` token would be satisfied by the file's own prose about a step that had been deleted, which is the vacuous-pass shape this repo has watched rot twice) — **and, for D46 clause (10), the identifier `schema_version_before_migrate` present in `crates/unblock-config/src/context.rs` AND in `crates/unblock-cli/src/commands/migrate.rs`, a DURABLE-IDENTIFIER landing that survives rewording**: the negative form ("nobody re-sourced `schema_from` from `MigrateOutcome`") is the unwritable kind, and the two-file co-occurrence is what proves the value is both captured and consumed rather than captured and dropped). **AND — since the tracking commit that retired the bump-site COUNT from `docs/PROCESS.md` §3 — the ROW-ANCHORED half of this script pins the LIVE D-range at EVERY file that §3 list enumerates:** the prose sites (`CLAUDE.md`'s document map, this file's class-(a) statement, and the `xtask/src/doc_lint.rs` tokenizer comment in BOTH its halves — the prose range and the regex alternation) **and the `RANGE_RE` / `RANGE_ALT_RE` knob line of each shipped required check script, this one included**, each anchored on the knob line itself so the file's own prose about the knob cannot satisfy the pin. That is what makes the §3 enumeration self-checking: a bump that misses a file, or a list that omits one, turns this required step red instead of rotting silently — which a numeral has now done five times. **SEQUENCING, same discipline the D45 sibling above states and for the same reason:** the D-range knobs move with the SPEC commit (a range bump is normative text), while the script and its workflow step belong to the IMPLEMENTATION commit, because their landings assert against code that does not exist until then. **The same split governs D46's two CODE-COMMENT supersession sites** (`crates/unblock-storage/src/libsql/schema.rs`'s DDL comment and `crates/unblock-storage/src/libsql/migrations.rs`'s module doc, named in PRD §4 D46): they ride the IMPLEMENTATION commit, because the comments they correct sit on the very constants and DDL that commit rewrites — so a spec-only tree missing them is complete, not an unfinished cascade. A spec commit that shipped the script would turn the required `doc-lint` job red against its own tree. **THE CONTRACT KNOBS ARE THE OTHER HALF OF THAT SEQUENCING, and D46 hits them even though it is a storage decision — enumerated here so it is never rediscovered as a mystery failure.** D46 attaches a self-correction hint to the stale-schema failure, which moves `ErrorCode::SchemaMismatch`'s published `hint_shape` off `none` (spine §2.2) — a byte inside `capabilities().error_codes` — so `CONTRACT_HASH` is re-pinned and `CONTRACT_VERSION` bumps `unblock.mcp.v1.8` → `unblock.mcp.v1.9` (spine §5.4 ledger; additive, hence non-breaking under D35, and the fourth such bump in this same v1.0.1 slot). **TWO shipped required check scripts each hard-code the LIVE contract id through their own `CONTRACT_RE` knob** — the D44 sub-check and the D45 sub-check named above — and both include `EXCLUSIVE`/ROW-ANCHORED rows that fail on a STALE literal, not merely on a missing one. So the instant the publishing sites move (the code constant, its independent test pin, `README.md`, the generated `AGENTS.md` contract line and the owning crate plan's declaring row), BOTH knobs must move in that SAME commit or two required jobs go red for reasons having nothing to do with D44 or D45. Those knobs ride the **IMPLEMENTATION** commit, never this spec one, because the id in code is still `unblock.mcp.v1.8` until then — the exact inverse of the `RANGE_RE` coupling one clause above, and the reason the two are stated separately rather than as one rule.

**Named sub-check (its D47 sibling — POSITIVE-ONLY, and for a different reason than the D46 one):** D47 (PRD §4 — the un-decodable envelope `id` class, tracked as `ub-cnv`) has executable teeth — the transport's `-32600` arm, the crate-private `crates/unblock-mcp/src/envelope_id.rs` predicate, the three-tier CD-7 harness and the duplex/stdio/pre-handshake suites — so a behavioural regression is a red `test`. **What no test can carry is its OWN survival, and one published artefact is invisible to every lint in this repo:** `docs/roadmap.html` sits OUTSIDE the 19-file doc-lint corpus, so a v1.0.1 card that lists a fix set missing a fix would ship unnoticed. `scripts/checks/d47-envelope-id-claims.sh` is therefore a REQUIRED-LANDING check, and it is **deliberately positive-only** — not because D47 retires no framing (it retires plenty, in `wire.rs`'s normative module doc, the crate plan's `NEVER replies` heading, the spine's two closed enumerations and NS4's docstring) but because a NEGATIVE sweep for retired wording is the same defect in disguise: a claim REWRAPPED across two lines is unfindable in principle, so the sweep goes green while the false sentence is still in the tree. Every row is instead a spelling-INDEPENDENT positive landing keyed on a durable identifier. It asserts: the predicate module and its `scan` entry point; the transport arm's compile-time reply constant; **the EXHAUSTIVE `JsonRpcMessage` match — pinned by the presence of the `Response(_)` arm, because a `_` wildcard would compile, pass every cell, and silently reopen the hole an rmcp bump adding a fifth variant would drive through**; the DECODED-key rule (`next_key::<String>`), whose violation is invisible to any hand-written test that does not happen to use the `\u`-escaped spelling; the recovered arm still passing `Some(id)`, since passing `None` there still answers, still recovers the connection and still passes every cell that does not correlate by id, while releasing no waiting peer at all; the shared corpus's `any(test, feature = "test-util")` gate, without which the in-lib cells compile away into a vacuous pass; the store-EFFECT oracle, the only assertion that kills a "rebuild it as a Request on the recovered id and deliver it" implementation; the `-32700` residual's closure by D54 recorded at the transport, on the line that names `ub-788` (since D54; until then the row pinned the residual as open); **BOTH tracker ids in `.unblock/issues.jsonl` — `ub-cnv` and the `ub-788` the D47 row NAMES as its residual, CLOSED by D54, so the top document of the hierarchy carries no dangling id**; the rendered roadmap's D47 bullet; and this gate's own two-sided wiring (SPECIFIED in this paragraph, RUNNING in the workflow), so a script that exists but is unwired fails on its own rows rather than passing silently. **It also carries the row no sibling has: `docs/PROCESS.md`'s count-free LIST naming this script** — nothing pinned that line before, which is precisely why the enumeration could rot silently, and this is the first cascade that would notice. **AND the ROW-ANCHORED half pins the LIVE D-range at EVERY file that §3 list enumerates** — the three prose sites plus the `RANGE_RE`/`RANGE_ALT_RE` knob of each shipped required script — with **its own knob deliberately un-rowed**, following the precedent its D46 sibling states: the newest script is the REFERENCE the others are compared against, and a self-row would be vacuous by construction. That is also why §2.1(a) above named THIS script rather than the D46 one, when D47 landed, as the thing that pins every file the list names, and names the newest sibling since, because the reference must always be the newest and a script never pins its own knob. **SEQUENCING, the same discipline all three siblings state:** the D-range knobs move with the SPEC commit (a range bump is normative text), while this script, its workflow step, and the two prose edits that ADD it to both enumerations belong to the IMPLEMENTATION commit — the one that actually mints the file — so no prose ever names a script that does not yet exist, and a spec-only tree that shipped it would turn the required `doc-lint` job red against itself. **THE CONTRACT KNOB IS THE INVERSE COUPLING AND IT DOES NOT MOVE HERE, stated affirmatively because an unstated "we didn't bump" is indistinguishable from an oversight:** D47 mints NO `ErrorCode` and bumps NO contract — `-32600` is `rmcp::model::ErrorCode(i32)`, a transport-layer type in another crate, so `unblock_error::ErrorCode::ALL` stays 36, `capabilities()`/`schema_bundle()` are byte-unchanged and **`unblock.mcp.v1.9` stands**. This script's `CONTRACT_RE` row therefore pins the version as UNMOVED, and a silent bump riding this decision goes red. **[D59] ROWS MOVED (PRD §4 D59 clauses (3) and (19)), in D59's IMPLEMENTATION commit:** `P2` (the reply constant), `P3` (the Notification-variant exhaustive match) and `Q12` (the recovered-id `-32600` answer) are RETIRED with the lines they pinned, each with its one-line reason in the script's header, and the floors move 13 → 11 (P) and 12 → 11 (Q); every `CONTRACT_RE` knob reads `unblock.mcp.v1.13`.

**Named sub-check (its D48 sibling — POSITIVE-ONLY, for the same reason as the D47 one plus one of its own):** D48 (PRD §4 — a subcommand whose stdout is a PROTOCOL channel reports its structured error on STDERR, tracked as `ub-og3`) has executable teeth — the injected-sink cells in `crates/unblock-cli/src/exit.rs`, the spawning `crates/unblock-cli/tests/mcp_stdout_channel.rs` suite, and the two INVERTED `mcp_lifecycle.rs` cells — so a behavioural regression is a red `test`. **But THREE of this decision's obligations are unreachable from any test at all**, which is the reason this gate exists rather than a stylistic preference: the SINGLE-CALLER invariant clause (2)'s blast-radius argument rests on (a second `into_exit` caller passing a literal `Reports` re-opens `ub-og3` with every unit and end-to-end cell still green); the FOUR residual ids clause (6) names and leaves OPEN (the first two, `ub-kp7` and `ub-b1a`, since CLOSED by D50 and by D49); and `docs/roadmap.html`, which sits OUTSIDE the 19-file doc-lint corpus, so a v1.0.1 card listing a fix set missing a fix would ship unnoticed. `scripts/checks/d48-stdout-channel-claims.sh` is therefore a REQUIRED-LANDING check, and it is **deliberately positive-only** — not because D48 retires no framing (every "structured output strictly on stdout" sentence gains a carve-out) but because a NEGATIVE sweep for retired wording is the same defect in disguise: a claim REWRAPPED across two lines is unfindable in principle, so the sweep goes green while the false sentence is still in the tree. Every row is instead a spelling-INDEPENDENT positive landing keyed on a durable identifier. It asserts: the two-valued classification TYPE (a `bool`, or a collapse to one variant, is what that row notices); **the classifier and its CONSUMER as a two-file co-occurrence — `stdout_role` in both `src/cli.rs` and `src/lib.rs`, because a classification produced and then DROPPED is a fix that does nothing. The CONSUMER half is ROW-ANCHORED on the production line and requires the `cli.command.stdout_role()` call, NOT the bare token: as a file-level token it was MEASURABLY satisfied by `lib.rs`'s own doc comment about `Command::stdout_role`, so deleting the production line and hard-coding a role at the call site compiled and left the gate silent — the exact state the row exists to catch, and the case the script's own two-rule header calls a Q row and not a P one**; the carve-out arm itself, anchored on the line that routes the `Protocol` case to the stderr sink; the sink-injected `into_exit_to` core, without which the stream CHOICE is unobservable in-process; the spawning regression file; the hardened stdout framing guard (a line that merely PARSES as JSON is not enough — the blob IS valid JSON, which is exactly how it passed for the whole life of the suite) and the `UNBLOCK_OUTPUT_FORMAT` scrub that stops a host shell making every frame-only assertion vacuous; **`ub-og3` AND all FOUR residual ids in `.unblock/issues.jsonl` — `ub-kp7`, `ub-b1a`, `ub-c5o`, `ub-5v5` — one row EACH, so a failure says WHICH id vanished and the top document of the hierarchy carries no dangling id**; the rendered roadmap's D48 bullet; this gate's own two-sided wiring (SPECIFIED in this paragraph, RUNNING in the workflow); and `docs/PROCESS.md`'s count-free LIST naming this script. **AND the ROW-ANCHORED half pins the LIVE D-range at EVERY file that §3 list enumerates** — the three prose sites plus the `RANGE_RE`/`RANGE_ALT_RE` knob of each shipped required script, now including the D47 one — with **its own knob deliberately un-rowed**, following the precedent its D46/D47 siblings state: the newest script is the REFERENCE the others are compared against, and a self-row would be vacuous by construction. **It also carries TWO STRUCTURAL checks no table row can express, because each is a RELATION rather than the presence of a string:** the single-caller count above, and that every `Command` variant is classified inside `stdout_role` — clause (2) makes the no-`_`-arm exhaustiveness NORMATIVE, but rustc only asks the question while no wildcard exists, and `Self::Mcp(_) => Protocol, _ => Reports` satisfies the classifier's own unit cell COMPLETELY (a design-Review finding, not a hypothetical). **SEQUENCING, the same discipline all four siblings state:** the D-range knobs move with the SPEC commit (a range bump is normative text), while this script, its workflow step, and the two prose edits that ADD it to both enumerations belong to the IMPLEMENTATION commit — the one that actually mints the file — so no required-STEP ENUMERATION ever lists a step that is not in the tree. (Ordinary prose may name a planned script, and the D48 PRD row does; a CI job naming a missing one fails the job.) **THE CONTRACT KNOB IS THE INVERSE COUPLING AND IT DOES NOT MOVE HERE, stated affirmatively because an unstated "we didn't bump" is indistinguishable from an oversight:** D48 mints NO `ErrorCode` (`ErrorCode::ALL` stays 36), moves no published byte and changes only which STREAM an already-formed document is written to, so `capabilities()`/`schema_bundle()` are byte-unchanged and **`unblock.mcp.v1.9` stands**. This script's `CONTRACT_RE` row therefore pins the version as UNMOVED, and a silent bump riding this decision goes red.

**Named sub-check (its D49 sibling — POSITIVE-ONLY, for the same reason as the D47/D48 ones plus one of its own):** D49 (PRD §4 — the `unblock mcp` startup-failure message DESCRIBES the refused first frame instead of quoting it, tracked as `ub-b1a`) has executable teeth — the cells behind the `test-util` seam in `crates/unblock-mcp/src/error.rs` render every arm the decision makes normative, and the four-shape cell compares whole messages byte for byte — so a behavioural regression is a red `test`. **But THREE of this decision's obligations are unreachable from any test at all**, which is why this gate exists rather than as a matter of taste: the MARKER FOLD in `crates/unblock-mcp/src/tools/bulk_markdown.rs`, where the constant and the hard-coded literal are EQUAL BYTES, so reverting `clip_header` to the literal leaves every cell green — including the shipped one that asserts that literal at the clipped header's end, which clause (5) deliberately does NOT rewrite to the constant, since an assertion comparing the constant with itself would pass for any value; the residual ids clause (6) names and leaves OPEN, THREE of them (the first, `ub-kp7`, since CLOSED by D50), of which this gate rows `ub-o8s` and `ub-wx3` while `ub-kp7` is already pinned by the D48 sibling's own `P9` row (`scripts/checks/d48-stdout-channel-claims.sh:131`), so the row absent here is coverage that exists elsewhere rather than an oversight; and `docs/roadmap.html`, which sits OUTSIDE the 19-file doc-lint corpus, so a v1.0.1 card listing a fix set missing a fix would ship unnoticed. `scripts/checks/d49-startup-failure-render-claims.sh` is therefore a REQUIRED-LANDING check, and it is **deliberately positive-only** — not because D49 retires no framing (the message no longer quotes the frame) but because a NEGATIVE sweep for retired wording is the same defect in disguise: a claim REWRAPPED across two lines is unfindable in principle, so the sweep goes green while the false sentence is still in the tree. Every row is instead a spelling-INDEPENDENT positive landing keyed on a durable identifier. It asserts: the ONE description function, without which the `Transport` display falls back to interpolating rmcp's own blob and the whole decision is undone in a single edit; the four-shape regression PIN, which clause (7) makes the pin precisely because an end-to-end cell went vacuous once D50 gated that class; and the `Cancelled` byte-identity cell, D38's measured line. **Those three rows are ROW-ANCHORED on the items' own `fn` declarations and never on a rendered message** — a bare token over the file is satisfied by a comment that still names a DELETED item, which the Verify gate MEASURED on this very file, while the messages are already asserted to the byte by the cells, so a gate that grepped them too would go red on a legitimate reword. Neither form tells a RUNNING cell from an `#[ignore]`d one; that is the required `test` job's business. **The same anchoring pins the two things a bare token cannot**: `unblock_error::clip` on the three production bindings that carry it, because both files name `clip` in their own prose and a file-level token would pass over a render that had dropped the call — the defect its D48 sibling's `Q15` row records having MEASURED; and `TRUNCATION_MARKER` on the `clip_header` line that appends it, **the only thing in the tree that can catch the fold's revert**, which clause (7) names as the one mutation no cell kills. It also asserts **`ub-b1a` AND the two residual ids it rows in `.unblock/issues.jsonl` — one row EACH, so a failure says WHICH id vanished and the top document of the hierarchy carries no dangling id**; the rendered roadmap's v1.0.1 card, anchored on that card's own D49 bullet because a bare token over the file is satisfied by any mention anywhere in it; and this gate's own three-sided wiring (SPECIFIED in this paragraph, RUNNING in the workflow, LISTED in `docs/PROCESS.md`'s count-free enumeration) — **the SPECIFIED one ROW-ANCHORED on this paragraph's own opening line**, because §2.1(a) above names the script too, so a bare token over this file stays green with this whole paragraph deleted. **AND it pins the LIVE D-range at EVERY file that §3 list enumerates** — the three prose sites, which cost FOUR rows because the `xtask/src/doc_lint.rs` tokenizer comment carries the prose range and the regex alternation on ONE physical line, plus the `RANGE_RE`/`RANGE_ALT_RE` knob of each shipped sibling script — with **its own knob deliberately un-rowed**, following the precedent its D46/D47/D48 siblings state: the newest script is the REFERENCE the others are compared against, and a self-row would be vacuous by construction. Its marginal rows are `d48`'s `RANGE_RE` and `RANGE_ALT_RE`, which nothing in the tree pinned until this script landed — the reason §2.1(a) above named THIS script as the reference until the D50 sibling below took that place. **It carries NO structural check, and the absence is stated rather than left to be noticed:** its D48 sibling has two because D48 rests on RELATIONS (a call-site count, an exhaustive classification), while D49 rests on renders its cells assert directly. **TWO ROWS ARE KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT, disclosed here rather than discovered in CI:** `ub-o8s` and `ub-wx3` reach the export only through the TRACK re-export, which `docs/PROCESS.md` §6 places after both gates on the same branch, so they go green in the same PR — whose head is what the required job evaluates. **SEQUENCING, the same discipline all five siblings state:** the D-range knobs move with the SPEC commit (a range bump is normative text), while this script, its workflow step, and the two prose edits that ADD it to both enumerations belong to the IMPLEMENTATION commit — the one that actually mints the file — so no required-STEP ENUMERATION ever lists a step that is not in the tree. **THE CONTRACT KNOB IS THE INVERSE COUPLING AND IT DOES NOT MOVE HERE, stated affirmatively because an unstated "we didn't bump" is indistinguishable from an oversight:** D49 mints NO `ErrorCode` (`ErrorCode::ALL` stays 36) and bounds the CONTENT of a message that appears in neither `capabilities()` nor `schema_bundle()`, so both are byte-unchanged and **`unblock.mcp.v1.9` stands**. This script's `CONTRACT_RE` row therefore pins the version as UNMOVED, and a silent bump riding this decision goes red.

**Named sub-check (its D50 sibling — POSITIVE-ONLY, for the same reason as the D47/D48/D49 ones plus one of its own):** D50 (PRD §4 — the pre-handshake frame gate, tracked as `ub-kp7`) has executable teeth, since the decorator's in-module cells and the repointed and inverted `mcp_lifecycle.rs` cells make a behavioural regression a red `test`. **But some of this decision's obligations sit outside the tests that carry its behaviour.** The residual ids clause (9) names are unreachable from any test at all, each one beside the work's own id, and a dangling one would leave the top document of the hierarchy citing an id the record does not carry. `docs/roadmap.html` is unreachable too, since it sits OUTSIDE the 19-file doc-lint corpus, so a v1.0.1 card listing a fix set missing a fix would ship unnoticed. **The COMPOSITION LINE is the row this gate is built around, and the claim about it is narrow.** No IN-MODULE cell of the gate reads the composition — deleting the layer at `crates/unblock-mcp/src/server.rs:468` leaves `cargo test -p unblock-mcp --lib pre_handshake` GREEN, MEASURED. The gate's own cells build the decorator directly, and the one cell that name filter also runs from outside the module (`crates/unblock-mcp/src/error.rs:528`) builds none. What goes red for that deletion is the stdio lifecycle suite in `crates/unblock-cli/tests/mcp_lifecycle.rs` and workspace clippy, which reports the unreached layer as dead code and fails under `-D warnings`. The row earns its place as the doc-lint catch, which runs in seconds where the stdio suite spawns a child per cell, and as a catch that survives a subtler deletion keeping the type constructed elsewhere, where clippy has nothing to report and that stdio suite is the other catch. `scripts/checks/d50-pre-handshake-gate-claims.sh` is therefore a REQUIRED-LANDING check, and it is **deliberately positive-only**, because a NEGATIVE sweep for the framing D50 retires is the same defect in disguise — a claim REWRAPPED across two lines is unfindable in principle, so the sweep goes green while the false sentence is still in the tree. Every row is instead a spelling-INDEPENDENT positive landing keyed on a durable identifier. **The P rows** are `ub-kp7` plus each residual id the D50 row names, in `.unblock/issues.jsonl`, **one row EACH and named rather than numbered**, because an "n of m" description rots at the next mint exactly as `d48`'s `P9` did. That export is the ONLY file the P table reads, because a bare token is a sound landing only over a file that carries no commentary about the thing, and **all three wiring files carry some — MEASURED, each with the mutation a bare token has to catch**, so the three self-wiring landings are row-anchored instead. **The Q rows** are the gate type's own declaration line, its `Transport` impl and the two crate-private functions — the receive-side classifier and the send-side latch predicate — each anchored on its own declaration, so a doc comment naming a deleted item fails the row instead of satisfying it; the composition line anchored on `VersionClampingTransport::new` and REQUIRING `PreHandshakeGateTransport::new`, so deleting the layer fails the row while the anchor survives; the EXHAUSTIVE four-variant `JsonRpcMessage` match pinned by the presence of its `Response(_)` arm, because a `_` wildcard compiles, passes every cell and reopens the hole an rmcp bump would drive through; the `send()` latch's `ServerResult::InitializeResult` pattern, which is what keeps the latch off any value the clamp above this layer can rewrite; the compile-time reply constant, required BY ITS TEXT because the cells compare against their own copy of it; the in-module cells — the gate's own, plus the composition cell in `crates/unblock-mcp/src/server.rs` that drives a real duplex through the server entry point — and the two `mcp_lifecycle.rs` cells, each on its own `fn` declaration; the new stdout-closing method in `crates/unblock-cli/tests/common/mod.rs`, without which the repointed cell provokes nothing; the `CONTRACT_RE` knob at `crates/unblock-mcp/src/options.rs` pinning `unblock.mcp.v1.9` UNMOVED; every shipped sibling's knob lines with **this script's own knob deliberately un-rowed**, following the precedent its D46/D47/D48/D49 siblings state, the newest script being the REFERENCE the others are compared against and a self-row being vacuous by construction; the three prose sites over FOUR rows, since the `xtask/src/doc_lint.rs` tokenizer comment carries the prose range and the regex alternation on ONE physical line; `docs/roadmap.html` anchored on the v1.0.1 card's own D50 bullet; this paragraph's own opening line as the SPECIFIED row, because ci-cd §2.1(a) above carries the filename too, so a bare token over this file stays green with this whole paragraph deleted; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line of that workflow naming the script and requiring the matched line to BE the run step, since a commented-out step still carries the filename; and `docs/PROCESS.md` §3's count-free LIST, anchored on this script's own entry there and requiring both knob names beside it, since §3 names the script twice and a bare token survives the entry's deletion; and the `P9` reason string of `scripts/checks/d48-stdout-channel-claims.sh`, which D50 clause (14) corrects, anchored on that row and requiring the corrected text, so a later edit restoring the retired wording goes red — the only executable pin clause (14) has. Its marginal rows are `d49`'s `RANGE_RE` and `RANGE_ALT_RE`, which nothing in the tree pinned until this script landed — the reason ci-cd §2.1(a) named THIS script as the reference until the D53 sibling below took that place. **It carries NO structural check, and the absence is stated rather than left to be noticed.** Its D48 sibling has two because D48 rests on RELATIONS, a call-site count and an exhaustive classification, while D50 rests on a decorator that is either installed or not, which the composition row reads directly, and on dispositions its cells assert frame by frame. **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT, disclosed here rather than discovered in CI.** All seven ids the P table rows already have a record in the export, because the D47, D48 and D49 cascades each exported theirs; what the TRACK re-export changes is `ub-kp7`'s STATE, and these rows pin PRESENCE, so the re-export `docs/PROCESS.md` §6 places after both gates leaves every P row green. **SEQUENCING, the same discipline every sibling states.** The D-range knobs move with the SPEC commit, because a range bump is normative text, while this script, its workflow step, and the prose edits that ADD it to both enumerations belong to the IMPLEMENTATION commit — the one that actually mints the file — so no required-STEP ENUMERATION ever lists a step that is not in the tree. **THE CONTRACT KNOB IS THE INVERSE COUPLING AND IT DOES NOT MOVE HERE, stated affirmatively because an unstated "we didn't bump" is indistinguishable from an oversight.** D50 mints NO `ErrorCode` (`ErrorCode::ALL` stays 36) and answers with rmcp's own transport-level `-32600`, which appears in neither `capabilities()` nor `schema_bundle()`, so both are byte-unchanged and **`unblock.mcp.v1.9` stands**. This script's `CONTRACT_RE` row therefore pins the version as UNMOVED, and a silent bump riding this decision goes red. **[D59] ROWS MOVED (PRD §4 D59 clauses (10), (11), (13) and (19)), in D59's IMPLEMENTATION commit:** `Q1` re-anchors on the clamp-free composition line `PreHandshakeGateTransport::new(DupScanningTransport::new(read, write), supported);`; `Q8` (the reply constant) is RETIRED and the Q floor moves 44 → 43; `Q9` and `Q18` re-point to the same in-module cells rewritten for the Request pass-through (`a_premature_request_is_passed_through_and_nothing_is_written`, `a_method_initialize_frame_with_untypeable_params_is_passed_through`); `Q19` re-points to criterion (t)'s closed-stdout cell `a_ping_first_to_a_closed_stdout_exits_0`; `Q20` re-points to `a_parse_error_frame_before_the_handshake_is_answered_on_its_id_and_the_handshake_survives` (`d54`'s `Q21`); `Q22` keeps its cell name, which now provokes its exit 1 with a write failure that is not a disconnect (tracker comment 416); every `CONTRACT_RE` knob reads `unblock.mcp.v1.13`.

**Named sub-check (its D52 sibling — the D43 shape, FORBIDDEN-ONLY):** `scripts/checks/d52-attribution-discard-claims.sh` runs as a step of the SAME required `doc-lint` job, after the D50 step. It is the D52 cascade's **executable zero-live-hits condition** (PRD §4 D52 — the wire discloses that Tier-1 attribution is accepted and discarded, tracked as `ub-lp9.22`). It sweeps ALL TRACKED files with `git grep`, case-insensitively, for three forbidden claim families. **CLM-1 is the retired field description**, `Self-reported (agent name|harness identifier|model identifier) \(capture-only\)`, and every hit outside its allow-list blocks, so a stale golden or a reverted doc-comment fails here as well as in the contract suite. **CLM-2 is the retired storage claim** that mutations carry attribution, `carry (the )?actor \+ optional Tier-1 attribution`, and every hit blocks. **CLM-3 is an unqualified recording claim**, a line matching `attribution.{0,60}(recorded|persisted|written)` that carries none of the qualifiers `D52`, `FR-22`, `\[v1\.1\]`, `discard`, `NULL`, `not bound`, `unbound` or `ub-lp9\.7`; it catches a new sentence that tells an agent its self-report is kept. Every hit must be fixed or carry an explicit allow-list entry with a reason, keyed on the line's own text except for `.unblock/issues.jsonl`, the generated tracker export, which is path-only exactly as in the D43 script. CLM-1's allow-list holds exactly the `unblock-model` `Event` lines it matches — the `harness` and `model` doc-comments in `crates/unblock-model/src/relations.rs` and their two lines in `crates/unblock-model/tests/snapshots/schema_snapshots__event.snap` — keyed by line text, because they describe the storage columns FR-22 will fill and that schema is not published over MCP. A self-test fails when an allow-list entry no longer matches a real line. **It pins NO positive landing** because the new texts are contract bytes, so `crates/unblock-mcp/tests/contract_suite.rs` already pins them through the `CONTRACT_HASH` gate, the two goldens and the live (name, description) assert, and a second pin would be a copy. **It carries NO live-range and NO contract knob**, like the D43 script, so the `docs/PROCESS.md` section 3 bump list does not name it and a later decision's bump never has to move it. By the D49/D50 convention the script and its workflow step ride the D52 IMPLEMENTATION commit, never the spec commit.

**Named sub-check (its D53 sibling — POSITIVE-ONLY, for the same reason as the D47/D48/D49/D50 ones, and carrying TWO changes' landings):** D53 (PRD §4 — request integrity under cancellation, tracked as `ub-zja`) and the D47 clause 8(v) amendment that lands in the same pull request (every out-of-band reply moved onto a spawned, parked task, tracked as `ub-nbz`, riding D47 with no new id) both have executable teeth — in-module cells in `crates/unblock-mcp/src/wire.rs` that hold the write lock and drop `receive()` once, fail the parked write, and drop `receive()` mid-line, plus the serve-loop cells in `crates/unblock-mcp/tests/receive_cancellation.rs` — so a behavioural regression is a red `test`. **What no test carries is the mechanism's own survival, the cascade, and a rendered document outside every lint corpus.** `scripts/checks/d53-request-integrity-claims.sh` is therefore a REQUIRED-LANDING check, **deliberately positive-only** for the reason its siblings give, and it carries both changes' landings in ONE file: the amendment mints no id and so earns no script, and editing the shipped `d47` table would also amend the D47 paragraph above that is normative over it; every amendment row names the change it serves. **The P rows** are `ub-zja`, `ub-nbz`, and the residual ids the two texts name (`ub-o8s`, `ub-5v5`), in `.unblock/issues.jsonl`, one row EACH, named rather than numbered. **The Q rows** are: the amendment's parked-handle field, its spawn site, the ONE write future `send()` and the reply share, the settle at the loop head and the settle in `close()`; D53's completion flag, its CONDITIONAL clear, the EOF arm that keeps an unterminated final line and the arm that marks a line complete — each anchored on its own PRODUCTION line, indentation first, so no `///` or `//!` line and no test body can satisfy it; the cells, each on its own `fn` declaration, and the small-capacity connect helper and the raw partial-write method they need in `crates/unblock-mcp/tests/common/mod.rs`, since the 1 MiB helper beside them never fills; the `CONTRACT_RE` knob pinning `unblock.mcp.v1.10` UNMOVED; every shipped sibling's knob lines with **this script's own knob deliberately un-rowed**, following the precedent its D46–D50 siblings state, its marginal rows being `d50`'s `RANGE_RE` and `RANGE_ALT_RE`, which nothing in the tree pinned until this script landed; the three prose sites over FOUR rows; the D53 row, the D47 amendment marker, the D50 reciprocal notes, the D43 reciprocal note and the crate plan's fork-doctrine sentence, each anchored on its own row or sentence; `docs/roadmap.html` anchored on the v1.0.1 card's own D53, D47 and D50 bullets; the corrected `P15` reason of `scripts/checks/d47-envelope-id-claims.sh` and the corrected `P2` and `Q19` reasons of `scripts/checks/d50-pre-handshake-gate-claims.sh`; this paragraph's own opening line as the SPECIFIED row; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line naming the script and requiring it to BE the run step, so the step's comment must not name the file; and `docs/PROCESS.md` §3 — its count-free LIST entry with both knob names, and the "always the NEWEST script" sentence, which named this script until D54's gate took the pointer and now names the NEWEST gate, the one that pins this script's knobs (D55's from D55, D56's from D56, D57's from D57, D58's since D58 took the pointer) — plus §2.1(a)'s enumeration carrying it. **What NO row can see, stated so no row is over-read:** a line grep cannot tell WHERE a line sits in the loop, so a settle moved below the read, or a second and unconditional clear, keeps every row green; the ordering cell and the mid-line drop cell go red for those. **It carries NO structural check**, since both changes rest on lines that are present or not and on behaviour their cells assert. **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT, disclosed here rather than discovered in CI.** `ub-zja` was filed after the last tracker export on `main`, so the branch re-exports `.unblock/issues.jsonl` in its OWN first commit, before the spec commit; the other ids already have records, and these rows pin PRESENCE, so the Track re-export after both gates leaves them green. **SEQUENCING.** The D-range knobs move with the SPEC commit; this script, its workflow step, and the prose edits that ADD it to both enumerations and move both "newest" pointers belong to the commit that mints the file, after the fix commits whose lines its code rows assert. **THE CONTRACT KNOB DOES NOT MOVE HERE, stated affirmatively:** neither change mints an `ErrorCode` or moves a published byte, so **`unblock.mcp.v1.10` stands**. **[D59] ROWS MOVED (PRD §4 D59 clauses (7) and (19)), in D59's IMPLEMENTATION commit:** `Q8` re-points to the EOF arm that DROPS an unterminated final line, `Q16` to the inverted cell `an_unterminated_line_split_by_a_dropped_receive_is_dropped_at_eof`, and `Q7`'s reason and the success line now say a read error KEEPS the half-read line for the re-call; every `CONTRACT_RE` knob reads `unblock.mcp.v1.13`.

**Named sub-check (its D54 sibling — POSITIVE-ONLY, for the same reason as the D47/D48/D49/D50/D53 ones):** D54 (PRD §4 — a parse error on a readable id is answered on that id, tracked as `ub-788`) has executable teeth — the `IdInserted` tier of the CD-7 harness and the byte-for-byte, non-vacuity and kind-coverage cells over `envelope_id_corpus::parse_error_corpus()` in `crates/unblock-mcp/src/wire.rs`, the recovered-id arm of the cancellation cell, the pre-handshake cell in `crates/unblock-mcp/src/server.rs`, the duplex suite `crates/unblock-mcp/tests/parse_error_id_duplex.rs` (store-effect oracle and a REAL rmcp client), and the real-binary NS2 cell correlating on id 9001 — so a behavioural regression is a red `test`. **What no test carries is the mechanism's own survival, the cascade, and a rendered document outside every lint corpus.** `scripts/checks/d54-parse-error-id-claims.sh` is therefore a REQUIRED-LANDING check, **deliberately positive-only** for the reason its siblings give. **The P row** is `ub-788` in `.unblock/issues.jsonl`; D54 names no new residual id. **The Q rows** are: the `ParseFailure` type and its `NotAMessage` variant, `parse_error_reply_id`'s declaration and its three arms (`NotJson` gives no id, `Recovered(id)` gives that id, `Absent`/`Unusable` give none), the unchanged `ErrorData::parse_error("Parse error", None)` constructor, the `Err` arm's call, and the three lines of `try_parse_with_compatibility` that classify a failure — each anchored on its own PRODUCTION line, indentation first, so no `///` or `//!` line and no test body can satisfy it; the cells, the `IdInserted` tier variant, the cancellation arm, the corpus and expected-bytes functions and the duplex and real-binary cells, each on its own declaration; the `CONTRACT_RE` knob pinning `unblock.mcp.v1.10` UNMOVED; every shipped sibling's knob lines with **this script's own knob deliberately un-rowed**, its marginal rows being `d53`'s `RANGE_RE` and `RANGE_ALT_RE`, which nothing pinned until this script landed; the three prose sites over FOUR rows; the D54 row and the `[D54]` notes on D47, D50, D53 and D43, plus NFR-18, spine §5.6, and the crate plan's fork-doctrine sentence, `src/wire.rs` row and test list; CO-OCCURRENCE rows requiring every line that names `ub-788` in the markdown roadmap, the spine, `wire.rs`, the real-binary suite and `docs/roadmap.html` to name D54 too; the markdown roadmap's D54 bullet and the rendered card's D54, D47 and D50 bullets; the corrected `P8` and success line of `d47`, `P3` of `d50`, and the retargeted `Q53` of `d53`; the T3.16 task; this paragraph's opening line as the SPECIFIED row; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line naming the script and requiring it to BE the run step, so the step's comment must not name the file; and `docs/PROCESS.md` §3 (its list entry with both knob names, and the "always the NEWEST script" sentence, which named this script until D55's gate took the pointer and now names the NEWEST gate, the one that pins this script's knobs (D56's from D56, D57's from D57, D58's since D58 took the pointer)) plus §2.1(a)'s enumeration carrying it. **What NO row can see, stated so no row is over-read:** a line grep cannot prove the recovered id reaches `park_reply`, that the `Err` arm stays the only reply site, or that a cell runs rather than is ignored; the byte cells go red for the first two. `d47`'s `Q12` stays single-sited only because D54's arm is spelled on ONE line beginning `EnvelopeId::Recovered(id)`; no row can count lines. **It carries NO structural check.** **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT:** `ub-788` already has a record in the export on `main`, and no row pins a Track-step landing (the issue's closed state, the run-report, the pull-request number). **SEQUENCING.** Unlike D53, the prose that NAMES this script rides the SPEC commit — this paragraph, §2.1(a)'s enumeration, and `docs/PROCESS.md` §3's list entry and NEWEST pointer, with `d53`'s `Q53` retargeted in that same commit — so the specification leads the script. The `d47`/`d50` reason strings it pins ride the implementation commit that records the closure at the transport. The script and its workflow step belong to the `ci(d54)` commit that mints the file, after the commits whose lines its code and cell rows assert. **THE CONTRACT KNOB DOES NOT MOVE HERE, stated affirmatively:** D54 mints no `ErrorCode` and moves no published byte, so **`unblock.mcp.v1.10` stands**. **[D59] ROWS MOVED (PRD §4 D59 clauses (2), (12) and (19)), in D59's IMPLEMENTATION commit:** `Q6` re-points to rule (γ) (the absent/unusable arm yields no id, so a strict-JSON line gets rmcp 3.10's id-less `-32600`), and `Q16` and `Q17` to the differential's `Silenced`, `Recoded` and `IdInserted` tiers graded against rmcp 3.10's live bytes; `Q3`–`Q5`, `Q7` and `Q8` hold unchanged; every `CONTRACT_RE` knob reads `unblock.mcp.v1.13`.

**Named sub-check (its D55 sibling — POSITIVE-ONLY, for the same reason as the D47/D48/D49/D50/D53/D54 ones):** D55 (PRD §4 — `unblock update` classifies GitHub's refusal of the release query, tracked as `ub-e47`) has executable teeth — the unit cells in `crates/unblock-cli/src/commands/update.rs` over `refusal_for_status` and `refusal_message`, and the hermetic `update_refusal_…` wiremock cells in `crates/unblock-cli/tests/update_verify.rs` (403 with the token unset, blank and set, 429 unset, 401 set, 401 unset through the GitHub Enterprise base-URL override the harness sets (`update_refusal_401_unset_is_config_error`), 404 set, 403 unset under `-o plain`, and 403 set on a real run), which assert the code, the exit code, `retryable` where the format carries it, and the whole `message` on at least the 429-unset, 401-set and 401-unset cells. Every run that sets a non-blank token, the token-gated cell's correct-token run included, runs with `RUST_LOG=trace` and asserts the token is on neither stream, so the HTTP stack's trace output is covered too, and every tokenless run removes `RUST_LOG`; the `-o plain` cell calls `.env_remove("RUST_LOG")` before it asserts exactly one stderr line, and asserts no `retryable` because plain output carries none. Every new cell is red on `main` at `03489ec` EXCEPT the 404 boundary cell, which pins behaviour D55 keeps — so a behavioural regression is a red `test`. **What no test carries is the mechanism's own survival, the published-text disclosure, the cascade, and the published artefacts outside every lint corpus**, which are `RELEASING.md`, the headers of `scripts/release/update-smoke.sh` and `scripts/release/update-smoke.ps1`, the env comment of `.github/workflows/update-smoke.yml`, `README.md` and `docs/roadmap.html`. `scripts/checks/d55-update-refusal-claims.sh` is therefore a REQUIRED-LANDING check, **deliberately positive-only** for the reason its siblings give. **The P row** is `ub-e47` in `.unblock/issues.jsonl`; D55 names no new residual id. **The Q rows** are: the production lines, each anchored on its own PRODUCTION line, indentation first, so no `///` or `//!` line and no test body can satisfy it — in `update.rs` the `AxoupdateError::Reqwest(` match and the `e.status().map(u16::from)` read inside `update_error`, the declarations of `fn refusal_for_status`, `fn refusal_message` and `enum TokenState`, and inside `refusal_for_status` its `403 | 429` arm and its `401` arm; in `crates/unblock-cli/src/exit.rs` the two variant declarations `UpdateRateLimited {` and `UpdateUnauthorized {` and the three `CliError::code` arms `Self::UpdateRateLimited { .. } => ErrorCode::RateLimited`, `Self::UpdateUnauthorized { .. } => ErrorCode::ConfigError` and the UNCHANGED `Self::Update { .. } => ErrorCode::InternalError`; a NEGATIVE row, the ONE exception to this gate's positive-only shape, requiring that no non-comment line of `crates/unblock-cli/src/commands/update.rs` or `crates/unblock-cli/src/exit.rs` spells `reqwest`. It matches lowercase `reqwest` case-sensitively, as `cargo xtask no-network` does with `contains("reqwest")`, on every line whose first non-blank characters are not `//`. It exists because `cargo xtask no-network` skips comment lines and exempts `#[cfg(feature = "self-update")]`-gated regions, and so does not enforce the rule in these two files; the cells, each on its own `fn` declaration — the `refusal_for_status` and `refusal_message` unit cells in `update.rs`, every `update_refusal_` cell above, the re-pinned `update_dry_run_authenticates_with_the_github_token_env`, and the UNCHANGED `update_rejects_a_tampered_download_and_swaps_nothing`; `crates/unblock-error/src/code.rs`, where the `//` comment beside `RateLimited` names D55 and the `///` text `The MCP request-rate cap fired` is still present; `crates/unblock-error/tests/exit_code_table.rs`, whose `rate_limited_is_exit_two_and_retryable` comment names D55; the `CONTRACT_RE` knob pinning `unblock.mcp.v1.10` UNMOVED; every shipped sibling's knob lines with **this script's own knob deliberately un-rowed**, its marginal rows being `d54`'s `RANGE_RE` and `RANGE_ALT_RE`, which nothing pinned until this script landed; the three prose sites over FOUR rows; the D55 row and the `[D55]` note on D34 clause (3); spine §2.2's `RateLimited` comment, the §2.3 note and the exit-boundary paragraph naming the two new variants; the `unblock-cli` crate plan's `CliError` row and its `src/exit.rs`, `src/commands/update.rs` and `tests/update_verify.rs` rows, and the `unblock-error` crate plan's `ErrorCode` bullet; §4's D55 bullet in this file, beside its `AXOUPDATER_GITHUB_TOKEN` bullet; `RELEASING.md` §5 step 3, the two smoke-script headers and the `update-smoke.yml` env comment, each naming `RATE_LIMITED` keyed by the step and the querying binary's version; the `README.md` Self-update lines naming `AXOUPDATER_GITHUB_TOKEN` and, on the line carrying `(D55, from v1.0.2)`, the 401 / `CONFIG_ERROR` refusal code; the v1.0.2 subsection of the markdown roadmap and its D55 bullet, and the RENDERED v1.0.2 card's D55 bullet; the T3.17 task; this paragraph's opening line as the SPECIFIED row; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line naming the script and requiring it to BE the run step, so the step's comment must not name the file; `docs/PROCESS.md` §3 (its list entry with both knob names, and the "always the NEWEST script" sentence, which named this script until D56's gate took the pointer and now names the NEWEST gate, the one that pins this script's knobs — D56's from D56, D57's from D57, D58's since D58 took the pointer) plus §2.1(a)'s enumeration carrying it; and the retargeted `Q53` of `d53` and `Q67` and `Q72` of `d54`, which name the NEWEST gate (D56's from D56, D57's from D57, D58's since D58 took the pointer). **What NO row can see, stated so no row is over-read:** a line grep cannot prove that the token never reaches the mapper, that the exit code ignores the token state, that `update_error` is the only mapper on every `map_err` site, or that a cell runs rather than is ignored. The cells cover less than that list. They go red when the exit code depends on the token state, and when a token is RENDERED on either stream. They cannot see a token that reaches the mapper without being rendered. And no refusal cell reaches the dry-run `is_update_needed` `map_err` site, because `query_new_version` fails first, so only review keeps that site on `update_error`. The `code.rs` row proves the published `RateLimited` text is PRESENT, not that it is byte-identical; byte identity is the `CONTRACT_HASH` gate's job. **It carries NO structural check.** **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT:** `ub-e47` already has a record in the export on `main`, and no row pins a Track-step landing (the issue's closed state, the run-report, the pull-request number). **SEQUENCING.** As with D54, the prose that NAMES this script rides the SPEC commit — this paragraph, §2.1(a)'s enumeration, and `docs/PROCESS.md` §3's list entry and NEWEST pointer, with `d53`'s `Q53` and `d54`'s `Q67` and `Q72` retargeted in that same commit — so the specification leads the script. The IMPLEMENTATION commit carries the code, the doc comments, the `refusal_for_status` and `refusal_message` unit cells in `update.rs`, and the re-pinned `update_dry_run_authenticates_with_the_github_token_env` (its mock gains the 401 answer for a wrong bearer), because that existing cell asserts exit 1 and turns `cargo test` red without it. The TEST commit carries only the new `update_refusal_…` cells. The script and its workflow step belong to the `ci(d55)` commit that mints the file, after both. Every commit of the branch passes `cargo test --workspace`. **THE CONTRACT KNOB DOES NOT MOVE HERE, stated affirmatively:** D55 mints no `ErrorCode`, moves no published byte and keeps the `RateLimited` description word for word, so **`unblock.mcp.v1.10` stands**.

**Named sub-check (its D56 sibling — POSITIVE-ONLY save ONE negative row, for the same reason as the D47/D48/D49/D50/D53/D54/D55 ones):** D56 (PRD §4 — the FR-6 remainder: label rename and catalog, the epic rollup read and the explicit close of eligible epics, tracked as `ub-lp9.1`) has executable teeth — the storage contract cells in `crates/unblock-storage/src/testkit.rs` (`contract_list_all_labels_…`, `contract_rename_label_…`, `contract_close_issues_…`, each registered in the testkit runner beside `contract_epic_child_rollup`), the libsql unit cell reading the committed-mutation counter across a rename, the engine cells in `crates/unblock-engine/tests/organization.rs` (`organization_…`: the one-predicate equality with `stats.epics_eligible`, the dry run holding the permit and the `.write.lock` while writing nothing, the A→B→leaf cascade closing `[B, A]` in one run with the dry run reporting the same list, the real close under that guard), the MCP cells driving the four new arms end to end, and the `capabilities`/`schema_bundle` goldens with `CONTRACT_HASH` — which together cover PRD §4 D56 clause (10) criteria (a)–(p), so a behavioural regression is a red `test`. **What no test carries is the mechanism's own survival, the documentation edits this decision makes across the tree, and the published artefacts outside every lint corpus** (`README.md`'s tool table and `docs/roadmap.html`). `scripts/checks/d56-organization-claims.sh` is therefore a REQUIRED-LANDING check, **deliberately positive-only** for the reason its siblings give, with ONE negative row. **The P row** is `ub-lp9.1` in `.unblock/issues.jsonl`; D56 names `ub-bnb` (bd's open-children close guard) as OUT of scope, and no row pins it. **The Q rows** are: the production lines, each anchored on its own PRODUCTION line, indentation first, so no `///` or `//!` line and no test body can satisfy it — in `unblock-model` the declarations `pub struct LabelCount {`, `pub struct LabelRename {` and `pub struct CloseEligibleOutcome {`; in `crates/unblock-storage/src/trait_def.rs` the trait declarations `async fn list_all_labels(`, `async fn rename_label(` and `async fn close_issues(`; in `unblock-engine` the declarations `pub(crate) fn is_eligible_for_close(` and `pub(crate) fn cascade_close_set(` in `src/epic.rs`, its CALL in `src/diagnostics.rs` (the `stats.epics_eligible` path, so the inline filter cannot come back), and the four `pub async fn` declarations `list_all_labels`, `rename_label`, `epic_statuses` and `close_eligible` in `src/session/organization.rs`, with the `"All children completed"` reason literal; in `unblock-mcp` the input arms `Labels {` and `Epics {` in `tools/query.rs` and `Relabel {` and `CloseEligible {` in `tools/issue.rs`, the output arms `Labels(LabelList)`, `Epics(EpicStatusList)`, `Relabel(LabelRename)` and `CloseEligible(CloseEligibleOutcome)` in `tools/output.rs`, the `pub epic_ids: Vec<String>` field of `CloseEligibleOutcome` in `unblock-model` (so the key can never fall back to `close`'s `closed`), and BOTH copies of each new tool description — "Query issues: list, ready, blocked, search, count, stale, labels, or epics." in `tools/query.rs` and `resources/capabilities.rs`, and the `issue` text naming `relabel, or close_eligible issues` in `tools/issue.rs` and `resources/capabilities.rs`; a NEGATIVE row, the ONE exception to this gate's positive-only shape, requiring that no non-comment line under `crates/unblock-storage/src/libsql/` spells `OR IGNORE`, case-insensitively, so the merge-before-rename rule of D56 clause (5) cannot be replaced by an ignore-on-conflict insert (the strict label INSERT is the spine §3.2.1 tripwire, and no line test can prove the ORDER of the merge DELETE and the rename, which the `contract_rename_label_…` merge cell does); the cells, each on its own `fn` declaration — the three storage contract-cell families above and their runner registrations, and the `organization_…` engine cells; the `CONTRACT_RE` knob pinning `unblock.mcp.v1.11` — the LIVE id from this script's first commit — together with `CONTRACT_VERSION` in `crates/unblock-mcp/src/options.rs`, the `tests/public_api.rs` pin, `README.md` and the unblock-mcp plan's declaring row; every shipped sibling's knob lines with **this script's own knob deliberately un-rowed**, its marginal rows being `d55`'s `RANGE_RE` and `RANGE_ALT_RE`, which nothing pins until this script lands; the three prose sites over FOUR rows; the D56 row and the `[D56]` notes on FR-6, FR-20 and the PRD §7 `EpicStatus` row; spine §3.2.1's "Organization (D56" paragraph, the two D56 rows of its EventType-per-mutation table, the §4.1 organization block and the §5.4 D56 ledger entry; the engine plan's `src/session/organization.rs` and `src/epic.rs` rows, the storage plan's D56 trait bullet and the unblock-mcp plan's RESOLVED OQ-3; the roadmap §2 `[D56]` note and the RENDERED v1.1 card's FR-6 bullet; `README.md`'s tool-table lines naming `relabel` and `labels`; the T4.1 task; this paragraph's opening line as the SPECIFIED row; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line naming the script and requiring it to BE the run step; `docs/PROCESS.md` §3 (its list entry with both knob names, and the "always the NEWEST script" sentence, which named this script until D57's gate took the pointer and now names the NEWEST gate, the one that pins this script's knobs) plus §2.1(a)'s enumeration carrying its knobs; and the retargeted `Q53` of `d53`, `Q67` and `Q72` of `d54`, and `Q78`, `Q80`, `Q81` and `Q82` of `d55`, each of which names the NEWEST gate (D57's from D57, D58's since D58 took the pointer, which retargeted this script's own `Q101` and `Q103`–`Q109` to it as well). **What NO row can see, stated so no row is over-read:** a line grep cannot prove that `close_issues` reuses `update_issue`'s in-transaction body rather than a second copy, that the cascade set is computed under the guard, that `close_issues` skips an already-closed row before the shared body, that `RecordingStorage` records the two new mutations, that a merged issue gets no `LabelAdded`, or that a cell runs rather than is ignored — the contract and engine cells carry those. **It carries NO structural check.** **THE PRE-FIX TREE is `main` at `b73749a`, the tree before D56's spec commit, and every row asserting a NEW landing is red there**; exactly two rows are green there by design, the P row and the negative `OR IGNORE` row, because they pin what already holds. **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT:** `ub-lp9.1` already has a record in the export on `main`, and no row pins a Track-step landing (the issue's closed state, the run-report, the pull-request number). **SEQUENCING.** As with D55, the prose that NAMES this script rides the SPEC commit — this paragraph, §2.1(a)'s enumeration, and `docs/PROCESS.md` §3's list entry and NEWEST pointer, with the seven pointer rows above retargeted in that same commit — so the specification leads the script. The IMPLEMENTATION commit carries the code, the doc comments, the contract bump with its re-blessed goldens, README and every sibling's `CONTRACT_RE` knob; the TEST commit carries the new cells; the script and its workflow step belong to the `ci(d56)` commit that mints the file, after both. Every commit of the branch passes `cargo test --workspace`. **THE CONTRACT KNOB MOVES, stated affirmatively:** D56 adds four arms and two descriptions to the published documents, so `unblock.mcp.v1.10` becomes **`unblock.mcp.v1.11`** in the implementation commit (spine §5.4 D56 entry).

**Named sub-check (its D57 sibling — POSITIVE-ONLY save ONE negative row, for the same reason as the D47/D48/D49/D50/D53/D54/D55/D56 ones):** D57 (PRD §4 — FR-13 full: six config layers under one order, the user and DB layers limited to the three layer keys (`jsonl_export` excluded until `ub-p1h`) with a typed refusal of a startup key, the `issue` tool's `config` action as the DB layer's writer, live reload of the runtime keys and schema step 3, tracked as `ub-lp9.2`) has executable teeth — the storage contract cells in `crates/unblock-storage/src/testkit.rs` (`contract_config_…`, registered in the testkit runner), the NFR-19 seed-stamp-2 cell in `crates/unblock-storage/tests/migrations.rs`, the config cells (`tests/precedence.rs` grown to six layers with its new golden resolution, the `user_config.rs`/`db_layer.rs`/`reload.rs` unit cells), the engine cells in `crates/unblock-engine/tests/config.rs` (`config_…`: set-then-search on one live session, the actor reload, validation before commit, the locking split), the MCP cells in `crates/unblock-mcp/tests/config.rs`, the duplicate-key corpus cell for the `config` arm, the per-branch lying-stamp cells in `tests/migrations.rs`, the `config_toml` fuzz target, and the `capabilities`/`schema_bundle` goldens with `CONTRACT_HASH` — which together cover PRD §4 D57 clause (12) criteria (a)–(o), so a behavioural regression is a red `test`. **What no test carries is the mechanism's own survival, the documentation edits this decision makes across the tree, and the published artefacts outside every lint corpus** (`README.md`'s tool table and `docs/roadmap.html`). `scripts/checks/d57-config-layers-claims.sh` is therefore a REQUIRED-LANDING check, **deliberately positive-only** for the reason its siblings give, with ONE negative row. **The P row** is `ub-lp9.2` in `.unblock/issues.jsonl`. **The Q rows** are: the production lines, each anchored on its own PRODUCTION line, indentation first, so no `///` or `//!` line and no test body can satisfy it — in `unblock-model` the `pub const fn is_blocking(self)` declaration on `ConfigFaultKind`, anchored in `crates/unblock-model/src/results.rs` (file-scoped and `(self)`-exact, because `dependency.rs` already declares a `pub const fn is_blocking(&self)` that a crate-wide row would match on the pre-fix tree) and the declarations `pub enum ConfigSource {`, `pub struct ConfigEntry {`, `pub struct ConfigFault {` and `pub struct DbConfigFault {`; in `crates/unblock-storage/src/trait_def.rs` the trait declarations `async fn read_config(`, `async fn set_config(` and `async fn unset_config(` (NOT commented); in `crates/unblock-storage/src/libsql/` the step-3 `MigrationKind::Sql(` entry carrying `CREATE TABLE IF NOT EXISTS config`, the `CONFIG_STEP_COLUMNS` declaration, a `COMMENTS_STEP_COLUMNS` read inside `witness_newest_step` (so the sentinel keeps witnessing step 2 — green on the pre-fix tree by design), the `gaps: Vec<SchemaGap>` field of `StorageError::Migration` and the `pub enum SchemaGap {` declaration in `crates/unblock-storage/src/error.rs` (the lying-stamp dispatch's structured carrier), the sentinel-subject const assertion naming the version-3 `Sql` step, and `CURRENT_SCHEMA_VERSION: i32 = 3`; in `unblock-config` `pub fn user_config_path(`, `pub fn load_user_config(`, `pub fn user_output_format(` and the `XDG_CONFIG_HOME` read in `src/user_config.rs`, `pub fn decode_db_rows(` in `src/db_layer.rs`, `pub(crate) fn db_layer(` in `src/db_layer.rs`, `pub fn new(`, `pub fn reload_runtime(`, `pub fn classify_runtime_key(` and `pub fn canonicalize_runtime_value(` in `src/reload.rs`, the `StartupKeyInRuntimeLayer {`, `UnknownKey {` and `FaultyDbConfig {` variants in `src/error.rs`, and the `User(` and `Db(` arms of the crate-private `ConfigLayer` in `src/merge.rs`; in `unblock-engine` the four `pub async fn` declarations `config_get`, `config_list`, `config_set` and `config_unset` in `src/session/config.rs`, the `runtime: Arc<std::sync::RwLock<Arc<RuntimeConfig>>>` field in `src/session/mod.rs` and the transparent `Config {` source in `src/error.rs`; in `unblock-mcp` the input arm `Config {` in `tools/issue.rs`, the output arm `Config(ConfigList)` in `tools/output.rs`, the `"action":"config"` corpus cell in `src/duplicate_key_corpus.rs`, and BOTH copies of the new `issue` description — the text naming `or get, set, unset and list runtime configuration with config` in `tools/issue.rs` and `resources/capabilities.rs`; in `unblock-cli` the `user_output_format` call in `src/output.rs` and the `load_user_config` call in `src/commands/init.rs`; in `unblock-error` the `hint_shape` arm-head line `Self::ValidationFailed | Self::SchemaMismatch | Self::ConfigError => {` in `src/code.rs` (rustfmt splits the arm at the default 100 columns, so the anchor is the head line, not a single-line arm); the `config_toml` `[[bin]]` in the fuzz manifest; a NEGATIVE row, the ONE exception to this gate's positive-only shape, requiring that no `Cargo.toml` in the workspace names the `directories` crate, so the user path can never fall back to the platform-native directories D57 clause (3) rejects; the cells, each on its own `fn` declaration — the `contract_config_…` family and its runner registration, the `config_…` engine and mcp cells, and the six-layer golden's snapshot file; the `CONTRACT_RE` knob pinning `unblock.mcp.v1.12` — the LIVE id from this script's first commit — together with `CONTRACT_VERSION` in `crates/unblock-mcp/src/options.rs`, the `tests/public_api.rs` pin, `README.md` and the unblock-mcp plan's declaring row; the D46 sibling's `P3` and `P4` rows as RE-POINTED by the implementation commit (the step-3 sentinel assertion and `= 3`) and the D56 sibling's `Q26` and `Q27` rows as RE-POINTED there (`restore, relabel, or close_eligible issues[.,]`); every shipped sibling's knob lines with **this script's own knob deliberately un-rowed**, its marginal rows being `d56`'s `RANGE_RE` and `RANGE_ALT_RE`, which nothing pins until this script lands; the three prose sites over FOUR rows; the D57 row and the `[D57]` notes on FR-13, D10, D46, D56, FR-20 and the PRD §7 on-disk-artifacts row; spine §2.1's `[D57]` `ConfigError` note, §3.2.1's "Config table (D57" paragraph and its EventType row, §4's "Layered configuration — FR-13 full (D57" block, the §4.1 runtime-configuration block and the §5.4 D57 ledger entry; the config plan's v1.1 heading and its `src/user_config.rs`, `src/db_layer.rs` and `src/reload.rs` rows, the storage plan's `[D57]` trait bullet, the engine plan's `src/session/config.rs` row, the unblock-mcp plan's D57 row, and `docs/plans/README.md`'s CORRECTED CF-E resolution; the roadmap §2 `[D57]` note and the RENDERED v1.1 card's FR-13 bullet; `README.md`'s tool-table line naming `config`; the T4.2 task; this paragraph's opening line as the SPECIFIED row; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line naming the script and requiring it to BE the run step; `docs/PROCESS.md` §3 (its list entry with both knob names, and the "always the NEWEST script" sentence, which named this script until D58's gate took the pointer and now names the NEWEST gate, the one that pins this script's knobs) plus §2.1(a)'s enumeration carrying its knobs (it named this script the newest until D58's gate took the pointer, when `Q150` was reworded); and the retargeted `Q53` of `d53`, `Q67` and `Q72` of `d54`, `Q78`, `Q80`, `Q81` and `Q82` of `d55`, and `Q101`, `Q102` (reworded so it stops calling `d56` the newest) and `Q103`–`Q109` of `d56` — every one of which, with this script's own `Q149` and `Q151`–`Q166` (all but `Q159`, whose requirement names no gate), the D58 spec commit retargeted to the NEWEST gate. **What NO row can see, stated so no row is over-read:** a line grep cannot prove that `config_set` validates and reloads BEFORE it commits, that a bad DB row fail-closes every gated method while `open`, `config unset` and `shutdown` stay reachable, that a `config_unset` with no row swaps the snapshot (the cross-process repair), that `init` checks `is_blocking()` after its open, that the hint dispatches on `gaps` rather than `from == to`, that the commit and the swap cannot be separated by cancellation, that the swapped snapshot reaches the live `Arc<Session>`, that every mutation reads the snapshot once after `acquire()`, that a startup key is refused rather than skipped, that `RecordingStorage` records the two new mutations, or that a cell runs rather than is ignored — the engine, mcp and contract cells carry those. **It carries NO structural check.** **THE PRE-FIX TREE is `main` at `533453a`, the tree before D57's spec commit, and every row asserting a NEW landing is red there**; exactly THREE rows are green there by design, the P row, the negative `directories` row and the `COMMENTS_STEP_COLUMNS`-read row (the sentinel already witnesses step 2 on `main`; the row pins that the D57 union KEEPS that half), because they pin what already holds. **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT:** `ub-lp9.2` already has a record in the export on `main`, and no row pins a Track-step landing (the issue's closed state, the run-report, the pull-request number). **SEQUENCING.** As with D55 and D56, the prose that NAMES this script rides the SPEC commit — this paragraph, §2.1(a)'s enumeration, and `docs/PROCESS.md` §3's list entry and NEWEST pointer, with the pointer rows above retargeted in that same commit — so the specification leads the script. The IMPLEMENTATION commit carries the code, the doc comments, the schema step with its re-blessed digest, the re-pointed D46 `P3`/`P4` rows and D56 `Q26`/`Q27` rows, the contract bump with its re-blessed goldens, README and every sibling's `CONTRACT_RE` knob; the TEST commit carries the new cells; the script and its workflow step belong to the `ci(d57)` commit that mints the file, after both. Every commit of the branch passes the workspace suite in CI. **THE CONTRACT KNOB MOVES, stated affirmatively:** D57 adds one input arm, one output arm, one description change and one `hint_shape` move (`CONFIG_ERROR` → `contextual_text`) to the published documents, so `unblock.mcp.v1.11` becomes **`unblock.mcp.v1.12`** in the implementation commit (spine §5.4 D57 entry).

**Named sub-check (its D58 sibling — POSITIVE-ONLY save TWO negative rows, for the same reason as the D47/D48/D49/D50/D53/D54/D55/D56/D57 ones; and the FIRST gate minted in its decision's SPEC commit):** D58 (PRD §4 — FR-16 full: the four health levels defined by repair path, `unblock doctor --repair` with a pre-open exclusive window and an online `Session::recover()`, evidence under `.unblock/.recovery/`, the refusal to recreate a LOST database and `init`'s database-only recovery mode, tracked as `ub-lp9.3`) will have executable teeth — the cells PRD §4 D58 clause (12) names: the golden class table and the taxonomy proptests in `unblock-health`, the table-driven integrity-row cells, the `contract_health_facts_…`/`contract_repair_…` storage cells registered in `run_storage_contract_suite`, `crates/unblock-storage/tests/exclusive_window.rs` (criterion (f), MEASURED, with its control cell), `crates/unblock-engine/tests/health.rs`, the cli cells in `tests/migrate_doctor.rs`, the `scale.rs` timing and the unchanged `capabilities`/`schema_bundle` goldens; the criterion (f) cells also run on macOS in the REQUIRED `exclusivity-macos` job (§2's job table: `macos-15`, SHA-pinned `Swatinem/rust-cache`), which lands with them in T4.3's TEST commit. **What no test carries is the specification's own survival, the cascade this decision makes across the tree, and the published artefact outside every lint corpus** (`docs/roadmap.html`). `scripts/checks/d58-health-full-claims.sh` is therefore a REQUIRED-LANDING check, deliberately positive-only for the reason its siblings give, with TWO negative rows that are dependency and code rules rather than prose sweeps: no non-comment line of `crates/unblock-health/Cargo.toml` names `unblock-storage` (D29 clause F3, kept by D58 clause (4)), and no non-comment line of any crate's production source (`crates/*/src/*.rs`) spells a `VACUUM` statement, in any letter case, other than `VACUUM INTO` (D58 clause (3)); the IMPLEMENTATION commit adds a THIRD, that no non-comment line of `crates/unblock-cli/src/commands/doctor.rs` calls `integrity_check(` — the cli half of criterion (d), which no in-process counter can observe across the spawned binary. **The P rows** are `ub-lp9.3` and `ub-c15` in `.unblock/issues.jsonl`. **The Q rows, as minted in the SPEC commit,** are: every shipped sibling's `RANGE_RE`/`RANGE_ALT_RE` knob lines with **this script's own knobs deliberately un-rowed**, its marginal rows being `d57`'s two, which nothing pins until this script lands; the UNMOVED contract — every sibling's `CONTRACT_RE` knob and `CONTRACT_VERSION` in `crates/unblock-mcp/src/options.rs`, each still `unblock.mcp.v1.12` (criterion (p)); the three prose sites over FOUR rows; this paragraph's opening line as the SPECIFIED row; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line naming the script and requiring it to BE the run step; `docs/PROCESS.md` §3 (its list entry with both knob names, and the "always the NEWEST script" sentence) plus §2.1(a)'s enumeration naming it as the newest; the retargeted `Q53` of `d53`, `Q67` and `Q72` of `d54`, `Q78`, `Q80`, `Q81` and `Q82` of `d55`, `Q101` and `Q103`–`Q109` of `d56`, and `Q149` and `Q151`–`Q166` (all but `Q159`) of `d57`, with `d57`'s `Q150` reworded so it stops calling `d57` the newest; the D58 row's load-bearing claims (its tracker id, the supersession of D29 clause F5, `ub-p1h` not a prerequisite, the four index-only message shapes and the fail-safe `Unsafe` for every other row, NO `VACUUM`, the greatest-rowid `metadata` keep rule, the never-lowering counter raise, `locking_mode=EXCLUSIVE` as the proof's first statement and the cited "EXCLUSIVE and IMMEDIATE are the same in WAL mode", the never-renamed `-wal`, the `howtocorrupt.html` section 2.2 descriptor rule, `ConfigError::DatabaseMissing` onto the existing `DatabaseNotFound`, the exit by level, the parameterless `recover()`, the run-directory layout, LOCAL MODE ONLY, the unmoved contract and criterion (f) as MEASURED on Linux and macOS; and, since design Review round 1, evidence NEVER auto-deleted, a run that repaired nothing never reported as success, the ONE `lost_database` predicate on the `.write.lock` marker and its accepted limit, the read-only non-migrating dry run, quarantine only after EXACTLY `SQLITE_NOTADB` (that quarantine is WITHDRAWN by the D58 Unsafe-gate amendment, tracker comment 389 — the row now pins the retained record text), the window's refusal while this process holds a libsql connection, Windows documented as unmeasured; and, since design Review round 2, the `.write.lock` probe that never creates the marker, `unblock init`'s database-only recovery mode, the not-committed-lock assumption with its accepted limits, the per-file connection registry, the in-repair migrate on the held write connection, the hot-journal session-less report, and the REQUIRED macOS job); the `[D58]` notes on D29, D27, D14, D31 and D46, FR-16's correction and its `*AC (v1.1, D58)*` pointer, PRD §7's two rows, §8.2, §12.4, §12.5, §13 and RK-5; spine §2.3's note, §3.1's health types and its never-lowering `RaiseChildCounter`, §3.2's `health_facts`/`repair` declarations, their "no default body" line and the CF-E withdrawal, the two D31 notes that no longer call `OrphanedLockFile` unchanged, §3.3's pre-open primitives bullet, §4's `open_with_cli` and `StorageOpenMode`, §4.1's `HealthReport`, `doctor` and `recover` lines, and §5b's doctor paragraph; the REWRITTEN health plan's status, dependency, `integrity.rs` and `file_state.rs` rows, the engine plan's `src/preopen.rs` row, the cli plan's `doctor.rs` row, the storage plan's trait bullet, the config plan's D58 bullet, the sync plan's scanner note and `docs/plans/README.md`'s CF-E note; the markdown roadmap's FR-16 row with its corrected crate list and the RENDERED v1.1 card's FR-16 bullet; the T4.3 task, its acceptance letters and the §9 backlog line; this repository's `.gitignore` line ignoring `.unblock/.recovery/`; and the `exclusivity-macos` row of §2's job table. **THE IMPLEMENTATION AND TEST COMMITS EXTEND IT**, each row landing in the SAME commit as the line it pins and the Q floor raised there: on PRODUCTION lines (indentation first, so no `///` line and no test body can satisfy them) the `health_facts`/`repair` trait declarations and their `RecordingStorage` `record()` delegation, `RecoveryPathOutsideWorkspace`, `probe_write_lock` and `exclusive_window` with the `locking_mode=EXCLUSIVE` statement, `pub fn classify(` and `pub fn classify_integrity_row(` in `unblock-health`, the four index-only shapes in `src/integrity.rs`, the `unblock_sync::scan_conflict_markers` call, `ConfigError::DatabaseMissing` and its `DatabaseNotFound` arm, `lost_database`, `live_connections_to`, `LibsqlStorage::open_local_read_only`, `StorageOpenMode`, `create_db`, `open_with_cli` reading `no_db`, `gather_preopen`/`repair_preopen`, `HealthReport`, the `doctor(&self, preopen` signature, `DoctorArgs` with `repair`; and on their own declarations the cells criteria (a)–(p) name. **THE AMENDMENT ROWS** `Q243`–`Q277` pin D58's amendments: the measured hot-journal note, its criterion (g) wording and the spine's never-renamed rolled-back journal (`Q243`–`Q245`); the Unsafe gate of tracker comment 389 in the D58 row, criteria (a), (b) and (h), and spine §4.1's (3b) and §5b's (i-b) (`Q246`–`Q251`); the confinement amendment of tracker comment 388 (`Q252`); capture-before-touch of tracker comments 390 and 393 in clause (8), criterion (g), spine §4.1 and §5b, with the 64 MiB cap (`Q253`–`Q257`, `Q268`–`Q272`); and their code and cell landings (`Q258`–`Q267`, `Q273`–`Q277`). **THE `ub-2vp` ROWS** (criterion (n)'s descriptor-close lock-loss cells, tracker comment 432): the spec commit adds `Q278`–`Q282` — the D58 (n) amendment anchor, the spine §3.1 testkit setters `with_after_exclusive_lock` and `with_after_evidence_check`, and the fd7 citations in PRD clause (6)(c) and spine §3.3 step (c); the storage test commit adds `Q283`–`Q291`, one per cell declaration fd0, fd1, fd2, fd3, fd4, fd5, fd5c, fd7 and fdp in `crates/unblock-storage/tests/exclusive_window.rs` (fd6 gets its row only once pinned after the measurement); the engine test commit adds `Q292`–`Q293`, G3 and G3p in `crates/unblock-engine/tests/health.rs`; after the measurement (outcome M1, tracker comments 434 and 435) `Q294` pins the fd6 cell declaration, and the measured-note commit adds `Q295`–`Q303` — the dated `[D58 amendment, measured 2026-11-18 …]` note in PRD clause (6)(a2) with its exposure window and the ruling (b) disposition (v1.0.3 under `ub-kpe`), criterion (n)'s measured result and fd6's silent loss, the measured fd7 citations in PRD clause (6)(c) and spine §3.3 step (c), the health plan's `src/file_state.rs` row, and T4.3's out-of-scope `ub-2vp` entry (two rows); each commit raises the Q floor with its rows. The storage cells run in `storage-testkit`, `exclusivity-macos` and, through feature unification, `test`; G3 and G3p run in `storage-testkit` on Linux. **THE `ub-c15` ROWS** (the PRD §4 D5 amendment and its D58 amendment, tracker comments 477 and 478): the spec commit adds `Q304`–`Q309`, one per D58 insertion — clause (1)'s `export_is_session_file` advisory, clause (4)'s session-aware scan, clause (6)(a2)'s correction, clause (9)'s copy, criterion (j)'s session-file outcomes and the module list's `recovery.rs` note — `Q310`–`Q312`, the D5 amendment, NFR-7's v1.1 sentence and D29 clause F6's pointer, `Q313`–`Q314`, spine §4.1's doctor note and engine-root re-export, `Q315`, the health plan's `src/export.rs` row, `Q316`–`Q318`, the `windows-check` release-cut precondition in `RELEASING.md` §1, §3.3 here and §2's job row, `Q370`–`Q372`, PROCESS §6's tracker-issue branch name and §2.3.3's ruleset verification (the required-check read and the no-bypass check), numbered after the ci commit's rows, and `P2` (`ub-c15`); the refactor commit adds `Q319`; the implementation commit moves `Q198` to `scan_conflict_markers(path, session)` and adds `Q320`–`Q322`, health's `SessionFile` arm and the engine's `SessionFiles::of_database` arguments, and `Q323`–`Q328`, the in-crate cell declarations; the test commit adds `Q329`–`Q363`, one per cell declaration, and `Q364`–`Q367`, the `ci.yml` lock and unit steps; the ci commit adds `Q368`–`Q369`. **What NO row can see, stated so no row is over-read:** a line grep cannot prove the window's ordering (raw copies before any SQLite open), that the exclusive locking mode really refuses while another connection is open, that `repair` is one transaction, that a refusal never reports success, or that `classify` is pure, nor that closing a descriptor drops or keeps a POSIX lock — the measured and contract cells carry those, the fd cells the last. **THE PRE-FIX TREE is `main` at `121c8b7`, the tree before D58's spec commit, and every row asserting a NEW landing is red there**; the P row, both negative rows, the sibling `CONTRACT_RE` rows and the `CONTRACT_VERSION` row are green there by design, because they pin what already holds and must keep holding. **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT:** `ub-lp9.3` is already in the export on `main`, and no row pins a Track-step landing (the issue's closed state, the run-report, the pull-request number). **SEQUENCING.** Unlike D57's `ci(d57)` commit, this script and its workflow step ride the SPEC commit by Miguel's ruling (2026-11-13), together with this paragraph, §2.1(a)'s enumeration, `docs/PROCESS.md` §3's list entry and NEWEST pointer and the retargeted pointer rows, so the gate leads the implementation; the D-range knobs are LIVE from its first commit as always. **THE CONTRACT KNOB DOES NOT MOVE:** D58 is CLI-only (D3) and moves no wire byte, so `unblock.mcp.v1.12` stays live and this script pins it.

**Named sub-check (its D59 sibling — POSITIVE-ONLY save its negative rows, for the same reason as the D47/D48/D49/D50/D53/D54/D55/D56/D57/D58 ones; minted in its decision's SPEC commit, as D58's was):** D59 (PRD §4 — the MCP SDK moves from rmcp 1.7.0 to 3.10.0 for RUSTSEC-2026-0462, with the `quinn-udp` 0.5.16 and `rustix` 1.1.6 lock bumps for RUSTSEC-2026-0538 and RUSTSEC-2026-0486; the wire converges on rmcp 3 except D54, which is KEPT; the server serves both MCP lifecycles, `initialize` and the stateless 2026-07-28 one with `server/discover`; the D47 arm and the CD-4 clamp are RETIRED and the D50 gate redesigned; tracked as `ub-9ov`) will have executable teeth — the cells PRD §4 D59 clause (17) names: the CD-7 per-entry differential against rmcp 3.10's LIVE `AsyncRwTransport` with its Parity, `Silenced`, `Recoded` and `IdInserted` tiers, the real-binary lifecycle cells for both lifecycles, the gate's in-module cells and its predicate differential, the re-pointed CD-6 pins in `tests/protocol_version.rs`, the inverted `params.task` cell and the `_meta` cells in `crates/unblock-cli/tests/error_channel.rs`, the EOF, read-error and cancellation cells (deterministic hold seams), the criterion-(s) renderer, `instructions()` and `init_agents` cells, the criterion-(t) closed-stdout cell, and the re-blessed `capabilities`/`schema_bundle` goldens; `cargo audit` and `cargo deny check` are the advisories' own gates. **What no test carries is the specification's own survival, the cascade this decision makes across the tree, and the published artefact outside every lint corpus** (`docs/roadmap.html`). `scripts/checks/d59-rmcp3-claims.sh` is therefore a REQUIRED-LANDING check, positive-only for the reason its siblings give, with negative rows that are configuration and code rules rather than prose sweeps. It was minted with ten: no non-comment line of `deny.toml`, and none of any file under `.cargo/`, names RUSTSEC-2026-0462, RUSTSEC-2026-0538 or RUSTSEC-2026-0486, so neither advisory job can go green through an ignore (criterion (b)); no non-comment line under `crates/unblock-mcp/`, and none under `crates/unblock-fuzz/`, spells an `allow(…)` or `expect(…)` attribute naming `deprecated`, alone or in a list; no non-comment line of the workspace `Cargo.toml` or of those two crates' manifests sets a `deprecated` lint level, a `[lints.rust.deprecated]` table included; no line of those two crates is a bare `deprecated` list entry of a multi-line attribute, a final entry with no trailing comma included; and no file under `.cargo/` passes rustflags that allow `deprecated` or carry any `--cap-lints` (`=warn` and the spaced form included) (criterion (p), widened by design Review rounds 1 and 2). A `#[` attribute line counts as code, never as a comment, and a `.expect(` method call is not an attribute. All ten hold on the pre-fix tree by design. More landed later: the implementation commit's eight — no `Cargo.lock` entry of `rmcp` 1.7.0, `rmcp-macros` 1.7.0, `quinn-udp` 0.5.14 or `rustix` 1.1.4 survives, each matched by its registry checksum (`N11`–`N14`), and the four reply-constant and clamp rows named below (`N15`–`N18`); **[D59 amendment, 2026-11-17]** no non-comment line of `deny.toml` names an advisory other than RUSTSEC-2026-0543 (`N19`), and no non-comment line of a workflow under `.github/workflows/` passes an advisory ignore, as an `ignore:` input or a `--ignore` flag (`N20`); **[D59 amendment, 2026-11-23, `ub-c77`, tracker comments 537, 540, 544, 545 and 568]** `.cargo/audit.toml` carries no non-comment line, a comment being any line whose first non-blank character is `#` (`#[` included, as TOML reads it), so no project cargo-audit configuration can ignore, filter or deny an advisory (`N21`); the `audit` job of `.github/workflows/ci.yml` carries no `if:` key (`N22`) and no `continue-on-error` key (`N23`), on the job or on any step, which already hold; and, from `ub-c77`'s `ci(audit)` commit on, it uses no `rustsec/audit-check` (`N24`), and no non-comment line of `ci.yml`, in any job and in any letter case, names that action, and none carries a YAML `\x`, `\u` or `\U` escape that could spell it (`N25`). A P, N or Q row whose path is `<workflow>#<job>` reads only that job's block, from its `  <job>:` header to the next key indented two spaces or less, YAML comment lines (a first non-blank character `#`) dropped, and a P row there requires exactly one matching line. That block code fails closed: an awk, grep or `git grep` stage that exits above 1, a missing header, a job key written twice in any of its spellings (plain, quoted, with a space before the colon, or as `? key`), or a block with no non-comment line stops the script with exit 2, never a pass. **The P rows, as minted,** are `ub-9ov` and the open residual `ub-o8s` in `.unblock/issues.jsonl`; the implementation commit adds the `Cargo.lock` entries below with the kept `rustix` 0.38.44 (`P3`–`P7`), **[D59 amendment, 2026-11-17]** the `deny.toml` ignore of RUSTSEC-2026-0543 whose reason names `ub-4db` (`P8`), and **[D59 amendment, 2026-11-23]** four rows on the `audit` job's block, which land in `ub-c77`'s `ci(audit)` commit with the step: exactly one plain `cargo audit` step line (`P9`), exactly one `cargo install cargo-audit --version 0.23.0 --locked` line (`P10`), exactly one line running `cargo audit` in any spelling (`P11`) and exactly one line running `cargo install` (`P12`). **The amendment Q rows** pin the D59 row's amended texts: the third divergence tier `Recoded` and its criterion-(c) grading (`Q241`, `Q242`, with `Q266` on the tier in `wire.rs`); the dated deny ignore and its criterion-(b) exception (`Q291`, `Q292`); the sixth narrowing, its `AGENTS.md` line and the `_meta` read beside `ub-o8s` (`Q293`, `Q295`, `Q294`); and clause (1)'s corrected `cargo audit` premise (`Q299`). Two more Q rows, **[D59 amendment, 2026-11-23]**, pin the `audit` job's block. Every `uses:` line names `actions/checkout`, `dtolnay/rust-toolchain` or `Swatinem/rust-cache` (`Q300`, tracker comment 545), and every non-comment line is one of the lines the job is made of, so no other key, step, spelling or YAML form in that block can change what it runs or when (`Q301`, tracker comment 568). Both land in `ub-c77`'s `ci(audit)` commit with the step. `d59` reads these lines as text, not as parsed YAML (tracker comment 578). **The Q rows, as minted in the SPEC commit,** are: every shipped sibling's `RANGE_RE`/`RANGE_ALT_RE` knob lines with **this script's own knobs deliberately un-rowed**, its marginal rows being `d58`'s two, which nothing pins until this script lands; the contract as it stands in the spec commit — every sibling's `CONTRACT_RE` knob, `d58`'s included, and `CONTRACT_VERSION` in `crates/unblock-mcp/src/options.rs`, each still `unblock.mcp.v1.12`; the three prose sites over FOUR rows; this paragraph's opening line as the SPECIFIED row; the gate RUNNING in `.github/workflows/ci.yml`, anchored on every line naming the script and requiring it to BE the run step; `docs/PROCESS.md` §3 (its list entry with both knob names, and the "always the NEWEST script" sentence) plus §2.1(a)'s enumeration naming it as the newest; the retargeted `Q53` of `d53`, `Q67` and `Q72` of `d54`, `Q78` and `Q80`–`Q82` of `d55`, `Q101` and `Q103`–`Q109` of `d56`, `Q149` and `Q151`–`Q166` (all but `Q159`) of `d57`, and `Q43`–`Q76` (all but `Q61`) of `d58`, with `d58`'s `Q43` and `Q44` reworded so they stop calling `d58` the newest; the D59 row's load-bearing claims (its tracker id, the supersession of D47's class, D54 KEPT with its three Err-arm rules, float ids, the ignored `params.task` and the redefined per-request bytes, the out-of-band `-32022`, the stripped `inputSchema` roots and the moved `CONTRACT_HASH`, the EOF drop, the unanswered cancelled request, both lifecycles, the retired clamp, the redesigned gate and its stateless latch edge, the four fork divergences with `ub-o8s` out of scope, `unblock.mcp.v1.13` as RULED additive (tracker comment 406) with its four documented client-visible narrowings, the RULED three-rule parse reply, the cancelled-write re-read duty with `ub-bj0`, the citation convention, criterion (c) against the live reader and criterion (q)); the `[D59]` notes on D2, D25, D27, D38, D40, D42, D43, D47, D48, D49, D50, D53 and D54, FR-20's and NFR-18's notes, PRD §9's Lifecycle bullet, §10's stack line, §13's v1.1+ row and RK-2; spine §0.1's note, §5's header, the §5.2a root-annotation note, the not-found note, §5.6's `[D59]` paragraph, the D59 ledger entry, the quota note and §5b's gate note; the unblock-mcp plan's "Pinned rmcp 3.10 API contract" header, its lifecycle bullet, its four-divergences sentence and its `server.rs`/`wire.rs`/`pre_handshake.rs` row notes, the cli plan's `commands/mcp.rs` note, the fuzz plan's oracle note and `docs/plans/README.md`'s unblock-mcp row; the markdown roadmap's v1 FR-20 row, its v1.1 FR-20 (SDK) row and the `[D59]` notes on its D47, D50, D53 and D54 bullets, and the RENDERED v1.1 card's D59 bullet; the T4.4 task and its acceptance letters. **THE IMPLEMENTATION AND TEST COMMITS EXTEND IT**, each row landing in the SAME commit as the line it pins and the floors raised there: on the manifests, `rmcp = { version = "3.10"` in `Cargo.toml` and the `rmcp`/`rmcp-macros` 3.10.0, `quinn-udp` 0.5.16 and `rustix` 1.1.6 entries of `Cargo.lock` (criterion (a)); on PRODUCTION lines, the three-rule `Err` arm and its `invalid_request("Invalid request", None)` reply in `wire.rs`, the EOF arm that returns `None`, the 3.10 standard-method entries, the gate's pass-through and its stateless predicate on `missing_required_keys(&ProtocolVersion::V_2026_07_28)`, the clamp-free composition line, the quota's `RequestMetaObject` signature, `get_info` returning `ServerConfig`; NEGATIVE rows for `INVALID_REQUEST_ID_MESSAGE` in `wire.rs`, `PRE_HANDSHAKE_REJECTION_MESSAGE` and any `ErrorData` construction in `pre_handshake.rs`, and `VersionClampingTransport`, `clamp_unsupported_initialize_version` and `mcp_server_duplex_unclamped_for_test` anywhere under `crates/`; every `CONTRACT_RE` knob and this script's own moved to `unblock.mcp.v1.13` together with the code constant; the criterion-(s) rows anchored on the regenerated `AGENTS.md`'s `### MCP client-visible behaviour` heading and its cancelled-request line (requiring `the client must re-read the state before acting on it`), on `crates/unblock-cli/src/commands/mcp.rs`'s `instructions()` string (requiring the cancel sentence) and on README's lifecycle sentence; the extended `is_pre_handshake_disconnect()` predicate, keyed on the boxed `io::ErrorKind` and never on rmcp's context string, covering all six pre-lifecycle reply sends (criterion (t), Miguel's ruling in tracker comment 411); and on their own declarations the cells criteria (c)–(o), (s) and (t) name. In those same commits the sibling rows PRD §4 D59 clause (19) lists (`d47`'s `P2`, `P3` and `Q12`; `d50`'s `Q1`, `Q8`, `Q9`, `Q18`, `Q19` and `Q20`, `Q19` re-pointed to criterion (t)'s cell; `d53`'s `Q7` reason, `Q8` and `Q16`; `d54`'s `Q6`, `Q16` and `Q17`) are RE-POINTED or RETIRED in their own scripts, each with a one-line reason, their floors move with them, and the D47, D50, D53 and D54 paragraphs above are updated in the same commit to name the moved rows. **What NO row can see, stated so no row is over-read:** a line grep cannot prove that rmcp 3.10 still writes nothing for invalid JSON, that the gate's predicate agrees with rmcp's pre-lifecycle loop, that a cancelled request's mutation commits, or that the `initialize` answers equal the pre-D59 ones — the differential, lifecycle and wire cells carry those. **THE PRE-FIX TREE is `main` at `60d9551`, the tree before D59's spec commit, and every row asserting a NEW landing is red there**; the two minted P rows, the ten minted negative rows, the sibling `CONTRACT_RE` rows and the `CONTRACT_VERSION` row are green there by design, because they pin what already holds. **NO ROW IS KNOWN-RED ON THE COMMIT THAT MINTS THIS SCRIPT:** `ub-9ov` and `ub-o8s` are already in the export on `main`, and no row pins a Track-step landing. **SEQUENCING.** As with D58, this script and its workflow step ride the SPEC commit, together with this paragraph, ci-cd §2.1(a)'s enumeration, `docs/PROCESS.md` §3's list entry and NEWEST pointer and the retargeted pointer rows, so the gate leads the implementation. **THE CONTRACT KNOB MOVES WITH THE IMPLEMENTATION COMMIT, never the spec commit:** the spec commit leaves `unblock.mcp.v1.12` live and this script pins it; the implementation commit moves the constant, every `CONTRACT_RE` knob and every live-id row to `unblock.mcp.v1.13` in one commit.

### 2.3 Knowledge layer — format contract, knowledge-lint, run-report gate, hooks & the invariants check

The repo-public knowledge layer `.knowledge/` (memories + wiki run-reports/topics — descriptive, never
normative; process rules in `docs/PROCESS.md` section 8) is machine-enforced from day 1: failures BLOCK,
never warn — no manual bypass, no discretionary label. Each layer is normative in its own subsection, and the list is the rule that carries no count: (i)
`cargo xtask knowledge-lint` (§2.3.2), a step in the `doc-lint` job; (ii) the `run-report-gate`
required CI job (§2.3.3) — every PR is classified by a structural substantive-PR predicate, and a
substantive PR must carry its wiki run-report in the same commit/PR as the work; (iii) PreToolUse
hooks (§2.3.4), which run the SAME predicate script before `gh pr create`; (iv) the knowledge-layer
invariants check (§2.3.6), a step in the `doc-lint` job that scopes to the MACHINERY of the other
layers and leaves `.knowledge/**` content to layer (i) — every layer script present and executable,
the top-level hooks object, the templates, the lint module and its corpus test,
the same-commit rule still stated in `docs/PROCESS.md`, `CLAUDE.md` and this file, and the absence
of its listed retired names from live documents. CI is the unbypassable server-side floor; hooks are the
early in-session net; no rule exists only in a hook. §2.3.5 records the accepted residuals by name.

#### 2.3.1 Format contract — scaffold, slugs, frontmatter schemas, index grammars, consts

**Tree (exact; no other files or subdirectories are valid — enforced by the §2.3.2 structure guard and
k2):**

```
.knowledge/
├── memories/
│   ├── index.md                      # curated one-liner index of every memory (data, not prose)
│   └── <slug>.md                     # one atomic fact per file (frontmatter + body)
└── wiki/
    ├── index.md                      # categorized index: ## Runs + ## Topics (### <category>)
    ├── runs/
    │   └── <YYYY-MM-DD>-<slug>.md    # one run-report per significant session / team run
    └── topics/
        └── <slug>.md                 # operational runbooks (descriptive, never normative)
```

Layout is **flat** (no subdirectories inside `memories/`, `runs/`, `topics/`). Bootstrap minimum: both
`index.md` files exist. Skeleton entry lines in the grammar blocks below are ILLUSTRATIVE; seed indexes
ship with EMPTY entry lists (plus exactly the first run-report's entry under `## Runs`). Templates do
NOT live inside `.knowledge/` — they are `docs/plans/templates/run-report.md` / `topic-page.md`
(copy-don't-edit), keeping every lint corpus template-free.

**Slug & filename rules:** slug grammar `[a-z0-9][a-z0-9-]*` (kebab-case, ASCII); filename =
`<slug>.md`; run-report filename = `<YYYY-MM-DD>-<slug>.md` with frontmatter `name` = the full
date-prefixed stem. Frontmatter `name` MUST equal the filename stem (k5). Slugs are **immutable once
merged** — a rename is a retire-and-recreate (the slug is a future DB primary key).

**Index formats (index-as-data):** indexes are curated by hand but machine-checked — every non-entry
line is skeleton, every entry line obeys one exact grammar, link-text = target stem, and the one-liner
MUST equal the page's frontmatter `description` verbatim (trim-equal): the index is a projection of
page data, so drift is a lint failure (k1). `memories/index.md` is a flat list with an inline
backticked type token — one grammar per line, one parser, the type already data on the line:

```
# Memory index

One line per memory; the line's one-liner equals the memory's frontmatter description.

- [<slug>](<slug>.md) `<type>` — <description>
```

`wiki/index.md` has **exactly two H2 sections** (`## Runs`, `## Topics` — any other H2 is a k4
finding) with `### <category>` subheadings under `## Topics`, one per category **in use**, drawn from
the 7-value category enum; every topic is listed under the heading matching its frontmatter `category`
(k4). `## Runs` is newest-first by convention (ordering is NOT lint-checked):

```
# Wiki index

Descriptive only — never normative (PRD > spine > crate plans is unchanged).

## Runs

- [<YYYY-MM-DD>-<slug>](runs/<YYYY-MM-DD>-<slug>.md) — <description>

## Topics

### <category>

- [<slug>](topics/<slug>.md) — <description>
```

**Frontmatter schemas (per kind; deny-unknown per kind):** a `---`-fenced block starting at byte 0;
**flat scalar `key: value` lines only** (plus the one inline list below); nested/indented YAML = k3.
Unknown keys (per kind) = k3 — strict now, so the DB migration never meets surprise columns. No YAML
dependency: this shape is parsed with `regex` (cargo-deny transitive budget untouched). Memory pages
carry exactly `name` (== stem), `description` (== the index one-liner, verbatim), `type`. Run-reports
add `date` (== the filename date prefix, k3), `branch` (or `-`), `pr` (number or `-` — `-` at commit
time is valid: the PR number does not exist yet when the same-commit rule lands the report; backfill is
optional), and `issues` (inline flat list of `ub-*` ids; `[]` invalid — a run with no issue is not a
significant run; each id must resolve, k4). Topics add `category`.

**Canonical value consts** (owned by `xtask/src/knowledge_lint.rs`; extending an enum is a normal,
PR-visible, reviewed change to the lint const AND this section — never an ad-hoc new value; the
`CANONICAL_VERBS` precedent from doc-lint class (c)):

- memory `type`: `gotcha` (a trap/failure mode) \| `recipe` (a sequence that worked) \| `reference` (a
  stable tool/API/format fact) \| `environment` (a local/CI/runner fact). The 4-value set is
  deliberately descriptive-only — no decision/constraint kinds, which would invite normative content.
- wiki page `type` per dir: `run` (`wiki/runs/*`) \| `topic` (`wiki/topics/*`).
- topic `category` (7): `orchestration` \| `git-and-worktrees` \| `ci-and-quality-gates` \|
  `testing-and-benches` \| `release-and-distribution` \| `mcp-and-agents` \| `environment-and-tooling`.
- glossary empty-body sentinel (the template and the lint agree on ONE literal): the exact sentence
  `No session-local ids were used in this run.`

**Format contract (migration-friendliness; binding on any future change here):** markdown + flat
frontmatter only (frontmatter keys are future DB columns; `type` is the discriminator); slugs are
stable primary keys; indexes are data (a future importer parses them or regenerates them from
frontmatter with zero information loss); no content in `.knowledge/` may become load-bearing for any
normative process — the docs-in-DB migration must be able to lift it wholesale without touching
PRD/spine/plans. The referenced end-state is the roadmap §7 docs-in-DB row (process-knowledge storage —
distinct from the product "memory screen" DISCARDED at roadmap §5).

#### 2.3.2 Layer (i): cargo xtask knowledge-lint (checks k1..k6)

**Fit + separation guarantee.** The knowledge lint mirrors the doc-lint shape in a **sibling module**
`xtask/src/knowledge_lint.rs` (`knowledge_lint()` entry, testable `lint_at(root)` core, findings
sorted `(file, line, check)`) — it does NOT extend the 19-file corpus. Three separation invariants:
(1) the doc-lint corpus never contains a `.knowledge/**` path (pinned by a corpus-test assertion);
(2) `knowledge_lint.rs` reads only `.knowledge/**` plus the out-of-tree point-reads specified below;
neither module calls the other's class functions; (3) doc-lint classes a..f must NOT run over
`.knowledge` — a run-report legitimately quotes superseded ids, old tiers, dead command spellings, and
foreign session-local codes; descriptive history is not drift. The k-prefix keeps a knowledge finding
from ever reading as a doc-lint a–f finding. Helper reuse, not duplication: the fence mask and
code-span index are shared `pub(crate)` helpers, so a fenced example of an index entry or frontmatter
block can never create a phantom entry/page. Report lines (exact): green
`knowledge-lint OK: <N> pages, 6 checks clean`; red: each finding to stderr as
`path:line: [kN] message`, then `knowledge-lint: <N> findings (k1:<a> k2:<b> k3:<c> k4:<d> k5:<e> k6:<f>)`,
exit FAILURE.

**Corpus model + structure guard.** The knowledge corpus is **dynamic** (discovered by walking
`.knowledge/`), but the skeleton is fixed and guarded: `lint_at` returns `Err` (hard FAIL, before any
check runs) unless `memories/index.md`, `wiki/index.md`, `wiki/runs/` and `wiki/topics/` all exist —
message `knowledge structure incomplete — missing: <comma-list> (an absent skeleton is a vacuous pass;
FAIL)`. Unreadable files are also guard `Err`s. Empty entry lists are valid; a missing tree is not.
Content pages = `memories/*.md` (excluding `index.md`) ∪ `wiki/runs/*.md` ∪ `wiki/topics/*.md`.

**Out-of-tree point-reads (fully specified; a literal implementation must NOT fail open):** every read
resolves against `lint_at`'s root (no cwd dependence). An absent or unreadable `.unblock/issues.jsonl`
or `CLAUDE.md` — or any absent/unreadable repo-local member of the `@`-import closure — is a
structure-guard `Err` (message `knowledge structure incomplete — missing: <path> (out-of-tree read; a
vacuous k4 pass is not a pass; FAIL)`): a k4 that cannot read its inputs must block, never skip. Each
non-empty export line is parsed as a JSON object with `serde_json` (already a direct xtask dependency);
the record id is the **top-level `id` field only** — the real export nests `comments[].id` (numeric)
and `comments[].issue_id`, and ids also appear in prose, so a whole-line substring/regex grep is
FORBIDDEN. A line that does not parse as a JSON object with a string `id` ⇒ guard `Err` (corrupt
export, fail-closed); a `comments` field that is present but malformed — not an array, or a member
lacking a string `text` — is likewise a guard `Err` (an absent `comments` key = legitimately zero
comments). k4 issues-resolve = set-membership of each cited `issues:` id in the collected
top-level-id set — exact string equality, no prefix/substring matching. The `@`-import closure starts
at `CLAUDE.md`, collects `@<path>` references outside fence masks and code spans, resolves repo-local
targets against the root, and recurses with a visited set, max depth 5 (Claude Code's own import-hop
cap); home-dir and root-external targets are outside repo jurisdiction and are skipped. Any closure
member whose text `@`-imports a target whose ROOT-RESOLVED path lies under `.knowledge` (relative,
`./`-relative, and root-internal absolute spellings alike) ⇒ the k4 no-import finding below.

**Export retention invariant (a D5 export-contract rider):** *An id, once exported to
`.unblock/issues.jsonl`, persists in the export forever — PRD D12 reserves compaction fields in the
model, and any future export compaction MUST preserve every id record (tombstoned at most, never
dropped), or it is a breaking change to this gate.* Without it, k4 issues-resolve would create a
referential edge from immutable descriptive history into the live export with no stated guarantee.

**The six checks — conditions and exact messages.** All checks skip fenced lines and code spans.
Attribution: k1/k4 index-side findings carry the index file + entry/heading line; k3/k5/k6 findings
carry the page + offending line (line 1 for whole-file conditions); k2 findings carry the offending
file, line 1.

**k1 — index→file resolution** (fires in the index files):

| Condition | Exact message |
|---|---|
| entry link target does not exist | `index entry '<target>' does not resolve to a file` |
| two entries resolve to one target | `duplicate index entry for '<target>'` |
| target escapes the owning content dir (`..`, absolute, wrong dir) | `index entry '<target>' escapes its content dir` |
| link-shaped line fails the memories grammar | ``malformed index entry (expected '- [slug](slug.md) `type` — one-liner')`` |
| link-shaped line fails the wiki grammar | `malformed index entry (expected '- [name](path.md) — one-liner')` |
| link-text ≠ target stem | `index entry link-text '<text>' != target stem '<stem>'` |
| one-liner ≠ page `description` (trim-equal) | `index one-liner differs from the page's frontmatter description` |

**k2 — file→index (orphans) + structural strays:**

| Condition | Exact message |
|---|---|
| content page not listed exactly once in its index | `page not listed in <index>` |
| file under `.knowledge/` outside the skeleton + content dirs | `stray file '<path>' outside the content dirs` |
| non-`.md` file in a content dir | `unindexable non-markdown file '<path>'` |
| subdirectory in a content dir | `subdirectory '<path>' not allowed (flat layout)` |

(One tree-preservation exception, flagged at landing: a file named exactly `.gitkeep` directly inside a
content dir is skipped — git cannot represent an empty directory, and the seed `wiki/topics/` ships
empty; everything else non-md still fails k2.)

**k3 — frontmatter validity** (content pages; index files are exempt from frontmatter):

| Condition | Exact message |
|---|---|
| no frontmatter block at byte 0 | `missing frontmatter block ('---' ... '---')` |
| unterminated frontmatter | `frontmatter not closed with '---'` |
| required key absent (per kind, §2.3.1) | `frontmatter missing required key '<key>'` |
| empty value | `frontmatter key '<key>' has an empty value` |
| unknown key (per kind) | `frontmatter unknown key '<key>' (allowed for <kind>: <list>)` |
| non-flat / non-`key: value` line | `malformed frontmatter line (expected flat 'key: value')` |
| run `issues:` not an inline non-empty `[..]` list | `'issues' must be a non-empty inline list of ub-* ids` |
| run `date` ≠ filename date prefix | `frontmatter date '<d>' != filename date prefix '<p>'` |

**k4 — enum, category & value agreement:**

| Condition | Exact message |
|---|---|
| memory `type` not canonical | `type '<t>' is not a canonical memory type (gotcha\|recipe\|reference\|environment)` |
| wiki page `type` ≠ its dir's kind | `page in <dir> must have type '<expected>', found '<t>'` |
| topic `category` not canonical | `category '<c>' is not a canonical topic category` |
| `wiki/index.md` H2 set ≠ exactly `Runs`,`Topics` | `wiki index section '## <h>' is not canonical (expected exactly: Runs, Topics)` |
| `### <h>` under `## Topics` not canonical | `wiki index category heading '### <h>' is not canonical` |
| topic listed under H3 ≠ its frontmatter `category` | `'<target>' indexed under '### <heading>' but frontmatter says category '<c>'` |
| run/topic listed under the wrong H2 | `'<target>' indexed under '## <section>' but lives in <dir>` |
| memories-index inline type token ≠ page `type` | `'<target>' indexed with type '<tok>' but frontmatter says '<t>'` |
| run `issues:` id absent from `.unblock/issues.jsonl` | `run cites issue '<id>' not present in .unblock/issues.jsonl` |
| any file in the `CLAUDE.md` `@`-import closure `@`-imports `.knowledge` content | `<file> must not @-import .knowledge content (decision 10 — @-import closure)` |

The issues-resolve check is the cheap, offline anti-stub tie to the tracker (a report citing an
unregistered task fails until the task is registered and exported in the same PR). The no-import check
scans the **closure**, not `CLAUDE.md` alone: `@`-imports nest, so an `@.knowledge` line added to
`docs/PROCESS.md` (already imported by `CLAUDE.md`) would achieve the forbidden always-on import — and
that 1-line M-only edit is docs-class trivial, so no gate would see it; only this lint catches it,
permanently.

**k5 — slug/filename:**

| Condition | Exact message |
|---|---|
| filename stem fails the slug grammar | `filename '<file>' is not a valid slug ([a-z0-9][a-z0-9-]*)` |
| runs filename lacks the date prefix | `run filename must be YYYY-MM-DD-<slug>.md` |
| frontmatter `name` ≠ filename stem | `frontmatter name '<n>' != filename stem '<stem>'` |

**k6 — run-report mandatory sections** (decision 3):

| Condition | Exact message |
|---|---|
| any of the six H2s missing (`## Context`, `## What & why`, `## Outcome`, `## Gotchas`, `## Glossary`, `## Links`) | `run-report missing mandatory section '## <name>'` |
| a mandatory section has an empty body | `section '## <name>' is empty` |
| Glossary body lacks both ≥1 DATA row and the exact sentinel | `'## Glossary' must contain >=1 glossary DATA row or exactly: "No session-local ids were used in this run."` |

**"DATA row" defined (normative for this text AND the unit tests):** within the Glossary's contiguous
`\|`-table block, a DATA row is a `\|`-delimited line that is (a) **not the block's first row** (the
header), (b) **not a separator row** (every cell matches `^\s*:?-+:?\s*$`), and (c) **not an
all-placeholder row** (every cell empty or matching `^\s*<[^>]*>\s*$`). Under this definition the
template's own header, separator, and placeholder lines count as ZERO rows — a template-copied glossary
fails k6 instead of degrading the mandatory glossary to "the heading exists".

**k6 token-coverage rules (decision 3's "or in the run's issue comments" — hard, temporal; both rules
block, never warn):** two rules share the session-local-id pattern const `SESSION_LOCAL_ID_RE`,
normatively defined at §2.3.3 rule 1a (single-sourced; the Rust const and the gate script's sh const
must equal that literal — the §2.3.3 selftest pins the script side and this doc, a unit test pins the
Rust side):

1. *Report-body coverage:* every body token matching the pattern (fence mask + code spans applied)
   must have a Glossary DATA row whose id cell equals it — message
   `session-local id '<tok>' has no glossary row`.
2. *Comment coverage — temporally scoped:* for each id in the run's `issues:` list, collect that
   record's `comments[].text` bodies from `.unblock/issues.jsonl` (same parse as above) and apply the
   same token rule — message `session-local id '<tok>' (from issue '<id>' comments) has no glossary row`.
   **Temporal scope (normative):** the scan considers ONLY comments whose `created_at` is ≤ the
   report's date. The report's date source is its frontmatter `date:` field (== the filename date
   prefix, enforced by k3); the boundary is INCLUSIVE at end-of-day UTC — a comment stamped anywhere
   on the report's own date, including a timestamp exactly equal to the boundary, is IN scope. Later
   comments are OUT of scope by construction, so a frozen report never goes retroactively red when
   later phases post gate-verdict comments on the same issue; codes coined by a later comment are owed
   by THAT comment's own PR — rule 1a (§2.3.3) makes it substantive, so it brings its own report +
   glossary. Amending a report later (the gate's deliberate `A\|M` path) does not widen its scope:
   `date` stays pinned to the filename (k3/k5). A scanned comment member lacking a string
   `created_at`, or one whose value does not parse as a date/datetime, ⇒ structure-guard `Err`
   (fail-closed — never a silent skip).

Known tuning constraint (recorded — not a defeater): durable repo tokens (`M0`–`M3` milestones,
roadmap `R` rows) collide with the pattern; the remedy is tuning the ONE declared const (a reviewed,
self-gated change), never per-file discretion.

**CI wiring + budget:** offline, deterministic, sub-second, single pass per file (same budget class as
doc-lint) — **one added step** in the existing `doc-lint` job, after the `scripts/checks/` gates of
§2.1 (a step in the existing job — identical always-on blocking property, one toolchain spin-up saved;
the gate of §2.3.3 IS its own job because it is PR-only and toolchain-free).

**Tests (the doc-lint proof pattern):** every planted fixture root ships the two out-of-tree stubs (a
minimal `CLAUDE.md` importing a stub `docs/PROCESS.md`, and a synthetic one-line export mirroring the
real record shape — nested numeric `comments[].id` + `issue_id` + the `created_at` timestamp the
rule-2 temporal scope reads). Unit tests: ≥1 planted violation per check k1..k6 + no-false-positive
guards (fenced example frontmatter/index entries are skipped; `index.md` needs no frontmatter; a valid
sentinel-glossary run passes); the DATA-row fixtures (header+separator only → finding;
all-placeholder row → finding; one real DATA row → pass; exact sentinel → pass); the issues-resolve
fixtures (a resolving id; a ghost id → finding; an id appearing ONLY in export prose → finding —
proves field-anchored resolution); the closure fixtures (a planted `@.knowledge` import in the fixture
`docs/PROCESS.md` → finding attributed there; the same text fenced → no finding); the guard fixtures
(absent export / absent `CLAUDE.md` / a non-JSON export line / an absent closure member → `Err`); the
token-coverage fixtures (a body token with no matching DATA row → finding; the same with the row →
pass; an in-scope comment coining an unglossaried token → finding; the SAME comment re-stamped AFTER
the report's date → NO finding — the temporal-boundary pin, equal-timestamp variant IN scope; a
scanned comment lacking `created_at` → `Err`); and the const-equality test (the Rust
`SESSION_LOCAL_ID_RE` const equals the gate script's literal). Integration
(`xtask/tests/knowledge_lint_corpus.rs`): `real_knowledge_is_green` (zero findings at the real repo
root, exercising the real point-reads) and `missing_skeleton_fails_the_structure_guard` (non-vacuity).
The corpus-separation pin lives in `xtask/tests/doc_lint_corpus.rs`.

#### 2.3.3 Layer (ii): the run-report-gate CI job — the substantive-PR predicate

The predicate is POSIX sh + git, deliberately not an xtask: the gate job runs with no toolchain, and a
PreToolUse hook cannot afford a cargo build. **ONE predicate file,
`scripts/knowledge/run-report-gate.sh` (0755), is the single source of truth executed verbatim by BOTH
callers** (this CI job and the pr-create hook — zero drift). Exit codes: `0` pass · `1` BLOCK · `2`
cannot evaluate (fail-closed); both callers treat non-zero as a block. Every knowledge script is
kebab-case, and the CI job + predicate file share the exact token `run-report-gate`.

**The predicate (normative).** Evaluated over the diff listing
`git diff --name-only --diff-filter=ACDM --no-renames <merge-base(base_ref, HEAD)>..HEAD` (+
`--numstat` for sizes). **Classification always runs on a `--no-renames` listing:** with rename
detection on, only the NEW name of a rename is listed, so a `git mv` of a repo doc into `.knowledge/`
would ride the neutral strip — under `--no-renames` a rename decomposes to D+A, each classified
fail-closed. Rename detection is kept ONLY where sizing/shape needs it: the rule-7 run-report numstat,
where it is the HARDER choice (a renamed old report surfaces as `R`, excluded from `A\|M`). **First
matching rule wins per file; anything unclassified is SUBSTANTIVE (fail-closed). No labels, no human
discretion, no bypass input of any kind.**

1. **Neutral strip** (a path class never makes a diff substantive; rule 1a below can):
   `.knowledge/**`, `.unblock/issues.jsonl`. Empty set after stripping AND rule 1a clean → **pass**
   (wiki-gardening, memory-curation, code-free tracker-export PRs). The strip is deliberately narrow —
   any other committed `.unblock` file is unexpected and fails closed; there is no `.gitignore`
   exemption either (unclassified → substantive).

   **1a. Comment-coining export trigger** (closes the export-only escape): the sessions that coin the
   MOST session-local codes (failed gate rounds, decide-only sessions) commit ONLY the export — so
   before the strip may pass a diff, the export's CONTENT diff is scanned: if an ADDED line contains a
   `"comments"`-bearing record carrying a token that matches `SESSION_LOCAL_ID_RE` and does NOT appear
   in the paired REMOVED line for the same record id (new-code detection; an added record with no
   removed pair counts all its matches as new), the diff is **SUBSTANTIVE** — it coins durable
   session-local codes, so the run-report (whose glossary duty covers the run's comments) is due in
   the same PR. **`SESSION_LOCAL_ID_RE` — the session-local-id pattern const, normatively defined
   HERE** (one value, three citation sites that must stay equal: this text / the sh const in
   `run-report-gate.sh`, pinned by the selftest below / the k6 token-coverage Rust const, pinned by a
   unit test): `(^|[^A-Za-z0-9-])(MF|CF|M|R|F|A)-?[0-9]+([^0-9]|$)` — the prefix set, optional
   hyphen, digits, non-word context on both sides. Pairing note: on a raw export line the JSON-syntax
   substring `"id":"<val>"` can only be a real string-valued key literally named `id`, so the first
   such match is the record id, used ONLY as the new-vs-old pairing key; a mis-pairing errs toward
   firing (fail-closed). Known friction (fail-closed by design): durable tokens colliding with the
   pattern in a NEW comment make the PR substantive; tunable ONLY at the const (`scripts/**` →
   self-gated; residual R-F5, §2.3.5). Codes already present in the record's previous version never
   re-trigger.
2. **Pure dependency-bump shape:** every remaining path ∈ `{**/Cargo.toml, Cargo.lock}` → **pass**
   (covers human and dependabot cargo bumps structurally — no label).
3. **Always-substantive classes** (any one file → SUBSTANTIVE): `crates/**`, `xtask/**`, `fuzz/**`,
   `scripts/**`, `migrations/**`, `.github/**`, `.claude/**`, `.mcp.json`, `*.rs`, `*.sql`, `*.sh`,
   `*.py`, `rust-toolchain{,.toml}`, any `*.toml` that is not a Cargo manifest (so `deny.toml`,
   `dist-workspace.toml` count), a Cargo manifest **mixed** with non-manifest changes, and any binary
   file. Deliberate stance: every code change already runs the two ≥3-agent gates, so the report
   content exists by process — a 1-line code fix ships a short report, and that is intended.
   **Self-gating:** `scripts/**` is in this class, so weakening the gate is itself gated; so are the
   hooks (`.claude/**`) and CI (`.github/**`). There is deliberately NO workflow-pin trivial class —
   repointing a `uses:` SHA is a supply-chain edit; `.github/**`, `.claude/**` and `.mcp.json` stay
   always-substantive for non-bot actors (a hook-defanging PR must face its own gate). Note the arm
   ORDER: `crates/**` precedes the docs class, so a crate README edit rides the code class.
4. **Docs class** (`*.md` anywhere not already matched above, `LICENSE*`) — trivial **iff all three**
   hold: (a) no added/removed line matches a PRD-definition pattern — `\|\s*\*\*D[0-9]+\*\*\s*\|` (a
   PRD §4 D-row) or `^\s*-\s*\*\*(FR|NFR)-[0-9]+` (a PRD §5/§6 def line) — a contract-definition
   change is substantive at ANY size; (b) every file's status is `M` (an Added/Deleted/Renamed doc is
   a new/removed/moved artifact); (c) total added+deleted lines across the class (numstat; binary `-`
   counts as 1000, fail-closed) **< 20**. Otherwise → SUBSTANTIVE. The `< 20` floor is the typo-fix
   door; the const sits at the top of the script, and editing the script is `scripts/**` →
   substantive → self-gated.
5. **Fail-closed fallthrough:** any path not classified above → SUBSTANTIVE.
6. **Dependabot:** exempted **structurally by machine identity at the CI job level**, keyed on the
   **PR author login** — `github.event.pull_request.user.login != 'dependabot[bot]'` — never on
   `github.actor` (the EVENT actor: a human re-triggering CI on a dependabot PR would flip the actor,
   run the gate against `.github/**` with no run-report possible, and deadlock the required check; the
   author login is immutable PR metadata). A bot identity is metadata, not a discretionary label;
   GitHub counts a skipped required check as passing. This covers dependabot's GHA pin bumps, which
   would otherwise hit rule 3 via `.github/**`.
7. **Requirement when SUBSTANTIVE:** the diff must contain ≥1 file matching
   `.knowledge/wiki/runs/*.md` — **top-level only** (the `:(glob)` pathspec magic is required: git's
   default pathspec `*` DOES cross `/`, so a stray nested file would otherwise qualify; k2
   independently rejects the subdir) — with status `A` or `M` **and ≥ 10 added lines** (numstat, with
   rename detection deliberately kept: a renamed old report is `R`, excluded; a binary report's `-`
   numstat is excluded too). Absent → BLOCK. `M` legitimately lets a follow-up PR amend its run's
   report; the ≥ 10-added-lines floor stops a one-char touch. Report *validity* (frontmatter,
   glossary, index entry) is knowledge-lint's business (§2.3.2); report-content QUALITY is a named
   residual (§2.3.5, R-B4) — not overclaimed here.

**The exact CI job** (in `.github/workflows/ci.yml`; pure git + POSIX sh — no toolchain, no cache; the
job costs seconds; PR-only, since the predicate needs a base branch and pushes to `main` already carry
a merged, gated PR):

```yaml
  run-report-gate:
    name: run-report-gate (.knowledge run-report on substantive PRs)
    # Decision 7(ii): a substantive PR must carry its wiki run-report in the SAME diff. The predicate is
    # STRUCTURAL (scripts/knowledge/run-report-gate.sh — the same file the pr-create hook runs): no label,
    # no manual bypass. Dependabot is exempt by machine identity keyed on the PR AUTHOR login (immutable
    # PR metadata — github.actor would flip to whoever re-triggers CI on a bot PR and deadlock the
    # required check); its skipped required check counts as success. Spec: ci-cd-and-distribution.md §2.3.
    if: github.event_name == 'pull_request' && github.event.pull_request.user.login != 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@08c6903cd8c0fde910a37f88322edcfb5dd907a8 # v5.0.0
        with:
          fetch-depth: 0   # full history so merge-base(origin/<base>, HEAD) resolves
      - name: run-report gate (shared predicate)
        run: scripts/knowledge/run-report-gate.sh "origin/${GITHUB_BASE_REF}"
```

**Required-check sequencing (the flip is server-side state; it cannot ride the PR):** owner
**Miguel** (repo admin); timing **immediately AFTER the landing PR merges — never before** (flipped
before the merge, every other open PR shows a permanently "Expected" check and cannot merge — only
`if:`-skipped runs of an EXISTING job count as success; never flipped, a red gate does not block the
merge button and the hard floor is silently a warn). Action: add `run-report-gate` to the required
status checks of `main`'s repository ruleset ("Default Ruleset", id `19670603`; `main` carries no
branch-protection checks) and enable **enforcement for administrators**: enforcement `active` and
NO bypass actors. Verification (run, don't assume): `gh api
repos/{owner}/{repo}/rules/branches/main --jq '.[] | select(.type == "required_status_checks") |
.parameters.required_status_checks[].context'` must list `run-report-gate`, and `gh api
repos/{owner}/{repo}/rulesets/19670603 --jq '.enforcement, (.bypass_actors | length)'` must print
`active` and `0` (the `rules/branches/main` read returns every ACTIVE rule on `main`, organization
rulesets included; the `rulesets` list endpoint returns summaries without rules). Interim-window
residual (stated, not softened): between the landing merge and the flip, the job RUNS and reds on
violating PRs but does not yet block the merge button; the window is minutes long, owned by Miguel,
verified by the `gh api` reads, and recorded in the landing run-report.

**Gate self-test harness — `scripts/knowledge/tests/run-report-gate-selftest.sh` (0755).** The gate
script is the single most load-bearing decision-7 artifact, so it ships with its own executable
proof: a **fixture-repo harness**, pure POSIX sh + git, offline and deterministic — for each case,
build a throwaway repo under `mktemp -d`, apply the case's diff on a branch, run the gate, and assert
**both** the exit code and a distinguishing stderr rationale substring. It also greps the script's
`SESSION_LOCAL_ID_RE=` line against the rule-1a literal above AND greps this doc for the identical
literal (the single-sourcing pin). Mandatory case matrix — every arm of the script (each of the 14
rule-3 case-globs, the `*.toml`/manifest-mixed/docs/fallthrough arms, rules 1/1a/2, 4a–4c including
4c's binary fail-closed arm, and rule 7 including its binary numstat exclusion) and all three exit
codes; the `.md`-inside-dir cases double as case-arm ORDER pins — a `.md` under an always-substantive
dir must ride rule 3, never the docs class (the dependabot exemption is job-level `if:` metadata,
outside the script):

| # | Case | Expect |
|---|------|--------|
| 1 | empty diff | 0 |
| 2 | `.knowledge/` page + export touch, no new comment codes | 0 (`only neutral paths`) |
| 3 | export-only diff whose added comment coins a new `MF-9`-style token | 1 (rule 1a, no report) |
| 4 | case 3 + a qualifying run-report | 0 |
| 5 | export record rewrite where the token already existed in the removed line | 0 (no re-trigger) |
| 6 | `Cargo.toml` + `Cargo.lock` only | 0 (`pure manifest`) |
| 7–20 | one case per rule-3 case-glob (all 14): `crates/` README `.md` (order pin: `crates/**` beats the docs class) · `xtask/` `.md` (order pin) · `fuzz/` `.md` (order pin) · `scripts/` file (self-gating) · `migrations/` `.md` (order pin) · `.github/` `.md` (e.g. `PULL_REQUEST_TEMPLATE.md` — order pin) · `.claude/settings.json` · `.mcp.json` · root `*.rs` · root `*.sql` · root `*.sh` · root `*.py` · bare `rust-toolchain` · `rust-toolchain.toml` | 1 each (stderr names the `always-substantive path`) |
| 21 | `deny.toml` (the non-manifest `*.toml` arm) | 1 |
| 22 | `Cargo.toml` mixed with a doc | 1 (manifest-mixed) |
| 23 | unclassified `foo.xyz` | 1 (fail-closed fallthrough) |
| 24 | doc M-only adding a `\| **D9** \|` row | 1 (4a) |
| 25 | doc M-only adding a `- **FR-3**` line | 1 (4a) |
| 26 | new doc (A) | 1 (4b) |
| 27 | deleted doc (D) | 1 (4b) |
| 28 | `git mv` doc → doc (rename decomposition) | 1 (4b) |
| 29 | `git mv` repo-doc → `.knowledge/wiki/topics/x.md` (the D side is classified) | 1 (4b) |
| 30 | 25-line M-only doc edit | 1 (4c) |
| 31 | 5-line M-only doc edit | 0 (trivial) |
| 32 | binary-content `.md` file, M-only (numstat `-` → counted as 1000) | 1 (4c binary arm, fail-closed) |
| 33 | substantive + report with only 3 added lines | 1 (10-line floor) |
| 34 | substantive + `git mv` old report → new name, zero added lines | 1 (renames stay excluded) |
| 35 | substantive + only a NESTED `.knowledge/wiki/runs/sub/x.md` report | 1 (`:(glob)` pin) |
| 36 | substantive + only a BINARY-content run-report (numstat `-`) | 1 (rule-7 binary exclusion) |
| 37 | nonexistent base-ref | 2 (`cannot compute merge-base`) |
| 38 | substantive + qualifying report (≥10 added lines, top-level) | 0 |

CI wiring (always-on, blocking): one step appended to the existing `doc-lint` job, directly after the
knowledge-lint step of §2.3.2 (it needs only git + sh; the job's toolchain is irrelevant to it).

#### 2.3.4 Layer (iii): PreToolUse hooks + the sanctioned retire flow

Hooks are **hard**: every deny is exit code 2 (stderr goes back to the model), and every script
**fails closed** — an unparsable payload or a git error is a deny with a diagnostic, never a
warn-and-pass. **Environmental scope, stated precisely:** that fail-closed property holds once a
script RUNS. Claude Code blocks only on exit 2 — a missing script file, an absent `python3`, or an
unset `$CLAUDE_PROJECT_DIR` surfaces as a NON-blocking hook error (environmental fail-open), and
non-Claude-Code clients (SDK/stdio harnesses) execute no hooks at all. That residual is named at
§2.3.5 R-B9; its compensations are the CI authority (every hook rule has a server-side backstop — no
rule exists only in a hook) and the landing-PR hook smoke tests (one deliberate denied canary per
hook, recorded in the first run-report). Hooks live in the checked-in project settings
(`.claude/settings.json`), so worktree sessions inherit them. Miguel's own terminal is outside hook
jurisdiction by construction — that, plus the sanctioned-flow scripts, is the "sanctioned flow".
`$CLAUDE_PROJECT_DIR` is the documented read-only project-root input (CLAUDE.md conventions) — these
hooks are a sanctioned consumer. Python3 is used for robust JSON parsing (`Bash(python3:*)` is already
in the repo allowlist; no jq dependency).

**Hooks JSON** (the top-level `"hooks"` key in `.claude/settings.json`, sibling of `"permissions"`;
each script reads the hook payload JSON on stdin — `tool_name`, `tool_input`, `cwd`; exit 0 allows,
exit 2 BLOCKS and surfaces stderr to the model):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/scripts/hooks/knowledge-memories-write-guard.py",
            "timeout": 15
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/scripts/hooks/knowledge-memories-bash-guard.py",
            "timeout": 15
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/scripts/hooks/pr-create-run-report-gate.py",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

Hook matchers are full-match regexes naming this repo's write-capable tools (`Write`, `Edit`,
`MultiEdit`) — a schema-valid wholesale overwrite of a curated memory would otherwise pass every other
layer (lint green — the new content is valid; gate neutral — `.knowledge/**` is stripped). For memories
the hook is the ONLY pre-commit layer.

**`scripts/hooks/knowledge-memories-write-guard.py`** — Write/Edit protection of `memories/**`. Paths
are normalized cwd-aware BEFORE the marker check (a relative path or a `..`-hop must not slip the
substring marker). Rule table:

| Operation on `.knowledge/memories/**` | Verdict |
|---|---|
| `Write` to a NEW file (memory creation) | allow |
| `Edit`/`MultiEdit` on any memory file or `index.md` (surgical curation) | allow |
| `Write` over an EXISTING memory file (wholesale overwrite) | **deny** — "use Edit" |
| `Write` over `index.md` (regenerating the curated index) | allow (derived data; k1/k2/k4 re-validate it) |
| any Write/Edit to a NESTED path under `memories/` | **deny** (flat layout; k2 backstops) |
| a matched tool call with NO recognizable path field, or a relative path with no `cwd` | **deny** (fail closed) |

**`scripts/hooks/knowledge-memories-bash-guard.py`** — destructive-Bash protection. Deny model,
ordered so the allowlist is reachable: (1) **SANCTIONED first** — exactly one un-chained
`memory-retire.sh <slug>` invocation → allow (the arg pattern is the slug grammar; the script itself
re-validates and rejects `index`). (2) **Trigger B — pathless destructive shapes**, denied even with
NO `.knowledge` mention (uncommitted memories have NO other layer: CI and the lint see committed state
only): any `git clean` (it removes untracked files), and any **recursive `rm`** whose cwd-resolved
target is the repo root, an ancestor of it, `/`, `~`, or `.knowledge`/anything under it. (3) **Trigger
A — `.knowledge` prefix scan:** a command that mentions `.knowledge` (ANY part of the tree — covering
the parent-dir shape and the split-context `cd .knowledge && rm …` shape) AND carries **mutation
capability** is denied; pure reads pass. Mutation capability = hard verbs (`rm unlink rmdir mv cp dd
tee shred truncate install ln touch chmod chown rsync xargs eval`); conditional (`sed`/`perl` only
with `-i`; `find` only with `-delete`/`-exec`; `git` only with destructive verbs); interpreters with
the path in scope; any `>`/`>>` redirection targeting the tree.

**`scripts/knowledge/memory-retire.sh`** — the sanctioned destructive flow. The sanctioned flow is ONE
atomic script (file + index consistent, exact hook allowlist, stages-never-commits) rather than a
two-step de-index-first flow. It (a) rejects the slug `index` explicitly (slug-grammar-valid, so an
exclusion is required); (b) re-validates the slug grammar itself (the hook allowlist is NOT the
enforcement point — the script also runs outside hook jurisdiction); (c) is ordered so NO partial
destructive state survives a mid-script failure: validation + the new index content (pure computation,
written off to the side) come first; mutations run last with the destructive file removal FINAL. Exits:
3 usage · 4 no-such-memory / broken tree · 5 invalid slug. A pre-existing missing index entry produces
a stderr diagnostic (an NFR-14-class note about an already-k2-visible orphan state), not a failure —
the blocking layer (k1/k2) re-validates the post-retire tree on the next lint run.

**`scripts/hooks/pr-create-run-report-gate.py`** — gates `gh pr create` on the run-report by
delegating verdict AND requirement to `scripts/knowledge/run-report-gate.sh` — **the same file CI
runs** (zero drift). `gh api` is allowlisted in the repo settings, so the API pulls-POST shape must be
intercepted too. It evaluates against the local `origin/main` (or the parsed `--base`) without
fetching — no network in hooks; CI recomputes authoritatively. Known residuals: hooks guard the agent
flow, not a human terminal; a `gh pr create -R <other-repo>` still runs this repo's predicate
(harmless); CI remains the authoritative backstop; Write/Edit-tool protection of `wiki/**` is
consciously out of scope (memories-only; shell-side destructive commands naming `.knowledge` ARE
denied by trigger A; a runs deletion still surfaces via k1/k2 + the PR diff) — revisiting it is a
recorded open follow-up of the epic.

#### 2.3.5 Accepted residuals & bypass closures

False positives (cost = friction, never data loss):

- **R-F1** A docs-only sweep ≥ 20 lines demands a run-report. Closure: that scale of sweep IS a
  session worth 10 report lines; the budget const is edited only via a `scripts/**` change — itself
  substantive, so the knob is self-gated. No discretion path added.
- **R-F2** Bash read-pipelines mixing a mutating verb with the memories path are denied. Closure: the
  deny message instructs splitting the command; fail-closed is the approved posture; a zero-risk
  workaround always exists.
- **R-F3** Fenced examples of frontmatter/index entries inside pages could trip k-checks. Closure: the
  reused fence mask skips fenced lines by construction; pinned by a no-false-positive unit test.
- **R-F4** `gh pr create` against a non-main base mis-computes the diff. Closure: the hook parses
  `--base`; the house rule is base=main anyway; CI recomputes authoritatively from the base ref.
- **R-F5** Durable tokens colliding with `SESSION_LOCAL_ID_RE` (`M0`–`M3` milestones, roadmap `R`
  rows) in a NEW issue comment make an export-only PR substantive → a run-report is demanded for a
  session that coined nothing. Closure: fail-closed friction by design (a report for such a session is
  cheap and the glossary sentinel is one line); the pattern is ONE declared const, tunable only via a
  `scripts/**` change — itself substantive, so the knob is self-gated. The same tuning constraint
  applies to the k6 token-coverage const.

Bypass surfaces (each with its closing layer):

- **R-B1** An agent edits `.claude/settings.json` or `scripts/**` to defang hooks. Closure: hooks are
  the early net, **CI is the authority** — `run-report-gate` + `knowledge-lint` run server-side, and
  any such edit is itself SUBSTANTIVE (rule 3), demanding a run-report that documents the change in
  front of the human merger. System-prompt rules already forbid agent permission/config changes. The
  knowledge-layer invariants check (§2.3.6) NARROWS this further. A hook script deleted from the
  committed tree or stripped of its executable bit, or a `.claude/settings.json` without its
  top-level `hooks` object, turns a required `doc-lint` step red instead of only reaching the merger
  as a diff.
- **R-B2** A manifest-only dependency ADDITION passes as trivial (rule 2). Closure: an unused
  dependency is inert; using it requires `*.rs` changes → substantive then; `cargo-audit`/`cargo-deny`
  still gate the PR. Accepted residual.
- **R-B3** A crafted < 20-line spec change dodges rule 4c. Closure: rule 4a fires on any D-row /
  FR/NFR definition line regardless of size; the design-Review gate (process layer) owns residual
  semantics — the predicate is a structural backstop, not the only reviewer. Same stance for a
  < 20-line M-only stance edit to `CLAUDE.md`/`docs/PROCESS.md`/`AGENTS.md` (docs class). Accepted
  residual.
- **R-B4** The ONE ownership site for report-content quality: touching an old run-report to satisfy
  the gate, or shipping a frontmatter-valid report with placeholder bodies — both survive the machine.
  Closure: the ≥ 10-added-lines floor stops the one-char touch; a junk paste passes the floor but sits
  in the PR diff under human merge — and knowledge-lint keeps the page schema-valid. Accepted
  residual, NARROWED by the k6 token-coverage rules (§2.3.2): token-bearing junk now needs matching
  glossary DATA rows; token-FREE placeholder padding remains the residual. Optional hardening recorded
  and NOT adopted day-1: counting the 10-line floor over non-heading, non-frontmatter added lines —
  adopt only if dogfooding shows padding (a `scripts/**` change, self-gated).
- **R-B5** Obfuscated destructive Bash (variable indirection; `git filter-repo`). Closure: the guard
  catches the plain parent-dir, pathless, and split-context shapes; the surviving residual is
  variable-indirection obfuscation, which is not a shape agents emit innocently. The durable invariant
  is CI-side — a landed deletion breaks k1/k2 unless the index was updated too, and either way the PR
  diff shows it to the merger. Hooks are defense-in-depth by design.
- **R-B6** PR created via raw `curl` to the GitHub API. Closure: `curl` is not in the repo allowlist →
  a permission prompt (a human decision); the `gh api` pulls-POST shape IS intercepted; the CI gate
  still fails the PR itself.
- **R-B7** Worktree paths evade path-anchored patterns. Closure: all matchers are
  substring/suffix-based, so worktree absolute paths match; worktrees inherit the checked-in hooks and
  scripts.
- **R-B8** Pushing more commits after `gh pr create` (report deleted post-creation). Closure: CI
  re-runs the gate on every push to the PR; the hook is only the early check.
- **R-B9** Hooks fail OPEN environmentally: Claude Code blocks only on exit 2, so a missing script
  file, an absent `python3`, or an unset `$CLAUDE_PROJECT_DIR` is a NON-blocking hook error, and
  non-Claude-Code clients (SDK/stdio harnesses) run no hooks at all. Closure: no rule exists only in a
  hook — CI (`knowledge-lint` + `run-report-gate` + the selftest) is the server-side authority for
  every hook-guarded rule EXCEPT pre-commit protection of uncommitted memories, whose practical
  exposure is in-session (where the landing-PR smoke canaries prove the hooks execute) — plus normal
  traffic exercises the hooks every session, so silent environmental rot surfaces immediately.
  The knowledge-layer invariants check (§2.3.6) NARROWS it. Each hook script's presence and its
  executable bit is a row that names the path, so the missing-script-file arm is caught for COMMITTED
  state and the surviving residual is runtime-environmental only: an absent `python3`, an unset
  `$CLAUDE_PROJECT_DIR`, or a non-Claude-Code client.
  Accepted residual, named — not softened (no warn path is added anywhere).
- **R-B10** The road not taken on glossary depth, recorded with its true cost: under a
  presence-only k6 (shape checks alone), nothing machine-checks that comment-coined codes have
  glossary rows, NOR that report-body-used codes have glossary rows — the shape check ties no row to
  any token, so a report could assert codes directly above a factually-false sentinel and stay green.
  The selected depth (the k6 token-coverage rules of §2.3.2, hard + temporal) closes that; bare facet
  letters (e.g. "arm A") are an inherent bound of ANY digit-anchored pattern and remain duty-only
  (the duty lives in `docs/PROCESS.md` section 8).
- **R-B11** Rule 1a's comment-coining scan keys on `"comments"`-bearing added export lines — so a
  brand-new record exported WITHOUT a `"comments"` key whose `description` prose coins session-local
  codes escapes rule 1a (a record WITH the key is scanned whole-line, fail-closed). Closure: the
  process flow makes every outcome an issue comment, so a description-only coining record is not a
  shape the sanctioned flow emits; such a PR still faces every other predicate rule; and the k6
  comment scan re-covers the codes the moment any in-scope comment cites them. Accepted residual,
  named — no warn path added.
- **R-B12** One edit removes BOTH §2.3.6 steps of the `doc-lint` job (the invariants check and its
  selftest) at once. Closure: removing either one alone is caught. With the check's step gone, the
  surviving selftest step fails its live-tree pin that the workflow names the check. With the
  selftest's step gone, the surviving check step fails its wiring row over the workflow. Removing
  both is a `.github/**` change, always substantive under rule 3, demanding a run-report in front of
  the human merger (the R-B1 closure). Accepted residual, named — no warn path added.

Consciously out of scope (per the approved design): Write/Edit-tool protection of `wiki/**`
(memories-only; shell-side destructive commands on the whole `.knowledge` tree ARE denied; a runs
deletion still surfaces via k1/k2 + the PR diff), and any private-memory migration content (a separate
epic task).

#### 2.3.6 Layer (iv): the knowledge-layer invariants check — `scripts/knowledge/knowledge-layer-invariants.sh` + its selftest

**What it is.** The check is a POSIX `sh` + `git` step of the required `doc-lint` job. It asserts that
the MACHINERY of layers (i)–(iii) is still in the tree, that the same-commit rule is still stated in
`docs/PROCESS.md`, `CLAUDE.md` and this file, and that retired names have zero live hits. It carries
no token allowlist and no proximity window over the same-commit sentences, and neither may be
re-added. An allowlist is maintained state that goes red the moment later, legitimate work mentions
its tokens. A line window cannot tell the run-report rule from the D-range cascade of §2.1(a), the
tracker re-export rule and the D46 sequencing split, all of which are correct prose in this file and
in `docs/PROCESS.md`. **This subsection is the check's SPECIFICATION and is normative over the
script.** A row that exists in one and not the other is a defect to fix in the same change.

**SAME-COMMIT rows.** Each row is a presence grep over one document, keyed on the phrasing that
document uses for this rule. `docs/PROCESS.md` and this file also carry unrelated same-commit
sentences (the D-range cascade; the sibling gates' knob sequencing), so their rows key on the phrasing
only this rule uses there, while `CLAUDE.md` states the rule in the plain phrasing. A presence grep
proves the phrase is in the file and nothing finer, so should an unrelated same-commit sentence ever
be added to `CLAUDE.md`, that row moves to a discriminating phrasing the same way the rows over the
other documents already did. `docs/PROCESS.md`, `CLAUDE.md` and this file are the documents this check
rows; another file may state the rule and carry no row here. **The keyed literals are deliberately NOT
quoted in this subsection.** This file is one of the scanned documents, and quoting a predicate's key
in explanatory prose is exactly how a file-level pin passes vacuously — the defect §2.1(a) records
against its own D-range row, and the reason that row is line-anchored and quotes its literal in one
place only.

**LANDED rows.** Each row is a named predicate whose failure message names the path.

| Assertion | Paths |
|---|---|
| present AND executable | `scripts/knowledge/run-report-gate.sh`, `scripts/knowledge/memory-retire.sh`, `scripts/knowledge/tests/run-report-gate-selftest.sh`, `scripts/knowledge/knowledge-layer-invariants.sh`, `scripts/knowledge/tests/knowledge-layer-invariants-selftest.sh`, `scripts/hooks/knowledge-memories-write-guard.py`, `scripts/hooks/knowledge-memories-bash-guard.py`, `scripts/hooks/pr-create-run-report-gate.py` |
| present | `.knowledge/memories/index.md`, `.knowledge/wiki/index.md`, `xtask/src/knowledge_lint.rs`, `xtask/tests/knowledge_lint_corpus.rs`, `docs/plans/templates/run-report.md`, `docs/plans/templates/topic-page.md` |
| directory exists | `.knowledge/wiki/runs`, `.knowledge/wiki/topics` |

One further landed row reads `.claude/settings.json` and anchors on the TOP-LEVEL `hooks` object's key
line — its indentation plus the object opener — because the bare token also occurs in that file as
nested per-matcher arrays and a bare-token grep survives the very mutation it exists to catch.

**ZERO rows.** Each row is a `git grep` that must find nothing, and a failing row lists its hits on
stderr above its own failure line.

| Must find nothing | Scope |
|---|---|
| retired draft names of this layer's design — the pre-landing script and module names, and this check's own pre-rename filename | every tracked file EXCEPT `.knowledge/**` (descriptive pages quote anything), `.unblock/issues.jsonl` (the generated export), the check itself and its selftest (their literals are the rules and the fixture data) |
| the retired `docs/PROCESS.md` section-7 title | the same scope |
| stale `STATUS.md` references | `docs/plans/templates/` |
| bracketed `R`, `MF` and `A` markers, the hyphen optional | this file, the templates, `docs/PROCESS.md`, `CLAUDE.md`, `.github/workflows/ci.yml` |
| `MF` and `A` markers — bracketed, parenthesised or bare, the hyphen optional inside brackets — plus the bracketed `R` form | `run-report-gate.sh`, `memory-retire.sh`, `scripts/hooks/`, `.github/workflows/ci.yml` |

The marker scans deliberately skip `run-report-gate-selftest.sh` and `xtask/src/knowledge_lint.rs`,
whose fixtures coin such tokens as test data, and they never reach `scripts/knowledge/tests/`. The
selftest file may therefore carry any retired name, which is a stated blind spot.

**WIRING rows.** `.github/workflows/ci.yml` names the check AND its selftest, this file names both AND
carries the §2.3.6 heading, and `docs/PROCESS.md` names the check. That last row proves only that the
file names the check somewhere; its section 8 layer list is where it belongs and its section 3 knob
list is where it must not go, and a file-level row cannot tell those apart. These rows implement the
rule §2.1 already states for the `scripts/checks/` gates that carry it — the gate cannot ship
wired-but-unspecified or specified-but-unwired. A check that runs in no job goes red unnoticed, and
`docs/PROCESS.md` is out of the doc-lint corpus while the sibling gates that read it pin only its
section 3 script list, so without its row nothing in the tree notices the section 8 layer list going
stale. Residual R-B12 (§2.3.5) names the one edit these rows cannot see.

**Which rows are the UNIQUE coverage.** These rows are the only coverage in CI their subject has:
`scripts/hooks/knowledge-memories-write-guard.py`,
`scripts/hooks/knowledge-memories-bash-guard.py`, `scripts/hooks/pr-create-run-report-gate.py` and
`scripts/knowledge/memory-retire.sh` — presence and executable bit alike, since CI executes none of
them and a hook whose file is missing fails OPEN (residual R-B9); the top-level `hooks` object; both
templates, which sit outside the 19-file doc-lint corpus and are asserted by nothing else in CI;
`xtask/tests/knowledge_lint_corpus.rs`, whose deletion is a silent coverage loss under `cargo test`;
the same-commit rows; every ZERO row; and the wiring rows over this file, over `docs/PROCESS.md`, and
over the workflow for the selftest.

**Which rows have alternative coverage elsewhere in CI.** Every one is RETAINED, because the list is
the rule and a redundant row costs a line while a dropped one is silent. The list below is complete,
so the unique-coverage claim above is checkable.

| Row | What else covers it |
|---|---|
| `.knowledge/memories/index.md`, `.knowledge/wiki/index.md`, `.knowledge/wiki/runs`, `.knowledge/wiki/topics` | knowledge-lint's structure guard (§2.3.2), which fails closed on their absence |
| `run-report-gate.sh` present and executable | its own selftest asserts it, by path and by name (§2.3.3) |
| `run-report-gate-selftest.sh`, and this check's selftest | each is invoked by a `doc-lint` step, so losing either already turns the job red — for a reason unrelated to the layer and without naming the file |
| `xtask/src/knowledge_lint.rs` | its absence is a compile failure of `cargo xtask knowledge-lint` |
| this check's OWN presence-and-mode row | it cannot fail while its own step is what runs it, and its honest cover is the selftest's live-tree pin that the check is executable here, which runs from a different step |
| the wiring row asserting the workflow names the CHECK | near-vacuous for the same reason — its teeth are a local run and that same live-tree pin |

The selftest's own presence-and-mode row belongs to this list rather than to the unique one, because a
missing or non-executable selftest turns its own step red. The row's value is that it names the file
first.

**Not a decision cascade.** It pins no decision range, so it carries no `RANGE_RE` knob and must NOT
join the `docs/PROCESS.md` section 3 list of knob-bearing scripts — the same footing as
`scripts/knowledge/tests/run-report-gate-selftest.sh`, a required `doc-lint` step with no such knob.
It carries no contract knob either, because it asserts nothing about published bytes.

**Exit codes.** 0 = every row clean (one stdout line, no count); 1 = at least one row failed (every
row runs; each failure is one stderr line naming the row, a failing ZERO row prints its hits above
that line, then a trailer); 2 = cannot evaluate (not inside a git repository; fail-closed).

**Selftest — `scripts/knowledge/tests/knowledge-layer-invariants-selftest.sh` (0755).** The check's
failure mode is proven by EXECUTION against fixture trees, and the live tree is never mutated. The
wiki directory rows cannot be proven live at all, because the PreToolUse bash guard (§2.3.4) denies
any Bash command pairing a mutating verb with the literal `.knowledge`, and the shapes that would
evade it are the R-B5 bypasses. The selftest is a fixture-repo harness in pure POSIX `sh` + git,
offline and deterministic, following the §2.3.3 pattern. For each case a throwaway repo under
`mktemp -d` carries every landed path as a stub at its own relative path, the documents that state the
same-commit rule, both wiki directories, a `.claude/settings.json` reproducing the live nested-array
`hooks` shape, and a workflow stub and a stub of this file naming both scripts. Those same-commit
documents also carry the DECOY sentences the live files carry, so a negative case proves each row keys
on this rule rather than on a neighbour; the stub of this file also cites §2.3.6 in prose, so the
heading row must anchor at the start of a line to stay green; and the baseline plants the retired
names in every excluded path, so each exclusion is proven to exclude. The check runs with the fixture
as its working directory — it resolves git's toplevel, so the fixture IS the repository, no
testability flag exists on the check, and no `--repo` flag may be added. The table below is the
mandatory case matrix. Every case asserts the exit code and the EXACT count of failure lines, which
is one where the case regresses a row. A case that expects a failure also asserts that row's
distinguishing stderr substring and an empty stdout, and a case that expects a pass asserts the OK
line.

| Mutation (one per case) | Expect |
|---|---|
| none (baseline; retired names present only in the excluded paths) | 0, the OK line |
| cwd inside no git repository | 2 (`not a git repository`) |
| the keyed same-commit phrasing stripped from one of those documents, its decoy sentences left in place (one case each) | 1 (`no longer states the … same-commit rule`) |
| a retired draft name appended to a plain doc; the same via a NEW staged file (pins hits-on-stderr and that staged additions are seen); the check's pre-rename filename appended to a plain doc | 1 each (`retired draft names`) |
| a retired draft name appended to the selftest's own path stub | 0 (the exclusion excludes) |
| the retired section-7 title appended to a plain doc | 1 (`retired PROCESS section-7 title`) |
| `STATUS.md` appended to a template | 1 (`stale STATUS.md refs`) |
| a square-bracket marker appended to the process-document stub (a path the script-marker row does not scan) | 1 (`audit markers in landed normative docs`) |
| a parenthesised marker appended to a hook script (a path the doc-marker row does not scan) | 1 (`audit markers in non-fixture scripts`) |
| one landed script removed (one case per script); one landed script chmod 0644 (one case per script) | 1 each (`missing landed script: <path>` / `not executable (0755 expected): <path>`) |
| one landed file removed (one case per file) | 1 each (`missing landed file: <path>`) |
| one wiki directory removed (one case per directory) | 1 each (`missing dir: <path>`) |
| the top-level `hooks` key renamed while the nested `hooks` arrays stay (the case also asserts a bare token survives — the shape the old bare-token grep passed) | 1 (`no top-level "hooks" object`) |
| the check's step / the selftest's step dropped from the workflow stub (one case each) | 1 each (`does not name …`) |
| the check's path / the selftest's path / the §2.3.6 heading dropped from the stub of this file (one case each) | 1 each (`does not name …` / `carries no §2.3.6 heading`) |
| the check's path dropped from the process-document stub | 1 (`the section 8 layer list must name …`) |

The selftest also carries its own live-tree pins. The check is executable in this checkout, and
`.github/workflows/ci.yml` names the check — the check cannot observe its own absence from the job,
and the selftest can. Its success line carries no case count. The landed-set lists are spelled once in
the selftest and drive both the base tree and the negative cases, so a list that drifts from the
check's is red in both directions. One throwaway git repository per case costs tens of seconds of wall
time, so a slow step here is expected.

**CI wiring (always-on, blocking).** The `doc-lint` job runs the check and then its selftest, directly
after the gate selftest step of §2.3.3. Each needs only git and `sh`.

**Sequencing.** The check, its selftest, both `doc-lint` steps, this subsection, the §2 job-table row,
the §2.3 intro list, the §2.3.5 residual clauses and the `docs/PROCESS.md` section 8 list land in ONE
commit. The workflow may never name a script absent from the tree; the job-table row is that
enumeration in prose; the check's landed and wiring rows and the selftest's live pins are mutual; the
retired-name row for the old filename is red on any tree where the rename has not landed; and every
`§2.3.6` cross-reference is a class-(e) finding until this heading exists. The spec-first split the
`scripts/checks/` siblings state does not apply here, because it governs knobs this check does not
have. A decision-range knob moves with the SPEC commit, since a range bump is itself normative text,
while a contract-version knob moves the opposite way, with the implementation commit that changes the
code constant. This check carries neither. The "specification is normative over the script" principle
is honoured INSIDE the commit, so this subsection is written first and the script is reconciled
against it. The Track step then adds the run-report and the tracker re-export on the same branch
(`docs/PROCESS.md` section 6). The 2026-07-23 landing run-report names this check's earlier filename
and is left as history.

## 3. Release / distribution pipeline (`dist`) — at v1 GA

Driven by a version tag (e.g. `vX.Y.Z`, the `dist` single-App default); `dist` generates `.github/workflows/release.yml`.

### 3.1 dist configuration (`dist-workspace.toml` `[dist]`)

```toml
# dist-workspace.toml [dist] — the canonical dist config location since dist 0.24.0
[workspace]
members = ["cargo:."]

[dist]
# Pin the dist version used in CI (managed by `dist init`/`dist generate`).
cargo-dist-version = "0.32.0"
ci = ["github"]
installers = ["shell", "powershell"]
targets = [
  "x86_64-unknown-linux-gnu",  "aarch64-unknown-linux-gnu",
  "x86_64-apple-darwin",       "aarch64-apple-darwin",
  "x86_64-pc-windows-msvc",
]
# Self-update surface (axoupdater) — ships in v1 (FR-25)
install-updater = true
# Provenance signing — GitHub artifact attestations (NFR-17), emitted by `actions/attest@v4`
github-attestations = true
# Per-artifact SHA256 checksum in dist-manifest.json — the SOLE client-side verify-before-swap gate
# (NFR-17); set explicitly in the P1 dist config so a future `false` cannot silently remove the gate.
checksum = "sha256"
# We SHA-pin every `uses:` in the generated `release.yml` (NFR-9). `allow-dirty = ["ci"]` makes dist
# (a) NOT fail `dist plan`/`build`/`host` on that drift — they run as steps INSIDE `release.yml`, so
# without it the real release would refuse — and (b) refuse to regenerate the CI, protecting the pins
# from being clobbered. `cargo xtask verify-pins` is the replacement freshness guard.
allow-dirty = ["ci"]
# Build only the shipped package (`-p unblock-cli`), never `--workspace` (D17 amendment, `ub-2vp`).
# A workspace build unifies features across every member, and `unblock-fuzz` turns on
# `unblock-storage/testkit` on a normal edge, so the shipped `unblock` would compile the storage
# testkit.
precise-builds = true

# MANDATORY force-include (every workspace crate is publish=false, so dist would otherwise ship ZERO
# apps): mark the shipped `unblock` binary in crates/unblock-cli/Cargo.toml —
#   [package.metadata.dist]
#   dist = true
```

> Exact key names track the pinned `dist` version (`0.32.0`, managed via `dist init`/`dist generate`); the
> config lives in `dist-workspace.toml` `[dist]` (canonical since dist 0.24.0). The single distributed binary
> is `unblock` (from `unblock-cli`), force-included via `[package.metadata.dist] dist = true` on that crate.
> **[D17 amendment, `ub-2vp`, tracker comment 436, Miguel's ruling V2 of 2026-11-18]** `precise-builds = true`
> makes `dist build` compile only the shipped package (`-p unblock-cli`). Without it dist 0.32.0 builds
> `--workspace` (the v1.0.2 release job logs "using cargo profile dist --workspace"), Cargo unifies features
> across the workspace, and `unblock-fuzz`'s normal-edge `unblock-storage/testkit` compiles the storage testkit
> into the shipped `unblock`. The generated `release.yml` passes no `--workspace` of its own, because `dist
> build` reads this config at run time, so the key needs no `release.yml` regeneration.
> **[2026-11-19, `ub-ode`]** dist 0.32.0's default runner for `aarch64-apple-darwin` is `macos-14`, which GitHub
> has retired: the v1.0.3-rc.1 `Release` run (44522869682) was cancelled with "The configuration
> 'macos-14-arm64-us-default' is not supported", while the other four targets built. `[dist.github-custom-runners]`
> in `dist-workspace.toml` pins `aarch64-apple-darwin = "macos-15"`, the image `exclusivity-macos` and
> `update-smoke.yml` already pin. `x86_64-apple-darwin` keeps dist's default `macos-15-intel`. The runner image does
> not set the shipped binary's minimum macOS; the Rust target's deployment target does (rustc 1.96 prints
> `MACOSX_DEPLOYMENT_TARGET=11.0` for `aarch64-apple-darwin`). dist resolves runners in its `plan` job and feeds
> them to the build matrix at run time, so the key needs no `release.yml` regeneration. The pin landed first on
> `release/v1.0.x`, and v1.0.3 shipped with it (`Release` run 44535938580); `main` carries it so v1.1.0 does too.
> `dist init` also adds a `[profile.dist]` (`inherits = "release"`, `lto = "thin"`) to the root `Cargo.toml`
> — REQUIRED, since the generated `release.yml` builds with `--profile dist`. dist derives the release App
> from the **package** name (`unblock-cli`), so archives/installers/the axoupdater install receipt are named
> `unblock-cli-*` even though the shipped binary is `unblock` (relevant to the P2 self-update receipt env).
>
> **P2 corrective (supersedes design-review MF-4 and the spec/plan §3 D7 `unblock` naming):** because the App-name
> is the package name `unblock-cli`, the install receipt is `unblock-cli-receipt.json`. P2's G1 self-update fix MUST
> call `AxoUpdater::new_for("unblock-cli")` (or `load_receipt_as("unblock-cli")`) and the D7 fixture MUST use
> `unblock-cli-receipt.json` / `AXOUPDATER_APP_NAME=unblock-cli` — the constructor + receipt name MUST equal the
> App-name P1 ships. (Miguel's GA branding ruling, 2026-07-15: accept `unblock-cli-*`, no package rename — dist
> 0.32.0 offers no app-name override.)
>
> **Hand-applied post-generation edits to `release.yml`** (protected by `allow-dirty = ["ci"]`; a `dist generate`
> would clobber them, so re-apply after any regen — `cargo xtask verify-pins` backstops the SHA-pins): (1) every
> third-party `uses:` is SHA-pinned to a 40-char commit (NFR-9); (2) the 5 publish-step `GH_TOKEN` envs use
> `${{ secrets.WS_GH_TOKEN }}` because the org restricts the default `GITHUB_TOKEN` (the `WS_GH_TOKEN` PAT needs
> `contents: write`). The `actions/attest` provenance step is UNCHANGED — it uses the workflow OIDC identity
> (`id-token`/`attestations: write`), not the PAT.

### 3.2 What it produces per release
- Cross-platform archives for all 5 target triples (NFR-11: self-contained binary, no runtime system deps).
- **shell** (`curl … | sh`) and **powershell** (`irm … | iex`) installers.
- SHA256 checksums + a machine-readable `dist-manifest.json`.
- **GitHub artifact attestations** (provenance) on every artifact, emitted by `actions/attest@v4` (NFR-17) — publish-side, verifiable out-of-band via `gh attestation verify`, not consulted on the auto-update path.
- A GitHub Release with notes; the `axoupdater` updater artifact.

### 3.3 `cargo xtask release` — interactive release helper

`dist` fires the §3.1 pipeline on a pushed version tag and REQUIRES that tag to equal the workspace
`[workspace.package]` version (root `Cargo.toml`). Pushing a mismatched or malformed tag is the one
manual step that can break — or prematurely publish — a release. `cargo xtask release` (`xtask/src/release.rs`)
automates that step behind a strict, human-operated safety model.

- **Flow.** pre-flight → prompt (release type: pre-release rc / final) → prompt (bump: none / patch /
  minor / major) → compute the new version → show the plan → (real run) edit the version key + refresh
  `Cargo.lock` (`cargo update --workspace`) → commit (staging ONLY `Cargo.toml` + `Cargo.lock`, via
  `git add -- Cargo.toml Cargo.lock`, so a stray path can never enter the public commit) → annotated
  tag → a single atomic `git push --atomic origin main <tag>` (both refs advance or NEITHER does, so
  `origin/main` can never be published without its tag, and a non-fast-forward race aborts both). The
  version is bumped in exactly ONE place — the `[workspace.package]` `version` key — never the
  `cargo-dist-version` pin or any dependency pin. New version = strip any existing pre-release, apply
  the core bump (none keeps the core), and for a pre-release attach `rc.N` where `N` is one past the
  highest existing `v<core>-rc.<N>` tag (else `1`).
- **Pre-flight (aborts before any mutation).** HEAD is `main`; the working tree is clean; `git fetch
  origin` then local `main` == `origin/main` (refuse if ahead/behind); the computed tag must not exist
  locally NOR on the remote. It also prints a reminder that the publish step needs a `WS_GH_TOKEN`
  secret with `contents: write` (a secret cannot be verified from the client, so this is a warning).
- **Release-cut precondition (v1.1.0 on) [D5 amendment, `ub-c15`].** `windows-check` is green on
  the push CI run of `main`'s head, the parent commit that the helper's version bump (`Cargo.toml`
  and `Cargo.lock` only) is cut on top of. The helper does not automate it; the operator checks it
  (after `git fetch origin`, this must show a completed, successful run):
  `gh run list --commit "$(git rev-parse origin/main)" --event push --workflow ci.yml`. It is the
  only Windows compile before `release.yml` builds the tag (§2; not a required status check on
  pull requests). RELEASING.md §1 carries the same step.
- **Typed confirmation.** A real run demands the operator TYPE THE TAG exactly — once before any change
  (mismatch = abort, nothing touched) and once more before the push (mismatch = stop with the local
  commit + tag intact but nothing pushed). The push is called out as IRREVERSIBLE.
- **Partial-failure recovery.** The mutation path is ordered (bump version → refresh `Cargo.lock` →
  commit → annotated tag → the atomic push) and each step carries a remediation hint on failure, so an
  interrupted release never leaves a raw backend error with no way back. The reachable half-states and
  their remediation: a failure BEFORE the commit exists (partial bump / lock refresh) →
  `git checkout -- Cargo.toml Cargo.lock`; a failure at the tag (the commit already exists) →
  `git reset --hard HEAD~1`; a stop at the push gate OR a failure during the atomic push (commit + tag
  exist, nothing pushed) → `git tag -d <tag>` then `git reset --hard HEAD~1`. Because the push is a
  single `--atomic` publish of both refs, there is no "main pushed but tag missing" half-release to
  recover from.
- **`--dry-run`.** Runs every read-only step (pre-flight, prompts, compute, guard, plan) and stops
  before any edit/commit/tag/push, printing the `[dry-run] would: …` plan; the working tree is left
  unchanged. Use it to preview the exact version + tag a real run would produce.
- **Relation to §2.** This helper is developer-tooling, NOT a CI job; it does not push anything on its
  own and never runs unattended. The `verify-pins` gate (§2) still backstops the SHA-pins `dist`
  regenerates into `release.yml`. NFR-9 (committed `Cargo.lock`) is preserved: the bump commit includes
  the refreshed lock. Semver stability from GA is D35's rule — the helper is the mechanical way to cut
  the tags that honour it.
- **Presentation (T3.8).** The helper's terminal output is styled with `anstyle` (already in the lock
  via clap → no new dependency): a header banner, colored pass/fail pre-flight checks, a boxed release
  plan (with the version diff + tag emphasized), a loud red IRREVERSIBLE banner before the typed gate,
  and colored success/abort lines. Color is decided ONCE per stream, honouring `NO_COLOR`, `CLICOLOR`,
  `CLICOLOR_FORCE` (via a pure, unit-tested helper) and auto-disabling on a non-TTY or when `NO_COLOR`
  is set: the structured `stdout` output keys on `stdout`'s TTY-ness, while the `stderr` spinner + error
  lines key on **`stderr`'s OWN** TTY-ness — so a redirected `stderr` (`2>log`) stays plain even when
  `stdout` is a TTY. Styling is a pure presentation layer over the same output sinks, so the safety model
  is UNCHANGED (numbered menus stay numeric; the typed-tag double-confirmation stays free-text;
  `--dry-run` mutates nothing; the pre-flight order and the atomic push are as above). The two slow steps
  (`git fetch`, `cargo update`) show a TTY-gated spinner that degrades to a single static line off a TTY
  and reports the step OUTCOME (a FAILED step renders a failure line, never a success glyph); the spinner
  and all diagnostics go to **stderr**, structured output to **stdout** (NFR-14).
- **Maintenance branch (v1.0.3, `ub-kpe`, PRD §4 D29 clause F6).** 1.0.x patches are cut from `release/v1.0.x`
  (created at tag `v1.0.2`, never merged back). The helper ON THAT BRANCH accepts HEAD = `main` or exactly
  `release/v1.0.x`, and on `release/v1.0.x` refuses any computed version off the 1.0 line (1.0.z only: no minor or
  major bump); otherwise it keeps the same pre-flight, typed confirmation, `release: vX.Y.Z` commit, annotated tag and
  atomic push (`git push --atomic origin release/v1.0.x <tag>`); the branch's ci-cd §3.3 and RELEASING.md are
  authoritative for those cuts. 1.0.x work branches off `release/v1.0.x`; its run-report and `.unblock/issues.jsonl`
  re-export land in that pull request and again on `main` (Miguel's ruling of 2026-11-18, tracker comment 445). **This
  helper on `main` is unchanged and releases only from `main`.** Ordering rule: a 1.0.x final's live update smoke runs
  before the next minor (v1.1.0) is published, because `unblock update` targets the latest stable release.

## 4. Self-update via `axoupdater` (FR-25, v1)

- The hand-rolled `self_update` crate is **dropped** (supersedes the original's reqwest/TLS self-update stack).
- `dist` with `install-updater = true` provides the updater; unblock embeds **`axoupdater`** as a library so the
  lifecycle CLI exposes an **`unblock update`** command (D3: lifecycle/ops surface, not a domain feature). The
  command lands in `unblock-cli` behind the **`self-update`** Cargo feature (feature name ≠ command name, by
  design — CF-K; `--no-default-features` drops the `self-update` feature and with it the `unblock update` command).
- **Verify-before-swap (NFR-17):** axoupdater runs the dist installer, which verifies each artifact's **SHA256
  checksum** against `dist-manifest.json` before `self_replace` swaps the binary — a mismatched/tampered download
  is refused and nothing is swapped. GitHub artifact **attestations** are publish-side provenance (`actions/attest@v4`,
  verifiable out-of-band via `gh attestation verify`), NOT consulted on the auto-update path. No network on any
  normal command path **in local mode, the default build** — only on explicit `unblock update` (D13/NFR-17;
  remote mode is the other opt-in exception, D51).
- `AXOUPDATER_GITHUB_TOKEN` is a **client-runtime** env on the updating user's machine. It is optional. `unblock update`
  reads it and passes a non-empty value to axoupdater's `set_github_token`, which sends it as a bearer header on the
  GitHub API release query; an unset or blank value sends none. The axoupdater library reads no token env itself, so
  this read is unblock's (`ub-jh5`; until it landed, the variable did nothing). Without a token the query is
  unauthenticated and subject to GitHub's per-IP rate limit, which shared egress such as CI runners exhausts. The
  token is never rendered in the structured error or the diagnostics. It is NOT a release-workflow secret: the
  dist-generated `release.yml` publishes with `${{ secrets.WS_GH_TOKEN }}` (§3.1's hand-applied edit (2), because
  the org restricts the default `GITHUB_TOKEN`).
- **When GitHub refuses the release query (D55, from v1.0.2).** A 403 or 429 is reported as `RATE_LIMITED`
  (exit 2, `retryable:true`) and a 401 as `CONFIG_ERROR` (exit 7, `retryable:false`). The HTTP status alone picks
  the code. Whether a token was sent only picks the message, which keeps the `self-update failed:` prefix, the
  status and the query URL. It tells the user to set `AXOUPDATER_GITHUB_TOKEN` or retry later (403 or 429, token
  unset), to retry later and check the token (403 or 429, token set), to replace or unset a token GitHub rejected
  (401, token set), or to set `AXOUPDATER_GITHUB_TOKEN` to a token the release source accepts (401, token unset,
  reachable only through a GitHub Enterprise base-URL override). Every other
  update failure stays `INTERNAL_ERROR`, exit 1. The binary that sends the query decides the output, so v1.0.0
  and v1.0.1 still report any refusal as `INTERNAL_ERROR`, exit 1, and send no token (PRD §4 D55 clause (10)(iv)).
- **Known residual: the token can follow a cross-origin next page (`ub-bq8`, accepted for v1.0.2).** When
  `/releases/latest` fails or has no installer asset, and on the pre-release path, axoupdater 0.10.0 falls back
  to paging the release list. It follows each response's `Link: <url>; rel="next"` header and sends the bearer
  token on every page request, with no check that the next URL has the first request's origin. Each page is a fresh
  request, so reqwest's rule that drops `Authorization` on a cross-host redirect does not apply. Whoever shapes the
  release source's responses can therefore force the fallback, name another host as the next page and collect the
  token there: GitHub itself against `api.github.com`, or the operator of a GitHub Enterprise or mirror base URL.
  Only users who set `AXOUPDATER_GITHUB_TOKEN` are exposed, and v1.0.2 is the first release that sends it. unblock
  cannot close this without forking the release query, because axoupdater owns the pagination loop. The fix
  belongs upstream: follow a next URL only on the same origin when a token is set. Miguel accepted the residual for
  v1.0.2 on 2026-10-28, and `ub-bq8` stays open until that upstream fix lands.
- **Live end-to-end smoke — where it lives (`ub-lp9.26`).** Hermetic tests cannot reach the real path, because it
  needs two **published** releases. `crates/unblock-cli/tests/update_verify.rs` pins only the client-side
  no-swap half. The live smoke is the manual **`workflow_dispatch`** workflow
  `.github/workflows/update-smoke.yml`, and the runbook step "After every published release" in `RELEASING.md`
  fires it once per stable release. The workflow has no `pull_request`/`push` trigger, so it never runs on the
  per-PR gate. It is not Rust code, so the `no-network` scan is untouched (D13). Its steps live in
  `scripts/release/update-smoke.sh` (shell installer) and `scripts/release/update-smoke.ps1` (powershell
  installer), so a human can run the same thing by hand. Each leg installs N with the **real** dist installer
  (a genuine `unblock-cli-receipt.json`). Then `unblock update --dry-run` must report N+1 with the binary
  byte-identical, `unblock update` swaps, and the swapped binary must report N+1 and serve `version`,
  `migrate` and `doctor` on N's workspace. N+1 must be the latest **stable** release, since the updater
  always targets latest. **Covered:** all five shipped triples, each on a native runner. **Uncovered,
  knowingly:** Windows ARM64 hosts, which have no triple of their own and run the x86_64 build under
  emulation (D36). **Non-goals:** it does not re-test dist's own SHA256 code (dist's suite covers it) and
  does not move attestations onto the update path. **Runs so far:** a hand rehearsal on 2026-10-02,
  `v1.0.0-rc.6 → v1.0.0` on `aarch64-apple-darwin`, passed. The acceptance run, `v1.0.0 → v1.0.1` on
  2026-10-02 (workflow run 37020158075), passed on every triple. Four legs passed in CI. The
  `aarch64-apple-darwin` leg hit GitHub's anonymous per-IP rate limit (`403`) twice on the shared
  `macos-15` runner, then passed by hand with the same script. That 403 exposed `ub-jh5`: v1.0.0 and v1.0.1
  never send `AXOUPDATER_GITHUB_TOKEN`; the fix lands after v1.0.1. The run also exercised the D46 ladder
  on a GA-created database (`migrate`: schema 1 → 2, applied). **Reading a refusal in a later run** depends on
  which binary sent the refused query, and a leg runs two that query GitHub. The `update --dry-run` and `update`
  steps run the `from_tag` binary, and the post-swap `update --dry-run` runs the `to_tag` binary. A v1.0.0 or
  v1.0.1 binary never sends the workflow's token and reports any refusal, a 403 or a 429, as `INTERNAL_ERROR`,
  exit 1. A v1.0.2 or later binary sends the token and reports a refusal that still happens as `RATE_LIMITED`,
  exit 2, or `CONFIG_ERROR`, exit 7 (D55). So the `v1.0.1 → v1.0.2` run can already show the new form at its
  post-swap step. Key on the step, the code and the exit code, never on reqwest's reason text. The
  `v1.0.1 → v1.0.2` run on 2026-10-29 (workflow run 40846567896) passed on every triple. Four legs passed in
  CI. The `aarch64-apple-darwin` leg failed at `update --dry-run`, run by the installed v1.0.1 binary, with
  `INTERNAL_ERROR`, exit 1, naming `403 rate limit exceeded`: the step 3 exception in `RELEASING.md` §5. It
  then passed by hand with the same script and the token set. Its post-swap `update --dry-run`, the first
  query GitHub received from a token-sending binary, exited 0. No `RATE_LIMITED` or `CONFIG_ERROR` path was
  hit, so the D55 refusal mapping was not exercised live. The `v1.0.2 → v1.0.3` run on 2026-11-19 (workflow
  run 44537692027, `ub-kpe`) passed on every triple, all five legs in CI, with no `403` or `429` at any step,
  so the D55 refusal mapping was again not exercised live. The `v1.0.3 → v1.0.4` run on 2026-11-23 (workflow
  run 45204278325, `ub-b9z`) passed on every triple, all five legs in CI, with no `403` or `429` at any step, so
  the D55 refusal mapping was still not exercised live.

## 5. Mapping to PRD NFRs

| NFR | How this plan satisfies it |
|---|---|
| NFR-9 supply-chain | CI: clippy/forbid, `cargo audit` + `cargo deny`, committed `Cargo.lock`, SHA-pinned actions (incl. dist-generated workflow). |
| NFR-10 minimize deps | `cargo deny` transitive budget; dropping the `self_update` reqwest/TLS stack in favour of `axoupdater`. |
| NFR-11 portability | 5 target triples, single self-contained binary; (optional musl for fully-static Linux — see Open Items). |
| NFR-12 stable toolchain | `toolchain` job pins `rust-toolchain.toml` to stable `1.96.0` and builds `--locked`; a green stable build is the gate (no nightly-only features). |
| NFR-17 self-update/signing | publish-side attestations (`actions/attest@v4`, `gh attestation verify`); client verify-before-swap = the dist installer's SHA256 checksum (`dist-manifest.json`); no network on normal paths; the workspace-wide `no-network` symbol-scan job enforces confinement (whitelisting only the `self-update` axoupdater path). |
| NFR-1/2/3 | `criterion` gate, 250k scale job, contention lab in CI. |
| NFR-5 | `stress-integrity` job (T3.4): long-lived + interleaved-write integrity harness over the `unblock-sync` fault-injection seam. |
| NFR-18 | `rate-limit` job (T3.5): single-MCP-server rate-limit assertions. |

## 6. Version placement

- **CI quality gate:** exists from **M0** (the contract suite + contention lab are M0 exit gates).
- **Release/distribution pipeline + self-update:** lands at **v1 GA** (end of M3). `dist` config is added once the
  `unblock` binary exists (after M3/T3.1).
- **Roadmap:** FR-25 self-update was moved **v1.1 → v1** (now via `axoupdater`); the `00-roadmap.md`
  feature-to-version matrix already reflects FR-25 in v1.

## 7. Open items

> **Out of v1 GA (D35):** the homebrew tap, npm installer, macOS notarization, and linux-musl below are all
> deferred past v1 — shell + powershell installers across the 5 gnu/darwin/msvc triples cover the 1.0.0 GA.

- **Homebrew tap** — add the `homebrew` installer + a `websublime/homebrew-tap` repo (deferred; shell/powershell cover v1).
- **npm installer** — attractive because MCP clients are often Node (`npx unblock`); revisit post-v1 with an `@websublime` scope.
- **macOS notarization** — attestations cover provenance; Gatekeeper notarization (Apple Developer cert) deferred unless a macOS GUI install path is wanted.
- **linux musl** — add `*-unknown-linux-musl` triples if a fully-static Linux binary is required by NFR-11.
- **dist version pin & action re-pinning** — pin `dist`; re-run the SHA-pinning verifier whenever `dist` regenerates the release workflow.
