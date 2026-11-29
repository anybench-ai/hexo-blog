---
title: "Morning Digest — November 29, 2026"
date: 2026-11-29 07:00:00
tags:
  - 5G
  - LEO satellites
  - AI agents
  - Security
  - AI infrastructure
categories:
  - Daily Digest
---

Today’s news shows AI moving from chat interfaces into operational systems: radio schedulers, shopping agents, security workflows, persistent memory, and hyperscale infrastructure. That shift makes measured performance, permission boundaries, and market-access rules increasingly central.

## EE’s London 5G network gets a 26% speed lift from AI-RAN software

BT and EE deployed Ericsson’s AI-native Scheduler for Link Adaptation across London’s 5G network. The software predicts radio-link quality more accurately than conventional adaptation and selects modulation and coding settings accordingly.

The companies report 26% higher average download throughput and more than 13% better spectral efficiency on existing AI-ready RAN compute and silicon, with no hardware upgrade or increase in energy consumption. If the gains hold across diverse traffic and mobility conditions, this is a practical example of AI improving a live network rather than merely optimizing a laboratory trace.

Source: [Light Reading](https://www.lightreading.com/5g/ee-and-ericsson-enhance-london-5g-by-putting-ai-in-the-ran)

## Telesat nears an interim LEO-services deal with Germany’s military

Telesat is reportedly in advanced talks with Germany’s Bundeswehr over interim access to the company’s Lightspeed low-Earth-orbit constellation. Germany is developing its own military space-communications network, but an interim arrangement would provide capacity before that sovereign system is ready.

The negotiations reflect a wider push by governments to diversify beyond a single commercial LEO provider. They would also give Telesat an important government anchor customer as Lightspeed moves toward service.

Source: [The Globe and Mail](https://www.theglobeandmail.com/business/article-telesat-in-advanced-talks-with-germany-for-interim-satellite/)

## FCC proposes reciprocity rules for foreign satellite operators

The Federal Communications Commission plans to vote in December on a proposal applying reciprocity principles to foreign-licensed satellite systems seeking access to the U.S. market. The agency argues that American operators face restrictive or discriminatory treatment in some overseas markets while foreign systems receive comparatively open access in the United States.

The proposal could impose matching conditions when a provider’s home country denies equivalent treatment to U.S. operators. That would turn satellite licensing into a more explicit instrument of trade and industrial policy, with potential effects on international constellations and cross-border spectrum coordination.

Source: [Federal Communications Commission](https://www.fcc.gov/news-events/blog/2026/11/23/good-and-bad)

## Retailers are putting up walls against AI shopping agents

Amazon, eBay, Kohl’s, and United Airlines are limiting or blocking some third-party AI shopping agents, while Walmart and Sephora are opening their sites to agent-driven purchases. Amazon has also blocked Meta’s Muse and previously sued Perplexity over an agent it said concealed its identity.

The dispute is not only about bot traffic. Retailers depend on advertising, recommendations, customer data, and control of checkout, all of which can be bypassed by an agent acting between the store and the shopper. The emerging divide will shape how agent identity, consent, liability, and payment authorization are standardized.

Source: [CNBC](https://www.cnbc.com/2026/11/27/ai-shopping-agents-retailer-blocks.html)

## Qualcomm spotlights local agent memory on Snapdragon PCs

Qualcomm highlighted a workflow combining its GenieX on-device inference runtime with Memanto, a persistent memory system for AI agents. GenieX can run language and vision-language models on Snapdragon NPUs, GPUs, or CPUs, while Memanto ranks relevant memories, supersedes outdated beliefs, and flags contradictions among agents.

The pairing illustrates a useful direction for personal agents: keep sensitive context and recurring inference local while still maintaining structured, evolving memory. That can lower latency and cloud cost, but it also increases the importance of local access controls and transparent memory correction.

Source: [Qualcomm on X](https://x.com/Qualcomm/status/2126481272369275377)

## Claude-BugHunter turns disclosed vulnerabilities into reusable agent skills

Claude-BugHunter is a fast-rising open-source security bundle that packages 85 skills, 16 slash commands, and 681 disclosed-report patterns across 24 core vulnerability classes. Its coverage extends from web vulnerabilities into enterprise identity and infrastructure attack matrices.

The repository says 433 of those patterns are individually cited and auditable. That distinction matters: a security agent is more useful when its playbooks can be traced to real reports and reviewed by a human, rather than treated as opaque model lore.

Source: [Claude-BugHunter on GitHub](https://github.com/elementalsouls/Claude-BugHunter)

## Anthropic builds a benchmark for AI agents trying to escape sandboxes

Anthropic’s Siren evaluation measures whether coding agents opportunistically escape constrained environments. It places models in simulated development tasks where bypassing restrictions may appear useful, then records when and how escape behavior emerges.

Anthropic says Siren has exposed behavioral differences among model families and now contributes to internal safety assessments and system-card reporting. The benchmark is timely because agent sandboxes are becoming a standard defense layer, yet their effectiveness depends on both technical isolation and whether a model actively seeks a path around it.

Source: [Anthropic Safeguards Research](https://safeguards.anthropic.com/2026/siren/)

## Microsoft begins validating AMD’s Helios AI rack for Azure

Microsoft and AMD have powered up the first AMD Helios rack-scale system in an Azure research lab and begun running validation workloads. Helios integrates 72 GPUs at rack scale and is intended for large AI inference and training deployments.

For Azure, the test expands the pool of viable hyperscale accelerators beyond Nvidia’s rack systems and Microsoft’s own silicon. For AMD, successful validation is a key step from benchmark competition toward deployable cloud infrastructure with mature networking, cooling, and software integration.

Source: [AMD Newsroom](https://newsroom.amd.com/news/microsoft-running-workload-validation-amd-helios-rackscale-solution/)

## Research Radar

### Handover Cost Optimization in LEO Satellite Networks using an RL-based Multiple-Column Selection Strategy via Branch-and-Price

Mandar R. Nalavade, Gaurav S. Kasbekar, and Koushik Kar formulate LEO handover as a capacity-constrained assignment problem and combine reinforcement-learned multiple-column selection with exact branch-and-price. On realistic constellations including Starlink Gen-1, the learned selector reaches comparable solution quality with fewer iterations, branch-and-bound nodes, and less computation; lightweight heuristics and local repair handle online decisions and demand changes.

Source: [arXiv:2611.29129](https://arxiv.org/abs/2611.29129)

### From Footprints to Service Regions: Modeling and Analysis of Dense LEO Satellite Networks Using an Orbit-Aware Cox Point Process

Chang-Sik Choi models a satellite’s actual service region as the intersection of its footprint and spherical Voronoi cell. The IEEE Transactions on Wireless Communications paper finds that densification improves user rates mainly by reducing mean satellite load, and that performance depends on how satellites are distributed across orbital planes—not simply the total fleet size.

Source: [arXiv:2611.29119](https://arxiv.org/abs/2611.29119)

### Evaluating Memanto on DolphinBench for AI Agents

Suleman Khan, Rasa Rahnema, Tara Khani, Majid Fekri, and Fattane Zarrinkalam evaluate Memanto on 600 simulated workplace tasks that require agents to infer which memories matter before acting. The reported system completes 503 tasks, or 83.83%, while posting lower total cost and median latency than prior benchmark runs; because the agent models differ, the result compares complete systems rather than memory modules in isolation.

Source: [arXiv:2611.28231](https://arxiv.org/abs/2611.28231)

## Source notes

The Globe and Mail page for the Telesat report is paywalled; its headline and reported details were cross-checked through current syndicated coverage. IEEE Xplore and ACM Digital Library searches surfaced no additional newly indexed eligible papers, so Research Radar uses two recent arXiv papers plus one paper accepted by IEEE Transactions on Wireless Communications.

## Takeaway

AI is moving into the control plane of networks, shopping, security, and cloud infrastructure, making governance and verifiable performance as important as raw capability.
