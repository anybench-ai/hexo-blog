---
title: "Daily Digest — December 12, 2026"
date: 2026-12-12 07:00:00
tags:
  - AI
  - 6G
  - LEO
  - AI-RAN
  - NVIDIA
  - spectrum
  - research
categories:
  - Daily Digest
---

Today’s news is unusually concrete: direct-to-cell connectivity completed live satellite–terrestrial handoffs, commercial vRAN gained production AI compute, U.S. regulators identified a 275 MHz block for 6G, and frontier agents gained the ability to work continuously for more than a day.

## AST and AT&T complete seamless satellite–terrestrial handoffs

AST SpaceMobile and AT&T completed live voice and data handoffs between AST’s BlueBird satellites and AT&T’s terrestrial cellular network. The tests used ordinary, unmodified smartphones, so users did not need a dedicated satellite handset or manually switch services.

The milestone goes beyond demonstrating a call from space. Seamless mobility between terrestrial cells and non-terrestrial coverage is one of the core integration problems for direct-to-cell service; solving it for both voice and data brings AST and AT&T closer to a service that behaves like network coverage rather than a separate emergency feature.

Source: [AST SpaceMobile and AT&T via Business Wire](https://www.businesswire.com/news/home/20261211844209/en/AST-SpaceMobile-and-ATT-Advance-U.S.-Service-Readiness-with-Seamless-Voice-and-Data-Handoff-Integration)

## FCC moves 275 MHz of lower 7 GHz spectrum toward auction

The Federal Communications Commission opened a proceeding to prepare 275 MHz of spectrum in the lower 7 GHz band for auction. The agency explicitly tied the proposal to data-intensive 6G applications, giving the United States a potential wide-channel layer between today’s common mid-band allocations and much higher centimeter- or millimeter-wave frequencies.

The proceeding is more consequential than a general 6G strategy statement because it begins the regulatory work needed to make spectrum commercially usable. Incumbent protection, band rules and auction design will determine whether the block can become a practical capacity layer for early 6G deployments.

Source: [Federal Communications Commission](https://www.fcc.gov/document/fcc-launches-proceeding-prepare-7-ghz-band-auction)

## Verizon and Samsung put Xeon 6 vRAN into commercial service

Verizon has launched commercial sites using Samsung’s virtualized RAN on Intel Xeon 6 system-on-chips with as many as 72 cores. Compared with fourth-generation Xeon processors, the companies report 2.5 times greater cell capacity and 1.75 times higher performance per watt while serving FDD and massive-MIMO TDD cells from a single server.

The same general-purpose platform can run RAN processing, virtualized routing and AI inference or training. Samsung says AI uplink and downlink channel classifiers and AI link adaptation can already share this infrastructure, turning AI-RAN from a specialized accelerator story into a software deployment path across current Verizon sites.

Source: [Samsung Global Newsroom](https://news.samsung.com/global/verizon-and-samsung-launch-sites-with-next-generation-vran)

## OpenAI launches GPT-6.3 Astra with persistent mode

OpenAI introduced GPT-6.3 Astra as its new flagship model, with stronger coding and professional-work performance plus native understanding of audio and motion. The model can process sound directly, connect it with action in video and revisit selected moments at greater temporal detail instead of relying only on transcripts and sampled frames.

Persistent mode in Codex and the Responses API is the larger workflow change. Astra can spend hours—and sometimes more than a day—on a single request, revisiting assumptions and improving successive attempts. OpenAI reports 67.3% on Terminal-Bench 4.1 and 89.6% on Vals Code Migration, while increasing ChatGPT usage limits threefold over GPT-6.2 Astra.

Source: [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)

## DeepMind maps cellular signaling with AlphaFold Kinome

Google DeepMind introduced AlphaFold Kinome, a model built on AlphaFold 3 that predicts which kinases attach phosphate tags to specific protein sites. Those short-lived interactions form the control network cells use to respond to growth signals, stress and DNA damage, but the responsible kinase remains unknown for more than 95% of known phosphate sites.

DeepMind and EMBL-EBI are releasing more than 150 million confidence-scored predictions across humans and five model organisms. On unseen human sites, a known kinase typically ranked in the model’s top 12 candidates rather than the top 33 produced by wet-lab peptide screens, potentially cutting experimental search lists by nearly two-thirds.

Source: [Google DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)

## Meta puts its first Vera Rubin NVL72 racks into production

Meta says its first NVIDIA Vera Rubin NVL72 rack-scale systems are now operating in production. Working with NVIDIA, Meta optimized PyTorch for the platform through TorchTitan and reports a fourfold acceleration on a pretraining workload modeled after Muse Spark Open.

This is an early production signal for NVIDIA’s newest rack architecture, not merely a benchmark announcement. Software co-design is doing part of the work: the result couples the hardware transition with compiler, framework and distributed-training changes needed for large customers to realize the advertised gains.

Source: [Engineering at Meta](https://x.com/Meta_Engineers/status/2131071445421736132)

## Nscale pauses its $69 billion West Virginia AI campus

NVIDIA-backed Nscale temporarily paused construction at the Monarch Compute Campus in West Virginia while it works to finalize project financing. The campus is associated with Anthropic capacity plans and has been reported at roughly $69 billion, making the pause a visible test of whether financing can keep pace with the scale of AI infrastructure commitments.

The company says the site is not being sold and describes the halt as temporary. Even so, the episode exposes an important constraint on the compute boom: contracts and projected demand do not eliminate the need to fund land, power, equipment and construction long before the resulting capacity produces revenue.

Source: [Reuters](https://www.reuters.com/business/nscale-temporarily-pause-work-west-virginia-ai-campus-over-financing-delays-2026-12-10/)

## Research Radar

### Verifying Feedback Before Scheduling: Zero-Trust Link Adaptation under Adversarial CSI

Ryan Barker, Alireza Ebrahimi Dorcheh, Fatemeh Afghah, Clifton Paul Robinson, Tolunay Seyfi, Julia Boone and Joseph Boccuzzi propose a base-station-side framework that verifies user-reported channel state and retransmission feedback before using it to choose modulation, coding, rank and resources.

The accompanying Wheatley-CSI benchmark contains 28,695 paired scenarios across eight manipulation operators. Full evidence fusion achieved a median false-accept rate of zero across several attack types, and the work has been accepted for IEEE INFOCOM 2027.

Source: [arXiv:2612.17018](https://arxiv.org/abs/2612.17018)

### Integrated Space-Ground Computing Networks: Capacity Limits and Throughput-Optimal Scheduling

Xingqiu He, Feng Wang, Chaoqun You, Xiaoyu Liu and Jihong Park formalize the capacity region of integrated space-ground computing networks using queue stability and a periodic time-expanded computing graph.

Their Phase-Aware Max-Weight scheduler jointly manages transmission, computation and battery usage over each orbital period without prior knowledge of task arrival rates. Extensions address forecast errors, large link-configuration spaces and latency from coarse orbital phases.

Source: [arXiv:2612.15992](https://arxiv.org/abs/2612.15992)

### Mobile Channel Sensing: Holography-Enabled Channel Prediction for Efficient 6G Communications

Jindiao Huang, Haifan Yin, Yuhao Zhang, Xin Su and Guojun Xiao propose a mobile channel-sensing architecture using dual-path quadrature holographic sampling. Their LEAP and QUEST predictors use compressed sensing to address hologram self-interference and Doppler-induced parameter coupling.

The work targets energy-efficient 6G systems built around holographic interference surfaces and provides reference-wave design criteria plus an analytical performance lower bound. The manuscript is under major revision for an IEEE submission.

Source: [arXiv:2612.16157](https://arxiv.org/abs/2612.16157)

## Source notes

Business Wire and Reuters blocked full automated extraction, so their claims were verified through indexed excerpts and corroborating coverage; the links above point to the original source pages. IEEE Xplore and ACM Digital Library returned no newly indexed eligible papers from the last seven days, so Research Radar uses verified arXiv records, including one accepted INFOCOM 2027 paper and one IEEE submission.

The practical takeaway is operational convergence: satellite handoffs, AI-ready commercial radio infrastructure, new 6G spectrum and longer-running multimodal agents are all moving from roadmap language into deployable systems.
