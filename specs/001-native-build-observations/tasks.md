# Tasks for [native Cargo build observations](https://github.com/dzackgarza/ai-review-ci/issues/575)

This file is an [itree v1 task document](https://github.com/dzackgarza/itree/blob/e32c566/src/itree/tasks.py). The `prerequisites` of each record are the tasks of this repository that precede it: the tasks that its description names as earlier work, and the tasks that precede it through a task of another repository in the [checked dependency graph](native-observations.dot).

**Owner:** a separately allocated implementer in dzackgarza/cargo.
**Inputs:** the exact [specification](spec.md), [design and fixed cases](research.md)
and [dependency order](native-observations.dot).
All implementation tasks below are unchecked. This planning contribution
does not build, execute, install or publish a native producer.

**Entry:** [cas-dsl T172](https://github.com/dzackgarza/cas-dsl/blob/75cc1460d60adcec746516592fb7342ccb143c7e/specs/001-categorical-research-language/tasks.md#core-transport-gate)
and the published [ai-review-ci000 T002](https://github.com/dzackgarza/ai-review-ci/blob/55445ebcafa7b810de454460566b86a4a53d59df/specs/000-feedback-loop/tasks.md)
command/native-event recording contract and its separately published complete
T011 Linux descendant-process adapter. T011 may be completed before CAS T172
for the Lean receiver; this Cargo unit still requires both released producers
and CAS T172, exactly as its accepted specification requires. [QC000 T012](https://github.com/dzackgarza/ai-review-ci/blob/55445ebcafa7b810de454460566b86a4a53d59df/specs/000-feedback-loop/tasks.md)
and Cargo T001–T004 are one complete joint qualification unit, with separate
owner implementers. T012 is not an independently completed predecessor to
Cargo T001. Its real shared interface and Cargo's actual native attachments
must exist before the first affected invocation; all required checks close
the unit jointly. The published T002/T011 recorder observes the first setup,
bootstrap and check. Downstream QC005 consumes Cargo's completed T005.

## Prescribed preparation, focused feedback and private acceptance

The [native test guide](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/doc/contrib/src/tests/running.md)
and `tests/testsuite/main.rs` own the real tests. T001 wires normal shared Rust
delegation, a public `test-file FILE CASE` delegate to the exact shared command
below, and literal private preparation/acceptance recipes in the fork's `justfile` (absent at the inspected baseline), with README ownership. Use the
existing central profile and native task-boundary conventions, not a dispatcher,
local recorder, copied test runner or new workflow. This is future implementation
wiring; the present planning contribution uses its unchanged configured hook.

### Supported native feature configuration

The initial Cargo package uses ordinary defaults, whose declared transport is
`http-transport-curl`. The pinned
[manifest](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/Cargo.toml)
requires exactly one curl/reqwest transport for library use; enabling all package
features is not this supported tuple. The actual
[native CI](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/.github/workflows/main.yml)
uses default-feature `cargo test -p cargo` and
`cargo clippy --workspace --all-targets --no-deps --keep-going` with
`CARGO_BUILD_WARNINGS=deny`. Retain its complete native suite, workspace and
package-specific feature jobs; this selected Cargo tuple does not replace them.

The QC implementer supplies T012's central compatibility correction within
the complete joint unit. Eligibility follows its source/compiler/feature/CI
contract, never a consumer flag, path, repository label or local mode. Source-only
manifest/lock/feature selection may precede implementation. Actual native matrix
qualification uses the instrumented candidate after the required T001–T003
and shared observation paths exist, through ordinary `just test-ci` and the
existing delegated test/Clippy/CI owners.
There is no Cargo feature-policy export or caller override. Compatible ordinary
callers retain their existing all-features checks; unqualified drift fails
without silently falling back or skipping any check.

For this pinned Cargo source, retain each actual native command and condition:

| Native owner | Required native command and condition |
| --- | --- |
| Cargo package | `cargo test -p cargo` with ordinary default/curl features. |
| Argfile regression | `cargo test -p cargo --test testsuite -- fix::` with `__CARGO_TEST_FORCE_ARGFILE=1`. |
| Other workspace packages | `cargo test --workspace --exclude cargo --exclude benchsuite --exclude resolver-tests`. |
| Nightly build-rs | `cargo test -p build-rs -F unstable` and `cargo test -p build-rs-test-lib -F unstable`, on the native nightly matrix. |
| Bench/capture | `cargo test -p benchsuite --all-targets -- cargo`; `cargo check -p capture`. |
| Schema | `cargo test -p cargo-util-schemas -p cargo-util-config -F unstable-schema`, on stable. |
| Wasm schema | `cargo check -p cargo-util-schemas --all-features --target wasm32-unknown-unknown`, on the native prepared stable target. |
| Resolver | `cargo test -p resolver-tests`, on stable. |
| Build-std | Native nightly/rust-src `cargo build`, then `cargo test -p cargo --test build-std` with `CARGO_RUN_BUILD_STD_TESTS=1`. |
| Clippy | `cargo clippy --workspace --all-targets --no-deps --keep-going`, on the native stable platform matrix with `CARGO_BUILD_WARNINGS=deny`, retaining the shared deny-warnings checks. |

Preserve the actual native matrix's tools, target and platform conditions, public
network/container controls, smoke tests, docs, MSRV, formatting and other checks;
the table fixes feature-sensitive rows and is not a replacement for that full
workflow. In addition, consume the central source-qualified valid-feature coverage
required by the shared quality contract, including both actual transport paths and
every compatible additive feature in its admitted maximal configurations; do not
claim an arbitrary feature powerset. Keep ordinary default/curl in the initial
producer, testsuite/library harness, release qualification, archive and fresh C13
provenance, while separately identifying each additional qualified configuration, alongside exact
source/compiler/profile/target/digests. A changed tuple requires its own complete
central qualification. No Cargo dispatcher or prepared-libtest feature flag is
introduced.

### Prepared identities and genuine native channel

Private preparation uses the dated `nightly-2026-12-12` compiler from the accepted
research, the exact source/lockfile/features/profile/target and ordinary Cargo
build commands. Prepare the producer binary and both native harnesses:
`cargo build --locked -p cargo --bin cargo`,
`cargo test --locked -p cargo --test testsuite --no-run --message-format=json`
and the same preparation with `--lib` instead of `--test testsuite`.
These are private preparation bodies under the recorded dated rustup selection;
they are never hidden in a public focused command. The existing Cargo
`compiler-artifact.executable` messages determine the actual executable paths.
Record driver, built producer, testsuite harness and library harness separately,
with their digests, actual source/compiler identities and resolved feature policy
in the shared evidence.
Do not discover a supposedly correct artifact by a `target/deps` glob.

The native `cargo_bin!("cargo")` in both testsuite utility owners embeds
`CARGO_BIN_EXE_cargo` at compile time. T001's fixture identity check resolves and
verifies that actual path; runtime `CARGO`, another outer Cargo or a changed
`rustup run` does not redirect it. Required nightly controls must have been
compiled eligible by `cargo-test-macro`, with the dated actual rustc and without
`CARGO_TEST_DISABLE_NIGHTLY`; runtime selection cannot unignore a stale harness.
The macro also embeds `CARGO_TARGET_TMPDIR`. Its actual sandbox is recorded and
qualified, not changed by moving the executable or setting a runtime variable.

New genuine observation controls use the existing `Project::process(path)` /
`cargo_test_support::process(path)` and `Execs` environment APIs. Pass the verified
producer explicitly, set child `CARGO` to that same path, and after every
native environment/analysis/channel helper remove
`__CARGO_TEST_CHANNEL_OVERRIDE_DO_NOT_USE_THIS` and `RUSTC_BOOTSTRAP` before
invocation. Enable the actual `-Zbuild-analysis --config build.analysis.enabled=true`
interface required by the fixed controls. Require the actual compiled `CFG_RELEASE_CHANNEL` behavior
(dev when absent), the intended real unstable flag and the dated rustc/rustdoc.
Do not substitute `masquerade_as_nightly_cargo` as release proof. Existing
channel-gating regressions retain their intentional masks and original outcomes.
Parameterize the fixed C02/C03/C05/C06/C07 fixture bodies by the executable Path
so candidate and archive controls share their actual native assertions.

The fixed conformance fixtures take required `CARGO_OBSERVATION_CARGO` and
`CARGO_OBSERVATION_CARGO_SHA256` inputs from that qualification, validate them,
and pass the verified Path through those existing process helpers. They do not
fall back to a compiled/default producer when an explicit input is missing or
wrong. For T005, these inputs identify the unpacked archive binary; additionally
require `CARGO_OBSERVATION_ARCHIVE` and `CARGO_OBSERVATION_ARCHIVE_SHA256` for
the exact package and its recorded source/compiler/interface provenance. These
are inputs to the fixed native fixtures, not a new product launcher or registry.
The private recipe supplies them before mandatory controls/full-suite execution.

### Case and fixture observations from the first invocation

Before the first C01, native HTTP/feature control or other affected case,
T001 attaches the published QC T002 native-event ingress at the existing Cargo
test owners and prepares that actual instrumented harness. T012's implemented
live normalizer registers its libtest JSON source with the same reader before execution. It retains named dispatch, the native terminal
outcome and the actual case `exec_time`; suite duration remains separate.
The [pinned libtest](https://github.com/rust-lang/rust/blob/cb1dc3302d6e598161c726988f4a6257fe5f2a74/library/test/src/lib.rs)
dispatches before the body, then measures the real body with `Instant`.
A reader receipt interval is not that duration. Ignored, unentered, spawn-failed
or interrupted cases receive no invented body duration or successful terminal.

The source attachments are bounded by the exercised fixture operations:

- In [cargo-test-macro](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/crates/cargo-test-macro/src/lib.rs),
  establish the common case context before the existing `paths::init_root`.
  Bind the canonical module/function identity to the native JSON case name.
  Retain `paths.rs`'s per-test identity, root cleanup/setup and guard cleanup;
  no process-global current-case variable or thread-name inference is valid.
- In existing `cargo-test-support/src/lib.rs`, observe actual
  `ProjectBuilder::build`, its exercised file/symlink creation, and
  `Project::from_template`/`change_file`/`assert_file` setup/update/check work.
  Preserve deliberate fixture mtime backdating; it is not a duration.
- Observe `TestEnvCommandExt::test_env` before its real cold
  `rustup which rustc` query and path/home setup; retain the actual reused
  `OnceLock` path without inventing another query. Apply only the published
  common child context after ordinary cleanup where required; preserve all
  native sandbox and channel semantics.
- Observe `Execs::run`/`match_process`/`match_output` and the
  `exec_with_output` bypass at actual entry/return-or-unwind. `run_output`
  checks existing output and `build_command` only constructs a command:
  neither fabricates execution. Preserve raw child outcome separately from
  assertion outcome; an expected nonzero child can pass its assertions.
  Preserve spawn errors, captures, panics and the existing `Execs` drop rule.
- Carry the same case context at the existing `threaded_timeout` spawn;
  its helper thread does not inherit the current per-test TLS automatically.
  Retain actual wait/retry behavior and observe only entered work.

These are native monotonic semantic intervals delivered through the released
common ingress. QC T011 supplies subprocess lifetimes; do not relabel a Rust
helper interval as child-body time or sum nested intervals as extra wall time.
The Cargo process's existing `CARGO_LOG`/optional Chrome subscriber does not
supply these test-support observations. Preserve that existing logging and the
separate T002/T003 Cargo unit-result/delivery owners; add no collector or runner.
Neither case nor fixture recording waits for downstream QC005.

### One prepared case

The actual [T012 receiving task](https://github.com/dzackgarza/ai-review-ci/blob/55445ebcafa7b810de454460566b86a4a53d59df/specs/000-feedback-loop/tasks.md) and its
[canonical public contract](https://github.com/dzackgarza/ai-review-ci/blob/55445ebcafa7b810de454460566b86a4a53d59df/specs/002-qc-contract/spec.md)
fix the planned shared command below. The actual shared implementation and
native attachment are present before use; their complete qualification/publication
joins this unit's exit. A planning commit is no implemented capability. `--file`
records the existing .rs source; libtest's exact full case name performs selection.
`CARGO_OBSERVATION_TESTSUITE` and `CARGO_OBSERVATION_LIBTEST`, their digests and
the declared compiler/input tuple are the actual T001 preparation outputs,
not guessed paths. A missing, changed or stale preparation fails before running;
refresh it only through the private native preparation route.

Set `CARGO_OBSERVATION_TEST_SOURCE` and `CARGO_OBSERVATION_CASE` to the one
literal pair in the table, and `CARGO_OBSERVATION_HARNESS` /
`CARGO_OBSERVATION_HARNESS_SHA256` to its recorded prepared executable/digest.
Then the public focused invocation is:

```sh
rustup run nightly-2026-12-12 ai-test-focus --runner libtest \
  --file "$CARGO_OBSERVATION_TEST_SOURCE" --case "$CARGO_OBSERVATION_CASE" \
  --prepared-executable "$CARGO_OBSERVATION_HARNESS" \
  --prepared-executable-sha256 "$CARGO_OBSERVATION_HARNESS_SHA256"
```

Use the testsuite executable for a testsuite selector and the library executable
for a private Rust unit selector. The existing native reporter must show exactly
one intended non-ignored case with its actual result and a consistent suite and
process outcome. Zero selection, a different/multiple case, an ignored control,
malformed/missing report or contradictory successful status is not acceptance.
The same live normalizer records actual native case durations and outcomes in
shared history from this first invocation; pure final report validation alone
cannot establish that recording.
The shared route preserves its repository lock, native output/status, interruption,
canonical timing history and unchanged public process bound. It never runs
`cargo test`, rebuilds/installs the harness or producer, or prepares dependencies.
A selected native case may perform its defining small fixture compilation; that
is its measured behavior, not hidden preparation. Build/install-heavy jobserver
cases and full qualification remain private. Use only a case that meets the
existing public focused bound; the separate private gates retain their own
governed budgets without relabeling them as focused checks.

| Task | Exact focused case | Native source / prepared owner |
| --- | --- | --- |
| T001 | `build_analysis::observation_bootstrap_provenance` | `tests/testsuite/build_analysis.rs`; testsuite |
| T002 | `build_analysis::observation_unit_results`, or the affected new `compiler::job_queue::job_state::tests::observation_panic_terminal` | `build_analysis.rs` / `src/compiler/job_queue/job_state.rs`; corresponding harness |
| T003 | `build_analysis::observation_incremental_delivery`; for RunId preservation, existing `util::logger::tests::run_id_round_trip` | `build_analysis.rs` / `src/util/logger.rs`; corresponding harness |
| T004 | the affected `test::observation_native_results` or `test::observation_doctest_results` | `tests/testsuite/test.rs`; testsuite |
| T005 | `build_analysis::observation_release_identity` | `tests/testsuite/build_analysis.rs`; separately prepared fresh-consumer testsuite |

Each invocation chooses one literal row case, not a pattern or a batch. Except
for the explicitly existing RunId check, these observation selectors are fixed
new tests to be implemented at the named owners, not claimed existing/passing.
The complete coupled unit is not delivered by an intermediate focused result.

### Complete private boundaries

T001 creates the ordinary private `_native-observations-accept` recipe and binds
it to the complete T001–T004 unit's native task acceptance, with the unchanged
configured Git hook separate. The recipe explicitly executes every fixed C01–C12
selector, the new library panic selector and all five T004 jobserver selectors
on the actual instrumented harness/producer tuple, using T012's implemented
shared native report validator and the published T002/T011 recording owner.
The full native suite and shared Rust quality checks remain required via
the existing `_cargo-test` / `test-ci` owners; T012's complete source-qualified
coverage is accepted in this same joint unit.
Use ordinary `just test-ci`; preserve the complete native CI and its package-specific feature checks; neither
a generic all-features invocation nor omission of a quality check is acceptance. The generic `_cargo-test` recipe alone does not enforce this
fixed set, artifact identity or archive input. Literal required selectors and
expected non-skipped outcomes are part of the executable private recipe, not
an instruction to choose checks later. No unqualified full-suite green closes
the task. Preparation and private broad checks are invoked by their actual
native workflow/CI boundary, not manually through a public alias.

The recipe binds the literal source/case pairs below to their prepared
harnesses, verifies each expected executable digest/source/compiler tuple
before invocation, and runs this native body under the released T002/T011
private command owner and its actual preparation/CI budget. Before this body,
that existing owner registers the fresh native JSON capture with QC T012's same
live observation interface/T002 reader and establishes the T001 case/fixture
context. It retains its native launch, descriptors, wait/status and budget;
no Cargo-side collector or additional launcher is inserted. This is the native
body within that registered observation scope, followed by pure validation:

```sh
CARGO_OBSERVATION_NATIVE_STATUS=0
rustup run nightly-2026-12-12 "$CARGO_OBSERVATION_HARNESS" \
  --exact "$CARGO_OBSERVATION_CASE" -Z unstable-options --format=json --report-time \
  > "$CARGO_OBSERVATION_NATIVE_REPORT" 2> "$CARGO_OBSERVATION_NATIVE_STDERR" \
  || CARGO_OBSERVATION_NATIVE_STATUS=$?
ai-test-focus --runner libtest --file "$CARGO_OBSERVATION_TEST_SOURCE" \
  --case "$CARGO_OBSERVATION_CASE" \
  --check-libtest-report "$CARGO_OBSERVATION_NATIVE_REPORT" \
  --native-status "$CARGO_OBSERVATION_NATIVE_STATUS"
```

The existing private execution owner captures the first command's native stdout
report separately from QC log metadata, retains full stderr/output and actual
status even on failure, then supplies those exact values to the second command.
It does not use libtest `--logfile` as JSON. Both a failing native result and
a failing shared validation fail this private acceptance; no pipeline/tee exit,
empty report or stale prior report can replace the actual status. Validation
launches nothing, writes/replays no history and receives no prepared-execution
options. The existing reader records dispatch and completed helper events while
the native body runs, then actual terminal `exec_time`/outcome and the native
status at the finite cut. Its asynchronous pending-history completion does not
change the native caller's return boundary. This is literal
private recipe wiring through existing commands, not a new Cargo test program.

| Required private cases | Source / harness |
| --- | --- |
| C01–C10: `build_analysis::observation_bootstrap_provenance`, `observation_unit_results`, `observation_build_script_results`, `observation_native_policy`, `observation_freshness`, `observation_incremental_delivery`, `observation_interruption`, `observation_sink_failure`, `observation_parallel_and_blocked`, `observation_metadata_and_panic` (each full name has the same `build_analysis::` prefix) | `tests/testsuite/build_analysis.rs`; testsuite |
| C11 `test::observation_native_results`; C12 `test::observation_doctest_results` | `tests/testsuite/test.rs`; testsuite |
| `compiler::job_queue::job_state::tests::observation_panic_terminal` | `src/compiler/job_queue/job_state.rs`; library |
| `jobserver::jobserver_exists`, `jobserver::external_subcommand_inherits_jobserver`, `jobserver::runner_inherits_jobserver`, `jobserver::makes_jobserver_used`, `jobserver::jobserver_and_j` | `tests/testsuite/jobserver.rs`; testsuite; actual Make required |
| `build_script::custom_build_script_failed`, `build_script::links_interrupted_can_restart`; `build::signal_display`; `test::no_fail_fast`, `test::nonzero_exit_status` | Corresponding existing `tests/testsuite/*.rs`; testsuite |
| `docscrape::no_fail_bad_lib`, `docscrape::no_fail_bad_example`, `docscrape::fail_bad_build_script` | `tests/testsuite/docscrape.rs`; compiled-nightly-eligible testsuite |
| Existing `build_analysis::gated`, `one_logfile_per_invocation`, `log_msg_build_started`, `log_msg_timing_info`, `log_msg_timing_info_section_timings`, `log_rebuild_reason_fresh_build`, `log_rebuild_reason_file_changed`, `log_rebuild_reason_no_rebuild`, `log_msg_unit_graph`, `log_msg_resolution_events`, `json_message_build_started_with_run_id` (full `build_analysis::` prefix on each) | `tests/testsuite/build_analysis.rs`; testsuite |
| Existing `timings::timings_works`, `doc_test_units_not_reported`, `fresh_units_not_reported`, `report_generated_without_any_units`, `peak_memory_reported`, `peak_memory_reported_on_failure` (full `timings::` prefix on each) | `tests/testsuite/timings.rs`; testsuite |
| Existing `warning_override::always_show_error_diags`, `clippy`, `config`, `unknown_value`, `keep_going`, `rustc_caching_allow_first`, `rustc_caching_deny_first`, `lint_parse_pass`, `lint_build_result_pass`, `hard_warning_deny`, `hard_warning_allow`, `cap_lints_deny`, `cap_lints_allow`, `warnings_and_errors` (full `warning_override::` prefix on each) | `tests/testsuite/warning_override.rs`; testsuite |
| T005 only: C13 `build_analysis::observation_release_consumer`, with all required archive inputs; narrow `build_analysis::observation_release_identity` is additional feedback | `tests/testsuite/build_analysis.rs`; fresh-consumer testsuite |

The named existing controls are pinned in Cargo
`7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e`; their existing inputs,
assertions and intended channel behavior remain unchanged. Require the outer
qualification case to execute, while C11's deliberately ignored/filtered inner
fixtures retain their defined native outcomes. The T005-only archive controls
are added/wired at that later unit with mandatory inputs; their absence before
T005 is not an ignored or conditionally successful C13 test.

T005 extends the normal private publication acceptance with the separately
prepared, verified archive and its explicit input tuple before running mandatory
C13; missing archive inputs fail, with no skip or source-binary fallback.
Its narrow `observation_release_identity` check does not replace C13.
The existing shared native-result validator is reused at the private budget;
Cargo adds no JSON parser/runner. The concrete private publication recipe is
`_native-observations-release-accept`, requiring its artifact inputs before C13. Both complete units retain the unchanged
full milestone/CI checks and canonical `records/timing/**` output.

<!-- itree-task-document:v1:start -->
## One complete joint implementation and qualification unit

### Unit 1: T001, T002, T003, T004

**Cargo T001, T002, T003, T004 and QC T012**

**Joint acceptance:** complete QC T012 acceptance at its existing owner, plus
`just _native-observations-accept` (private) and `just test-ci` (private)
with every native full-suite requirement at Cargo. Both owners' complete
conjunction passes before either closes this unit or its implementation tasks.
Normal `test-commit`/`test-push` retain their separate central scoped checks.

Paths: justfile, README.md, crates/cargo-test-macro/src/lib.rs, crates/cargo-test-support/src/lib.rs, crates/cargo-test-support/src/paths.rs, tests/testsuite/utils/mod.rs, tests/testsuite/utils/ext.rs, src/compiler/job_queue/job_state.rs, src/compiler/job_queue/job.rs, src/compiler/job_queue/mod.rs, src/ops/cargo_compile/mod.rs, src/ops/cargo_test.rs, src/compiler/timings/mod.rs, src/compiler/custom_build.rs, src/util/log_message.rs, src/util/logger.rs, src/util/flock.rs, :(glob)src/ops/cargo_report/**, tests/testsuite/build_analysis.rs, tests/testsuite/timings.rs, tests/testsuite/build_script.rs, tests/testsuite/warning_override.rs, tests/testsuite/docscrape.rs, tests/testsuite/build.rs, tests/testsuite/test.rs, tests/testsuite/jobserver.rs, :(glob)records/timing/**

QC T012 and Cargo T001–T004 are one coupled complete unit, with distinct
source owners and implementers. Published QC T002/T011 and CAS T172 are its
external prerequisites. Source-only selection and actual process-recorded
bootstrap may precede the new native producer. Implement the shared ingress,
live normalizer and pure validator, then T001's real macro/support hooks;
prepare their instrumented harness before any affected native case runs.
Complete T002/T003 before their native-event conformance or the real Cargo
feature qualification. Internal **After** clauses describe source/input order
within this unit, never an independently completed checkbox or partial release.

Qualify T012's complete prepared-libtest, live native-history and private-policy
contract, including its independent small fixture, then its actual Cargo HTTP
and full source-qualified maximal-feature/native-CI/quality checks on the
instrumented candidate. Qualify every C01–C12/native regression, all five
Make-present controls and full Cargo suites. Each fixture/helper/native path is
installed before its first affected invocation; no outer-only initial run is
qualified retrospectively. Preserve all source/compiler/feature/harness
identities and actual native outcomes across the owners. The workflow lands
this entire conjunction before either owner marks T012 or T001–T004 complete.
Focused feedback still selects one prepared case; it cannot close a full unit.
No additional task ID, recorder, runner or QC005 predecessor is introduced.

- [ ] T001 id = "T001"
    order = 0
    prerequisites = []
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Fix and qualify the exact source inputs, native control programs,\nnative outcomes and bootstrap route. Use Cargo\n7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e and the selected dated nightly from\nresearch.md. Preserve the fixed C01–C13 programs/selectors, including the\ncompiler type error, build-script exit101/latch, unchanged/changed-input\ncache controls, native warning/docscrape/signal cases, expected/mismatched\npanic and compile_fail/no_run/merged doctest distinctions. Reuse the native\ntestsuite and existing process support. Wire the exact private preparation,\nshared focused delegation and complete fixed acceptance prescribed above.\nIntegrate the QC owner's actual source-qualified T012 Rust gates within\nthis joint unit through ordinary root justfile delegation; no consumer\nfeature export, suppression mode or fallback grants eligibility. Qualify the ordinary default/curl source, producer\nand both harnesses as the initial release tuple; retain the complete valid-feature\ncoverage and source-native check matrix prescribed above. Qualify the separately\nrecorded driver/producer/harness identities and\ncompile-time channel/sandbox eligibility before using them. Implement the\nfirst-invocation case/fixture attachments above at those existing macro/support\nowners before C01 or any affected case is first executed. Prepare the harness\ncontaining them; register its actual native JSON with the same shared reader\nbefore both public focused and private native execution. No later QC005 or\nfinal T004 result substitutes for these first-use observations. In this\npost-T172 private preparation, qualify and record the actual Make executable\nselected by native `make_exe()`, including path/version in this same test\nenvironment. It must execute before the five unchanged T004 jobserver\ncontrols; Make absence or an availability-guard return cannot discharge them.\nTheir native build/install work stays at the private preparation/CI tier.\nBootstrap with the actual published\nQC T002 route and separately published complete T011 Linux\ndescendant-process tuple before the new producer exists. Consume the entire\nreleased interface, including actual run/revision/toolchain/environment,\nselected actual child input, cwd and ordered argv for build comparison.\nRetain the published process-observation clock meanings separately from Cargo's\nnative clocks, original native launch errors and native output/descriptors. Qualify\nthe actual compiler/build-script descendants, measured intervals, native\nexit/signal outcomes, incomplete-history rejection and eventual finite drain\nagainst fixed C01. Complete history requires the actual final descendant/tree\nand channel cut; native caller return does not wait for surviving descendants.\nPreserve native wait/status/killpg and its original return budget, using the\nshared reader's pending-history completion. Cargo's own FileLogger invocation\ncut remains separate. Then record the absolute built Cargo path, source digest,\nrustc/rustdoc identities, target and selected interface.\n**After:** CAS T172 and independently published QC000 T002/T011.\nT012 is jointly qualified with this complete T001–T004 unit.\n**Fixed checks:** C01 at\n`tests/testsuite/build_analysis.rs::observation_bootstrap_provenance`;\nall other fixed case inputs are established before T002/T003. Extend C01's\nowned latch control: while the case still runs, the common reader must expose\nits native dispatch and already-completed root/setup/nested observations under\nthe correct case. Only after termination compare normalized duration to the\nexact native `exec_time`. Preserve setup-failure/unwind, expected nonzero\nchild versus passing assertion, spawn failure and missing-sink outcomes;\nno record failure may become a native success or invented terminal. Check\nactual cold/reused setup and helper-thread context propagation. T004's\nconcurrent cases must retain distinct case associations for the same helper.\n**Acceptance:** the exact source/compiler/process tuple and complete fixed\nprograms are reproducible. Native case/fixture evidence exists from the first\nprepared-harness invocation; Cargo unit-result claims begin only after the\nactual T002/T003 producer is built. A channel-masqueraded command or synthetic\nprocess duration is not the selected release proof."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

- [ ] T002 id = "T002"
    order = 1
    prerequisites = ["T001"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Implement complete native event production at the existing\nJobState/Job::freshness/JobQueue/Timings/LogMessage owners. Classify actual\nfresh queue-inline and dirty worker branches. For a dirty job, sample entry\nat run_to_finish and raw return immediately after Job::run, or raw unwind\nin its existing panic guard, before Artifact::All delivery. Preserve the\nactual monotonic interval including observer/acknowledgment work inside\nthose boundaries; do not subtract overhead or substitute writer clocks. Keep dispatch,\nqueue receipt/policy, process and writer-acknowledgment clocks distinct;\nfresh bookkeeping gains no active execution span. Extend the real\nArtifact::All result path, including its panic guard, without confusing\nmetadata progress with a terminal. Preserve the raw result, native policy\ndisposition and final Cargo result separately. Extend the same BuildLogger\nlifetime through compile_with_exec's late warning-policy decision; retain\nBuildFinished as compilation completion. cargo_test's later binary/doctest\nexecution and the outer QC lifecycle determine the eventual command result.\nCover compiler and\nbuild-script success/failure, denied warnings, permitted docscrape failure,\nfresh/cached work, blocked dependencies and keep-going. Reuse actual native\ninvocation/unit identities and dependency/configuration metadata.\n**After:** T001's fixed input/source contract.\n**Fixed checks:** C02/C03/C04/C05/C09/C10 at the exact\n`build_analysis::observation_unit_results`,\n`build_analysis::observation_build_script_results`, `build_analysis::observation_native_policy`,\n`build_analysis::observation_freshness`, `build_analysis::observation_parallel_and_blocked` and\n`build_analysis::observation_metadata_and_panic` selectors, plus the actual private-owner\n`compiler::job_queue::job_state::tests::observation_panic_terminal` dirty-Job\nunwind control fixed in research.md.\n**Acceptance:** actual native work produces the full defining event/result\ncontract. Fresh or blocked work has no invented execution interval;\nmetadata has no duplicate all-result terminal; a pre-execution notice is\nnot relabelled as an observed operating-system exec. Raw return/unwind is\nunchanged when tests delay queue/writer handling. Successful compilation\nfollowed by test failure and denied-warning keep-going preserve all earlier\nnative outcomes plus final command failure. No replacement runner,\nscheduler, unit registry or parallel semantic table is added."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

- [ ] T003 id = "T003"
    order = 2
    prerequisites = ["T001","T002"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Complete checked incremental delivery and collision-safe native\ninvocation reservation in FileLogger/BuildLogger/RunId and the existing\nfilesystem owner. When file logging is selected, atomically reserve a\nfresh run filename, resolving an identical workspace/timestamp candidate\nbefore events are published. Do not reopen another invocation's log.\nPreserve native indexes, workspace comparison, disabled logging and\nin-memory-only behavior. Retain old/new RunId parse round trips and actual\ntimestamps; do not manufacture time for uniqueness. A report/workspace lookup\nremains nonmutating, and ordinary existing-file users retain their original\nfilesystem semantics. Extend the existing writer path so required start\nacknowledgment comes directly from the existing independent writer and\nmeans acceptance/flush before the dirty Job::run call in required-delivery\nmode. No fresh inline job waits on its own queue. C06 holds the writer before\nacknowledgment and requires no actual dirty-work entry; releasing the\nwriter must then allow the native entry marker and readable start. An\nenqueue-only start that enters work before acknowledgment fails.\nPreserve distinct native entry/raw end and delivery clocks, with real\nserialization/channel/write/flush/shutdown failures and a finite\ninvocation cut. Retain the existing native work/scheduling and error\nowners; do not add a work-release protocol.\n**After:** T001; integrate with T002's real event vocabulary in this same\ncoupled unit.\n**Fixed checks:** C06/C07/C08/C09 at\n`build_analysis::observation_incremental_delivery`,\n`build_analysis::observation_interruption`, `build_analysis::observation_sink_failure` and\n`build_analysis::observation_parallel_and_blocked`.\n**Acceptance:** a start is readable while the owned latch fixture is still\nrunning. Normal/early-error cuts flush or report the actual failure.\nRequired start-delivery failure fails complete-history acceptance without\nmanufacturing a compiler result or marking unexecuted work executed.\nOptional-observer compatibility remains explicit. After a hard kill,\npreserve the delivered unmatched start and actual termination evidence;\ninvent no terminal, duration or result. Deterministic collision and real\nconcurrency preserve distinct complete logs with unchanged actual invocation\ntimestamps. C09 round-trips old/new RunIds through the native report reader,\nchecks workspace/session lookup reserves no file, and verifies existing-file\nclients are unchanged. Fresh and unmatched observations create no completed\ntiming rows; actual incomplete native outcomes remain incomplete."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

- [ ] T004 id = "T004"
    order = 3
    prerequisites = ["T001","T002","T003"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Complete the entire producer's native behavior, observation and\ncompatibility qualification on the exact selected tuple. Execute C01–C12\nand the named existing build_analysis, timings, build-script failure and\ninterrupted-restart, warning_override, docscrape, signal and test-exit\ncontrols. Also execute the unchanged `tests/testsuite/jobserver.rs` cases\n`jobserver::jobserver_exists`,\n`jobserver::external_subcommand_inherits_jobserver`,\n`jobserver::runner_inherits_jobserver`,\n`jobserver::makes_jobserver_used` and `jobserver::jobserver_and_j`\nwith T001's actual Make-present environment. Every intended native\ncheck/build/install/runner branch and its original token-inheritance,\nconcurrency or warning assertion must run; early return, ignored/omitted\nselection or an unqualified full-suite success does not count. They remain\npost-T172 private qualification, not public or pre-core admission.\nVerify the actual fixture executable, compiled harness and genuine channel\nseparately from the outer driver, as prescribed above. Use the real built\nCargo under the dated rustup selection and\nnative libtest/rustdoc JSON/timing facilities. Preserve expected/mismatched\npanics, ignored/filtered tests, concurrent execution, nonzero exits and\ncompile_fail/no_run/merged doctest behavior. Preserve actual intervals:\nmerged shared compilation is one interval plus separate case outcomes;\nstandalone compile_fail/no_run keeps compilation/policy scope; ignored\ntests have no duration. Verify successful compilation followed by actual\ntest failure at the outer command boundary. Reconcile the existing native\nreport readers with the extended LogMessage/RunId interface, retaining old\nlog reading and the exclusion of unexecuted fresh units from timing rows.\n**After:** the actual T001–T003 implementation and shared T012 paths are\npresent within this unit; their checkboxes remain open until joint acceptance.\n**Fixed checks:** all C01–C12 selectors, especially\n`test::observation_native_results` and\n`test::observation_doctest_results` and the exact job_state native unwind\nselector above (run through the actual library-test owner).\n**Focused edit-loop feedback:** use the one affected prepared case and the\nexact shared command in the table above; do not invoke private preparation\nthrough that public entry. Preserve warning-free source, rustfmt/spelling checks as required\nby the contributor guide and the configured shared/fork hooks.\n**Complete-unit/pre-publication milestone:** execute every C01–C12 selector,\nevery named unchanged native regression and the full applicable Cargo suite\non that same tuple through its private native task/milestone acceptance. No\nT001–T004 or QC T012 checkbox closes before the whole joint conjunction passes.\nThe explicit private fixed-set recipe qualifies the declared default/curl\nproducer. Shared native/quality gates additionally qualify every centrally\nadmitted maximal feature configuration and original native CI/package row,\nusing distinct actual artifacts where required. Preserve all T012 selection,\nlive history, private-policy and failure controls. A small shared fixture\nor default-only suite cannot substitute for actual Cargo feature/native checks.\nDo not attribute new enforcement to the baseline recipe or invent an upstream recipe.\nRetain the T001 first-use attachments throughout the full qualification:\nrecord actual setup/build/test/nested work in the same history, preserve\nconcurrent case and helper-thread association, and distinguish native child,\nhelper/assertion, case and recording outcomes. Native case durations must\nmatch their source reporter fields; missing/interrupted work is not fabricated.\n**Acceptance:** the whole native observation contract passes together with\nunchanged native semantics. An outer wall-time, successful wrapper,\nfabricated event, scenario-fed answer or omitted failure cannot close the\nunit. No Rust/libtest/rustdoc fork is needed."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

## Tested native publication

### Unit 2: T005

**Task acceptance:** `just _native-observations-release-accept` (private) before
the workflow-owned release-unit commit. **Milestone:** `just test-ci` (private)
and the actual C13 archive qualification before publication. The normal central
Git checks remain separate and unchanged.

Paths: justfile, .github/workflows/native-observations-release.yml, README.md, tests/testsuite/build_analysis.rs, tests/testsuite/utils/mod.rs, :(glob)records/timing/**

The private publication recipe explicitly supplies the verified archive tuple
and executes C13 through the existing native harness/process support and shared
report validator; `test-ci` remains the full milestone. The generic baseline
`_cargo-test` alone has no archive input and cannot close this unit.

- [ ] T005 id = "T005"
    order = 4
    prerequisites = ["T001","T002","T003","T004"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Publish the exact qualified fork source and Linux producer\narchive, with the existing licenses, source/compiler/interface provenance\nand content digests, through the fork-owned release workflow. Preserve the\nexisting native source/release owners and do not require upstream Rust\ncredentials or approval. Before publication, run a fresh consumer against\nthe unpacked artifact explicitly using existing ProcessBuilder/test support;\nrecord that binary's digest and reject a rebuilt/substituted Cargo. The\nsource and binary being released are the exact T004-qualified producer tuple,\nincluding the ordinary-default/curl feature policy, profile and target;\nrecord the current conformance-harness source and matching feature policy separately. Retain its T001\ncase/fixture attachment and live shared registration for the actual C13\narchive calls, with terminal native durations checked afterward. Prepare its native\ntestsuite in a fresh consumer source/target/tmp root so the compiled\n`CARGO_TARGET_TMPDIR` actually names that consumer. Moving a producer harness\nor changing a runtime variable does not satisfy freshness. Standard harness\npreparation may produce another Cargo, but it is never the archive proof.\nEvery C13 Cargo invocation uses the verified unpacked Path through existing\n`Project::process`/`Execs`, with child `CARGO` set to it and genuine channel\ncontrols applied after native environment setup. Never call `.cargo()` or\n`cargo_bin!` for the archive command. Reuse the parameterized native\nC02/C03/C05/C06/C07 fixture bodies, without copying assertions or a runner.\nBind archive path/digest, producer source/compiler/interface and harness\nidentity as required private release inputs; missing/wrong/stale inputs fail\nbefore execution. A substituted digest or prepared source binary is rejected.\n**After:** the complete joint QC T012/Cargo T001–T004 acceptance and\npublication of its actual shared interface; retain every C13 release check.\n**Focused edit-loop check on the prepared artifact:** the table's exact\n`build_analysis::observation_release_identity` invocation checks the actual\narchive/source/compiler/feature/interface tuple and qualification, rejecting the\nsubstituted binary or stale tuple. It does not re-run the broad cases.\n**Mandatory pre-publication check:** C13,\n`tests/testsuite/build_analysis.rs::observation_release_consumer`,\nrepeats the real C02/C03/C05/C06/C07 compiler/script/freshness/live-delivery/\ninterruption cases on the archive.\n**Publication acceptance:** the immutable tested source/archive tuple is\nusable by the separate [QC000 T005 implementer](https://github.com/dzackgarza/ai-review-ci/blob/55445ebcafa7b810de454460566b86a4a53d59df/specs/000-feedback-loop/tasks.md).\nSupply its exact native interface, version, compiler and checksums.\nThis native release does not wait for that consuming task's completion.\nThe consumer pins the released artifact and separately completes the\nentire Rust-profile integration and durable normalized history."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."
<!-- itree-task-document:v1:end -->
