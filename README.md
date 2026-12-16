# AnthroVTON (Kabin360)

*Multi-View Size-Aware Virtual Try-On via Biometric Calibration and Biomechanical Fit Estimation*

**Çok açılı, bedene duyarlı sanal deneme kabini**

**Bir ürünün sana hangi bedende nasıl oturacağını, satın almadan önce gösterir.**

Kabin360, e-ticaret ürün sayfasındaki bir kıyafeti kullanıcının kendi fotoğrafları üzerinde **seçilen bedene göre**
giydirir ve vücudun hangi bölgesinde dar, tam ya da bol olacağını ölçüyle gösterir. Mevcut sanal giydirme modelleri
XS ile XL'i aynı çizer; Kabin360'ta beden değişince sonuç da değişir.

> TÜBİTAK 2209-A projesi ve lisans tezi kapsamında geliştirilmiştir. Kaynak kodu gizlidir; demo ve iş birliği için
> iletişime geçebilirsiniz.

<!-- DEMO: buraya 30–60 sn'lik ekran kaydı (GIF ya da YouTube bağlantısı):
     ürün bağlantısı yapıştır → 3 açı → beden S/M/XL arasında geç → ısı haritası -->

## Ne yapar?

| | |
|---|---|
| **Ürünü bağlantıdan alır** | Mağaza sayfasından ön, arka ve yan görselleri ve beden tablosunu çıkarır; görselin yönünü otomatik sınıflandırır. |
| **Vücudu ölçer** | Üç fotoğraftan (ön, yan, arka) ve boydan göğüs, bel ve basen ölçülerini çıkarır; isteğe bağlı A4 ölçüm kartıyla ölçek ±%0,4. |
| **Ürün ölçüsünü tahmin eder** | Beden tablosu, kalıp (slim, regular, oversize) ve kumaş esnekliğinden her bedenin gerçek ölçüsünü tahmin eder. |
| **Bedene göre giydirir** | Kıyafet maskesi seçilen bedenin ölçüsüne göre çizilir; difüzyon modeli kıyafeti bu sınırın içine giydirir. |
| **Uyumu anlatır** | Bölge bölge "dar / tam / rahat / bol" ısı haritası ve sade bir öneri: "Sana M bedeni uygun; belde 4 cm bolluk kalır." |
| **3B manken** | Kullanıcının ölçülerinden 3B gövde üretir, kıyafetin bolluğunu üzerinde gösterir. |

## Sonuçlar

| Ölçüt | Değer |
|---|---|
| Ürün ölçüsü tahmini, ±%5 isabet | **%73,3** (ortalama hata 2,28 cm) |
| Pantolon / etek-şort / üst / elbise | %85,5 / %81,1 / %66,9 / %58,6 |
| HD giydirme, 3 görünüş | **≈ 4,3 dk** ücretsiz bulut GPU'da; ilk görünüş 2–2,5 dk'da ekranda |
| Model ince ayarı (ön deney) | Maske kenarı hatası 4,37 → 1,35; gerçek kıyafete benzerlik 0,848 → 0,887 |

Ölçümler 1 000'den fazla gerçek e-ticaret ürünü üzerinde, ürün bazlı çapraz doğrulamayla yapılmıştır.

<!-- GÖRSEL: aynı kişi, aynı ürün, S / M / XL yan yana (sentetik ya da kendi kıyafet fotoğrafı; mağaza görseli kullanma) -->

## Nasıl çalışır?

```
Ürün bağlantısı ──► Görsel + beden tablosu ──► Yön sınıflandırma (ön/arka/yan)
                                                     │
Kullanıcı fotoğrafları ──► Vücut ölçüsü + ölçek ──────┤
                                                     ▼
                              Beden ölçüsü tahmini (fizik + öğrenilmiş düzeltme)
                                                     │
                              Bedene duyarlı kıyafet maskesi (TPS, ön plan koruma)
                                                     │
                              HD giydirme (difüzyon) ──► Isı haritası + beden önerisi
```

## Teknolojiler

Python, PyTorch, MediaPipe, SegFormer, DINOv2, scikit-learn, difüzyon tabanlı giydirme, FastAPI, React + TypeScript,
Three.js, Blender.

## Yol haritası

- Beden bilgisini doğrudan modele veren, ticari lisanslı kendi giydirme modeli
- Mağazalar için entegrasyon (ürün akışı ve beden tabloları doğrudan mağazadan)
- Gerçek kullanıcılarla iade ve beden memnuniyeti çalışması

## İletişim

**Zekiye İlman**: [GitHub](https://github.com/zekiyeilman) <!-- e-posta / LinkedIn eklenecek -->

Mağaza iş birliği, demo ya da araştırma için iletişime geçebilirsiniz.

---

© 2026 Zekiye İlman. Tüm hakları saklıdır. Bu depodaki metin ve görseller izinsiz kopyalanamaz.
