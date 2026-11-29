# Teknik Borç Kütüğü

Fark edilen ama şimdi çözülmeyen sorunlar. **Açık borçlar için tek kaynak burasıdır.**
Kapanan kayıtlar: `docs/teknik-borc-arsiv.md`

> **Teknik borç nedir?** Bir işi hızlı bitirmek için kestirme yol kullanmak, sonradan
> ödenecek bir borç almak gibidir. Borç ödenmedikçe faizi (bakım zorluğu, hata riski) büyür.

> **Standart:** `~/.claude/standartlar-canli/standartlar/teknik-borc-standardi.md` (tek kaynak: SNN-Standartlar)

## Sözlük

| Terim | Türkçe karşılığı                            |
| ----- | ------------------------------------------- |
| Kütük | Bu dosya: açık teknik borçların tek listesi |

---

---

### TB-001 — Çekirdek (SNN-Abacus-Core) 4.4.0 → 5.0.0 ana sürüm geçişi incelenmeli

- **Tespit Tarihi:** 2026-11-29 (çekirdek v5.0.0 yayını; otomatik güncelleme PR'ı)
- **Öncelik:** P2 (Planlı)

#### 🟢 Sade Anlatım

- **Sorun ne?** Proje, ortak hesaplama çekirdeğinin eski ana sürümünü (4.4.0) kullanıyor; yeni ana sürüm (5.0.0) çıktı. Ana sürüm değişikliği, bazı fonksiyonların adının ya da davranışının değişmiş olabileceği anlamına gelir.
- **Benzetme:** Bütün şubelerin kullandığı hesap makinesinin yeni modeli çıktı; tuşların bir kısmı yer değiştirmiş olabilir. Eski modelde kalan şube, merkezde düzeltilen hataların düzeltmesini de almaz.
- **Çözülmezse ne olur?** Çekirdekte yapılan düzeltmeler ve yenilikler bu projeye ulaşmaz; projeler arasında aynı hesap farklı sonuç verebilir. Aradaki fark büyüdükçe geçiş zorlaşır.
- **Senden beklenen karar:** Güncelleme PR'ının kontrolleri yeşilse birleştirmeye onay; kırmızıysa geçişin ne zaman yapılacağı.

#### 🔧 Teknik Detay

- **Açıklama:** Kilit dosyasında `@snn/abacus-core` 4.4.0; hedef 5.0.0. Değişiklik ayrıntısı güncelleme PR'ının açıklamasında (çekirdeğin CHANGELOG bölümleri).
- **Kullanım (PR açılışındaki ölçüm):** 4 farklı ad, 14 import: `math`×8, `money`×3, `date`×2, `text`×1
- **Çözüm yönü:** (1) Güncelleme PR'ında kontrolleri oku. (2) Kırılan yerleri CHANGELOG'daki göç notlarına göre düzelt. (3) Yeşil olunca birleştir; bu kaydı arşive taşı.
- **Neden Şimdi Çözülmüyor:** Otomatik güncelleme PR'ı ile açıldı; inceleme ve karar proje sahibinde.
