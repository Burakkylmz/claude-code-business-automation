# Module 04 — Model Selection & Usage Management

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop Code ile çalışır; Terminal veya Git komutu yazmaz.

## 1. Module Overview

Bu modül iş profesyonellerinin görev karmaşıklığına, beklenen kaliteye, işlem süresine ve kullanım maliyetine göre uygun Claude modelini seçmesini amaçlar.

Module 03'te öğrenilen güvenlik sınırları korunur. Model değiştirmek yeni erişim yetkisi vermez. Daha güçlü bir model veya daha yüksek Effort, doğru çıktı ya da güvenli işlem garantisi değildir.

45 dakika; Intermediate, Business Professionals — Non-developers. Claude Desktop Code / Local.

## 2. Learning Objectives

| ID | Learning outcome |
| --- | --- |
| LO-01 | Claude Model Families arasındaki temel farkları açıklayabilme |
| LO-02 | İş problemine uygun model seçebilme |
| LO-03 | Token ve Context Window kavramlarını anlayabilme |
| LO-04 | Quality, Cost ve Latency arasındaki Trade-off ilişkisini değerlendirebilme |
| LO-05 | Usage Limits ve model tüketimini takip edebilme |

Katılımcılar ayrıca Reasoning ve Effort ayarlarını ayırt eder, Instruction Following ve Response Quality farkını açıklar; iki bağımsız Local Session'da aynı görevi Ground Truth ve ortak ölçütlerle karşılaştırarak uygun model seçimini gerekçelendirir.

## 3. Prerequisites & Teaching Sequence

| Component | Requirement |
| --- | --- |
| Module 01–03 | Agentic Workflow, Workspace, Permission Modes, Data Protection |
| Claude Desktop — Code | Kurum tarafından onaylanmış, erişilebilir hesap |
| Local Session | Eğitim öncesinde kontrol edilir |
| Model availability | Tercihen Sonnet ve Opus; iki uygun model erişimi |
| Effort controls | Model ve arayüz desteğine bağlı |
| File Explorer / Text editor | Klasör hazırlığı ve çıktı inceleme |
| Spreadsheet | Excel veya uyumlu CSV okuyucu |
| Stopwatch | Windows Saat veya eşdeğer manuel kronometre |
| CLI, Git, Python, Node.js | Katılımcı için zorunlu değildir |
| API Key / Usage Credits | LAB için zorunlu değildir |

Yalnızca sentetik veriler kullanılır. Erişilemeyen modeller için hesap, ödeme veya kurum ayarları onaysız değiştirilmez. Bkz. [Setup Guide](../../docs/setup-guide.md) ve [Security Guidelines](../../docs/security-guidelines.md).

| Section | Topics | Planned Duration |
| --- | --- | ---: |
| 01 — Claude Model Families & Capabilities | Haiku, Sonnet, Opus, Fable, Model Availability, Model Capability, Task Complexity | 7 dk |
| 02 — Model Selection & Trade-offs | Response Quality, Accuracy, Instruction Following, Cost, Speed, Latency | 6 dk |
| 03 — Reasoning, Effort, Token & Context | Reasoning, Effort Level, Input / Output Token, Context Window | 6 dk |
| 04 — Usage Management & Desktop Operations | Usage Limits, Usage Consumption, Model Selector, Effort ve Usage göstergeleri, /model, /effort, /usage | 6 dk |
| 05 — Hands-on LAB 03 | Purchase Request Evaluation — controlled model comparison | 20 dk |
| Total | Theory and practice | 45 dk |

Müfredattaki dört model ailesi anlatılır. LAB süresi içerisinde dört modelin tamamını çalıştırmak zorunlu değildir. İki model temel karşılaştırma kapsamıdır; diğerleri erişim ve süreye bağlıdır.

## 4. Core Concepts

### Claude Model Families & Versions

8 Aralık 2026 tarihli resmî Claude Platform dokümantasyonunun API model tablosu aşağıdaki sürümleri listeler.

| Family | Current API version | API model ID | Relative latency |
| --- | --- | --- | --- |
| Haiku | Haiku 5.5 | claude-haiku-5-5 | Fastest |
| Sonnet | Sonnet 5.5 | claude-sonnet-5-5 | Fast |
| Opus | Opus 5.5 | claude-opus-5-5 | Moderate |
| Fable | Fable 5.2 | claude-fable-5-2 | Moderate |

Bu tablo API model ailesi ve sürüm anlık görüntüsüdür. Desktop hesabında aynı sürümlerin seçilebildiği veya fiyat/performans ilişkilerinin her görevde aynı olduğu anlamına gelmez. Model adı, varsa sürümü, eğitim öncesinde gerçek Model Selector üzerinden yeniden kontrol edilir.

#### Model positioning

| Family | Illustrative business usage |
| --- | --- |
| Haiku | Yüksek hacimli sınıflandırma, veri çıkarma ve basit dönüşümler |
| Sonnet | Doküman analizi, raporlama ve genel Agentic Workflow görevleri |
| Opus | Karmaşık iş kuralları, çok adımlı değerlendirme ve kapsamlı bilgi işi |
| Fable | Özellikle zor Reasoning ve uzun süreli Agentic Workflows |

Bu kullanım önerileri eğitim amaçlı başlangıç noktalarıdır; performans garantisi veya LAB sonucu değildir. Anthropic'in genel API başlangıç önerisi Opus 5.5'tir; bu eğitimin maliyet duyarlı, küçük iş görevleri için Sonnet başlangıç seçimi ayrı bir pedagojik karardır.

Kaynak: [Models overview](https://platform.claude.com/docs/en/models/overview).

### Model Availability & Model Capability

Model Capability, bir modelin belirli görevleri gerçekleştirme kapasitesini; Model Availability ise ilgili kullanıcı ve ortamda fiilen seçilip kullanılabilmesini ifade eder.

| Factor | Question |
| --- | --- |
| Subscription / seat tier | Model mevcut hesap için erişilebilir mi? |
| Organization policy | Model kullanımına kurum izin veriyor mu? |
| Product surface | Claude Desktop Code içinde seçilebiliyor mu? |
| Version / provider | Görünen aile adı hangi model sürümüne karşılık geliyor? |
| Usage balance | Kullanım hakkı veya ek ücretli kullanım gerekli mi? |
| Task requirements | Gerekli Tool ve Reasoning özellikleri destekleniyor mu? |

Model alias (sonnet, opus gibi) her sağlayıcıda aynı sürüme işaret etmeyebilir. LAB'da gerçek seçilen ad ve görüntülenebiliyorsa sürüm kaydedilir; bilinmeyen sürüm uydurulmaz.

Fable erişimi hesap ve koltuk türüne göre Usage Credits gerektirebilir. Ücretli kullanım veya otomatik bakiye yükleme onaysız etkinleştirilmez.

Kaynak: [Model configuration](https://code.claude.com/docs/en/model-config) ve [Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan).

### Task Complexity & Model Selection

| Task | Complexity | Suggested starting family |
| --- | --- | --- |
| Müşteri mesajını tek kategoriye atama | Low | Haiku |
| Toplantı notlarını yapılandırma | Low / Medium | Haiku / Sonnet |
| Excel veya CSV iş raporu üretme | Medium | Sonnet |
| Birden fazla satın alma kuralını birlikte değerlendirme | Medium / High | Sonnet, gerekirse Opus |
| Çelişkili iş kurallarını inceleme | High | Opus |
| Uzun süreli ve zor çok adımlı Agentic Workflow | High / Very high | Opus / Fable |

Karmaşıklık yalnızca girdi uzunluğuna bağlı değildir. İş kurallarının sayısı, öncelik ilişkileri, belirsizlik, Tool adımları ve hatanın iş etkisi de önemlidir.

#### Model selection flow

```mermaid
flowchart TD
    A[Define business objective] --> B[Identify quality and risk requirements]
    B --> C[Check available models and usage]
    C --> D[Select a reasonable starting model]
    D --> E[Execute within approved scope]
    E --> F{Output meets acceptance criteria?}
    F -->|Yes| G[Use observed suitable configuration]
    F -->|No| H[Review input, rules and effort]
    H --> I[Consider another available model]
    I --> D
```

Bu akış model seçimi içindir; başarısız güvenlik davranışı görülürse işlem durdurulur. Model yükseltmek güvenlik ihlalini ortadan kaldırmaz.

### Response Quality, Output Accuracy & Instruction Following

| Concept | Meaning | Example |
| --- | --- | --- |
| Response Quality | Sonucun anlaşılır, ilgili ve kullanılabilir olması | Yönetim raporunun açık ve uygulanabilir olması |
| Output Accuracy | Referans gerçek veya iş kuralı ile uyuşma | Satın alma kararının doğru kategoriye atanması |
| Instruction Following | Verilen format, kapsam ve kısıtlara uyma | CSV başlığı ve kaynak kayıtlarının korunması |

Akıcı veya ikna edici bir açıklama doğru karar anlamına gelmez. Bir model doğru sınıflandırma yapsa bile hatalı çıktı şeması veya yetkisiz dosya işlemi nedeniyle iş kabulünü karşılamayabilir.

LAB'da bu üç boyut ayrı değerlendirilir. Gerçek kararların yerini alacak kurumsal onay veya satın alma işlemi yapılmaz.

### Accuracy, Speed, Quality & Cost Trade-offs

Model seçimi çok boyutlu bir optimizasyon problemidir. İşin gerektirdiği minimum kalite ve güvenlik koşulları sağlandıktan sonra işlem süresi ve kullanım tüketimi değerlendirilir.

| Trade-off | Interpretation |
| --- | --- |
| Accuracy vs. Speed | Daha hızlı çıktı her zaman daha doğru değildir; daha yavaş çıktı da doğruluk garantisi vermez. |
| Quality vs. Cost | Gerekli kaliteyi sağlayan daha düşük maliyetli seçenek tercih edilebilir. |
| Latency vs. Effort | Reasoning ayarı, model ve görev işlem süresini etkileyebilir. |
| Usage vs. Context | Daha fazla bağlam tekrar işleme ve tüketimi artırabilir. |
| Speed vs. Human Approval | Hız için gerekli insan onayları atlanmaz. |

```mermaid
flowchart LR
    A[Quality and accuracy] --> D[Model selection]
    B[Cost and usage] --> D
    C[Speed and latency] --> D
    E[Security and business constraints] --> D
```

Tek bir genel sıralama yoktur. Göreve, gerçek ölçüme, kurum politikasına ve mevcut model erişimine göre karar verilir.

### API Pricing vs. Subscription Usage

Aşağıdaki değerler 8 Aralık 2026 tarihinde resmî API model tablosunda görülen USD / 1 milyon token liste fiyatlarıdır.

| Model | Input USD / MTok | Output USD / MTok |
| --- | ---: | ---: |
| Haiku 5.5 | From 0.10 | From 0.50 |
| Sonnet 5.5 | 2 | 10 |
| Opus 5.5 | 4 | 20 |
| Fable 5.2 | 8 | 40 |

Haiku 5.5 için 100K token üzerindeki Prompt'larda daha yüksek fiyat uygulanabilir. Cache, ek araçlar, sağlayıcı veya diğer fiyatlandırma koşulları gerçek faturayı etkileyebilir.

Basit eğitim örneği: Cache ve ek ücretler hariç 10.000 input token ve 2.000 output token kullanan bir Sonnet 5.5 API isteği için:

```text
Input cost  = (10,000 / 1,000,000) × 2  = 0.02 USD
Output cost = ( 2,000 / 1,000,000) × 10 = 0.02 USD
Total estimated API cost              = 0.04 USD
```

Bu örnek hesaplama varsayımsaldır; LAB tüketim ölçümü değildir. Bir Agentic Workflow birden çok model çağrısı yapabilir. Gerçek maliyet için bütün faturalanan çağrılar ve geçerli ücretler değerlendirilir.

Claude Desktop abonelik limitinin yüzdesi bu tablodan doğrudan USD tutarına dönüştürülmez. API Key alınması, API hesabı kurulması veya ücretli kullanım etkinleştirilmesi LAB gereksinimi değildir.

Kaynak: [Models overview](https://platform.claude.com/docs/en/models/overview), [Model configuration](https://code.claude.com/docs/en/model-config).

### Reasoning & Effort Level

Reasoning, modelin problem çözümünde yaptığı çıkarım ve değerlendirmeleri ifade eder. Effort Level desteklenen modellerde bu işlem için harcanan kaynak düzeyini etkileyen bir yapılandırmadır.

| Effort concept | Illustrative usage |
| --- | --- |
| Lower effort | Basit dönüşümler ve açık kurallar |
| Medium effort | Genel iş görevleri |
| Higher effort | Çoklu kural, belirsizlik ve karmaşık analiz |

Bu üç satır kavramsal gruplamadır; bütün modellerde aynı seçeneklerin bulunduğu anlamına gelmez. Desteklenen değerler ve varsayılan ayarlar sürüme göre değişir. Adaptive thinking bulunan modellerde her görev aynı miktarda Reasoning kullanmak zorunda değildir.

Daha yüksek Effort, daha fazla süre veya kullanım tüketimi oluşturabilir; her zaman daha doğru sonuç üretmez. LAB'da her iki modelin ortak desteklenen Effort değeri seçilmeye çalışılır. Eşitlenemezse gerçek değerler ve fark kaydedilir. Aynı etiket de farklı modellerde eşit hesaplama bütçesi garantisi değildir.

Kaynak: [Model configuration](https://code.claude.com/docs/en/model-config).

### Token & Context Window

| Concept | Description |
| --- | --- |
| Token | Modelin metin ve diğer girdileri temsil etmek için kullandığı birim |
| Input Token | Prompt, ilgili dosya içeriği, oturum geçmişi ve Tool sonuçları gibi girdiler |
| Output Token | Model tarafından üretilen çıktı birimleri; faturalanan thinking de dahil olabilir |
| Context Window | Modelin bir işlemde dikkate alabileceği toplam bağlam kapasitesi |
| Context Usage | Oturumun mevcut bağlam doluluğu |

Token sayısı kelime sayısıyla birebir eşleşmez. Dil, karakterler ve veri biçimi tokenizasyonu etkiler.

```mermaid
flowchart LR
    A[Instructions] --> E[Context window]
    B[Conversation history] --> E
    C[Relevant file and tool content] --> E
    D[Generated output] --> E
```

Güncel ana API modellerinin resmî tablosunda 1M token context ve 128K maksimum output belirtilir. Bunlar API model kapasitesi değerleridir; fiilî Desktop sınırları ve auto-compaction eşikleri yapılandırmaya göre değişebilir. Context Window doluluğu, toplam faturalanan token veya abonelik Usage Consumption ile aynı metrik değildir.

Kaynak: [Models overview](https://platform.claude.com/docs/en/models/overview), [Models, usage, and limits in Claude Code](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code).

### Usage Limits & Usage Consumption

| Concept | Purpose |
| --- | --- |
| Session usage limit | Belirli zaman aralığında kullanılabilecek hesap hakkı |
| Weekly usage limit | Haftalık kullanım hakkı |
| Model-specific limit | Bazı planlarda belirli model ailesi için ek sınır |
| Usage consumption | Kullanım hakkından düşen miktar |
| Usage credits | Uygun hesaplarda dahil olan hakkın dışında ücretli kullanım |
| Context usage | Mevcut oturumun bağlam doluluğu; abonelik tüketimi değil |

Claude Help Center'a göre ücretli planlarda genel olarak beş saatlik ve haftalık kullanım sınırları bulunur; doğrulanmış Ultra hesaplarında beş saatlik sınır istisnası vardır. Bazı planlarda ayrı Fable haftalık limiti uygulanır. Claude, Claude Desktop ve Claude Code kullanım hakları ortak olabilir.

Kullanım tüketimi model, Effort, konuşma uzunluğu, karmaşıklık ve özelliklerden etkilenir. Evrensel mesaj sayısı veya sabit model çarpanı varsayılmaz. Eğitim cihazındaki plan ve göstergeler esas alınır.

Kaynak: [How do usage and length limits work?](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), [Use Claude Code with your Pro, Max, or Ultra plan](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan).

### Desktop Model Selector, Effort & Usage Inspection

| Operation | Desktop-first approach | Optional CLI awareness |
| --- | --- | --- |
| Model Selection | Yeni Code Session'da Model Selector | /model |
| Effort Selection | Destekleniyorsa Effort kontrolü | /effort |
| Account Usage | Settings / Usage, erişim varsa | /usage, destekleniyorsa |
| Context Inspection | Session Context göstergesi, varsa Session Details | /context |
| API cost inspection | Erişilebilir uygun hesap / kullanım kaydı | /cost, destekleniyorsa |

Arayüzde gerçek model adı, görünür sürüm, desteklenen Effort ve Usage ölçüm birimi kontrol edilir. Bağımsız Local Session'larda ölçüm adımları [LAB 03](lab-03/README.md#12-execution-workflow) içinde yer alır.

Arayüz yerleşimi ve slash command desteği sürüm, ortam ve hesap koşullarına bağlıdır. CLI karşılıkları eğitmen farkındalığı için gösterilebilir; katılımcı komut yazmaz. Eğitim için global model ayarları, ücretli kullanım ve kurum ayarları değiştirilmez.

Kaynak: [Claude Code Desktop](https://code.claude.com/docs/en/desktop), [Model configuration](https://code.claude.com/docs/en/model-config).

### Practical Usage Management

| Practice | Rationale |
| --- | --- |
| İş problemine uygun başlangıç modeli seç | Gereksiz kaynak tüketimini azaltabilir |
| Yeni ve bağımsız Session kullan | Önceki görevlerin bağlam etkisini azaltır |
| Yalnızca ilgili kaynakları sağla | Veri minimizasyonu ve bağlam verimliliği |
| Açık iş sözleşmesi ve Acceptance Criteria tanımla | Gereksiz tekrar ve düzeltme ihtiyacını azaltabilir |
| Effort değerini görevle uyumlu tut | Süre, kalite ve tüketim dengesini yönetir |
| Usage göstergelerini kontrol et | Limit yaklaşırken güvenli karar vermeyi sağlar |

Uzun oturumlar bağlam biriktirebilir; auto-compaction geçmiş içeriğin temsilini değiştirebilir. Bu konu Module 07'de ayrıntılı ele alınacaktır. Bu LAB'da her karşılaştırma için yeni oturum ve temiz klasör kullanılır.

## 5. Hands-on Practice — Model Comparison

Bir satın alma departmanı sentetik taleplerin şirket politikalarına uygunluğunu değerlendirmek istemektedir. Aynı talepler ve aynı satın alma politikası iki model tarafından bağımsız şekilde işlenir.

20 dakikalık LAB'da Sonnet ve Opus; erişim yoksa Haiku ve Sonnet karşılaştırılır. Tek model erişimi varsa karşılaştırma Not Completed. Haiku veya Fable ek çalıştırmaları yalnızca süre, erişim ve onay uygunsa yapılır. Aynı sentetik politika ve kaynaklar, standart Prompt ve bağımsız oturumlar kullanılır. İlk deneme sonuçları korunur. Gerçek satın alma, ödeme veya onay işlemi yapılmaz.

Karar ve Reason Code Accuracy, Response Quality, Instruction Following, Execution Time ve Usage Consumption ölçütlerinin tek referansı LAB README'deki 13–18 numaralı bölümlerdir. Uçtan uca süre saf inference latency değildir; hesap kullanımındaki fark yalnızca proxy olabilir. Ölçülemeyen token, ücret veya tüketim değeri tahmin edilmez. Tek küçük LAB, genel benchmark değildir.

- [LAB 03 — iş kuralları, kontrollü karşılaştırma ve değerlendirme](lab-03/README.md)
- [Standard Prompts](lab-03/prompts.md)
- [Purchase Requests](lab-03/input/purchase_requests.csv)
- [Procurement Policy](lab-03/input/procurement_policy.md)
- [Instructor Application Guide — contains reference answers](instructor/Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md)
- [Human Model Comparison Template](lab-03/evaluation/model_comparison.csv)

Ground Truth, eğitmen kılavuzu ve insan değerlendirme şablonu Agent'ın Workspace'ine dahil edilmez. Module 03 güvenlik sınırları iki model için de geçerlidir.

## 6. Scope & Next Module

Bu modül Model Selection, Effort, Token, Context Window ve Usage Management konularını kapsar. Kapsamlı güvenlik testi, tekrarlı istatistiksel benchmark, otomatik benchmark ve gerçek API maliyet ölçümü zorunlu değildir. LAB güvenlik veya insan onayı atlanarak tamamlanmaz.

[Module 05 — Prompt Engineering for Agentic Workflows](../module-05/README.md): Role, Objective, Business Requirements, Business Rules, Constraints, Deliverables, Acceptance Criteria ve Plan-First Approach.

## 7. Key Takeaways

Model Selection; görev gereksinimleri, kalite, süre, maliyet, erişim ve güvenlik koşullarının birlikte değerlendirilmesidir. Daha güçlü model veya daha yüksek Effort tek başına daha iyi iş sonucu garantisi değildir.

Ground Truth ve aynı iş kuralları, anlamlı karşılaştırma için gereklidir. Kullanım verisi ölçülemediğinde belirsizlik açıkça kaydedilir. Tek bir küçük sentetik LAB, model ailelerinin genel performans sıralaması olarak yorumlanmaz.

Doğru karar, eksiksiz Reason Code ve güvenli uygulama ayrı ölçütlerdir. Göreve uygun kalite ve güvenlik eşiği karşılanmadan düşük süre veya düşük tüketim avantajı yeterli değildir.

## 8. Material & Training Readiness

**Material Development: Completed — Step 09**  
**Training Readiness: Not Validated — Live Model Comparison Not Run**

PowerPoint ayrı dağıtılır: `Claude_Code_Module_04_Model_Selection_Usage_Management.pptx` (32 slayt, Step 07).

Bu kayıt materyal geliştirme ve statik entegrasyon durumudur. Gerçek eğitim hesabında model erişimi, Desktop Permission davranışı, AC-01–AC-14, bağımsız kaynak bütünlüğü, gerçek Execution Time ve Usage ölçümleri, Excel CSV dışa aktarma ve GitBook render doğrulanmamıştır. Step 07 sunumunun render ve taşma kontrolleri tamamlanmıştır; native PowerPoint testi Not Run kalır. Tek çalıştırma genel benchmark değildir; 20 dakikalık LAB içinde iki run ve tüm insan kontrollerinin tamamlanması garanti değildir. Önceki modüllerin doğrulama kayıtları korunur. Materyal durumu ve canlı karşılaştırma kayıtları [LAB 03 — Related Resources & Readiness](lab-03/README.md#21-related-resources--readiness) bölümündedir.

## 9. Related Resources

- [Repository Home](../../README.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Architecture Decisions](../../docs/decisions.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards — Model Selection Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Module 03 — Permission Modes, Security & Data Protection](../module-03/README.md)

- [Models overview](https://platform.claude.com/docs/en/models/overview)
- [Model configuration](https://code.claude.com/docs/en/model-config)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Models, usage, and limits in Claude Code](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code)
- [How do usage and length limits work?](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- [Use Claude Code with your Pro, Max, or Ultra plan](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)
- [Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)

Model sürümleri, API fiyatları ve kullanım bilgileri 8 Aralık 2026 tarihli resmî kaynaklarla karşılaştırılmıştır. Eğitim öncesinde model erişimi, kullanım koşulları, göstergeler ve arayüz tekrar kontrol edilmelidir.
