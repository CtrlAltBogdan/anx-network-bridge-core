# Architecture

```
anx-network-bridge-core (own repository, tagged)      a platform repository
  run.anx.bridge.Agent       ─ vendored at a tag ─▶   core/   (checked against core.lock)
  Config, Json, Telemetry,                             src/    the adapter, for example VelocityBridge
  Bedrock, Commands, Platform
```

* **Core** contains everything that does not depend on the platform: the HTTP client (JDK `HttpClient`, one daemon thread),
  the queue and back-off, pairing, telemetry, rewards, the YAML subset parser and the JSON code. It has no dependencies.
* **The adapter** implements `Platform`: counts players and backend servers, runs console commands, adds proof codes to the
  ping answer and registers the `anx` command.
* Each platform repository builds on its own: `core/` is a copy of an exact Core tag, so a source archive of any release
  builds without network access to other repositories. `core.lock` records the tag, its commit and a SHA-256 of the tree;
  the build and CI fail if they do not match. Updating Core is an explicit commit (`scripts/update-core.sh <tag>`).
* The server-side API is owned by anx.run (https://api.anx.run/docs, tag "Agents"); this plugin is a client of it.

## Keys, players and performance (1.2.0)

`Identity` makes the Ed25519 pair, `Agent` signs every request with it: installation, method, path, SHA-256 of the body, time, sequence, run
and nonce. Pairing is a challenge: anx.run sends a random text, the plugin returns its signature. A token of an older version is exchanged for
a key without a new code.

`Players` turns joins, leaves and moves into numbered events with a checksum of the list. `Performance` adds one point a minute; `Ticks` is the
only part that runs on the game thread, it stores one number per tick. Both queues are bounded, so a long outage costs little memory.
