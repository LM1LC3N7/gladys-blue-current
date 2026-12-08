# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice added (Blue Current and its logo, unofficial integration)
- Declared for the Netherlands and Belgium only (`countries: ["NL", "BE"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.1.3] - 2026-11-04

### Changed

- Integration SDK 0.16 (no change for the devices).

### Fixed

- "Stop the session" works even when the commands are not allowed ("Allow the
  commands" off). It is sent at once, without reading the status of the
  charge point first, offline too; it is refused only when Gladys is not
  connected to Blue Current or during a pause (request limit, or too many
  requests: HTTP 429). Without a session, Blue Current may answer it with a
  refusal, without consequence.
- A command pressed just before "Stop the session" and still reading the
  status of the charge point is cancelled ("Cancelled: a stop was requested
  meanwhile, nothing was sent"): no command pressed on a charge point before
  a stop is sent after it.

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-19

### Added

- Blue Current charge points through the official WebSocket API (the one of
  Home Assistant), with an API token: one device per charge point with its
  status, connector and charging state, vehicle, power, current and voltage
  per phase, energy, duration and cost of the session, and maximum current,
  pushed in real time.
- Start and stop a session (buttons) and block or unblock the charge point
  (a list), behind "Allow the commands", off by default; reboot (a button)
  behind its own option, off by default. Each command reads the status again
  first and is answered within Gladys' 5 seconds.
- Reconnection with a backoff; the daily request limit waits until midnight
  (Amsterdam time); a refused token stops, with spaced new tries; both kept
  across restarts.
- "Test the connection" button, French and English documentation, cover.
- A session is started only with a vehicle plugged in; nothing is sent when
  there is nothing to do; "Stop the session" never waits for another command.
- A Blue Current "slow down" (HTTP 429) waits for the time it asks (1 minute
  to 6 hours); the duration of a session moves every minute while charging;
  a charge point removed from the account shows unreachable.

[Unreleased]: https://github.com/LM1LC3N7/gladys-blue-current/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-blue-current/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-blue-current/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-blue-current/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-blue-current/releases/tag/v0.1.1
