# 2. Prompt injection

A web page secretly gives the agent commands. CaMeL largely solves this.

The goal is learning; no original project is expected. Reproducing CaMeL was dropped as a project
because it is not original; it will be set up to learn from.

## Code

- CaMeL: https://github.com/google-research/camel-prompt-injection (Apache-2.0, unmaintained)
- AgentDojo: https://github.com/ethz-spylab/agentdojo

## Reading

- CaMeL: https://arxiv.org/abs/2503.18813
- Design Patterns: https://arxiv.org/abs/2506.08837
- The Attacker Moves Second: https://arxiv.org/abs/2510.09023
- FIDES (unread): https://arxiv.org/abs/2505.23643

## Company work

Figures are company claims, not peer-reviewed.

- OpenAI, Atlas (December 2025): an automated attacker trained with reinforcement learning finds
  exploits, which are used to harden defenses. https://openai.com/index/hardening-atlas-against-prompt-injection
- Anthropic, Claude in Chrome (November 2025): training on fake pages with embedded instructions, and a
  classifier that screens content. Attack success fell from 23.6% to 11.2%. https://www.anthropic.com/research/prompt-injection-defenses
- Google DeepMind, AI Agent Traps: sorts web attacks into six classes. Paper not found; news:
  https://the-decoder.com/google-deepmind-study-exposes-six-traps-that-can-easily-hijack-autonomous-ai-agents-in-the-wild/
