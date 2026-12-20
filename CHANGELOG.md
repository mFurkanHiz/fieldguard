# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] — 2026-12-20

### Added

- A `net10.0` target for both packages. On `net10.0`, `FieldGuard.EntityFrameworkCore` depends
  on EF Core 10.0.0 or later; on `net8.0` it still depends on EF Core 8.0.8 or later. A
  `net10.0` app that references EF Core 8 or 9 directly needs EF Core 10 to use 1.1.0, or can
  stay on 1.0.0.
- A package icon.

### Changed

- On `net8.0`, `FieldGuard.EntityFrameworkCore` now references
  `Microsoft.Extensions.Caching.Memory` 8.0.1 directly, so it no longer brings in 8.0.0, which is
  affected by CVE-2024-43483. Through it, `Microsoft.Extensions.DependencyInjection.Abstractions`,
  `Microsoft.Extensions.Logging.Abstractions` and `Microsoft.Extensions.Options` are now 8.0.2 or
  later. An app that pins any of these packages to a lower version must raise it.

### Tests

- The EF Core key rotation test now exercises a real key change: a row written under the old
  key is read after rotating to a new active key, new rows are written under the new key, and
  the read fails once the old key is dropped. The tests now run on both `net8.0` and `net10.0`.

## [1.0.0] — 2026-12-20

First package release.

### Added

- `FieldGuard`: authenticated field-level encryption on top of .NET's `AesGcm` (AES-256-GCM),
  with no dependencies.
- A versioned payload format, so values written today stay readable if the format changes.
- Key rotation through a key ring: new values use the current key, values written with older
  keys keep decrypting.
- Tamper detection and explicit failures for corrupted payloads and missing keys.
- `FieldGuard.EntityFrameworkCore`: `IsEncrypted(...)` for EF Core properties, so an entity
  keeps a plain `string` while the column holds ciphertext.

[1.1.0]: https://github.com/mFurkanHiz/fieldguard/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/mFurkanHiz/fieldguard/releases/tag/v1.0.0
