# Cargo Native Observation Work Constitution

## Core Principles

### I. Actual native behavior

The assigned fork-local observation work preserves Cargo's native results,
policy decisions, scheduling, cache/fingerprint behavior, diagnostics,
signals, test semantics and exit behavior. Observation failure does not
invent a native computation or outcome. Complete-history acceptance rejects
missing required observations.

### II. Existing owners

Extend the actual JobState, JobQueue, Timings, LogMessage, FileLogger,
RunId/filesystem and native test owners. Do not introduce a second runner,
scheduler, unit registry, semantic event table or timing history.

### III. Complete source-faithful requirements

Keep the user's full intended behavior and the assigned receiving contract.
Fixed native input programs, result distinctions, clock boundaries,
failure/concurrency cases and complete release acceptance precede
implementation. No partial stream or successful wrapper replaces them.

### IV. Shared feedback from the first execution

Consume the released shared command/native-event recorder before preparation
or bootstrap. Use the actual selected compiler/producer tuple for native
qualification. The shared owner handles normalized durable publication;
this feature supplies the native observations.

### V. Actual ownership and release

Separate Cargo implementation from the consuming QC integration.
Publish only the complete tested source/archive tuple after its fresh-binary
conformance. The producer does not wait for its consumer's completion.
This later Rust-profile work does not become a new mathematical-core gate.

## Existing contribution and source policy

[CONTRIBUTING.md](../../CONTRIBUTING.md) and its linked native contributor
guide remain authoritative for Cargo source work and any future upstream
participation. Use the actual native tests, warning checks, format/spelling
checks and configured fork hooks. This constitution governs the assigned
maintained-fork feature; it does not amend upstream Rust policy or create
upstream participation, credentials or approval requirements.

## Native planning and implementation

Use the assigned native planning workflow and preserve accepted source
artifacts. Planning changes documentation only. Future implementation uses
the exact task owners and fixed native acceptance, with no assertion that a
plan constitutes a built or qualified producer. Changes retain the complete
original requirements and actual external task dependencies.

## Governance

The user's authorized scope and existing source requirements govern this
feature. Amend these principles only when the actual requested behavior or
owning source changes; do not add process in response to transient tooling
failures. Classify amendments by semantic versioning: major for changed
principles, minor for new principles and patch for clarifications. Review
feature specifications, tasks and changes against these existing principles
through the assigned native workflow; no additional approval body is created.

**Version:** 1.0.0 | **Ratified:** 2026-12-12 | **Last Amended:** 2026-12-12
