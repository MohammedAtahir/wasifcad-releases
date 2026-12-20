# Changelog

All notable changes to WasifCAD follow Semantic Versioning.

## [0.1.0] - 2026-12-20

### Added

- Initial AutoLISP command set: `WASIF`, `WASIFLOGIN`, `WASIFSTATUS`, `WASIFDESCRIP`, `WASIFUPDATE`, and `WASIFHELP`.
- Closed planar WCS `LWPOLYLINE` validation, including zero-bulge checks.
- DCL settings dialog for boundary direction, chamfer detection, chamfer threshold, and angle measurements.
- Multi-line result dialog displaying the description returned by the backend.
- CUIx packaging utility (`cad/package_cuix.py`) for injecting the Wasif menu group, ribbon tab, panel, and command buttons into an AutoCAD-generated partial CUIx baseline.
- Standalone Python desktop bridge (`bridge/src/wasif_bridge.py`) with Windows DPAPI credential storage, PID-checked exclusive IPC locking, atomic key-value serialization, escaped newline/backslash decoding, and throttled release-manifest checks.
- JSON-based backend response handling and validation.
- Inno Setup installer (`installer/WasifCAD.iss`).
- PowerShell installation and uninstallation scripts for AutoCAD profile configuration.

### Compatibility

- AutoCAD 2027 is the current integration target.
- Compatibility with other AutoCAD releases and AutoCAD LT must be verified separately before being advertised as supported.
