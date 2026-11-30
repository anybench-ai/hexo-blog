---
title: "Morning Digest — November 30, 2026"
date: 2026-11-30 13:22:00
tags:
  - 5G
  - 6G
  - LEO satellites
  - AI safety
  - AI infrastructure
categories:
  - Daily Digest
---

Today’s developments point to a network stack being redesigned from both ends. AI is altering traffic demand and security research at the application layer, while direct-to-cell constellations, learned satellite receivers, deterministic LEO networking, and chip controls reshape the infrastructure underneath.

## Ericsson sees GenAI reshaping mobile traffic as 6G approaches

Ericsson’s November Mobility Report says 480 million 5G subscriptions were added during 2026. It forecasts more than 6.6 billion 5G subscriptions by 2032, while the first commercial 6G deployments are projected to reach 590 million subscriptions and 20% global population coverage by the end of that year.

The report also identifies early signs that generative-AI applications are changing mobile traffic, including the balance between uplink and downlink demand. That matters for network planning because AI-enabled phones and machine agents may create substantially more upstream traffic than traditional content-consumption workloads.

Source: [Ericsson](https://www.ericsson.com/en/press-releases/2026/11/ericsson-mobility-report-november-2026-the-green-shoots-of-genai-traffic-are-growing)

## AST SpaceMobile sends BlueBird 17 toward Cape Canaveral

AST SpaceMobile says BlueBird 17 is on its way to Cape Canaveral, while BlueBirds 18 and 19 are complete. The company also reports that production work is underway through spacecraft 53.

The update is more meaningful than a single launch milestone because direct-to-cell service depends on constellation density and manufacturing cadence. A pipeline extending dozens of spacecraft ahead would give AST a path from intermittent demonstrations toward broader, more continuous coverage through partner mobile operators.

Source: [AST SpaceMobile on X](https://x.com/AST_SpaceMobile/status/2127404935666970893)

## Anthropic delays its next frontier-model training run for safety work

Anthropic CEO Dario Amodei says the company delayed its next pretraining run by at least six weeks, moving it from November to January. He also says more than 100 employees, including senior capability-team staff, are being redirected toward alignment, security, monitoring, and safeguards.

The essay pairs that internal slowdown with a policy proposal built around risk assessments, transparency, security standards, whistleblower protections, and regulatory capacity. A frontier lab voluntarily shifting staff and schedule is an important test of whether capability races can accommodate measurable safety gates without relying entirely on informal pledges.

Source: [Dario Amodei](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

## NVIDIA opens GTC Washington with agents, security, and physical AI on the agenda

NVIDIA’s Washington, D.C., GTC begins with developer workshops covering secure agents, open-model customization, and responsible compute infrastructure. Executive sessions then span accelerated computing, robotics and physical AI, open models, and agent platforms.

The location and program make this as much a policy event as a developer conference. NVIDIA sits at the center of debates over domestic AI infrastructure, export controls, energy demand, and public-sector adoption, so technical announcements in Washington will be read alongside the company’s relationship with lawmakers.

Source: [NVIDIA Blog](https://blogs.nvidia.com/gtc-washington-dc-2026-news/)

## AI-assisted cryptanalysis raises fresh questions about aging RSA deployments

Google DeepMind researchers report that AI agents working with human supervision found two weaknesses in 1,024-bit RSA systems. The result does not mean modern encryption has broadly collapsed: 1,024-bit RSA has long been considered inadequate for new deployments, and current systems generally use stronger keys or different algorithms.

The more consequential point is methodological. AI agents may accelerate the search through mathematical hypotheses, implementations, and edge cases, shortening the path from theoretical weakness to practical cryptanalysis. That increases the urgency of inventorying legacy cryptography and completing post-quantum migration plans.

Source: [MIT Technology Review](https://www.technologyreview.com/2026/11/30/1150115/explain-ai-potential-threat-encryption)

## White House signals tighter chip controls if advanced processors reached China

White House economic adviser Kevin Hassett said U.S. controls would be tightened if reports that advanced AI chips reached China are confirmed. He also indicated that approval procedures for future generations of high-end processors would become more rigorous.

The signal comes as enforcement shifts beyond the point of sale toward remote access, overseas data centers, location tracking, and supply-chain verification. For chipmakers and cloud providers, compliance is increasingly becoming a system-design constraint rather than a paperwork step.

Source: [The Washington Post](https://www.washingtonpost.com/politics/2026/11/29/us-should-tighten-access-ai-chips-if-theyre-bad-hands-trump-adviser-says/)

## Nokia forecasts a 105-fold traffic surge from physical AI by 2035

Nokia projects that traffic from autonomous machines and other physical-AI devices will grow 105-fold by 2035. Robots, vehicles, drones, and industrial systems differ from consumer devices because they continuously exchange sensor data, control signals, maps, and model updates.

Even if physical AI remains a modest fraction of total bytes, its latency, reliability, and uplink requirements could disproportionately shape network architecture. The forecast strengthens the case for edge compute, deterministic service, and radio systems designed around interactive machines rather than passive media consumption.

Source: [Nokia Global Network Traffic Report](https://www.nokia.com/insights/global-network-traffic-report/)

## Research Radar

### Task-Driven Maintenance of Dynamic Channel Knowledge Maps in LEO-Assisted Edge Networks

Linghao Zhang, Zixiang Ren, Haitao Zhao, Bo Xu, and Rui Zhang propose maintaining channel knowledge maps according to how measurements improve downstream decisions rather than merely reducing map error. Their method matches the strongest baseline’s regret while using 30–40% fewer extra measurements and reduces decision regret by 36% over routine reports alone.

Source: [arXiv:2611.37525](https://arxiv.org/abs/2611.37525)

### Absolute-Time Network Calculus for Deterministic Performance Analysis of LEO Satellite Networks with Time-Aware Shaping

Yaohua Sun, Huiqi Feng, Xin’ao Feng, and Mugen Peng introduce an absolute-time network-calculus framework that tracks how changing inter-satellite propagation delays shift packet arrivals relative to scheduled transmission windows. Against three baselines, it produces substantially tighter delay, jitter, throughput, and backlog bounds that closely follow packet-level simulations.

Source: [arXiv:2611.36953](https://arxiv.org/abs/2611.36953)

### Towards Deployable Learned Receivers for Non-Terrestrial Networks

Tim Düe, Fayad Haddad, Dirk Wübben, Carsten Bockelmann, and Armin Dekorsy evaluate a learned receiver under standardized 3GPP NTN channel models and find that same-scenario training does not always generalize best. They explore mixture-of-experts designs, pruning, and knowledge distillation, then synthesize the receiver for an existing satellite ML hardware platform; the paper is submitted to IEEE ICC 2027.

Source: [arXiv:2611.37286](https://arxiv.org/abs/2611.37286)

## Source notes

X access was working and eight accounts were checked with rate-limit delays. IEEE Xplore and ACM Digital Library searches did not surface additional newly indexed eligible papers, so the Research Radar uses three verified arXiv submissions from November 27.

The common thread is that AI demand, autonomous machines, satellite scale, and compute governance are no longer separate stories; they are converging into one infrastructure problem.
