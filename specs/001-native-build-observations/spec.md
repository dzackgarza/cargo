# Feature specification: native Cargo build observations

**Feature Branch:** `cas-native-build-observations`
**Feature:** specs/001-native-build-observations
**Created:** 2026-12-12
**Status:** Draft specification; implementation is not performed.
**Input:** The assigned maintained-fork producer supplies complete actual native observations to the shared feedback owner after the CAS core gate. The accepted [design research](research.md) fixes source semantics, native controls and the separate receiving owners.

## User scenarios and testing

### User story 1 — Observe actual native build outcomes (Priority: P1)

A shared-feedback consumer invokes the selected Cargo producer on a real
project and obtains the actual native unit and build-script events, including
failed, fresh, blocked and interrupted work. It associates those events with
the same invocation, native unit identity, source and compiler tuple.

**Why this priority:** Complete source-faithful outcomes are the defining
producer contract. A successful outer command or cached output cannot
stand in for native execution and its result.

**Independent test:** Run the complete C01–C05/C09–C10 controls fixed in the
design and compare each observation to its actual native program outcome.
These checks have their own inputs and observable results; the implementation
unit still completes all required stories together.

**Acceptance scenarios:**

1. **Given** the fixed compiler/build-script success and failure programs,
   **when** the selected producer runs them, **then** raw unit results, native
   policy decisions and final invocation results remain distinct, including
   permitted docscrape failures and late denied-warning failures.
2. **Given** fresh, changed-input, blocked and concurrent cases, **when** each
   native branch runs, **then** only actual execution has its observed
   entry/return interval; freshness and metadata do not fabricate a terminal
   or process-exec event, and simultaneous invocations remain distinct.

### User story 2 — Receive observations while work is running (Priority: P1)

A consumer receives the required start acknowledgment from the independent
writer before the dirty Job::run work call begins, then can read that start
while the native work is running. Normal and early-error finite cuts flush
all delivered events or expose the actual observation failure.

**Why this priority:** History that appears only after shutdown cannot
establish live delivery or preserve the required interrupted-work evidence.

**Independent test:** Run C06–C08 against the real live-work, sink-failure and
hard-kill controls. C06 holds the independent writer before acceptance/flush
and observes the native dirty-work entry marker: Job::run must not enter
before the successful acknowledgment. Release the writer, require that entry
and a readable start, then release the controlled work and inspect the actual
finite cut. The enqueue-only implementation must fail this control.

**Acceptance scenarios:**

1. **Given** C06's writer-delay and actual work-entry control, **when** the
   writer has not acknowledged the start, **then** dirty Job::run has not
   entered. After acknowledgment it enters, its start is readable during
   execution, and the eventual finite cut contains all delivered observations.
2. **Given** a real delivery failure or hard kill after a delivered start,
   **when** complete-history acceptance runs, **then** it rejects missing
   required delivery and retains the actual failure/unmatched start without
   inventing a native result, completion time or duration.
3. **Given** delayed queue/writer handling or fresh inline bookkeeping,
   **when** those controls run, **then** native raw clocks retain their
   meanings and no inline job waits on a response only it could dispatch.

### User story 3 — Use the released producer without changing native semantics (Priority: P2)

A fresh consumer uses the exact tested archive and its documented
compiler/interface tuple. Tests, expected panics, filtering, doctests,
signals, keep-going, fingerprints, caches, diagnostics and exit behavior
retain their native meanings.

**Why this priority:** The complete producer must be usable by its separate
integration owner; this publication follows full native qualification.

**Independent test:** Complete C11–C13, the existing native regression
controls and all earlier cases on the selected tuple. The fresh release
consumer invokes the unpacked binary explicitly.

**Acceptance scenarios:**

1. **Given** expected/mismatched panics, filtered/ignored tests and the fixed
   standalone/shared doctests, **when** they run, **then** outcomes and
   measured scopes stay native, including compilation success followed by
   test failure and one shared interval for a merged doctest compilation.
2. **Given** the tested source/archive tuple, **when** a fresh consumer runs
   C13, **then** it verifies and uses that exact binary and retains complete
   native conformance. Rebuilding or substituting another binary fails this
   acceptance. Producer publication precedes the separate QC T005 integration.

### Edge cases

The fixed cases include a zero-work fresh invocation; metadata before a final
error; main-thread and concurrent worker paths; a failed dependency with
blocked dependents; keep-going; real build-script success/failure; cache reuse
after interruption; two invocations with the same workspace/timestamp
candidate; writer/channel/shutdown errors; a hard kill after delivered start;
ignored or filtered tests; expected and mismatched panics; compile_fail,
no_run and merged doctests. Queue/writer delay leaves actual raw unit end
unchanged; fresh inline work cannot wait on itself. A successful compile can
precede a failing test. Merged doctests retain one actual shared compilation
interval plus native case outcomes. Each keeps its native meaning.

## Requirements

### Functional requirements

- **FR-001:** Report actual all-outcome native unit and build-script events
  through the existing observation interface. Preserve native
  unit indexes, dependency relations, selected configuration and source tuple.
- **FR-002:** Classify actual native freshness, distinguishing dirty worker
  entry and raw return/unwind from fresh queue-inline bookkeeping. Preserve
  those actual monotonic clocks before message delivery, including observer
  work and acknowledgment overhead within the entry/raw-end interval; do not
  subtract that cost or replace either boundary with a delivery timestamp.
  Distinguish dispatch, queue receipt/policy, process boundaries and writer
  acknowledgment. Do not relabel a pre-execution Run notice as an
  observed operating-system exec event.
- **FR-003:** Preserve raw native results, native policy disposition and the
  final invocation result independently, including worker panic, denied
  warnings, permitted docscrape failures and early error. Cover policy decisions after the native compilation stage.
  The existing build-finished observation retains compilation scope; QC's outer process lifecycle owns
  the later exit/signal after actual binary tests and doctests.
- **FR-004:** Fresh/cached/blocked units and ignored tests acquire no fabricated
  execution interval. An interrupted start has no invented completion, duration
  or result.
- **FR-005:** The existing observation delivery path must report checked
  serialization/channel/write/flush/shutdown outcomes and a finite cut.
  In required-delivery mode, successful independent-writer acceptance/flush
  of the start must precede the existing dirty Job::run call. Enqueue is not
  acknowledgment. C06's controlled writer delay and actual work-entry marker
  must reject entry before acknowledgment. Fresh inline bookkeeping never
  waits on a queue response that it must itself dispatch; the optional-observer
  failure/continuation policy remains separate from native compiler results.
- **FR-006:** A required start-delivery failure fails complete-history
  acceptance. Preserve optional-observer initialization/continuation behavior
  and actual native outcomes; unexecuted work remains unexecuted.
- **FR-007:** When file logging is selected, reserve a fresh run filename
  atomically through the existing invocation identity and file-logging interface.
  Resolve collisions before publication without changing the actual invocation
  timestamp; never reopen another invocation's file or manufacture time for
  uniqueness. Preserve old/new RunId round-trip and report compatibility,
  workspace comparison, native unit indexes and non-reserving read-only
  workspace/session lookup. Other existing-file filesystem clients retain
  their original semantics. C09 fixes a same-workspace/same-timestamp collision,
  verifies both distinct logs retain that timestamp, round-trips old/new IDs
  through the actual report reader, and checks lookup creates no file.
  Fresh/unmatched observations produce no fabricated completed timing rows.
  Disabled and in-memory-only modes gain no file-logging prerequisite.
- **FR-008:** Use QC T002's published recorder from the first preparation and
  bootstrap command, and the separate complete T011 Linux descendant
  adapter before Cargo T001. Preserve its qualified command/process intervals,
  actual parent/child context, native exit/signal outcomes, complete drain and
  rejection of incomplete history. Retain the actual run/revision/toolchain,
  selected actual child input, cwd and ordered argv needed for build comparison.
  Associate compiler/build-script inputs with that actual child: OUT_DIR, HOST,
  TARGET, PROFILE, OPT_LEVEL, DEBUG, NUM_JOBS, CARGO_ENCODED_RUSTFLAGS,
  CARGO_CFG_*, CARGO_FEATURE_* and DEP_*; distinguish an unset value from an
  empty value. A root environment alone does not establish those inputs.
  Keep command intervals, descendant observations and Cargo's native
  entry/return/unwind clocks distinct. Preserve the original launch OSError
  type, errno and filename, native exit/signal result, output and inherited
  descriptors. Complete the owned-tree and output-channel drain before
  accepting the history; a missing required event or failed delivery cannot
  qualify. Bootstrap process evidence is distinct from later native
  unit/per-test evidence. The selected exact compiler and real built producer
  must be used for native qualification.
- **FR-009:** Preserve the existing native Rust/libtest/rustdoc semantics
  and measured timing scopes. Do not create a Rust/libtest/rustdoc fork, a
  second runner, a scheduler, a unit registry or a parallel timing history.
- **FR-010:** Complete the fixed C01–C13 cases and native regressions in
  research.md with exact future test selectors. Admission and publication
  include all declared failure/continuation conditions; no partial stream is
  accepted as complete.
- **FR-011:** A separate Cargo implementer publishes the tested source,
  licenses, immutable Linux archive, exact compiler/interface provenance and
  checksums. C13 invokes that unpacked binary explicitly and rejects silent
  substitution. Separate QC implementation consumes the published result.
- **FR-012:** This work follows CAS T172 and published QC T002/T011; its release does not wait
  for QC T005. It is not a new prerequisite of the selected mathematical core.

### Key entities

- **Invocation:** One actual command with its source/compiler/interface
  tuple, native invocation identity and eventual process disposition.
- **Native unit:** Work identified by the existing native index and
  dependency/configuration metadata; freshness, execution, raw result and
  policy disposition are distinct observations of that work.
- **Observation delivery:** The existing stream's acknowledged start,
  progress/terminal events, real delivery errors and finite cut. An unmatched
  start records incomplete observation rather than an invented completion.
- **Release tuple:** The immutable tested source and archive, licenses,
  compatible interface/compiler provenance and content digests consumed by
  the separately allocated integration worker.

## Success criteria

### Measurable outcomes

- **SC-001:** C01–C10 establish the actual result, identity, clock, freshness,
  failure and incremental delivery contracts through the native producer,
  including C06's acknowledgment-before-work control and C09's exact timestamp,
  old/new report, read-only lookup and incomplete-row compatibility controls.
- **SC-002:** C11–C12 and the specified native regression suites preserve
  original Rust/Cargo behavior and actual timing scope on the selected tuple.
- **SC-003:** C13 succeeds on the exact release archive before handoff, and
  the separate QC T005 worker can consume its native interface and revision.
  Complete-history acceptance rejects every required coverage/delivery defect.
- **SC-004:** No feature task is closed by a plan, scenario-fed response,
  outer wall-time alone, a channel-masqueraded release proof, or a substituted
  Cargo binary.

## Assumptions and dependencies

The initial release is the selected Linux x86_64 producer and dated nightly
tuple fixed in the accepted design; this bounds qualification to an actual
supported environment. QC T002 and the separately qualified complete T011
adapter supply the existing shared observation route before preparation.
The shared observer is qualified before the selected Lean bootstrap; only this
Cargo receiving work is gated by CAS T172. Its implementation and publication
remain exclusively at the QC owner.
The shared feedback owner handles normalization and durable repository
publication; this feature supplies native observations without a second
history. The complete feature follows CAS T172, and its producer release
precedes QC T005. No upstream Rust participation or credentials are required
by this maintained-fork assignment. No new latency or scale target is assumed.

The exact existing source owners, native commands, C01–C13 definitions and
correspondence to the original request remain in [research.md](research.md).
All requirement and case IDs are retained; a specification is not a built,
tested or published producer.
