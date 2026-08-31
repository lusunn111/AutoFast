<div align="center">

<img src="assets/vision-hero.png" alt="AutoFast vision: automated and community-driven inference acceleration across model families, workloads, runtimes, and hardware" width="100%" />

# AutoFast

### Toward open, deployable, and continuously improving infrastructure for AI inference acceleration

[简体中文](README_ZH.md) · **English**

![Status](https://img.shields.io/badge/status-vision%20stage-6f42c1)
![Focus](https://img.shields.io/badge/focus-inference%20acceleration-0969da)
![Community](https://img.shields.io/badge/community-open%20by%20design-1a7f37)

</div>

> [!IMPORTANT]
> **AutoFast is currently a public vision, not a released system.** The project name is a working name. Its architecture, product form, governance, package namespaces, and license are intentionally not frozen yet.

## Vision

AI inference acceleration is becoming too important, too diverse, and too fast-moving to remain a collection of one-off expert efforts.

Today, a new model often triggers the same expensive process: understand unfamiliar code, reconstruct its workload, profile a particular deployment, guess the bottleneck, search for relevant methods, adapt them manually, and rebuild the verification pipeline. The result is usually tied to one model, one runtime, one hardware target, or one paper.

We believe this process should become shared infrastructure.

**AutoFast aims to make inference acceleration analyzable, explorable, verifiable, deployable, and cumulative across model families, workloads, runtimes, and hardware.**

In the long run, a user should be able to provide:

```text
model + representative workload + target hardware + deployment constraints
```

and receive:

```text
performance diagnosis + validated optimization plan + deployable artifact + reproducible evidence
```

The system should not merely produce a faster benchmark number. It should explain why a workload is slow, which methods are applicable, what trade-offs they introduce, whether multiple methods can be combined, and whether the final result remains correct and useful under realistic conditions.

> **Submit a workload. Analyze with evidence. Explore automatically. Verify rigorously. Ship reproducibly. Learn for the next model.**

## The AutoFast thesis

AutoFast is built around several beliefs.

### 1. A model is not enough; acceleration begins with a workload

The same model may behave very differently under interactive, batched, streaming, multimodal, sparse, temporal, edge, cloud, or closed-loop workloads. An optimization case should therefore include representative inputs, objectives, constraints, software, hardware, and evaluation protocols rather than only a checkpoint.

### 2. Optimization methods should become executable knowledge

Useful acceleration knowledge is currently scattered across papers, repositories, configuration files, benchmarks, and individual experience. We want methods to become reusable and machine-usable: explicit about applicability, measurements, transformations, search spaces, compatibility, verification, and rollback.

An optimization skill is one possible representation of this knowledge, but AutoFast is not merely an agent skill library. The larger goal is to support the entire path from a new workload to a validated deployment.

### 3. An optimization agent should act like a systems researcher, not an oracle

An agent may inspect evidence, form bottleneck hypotheses, call analysis tools, select and combine known methods, generate candidate changes, run experiments, and revise its plan after failures.

But the agent must not decide that its own optimization succeeded. **Measurements provide evidence; controlled experiments provide comparison; verifiers and task metrics provide the verdict.**

### 4. Verification is part of acceleration

A speedup without correctness, quality, robustness, or service-level evidence is incomplete. Different model families require different notions of validity, but every accepted optimization should state what was preserved, what changed, and under which conditions the result holds.

### 5. Every experiment should improve the shared system

Successful configurations, negative results, incompatibilities, failure boundaries, hardware behavior, and reproducible traces can all reduce the cost of optimizing the next workload. The long-term asset is not only code; it is structured evidence about what works, where, and why.

## A north-star experience, not a frozen architecture

AutoFast may eventually include model and workload entry points, analyzers, profilers, perturbation tools, benchmark protocols, optimization agents, executable methods, runtime and hardware adapters, experiment stores, deployment artifacts, and community registries.

It may take the form of a local toolchain, a compiler-like layer, a runtime, an agentic system, a hosted community service, or a combination of them. We are deliberately not selecting one final architecture before the first concrete workloads teach us what the common abstractions should be.

What should remain stable is the intended experience:

```text
submit
  ↓
understand and measure
  ↓
form hypotheses
  ↓
explore and compose optimizations
  ↓
verify under realistic constraints
  ↓
export a reproducible deployment
  ↓
turn evidence into reusable knowledge
```

## One umbrella, one active vertical

We are intentionally starting with only two repositories.

| Repository | Role | Status |
| --- | --- | --- |
| **[AutoFast](https://github.com/lusunn111/AutoFast)** | Umbrella vision, shared principles, community entry point, and future common foundations | Vision stage |
| **[Embodied-AutoFast](https://github.com/lusunn111/Embodied-AutoFast)** | The first focused track: automated, closed-loop-aware acceleration for embodied inference | Vision stage |

Model families such as mixture-of-experts models, vision-language models, MoT, and other emerging workloads may later motivate focused tracks. They are directions to investigate, not repositories or commitments today.

The umbrella project should earn shared abstractions from real vertical work. The vertical project should inherit only the abstractions that prove useful. This avoids building a broad but empty framework and avoids trapping the general vision inside one domain.

## A community that executes

AutoFast should become a shared experimental network, not only a forum, paper list, or leaderboard.

In this vision:

- a model or workload contribution becomes a reproducible optimization case;
- a performance issue becomes a benchmark and diagnosis target;
- an analysis tool becomes a reusable measurement capability;
- an optimization paper becomes an executable and verifiable method;
- a runtime or hardware contribution becomes an adapter with declared capabilities;
- a failed experiment becomes evidence that others can query and reproduce;
- a pull request is evaluated across correctness, performance, quality, robustness, and reproducibility.

Continuous integration and delivery are therefore part of the research system rather than repository decoration. As executable components emerge, issues and pull requests should connect to workload manifests, automated experiments, regression matrices, evidence reports, staged capability maturity, review, and release artifacts.

## Self-improvement with guardrails

Self-improvement must not mean that an agent can rewrite the core system and merge unverified code.

We envision a governed loop:

```text
new workload or failure
        ↓
evidence collection and hypothesis generation
        ↓
candidate optimization, tool, or reusable method
        ↓
automated experiments and regression checks
        ↓
review and reproducibility audit
        ↓
experimental capability
        ↓
cross-workload and cross-hardware validation
        ↓
stable capability
```

Agents may increasingly help generate experiments, patches, issues, and pull requests. Promotion into the trusted system must continue to depend on evidence, reproducibility, safety boundaries, and community review.

## What success would look like

We will know AutoFast is working when:

- a new workload can enter without rebuilding the entire profiling and evaluation process;
- methods developed for one model can be tested on another through common interfaces;
- optimization claims include reproducible evidence and explicit validity boundaries;
- users receive deployment artifacts they can inspect, compare, reproduce, and roll back;
- negative results and incompatibilities are preserved as useful system knowledge;
- each contributed workload makes future exploration more efficient;
- AutoFast becomes a natural first stop when someone asks, “Why is this model slow on my system, and what is the best validated way to accelerate it?”

## Principles

1. **Evidence before automation.** Agents reason over measurements and experiments.
2. **End-to-end validity before isolated speedups.** A faster component is useful only if the workload remains correct and valuable.
3. **Deployment before demos.** Successful exploration should produce inspectable and reproducible artifacts.
4. **Composable knowledge before isolated tricks.** Methods must declare applicability, trade-offs, interactions, and failure boundaries.
5. **Open interfaces before a closed monolith.** Models, methods, runtimes, and hardware should evolve independently.
6. **Safe evolution before uncontrolled self-modification.** Automated proposals require verification and review.
7. **Community evidence before leaderboard theater.** Reproducibility and negative results matter alongside headline speedups.

## Ecosystem signals

AutoFast is motivated by a broader transition across inference systems, model ecosystems, embodied intelligence, and autonomous optimization. The projects below are not direct competitors and this is not an exhaustive survey; they demonstrate that high-quality infrastructure can become a durable entry point for an entire research and engineering community.

| Area | Representative project | GitHub stars* | Signal |
| --- | --- | ---: | --- |
| General AI inference | [vLLM](https://github.com/vllm-project/vllm) | 90.6k | Inference infrastructure can become a default interface for a model ecosystem. |
| Robot learning | [LeRobot](https://github.com/huggingface/lerobot) | 27.1k | Shared model, data, training, and hardware interfaces can mobilize a broad community. |
| Open embodied models | [OpenVLA](https://github.com/openvla/openvla) | 6.9k | Reproducible model access creates demand for deployment and acceleration tooling. |
| Embodied and agentic RL | [RLinf](https://github.com/RLinf/RLinf) | 4.7k | Learning workflows are becoming first-class systems problems. |
| Autonomous optimization | [Hyperloom](https://github.com/AMD-AGI/Hyperloom) | 168 | Profiling, diagnosis, transformation, and verification are beginning to form agentic loops. |

<sub>* Rounded GitHub API snapshot collected on 2026-09-01. Stars are volatile community signals, not technical rankings.</sub>

Other projects shaping the landscape include [FlagOS](https://github.com/flagos-ai), [SGLang](https://github.com/sgl-project/sglang), [Apache TVM](https://github.com/apache/tvm), [Triton](https://github.com/triton-lang/triton), and [RoboNix](https://github.com/syswonder/robonix).

## Initial repository layout

```text
core/             # Shared optimization concepts and orchestration
analyzers/        # Model and workload analysis
candidates/       # Paper-derived methods awaiting validation
methods/          # Reusable optimization methods
agent/            # Optimization planning and exploration
runners/          # Local, container, and remote execution
verifiers/        # Correctness, quality, and performance validation
evidence/         # Reproducible positive and negative results
exporters/        # Deployment and report export
registry/         # Workload, method, and evidence indexes
schemas/          # Shared machine-readable specifications
examples/         # Minimal examples
docs/             # Design and user documentation
tests/            # Future tests
```

These directories currently define project boundaries only. They intentionally contain no implementation while the interfaces remain under discussion.

Methods summarized from papers should enter `candidates/` first. Only reproducibly validated capabilities should move into `methods/`, while both successful and failed validation results should remain in `evidence/` with their applicable models, workloads, runtimes, and hardware.

## Current status

This first public release is intentionally a vision document.

We have not fixed the final architecture, repository layout, capability taxonomy, governance model, package name, or long-term product form. Before implementing a large stack, we want to define the problem with model authors, systems researchers, deployment engineers, hardware teams, and open-source maintainers.

The immediate questions are:

- What should count as a successful inference acceleration result?
- What evidence must accompany an optimization claim?
- What can genuinely be shared across model families, workloads, hardware, and runtimes?
- How should optimization knowledge be represented so that both people and agents can use it?
- How can an open system improve continuously without sacrificing reproducibility or trust?

If this direction resonates with you, [open an issue](https://github.com/lusunn111/AutoFast/issues/new) with a workload, bottleneck, method, failed attempt, deployment story, or criticism. At this stage, a precise disagreement is as useful as a feature proposal.

---

<div align="center">

**We are not trying to publish another collection of acceleration tricks. We want to make inference acceleration a shared, automated, verifiable, deployable, and continuously improving discipline.**

</div>
