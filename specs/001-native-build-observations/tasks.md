# Tasks: native Cargo build observations

**Owner:** a separately allocated implementer in dzackgarza/cargo.
**Inputs:** the exact [specification](spec.md), [design and fixed cases](research.md)
and [dependency order](native-observations.dot).
All implementation tasks below are unchecked. This planning contribution
does not build, execute, install or publish a native producer.

**Entry:** [cas-dsl T172](https://github.com/dzackgarza/cas-dsl/blob/main/specs/001-categorical-research-language/tasks.md#core-transport-gate)
and the published [ai-review-ci000 T002](https://github.com/dzackgarza/ai-review-ci/blob/main/specs/000-feedback-loop/tasks.md)
command/native-event recording contract and its separately published complete
T011 Linux descendant-process adapter. T011 may be completed before CAS T172
for the Lean receiver; this Cargo unit still requires both released producers
and CAS T172, exactly as its accepted specification requires. The shared recorder is used before
the first setup/bootstrap/check. The separate QC Rust-profile implementer
owns T005 in that repository and consumes Cargo's completed T005 below.

## Prescribed private acceptance and focused feedback

Use the actual T001-recorded absolute built Cargo as `CARGO_OBSERVATION_CARGO`,
with the dated compiler selection from the accepted research. The pinned native
[test guide](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/doc/contrib/src/tests/running.md)
and `tests/testsuite/main.rs` own the integration target and module selectors.
For each exact testsuite selector named below, the private implementation-unit
acceptance runs
`rustup run nightly-2026-12-12 "$CARGO_OBSERVATION_CARGO" test --locked -p cargo --test testsuite -- SELECTOR --exact`.
For the exact job_state panic selector use the same command with `--lib`
instead of `--test testsuite`. `SELECTOR` is one literal fixed selector,
not a pattern or a new runner. Require the intended case to execute, with its
actual native result; zero selected or unexpectedly ignored cases fail the
qualification. All setup/compiler/test descendants use the published QC route.
Preparation, dependency installation and building a missing producer stay
outside focused/hook checks. The full applicable native suite uses that same
exact source/compiler tuple under its actual contributor policy at the
explicit complete-unit milestone. These command bodies are not permission for
an agent to invoke private builds or suites directly. Reuse the existing
private ai-review-ci/justfiles/rust.just _rust-build/_cargo-test/test-ci
recipe conventions and the prescribed native
selectors, with task acceptance and milestone publication owned by the native
workflow. The public edit-loop entry may select one already prepared native
case only, with no compilation or installation; the current ai-test-focus
CLI has no Cargo runner. Do not add a local test dispatcher.

The planning contribution itself uses its configured native commit/publication
route. It does not execute these future acceptance commands or complete their
implementation tasks.

The private unit-commit acceptance recipe is the existing
`just -f ~/ai-review-ci/justfiles/rust.just -d . _cargo-test`, on the exact
prepared T001 compiler/Cargo environment; its native Cargo tests contain the
fixed cases below. The private milestone/CI recipe is the same owner's
`test-ci`, preserving the contributor-required native and quality checks.
These are future implementation-boundary checks; the unchanged configured
hook still owns this planning contribution. The two unit headings bind those
same private recipes without introducing a task dispatcher.

## One complete native implementation unit

### Unit 1: T001, T002, T003, T004

Paths: src/compiler/job_queue/job_state.rs, src/compiler/job_queue/job.rs, src/compiler/job_queue/mod.rs, src/ops/cargo_compile/mod.rs, src/ops/cargo_test.rs, src/compiler/timings/mod.rs, src/compiler/custom_build.rs, src/util/log_message.rs, src/util/logger.rs, src/util/flock.rs, :(glob)src/ops/cargo_report/**, tests/testsuite/build_analysis.rs, tests/testsuite/timings.rs, tests/testsuite/build_script.rs, tests/testsuite/warning_override.rs, tests/testsuite/docscrape.rs, tests/testsuite/build.rs, tests/testsuite/test.rs, :(glob)records/timing/**

This is one coupled implementation unit: fix the fixtures and actual native
outcomes, complete the producer, then execute all required new native-event
checks before the unit is marked complete. The workflow lands this one
complete unit only after the entire C01–C12/native-suite qualification passes
at its private task/milestone boundary; no partial task closure or
working-step commit precedes that acceptance. Focused feedback uses the one
affected prepared case below. Bootstrap uses the already released
shared command/process recorder and does not pretend the new Cargo producer
exists. Complete the entire unit; no task is accepted as an incomplete event
stream or as a waiver of a native result.

- [ ] T001 Fix and qualify the exact source inputs, native control programs,
  native outcomes and bootstrap route. Use Cargo
  7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e and the selected dated nightly from
  research.md. Preserve the fixed C01–C13 programs/selectors, including the
  compiler type error, build-script exit101/latch, unchanged/changed-input
  cache controls, native warning/docscrape/signal cases, expected/mismatched
  panic and compile_fail/no_run/merged doctest distinctions. Reuse the native
  testsuite and existing process support. Bootstrap with the actual published
  QC T002 route and separately published complete T011 Linux
  descendant-process tuple before the new producer exists. Consume the entire
  released interface, including actual run/revision/toolchain/environment,
  selected actual child input, cwd and ordered argv for build comparison.
  Retain the published process-observation clock meanings separately from Cargo's
  native clocks, original native launch errors and native output/descriptors. Qualify
  the actual compiler/build-script descendants, measured intervals, native
  exit/signal outcomes, incomplete-history rejection and eventual finite drain
  against fixed C01. Complete history requires the actual final descendant/tree
  and channel cut; native caller return does not wait for surviving descendants.
  Preserve native wait/status/killpg and its original return budget, using the
  shared reader's pending-history completion. Cargo's own FileLogger invocation
  cut remains separate. Then record the absolute built Cargo path, source digest,
  rustc/rustdoc identities, target and selected interface.
  **After:** CAS T172 and published QC000 T002/T011.
  **Fixed checks:** C01 at
  `tests/testsuite/build_analysis.rs::observation_bootstrap_provenance`;
  all other fixed case inputs are established before T002/T003.
  **Acceptance:** the exact source/compiler/process tuple and complete fixed
  programs are reproducible. Native unit/per-test claims begin only after
  the real producer is built. A channel-masqueraded command or synthetic
  process duration is not the selected release proof.

- [ ] T002 Implement complete native event production at the existing
  JobState/Job::freshness/JobQueue/Timings/LogMessage owners. Classify actual
  fresh queue-inline and dirty worker branches. For a dirty job, sample entry
  at run_to_finish and raw return immediately after Job::run, or raw unwind
  in its existing panic guard, before Artifact::All delivery. Preserve the
  actual monotonic interval including observer/acknowledgment work inside
  those boundaries; do not subtract overhead or substitute writer clocks. Keep dispatch,
  queue receipt/policy, process and writer-acknowledgment clocks distinct;
  fresh bookkeeping gains no active execution span. Extend the real
  Artifact::All result path, including its panic guard, without confusing
  metadata progress with a terminal. Preserve the raw result, native policy
  disposition and final Cargo result separately. Extend the same BuildLogger
  lifetime through compile_with_exec's late warning-policy decision; retain
  BuildFinished as compilation completion. cargo_test's later binary/doctest
  execution and the outer QC lifecycle determine the eventual command result.
  Cover compiler and
  build-script success/failure, denied warnings, permitted docscrape failure,
  fresh/cached work, blocked dependencies and keep-going. Reuse actual native
  invocation/unit identities and dependency/configuration metadata.
  **After:** T001's fixed input/source contract.
  **Fixed checks:** C02/C03/C04/C05/C09/C10 at the exact
  `build_analysis::observation_unit_results`,
  `build_analysis::observation_build_script_results`, `build_analysis::observation_native_policy`,
  `build_analysis::observation_freshness`, `build_analysis::observation_parallel_and_blocked` and
  `build_analysis::observation_metadata_and_panic` selectors, plus the actual private-owner
  `compiler::job_queue::job_state::tests::observation_panic_terminal` dirty-Job
  unwind control fixed in research.md.
  **Acceptance:** actual native work produces the full defining event/result
  contract. Fresh or blocked work has no invented execution interval;
  metadata has no duplicate all-result terminal; a pre-execution notice is
  not relabelled as an observed operating-system exec. Raw return/unwind is
  unchanged when tests delay queue/writer handling. Successful compilation
  followed by test failure and denied-warning keep-going preserve all earlier
  native outcomes plus final command failure. No replacement runner,
  scheduler, unit registry or parallel semantic table is added.

- [ ] T003 Complete checked incremental delivery and collision-safe native
  invocation reservation in FileLogger/BuildLogger/RunId and the existing
  filesystem owner. When file logging is selected, atomically reserve a
  fresh run filename, resolving an identical workspace/timestamp candidate
  before events are published. Do not reopen another invocation's log.
  Preserve native indexes, workspace comparison, disabled logging and
  in-memory-only behavior. Retain old/new RunId parse round trips and actual
  timestamps; do not manufacture time for uniqueness. A report/workspace lookup
  remains nonmutating, and ordinary existing-file users retain their original
  filesystem semantics. Extend the existing writer path so required start
  acknowledgment comes directly from the existing independent writer and
  means acceptance/flush before the dirty Job::run call in required-delivery
  mode. No fresh inline job waits on its own queue. C06 holds the writer before
  acknowledgment and requires no actual dirty-work entry; releasing the
  writer must then allow the native entry marker and readable start. An
  enqueue-only start that enters work before acknowledgment fails.
  Preserve distinct native entry/raw end and delivery clocks, with real
  serialization/channel/write/flush/shutdown failures and a finite
  invocation cut. Retain the existing native work/scheduling and error
  owners; do not add a work-release protocol.
  **After:** T001; integrate with T002's real event vocabulary in this same
  coupled unit.
  **Fixed checks:** C06/C07/C08/C09 at
  `build_analysis::observation_incremental_delivery`,
  `build_analysis::observation_interruption`, `build_analysis::observation_sink_failure` and
  `build_analysis::observation_parallel_and_blocked`.
  **Acceptance:** a start is readable while the owned latch fixture is still
  running. Normal/early-error cuts flush or report the actual failure.
  Required start-delivery failure fails complete-history acceptance without
  manufacturing a compiler result or marking unexecuted work executed.
  Optional-observer compatibility remains explicit. After a hard kill,
  preserve the delivered unmatched start and actual termination evidence;
  invent no terminal, duration or result. Deterministic collision and real
  concurrency preserve distinct complete logs with unchanged actual invocation
  timestamps. C09 round-trips old/new RunIds through the native report reader,
  checks workspace/session lookup reserves no file, and verifies existing-file
  clients are unchanged. Fresh and unmatched observations create no completed
  timing rows; actual incomplete native outcomes remain incomplete.

- [ ] T004 Complete the entire producer's native behavior, observation and
  compatibility qualification on the exact selected tuple. Execute C01–C12
  and the named existing build_analysis, timings, build-script failure and
  interrupted-restart, warning_override, docscrape, signal and test-exit
  controls. Use the real built Cargo under the dated rustup selection and
  native libtest/rustdoc JSON/timing facilities. Preserve expected/mismatched
  panics, ignored/filtered tests, concurrent execution, nonzero exits and
  compile_fail/no_run/merged doctest behavior. Preserve actual intervals:
  merged shared compilation is one interval plus separate case outcomes;
  standalone compile_fail/no_run keeps compilation/policy scope; ignored
  tests have no duration. Verify successful compilation followed by actual
  test failure at the outer command boundary. Reconcile the existing native
  report readers with the extended LogMessage/RunId interface, retaining old
  log reading and the exclusion of unexecuted fresh units from timing rows.
  **After:** complete T001–T003.
  **Fixed checks:** all C01–C12 selectors, especially
  `test::observation_native_results` and
  `test::observation_doctest_results` and the exact job_state native unwind
  selector above (run through the actual library-test owner).
  **Focused edit-loop feedback:** the one affected prepared exact C01–C12 selector (T001:C01;
  T002:C02 or its private panic boundary; T003:C06 or C09; T004:C11 or C12)
  without a build or installation. The command forms above belong to private
  acceptance. Preserve warning-free source, rustfmt/spelling checks as required
  by the contributor guide and the configured shared/fork hooks.
  **Complete-unit/pre-publication milestone:** execute every C01–C12 selector,
  every named unchanged native regression and the full applicable Cargo suite
  on that same tuple through its private native task/milestone acceptance. No
  T001–T004 checkbox or commit closes before this entire qualification passes.
  Reuse the private native/shared Rust recipes; invent no upstream recipe.
  Record every actual setup/build/test/nested
  computation through the shared published route.
  **Acceptance:** the whole native observation contract passes together with
  unchanged native semantics. An outer wall-time, successful wrapper,
  fabricated event, scenario-fed answer or omitted failure cannot close the
  unit. No Rust/libtest/rustdoc fork is needed.

## Tested native publication

### Unit 2: T005

Paths: .github/workflows/native-observations-release.yml, README.md, tests/testsuite/build_analysis.rs, :(glob)records/timing/**

The same private _cargo-test task acceptance now includes the actual C13
archive consumer supplied by T005; test-ci remains the complete publication
milestone. Passing the earlier producer tests alone cannot close this unit.

- [ ] T005 Publish the exact qualified fork source and Linux producer
  archive, with the existing licenses, source/compiler/interface provenance
  and content digests, through the fork-owned release workflow. Preserve the
  existing native source/release owners and do not require upstream Rust
  credentials or approval. Before publication, run a fresh consumer against
  the unpacked artifact explicitly using existing ProcessBuilder/test support;
  record that binary's digest and reject a rebuilt/substituted Cargo.
  **After:** complete T001–T004 and their actual full unit acceptance.
  **Focused edit-loop check on the prepared artifact:**
  `build_analysis::observation_release_identity` under the exact testsuite
  command above checks the actual archive digest/source/compiler/interface
  tuple and existing complete-unit qualification, rejecting a substituted
  binary or stale tuple. It does not re-run the qualification cases.
  **Mandatory pre-publication check:** C13,
  `tests/testsuite/build_analysis.rs::observation_release_consumer`,
  repeats the real C02/C03/C05/C06/C07 compiler/script/freshness/live-delivery/
  interruption cases on the archive.
  **Publication acceptance:** the immutable tested source/archive tuple is
  usable by the separate [QC000 T005 implementer](https://github.com/dzackgarza/ai-review-ci/blob/main/specs/000-feedback-loop/tasks.md).
  Supply its exact native interface, version, compiler and checksums.
  This native release does not wait for that consuming task's completion.
  The consumer pins the released artifact and separately completes the
  entire Rust-profile integration and durable normalized history.
