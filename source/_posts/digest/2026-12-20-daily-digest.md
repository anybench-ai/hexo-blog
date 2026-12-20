---
title: Daily Digest — December 20, 2026
date: 2026-12-20 07:00:00
tags:
  - AI
  - 6G
  - LEO satellites
  - local inference
  - wireless
categories:
  - Daily Digest
---

Today’s developments center on deployment: more spectrum for direct-to-phone satellites, another large LEO launch, local open models, verifiable inference and network intelligence that can explain and police its own decisions.

## FCC moves to widen satellite-to-phone access across six more bands

The FCC proposed expanding its Supplemental Coverage from Space framework beyond the five terrestrial bands already authorized for satellite-to-phone service. The new proposal covers six additional bands, including AWS-1, AWS-3 and the 800 MHz Enhanced Specialized Mobile Radio band, and would license compatible handsets by rule rather than forcing operators to seek repeated device waivers. If adopted, the changes would give satellite and mobile partners substantially more flexibility to build direct-to-device coverage around existing terrestrial spectrum holdings.

Source: [MLQ](https://mlq.ai/news/fcc-proposes-satellite-to-phone-service-in-six-more-wireless-bands/)

## SpaceX launches 24 satellites for rival Amazon Leo

A Falcon 9 lifted off from Cape Canaveral on December 19 carrying 24 Amazon Leo broadband satellites. The mission pushed Amazon’s deployed constellation past 450 spacecraft and marked the fourth Falcon 9 launch for the network. Beyond the fleet count, the flight highlights an unusual competitive dependency: Amazon is building a broadband constellation to challenge Starlink while relying in part on SpaceX to reach orbit.

Source: [Space.com](https://www.space.com/space-exploration/launches-spacecraft/spacex-falcon-9-amazon-leo-internet-satellites-lf-4-launch)

## Qualcomm completes its AI Motive acquisition

Qualcomm said it completed the acquisition of AI Motive, whose software covers autonomous-driving perception, planning and policy. The technology will strengthen Snapdragon Ride as Qualcomm builds a more complete automotive stack spanning compute, connectivity and software. It also fits the company’s broader strategy of applying its edge-AI platform beyond phones to vehicles, robots and other intelligent machines.

Source: [Qualcomm](https://x.com/Qualcomm/status/2134091409057632633)

## Anthropic makes verifiable AI inference up to 30× faster

Anthropic updated FlashProve, its open-source research prototype for proving that a provider ran the model it claimed to run. Proving throughput is now up to 30 times higher than in the earlier release, reaching 3,680 tokens per second per H100 for 1,000-token requests. The system can also prove that a specified safeguard ran on a request and response while keeping the provider’s model architecture private—useful groundwork for auditable outsourced inference.

Source: [Anthropic](https://www.anthropic.com/research/progress-on-flashprove)

## Meta releases Muse Glimmer 1.5 for local agentic work

Muse Glimmer 1.5 is a dense 30-billion-parameter open-weight model designed for local coding, tool use and multimodal agent workflows. Meta released the model in full precision and quantized formats, alongside DFlash-2 drafter models for speculative decoding. The release reflects a broader shift toward capable agents that can run on workstations and high-end personal computers instead of requiring every interaction to cross a cloud API.

Source: [Meta AI Research](https://research.meta.ai/blog/muse-glimmer-1-5)

## DS4 brings DeepSeek 4 inference to Metal, CUDA and ROCm

Redis creator Salvatore Sanfilippo released DS4, a local inference engine for DeepSeek 4 Flash and Pro with support for Apple Metal, NVIDIA CUDA and AMD ROCm. Its cross-platform focus gives developers a new path for experimenting with the models on personal and workstation-class hardware. The project arrived with unusually fast GitHub momentum, suggesting strong demand for simpler local runtimes around newly released open models.

Source: [GitHub](https://github.com/antirez/ds4)

## OpenClaw adds Hugging Face Llama App support

OpenClaw now integrates with Hugging Face’s Llama App on macOS, allowing users to select and run compatible open models locally for agent tasks. The integration keeps private data on the user’s machine and reduces dependence on hosted inference services. It is another practical layer in the rapidly maturing local-agent stack: model discovery, installation and tool-using orchestration are becoming easier to connect.

Source: [Hugging Face](https://x.com/huggingface/status/2133850688589312034)

## Research Radar

### Symbolic AI makes mobile-network reinforcement learning operationally verifiable

Abhishek Duttagupta, MohammadErfan Jabbari, Claudio Fiandrino, Marco Fiore and Joerg Widmer present SYMBXRL, a framework that translates deep-reinforcement-learning policies into symbolic explanations, checks live behavior against trusted baselines and steers actions when faults appear. Across network slicing, Massive MIMO scheduling and adaptive video, the system identifies low-confidence trajectories, cuts rebuffering by more than 30% and improves median Massive MIMO reward by 12%. The work has been accepted by IEEE Transactions on Mobile Computing.

Source: [arXiv:2612.27424](https://arxiv.org/abs/2612.27424)

### Optical LEO downlinks expose the limit of site diversity

David Fernández Iglesias and colleagues compare a one-meter optical ground station at an observatory with networks of portable 0.28-meter stations across four LEO orbits. Several small stations can compensate for cloud cover at lower altitudes, but they cannot overcome aperture-driven link loss at long slant ranges; even extremely dense deployment fails for the highest orbit under the baseline margin. The results turn a familiar diversity-versus-aperture tradeoff into concrete network-sizing guidance.

Source: [arXiv:2612.26836](https://arxiv.org/abs/2612.26836)

### Delay-Doppler geometry detects spoofed 6G sensing targets

Azadeh Tabeshnezhad, Milad Tatar Mamaghani, A. Lee Swindlehurst, Tommy Svensson and Erik Ström study replay attacks against cooperative multistatic integrated sensing and communication. Their detector asks whether delay-Doppler observations from several receivers can all correspond to one physical target position and velocity. Joint processing outperforms delay-only or Doppler-only checks, while the analysis identifies geometric blind zones and shows how additional, angularly diverse receivers reduce them.

Source: [arXiv:2612.26824](https://arxiv.org/abs/2612.26824)

## Takeaway

Local AI, verifiable inference and expanded non-terrestrial spectrum are converging on the same goal: making advanced intelligence deployable, trustworthy and available beyond centralized clouds.
