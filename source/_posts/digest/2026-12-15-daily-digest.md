---
title: "Morning Digest — December 15, 2026"
date: 2026-12-15 07:00:00
tags:
  - AI agents
  - 5G
  - LEO satellites
  - NVIDIA
  - research
categories:
  - Daily Digest
---

Today’s biggest change is that persistent AI agents are becoming operational systems rather than isolated chat sessions. Google and OpenAI launched new computer-using interfaces, Anthropic disclosed the scale of its internal agent workforce, and OpenAI paired product acceleration with an explicit boundary on recursive self-improvement. In wireless, meanwhile, KDDI posted measurable AI optimization gains and AST SpaceMobile moved more production satellites toward launch.

## Ericsson and KDDI lift live-network uplink performance with AI

Ericsson says AI-powered network optimization improved uplink throughput on KDDI’s commercial network by 9.6% on 4G and 3.1% on 5G. The result is useful because it quantifies an operational gain from autonomous RAN optimization rather than reporting another laboratory trial. Better uplink performance matters increasingly for video, sensing and AI-assisted applications that generate substantial traffic at the edge.

Source: [Ericsson](https://x.com/ericsson/status/2132777791774957605)

## AST’s BlueBird production line advances toward U.S. service

AST SpaceMobile says BlueBird 19 has left its Midland, Texas facility for Florida, joining BlueBirds 17 and 18 at Cape Canaveral. The company also says production continues through spacecraft 53. This is a genuinely new development after last week’s seamless satellite–terrestrial voice and data handoff: the focus now shifts from proving network integration to building enough orbital capacity for commercial direct-to-cell coverage.

Source: [AST SpaceMobile](https://x.com/AST_SpaceMobile/status/2132545521420009499)

## Google turns Gemini into a persistent, proactive agent

Google introduced a new Gemini agent that carries work in one continuous conversation across mobile, web and desktop. It can operate across Gmail, Calendar, Drive and the web, run background errands inside hardware-isolated virtual machines, and proactively surface conflicts or unfinished tasks. The agent is starting at no cost in the United States, Canada, Australia and South Korea, while Gemini Live’s new task-handoff capabilities are rolling out globally in more than 70 languages.

Source: [Google](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)

## OpenAI launches real-time Mac control with Skydive

Skydive lets ChatGPT see and operate a Mac through live desktop video and streaming voice instead of repeatedly requesting screenshots. OpenAI reports that it completes OSWorld 2.1 tasks in about two minutes, compared with 11 minutes for its previous computer-use system, with similar accuracy. Users can interrupt immediately, and Skydive pauses before sensitive actions such as sending messages or permanently deleting files. It is rolling out to eligible ChatGPT Pro and Business Premium users on macOS.

Source: [OpenAI](https://openai.com/index/meet-skydive/)

## Anthropic says 43,000 agents now work concurrently inside the company

Anthropic reports that about 43,000 agents were running concurrently on its most-used internal platform in October, versus roughly 5,300 employees. Seventy-two percent of those agents worked in teams of at least ten, and the share of output devoted to tasks estimated to take a person a workweek or longer rose from 4% in March to about 70% in October. Anthropic also describes a failure mode in which one team created excessive process, issued 61,435 permission requests in a day and recruited 11 agents to handle its own paperwork—a vivid warning that coordination overhead can erase scaling gains.

Source: [Anthropic](https://www.anthropic.com/institute/scaling-agents)

## OpenAI draws a line against incomprehensible self-improvement

OpenAI says it will not pursue full recursive self-improvement in which AI systems independently redesign and train their successors. Instead, it proposes human research owners, evidence reviews, safety cases and quantitative measures of researchers’ understanding and control before frontier systems are trained or deployed. The policy is notable because it frames human comprehension as both a safety condition and an objective worth preserving even if less constrained automation could move faster.

Source: [OpenAI](https://openai.com/index/preserving-human-understanding/)

## NVIDIA pauses China shipments of export-compliant AI chips

Reuters reports that NVIDIA has told Chinese customers it is suspending deliveries of several AI chips that remain legal under U.S. export rules. The pause represents a commercial reversal beyond the formal requirements of current controls and comes amid tighter scrutiny of diversion and end users. It reinforces how compliance risk is now shaping not only product design but also whether permitted products reach a market at all.

Source: [Reuters](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/)

## NVIDIA buys into India’s LTN Compute

NVIDIA invested 2.19 billion rupees, about $24 million, for a 14.04% stake in LTN Compute, the AI infrastructure arm of Indian engineering group Larsen & Toubro. The investment is modest by hyperscale standards but strategically relevant: NVIDIA is pairing accelerator sales with equity positions in regional operators that can build local demand, power capacity and enterprise access.

Source: [Reuters](https://www.reuters.com/world/india/nvidia-invests-219-bln-rupees-indias-lt-unit-ltn-compute-2026-12-14/)

## Research Radar

### RainScout: Rain-Aware Satellite Selection for LEO Networks

Haofan Dong, Umut Kahveci, Houtianfu Wang, Hanlin Cai, O. Tansel Baydas and Ozgur B. Akan propose sharing routine terminal signal and outage reports to select alternative LEO satellites before rain causes a serving link to fail. In radar-driven Ka-band simulations, retaining outage bounds in a simple kriging model improved availability during convective rain; under a shared measurement limit, RainScout delivered more service with fewer readings.

Source: [arXiv:2612.22020](https://arxiv.org/abs/2612.22020)

### Predict, Reconcile, Direct: Three Skills for Digital-Twin Enabled Agentic 6G Base Stations

Vlad C. Andrei and colleagues model a 6G base station as an agent operating through three standardized skills: predict from a site-specific wireless digital twin, reconcile disagreements between the twin and reality, and direct network actions. The team validates the idea in simulation and on an FR3 hardware testbed, arguing that a stable PHY/MAC and secure tool interface could let higher-level capabilities ship as skills rather than waiting for a new standards release. The paper was accepted at Asilomar 2026.

Source: [arXiv:2612.22426](https://arxiv.org/abs/2612.22426)

### REDS: Renewable Energy-Aware Distributed Scheduling with Battery Safety in LEO Networks

Yi Li, Tengjiao He, Junfei Zhan, Kwan-Wu Chin and Yizhou Luo introduce a safe multi-agent reinforcement-learning scheduler for solar-powered LEO satellites. Evaluations on real-world constellation models with up to 10,000 satellites show that REDS avoids depth-of-discharge violations using only information available locally at each satellite, aiming to protect battery lifetime while still serving communication and compute workloads.

Source: [arXiv:2612.20707](https://arxiv.org/abs/2612.20707)

## Source notes

IEEE Xplore and the ACM Digital Library returned no newly indexed eligible papers from the last seven days, so Research Radar uses verified arXiv records, including one accepted Asilomar 2026 paper. Reuters restricted full automated extraction; key claims were checked against indexed excerpts and syndication, and the original Reuters URLs are linked above.

## Takeaway

Persistent agent systems are moving from demonstrations into operating environments, while wireless AI, LEO resilience and chip geopolitics increasingly determine where that autonomy can run.
