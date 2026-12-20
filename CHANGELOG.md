# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

[1.0.0]: https://github.com/mFurkanHiz/fieldguard/releases/tag/v1.0.0
