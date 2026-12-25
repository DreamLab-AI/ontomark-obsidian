---
id: ADR-OBS-006
title: Keep local evidence review separate from editing
date: 2026-12-25
decision_status: proposed
implementation_status: none
activation_status: inactive
supersedes: []
superseded_by: []
verified_commit: e379f6b476243ac202d0c6d5c2b6774d35200679
verified_paths: []
owner: jjohare
review_trigger: Before adding a proof viewer or changing the engine interface
repo: ontomark-obsidian
evidence_class: source
acceptance_boundary: Existing host inspected. No proof viewer or engine capability shipped.
---

# ADR-OBS-006 — Keep local evidence review separate from editing

## Context

A reviewer sees a suggested rename from HotDrink to hot_drink. It may come from another namespace. Matching the labels does not authorise replacing the class. A published conclusion may also rely on a premise that the local vault excludes.

## Decision

Propose a read-only section in the existing preview, conditional on a future engine capability. Keep the current engine pin and offline behaviour. The engine would supply exact subject, relation, object, source revision, evidence status and the public steps. The host would apply the same folder exclusions as the rest of the plugin before displaying any text, counts or links.

Display “Derived in this snapshot” only for an independently checked slice bound to the current inputs. Display “Candidate mapping” for an unapproved correspondence even when validation succeeds. If the input changed, a premise is excluded or the checker cannot judge a rule, suppress the old explanation and show “Evidence unavailable”. Never reveal which hidden note was needed.

A report cannot construct a PatchProposal. A separately initiated edit still goes through the current diff, confirmation and stale-write checks. Do not execute downloaded commands, start a Lean process, contact a service or stamp a note from this view.

## Consequences

The plugin can stay usable without a checker. The cost is that a valid remote conclusion can have no visible local explanation. An unsupported result must never be presented as a failed claim.

## Verification

At the recorded revision, engine.json pins v0.16.0 and src/api.ts requires confirmation in applyPatch. Before activation, test a preserved rule with a changed proof, a stale note, an excluded intermediate, a same-name class in another namespace and a missing engine capability. Assert zero network calls and writes during inspection and decline. Removing the section must leave ordinary preview and editing unchanged.
