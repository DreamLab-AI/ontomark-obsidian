# Engine 0.13.0 adoption — 29 November 2026

Consumes Ontomark v0.13.0, source 3f92c4a22834afc00914b0cf5797594bdf02dd74,
with the release archive digest recorded in engine.json
(fb56ec548782676b77ecf1bde299e4aa53b075189f17491e40f5fbf6a499615b). The digest was taken
from the downloaded release asset, not from a local build.

The wasm surface is unchanged: the consumer transcript changes only the engine version
string (`0.12.0` to `0.13.0`, 6 lines); re-blessed and checked to be identical to the
previous golden once the version is substituted back.

## What the engine changes for the plugin

0.13.0 withdraws `data/ontology-dl.ttl` from the CLI build: with `requires` and
`depends-on` acyclic, ELK and HermiT classify the full `data/ontology.ttl`. The plugin
never reads either Turtle file, so its behaviour is unchanged. Plugin 0.7.0 as released
still embeds engine 0.12.0; this adoption is for the next plugin release.

Validation: CI-mode build, 132 unit tests, native-fixture replay through Node WASM
(4 pass), bundle boundary check, offline execution (`--network none`). Dependencies unchanged.
