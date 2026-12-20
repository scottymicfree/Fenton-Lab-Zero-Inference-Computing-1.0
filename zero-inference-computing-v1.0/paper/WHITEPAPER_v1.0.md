# Beyond Model Scaling: Energy-Proportional Orchestration and Zero-Inference Computing
## An Open Consumer-Hardware Benchmarking Protocol

**Fenton Lab Open Research**  
**Release:** 1.0 · **Status:** Protocol release; empirical claims remain unvalidated  
**Date:** 20 December 2026  
**Document type:** Research framework and replication protocol

### Abstract

AI systems are commonly compared using model-centric measures such as tokens per second, throughput, or accelerator energy. Those measures do not, by themselves, describe the energy required to deliver a verified outcome. An application may spend energy on routing, retrieval, cache validation, tool execution, retries, memory movement, host processing, and idle overhead in addition to neural inference. This paper defines **Zero-Inference Computing** as an engineering objective: resolve a request with the least-energy mechanism that can meet declared correctness, quality, latency, and resource constraints, and invoke neural inference only when it is needed.

The contribution is not a claim that caching, deterministic tools, or model routing are new. These are established techniques. The proposed contribution is their integration into a falsifiable, consumer-hardware evaluation protocol that compares four controlled conditions: (A) always-primary baseline, (B) provenance-validated context reuse, (C) selective routing, and (D) combined orchestration. The protocol emphasizes whole-system AC energy measurement, root-request accounting for retries, explicit quality gates, randomized repeated blocks, and publication of positive, null, and negative results.

No new experimental efficiency gain is claimed in this document. The protocol is intended to make such claims independently testable. Biological energy budgets are treated as motivation only, not as a task-matched computing benchmark.

**Keywords:** local AI; energy efficiency; inference routing; semantic caching; KV-cache reuse; reproducible benchmarking; consumer hardware; whole-system energy.

---

## 1. Research question and scope

The central research question is:

> Under a fixed workload and hardware/software envelope, can context reuse, selective routing, or their combination deliver equal-or-better verified task outcomes with lower whole-system energy than an always-primary model baseline?

The unit of evaluation is a **root task**: one user-level request and every operation causally required to complete it, including routing, lookup, validation, model calls, tool execution, retries, escalation, and repair. Failed attempts are not discarded. All energy consumed by those attempts remains charged to the root task.

### 1.1 What Zero-Inference Computing means

Zero-Inference Computing is an architectural objective, not a promise that a system can answer every request without a model. It prioritizes a hierarchy of mechanisms:

1. Deterministic computation and structured tools where the answer is mechanically defined.
2. Exact, provenance-checked reuse where the request and source state match.
3. Semantic reuse only where freshness, permissions, and equivalence can be verified.
4. Lightweight models for suitable, bounded tasks.
5. A primary model for novel reasoning, synthesis, or tasks that exceed lower-tier confidence.
6. Verification and repair, with all associated cost included in the accounting.

A system must escalate when it cannot establish that a lower-cost path is safe. Avoiding inference is not a reason to return an unverified answer.

### 1.2 Claims and non-claims

This paper proposes a testable framework. It does **not** claim that the architecture is universally more efficient, that the brain is directly comparable to an LLM, or that any numerical saving has been demonstrated by Fenton Lab. Results from prior studies motivate measurement choices but are not evidence that this protocol's proposed system will win.

---

## 2. Motivation and related foundations

Energy-proportional computing argues that systems should reduce energy use as useful work falls, rather than remaining inefficient at common operating points (Barroso & Hölzle, 2007). Research on model routing shows that selecting among models can trade cost against quality, but monetary serving-cost reductions are not equivalent to measured wall-plug energy reductions (Ong et al., 2025). Research on brain energy budgets and communication costs offers a biological example of the importance of signaling and communication, but it is not a direct benchmark for digital systems (Attwell & Laughlin, 2001; Levy & Calvert, 2021).

The methodological consequence is straightforward: measure the whole system at the physical power boundary, not just one chip's telemetry. Comparisons of computing-energy measurement methods identify external system-level meters as an important reference against which on-chip sensors and predictive models should be assessed (Fahad et al., 2019). This protocol therefore distinguishes physical wall measurements from component telemetry and modeled estimates.

### 2.1 Biological analogy boundary

The often-cited approximate 12–20 W human-brain energy budget is included only as broad motivation. The brain and an AI workstation differ in substrate, task definition, environmental coupling, reliability requirements, and concurrent functions. The 35-fold communication/computation estimate reported by Levy and Calvert applies to their cortical accounting model; it must not be transferred as a numerical law for GPU memory traffic, agent messaging, or software orchestration. Such transfers are hypotheses requiring separate measurement.

---

## 3. Architecture and hypotheses

The architecture is a hierarchy of increasingly general mechanisms. A request should take the least expensive path that satisfies its correctness and freshness requirements.

### 3.1 Four experimental conditions

| Condition | Configuration | Primary question |
|---|---|---|
| A — Baseline | Primary local LLM for every request; cache and deterministic bypass disabled | What is the reference energy, quality, latency, and memory footprint? |
| B — Context Reuse | Same primary LLM plus provenance-validated cache/context reuse; routing disabled | Does reuse save more energy than lookup, embedding, validation, and repair consume? |
| C — Selective Routing | Deterministic tools/rules and optional lightweight model; primary model remains fallback; response cache disabled | Does avoided primary inference exceed router, misroute, and repair costs? |
| D — Combined | Condition B plus Condition C, with stable session/model policy | Do caching and routing combine, interfere, or increase total cost? |

The primary comparison is A versus B, C, and D. Keep the primary model, model weights, quantization, runtime version, decoding settings, system prompt, task corpus, and machine configuration fixed across conditions. Freeze versions and record hashes before the run.

### 3.2 Secondary ablations

The four-condition comparison is the primary protocol. To improve causal interpretation, report optional ablations separately:

- B1: exact-response cache only.
- B2: semantic cache only.
- B3: KV-prefix reuse only.
- B4: combined context reuse.
- C1: deterministic bypass only.
- C2: lightweight-model routing only.
- C3: deterministic plus lightweight routing.

Do not silently substitute an ablation for a primary condition. Label it clearly.

### 3.3 Five workload strata

Use a versioned task corpus with a declared distribution. The suggested mix is:

| Stratum | Suggested share | Task examples | Required verifier |
|---|---:|---|---|
| S1 — Deterministic | 20% | Arithmetic, unit conversion, date math, parsing, schema validation | Exact result or strict schema |
| S2 — Repeatable factual | 20% | Stable local documentation and FAQ lookups, paraphrase pairs | Ground-truth entity/span match; adversarial near-misses |
| S3 — Repeated context | 20% | Multi-turn extraction or Q&A over a fixed reference | Evidence/rubric check and source-span match |
| S4 — Novel reasoning | 25% | Multi-constraint reasoning, unfamiliar bug diagnosis, code tasks | Hidden tests or blinded rubric |
| S5 — Shifted/stale inputs | 15% | Mutated source documents, changed permissions, updated policy | Must invalidate stale state or safely escalate |

These shares are a recommended benchmark composition, not a universal workload distribution. Report per-stratum results so easy tasks cannot conceal regressions on difficult tasks.

---

## 4. Mathematical accounting

All energy quantities below are measured in joules (J) at the declared system boundary. Equations are expected-value models for planning and interpretation; observed results must come from measured runs.

### 4.1 Outcome-centric metrics

For a batch containing root tasks \(i=1,\ldots,N\), let \(E_i\) be all energy charged to root task \(i\), and let \(s_i\in\{0,1\}\) indicate whether its final answer passes the predeclared verifier.

\[
E_{\mathrm{success}} =
\frac{\sum_{i=1}^{N} E_i}
{\sum_{i=1}^{N} s_i}
\]

If no tasks succeed, report \(E_{\mathrm{success}}\) as undefined and report the zero success count; do not replace it with zero. Also report mean energy per attempted root task:

\[
E_{\mathrm{attempt}} = \frac{1}{N}\sum_{i=1}^{N}E_i
\]

and success rate:

\[
Q = \frac{1}{N}\sum_{i=1}^{N}s_i
\]

The primary energy metric is \(E_{\mathrm{success}}\), but it is valid only alongside a minimum quality gate. A configuration cannot be declared an improvement if it falls below the pre-registered success-rate threshold or violates a critical safety/freshness gate.

### 4.2 Routing break-even model

Let:

- \(E_A\): energy for one task under the always-primary baseline.
- \(r\): fraction of requests routed to a lower-cost path, \(0\le r\le1\).
- \(E_L\): energy of the lower-cost path before repair.
- \(E_R\): routing overhead paid per root request.
- \(p\): failure/misroute probability conditional on being routed.
- \(E_F\): **additional** repair energy for a routed failure, beyond the initial lower-cost attempt.

Then expected energy per attempted root task under routing is:

\[
E_C = E_R + (1-r)E_A + r(E_L+pE_F)
\]

Routing has lower expected energy than baseline when \(E_C<E_A\). For \(rE_F>0\), the break-even failure threshold is:

\[
p < p_{\max} =
\frac{r(E_A-E_L)-E_R}{rE_F}
\]

Interpretation:
- If the numerator is zero or negative, routing cannot save energy under these assumptions, even with zero routed failures.
- If \(p_{\max}\le0\), there is no positive failure tolerance.
- If \(p_{\max}\ge1\), the simplified model predicts energy savings across the full probability range, but quality constraints still apply.
- If repair energy includes the failed attempt, do not add that attempt again in \(E_F\). The definition must be consistent in code and reports.

This model is deliberately simple. Real systems should measure task-stratum-specific energy and repair distributions rather than rely only on a single average.

### 4.3 Validated-cache break-even model

Let:

- \(E_A\): energy of a fresh primary inference.
- \(h\): cache hit rate.
- \(E_Q\): lookup and query-embedding overhead paid per request.
- \(E_V\): validation and serving energy for a candidate hit.
- \(p\): false/stale-hit probability conditional on a hit.
- \(E_F\): additional energy required to detect, invalidate, and repair a false/stale hit.

Then:

\[
E_B = E_Q + (1-h)E_A + h(E_V+pE_F)
\]

The cache has lower expected energy than baseline when:

\[
E_Q < h(E_A-E_V-pE_F)
\]

If \(E_A-E_V-pE_F>0\), the minimum break-even hit rate is:

\[
h_{\min} = \frac{E_Q}{E_A-E_V-pE_F}
\]

If \(E_A-E_V-pE_F\le0\), no hit rate can make this simplified cache path energy-positive. This is the **provenance-insolvency boundary**: validation plus expected false-hit repair costs equal or exceed fresh inference. Even when the energy inequality is satisfied, cache correctness and freshness gates remain mandatory.

### 4.4 Pareto evaluation

Report each condition as a vector, not a single weighted score:

\[
\mathbf{x} = (Q,\ E_{\mathrm{success}},\ L_{50},\ L_{95},\ M_{\mathrm{peak}})
\]

where \(Q\) is success rate, \(L_{50}\) and \(L_{95}\) are median and 95th-percentile end-to-end latency, and \(M_{\mathrm{peak}}\) is peak RAM/VRAM. A candidate dominates another only if it is no worse on every declared objective and strictly better on at least one, with direction correctly defined (higher \(Q\), lower energy/latency/memory).

Use randomized repeated blocks and report uncertainty intervals. Do not call a difference meaningful merely because point estimates differ. Pre-register the minimum meaningful improvement and quality non-inferiority margin before testing. At minimum, show per-condition block results, 95% confidence intervals, and per-stratum results. With few blocks, identify intervals as exploratory and avoid overstating statistical certainty.

---

## 5. Experimental procedure

### 5.1 Freeze the environment

Record and hold constant:
- CPU, GPU, RAM, storage, motherboard/laptop model, PSU/charger.
- OS edition/build, native Windows versus WSL2, power mode, and relevant power-throttling settings.
- Inference runtime and exact version/commit.
- Primary and lightweight model identifiers, file hashes, quantization, context size, temperature, seed, and decoding parameters.
- Router/cache code commit, configuration, thresholds, TTL, invalidation policy, and embedding model.
- Task-suite version and SHA-256 hash.
- Ambient temperature range and all devices inside the electrical measurement boundary.

Do not change model weights or prompts between A–D. If an unavoidable change occurs, stop, document it, and restart the affected block.

### 5.2 Randomization, repetitions, and warm-up

Use at least five complete blocks as an initial minimum, rotating condition order across blocks. Example orders:

| Block | Order |
|---|---|
| 1 | A → B → C → D |
| 2 | B → D → A → C |
| 3 | C → A → D → B |
| 4 | D → C → B → A |
| 5 | A → C → B → D |

Randomize task order within each block using a recorded seed. Warm the runtime using a separate, excluded warm-up set. Declare cache state at the start of each condition: cold, pre-populated, or carried over. The primary protocol should begin each condition from a reproducible state; do not let one condition inherit unreported warm state from another.

Run enough tasks to stabilize batch-level energy measurements. A suggested starting target is 100–200 tasks per condition per block, adjusted for runtime and feasibility. If a smaller sample is used, report it as a pilot and avoid broad generalization.

### 5.3 Failure and retry accounting

Assign each root task a stable `root_request_id`. Every router decision, cache lookup, model call, tool call, verification, retry, escalation, and repair must be recorded as an execution span linked to that root ID. Charge all measured energy and latency from all spans to the root task. Preserve failures, timeouts, OOM events, stale hits, and schema errors. Do not delete or silently rerun failed observations.

### 5.4 Quality verification

Define the verifier before running the experiment. Use exact checks for deterministic tasks, hidden tests for code, and blinded rubrics with evidence requirements for open-ended tasks. Keep evaluation labels independent of the system under test where practical. Record verifier version and corpus hash. Report both overall success rate and each stratum's success rate.

---

## 6. Instrumentation and energy boundaries

### 6.1 Measurement tiers

| Tier | Method | Permitted claims |
|---|---|---|
| A — Calibrated wall measurement | Calibrated AC power analyzer at the workstation/laptop power boundary; synchronized component telemetry for diagnostics | Whole-system wall energy, within instrument accuracy and stated integration method |
| B — Builder wall measurement | Local-API smart plug or inline meter on the computer/charger only; synchronized component telemetry | Whole-system batch energy, with meter model, accuracy, sampling interval, and limitations reported |
| C — Telemetry-only | RAPL/NVML or runtime counters without a physical wall meter | Component telemetry only; **wall energy is unmeasured** |

Never convert component telemetry into wall-plug joules using an assumed constant multiplier. Report RAPL/NVML separately as diagnostic measurements, not as substitutes for AC wall energy.

### 6.2 Batch measurement rule

A meter sampling at 1 Hz cannot reliably attribute millisecond-scale energy to individual requests without a separately validated attribution method. Therefore, for Tier B, integrate energy over sufficiently long, synchronized batches (recommended minimum 60 seconds per measured batch where practical). Report batch gross energy, baseline/idle measurement, net energy if idle subtraction is used, and the subtraction method. Do not present a per-request wall-joule figure as directly measured when it was allocated from a batch total; label it as an allocation/estimate.

### 6.3 Physical boundary

The meter should include only the computer under test (desktop tower or laptop charger). Exclude monitors, speakers, lights, docks, and unrelated devices unless the study explicitly defines a broader boundary. For laptops, report battery state and charging behavior; avoid mixing battery discharge with wall input. State whether gross energy or idle-subtracted energy is primary. Always publish both where available.

### 6.4 Idle and OS confounders

Record a stable idle trace before and after each block. Document Windows Update, indexing, cloud sync, scheduled scans, background applications, power mode, thermal throttling, and swap/pagefile activity. Prefer a clean, reproducible environment; do not disable security controls without a documented, justified protocol. If the machine is not stable, flag the block rather than hiding the variation.

---

## 7. Falsification criteria and failure modes

The orchestration hypothesis is not supported for a given workload/hardware envelope if B, C, or D fails to improve whole-system energy per successful task beyond the pre-registered noise/meaningful-effect threshold, or if it violates the quality gate. A null or negative result is a valid result.

Report at least:
1. False semantic-cache hits and stale responses.
2. Misroutes and un-escalated errors.
3. Repair-loop count, energy, and latency.
4. KV-prefix invalidations caused by model switching.
5. OOM, swap, thermal-throttling, and timeout events.
6. Idle-floor dominance and measurement instability.
7. Any difference between wall energy and component telemetry.
8. Any task stratum where quality regresses.

Potential failure mechanisms include repair-loop amplification, cache verification costs exceeding recomputation, high idle power dominating sporadic workloads, model residency causing memory pressure, and routers conservatively sending nearly all work to the primary model. These are testable failure modes, not reasons to exclude a result.

---

## 8. Community replication standard

Every public replication should publish a lightweight repository or archive containing:

1. **Hardware and electrical-boundary manifest** — hardware, OS, runtime, meter, boundary, and instrumentation tier.
2. **Raw execution logs** — one JSONL record per execution span, including failed attempts and retries.
3. **Replication report** — the six-part summary below.
4. **Reproducibility metadata** — code commit, task-suite version/hash, model identifiers/hashes where licensing permits, configuration, random seeds, and verifier version.
5. **Privacy and licensing statement** — confirm that logs contain no private user data, secrets, or unauthorized proprietary material.

### 8.1 Six-part replication report

1. **Primary result:** positive, null, or negative; specify which conditions beat or failed to beat A.
2. **Reproduction identity:** repository/archive, exact commit, task-suite hash, model/runtime versions, and seeds.
3. **Instrumentation:** tier, meter, accuracy, sampling rate, electrical boundary, idle trace, and OS controls.
4. **Metrics and uncertainty:** success, energy, latency, memory, per-stratum results, and 95% intervals.
5. **Failure audit:** cache errors, misroutes, repairs, retries, OOM, swap, thermal events, and timeouts.
6. **Limitations:** what this replication does not establish, including hardware scope and generalizability.

### 8.2 Contribution principles

- Positive, null, and negative results have equal standing.
- No result is described as independently replicated until the raw evidence and protocol deviations have been reviewed.
- Do not pool results across hardware classes without stratification.
- Do not expose private prompts, personal data, credentials, private source code, or confidential logs.
- Report deviations before interpreting results.
- Do not claim that a result proves biological equivalence or universal energy savings.

---

## 9. Limitations and next work

This protocol does not supply a finished benchmark harness or validated task corpus. The included starter kit provides schemas and templates, not a turnkey instrument driver. The first implementation milestone is a minimal Windows runner that executes A–D, preserves root-task lineage, records verifier outcomes, integrates batch meter readings, and emits the JSONL schema. The second milestone is independent replication across multiple hardware tiers.

The protocol's conclusions will remain bounded by the tested models, tasks, hardware, operating systems, meters, and orchestration policies. A result on one desktop does not establish a universal property of AI systems.

---

## 10. Conclusion

Zero-Inference Computing asks whether an AI application can deliver the same verified outcome with less whole-system energy by choosing a cheaper valid mechanism before invoking a model. The proposal is testable, but the answer is empirical. A fair test must account for the complete task lifecycle, including validation and repair, enforce quality gates, measure at a declared physical boundary, and publish failures as well as successes.

Fenton Lab invites independent developers and researchers to reproduce, challenge, and improve this protocol. The objective is not to confirm a predetermined efficiency claim. It is to find out where orchestration helps, where it does not, and why.

---

## References

The original working bibliography contained a large mixed-quality list, duplicate entries, incomplete metadata, and at least one unresolved URL. This release replaces that list with a smaller set of traceable foundational references directly used in the revised text. Additional sources should be added only after bibliographic metadata and the specific supported claim have been checked.

1. Attwell, D., & Laughlin, S. B. (2001). An energy budget for signaling in the grey matter of the brain. *Journal of Cerebral Blood Flow & Metabolism, 21*(10), 1133–1145. https://doi.org/10.1097/00004647-200110000-00001
2. Barroso, L. A., & Hölzle, U. (2007). The case for energy-proportional computing. *Computer, 40*(12), 33–37. https://doi.org/10.1109/MC.2007.443
3. Fahad, M., Shahid, A., Manumachu, R. R., & Lastovetsky, A. (2019). A comparative study of methods for measurement of energy of computing. *Energies, 12*(11), 2204. https://doi.org/10.3390/en12112204
4. Levy, W. B., & Calvert, V. G. (2021). Communication consumes 35 times more energy than computation in the human cortex, but both costs are needed to predict synapse number. *Proceedings of the National Academy of Sciences, 118*(18), e2008173118. https://doi.org/10.1073/pnas.2008173118
5. Ong, I., Almahairi, A., Wu, V., Chiang, W.-L., Wu, T., Gonzalez, J. E., Kadous, M., & Stoica, I. (2025). RouteLLM: Learning to route LLMs from preference data. *International Conference on Learning Representations (ICLR 2025).* https://proceedings.iclr.cc/paper_files/paper/2025/hash/5503a7c69d48a2f86fc00b3dc09de686-Abstract-Conference.html

**Reference scope note:** These references support the limited background statements made in this release. They do not validate the proposed four-condition protocol or establish energy savings from Zero-Inference Computing.
