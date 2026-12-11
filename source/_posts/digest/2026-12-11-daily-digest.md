---
title: "Daily Digest — December 11, 2026"
date: 2026-12-11 07:00:00
tags:
  - AI
  - 6G
  - LEO
  - AI-RAN
  - NVIDIA
  - technology policy
  - research
categories:
  - Daily Digest
---

Today’s strongest signal is deployment: AI-RAN has reached tens of thousands of commercial sites, pre-standard 6G hardware is sustaining mobility at centimeter-wave frequencies, and Amazon is locking in the launch capacity needed for a much larger LEO and direct-to-device network.

## Ericsson says AI-RAN is live at 60,000 sites

Ericsson says its AI-powered RAN software is now operating across 60,000 commercial sites in multiple regions. The deployment applies AI to radio optimization and energy efficiency rather than confining it to a laboratory digital twin or a limited field trial.

Scale is the important development. AI-native networking is often discussed as a 6G architecture, but production deployment across existing networks gives operators operational data, automation practices and failure experience before the next air interface arrives.

Source: [Ericsson](https://www.ericsson.com/en/press-releases/2026/12/ericsson-ai-ran-live-and-delivering-tangible-benefits-in-multiple-regions)

## Ericsson demonstrates uninterrupted cmWave mobility for 6G

Ericsson used a pre-standard 6G testbed in Kista, Sweden, to demonstrate uninterrupted mobile connectivity in centimeter-wave spectrum. The frequency range sits between conventional cellular mid-band and millimeter wave, offering wider channels while potentially retaining more useful coverage and mobility characteristics than very high-frequency links.

The trial addresses a practical 6G question: how to turn abundant spectrum into mobile capacity without building a system that only works under static or tightly controlled conditions. Continuous mobility is a necessary step toward making cmWave a credible commercial layer.

Source: [Ericsson](https://www.ericsson.com/en/news/2026/12/ericsson-marks-6g-mobility-milestone-in-pre-standard-trial)

## Amazon Leo reserves more than 70 Terran R launches

Amazon expanded its agreement with Relativity Space to secure at least 70 Terran R launch opportunities, including 28 firm missions beginning in 2028. The contract adds to more than 200 launches already under agreement and provides reusable heavy-lift capacity for current and future Amazon Leo spacecraft.

Amazon says Leo Gen 2 will grow beyond 7,000 larger satellites, while a separate D2D system will beam high-speed service directly to phones and other mobile devices. With more than 1,000 satellites built and over 400 already in orbit, the launch deal links near-term service rollout to a much more ambitious second-generation network.

Source: [Amazon](https://www.aboutamazon.com/news/amazon-leo/amazon-leo-relativity-space-terran-r-launches)

## OpenAI’s Astra reconstructs molecular structures in hours

OpenAI introduced CryoAnalysisBench, a 100-task benchmark built with Ligo Biosciences to test agentic analysis of cryo-electron microscopy data. GPT-6.2 Astra processed raw microscope movies, selected and classified particles, reconstructed density maps and built atomic models; in some cases it matched expert-reported resolution within hours.

The striking detail is that Astra did not always depend on established packages such as RELION or Coot. It wrote its own analysis software, inspected intermediate results and adjusted its methods, suggesting that frontier agents can reason over raw scientific measurements rather than merely wrap existing workflows.

Source: [OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

## Google launches Gemini Transcribe 1 and Live 1

Google released Gemini Transcribe Live 1 for streaming voice agents and telephone audio, plus Gemini Transcribe 1 for batch recordings up to eight hours. The batch model supports word-level timestamps, 93 languages and speaker separation for as many as eight people, while both models accept up to 1,000 custom vocabulary terms.

Google reports a 2.6% streaming word-error rate for Live 1 and 2.2% for the batch model on Artificial Analysis, alongside improved performance in background noise and accented speech. The models are rolling out through the Gemini API, AI Studio and enterprise products.

Source: [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

## NVIDIA changes how regional clouds receive Vera Rubin systems

In prepared remarks to the House Intelligence Committee, Jensen Huang acknowledged reports that NVIDIA chips had been diverted to China and announced a new compliance model for regional cloud providers. NVIDIA plans to retain ownership of complete systems for their useful life, require disclosure of end users, perform physical inspections and use Fleet Intelligence to verify GPU identity and location.

The company says its newest Vera Rubin generation is already in volume production and will be offered to regional clouds only through the new framework. This turns export-control compliance from a point-of-sale check into continuing control over infrastructure and access.

Source: [The Verge](https://www.theverge.com/tech/1054033/jensen-huang-nvidia-house-intelligence-hearing)

## FCC signals more foreign-technology bans

FCC Chair Brendan Carr said the agency’s Covered List will keep expanding, signaling further restrictions on imported electronics considered national-security risks. The list has moved beyond foreign-made drones to include categories such as routers, robot vacuums, humanoid robots and power inverters.

Carr also said the United States could build a domestic “full stack” for critical technology within five to ten years. The policy direction is therefore broader than individual vendors: it aims to reduce structural dependence on China and other foreign adversaries, even at the cost of fewer consumer choices and higher prices.

Source: [The Verge](https://www.theverge.com/policy/1053752/fcc-brendan-carr-china-bans)

## Research Radar

### Caerus: Data-Plane Localized Failure Recovery for LEO Satellite Traffic Engineering

Kun Zhang, Jingyi Qian, Lin Shang, Jin Zhao, Yue Gao and Kun Qiu propose precomputed local backup paths that let satellites reroute around failed inter-satellite links without waiting for a centralized controller or retraining a learning-based traffic-engineering model.

Across medium and large simulated constellations, Caerus reduced failure-induced congestion by 34.8–53.7%. In a 1,584-satellite network under 3–10% link failure rates, it satisfied 8.9–41.0% more demand than conventional end-to-end rerouting.

Source: [arXiv:2612.16766](https://arxiv.org/abs/2612.16766)

### Aqua: A Linear-Time Fast Reroute Framework for Satellite Networks

Chiyi Lin, Jifeng Jin, Cheng Zou, Wenhao Liu, Jin Zhao, Yue Gao and Kun Qiu introduce a phase-based rerouting algorithm that exploits predictable satellite motion to precompute routing costs and reconstruct recovery paths in linear time.

Tests across seven constellations kept average precomputation below 15 ms and route queries below 2.31 ms. Aqua was 79.3 times faster than Dijkstra on average while maintaining a 4.89% mean relative error in path quality.

Source: [arXiv:2612.16756](https://arxiv.org/abs/2612.16756)

### HyperRT: An End-to-End Ray Tracing and Physics-AI Integrated Radio Channel Digital Twin Framework for 6G and Beyond

Ke Guan, Ting Liu, Danping He, Lei Yang, Guan Gui, Zhangdui Zhong and Thomas Kürner present a tutorial framework that joins geospatial reconstruction, electromagnetic material modeling, base-station calibration and AI-assisted ray tracing into an operational radio-channel digital twin.

The design represents amplitude, phase, delay, frequency, space and polarization while supporting continuous refresh as the environment changes. Representative cases report orders-of-magnitude efficiency gains in site-specific channel generation while maintaining fidelity.

Source: [arXiv:2612.16405](https://arxiv.org/abs/2612.16405)

## Source notes

Ericsson’s primary pages blocked automated text extraction, but their titles, dates and key claims were verified through indexed search excerpts and Ericsson’s official X feed. IEEE Xplore returned no newly indexed eligible papers, and ACM Digital Library results contained no relevant new paper from the last seven days; Research Radar therefore uses verified arXiv records, including one IEEE Satellite paper and one submission to IEEE Communications Surveys & Tutorials.

The practical takeaway is that intelligent connectivity is advancing as one system: production radio automation, new 6G spectrum, larger LEO constellations and faster failure recovery are all arriving together.
