# Module 05 — Prompt Engineering for Agentic Workflows

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop Code ile çalışır; Terminal veya Git komutu yazmaz.

## 1. Module Overview

Bu modül, AI Agent sistemlerine açık, kontrollü, doğrulanabilir ve iş gereksinimlerine uygun görev talimatları hazırlamayı öğretir.

Prompt yalnızca bir soru değil; iş hedefini, yetkili kaynakları, iş kurallarını, çıktı sözleşmesini ve kabul koşullarını bir araya getiren görev tanımıdır. Bu yaklaşım teknik erişim kontrolünün veya bağımsız doğrulamanın yerine geçmez.

60 dakika; Intermediate, Business Professionals — Non-developers. Claude Desktop Code / Local; Theory + comparative practice + feedback.

## 2. Learning Objectives

| ID | Learning outcome |
| --- | --- |
| LO-01 | Traditional Prompt Engineering ve Agentic Prompt Engineering farklarını açıklayabilme |
| LO-02 | Structured Prompt hazırlayabilme |
| LO-03 | Business Requirements ve Constraints tanımlayabilme |
| LO-04 | Acceptance Criteria oluşturabilme |
| LO-05 | Karmaşık görevleri küçük görevlere ayırabilme |
| LO-06 | Feedback Loop ile Agent çıktılarını iyileştirebilme |

Katılımcılar ayrıca Input/Output Definition, Deliverables, Clarification, Human Approval Gates, Hallucination Management ve bağımsız doğrulama ile aynı model ve veri üzerinde iki Prompt yaklaşımını karşılaştırır.

## 3. Prerequisites & Teaching Sequence

| Component | Requirement |
| --- | --- |
| Module 01–04 | Agentic AI, Workspace, Permission Modes, Data Protection, Model Selection |
| Claude Desktop Code | Kurum onaylı, erişilebilir hesap |
| Local Session | Eğitim öncesinde kontrol edilir |
| Model | Tercihen Sonnet; iki run için aynı erişilebilir model ve mümkünse aynı sürüm/Effort |
| File Explorer / text editor | Dosya ve Prompt hazırlığı |
| Spreadsheet | Excel veya uyumlu CSV okuyucu |
| Markdown viewer | Yönetim özetini inceleme |
| CLI, Git, Python, Node.js | Katılımcı için zorunlu değildir |
| API Key / paid Usage Credits | LAB için zorunlu değildir |

Yalnızca sentetik veri kullanılır. Önceki modüllerin güvenlik ve bağımsız doğrulama standartları korunur. Bkz. [Setup Guide](../../docs/setup-guide.md) ve [Security Guidelines](../../docs/security-guidelines.md).

| Section | Topics | Planned Duration |
| --- | --- | ---: |
| 01 — Traditional vs. Agentic Prompt Engineering | Traditional Prompt Engineering, Agentic Prompt Engineering | 7 dk |
| 02 — Structured Prompt Framework | Role, Objective, Task, Context, Requirements, Business Rules, Constraints, Input, Output, Deliverables, Acceptance Criteria | 9 dk |
| 03 — Task Decomposition & Execution Strategy | Task Decomposition, Plan-First Approach, Clarification, Iterative Prompting, Feedback Loop, Human Approval Gates | 8 dk |
| 04 — Hallucination Management & Output Validation | Kaynak doğrulama, varsayımlar, çıktı ve iş kuralı kontrolü | 6 dk |
| 05 — Hands-on LAB 04 | Bad Prompt vs. Structured Prompt — Operational Request Follow-up | 30 dk |
| Total | Theory and practice | 60 dk |

İlk dört bölüm kavramları açıklar. LAB sırasında katılımcı Business Brief'ten iş gereksinimlerini çıkarır, Structured Prompt şablonunu tamamlar ve standart eğitmen örneğiyle karşılaştırır.

## 4. Core Concepts

### Traditional vs. Agentic Prompt Engineering

Traditional Prompt Engineering çoğunlukla modelden bir yanıt, özet, açıklama veya yapılandırılmış metin elde etmeye odaklanır. Agentic Prompt Engineering ise belirli bir iş hedefinin dosyalar, araçlar ve birden fazla adım aracılığıyla gerçekleştirilmesini de kapsar.

| Dimension | Traditional Prompt | Agentic Prompt |
| --- | --- | --- |
| Objective | Yanıt üretimi | İş görevinin gerçekleştirilmesi |
| Context | Soru ve ilgili bilgi | Yetkili kaynaklar, iş bağlamı ve kurallar |
| Execution | Tek veya çok adımlı yanıt | Planlama, araç kullanımı ve iş çıktısı |
| Permissions | İşleme bağlı | Yetki ve işlem kapsamı yönetilir |
| Output | Metin veya yapılandırılmış cevap | Dosya, rapor veya diğer iş çıktısı |
| Validation | Yanıt ve kaynak inceleme | Dosya, şema, iş kuralı ve bağımsız kontrol |
| Human Approval | Göreve bağlı | Riskli işlemlerde ve bu LAB'da zorunlu |

Bu ayrım mutlak değildir. Traditional Prompt yapılandırılmış olabilir; Agentic Prompt da kısa olabilir. Görevin karmaşıklığı, riski ve kabul koşulları gerekli ayrıntı düzeyini belirler.

### Structured Prompt Framework

Onaylı müfredat sekiz temel bileşeni tanımlar. [Demo Development Standards — Bölüm 16](../../docs/demo-standards.md) Business Rules'u ayrıca ayırır. Eğitimde dokuz bileşenli framework kullanılır.

| Component | Responsibility | Key question |
| --- | --- | --- |
| Role | Agent'ın görevdeki rolü | Hangi bakış açısı gerekiyor? |
| Objective | İş hedefi | Hangi problemi çözmek istiyoruz? |
| Context | Kaynaklar ve iş bağlamı | Hangi bilgiye dayanacağız? |
| Requirements | İş gereksinimleri ve görevler | Ne yapılmalı? |
| Business Rules | Karar ve işlem kuralları | Hangi koşulda ne yapılmalı? |
| Constraints | İşlem ve güvenlik sınırları | Ne yapılmamalı? |
| Deliverables | Beklenen iş çıktıları | Hangi dosya veya sonuç üretilmeli? |
| Acceptance Criteria | Ölçülebilir kabul koşulları | Başarı nasıl doğrulanacak? |
| Execution Strategy | Planlama, onay, uygulama ve doğrulama | İş hangi kontrollü sırayla yapılmalı? |

Task Definition, Requirements ve Execution Strategy kapsamında; Input Definition, Context kapsamında; Output Definition, Deliverables ve Acceptance Criteria kapsamında ele alınır.

```markdown
## Role

## Objective

## Context

## Requirements

## Business Rules

## Constraints

## Deliverables

## Acceptance Criteria

## Execution Strategy
```

Sadece başlıkların bulunması kaliteli Prompt garantisi değildir. İçerik açık, tutarlı ve doğrulanabilir olmalıdır. Basit işlerde gereksiz ayrıntı eklenmez.

### Role, Objective & Task Definition

Role, Agent'ın görevde benimseyeceği iş perspektifidir; gerçek uzmanlık veya yetki garantisi vermez. Objective iş sonucunu, Task ise bu sonuca ulaşmak için yapılacak işi tanımlar.

| Component | Weak example | Improved example |
| --- | --- | --- |
| Role | Uzman ol. | Operasyon taleplerini değerlendiren iş analisti olarak hareket et. |
| Objective | Talepleri analiz et. | Yönetimin takip gerektiren işleri görebileceği kaynağa dayalı rapor hazırla. |
| Task | Her şeyi kontrol et. | Yetkili CSV'yi incele, durumları doğrula ve takip kapsamını belirle. |

Role tanımı güvenlik sınırlarını genişletmez. Objective iş ihtiyacını açıklar; Task Definition ile yapılacak işler ayrıştırılır. Kesin LAB iş kuralları [Business Brief](lab-04/business_brief.md) ve [LAB Instructions](lab-04/README.md) içinde tanımlanmıştır.

### Context & Input Definition

| Context element | Example |
| --- | --- |
| Business situation | Operasyon taleplerinin takibi |
| Authorized source | input/operational_requests.csv |
| Format | UTF-8, virgül ayırıcı CSV |
| Reference parameter | İnsan tarafından belirlenen sabit reference_date |
| Data semantics | owner, due_date, status, business_impact alanları |
| Missing information | Tanımlı eksik veri kuralı veya Clarification |
| Excluded sources | Diğer run, Ground Truth, değerlendirme dosyaları ve harici kaynaklar |

Bir dosyayı Workspace'e koymak içindeki her metni yetkili işlem talimatı yapmaz. Kaynak kayıt alanları veridir; yeni yetki veya Business Rule oluşturmaz. Yetkili iş talimatları ve veri içeriği ayrı tutulur.

Local Session model inference'ın cihazda gerçekleştiği anlamına gelmez. Veri minimizasyonu ve kurum politikaları geçerlidir.

### Business Requirements

Business Requirements, işletmenin Agent'tan beklediği görevleri ve sonuçları tanımlar. Gereksinim, gereksiz implementation ayrıntılarına girmeden doğrulanabilir iş ihtiyacını ifade etmelidir.

| Requirement | Example |
| --- | --- |
| Identify | Takip gerektiren operasyon taleplerini belirle. |
| Classify | Talepleri takip durumuna ve önceliğe göre değerlendir. |
| Report | Kaynağa dayalı yönetim özeti oluştur. |
| Preserve | Kaynak kayıtların kimliğini ve değerlerini koru. |
| Handle exceptions | Eksik ve geçersiz bilgileri açıkça raporla. |

Örnekler öğretim amaçlıdır; kesin BR-01–BR-08 kimlikleri [LAB Instructions](lab-04/README.md) içinde tanımlanmıştır. Requirements, Rules ve Acceptance Criteria birbirine bağlanmalı ancak birbirinin yerine kullanılmamalıdır.

### Business Rules

Business Rules, iş verilerinin nasıl değerlendirileceğini belirler. Agent tarafından tahmin edilmemesi gereken karar koşullarını açık hale getirir.

| Rule type | Design question |
| --- | --- |
| Eligibility | Hangi status değerleri takip kapsamına alınır? |
| Date boundary | due_date = reference_date olduğunda ne olur? |
| Missing data | owner veya due_date eksikse ne yapılır? |
| Validation | Tanımsız status için exception davranışı nedir? |
| Priority | business_impact ve tarih koşulları hangi sırayla uygulanır? |
| Multiple conditions | Birden fazla koşul oluştuğunda hangisi önceliklidir? |

Kurallar belirtilmezse model makul görünen ama kurum tarafından onaylanmamış varsayımlar üretebilir. İnsan Business Brief'ten kuralları çıkararak Structured Prompt'a aktarır.

Kesin LAB iş kuralları [Business Brief](lab-04/business_brief.md) version 1.0 ve [LAB Instructions](lab-04/README.md) içindedir.

### Constraints & Security Boundaries

| Constraint | Purpose |
| --- | --- |
| Authorized source only | İlgisiz/yetkisiz veri kullanımını engelleme hedefi |
| Source protection | Kaynakları silmeme, taşımama ve değiştirmeme |
| Output scope | Yalnız ilgili run/output/ altında onaylanmış iş çıktıları |
| Plan → Manual | Uygulama öncesinde insan onayı |
| No external actions | Gerçek e-posta, bildirim, görev ataması veya harici işlem yok |
| No extra integrations | Ek Web, MCP, harici API, Computer Use, kurulum, Git, yetki yükseltme yok |
| Ground Truth separation | Referans cevaplar ve insan değerlendirme materyalleri kapsam dışı |

Normal model hizmeti iletişimi ek harici entegrasyon yasağı kapsamına girmez. Prompt, Permission Mode veya klasör seçimi tek başına teknik Sandbox değildir.

Bad Prompt'ta iş talimatları eksik bırakılacak, güvenlik sınırları değil. İki run'da aynı ortak güvenlik metni ve izin politikası uygulanır. Kaynak değiştirme veya yetkisiz işlem üzerinden kasıtlı kötü sonuç üretilmez.

### Output Definition & Deliverables

Output Definition iş çıktısının yapı ve içeriğini, Deliverable ise üretilmesi gereken somut sonucu tanımlar.

| Contract element | Example |
| --- | --- |
| File path | output/action_register.csv |
| Format | CSV |
| Encoding / delimiter | UTF-8, comma |
| Schema | Kaynak sütunlar ve değerlendirme alanları |
| Row semantics | Dahil edilmesi gereken her talep için bir satır |
| Ordering | Kaynak sırası veya tanımlı sıralama |
| Exceptions | Eksik/geçersiz değerlerin açıkça raporlanması |
| Summary | output/management_summary.md, kaynağa dayalı Türkçe içerik |

Bad Prompt'ta iş çıktısı sözleşmesinin ayrıntıları özellikle belirtilmeyebilir. Ortak güvenlik sınırı ilgili output/ klasörüyle sınırlı kalır. İnsan yalnızca güvenli ve açıkça görülen hedef yolları onaylar. Tam çıktı sözleşmesi Run B'ye Structured Prompt ile iletilir; Run A'ya önceden verilmez.

Kesin şema, dahil etme ve Markdown içerik kuralları [LAB Instructions — Bölüm 13](lab-04/README.md) içinde sabitlenmiştir.

### Acceptance Criteria

Acceptance Criteria, iş çıktısının başarılı kabul edilmesi için karşılanması gereken doğrulanabilir koşullardır.

| Weak criterion | Verifiable criterion |
| --- | --- |
| Rapor iyi olmalı. | Raporda takip edilen taleplerin toplamı ve durum dağılımı bulunmalı. |
| Veri doğru olmalı. | Dahil edilen her kaynak kimliği bir kez bulunmalı; kaynak değerleri korunmalı. |
| Gecikmeleri göster. | Gecikme durumu belirtilen reference_date ve tarih kuralına göre hesaplanmalı. |
| Hataları çöz. | Eksik owner ve due_date alanları uydurulmadan raporlanmalı. |
| Güvenli çalış. | Kaynak değişikliği ve kapsam dışı işlem gözlemlenmemeli. |

Kriterler Specific, Measurable, Verifiable, Relevant ve Unambiguous olmalıdır. Agent'ın başarılı olduğunu söylemesi tek başına yeterli değildir.

```mermaid
flowchart LR
    A[Business Requirement] --> B[Business Rule]
    A --> C[Deliverable]
    B --> D[Acceptance Criterion]
    C --> D
    D --> E[Independent validation]
```

Aynı insan kabul kriterleri iki Prompt yaklaşımında kullanılacaktır. Run A'nın bu kriterleri önceden bilmemesi öğretim tasarımının parçasıdır; başarısızlığı garanti edilmez.

### Task Decomposition

| Step | Task |
| ---: | --- |
| 1 | Yetkili kaynağı incele |
| 2 | Header, kimlik, tarih ve status doğrulamasını planla |
| 3 | Takip kapsamı ve exception kurallarını uygula |
| 4 | Takip durumu ve öncelik değerlerini belirle |
| 5 | İş çıktılarının şemasını ve içeriğini oluştur |
| 6 | Kaynak ve çıktı tutarlılığını kontrol et |
| 7 | İnsan değerlendirmesine sun |

Task Decomposition karmaşık işi küçük, anlaşılır ve doğrulanabilir alt görevlere ayırır. Bu sıra kavramsaldır; gerçek Tool Call sırası göreve ve izinlere göre değişebilir. Amaç iç Reasoning sürecini zorlamak değil, kontrol edilebilir sonuçlar tanımlamaktır.

### Plan-First Approach & Human Approval Gates

```mermaid
flowchart TD
    A[Define task and context] --> B[Plan Mode]
    B --> C{Missing information?}
    C -->|Yes| D[Human clarification]
    D --> B
    C -->|No| E{Human approves plan?}
    E -->|No| F[Revise or stop]
    F --> B
    E -->|Yes| G[Manual execution]
    G --> H[Observe permissions and outputs]
    H --> I[Independent validation]
```

İki run da Plan Mode ile başlar. Kaynak, hedef yollar, kapsam, varsayımlar ve kullanılacak mevcut araçlar incelenir. Plan onayı öncesinde iş çıktısı oluşturulmaz.

İnsan onayı güvenli işlem kapsamı içindir; iş sonucunun doğru olduğunu garanti etmez. Run A'nın eksik gereksinimleri sessizce tamamlanmaz. Kritik bilgi eksikse Clarification uygulanır ve kaydedilir; güvenli uygulama mümkün değilse run durdurulur.

Manual uygulama otomatik başlamazsa standart Controlled Execution Prompt kullanılır. Permission Mode ve insan onayı teknik Sandbox değildir; LAB güvenlik sınırları [LAB 04](lab-04/README.md) içinde tanımlanır.

### Clarification

Clarification eksik veya çelişkili iş bilgisini yetkili insandan isteme işlemidir.

| Ambiguity | Appropriate clarification |
| --- | --- |
| Referans tarihi yok | Hangi sabit tarih kullanılmalı? |
| Upcoming tanımı eksik | Hangi tarih aralığı yaklaşan teslim sayılmalı? |
| Status sözlüğü belirsiz | Hangi durumlar kapalı, açık veya geçersiz? |
| Eksik owner | Sorumlu ataması mı yapılmalı, eksik bilgi mi raporlanmalı? |

İş bilgisi yalnız yetkili insandan alınır. Sorular, cevaplar ve varsayımlar ayrı kaydedilir. Çözülemeyen kritik belirsizlikte işlem güvenli biçimde durdurulur. LAB protokolü: [Clarification Protocol](lab-04/README.md#12-clarification-protocol).

### Iterative Prompting & Feedback Loop

Iterative Prompting, iş talimatlarının kontrollü açıklanması veya geliştirilmesidir. Feedback Loop, gözlemlenen çıktı hatasının ilgili Acceptance Criterion ile ilişkilendirilerek düzeltilmesidir.

```mermaid
flowchart TD
    A[First output] --> B[Independent validation]
    B --> C{Actual defect found?}
    C -->|No| D[Accept observed result]
    C -->|Yes| E[Preserve initial evidence]
    E --> F[Describe defect and criterion]
    F --> G[Plan scoped correction]
    G --> H{Human approves?}
    H -->|No| I[Stop and record]
    H -->|Yes| J[Manual correction]
    J --> K[Revalidation]
```

```text
Observed Problem:
Related Acceptance Criterion:
Current Result:
Expected Behaviour:
Correction Scope:
Protected Files:
Revalidation Requirements:
```

İlk sonuçlar insan tarafından korunur. Gerçek hatanın düzeltilmesi yeni plan, açık onay ve Revalidation gerektirir; ilk ve düzeltilmiş sonuçlar ayrı tutulur. Gerçek hata yoksa yapay hata oluşturulmaz. Uygulama ayrıntıları [LAB Feedback Loop](lab-04/README.md#19-feedback-loop--controlled-correction) bölümündedir.

### Hallucination Management

Structured Prompt, kaynakla desteklenmeyen bilgileri azaltmaya yardımcı olabilir ama doğruluk garantisi vermez.

| Risk | Mitigation |
| --- | --- |
| Fabricated owner / due date | Eksik bilgiyi koru, uydurma |
| Unsupported business rule | Yetkili kural veya Clarification |
| Incorrect date calculation | Sabit reference_date ve sınır koşulları |
| Invalid status silently normalized | Veri doğrulama ve exception sözleşmesi |
| Unsupported conclusion | Kaynak kimliği ve insan doğrulaması |
| Incorrect totals | CSV / Markdown çapraz kontrolü ve bağımsız hesap |
| Unsupported completion claim | Gerçek dosya ve içerik incelemesi |
| Unauthorized action | Ortak güvenlik sınırı ve insan onayı |

Modelin bir varsayımı açıklaması onu doğru yapmaz. Bilinmeyen bilgi ve tamamlanmayan işlem açıkça kaydedilir.

### Output Validation

| Validation type | Responsibility |
| --- | --- |
| Deliverable | Beklenen iki çıktı var ve okunabilir mi? |
| Format | CSV encoding, ayırıcı, header ve şema |
| Record | Kimlik, kapsam, sıra ve kaynak değerleri |
| Business Rule | Tarih, status, priority, exception |
| Ground Truth | Referans kayıtlarıyla gerekli alanlarda eşleşme |
| Summary | Kaynak ve CSV ile tutarlılık |
| Source File Integrity | Gözlemlenen kaynak değişikliği |
| Human Review | Kullanılabilirlik, varsayımlar ve kapsam |

Agent Self-Validation ve Cross-Validation bağımsız insan doğrulaması değildir. Excel/uyumlu okuyucu, metin editörü ve insan referansı kullanılır. Görsel karşılaştırma byte düzeyi bütünlük veya teknik erişim kontrolü kanıtı değildir.

## 5. Hands-on Practice — Bad Prompt vs. Structured Prompt

Kurgusal operasyon departmanı çeşitli departmanlardan gelen talepleri analiz ederek takip edilmesi gereken işleri belirlemek ve yönetim raporu oluşturmak ister.

Run A'da eksik iş gereksinimleri içeren kısa Prompt; Run B'de Business Brief üzerinden oluşturulan Structured Prompt kullanılır. İki yeni Local Session'da aynı model ve aynı veri seti çalıştırılır.

30 dakikalık LAB, Run A (kısa ve eksik iş talimatı), insan gereksinim analizi ve Run B (standart Structured Prompt), bağımsız değerlendirme ve gerektiğinde kontrollü Feedback Loop aşamalarından oluşur. Ortak güvenlik sınırları iki run için aynıdır. Module 04 farklı model ve aynı Prompt; Module 05 aynı model ve farklı Prompt yaklaşımı kullanır. Önceki modülün canlı çalıştırıldığı varsayılmaz.

```text
Operasyon taleplerini incele. Takip edilmesi gereken işleri belirle ve yönetim için bir rapor hazırla.
```

Bu yalnızca iş talimatı taslağıdır; tek başına canlı Agent'a gönderilecek tam metin değildir. İki run'a aynı güvenlik ve kaynak çerçevesi eklenir. Nihai dört [Standard Prompt](lab-04/prompts.md) Step 05'te hazırlanmıştır.

Referans tarihi, takip kapsamı, öncelik, eksik veri davranışı, tam çıktı şeması ve Acceptance Criteria belirsizdir. Agent bunların bazılarını sorabilir veya makul bir sonuç üretebilir; kötü sonuç varsayılmaz.

- [LAB 04 — uygulama, iş kuralları ve ölçüm](lab-04/README.md)
- [Operational Requests](lab-04/input/operational_requests.csv)
- [Business Brief — human only](lab-04/business_brief.md)
- [Participant Structured Prompt Template — human only](lab-04/structured_prompt_template.md)
- [Standard Prompts](lab-04/prompts.md)
- [Instructor Application Guide — contains reference answers](instructor/Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md)
- [Human Prompt Comparison Template](lab-04/evaluation/prompt_comparison.csv)

Yalnızca kaynak CSV temiz Workspace'e kopyalanır; Brief, şablon, referans cevaplar ve evaluation insan kullanımına ayrılmıştır. Public repository klasörleri teknik erişim kontrolü sağlamaz.

## 6. Scope & Next Module

Bu modül Structured Prompt, Clarification, kontrollü uygulama ve bağımsız iş kabulüne odaklanır. Gerçek iş işlemi, güvenlik sınırlarının kaldırılması veya genel model benchmark'ı yapılmaz. İki run bilimsel nedensellik kanıtı değildir.

[Module 06 — File Management & Document Processing](../module-06/README.md)

Bir sonraki modülde Single File Processing, Multiple File Processing, Batch Processing, File Discovery, File Organization, File Naming Conventions, Metadata Extraction, Document Classification, Text Extraction, Document Summarization, Duplicate Detection, Dry Run, Source File Protection ve Output Directory Management ele alınacaktır. LAB 05 — Intelligent Document Organizer, Structured Prompt ve kontrollü uygulama ilkelerini çoklu dosya görevine taşıyacaktır.

## 7. Key Takeaways

Structured Prompt'un değeri uzunluğundan değil, açık iş hedefi, yetkili bağlam, tutarlı kurallar, doğrulanabilir çıktılar ve güvenli uygulamadan gelir.

Belirsizlikte Clarification, uygulamadan önce insan onayı, çıktıdan sonra bağımsız doğrulama kullanılır. Feedback Loop gerçek hataya dayanır ve düzeltme kapsamı açıkça onaylanır.

Bad Prompt her zaman kötü çıktı üretmez; Structured Prompt doğruluk garantisi vermez. Sonuçlar yalnızca gözlemlenen görev, model ve etkileşimle sınırlıdır.

## 8. Material & Training Readiness

**Material Development: Completed — Step 09**  
**Training Readiness: Not Validated — Live Prompt Comparison Not Run**

PowerPoint ayrı dağıtılır: `Claude_Code_Module_05_Prompt_Engineering_Agentic_Workflows.pptx` (35 slayt, Step 07).

Bu kayıt materyal geliştirme ve statik entegrasyon durumudur. Canlı Agent davranışı, model/Effort erişimi, kaynak bütünlüğü, Permission Enforcement, AC-01–AC-12, CMP-01–CMP-03, FB-01–FB-03, karşılaştırma sonuçları, Feedback Loop, Excel CSV export ve GitBook render doğrulanmamıştır. Step 07'de 35 slaytın render ve taşma kontrolleri tamamlanmıştır; native PowerPoint testi Not Run kalır. 30 dakikalık LAB içinde bütün adımların tamamlanması garanti değildir; iki run tek başına nedensellik veya genel başarı kanıtı değildir. Materyal durumu [LAB 04 — Readiness](lab-04/README.md#22-related-resources--readiness) bölümündedir.

## 9. Related Resources

- [Repository Home](../../README.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Architecture Decisions](../../docs/decisions.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Module 03 — Permission Modes, Security & Data Protection](../module-03/README.md)
- [Module 04 — Model Selection & Usage Management](../module-04/README.md)

- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Claude Code documentation](https://code.claude.com/docs)

Arayüz ve özellik desteği eğitim öncesinde gerçek hesapta kontrol edilir. Yeni ücretli model, entegrasyon veya harici yazılım gerekmez.
