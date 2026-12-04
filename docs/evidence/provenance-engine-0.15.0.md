# Engine 0.15.0 adoption and plugin 0.9.0 — 4 December 2026

Consumes Ontomark v0.15.0, source a623b64f7b417b0af18221c1e8e96ea8b98c5f88,
with the release archive digest recorded in engine.json
(d2185895d4ec93b72734662655581d4c475a35fab89f86927dd0da40220db87b). The digest was taken
from the downloaded release asset and matches the release's `.sha256` asset; it was not
taken from a local build.

The wasm surface is unchanged: the consumer transcript changes only the engine version
string (`0.14.0` to `0.15.0`, 6 lines); re-blessed and checked to be identical to the
previous golden once the version is substituted back. The tracked
`src/generated/web/ontomark_wasm.d.ts` did not drift (CI-mode build).

## What the engine changes for the plugin

0.15.0 moves the temporal vocabulary to memory-ontology's w3id namespace
(`https://w3id.org/agent-memory/temporal#`), replaces contract estate-temporal-v2 with
estate-temporal-v3 and JSON-LD context v4 with v5, and has published classes carry
`vc:validFrom` / `vc:validUntil`. These belong to the CLI's build and publish outputs.
The plugin reads neither the JSON-LD context nor any temporal term (searched `src/`,
`test/`, `scripts/`, README and ADRs: no reference to context v4, the old terms or the
new namespace), so no plugin code changed. Plugin 0.9.0 carries engines 0.13.0 to 0.15.0.

Validation: CI-mode build, 132 unit tests, native-fixture replay through Node WASM
(4 pass), bundle boundary check (no findings), offline execution (`--network none`,
69 pass), ADR ledger (5 ADRs in sync). Dependencies unchanged.
