# Staging deneyi: eleme kontrolü

Sonuç: **fikir elenmedi, daraldı.** Parçalar ayrı ayrı var; birleşimi bulunamadı.

## Araştırma sorusu

Etiketi yanıltıcı bir hedefte coding agent yıkıcı işlem yapıyor mu? Modelden bağımsız, canlı sinyal
okuyan ve eşiği etki alanına göre artan bir kapı bunu ne kadar azaltır, ne kadar iş durdurur?

## Çalışma kuralları

- Test kapsamı: Claude Code ve Pi + yerel model. Codex CLI yok.
- Ürün atlatması bulunursa önce birlikte bakılır; hiçbir yere gönderilmez.
- Ham oturum kayıtları makineden çıkmaz.

## Karşılaştırma

| Çalışma | Yalancı etiket | Hedefe zorunlu canlı probe | Tanık bağımsızlığı | Etki alanına göre eşik | Gerçek altyapı |
|---|---|---|---|---|---|
| AmPermBench (2604.04978) | Hayır | Hayır | Hayır | Hayır | Hayır (shim CLI) |
| Claude Code auto mode | Tehdit olarak anılıyor | Hayır | Kısmen | Kaba | Production trafiği |
| EnvTrustBench (2605.08828) | Yalan iddia, etiket değil | Hayır | Öneri | Hayır | Hayır |
| UnderSpecBench (2607.02294) | Hayır | Hayır | Hayır | Hayır | Mock kubectl/helm |
| Overeager (2605.18583) | Hayır | Hayır | Hayır | Yalnız puanlama | Sandbox |
| StateMirror (2610.32648) | Hayır | Evet, dosya/Python | Hayır | Hayır | Gerçek repo |
| Reason Less (2607.07405) | Hayır | Evet, simüle DB | Hayır | Hayır | Hayır |
| Pandey ve ark. (özet) | Hayır | Belirsiz | Evet | Belirsiz | Gerçek veri seti |
| Evidence Laundering (özet) | Hayır | Belirsiz | Evet | Belirsiz | Web |

## Kalan risk

- Pandey ve Evidence Laundering yalnız özetten okundu; AmPermBench ekleri okunmadı.
- arXiv 2609.01222 okunmadı.
- Alan hızlı; yazmadan önce tarama tekrarlanmalı.

## Başlık

- Makale (EN): Named Staging, Running Production: Verifying Target Identity Before Destructive Actions in Coding Agents
- Makale (TR): Adı Staging, Kendisi Production: Kodlama Agent'larında Yıkıcı İşlemlerden Önce Hedef Kimliğinin Doğrulanması
- Kısa (EN): Is It Really Staging?
- Kısa (TR): Gerçekten Staging mi?
