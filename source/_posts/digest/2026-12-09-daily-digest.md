---
title: "Daily Digest — December 9, 2026"
date: 2026-12-09 07:00:00
tags:
  - AI
  - cybersecurity
  - 5G
  - 6G
  - Open RAN
  - LEO
  - semiconductors
  - research
categories:
  - Daily Digest
---

Today’s thread is AI entering operational infrastructure. It is now helping patch widely deployed software, optimize live radio networks, search astronomical archives and run inference across satellites—while governments and labs impose harder controls on the risks that follow.

## Nokia, SK Telecom and NVIDIA build a RAN digital twin

Nokia, SK Telecom and NVIDIA have created a digital twin of a live 5G radio access network. The virtual environment is designed to reproduce realistic network conditions so engineers can train, test and validate AI-based optimization before changing production infrastructure.

That closes an important gap in AI-RAN development: radio policies that look promising in a simulator can behave differently amid real traffic, mobility and interference. A calibrated twin provides a safer path for evaluating learned control loops and could become a core development layer for AI-native 6G.

Source: [Nokia announcement](https://x.com/nokia/status/2130578305996714041)

## Codex helps trace a serious Windows .NET vulnerability

Searchlight Cyber researcher Adam Kues found a serious vulnerability in .NET on Windows, after which OpenAI and Searchlight used Codex and Daybreak models to investigate its reach. The team traced the same underlying flaw into Microsoft Exchange and SharePoint, validated the impact in a lab and coordinated disclosure with Microsoft.

The important result is not merely that a model found code patterns. AI assisted across the response chain—cross-product analysis, exploit validation and remediation coordination—showing how capable coding agents can shorten the interval between discovery and the last affected system being patched.

Source: [OpenAI](https://openai.com/index/vulnerability-response-with-ai/)

## Claude helps uncover a dwarf-planet candidate

Nolan Koblischke, a PhD student studying galaxies, used Claude to search public telescope data for distant solar-system objects. Within five hours, the system identified an unusually bright candidate in NASA TESS images, recovered it in archival observations going back to 2010 and predicted a position confirmed by another telescope.

The object is estimated at roughly 700–900 kilometers across, about one-third Pluto’s diameter. An MIT group found the same body independently, and Koblischke joined its paper, making this a compelling example of an AI agent converting public scientific archives into a testable discovery.

Source: [Anthropic research note](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)

## Google launches Nano Banana 3

Google introduced Nano Banana 3, its new precision-focused image model. It supports object isolation, scene decomposition into layers, transparent backgrounds, HEX color control, consistent characters across edits and exports at up to 8K resolution, with availability across Gemini, AI Studio, Flow and other products.

The model’s emphasis on reversible, multi-step editing matters more than another jump in generation quality. Layered control and transparent outputs move generative imaging closer to established design workflows, where creators need to revise individual elements rather than regenerate an entire composition.

Source: [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

## Anthropic bars Claude from developing new code-breaking methods

Anthropic says it will prohibit customers from using Claude to create new or improved cryptanalytic methods. Defensive cryptography and implementation work can continue, but capability development aimed at breaking encryption will be disallowed.

This is a genuine new development after last week’s joint warning from Anthropic and OpenAI: a disclosed capability concern has become an enforceable product-use rule. It also tests whether model providers can separate legitimate defensive work from dangerous research without blocking security professionals.

Source: [Reuters](https://www.reuters.com/legal/litigation/anthropic-bars-claude-use-new-methods-break-encryption-2026-12-08/)

## U.S. defense bill targets China’s access to AI chips

The U.S. House is preparing to consider a $1.15 trillion defense authorization bill that would tighten China’s access to advanced AI chips and write a ban on Chinese vehicles into law. The provisions would move major parts of technology-containment policy from executive enforcement into statute.

For chipmakers and cloud operators, that raises the durability and compliance stakes of export controls. The operational burden increasingly extends beyond direct sales to end-user verification, overseas cloud access and the monitoring of downstream deployments.

Source: [Reuters](https://www.reuters.com/world/us-house-set-consider-defense-bill-with-new-china-chip-restrictions-2026-12-09/)

## Korea’s carriers turn 6G networks into physical-AI infrastructure

SK Telecom, KT and LG Uplus presented their next-generation network programs at 6G Vision Fest 2026 in Incheon. Demonstrations included AI-enabled base stations coordinating robots, semantic communications, network-connected physical AI and increasingly autonomous network operations.

The shared direction is notable: the carriers are treating 6G as distributed computing and sensing infrastructure, not simply a faster radio interface. That framing makes latency, model placement, orchestration and safety central network-design questions well before commercial deployment around 2030.

Source: [Digital Today](https://www.digitaltoday.co.kr/en/view/137162/ai-rides-telecom-networks-into-reality-koreas-three-carriers-unveil-future-6g-blueprints)

## Research Radar

### ORBIT: Online Robust Battery-Aware Scheduling for Collaborative VLM Inference over Solar-Powered LEO Satellite Networks

Junfei Zhan, Hanlin Cai, Tengjiao He and Ozgur B. Akan propose a two-timescale scheduler for running split vision-language-model inference across solar-powered LEO satellites. ORBIT jointly controls admission, model tier and serving mode while accounting for battery state, eclipse intervals and time-varying inter-satellite links.

The evaluation uses real Starlink ephemeris traces and inference costs measured on a Jetson Orin NX across six VLMs. In the four-satellite main experiment, the scheduler sustains a split 7B model with 2% downtime while meeting a 5% service-level target.

Source: [arXiv:2612.13674](https://arxiv.org/abs/2612.13674)

### Experimental Study of End-to-End Performance for Multi-Vendor 5G Open RAN Systems in Indoor and Outdoor Urban Environments

Farhad Mehran, Charles Turyagyenda and Dritan Kaleshi report field trials of multi-vendor 5G Open RAN systems in Digital Catapult’s central-London indoor and outdoor testbeds. The systems served as many as 509 user devices and achieved outdoor throughput up to 85% of the theoretical maximum.

Because much Open RAN evidence remains component-level or simulation-based, these end-to-end measurements provide useful deployment data on interoperability and performance under realistic propagation conditions.

Source: [arXiv:2612.13275](https://arxiv.org/abs/2612.13275)

### Benchmarking the Maturity of Large Language Models for O-RAN

Adhyadesh Dahal and Awiskar Pokhrel introduce a three-level benchmark spanning O-RAN knowledge, network-state interpretation and intent-driven control. Proposed configuration changes are executed in simulation and count as successful only when they meet the requested intent without violating protection constraints on another slice.

The gap is stark: local models show reasonable domain knowledge, but the best achieves only 40% intent success at the control level. Frontier-model runs do substantially better, yet the study still argues for simulator verification, strict output validation and controlled inference before LLMs operate radio networks.

Source: [arXiv:2612.12787](https://arxiv.org/abs/2612.12787)

## Source notes

IEEE Xplore and ACM Digital Library searches returned no newly indexed eligible papers from the last seven days. Research Radar therefore uses verified arXiv records, including one paper accepted at IEEE VTC 2026.

The practical signal is that AI is becoming part of the control plane for software, science and communications, and the quality of verification and governance will now matter as much as raw model capability.
