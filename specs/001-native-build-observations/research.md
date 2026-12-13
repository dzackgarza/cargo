# Native Cargo build observations

**Date:** 2026-12-12. **Source:** Cargo 7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e.
**Status:** design for future implementation in the maintained Cargo fork.
No compiler, build, native event stream, release asset or timing history has
been produced by this planning contribution.

## Required outcome and owner

The shared feedback contract needs actual Rust build-unit and build-script
observations, including failures and interrupted work, from Cargo's existing
native owners. The current build-analysis logger already owns the relevant
unit identities and dependency information; extend that producer and its
delivery path. A replacement Rust runner, scheduler, unit registry or timing
history would duplicate the existing owners.

This receiving work follows [cas-dsl T172](https://github.com/dzackgarza/cas-dsl/blob/main/specs/001-categorical-research-language/tasks.md#core-transport-gate)
and consumes the published command/native-event recording contract from
[ai-review-ci feedback T002](https://github.com/dzackgarza/ai-review-ci/blob/main/specs/000-feedback-loop/tasks.md)
and its separately published complete T011 Linux process-observer adapter.
T002 remains complete before the selected core and does not already contain
that descendant backend. A separate Cargo implementer completes and publishes this producer before the
separate QC implementer integrates the Rust profile at T005. Cargo publication
does not depend on the consuming QC task. It is outside the selected
Python/Sage/GAP/Lean mathematical core and does not block T172.

The scope is five complete future tasks: source/fixture and bootstrap
admission; actual native result events; checked incremental delivery and run
identity; complete native compatibility qualification; tested immutable
producer publication. The first four form one implementation unit because
the native producer must exist before the newly required native-event
conformance can run. No partially observed producer is a completed milestone.

## Pinned source and current behavior

| Existing owner | Inspected behavior and implication |
| --- | --- |
| [JobState::run_to_finish](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/compiler/job_queue/job_state.rs) and [Job::freshness](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/compiler/job_queue/job.rs) | run_to_finish wraps Job::run and sends Artifact::All; its existing drop guard reports worker panic. It also runs for Fresh jobs synchronously on the queue thread. Freshness is an explicit classification input, not inferred from entering this function. Sample dirty entry and raw return/unwind clocks here before queue delivery; metadata remains separate progress. |
| [JobQueue result handling](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/compiler/job_queue/mod.rs) | Queue handling can turn an otherwise successful unit into an error under the native warning policy, and separately permits selected docscrape failures. Its ordinary successful finish route calls Timings::unit_finished. Preserve raw unit result, native policy disposition and overall invocation result separately. |
| [Timings](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/compiler/timings/mod.rs) | Current unit_start takes its elapsed clock when the Run message reaches the queue. Existing unit-finish reporting is not an all-outcomes execution terminal. Queue receipt is not native body/process entry. Fresh work does not imply an active execution interval. |
| [Compilation policy](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/ops/cargo_compile/mod.rs) and [test invocation](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/ops/cargo_test.rs) | compile_with_exec applies late denied-warning policy after compile_ws's current local BuildLogger drops. run_tests executes binaries/doctests after compilation. Extend the existing logger lifetime to cover that actual late compilation policy. BuildFinished is not the final Cargo command outcome; the existing outer QC process lifecycle observes that eventual exit/signal. |
| [Build scripts](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/compiler/custom_build.rs) | The real execution path calls state.running and then executes the selected command. Cached build-script output is a separate fresh path. Observe the native distinction and actual process result. |
| [LogMessage](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/util/log_message.rs) | It owns unit registration, native unit indexes, dependencies, build mode/platform/features, progress and the JSON-line representation. Its current envelope timestamp is sampled by the writer, not at worker entry. Extend that vocabulary; do not maintain a second semantic unit table. |
| [BuildLogger/FileLogger/RunId](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/util/logger.rs) | FileLogger uses a channel and buffered writer; current send, per-message write, flush and join failures are ignored. It flushes on shutdown. RunId formats a timestamp to milliseconds plus a workspace hash. The same workspace and timestamp candidate can therefore collide. |
| [Filesystem locking](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/util/flock.rs) | open_rw_exclusive_create uses create(true) and a lock. It does not atomically require a new pathname. A lock alone does not make two invocations distinct. |
| [Existing report readers](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/ops/cargo_report/timings.rs) and [run lookup](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/ops/cargo_report/util.rs) | Reports deserialize LogMessage and parse RunId filenames. Timing reports exclude units that never started. Preserve old-log reading, native freshness/report behavior and workspace lookup while extending the same native interface. |
| [Native build-analysis tests](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/tests/testsuite/build_analysis.rs) | Existing tests exercise the native feature gate and one log per ordinary invocation. Extend this real testsuite with deterministic collision, live-delivery, all-outcome and interruption controls. They are not evidence that these new conditions pass today. |

The existing build-analysis and --timings facilities are retained. The
observed gaps are actual native result coverage, execution-boundary clocks,
incremental checked delivery, and collision-safe file reservation. Merely
parsing the current buffered success events cannot establish the requested
complete history.

## Native event boundaries and identities

Keep the existing Cargo invocation identity and native unit index, together
with the actual package/target/mode/features/platform and dependency edges.
When file logging is selected, reserve a fresh invocation pathname atomically
at the existing RunId/FileLogger/filesystem owner. If the candidate collides,
select and reserve a distinct invocation identity before publishing events.
Never reopen or overwrite another invocation's log. Preserve the existing
workspace comparison and native unit indexes. Do not fabricate or advance an invocation timestamp to resolve a filename collision. Keep existing RunId parsing/round trips and native report lookup compatible; a workspace/session lookup must not reserve a new logfile. The ordinary open-existing semantics of other filesystem users remain unchanged. Disabled and in-memory-only
observers must not acquire a new file-logging requirement. No identity registry
or external reservation service is required.

Use Job::freshness at JobQueue::run's actual branch. Dirty jobs run on a
worker; Fresh jobs execute run_to_finish synchronously on the queue thread.
Entering run_to_finish therefore does not establish active execution.
Preserve that queue-inline fast path. Classify fresh/cache bookkeeping and
its actual result separately, without an active unit execution interval.

For a dirty job, sample monotonic native entry at the actual run_to_finish
boundary and raw return immediately after Job::run returns. On unwind, the
existing panic guard samples the raw unwind boundary before sending its
one Artifact::All result. Preserve both timestamps in the native event
vocabulary before enqueuing the result. This interval includes observation
work actually performed inside its boundaries. It does not end at
Timings::unit_finished, queue receipt, a flush or acknowledgment. Metadata
progress neither terminates nor duplicates it. Delayed result handling must
leave the already captured raw end unchanged.

A ProcessBuilder Run notice is not an observed operating-system exec
timestamp. Keep dispatch, dirty native entry/return or unwind, actual process
boundaries, queue receipt/policy and writer acknowledgment distinct. Retain
process boundaries only from their actual native owner or the qualified T011
process observer. Do not subtract observer overhead or relabel later receipt
as an earlier native execution boundary.

At each native all-results boundary, preserve the raw result actually
observed, the native policy disposition, and the final Cargo invocation
result as distinct facts. This includes a compiler failure, build-script
failure, worker panic, warning-policy failure, permitted docscrape failure,
metadata-only progress and normal success. A unit blocked by a failed
dependency is unexecuted; cached/fresh units have no fabricated execution
span. Identity and dependency metadata may still describe them.

Compilation completion and final command completion are separate boundaries.
Extend the existing BuildLogger ownership through compile_with_exec's actual
late warning-policy decision, retaining the same logger and native identity.
Use the existing internal compilation context, preserve public entrypoint
behavior, and close that logger with a checked finite cut on normal and error
returns. Keep BuildFinished's compilation meaning. cargo_test then executes
binaries and doctests at its existing owner. The existing QC command lifecycle
records the eventual Cargo process exit/signal after those operations.
Successful compilation followed by a failed test, and denied-warning
keep-going compilation, retain every earlier outcome plus the eventual
failure. No outer outcome is inferred from a build log.

Use the native result and error types already owned by Cargo. Observation
failure cannot replace a compiler result, invent a successful unit, or erase
an actual failure. Adding records must preserve scheduling, keep-going,
fingerprints, cache reuse, process signals, diagnostics and Cargo's public
exit semantics.

## Checked incremental delivery

Extend the existing FileLogger path. A required start record must be
acknowledged only after the writer has accepted and flushed it to the
selected log; channel enqueue alone is insufficient. The normal observation
path records this fact at the existing dirty execution boundary before the
ordinary work call. Acknowledgment comes from the existing independent
FileLogger writer, never a reply that the queue thread must itself dispatch.
The fresh queue-inline path keeps its classification and cannot wait for a
queue acknowledgment from its own blocked thread. Neither dirty entry nor raw
end is replaced by the writer's clock. Do not introduce a work-release protocol, replacement
scheduler or supervisor. The execution timestamp and acknowledgment timestamp
remain distinct.

Expose serialization, channel, write, flush and shutdown/join failures through
the existing result/error boundary and the shared recording contract. A finite
invocation cut must either flush all delivered observations or report the
actual observation failure. An early Cargo error still closes the reachable
native observer path. Checked incremental delivery is required while a
fixture is deliberately still running, not only after process exit.

The mandatory complete-history acceptance fails if required start delivery
fails. This does not rewrite optional-observer compatibility: an existing
initialization error may leave work unexecuted, while a later observer failure
must preserve the native outcome actually observed and the existing
continuation policy. Mark unexecuted work unexecuted. No new compiler result
is manufactured to represent a logger failure.

A hard kill after a delivered start can leave an unmatched start. Preserve
that record and the actual termination evidence; do not invent an end,
duration or unit result. Restart follows the existing fingerprint and cache
rules. These controls establish what was observed and expose failed coverage;
they do not license incomplete history as successful acceptance.

## Native compiler and bootstrap

The selected initial release target is Linux x86_64 with
nightly-2026-12-12-x86_64-unknown-linux-gnu, Rust source
cb1dc3302d6e598161c726988f4a6257fe5f2a74. Its dated official
[toolchain manifest](https://static.rust-lang.org/dist/2026-12-12/channel-rust-nightly.toml)
was checked during source intake, with SHA256
1c5410914aad8fa1cd74a24f70a5faaae60d6acae243bb35b60609d934824863.
The Cargo package's actual compiler requirement remains in
[Cargo.toml](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/Cargo.toml); the worker must record the exact selected
compiler and Cargo source tuple. This plan has not installed or built it.

QC T002's published command/native-event recorder is active before the
first preparation or bootstrap command. The complete T011 adapter
must be published before Cargo T001. Its native conformance is independently
qualified at the QC owner; Cargo T001 additionally qualifies the real compiler
and build-script bootstrap. Use the ordinary source build:

```sh
rustup run nightly-2026-12-12 cargo build --locked --bin cargo
```

### Shared bootstrap observer and receiving task

The sole implementation, source-selection and native-qualification authority for
this observer is [QC feature000 T011 research at its actual planning revision
5aacf4ee826cc2cceccc6a107bec31d72113f2d3](https://github.com/dzackgarza/ai-review-ci/blob/5aacf4ee826cc2cceccc6a107bec31d72113f2d3/specs/000-feedback-loop/research.md#t011-shared-process-observation-before-native-bootstrap).
That committed design is not a claim that the producer is implemented or
published. Cargo consumes its actual separately qualified release tuple; it
neither implements another observer nor copies a second probe/reader policy.

Published QC T002 precedes complete QC T011. The latter is also required before
the selected native Lean bootstrap, then QC T006/T009 and the CAS core gate.
Cargo's separate order is {completed CAS T172, published QC T002, complete QC
T011} → Cargo T001–T004 → Cargo T005 → QC T005. Full QC T010 still retains every
profile and producer obligation. Cargo publication never waits for its QC
consumer, and moving the shared observer earlier does not move Cargo before
CAS T172. The Cargo prerequisite and complete original acceptance are unchanged.

The released T002 interface supplies the acknowledged durable outer-command
start, actual context, reader, single sink and ordinary durable publication.
The complete T011 release supplies the actual root/descendant relationships,
observed command/process intervals and native exit/signal outcomes through its
published measurement semantics. Correlate the run, source revision, selected
toolchain/environment and native input, cwd and ordered argv needed for the
actual build comparison. Cargo's bootstrap consumes that interface unchanged,
including interruption, unsupported-tuple, missing/truncated delivery,
observer/sink failure and complete drain rejection. Asynchronous ingestion
is not a per-child acknowledgment barrier, and later receipt times do not
replace the captured observations. The later native Cargo unit entry/return
and unwind clocks remain at their existing Rust owners; an outer or child
process interval does not substitute for them.

For compiler/build-script comparisons, consume the declared actual child
inputs rather than assuming the root environment is inherited unchanged.
The QC producer supplies presence/value fingerprints for the selected build
inputs, including OUT_DIR, HOST, TARGET, PROFILE, OPT_LEVEL, DEBUG, NUM_JOBS,
CARGO_ENCODED_RUSTFLAGS, CARGO_CFG_*, CARGO_FEATURE_* and DEP_* where applicable.
Unset and empty remain distinct. This is the selected build-comparison
contract, not a requirement to retain or fingerprint an entire environment.
Its measured process observations retain their published clock meanings;
they cannot replace Cargo's native Rust entry/return/unwind timestamps.
Preserve the original native launch OSError (including errno and filename),
a real target exit, and observer failure as different outcomes, with unchanged
native output and inherited descriptors. The shared QC owner qualifies this
behavior and its private-channel closure; Cargo consumes the release.

The supported Linux process-observer, reader and shared-interface tuple is
prepared and qualified by the actual QC owner before use. Its cited
primary-source comparison and fixed native controls select the standard
observation facilities; Cargo adds no observer parser, process runner,
privilege change or recording store. No focused check installs tools, prepares
a compiler, or changes the host. Missing required support rejects this
bootstrap's admission rather than falling back to parent elapsed time.

Cargo T001's C01 separately exercises the real selected compiler and build-script
bootstrap through that released route, with their actual effective inputs,
creation/execution/exit or signal observations and final drained cut. Native
build-script inputs are fixed by this source's
[src/compiler/custom_build.rs](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/src/compiler/custom_build.rs);
its per-child output directories, target/profile, configuration and dependency
metadata may differ even under the same outer Cargo command. This bootstrap
establishes actual process observations before the new Cargo producer exists;
it does not claim the future in-process unit/per-test observations. All C01–C13
native Cargo acceptance below remains required without change.

After the producer is built, use the absolute built Cargo path under the
same rustup run selection, so compiler, rustdoc and native test behavior cannot
silently drift. The
[contributor workflow](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/doc/contrib/src/process/working-on-cargo.md)
documents this invocation form. The selected real build-analysis interface
and native test command are:

```sh
rustup run nightly-2026-12-12 <absolute-built-cargo> \
  -Zbuild-analysis --config build.analysis.enabled=true \
  test --test testsuite -- \
  -Z unstable-options --format=json --report-time <selector>
```

The future task supplies the actual absolute path and fixed selector; angle
brackets above are explanatory parameters, not a new CLI. The native
[tests guide](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/doc/contrib/src/tests/running.md) governs focused and
full runs. Existing report readers must continue to parse old and newly emitted native records and distinguish fresh or unmatched-start work without inventing completed timing rows. Their optional tolerant diagnostics are not proof of complete history; the mandatory shared consumer still rejects required coverage/delivery defects.

Existing fixtures that deliberately exercise channel behavior
retain their own semantics. A masqueraded Cargo channel or RUSTC_BOOTSTRAP
does not qualify the released producer/compiler tuple.

Use the existing compiler/libtest/rustdoc JSON event and timing facilities.
Libtest dispatch/start notification is distinct from its reported execution
interval; ignored tests have no invented duration. Preserve expected panics,
mismatched panics, filtering, concurrent tests, nonzero exits, compile_fail,
no_run and merged doctest behavior. A merged doctest has one actual shared
compilation interval plus native case outcomes; never distribute compilation
time among cases. Standalone compile_fail/no_run retains its native
compilation/policy scope. These boundaries remain separate from the outer
Cargo command's eventual disposition. This receiving work does not require a
Rust, libtest or rustdoc fork. QC T005 owns qualification of actual consumer
manifests/features, custom harness declarations and nested native processes
against the published producer.

## Fixed conformance cases

All selectors below are planned additions to the existing native Cargo
testsuite. They are required future implementation outputs, not tests claimed
to exist or pass at the inspected source.

| Case | Exact native condition | Fixed selector |
| --- | --- | --- |
| C01 | Record the exact bootstrap compiler/source/process provenance before the producer exists; keep that boundary distinct from later native unit claims. | build_analysis::observation_bootstrap_provenance |
| C02 | A successful compile and fixed invalid-type compile expose actual dirty entry and raw return/unwind before queue/writer delay, distinct all-result terminal and final native exit. | build_analysis::observation_unit_results |
| C03 | A real build script succeeds or exits101; preserve the actual result and process boundary. | build_analysis::observation_build_script_results |
| C04 | Preserve queue and late compile_with_exec denied-warning/keep-going decisions and allowed-docscrape outcomes separately from raw unit results and final command disposition. | build_analysis::observation_native_policy |
| C05 | Cold build, fresh queue-inline repeat, changed dependency and cached build-script output preserve actual fingerprint/freshness behavior, without an active execution span or queue self-acknowledgment deadlock for fresh bookkeeping. | build_analysis::observation_freshness |
| C06 | A delivered start is readable while a controlled fixture remains blocked; normal and early-error finite cuts flush or report the real delivery error. | build_analysis::observation_incremental_delivery |
| C07 | Terminate after acknowledged start, retain actual signal evidence/unmatched start, then restart under unchanged fingerprint rules. | build_analysis::observation_interruption |
| C08 | Exercise real serialization/write/flush/channel/shutdown failures; complete-history acceptance fails without changing observed native outcomes or fabricating results for unexecuted work. | build_analysis::observation_sink_failure |
| C09 | Concurrent native units and invocations, a deterministic same-workspace/timestamp candidate collision, blocked dependents and keep-going keep distinct identities and correct dispositions. | build_analysis::observation_parallel_and_blocked |
| C10 | Metadata progress and worker panic yield their correct distinct events with exactly one all-results terminal. | build_analysis::observation_metadata_and_panic |
| C11 | Native expected/mismatched panic, ignored/filtered tests, concurrency and successful compile followed by failed test preserve actual intervals and the separate eventual command failure. | test::observation_native_results |
| C12 | Ordinary, standalone compile_fail/no_run and merged doctests retain native outcomes; shared compilation remains one interval, never distributed among cases. | test::observation_doctest_results |
| C13 | A fresh archive consumer repeats C02,C03,C05,C06,C07 with the published source/compiler/interface tuple. | build_analysis::observation_release_consumer |

Reuse the existing build_analysis and timings tests, build-script failure and
interrupted-restart controls, warning_override tests, and exact docscrape
controls no_fail_bad_lib, no_fail_bad_example and fail_bad_build_script.
The existing signal_display and test::no_fail_fast/nonzero_exit_status controls
remain binding. A scenario-fed reply or a successful outer Cargo command does
not replace the native observations required by these cases.


### Fixed native input programs

T001 fixes these ordinary owned fixtures before the source implementation;
the later tests retain their inputs and intended native outcomes.

- C02's successful library is `pub fn value() -> u8 { 42 }`; its invalid-type
  sibling is `pub fn value() -> u8 { "not a byte" }`. The latter must retain
  its actual compiler failure and final Cargo failure.
- C03's successful build script prints
  `cargo:rerun-if-changed=build-input`; its failing sibling exits101.
  C05 changes that real input file and separately repeats an unchanged build.
- C06/C07 use an owned build-script fixture that announces its ordinary
  execution and waits for a test-owned latch file. Read the actual native
  start while the latch remains absent; release the latch for the normal case.
  In the interruption case terminate only this owned invocation after the
  delivered start, retain the actual signal evidence, and rerun under the
  original fingerprint rules. No elapsed threshold is invented.
- C02/C06 additionally delay only result handling and writer acknowledgment
  after actual worker return. Compare the already captured raw end with the
  moved queue/writer clocks. Fresh C05 executes the real queue-inline path,
  without a queue self-acknowledgment. The existing JobState panic guard is
  exercised at its actual owner, with a raw unwind timestamp and exactly one
  Artifact::All result; an integration scenario cannot fabricate that result.
- C04 uses the real denied-warning/keep-going path through compile_with_exec
  after compile_ws and the existing permitted docscrape controls. C11 compiles
  a valid test binary whose test fails, retaining successful compilation and
  the later actual Cargo failure.
- C08 uses the existing logger owner's controlled failing writer/channel and
  shutdown boundaries, plus a real owned file-sink failure. The fixture must
  reach the actual serialization/write/flush/error path; a fabricated parsed
  event or upper-layer scenario reply cannot establish delivery failure.
- C09 supplies an identical workspace/timestamp candidate to the existing
  invocation-identity owner twice and exercises two real concurrent
  invocations. A distinct reserved pathname and intact first log are required;
  a test-only native fixture may fix the candidate without adding a production
  clock override or an identity registry.
- C11 includes a native test marked
  `#[should_panic(expected = "needle")]` that panics with `"needle"`, a
  mismatched-panic sibling, an ignored test whose body would fail, an excluded
  filtered test, and two independently runnable tests. Use their native
  libtest outcomes and intervals.
- C12 includes an ordinary passing doctest, a genuine type-error
  `compile_fail` doctest, and a compiling `no_run` doctest whose body would
  panic if executed, alongside the native merged-doctest case. Preserve the
  selected rustdoc semantics rather than interpreting all snippets as runtime
  tests.

The raw unwind control additionally fixes the planned native unit selector
`compiler::job_queue::job_state::tests::observation_panic_terminal` in the
existing job_state.rs test owner. A real dirty Job's owned work closure
panics; the existing guard must record the actual unwind clock before its one
Artifact::All error. The test catches the expected panic only at its outer
test boundary. Normal and metadata-progress siblings retain their distinct
native behavior. This source-level control complements C10's testsuite
continuation instead of pretending that a scenario-fed reply reaches the guard.

The warning policy, permitted docscrape, metadata/panic, keep-going and signal
fixtures are the exact existing native controls named above. T001 records
their pinned source and actual selector; their acceptance does not change
because the observer now reports them.

## Implementation and release boundary

Use the existing JobState/Job::freshness/JobQueue/Timings/LogMessage/FileLogger/RunId,
filesystem, compile_with_exec and cargo_test owners, with ordinary tests in
tests/testsuite and the existing private native owner for its panic-guard control. Future tasks name
these exact paths and the defining cases above. The implementation records
setup, native build, test and nested-process work from the first actual run
through the shared QC route; normalized durable history belongs to the shared
contract and repository publication route, not a second Cargo recorder.

The native contributor checks remain the actual focused/full Cargo tests,
warning-free source, rustfmt and spelling checks, together with the configured
fork hooks. Do not add imaginary upstream Just recipes. The
[release process](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/doc/contrib/src/process/release.md) describes
upstream Rust release machinery; this task instead publishes the tested
maintained-fork source and Linux producer archive with licenses, exact
compiler/interface provenance and checksums. The future fork-owned release
workflow uses the tested revision and executes C13 before handing it to QC
T005. Its fresh-consumer control explicitly invokes the unpacked archive
binary through the existing ProcessBuilder/test-support path and records that
binary's digest; rebuilding or substituting a different Cargo is not that
control. It must not claim upstream approval or require upstream publishing
credentials.

The assignment is planning in the maintained fork. The existing
[Cargo contribution and LLM policies](https://github.com/dzackgarza/cargo/blob/7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e/CONTRIBUTING.md) govern any
future upstream participation; no upstream issue, comment or PR is part of
this work. Preserve native behavior and the complete required observation
contract. No task completion, producer release or independent acceptance is
asserted by this design.
