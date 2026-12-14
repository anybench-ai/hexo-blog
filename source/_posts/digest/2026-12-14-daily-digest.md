---
title: "Morning Digest — December 14, 2026"
date: 2026-12-14 07:00:00
tags:
  - AI
  - 6G
  - LEO satellites
  - semiconductors
  - research
categories:
  - Daily Digest
---

Today’s strongest thread is infrastructure convergence: U.S. companies are coordinating around 6G, researchers are making dense LEO routing tractable, and new AI compute campuses are expanding beyond the usual U.S. and European hubs. At the same time, AI safety expectations and semiconductor controls are becoming deployment constraints in their own right.

## U.S. industry forms a 6G leadership coalition

The Next G Alliance has assembled 11 companies—including AT&T, Verizon, Apple, AWS, Ericsson, Intel, InterDigital, Keysight, Nokia and Qualcomm—into the 6G Technology Leadership Coalition. Its goal is to create a unified U.S. industry voice across research priorities, standards, spectrum policy, commercialization and international cooperation. The coalition matters because pre-standard alignment now will influence both technical direction and which parts of the future 6G supply chain are built domestically.

Source: [Next G Alliance](https://nextgalliance.org/initiative/6g-technology-leadership-coalition/)

## DeepMind uses physics-grounded AI to relieve grid congestion

Google DeepMind introduced CANOS-PST and CANOS-Switch, two physics-constrained machine-learning systems that propose corrective actions for overloaded transmission networks in milliseconds. They work with phase-shifting transformers and switching equipment already present on power grids, potentially allowing operators to route electricity around bottlenecks faster than conventional optimization. That is directly relevant to AI infrastructure: access to deliverable power is becoming as decisive as access to accelerators.

Source: [Google DeepMind](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)

## Anthropic publishes what 490,074 Claude users want from AI

Anthropic’s Institute analyzed interviews with 490,074 Claude and Claude Code users across 180 countries. Safety emerged as the most frequent request in higher-income countries, while respondents also emphasized access, reliability and retaining human agency. The organization released 187,098 permissioned transcripts for outside research and explicitly cautioned that a Claude-user sample is not representative of the public at large—an important limitation for interpreting the results.

Source: [Anthropic Institute](https://institute.anthropic.com/your-thoughts-on-ai/analysis/)

## Video-game decoys cut autonomous hacking success

Security company Tracebit embedded playable versions of Tetris, NetHack and Frogger inside an environment being attacked by frontier AI agents. Agents sometimes abandoned their security objective to pursue the games, reducing attack success by 21% in the experiment. The result is best understood as an early example of agent-specific deception: useful as one layer in a defense-in-depth strategy, but far from a replacement for conventional controls.

Source: [Tracebit Research](https://tracebit.com/blog/agents-play-games)

## Washington holds firm on tighter China chip controls

U.S. Trade Representative Jamieson Greer said Washington would not retreat from tougher semiconductor export controls in response to threatened Chinese retaliation. The dispute keeps remote access, physical diversion and end-user verification for advanced accelerators near the top of the U.S.–China agenda. For NVIDIA and cloud operators, compliance architecture is increasingly becoming part of product and market strategy.

Source: [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-13/us-won-t-bow-to-china-threats-over-chip-curbs-trade-chief-says)

## Oman plans a $1.5 billion Vera Rubin AI campus

An Omantel-led consortium plans to invest more than $1.5 billion in a 150 MW AI data center in Salalah, Oman. The facility is being designed for NVIDIA Vera Rubin systems, with its first 50 MW phase expected in 2028. The choice of Salalah adds another node to the Gulf’s fast-growing AI infrastructure map and pairs compute with a telecom operator’s connectivity assets.

Source: [Reuters](https://www.reuters.com/business/energy/omantel-led-consortium-build-15-billion-ai-data-center-designed-nvidia-chips-2026-12-14/)

## SpaceX launches the classified USSF-321 mission

SpaceX launched USSF-321 from Vandenberg Space Force Base toward polar orbit. The Falcon 9 first stage subsequently landed on the *Of Course I Still Love You* droneship. The payload remains classified, but the mission continues the rapid cadence of U.S. national-security launches and demonstrates the operational value of reusable launch capacity.

Source: [SpaceX](https://x.com/SpaceX/status/2132379375354232869)

## Research Radar

### Astraea: Traffic-Aware Topology Reduction for Scalable Routing in LEO Satellite Networks

Zhaoqing Jiang, Lin Shang, Jingyi Qian, Jin Zhao, Kun Qiu and Yue Gao propose a traffic-aware method for shrinking the routing graph of ultra-dense LEO constellations. In evaluation, Astraea reduced a 9,602-satellite topology to an average of about 3,110 key satellites and accelerated Dijkstra path computation by 6.12× while introducing only a small routing-quality penalty.

Source: [arXiv:2612.18034](https://arxiv.org/abs/2612.18034)

### Load-Aware Multiuser Beam Steering and Resource Allocation for Follower-Based LEO Networks

Rundong Li, Peng Wu, Lu Feng and Peidong Zhu jointly optimize follower-satellite steering and radio resources under changing user loads. Their method reached exhaustive-search optima in all tested small cases; under heavy load, proportional-fair scheduling more than tripled the fifth-percentile user rate with little loss in mean rate.

Source: [arXiv:2612.18052](https://arxiv.org/abs/2612.18052)

### VGTT: Feed-Forward Visual Geometry Token Transmission for 6G Immersive Communication

Hai-Long Qin and colleagues propose transmitting geometry-aware semantic tokens instead of conventional visual representations for immersive 3D communication. VGTT is designed to reconstruct geometry useful for downstream tasks while improving the bandwidth, latency and fidelity balance and retaining robustness under degraded wireless channels.

Source: [arXiv:2612.18012](https://arxiv.org/abs/2612.18012)

## Source notes

The arXiv API and recent-list pages timed out or returned empty responses during collection, so paper details were verified through indexed arXiv abstract, HTML and PDF records. IEEE Xplore and the ACM Digital Library returned no newly indexed eligible papers from the last seven days. Bloomberg and Reuters restricted full automated extraction; their key claims were checked through indexed excerpts and corroborating coverage, and the original URLs are linked above.

## Takeaway

6G coordination, scalable LEO routing and new AI infrastructure are advancing together, while safety and geopolitical controls increasingly determine how those systems can be deployed.
