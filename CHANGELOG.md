# Changelog

All notable changes to Slow Light are recorded here. The format follows Keep a Changelog 1.1.0, and versions follow Semantic Versioning 2.0.0. A version heading carries the date that version reached its users; each entry carries the date of its change. Initial development is 0.y.z; the version becomes 1.0.0 when the project is in production use.

## [Unreleased]

### Changed

- 2026-10-17: The app and site text read without an em dash; the dash shown for no value stays. Version 0.1.5 in all 5 places it lives (commit 7836ceb, on `working`, not merged into `main`).
- 2026-10-17: Project records moved into the `orrerium-project-template` layout: rulings in `docs/DECISIONS.md`, open questions in `docs/PROPOSALS.md`, approvals in `approved/LEDGER.md`, handoffs and unsure items in `review/`, the Definition of Done and `scripts/verify_structure.py`.
- 2026-10-17: Paths in the records point at the studio projects' new folder.
- 2026-10-19: Records on template 1.2.0: the Definition of Done names the project's automated tests and how the studio's close-out audit runs them.
- 2026-10-21: Paths in `DEFINITION_OF_DONE.md`, `docs/PROPOSALS.md` and `review/unsure/README.md` point at `C:\Users\jkpxb\code-orrery\`.

### Added

- 2026-10-17: `.dash-allow` lists the dash lines JP ruled to keep, read by the studio commit check.
- 2026-10-24: This changelog.

## [0.1.4] - 2026-10-12

### Added

- 2026-10-12: Slow Light is licensed under GPL-3.0, copyright Orrerium Studios LLC: the license text in `LICENSE`, shipped in the desktop app and the Android bundle, `GPL-3.0-only` in `package.json`, and the copyright and license stated in the README.

## [0.1.3] - 2026-10-12

### Changed

- 2026-10-12: The README download and website links and the landing page Source link point at the `orrerium-studios` organization.
- 2026-10-12: The package author is Orrerium Studios LLC, so the installer shows that publisher.

## [0.1.2] - 2026-10-12

### Changed

- 2026-10-11: The Android launcher, round and adaptive icons show the Slow Light icon instead of the Capacitor logo, inside the 66dp safe zone, on a `#1B1F28` adaptive background.
- 2026-10-12: The README leads with the download and the web version; the build, setup and hosting sections and the stale verification item are gone.

### Removed

- 2026-10-11: The unused Capacitor vector drawables.

## [0.1.1] - 2026-10-11

### Changed

- 2026-10-11: The CI workflow uses the Node 24 releases of its actions and setup-android v4, and builds with Node 24 and `npm ci`.
- 2026-10-11: Electron 44 and electron-builder 26; Capacitor 8 is declared in `package.json`, and the Android project is tracked in the repository.
- 2026-10-11: The service worker cache name carries the version.

### Fixed

- 2026-10-11: The CI build of the Windows, Mac and Android apps.
- 2026-10-11: The landing page Source link points at the repository.

## [0.1.0] - 2026-09-01

### Added

- 2026-09-01: Slow Light: make a still deep-sky image move. The tool finds the stars and star-forming regions, sets them in motion and exports a seamless loop at the image's native resolution, on-device in the browser. It ships as the web version, a Windows and Mac desktop app (Electron) and an Android app (Capacitor), built by the "Build apps" CI workflow without publishing.
