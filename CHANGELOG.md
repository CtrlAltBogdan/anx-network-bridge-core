# Changelog

The core follows [Semantic Versioning](https://semver.org). Tags `vX.Y.Z` are never moved.

## [1.1.0] - 2026-12-24

Works with anx.run 1.5.0 and newer; made for anx.run 2.2.0. Existing `config.yml` and `agent.key` files keep working.

### Added
- `anx reload` applies `config.yml` without a restart.
- Keys that only confirm ownership of a server (anx.run 2.2.0): the code is shown in the server list, no measurements are sent, and
  the key file is removed when the key expires.
- A mode in `config.yml` that names an unknown server is reported in the log.

### Fixed
- Pairing again after a revoked key no longer sends old measurements with the new key, which could stop it at once.
- A firewall or rate-limit page between the server and anx.run is retried instead of being taken for a revoked key.
- A mode whose servers do not exist is reported as unknown, not as offline.
- New ownership codes are picked up within a minute, not five, during the first 15 minutes after pairing, a restart or a reload.
- `agent.key` is written in one step and is readable only by its owner from the start.

### Security
- Spaces in a voter's nickname become `_` before it is put into a reward command, so a nickname cannot add arguments to it.

### Changed
- `Platform` has two new methods with defaults, `singleServer()` and `motdChanged()`; adapters written for 1.0.0 still compile.
- A game server (not a proxy) starts with a `config.yml` without sample modes. The sample `lobby: [lobby]` of 1.0.0 is ignored
  there, and a single mode means the whole server.
- The self-test has 82 checks and runs on a faster clock. Gradle 9.9.4.

## [1.0.0] - 2026-11-25

First release as a separate repository. Same code as the core of ANX Network Bridge 1.0.0 shipped with anx.run 1.5.0.

### Added
- Agent: pairing, heartbeat, configuration, telemetry, vote rewards with per-vote memory, MOTD proof codes.
- JDK `HttpClient` on one daemon thread; bounded ordered queue (10 measurements, 4 minutes); back-off up to 5 minutes;
  stop on a refused key.
- Dependency-free JSON code and YAML-subset config reader; Floodgate lookup by reflection.
- Self-test with a full agent run against a local stand-in for the anx.run API (30 checks).
