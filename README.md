# ChocoTune Qt Source

This public repository provides the corresponding source archives for the Qt,
Qt for Python (PySide6), and Shiboken6 shared libraries distributed with
ChocoTune Windows binaries.

**This repository does not contain the ChocoTune application source code.**
The ChocoTune application repository remains separate.

## Releases

Download the source release matching the ChocoTune version and Windows
architecture of the binary you received:

- [All corresponding-source releases](https://github.com/chocolabo/chocotune-qt-source/releases)

Each source release is tied to a specific ChocoTune binary build. Read its
`README.txt`, `QT_REPLACEMENT_GUIDE.md`, `SHA256SUMS.txt`, and
`BINARY-MANIFEST.txt` before using the archives.

The source release assets are expected to include:

- Complete Qt source archive for the exact Qt version used by the binary.
- Qt for Python source archive, including PySide6 and Shiboken6.
- `README.txt` with version and source-origin information.
- `QT_REPLACEMENT_GUIDE.md` with the matching build configuration and
  shared-library replacement/verification procedure.
- `SHA256SUMS.txt` with source archive, manifest, and documentation checksums.
- `BINARY-MANIFEST.txt` identifying the corresponding binary and the exact
  Qt/PySide6/Shiboken runtime files, versions, and hashes.

## Initial target

The initial corresponding-source package is for ChocoTune Windows x64 with:

| Component | Version |
|---|---|
| Qt | 6.12.1 |
| Qt for Python | 6.12.1 |
| PySide6 | 6.12.1 |
| Shiboken6 | 6.12.1 |

The exact ChocoTune application version and binary SHA-256 must be read from
the corresponding release's `BINARY-MANIFEST.txt`. Do not assume that a
source archive is suitable for a different binary merely because the Qt
version is the same.

## License documents

The `LICENSES/Qt/` directory contains links and attribution documents for Qt-related components. The abbreviated files in this directory are **not complete copies of the license texts** and must not be treated as substitutes for the official license documents. The complete, version-matched license texts are included in the corresponding Qt/PySide6 source archives and their `LICENSES` directories. Always inspect the exact release assets and upstream source archives.

## Important

A public source repository alone does not establish completion of all LGPL
obligations. Each binary release must have its matching source archives
available without charge, and the binary must permit recipients to replace
the relevant shared libraries with compatible modified versions. ChocoTune
release maintainers should verify both source availability and the modified
library replacement procedure before publishing the corresponding binary.
