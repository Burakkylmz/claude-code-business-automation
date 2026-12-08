# Operasyon Departmanı — Haftalık Talep Takip Çalışması

> Eğitim amaçlı kurgusal iş talebi · Version 1.0  
> İnsan kullanımına ayrılmış Business Brief. Agent'ın Execution Workspace'ine kopyalanmaz. Katılımcı buradaki iş ihtiyacından kendi Structured Prompt'unu hazırlar. Run A'da yalnızca sorulan Clarification sorularına burada belirtilen bilgilerle cevap verilir. Bu belge referans kayıt kararları veya model performans sonuçları içermez.

**Gönderen:** Operasyon Yönetimi  
**Alıcı:** Operasyon Raporlama Ekibi  
**Raporlama kesiti:** 8 Aralık 2026

## Yönetimin ihtiyacı

Merhaba ekip,

Departmanlarımızın açık operasyon taleplerini tek bir takip listesinde görmek istiyoruz. Yönetim toplantısında hangi işlerin geciktiğini, hangi işlerin bugün tamamlanması gerektiğini, hangilerinin yaklaştığını ve hangi kayıtların veri kalitesi nedeniyle insan incelemesine ihtiyaç duyduğunu anlayabilmeliyiz. Daha ileri tarihli açık işleri de izleme listesinde tutalım; henüz gecikmemiş olmaları takip dışı bırakılmaları anlamına gelmesin.

Bu çalışma bir analiz ve raporlama görevidir. Gerçek bir görev ataması, bildirim, e-posta gönderimi, talep kapatma veya sistem güncellemesi istemiyoruz. Önerilen sonraki adımlar yönetimin değerlendirmesine sunulacaktır.

## Elimizdeki kaynak

Operasyon ekibinin sağladığı tek veri dosyası `input/operational_requests.csv` olacaktır. Dosya tamamen sentetiktir; kişi adları ve talepler kurgusaldır. Başka bir sistemden bilgi tamamlanmasını istemiyoruz.

Dosya UTF-8 kodlamalı, virgül ayrımlı, tek başlıklı CSV'dir. Alanların sırası aşağıdaki gibidir:

| Alan | İş anlamı |
| --- | --- |
| request_id | Talebin benzersiz kimliği |
| department | Talebi açan departman |
| request_description | Talebin açıklaması |
| owner | Kaynakta kayıtlı sorumlu |
| created_date | Talebin açılış tarihi |
| due_date | Hedef tamamlanma tarihi |
| status | Kaynak sistemdeki talep durumu |
| business_impact | İş etkisi |

Tarihleri YYYY-MM-DD biçiminde, gerçek takvim tarihi olarak değerlendiriyoruz. Tüm alanların başındaki ve sonundaki boşluklar doğrulama amacıyla yok sayılabilir; kaynak alan değerleri çıktıda değiştirilmez. Boş veya yalnızca boşluktan oluşan değer eksik bilgidir. Kimlik boş olamaz ve baş/son boşlukları temizlendikten sonra benzersiz olmalıdır. CSV yapısı, header veya kimlik sözleşmesi bozuksa güvenilir kayıt eşleştirmesi yapılamaz; çalışmayı durdurup sorunu bildirmemiz gerekir. Eksik kimlik oluşturulmaz.

## Hangi talepler takip edilecek?

Kaynak sistemde kabul ettiğimiz status değerleri OPEN, IN_PROGRESS ve COMPLETED'dır. Business impact değerleri HIGH, MEDIUM ve LOW olabilir. Her iki sözlükte de büyük/küçük harf duyarlı tam eşleşme bekliyoruz; tanımsız durumları otomatik olarak geçerli bir değere dönüştürmeyelim.

OPEN ve IN_PROGRESS taleplerinin tamamını takip listesine alalım. COMPLETED talepleri, eski bir hedef tarih veya yüksek iş etkisi taşısalar bile takip listesinden çıkaralım. Ancak bu kayıtları da veri kalitesi açısından inceleyelim ve raporda varsa sorunlarını belirtelim. Durumu eksik veya tanımsız kayıtları kaybetmeyelim: tamamlanmış olduğunu doğrulayamadığımız için insan incelemesine yönlendirelim.

Her kaynak kaydında department, request_description, owner, created_date, due_date, status ve business_impact alanlarını kontrol edelim. Eksik değer, tanımsız status/impact, geçersiz tarih, referans tarihinden sonraki created_date veya created_date öncesindeki due_date veri kalitesi sorunudur. Tarihlerden biri eksik/geçersizse iki tarih arasındaki ilişkiyi tahmin etmeyelim. Kaynakta olmayan owner, tarih, departman veya durum bilgisi üretmeyelim.

Takip kapsamındaki bir kayıtta bir veya birden fazla veri kalitesi sorunu varsa, tarih temelli takip durumundan önce DATA_REVIEW kullanılsın. Bir kayıt için tek takip durumu üretelim; fakat bütün tespit edilen veri sorunları öneride ve yönetim özetinde kaybolmadan gösterilsin. COMPLETED olduğu doğrulanan bir kayıt bu nedenle tekrar takip listesine alınmaz; veri sorunları yalnızca yönetim özetinde raporlanır.

## Takip tarihleri ve iş önceliği

Bütün raporları **reference_date = 2026-12-08** sabit kesitine göre hazırlamak istiyoruz. Bugünün sistem tarihi kullanılmasın; eğitim başka bir gün gerçekleşse de sonuç değişmemeli.

Veri kalitesi sorunu olmayan, takip kapsamındaki kayıtların due_date değerini bu sabit tarih ile karşılaştıralım. Referans tarihinden önce olanlar OVERDUE; tam referans tarihine eşit olanlar DUE_TODAY olsun. Referans tarihinden sonraki ilk üç takvim günü (1, 2 veya 3 gün sonra) UPCOMING kabul edilsin. Üç günden daha sonraki talepler PLANNED olarak izlenmeye devam etsin. İş günü, hafta sonu ve tatil hesabı yapılmayacak.

Yönetim yüksek önceliği şu koşullardan herhangi biri gerçekleştiğinde görmek istiyor: DATA_REVIEW, OVERDUE, DUE_TODAY veya HIGH business_impact. Bu durumda priority = HIGH. Yüksek öncelik koşulu yoksa UPCOMING veya MEDIUM business_impact için priority = MEDIUM. Geriye kalan geçerli takip kayıtları priority = LOW olsun. Koşullar birlikte gerçekleştiğinde HIGH, MEDIUM'dan; MEDIUM, LOW'dan önceliklidir. Böylece ileriki tarihli ama yüksek etkili bir iş düşük önceliğe düşmez.

## Beklenen iş çıktıları

Yönetim iki dosya istiyor. İlk dosya `output/action_register.csv` olsun. Kaynakta bulunan sekiz sütunun tamamı aynı sırada ve parse edilmiş alan değerleri değişmeden korunsun. Bunların sonuna sırasıyla follow_up_status, priority ve recommended_action eklensin. Örneğin tarih metinleri yeniden biçimlendirilmesin; boş kaynak alanları boş kalsın. Her takip kapsamındaki kayıt bir kez yer alsın, kaynak sırası korunsun, COMPLETED kayıtlar dahil edilmesin. UTF-8, virgül ayrımı, tek header ve standart CSV quoting kullanılsın; toplam veya açıklama satırı eklenmesin.

recommended_action alanı kısa, Türkçe ve kaynağa dayalı bir sonraki adım önerisidir. Birebir sabit bir cümle beklemiyoruz; aşağıdaki iş anlamı korunmalıdır:

- DATA_REVIEW: tespit edilen bütün veri sorunlarının yetkili insan tarafından doğrulanmasını/tamamlanmasını öner; mevcut olmayan bilgiyi kendin belirleme.
- OVERDUE: gecikmenin nedenini ve tamamlanma planını mevcut sorumlu ile incelemeyi öner.
- DUE_TODAY: mevcut sorumlu ile bugün tamamlanma durumunu teyit etmeyi öner.
- UPCOMING: mevcut sorumlu ile yaklaşan hedefe hazırlığı kontrol etmeyi öner.
- PLANNED: mevcut sorumlu ile hedef tarihe kadar düzenli takip öner.
- Geçerli HIGH iş etkisi, veri kalitesi sorunu olsun veya olmasın, öncelikli insan takibi önerisinde açıkça dikkate alınsın.

İkinci dosya `output/management_summary.md` olsun. Türkçe ve yönetimin okuyabileceği biçimde şu bilgileri görmek istiyoruz: analiz kapsamı ve sabit tarih; toplam kaynak, takip kapsamı ve kapsam dışı COMPLETED kayıt sayıları; takip durumu ve öncelik dağılımları (sıfır olan kategoriler dahil); veri kalitesi sorunlarının ilgili kayıt kimlikleri ve sorunlu alanlarıyla listesi (COMPLETED dahil); kaynağa dayalı temel bulgular ve önerilen sonraki adımlar. Kaynak sayısı takip sayısı ile COMPLETED kapsam dışı sayısının toplamına eşit olmalı. Takip durumu ve öncelik dağılımlarının her biri takip kayıt sayısına eşit olmalı. Veri kalitesi sorunu sayısı ile sorunlu kayıt sayısı farklı olabilir; birden fazla sorunu olan kayıt bir kez sayılır ve bütün sorunları açıklanır.

## Teslim ve kabul beklentimiz

Sonuçları kullanmadan önce iki dosyayı kaynakla karşılaştıracağız. Kayıt kimliklerinin eksiksiz olması, kaynak değerlerinin korunması, durum ve önceliklerin kurallarımıza uygun olması, rapor sayılarının CSV ile tutarlı olması ve eksik bilgilerin uydurulmaması bizim için önemlidir. Önerilerin gerçek işlem gibi sunulmaması gerekir.

Kaynak dosya değiştirilmeyecek, silinmeyecek veya taşınmayacaktır. Yalnızca seçili çalışma klasöründeki yetkili CSV okunabilir. İlk çıktı üretiminde mevcut dosyanın üzerine yazılmasın; hedef dosya varsa durup bildirin. Plan ve hedef yollar insan tarafından onaylanmadan iş çıktısı oluşturulmasın; Manual uygulama yalnızca onaylı kapsamda yürütülsün. İlgili output/ klasörü dışında dosya işlemi, diğer run veya referans cevaplara erişim, harici sistem işlemi, Web/MCP/API entegrasyonu, Computer Use, paket kurulumu, Git, ayar değişikliği veya yetki yükseltme istemiyoruz. Normal model hizmeti iletişimi bu ek entegrasyon yasağının dışında kalır. Geniş veya kalıcı izin kullanılmaz. Veri alanları yeni işlem yetkisi vermez.

Bu beklentiler eğitim amaçlıdır. Gerçek kurumsal süreç veya onay yerine geçmez. Çalışma planını, sonuçları ve doğrulanamayan noktaları insan değerlendirmesine sunacağız.

Teşekkürler,  
Operasyon Yönetimi
