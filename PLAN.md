# NIGHTINDEX V1 Status

## Current Status

V1 is complete for the recovery, compare, merge, and report workflows targeted by this branch.

Shipped:
- `nightindex` and `ndex` binaries.
- SQLite scanning with optional hashing, persistent fingerprint profiles, and signature cache reuse.
- Missing/changed file planning, execution, sync, resume, retry export, prune, and vacuum flows.
- Structured NDJSON copy logs and digestible console progress.
- `copy`, `rsync`, and `rclone` compatibility frontends for common transfer flags.
- Dossier matching for renamed or renumbered folder trees using hashes, normalized names, folder context,
  binary/text/archive signals, semantic hints, and archive shape evidence.
- Archive-aware compare commands: `extcheck`, `archive-member-diff`, `archive-member-plan`,
  `archive-member-merge-plan`, and `archive-recursive-compare`.
- Bounded binary similarity reports through `binary-diff-summary`.
- Merge planning and materialization with `prefer-newer`, `prefer-larger`, `keep-both`, and `manual` policies.
- Report persistence and `report-history` query/filter/sort UX.
- Release and benchmark helper scripts.

Current validation baseline:
- `cargo test -q` passes 102 tests for both binaries.
- `bash scripts/release_check.sh` passes in default mode.

## Design Goals

- Prefer content and multi-file evidence over paths because naming and numbering schemes can drift.
- Preserve provenance under import roots until merge confidence is high.
- Treat caches, build outputs, temp folders, extracted trash, and editor artifacts as weak identity signals.
- Treat PoCs, patches, scripts, binaries, manifests, firmware metadata, and rare source files as strong identity signals.
- Keep copy operations observable with readable progress plus structured logs.
- Make expensive reports bounded by default while preserving full totals and scores.

## Remaining Hardening

1. Clean strict clippy lint debt so `NIGHTINDEX_STRICT_CLIPPY=1 bash scripts/release_check.sh` can become the default gate.
2. Add more real-world benchmark fixtures for huge archive-member manifests and mixed backup trees.
3. Expand compatibility handling for uncommon `rsync`/`rclone` flags only when they map cleanly to Nightindex semantics.
4. Add release packaging notes once version tags and artifacts are being produced regularly.

## Roadmap: High-throughput transfer for many small files

Add opt-in transfer backends for healthy sources without changing the default
recovery engine or the behavior of the existing `ndex rsync` frontend.

1. **Plan and benchmark first.** Add a read-only backend planner that reports the
   selected backend, inputs, destination assumptions, and why other backends
   were ruled out. Benchmark first copy, unchanged repeat, and 1%-changed repeat
   on disposable trees. Measure scan and transfer time separately, along with
   bytes on the wire, and verify contents and the same required metadata.
2. **ZFS dataset replication.** Add a separate `replicate` path for whole datasets
   sent to a dedicated ZFS target. Use an incremental stream only after verifying
   a common base snapshot, and retain native resume support. Refuse a diverged
   target unless an explicit, separately approved operation handles it.
3. **Tar fast path.** Stream whole files from a healthy source into a new or
   verified empty destination, using a source snapshot when available. Keep tar
   out of damaged-source and merge workflows that require per-file retry or
   conflict handling. Check metadata parity and partial-transfer behavior.
4. **Rsync baseline and selective copies.** Measure stock rsync with and without
   `--whole-file` for changed small files. Investigate a batched small-file
   backend or a narrow rsync change only if profiling identifies a bottleneck
   that the existing tools cannot address. Reuse NIGHTINDEX's manifests, plans,
   and reporting where their guarantees apply.

An interrupted transfer must not be reported as complete. No backend may
silently fall back to overwrite, rollback, or deletion.

## Useful Commands

```bash
cargo test -q
bash scripts/release_check.sh
scripts/bench_archive_compare.sh <left.sqlite> <right.sqlite> <left_label> <right_label> [runs]
```
