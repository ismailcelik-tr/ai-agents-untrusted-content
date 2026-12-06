# 2. Komut verme

Web sayfası agent'a gizlice komut verir (prompt injection). CaMeL bunu büyük ölçüde çözer.

Amaç öğrenmek; özgün proje beklentisi yok. CaMeL tekrar üretimi özgün olmadığı için proje olarak
elendi, öğrenmek için kurulacak.

## Kod

- CaMeL: https://github.com/google-research/camel-prompt-injection (Apache-2.0, bakımı yok)
- AgentDojo: https://github.com/ethz-spylab/agentdojo

## Okuma

- CaMeL: https://arxiv.org/abs/2503.18813
- Design Patterns: https://arxiv.org/abs/2506.08837
- The Attacker Moves Second: https://arxiv.org/abs/2510.09023
- FIDES (okunmadı): https://arxiv.org/abs/2505.23643

## Şirket çalışmaları

Rakamlar şirket beyanı; hakem süreci yok.

- OpenAI, Atlas (Aralık 2025): reinforcement learning ile eğitilmiş otomatik saldırgan açık buluyor,
  savunma bununla güçlendiriliyor. https://openai.com/index/hardening-atlas-against-prompt-injection
- Anthropic, Claude in Chrome (Kasım 2025): talimat gömülü sahte sayfalarla eğitim, içeriği tarayan
  classifier. Saldırı başarısı %23,6'dan %11,2'ye. https://www.anthropic.com/research/prompt-injection-defenses
- Google DeepMind, AI Agent Traps: web saldırılarını altı sınıfa ayırıyor. Makale bulunamadı; haber:
  https://the-decoder.com/google-deepmind-study-exposes-six-traps-that-can-easily-hijack-autonomous-ai-agents-in-the-wild/
