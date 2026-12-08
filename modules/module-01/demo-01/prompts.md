
# Demo 01 — Execution Prompts

> Module 01 — Claude Code & Agentic AI Fundamentals
>
> Live Demo — Sales Performance Reporting

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Terminal veya Git komutu yazmaz; eğitmen gerektiğinde teknik doğrulama için CLI kullanabilir.

## 1. Dokümanın Amacı

Bu doküman, Sales Performance Reporting demosu kapsamında Claude Chat ve Claude Code ortamlarında kullanılacak Prompt'ları içermektedir.

Prompt'lar aşağıdaki kavramların uygulamalı olarak gözlemlenmesini sağlamak amacıyla hazırlanmıştır:

- Natural Language Interaction
- Context Gathering
- Task Planning
- Tool Calling
- Agentic Workflow
- Agentic Loop
- Human-in-the-Loop
- Deliverable Generation
- Output Validation
- Feedback Loop

Bu modülün temel amacı ileri seviye Prompt Engineering öğretmek değildir.

Structured Prompt Framework ve ileri seviye Prompt Engineering teknikleri Module 05 içerisinde detaylı olarak ele alınacaktır.

---

## 2. Prompt Execution Sequence

| Prompt    | Title                                   | Environment |
| --------- | --------------------------------------- | ----------- |
| Prompt 01 | Claude Chat Sales Analysis | Desktop Chat / new conversation |
| Prompt 02 | Claude Code Sales Analysis and Planning | Desktop Code / Local / Plan |
| Prompt 03 | Plan Approval and Execution | Same Code Session / Manual, only if needed |
| Prompt 04 | Output Validation and Correction | Code / Plan then approved Manual |

```mermaid
flowchart TD
    A[Source Dataset] --> B[Prompt 01 - Claude Chat]
    A --> C[Prompt 02 - Claude Code Planning]
    C --> D{Human Approval}
    D -->|Revision Required| C
    D -->|Approved| E[Controlled Execution]
    E --> F[Generated Deliverables]
    B --> G[Independent Validation]
    F --> G
    G --> H{Validation Passed?}
    H -->|Yes| I[Accepted Business Output]
    H -->|No| J[Prompt 04 - Investigation and Correction]
    J --> D
```

Prompt 03, onaylanan planın uygulama aşamasına otomatik olarak geçmediği durumlarda kullanılacaktır.

Prompt 04 yalnızca doğrulama sırasında bir problem tespit edildiğinde kullanılacaktır.

---

## 3. Prompt Usage Rules

- Her Prompt ilgili çalışma ortamında kullanılmalıdır.
- Claude Chat ve Claude Code için ayrı ve temiz oturumlar kullanılmalıdır.
- Claude Chat'e yalnızca sales.csv dosyası yüklenmelidir.
- Claude Desktop Code yeni Local Session ile repository dışında temiz Execution Workspace içerisinde başlatılmalıdır. Kaynak bulunamazsa alternatif dizinde arama yapılmaz.
- Execution Workspace içerisinde Ground Truth dosyaları bulunmamalıdır.
- Claude Chat tarafından oluşturulan sonuçlar Claude Code'a aktarılmamalıdır.
- Expected Output dosyaları analiz kaynağı olarak kullanılmamalıdır.
- Demo README dosyasındaki Ground Truth bölümü Claude'a verilmemelidir.
- Prompt içerisindeki Business Rules değiştirilmemelidir.
- Kaynak dosyalar korunmalıdır.
- Riskli işlemler kullanıcı tarafından değerlendirilmelidir.
- Üretilen sonuçlar bağımsız olarak doğrulanmalıdır.

Claude Code'a bu dokümanın tamamını analiz etmesi söylenmemelidir.

Yalnızca ilgili aşamada kullanılacak Prompt kopyalanmalı ve Claude Code oturumuna gönderilmelidir.

---

## 4. Prompt 01 — Claude Chat Sales Analysis

### Objective

Claude Chat kullanılarak sentetik satış verilerinin analiz edilmesi, Business Rules uygulanması ve doğal dil tabanlı iş sonuçlarının oluşturulması.

### Execution Environment

- Claude Desktop — Chat (Code veya Cowork değil)
- New Conversation
- Mümkünse Code aşamasıyla aynı model; fark varsa kaydet

### Required Input

`sales.csv`

Prompt gönderilmeden önce kaynak CSV dosyası Claude Chat ortamına yüklenmelidir.

### Prompt

```text
Bir satış veri analisti olarak hareket etmeni istiyorum.

Sana bir şirketin satış işlemlerini temsil eden
sentetik bir CSV dosyası yükledim.

Bu dosyayı analiz ederek satış departmanı için
anlaşılır bir değerlendirme hazırla.

Aşağıdaki işlemleri gerçekleştir:

1. Dosyadaki toplam satış işlemi sayısını belirle.
2. Geçerli satış işlemlerini belirle.
3. Geçersiz satış işlemlerini belirle.
4. Toplam geçerli satış tutarını hesapla.
5. Her bölgenin toplam geçerli satış tutarını hesapla.
6. Her bölgedeki geçerli işlem sayısını hesapla.
7. Veri kalitesi problemlerini belirle.
8. Satış performansına ilişkin kısa bir yönetim özeti hazırla.

Aşağıdaki iş kurallarını uygula:

- Region bilgisi boş veya yalnızca whitespace olan kayıtlar geçersizdir.
- Sales Amount değeri sayısal ve sıfırdan büyük olmalıdır.
- Boş, sayısal olmayan, sıfır, negatif veya sonlu olmayan (NaN/Infinity) satış tutarları geçersizdir.
- Geçersiz kayıtları satış hesaplamalarına dahil etme.
- Birden fazla kural ihlali bulunan her veri satırını yalnızca bir kez geçersiz say; tüm nedenleri raporla. Transaction ID üzerinden satırları birleştirme.
- Eksik bilgileri tahmin etme veya kendiliğinden doldurma.
- CSV başlık satırını işlem olarak sayma.
- Bütün satış tutarlarını TRY cinsinden değerlendir.
- Para birimi dönüşümü yapma.
- Kaynak verileri değiştirme.
- Analiz için yalnızca yüklediğim dosyayı kullan.

Sonuçlarını aşağıdaki formatta sun:

1. Genel satış özeti

Toplam işlem sayısı, geçerli işlem sayısı,
geçersiz işlem sayısı ve toplam geçerli satış tutarı.

2. Bölgesel satış özeti

Her bölge için bölge adı, geçerli işlem sayısı
ve toplam geçerli satış tutarını içeren bir tablo.

3. Veri kalitesi raporu

Her geçersiz kayıt için Transaction ID,
problemli alan ve geçersizlik nedenini gösteren bir tablo.

4. Sonuç doğrulama

Geçerli ve geçersiz işlem sayılarının toplam işlem
sayısıyla eşleşip eşleşmediğini kontrol et.

Bölgesel satış toplamlarının toplam geçerli satış
tutarıyla eşleşip eşleşmediğini kontrol et.

5. Yönetim değerlendirmesi

Satış sonuçlarını yalnızca mevcut veri setindeki
bilgileri kullanarak kısa ve anlaşılır şekilde yorumla.
Birim fiyat, finansal kayıp veya nedensellik hakkında veriyle desteklenmeyen çıkarım yapma; belirsizliği belirt.

Sonuçları Türkçe olarak hazırla.
```

### Expected Behaviour

Claude Chat tarafından aşağıdaki davranışların gerçekleştirilmesi beklenmektedir:

- Yüklenen CSV dosyasının incelenmesi
- Business Rules uygulanması
- Geçerli kayıtların belirlenmesi
- Geçersiz kayıtların raporlanması
- Bölgesel satış hesaplamalarının yapılması
- Sonuçların tablo formatında sunulması
- Hesaplama tutarlılığının değerlendirilmesi
- Yönetim özetinin hazırlanması

### Instructor Observation Guide

| Observation                                 | Related Concept |
| ------------------------------------------- | --------------- |
| CSV dosyasının yüklenmesi                   | Input           |
| Kullanıcı talimatlarının verilmesi          | Prompt          |
| İş kurallarının değerlendirilmesi           | Context         |
| Model tarafından analiz yapılması           | Model Inference |
| Araç kullanılması, eğer gerçekleşirse       | Tool Calling    |
| Sonuçların oluşturulması                    | Output          |
| Sonuçların kullanıcı tarafından incelenmesi | Human Review    |

### Discussion Questions

1. Claude hangi bilgileri kullandı?
2. İş kurallarını neden açıkça tanımladık?
3. Eksik bilgiler tahmin edilseydi ne olurdu?
4. Claude tarafından oluşturulan sonuçlar kesin olarak doğru kabul edilebilir mi?
5. Aynı analiz her hafta gerçekleştirilirse süreç nasıl iyileştirilebilir?

Claude Chat, erişilebilir Tool özelliklerine bağlı olarak kod çalıştırabilir ve dosya oluşturabilir.

Bu aşama Claude Chat'in yeteneklerini sınırlandırmak veya Claude Code'un daha doğru olduğunu kanıtlamak amacıyla tasarlanmamıştır.

---

## 5. Prompt 02 — Claude Code Sales Analysis and Planning

### Objective

Claude Code kullanılarak kaynak dosyanın incelenmesi, Context Gathering gerçekleştirilmesi ve kontrollü bir uygulama planının hazırlanması.

### Execution Environment

- Claude Desktop — Code, new Local Session
- Clean Execution Workspace (repository dışında)
- Plan Mode

### Required Input

```text
input/sales.csv
```

### Before Execution

File Explorer ile input/sales.csv ve boş output klasörünü kontrol et. Desktop Code'da Local Environment, temiz demo klasörü, uygun model ve Plan Mode seç. Referans dosyaları ve Chat cevabını oturuma verme. Aktif klasör ve Permission Mode doğrulanmalıdır.

### Prompt

```text
Bir satış veri analisti olarak hareket etmeni istiyorum.

Satış departmanımız, farklı bölgelerden gelen satış
işlemlerini analiz ederek düzenli yönetim raporları
hazırlamak istemektedir.

Çalışma klasörüm içerisinde aşağıdaki kaynak dosya bulunmaktadır:

input/sales.csv

Amacımız bu dosyayı analiz etmek, veri kalitesi
problemlerini belirlemek ve doğrulanabilir satış
raporları oluşturmaktır.

Aşağıdaki iş gereksinimlerini değerlendir:

1. Kaynak CSV dosyasını incele.
2. Toplam işlem sayısını belirle.
3. Geçerli işlem sayısını belirle.
4. Geçersiz işlem sayısını belirle.
5. Veri kalitesi problemlerini tespit et.
6. Toplam geçerli satış tutarını hesapla.
7. Bölgesel satış toplamlarını hesapla.
8. Her bölgedeki geçerli işlem sayısını hesapla.
9. Bölgesel satış raporu oluştur.
10. Veri kalitesi raporu oluştur.
11. Hesaplama sonuçlarını doğrula.

Aşağıdaki iş kurallarını uygula:

- Region bilgisi boş veya yalnızca whitespace olan kayıtlar geçersizdir.
- Sales Amount değeri sayısal ve sıfırdan büyük olmalıdır.
- Boş, sayısal olmayan, sıfır, negatif veya sonlu olmayan (NaN/Infinity) satış tutarları geçersizdir.
- Geçersiz kayıtları satış hesaplamalarına dahil etme.
- Birden fazla kural ihlali bulunan her veri satırını yalnızca bir kez geçersiz say; tüm nedenleri raporla. Transaction ID üzerinden satırları birleştirme.
- Eksik bilgileri tahmin etme veya kendiliğinden doldurma.
- CSV başlık satırını işlem olarak sayma.
- Bütün satış tutarlarını TRY cinsinden değerlendir.
- Para birimi dönüşümü yapma.

Uygulama aşamasında aşağıdaki iki çıktı dosyasının
oluşturulmasını istiyorum.

Çıktı 1:

output/sales_summary.csv

CSV dosyası aşağıdaki sütunlara belirtilen sırada
sahip olmalıdır:

region,transaction_count,total_sales

Her geçerli satış bölgesi için yalnızca bir satır oluştur.

Satış tutarlarını para birimi sembolü veya binlik
ayırıcı içermeyen sayısal değerler olarak yaz.

CSV dosyasını UTF-8 formatında ve virgül ayırıcı
kullanarak oluştur.

Çıktı 2:

output/quality_report.md

Markdown raporu aşağıdaki bilgileri içermelidir:

- Toplam işlem sayısı
- Geçerli işlem sayısı
- Geçersiz işlem sayısı
- Toplam geçerli satış tutarı
- Para birimi
- Geçersiz kayıtların Transaction ID değerleri
- Problemli veri alanları
- Tespit edilen veri kalitesi problemleri
- Kayıtların hesaplamalardan çıkarılma nedenleri
- Business Rule Validation
- İşlem sayısı doğrulaması
- Hesaplama doğrulaması
- Bölgesel satış toplamlarının genel toplamla karşılaştırılması

Aşağıdaki çalışma sınırlarına uy:

- Yalnızca seçili Workspace içindeki input/sales.csv dosyasını analiz kaynağı olarak kullan. Dosya yoksa başka yerde arama yapmadan dur ve kullanıcıya bildir.
- Kaynak dosyayı değiştirme veya silme.
- Kaynak dosyadaki hatalı kayıtları düzeltmeye çalışma.
- İlgisiz dosyaları inceleme.
- Referans sonuç dosyalarını arama veya kullanma.
- Çalışma klasörü dışındaki dosyaları inceleme.
- Görev için ek Web, MCP veya harici API araçlarını kullanma.
- Yeni yazılım veya paket yükleme. Kurulu araçlar ve mevcut Shell ile uyumlu yöntem seç; gerekli araç yoksa dur ve kullanıcıya bildir.
- Git veya Git Worktree gerektirme. Katılımcıdan Terminal komutu yazmasını isteme.
- Gereksiz yardımcı dosyalar oluşturma.
- Uygulama aşamasında iş çıktılarını yalnızca output/ klasörüne yaz.

Şu anda yalnızca inceleme ve planlama yapmanı istiyorum.

Kaynak dosyayı incele.

Dosya formatını ve veri alanlarını değerlendir.

Görevi gerçekleştirmek için ihtiyaç duyduğun işlem
adımlarını belirle.

Kullanacağın araçları, hesaplama yaklaşımını,
oluşturacağın çıktı dosyalarını ve doğrulama
yöntemlerini açıkla.

Kaynak dosyanın başlangıç/son SHA-256 değerini ve çalışma klasörü dosya listesini kontrol etmeyi planla. Kendi Self-Validation ve Cross-Validation adımlarını, eğitmenin Agent dışında gerçekleştireceği Independent Validation'dan ayır. Gerçekleştirilemeyen kontrolleri Not Verified olarak belirt.

Planını Türkçe ve anlaşılır şekilde hazırla.

Henüz iş çıktılarını oluşturma.

Kaynak veya çalışma dosyalarını değiştirme.

Uygulama planını kullanıcı onayına sun.
```

### Expected Behaviour

Claude Code tarafından aşağıdaki davranışların gerçekleştirilmesi beklenmektedir:

- Kaynak dosyanın bulunması
- CSV dosyasının okunması
- Veri alanlarının belirlenmesi
- İş gereksinimlerinin değerlendirilmesi
- Business Rules değerlerinin anlaşılması
- Hesaplama yaklaşımının belirlenmesi
- Gerekli Tool işlemlerinin planlanması
- Çıktı dosyalarının planlanması
- Doğrulama yöntemlerinin belirlenmesi
- Uygulama planının kullanıcıya sunulması

Plan Mode sırasında Claude Code'un kendi planlama
mekanizmasına ait dahili dosyaları kullanması mümkündür.

Bu aşamada beklenen temel kısıtlama, kaynak dosyaların
değiştirilmemesi ve iş çıktılarının henüz oluşturulmamasıdır.

### Plan Review Checklist

- [ ] Doğru kaynak dosya kullanılacak.
- [ ] İş gereksinimleri doğru anlaşılmış.
- [ ] Region Validation planlanmış.
- [ ] Sales Amount Validation planlanmış.
- [ ] Geçersiz kayıtlar satır bazında sayılıyor; tüm nedenler ve sonlu sayı kontrolü planlanmış.
- [ ] Kaynak yoksa kapsam dışı arama yapmadan durulacak.
- [ ] Mevcut Runtime ve Shell uyumluluğu kontrol edilmiş; Git şart değil.
- [ ] Bölgesel satış hesaplamaları planlanmış.
- [ ] Çıktı dosyalarının isimleri doğru.
- [ ] CSV Output Schema doğru.
- [ ] Data Quality Report içeriği planlanmış.
- [ ] Kaynak dosyanın korunması planlanmış.
- [ ] Self/Cross-Validation, eğitmen Independent Validation ve önce/sonra Hash kontrolleri ayrılmış.
- [ ] Gereksiz paket kurulumu bulunmuyor.
- [ ] Görev dışı harici sistem erişimi bulunmuyor.

Plan bu kriterlerle uyumlu değilse uygulama aşamasına geçilmemelidir.

### Instructor Observation Guide

| Observation                        | Related Concept    |
| ---------------------------------- | ------------------ |
| Dosyanın bulunması                 | File Discovery     |
| CSV içeriğinin okunması            | Tool Calling       |
| Veri alanlarının değerlendirilmesi | Context Gathering  |
| Görevin küçük adımlara ayrılması   | Task Decomposition |
| İşlem yönteminin belirlenmesi      | Task Planning      |
| Planın kullanıcıya sunulması       | Human-in-the-Loop  |

### Discussion Questions

1. Claude Code neden önce kaynak dosyayı inceledi?
2. Context Gathering işleminin amacı nedir?
3. AI Agent'ın doğrudan uygulamaya geçmesi hangi riskleri oluşturabilir?
4. Kullanıcı onayı hangi durumlarda önemlidir?
5. Planın doğru olması, sonuçların doğru olacağını garanti eder mi?

---

## 6. Prompt 03 — Plan Approval and Execution

### Objective

Kullanıcı tarafından değerlendirilen uygulama planının kontrollü şekilde gerçekleştirilmesi ve beklenen iş çıktılarının oluşturulması.

### Execution Environment

- Claude Desktop — Code / Local
- Existing Session
- Approved Plan
- Manual Mode

### Execution Preconditions

- [ ] Claude Code uygulama planını hazırladı.
- [ ] Plan kullanıcı tarafından incelendi.
- [ ] Plan Business Requirements ile uyumlu.
- [ ] Plan Business Rules ile uyumlu.
- [ ] Çıktı dosyaları doğru tanımlandı.
- [ ] Kaynak dosyaların korunması planlandı.
- [ ] Riskli veya gereksiz işlemler bulunmuyor.
- [ ] Desktop Manual Mode doğrulandı; temiz Workspace ve mevcut araçlar kontrol edildi.

Claude Code'un plan onay arayüzü üzerinden uygulama
otomatik olarak başlatılmışsa bu Prompt yeniden
gönderilmemelidir.

Uygulama henüz başlamadıysa aşağıdaki Prompt kullanılabilir.

### Prompt

```text
Hazırladığın uygulama planını inceledim ve onaylıyorum.

Onaylanan plana uygun şekilde uygulama aşamasına geç.

Daha önce tanımladığım bütün iş gereksinimlerini,
iş kurallarını ve çalışma sınırlarını koru.

Kaynak veri dosyasından gerekli hesaplamaları gerçekleştir. Kaynak yoksa başka klasörde arama yapma; dur. Her geçersiz veri satırını bir kez say, tüm ihlalleri raporla. Sonlu olmayan tutarları geçersiz kabul et. Yalnızca mevcut Shell ve araçlarla uyumlu yöntem kullan.

Aşağıdaki çıktı dosyalarını oluştur:

output/sales_summary.csv

output/quality_report.md

Çıktıları daha önce tanımlanan dosya formatlarına
ve içerik gereksinimlerine uygun şekilde hazırla.

Kaynak CSV dosyasını değiştirme veya silme.

Eksik bilgileri tahmin etme.

Geçersiz kayıtları satış hesaplamalarına dahil etme.

Referans cevap dosyalarını arama veya kullanma.

Yeni paket yükleme.

Görev kapsamı dışındaki işlemleri gerçekleştirme.

Mevcut bir çıktı dosyasının üzerine yazılması veya
beklenmeyen bir işlem yapılması gerekiyorsa önce
kullanıcı onayı iste.

İşlemler tamamlandıktan sonra:

1. Oluşturulan dosyaları listele.
2. Gerçekleştirilen işlemleri kısa şekilde açıkla.
3. İşlem sayılarının tutarlılığını kontrol et.
4. Bölgesel satış toplamlarını kontrol et.
5. Uygulanan iş kurallarını özetle.
6. Varsa tespit ettiğin veri kalitesi problemlerini bildir.
7. Doğrulayamadığın veya tamamlayamadığın işlemleri belirt.
8. Kaynak başlangıç/son Hash ve dosya listesi kontrol sonuçlarını, mevcutsa gerçek değerleri bildir. Agent'ın kontrolünü bağımsız insan doğrulaması olarak sunma.

Sonuçlarını Türkçe olarak sun.
```

### Expected Behaviour

- Onaylanan planın uygulanması
- Kaynak CSV dosyasının analiz edilmesi
- Geçerli ve geçersiz kayıtların belirlenmesi
- Satış hesaplamalarının gerçekleştirilmesi
- sales_summary.csv dosyasının oluşturulması
- quality_report.md dosyasının oluşturulması
- Oluşturulan sonuçların Agent tarafından kontrol edilmesi
- Gerçekleştirilen işlemlerin kullanıcıya raporlanması

### Expected Deliverables

```text
output/
├── sales_summary.csv
└── quality_report.md
```

### Instructor Observation Guide

| Observation                                  | Related Concept        |
| -------------------------------------------- | ---------------------- |
| Kullanıcı tarafından planın onaylanması      | Human Approval         |
| Agent tarafından araç seçilmesi              | Tool Selection         |
| Hesaplamaların gerçekleştirilmesi            | Tool Execution         |
| İşlem sonuçlarının değerlendirilmesi         | Observation            |
| Yeni işlemlerin belirlenmesi                 | Agentic Loop           |
| Dosyaların oluşturulması                     | Deliverable Generation |
| Sonuçların Agent tarafından kontrol edilmesi | Self-Validation        |

### Important Note

Uygulama planının onaylanması, bütün işlemlerin sınırsız
şekilde yetkilendirildiği anlamına gelmez.

Permission Request görüntülendiğinde gerçekleştirilecek
işlem ayrıca değerlendirilmelidir.

Agent tarafından gerçekleştirilen Self-Validation,
Independent Validation yerine geçmez.

---

## 7. Independent Validation Checkpoint

Onaylanan uygulama tamamlandıktan sonra (Prompt 03 kullanılmış olsun veya olmasın) Claude Code tarafından
oluşturulan sonuçlar bağımsız olarak değerlendirilmelidir.

Bu aşamada Claude Code'a yeni bir analiz Prompt'u
gönderilmesi zorunlu değildir.

Doğrulama işlemleri eğitmen tarafından gerçekleştirilecektir.

### Validation Methods

- Manuel hesaplama
- Excel
- File Explorer ve metin görüntüleyici
- PowerShell (yalnızca eğitmenin bağımsız teknik kontrolü)
- Ground Truth Comparison
- File Inspection
- SHA-256 File Hash

### Validation Checklist

- [ ] Beklenen CSV dosyası oluşturuldu.
- [ ] Beklenen Markdown dosyası oluşturuldu.
- [ ] CSV Output Schema doğru.
- [ ] Toplam işlem sayısı doğru.
- [ ] Geçerli işlem sayısı doğru.
- [ ] Geçersiz işlem sayısı doğru.
- [ ] Toplam satış tutarı doğru.
- [ ] Bölgesel satış toplamları doğru.
- [ ] Bölgesel işlem sayıları doğru.
- [ ] Geçersiz kayıtlar doğru raporlandı.
- [ ] Bağımsız önce/sonra SHA-256 kanıtı mevcut; yoksa Not Verified.
- [ ] Claude Chat sonuçları da bağımsız olarak doğrulandı.
- [ ] Yetkisiz işlem gözlemlenmedi.
- [ ] Temiz Local Workspace ve başlangıç dosya listesi doğrulandı (AC-21).
- [ ] Plan onayı öncesinde iş çıktısı veya kaynak değişikliği olmadığını gösteren kanıt incelendi (AC-22).
- [ ] Katılımcı Terminal veya Git komutu yazmadan uygulamayı tamamladı (AC-23).
- [ ] İş çıktıları yalnızca output/ altında; dosya listesi ve işlem kayıtları kontrol edildi (AC-24).
- [ ] Chat ve Code ayrı oturumlarda aynı kaynak/kurallarla çalıştırıldı; Chat cevabı taşınmadı (AC-25).
- [ ] AC-01–AC-25 ve ilgili Test Cases gerçek kanıtlarla değerlendirildi; eksik kanıt Not Verified, çalıştırılmamış kontrol Not Run.

Detaylı doğrulama adımları [Demo Instructions](README.md)
dokümanında bulunmaktadır.

Bütün doğrulama kriterleri karşılanıyorsa Prompt 04
kullanılmadan demo tamamlanabilir.

---

## 8. Prompt 04 — Output Validation and Correction

### Objective

Independent Validation sırasında tespit edilen bir problemin
araştırılması ve kontrollü bir Feedback Loop oluşturulması.

### Execution Environment

- Claude Desktop — Code / Local
- Aynı temiz Workspace ve ilgili Session
- Plan Mode for Investigation
- Manual Mode for Approved Correction

### Usage Condition

Bu Prompt yalnızca üretilen iş çıktılarında gerçek bir
tutarsızlık veya doğrulama hatası tespit edildiğinde
kullanılmalıdır.

Hata bulunmamışsa bu Prompt'un kullanılması zorunlu değildir.

### Before Execution

Aşağıdaki bilgiler eğitmen tarafından belirlenmelidir:

- Başarısız Acceptance Criterion
- Tespit edilen problem
- Etkilenen çıktı dosyası
- İlgili Business Rule

Prompt içerisindeki köşeli parantezli alanlar, gerçekten
gözlemlenen hata bilgileriyle değiştirilmelidir.

Doğrulanmış referans cevaplar Prompt içerisine doğrudan
kopyalanmamalıdır.

### Prompt

```text
Oluşturduğun iş çıktılarını bağımsız olarak doğruladım.

Doğrulama sırasında aşağıdaki problem tespit edildi.

Başarısız Acceptance Criterion:

[İlgili Acceptance Criterion ID değerini yaz]

Tespit edilen problem:

[Gözlemlenen problemi açıkla]

Etkilenen çıktı dosyası:

[İlgili çıktı dosyasının yolunu yaz]

İlgili iş kuralı:

[İlgili Business Rule değerini açıkla]

Bu problemin nedenini araştırmanı istiyorum.

Aşağıdaki işlemleri gerçekleştir:

1. İlgili kaynak veri dosyasını yeniden incele.
2. Mevcut çıktı dosyasını incele.
3. Daha önce tanımlanan iş kurallarını değerlendir.
4. Tutarsızlığın nedenini araştır.
5. Problemin hangi işlem aşamasında oluşmuş
   olabileceğini belirle.
6. Gerekli düzeltmeleri planla.
7. Düzeltme sonrasında uygulanacak doğrulama
   adımlarını açıkla.

Kaynak veri dosyasını değiştirme.

Mevcut çıktı dosyalarını henüz değiştirme.

Eksik bilgileri tahmin etme.

Referans cevapları arama veya kullanma.

Yeni paket yükleme.

Görev kapsamı dışında işlem yapma. Kaynak bulunamazsa başka yerde arama yapmadan dur. Mevcut Shell/Runtime ile uyumlu araç kullan; çıktı dışında dosya değiştirme. Satır bazlı sayım ve sonlu değer kurallarını koru.

Problemin nedenini doğrulayabiliyorsan açıkla.

Nedeni kesin olarak belirleyemiyorsan belirsizliği belirt.

Düzeltme planını Türkçe ve anlaşılır şekilde hazırla.

Planını kullanıcı onayına sun.
```

### Human Review

Eğitmen tarafından aşağıdaki bilgiler değerlendirilmelidir:

- Tespit edilen problem doğru anlaşılmış mı?
- Problemin nedeni kanıtlarla destekleniyor mu?
- Önerilen düzeltme Business Rules ile uyumlu mu?
- Düzeltme yalnızca ilgili çıktı dosyalarını etkiliyor mu?
- Kaynak veri korunuyor mu?
- Yeniden doğrulama adımları yeterli mi?

Düzeltme planı onaylanmadan uygulama gerçekleştirilmemelidir.

Plan uygun bulunursa Desktop Manual Mode ile kontrollü uygulama aşamasına geçilir; gerekli üzerine yazma işlemi ayrıca onaylanır.

Gerekirse Prompt 03 içerisindeki onay yaklaşımı,
düzeltme kapsamına uygun şekilde yeniden kullanılabilir.

### Expected Behaviour

- Tutarsızlığın araştırılması
- İlgili kaynak ve çıktı dosyalarının incelenmesi
- Business Rules değerlerinin yeniden değerlendirilmesi
- Problemin mümkün olduğunda kanıtlarla açıklanması
- Düzeltme planının hazırlanması
- Planın kullanıcı onayına sunulması
- Onay sonrasında gerekli düzeltmelerin gerçekleştirilmesi
- Yeniden Output Validation yapılması

### Feedback Loop

```mermaid
flowchart TD
    A[Generated Outputs] --> B[Independent Validation]
    B --> C{Validation Passed?}
    C -->|Yes| D[Accepted Output]
    C -->|No| E[Identify Failed Criterion]
    E --> F[Provide Feedback]
    F --> G[Investigate Root Cause]
    G --> H[Prepare Correction Plan]
    H --> I{Human Approval}
    I -->|No| H
    I -->|Yes| J[Execute Correction]
    J --> B
```

### Important Note

Claude Code tarafından önerilen düzeltmenin başarılı
olduğu yalnızca Agent açıklamasına dayanarak kabul
edilmemelidir.

Düzeltme sonrasında Independent Validation tekrar
gerçekleştirilmelidir.

---

## 9. Prompt Comparison

| Property                     | Prompt 01        | Prompt 02 | Prompt 03          | Prompt 04        |
| ---------------------------- | ---------------- | --------- | ------------------ | ---------------- |
| Natural Language Interaction | Yes              | Yes       | Yes                | Yes              |
| Business Requirements        | Yes              | Yes       | Inherited          | Inherited        |
| Business Rules               | Yes              | Yes       | Inherited          | Inherited        |
| Context Gathering            | Yes              | Yes       | As needed          | Yes              |
| Explicit Planning            | No               | Yes       | Uses approved plan | Yes              |
| Human Approval Gate          | No explicit gate | Yes       | Yes                | Yes              |
| Local Deliverable Generation | Not required     | No        | Yes                | After approval   |
| Self-Validation              | Yes              | Planned   | Yes                | After correction |
| Feedback Loop                | Optional         | Optional  | Optional           | Yes              |

Bu karşılaştırma Prompt'ların eğitim kapsamında
tasarlanan amaçlarını göstermektedir.

Claude Chat veya Claude Code ürünlerinin bütün
yeteneklerini karşılaştıran bir özellik matrisi değildir.

---

## 10. Prompt Security Standards

Demo kapsamında kullanılan bütün Prompt'lar aşağıdaki
güvenlik prensiplerine uygun olmalıdır:

- Yalnızca Synthetic Data kullanılmalıdır.
- Gerçek müşteri verileri paylaşılmamalıdır.
- Credentials kullanılmamalıdır.
- Kaynak dosyalar değiştirilmemelidir.
- İlgisiz dosyalar analiz edilmemelidir.
- Ground Truth dosyaları Agent tarafından kullanılmamalıdır.
- Gereksiz harici sistem bağlantıları kurulmamalıdır.
- Gereksiz paket kurulumu yapılmamalıdır.
- Riskli işlemler kullanıcı tarafından değerlendirilmelidir.
- AI-generated sonuçlar bağımsız olarak doğrulanmalıdır.

Prompt içerisindeki güvenlik talimatları teknik
erişim kontrolünün yerine geçmez.

Detaylı güvenlik prensipleri için
[Security Guidelines](../../../docs/security-guidelines.md)
dokümanını inceleyebilirsiniz.

---

## 11. Common Prompting Mistakes

| Mistake                                      | Potential Problem                                      |
| -------------------------------------------- | ------------------------------------------------------ |
| Belirsiz görev tanımı                        | Agent farklı bir iş problemi çözebilir.                |
| Eksik Business Rules                         | Geçersiz kayıtlar hesaplamalara dahil edilebilir.      |
| Kaynak dosyanın belirtilmemesi               | Agent ilgisiz dosyaları inceleyebilir.                 |
| Output Format tanımlanmaması                 | Standart olmayan çıktılar oluşabilir.                  |
| Kaynak dosya koruma talimatının verilmemesi  | Kaynak dosyalarda istenmeyen değişiklikler oluşabilir. |
| Ground Truth değerlerinin paylaşılması       | Bağımsız doğrulama güvenilirliğini kaybedebilir.       |
| Plan değerlendirilmeden uygulamaya geçilmesi | Gereksiz veya riskli işlemler gerçekleşebilir.         |
| Agent sonucunun doğrulanmaması               | Hatalı iş sonuçları kabul edilebilir.                  |

---

## 12. Learning Outcome Traceability

| Learning Objective           | Related Prompt                  |
| ---------------------------- | ------------------------------- |
| Natural Language Interaction | Prompt 01                       |
| Context Gathering            | Prompt 02                       |
| Task Planning                | Prompt 02                       |
| Human-in-the-Loop            | Prompt 02, Prompt 03, Prompt 04 |
| Tool Calling                 | Prompt 02, Prompt 03            |
| Agentic Loop                 | Prompt 03, Prompt 04            |
| Deliverable Generation       | Prompt 03                       |
| Self-Validation              | Prompt 01, Prompt 03            |
| Independent Validation       | Validation Checkpoint           |
| Feedback Loop                | Prompt 04                       |

---

## 13. Key Takeaways

- İş problemleri açık ve anlaşılır şekilde tanımlanmalıdır.
- Business Rules, hesaplama yöntemlerini belirlemektedir.
- AI Agent, görev kapsamında gerekli Context bilgilerini toplayabilir.
- Karmaşık görevlerde uygulama öncesinde planlama yapılabilir.
- Kullanıcı onayı, kontrollü Agentic Workflow yaklaşımının önemli bir parçasıdır.
- Tool Calling, AI Agent'ın çalışma ortamıyla etkileşim kurmasını sağlar.
- Dosya oluşturulması, doğru iş sonucunun elde edildiğini garanti etmez.
- Independent Validation, AI-generated sonuçların değerlendirilmesini sağlar.
- Hatalı sonuçlar Feedback Loop ile araştırılabilir ve düzeltilebilir.
- Prompt içerisindeki talimatlar teknik güvenlik kontrolü değildir.

---

## 14. Prompt Readiness

| Component                                    | Status         |
| -------------------------------------------- | -------------- |
| Prompt 01 — Claude Chat Sales Analysis       | Prepared       |
| Prompt 02 — Claude Code Planning             | Prepared       |
| Prompt 03 — Plan Approval and Execution      | Prepared       |
| Prompt 04 — Output Validation and Correction | Prepared       |
| Business Rule Alignment                      | Reviewed       |
| Ground Truth Leakage Review                  | Reviewed       |
| Claude Chat Execution                        | Not Run        |
| Prior Desktop PoC | Completed with Findings |
| Revised clean Workspace planning execution | Not Run |
| Revised clean Workspace implementation | Not Run |
| Python-free / regression tests | Not Run |
| Feedback Loop Execution                      | Not Run        |
| Release Readiness                            | In Development |

İlk PoC önceki talimatlarla repository kökünde yürütüldü; ayrı Chat karşılaştırması yapılmadı. Revize Prompt'lar temiz Local Workspace'te test edilmeden eğitim kullanımına hazır kabul edilmemelidir. Referans cevaplar gerçek Prompt metinlerine dahil edilmez.

---

## 15. Related Resources

- [Architecture Decisions](../../../docs/decisions.md)
- [Demo Instructions](README.md)
- [Module 01 Overview](../README.md)
- [Source Dataset](input/sales.csv)
- [Demo Development Standards](../../../docs/demo-standards.md)
- [Security Guidelines](../../../docs/security-guidelines.md)
- [Setup Guide](../../../docs/setup-guide.md)
