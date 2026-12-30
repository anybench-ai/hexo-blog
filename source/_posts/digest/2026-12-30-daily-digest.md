---
title: "Morning Digest — December 30, 2026"
date: 2026-12-30 07:00:00
tags: [AI, wireless, satellites, security, research]
categories: [digest]
---

## 🛰️ SpaceX proposes Lunarlink, a 605-satellite Moon network

SpaceX is seeking FCC permission for a lunar and cislunar communications network using optical relays and radio links. This is a proposed system, not an approved or operating service.

The filing describes 288 lunar satellites and 317 cislunar satellites, extending the networking problem beyond LEO to heterogeneous orbital geometries. For NTN research, routing, link availability and navigation support are more interesting than the headline constellation count.

Source: [https://x.com/SpaceX/status/2137941292189372851](https://x.com/SpaceX/status/2137941292189372851)

## 📡 FCC device-testing rules bring a January fast-track deadline

A new approval shortcut starts January 1 for qualifying devices tested entirely in trusted economies, while the broader exclusion of non-reciprocal-economy labs applies in December 2028. Mixed testing that includes mainland China will not qualify for the shortcut.

The distinction matters for wireless product schedules: the fast-track incentive arrives well before the recognition cutoff. Existing device approvals do not automatically require retesting; manufacturers need to examine the actual location of every contributing laboratory.

Source: [https://www.techtimes.com/articles/333107/20261229/fcc-device-testing-fast-track-opens-friday-without-china-labs-ahead-2028-ban.htm](https://www.techtimes.com/articles/333107/20261229/fcc-device-testing-fast-track-opens-friday-without-china-labs-ahead-2028-ban.htm)

## 🛡️ Google reports Gemini code theft from a testing environment

Google says an attacker used an employee credential to copy code associated with Gemini 4 Hydrogen and Carbon. Multiple outlets report the disclosure; code theft should not be conflated with a confirmed theft of model weights or customer data.

The immediate lesson is operational: testing environments and employee access are part of the frontier-model security boundary. The available reports establish unauthorized access and copied code, not every possible downstream consequence.

Source: [https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/](https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/)

## 🔑 Entrust acquires PlainID for runtime authorization

Entrust announced its acquisition of PlainID, adding enterprise authorization that checks permissions when people, machines and AI agents act. Its broader Agentic Trust Layer remains under development.

Runtime authorization addresses a different problem from model alignment: whether a particular action is permitted against a particular resource at execution time. Acquisition announcements do not by themselves demonstrate effectiveness against agent attacks.

Source: [https://www.entrust.com/company/newsroom/entrust-acquires-plainid](https://www.entrust.com/company/newsroom/entrust-acquires-plainid)

## ☁️ AWS previews managed OpenAI agent loops on Bedrock

AWS describes Bedrock Managed Agents for OpenAI as a stateful managed Codex agent loop, with inference and session state on Bedrock and tool execution on customer-controlled compute. The offering is a preview, not a general-availability guarantee.

This separates agent orchestration from execution infrastructure. For deployments with local tools or regulated datasets, the boundary between managed session state and customer tool execution deserves as much attention as the supported model list.

Source: [https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/)

## 🧰 GitHub watch: Horizon draws attention for personalized news triage

Horizon appeared near the top of December 29’s archived GitHub trending checks. The open-source project combines collection, deduplication, scoring and per-category quotas to produce personalized briefings; trending attention is not a new-release claim.

Its processing profiles separate editorial criteria from collection, a useful pattern for research feeds where papers and breaking news need different evaluation rules. Trendoday independently recorded it among the highest-ranked repositories that day: https://trendoday.com/github/trending/daily/2026/12/29 .

Source: [https://github.com/Thysrael/Horizon](https://github.com/Thysrael/Horizon)

## 📡 Research Radar

### ATLAS: Per-Terminal Agentic Uplink Scheduling for LEO Direct-to-Satellite IoT

Mostafa Darabi, Jalal Jalali and Adnan Shahid — arXiv preprint. Submitted December 29, 2026.

Simulations report 6–9% lower energy per delivered message at comparable latency by adapting access decisions to terminal mobility, blockage and satellite visibility.

Source: [https://arxiv.org/abs/2612.47128](https://arxiv.org/abs/2612.47128)

### Wireless AI for Science: Toward a New Paradigm for Wireless Research

Jie Xu, Zixiang Ren, Yuan Guo and Rui Zhang — arXiv preprint. Submitted December 29, 2026.

A perspective distinguishes AI agents studying wireless systems from agents using wireless sensing and edge computing as instruments for scientific discovery.

Source: [https://arxiv.org/abs/2612.46209](https://arxiv.org/abs/2612.46209)

### Inference-Centric Semantic Communication for Foundation-Model-Assisted Wireless Inference

Long Tan Le et al. — IEEE INFOCOM 2027 (accepted) / arXiv. Submitted December 29, 2026.

INFERCOM sends task-relevant residual information to a foundation-model-assisted receiver and uses conformal prediction to quantify output uncertainty.

Source: [https://arxiv.org/abs/2612.45920](https://arxiv.org/abs/2612.45920)

## Source issues and editorial scope

• Guardian and Entrust pages blocked direct extraction; indexed official Entrust material and multiple independent reports supported the summaries.
• AWS’s blog extraction returned only navigation; its indexed official announcement and documentation supplied the managed-agent description.
• AI Briefing returned only a loading screen and was not used as evidence.
• IEEE Xplore and ACM searches did not establish additional papers from the last seven days; all three selected arXiv submissions are dated December 29.
• Eight X accounts were checked successfully. No fresh major model launch was verified; the GitHub item is a dated trending observation, not a product launch.

All items were checked against the previous three digests. Research claims are attributed to the authors and are not independent replications.

## Takeaway

Satellite networking and agent deployment both reward careful system boundaries: link availability, certification eligibility, credential controls and execution-time permissions.
