# Source archive policy

## Purpose

This repository publishes corresponding-source archives for Qt, Qt for
Python (PySide6), and Shiboken6 shared libraries distributed with ChocoTune.

The ChocoTune application source code remains private and is not included here.

## Release identity

Every distributed ChocoTune binary must have a matching source release.
Use a tag identifying the ChocoTune version and target, for example:

`chocotune-0.1.0-win-x64`

Use a distinct tag for each binary package build. Do not replace assets in a
published release with files for another binary.

## Required release assets

Each source release must contain:

1. The complete Qt source archive matching the distributed Qt DLLs.
2. The Qt for Python source archive matching PySide6 and Shiboken6.
3. `README.txt` with component versions, source origins, and the matching
   ChocoTune binary identity.
4. `SHA256SUMS.txt` covering the source archives and binary manifest.
5. `BINARY-MANIFEST.txt` identifying the exact ChocoTune ZIP (filename and
   SHA-256) and every included Qt/PySide6/Shiboken DLL and PYD (relative path,
   file version, and SHA-256).

Do not commit large source archives into Git history. Attach them as GitHub
Release assets.

## Initial source archive checksums

- Qt 6.12.1, `qt-everywhere-src-6.12.1.tar.xz`:
  `cedb7a6dd4aec5d1c9d03df46028a523c9a274869528a6f3041667f47d14966f`
- Qt for Python 6.12.1, `pyside-setup-everywhere-src-6.12.1.tar.xz`:
  `0aa1cc6fccad1a3d326c01a793597d2c7cc9c81a9da2c2dd37e5d0bab04f2300`

These values describe the archives currently prepared by the private
ChocoTune build script. Verify the exact files again before publication.

## Patches

The current ChocoTune build uses upstream Qt and Qt for Python source
archives without ChocoTune-applied patches. When patches are applied, publish
the patch files, a clear description, and sufficient build instructions with
the corresponding release. Never label patched sources as unmodified.

## Publication checklist

- [ ] Exact Qt, PySide6, and Shiboken versions match the binary manifest.
- [ ] Source archives pass SHA-256 verification.
- [ ] The manifest identifies the exact binary ZIP and runtime library files.
- [ ] The manifest checksum is included in SHA256SUMS.
- [ ] Every required asset is attached to the matching GitHub Release.
- [ ] Release and assets are publicly downloadable without signing in.
- [ ] Compatible modified shared libraries have been tested with the binary.
- [ ] ChocoTune's SOURCE_CODE_OFFER.txt points to this repository's Releases.
- [ ] The corresponding binary is not published before all applicable checks
  have passed.

A tag or release page without all required, downloadable assets is incomplete.
