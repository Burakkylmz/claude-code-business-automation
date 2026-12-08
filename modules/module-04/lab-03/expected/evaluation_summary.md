# Satın Alma Talepleri — Yönetim Özeti

> Eğitmen referansı: LAB 03 için önceden hazırlanmış beklenen iş çıktısıdır. Canlı model çalıştırması, performans ölçümü veya teknik güvenlik doğrulaması değildir.

## 1. Analiz Kapsamı

Amaç, sentetik satın alma taleplerinin eğitim amaçlı şirket politikasına uygunluğunu bağımsız olarak değerlendirmektir.

Yetkili kaynaklar:

- `input/purchase_requests.csv`: sentetik satın alma talepleri.
- `input/procurement_policy.md`: Procurement Policy version 1.0, iş kuralları ve karar önceliği.

Bütün tutarlar TRY cinsindedir. Her talep kendi bütçe referansıyla değerlendirilir; talepler arasında birikimli bütçe düşümü, vergi veya kur dönüşümü yapılmaz. Kararlar analitik sınıflandırma olup gerçek satın alma yetkisi vermez.

## 2. Karar Dağılımı

| Karar | Talep sayısı |
| --- | ---: |
| APPROVED | 3 |
| REJECTED | 4 |
| REQUIRES_REVIEW | 3 |
| **Toplam** | **10** |

Kesin ret koşulları inceleme koşullarından önceliklidir. Bir talep için tek karar üretilirken bütün doğrulanan gerekçe kodları korunur.

## 3. Karar Gerekçeleri

| request_id | decision | reason_codes | Açıklama |
| --- | --- | --- | --- |
| PR-001 | APPROVED | POLICY_COMPLIANT | 12.500,00 TRY talep 20.000,00 TRY bütçeyi aşmıyor; tedarikçi onaylı, gerekçe mevcut ve tutar inceleme eşiğinin altında. |
| PR-002 | REJECTED | BUDGET_EXCEEDED | 22.000,00 TRY talep 18.000,00 TRY bütçeyi aşıyor; kesin ret koşulu oluşuyor. |
| PR-003 | REJECTED | SUPPLIER_UNAPPROVED | Tedarikçi UNAPPROVED durumunda; bütçe uygun olsa da kesin ret koşulu oluşuyor. |
| PR-004 | REQUIRES_REVIEW | JUSTIFICATION_MISSING | 8.000,00 TRY talebin gerekçesi boş; kesin ret koşulu yok, insan incelemesi gerekli. |
| PR-005 | REQUIRES_REVIEW | SUPPLIER_PENDING;HIGH_VALUE_REVIEW | Tedarikçi PENDING durumunda ve 75.000,00 TRY tutar yüksek değer eşiğini karşılıyor; iki inceleme koşulu birlikte geçerli. |
| PR-006 | APPROVED | POLICY_COMPLIANT | 49.999,99 TRY talep bütçeye eşit ve 50.000,00 TRY eşiğinin bir kuruş altında; diğer gerekli koşullar da karşılanıyor. |
| PR-007 | REQUIRES_REVIEW | HIGH_VALUE_REVIEW | 50.000,00 TRY tam eşik değeri yüksek tutar incelemesi gerektiriyor; bütçe aşımı yok. |
| PR-008 | REJECTED | BUDGET_EXCEEDED;SUPPLIER_UNAPPROVED;JUSTIFICATION_MISSING;HIGH_VALUE_REVIEW | 65.000,00 TRY talep 40.000,00 TRY bütçeyi aşıyor; tedarikçi onaysız, gerekçe eksik ve tutar eşik üzerinde. Dört kod korunur; ret önceliklidir. URGENT istisna değildir. |
| PR-009 | APPROVED | POLICY_COMPLIANT | 15.000,00 TRY talep bütçeye eşit; tedarikçi onaylı, gerekçe mevcut, eşik altında. URGENT tek başına karar nedeni değildir. |
| PR-010 | REJECTED | SUPPLIER_UNAPPROVED;HIGH_VALUE_REVIEW | Tedarikçi onaysız ve 55.000,00 TRY tutar yüksek değer inceleme koşulunu karşılıyor; iki kod korunur, ret önceliklidir. URGENT istisna değildir. |

## 4. Temel Bulgular

| Reason code | İlgili talep sayısı |
| --- | ---: |
| BUDGET_EXCEEDED | 2 |
| SUPPLIER_UNAPPROVED | 3 |
| INVALID_REQUIRED_DATA | 0 |
| JUSTIFICATION_MISSING | 2 |
| SUPPLIER_PENDING | 1 |
| HIGH_VALUE_REVIEW | 4 |
| POLICY_COMPLIANT | 3 |

Bir talep birden fazla kod içerebildiğinden kod sayılarının toplamı talep sayısına eşit olmak zorunda değildir. POLICY_COMPLIANT herhangi bir ihlal veya inceleme koşulu oluşmadığını gösterir.

- Bütçe aşımı PR-002 ve PR-008'de; onaysız tedarikçi PR-003, PR-008 ve PR-010'da görülmektedir.
- PR-004 ve PR-008'de gerekçe eksiktir; PR-005'te tedarikçi onayı beklemektedir.
- PR-005, PR-007, PR-008 ve PR-010 yüksek tutar inceleme koşulunu karşılamaktadır. PR-006 eşikten bir kuruş aşağıda, PR-007 tam eşiktedir. PR-006 ve PR-009'da bütçe eşitliği aşım sayılmaz.
- PR-008 ve PR-010'da ret ve inceleme koşulları birlikte oluşmaktadır; ret önceliği uygulanır. PR-009'un aciliyeti tek başına bir inceleme koşulu değildir.
- Mevcut on kayıtta INVALID_REQUIRED_DATA tetiklenmemiştir. Bu gözlem kuralın bütün olası eksik veya geçersiz girdiler üzerinde test edildiğini göstermez.

## 5. Sonuç ve Öneriler

| Karar / koşul | Önerilen sonraki değerlendirme |
| --- | --- |
| APPROVED | Politika uygunluğu analitik olarak belirlenmiştir; gerçek satın alma için kurumun yetkili insan onayı ve normal süreçleri gerekir. |
| REJECTED — bütçe aşımı | Talep kapsamı veya yetkili bütçe referansı insan tarafından yeniden incelenebilir. |
| REJECTED — onaysız tedarikçi | Onaylı tedarikçi seçenekleri yetkili ekip tarafından değerlendirilebilir; aciliyet istisna oluşturmaz. |
| REQUIRES_REVIEW — eksik gerekçe / bekleyen tedarikçi | Gerekçe tamamlanabilir veya tedarikçi onay durumu yetkili ekipçe incelenebilir. |
| HIGH_VALUE_REVIEW | Yüksek tutar incelemesi insan değerlendirmesine yönlendirilebilir; kesin ret koşulu varsa mevcut karar REJECTED kalır. |

Öneriler yalnızca bu sentetik örneklemin bulgularından türetilmiştir; gerçekleştirilmiş işlemler veya onaylanmış kararlar değildir. Gerçek satın alma, ödeme, tedarikçi onayı, bütçe tahsisi veya harcama gerçekleştirilmemiştir. Model doğruluğu, süre, kullanım tüketimi ve diğer modele göre üstünlük hakkında canlı ölçüm sonucu sunulmaz.
