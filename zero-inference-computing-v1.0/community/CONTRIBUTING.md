# Contributing to Zero-Inference Computing

Thank you for helping test the protocol. The project welcomes independent reproduction, criticism, implementation work, and negative results.

## Ways to participate
- Observer: review the paper and raise methodological issues.
- Tester: run one or more conditions and submit a replication report.
- Contributor: improve schemas, task verifiers, analysis tooling, or the benchmark runner.

## Before submitting
1. Read the v1.0 paper and starter-kit README.
2. Open an issue or discussion describing your hardware and intended scope.
3. Freeze your task corpus, model/runtime versions, verifier, and configuration.
4. Use the provided schemas and preserve all failures/retries.
5. Do not upload private user data, secrets, private prompts, or proprietary source code.
6. Submit a report that follows the six-part template.

## Evidence and claims
- Label the result positive, null, negative, or inconclusive.
- Include exact commit IDs and SHA-256 hashes.
- Include raw, privacy-scrubbed execution-span JSONL and batch meter readings.
- Report instrumentation tier. Tier C is component telemetry only; wall energy must be marked unmeasured.
- State protocol deviations and uncertainty.
- Do not claim independent validation until a reviewer has checked the submitted artifacts.
- Do not extrapolate one machine's result to all consumer hardware.

## Pull requests
Keep changes narrow. Include tests for code/schema changes, update documentation, and explain whether a change affects comparability with v1.0. Changes to core protocol semantics require a versioned proposal and review rather than silently changing the frozen release.

## Licensing
By contributing, you agree that your contribution is submitted under the repository's declared license. Do not submit material you do not have permission to share.
