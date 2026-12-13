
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

Bu demoda kısa ve anlaşılır Prompt'lar kullanılır. Business Rules her iki bağımsız oturumda aynı kalır; uygulama ve düzeltme Prompt'ları aynı Session içindeki onaylı kuralları devralır. Ayrıntılı Plan Review, güvenlik ve Acceptance Criteria kontrolleri eğitmenin rehberinde korunur.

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
- Prompt içerisindeki Business Rules değiştirilmemelidir. Prompt 03 ve 04 yalnızca Prompt 02'nin kuralları aynı Session içinde geçerliyse kullanılmalıdır. Context kaybı varsa durun; Prompt 02'yi tekrar verin, planı yeniden inceleyip açıkça onaylayın.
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
Bir satış veri analisti olarak yalnızca yüklediğim sentetik sales.csv dosyasını incele; kaynağı değiştirme.

Business Rules:
- Header hariç her veri satırını ayrı işlem say; aynı Transaction ID değerine sahip satırları birleştirme.
- Region boş veya yalnızca whitespace ise ya da Sales Amount boş, sayısal olmayan, sıfır, negatif veya sonlu olmayan (NaN/Infinity) bir değerse kayıt geçersizdir.
- Geçersiz satırı bir kez say, tüm ihlal nedenlerini raporla ve satış toplamları ile bölgesel işlem sayılarından çıkar.
- Eksik bilgileri tahmin etme veya doldurma; tutarlar TRY, Currency Conversion yok.

Türkçe sonuç:
- Toplam, geçerli ve geçersiz işlem sayıları; toplam geçerli satış tutarı.
- Bölge bazında geçerli işlem sayısı ve satış toplamı tablosu.
- Her geçersiz kayıt için Transaction ID, problemli alan ve tüm nedenleri gösteren tablo.
- Geçerli + geçersiz işlem sayısının genel sayıyla ve bölgesel satış toplamlarının genel satışla eşleşmesini kontrol et.
- Kısa yönetim değerlendirmesi: yalnızca veriye dayan; desteklenmeyen birim fiyat, finansal kayıp veya nedensellik iddiası üretme, belirsizliği belirt.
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
Bir satış veri analisti olarak input/sales.csv üzerinden satış analizi ve veri kalitesi raporlamasını planla.

Business Rules:
- Header hariç her veri satırını ayrı işlem say; aynı Transaction ID değerine sahip satırları birleştirme.
- Region boş veya yalnızca whitespace ise ya da Sales Amount boş, sayısal olmayan, sıfır, negatif veya sonlu olmayan (NaN/Infinity) bir değerse kayıt geçersizdir.
- Geçersiz satırı bir kez say, tüm ihlal nedenlerini raporla ve satış toplamları ile bölgesel işlem sayılarından çıkar.
- Eksik bilgileri tahmin etme veya doldurma; tutarlar TRY, Currency Conversion yok.

Deliverables:
- output/sales_summary.csv: UTF-8, virgül ayrımlı; region,transaction_count,total_sales sırasıyla. Her geçerli bölgeye tek satır; geçerli işlem sayısı ve satış toplamı, sembolsüz/binlik ayırıcısız sayısal değerler.
- output/quality_report.md: toplam/geçerli/geçersiz işlem sayısı, geçerli satış toplamı, para birimi; her geçersiz kayıt için Transaction ID, problemli alan, veri kalitesi sorunu ve dışlama nedeni; Business Rule, işlem sayısı, hesaplama ve bölgesel toplam doğrulamaları.

Constraints:
- Yalnızca belirtilen kaynağı oku; kaynak yoksa başka yerde aramadan dur. Kaynağı düzeltme, değiştirme veya silme.
- İlgisiz, Workspace dışı ve referans cevap dosyalarına erişme. Ek Web/MCP/API, paket kurulumu, Git/Worktree veya gereksiz yardımcı dosya yok.
- Mevcut Shell/Runtime ve onaylı araçları kullan; gerekli araç yoksa dur. Katılımcıdan Terminal komutu isteme.
- Yalnız onay sonrası belirtilen iki output/ dosyasını oluştur.

Plan Mode: CSV formatını ve alanlarını incele; araçları, hesaplamaları, hedefleri ve doğrulama yöntemlerini Türkçe planla. Kaynak SHA-256 ve Workspace dosya listesinin önce/sonra kontrolünü planla. Self/Cross-Validation ile eğitmenin Independent Validation kontrolünü ayır; doğrulanamayanı Not Verified belirt. Şimdi hiçbir kaynak/çalışma dosyasını değiştirme veya iş çıktısı oluşturma; onayımı bekle.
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
Planını inceledim ve onaylıyorum. Aynı Session'da Manual Mode ile yalnız onaylanan planı uygula; Prompt 02'nin tüm Business Rules, Output Contract ve güvenlik sınırları geçerlidir.

output/sales_summary.csv ve output/quality_report.md dosyalarını oluştur. Kaynağı koru; kaynak/araç eksikse kapsamı genişletmeden dur. Beklenmeyen işlem veya üzerine yazma için ayrıca onay iste.

Türkçe Execution Report: oluşturulan dosyalar, işlemler, uygulanan kurallar, veri sorunları, işlem sayısı ve bölgesel toplam kontrolleri, gerçek önce/sonra SHA-256 ve dosya listesi sonuçları. Eksik kontrolleri Not Verified, tamamlanmayanları açıkça bildir. Agent doğrulamasını bağımsız insan doğrulaması olarak sunma.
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
Independent Validation sırasında bir hata gözlemledim.

- Acceptance Criterion: [AC kimliği]
- Problem: [Gerçek gözlem]
- Etkilenen çıktı: [output/ dosya yolu]
- Business Rule: [İlgili kural]

Plan Mode'da yalnızca input/sales.csv ve ilgili mevcut çıktıyı incele; Prompt 02'nin kurallarını ve güvenlik sınırlarını koru. Kaynak yoksa başka yerde aramadan dur.

Hatanın nedenini ve oluştuğu aşamayı kanıtlarla açıkla; kesin değilse belirsizliği belirt. Dar kapsamlı düzeltme ve yeniden doğrulama adımlarını Türkçe planla. Kaynağı veya çıktıları henüz değiştirme; onayımı bekle.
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

Bu demoya ait ayrıntılı güvenlik prensipleri için [Demo Instructions — Security Considerations](README.md#5-security-considerations) bölümünü inceleyin.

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
| Business Rule Alignment                      | Reviewed — static prompt refactoring |
| Ground Truth Leakage Review                  | Reviewed — static prompt refactoring |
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

- [Demo Instructions](README.md)
- [Module 01 Overview](../README.md)
- [Source Dataset](input/sales.csv)
