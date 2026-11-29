# Engine 0.12.0 adoption — 29 November 2026

Consumes Ontomark v0.12.0, source b903e060ecbb08e61d1e1d53b421d4c5dd9a614a,
with the release archive digest recorded in engine.json
(52a0a3c3da096a99bf82968c8aeefc49ae640a019f81e416e76ddd75b56e264c). The digest was taken
from the downloaded release asset, not from a local build, and agrees with the release's
own `.sha256` file.

The wasm surface is unchanged: the consumer transcript changes only the engine version
string (`0.11.0` to `0.12.0`, 6 lines); re-blessed and checked to be identical to the
previous golden once the version is substituted back.

## What the engine changes for the plugin

0.12.0 adds the `DEPENDENCY_CYCLE` conflict to `conflicts` (high severity): `requires` and
`depends-on` are transitive, so a cycle of any length makes every member require itself and
stalls ELK and HermiT. The plugin's in-note checks do not run the conflicts gate, so its
behaviour is unchanged; a vault that uses those keys is checked by the CLI.

## Release 0.7.0

Plugin 0.7.0 is the first release since 0.6.0, which embeds engine v0.9.0 and so rejects
vocabulary 3 keys and drops `did:nostr` stamps. 0.7.0 carries engine 0.12.0, which reads
vocabulary 3 in full (0.10.0), declares page-less is-a parents and emits a DL-safe Turtle
variant (0.11.0), and blocks dependency cycles (0.12.0). Earlier adoption notes:
provenance-engine-0.10.0.md and provenance-engine-0.11.0.md.

Validation: CI-mode build, unit tests, native-fixture replay through Node and browser WASM,
bundle boundary check, offline execution. Dependencies unchanged.
