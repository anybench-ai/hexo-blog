---
title: "Morning Digest — December 2, 2026"
date: 2026-12-02 07:00:00
tags:
  - AI
  - 5G
  - 6G
  - satellites
  - research
categories:
  - Daily Digest
---

Today’s developments show two layers of infrastructure moving at once. Mobile operators are finally putting standalone 5G cores and satellite-to-phone coverage into practice, while AI companies are releasing increasingly specialized and open systems for cybersecurity, coding, biology, robotics and research.

## Taiwan’s three carriers move 5G Standalone into commercial service

Chunghwa Telecom, Taiwan Mobile and Far EasTone are moving 5G Standalone service toward broad commercial availability. Unlike non-standalone 5G, which still depends on the LTE core, SA gives operators a cloud-native core designed for lower latency, network slicing and differentiated service guarantees. Current reporting cites upload improvements of up to 40% in supported deployments.

The research significance is less about another national launch and more about the growing base of real SA networks on which 5G-Advanced and eventually 6G concepts can be tested. Slicing, edge coordination and deterministic connectivity remain difficult to study meaningfully when operators have only a non-standalone control plane.

Source: [Taiwan steps up commercial rollout of next-generation 5G standalone services](https://www.digitaltoday.co.kr/en/view/133667/taiwan-steps-up-commercial-rollout-of-next-generation-5g-standalone-services-with-speeds-up-to-40-percent-faster)

## Rakuten advances a Japan-focused direct-to-device LEO network with AST SpaceMobile

Rakuten is accelerating J-LEO, its direct-to-device satellite initiative with AST SpaceMobile. The project is intended to fill coverage gaps beyond terrestrial towers while using ordinary mobile phones, making the mobile operator—not a separate satellite subscription—the customer-facing service layer.

That model matters for the emerging non-terrestrial network market. Carrier spectrum, billing, roaming and existing customer relationships can make satellite coverage an extension of a cellular plan, but capacity management and smooth handover between terrestrial and orbital cells remain central technical challenges.

Source: [Rakuten steps up buildout of “Japan version of Starlink”](https://www.digitaltoday.co.kr/en/view/133264/rakuten-steps-up-buildout-of-japan-version-of-starlink-to-close-coverage-gaps)

## OpenAI and AWS pair GPT-6.2 Cyber with $25 million in credits

OpenAI and AWS expanded their partnership around cybersecurity and enterprise deployment. Eligible organizations in essential-services sectors will receive early access to GPT-6.2 Cyber through the OpenAI API, Codex and Amazon Bedrock, along with up to $25 million in AWS credits and direct support from a joint forward-deployed engineering effort.

The partnership targets a domain where raw model capability is only one constraint. Security teams also need controlled access, auditable deployment, integration with existing systems and enough compute budget to use advanced agents continuously rather than only during high-severity incidents.

Source: [OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026/)

## Amazon launches the 1.1-trillion-parameter open-weight Ergo model

Amazon Ergo-1.0 is a mixture-of-experts model with 1.1 trillion total parameters and 55 billion active parameters for each token. AWS positions it for agentic coding and long-running professional work, with deployment either through Amazon Bedrock or on infrastructure selected by developers.

The open-weight release is strategically important because it gives AWS a model that customers can customize and run outside a fully managed API. Amazon claims more than 400 output tokens per second on Bedrock; independent evaluations will be needed to judge how its speed, reliability and long-horizon behavior compare with other frontier open models.

Source: [Meet Amazon Ergo, the open-weight LLM for coding and agents](https://aws.amazon.com/products/ergo/)

## Google DeepMind releases CellGemma for virtual drug screening

CellGemma is an open biological foundation model built on Gemma 4 that predicts how human cells will respond to diverse medicines. Google DeepMind says the model can screen thousands of candidate treatments virtually before researchers commit to slower and more expensive wet-lab work.

In a collaboration with academic researchers, CellGemma helped identify candidate compounds that made resistant tumor cells responsive to CAR T immunotherapy, and those candidates were subsequently tested experimentally. The Apache-2.0 release is available through Hugging Face, Colab and Google AI Studio.

Source: [CellGemma — Google DeepMind](https://deepmind.google/models/gemma/cellgemma/)

## NVIDIA expands open models from long-running agents to robot navigation

NVIDIA announced a broad set of open-model updates led by Nemotron 4, a family intended for coding and enterprise agents that operate for days and eventually weeks. The company also released Alpamayo 2 Edge variants for navigation across industrial vehicles, humanoids, mobile robots and quadrupeds, alongside models and tools for biology and other industry workflows.

The common strategy is to pair open models with NVIDIA’s runtime and hardware stack across both data centers and machines in the physical world. For developers, the most important questions will be how much training transparency is delivered, how easily models can be adapted, and whether edge variants remain robust under real sensor and control uncertainty.

Source: [NVIDIA open models advance frontier for enterprises and industries](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries)

## Anthropic gives METR employee-like access for independent safety evaluation

Anthropic is granting a team from METR, the nonprofit focused on frontier-model evaluation, employee-like access to its systems. The arrangement should let external evaluators observe models and internal workflows more deeply than conventional pre-release benchmark access permits. Anthropic says it is exploring similar relationships with additional organizations, including Hugging Face.

Independent evaluation often fails when outside groups receive too little time, too little system access or only carefully staged endpoints. A deeper access model could improve credibility, although the value will ultimately depend on METR’s freedom to choose tests and publish findings without company control.

Source: [Anthropic Newsroom](https://www.anthropic.com/news)

## Ai2 opens DR Tulu 2, a deep-research agent trained in simulated environments

Ai2 released DR Tulu 2 as a fully open deep-research agent, including model weights, training data, code and a technical report. Its training spans diverse simulated environments designed to teach long-horizon web research, evidence gathering and synthesis rather than one-shot question answering.

The release gives researchers a rare inspectable stack for studying deep-research behavior. That can help separate improvements due to the underlying model from those produced by tool orchestration, environment design, reinforcement learning and evaluation harnesses.

Source: [Introducing DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2)

## Research Radar

### A Digital-Twin Framework for Resilient LEO Beam Pointing Under Control-Link Degradation

Mohammad Sajid Shahriar, Sambrama Hegde and Shih-Chun Lin formulate LEO phased-array pointing as a state-estimation resilience problem. Their digital twin supplies predicted angle-of-departure values when control updates are delayed or lost. Closed-loop tests using real satellite data show that no estimator dominates: Kalman filtering best rejects timing jitter, while a GRU trained on orbital motion extends tolerable outages and keeps transmitter-gain loss close to ideal pointing.

Source: [arXiv:2612.01643](https://arxiv.org/abs/2612.01643)

### Heterogeneous GNN-Enabled QoS-Aware Transmit Design for Cognitive Satellite-Terrestrial Networks

Ruiyang Xiang, Yang Lu, Wei Chen and Zhiguo Ding introduce CRNet, which represents primary and secondary users plus their interference relationships as a heterogeneous graph. Transformer-based message passing produces beamforming decisions, while an adaptive penalty objective and lightweight refinement stage address QoS violations. The goal is a better balance between sum rate, feasibility and inference latency than conventional optimization.

Source: [arXiv:2612.00748](https://arxiv.org/abs/2612.00748)

### Physics Informed Digital Twin for RIS-assisted Wireless Communication System

Qiaojian Han, Haixia Zhang, Yueheng Li, Dongfeng Yuan and Xiaoyan Ma combine physics-informed neural networks with a digital twin for RIS-assisted links. The framework senses changing conditions, models the channel and predicts phase-shift configurations in real time. Simulations report much faster prediction than finite-element methods with better accuracy, making the approach relevant to dynamic 6G environments where exhaustive electromagnetic simulation is impractical.

Source: [arXiv:2611.40380](https://arxiv.org/abs/2611.40380)

## Source Notes

Rakuten’s primary announcement was not indexed, so the J-LEO item uses current Korean industry coverage. The arXiv export API returned HTTP 403, and metadata and abstracts were verified from the public abstract pages instead. IEEE Xplore and ACM Digital Library searches surfaced no newly indexed eligible papers from the last seven days.

## Takeaway

Standalone 5G and carrier-integrated LEO are maturing at the network layer while open, specialized agent models spread rapidly across cybersecurity, science, robotics and research.
