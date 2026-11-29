---
title: "Morning Digest — November 28, 2026"
date: 2026-11-28 22:57:00
tags:
  - 6G
  - O-RAN
  - AI
  - LEO satellites
  - NVIDIA
categories:
  - Daily Digest
---

Today’s strongest signal is verification. Telecom operators are measuring autonomy on live networks, researchers are quantifying satellite affordability, and AI developers are adding abstention, reproducible training recipes, and deployment feedback loops.

## Taiwan opens 6G-FORMOSA for real-world ISAC and NTN testing

Taiwan’s Industrial Technology Research Institute launched 6G-FORMOSA, a shared testbed spanning integrated sensing and communication, energy efficiency, intelligent networks, 3GPP non-terrestrial networks, and multi-orbit satellite communications. The platform brings together 18 partners and has already supported technical testing for 20 companies.

Its first international trials included low-altitude drone detection using a 6G ISAC base station and an end-to-end NTN satellite link. ITRI is also working to connect the platform with the UK’s JOINER infrastructure and Spain’s Victoria Network, making it a practical bridge between national 6G research environments.

Source: [ITRI](https://www.itri.org.tw/english/ListStyle.aspx?DisplayStyle=01_content&SiteID=1&MmmID=617731531241750114&MGID=1346123013011153614)

## China Unicom puts autonomous 5G-core operations through a live-network test

China Unicom completed what the partners describe as the first standardized commercial live-network assessment of autonomy in the core-network domain. The test used production KPIs and logs under a specification jointly developed by TM Forum and the China Academy of Information and Communications Technology.

The operator scored 3.8 on TM Forum’s autonomy scale and reported a 98.3% success rate for automated 5G-core fault diagnoses. The important advance is methodological: autonomy claims can now be backed by observable, reproducible, and traceable evidence from a working network.

Source: [China Unicom release via PR Newswire](https://www.prnewswire.com/news-releases/china-unicom-completes-the-worlds-first-standardized-live-network-assessment-of-autonomous-networks-in-the-core-network-domain-advancing-industry-assessment-practices-302951477.html)

## DeepL’s Aure v2 halves real-time voice-translation delay

DeepL launched Aure v2, an end-to-end speech-to-speech model that removes separate transcription, translation, and speech-generation stages. Reinforcement learning teaches the system when it has enough context to begin translating—a difficult balance for languages where key information often arrives late in the sentence.

DeepL reports 50% lower median delay than the previous Aure model in internal tests, along with improved accuracy and expressiveness. The six launch languages are English, German, French, Spanish, Japanese, and Korean; the company notes that the benchmark results remain vendor-reported.

Source: [DeepL](https://www.deepl.com/en/press-release/aure-v2)

## Together teaches a 27B model Lao for $260 without erasing its Thai

Together AI found that Qwen3.8-27B answered Lao translation prompts in Thai. It generated about 3,800 Lao examples with Kimi-K3.1-Pro, trained a LoRA adapter through off-policy distillation, and raised the student’s full-test chrF++ score from 5.5 to 44.3—93% of the teacher’s 47.5.

The harder problem was retaining Thai, which an early training run erased. Together’s final recipe preserved that existing skill, cost about $260 across all experiments, and was published with code and settings. It is a compact case study in repairing a narrow capability without broadly retraining a model.

Source: [Together AI](https://www.together.ai/blog/distilling-kimi-into-qwen)

## BharatGen releases a document model that knows when not to answer

Patram 1.5 is a 7.8B-parameter vision-language model for scanned pages, forms, tables, charts, formulas, and code-mixed documents. Its new OCR 3.0 capability lets prompts control which region, structure, style, and level of detail to extract.

More importantly, the model adds abstention: it can say it does not know when evidence is missing, unreadable, ambiguous, or conflicting. That behavior is especially useful in records processing, where a confident fabrication is often more dangerous than a failed extraction. The gated weights use the Apache 2.0 license.

Source: [BharatGen model card on Hugging Face](https://huggingface.co/bharatgenai/Patram1.5-7B)

## Generative AI is creating an evidence crisis in UK courts

The Bureau of Investigative Journalism reviewed dozens of UK cases involving hallucinated case law, chatbot-assisted witness statements, disputed video evidence, and filings showing signs of AI generation. The cases expose two opposing risks: synthetic material entering the record and genuine evidence being dismissed as fake.

That second risk—the “liar’s dividend”—means authentication procedures must improve even when no deepfake is ultimately proven. Courts increasingly need to establish not only whether a citation or recording is genuine, but also who authored a statement and how an AI system affected it.

Source: [The Bureau of Investigative Journalism](https://www.thebureauinvestigates.com/stories/2026-11-26/ai-is-throwing-the-court-system-into-disarray)

## Nvidia pauses AI-server shipments to four Southeast Asian markets

After new U.S. controls targeted Chinese access to advanced AI compute through third-country data centers, Nvidia reportedly instructed partners including Dell and Supermicro to halt affected server shipments to Indonesia, Malaysia, Singapore, and Thailand while export licences are resolved.

The development extends chip policy from physical ownership to the identity and location of remote users. Southeast Asian telecom and data-center projects may still receive licences, but procurement schedules now depend on compliance review as well as hardware supply.

Source: [Reuters](https://www.reuters.com/world/asia-pacific/nvidia-halts-chip-shipments-southeast-asia-ft-reports-2026-11-26/)

## WhatsApp moves travel eSIM setup inside the chat app

WhatsApp is working with Verizon, Reliance Jio, Smart Communications, Smart Axiata, and other carriers to let travelers buy and install international data eSIMs without leaving the app. Availability will begin in selected countries, with users notified in-app.

The move turns a messaging platform into a carrier-distribution surface at a moment when eSIM adoption is accelerating. It also lowers the setup friction that often leaves travelers dependent on roaming plans or physical SIM purchases.

Source: [WhatsApp](https://blog.whatsapp.com/stay-connected-on-whatsapp-when-you-travel)

## Research Radar

### A Nationwide Snapshot of Starlink Affordability

Shaddi Hasan collected residential Starlink offers for more than 162,000 populated U.S. locations in October 2026. The study finds that demand surcharges of $100 to $1,500 and restrictions on cheaper plans leave service unaffordable—using a 2%-of-income threshold—for roughly 25.5 million households, including about 4.3 million affected specifically by restrictions or surcharges.

Source: [arXiv:2611.34050](https://arxiv.org/abs/2611.34050)

### From Telemetry to Intelligence: A Data-Centric Survey of O-RAN

Samara Mayhoub and colleagues survey how O-RAN data supports rule-based automation, AI/ML control, and emerging agentic systems across different control-loop timescales. Their framework classifies data by source, accessibility, abstraction level, and application, making data quality and availability explicit constraints on network intelligence.

Source: [arXiv:2611.34262](https://arxiv.org/abs/2611.34262)

### AutoRSP: An AI Agent for Radar Sensing Pipeline Design

Zhi Zheng and colleagues introduce a five-layer agent that designs radar hardware-and-software pipelines using feedback from RF simulation, sensor emulation, and execution on real edge devices rather than an LLM judge. Across robotic imaging, automotive perception, and vital-sign sensing, the generated pipelines matched or exceeded expert and closed-agent baselines.

Source: [arXiv:2611.34754](https://arxiv.org/abs/2611.34754)

## Source notes

The X credential check did not return a username, so X account collection was skipped. Reuters and WhatsApp blocked automated page retrieval; those stories were cross-checked through current telecom coverage while retaining their canonical source links. IEEE Xplore and ACM Digital Library searches did not surface additional newly indexed eligible papers, so Research Radar uses verified arXiv records submitted November 25.

## Takeaway

The day’s common thread is verification—of autonomous networks, AI evidence, multilingual models, and satellite affordability—as intelligent infrastructure moves from demos into operational systems.
