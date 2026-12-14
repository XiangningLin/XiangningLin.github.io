---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

# Xiangning Lin

<p style="color: red; font-weight: bold;">I am actively looking for 27 Fall CS PhD position. I am always open to collaborate, feel free to drop me an email.</p>

My research interests lie in **AI accountability**, **trustworthy agents**, and **agent evaluation**.

I am fortunate to collaborate with [Dr. Jiaxin Pei](https://jiaxin-pei.github.io/) at Stanford HAI and [Prof. Alex Pentland](https://www.media.mit.edu/people/sandy/overview/) on system prompt auditing, and to contribute to the [Terminal-Bench](https://www.tbench.ai/) community on agent benchmarking.

I am the co-founder of [systempromptindex.ai](https://systempromptindex.ai/), the largest system prompt library in the world.

Feel free to reach out if you have any ideas for potential collaboration, or just feel like having a casual chat!


## 🔥 News
- *2026.09*: [Harbor-Index](https://harbor-index.org/) was accepted to NeurIPS 2026!
- *2026.09*: We released [Harbor-Index](https://harbor-index.org/), a curated set of 82 hard, diverse agentic tasks drawn from 29 benchmarks, together with Harbor Adapters, a unified evaluation infrastructure for 80+ agentic benchmarks.
- *2026.09*: Gave an invited talk at [BAAI](https://event.baai.ac.cn/live/1080) on AISPA and systempromptindex.ai, the world's largest open system prompt database.
- *2026.08*: AISPA and systempromptindex.ai were reported by [机器之心](https://mp.weixin.qq.com/s/u_yORHB00vSXhzk1_wNHGA).

<span class='anchor' id='projects'></span>

## Selected Projects

<style>
.project-entry { display: grid; grid-template-columns: 240px minmax(0, 1fr); gap: 24px; align-items: start; margin: 16px 0 32px; }
.project-thumbnail { display: block; width: 100%; height: auto; max-height: 210px; object-fit: contain; border: 1px solid #e6e8eb; border-radius: 6px; }
.project-copy { min-width: 0; }
.project-copy p:first-child { margin-top: 0; }
@media (max-width: 700px) { .project-entry { grid-template-columns: minmax(0, 1fr); gap: 16px; } .project-thumbnail { max-width: 480px; max-height: 260px; } }
</style>


### Terminal-Bench

<div class="project-entry">
<img class="project-thumbnail" src="/images/projects/terminal-bench.png" alt="Terminal-Bench task structure, agent execution, and verifier results" loading="lazy">
<div class="project-copy" markdown="1">

Terminal-Bench evaluates whether AI agents can complete realistic, multi-step tasks in a terminal, from database recovery to security and scientific computing. I authored and validated tasks for Terminal-Bench 2.0 and reviewed eight tasks for 3.0 by running agents, inspecting their trajectories, and checking task designs and verifiers.

[Website](https://www.tbench.ai/) \| [Paper](https://arxiv.org/abs/2601.11868) \| [1.0 Code](https://github.com/harbor-framework/terminal-bench-1) \| [2.0 Code](https://github.com/harbor-framework/terminal-bench-2) \| [3.0 Code](https://github.com/harbor-framework/terminal-bench)

</div>
</div>

### Harbor Framework

<div class="project-entry">
<img class="project-thumbnail" src="/images/projects/harbor-framework.png" alt="Harbor framework project graphic" loading="lazy">
<div class="project-copy" markdown="1">

Harbor provides a common task format and execution infrastructure for evaluating different agents across benchmarks. I developed the native Multi-SWE-bench adapter for 1,632 tasks across seven programming languages, validated 1,019 tasks, and contributed compatibility patches and a proposal to make interrupted evaluation runs recover safely.

[Code](https://github.com/harbor-framework/harbor) \| [Task Format](https://docs.harborframework.com/tasks/overview) \| [Multi-SWE-bench Adapter](https://github.com/harbor-framework/harbor/pull/400)

</div>
</div>

### Harbor-Index

<div class="project-entry">
<a href="/images/projects/harbor-index-poster.png" target="_blank" rel="noopener"><img class="project-thumbnail" src="/images/projects/harbor-index-poster.png" alt="Harbor Adapters and Harbor-Index research poster; click to view full size" loading="lazy"></a>
<div class="project-copy" markdown="1">

Harbor-Index studies which benchmarks and tasks provide useful, complementary evidence about agent capabilities. As a core contributor, I led a 14-person team studying redundancy and saturation and ran the paper's evaluation suite across ten benchmarks; I now lead the v2.0 adapters track and develop automation for task review, experiments, trajectory analysis, and indexing.

[Website](https://harbor-index.org/) \| [Paper](https://arxiv.org/abs/2609.04298) \| [Code](https://github.com/harbor-framework/harbor-index)

[Poster](/images/projects/harbor-index-poster.png) \| [Overview figure](/images/projects/harbor-index.png)

</div>
</div>

### AISPA & System Prompt Index

<div class="project-entry">
<a href="/images/projects/aispa-poster.png" target="_blank" rel="noopener"><img class="project-thumbnail" src="/images/projects/aispa-poster.png" alt="AISPA poster on auditing system prompts; click to view full size" loading="lazy"></a>
<div class="project-copy" markdown="1">

AISPA audits the instructions AI products receive across eight user-centric dimensions, including privacy, user agency, and identity transparency. I led the audit of 3,000+ instructions from 88 products and created the System Prompt Index, a public resource of 1,017 prompts from 400+ products, with an audit CLI and GitHub Action for developers.

[Website](https://systempromptindex.ai/) \| [Paper](https://arxiv.org/abs/2607.28617) \| [Code](https://github.com/SystemPromptIndex/SystemPromptIndex)

[Poster](/images/projects/aispa-poster.png) \| [Overview figure](/images/projects/aispa.png)

</div>
</div>

### Tracking the Evolution of System Prompts

<div class="project-entry">
<img class="project-thumbnail" src="/images/projects/harness-evolution.png" alt="Pipeline for collecting instruction evidence, reconstructing prompts, and tracking harness evolution" loading="lazy">
<div class="project-copy" markdown="1">

This project studies how agent harnesses assemble instructions from prompts, tool definitions, and runtime settings, and how those systems change over time. Working with Jiaxin Pei, I traced instruction assembly in 188 open-source agent systems and used repository histories to study the evolution of coding-agent harnesses.

*Manuscript in preparation.*

</div>
</div>

### Personal Agent Simulation & Memory Infrastructure

<div class="project-entry">
<img class="project-thumbnail" src="/images/projects/personal-agents.png" alt="PersonaMem answer similarity scores for independent reruns, reconstructed memories, and agents without memory" loading="lazy">
<div class="project-copy" markdown="1">

This project reconstructs personal agents from users' chat histories and supports surveys of agent populations. I designed the memory reconstruction method, which reached 94% of independent reruns' mean answer-similarity score on PersonaMem, and built infrastructure with 1,000+ synthetic personal agents and support for users to connect their own agents.

*Project lead, advised by Alex Pentland and Jiaxin Pei. Manuscript in preparation.*

</div>
</div>

### QuantitativeFinance-Bench

<div class="project-entry">
<img class="project-thumbnail" src="/images/projects/quantitative-finance.png" alt="QuantitativeFinance-Bench model results comparing agentic and single-call evaluation" loading="lazy">
<div class="project-copy" markdown="1">

QuantitativeFinance-Bench evaluates AI agents on executable tasks in quantitative finance, including derivatives pricing, portfolio risk, and backtesting. Our benchmark combines containerized financial workflows with checks for numerical correctness and financial constraints such as no-arbitrage conditions.

[Website](https://qfbench.com/) \| [Code](https://github.com/QF-Bench/QuantitativeFinance-Bench)

</div>
</div>

## 📝 Publications 

- [Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces](https://www.tbench.ai/)  
  Mike A Merrill, Alexander Glenn Shaw, Nicholas Carlini, et al. (including **Xiangning Lin**), Ludwig Schmidt  
  **Accepted by ICLR 2026**  
  [Website](https://www.tbench.ai/) \| [Paper](https://arxiv.org/abs/2601.11868) \| [Code](https://github.com/laude-institute/terminal-bench)

- [Harbor Adapters and Harbor-Index: Infrastructure and a Curated Meta-Dataset for Large-Scale Agentic Evaluation](https://harbor-index.org/)  
  Lin Shi, Haowei Lin, Zixuan Zhu, Xiaoyue Zhou, Xiang Li, **Xiangning Lin**, et al.  
  **Accepted by NeurIPS 2026**  
  [Website](https://harbor-index.org/) \| [Paper](https://arxiv.org/abs/2609.04298) \| [Code](https://github.com/harbor-framework/harbor-index)

- [AISPA: User-Centric System Prompt Auditing for Large Language Model Applications](https://systempromptindex.ai/)  
  **Xiangning Lin\***, Shenzhe Zhu\*, Shu Yang, et al., Alex Pentland, Jiaxin Pei  
  **NAACL 2027 (Committed); NeurIPS 2026 Workshop on Meta-Agents**<br>
  [Website](https://systempromptindex.ai/) \| [Paper](https://arxiv.org/abs/2607.28617) \| [Code](https://github.com/SystemPromptIndex/SystemPromptIndex)

<br>
