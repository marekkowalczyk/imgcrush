# Next Session

## Completed last session

- [x] ~~Dual skip gate: `--min-bytes` (default 64 KiB) + `--threshold`~~
- [x] ~~v1.6.0 tagged + released via `workflow_dispatch` (Actions success)~~

## Immediate

- **[#2](https://github.com/marekkowalczyk/imgcrush/issues/2)** — add build/release datestring next to semver in `-v` (example `2026-09-01T13:48`), likely via ldflags/goreleaser; do not fold into skip-cache fingerprints.

## Follow-ups opened by this session

- None.

## Carried over

- **Homebrew tap — deferred.** Create `marekkowalczyk/homebrew-imgcrush` with a formula pinned to the current release; optionally wire goreleaser `brews`.
- **Publication** — post to r/golang and the Go forum (see `dev/publication.taskpaper`).
- **Metadata preservation (phase 1)** — opaque JPEG/PNG segment splice + `--keep-metadata` (`dev/RESEARCH.md` §5).
- **SPEC Priority 1 PNG** — klauspost/compress deflate or per-row filter optimization (nothing blocking).

## Current state

- CLI shows `1.6.0`; skip-cache algorithm epoch is `1.7.0` (`--min-bytes` in fingerprint).
- `go test ./...` passes (measured at close).
- Latest GitHub release: https://github.com/marekkowalczyk/imgcrush/releases/tag/v1.6.0

## Process notes

- Do not put CLI release version into the skip-cache fingerprint; bump `cacheAlgoVersion` only when crush/cache-key semantics change (also in CLAUDE.md).
- When the user says "performance," confirm bytes vs latency before proposing work.
- Prefer Unix-normal flag parsing (flags before/after files; `--` only when needed) over inventing invocation quirks.
- Unknown files always get crushed (iCloud download OK); settlement markers only skip *unnecessary* content reads for already-settled files (also in CLAUDE.md).
- After tagging a release from this environment: `gh workflow run Release --ref vX.Y.Z` (also in CLAUDE.md). Validated working this session.
- When modeling skip/threshold after another CLI, check absolute magnitudes for typical file sizes — percent-alone undervalues large files.
