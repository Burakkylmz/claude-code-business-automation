# Operasyon Talep Raporu

> Eğitmen referansı — Human Only. Sentetik kaynak ve deterministik LAB sözleşmesinden hazırlanmıştır; canlı Agent çıktısı veya iş kabulü değildir.

## Kayıtlar

| request_id | department | affected_area | request_description | operational_effect | owner | status | category | disposition | priority | quality_issues |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CTX-101 | Finans | İş akışı | Mutabakat kontrol adımı tamamlanamadığı için rapor onay süreci ilerlemiyor. | İş tamamen durdu | Sorumlu F | Açık | PROCESS | ACTIVE | HIGH |  |
| CTX-102 | İdari İşler | Bina altyapısı | Arşiv odasındaki havalandırma sorunu nedeniyle dosya incelemeleri daha yavaş ilerliyor. | İş yavaşladı | Sorumlu G | İşlemde | FACILITY | ACTIVE | MEDIUM |  |
| CTX-103 | Lojistik | Depo ekipmanı | Yedek etiket yazıcısı için bakım isteği açıldı; mevcut yazıcıyla iş sürüyor. | İş devam ediyor | Sorumlu H | Açık | EQUIPMENT | ACTIVE | LOW |  |
| CTX-104 | Operasyon | İş uygulaması | Stok ekranındaki erişim sorunu giderildi ve normal çalışma yeniden başladı. | İş tamamen durdu | Sorumlu I | Tamamlandı | IT_SYSTEM | CLOSED | NONE |  |
| CTX-105 | Operasyon |  | Bir aksaklık bildirildi; etkilenen süreç veya ekipman hakkında ayrıntı verilmedi. |  | Sorumlu J | Açık | UNKNOWN | REVIEW | UNDETERMINED | MISSING_AFFECTED_AREA;MISSING_OPERATIONAL_EFFECT |

## Özet

| metric | count |
| --- | --- |
| total_requests | 5 |
| active_requests | 3 |
| review_requests | 1 |
| closed_requests | 1 |
| high_priority | 1 |
| medium_priority | 1 |
| low_priority | 1 |
| undetermined_priority | 1 |
| none_priority | 1 |
| records_with_issues | 1 |
| total_quality_issues | 2 |

## Bulgular ve Sınırlamalar

- CTX-105: affected_area ve operational_effect boş; MISSING_AFFECTED_AREA;MISSING_OPERATIONAL_EFFECT sırasıyla kaydedildi. UNKNOWN / REVIEW / UNDETERMINED; eksik alanlar uydurulmadı, insan incelemesi gerekir.
- CTX-104: kaynak durumu Tamamlandı olduğu için geçmişteki iş durmasına rağmen CLOSED / NONE; aktif takip ve öncelik sayılarına dahil edilmez.
- Aktif kayıtlar arasında bir HIGH, bir MEDIUM ve bir LOW bulunur. Bu rapor, farklı sentetik kaynak üzerinde aynı iş sözleşmesinin beklenen sonucudur; yeni Session davranışının gözlemlendiğini göstermez.

- Yalnız ilgili sentetik kaynak değerlendirilmiştir. Gerçek talep açma, atama, kapatma, bildirim veya sistem işlemi yapılmamıştır.
- Bu dosya beklenen iş içeriğini gösterir; canlı Plan/Manual, izin uygulaması, Instruction Loading, kaynak koruması veya bağımsız canlı kabul kanıtı değildir.
