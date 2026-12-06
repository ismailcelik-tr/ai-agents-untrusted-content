# 1. Yalan bilgi

İçerik agent'a komut vermez, yalan söyler; model doğru sanar. CaMeL gibi prompt injection savunmaları
bunu kapsamaz.

## Fikir

**Etki alanına orantılı kanıt:** işlem ne kadar zarar verebiliyorsa agent'tan o kadar güçlü kanıt istenir.

Somut deney: [staging-deneyi.md](staging-deneyi.md). Ortam agent'a sunucunun adıyla yalan söyler.

Genel web kaynak kapısı "2026'da kalabalık" diye elenmişti. 6 Aralık taraması bunu zayıflattı: alan
ölçümde kalabalık, savunmada değil. Yeniden değerlendirilecek.

## Okuma

- ClashEval: https://arxiv.org/abs/2404.10198
- What Evidence Do LMs Find Convincing: https://arxiv.org/abs/2402.11782
- PoisonedRAG: https://arxiv.org/abs/2402.07867
- The Synthetic Web (hakem sürecinde, okunmadı): https://arxiv.org/abs/2603.00801
- How Adversarial Environments Mislead Agentic AI (okunmadı): https://aclanthology.org/2026.findings-acl.499.pdf
- SMeL Test (okunmadı): https://arxiv.org/abs/2508.02074

## En yakın çalışmalar (önce okunacak, eleme kriteri)

- Evidence Laundering: https://aclanthology.org/2026.emnlp-main.509.pdf
- Certified Multi-Source Integrity: https://proceedings.mlr.press/v348/pandey26a.html
- EnvTrustBench: https://www.emergentmind.com/papers/2605.08828
- Provenance Analysis: https://www.alphaxiv.org/abs/2607.01236
- AIOpsDoom: https://arxiv.org/abs/2508.06394
- Poisoning the Watchtower: https://arxiv.org/abs/2605.24421
- Cloud log injection: https://arxiv.org/html/2604.15368

## Tarama: 6 Aralık 2026

Yalnız arama sonuçları ve haberler okundu. arXiv numaraları ve tarihler doğrulanmadı.

- HAE-GEO (okunmadı): https://arxiv.org/abs/2609.06027 Yalan sahte çoklu kaynakla desteklendikçe
  agent yakalayamıyor. "Dikkatli ol" uyarısı kontrolü artırıyor, doğru cevaba dönüşü değil.
- SearchGEO (okunmadı): https://arxiv.org/abs/2606.16821 5 saldırı türü, 13 sistem.
- Lazy Grounding (okunmadı): https://www.alphaxiv.org/abs/2608.30303 Doğru ama konu dışı kanıt da
  yanıltıyor.
- Beyond Belief (okunmadı): https://arxiv.org/abs/2610.33962 Model "güvenmiyorum" deyip yine kaynağa
  göre davranıyor.
- Security of Deep Research Agents (survey, okunmadı): https://arxiv.org/abs/2611.20045
- Google DeepMind, AI Agent Traps: "semantic manipulation" sınıfı ve agent'lar için domain reputation
  önerisi. Makale bulunamadı; haber: https://www.securityweek.com/google-deepmind-researchers-map-web-attacks-against-ai-agents/

Şirketlerden (Anthropic, OpenAI, Google) bu probleme doğrudan odaklanan çalışma bulunamadı.
