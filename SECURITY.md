# Security policy

Only the latest Core release receives fixes; fixes are new versions, published tags are never moved.
Report vulnerabilities privately through GitHub (**Security → Report a vulnerability**), not in public issues.
Every installation makes an Ed25519 key pair for itself. The private half stays in `identity.key`, readable by its owner only; it is never
sent or logged. Messages are signed together with the address, the time, a number and a nonce.

## Checking a release

`anx-release.json` describes the build: commit, workflow run, SHA-256 of the jar. `anx-release.sig.json` holds the Ed25519 signature of
anx.run under the text `anx-release-v1`, a line break and that file. Builds are made only by the release workflow of this repository;
GitHub confirms that to anx.run, there is no secret here. The signature is about the file. No signature can show which program is really
running on somebody's server.
