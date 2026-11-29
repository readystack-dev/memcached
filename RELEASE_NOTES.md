# memcached 1.6.46 — ReadyStack release `1.6.46-CE-ubuntu24.04-r1`

Generated 2026-11-29 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/memcached:1.6.46-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:02c1f7daa6bd7f27d1d7cf0ff468a7ca92c9f6fb1ed9f45f4e23a94746897771` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:391c6af57d420165f6b5bb90665321e873d5ac23bb8b6ecd05a5e0cd0c41a657` [`TARGET_DIGEST.txt`].
- **Upstream:** memcached 1.6.46 built from source at `1.6.46` of https://github.com/memcached/memcached — upstream notes: https://github.com/memcached/memcached/releases/tag/1.6.46 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `memcache`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `1.6.45-CE-ubuntu24.04-r6`.

## What changed in this release

- Upstream version 1.6.45 → 1.6.46.
- This release moves memcached from 1.6.45 to 1.6.46, a newer release of upstream's 1.6.x line. Upstream's release notes list what changed: https://github.com/memcached/memcached/releases/tag/1.6.46

## Security status at release (measured 2026-11-29)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `memcache` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/memcached:1.6.46-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** memcached has no authentication by default: any client that reaches port 11211 can read, change and delete every item. Publish the port on the loopback address or a private network only, or start memcached with an ASCII authentication file (-Y) or TLS (-Z).
- **Before exposing this service:** UDP is off (-U 0), as upstream's default since 1.5.6: the UDP protocol was used for traffic amplification attacks. Do not turn it on for a server other networks can reach.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:391c6af57d420165f6b5bb90665321e873d5ac23bb8b6ecd05a5e0cd0c41a657`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 9 of 9 use cases passed (9 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-memcached-2679a88da2`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/memcached:1.6.46-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

