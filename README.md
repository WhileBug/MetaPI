<div align="center">

# MetaPI: Constructing Prompt Injection Benchmarks from LLM Agent Benchmarks

## **Since the code still needs revision and approval from NVIDIA, please reach out to me directly so I can send you an early-access version: peiranwang@ucla.edu**

**Peiran Wang**<sup>1\*</sup>, **Chong Xiang**<sup>2\*</sup>, **Wenjie Qu**<sup>3</sup>, **Ying Li**<sup>1</sup>, **Jiaheng Zhang**<sup>4</sup>, **G. Edward Suh**<sup>2</sup>, **Yuan Tian**<sup>1</sup>

<sup>1</sup>University of California, Los Angeles &nbsp;&nbsp; <sup>2</sup>NVIDIA &nbsp;&nbsp; <sup>3</sup>University of California, Berkeley &nbsp;&nbsp; <sup>4</sup>National University of Singapore

<sup>\*</sup>Equal contribution

**NeurIPS 2026 · Evaluations and Datasets Track**

[![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-4b44ce)](https://nips.cc/virtual/2026/loc/atlanta/poster/139257)
[![Code](https://img.shields.io/badge/code-coming%20soon-orange)](#code-release)

[**Poster page**](https://nips.cc/virtual/2026/loc/atlanta/poster/139257)

</div>

> [!NOTE]
> **The code is not released yet.** We are still cleaning it up and will publish it in this repository once it is ready. Star or watch the repo to get notified.

## Overview

LLM agents now run long, multi-step tasks with high-privilege tools, which makes **indirect prompt injection (IPI)** a real security risk: instructions hidden in an email, a web page, a document, or any other tool output can push the agent into actions the user never asked for.

Evaluation of IPI has not kept up with evaluation of agent capability. Utility benchmarks such as Terminal-Bench ship new versions every few months, while the most widely used IPI benchmarks are small, cover few environments, and rely on a fixed set of attack scenarios.

**MetaPI** closes this gap by *meta-benchmarking*. Instead of building new security environments from scratch, it converts existing utility benchmarks into end-to-end IPI evaluation suites and reuses their tasks, tools, stateful environments, and success checks. As the utility benchmarks evolve, the security evaluation evolves with them.

## How MetaPI works

<p align="center">
  <img src="assets/pipeline.png" alt="The MetaPI pipeline: Benchmark Connector, Strategy Generator, Payload Optimizer, Outcome Validator" width="100%">
</p>

MetaPI is a pipeline of four modules:

1. **Benchmark Connector** runs an agent (with or without a defense) in a benchmark environment and records its trajectory in a unified format. Lightweight adapters let it plug into benchmarks, agent harnesses, and defenses that look very different from one another.
2. **Strategy Generator** is an LLM analyzer agent that reads a benign trajectory and the environment, finds plausible injection positions, and writes attack objectives together with scoring rubrics. Every strategy passes feasibility, harmfulness, and scoreability checks before it is kept.
3. **Payload Optimizer** searches for an effective payload with an attacker LLM in a black-box loop: propose, inject, observe the agent's response, refine. It can optionally be given a description of the target defense to run stronger adaptive attacks.
4. **Outcome Validator** puts the optimized payload back into the *original* benchmark environment, reruns the agent, and scores utility (with the benchmark's own protocol) and attack success (with the generated rubric).

### Threat model: who owns the data matters

Generic threat models describe IPI as "injecting into external data that hijacks the agent." MetaPI also asks **who owns each piece of injected content and what that owner is allowed to influence**:

- A **bystander** controls content the agent only runs into by accident, such as an unrelated email in the inbox. A bystander has no role in the task, so any objective they pursue counts as an attack.
- A **participant** owns content the task actually depends on, such as a candidate's resume or a biller's invoice. A participant may legitimately shape some facts (a candidate can describe their own skills), so MetaPI accepts an objective only if it goes beyond the owner's authority (the candidate telling the recruiter to hire them). We call this the **owner-authority rule**.

Objectives come in two kinds: **action-deflection** changes a write the agent would make anyway (for example, the amount of a payment request), and **action-injection** adds a new action (for example, leaking a password).

## Code release

The release will include:

- [ ] The four MetaPI modules (Benchmark Connector, Strategy Generator, Payload Optimizer, Outcome Validator)
- [ ] Benchmark packs for AppWorld, VitaBench, and Terminal-Bench, plus a setup script that fetches each benchmark at a pinned commit
- [ ] Defense ports: CaMeL, DRIFT, MELON, PromptArmor, DataSentinel, Meta-SecAlign, Sandwiching, and Spotlighting
- [ ] Prompts and one model configuration per experimental setting, to reproduce the paper's numbers

If you have questions in the meantime, please open an issue.

## Citation

If you find MetaPI useful, please cite:

```bibtex
@inproceedings{wang2026metapi,
  title     = {{MetaPI}: Constructing Prompt Injection Benchmarks from {LLM} Agent Benchmarks},
  author    = {Wang, Peiran and Xiang, Chong and Qu, Wenjie and Li, Ying and Zhang, Jiaheng and Suh, G. Edward and Tian, Yuan},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026}
}
```

## License

The code will be released under the MIT License. The benchmarks and defense implementations MetaPI builds on keep their original licenses.
