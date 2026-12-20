# Fenton Lab — Zero-Inference Computing

### Beyond Model Scaling: Building More Efficient AI Systems Through Energy-Proportional Orchestration

**Research Protocol v1.0 | Open Research Initiative | December 2026**

[Research Paper](paper/WHITEPAPER_v1.0.pdf) · [Replication Guide](starter-kit/README.md) · [Contributing](community/CONTRIBUTING.md) · [Report an Issue](../../issues)

---

## About the Project

What if the next major improvement in AI efficiency doesn't come from making models larger, but from making unnecessary inference disappear?

**Zero-Inference Computing** is an open research initiative investigating how AI systems can reduce unnecessary neural computation through intelligent orchestration, deterministic execution, validated context reuse, and selective model routing.

Traditional AI applications frequently invoke large language models even when a request could be resolved through a deterministic operation, previously verified information, or a smaller specialized model.

We believe this creates an important systems-level research question:

> Can an AI system deliver the same or better verified results while consuming less total energy by intelligently deciding when neural inference is actually necessary?

Fenton Lab is developing an experimental framework to investigate that question across real-world consumer hardware.

This is an invitation to test the hypothesis, challenge the methodology, and contribute independent evidence.

## Core Research Principle

**Optimize the energy required to produce a verified successful outcome, not simply the energy required to generate tokens.**

The research considers the complete execution lifecycle:

- Request processing and routing.
- Deterministic tools and computation.
- Context retrieval and reuse.
- Model inference.
- Verification and validation.
- Retries, escalation, and error recovery.
- Memory movement and system overhead.
- Whole-system electrical consumption.

Avoiding inference is only beneficial when correctness, reliability, and overall system efficiency are maintained.

## The Four Experimental Conditions

The v1.0 protocol establishes four controlled conditions.

| Condition | Experimental configuration |
|---|---|
| A — Baseline | Primary LLM handles every request. |
| B — Context Reuse | Provenance-validated context and cache reuse. |
| C — Selective Routing | Deterministic execution and selective model invocation. |
| D — Combined | Context reuse and selective routing together. |

Each condition is evaluated against the same frozen workload, hardware, primary model, and verification criteria.

The purpose is to identify where orchestration improves efficiency, where it introduces additional overhead, and where it fails.

## What We Measure

The research evaluates multiple dimensions rather than relying on a single efficiency score.

- **Energy:** Whole-system joules per verified successful task.
- **Accuracy:** Successful completion against predefined verification criteria.
- **Latency:** End-to-end completion time, including retries.
- **Memory:** Peak RAM, VRAM, and swap usage.
- **Reliability:** Cache correctness, routing decisions, escalation, and recovery.
- **Measurement integrity:** Physical wall-power measurements versus component-level telemetry.

The framework distinguishes physical electrical measurements from software-reported hardware telemetry.

This distinction is essential when evaluating real energy consumption.

## Open Replication Program

We invite independent developers, AI researchers, hardware enthusiasts, and local-model builders to participate.

You do not need an expensive workstation or a laboratory environment to contribute.

The protocol supports three instrumentation levels:

| Tier | Instrumentation | Contribution |
|---|---|---|
| A | Calibrated physical power measurement | Whole-system energy evaluation |
| B | Consumer smart meter with local telemetry | Batch-level energy evaluation |
| C | CPU/GPU component telemetry | Performance and diagnostic evaluation; wall energy remains unmeasured |

Contributors can participate by reviewing the methodology, running experiments, submitting results, or improving the benchmark framework.

### What We Want to Discover

- Does context reuse genuinely reduce total energy?
- When does selective model routing outperform always-primary inference?
- Does combining caching and routing produce additional benefits?
- How much energy is consumed by verification and repair?
- When does orchestration overhead outweigh its benefits?
- How do results change across different hardware configurations?

We welcome results that challenge the original hypothesis.

**Positive, null, and negative findings are equally valuable.**

## Repository Structure

```text
Fenton-Lab-Zero-Inference-Computing-1.0/
│
├── README.md
│
├── paper/
│   ├── WHITEPAPER_v1.0.md
│   └── WHITEPAPER_v1.0.pdf
│
├── starter-kit/
│   ├── README.md
│   ├── schemas/
│   ├── templates/
│   └── task-suite/
│
├── community/
│   ├── CONTRIBUTING.md
│   └── CODE_OF_CONDUCT.md
│
├── CHANGELOG.md
└── SHA256SUMS.txt
```

## Getting Started

### 1. Read the Research

Start with the [Zero-Inference Computing v1.0 paper](paper/WHITEPAPER_v1.0.pdf).

Understand the four experimental conditions, mathematical models, instrumentation requirements, and falsification criteria.

### 2. Prepare Your Hardware Manifest

Document your CPU, GPU, RAM, operating system, inference runtime, models, and measurement equipment.

Use the provided hardware manifest template.

### 3. Configure Your Experiment

Select your task suite, freeze your model configuration, establish verification criteria, and record your experiment settings.

### 4. Run the Experiments

Execute Conditions A, B, C, and D using the prescribed randomized blocks.

Preserve failures, retries, timeouts, and escalation events.

### 5. Publish Your Findings

Submit your replication report, configuration, task-suite hash, and privacy-scrubbed execution logs.

See [CONTRIBUTING.md](community/CONTRIBUTING.md).

## Research Integrity

This project distinguishes between architectural proposals, analytical models, experimental observations, and independently reproduced findings.

**Version 1.0 is a research protocol release.**

It establishes the research framework and standardized replication methodology. It does not claim that Zero-Inference Computing has already demonstrated superior energy efficiency through completed experiments.

All future performance and energy claims must be supported by reproducible measurements.

We will not exclude negative results, conceal measurement limitations, or treat component telemetry as physical wall-power evidence.

## Research Roadmap

| Stage | Objective |
|---|---|
| 1. Protocol | Publish and freeze the v1.0 research framework. |
| 2. Benchmarking | Build an executable four-condition benchmark harness. |
| 3. Initial validation | Test the protocol on Fenton Lab hardware. |
| 4. Community replication | Invite independent developers to reproduce the experiments. |
| 5. Comparative analysis | Evaluate results across hardware and workload categories. |
| 6. Research evolution | Publish subsequent protocol revisions and findings. |

## Join the Research

We are looking for people who want to help investigate a different approach to AI efficiency.

Whether you build local AI systems, develop inference engines, work on model routing, experiment with consumer GPUs, or research computing energy, your perspective is welcome.

You can contribute by:

- Reviewing the research methodology.
- Running independent experiments.
- Building benchmark tooling.
- Improving task verification.
- Identifying weaknesses in the mathematical models.
- Submitting positive or negative replication results.

**Don't just take our word for it. Help us test it.**

## About Fenton Lab

**Fenton Lab** is an independent software engineering and AI research initiative focused on local-first AI systems, autonomous agents, evidence-driven computing, and human-controlled autonomy.

Zero-Inference Computing is part of our broader interest in building AI systems that are more efficient, transparent, reproducible, and accountable.

Website: https://fentonlabai.com

GitHub: https://github.com/scottymicfree

---

### Publication and Versioning

- Project: Fenton Lab — Zero-Inference Computing
- Protocol: 1.0
- Release date: December 20, 2026
- Release type: Open research protocol
- Experimental status: Awaiting independent validation
- License: CC BY 4.0 for the research text and templates, subject to individual file notices.

Future revisions will preserve version history and document changes to experimental methodology.

**Research is not about proving that an idea works. It's about building a way to find out.**
