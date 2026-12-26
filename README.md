# ANX Network Bridge Core

English · [Русский](README_RU.md)

The platform-independent part of ANX Network Bridge, the official [anx.run](https://anx.run) agent for Minecraft networks:
the HTTP client, the offline queue, pairing, telemetry, vote rewards and diagnostics. It has no dependencies.

This repository does not produce a plugin. The plugins are:

- [anx-network-bridge-velocity](https://github.com/CtrlAltBogdan/anx-network-bridge-velocity)
- [anx-network-bridge-bungee](https://github.com/CtrlAltBogdan/anx-network-bridge-bungee) (BungeeCord and Waterfall)
- [anx-network-bridge-paper](https://github.com/CtrlAltBogdan/anx-network-bridge-paper) (Paper and Folia)
- [anx-network-bridge-fabric](https://github.com/CtrlAltBogdan/anx-network-bridge-fabric)
- [anx-network-bridge-neoforge](https://github.com/CtrlAltBogdan/anx-network-bridge-neoforge)

## How the plugins use it

Each plugin repository contains a copy of this source in `core/` at an exact tag, recorded in `core.lock` with the tag's
commit and a SHA-256 of the source tree (`scripts/core-tree-hash.sh`). The plugin build fails if `core/` differs from the
lock, and CI checks the lock against this repository. A plugin picks up a new core only through an explicit commit
(`scripts/update-core.sh <tag>`), so a core change can never alter an existing plugin release.

## Contents

| Class | Role |
|---|---|
| `Agent` | Scheduling, HTTP, queue, back-off, pairing, rewards, status |
| `Telemetry` | Builds the telemetry body from platform counts (aggregates only) |
| `Identity` | The Ed25519 key of this installation and signatures |
| `Players` | Joins, leaves and moves as numbered events, only when the owner has switched them on |
| `Performance`, `Ticks` | One point a minute about ticks, memory and processor, the list of extensions |
| `Config` | `config.yml` reader for the YAML subset the plugins use |
| `Json` | Minimal JSON writer and parser |
| `Bedrock` | Floodgate lookup through reflection |
| `Commands` | `anx status`, `pair`, `reload`, `update`, `rotate` and `/anxlink` |
| `Platform` | Interface implemented by each platform adapter |

The API it talks to is documented at https://api.anx.run/docs (tag "Agents").

## Data handling

Telemetry contains aggregate player counts, mode availability and permitted backend server names. Player names,
UUIDs, IP addresses and chat are not included in it. ANX Players sends names, ids and skins by an address of its own, and only after the
owner has switched it on in `config.yml` and on anx.run. ANX Performance sends technical figures; `performance.enabled: false` stops it. Vote rewards use a separate API flow: the plugin receives
the voted player's nickname so it can execute the commands configured by the server owner.

Pairing credentials stay on the Minecraft host in `identity.key`; do not add that file to a repository or attach it to a
bug report. The core uses the Java standard library rather than bundling an HTTP or JSON framework into each plugin.

## Language of the messages

The plugin writes to the console and answers players in Russian or in English. The owner chooses: `anx.language: ru` or `anx.language: en` in
`config.yml`, then `anx reload`. Without that line it is Russian.

Every setting in `config.yml` is described in both languages. An existing file is never changed, so after an update the complete sample with
its descriptions lies next to it: `config.example.yml`.

A console that cannot show Cyrillic letters gets English, players are still answered in the chosen language. To see Russian in the console,
start Java with `-Dstdout.encoding=UTF-8` or set `LANG=C.UTF-8`.

## Build and test

```sh
./gradlew clean build
```

Java 21; the wrapper pins Gradle 9.9.4 and checks its SHA-256. `build` compiles with `-Xlint:all -Werror` and runs the
self-test: JSON, configuration, telemetry body without player ids, queue limits, and full agent runs against a local API stand-in
(pairing, telemetry, proof codes, a reward with a lost acknowledgement, an outage with ordered resend, a firewall page, a rate
limit, a revoked key, pairing again, a key that only confirms ownership, reloading the settings).

## Releases

A tag `vX.Y.Z` equal to `version` in `gradle.properties` builds, tests and publishes a GitHub Release with the jar (for
inspection; plugins vendor the source) and its SHA-256. See [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).
