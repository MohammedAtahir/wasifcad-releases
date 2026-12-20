# Wasif CAD (0.1.0)

**Current integration target:** AutoCAD 2027 for Windows.

WasifCAD uses AutoLISP, DCL, an AutoCAD-generated partial CUIx, and file-based IPC through `startapp` to communicate with `WasifBridge.exe`.

The implementation does not use .NET, ObjectARX, COM/ActiveX, `vlax-`, `vla-`, or `vlr-`.

Compatibility with other AutoCAD releases and AutoCAD LT has not yet been established and must be tested before being advertised.

## Release distribution

The intended customer-facing download and update experience is provided through Wasif on Anvil. Customers should use Anvil links; they should not need to browse this GitHub repository or GitHub Releases pages.

GitHub Releases serve as the backend storage for versioned installer binaries. Anvil is intended to provide stable customer-facing download and update-manifest endpoints that direct WasifBridge to the appropriate release assets.

The release pipeline uses SHA-256 to verify the downloaded installer before it is accepted. The manifest must identify the exact published installer URL, release-notes URL, version, minimum supported version, SHA-256 digest, and publication date.

**Important:** The Anvil endpoints and GitHub Release assets must be configured and verified before a public release is announced. Do not publish placeholder URLs or hashes.

## Release artifacts

Each published version should include:

- `WasifCAD-Setup-X.Y.Z.exe` — Windows installer.
- `WasifCAD-Setup-X.Y.Z.sha256` — SHA-256 checksum for the exact installer.
- Release notes / changelog.
- `manifest.json` — release metadata consumed by WasifBridge through the stable update endpoint.

Use a matching Git tag, for example `v0.1.0`.

See [CHANGELOG.md](CHANGELOG.md) for the version history and [manifest.schema.json](manifest.schema.json) for the manifest contract.
