# YZ Oyun Yarışması

Her hafta iki yapay zekâ aynı prompt'la birer web oyunu yapıyor ve yarışıyor.

## Seri

- 4 hafta, her hafta 1 oyun.
- ChatGPT, Gemini ve Claude ikişerli yarışır.
- İlk oyunu kanal seçer, sonrakileri izleyiciler yorumlardan seçer.

## Eşleşmeler

| Hafta | Eşleşme |
|---|---|
| Hafta 1 | ChatGPT vs Gemini |
| Hafta 2 | ChatGPT vs Claude |
| Hafta 3 | Gemini vs Claude |
| Hafta 4 | Final: puanı en yüksek iki model |

## Kodlama ajanları

| Model | Ajan |
|---|---|
| ChatGPT | Codex CLI |
| Gemini | Gemini CLI |
| Claude | Claude Code |

## Adillik kuralları

- Her modele birebir aynı ilk prompt verilir.
- Turlar eş zamanlıdır: iki model aynı anda başlar, erken biten bekler, ek iş verilmez.
- Her tur için geri bildirim aynı şablonla ve en fazla 3 madde olarak verilir. Bir modelin oyunundan diğerine fikir taşınmaz.
- Kanal sahibi hata mesajı yapıştırabilir ama kodu elle düzeltmez.
- Tripo modelleri: modelin yazdığı prompt değiştirilmeden girilir, herkes için aynı ayarlar kullanılır, ilk çıkan sonuç alınır, model başına en fazla 6 model.
- Seri boyunca model sürümleri sabittir.

## Tur sistemi

1. **Tur 1:** Ortak prompt. Tripo listesi + yer tutucularla oynanabilir oyun.
2. **Tur 2–4:** Geri bildirim turları. Tripo modelleri Tur 2'den önce eklenir.
3. **Tur 5:** Cilalama.

## Puan kartı kriterleri

Çalışıyor mu · Oynanış · Görsellik · Hata sayısı · İzleyici oyu

## Ajanlar için kural

- Her ajan yalnızca kendi klasöründe çalışır (`hafta-N/<model>/`).
- Her tur sonunda kendi `KAYIT.md` dosyasını günceller.
- Her tur sonunda `Tur N: <özet>` mesajıyla tek commit atar.

## Oyna

- Ana sayfa: https://yiitozr.github.io/ai-oyun-yarismasi/
- Hafta 1 — ChatGPT: https://yiitozr.github.io/ai-oyun-yarismasi/hafta-1/chatgpt/
- Hafta 1 — Gemini: https://yiitozr.github.io/ai-oyun-yarismasi/hafta-1/gemini/

## Yerelde test

`index.html` dosyasına çift tıklamak GLB modellerini yüklemez (tarayıcı güvenliği). Oyunlar VS Code "Live Server" eklentisiyle veya GitHub Pages linkinden test edilir.

## Hafta sonu birleştirme

Hafta bitince `main` branch'inde iki modelin branch'i birleştirilir:

```
git merge chatgpt
git merge gemini
```

Her hafta için model adları değişir.
