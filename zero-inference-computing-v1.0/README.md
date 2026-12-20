# Fenton Lab — Zero-Inference Computing v1.0

Open research protocol and community replication starter kit.

## Release status
**Protocol release 1.0 — 20 December 2026.** This release freezes the research question, four-condition protocol, measurement rules, equations, and reporting standard. It does **not** claim experimental validation or publish benchmark results.

## Contents
- `paper/WHITEPAPER_v1.0.md` — revised paper.
- `paper/WHITEPAPER_v1.0.pdf` — typeset reading copy.
- `starter-kit/README.md` — how to begin a replication.
- `starter-kit/schemas/` — hardware manifest, run configuration, and JSONL event schemas.
- `starter-kit/templates/` — report and experiment log templates.
- `starter-kit/task-suite/` — starter task examples and corpus manifest.
- `community/CONTRIBUTING.md` — contribution and review rules.
- `community/CODE_OF_CONDUCT.md` — community expectations.
- `CHANGELOG.md` — release notes.

## Reproduce the protocol
1. Read the paper, especially Sections 3–8.
2. Copy the hardware manifest and run configuration templates.
3. Freeze hardware/software/model/task-suite versions and compute hashes.
4. Run a pilot to check the meter boundary, verifier, logging, and memory feasibility.
5. Run the four conditions in randomized blocks.
6. Preserve every failure and retry under the same `root_request_id`.
7. Submit the six-part replication report with logs and limitations.

## Important measurement rule
Tier A/B physical meters measure whole-system energy at the declared AC boundary. Tier C component telemetry is **not** wall-plug energy. With 1 Hz meters, use synchronized batch windows and do not claim directly measured per-request joules unless attribution has been independently validated.

## Citation
See `paper/WHITEPAPER_v1.0.md` References. Cite this release as:

Fenton Lab. (2026). *Beyond Model Scaling: Energy-Proportional Orchestration and Zero-Inference Computing: An Open Consumer-Hardware Benchmarking Protocol* (Version 1.0). Fenton Lab Open Research.

## License
The written protocol and templates are released under CC BY 4.0 unless a file states otherwise. This license does not grant rights to third-party model weights, datasets, software, or trademarks. The task examples are illustrative; verify any third-party licensing before redistribution.
