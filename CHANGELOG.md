# Changelog

## 0.1.2 - 2026-12-05

- Security dependency update. The lockfile now passes a strict RustSec audit (vulnerabilities and warnings denied) against the advisory database of 2026-12-05. This resolves the advisories that matched the published v0.1.1 SBOM.
- Moved license-signature verification to `ed25519-dalek` 3.0 / `curve25519-dalek` 5.1, which carries the fix for RUSTSEC-2026-0620. Release builds use the stable toolchain, which did not enable the affected AVX-512 backend.
- Replaced the yanked `pin-project-lite` 0.2.17 with 0.2.19.
- No feature or behavior changes.

## 0.1.1 - 2026-07-13

- Sanitized local build references from the CycloneDX SBOM and made package filenames and Windows version metadata derive from the Cargo package version.
- Clarified that archives are deterministically packaged and checksum-verified in Flintglade's release process rather than externally reproducible from this customer-only repository.

## 0.1.0 - 2026-07-13

- Added loopback-only webhook capture with redaction before persistence.
- Added deterministic multi-step responses, replay, signature fixtures, schema assertions, mutation cases, and scenario/JUnit execution.
- Added captured-event inspection, endpoint reset/delete controls, and redacted hash-chained evidence export.
- Added Free and Pro enforcement with short-lived signed entitlement leases, refund/dispute revocation, and a $49 one-time Pro license for the 0.x release family.
- Added deterministic Windows x64 packaging with CycloneDX SBOM, dependency notices, internal checksums, and an archive hash sidecar.
