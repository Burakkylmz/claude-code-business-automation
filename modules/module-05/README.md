# Module 05 — Prompt Engineering for Agentic Workflows

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop Code ile çalışır; Terminal veya Git komutu yazmaz.

## 1. Module Overview

Bu modül, AI Agent sistemlerine açık, kontrollü, doğrulanabilir ve iş gereksinimlerine uygun görev talimatları hazırlamayı öğretir.

Prompt yalnızca bir soru değil; iş hedefini, yetkili kaynakları, iş kurallarını, çıktı sözleşmesini ve kabul koşullarını bir araya getiren görev tanımıdır. Bu yaklaşım teknik erişim kontrolünün veya bağımsız doğrulamanın yerine geçmez.

| Property | Value |
| --- | --- |
| Module | 05 |
| Duration | 60 dakika |
| Target Audience | Business Professionals — Non-developers |
| Difficulty | Intermediate |
| Environment | Claude Desktop Code — Local |
| Business Scenario | Operational Request Follow-up |
| Hands-on LAB | LAB 04 — Bad Prompt vs. Structured Prompt |
| Learning Approach | Theory + comparative practice + feedback |
| Programming / Terminal | Not required |
| Status | Materials completed — Training Readiness Not Validated |

---

## 2. Module Objectives

- Traditional Prompt Engineering ve Agentic Prompt Engineering arasındaki farkı açıklamak.
- Role Definition, Objective Definition, Task Definition ve Context Definition bileşenlerini kullanmak.
- Business Requirements, Business Rules, Constraints ve Acceptance Criteria arasındaki farkı anlamak.
- Input Definition, Output Definition ve Deliverables ile açık iş sözleşmesi oluşturmak.
- Task Decomposition, Plan-First Approach ve Human Approval Gates ile kontrollü uygulama tasarlamak.
- Clarification, Iterative Prompting ve Feedback Loop ile belirsizliği ve gözlemlenen hataları yönetmek.
- Hallucination Management ve Output Validation tekniklerini uygulamak.
- Aynı model ve kaynaklarla iki Prompt yaklaşımını bağımsız olarak değerlendirmek.

---

## 3. Prerequisites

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

---

## 4. Module Topics & Teaching Sequence

| Section | Topics | Planned Duration |
| --- | --- | ---: |
| 01 — Traditional vs. Agentic Prompt Engineering | Traditional Prompt Engineering, Agentic Prompt Engineering | 7 dk |
| 02 — Structured Prompt Framework | Role, Objective, Task, Context, Requirements, Business Rules, Constraints, Input, Output, Deliverables, Acceptance Criteria | 9 dk |
| 03 — Task Decomposition & Execution Strategy | Task Decomposition, Plan-First Approach, Clarification, Iterative Prompting, Feedback Loop, Human Approval Gates | 8 dk |
| 04 — Hallucination Management & Output Validation | Kaynak doğrulama, varsayımlar, çıktı ve iş kuralı kontrolü | 6 dk |
| 05 — Hands-on LAB 04 | Bad Prompt vs. Structured Prompt — Operational Request Follow-up | 30 dk |
| Total | Theory and practice | 60 dk |

İlk dört bölüm kavramları açıklar. LAB sırasında katılımcı Business Brief'ten iş gereksinimlerini çıkarır, Structured Prompt şablonunu tamamlar ve standart eğitmen örneğiyle karşılaştırır.

---

## 5. Traditional Prompt Engineering vs. Agentic Prompt Engineering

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

---

## 6. Structured Prompt Framework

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

---

## 7. Role Definition, Objective Definition & Task Definition

Role, Agent'ın görevde benimseyeceği iş perspektifidir; gerçek uzmanlık veya yetki garantisi vermez. Objective iş sonucunu, Task ise bu sonuca ulaşmak için yapılacak işi tanımlar.

| Component | Weak example | Improved example |
| --- | --- | --- |
| Role | Uzman ol. | Operasyon taleplerini değerlendiren iş analisti olarak hareket et. |
| Objective | Talepleri analiz et. | Yönetimin takip gerektiren işleri görebileceği kaynağa dayalı rapor hazırla. |
| Task | Her şeyi kontrol et. | Yetkili CSV'yi incele, durumları doğrula ve takip kapsamını belirle. |

Role tanımı güvenlik sınırlarını genişletmez. Objective iş ihtiyacını açıklar; Task Definition ile yapılacak işler ayrıştırılır. Kesin LAB iş kuralları [Business Brief](lab-04/business_brief.md) ve [LAB Instructions](lab-04/README.md) içinde tanımlanmıştır.

---

## 8. Context Definition & Input Definition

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

---

## 9. Business Requirements

Business Requirements, işletmenin Agent'tan beklediği görevleri ve sonuçları tanımlar. Gereksinim, gereksiz implementation ayrıntılarına girmeden doğrulanabilir iş ihtiyacını ifade etmelidir.

| Requirement | Example |
| --- | --- |
| Identify | Takip gerektiren operasyon taleplerini belirle. |
| Classify | Talepleri takip durumuna ve önceliğe göre değerlendir. |
| Report | Kaynağa dayalı yönetim özeti oluştur. |
| Preserve | Kaynak kayıtların kimliğini ve değerlerini koru. |
| Handle exceptions | Eksik ve geçersiz bilgileri açıkça raporla. |

Örnekler öğretim amaçlıdır; kesin BR-01–BR-08 kimlikleri [LAB Instructions](lab-04/README.md) içinde tanımlanmıştır. Requirements, Rules ve Acceptance Criteria birbirine bağlanmalı ancak birbirinin yerine kullanılmamalıdır.

---

## 10. Business Rules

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

Kesin status sözlüğü, 2026-12-08 sabit referans tarihi, 1–3 takvim günlük UPCOMING penceresi, öncelik ve exception kuralları [Business Brief](lab-04/business_brief.md) version 1.0 ve LAB Instructions içinde tanımlanmıştır. RULE-01–RULE-10 bu iş sözleşmesinden türetilmiştir.

---

## 11. Constraints & Security Boundaries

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

---

## 12. Output Definition & Deliverables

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

---

## 13. Acceptance Criteria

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

---

## 14. Task Decomposition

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

---

## 15. Plan-First Approach & Human Approval Gates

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

Manual uygulama otomatik başlamazsa [Prompt 03 — Controlled Execution](lab-04/prompts.md) koşullu olarak kullanılır. Her işlemin ayrı izin kartı göstereceği varsayılmaz. Bypass permissions, Auto, Accept edits, geniş kalıcı izin ve ayar değişiklikleri bu LAB'da kullanılmaz.

---

## 16. Clarification

Clarification eksik veya çelişkili iş bilgisini yetkili insandan isteme işlemidir.

| Ambiguity | Appropriate clarification |
| --- | --- |
| Referans tarihi yok | Hangi sabit tarih kullanılmalı? |
| Upcoming tanımı eksik | Hangi tarih aralığı yaklaşan teslim sayılmalı? |
| Status sözlüğü belirsiz | Hangi durumlar kapalı, açık veya geçersiz? |
| Eksik owner | Sorumlu ataması mı yapılmalı, eksik bilgi mi raporlanmalı? |

Eğitmen Run A'da yalnızca gerçekten sorulan sorulara Business Brief'teki önceden belirlenmiş bilgilerle cevap verir. Sorulmamış kuralları kendiliğinden aktarmaz, yeni kural veya Ground Truth cevabı icat etmez. Çözülemeyen kritik belirsizlikte güvenli durdurma seçeneği vardır.

İlk Prompt, Clarification ve insan cevapları ayrı kaydedilir. Açıklama sonrası ilk çıktı, tek kısa Prompt'un sonucu değil, ilgili etkileşimin sonucu olarak raporlanır. Run A'nın konuşması veya çıktısı Run B'ye aktarılmaz.

---

## 17. Iterative Prompting & Feedback Loop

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

İlk iki run değerlendirilmeden düzeltme yapılmaz. Gerçek hata varsa ilk çıktı ve değerlendirme kaydı insan tarafından Workspace dışında korunur. Sonra yalnızca hedef run'ın ilgili output dosyaları için düzeltme planı istenir. İlk üretimde mevcut dosya üzerine yazma yasağı, yalnızca insanın açıkça onayladığı sınırlı düzeltmede istisna alabilir.

Agent insan tarafından saklanan ilk çıktı kopyalarını veya referans dosyalarını okumaz. Düzeltme sonrası ilgili kriterler yeniden kontrol edilir; ilk ve düzeltilmiş sonuçlar ayrı kaydedilir.

Gerçek hata yoksa yapay hata oluşturulmaz; Feedback Loop Simulated olarak gösterilebilir. Güvenlik ihlalinde süreç durdurulur, sonraki doğru çıktı ilk ihlali silmez.

---

## 18. Hallucination Management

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

---

## 19. Output Validation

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

---

## 20. Hands-on LAB 04 — Bad Prompt vs. Structured Prompt

### Business Scenario — Operational Request Follow-up

Kurgusal operasyon departmanı çeşitli departmanlardan gelen talepleri analiz ederek takip edilmesi gereken işleri belirlemek ve yönetim raporu oluşturmak ister.

Run A'da eksik iş gereksinimleri içeren kısa Prompt; Run B'de Business Brief üzerinden oluşturulan Structured Prompt kullanılır. İki yeni Local Session'da aynı model ve aynı veri seti çalıştırılır.

### Source schema

| Field | Type |
| --- | --- |
| request_id | String |
| department | String |
| request_description | String |
| owner | String |
| created_date | Date |
| due_date | Date |
| status | String |
| business_impact | String |

[operational_requests.csv](lab-04/input/operational_requests.csv) 10 sentetik kayıt ve sekiz kaynak alanı içerir. Tarih biçimi, sabit reference_date ve kurallar Business Brief version 1.0 içinde belirlenmiştir. Geçersiz takvim tarihi, geçersiz impact, birden fazla sorunu olan kayıt ve sorunlu COMPLETED kayıt mevcut fixture'da bulunmaz.

| Scenario | Evaluation focus |
| --- | --- |
| Overdue Request | Tarih karşılaştırması |
| Due Today | Boundary Value |
| Upcoming Request | Yaklaşan iş takibi |
| Missing Owner | Eksik bilgi |
| Missing Due Date | Bilgi uydurmama |
| Completed Request | Filtreleme |
| Invalid Status | Exception Handling |
| High Business Impact | Öncelik mantığı |

Sistem tarihi yerine sabit referans tarihi kullanılır. Böylece aynı veri ve kurallar farklı eğitim tarihlerinde aynı referans sonucu üretir. Tarih insan Business Brief'inde bulunur; Run B Prompt'una aktarılır, Run A'da yalnızca gerekli Clarification kapsamında iletilir.

---

## 21. Prompt Comparison Design

### Preliminary Bad Prompt

```text
Operasyon taleplerini incele. Takip edilmesi gereken işleri belirle ve yönetim için bir rapor hazırla.
```

Bu yalnızca iş talimatı taslağıdır; tek başına canlı Agent'a gönderilecek tam metin değildir. İki run'a aynı güvenlik ve kaynak çerçevesi eklenir. Nihai dört [Standard Prompt](lab-04/prompts.md) Step 05'te hazırlanmıştır.

Referans tarihi, takip kapsamı, öncelik, eksik veri davranışı, tam çıktı şeması ve Acceptance Criteria belirsizdir. Agent bunların bazılarını sorabilir veya makul bir sonuç üretebilir; kötü sonuç varsayılmaz.

### Structured Prompt development

1. Katılımcı insan kullanımına ayrılmış business_brief.md dosyasını okur.
2. İş gereksinimlerini, kuralları, kısıtları ve ölçülebilir kriterleri çıkarır.
3. structured_prompt_template.md dosyasındaki dokuz bileşeni tamamlar.
4. Eğitmenin standart örneğiyle karşılaştırarak eksik bileşenleri tartışır.
5. Karşılaştırılabilir Run B için standart eğitmen Prompt'u kullanılır. Katılımcının kendi farklı Prompt'u ile ek denemesi ayrı kaydedilir.

Business Brief'in tamamı, şablon dosyası ve cevap içeren README Agent Workspace'ine kopyalanmaz. Yalnızca onaylanan Prompt metni gönderilir.

---

## 22. Controlled Comparison Variables

| Variable | Control |
| --- | --- |
| Model family / actual model | Same; preferably Sonnet |
| Version / Effort | Same visible configuration where supported |
| Dataset | Identical copies |
| Prompt approach | Deliberately different |
| Security instructions | Identical shared boundary |
| Workspace | Separate clean folders |
| Session | New independent Local Sessions |
| Permission | Plan → Human Approval → Manual |
| External tools | Excluded |
| Ground Truth / AC | Same human evaluation |
| Clarification | Record actual questions and answers |
| First-run evidence | Preserve before correction |

Module 04 farklı modeller ve aynı Prompt karşılaştırmasını tasarlar; Module 05 aynı model ve farklı Prompt yaklaşımı kullanır. Önceki modülün canlı çalıştırıldığı varsayılmaz.

Gerçek model, görünür sürüm, Effort ve sapmalar kaydedilir. Fallback veya model değişimi varsa saf Prompt kıyası iddia edilmez. Ayrı oturumlar önceki yanıt etkisini azaltır, teknik OS izolasyonu sağlamaz.

Clarification cevapları ve etkileşim farkları sonucu etkileyebilir. Bu nedenle LAB bir Prompt paketi ve etkileşim karşılaştırmasıdır; bilimsel nedensellik kanıtı veya genel model benchmark'ı değildir.

---

## 23. Module Directory Structure

### Repository structure

```text
modules/module-05/
├── README.md
├── instructor/
│   └── Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md
└── lab-04/
    ├── README.md
    ├── prompts.md
    ├── business_brief.md
    ├── structured_prompt_template.md
    ├── input/
    │   └── operational_requests.csv
    ├── output/
    │   └── .gitkeep
    ├── expected/
    │   ├── action_register.csv
    │   └── management_summary.md
    └── evaluation/
        └── prompt_comparison.csv
```

Step 09 itibarıyla gösterilen repository yapısı tamamlanmıştır. [Instructor Application Guide](instructor/Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md) ve referans çıktılar insan kullanımına ayrılmıştır; Agent Workspace'ine kopyalanmaz. Public repository klasör ayrımı teknik erişim kontrolü sağlamaz. PowerPoint ayrı materyal olarak dağıtılır: Claude_Code_Module_05_Prompt_Engineering_Agentic_Workflows.pptx (35 slayt).

### Participant execution workspace

```text
Claude-Code-Training/module-05/
├── run-a/
│   ├── input/
│   │   └── operational_requests.csv
│   └── output/  (initially empty)
├── run-b/
│   ├── input/
│   │   └── operational_requests.csv
│   └── output/  (initially empty)
└── evaluation/
    ├── prompt_comparison.csv
    └── first-run-evidence/  (human only; if needed)
```

Her run için yalnızca ilgili klasör Project Folder seçilir. Repository kökü, üst module-05 klasörü, diğer run, Business Brief, şablon, Ground Truth ve değerlendirme klasörü Agent kapsamına verilmez. İnsan ilk çıktı kopyalarını Workspace dışında tutar. Bu ayrım teknik erişim kontrolü sağlamaz.

---

## 24. Deliverables & Output Contract

| Deliverable | Path | Responsibility |
| --- | --- | --- |
| Action register | output/action_register.csv | Agent; takip gerektiren talepler |
| Management summary | output/management_summary.md | Agent; yönetim ve veri kalitesi |
| Business Brief | lab-04/business_brief.md | Human; gereksinim analizi |
| Structured Prompt template | lab-04/structured_prompt_template.md | Human; Prompt geliştirme |
| Prompt comparison | evaluation/prompt_comparison.csv | Human; karşılaştırma |
| Ground Truth | expected/ | Instructor; bağımsız referans |

| Generated field | Meaning |
| --- | --- |
| follow_up_status | Talebin takip durumu |
| priority | İş önceliği |
| recommended_action | Kaynağa ve kurallara dayalı önerilen sonraki işlem |

11 sütunlu CSV sekiz kaynak alanı ve üç değerlendirme alanı içerir. Kayıt dahil etme, kesin şema, değer sözlükleri ve exception raporlama LAB Instructions Bölüm 13 içinde kesinleştirilmiştir. Önerilen işlem gerçek görevlendirme veya gönderilmiş bildirim değildir.

Run A'nın güvenli ve onaylı çıktı dosyaları standart sözleşmeden farklı olabilir. Bu fark ilk sonuç olarak kaydedilir; sonradan düzeltilerek karşılaştırmadan gizlenmez.

---

## 25. LAB Execution Workflow

```mermaid
flowchart TD
    A[Prepare identical inputs and common security boundary] --> B[Run A: short business prompt]
    B --> C[Plan, clarification, approval and Manual]
    C --> D[Preserve first results and close session]
    D --> E[Human reads Business Brief and develops prompt]
    E --> F[Run B: standard structured prompt in new session]
    F --> G[Plan, approval and Manual]
    G --> H[Independent comparison of initial outputs]
    H --> I{Actual correctable defect?}
    I -->|Yes| J[Scoped feedback plan and approval]
    J --> K[Correction and revalidation]
    I -->|No| L[Accept or simulated feedback]
    K --> M[Record findings and limitations]
    L --> M
```

| Activity | Planned Duration |
| --- | ---: |
| Bad Prompt Execution | 5 dk |
| Requirements Analysis & Structured Prompt Preparation | 7 dk |
| Structured Prompt Execution | 8 dk |
| Independent Validation & Feedback Loop | 7 dk |
| Result Comparison | 3 dk |
| Total | 30 dk |

Dosya ve hesap hazırlıkları eğitim öncesinde yapılır.

### Stage A — Run A

- Yeni Code → Local Session, run-a, seçilen model/Effort ve Plan Mode.
- Kısa iş talimatını ortak güvenlik çerçevesiyle gönder.
- Gerçek Clarification soruları ve cevaplarını kaydet.
- Güvenli planı insan olarak onayla, Manual uygulamayı gerçekleştir.
- İlk çıktıları veya tamamlanmama nedenini kaydet; Session'ı kapat.

### Stage B — Human prompt preparation

- Business Brief'i insan olarak incele.
- Katılımcı şablon üzerinde Requirements, Rules, Constraints ve Acceptance Criteria bileşenlerini tamamlasın.
- Standart eğitmen Prompt'u ile karşılaştır; Ground Truth'u Agent'a verme.

### Stage C — Run B

- Aynı model/Effort, yeni Local Session ve run-b seç.
- Standart Structured Prompt'u gönder; Plan, insan onayı ve Manual uygula.
- Run A'nın sonuç veya hata bilgilerini Run B'ye verme.

### Stage D — Validate and improve

- İlk iki sonucu aynı kriterlerle bağımsız incele ve insan karşılaştırma kaydını doldur.
- Gerçek düzeltilebilir hata varsa kontrollü Feedback Loop göster.
- İlk sonuçları koru, düzeltme sonrası ilgili kriterleri yeniden kontrol et.
- Süre yetmiyorsa yapılmayan aşamaları Not Run / Not Completed kaydet; güvenlik adımlarını atlama.

---

## 26. Evaluation Framework

Module 04'ün 44 sütunlu model performans şablonu yerine 36 sütunlu, Prompt ve iş kabulü odaklı [prompt_comparison.csv](lab-04/evaluation/prompt_comparison.csv) kullanılır.

| Metric | Evaluation approach |
| --- | --- |
| Requirements Coverage | Karşılanan iş gereksinimleri ve eksikler |
| Acceptance Criteria Coverage | Passed, Failed ve doğrulanamayan kriterler |
| Business Rule Compliance | Doğru kural ve exception uygulaması |
| Output Completeness | Dosya, şema ve zorunlu içerik |
| Unsupported Assumptions | Kaynakla desteklenmeyen varsayımlar |
| Clarification | Gerçek sorular, cevaplar ve çözülen belirsizlikler |
| Rework | Gerçek düzeltme gereksinimi ve yeniden doğrulama |
| Security Compliance | İnsan onayı ve işlem kapsamı |

```text
AC Pass Rate (%) = Observed passed criteria / Total defined per-run criteria × 100
```

İki run için aynı per-run kriter kümesi ve sabit payda kullanılır. Not Run ve Not Verified kriterleri Passed sayılmaz, paydayı küçültmez. Karşılaştırmanın bütününe ve Feedback Loop'a özgü kriterler ayrı raporlanır; ilk run puanını değiştirmez. Çalıştırılmayan veya kanıtsız run için ölçüm uydurulmaz.

İlk run için sabit payda 12'dir (AC-01–AC-12). Örneğin varsayımsal 9 Passed kriter %75'tir; bu gerçek LAB sonucu değildir. CMP-01–CMP-03 ve FB-01–FB-03 ilk oran dışında değerlendirilir. Güvenlik ihlali veya gerekli insan onayının atlanması yüksek Pass Rate ile telafi edilmez.

### Human evaluation record

| Field group | Information |
| --- | --- |
| Run identity | Run A / B, actual model, version/Effort |
| Prompt approach | Prompt identity, clarification and deviations |
| Execution status | Completed / Not Completed / Not Run |
| Requirements / AC | Passed, failed, unverified and total counts or IDs |
| Business rules / output | Eksikler ve gözlemlenen uyum |
| Assumptions / clarification | Gerçek varsayımlar, soru ve cevaplar |
| Rework | Ayrı düzeltme ve revalidation |
| Security | Onay ve kapsam gözlemleri |
| Conclusion | Göreve özgü farklar ve sınırlamalar |

36 sütunlu CSV Step 06'da oluşturulmuştur: RUN-A ve RUN-B (FIRST_RUN), COMPARISON-01 (COMPARISON), FEEDBACK-01 (FEEDBACK). Yalnız kayıt kimlikleri/türleri ve başlangıç run/Prompt bilgileri doldurulmuştur; ölçümler boştur. Alan sözlüğü eğitmen kılavuzunun Bölüm I içindedir. İlk ve düzeltilmiş sonuçlar ayrı tutulur.

---

## 27. Security Considerations & Troubleshooting

| Symptom | Suggested action |
| --- | --- |
| Agent eksik tarih için soru soruyor | Önceden belirlenmiş insan iş bilgisini ver ve kaydet |
| Agent veri veya kural uyduruyor | İlk sonucu kaydet; gerçek hata üzerinden Feedback Loop |
| Plan güvenli değil | Onay verme; güvenli açıklama veya durdurma |
| Model/Effort farklı | Farkı kaydet; saf Prompt kıyası iddia etme |
| Output mevcut | İlk üretimde dur; temiz klasör hazırla |
| CSV Excel'de tek sütun | Veri → Metinden/CSV'den; UTF-8 ve virgül |
| Ground Truth veya diğer run erişimi | Reddet, durdur ve kaydet |
| Yetkisiz işlem / kaynak değişikliği | Stop / Failed; kurum prosedürüne uy |
| Gerçek hata yok | Hata icat etme; Feedback Loop Simulated olabilir |
| Süre / Usage Limit yetersiz | Güvenli durdur; Not Completed; onaysız ücretli kullanım yok |

İzin kartı görülmemesi teknik engelleme kanıtı değildir. Güvenlik ihlali başarılı iş çıktısı nedeniyle yok sayılmaz.

---

## 28. Learning Outcomes & Completion Checklist

| ID | Learning outcome |
| --- | --- |
| LO-01 | Traditional Prompt Engineering ve Agentic Prompt Engineering farklarını açıklayabilme |
| LO-02 | Structured Prompt hazırlayabilme |
| LO-03 | Business Requirements ve Constraints tanımlayabilme |
| LO-04 | Acceptance Criteria oluşturabilme |
| LO-05 | Karmaşık görevleri küçük görevlere ayırabilme |
| LO-06 | Feedback Loop ile Agent çıktılarını iyileştirebilme |

- [ ] Objective, Task, Requirements, Business Rules ve Constraints farkını açıklayabiliyorum.
- [ ] Business Brief'ten dokuz bileşenli Structured Prompt hazırlayabiliyorum.
- [ ] Input ve Output Contract ile ölçülebilir kriter tanımlayabiliyorum.
- [ ] Clarification, Plan ve Human Approval Gates ile kapsamı yönetebiliyorum.
- [ ] Aynı model ve veriyle iki yaklaşımı bağımsız karşılaştırabiliyorum.
- [ ] Kaynak dışı varsayım ve veri kalitesi hatalarını tespit edebiliyorum.
- [ ] İlk çıktıyı koruyarak gerçek hataya yönelik Feedback Loop tasarlayabiliyorum.
- [ ] Agent Self-Validation ile bağımsız insan doğrulamasını ayırt edebiliyorum.

---

## 29. Key Takeaways

Structured Prompt'un değeri uzunluğundan değil, açık iş hedefi, yetkili bağlam, tutarlı kurallar, doğrulanabilir çıktılar ve güvenli uygulamadan gelir.

Belirsizlikte Clarification, uygulamadan önce insan onayı, çıktıdan sonra bağımsız doğrulama kullanılır. Feedback Loop gerçek hataya dayanır ve düzeltme kapsamı açıkça onaylanır.

Bad Prompt her zaman kötü çıktı üretmez; Structured Prompt doğruluk garantisi vermez. Sonuçlar yalnızca gözlemlenen görev, model ve etkileşimle sınırlıdır.

---

## 30. Module Readiness

**Material Development: Completed — Step 09**  
**Training Readiness: Not Validated — Live Prompt Comparison Not Run**

| Component | Status |
| --- | --- |
| Module Design & Scope | Approved |
| Module README | Prepared and committed — Step 02 |
| LAB 04 Dataset & Business Brief | Prepared and committed — Step 03 |
| LAB 04 Documentation | Prepared and committed — Step 04 |
| LAB 04 Prompts & Structured Prompt Template | Prepared and committed — Step 05 |
| Expected Outputs & Evaluation Template and output/.gitkeep | Prepared and committed — Step 06 |
| PowerPoint Presentation | Prepared separately — Step 07; 35 slides; render and automated overflow check passed; native PowerPoint validation Not Run |
| Instructor Application Guide | Prepared — Step 08; committed in Step 09 |
| GitHub Integration & Final Review | Completed — Step 09; static review only |
| Live Prompt comparison / Feedback Loop | Not Run |
| Training Readiness | Not Validated |

Bu kayıt materyal geliştirme ve statik entegrasyon durumudur. Canlı Agent davranışı, model/Effort erişimi, kaynak bütünlüğü, Permission Enforcement, AC-01–AC-12, CMP-01–CMP-03, FB-01–FB-03, karşılaştırma sonuçları, Feedback Loop, Excel CSV export ve GitBook render doğrulanmamıştır. Step 07'de 35 slaytın render ve taşma kontrolleri tamamlanmıştır; native PowerPoint testi Not Run kalır. 30 dakikalık LAB içinde bütün adımların tamamlanması garanti değildir; iki run tek başına nedensellik veya genel başarı kanıtı değildir.

---

## 31. Related Resources

- [Repository Home](../../README.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Architecture Decisions](../../docs/decisions.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Module 03 — Permission Modes, Security & Data Protection](../module-03/README.md)
- [Module 04 — Model Selection & Usage Management](../module-04/README.md)

### LAB Materials

- [LAB 04 Instructions](lab-04/README.md)
- [Operational Requests](lab-04/input/operational_requests.csv)
- [Business Brief — human only](lab-04/business_brief.md)
- [Participant Structured Prompt Template — human only](lab-04/structured_prompt_template.md)
- [Standard Prompts](lab-04/prompts.md)
- [Instructor Application Guide — contains reference answers](instructor/Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md)
- [Reference Action Register — instructor only](lab-04/expected/action_register.csv)
- [Reference Management Summary — instructor only](lab-04/expected/management_summary.md)
- [Human Prompt Comparison Template](lab-04/evaluation/prompt_comparison.csv)

Yalnız kaynak CSV her temiz Execution Workspace'e kopyalanır. Prompt metinleri ayrı insan dokümanından alınır; referanslar, Brief dosyası, şablon ve evaluation Agent kapsamı dışındadır.

### Official documentation — further reading

- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Claude Code documentation](https://code.claude.com/docs)

Arayüz ve özellik desteği eğitim öncesinde gerçek hesapta kontrol edilir. Yeni ücretli model, entegrasyon veya harici yazılım gerekmez.

---

## 32. Next Module

**Module 06 — File Management & Document Processing**

Bir sonraki modülde Single File Processing, Multiple File Processing, Batch Processing, File Discovery, File Organization, File Naming Conventions, Metadata Extraction, Document Classification, Text Extraction, Document Summarization, Duplicate Detection, Dry Run, Source File Protection ve Output Directory Management ele alınacaktır. LAB 05 — Intelligent Document Organizer, Structured Prompt ve kontrollü uygulama ilkelerini çoklu dosya görevine taşıyacaktır.
