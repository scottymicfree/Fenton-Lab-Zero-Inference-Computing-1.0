# Replication Starter Kit

This is a protocol and template kit, not a turnkey benchmark runner or meter driver.

## Before you run
- Read the paper Sections 3–8.
- Complete `schemas/hardware_manifest.schema.json` using `templates/hardware_manifest.example.json`.
- Complete `schemas/run_config.schema.json` using `templates/run_config.example.json`.
- Record exact commits, model identifiers/hashes, task-suite hash, verifier version, and random seeds.
- Confirm the physical meter measures only the machine under test.
- Run a short pilot and verify logs include failed attempts, retries, and escalations.

## Conditions
A: primary model on every task; cache and deterministic bypass disabled.  
B: A plus provenance-validated context reuse; routing disabled.  
C: deterministic and/or lightweight route with primary fallback; response cache disabled.  
D: B plus C; keep session/model-switch policy fixed and logged.

## Files
- `schemas/`: JSON Schemas for manifest, configuration, and execution-span records.
- `templates/`: example configuration, manifest, CSV block log, and report outline.
- `task-suite/`: small illustrative tasks and a manifest. Replace or extend only with a versioned, hashed corpus and documented verifiers.

## Energy accounting
Record meter readings per synchronized batch. If you allocate batch energy to individual requests, label the allocation method and uncertainty; do not call it directly measured per-request wall energy. Tier C wall energy must be null/unmeasured.
