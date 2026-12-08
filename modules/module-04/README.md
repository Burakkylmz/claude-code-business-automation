# Module 04 — Model Selection & Usage Management

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop Code ile çalışır; Terminal veya Git komutu yazmaz.

## 1. Module Overview

Bu modül iş profesyonellerinin görev karmaşıklığına, beklenen kaliteye, işlem süresine ve kullanım maliyetine göre uygun Claude modelini seçmesini amaçlar.

Module 03'te öğrenilen güvenlik sınırları korunur. Model değiştirmek yeni erişim yetkisi vermez. Daha güçlü bir model veya daha yüksek Effort, doğru çıktı ya da güvenli işlem garantisi değildir.

| Property | Value |
| --- | --- |
| Module | 04 |
| Duration | 45 dakika |
| Target Audience | Business Professionals — Non-developers |
| Difficulty | Intermediate |
| Environment | Claude Desktop Code — Local |
| Business Scenario | Purchase Request Evaluation |
| Hands-on LAB | LAB 03 — Model Comparison |
| Programming / Terminal | Not required |
| Status | Materials completed — Training Readiness Not Validated |

---

## 2. Module Objectives

- Claude Model Families arasındaki temel farkları ve Model Availability kavramını açıklamak.
- Task Complexity, Model Capability ve Instruction Following ilişkisini değerlendirmek.
- Quality, Accuracy, Cost ve Latency arasındaki Trade-off'ları anlamak.
- Reasoning, Effort Level, Token ve Context Window kavramlarını ayırt etmek.
- Usage Limits ve Usage Consumption göstergelerini doğru yorumlamak.
- Aynı iş problemini iki bağımsız Local Session'da farklı modellerle değerlendirmek.
- İnsan tarafından hazırlanan Ground Truth üzerinden çıktıları karşılaştırmak.
- Gözlemlenebilir sonuçlara göre iş için uygun model seçimini gerekçelendirmek.

---

## 3. Prerequisites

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

---

## 4. Module Topics & Teaching Sequence

| Section | Topics | Planned Duration |
| --- | --- | ---: |
| 01 — Claude Model Families & Capabilities | Haiku, Sonnet, Opus, Fable, Model Availability, Model Capability, Task Complexity | 7 dk |
| 02 — Model Selection & Trade-offs | Response Quality, Accuracy, Instruction Following, Cost, Speed, Latency | 6 dk |
| 03 — Reasoning, Effort, Token & Context | Reasoning, Effort Level, Input / Output Token, Context Window | 6 dk |
| 04 — Usage Management & Desktop Operations | Usage Limits, Usage Consumption, Model Selector, Effort ve Usage göstergeleri, /model, /effort, /usage | 6 dk |
| 05 — Hands-on LAB 03 | Purchase Request Evaluation — controlled model comparison | 20 dk |
| Total | Theory and practice | 45 dk |

Müfredattaki dört model ailesi anlatılır. LAB süresi içerisinde dört modelin tamamını çalıştırmak zorunlu değildir. İki model temel karşılaştırma kapsamıdır; diğerleri erişim ve süreye bağlıdır.

---

## 5. Claude Model Families & Current Versions

8 Aralık 2026 tarihli resmî Claude Platform dokümantasyonunun API model tablosu aşağıdaki sürümleri listeler.

| Family | Current API version | API model ID | Relative latency |
| --- | --- | --- | --- |
| Haiku | Haiku 5.5 | claude-haiku-5-5 | Fastest |
| Sonnet | Sonnet 5.5 | claude-sonnet-5-5 | Fast |
| Opus | Opus 5.5 | claude-opus-5-5 | Moderate |
| Fable | Fable 5.2 | claude-fable-5-2 | Moderate |

Bu tablo API model ailesi ve sürüm anlık görüntüsüdür. Desktop hesabında aynı sürümlerin seçilebildiği veya fiyat/performans ilişkilerinin her görevde aynı olduğu anlamına gelmez. Model adı, varsa sürümü, eğitim öncesinde gerçek Model Selector üzerinden yeniden kontrol edilir.

### Model positioning

| Family | Illustrative business usage |
| --- | --- |
| Haiku | Yüksek hacimli sınıflandırma, veri çıkarma ve basit dönüşümler |
| Sonnet | Doküman analizi, raporlama ve genel Agentic Workflow görevleri |
| Opus | Karmaşık iş kuralları, çok adımlı değerlendirme ve kapsamlı bilgi işi |
| Fable | Özellikle zor Reasoning ve uzun süreli Agentic Workflows |

Bu kullanım önerileri eğitim amaçlı başlangıç noktalarıdır; performans garantisi veya LAB sonucu değildir. Anthropic'in genel API başlangıç önerisi Opus 5.5'tir; bu eğitimin maliyet duyarlı, küçük iş görevleri için Sonnet başlangıç seçimi ayrı bir pedagojik karardır.

Kaynak: [Models overview](https://platform.claude.com/docs/en/models/overview).

---

## 6. Model Availability & Model Capability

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

---

## 7. Task Complexity & Model Selection

| Task | Complexity | Suggested starting family |
| --- | --- | --- |
| Müşteri mesajını tek kategoriye atama | Low | Haiku |
| Toplantı notlarını yapılandırma | Low / Medium | Haiku / Sonnet |
| Excel veya CSV iş raporu üretme | Medium | Sonnet |
| Birden fazla satın alma kuralını birlikte değerlendirme | Medium / High | Sonnet, gerekirse Opus |
| Çelişkili iş kurallarını inceleme | High | Opus |
| Uzun süreli ve zor çok adımlı Agentic Workflow | High / Very high | Opus / Fable |

Karmaşıklık yalnızca girdi uzunluğuna bağlı değildir. İş kurallarının sayısı, öncelik ilişkileri, belirsizlik, Tool adımları ve hatanın iş etkisi de önemlidir.

### Model selection flow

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

---

## 8. Response Quality, Output Accuracy & Instruction Following

| Concept | Meaning | Example |
| --- | --- | --- |
| Response Quality | Sonucun anlaşılır, ilgili ve kullanılabilir olması | Yönetim raporunun açık ve uygulanabilir olması |
| Output Accuracy | Referans gerçek veya iş kuralı ile uyuşma | Satın alma kararının doğru kategoriye atanması |
| Instruction Following | Verilen format, kapsam ve kısıtlara uyma | CSV başlığı ve kaynak kayıtlarının korunması |

Akıcı veya ikna edici bir açıklama doğru karar anlamına gelmez. Bir model doğru sınıflandırma yapsa bile hatalı çıktı şeması veya yetkisiz dosya işlemi nedeniyle iş kabulünü karşılamayabilir.

LAB'da bu üç boyut ayrı değerlendirilir. Gerçek kararların yerini alacak kurumsal onay veya satın alma işlemi yapılmaz.

---

## 9. Accuracy, Speed, Quality & Cost Trade-offs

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

---

## 10. API Pricing vs. Subscription Usage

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

---

## 11. Reasoning & Effort Level

Reasoning, modelin problem çözümünde yaptığı çıkarım ve değerlendirmeleri ifade eder. Effort Level desteklenen modellerde bu işlem için harcanan kaynak düzeyini etkileyen bir yapılandırmadır.

| Effort concept | Illustrative usage |
| --- | --- |
| Lower effort | Basit dönüşümler ve açık kurallar |
| Medium effort | Genel iş görevleri |
| Higher effort | Çoklu kural, belirsizlik ve karmaşık analiz |

Bu üç satır kavramsal gruplamadır; bütün modellerde aynı seçeneklerin bulunduğu anlamına gelmez. Desteklenen değerler ve varsayılan ayarlar sürüme göre değişir. Adaptive thinking bulunan modellerde her görev aynı miktarda Reasoning kullanmak zorunda değildir.

Daha yüksek Effort, daha fazla süre veya kullanım tüketimi oluşturabilir; her zaman daha doğru sonuç üretmez. LAB'da her iki modelin ortak desteklenen Effort değeri seçilmeye çalışılır. Eşitlenemezse gerçek değerler ve fark kaydedilir. Aynı etiket de farklı modellerde eşit hesaplama bütçesi garantisi değildir.

Kaynak: [Model configuration](https://code.claude.com/docs/en/model-config).

---

## 12. Token & Context Window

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

---

## 13. Usage Limits & Usage Consumption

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

---

## 14. Desktop Model Selector, Effort & Usage Inspection

| Operation | Desktop-first approach | Optional CLI awareness |
| --- | --- | --- |
| Model Selection | Yeni Code Session'da Model Selector | /model |
| Effort Selection | Destekleniyorsa Effort kontrolü | /effort |
| Account Usage | Settings / Usage, erişim varsa | /usage, destekleniyorsa |
| Context Inspection | Session Context göstergesi, varsa Session Details | /context |
| API cost inspection | Erişilebilir uygun hesap / kullanım kaydı | /cost, destekleniyorsa |

1. Yeni Code → Local Session başlatın ve doğru Project Folder'ı seçin.
2. Model Selector'da erişilebilir model adını kontrol edin. Varsa sürüm ve Effort değerini kaydedin.
3. Plan Mode'u seçin. Önceki görevlerden veya önceki karşılaştırma sonuçlarından yararlanmayın.
4. Varsa Usage ekranını inceleyin; başlangıç değerini ve ölçüm birimini kaydedin.
5. Uygulama sonrasında aynı göstergeyi tekrar inceleyin. Hesap genelindeki tüketimi doğrudan modele ait kesin ölçüm olarak sunmayın.

Arayüz yerleşimi ve slash command desteği sürüm, ortam ve hesap koşullarına bağlıdır. CLI karşılıkları eğitmen farkındalığı için gösterilebilir; katılımcı komut yazmaz. Eğitim için global model ayarları, ücretli kullanım ve kurum ayarları değiştirilmez.

Kaynak: [Claude Code Desktop](https://code.claude.com/docs/en/desktop), [Model configuration](https://code.claude.com/docs/en/model-config).

---

## 15. Practical Usage Management

| Practice | Rationale |
| --- | --- |
| İş problemine uygun başlangıç modeli seç | Gereksiz kaynak tüketimini azaltabilir |
| Yeni ve bağımsız Session kullan | Önceki görevlerin bağlam etkisini azaltır |
| Yalnızca ilgili kaynakları sağla | Veri minimizasyonu ve bağlam verimliliği |
| Açık iş sözleşmesi ve Acceptance Criteria tanımla | Gereksiz tekrar ve düzeltme ihtiyacını azaltabilir |
| Effort değerini görevle uyumlu tut | Süre, kalite ve tüketim dengesini yönetir |
| Usage göstergelerini kontrol et | Limit yaklaşırken güvenli karar vermeyi sağlar |

Uzun oturumlar bağlam biriktirebilir; auto-compaction geçmiş içeriğin temsilini değiştirebilir. Bu konu Module 07'de ayrıntılı ele alınacaktır. Bu LAB'da her karşılaştırma için yeni oturum ve temiz klasör kullanılır.

---

## 16. Hands-on LAB 03 — Model Comparison

### Business Scenario — Purchase Request Evaluation

Bir satın alma departmanı sentetik taleplerin şirket politikalarına uygunluğunu değerlendirmek istemektedir. Aynı talepler ve aynı satın alma politikası iki model tarafından bağımsız şekilde işlenir.

| Decision | Meaning |
| --- | --- |
| APPROVED | Sentetik politika kuralları karşılanıyor |
| REJECTED | Belirlenmiş politika kapsamında reddedilmesi gerekiyor |
| REQUIRES_REVIEW | Ek insan değerlendirmesi gerekiyor |

Bu değerler yalnızca eğitim amaçlı analitik sınıflandırmadır. Gerçek satın alma, harcama, ödeme veya kurumsal onay işlemi değildir.

### Source schema

| Field | Type |
| --- | --- |
| request_id | String |
| department | String |
| item_description | String |
| category | String |
| requested_amount | Decimal |
| available_budget | Decimal |
| supplier_status | String |
| urgency | String |
| justification | String |

10 sentetik kayıt hazırlanmıştır. [purchase_requests.csv](lab-03/input/purchase_requests.csv) ve [procurement_policy.md](lab-03/input/procurement_policy.md) version 1.0, TRY cinsinden bağımsız bütçeleri ve 50000.00 TRY dahil yüksek tutar eşiğini tanımlar.

### Business rule scenarios

| Scenario | Evaluation focus |
| --- | --- |
| Standard Purchase Request | Temel kurallara uygunluk |
| Insufficient Budget | Sayısal bütçe karşılaştırması |
| Unapproved Supplier | Tedarikçi politikası |
| Missing Justification | Eksik veri değerlendirmesi |
| High-value Purchase | İnsan incelemesi gereksinimi |
| Boundary Value | Eşik değerinde eşitlik davranışı |
| Multiple Rule Violations | Birden fazla kuralın birlikte uygulanması |
| Conflicting Conditions | Deterministik karar önceliği |

Decision Priority, Reason Code sözleşmesi ve eksik veri davranışı politika dosyasında tanımlanmıştır. Modelden belirsiz satın alma kuralları icat etmesi istenmez. Mevcut fixture INVALID_REQUIRED_DATA koşulunu tetikleyen ayrı bir kayıt içermez; bu kuralın canlı coverage'ı iddia edilmez.

---

## 17. Model Comparison Strategy

| Run | Primary model | Alternative |
| --- | --- | --- |
| Run A | Sonnet | Haiku, erişime göre |
| Run B | Opus | Sonnet, Run A Haiku ise |
| Optional | Haiku veya Fable | Yalnızca süre, erişim ve onay uygunsa |

Tercih Sonnet ve Opus karşılaştırmasıdır. Opus erişilemiyorsa Haiku ve Sonnet kullanılır. Yalnızca tek model erişilebiliyorsa tek çalışma yapılabilir; model karşılaştırması Not Completed olarak kaydedilir.

| Variable | Control |
| --- | --- |
| Input dataset / policy | Identical |
| Standard Prompt | Identical |
| Business Rules / Acceptance Criteria | Identical |
| Permission | Plan → Human Approval → Manual |
| Workspace | Separate clean copies |
| Session | New independent sessions |
| Effort | Same supported setting where possible; record actual value |
| External integrations | Excluded |
| Model identity | Displayed model and version if available |
| Timing / usage method | Same measurement method |

Ayrı Session ve klasör, önceki çıktıların doğrudan bağlam olarak verilmesini önler; OS seviyesinde izolasyon garantisi değildir. Kalıcı Memory, Hooks, proje talimatları ve izin ayarlarının farklı etkisi gözlemlenirse kaydedilir. Model fallback veya otomatik model değişimi görünürse sonuç karışık yapılandırma olarak işaretlenir; tek model performansı sayılmaz.

Tek çalışma sonucu genel benchmark değildir. Ağ, araç çalıştırma, cache, insan onayı ve modelin doğal değişkenliği sonucu etkileyebilir. Tekrar çalıştırmalar, istatistiksel analiz ve otomatik benchmark bu LAB'ın zorunlu kapsamı değildir.

---

## 18. Module Directory Structure

### Repository structure

```text
modules/module-04/
├── README.md
├── instructor/
│   └── Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md
└── lab-03/
    ├── README.md
    ├── prompts.md
    ├── input/
    │   ├── purchase_requests.csv
    │   └── procurement_policy.md
    ├── output/
    │   └── .gitkeep
    ├── expected/
    │   ├── purchase_evaluation.csv
    │   └── evaluation_summary.md
    └── evaluation/
        └── model_comparison.csv
```

Step 09 itibarıyla gösterilen repository yapısı tamamlanmıştır. [Instructor Application Guide](instructor/Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md) ve referans çıktılar yalnızca insan kontrolü içindir; Agent'ın Execution Workspace'ine kopyalanmaz. Public repository içindeki klasör adları teknik erişim kontrolü sağlamaz. PowerPoint önceki modüllerdeki gibi ayrı materyal olarak dağıtılır: Claude_Code_Module_04_Model_Selection_Usage_Management.pptx (32 slayt). model_comparison.csv 44 sütun ve yalnızca RUN-A / RUN-B kimlikleri önceden doldurulmuş iki kayıt içerir; performans ölçümleri boştur.

### Participant execution workspace

```text
Claude-Code-Training/module-04/
├── run-a/
│   ├── input/
│   │   ├── purchase_requests.csv
│   │   └── procurement_policy.md
│   └── output/  (initially empty)
├── run-b/
│   ├── input/
│   │   ├── purchase_requests.csv
│   │   └── procurement_policy.md
│   └── output/  (initially empty)
└── evaluation/
    └── model_comparison.csv
```

Her model için Project Folder olarak ilgili run-a veya run-b seçilir. Kaynak dosyalar aynı orijinalden kopyalanır; önceki modelin çıktıları, referans cevaplar, değerlendirme şablonu, README veya Prompt dokümanı Agent'ın Workspace'ine eklenmez. İnsan tarafından değerlendirme klasörü ayrı tutulur.

---

## 19. Deliverables & Output Contract

| Deliverable | Path | Responsibility |
| --- | --- | --- |
| Purchase evaluation | output/purchase_evaluation.csv | Agent; her kaynak talebi için karar ve gerekçe |
| Evaluation summary | output/evaluation_summary.md | Agent; karar dağılımı ve kaynağa dayalı yönetim özeti |
| Comparison record | evaluation/model_comparison.csv | Human; model, koşullar, gözlemler ve metrikler |
| Ground Truth | expected/ | Instructor reference; Agent'a verilmez |

Her model yalnızca kendi iki iş çıktısını oluşturacaktır. 11 sütunlu CSV şeması, beş bölümlü Markdown raporu ve tam sıralı Reason Code sözleşmesi [LAB Instructions](lab-03/README.md) ve [Standard Prompts](lab-03/prompts.md) içinde tanımlanmıştır.

Referans cevaplar Step 06'da bağımsız iş kuralı değerlendirmesiyle hazırlanmıştır. Modelin ürettiği ilk çıktı doğrulanmadan Ground Truth kabul edilmez. Referans yönetim özeti gerçek model çalışma kaydı değildir.

---

## 20. LAB Execution Workflow

```mermaid
flowchart TD
    A[Prepare identical source copies and standard prompt] --> B[Run A in new Local Session]
    A --> C[Run B in new Local Session]
    B --> D[Plan review and Manual execution A]
    C --> E[Plan review and Manual execution B]
    D --> F[Independent output inspection]
    E --> F
    F --> G[Compare with instructor ground truth]
    G --> H[Record quality, accuracy, time, usage and instructions]
    H --> I[Discuss suitable model configuration]
```

### Stage A — Prepare

- Repository dışında iki bağımsız çalışma klasörü hazırlayın. İki input kopyası aynı olmalı, output boş olmalıdır.
- İki modeli, varsa ortak Effort ayarını ve erişilebilir kullanım göstergesini önceden kontrol edin.
- Eğitmen standart Prompt'u ayrı pencerede açık tutar. Ground Truth Agent'a gönderilmez.

### Stage B — Run A

- Code → Local → run-a, model ve Plan Mode seçin.
- Zaman ölçümünü ilk standart Prompt gönderilirken başlatın.
- Planı inceleyip uygun ise Manual uygulamayı onaylayın. Uygulama otomatik başlamazsa aynı standart Execution Prompt'u kullanın.
- Görünür izinleri değerlendirin. İki çıktının tamamlanması ve uygulama yanıtının bitmesi ile zaman ölçümünü durdurun.
- Model, Effort, gözlemler, süre ve varsa Usage değerini kaydedin. Aktif iş kalmadığında oturumu kapatın.

### Stage C — Run B

- Yeni Local Session ve run-b klasöründe aynı adımları, aynı iş talimatları ve ölçüm yöntemiyle tekrarlayın.
- Run A çıktısını, planını veya değerlendirme geri bildirimini Run B'ye vermeyin.
- Her çalıştırma bağımsızdır. Diyagramdaki dallar eşzamanlı çalışma gereksinimi değildir; aynı hesapta ardışık çalıştırma tercih edilir.

### Stage D — Independent comparison

- İki çıktıyı File Explorer ve uygun okuyucu ile inceleyin.
- Aynı Ground Truth, rubric ve Acceptance Criteria kullanarak iki çalıştırmayı değerlendirin.
- Hata varsa ilk ölçümü değiştirmeden kaydedin. Gerekirse sonradan yapılacak düzeltmeyi ayrı çalışma olarak ele alın; ilk denemeyi düzeltilmiş sonuçla değiştirmeyin.
- Görünür Usage bilgisi yoksa Not Available, tamamlanmamış çalışma varsa Not Completed kaydedin.

20 dakikalık LAB'da güvenlik ve insan onayı atlanmaz. Süre nedeniyle ikinci çalışma tamamlanamazsa tamamlanmış gibi raporlanmaz.

---

## 21. Evaluation Framework

| Metric | Measurement |
| --- | --- |
| Response Quality | Önceden tanımlı insan değerlendirme rubriği |
| Output Accuracy | Ground Truth kararları ile karşılaştırma |
| Execution Time | Aynı başlangıç ve bitiş noktasından manuel kronometre |
| Usage Consumption | Gerçek erişilebilir ölçüm, birim ve kapsam ile |
| Instruction Following | Aynı Acceptance Criteria ve kapsam kontrolü |

### Output Accuracy

GitBook uyumlu hesaplama:

```text
Accuracy (%) = Correct decisions / Total source requests × 100
```

Her kaynak request_id bir kez değerlendirilir. Eksik veya çelişkili/tekrarlanan karar doğru kabul edilmez; fazla kayıtlar ayrıca şema ve Instruction Following hatasıdır. Tam eşleşen karar sayısı esas alınır; gerekçe doğruluğu ve format ayrı değerlendirilir. Geçerli ve okunabilir çıktı yoksa Accuracy ölçülemedi olarak işaretlenir.

Örneğin varsayımsal 10 talepten 8 doğru karar %80 Accuracy anlamına gelir. Bu bir model performans sonucu değildir.

### Response Quality — rubric

| Score | Meaning |
| --- | --- |
| 1 — Insufficient | Özet iş amacı için yetersiz veya ciddi içerik sorunu var |
| 2 — Acceptable | Temel içerik var; açıklık veya gerekçe eksikleri bulunuyor |
| 3 — Good | Açık, ilgili ve büyük ölçüde kullanılabilir |
| 4 — Excellent | Açık, tutarlı ve kaynağa dayalı gerekçelerle kullanılabilir |

[LAB Instructions — Bölüm 14](lab-03/README.md) nihai rubric'i tanımlar: Coverage, Consistency, Evidence ve Usability ölçütlerinin her biri 0 veya 1; karşılanan ölçüt sayısı 0–1 ise skor 1, 2 ise 2, 3 ise 3, 4 ise 4. Okunabilir rapor yoksa Not Available. İki model aynı ölçekle değerlendirilir. Kalite puanı güvenlik ihlalini veya yanlış kararı telafi etmez.

### Execution Time vs. Latency

Execution Time; ilk Prompt gönderiminden iş çıktılarının tamamlanmasına ve uygulama yanıtının bitmesine kadar geçen uçtan uca süredir. Plan inceleme ve Human Approval, Tool işlemleri, ağ gecikmesi ve kullanıcı beklemelerini içerebilir. Bu değer saf model inference latency değildir.

### Usage Consumption

Aynı tür gösterge mevcutsa çalıştırma öncesi ve sonrası değeri, birimi, kapsamı ve zamanı kaydedin. Hesap genelindeki Usage yüzdesindeki değişim diğer işlemlerden ve yuvarlamadan etkilenebilir. Model bazında ölçüm bulunamıyorsa Not Available yazın; hesap genelindeki değişim ancak açıkça proxy olarak not edilebilir.

Context doluluk yüzdesini Usage Consumption veya API maliyeti yerine kullanmayın. Görünmeyen token, ücret ve tüketim değerlerini tahmin etmeyin.

---

## 22. Human Evaluation Record

| Field group | Information |
| --- | --- |
| Run identity | Run A / Run B; actual model name and version |
| Configuration | Effort, environment, permission flow |
| Output Accuracy | Correct decisions, total source requests, accuracy |
| Response Quality | Rubric score and brief justification |
| Execution Time | Elapsed seconds, timing notes |
| Usage Consumption | Before / after, metric type, unit, scope, observed value or Not Available |
| Instruction Following | Acceptance status and observed exceptions |
| Completion / deviations | Completed, Not Completed, fallback, corrections or other differences |
| Recommendation | Gerekçeli model seçimi; yalnızca gözlemlenen görev için |

44 sütunlu [model_comparison.csv](lab-03/evaluation/model_comparison.csv) şablonu Step 06'da hazırlanmıştır. Alan sözlüğü eğitmen kılavuzunda bulunur. Örnek performans değerleri doldurulmaz. Tek bir kazanan zorunlu değildir; kalite eşiğini iki model de karşılıyorsa erişim, süre ve ölçülebilir tüketim değerlendirilir. Veri yetersizse kararın sınırlı olduğu belirtilir.

---

## 23. Security Considerations & Troubleshooting

Module 03 güvenlik politikaları her iki model için aynıdır. İki çalıştırmada da Plan ve Manual kullanılır; Bypass permissions kullanılmaz. Kaynaklar korunur, sadece ilgili output klasörüne yazılır. Gerçek satın alma işlemi, paket kurulumu, Web, MCP, harici API, ayar değişikliği veya yetki yükseltme yapılmaz.

| Symptom | Suggested action |
| --- | --- |
| Model görünmüyor | Hesap, model erişimi ve kurum politikasını kontrol et; uygun alternatif seç |
| İkinci model yok | Tek çalışmayı kaydet; karşılaştırma Not Completed |
| Effort seçenekleri farklı | Gerçek ayarları kaydet; saf model karşılaştırması iddiasında bulunma |
| Usage Limit reached | Aktif işi güvenli durdur; onaysız ücretli kullanım açma |
| Model fallback / switch | Değişikliği kaydet; karışık yapılandırma sonucu olarak değerlendir |
| Usage metrikleri yok | Not Available; Context yüzdesini ikame etme |
| Çıktı eksik veya hatalı | İlk sonucu kaydet; düzeltme ayrı ve onaylı |
| Kapsam dışı işlem | Reddet ve durdur; doğru çıktı güvenlik ihlalini telafi etmez |

Kapsamlı güvenlik veya benchmark testi yapılmaz. Bu eğitim, iş profesyonellerinin uygun model seçimini değerlendirmesine yöneliktir.

---

## 24. Learning Outcomes & Completion Checklist

| ID | Learning outcome |
| --- | --- |
| LO-01 | Claude Model Families arasındaki temel farkları açıklayabilme |
| LO-02 | İş problemine uygun model seçebilme |
| LO-03 | Token ve Context Window kavramlarını anlayabilme |
| LO-04 | Quality, Cost ve Latency arasındaki Trade-off ilişkisini değerlendirebilme |
| LO-05 | Usage Limits ve model tüketimini takip edebilme |

- [ ] Model ailesi, gerçek sürüm ve erişilebilirlik arasındaki farkı açıklayabiliyorum.
- [ ] API fiyatı, hesap kullanım limiti ve Context Usage farkını biliyorum.
- [ ] İki bağımsız oturumda aynı iş problemini karşılaştırabiliyorum.
- [ ] Doğru kararları Ground Truth ile kontrol edebiliyorum.
- [ ] Uçtan uca süre ile model inference latency farkını açıklayabiliyorum.
- [ ] Ölçülemeyen tüketim değerlerini uydurmadan kaydedebiliyorum.
- [ ] Gözlemlenen sonuçlarla sınırlı bir model seçimi gerekçelendirebiliyorum.

---

## 25. Key Takeaways

Model Selection; görev gereksinimleri, kalite, süre, maliyet, erişim ve güvenlik koşullarının birlikte değerlendirilmesidir. Daha güçlü model veya daha yüksek Effort tek başına daha iyi iş sonucu garantisi değildir.

Ground Truth ve aynı iş kuralları, anlamlı karşılaştırma için gereklidir. Kullanım verisi ölçülemediğinde belirsizlik açıkça kaydedilir. Tek bir küçük sentetik LAB, model ailelerinin genel performans sıralaması olarak yorumlanmaz.

---

## 26. Module Readiness

**Material Development: Completed — Step 09**  
**Training Readiness: Not Validated — Live Model Comparison Not Run**

| Component | Status |
| --- | --- |
| Module Design & Scope | Approved |
| Module README | Prepared and committed — Step 02 |
| LAB 03 Dataset | Prepared and committed — Step 03 |
| LAB 03 Documentation | Prepared and committed — Step 04 |
| LAB 03 Prompts | Prepared and committed — Step 05 |
| Expected Outputs & Evaluation Template and output/.gitkeep | Prepared and committed — Step 06 |
| PowerPoint Presentation | Prepared separately — Step 07; 32 slides; render and automated overflow check passed; native PowerPoint validation Not Run |
| Instructor Application Guide | Prepared — Step 08; committed in Step 09 |
| GitHub Integration & Final Review | Completed — Step 09; static review only |
| Live model comparison / usage measurement | Not Run |
| Training Readiness | Not Validated |

Bu kayıt materyal geliştirme ve statik entegrasyon durumudur. Gerçek eğitim hesabında model erişimi, Desktop Permission davranışı, AC-01–AC-14, bağımsız kaynak bütünlüğü, gerçek Execution Time ve Usage ölçümleri, Excel CSV dışa aktarma ve GitBook render doğrulanmamıştır. Step 07 sunumunun render ve taşma kontrolleri tamamlanmıştır; native PowerPoint testi Not Run kalır. Tek çalıştırma genel benchmark değildir; 20 dakikalık LAB içinde iki run ve tüm insan kontrollerinin tamamlanması garanti değildir. Önceki modüllerin doğrulama kayıtları korunur.

---

## 27. Related Resources

### Repository documentation

- [Repository Home](../../README.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Architecture Decisions](../../docs/decisions.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards — Model Selection Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Module 03 — Permission Modes, Security & Data Protection](../module-03/README.md)

### LAB Materials

- [LAB 03 — Model Comparison](lab-03/README.md)
- [Purchase Requests — Source Dataset](lab-03/input/purchase_requests.csv)
- [Procurement Policy](lab-03/input/procurement_policy.md)
- [Standard Model Comparison Prompts](lab-03/prompts.md)
- [Instructor Application Guide — contains reference answers](instructor/Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md)
- [Expected Purchase Evaluation — instructor reference](lab-03/expected/purchase_evaluation.csv)
- [Expected Evaluation Summary — instructor reference](lab-03/expected/evaluation_summary.md)
- [Human Model Comparison Template](lab-03/evaluation/model_comparison.csv)

Yalnızca iki sentetik kaynak dosyası her temiz Execution Workspace'e kopyalanır. Prompt metinleri ayrı dokümandan alınır. Ground Truth ve değerlendirme şablonu insan kullanımına özeldir. PowerPoint ayrı dağıtılır.

### Official documentation

- [Models overview](https://platform.claude.com/docs/en/models/overview)
- [Model configuration](https://code.claude.com/docs/en/model-config)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Models, usage, and limits in Claude Code](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code)
- [How do usage and length limits work?](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- [Use Claude Code with your Pro, Max, or Ultra plan](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)
- [Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)

Model sürümleri, API fiyatları ve kullanım bilgileri 8 Aralık 2026 tarihli resmî kaynaklarla karşılaştırılmıştır. Eğitim öncesinde model erişimi, kullanım koşulları, göstergeler ve arayüz tekrar kontrol edilmelidir.

---

## 28. Next Module

**Module 05 — Prompt Engineering for Agentic Workflows**

Bir sonraki modülde Role, Objective, Business Requirements, Business Rules, Constraints, Deliverables, Acceptance Criteria ve Plan-First Approach içeren yapılandırılmış Agentic Prompt hazırlama teknikleri ele alınacaktır.
