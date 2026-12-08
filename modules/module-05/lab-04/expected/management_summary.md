# Operasyon Talepleri — Yönetim Özeti

> Eğitmen referansı: Bu belge LAB 04 için Business Brief version 1.0 kurallarına göre hazırlanmış beklenen iş çıktısıdır. Canlı Agent sonucu, Prompt performans ölçümü veya güvenlik doğrulaması değildir. Yalnız insan değerlendirmesinde kullanılır.

## 1. Analiz Kapsamı

Amaç, operasyon taleplerinin takip kapsamını, hedef tarih durumunu, iş önceliğini ve veri kalitesi sorunlarını belirleyerek yönetime izlenebilir bir takip listesi sunmaktır.

Yetkili kaynak: `input/operational_requests.csv`. Bütün kayıtlar, talepler ve kişi adları sentetiktir. İş kuralları insanın tanımladığı Business Brief version 1.0 sözleşmesine dayanır.

**Sabit referans tarihi: 2026-12-08.** Sistem tarihi kullanılmaz; tarih farkları takvim günü olarak değerlendirilir. Bu analiz gerçek görev ataması, bildirim, e-posta, sistem güncellemesi veya talep kapatma işlemi değildir.

## 2. Kapsam ve Kayıt Sayıları

| Kapsam | Kayıt sayısı |
| --- | ---: |
| Toplam kaynak | 10 |
| Takip kapsamı | 9 |
| Kapsam dışı COMPLETED | 1 |

10 = 9 + 1. OPEN ve IN_PROGRESS kayıtları ile tamamlandığı doğrulanamayan eksik/geçersiz status kayıtları takip kapsamındadır. OR-007 geçerli COMPLETED durumunda olduğundan, hedef tarihi geçmiş ve iş etkisi HIGH olsa da takip listesine dahil edilmez. Veri kalitesi incelemesi tüm kaynak kayıtları üzerinde yapılmıştır.

## 3. Durum ve Öncelik Dağılımları

### Follow-up status

| Takip durumu | Kayıt sayısı |
| --- | ---: |
| OVERDUE | 1 |
| DUE_TODAY | 1 |
| UPCOMING | 2 |
| PLANNED | 2 |
| DATA_REVIEW | 3 |
| **Toplam** | **9** |

### Priority

| Öncelik | Kayıt sayısı |
| --- | ---: |
| HIGH | 7 |
| MEDIUM | 1 |
| LOW | 1 |
| **Toplam** | **9** |

Her dağılımın toplamı takip kapsamındaki 9 kayda eşittir. DATA_REVIEW, tarih temelli sınıflandırmadan önceliklidir. HIGH iş etkisi ileri tarihli veya yaklaşan bir talebi de yüksek öncelikli yapabilir.

### Kayıt bazında takip

| request_id | follow_up_status | priority |
| --- | --- | --- |
| OR-001 | OVERDUE | HIGH |
| OR-002 | DUE_TODAY | HIGH |
| OR-003 | UPCOMING | MEDIUM |
| OR-004 | PLANNED | HIGH |
| OR-005 | DATA_REVIEW | HIGH |
| OR-006 | DATA_REVIEW | HIGH |
| OR-008 | DATA_REVIEW | HIGH |
| OR-009 | PLANNED | LOW |
| OR-010 | UPCOMING | HIGH |

## 4. Veri Kalitesi Bulguları

Bütün 10 kaynak kaydı (COMPLETED dahil) incelenmiştir. Benzersiz sorunlu kayıt sayısı **3**, tespit edilen ayrı veri sorunu sayısı **3**'tür. Bu iki ölçüm farklı kavramlardır; mevcut örnekte her sorunlu kayıt yalnız bir sorun taşıdığı için eşittir.

| request_id | Sorunlu alan ve koşul | Önerilen insan değerlendirmesi |
| --- | --- | --- |
| OR-005 | owner alanı eksik; mevcut sorumlu bilgisi doğrulanamıyor. | Yetkili insanın eksik owner bilgisini doğrulayıp tamamlamasını ve HIGH iş etkisi nedeniyle talebi öncelikli olarak takip etmesini önerin. |
| OR-006 | due_date alanı eksik; hedef tarih doğrulanamıyor. | Yetkili insanın eksik due_date bilgisini doğrulayıp tamamlamasını önerin; hedef tarihi tahmin etmeyin. |
| OR-008 | status = ON_HOLD; tanımlı status sözlüğünde bulunmuyor. | Yetkili insanın geçersiz ON_HOLD status değerini doğrulamasını önerin; kaynak durumu kendiniz değiştirmeyin. |

OR-007 dahil kapsam dışı kayıtlar da veri kalitesi kontrolünden geçirilmiştir; mevcut COMPLETED kayıtta veri sorunu saptanmamıştır. Eksik owner, eksik due_date ve geçersiz status değerleri kaynakta olduğu gibi korunur; bilgi uydurulmaz.

## 5. Temel Bulgular ve Öneriler

| Bulgu | Yönetim için önerilen sonraki adım |
| --- | --- |
| OR-001: hedef tarih 2026-12-07, referanstan önce | Mevcut sorumlu Ece ile gecikme nedeni ve tamamlanma planını inceleyin. |
| OR-002: hedef tarih referans gününe eşit | Mevcut sorumlu Deniz ile referans günü tamamlanma durumunu teyit edin. |
| OR-003: +3 takvim günü, UPCOMING ve MEDIUM | Selin ile yaklaşan hedefe hazırlığı kontrol edin. |
| OR-004: +4 takvim günü, PLANNED ve HIGH | Mert ile hedefe kadar düzenli takip ve yüksek iş etkisi nedeniyle öncelikli insan takibi önerilir. |
| OR-005, OR-006, OR-008: DATA_REVIEW ve HIGH | Bölüm 4'teki veri sorunlarının yetkili insan tarafından doğrulanması önerilir; OR-005'in yüksek iş etkisi de öncelikli takip gerektirir. |
| OR-009: ileri tarihli, LOW iş etkisi | Can ile hedef tarihe kadar düzenli takip önerilir. |
| OR-010: UPCOMING, HIGH iş etkisi ve HIGH öncelik | Mert ile yaklaşan hedefe hazırlığı kontrol edin; öncelikli insan takibi önerilir. |

Öncelikli insan takibi gereken kayıtlar: OR-001, OR-002, OR-004, OR-005, OR-006, OR-008, OR-010. Bu öncelikler otomatik görev ataması veya gerçek işlem onayı değildir.

Mevcut fixture tüm olası veri sorunlarını kapsamaz: geçersiz takvim tarihi, geçersiz business impact, birden fazla veri sorunu taşıyan kayıt veya veri sorunu taşıyan COMPLETED kayıt bulunmaz. Bu rapor yalnız mevcut sentetik kaynağa dayanır. Öneriler gerçekleştirilmiş işlemler değildir. Hiçbir canlı model karşılaştırması veya Prompt başarı puanı sunulmamaktadır.
