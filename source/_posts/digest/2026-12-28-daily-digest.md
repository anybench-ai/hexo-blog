---
title: "Daily Tech & Research Digest — December 28, 2026"
date: 2026-12-28 07:00:00
tags:
  - AI
  - 5G
  - 6G
  - satellites
  - semiconductors
  - cybersecurity
  - research
categories:
  - Daily Digest
---

Today’s strongest signal is specialization. Mobile networks are building tools for shared Upper 6 GHz spectrum, satellite operators are turning LEO fleets into operational IoT and direct-to-device systems, AI labs are adding narrow controls for cryptanalysis, and hyperscalers are pushing custom accelerators toward GPU-scale volumes.

## UAE researchers open-source an Upper 6 GHz planning tool for 5G-Advanced and 6G

etisalat UAE and Khalifa University have released an open-source, browser-accessible platform for testing how mobile networks can use the Upper 6 GHz band without disrupting incumbent services. The models draw on ITU and 3GPP references and let operators alter network layouts and protection settings before field deployment.

In one urban simulation, a 200 MHz Upper 6 GHz layer delivered 1.75 times the throughput of an 80 MHz 3.5 GHz layer near the mobile site. The coexistence findings are more nuanced: satellite-uplink interference stayed below protection thresholds in the tested layouts, fixed microwave links required frequency separation and beam steering, and co-channel Wi-Fi performance deteriorated enough to require coordinated frequency planning. The contribution is therefore not just more spectrum, but a reproducible way to test its tradeoffs.

Source: [Gulf News](https://gulfnews.com/business/uae-opens-6g-spectrum-tool-to-boost-future-mobile-links-1.500798156)

## Geespace completes the 72-satellite first phase of GEESATCOM

Geespace, the satellite subsidiary of Geely, says the final 12 spacecraft in the first phase of its GEESATCOM constellation reached their intended orbits. The completed 72-satellite network provides three to four layers of coverage between 60 degrees north and south, supports up to 450 million communications per day and is designed to serve as many as 20 million users.

The current commercial focus is low-rate IoT for connected vehicles, maritime fisheries, energy, logistics and emergency response. The roadmap is more ambitious: the next phase calls for 264 IoT NTN satellites, while a ton-class 5G NR NTN experimental satellite—designed to connect directly with existing 3GPP terminals—is scheduled for 2027. That creates a bridge from industrial telemetry toward a broader standards-based satellite cellular system.

Source: [Developing Telecoms](https://developingtelecoms.com/telecom-technology/satellite-communications-networks/21338-chinas-geespace-completes-first-phase-of-leo-satellite-iot-constellation.html)

## Google adds dedicated cryptanalysis safeguards to Gemini

Google DeepMind has begun rolling out dedicated cryptanalysis controls on Gemini Carbon and Neon. The policy explicitly prohibits using the models to break widely deployed cryptographic schemes, weaken their hardness assumptions or collapse complexity-class gaps in ways that would undermine cryptography.

DeepMind says the controls are narrow enough to preserve defensive uses. Gemini can still help migrate code to post-quantum cryptography, review software, teach standard cryptanalysis, and generate or check mathematical proofs. The distinction matters because cryptanalysis is unusually dual-use: a mathematical advance may improve defensive understanding while simultaneously threatening internet-scale security. Google acknowledges that some false refusals are inevitable and says it will refine the guardrails with cyberdefender feedback.

Source: [Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

## Trump will let the China AI-chip export bill become law without signing it

President Donald Trump now says he will allow the new China-focused AI-chip export-control package to become law without his signature. That is a concrete change from his Christmas Eve statement that he would sign it, although the practical outcome—enactment of tighter controls—remains the same.

The legislation increases oversight of advanced-chip exports and tracking, raising compliance pressure for NVIDIA, AMD and the wider semiconductor supply chain. The unsigned enactment also preserves political distance from a package whose strategic effect is to constrain China’s access to cutting-edge U.S. computing technology.

Source: [Reuters](https://www.reuters.com/world/us/trump-says-he-will-let-export-control-bill-become-law-without-his-signature-2026-12-27/)

## Custom AI accelerators are forecast to outship GPUs in the cloud in 2027

DigiTimes forecasts that custom AI accelerators from Google, Amazon and other hyperscalers will collectively outship general-purpose AI GPUs in cloud deployments during 2027. The claim is about unit volume, not necessarily revenue, performance leadership or installed compute capacity, but it marks an important change in the infrastructure mix.

Hyperscalers can optimize ASICs for stable internal workloads, reduce dependence on merchant silicon and integrate chips with their own networks and software stacks. NVIDIA’s defense remains the breadth of CUDA, networking and complete-system support. The likely result is not the disappearance of GPUs, but a more segmented market in which custom silicon absorbs predictable high-volume workloads while GPUs retain flexibility and ecosystem advantages.

Source: [DigiTimes](https://www.digitimes.com/news/a20261228PD203/google-2027-chips-amazon-hbm.html)

## OpenAI reports 1.2 billion weekly users in its first public-benefit impact report

OpenAI’s first public-benefit impact report says its products reached more than 1.2 billion weekly active users across 180 countries and territories as of October. More than 90% of weekly users access them for free, and more than half of active adults on individual plans primarily use a language other than English.

The report also says safety concerns changed the pace of frontier development during 2026: OpenAI paused training, improved tools for monitoring and stopping risky runs, and held back releases when it needed more time. Because the report is produced by OpenAI itself, the figures and impact claims should be read as company disclosures rather than independent evaluation. Still, they establish the scale at which governance, energy use, safety and access decisions now operate.

Source: [OpenAI](https://openai.com/index/pbc-impact-report-2026/)

## Starlink Mobile V2 lines up SoftBank for high-speed direct-to-device service in Japan

Starlink says SoftBank will use its Mobile V2 network to bring higher-bandwidth direct-to-device service to Japan once commercial deployment begins. The planned progression includes native voice calls, high-speed applications and streaming on ordinary phones, moving beyond the text and messaging functions typical of first-generation satellite cellular offerings.

Starlink claims the V2 satellite network will provide 100 times the data density of V1. The real test will be how that capacity is divided among users, integrated with terrestrial spectrum and approved by regulators, but the SoftBank agreement gives the next-generation service a major operator path in a demanding mobile market.

Source: [Starlink on X](https://x.com/Starlink/status/2135928205945221402)

## Research Radar

### SatToken: Reliability-Aware Token Communication for LEO Satellite-Ground Collaborative Inference

Wei Liu, Guangping Xu, Yaru Fu, Xiaoli Gong and Kang Liu jointly optimize the fraction of semantic tokens transmitted and the representation rate of each token. A calibrated receiver gate rejects unreliable outputs and requests a refined retransmission. On the AID and RSVQA-LR remote-sensing datasets, SatToken reduced cumulative transmission by 80.1% and 78.5% relative to an adaptive-token baseline while holding accepted-output risk below the prescribed 10% target.

Source: [arXiv:2612.39223](https://arxiv.org/abs/2612.39223)

### An Analytical Framework for Doppler Compensation in OFDM LEO Satellite Communications

Parisa Ramezani, Seongjoon Kang, Ki Won Sung, Vitaly Petrov and Emil Björnson derive a tractable SINR lower bound and a closed-form approximation for tolerable uncompensated Doppler. Their geometry-based framework identifies when correction can be skipped during a pass, how frequently Doppler estimates must be updated, and a lower bound on satellites per orbital plane for continuous Doppler-safe handovers. The practical value is turning compensation from an always-on assumption into a schedulable system-design choice.

Source: [arXiv:2612.38602](https://arxiv.org/abs/2612.38602)

### Priority-Safe Control of Sparse LEO Satellite Networks with Federated Capacity Booking

Hassan Khodaiemehr, Qihao Zhang, Weixiao Wang, Khadijeh Bagheri, Amin Mohajer, Maryam Bavaghar and Chen Feng introduce Sparc, a multi-timescale framework for topology construction, strict service priority and advance capacity booking in sparse LEO systems. In a 198-satellite high-latitude scenario running at three times planned traffic, Sparc delivered 99.7% on average, compared with 2.7% for TinyLEO, 31.3% for weighted priority and 62.3% for max-min fair traffic engineering.

Source: [arXiv:2612.36263](https://arxiv.org/abs/2612.36263)

## Source notes

Reuters blocked direct extraction, so its current indexed result was used and the original report remains linked. DigiTimes exposed only its indexed headline and summary without a subscription, so its ASIC shipment forecast is attributed explicitly rather than presented as a confirmed outcome. IEEE Xplore and ACM searches returned no additional eligible papers from the last seven days; Research Radar therefore uses newly verified arXiv records. Holiday-week announcements were sparse, so the Starlink–SoftBank item is four days old, but it had not appeared in the previous three digests.

**Takeaway:** Wireless and AI infrastructure are both shifting toward specialized systems—shared-spectrum tools, NTN constellations, cryptanalysis controls and custom accelerators—where deployment architecture matters as much as headline capability.
