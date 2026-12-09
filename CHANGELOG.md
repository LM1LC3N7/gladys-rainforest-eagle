# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-09

### Changed

- Trademark notice: Rainforest Eagle and its logo are trademarks of their respective owner

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for the United States and Canada only (`countries: ["US", "CA"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.1.3] - 2026-10-29

### Fixed

- The counter guard keeps the value you accepted as a floor: after an
  accepted drop, a reading lower still is held (never counted without
  a new click) and the real value that follows is taken instead of being
  held as a jump; a reading back under an accepted jump is now held too and
  needs a new click.

## [0.1.2] - 2026-10-23

### Fixed

- The query of a meter sends its hardware address back exactly as the Eagle
  listed it (case and leading zeros kept, as aioeagle does), so a firmware
  that compares it as text still answers; the device id is unchanged.
- A device list without `ConnectionStatus` no longer reads as "not linked":
  a missing status is unknown, as in the answer of the meter; only a status
  read and other than `Connected` holds the values back.
- The status gives the number of devices of the Eagle left out (not an
  electricity meter, unreadable address), instead of saying that no meter
  is joined.
- The XML reader accepts the tab, line feed and carriage return references.

### Changed

- Docs and manifest: one read is the device list then one request per meter;
  an HTTP 429 to any request pauses the reads; the energy sent to the grid
  stays empty without solar panels. TODO: `LastContact`, firmware without
  `ConnectionStatus`.

## [0.1.1] - 2026-10-23

### Added

- Local reading of a Rainforest Eagle-200 (and Eagle-3, same local API, not
  verified) as the aioeagle library does: the `device_list` and
  `device_query` commands POSTed as XML to `/cgi-bin/post_manager`, with the
  Cloud ID and the install code as HTTP Basic credentials, one second apart,
  every 30 s by default (30 to 300 s). Read-only: nothing else is ever sent.
- One device per electricity meter, keyed by its hardware address: the net
  power (W, negative when sending to the grid), the consumption index for
  the energy monitoring, and the energy sent to the grid as a plain sensor
  (never counted as consumption).
- The consumption index goes through the guard of gladys-p1-monitor: never
  0, jumps and drops held (also across restarts) until the "Accept the held
  index" button is clicked twice.
- Never a read faster than the interval: not the test button, Discovery, a
  reconnection, a save of an unchanged configuration nor a restart (the last
  request is kept in `/data`, written at most once a minute). A read that
  ends after a restart or a new configuration publishes nothing.
- Refused credentials stop the reads for good, kept in `/data` (a salted
  fingerprint of the refused pair only, erased by the first success): only
  other credentials saved, or a click on "Test the connection", try again.
  HTTP 429 and 5xx of the device list pause the reads from 1 minute to 6
  hours; an error of one meter only leaves that meter out. A meter the Eagle
  no longer reaches publishes nothing.
- A small XML reader of our own: bounded (256 KiB, elements and depth),
  linear, no DOCTYPE nor entity expansion, no key of the answer as a property.
- "Test the connection" and "Accept the held index" buttons.
- Documentation in English and French; `LICENSE` (Apache-2.0) and
  `THIRD_PARTY_NOTICES.md` (aioeagle, Apache-2.0), shipped in the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-rainforest-eagle/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-rainforest-eagle/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-rainforest-eagle/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-rainforest-eagle/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-rainforest-eagle/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-rainforest-eagle/releases/tag/v0.1.1
