# Implementation plan: native Cargo observations

**Feature:** [specification](spec.md). **Design:** [research](research.md).
**Date:** 2026-12-12.

## Outcome and existing owners

Implement the complete native producer in the existing Cargo source owners, qualify it on actual
native work and publish a tested immutable artifact. The five tasks in tasks.md are the sole
completion authority. Their first four form one coupled implementation unit; the release task consumes
that complete unit. No new orchestration layer or semantic event registry is required.

Use src/compiler/job_queue/job_state.rs and job.rs for freshness-qualified native entry/raw return or
unwind, job_queue/mod.rs for queue-inline/worker selection and policy, src/ops/cargo_compile/mod.rs
for late compilation policy and the same logger's lifetime, and src/ops/cargo_test.rs for actual
post-compilation tests/doctests. Use timings/mod.rs and src/util/log_message.rs for the native
identity/event vocabulary, and src/util/logger.rs with src/util/flock.rs for checked delivery and
fresh invocation reservation. Preserve custom_build.rs's execution/cache boundary and the existing
src/ops/cargo_report readers and run lookup. Writer-envelope timestamps are receipt observations, not
native entry/end evidence. BuildFinished is not the final command outcome; that remains the existing
outer QC lifecycle. Ordinary tests remain under tests/testsuite and existing test support.

## Technical context

The inspected baseline is Cargo7eba9fe95aa9abbde5f1b15cdb27cc7e7e8d6e4e. The planned initial build
uses the dated nightly and Linux target from research.md. Cargo's actual compiler requirement,
dependency lockfile, native feature gate and supported build procedure remain authoritative. No build
or installation is performed by this planning change.

QC T002 supplies the complete shared command/native-event recorder before any preparation or
bootstrap. Separately completed QC T011 publishes the qualified Linux descendant-process adapter and
its exact supported tuple. Consume that complete published interface: measured command/process
intervals, actual parent/child relationships and native exit/signal outcomes, with the
run/revision/toolchain/environment, selected input, cwd and ordered argv needed for build comparison.
Use the declared actual child input fingerprints, not assumed root-environment equality. Preserve the
published observation-clock meanings, original native launch errors and native output/descriptors.
Retain incomplete-history rejection and the complete finite tree/channel drain before accepting
complete history. A surviving descendant can finish after the native caller returns; consume the
shared reader's eventual finite cut without adding a join, changing the native wait/status/killpg
behavior or extending its return budget. Cargo's own finite FileLogger cut remains a distinct native
obligation. QC is the sole adapter implementation and qualification owner; Cargo adds no probe,
process observer, record schema or second history. The accepted [design](research.md) fixes that
producer boundary. The complete shared producer may precede the core for the Lean receiver; Cargo T001
still requires CAS T172 and completed QC T002/T011 and the post-core T012 prepared-libtest
release, which has no dependency on Cargo or QC005. Bootstrap makes no native Cargo unit/per-test
claim before the Cargo producer exists. Every observed output uses the existing shared
normalization/reader/publication route and canonical `records/timing/` scope.

## Constitution check

The [constitution](../../.specify/memory/constitution.md) requires actual native results, existing
source owners, complete fixed acceptance, shared recording from first execution and a producer release
before its separate consumer. This plan satisfies those requirements without an exception. The
existing LogMessage/RunId source and the accepted research's event and C01–C13 contracts remain
authoritative; no duplicate data model or interface schema is introduced. The exact focused commands
in tasks.md use Cargo's prepared native testsuite or library harness through that released shared
entry. Performance has no new numeric target: preserve native behavior and measure the actual observer
cost through the required shared history.

## Dependency order and implementers

| Complete unit | Own tasks | Required producer | Receiving owner |
| --- | --- | --- | --- |
| Actual native producer and full native qualification | T001–T004 | CAS T172; published QC000 T002/T011 and complete post-core T012 | Cargo T005 |
| Tested source/archive publication and fresh-binary conformance | T005 | Complete T001–T004 | Separate ai-review-ci000 T005 |

A Cargo implementer owns these source and native checks. A separate QC implementer integrates the
released profile. CargoT005 never waits for completed QC005; the consuming profile pins its actual
producer revision. The [dependency graph](native-observations.dot) records this same order.

## Predetermined native checks

The C01–C13 table in research.md fixes the actual cases and selectors. Each task binds its boundary to
those cases; the future implementer does not choose a weaker result after seeing the implementation.
Preserve the native build_analysis/timings, build-script failure/restart, warning policy, docscrape,
signal and test exit controls named there. Extend existing tests and real owned fixtures, without
changing their intended native outcomes. T001 qualifies actual Make; T004 executes all five unchanged
jobserver inheritance/token/concurrency/warning cases with Make present at the private post-core tier.
Missing-Make returns and an unqualified suite green prove none.

At the implementation unit, first fix the input programs and their actual native outcomes, then
implement the complete producer before executing its new event assertions. The bootstrap has its own
actual command/process recording before this producer exists. This ordering avoids a circular
requirement to use an unbuilt producer while retaining day-one evidence.

T001 uses ordinary-default Cargo features (http-transport-curl) for private producer and harness
preparation. Ordinary `just test-ci` consumes the complete source-qualified central QC T012 native
matrix, preserving every workspace/package feature row and shared quality check. No consumer flag,
path/repository-label eligibility or local mode selects reduced checks; unqualified drift fails.
Prepared libtest argv is unchanged. Emitted compiler-artifact paths independently bind the driver,
producer, testsuite and library harness. Native cargo_bin! fixes a compile-time producer
path; an outer Cargo/rustup choice does not redirect it. Required nightly eligibility and sandbox
roots are also compiled into the harness. Genuine new conformance uses explicit Project::process
paths, clears the private channel mask and RUSTC_BOOTSTRAP after native environment setup, and checks
actual compiled channel/flag behavior. Existing intentional channel regressions remain unchanged. Use
the normal central Rust delegation and fixed private recipe bodies specified in tasks.md. The baseline
generic _cargo-test alone enforces neither the mandatory selector set nor archive inputs. The complete
unit's explicit private gate checks every named result, plus the full native suite and test-ci quality
obligations. The actual [QC T012 task](https://github.com/dzackgarza/ai-review-ci/blob/b00993c863eca6a172d5da88dd3e5d0729c12d4c/specs/000-feedback-loop/tasks.md) supplies a mode that runs one literal case in the prepared current harness,
with native result validation, shared recording and the unchanged focused bound. It performs no
harness/producer build or installation. A case's intrinsic small fixture compilation is measured
native behavior; build/install heavy cases and full qualification stay private. Reuse the same shared
validator at private gates without importing the public deadline or adding a dispatcher.

T001 installs the actual case/fixture attachment before C01 or any affected case first runs:
the existing test macro establishes case context before paths::init_root; test-support observes
ProjectBuilder/setup, test_env's real cold/reused initialization, Execs execution versus assertions,
and existing helper-thread propagation. Preserve native TLS, captures, errors, mtimes and outcomes.
QC T012 registers live native JSON with T002's same reader before public or private execution,
without changing either native policy. Dispatch and completed helper observations are readable
during a latched case; only its terminal result supplies the native exec_time, kept separate from
suite/receipt/process intervals. Pure report checking launches and records nothing. T004/T005
retain those observations throughout full native/fresh-archive qualification; no QC005 gate,
new collector or runner is introduced. Exact source owners and controls are fixed in tasks.md.

The complete T001–T004 unit lands only after every C01–C12 case, named native regression and full
applicable Cargo suite passes at its private task/milestone boundary. No intermediate checkbox or
working-step commit closes part of that unit. Keep warning-free source, rustfmt/spelling and
configured shared/fork checks. The separate T005 boundary requires the complete C13 archive check.
This planning contribution uses its actual configured native hook; it runs no future product
acceptance and changes no completed implementation status.

## Delivery and compatibility details

Every start and terminal identifies its real native invocation/unit. A freshness-qualified dirty
entry/raw return or unwind, fresh inline bookkeeping and a queued Run notice are distinct. Raw end
precedes queue handling and writer acknowledgment. The same logger covers late compilation policy;
tests/doctests and the final process result occur afterward. Record observer overhead as observed; do
not infer process execution from receipt or dispatch. Metadata is progress, not an all-result
terminal. Raw outcome, native policy disposition and final invocation result retain their own
meanings.

The existing independent FileLogger writer acknowledges accepted/flushed starts; a fresh inline job
never waits on its own queue to acknowledge. The path reports real delivery errors at a finite cut.
Its failure cannot invent a compiler result or execute a blocked unit. Complete-history acceptance
rejects failed required delivery. Optional-observer modes preserve their existing behavior. An
unmatched start after hard kill remains unmatched.

When file logging is active, the existing invocation owner atomically reserves a new filename and
resolves collisions before publication. Preserve native unit indexes, actual timestamps, old-run-ID
parsing and workspace comparison. Session/report lookup stays nonmutating, and other filesystem users
retain their open-existing semantics. Use the existing writer thread and error owners; do not add a
work-release protocol or scheduler.

## Publication

The fork-owned release packages T004's exact qualified source/binary, licenses, compiler/interface
provenance, selected default/curl feature policy and digests. Record the conformance-harness source
and matching feature policy separately; prepare it in the actual
fresh consumer target/tmp root rather than moving a harness with an embedded producer sandbox. C13
passes the verified archive path through existing Project::process/Execs and the same parameterized
C02/C03/C05/C06/C07 bodies; default cargo_bin!/.cargo() cannot stand in for it. The private gate
requires archive inputs/digests and actual native results. The narrow prepared identity case rejects
substitution without repeating C13. The complete tested immutable source/archive tuple is the input to
QC005.

The complete source behavior and all original requirements remain binding. No task completion, native
conformance or publication is claimed today.
