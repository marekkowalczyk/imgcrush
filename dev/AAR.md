# After Action Review

Continuous improvement log. Each session ends with a brief review: what went well, what didn't, what to change. This is the POOGI (Process Of Ongoing Improvement) record for this project.

## 2026-12-02 — Dual skip gate + v1.6.0

**What went well:**
- User caught that 9.6% on a 3.2 MiB PNG (~314 KiB) is not "minimal"; agreed without pushing back and designed a dual gate (percent OR absolute)
- Dry-ran the user's file before release: `3.2 MB → 2.9 MB (9.6%)`, Saved `314.5 KB` — kept under new defaults
- Followed CLAUDE.md release rule after the morning's tag-push miss: `gh workflow run Release --ref v1.6.0` → Actions success, assets published

**What didn't go well:**
- Percent-only `--threshold` was copied from jpegoptim without checking absolute magnitude for multi‑MiB files — the skip rule discarded real savings until the user challenged it
- Offered "64 KiB or 100 KiB — your call" instead of picking a default when the user had already asked for a product recommendation

**What we'll do differently:**
- When adopting another tool's skip/threshold model, ask whether absolute bytes matter for this product's typical file sizes before shipping percent-only
- If recommending a dual default, state the chosen numbers in the answer rather than leaving an open OR for the user to resolve

---

## 2026-12-02 — HEIC support + v1.5.0

**What went well:**
- Measured HEIC→JPEG / HEIC→HEIC / HEIC→PNG on real phone scans before choosing the default — JPEG won on size and latency
- Default HEIC→JPEG through the existing crush path (one encode) kept Unix in-place semantics (`.jpg` + `.HEIC.bak`, remove original)
- Probe proved tag pushes from this environment never enqueue repo workflows; `workflow_dispatch` does — fallback added to Release

**What didn't go well:**
- Assumed `git push origin v1.5.0` would fire goreleaser as in Sep; burned time on tag delete/repush before measuring with a probe workflow
- Offered a Go Report Card refresh; the service has been sunset — badge was dead weight until removed after the fact
- CLI still advertised Go 1.21 in README while `go.mod` required 1.24 — caught only in pre-release audit

**What we'll do differently:**
- After every release tag push from this environment: `gh workflow run Release --ref vX.Y.Z` (promoted to CLAUDE.md)
- Before promising a third-party “refresh,” hit the URL once and confirm the service still exists
- Pre-release checklist includes README install/Go version vs `go.mod`

---

## 2026-09-01 — Cascade skip cache + v1.4.0 (#1)

**What went well:**
- Debug-mode timings on Desktop proved the real cost: `ReadFile` ~3.7s/file (iCloud materialize), not SHA-256 or encode — fix targeted the right layer
- Cascade design (L0 inode / xattr / L2 content) matched rename + copy + re-run without giving up crush-on-unknown
- v1.4.0 tagged, goreleaser succeeded, local `go install` verified

**What didn't go well:**
- First framed copy-as-miss as acceptable; user correctly pushed that “same bytes elsewhere” is real duplicate recognition for this tool
- Proposed skipping dataless iCloud files by default; user had to correct: **the purpose is crushing files**, not avoiding cloud materialization
- Over-indexed on “never download” cleverness before restating product intent

**What we'll do differently:**
- Before any skip/defer policy for cloud/remote files, restate product intent: unknowns get crushed (download OK); settlement markers only avoid *unnecessary* reads
- When designing cache identity, separate “fast re-run” (Stat/inode) from “same bytes” (content) explicitly — both are in scope unless the user narrows
- Keep `cacheAlgoVersion` independent of CLI semver (unchanged; reinforced this session with 1.4.0 CLI vs 1.5.0 epoch)

---

## 2026-08-31 — Omakase PNG, flags/cache, live progress (v1.3.1)

**What went well:**
- PNG omakase closed the measured logo/UI gap (few-color test image ~80% with palette vs ~23% truecolor-only)
- Flag-after-file parsing and content-hash skip cache matched real Desktop workflow pain
- Debug-mode logs proved the "slow 1/37" root cause: CLI `version` in the cache fingerprint invalidated entries on every bump; fixed with stable `cacheAlgoVersion`
- README product elevator statement landed as a short North Star (target / need / solution / benefit / differentiation) without jargon

**What didn't go well:**
- First answer framed the ask as wall-clock performance; user had to correct: optimize best compression in reasonable time, not speed for its own sake
- N/total newline progress fought streaming skip lines and felt slower than the work itself; over-corrected by removing progress entirely before restoring a TTY-only `\r` line
- Left sync debug-file instrumentation in the binary during investigation, which itself serialized workers
- Drafted interspersed-flag UX that leaned on a second `--`; user pushback ("no other tool works like that") correctly forced flags-after-files without requiring it for normal invocations

**What we'll do differently:**
- Clarify the optimization objective (bytes vs latency vs both) before proposing changes — ask once if ambiguous
- Keep cache fingerprints on an algorithm epoch, never the semver string users see in `-v` (promoted to CLAUDE.md)
- Prefer a single `\r` status line (or live result lines) over a scrolling N/total litany
- Strip debug instrumentation before asking users to judge performance
- Match common Unix CLI conventions (flags anywhere before `--`) unless there is a strong reason not to

## 2026-05-26 — Project setup and MVP implementation

**What went well:**
- Thorough research phase before coding — format detection, JPEG/PNG tradeoffs, and ImageOptim internals were well understood before writing a line of code
- MVP came together cleanly in one pass — all 15 tests passed on first run
- Benchmark script immediately revealed the lossy-vs-lossless insight, which reframed the whole project narrative
- Safe-by-default design (skip threshold, backup, dry-run) was validated by real-world testing

**What didn't go well:**
- Suggested `cp` to `/usr/local/bin/` instead of `go install` — wrong idiom for a Go project
- Initially framed imgcrush JPEG results as "better than ImageOptim" without understanding the lossy-vs-lossless distinction — benchmark corrected this
- Research agents got blocked on web permissions, requiring manual WebFetch calls
- Some Wikimedia image downloads failed due to rate limiting; had to generate test images programmatically

**What we'll do differently:**
- Always use `go install` for Go projects — never suggest manual binary copying
- When comparing compression tools, always specify whether the operation is lossy or lossless — the distinction is fundamental
- Generate reproducible test images programmatically rather than relying on external downloads

## 2026-05-27 — Metadata preservation research and design

**What went well:**
- Thorough library survey covered 7 pure-Go libraries with a clear capability matrix — the landscape is now fully mapped
- User challenge on the DROP field list caught a real error: most "unsafe" EXIF tags are TIFF-specific, not present in JPEG EXIF, or unchanged by JPEG-to-JPEG re-encoding. The corrected list is much smaller and more honest.
- The Six Hats analysis produced a clear, actionable conclusion: ship phase 1 (opaque blob copy), defer the library decision
- Research was properly documented in-place (RESEARCH.md, SPEC.md) rather than left in conversation context

**What didn't go well:**
- Initially generated a 16-tag DROP list by uncritically accepting ExifTool's "Unsafe" classification, which is about TIFF files, not JPEG EXIF. Had to be corrected by the user.
- Attempted a "Pro-Con-Cloud" analysis without knowing Alan Barnard's actual method — hallucinated a generic pro/con/uncertainty framework instead of admitting ignorance upfront
- The metadata field research agent took a long time (~7 minutes) due to extensive web searching

**What we'll do differently:**
- When classifying EXIF tags, always check whether the tag is actually present in real-world JPEG files, not just whether the spec defines it
- When asked to apply a named framework or method, verify you know it correctly before attempting — admit uncertainty rather than improvise
- Consider the TIFF vs JPEG EXIF distinction whenever referencing ExifTool documentation — ExifTool's classifications are TIFF-centric

## 2026-06-02 — Public release preparation and v1.0.1

**What went well:**
- README rewrite landed a much more honest, compelling pitch — led with what the tool *is* rather than what it replaces
- Release infrastructure (goreleaser + GitHub Actions) worked on first try — v1.0.0 binaries built for all 5 targets without issues
- Go Report Card issues were identified and fixed quickly — gofmt whitespace and cyclomatic complexity both resolved in one pass
- `urltomd` solved the JS-rendered page problem cleanly after curl/WebFetch couldn't

**What didn't go well:**
- Spent several attempts trying to scrape Go Report Card via curl and WebFetch before user suggested `urltomd` — should have checked for locally installed tools first
- The gofmt -s issue was trivial (whitespace alignment) and should have been caught before the initial release

**What we'll do differently:**
- Run `gofmt -s` and `gocyclo -over 15` before tagging a release — add to the pre-release checklist
- When scraping JS-rendered pages, check for local tools like `urltomd` before attempting raw HTTP approaches

## 2026-07-21 — Concurrency, backup fix, outdir collision guard (v1.1.0)

**What went well:**
- Low-hanging-fruit review of `main.go` surfaced three real, independent improvements: backup now writes from the already-in-memory buffer instead of re-reading the source file, batch processing runs on a worker pool (`NumCPU` workers) instead of serially, and `--outdir` runs with duplicate input basenames are now rejected instead of silently letting one file clobber another
- A candidate fourth finding (divide-by-zero on empty files) was checked against actual behavior before implementing — confirmed unreachable (empty files already fail format detection earlier), so it was correctly dropped instead of adding unneeded code
- `go test -race ./...` passed clean on the first run after adding the worker pool, including a new `TestOutdirCollision` test
- User caught that the version constant hadn't been bumped — a reminder to treat the version bump as part of the same change, not an afterthought

**What didn't go well:**
- Didn't proactively bump the version or flag the release-readiness gaps (uncommitted changes, missing AAR entry) until asked — should treat "implement all" on a real fix as implicitly including version/commit hygiene for a project with an explicit session protocol

**What we'll do differently:**
- When CLAUDE.md defines a session protocol (start/close) or version-bump convention, apply it proactively after a substantive code change rather than waiting to be asked
- Before claiming a bug exists, reproduce it (as done here for the divide-by-zero case) rather than assuming from code inspection alone
