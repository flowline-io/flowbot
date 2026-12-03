# Agent Note: Pyroscope goroutine profile type renamed in v1.5.0

Status: implemented

## Problem

`github.com/grafana/pyroscope-go` v1.5.0 (bumped on `master` in `7305d4c0`) changes the value of `pyroscope.ProfileGoroutines` from `"goroutines"` to `"goroutine"`. `pkg/profiling` passes config strings through verbatim (`parseProfileTypes` casts each name to `pyroscope.ProfileType`), so the nightly race run fails `TestParseProfileTypes/all_profile_types` and `TestProfileTypeNames/two_profile_types`, and any operator config still listing `goroutines` — as `docs/reference/config.yaml` used to document — silently gets no goroutine profile, because Pyroscope only enables profiles whose type matches its constants.

## Decision

The goroutine profile type is spelled `goroutine` everywhere in the repo: the `profiling.profile_types` example in `docs/reference/config.yaml` and the `pkg/profiling` tests. No alias is kept for the old `goroutines` spelling; operators on 0.x move with the release, per [foundation over compatibility shims](../process/2026-08-13-pre-release-foundation-over-shims.md).

## Alternatives considered

- **Accept both `goroutine` and `goroutines` in `parseProfileTypes`.** Rejected: a dual-spelling shim for a config value with no consumer that cannot move in the same change, which the pre-release stance forbids.
- **Derive test expectations from `pyroscope.ProfileGoroutines` instead of literals.** Rejected: `profiling.profile_types` strings are an operator-facing contract, so the tests pin the documented spelling; an upstream rename must surface as a red test plus a one-change migration of code, tests, and docs, not pass silently.
- **Pin `pyroscope-go` at v1.4.3.** Rejected: blocks upstream fixes to keep a spelling the upstream project itself dropped.

## Consequences

A config that still lists `goroutines` no longer enables the goroutine profile after this change; the operator fix is renaming the entry to `goroutine`. The next upstream profile-type rename will fail `pkg/profiling` tests again, which is the intended tripwire for migrating the documented spelling in the same change.

## Verification

`go test ./pkg/profiling/ -count=10` passes on `pyroscope-go` v1.5.0 (verified on Windows, which has no C toolchain for `-race`; the `-race -count=10` variant is the nightly CI job that surfaced the failure). A repo-wide search for `goroutines` in `pkg/profiling` and the profile-types example in `docs/reference/config.yaml` shows only the singular spelling remains.
