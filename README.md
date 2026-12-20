# Wasif CAD — Release Distribution

This repository is the public release-distribution channel for Wasif CAD. It is not the customer download page and does not contain application source code.

## Distribution architecture

- Customer-facing website and download experience: Wasif on Anvil.
- Stable update-manifest endpoint: Anvil, which retrieves or serves the release manifest.
- Release binaries: GitHub Releases assets.
- Integrity: SHA-256 verification of the exact installer bytes before installation.

Customers should use Anvil links. Do not direct customers to this repository or GitHub Releases pages.

## Release assets

Each versioned GitHub Release should contain:
- `WasifCAD-Setup-X.Y.Z.exe`
- `WasifCAD-Setup-X.Y.Z.sha256`
- Release notes

Use a matching version tag, for example `v0.1.0`.

## Manifest contract

The stable manifest should contain:
- `product_id`
- `latest_version`
- `min_supported_version`
- `installer_url`
- `release_notes_url`
- `sha256` — lowercase SHA-256 hex digest of the exact installer
- `published_at` — UTC date in `YYYY-MM-DD` format

Never publish placeholder hashes, URLs, or a manifest pointing to an unpublished asset.

## Release checklist

1. Build and test the installer.
2. Calculate SHA-256 from the final installer.
3. Publish a GitHub Release with the matching version tag.
4. Upload the installer, checksum, and release notes.
5. Update the manifest with the exact asset URL and digest.
6. Verify public manifest and asset access.
7. Verify the Anvil download endpoint redirects to the intended installer.
8. Test clean installation and in-app update before announcing the release.

## Customer experience

GitHub is an implementation detail of the distribution pipeline. Product pages, documentation, emails, and in-app buttons must point to Anvil, not to this repository or GitHub Releases.
