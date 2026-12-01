# Engine 0.14.0 adoption and plugin 0.8.0 — 1 December 2026

Consumes Ontomark v0.14.0, source 0767cb39172a129e3cce801ed7286cfca6f5ee43,
with the release archive digest recorded in engine.json
(3c7eff1098c30e1af2bf5ed2c9c9c6973fbbfc026b9472dda6e219acd03cef62). The digest was taken
from the downloaded release asset and matches the release's `.sha256` asset; it was not
taken from a local build.

The wasm surface is unchanged: the consumer transcript changes only the engine version
string (`0.13.0` to `0.14.0`, 6 lines); re-blessed and checked to be identical to the
previous golden once the version is substituted back. The tracked
`src/generated/web/ontomark_wasm.d.ts` did not drift (CI-mode build).

## What the engine changes for the plugin

0.14.0 reads an optional `working_private_store` key in `ontology/vocabulary.yaml`. With
`git` declared, working pages accept `visibility: private` and the CLI's write paths
default new pages to it (ontomark ADR-OM-014). The plugin reads neither the vocabulary
file nor the `visibility` key, so its behaviour on such pages is unchanged: they are not
flagged and not filtered. Plugin 0.8.0 carries engines 0.13.0 and 0.14.0.

Validation: CI-mode build, 132 unit tests, native-fixture replay through Node WASM
(4 pass), bundle boundary check (no findings), offline execution (`--network none`,
69 pass). Dependencies unchanged.
