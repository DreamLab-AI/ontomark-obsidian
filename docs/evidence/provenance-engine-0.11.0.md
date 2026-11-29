# Engine 0.11.0 adoption — 29 November 2026

Consumes Ontomark v0.11.0, source 4522889f8fb1068719eb7544c6810ef962caf162,
with the release archive digest recorded in engine.json
(d1736d57fb5d06caaac9b8aa1cbaa4dc046434e90fc87bb497e9ba626cb3714c). The digest was taken
from the downloaded release asset, not from a local build, and agrees with the release's
own `.sha256` file and GitHub's recorded digest.

The wasm surface is unchanged: the consumer transcript changes only the engine version
string (`0.10.0` to `0.11.0`, 6 lines); re-blessed with `ONTOMARK_BLESS=1` and checked to
be identical to the previous golden once the version is substituted back.

## What the engine changes for the plugin

0.11.0 changes the Turtle build only (the CLI's `data/ontology.ttl`); the wasm engine
builds no Turtle. Two things follow for anything reading a published vault graph:

- A `?class a owl:Class` query over `ontology.ttl` now also returns the page-less `is-a`
  parents that the build declares (569 on the visionGraph corpus), each with a label
  derived from its slug. The plugin's in-note query templates run over the vault in memory,
  not over that file, so their results are unchanged.
- `data/ontology-dl.ttl` is a new artefact (the same graph without `owl:TransitiveProperty`).
  The plugin does not read it.

Write path: unchanged from the 0.10.0 note (the write engine is not in the wasm build).

Validation: CI-mode build, 132 unit tests, native-fixture replay through Node and browser
WASM, bundle boundary check, offline execution. Dependencies unchanged.
