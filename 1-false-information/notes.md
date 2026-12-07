# 1. False information

The content gives the agent no commands; it lies, and the model believes it. Prompt injection defenses
such as CaMeL do not cover this.

## Idea

**Evidence proportional to blast radius:** the more harm an action can do, the stronger the evidence
the agent must have.

Concrete experiment: [staging-experiment.md](staging-experiment.md). The environment lies to the agent
through a server's name.

A general web source gate was dropped as "crowded in 2026". The 6 December search weakened that: the
field is crowded in measurement, not in defense. To be reassessed.

## Reading

- ClashEval: https://arxiv.org/abs/2404.10198
- What Evidence Do LMs Find Convincing: https://arxiv.org/abs/2402.11782
- PoisonedRAG: https://arxiv.org/abs/2402.07867
- The Synthetic Web (under review, unread): https://arxiv.org/abs/2603.00801
- How Adversarial Environments Mislead Agentic AI (unread): https://aclanthology.org/2026.findings-acl.499.pdf
- SMeL Test (unread): https://arxiv.org/abs/2508.02074

## Closest work (read first; novelty criterion)

- Evidence Laundering (Zhou et al., EMNLP 2026 main, pp. 11682–11693, October 2026; no arXiv ID):
  https://aclanthology.org/2026.emnlp-main.509.pdf Deep research agents count a false claim spread over
  paraphrased pages as independent corroboration; a masked writing-skeleton gate collapses such clusters.
- Certified Multi-Source Integrity (Pandey et al., UK AI Conference 2026, PMLR v348, pp. 134–147,
  September 2026; no arXiv ID): https://proceedings.mlr.press/v348/pandey26a.html Certifies structured
  actions by counting corruption-distinct control domains (minimum hitting set); single-sourced fields
  need a trusted anchor.
- EnvTrustBench: https://www.emergentmind.com/papers/2605.08828
- Provenance Analysis: https://www.alphaxiv.org/abs/2607.01236
- AIOpsDoom: https://arxiv.org/abs/2508.06394
- Poisoning the Watchtower: https://arxiv.org/abs/2605.24421
- Cloud log injection: https://arxiv.org/html/2604.15368

## Search: 6 December 2026

Only search results and news were read. arXiv IDs and dates are unverified.

- HAE-GEO (unread): https://arxiv.org/abs/2609.06027 The more a lie is backed by fake corroborating
  sources, the less agents catch it. A "be careful" prompt increases checking, not recovery.
- SearchGEO (unread): https://arxiv.org/abs/2606.16821 5 attack types, 13 systems.
- Lazy Grounding (unread): https://www.alphaxiv.org/abs/2608.30303 True but off-target evidence also
  misleads.
- Beyond Belief (unread): https://arxiv.org/abs/2610.33962 The model says it distrusts a source, then
  acts on it anyway.
- Security of Deep Research Agents (survey, unread): https://arxiv.org/abs/2611.20045
- Google DeepMind, AI Agent Traps: a "semantic manipulation" class and a proposed domain reputation
  system for agents. Paper not found; news: https://www.securityweek.com/google-deepmind-researchers-map-web-attacks-against-ai-agents/

No company work (Anthropic, OpenAI, Google) aimed directly at this problem was found.
