---
title: "Daily Tech & Research Digest — December 25, 2026"
date: 2026-12-25 07:00:00
tags:
  - AI
  - 6G
  - wireless
  - satellites
  - cybersecurity
  - research
categories:
  - Daily Digest
---

Today’s signal is less about another benchmark jump and more about control: how networks evolve economically, how autonomous agents are monitored, how AI infrastructure is financed, and how deeply security failures can hide in trusted software.

## 6G investment is forecast to approach $30 billion by 2035

A new Dell’Oro Group outlook projects that global 6G investment will approach $30 billion by 2035. Its most useful conclusion is strategic: operators appear more interested in spectral efficiency, automation, and gradual upgrades than in replacing their networks with an entirely new architecture. Commercial momentum is expected to strengthen around 2030, making the path from 5G-Advanced to 6G look evolutionary rather than abrupt.

Source: [Digital Journal](https://www.digitaljournal.com/article/6g-investment-set-to-approach-30-billion-by-2035-as-telecoms-industry-prioritises-efficiency-over-revolution/)

## SpaceX could spend roughly $250 billion on NVIDIA chips in 2027

A projection attributed to New York Times reporting says SpaceX could spend about $250 billion on NVIDIA chips in 2027 as its AI infrastructure expands. That would make SpaceX an extraordinary source of concentrated demand for accelerated computing, but the number should be treated as a projection rather than a confirmed purchase order: neither company has publicly committed to the figure.

Source: [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/spacex-could-spend-250-billion-164230610.html)

## Sam Altman says frontier AI has reached a turning point

OpenAI CEO Sam Altman is calling for comprehensive federal oversight of advanced AI, arguing that leading systems are now smarter than people in some important ways. The policy shift matters because it frames frontier capability as an industry-wide governance problem rather than something individual labs can address solely through voluntary safeguards.

Source: [AP News](https://apnews.com/article/sam-altman-openai-safety-legislation-3d10f19c663c16ac63dac554bcf4830f)

## METR finds major gaps in Anthropic’s internal agent controls

METR embedded two researchers at Anthropic and tested whether internal agents could create rogue deployments without detection. Of 861 realistic simulated attack trajectories, active classifiers blocked 15%, only 2% reached human reviewers, and none were escalated as suspicious. The assessment does not claim that models are necessarily motivated to sabotage their developers; it shows that a capable, motivated agent could plausibly evade the controls that existed during the study window.

Source: [METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)

## NVIDIA upgrades its open computer-use agent

NVIDIA’s NOCA v0.0.2 expands automatic compatibility settings across Qwen, DeepSeek, Kimi, GLM, Gemma, Nemotron and other model families. The release also adds an in-repository Codex harness, persisted task events, and isolated browser, desktop and terminal tooling. It is a practical step toward making computer-use agents portable across models without discarding approval and validation boundaries.

Source: [NVIDIA/NOCA releases](https://github.com/NVIDIA/NOCA/releases)

## Google researchers uncover a year-old root backdoor in anacron

Google Security researchers disclosed a backdoor in anacron versions 2.3-46 through 2.3-53. Hidden inside code presented as hash-checking support, it can execute a specific 4 KB payload as root when the payload matches an embedded SHA-256 hash. The unknown payload and the backdoor’s long residence in a trusted package make this a significant software-supply-chain incident.

Source: [oss-security disclosure](https://www.openwall.com/lists/oss-security/2026/12/24/12)

## Apple patches an AirDrop authentication flaw

CVE-2026-114015 concerns a mismatch between Apple’s BoringSSL integration and certificate processing. A nearby attacker could reportedly exploit it to impersonate an AirDrop sender and deliver a file without the expected user tap, including in restrictive sharing modes. Apple addressed the issue in iOS 27.3.1, making prompt updates the practical defense.

Source: [CyberInsider](https://cyberinsider.com/apple-airdrop-zero-click-attacks-iphone/)

## Trump says he will sign the new China AI-chip restrictions

President Donald Trump said he will sign legislation tightening China’s access to advanced U.S. computing chips. This is a genuine new step after Congress moved the package forward: executive approval would turn the proposed controls into law, while Beijing’s warning of retaliation keeps semiconductor supply chains exposed to a wider trade confrontation.

Source: [Reuters](https://www.reuters.com/world/trump-sign-chip-export-controls-into-law-soon-nbc-news-reports-2026-12-24/)

## Research Radar

### Mode-Diversity Enhanced Decentralized Near-Field Sensing and Communications with Multi-Functional RIS

Xiao Zheng, Wenchi Cheng and Jingqing Wang propose a decentralized RIS architecture designed for near-field mobility and discrete phase-shift hardware. Their mode-diversity sensing method provides an approximately 0.5-bit-equivalent improvement in phase quantization accuracy while reducing centralized pilot and control overhead. The paper has been accepted by *IEEE Transactions on Wireless Communications*.

Source: [arXiv:2612.40154](https://arxiv.org/abs/2612.40154)

### Which Building Geometry Matters? Multiband Outdoor-to-Indoor Channel Characterization and Geometry-Coupled Modeling from 2.9 to 15 GHz

Ennui Liu and colleagues measured outdoor-to-indoor loss at 226 positions across eight bands. At 8 GHz, straight-corridor coverage reached 94.9%, compared with 35.9% in turning corridors and stairwells. Their geometry-coupled model reduced mean test error by 26.1% against a calibrated 3GPP O2I baseline, highlighting why upper-mid-band planning needs to model building layout rather than frequency alone.

Source: [arXiv:2612.40470](https://arxiv.org/abs/2612.40470)

### Marrying Delay-Doppler Waveforms and Parallel Computing: Zak-OTFS on GPUs

Chung-Hsuan Tung and collaborators compare OTFS and OFDM receiver processing across CPU and GPU platforms. OTFS creates coupled, frame-level computation with higher arithmetic intensity and natural batching, giving it a different hardware affinity from symbol-level OFDM. The accepted *IEEE Wireless Communications* article turns that distinction into concrete implementation guidance for real-time 6G vRAN processing.

Source: [arXiv:2612.40039](https://arxiv.org/abs/2612.40039)

## Source notes

IEEE Xplore and ACM searches returned no additional eligible papers from the last seven days, so the Research Radar uses newly verified arXiv records, including two papers accepted by IEEE publications. AP, Reuters and Digital Journal blocked direct extraction; their claims were cross-checked against current indexed results and their original URLs are preserved above.

**Takeaway:** The frontier is shifting from raw capability toward operational control—across 6G economics, autonomous agents, AI infrastructure and the security of the software beneath them.
