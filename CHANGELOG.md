# Changelog

The core follows [Semantic Versioning](https://semver.org). Tags `vX.Y.Z` are never moved.

## [1.3.0-rc.1] - 2026-12-26

Replace the jar and restart: `config.yml` stays as it is and there is no need to pair again.

### Added
- Russian and English. `anx.language` in `config.yml` chooses the language of the console and of the answers to players: `ru` or `en`. A file
  without that line gets Russian; for English add `language: en` below `anx:` and run `anx reload`.
- Every setting in `config.yml` is described in both languages. An existing file is not changed: the complete sample is written next to it as
  `config.example.yml`.
- A console that cannot show Cyrillic letters gets English instead of question marks.

### Changed
- `/anxlink` tells the player why statistics cannot be joined: the server is not paired, its key was revoked, or players are off on anx.run. It
  asks anx.run for the current settings first, so a switch the owner has just turned on works at once. A code that was not used stays valid.
- A key revoked on anx.run is noticed at the first `/anxlink`, not only with the next measurement.
- A skin that is set or changed after joining, for example by SkinsRestorer, is reported within 15 seconds instead of five minutes. Skins are
  taken from the profile on this server, never looked up by a name or a licence.

### For adapters
- `Commands.run` takes one more argument: whether the answer goes to the console. `Commands.playersOnly` and `Commands.notYet` give the texts
  adapters used to have. `Skins` keeps decoded textures and notices a changed one.
- Messages are `Say` objects with both languages; `Agent.russian(console)` tells which one to show.

## [1.2.0] - 2026-12-26

Made for anx.run 4.0.0. Replace the jar and restart: `config.yml` stays as it is and there is no need to pair again.

### Security
- Every installation has a key of its own. The Ed25519 pair is made on your server, the private half stays in `identity.key` and is never sent.
  Every message is signed, so on the way it can be neither changed nor sent again.
- A plugin that was paired before gets its key by itself after the update. The old `agent.key` works until the first signed message, then
  it is removed on both sides.
- `anx rotate` changes the key, for example after a leaked backup.
- The build is described by a signed manifest: `anx-release.json` and `anx-release.sig.json` are attached to every release.

### Added
- ANX Performance: TPS, length of ticks, memory, processor, garbage collection, chunks, entities, worlds and the list of plugins for your own cabinet on anx.run. On by default; `performance.enabled: false` in `config.yml`
  switches it off, `worlds` and `extensions` can be switched off apart.
- ANX Players: who is online, visits and playtime. Off until you switch it on both in `config.yml` and on anx.run.
- `/anxlink <code>` for players: the own statistics of this server in an account of anx.run.
- `anx update` tells whether there is a newer version. Nothing is ever installed by itself.
- A server with a wrong clock keeps working and says so in `anx status`.

### Never sent
Passwords, tokens, settings files, chat, commands, positions, inventories, IP addresses of players, variables of the environment, private keys.

### For adapters
- `Platform` has new methods with defaults: `people()`, `game()`, `extensions()`, `ticks()`, `regions()`, `abilities()`, `minecraft()`. Adapters written
  for 1.1.0 still compile. A game server writes the length of every tick to `Agent.ticks()`.
- The self-test has 150 checks: the stand-in of the API verifies signatures, repeats and clocks.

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
