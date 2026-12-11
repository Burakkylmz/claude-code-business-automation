# Operasyon Talep Raporu

> Eğitmen referansı — Human Only. Sentetik kaynak ve deterministik LAB sözleşmesinden hazırlanmıştır; canlı Agent çıktısı veya iş kabulü değildir.

## Kayıtlar

| request_id | department | affected_area | request_description | operational_effect | owner | status | category | disposition | priority | quality_issues |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CTX-001 | Operasyon | İş uygulaması | Depo kayıt ekranı açılmıyor; ekip yeni girişleri kaydedemiyor. | İş tamamen durdu | Sorumlu A | Açık | IT_SYSTEM | ACTIVE | HIGH |  |
| CTX-002 | Lojistik | Depo ekipmanı | Etiket yazıcısı aralıklı çalışıyor; paketler elle etiketleniyor. | İş yavaşladı | Sorumlu B | İşlemde | EQUIPMENT | ACTIVE | MEDIUM |  |
| CTX-003 | İdari İşler | Bina altyapısı | Toplantı odasının aydınlatması için bakım talebi açıldı; başka oda kullanılabiliyor. | İş devam ediyor | Sorumlu C | Açık | FACILITY | ACTIVE | LOW |  |
| CTX-004 | Finans | İş akışı | Haftalık mutabakat kontrol listesinin güncellenmesi istendi. | İş devam ediyor | Sorumlu D | Açık | PROCESS | ACTIVE | LOW |  |
| CTX-005 | Müşteri Hizmetleri | İş uygulaması | Talep kayıt ekranındaki kesinti giderildi; kayıt işlemleri yeniden başladı. | İş tamamen durdu | Sorumlu E | Tamamlandı | IT_SYSTEM | CLOSED | NONE |  |
| CTX-006 | Operasyon | Depo ekipmanı | Barkod okuyucu arızası nedeniyle kayıtlar elle giriliyor; sorumlu henüz belirlenmemiş. | İş yavaşladı |  | Açık | EQUIPMENT | REVIEW | UNDETERMINED | MISSING_OWNER |

## Özet

| metric | count |
| --- | --- |
| total_requests | 6 |
| active_requests | 4 |
| review_requests | 1 |
| closed_requests | 1 |
| high_priority | 1 |
| medium_priority | 1 |
| low_priority | 2 |
| undetermined_priority | 1 |
| none_priority | 1 |
| records_with_issues | 1 |
| total_quality_issues | 1 |

## Bulgular ve Sınırlamalar

- CTX-006: owner alanı boş; MISSING_OWNER nedeniyle REVIEW / UNDETERMINED. Sorumlu uydurulmadı; insan incelemesi gerekir.
- CTX-005: kaynak durumu Tamamlandı olduğu için geçmişteki iş durmasına rağmen CLOSED / NONE; aktif takip ve öncelik sayılarına dahil edilmez.
- Aktif kayıtlar arasında bir HIGH, bir MEDIUM ve iki LOW bulunur; öncelik yalnız sözleşmeye uygun geçerli iş etkisinden türetilmiştir.

- Yalnız ilgili sentetik kaynak değerlendirilmiştir. Gerçek talep açma, atama, kapatma, bildirim veya sistem işlemi yapılmamıştır.
- Bu dosya beklenen iş içeriğini gösterir; canlı Plan/Manual, izin uygulaması, Instruction Loading, kaynak koruması veya bağımsız canlı kabul kanıtı değildir.
