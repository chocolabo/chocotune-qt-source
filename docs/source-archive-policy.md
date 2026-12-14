# Corresponding source archive policy

## Purpose

This repository publishes unmodified or explicitly patched corresponding
source archives for Qt, Qt for Python (PySide6), and Shiboken6 shared
libraries distributed with ChocoTune binaries.

The repository must never include private ChocoTune application source code,
private configuration, credentials, or personal data.

## Release identity

Every ChocoTune binary build that is distributed must have a matching
corresponding-source release. Use a release tag that identifies the ChocoTune
version and target, for example:

`chocotune-0.1.0-win-x64`

The Release title should identify the binary version, target, and Qt/PySide6
version. Do not reuse a release tag for a different binary build.

## Required assets

Each release must contain:

1. The complete Qt source archive matching the Qt shared libraries.
2. The Qt for Python source archive matching PySide6 and Shiboken6.
3. `README.txt` containing component versions, archive origins, and the
   corresponding ChocoTune binary identity.
4. `SHA256SUMS.txt` covering all source archives and the binary manifest.
5. `BINARY-MANIFEST.txt` identifying the binary ZIP by filename and SHA-256,
   and listing every distributed Qt/PySide6/Shiboken DLL and PYD with its
   relative path, file version, and SHA-256.

Do not upload only links to upstream download pages in place of the archives
when the release process specifies the actual source archives as assets.

## Initial Qt 6.12.1 source hashes

The current ChocoTune development build uses these upstream archives:

- Qt 6.12.1:
  `qt-everywhere-src-6.12.1.tar.xz`
  SHA-256:
  `cedb7a6dd4aec5d1c9d03df46028a523c9a274869528a6f3041667f47d14966f`

- Qt for Python 6.12.1:
  `pyside-setup-everywhere-src-6.12.1.tar.xz`
  SHA-256:
  `0aa1cc6fccad1a3d326c01a793597d2c7cc9c81a9da2c2dd37e5d0bab04f2300`

These hashes identify the archives retrieved by ChocoTune's preparation
script. Verify the exact files before release publication.

## Patches and build information

The current ChocoTune binary build uses unmodified upstream Qt and Qt for
Python source archives. If any source patch is applied to Qt, PySide6,
Shiboken6, or a third-party component covered by the corresponding-source
obligation, include the patch, a description, and sufficient build
instructions to reproduce the distributed modified library.

Do not describe patched source as unmodified upstream source.

## Publication checklist

- [ ] Source archives are for the exact Qt/PySide6/Shiboken binary versions.
- [ ] Archive SHA-256 values match the locally verified source files.
- [ ] The binary manifest identifies the exact ChocoTune ZIP and runtime files.
- [ ] SHA256SUMS includes the manifest hash.
- [ ] Assets are attached to this repository's matching GitHub Release.
- [ ] The release and all assets can be downloaded anonymously without signing in.
- [ ] ChocoTune's `SOURCE_CODE_OFFER.txt` points to this repository's Releases page.
- [ ] Compatible modified shared libraries have been tested with the binary.
- [ ] The binary is not published until all applicable checks have passed.

A release is not considered complete merely because a tag or release page
exists. All required assets must be uploaded and publicly retrievable.
