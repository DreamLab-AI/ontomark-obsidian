# Engine 0.16.0 adoption — 18 December 2026

Consumes Ontomark v0.16.0, source ca41ca9257bf9592ad092badb9e075f9ec3f0a76,
with the release archive digest recorded in engine.json
(bcc674224a7832418158eebb4acf42fbc951f5316afbe6c1b25a4ded413338e4). The digest was taken
from the downloaded release asset and matches the release's `.sha256` asset; it was not
taken from a local build.

The wasm surface is unchanged: the consumer transcript changes only the engine version
string (`0.15.0` to `0.16.0`, 6 lines); re-blessed and checked to be identical to the
previous golden once the version is substituted back. The tracked
`src/generated/web/ontomark_wasm.d.ts` did not drift (CI-mode build).

## What the engine changes for the plugin

0.16.0 adds an `al` key (a class's aliases) to `data/scaffold-index.json`, a CLI build
output. The plugin does not read the scaffold index, so its behaviour is unchanged and
no plugin code changed. Plugin 0.9.0 as released still embeds engine 0.15.0; this
adoption is for the next plugin release.

Validation: CI-mode build, 132 unit tests, native-fixture replay through Node WASM
(4 pass), bundle boundary check (no findings), offline execution (`--network none`,
69 pass), ADR ledger (5 ADRs in sync). Dependencies unchanged.
