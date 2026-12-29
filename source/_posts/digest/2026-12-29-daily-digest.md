---
title: "Morning Digest — December 29, 2026"
date: 2026-12-29 07:00:00
tags: [AI, wireless, 6G, research, semiconductors]
categories: [Daily Digest]
---

## 📡 India’s operators stake out mid-band spectrum for 6G

COAI wants 7.125–8.4 GHz and 4.4–4.8 GHz identified for mobile services ahead of WRC-27, arguing that globally harmonized spectrum is essential for India’s 6G ambitions. This is an industry request, not an allocation decision.

The proposed bands place coverage–capacity tradeoffs and incumbent coexistence at the center of the next standards cycle. COAI also calls for faster refarming of underused existing mobile spectrum; researchers should distinguish this advocacy from binding regulatory action.

Source: [https://developingtelecoms.com/telecom-business/telecom-regulation/21342-coai-highlights-indias-spectrum-needs-ahead-of-wrc-27.html](https://developingtelecoms.com/telecom-business/telecom-regulation/21342-coai-highlights-indias-spectrum-needs-ahead-of-wrc-27.html)

## 🧠 SK hynix begins mass production of 32GB HBM4E

The eight-layer memory exceeds 16 Gbps per pin and improves power efficiency by more than 20% over HBM4, according to SK hynix. Early production supplies customer qualification and system optimization; it does not establish that every accelerator platform is ready to ship.

The December 27 announcement combines 1c DRAM, a 12nm base die and Advanced MR-MUF packaging. For NVIDIA and competing accelerator ecosystems, memory availability and qualification remain critical deployment constraints alongside compute performance.

Source: [https://news.skhynix.com/en/mass-production-hbm4e/](https://news.skhynix.com/en/mass-production-hbm4e/)

## 🤗 Transformers.js 4.4 improves structured chat and WebGPU inference

The December 28 release separates answers and tool calls into structured fields, adds per-pipeline loading settings and speeds up WebGPU decoding for long prompts. It also extends support to new speech and translation models.

Consistent response parsing reduces model-specific integration work for browser-side agents. Structured-output constraints can target the answer field, while independent loading settings make it easier to host multiple pipelines without global configuration conflicts.

Source: [https://github.com/huggingface/transformers.js/releases](https://github.com/huggingface/transformers.js/releases)

## 🦾 OpenMOSS releases a robot agent trained without human demonstrations

ETA-RL-27B learns through reinforcement learning in simulation; the team reports 79.3% success across 438 simulated tasks and 86.7% averaged over three Franka tasks. Real-robot tests used just ten trials per task, so transfer results remain preliminary.

The release combines an open checkpoint with evaluation and robot runtime components. Performance is uneven on the unseen dual-arm PiPER: the team reports 70% on pick-and-place but only 20% on each of two dexterous tasks, an important limitation behind the aggregate scores.

Source: [https://openmoss.ai/OpenETA-RL/](https://openmoss.ai/OpenETA-RL/)

## 🔎 DeepSeek’s Search API adds image and region search

Developers can search images using text or a reference picture, optionally restricting matching to a selected crop. The December 25 changelog says image searches cost the same as text searches and return both images and text.

This extends the standalone retrieval interface rather than announcing a new foundation model. Region-based matching is useful when a full image contains multiple objects, while structured results preserve page provenance for downstream applications.

Source: [https://api-docs.deepseek.com/updates/](https://api-docs.deepseek.com/updates/)

## 🏛️ China accelerates rules for lawful AI training data

The National Data Administration says its 2027 agenda will support lawfully obtained data for AI training and inference, alongside industry-specific guidance on rights, revenue sharing and security. The December 26 report describes planned policy work, not a finalized blanket permission.

The official account also calls for public-data responsibility mechanisms and a national data-infrastructure action plan. Access to computing and data infrastructure for smaller businesses and research institutions is an explicit objective; implementation details remain pending.

Source: [https://www.nda.gov.cn/sjj/swdt/mtsy/1226/20261226205949563503024_pc.html](https://www.nda.gov.cn/sjj/swdt/mtsy/1226/20261226205949563503024_pc.html)

## Research Radar

### Multiband ISAT Networks: Toward Cross-Layer and Environment-Aware Design

Stanley T. Andeobu et al. — IEEE Network (accepted) / arXiv. Submitted December 28, 2026.

A cross-layer perspective jointly considers frequency bands, atmospheric conditions and satellite–aerial–terrestrial architectures for reliable 6G backhaul.

Source: [https://arxiv.org/abs/2612.44058](https://arxiv.org/abs/2612.44058)

### Compute-Efficient Continual Adaptation of Elastic RAN Neural Networks via Physical Measurements

Kuiyuan Ding et al. — arXiv preprint. Submitted December 28, 2026.

PhyLiteAdapt reports 24.3–36.9% fewer cumulative update FLOPs than RanPAC across localization, beam-selection and channel-estimation experiments.

Source: [https://arxiv.org/abs/2612.44120](https://arxiv.org/abs/2612.44120)

### SWiFi: An Open-Source Wi-Fi 8 System Compiled with Siderix

Wuqiong Zhao and Xinyu Zhang — arXiv preprint. Submitted December 28, 2026.

A Rust-to-FPGA system reports 1,125.6 Mb/s UDP downlink to a commercial Wi-Fi 7 phone, dual-band MLO and Wi-Fi 8 packet-duplication failover.

Source: [https://arxiv.org/abs/2612.44380](https://arxiv.org/abs/2612.44380)

## Source Issues

- Initial parallel Brave searches hit rate limits; sequential retries succeeded.
- IEEE Xplore and ACM searches did not establish additional last-seven-day paper eligibility; Research Radar uses verified December 28 arXiv submissions.
- Holiday-week freshness exceptions: DeepSeek’s update is December 25; China’s official report and the OpenMOSS checkpoint are December 26. None appeared in the last three digests.
- Eight X accounts were checked successfully; NVIDIA’s latest substantive post was older than the usual window, so no recycled NVIDIA headline was added.

## Takeaway

The most actionable advances pair open, programmable systems with deployment realities: spectrum access, memory supply, efficient adaptation and verifiable evaluation.
