# Changelog

[1.0.11]

- Base image cloudron/base 6.0.3.
- Upstream Qdrant v1.20.3 to v1.21.0 (includes v1.20.4, a distributed-mode fix).
- Large segments are now built with PiPNN instead of HNSW insertion (`indexing_algorithm: auto`), which is several
  times faster. Nothing is rebuilt on update; existing collections move over as their segments are rebuilt. Set
  `indexing_algorithm: hnsw` to keep the old method (PR #11820).
- Collections created on 1.21 can be rolled back only to 1.20.2 or later (PR #11554).
- Requests are validated more strictly: payloads over 100 and prefetches over 64 levels of nesting are refused, as are
  NaN or infinite vector values; a request may create at most 1000 shards or named vectors (PR #12024, PR #12121,
  PR #12032, PR #12046, PR #12047).
- Greek stemming was corrected: if you use the snowball stemmer with `language: greek`, recreate those full-text
  indexes and re-ingest server-side BM25 vectors (PR #11396).
- Security: an out-of-bounds read in MMR queries (PR #11937) and out-of-memory crashes from malicious snapshots are
  fixed (PR #12009, PR #12010, PR #12013); damaged snapshot data is rejected instead of crashing (PR #12022,
  PR #12026, PR #12027); full snapshot paths outside the storage directory are refused (PR #12018); the web UI renders
  notification messages as plain text (qdrant-web-ui PR #497); vulnerable dependencies were updated.
- New, off by default: rejecting JWTs without an `access` claim (`service.jwt_require_access_claim`) and a separate JWT
  signing secret (`service.jwt_secret`) (PR #12069, PR #12070).

[1.0.10]

- Base image cloudron/base 6.0.2 (Ubuntu security updates).
- Upstream Qdrant v1.20.2 to v1.20.3. Patch release; the notes list no data format changes, migrations or
  removals. Sparse vector search is 1.7x to 4.9x faster (PR #11678, PR #11736), filters are faster
  (PR #11737, PR #11739, PR #11481), and upserts over points in optimized segments no longer read the old
  point from disk (PR #11675).
- Security: a stack overflow crash on deeply nested REST prefetches and filters is fixed (PR #11690);
  unauthenticated gRPC health checks have a message size limit (PR #11681); a snapshot restore validates
  sparse indexes and rejects product quantization data with a wrong centroid count, so a crafted snapshot
  cannot write out of bounds (PR #11818, PR #11689); the StorageRead gRPC API needs `extras` access
  (PR #11649, PR #11740); payloads nested deeper than 100 levels are rejected (PR #11706, PR #11710); a
  use-after-free after a failed memory map resize is fixed (PR #11650); point payloads and vectors are no
  longer written to logs (PR #11814).
- Fixes: filters that combine `should` and `min_should` returned points that did not match `min_should`
  (PR #11606); ordered queries dropped rows of points with several values in the `order_by` field
  (PR #11742); a shard restored from a snapshot now runs optimizers without waiting for a write
  (PR #11755); collection snapshots taken while a shard key is created can be restored (PR #11705); high
  memory use of filtered search on cold on-disk payload indexes, a regression in v1.20.1, is fixed
  (PR #11560). Several cluster and resharding fixes apply only to distributed mode; this package runs a
  single node.
- Not used by this package: TLS certificate checks for snapshot URLs (PR #11713) and the internal gRPC
  snapshot recovery switch (PR #11703), because snapshot recovery from a URL stays disabled here.

[1.0.9]

- Note: Cloudron 10.2.0 refuses requests over 100 MiB for this app, so a larger snapshot cannot be uploaded
  through the web address.
- Upstream Qdrant v1.20.1 to v1.20.2. Patch release; the notes list no data format changes, migrations or
  removals. Batch searches that apply the same filter to the same vector are much faster (PR #11533).
- Changed default: HNSW graphs are built with the classic algorithm again, so `ef_construct` tunes graph
  quality on large segments (PR #11553). Only version 1.0.8 shipped the other builder (PiPNN) as upstream's
  default; graphs it built keep working, as the format is the same.
- Fixes: a collection config without `ef_construct` now loads, which keeps a later downgrade from 1.21
  working (PR #11555); a new peer can join a cluster right after a leader election (PR #11408; this package
  runs a single node).

[1.0.8]

- Upstream Qdrant v1.20.0 to v1.20.1. Patch release, no data format changes, migrations or removals in the
  notes. Faster HNSW builds for large segments (upstream milestone 56), and a fix for HNSW index builds being up
  to 3x slower on hosts with many cores, a regression in v1.20.0 (PR #11343). Filters with several
  conditions are much faster on cold on-disk payload indexes, HNSW search on cold on-disk storage does half
  the reads (PR #10743), and Turbo8 and Turbo16 quantization is about 2x faster (PR #11429).
- Fixes: slow collection reads and shard snapshots no longer block cluster state updates (PR #11461,
  PR #11018); a copy-on-write flush cycle could flush moved points in the wrong order (PR #11400); updating a
  collection with an unchanged optimizer config now triggers optimizers (PR #11453);
  `optimizers_overwrite.max_optimization_threads` is no longer ignored when the collection config sets it to
  0 (PR #10014); group-by no longer returns empty results when many points have unsupported group values
  (PR #11370); recommend with the best score strategy uses the right score threshold for Euclid distance
  (PR #11350); panics fixed in the Greek stemmer (PR #11395) and on an empty multi-dense vector in internal
  query requests (PR #9955); very long tokens no longer stall full-text indexing with stemming (PR #11401).
- Changed behaviour: `geo_distance` now uses the nearest point when a field holds several geo points
  (PR #11329).
- Security: snapshot telemetry of collections a collection-scoped JWT has no access to is now hidden
  (PR #11477). This package enables JWT and role-based access control, so scoped tokens are affected.

[1.0.7]

- Upstream Qdrant v1.19.2 to v1.20.0. New BM25 scoring on the full-text index, TurboQuant `turbo8` and
  `turbo16` vector datatypes, per-element `nested` payload indexes, a `code` tokenizer, a substring filter,
  and configurable audit log output (`audit.output`, default `file`). Log timestamps now follow `TZ`
  (UTC by default).
- Security fixes in the notes: vector names that escape the segment directory are rejected (PR #11275,
  PR #11290); rustls-webpki and webpki-root-certs updated for RUSTSEC-2026-0382 and RUSTSEC-2026-0383
  (PR #11278); internal auth is now enforced by default when an API key is configured
  (PR #10854), which applies to distributed mode only and this package runs a single node.

[1.0.6]

- Base image cloudron/base 6.0.0 to 6.0.1: Ubuntu security updates, including the removal of the
  compromised eMudhra emSign ECC Root CA - G3 from the trusted certificates.

[1.0.5]

- Base image cloudron/base 5.0.0 to 6.0.0 (Ubuntu 26.04, glibc 2.43). Qdrant is a single binary, so
  the move needs no runtime change beyond the snapshot task below.
- Upstream Qdrant v1.19.1 to v1.19.2. Patch release.
- Fix: the opt-in snapshot task now honours `QDRANT_SNAPSHOT_RETAIN`. It always kept 2 before,
  because the retain count was read from an environment variable that was never exported. The
  snapshot list is now parsed with jq, since base 6 ships no Node.

[1.0.4]

- Upstream Qdrant v1.19.0 to 1.19.1. Patch update with performance improvements and bug fixes. No data format changes, migrations, or schema updates required.
- New optional config settings (all commented out by default): wal_retain_closed and three HTTP timeout options (http_keep_alive_timeout_sec, http_client_request_timeout_sec, http_client_disconnect_timeout_sec).

[1.0.3]

- Upstream Qdrant v1.18.3 to v1.19.0. Includes a security fix for path traversal in S3-based
  snapshots (PR #10085), which is not reachable in this package because no S3 snapshot backend is
  configured.
- Four upstream deprecations, two of which this package's config template still sets and which
  continue to work: storage.on_disk_payload (superseded by payload.memory) and the per-collection
  strict_mode.max_resident_memory_percent (superseded by a cluster-wide quota API). Recorded rather
  than changed, so the version bump carries one variable and not three.
- Gate 3 ran the full leg on a throwaway installed from the published feed: update over live data
  then backup and restore from a named backup, with point count, search ordering and a canonical
  payload checksum identical at every stage. Qdrant is Restore-only, so the restore half is
  mandatory rather than discretionary.

[1.0.2]

- Bump upstream to Qdrant v1.18.3 (patch; two upstream commits, no auth or storage-format
  changes). Add the `<upstream>` tag to DESCRIPTION.md so update notifications name the
  upstream version, not just the package version.

[1.0.1]

- Set minBoxVersion to 9.1.0. The community versions-url install channel requires the iconUrl
  manifest field, and iconUrl requires Cloudron 9.1.0, so there is no 8.3.0-compatible
  versions-url manifest. Boxes below 9.1.0 can still install by building on the server (README).
- Flatten the post-install Admin notes (Cloudron renders the notes pane as inline markdown, with
  no blockquote cards or callouts) and default the examples to the read-only key.

[1.0.0]

- Initial release. Packages Qdrant v1.18.2 on cloudron/base:5.0.0.
- Two-surface topology on a single domain: the dashboard (/dashboard) behind the Cloudron
  proxyAuth addon, the REST and gRPC data plane in front of it and protected by Qdrant's API key.
- Generates a strong admin key and a separate read-only key on first start; JWT and RBAC enabled.
- Security hardening: telemetry disabled, snapshot recovery from remote URLs refused.
- Memory protection: strict-mode resident-memory guard plus on-disk payload.
- gRPC exposed on a Cloudron TCP port for high-throughput clients such as rig-qdrant.
- All state under /app/data, covered by Cloudron backup; optional in-container snapshot cron.
