---
title: Downloads
description: Official Apache source releases, PGP signatures, SHA-512 checksums, CycloneDX SBOM, and crates.io convenience packages for Apache Asyncband™.
hide_table_of_contents: true
---

# Apache Asyncband™ Downloads

## Official Apache source releases

Apache Asyncband™ software provides composable, runtime-agnostic concurrency primitives for async Rust. Its official distribution channel is the source release published through the ASF distribution system. The project maintains the current release line with monotonic releases rather than backporting to older release branches.

The latest official release is **0.9.0**:

| Artifact           | Link                                                                                                                                                |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Source archive     | [apache-asyncband-0.9.0-src.tar.gz](https://www.apache.org/dyn/closer.lua/asyncband/0.9.0/apache-asyncband-0.9.0-src.tar.gz?action=download)        |
| PGP signature      | [apache-asyncband-0.9.0-src.tar.gz.asc](https://downloads.apache.org/asyncband/0.9.0/apache-asyncband-0.9.0-src.tar.gz.asc)                         |
| SHA-512            | [apache-asyncband-0.9.0-src.tar.gz.sha512](https://downloads.apache.org/asyncband/0.9.0/apache-asyncband-0.9.0-src.tar.gz.sha512)                   |
| Cargo SBOM (JSON)  | [apache-asyncband-0.9.0-src.tar.gz.cdx.json](https://downloads.apache.org/asyncband/0.9.0/apache-asyncband-0.9.0-src.tar.gz.cdx.json)               |
| SBOM PGP signature | [apache-asyncband-0.9.0-src.tar.gz.cdx.json.asc](https://downloads.apache.org/asyncband/0.9.0/apache-asyncband-0.9.0-src.tar.gz.cdx.json.asc)       |
| SBOM SHA-512       | [apache-asyncband-0.9.0-src.tar.gz.cdx.json.sha512](https://downloads.apache.org/asyncband/0.9.0/apache-asyncband-0.9.0-src.tar.gz.cdx.json.sha512) |
| Signing keys       | [KEYS](https://downloads.apache.org/asyncband/KEYS)                                                                                                 |

The source archive and its CycloneDX Cargo SBOM are built and signed by the project's automated release signing key (`Apache Asyncband automated release signing key`, fingerprint `023A 42E7 299A 010F EE7A E021 393A FB9D 52BB 37B8`), which is published in [KEYS](https://downloads.apache.org/asyncband/KEYS).

### Verifying a release

Always verify the integrity of downloaded artifacts using the PGP signatures or SHA-512 checksums hosted on `downloads.apache.org`:

```bash
# Import the project's public signing keys once:
curl -O https://downloads.apache.org/asyncband/KEYS
gpg --import KEYS

# Verify the detached PGP signatures and SHA-512 checksums:
gpg --verify apache-asyncband-0.9.0-src.tar.gz.asc apache-asyncband-0.9.0-src.tar.gz
gpg --verify apache-asyncband-0.9.0-src.tar.gz.cdx.json.asc apache-asyncband-0.9.0-src.tar.gz.cdx.json
sha512sum -c apache-asyncband-0.9.0-src.tar.gz.sha512
sha512sum -c apache-asyncband-0.9.0-src.tar.gz.cdx.json.sha512
```

On macOS (or systems without `sha512sum`), use `shasum -a 512 -c <file>.sha512` instead.

For full instructions, refer to the Apache guide on [verifying the integrity of Apache project releases](https://www.apache.org/info/verification.html).

## Rust convenience packages

For day-to-day Rust development, Apache Asyncband also publishes convenience packages to [crates.io](https://crates.io/crates/asyncband) built from the official source release. These packages supplement the official Apache source release rather than replacing it:

```bash
cargo add asyncband --features mutex
```

* Crate page: [`asyncband` on crates.io](https://crates.io/crates/asyncband)
* API documentation: [`docs.rs/asyncband`](https://docs.rs/asyncband/)
* Release notes: [GitHub releases](https://github.com/apache/asyncband/releases) and [`CHANGELOG.md`](https://github.com/apache/asyncband/blob/main/CHANGELOG.md)

## Historical releases

Older source releases are permanently available from the [Apache archive](https://archive.apache.org/dist/asyncband/). Releases made before graduation from the Apache Incubator (such as `0.8.1`) remain in the [incubator archive](https://archive.apache.org/dist/incubator/asyncband/). Upgrade to the latest release unless you have a specific constraint.
