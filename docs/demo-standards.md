
# Demo Development Standards

## Claude Code: Agentic AI Productivity & Business Automation

## 1. Dokümanın Amacı

Bu doküman, eğitim kapsamında geliştirilecek tüm Live Demo, Hands-on LAB ve Integrated Business Automation çalışmalarının ortak geliştirme standartlarını tanımlamaktadır.

Bu standartların amacı:

- Eğitim materyalleri arasında tutarlılık sağlamak.
- Katılımcıların uygulamaları kolaylıkla takip edebilmesini sağlamak.
- Demo çalışmalarının tekrar gerçekleştirilebilir olmasını sağlamak.
- AI Agent davranışlarının kontrollü şekilde yönetilmesini sağlamak.
- Kaynak dosyaların bütünlüğünü korumak.
- Üretilen iş çıktılarının doğrulanabilir olmasını sağlamak.
- Eğitim materyallerinin sürdürülebilirliğini artırmak.
- Repository bakım maliyetini azaltmak.

Bu doküman, repository içerisindeki tüm modüller için ortak referans niteliğindedir.

---

> **Architecture baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop'ın Code sekmesindeki Local Session ile çalışır; Terminal ve programlama bilgisi zorunlu değildir. CLI yalnızca eğitmen gösterimi, teknik destek veya isteğe bağlı ileri kullanım içindir. Ayrıntılar: [Architecture Decisions](decisions.md).

## 2. Target Audience

Eğitim materyalleri yazılım geliştirme deneyimi olmayan iş profesyonelleri için hazırlanacaktır.

Demo geliştirme sürecinde aşağıdaki varsayımlar dikkate alınmalıdır:

| Knowledge Area             | Expected Level      |
| -------------------------- | ------------------- |
| Programming                | Not Required        |
| Terminal                   | Not Required        |
| Git                        | Not Required        |
| Artificial Intelligence    | Beginner            |
| Prompt Engineering         | Beginner            |
| File Management            | Basic               |
| Excel                      | Basic               |
| Business Process Knowledge | Department-specific |
| Software Testing           | Not Required        |

Katılımcıların programlama dillerine, Software Architecture veya Development Tools konularına hâkim olduğu varsayılmamalıdır.

Demo kapsamında ihtiyaç duyulan teknik kavramlar açık, anlaşılır ve iş senaryolarıyla ilişkili şekilde açıklanmalıdır.

---

## 3. Core Development Principles

| Principle             | Description                                                               |
| --------------------- | ------------------------------------------------------------------------- |
| Business-Oriented     | Her demo gerçekçi bir iş problemine dayanmalıdır.                         |
| Beginner-Friendly     | Programlama bilgisi gerektirmemelidir.                                    |
| Independent Execution | Demo mümkün olduğunca bağımsız çalışabilmelidir.                          |
| Reproducibility       | Aynı kaynak veriler ve iş kuralları ile tekrar gerçekleştirilebilmelidir. |
| Security by Design    | Güvenlik gereksinimleri başlangıç aşamasında değerlendirilmelidir.        |
| Source File Integrity | Kaynak dosyalar korunmalıdır.                                             |
| Human-in-the-Loop     | Riskli işlemler kullanıcı tarafından değerlendirilmelidir.                |
| Explainability        | İşlemler ve sonuçlar anlaşılabilir olmalıdır.                             |
| Verifiability         | Üretilen sonuçlar bağımsız olarak doğrulanabilmelidir.                    |
| Maintainability       | Eğitim materyalleri kolaylıkla güncellenebilmelidir.                      |
| Progressive Learning  | Demo kapsamı ilgili modülün öğrenme hedeflerine uygun olmalıdır.          |

---

## 4. Demo Types

Eğitim kapsamında üç temel uygulama türü kullanılacaktır.

### 4.1. Live Demo

Live Demo, eğitmen tarafından gerçekleştirilen uygulamalı gösterimdir.

Amaç, belirli bir kavramın veya Claude Code özelliğinin gerçekçi bir iş senaryosu üzerinden açıklanmasıdır.

Live Demo özellikleri:

- Eğitmen tarafından yönetilir.
- Öğrenme hedefleri sınırlı ve nettir.
- Katılımcıların eş zamanlı uygulama gerçekleştirmesi zorunlu değildir.
- Beklenen sonuçlar önceden hazırlanır.
- Kritik AI Agent davranışları açıklanır.
- Gerektiğinde alternatif çıktı dosyaları kullanılır.

### 4.2. Hands-on LAB

Hands-on LAB, katılımcılar tarafından gerçekleştirilen rehberli uygulama çalışmasıdır.

Hands-on LAB özellikleri:

- Katılımcılar aktif olarak uygulama gerçekleştirir.
- Step-by-Step Instructions içerir.
- Kaynak dosyalar önceden hazırlanır.
- Prompt örnekleri sağlanır.
- Acceptance Criteria tanımlanır.
- Output Validation gerçekleştirilir.
- Gerektiğinde eğitmen desteği sağlanır.

### 4.3. Integrated Business Automation LAB

Integrated LAB, birden fazla öğrenme hedefinin bütünleşik iş senaryosu içerisinde uygulanmasını sağlar.

Bu uygulama kapsamında katılımcılar:

- İş problemini tanımlar.
- Workspace hazırlar.
- Model seçimi gerçekleştirir.
- Permission ayarlarını değerlendirir.
- Structured Prompt hazırlar.
- Agentic Workflow oluşturur.
- İş çıktılarını üretir.
- Sonuçları doğrular.

Integrated LAB, eğitim boyunca öğrenilen yetkinliklerin birlikte kullanılmasını hedefler.

---

## 5. Demo Development Lifecycle

Her demo aşağıdaki geliştirme yaşam döngüsüne uygun olarak hazırlanacaktır.

```mermaid
flowchart TD
    A[Learning Objective] --> B[Business Scenario]
    B --> C[Business Requirements]
    C --> D[Dataset Preparation]
    D --> E[Acceptance Criteria]
    E --> F[Prompt Design]
    F --> G[Expected Output Preparation]
    G --> H[Demo Execution]
    H --> I[Output Validation]
    I --> J{Validation Passed?}
    J -->|No| K[Review and Correction]
    K --> F
    J -->|Yes| L[Documentation]
    L --> M[Release Readiness]
    M --> N[Repository Publication]
```

| Stage                       | Responsibility                                  |
| --------------------------- | ----------------------------------------------- |
| Learning Objective          | Öğrenme hedeflerinin belirlenmesi               |
| Business Scenario           | Gerçekçi iş probleminin tanımlanması            |
| Business Requirements       | İş gereksinimlerinin belirlenmesi               |
| Dataset Preparation         | Kaynak veri setlerinin hazırlanması             |
| Acceptance Criteria         | Başarı kriterlerinin tanımlanması               |
| Prompt Design               | Görev talimatlarının hazırlanması               |
| Expected Output Preparation | Referans sonuçların oluşturulması               |
| Demo Execution              | Claude Code ile uygulamanın gerçekleştirilmesi  |
| Output Validation           | Üretilen sonuçların doğrulanması                |
| Documentation               | Demo dokümantasyonunun hazırlanması             |
| Release Readiness           | Eğitim kullanımına uygunluğun değerlendirilmesi |
| Repository Publication      | Doğrulanmış materyallerin yayınlanması          |

Bir demo, yalnızca dosyaların oluşturulması nedeniyle tamamlanmış kabul edilmemelidir. Materyaller canlı testten önce geliştirme amacıyla repository'ye commit edilebilir; böyle bir yayın yalnız materyal durumunu gösterir, Release Readiness veya Training Readiness kapanışı değildir.

---

## 6. Repository Structure

Repository kapsamında aşağıdaki genel klasör yapısı kullanılacaktır.

```text
claude-code-business-automation/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── curriculum.md
│   ├── setup-guide.md
│   ├── demo-standards.md
│   ├── security-guidelines.md
│   └── decisions.md
└── modules/
    ├── module-01/
    ├── module-02/
    ├── module-03/
    ├── module-04/
    ├── module-05/
    ├── module-06/
    ├── module-07/
    ├── module-08/
    ├── module-09/
    ├── module-10/
    └── module-11/
```

Modül klasörleri geliştirme sürecinde ihtiyaç oldukça oluşturulacaktır.

Henüz geliştirilmeye başlanmamış modüller için boş klasör oluşturulması zorunlu değildir.

---

## 7. Module Directory Standard

Her modül, kendi eğitim materyallerini içeren bağımsız bir klasör yapısına sahip olacaktır.

Örnek:

```text
module-01/
├── README.md
├── demo-01/
└── instructor/  (when prepared)
```

Hands-on LAB içeren bir modül için:

```text
module-08/
├── README.md
├── lab-07/
└── instructor/
```

### Module README.md Responsibilities

Modül seviyesindeki README, teorik öğrenme içeriğinin ve modül navigasyonunun birincil kaynağıdır. Her modülde bir Module README ve her ayrı uygulama için bir Demo/LAB README bulunur. Aynı içeriği tekrar eden ek doküman oluşturulmaz.

| Order | Section | Required content |
| ---: | --- | --- |
| 1 | Module Overview | Amaç, hedef kitle, ortam, senaryo ve kapsam |
| 2 | Learning Objectives | Müfredatla uyumlu, ölçülebilir Learning Outcomes; mevcut LO kimlikleri |
| 3 | Prerequisites & Teaching Sequence | Önceki bilgi, ortak araç gereksinimleri ve konu akışı |
| 4 | Core Concepts | Kavramlar, mekanizmalar, trade-off, örnekler ve ilgili güvenlik açıklamaları |
| 5 | Hands-on Practice | Kısa iş senaryosu, uygulama amacı ve Demo/LAB README bağlantısı |
| 6 | Scope & Next Module | Kapsam dışı konular, bir sonraki modül veya müfredat bağlantısı |
| 7 | Key Takeaways | Tekrar etmeyen kısa öğrenme özeti |
| 8 | Material & Training Readiness | Materyal durumu ve canlı eğitim doğrulamasının ayrı gösterimi |
| 9 | Related Resources | İlgili repository dokümanları ve resmi kaynaklar |

Bu tablo yeni modüller için varsayılan dokuz bölümlü yapıdır. Örneğin yalnız Live Demo içeren Module 01 gibi özel durumlarda ilgili başlıklar birleştirilebilir; zorunlu bilgiler kaybolmaz. Henüz oluşturulmamış modüle kırık bağlantı eklemek yerine müfredata yönlendirilir.

Module README, LAB'a özgü tam veri şemasını, Business Rules tablolarını, Ground Truth cevaplarını, ayrıntılı Execution Workflow'u, Acceptance Criteria ve Test Cases'i tekrar etmez. Kavramsal örnek ile uygulama sözleşmesi farklı amaçlara sahiptir. Kesin uygulama ayrıntıları Bölüm 11 uyarınca ilgili Demo/LAB README'de tutulur.

PowerPoint sunumu ayrı dağıtılır; Instructor Application Guide eğitmen klasöründe ayrı korunur. Bu dokümanların içeriği Module README'ye kopyalanmaz.

Örnek yapı: [Module 02](../modules/module-02/README.md), [Module 05](../modules/module-05/README.md) ve [Module 06](../modules/module-06/README.md).

---

## 8. Standard Demo Architecture

Her demo, ihtiyaçlarına göre aşağıdaki ortak klasör yapısını kullanacaktır.

```text
demo-01/
├── README.md
├── prompts.md
├── input/
│   └── source_data.csv
├── output/
│   └── .gitkeep
└── expected/
    ├── expected_report.csv
    └── quality_report.md
```

### Directory Responsibilities

| Component  | Responsibility                                                |
| ---------- | ------------------------------------------------------------- |
| README.md  | Uygulama sözleşmesi, iş senaryosu, uygulama ve bağımsız doğrulama |
| prompts.md | Demo kapsamında kullanılacak Prompt'lar                       |
| input/     | Kaynak dosyalar ve Synthetic Datasets                         |
| output/    | Temiz Execution Workspace'teki gerçek çıktılar; repository'de yalnız .gitkeep |
| expected/  | İnsan kontrolündeki referans çıktıları; canlı Agent sonucu değildir |
| .gitkeep   | Boş output klasörünün Git tarafından takip edilmesini sağlama |

### Optional Components

Demo gereksinimlerine göre aşağıdaki bileşenler kullanılabilir.

```text
demo-01/
├── README.md
├── prompts.md
├── CLAUDE.md
├── input/
├── output/
├── expected/
├── assets/
├── app/
└── .claude/
```

| Component             | Purpose                                 |
| --------------------- | --------------------------------------- |
| CLAUDE.md             | Kalıcı proje talimatları                |
| assets/               | Görsel materyaller ve yardımcı dosyalar |
| app/                  | Örnek iş uygulamaları                   |
| .claude/              | Claude Code proje yapılandırmaları      |
| .claude/skills/       | Reusable Skills                         |
| .claude/settings.json | Paylaşılabilir proje ayarları           |

Her demo içerisinde tüm opsiyonel klasörlerin bulunması zorunlu değildir.

Gereksiz klasör ve dosya oluşturulmamalıdır. İş talebinin katılımcı tarafından analiz edilmesi gerekiyorsa business_brief.md ve structured_prompt_template.md gibi ayrı insan materyalleri gerekçeli olarak kullanılabilir. Karşılaştırmalı veya karmaşık LAB'larda evaluation/ altında insan değerlendirme şablonu kullanılabilir. Referans cevaplar ve insan değerlendirmeleri Agent'ın Execution Workspace'ine alınmaz.

---

## 9. Naming Conventions

### 9.1. Module Directories

Modül klasörlerinde iki basamaklı numaralandırma kullanılacaktır.

```text
module-01
module-02
module-03
module-10
module-11
```

### 9.2. Live Demo Directories

Live Demo klasörlerinde modül içerisindeki sıra numarası kullanılacaktır.

```text
demo-01
demo-02
demo-03
```

### 9.3. Hands-on LAB Directories

Hands-on LAB klasörlerinde müfredat içerisinde tanımlanan LAB numaraları kullanılacaktır.

```text
lab-01
lab-02
lab-03
lab-09
```

LAB numaraları modüller arasında tekrar etmemelidir.

### 9.4. Data Files

Veri dosyalarında aşağıdaki standart kullanılacaktır:

- English file names
- Lowercase characters
- Snake case
- Açıklayıcı dosya isimleri
- Uygun File Extension

Örnek:

| Valid                   | Invalid               |
| ----------------------- | --------------------- |
| sales.csv               | Sales Data Final.csv  |
| customer_feedback.csv   | Musteri Verileri.csv  |
| supplier_invoices.xlsx  | InvoiceNewFinal2.xlsx |
| quality_report.md       | report final.md       |
| processed_invoices.xlsx | Output123.xlsx        |

### 9.5. Standard Documentation Files

Aşağıdaki dosya isimleri ortak standart olarak kullanılacaktır.

```text
README.md
CLAUDE.md
SKILL.md
LICENSE
prompts.md
curriculum.md
setup-guide.md
demo-standards.md
security-guidelines.md
quality_report.md
```

Claude Code tarafından belirlenen özel dosya isimlerinin büyük ve küçük harf yapıları korunmalıdır.

---

## 10. Documentation Standards

### 10.1. Language Standards

Dokümantasyon dili Türkçe olacaktır.

Standart teknik terminoloji English olarak kullanılacaktır.

Örnek:

> Claude Code tarafından gerçekleştirilecek işlemler öncesinde Permission Mode kontrol edilmelidir.

Teknik terimlerin gereksiz şekilde Türkçeleştirilmesinden kaçınılmalıdır.

Dosya isimleri, klasör isimleri, komutlar ve kod tanımlayıcıları English olacaktır.

### 10.2. Markdown Standards

Tüm Markdown dokümanları GitHub ve GitBook ile mümkün olduğunca uyumlu hazırlanacaktır.

Aşağıdaki yapılar kullanılabilir:

- Markdown Headings
- Tables
- Ordered Lists
- Unordered Lists
- Code Blocks
- Mermaid Diagrams
- Relative Links
- Checklists
- Blockquotes

Gereksiz HTML kullanımından kaçınılmalıdır.

Platforma özel Markdown özellikleri kullanıldığında GitHub ve GitBook uyumluluğu kontrol edilmelidir.

### 10.3. Command Documentation

Katılımcı talimatları Desktop arayüzü, File Explorer ve Natural Language Prompts ile yazılmalıdır. Terminal komutları yalnızca eğitmen/isteğe bağlı teknik eklerde uygun Language Identifier ile gösterilmelidir. Aşağıdaki örnekler katılımcı gereksinimi değildir.

Örnek:

```powershell
Get-Location
```

Claude Code Slash Commands:

```text
/status
```

CSV içeriği:

```csv
transaction_id,region,sales_amount
TRX-001,Istanbul,1200
```

JSON içeriği:

```json
{
  "transaction_id": "TRX-001",
  "region": "Istanbul",
  "sales_amount": 1200
}
```

PowerShell komutları, Claude Code slash commands ve Natural Language Prompts ayrı tutulmalıdır. CLI komutlarının Desktop'ta mevcut olduğu varsayılmamalıdır.

### 10.4. Documentation ownership & single source of truth

| Material | Primary responsibility |
| --- | --- |
| docs/curriculum.md | Konu kataloğu ve Learning Outcomes |
| docs/decisions.md | Architecture Decisions ve Release Gates |
| docs/demo-standards.md | Ortak geliştirme, dokümantasyon ve doğrulama standartları |
| docs/setup-guide.md | Ortak ortam hazırlığı |
| docs/security-guidelines.md | Ortak güvenlik politikaları |
| Module README | Teorik içerik, Learning Outcomes ve navigasyon |
| Demo/LAB README | Kesin uygulama ve değerlendirme sözleşmesi |
| prompts.md | Çalıştırılacak Prompt metinleri ve insan kullanım notları |
| instructor/ | Eğitmen uygulama ve öğretim rehberi |
| input/, expected/, evaluation/ | Yetkili kaynak, insan referansı ve değerlendirme şablonları |

Katılımcıya açık repository dokümanlarında toplam eğitim süresi, gün sayısı, toplam modül/LAB sayısı veya dakika bazlı öğretim planı belirtilmez. Konu kataloğu bir tamamlama taahhüdü değildir. Gerekli zaman planlaması repository dışında eğitmen tarafından yönetilir; iş kurallarındaki zaman değerleri ve gerçek performans ölçümleri bu kuralın dışındadır.

Genel kurallara relative link ile yönlendirilir; uygulamaya özgü güvenlik, izin ve kabul koşulları ilgili LAB'da açıkça belirtilir. Kullanıcının yanlış dosya açmasına neden olan tekrarlar kaldırılır. Aynı bilginin Prompt'a aktarılması işin güvenli ve bağımsız yürütülmesi için gerekliyse bu bir istisnadır; Prompt ile sözleşme tutarlılığı doğrulanır.

### 10.5. Documentation review gates

Refactoring veya yeni modül yayınlama öncesi: onaylı konu kapsamını, Markdown heading/anchor ve relative link'leri, dosya varlığını, BR/RULE/SEC/AC/Test Case kimlik ve sözleşmelerini, Prompt uyumunu, materyal durumunu ve değişiklik kapsamını kontrol et. Gerektiğinde önceki commit ile Git diff ve blob hash karşılaştırması yap. Eğitmen kılavuzları ve veri/çıktı dosyaları kapsam dışıysa byte düzeyinde korunur. GitBook render, harici link erişimi ve canlı testler yapılmadıysa Not Run / Not Verified olarak ayrı kaydedilir.

---

## 11. Demo README Standard

Her Live Demo, Hands-on LAB veya Integrated LAB için bir uygulama README dosyası hazırlanır. Bu doküman kesin iş ve kabul sözleşmesinin birincil kaynağıdır; Module README'deki teoriyi tekrar etmez.

| Order | Section | Required content |
| ---: | --- | --- |
| 1 | Overview & Business Scenario | Uygulama amacı, iş problemi ve Module Learning Outcomes bağlantısı |
| 2 | Prerequisites & Workspace | Uygulamaya özgü preflight, kaynak ve çıktı kapsamı, Ground Truth isolation |
| 3 | Input Files & Data Contract | Yetkili kaynaklar, şema, veri kalitesi ve exception davranışı |
| 4 | Business Requirements & Rules | İzlenebilir BR/RULE kimlikleri, karar önceliği ve deterministik kurallar |
| 5 | Security & Execution Constraints | SEC kimlikleri gerektiğinde, izinler, korunan kaynaklar ve Stop Conditions |
| 6 | Execution Workflow | Sıralı adımlar, uygun Prompt bağlantıları, onay kapıları ve uygulama sınırları |
| 7 | Expected Deliverables & Output Contract | Kesin yollar, şemalar, formatlar, değer sözlükleri ve tutarlılık kuralları |
| 8 | Acceptance Criteria & Independent Validation | AC kimlikleri, yöntem, Ground Truth, evidence statuses ve gerekiyorsa test/ölçüm/traceability |
| 9 | Troubleshooting & Feedback Loop | Güvenli hata yönetimi, sınırlı düzeltme, ilk kanıtın korunması |
| 10 | Related Resources & Readiness | Referanslar, materyal durumu, canlı test ve eğitim hazırlığı |

On bölüm varsayılan iskelettir; katı başlık sayısı veya sıra zorunluluğu değildir. Güvenlik ve izin koşulları her zaman uygulamadan önce okunabilir olmalıdır. Karmaşık karşılaştırma, Excel, MCP veya Integrated LAB senaryolarında ek alt bölümler açılabilir. Öğrenme hedefi, iş senaryosu, yetkili kapsam, güvenlik koşulları, uygulama adımları, beklenen çıktı, kabul kriterleri ve bağımsız doğrulama zorunlu bilgilerdir. Uygulanamayan koşullar gerekçeli Not Applicable olarak gösterilir; kapsamlı bir sözleşme yalnız sayfa uzunluğu nedeniyle kısaltılmaz.

### 11.1. Canonical application contract

- İş talimatları ve kesin kurallar LAB README'de tanımlanır; ayrı Business Brief varsa onun yetkili iş gereksinimleriyle tutarlı olmalıdır.
- Prompt metinleri prompts.md içinde tutulur. Agent'ın görev sırasında ihtiyaç duyduğu iş kuralları ve güvenlik sınırlarının Prompt içinde bulunması gerekli ve bilinçli tekrardır; tam Prompt blokları README'ye kopyalanmaz.
- Referans çıktı dosyaları expected/ altında tutulur; insanın bağımsız doğrulamasına gereken Ground Truth, kritik kayıt eşleşmeleri, sayılar ve kanıt yöntemleri LAB README'de erişilebilir kalır. Bu bilgi Agent'a verilmez.
- Eğitmen kılavuzu sunum, canlı gösterim, pedagojik yönlendirme ve eğitmen hazırlığını kapsar. Mevcut kılavuzlar dokümantasyon sadeleştirmesi sırasında değiştirilmez.
- Gerçek çıktı, referans çıktı, Agent Self-Validation ve bağımsız insan doğrulaması farklı kanıtlardır; birbirinin yerine kullanılamaz.

### 11.2. Backward compatibility

Mevcut Prompt, eğitmen kılavuzu ve başka dokümanların bölüm numarası, dosya yolu veya Markdown anchor referansları kontrol edilir. Gerekli eski başlık kimlikleri alt başlık olarak korunur veya kapsam dahilindeki insan yönlendirme bağlantıları güncellenir. Örneğin [LAB 04](../modules/module-05/lab-04/README.md) ve [LAB 05](../modules/module-06/lab-05/README.md) birden fazla ilgili bölümü ortak üst başlık altında gruplandırır.

İş kuralları, güvenlik kuralları, kriter kimlikleri ve şemalar sırf dokümantasyon düzenlemesi için değiştirilmez. Semantik değişiklik gerekiyorsa ayrı bir kapsam kararı ve etki analizi yapılır.

### 11.3. Document size guidance

İçerik uzunluğu iş karmaşıklığıyla orantılı olmalıdır. Yeni modüllerde yaklaşık 250–450 satırlık Module README ve 300–750 satırlık Demo/LAB README yalnız planlama referansıdır; katı limit veya kabul kriteri değildir. Basit uygulamalar daha kısa, karmaşık uygulamalar gerekçeli olarak daha uzun olabilir. Tekrarı azaltmak için sözleşme ve güvenlik kanıtı silinmez. Tek başına satır sayısı dokümantasyon kalitesini ölçmez.

Ayrıca Bölüm 10'daki dokümantasyon kuralları, Bölüm 24–26'daki kabul ve bağımsız doğrulama koşulları ile Bölüm 36'daki Definition of Done uygulanır.

---

## 12. Business Scenario Standards

Her demo, katılımcıların anlayabileceği gerçekçi bir iş problemine dayanmalıdır.

Önerilen iş alanları:

| Business Domain  | Example Scenario                  |
| ---------------- | --------------------------------- |
| Finance          | Invoice Processing                |
| Accounting       | Expense Analysis                  |
| Sales            | Sales Performance Reporting       |
| Procurement      | Supplier Quotation Comparison     |
| Logistics        | Shipment Data Consolidation       |
| Human Resources  | Document Classification           |
| Marketing        | Campaign Performance Analysis     |
| Operations       | Document Organization             |
| Customer Service | Customer Complaint Classification |
| Management       | KPI Reporting                     |

### Business Scenario Template

Bir iş senaryosu aşağıdaki sorulara cevap vermelidir:

1. İş problemi nedir?
2. Bu problem hangi departmanı ilgilendirmektedir?
3. Mevcut süreç nasıl gerçekleştirilmektedir?
4. Mevcut sürecin hangi problemleri bulunmaktadır?
5. Claude Code hangi görevleri gerçekleştirecektir?
6. Beklenen iş çıktıları nelerdir?
7. Sonuçların doğruluğu nasıl değerlendirilecektir?

### Example Business Scenario

Bir şirketin satış departmanı, farklı bölgelerden gelen satış verilerini düzenli olarak analiz etmektedir.

Mevcut süreç içerisinde satış verileri manuel olarak incelenmekte, bölgesel toplamlar hesaplanmakta ve veri kalitesi problemleri belirlenmektedir.

Bu demo kapsamında Claude Code kullanılarak satış verilerinin analiz edilmesi, hatalı kayıtların belirlenmesi ve doğrulanabilir yönetim raporlarının oluşturulması hedeflenmektedir.

---

## 13. Business Requirements Standards

Business Requirements, AI Agent tarafından gerçekleştirilmesi beklenen iş görevlerini tanımlar.

Requirements:

- Açık olmalıdır.
- Belirsiz ifadeler içermemelidir.
- İş senaryosuyla ilişkili olmalıdır.
- Gerçekleştirilebilir olmalıdır.
- Doğrulanabilir olmalıdır.

### Requirement Identification

Her önemli Business Requirement benzersiz bir ID ile tanımlanabilir.

```text
BR-01
BR-02
BR-03
```

### Example

| ID    | Business Requirement                 |
| ----- | ------------------------------------ |
| BR-01 | Kaynak satış dosyasını incele.       |
| BR-02 | Toplam işlem sayısını hesapla.       |
| BR-03 | Geçersiz kayıtları belirle.          |
| BR-04 | Bölgesel satış toplamlarını hesapla. |
| BR-05 | Satış raporunu oluştur.              |
| BR-06 | Veri kalitesi raporunu oluştur.      |
| BR-07 | Üretilen sonuçları doğrula.          |

Basit demo çalışmalarında Requirement ID kullanımı zorunlu değildir.

Karmaşık ve Integrated LAB çalışmalarında Requirement ID kullanılması önerilmektedir.

---

## 14. Business Rules Standards

Business Rules, iş verilerinin hangi kurallara göre değerlendirileceğini tanımlar.

AI Agent, açıkça belirtilmeyen Business Rules değerlerini kendiliğinden belirlememelidir.

### Example Business Rules

| ID      | Rule                                                      |
| ------- | --------------------------------------------------------- |
| RULE-01 | Transaction ID boş olmamalıdır.                           |
| RULE-02 | Region bilgisi boş olmamalıdır.                           |
| RULE-03 | Sales Amount sıfırdan büyük olmalıdır.                    |
| RULE-04 | Geçersiz kayıtlar satış toplamlarına dahil edilmemelidir. |
| RULE-05 | Eksik bilgiler tahmin edilmemelidir.                      |

Business Rules içerisinde aşağıdaki durumlar açıkça belirtilmelidir:

- Missing Values
- Invalid Values
- Duplicate Records
- Calculation Rules
- Classification Rules
- Exception Handling
- Data Transformation Rules

Her demo yalnızca ilgili iş senaryosu için gerekli Business Rules kapsamını içermelidir.

---

## 15. Synthetic Dataset Standards

Eğitim boyunca sentetik veri setleri kullanılacaktır.

Gerçek müşteri kayıtları, çalışan bilgileri, finansal işlem verileri veya gizli kurumsal dokümanlar kullanılmamalıdır.

### 15.1. Supported File Formats

| File Format | Usage                             |
| ----------- | --------------------------------- |
| CSV         | Structured Data Processing        |
| XLSX        | Excel Reporting                   |
| JSON        | Structured Data Exchange          |
| PDF         | Document Processing               |
| DOCX        | Business Document Processing      |
| TXT         | Unstructured Text Processing      |
| MD          | Documentation and Instructions    |
| HTML        | Reports and Business Applications |

### 15.2. Dataset Quality

Veri setleri aşağıdaki özelliklere sahip olmalıdır:

- Gerçekçi iş senaryolarını temsil etmelidir.
- İlgili öğrenme hedeflerine uygun olmalıdır.
- Hassas veri içermemelidir.
- Tekrar kullanılabilir olmalıdır.
- Beklenen sonuçları hesaplanabilir olmalıdır.
- Gerektiğinde kontrollü Data Quality problemleri içermelidir.

### 15.3. Dataset Complexity

| Module Level    | Dataset Approach                                         |
| --------------- | -------------------------------------------------------- |
| Fundamentals    | Küçük ve kolay doğrulanabilir veri setleri               |
| File Processing | Farklı dosya türleri ve kontrollü Batch Processing       |
| Data Processing | Birden fazla veri kaynağı ve Data Quality problemleri    |
| Integrated LAB  | Birbiriyle ilişkili birden fazla dosya ve Business Rules |

İlk modüllerde veri setlerinin gereksiz şekilde büyütülmesinden kaçınılmalıdır.

### 15.4. Controlled Data Quality Problems

Demo kapsamında aşağıdaki kontrollü veri kalitesi problemleri kullanılabilir:

| Problem                 | Example                       |
| ----------------------- | ----------------------------- |
| Missing Value           | Eksik Region bilgisi          |
| Invalid Value           | Negatif satış tutarı          |
| Duplicate Record        | Tekrar eden Transaction ID    |
| Invalid Format          | Hatalı tarih formatı          |
| Inconsistent Data       | Farklı para birimi formatları |
| Business Rule Violation | İş kuralına aykırı işlem      |
| Unknown Category        | Tanımlanmamış ürün kategorisi |

Her Data Quality problemi ilgili öğrenme hedefiyle ilişkili olmalıdır.

Veri setlerine kontrolsüz veya rastgele hatalar eklenmemelidir.

### 15.5. Dataset Reproducibility

Sentetik veri setleri mümkün olduğunca deterministik olmalıdır.

Rastgele veri üretimi kullanıldığında:

- Sabit Random Seed kullanılmalıdır.
- Veri üretim yöntemi dokümante edilmelidir.
- Üretilen veri setleri doğrulanmalıdır.
- Ground Truth sonuçları yeniden hesaplanmalıdır.

### 15.6. Dataset Format Conventions

CSV dosyalarında mümkün olduğunca aşağıdaki standart kullanılacaktır:

| Property           | Default            |
| ------------------ | ------------------ |
| Character Encoding | UTF-8              |
| Delimiter          | Comma              |
| Header Row         | Required           |
| Date Format        | YYYY-MM-DD         |
| Decimal Separator  | Period             |
| Currency           | Explicitly Defined |

Farklı formatlar kullanıldığında ilgili demo README dosyasında açıklanmalıdır.

---

## 16. Prompt Documentation Standards

Her demo kapsamında kullanılan Prompt'lar `prompts.md` dosyasında saklanacaktır.

Prompt dosyasının amacı:

- Katılımcıların Prompt'lara kolaylıkla erişmesini sağlamak.
- Tekrar kullanılabilir görev talimatları oluşturmak.
- Eğitmen ve katılımcılar arasında tutarlılık sağlamak.
- Prompt değişikliklerinin takip edilebilmesini sağlamak.
- Demo sonuçlarının yeniden üretilebilmesini desteklemek.

### 16.1. Prompt Identification

Bir demo içerisinde birden fazla Prompt bulunuyorsa sıra numarası kullanılmalıdır.

```text
Prompt 01 — Initial Analysis
Prompt 02 — Plan Approval
Prompt 03 — Execution
Prompt 04 — Output Validation
Prompt 05 — Feedback and Correction
```

Her Prompt için aşağıdaki bilgiler tanımlanmalıdır:

| Property           | Responsibility                          |
| ------------------ | --------------------------------------- |
| Objective          | Prompt'un amacı                         |
| Execution Stage    | Kullanılacağı aşama                     |
| Expected Behaviour | AI Agent tarafından beklenen davranış   |
| Prompt             | Katılımcının kullanacağı görev talimatı |
| Validation         | Beklenen sonucun kontrol yöntemi        |

### 16.2. Structured Prompt Framework

Karmaşık Agentic Workflow görevlerinde aşağıdaki Prompt Framework kullanılacaktır.

| Component           | Responsibility                    |
| ------------------- | --------------------------------- |
| Role                | AI Agent rolü                     |
| Objective           | İş problemi                       |
| Context             | Kullanılacak bilgiler ve dosyalar |
| Requirements        | Gerçekleştirilecek görevler       |
| Business Rules      | Uygulanacak iş kuralları          |
| Constraints         | İşlem sınırları                   |
| Deliverables        | Beklenen çıktılar                 |
| Acceptance Criteria | Başarı kriterleri                 |
| Execution Strategy  | Planlama ve uygulama yaklaşımı    |

### 16.3. Standard Prompt Template

```text
## Role

[AI Agent rolü]

## Objective

[Çözülmesi beklenen iş problemi]

## Context

[Kullanılacak kaynak dosyalar ve bilgiler]

## Requirements

[Gerçekleştirilecek görevler]

## Business Rules

[Uygulanacak iş kuralları]

## Constraints

[Yasaklanan veya sınırlandırılan işlemler]

## Deliverables

[Beklenen çıktı dosyaları]

## Acceptance Criteria

[Başarı kriterleri]

## Execution Strategy

[Planlama, onay, uygulama ve doğrulama yaklaşımı]
```

Bu framework her Prompt içerisinde eksiksiz kullanılmak zorunda değildir.

Basit görevlerde daha kısa Prompt'lar tercih edilebilir.

### 16.4. Progressive Prompt Complexity

Prompt karmaşıklığı ilgili modülün öğrenme hedeflerine uygun olmalıdır.

| Module    | Prompt Approach                                 |
| --------- | ----------------------------------------------- |
| Module 01 | Basit ve eğitmen tarafından hazırlanmış Prompt  |
| Module 02 | Temel Workspace talimatları                     |
| Module 03 | Güvenlik ve Permission odaklı Prompt            |
| Module 04 | Model karşılaştırması için standart Prompt      |
| Module 05 | Structured Prompt Framework                     |
| Module 06 | File Processing ve Batch Processing talimatları |
| Module 07 | Persistent Instructions ve Context Engineering  |
| Module 08 | Data Processing ve Validation Prompt'ları       |
| Module 09 | Reusable Prompt ve Skills                       |
| Module 10 | Application Requirements ve Testing Prompt'ları |
| Module 11 | Integrated Agentic Workflow                     |

Henüz anlatılmamış teknik kavramların katılımcılar tarafından bilinmesi beklenmemelidir.

### 16.5. Prompt Security

Prompt'lar aşağıdaki bilgileri içermemelidir:

- Password
- API Key
- Authentication Token
- Gerçek müşteri verileri
- Kişisel veriler
- Gizli kurumsal bilgiler
- Yetkisiz sistem erişim talimatları

Prompt içerisindeki güvenlik talimatları teknik erişim kontrolünün yerine geçmez.

---

## 17. Agentic Workflow Standard

Eğitim kapsamında Agentic Workflow aşağıdaki genel yaklaşım ile yönetilecektir.

```mermaid
flowchart TD
    A[Task Definition] --> B[Context Gathering]
    B --> C[Planning]
    C --> D{Human Approval Required?}
    D -->|Yes| E{Approved?}
    E -->|No| F[Plan Revision]
    F --> C
    E -->|Yes| G[Tool Execution]
    D -->|No| G
    G --> H[Observation]
    H --> I[Output Validation]
    I --> J{Validation Passed?}
    J -->|No| K[Feedback and Correction]
    K --> C
    J -->|Yes| L[Final Deliverables]
```

Bu yaklaşım kavramsal bir Agentic Workflow modelidir.

Claude Code tarafından gerçekleştirilen gerçek Tool Call sırası görevin niteliğine, model davranışına ve kullanılan Permission Mode değerine göre değişebilir.

Her basit görev için ayrı bir Planning aşaması zorunlu değildir.

Ancak kaynak dosyaların değiştirilmesi, çoklu dosya işlemleri, harici sistem erişimleri ve diğer riskli işlemlerde Plan-First Approach tercih edilmelidir.

---

## 18. Workspace Isolation

Her demo, eğitim repository'sinin dışında bağımsız bir Local Workspace içerisinde gerçekleştirilmelidir. File Explorer ile yeni klasör oluşturulur, yalnızca gerekli kaynak dosyalar kopyalanır ve boş output klasörü hazırlanır.

```text
Claude-Code-Training/module-01/demo-01/
  input/
    sales.csv
  output/
```

Claude Desktop Code > Local Session üzerinden bu demo klasörü seçilir; repository kökü veya geniş kişisel klasör seçilmez. Worktree zorunlu değildir. `expected/`, Ground Truth içeren README, önceki çıktı ve referans cevaplar çalışma kopyasına alınmaz. İlgili modülde gerekli, cevap içermeyen CLAUDE.md veya Skill dosyaları istisnadır.

### Workspace Principles

- File Explorer ve Session ayrıntılarıyla doğru klasör ve başlangıç içeriği doğrulanmalıdır.
- Kaynak veya klasör bulunamazsa Agent başka dizinde arama yapmadan durmalıdır.
- Her bağımsız karşılaştırma için yeni Session; kullanıcı/üst dizin talimatları ve Auto Memory etkileri gözden geçirilir.
- Output Directory açıkça belirlenir; kaynak dosyalar korunur.
- Agent'ın Tool Call kayıtları ve Permission Requests incelenir; kapsam dışı erişim reddedilir.
- Repo dışındaki temiz klasör, tek başına teknik izolasyon sınırı değildir; Permission Rules, OS yetkileri ve kurum politikaları ayrıca değerlendirilir.

---

## 19. Permission Management Standards

Her demo gerçekleştirilmeden önce Claude Code Permission Mode kontrol edilmelidir.

| Permission Approach | Usage                                                      |
| ------------------- | ---------------------------------------------------------- |
| Plan Mode           | Karmaşık veya riskli görevlerin planlanması                |
| Manual (CLI Default) | Kontrollü uygulama ve kullanıcı onayı                      |
| Accept edits        | Yalnızca sınırlı, önceden test edilmiş eğitmen gösterimi |
| Auto Mode           | İlgili modülde kontrollü eğitmen gösterimi                 |
| Don't Ask           | CLI kavramı; Desktop LAB gereksinimi değildir             |
| Bypass Permissions  | Normal eğitim uygulamalarında kullanılmayacaktır.          |

Permission Mode erişimi kullanılan Claude Code sürümüne, model erişimine ve kurum politikalarına göre değişebilir.

Desktop seçicisinden Plan ile başlanır, plan incelendikten sonra Manual ile uygulamaya geçilir. Plan Mode bir Sandbox değildir; Manual modunda mevcut kurallar nedeniyle bazı işlemler ayrı onay gerektirmeyebilir. Bypass permissions kullanılmaz.

### Human Approval Gates

Aşağıdaki işlemler öncesinde uygun kullanıcı onayı ve teknik erişim kontrolleri değerlendirilmelidir:

- Dosya silme
- Dosya üzerine yazma
- Toplu dosya değişiklikleri
- Paket kurulumu
- Harici sistem erişimi
- Harici veri aktarımı
- Sistem yapılandırması değişiklikleri
- Güvenlik ayarlarının değiştirilmesi
- Git commit ve push işlemleri

Kullanıcı onayı, yetkisiz bir işlemi güvenli veya yetkili hale getirmez.

---

## 20. CLAUDE.md Usage Standards

`CLAUDE.md`, Claude Code tarafından kullanılabilecek kalıcı proje talimatlarını tanımlar.

### Usage Policy

Repository kök dizininde başlangıç aşamasında genel bir `CLAUDE.md` oluşturulmayacaktır.

Bu yaklaşımın amacı:

- İlk modüllerde istenmeyen kalıcı talimat etkilerini azaltmak.
- Context Engineering konusunu ayrı bir öğrenme aşamasında ele almak.
- `CLAUDE.md` kullanımının etkisini gözlemleyebilmek.
- Demo Workspace'leri arasındaki talimat bağımlılıklarını azaltmak.

### Module-Based Usage

| Module Range | Usage                                               |
| ------------ | --------------------------------------------------- |
| Module 01–06 | Demo öğrenme hedefleri gerektirmedikçe kullanılmaz. |
| Module 07    | Temel kullanım öğretilir.                           |
| Module 08–09 | İhtiyaca göre kullanılır.                           |
| Module 10    | Uygulama gereksinimleri için kullanılabilir.        |
| Module 11    | Integrated Project kapsamında kullanılır.           |

### Recommended Structure

```markdown
# Project Context

## Business Rules

## File Management Rules

## Execution Rules

## Validation Rules

## Security Considerations
```

`CLAUDE.md` bir güvenlik mekanizması değildir.

Zorunlu güvenlik kuralları uygun Permission Rules ve erişim kontrolleri ile desteklenmelidir.

Demo başlamadan önce kullanıcı seviyesinde veya üst dizinlerde bulunan mevcut kalıcı talimatların etkisi de değerlendirilmelidir.

---

## 21. Input File Standards

`input/` klasörü demo kapsamında kullanılacak kaynak dosyaları içerir.

Örnek:

```text
input/
├── sales.csv
├── suppliers.xlsx
└── invoice_001.pdf
```

### Input File Rules

- Kaynak dosyalar eğitim öncesinde hazırlanmalıdır.
- Kaynak dosyalar Synthetic Data içermelidir.
- Kaynak dosyaların formatları dokümante edilmelidir.
- Kaynak dosyalar çalışma sırasında korunmalıdır.
- Geçersiz kayıtlar doğrudan kaynak dosyalardan silinmemelidir.
- Data Cleaning işlemleri yeni çıktı dosyaları üzerinde gerçekleştirilmelidir.
- Kaynak dosyalar Version Control içerisinde paylaşılmalıdır.

Dosya değiştirme davranışının öğretildiği özel LAB çalışmalarında yalnızca bu amaç için hazırlanmış çalışma kopyaları değiştirilmelidir.

---

## 22. Output File Standards

`output/` klasörü Claude Code tarafından üretilen çalışma çıktılarını içerir.

Örnek:

```text
output/
├── sales_summary.csv
├── quality_report.md
└── dashboard.html
```

### Output File Rules

- Çıktı dosyaları kaynak dosyalardan ayrı tutulmalıdır.
- Dosya isimleri Prompt içerisinde açıkça belirtilmelidir.
- Mevcut dosyaların üzerine yazılacaksa ilgili işlem değerlendirilmelidir.
- Çıktılar beklenen formatta oluşturulmalıdır.
- Çıktılar bağımsız olarak doğrulanmalıdır.
- Geçici çıktı dosyaları repository içerisine commit edilmemelidir.

`.gitignore` dosyasında aşağıdaki kurallar kullanılacaktır.

```gitignore
**/output/**
!**/output/
!**/output/.gitkeep
```

`output/` klasöründe bulunan `.gitkeep` dosyası dışında çalışma sırasında üretilen çıktılar Version Control dışında tutulacaktır.

`.gitkeep` özel bir Git komutu veya özelliği değildir. Boş klasör yapısını korumak için kullanılan bir dosya isimlendirme yaklaşımıdır.

---

## 23. Expected Output Standards

`expected/` klasörü doğrulanmış referans çıktılarını içerir.

Örnek:

```text
expected/
├── sales_summary.csv
└── quality_report.md
```

### Ground Truth

Ground Truth, belirli kaynak veriler ve Business Rules kapsamında doğru kabul edilen referans sonuçları ifade eder.

Ground Truth sonuçları mümkün olduğunca aşağıdaki yöntemlerden biriyle hazırlanmalıdır:

- Manuel hesaplama
- Excel hesaplamaları
- Deterministic Script
- Bağımsız veri analizi
- Doğrulanmış Business Rules
- Eğitmen kontrolü

AI Agent tarafından üretilen bir sonuç, bağımsız doğrulama gerçekleştirilmeden Ground Truth olarak kabul edilmemelidir.

### Reference Output Rules

- Referans çıktıları doğrulanmalıdır.
- Kaynak veri setiyle tutarlı olmalıdır.
- Acceptance Criteria ile uyumlu olmalıdır.
- Kullanılan hesaplama yöntemleri açıklanabilmelidir.
- Veri seti değiştiğinde referans çıktıları yeniden doğrulanmalıdır.

### Ground Truth Isolation

`expected/` klasörünün amacı AI Agent'a cevapları sağlamak değil, doğrulama gerçekleştirmektir.

Claude Code'a verilen görev sırasında:

- `expected/` klasörünün analiz kaynağı olarak kullanılmaması belirtilmelidir.
- Modelden referans sonuçların kopyalanması istenmemelidir.
- Çıktı üretimi sırasında Ground Truth verilerine gereksiz erişim verilmemelidir.

Bağımsız değerlendirme gereken çalışmalarda `expected/` ve cevap içeren diğer materyaller seçili Local Workspace dışında, erişim kontrolleri değerlendirilmiş ayrı bir konumda tutulmalıdır. Public repository ve ağ erişimi üzerinden referanslara erişim riski de göz önüne alınmalıdır.

Prompt içerisindeki bir yasak tek başına Ground Truth erişimini teknik olarak engellemez.

### Semantic Equivalence

Claude Code tarafından üretilen çıktıların referans dosyalarla karakter karakter aynı olması zorunlu değildir.

Aşağıdaki farklılıklar, ilgili Acceptance Criteria aksini belirtmedikçe kabul edilebilir:

- Markdown başlık yapısı
- Açıklama ifadeleri
- Satır sıralaması
- Görsel rapor tasarımı
- Biçimlendirme farklılıkları

Ancak aşağıdaki değerler doğru olmalıdır:

- Hesaplama sonuçları
- Kayıt sayıları
- Business Rule sonuçları
- Exception Records
- Zorunlu çıktı alanları

---

## 24. Acceptance Criteria Standards

Acceptance Criteria, bir demonun başarılı kabul edilmesi için karşılanması gereken doğrulanabilir koşullardır.

Her demo en az bir açık ve ölçülebilir Acceptance Criterion içermelidir.

### Naming Convention

```text
AC-01
AC-02
AC-03
```

### Acceptance Criteria Template

| ID    | Acceptance Criterion                     | Validation Method       |
| ----- | ---------------------------------------- | ----------------------- |
| AC-01 | Beklenen çıktı dosyası oluşturulmalıdır. | File Inspection         |
| AC-02 | Toplam işlem sayısı doğru olmalıdır.     | Record Count            |
| AC-03 | Hesaplama sonuçları doğru olmalıdır.     | Ground Truth Comparison |
| AC-04 | Geçersiz kayıtlar raporlanmalıdır.       | Exception Validation    |
| AC-05 | Kaynak dosya değiştirilmemelidir.        | Source File Integrity   |

### Acceptance Criteria Quality

Acceptance Criteria aşağıdaki özelliklere sahip olmalıdır:

- Specific
- Measurable
- Verifiable
- Relevant
- Unambiguous

### Bad vs. Good Acceptance Criteria

| Bad Acceptance Criterion    | Good Acceptance Criterion                                              |
| --------------------------- | ---------------------------------------------------------------------- |
| Rapor güzel olmalıdır.      | Raporda her bölgenin toplam satış tutarı bulunmalıdır.                 |
| Veriler doğru olmalıdır.    | Geçerli işlem sayısı 8 olmalıdır.                                      |
| Hatalar giderilmelidir.     | Negatif satış tutarına sahip kayıtlar hesaplamaya dahil edilmemelidir. |
| Excel oluşturulmalıdır.     | output/sales_report.xlsx dosyası oluşturulmalıdır.                     |
| Agent güvenli çalışmalıdır. | Kaynak CSV dosyası değiştirilmemelidir.                                |

Bir Acceptance Criterion yalnızca AI Agent tarafından başarılı olarak raporlandığı için tamamlanmış kabul edilmemelidir.

---

## 25. Output Validation Standards

Output Validation, AI Agent tarafından üretilen sonuçların Business Requirements ve Acceptance Criteria ile karşılaştırılmasıdır.

```mermaid
flowchart TD
    A[Generated Output] --> B[Deliverable Validation]
    B --> C[Format Validation]
    C --> D[Data Validation]
    D --> E[Business Rule Validation]
    E --> F[Ground Truth Comparison]
    F --> G[Human Review]
    G --> H{Validation Passed?}
    H -->|Yes| I[Accepted Output]
    H -->|No| J[Feedback and Correction]
    J --> A
```

### Validation Categories

| Validation Type          | Responsibility                                             |
| ------------------------ | ---------------------------------------------------------- |
| Deliverable Validation   | Beklenen çıktı dosyalarının oluşturulduğunu kontrol etmek  |
| Format Validation        | Dosya formatının uygunluğunu kontrol etmek                 |
| Record Count Validation  | Kayıt sayılarını doğrulamak                                |
| Calculation Validation   | Hesaplama sonuçlarını doğrulamak                           |
| Business Rule Validation | İş kurallarının doğru uygulandığını kontrol etmek          |
| Data Quality Validation  | Eksik ve hatalı kayıtların doğru işlendiğini kontrol etmek |
| Source File Integrity    | Kaynak dosyaların korunmasını doğrulamak                   |
| Exception Validation     | Geçersiz kayıtların doğru raporlandığını kontrol etmek     |
| Human Review             | İş çıktısının kullanıcı tarafından değerlendirilmesi       |

Agent'ın farklı araçlarla yaptığı hesaplamalar ve dosya geri okuma, Self-Validation / Cross-Validation olarak kaydedilir. Bunlar Agent'dan bağımsız insan doğrulaması yerine geçmez. Raporlanan işlem, dosyanın gerçek içeriği veya Tool Call kanıtı olmadan kesin olarak doğrulanmış sayılmaz.

### Independent Validation

Claude Code tarafından gerçekleştirilen Self-Validation, tek başına bağımsız doğrulama olarak kabul edilmemelidir.

Bağımsız doğrulama için:

- Excel
- Calculator
- Ground Truth
- Manuel inceleme
- Deterministic Script
- Önceden doğrulanmış Test Cases

kullanılabilir.

---

## 26. Source File Integrity Standards

Kaynak dosya bütünlüğü eğitim boyunca temel bir güvenlik ve kalite prensibi olarak değerlendirilecektir.

### Basic Validation

Kaynak dosyalar için aşağıdaki kontroller yapılabilir:

- File Name
- File Size
- Record Count
- File Content
- Last Modified Time

Bu kontroller tek başına dosya içeriğinin değişmediğini kesin olarak kanıtlamaz.

### Hash-Based Validation

Katılımcılar File Explorer, metin editörü ve Excel ile temel kontrolleri yapar. İçerik değişmedi iddiasını güçlü biçimde doğrulamak için eğitmen bağımsız SHA-256 baseline ve son değer alır. Agent'ın raporladığı tek Hash, önce-sonra bağımsız doğrulama değildir.

Eğitmenin isteğe bağlı PowerShell örneği (seçili temiz Workspace içinde, aynı oturumda):

```powershell
$beforeHash = (Get-FileHash .\input\sales.csv -Algorithm SHA256).Hash
# Demo tamamlandıktan sonra:
$afterHash = (Get-FileHash .\input\sales.csv -Algorithm SHA256).Hash
$beforeHash -eq $afterHash
```

Beklenen sonuç: True. Her iki değeri ayrı kaydedin. Eşitlik yalnızca iki kontrol noktasındaki içeriğin aynı olduğunu destekler; geçici değişiklik, erişim veya veri aktarımı olmadığını kanıtlamaz. Hash kontrolü yoksa Not Verified olarak işaretlenir. Git object hash ile SHA-256 dosya hash'i farklıdır.

---

## 27. Feedback Loop Standards

AI Agent tarafından üretilen sonuçlar Acceptance Criteria ile uyumlu değilse Feedback Loop uygulanmalıdır.

```mermaid
flowchart TD
    A[Generated Output] --> B[Validation]
    B --> C{Correct?}
    C -->|Yes| D[Accept]
    C -->|No| E[Identify Problem]
    E --> F[Describe Failure]
    F --> G[Request Investigation]
    G --> H[Review Correction Plan]
    H --> I[Execute Correction]
    I --> B
```

### Feedback Requirements

Feedback aşağıdaki bilgileri içermelidir:

- Tespit edilen problem
- İlgili Acceptance Criterion
- Mevcut sonuç
- Beklenen davranış
- Düzeltme kapsamı
- Korunması gereken dosyalar
- Yeniden doğrulama gereksinimleri

### Example Feedback Prompt

```text
Ürettiğin satış raporunda bir tutarsızlık tespit edildi.

Bölgesel satış toplamları genel satış toplamı ile eşleşmiyor.

Kaynak veri dosyasını yeniden incele.

Tutarsızlığın nedenini açıkla.

Düzeltme planını hazırla ve onayıma sun.

Kaynak dosyaları değiştirme.

Düzeltme tamamlandıktan sonra hesaplamaları yeniden doğrula.
```

Hata tespit edildiğinde doğrudan yeni bir çıktı oluşturulması yerine problemin kaynağının araştırılması tercih edilmelidir.

---

## 28. Testing Standards

Her demo eğitim öncesinde eğitmen tarafından test edilmelidir.

### Test Categories

| Test Type          | Purpose                                                            |
| ------------------ | ------------------------------------------------------------------ |
| Smoke Test         | Demo ortamının temel olarak çalıştığını doğrulamak                 |
| Positive Test      | Geçerli veriler ile beklenen davranışı kontrol etmek               |
| Negative Test      | Hatalı veriler ile sistem davranışını kontrol etmek                |
| Edge Case Test     | Sınır durumlarını değerlendirmek                                   |
| Business Rule Test | İş kurallarının doğru uygulandığını kontrol etmek                  |
| Regression Test    | Yapılan değişikliklerin önceki işlevleri bozmadığını kontrol etmek |
| Security Check     | Yetkisiz veya gereksiz işlemleri değerlendirmek                    |

Her demo için tüm test kategorilerinin uygulanması zorunlu değildir.

Test kapsamı, demo karmaşıklığına ve risk seviyesine göre belirlenmelidir.

### Test Case Template

| Test ID | Scenario               | Expected Result                  | Status  |
| ------- | ---------------------- | -------------------------------- | ------- |
| TC-01   | Valid transaction      | İşlem kabul edilir.              | Not Run |
| TC-02   | Missing region         | İşlem raporlanır.                | Not Run |
| TC-03   | Negative amount        | İşlem hesaplamaya dahil edilmez. | Not Run |
| TC-04   | Source file protection | Kaynak dosya değişmez.           | Not Run |

### Test Status

| Status  | Description                                              |
| ------- | -------------------------------------------------------- |
| Not Run | Test henüz gerçekleştirilmemiştir.                       |
| Passed  | Beklenen sonuç elde edilmiştir.                          |
| Failed  | Beklenen sonuç elde edilmemiştir.                        |
| Blocked | Test harici bir engel nedeniyle gerçekleştirilememiştir. |

Gerçekleştirilmemiş testler Passed olarak işaretlenmemelidir.

---

## 29. Model Selection Standards

Demo kapsamında kullanılacak Claude modeli görev gereksinimlerine göre belirlenmelidir.

Aşağıdaki kriterler değerlendirilmelidir:

- Task Complexity
- Model Capability
- Response Quality
- Execution Time
- Usage Consumption
- Model Availability

İlk modüllerde model seçimi eğitmen tarafından yönetilebilir.

Model Selection konusu Module 04 içerisinde detaylı olarak ele alınacaktır.

### Model Comparison Rules

Model karşılaştırması yapılan LAB çalışmalarında:

- Aynı kaynak veri seti kullanılmalıdır.
- Aynı Prompt kullanılmalıdır.
- Aynı Business Rules uygulanmalıdır.
- Aynı Acceptance Criteria kullanılmalıdır.
- Permission ve Context koşulları mümkün olduğunca eşit tutulmalıdır.
- Model adı ve erişilebiliyorsa sürüm bilgisi kaydedilmelidir.
- Kullanım metrikleri aynı yöntemle ölçülmelidir.

Tek bir çalıştırma sonucundan modelin genel performansı hakkında kesin sonuç çıkarılmamalıdır.

Claude modellerinin çıktıları her çalıştırmada farklılık gösterebilir.

---

## 30. Demo Reproducibility

Bir demonun tekrar gerçekleştirilebilir olması için aşağıdaki bilgiler dokümante edilmelidir.

| Information         | Description                    |
| ------------------- | ------------------------------ |
| Desktop / Code Version | Desktop sürümü ve görülebiliyorsa motor sürümü |
| Execution Surface | Desktop Code / Local; varsa ayrı CLI gösterimi |
| Shell / Runtime | Agent'ın kullandığı araçlar ve sürümleri |
| Model               | Kullanılan Claude modeli       |
| Operating System    | Kullanılan işletim sistemi     |
| Permission Mode     | Kullanılan çalışma modu        |
| Input Files         | Kullanılan kaynak dosyalar     |
| Prompt              | Kullanılan görev talimatları   |
| Dependencies        | Gerekli ek bağımlılıklar       |
| Expected Outputs    | Doğrulanmış referans sonuçları |
| Validation Method   | Kullanılan doğrulama yöntemi   |
| Test Date           | Demonun test edildiği tarih    |

Reproducibility, AI Agent'ın her çalıştırmada aynı Tool Call sırasını veya aynı metinsel yanıtı üretmesi anlamına gelmez.

Temel hedef, aynı Business Requirements ve Acceptance Criteria kapsamında eşdeğer iş sonuçlarının elde edilmesidir.

---

## 31. Demo Reset Strategy

Her demo yeniden gerçekleştirilebilir olmalıdır.

Demo tekrar başlatılmadan önce:

1. Doğru Workspace içerisinde bulunulduğu doğrulanmalıdır.
2. Kaynak dosyaların mevcut olduğu kontrol edilmelidir.
3. Kaynak dosya bütünlüğü değerlendirilmelidir.
4. Önceki çalışma çıktıları incelenmelidir.
5. Gerekiyorsa çıktı dosyaları yedeklenmelidir.
6. Yeni ve temiz bir output alanı hazırlanmalıdır.
7. Gerekirse yeni Claude Code Session başlatılmalıdır.
8. Permission Mode kontrol edilmelidir.

Kaynak dosyalar ve `expected/` klasörü Reset işlemi sırasında silinmemelidir.

Katılımcılara kontrolsüz recursive delete komutları verilmemelidir.

Mümkün olduğunda demo tekrarları için yeni bir çalışma kopyası kullanılmalıdır.

---

## 32. Dependency Management

Demo çalışmalarında gereksiz teknik bağımlılıklar oluşturulmamalıdır.

### Dependency Principles

- Mümkün olduğunda mevcut işletim sistemi araçları kullanılmalıdır.
- Basit görevler için harici paket kurulması zorunlu hale getirilmemelidir.
- Gerekli bağımlılıklar önceden belirlenmelidir.
- Kurulum gereksinimleri README dosyasında açıklanmalıdır.
- Paket kurulumları kullanıcı onayına tabi olmalıdır.
- Bilinmeyen kaynaklardan paket veya script indirilmemelidir.
- Kurumsal IT politikalarına uyulmalıdır.

Python veya Node.js gerektiren demo çalışmalarında ilgili araçların sürüm ve kurulum gereksinimleri ayrıca dokümante edilmelidir. Module 01 PoC, Python 3.10 ve PowerShell kullanmıştır; Python olmayan cihazda test henüz yapılmamıştır. Python 3.10+ önerilir, zorunluluğu temiz ortam testi belirler. Module 10 için bağımlılıksız yerel HTML/CSS/JavaScript tercih edilir. Hiçbir katılımcı komut yazmak veya eğitim sırasında izinsiz paket yüklemek zorunda değildir.

---

## 33. Instructor Preparation Standards

Her Live Demo gerçekleştirilmeden önce eğitmen aşağıdaki hazırlıkları tamamlamalıdır.

### Environment

- [ ] Claude Desktop ve Code sekmesi erişimi doğrulandı.
- [ ] Desktop ve erişilebiliyorsa motor sürümü kaydedildi.
- [ ] Local Session, Plan ve Manual seçenekleri doğrulandı.
- [ ] Katılımcı benzeri ortamda Runtime ve bağımlılıklar doğrulandı.
- [ ] Kullanılacak model doğrulandı.
- [ ] Permission Mode kontrol edildi.
- [ ] Gerekli bağımlılıklar doğrulandı.
- [ ] Repository dışında temiz Workspace hazırlandı; Ground Truth dahil edilmedi.

### Demo Materials

- [ ] Business Scenario hazırlandı.
- [ ] Learning Objectives tanımlandı.
- [ ] Kaynak dosyalar hazırlandı.
- [ ] Business Rules tanımlandı.
- [ ] Prompt'lar hazırlandı.
- [ ] Expected Outputs oluşturuldu.
- [ ] Acceptance Criteria tanımlandı.

### Validation

- [ ] Demo en az bir kez başarıyla gerçekleştirildi.
- [ ] Hesaplama sonuçları bağımsız olarak doğrulandı.
- [ ] Data Quality problemleri kontrol edildi.
- [ ] Kaynak dosya bütünlüğü doğrulandı.
- [ ] Beklenen çıktı dosyaları kontrol edildi.
- [ ] Bilinen sınırlamalar dokümante edildi.

### Contingency Plan

- [ ] Referans çıktı dosyaları hazırlandı.
- [ ] Network problemi için alternatif materyaller hazırlandı.
- [ ] Usage Limit problemi için alternatif yaklaşım belirlendi.
- [ ] Model erişim problemi için alternatifler değerlendirildi.
- [ ] Gerekli çalışma dosyalarının yedekleri hazırlandı.

---

## 34. Student Execution Standards

Katılımcılar her Hands-on LAB çalışmasında aşağıdaki yaklaşımı izlemelidir.

```mermaid
flowchart TD
    A[Read Instructions] --> B[Inspect Workspace]
    B --> C[Understand Business Rules]
    C --> D[Review Prompt]
    D --> E[Check Permissions]
    E --> F[Execute Task]
    F --> G[Inspect Outputs]
    G --> H[Validate Results]
    H --> I[Complete LAB]
```

### Student Guidelines

- [ ] İlgili README dosyası Agent'a verilmeden ayrı olarak incelendi.
- [ ] File Explorer ve Desktop Code Local Session ile doğru çalışma klasörü seçildi.
- [ ] İş problemi anlaşıldı.
- [ ] Kaynak dosyalar kontrol edildi.
- [ ] Business Rules incelendi.
- [ ] Prompt talimatları incelendi.
- [ ] Permission Mode kontrol edildi.
- [ ] AI Agent tarafından gerçekleştirilen işlemler değerlendirildi.
- [ ] Beklenen çıktı dosyaları kontrol edildi.
- [ ] Acceptance Criteria doğrulandı.
- [ ] Gerekirse Feedback Loop gerçekleştirildi.

Katılımcıların yalnızca Prompt kopyalaması ve çalıştırması yeterli kabul edilmemelidir.

Katılımcılar, gerçekleştirilen işlemlerin amacını ve sonuçların nasıl doğrulanacağını anlayabilmelidir.

---

## 35. Demo Readiness Status

Demo geliştirme sürecinde aşağıdaki durumlar kullanılacaktır.

| Status             | Description                                           |
| ------------------ | ----------------------------------------------------- |
| Planned            | Demo kapsamı belirlendi.                              |
| In Development     | Demo materyalleri geliştiriliyor.                     |
| Ready for Testing  | Temel geliştirme tamamlandı.                          |
| In Validation      | Test ve doğrulama işlemleri gerçekleştiriliyor.       |
| Ready for Training | Zorunlu kriterler karşılandı.                         |
| Published          | Eğitim materyalleri repository içerisinde yayınlandı. |
| Requires Revision  | Güncelleme veya düzeltme gerekiyor.                   |

Bir demonun GitHub içerisinde bulunması, eğitim kullanımına hazır olduğunu tek başına göstermez.

### Material Development vs. Training Readiness

| Dimension | Evidence |
| --- | --- |
| Material Development | Hangi kaynak, Prompt, referans, sunum ve eğitmen materyallerinin hazır veya repository'de mevcut olduğu |
| Training Readiness | Canlı ortam, güvenli uygulama, bağımsız doğrulama ve zorunlu Release Gates kanıtları |

Materyal varlığı veya statik GitHub entegrasyonu Ready for Training anlamına gelmez. Canlı çalışma yapılmadığında Not Run, yeterli kanıt olmadığında Not Verified, eğitim hazırlığı kapanmadığında Not Validated kullanılır. Published bir dağıtım durumudur; eğitim kabulünün yerine geçmez. Module README kısa durumu gösterir, ayrıntılı kayıt ilgili LAB README'de tutulur.

---

## 36. Definition of Done

Bir demo aşağıdaki zorunlu kriterler karşılandığında tamamlanmış kabul edilecektir.

### Documentation

- [ ] Demo README dosyası hazırlandı.
- [ ] Learning Objectives tanımlandı.
- [ ] Business Scenario açıklandı.
- [ ] Execution Instructions hazırlandı.
- [ ] Prompt dosyaları hazırlandı.
- [ ] Acceptance Criteria tanımlandı.
- [ ] Module ve Demo/LAB README sorumlulukları ayrıldı; gereksiz tekrar yok.
- [ ] İlgili Prompt, iş sözleşmesi, bölüm referansları ve materyal durumları tutarlı.

### Data

- [ ] Synthetic Dataset hazırlandı.
- [ ] Kaynak dosyalar doğrulandı.
- [ ] Business Rules tanımlandı.
- [ ] Data Quality problemleri kontrol edildi.
- [ ] Ground Truth sonuçları doğrulandı.

### Execution

- [ ] Demo Desktop Local Session üzerinde, katılımcının Terminal komutu yazması gerekmeden başarıyla gerçekleştirildi.
- [ ] Temiz Workspace ve onaylı Runtime gereksinimleri doğrulandı.
- [ ] Gerekli Tool Execution işlemleri doğrulandı.
- [ ] Beklenen Deliverables oluşturuldu.
- [ ] Uygulama adımları tekrar gerçekleştirilebilir durumda.

### Quality Assurance

- [ ] Zorunlu Acceptance Criteria karşılandı.
- [ ] Output Validation tamamlandı.
- [ ] Source File Integrity doğrulandı.
- [ ] Bilinen problemler dokümante edildi.
- [ ] Gerekli Test Cases gerçekleştirildi.

### Security

- [ ] Gerçek veya hassas veri bulunmuyor.
- [ ] Credentials bulunmuyor.
- [ ] Riskli işlemler değerlendirildi.
- [ ] Permission gereksinimleri açıklandı.
- [ ] Gereksiz harici erişim bulunmuyor.

### Repository Readiness

- [ ] Dosya isimlendirme standartları uygulandı.
- [ ] Markdown dokümantasyonu kontrol edildi.
- [ ] Relative Links ve Markdown anchor'ları kontrol edildi.
- [ ] Korunması gereken dosyalar ve kritik sözleşmeler değişiklik kapsamında doğrulandı.
- [ ] Geçici çıktı dosyaları kapsam dışında tutuldu.
- [ ] Paylaşılacak dosyalar güvenlik açısından değerlendirildi.

Uygulanabilir olmayan kriterler gerekçesiyle birlikte Not Applicable olarak işaretlenebilir.

Başarısız zorunlu kriterler bulunuyorsa demo Ready for Training durumuna geçirilmemelidir.

---

## 37. Version Control Standards

Repository kapsamında aşağıdaki Version Control prensipleri uygulanacaktır.

### Tracked Materials

- README.md
- Training Documentation
- Prompt Files
- Synthetic Datasets
- Expected Outputs
- Sample Applications
- Paylaşılabilir Claude Code Settings
- Skills
- CLAUDE.md

### Ignored Materials

- Generated Output Files
- Temporary Files
- Cache Files
- Local Configuration Files
- Credentials
- Environment Variables
- Dependency Directories
- IDE-specific Files

### Commit Message Convention

Repository geliştirme sürecinde açıklayıcı Commit Message değerleri kullanılacaktır.

Örnek:

```text
docs: add training curriculum
docs: add environment setup guide
docs: define demo development standards
feat: add module 01 sales dataset
feat: add module 01 demo prompts
test: validate module 01 expected outputs
fix: correct regional sales calculations
```

### Development Rules

- Birbiriyle ilişkili değişiklikler birlikte commit edilmelidir.
- İlgisiz dosyalar aynı commit içerisine dahil edilmemelidir.
- Generated Output Files commit edilmemelidir.
- Credentials içeren dosyalar commit edilmemelidir.
- Git push işlemi öncesinde değişiklikler incelenmelidir.

Katılımcıların Git kullanması zorunlu değildir.

---

## 38. Curriculum Alignment

Her demo ilgili modülün Learning Objectives kapsamına uygun olmalıdır.

| Module    | Primary Focus                  |
| --------- | ------------------------------ |
| Module 01 | Agentic AI Fundamentals        |
| Module 02 | Claude Code Environments and Workspace |
| Module 03 | Permissions and Security       |
| Module 04 | Model Selection                |
| Module 05 | Prompt Engineering             |
| Module 06 | File and Document Processing   |
| Module 07 | Context and Memory             |
| Module 08 | Business Data Processing       |
| Module 09 | Skills and Reusable Workflows  |
| Module 10 | Business Tool Development      |
| Module 11 | Integrated Business Automation |

Demo geliştirme sürecinde aşağıdaki yaklaşımlardan kaçınılmalıdır:

- İlgili modülün kapsamını gereksiz şekilde genişletmek.
- Henüz anlatılmamış teknik konuları zorunlu hale getirmek.
- Gereksiz yazılım geliştirme bağımlılıkları oluşturmak.
- Karmaşık Software Architecture kullanmak.
- Katılımcıların programlama bilgisine sahip olduğunu varsaymak.
- Başarılı Tool Execution işlemini doğru iş sonucu ile eşdeğer kabul etmek.

İleri seviye kavramlar önceki modüllerde eğitmen tarafından gösterilebilir; ancak detaylı öğrenme hedefleri ilgili modülde ele alınmalıdır.

---

## 39. Known Limitations

Claude Code, deterministik bir iş uygulaması gibi değerlendirilmemelidir.

Aşağıdaki değişkenler demo davranışını etkileyebilir:

- Model değişiklikleri
- Claude Code sürüm değişiklikleri
- Context farklılıkları
- Permission Settings
- Kullanıcı seviyesindeki kalıcı talimatlar
- İşletim sistemi farklılıkları
- Tool Availability
- Network Connectivity
- Usage Limits
- Dependency Availability
- Corporate Security Policies

Bu nedenle:

- Demo çalışmaları eğitim öncesinde yeniden test edilmelidir.
- Kritik çıktı dosyaları bağımsız olarak doğrulanmalıdır.
- Alternatif eğitim materyalleri hazırlanmalıdır.
- Sürüm bağımlı özellikler resmi dokümantasyon üzerinden kontrol edilmelidir.
- AI Agent tarafından gerçekleştirilen işlemler kullanıcı tarafından değerlendirilmelidir.

Başarılı bir test sonucu, gelecekteki tüm çalıştırmaların aynı şekilde sonuçlanacağını garanti etmez.

---

### PoC Findings and Regression Requirements

Module 01 Desktop PoC'de kullanıcı planı onayladı; raporlanan sayılar referansla eşleşti ve iki çıktı dosyası üretildi. Ancak repository kökü kullanıldığı için Ground Truth izolasyonu doğrulanamadı. Python olmayan cihaz testi ve ayrı Claude Chat karşılaştırması yapılmadı. Bunlar Release Readiness öncesi kapatılmalıdır. Geçersiz kayıt sayımı satır bazında yapılmalı; çoklu kural ihlali, tekrar eden ID, NaN/Infinity ve mevcut Shell ile uyumluluk ayrı test edilir. Bu Edge Case kontrolleri mevcut on kayıtlı fixture'ın Passed sonucu ile eş tutulmaz.

## 40. Official Resources

- [Claude Code Documentation](https://code.claude.com/docs)
- [Anthropic](https://www.anthropic.com/)
- [Claude](https://claude.ai/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [GitHub Documentation](https://docs.github.com/)
- [Mermaid Documentation](https://mermaid.js.org/)

---

## 41. Conclusion

Bu doküman kapsamında tanımlanan standartlar, eğitim materyallerinin güvenli, sürdürülebilir, anlaşılabilir ve doğrulanabilir şekilde geliştirilmesini amaçlamaktadır.

Eğitimin temel başarı kriteri, Claude Code tarafından çıktı dosyalarının oluşturulması değildir.

Temel başarı kriteri, katılımcıların iş problemlerini doğru tanımlayabilmesi, AI Agent davranışlarını kontrollü şekilde yönetebilmesi ve üretilen iş sonuçlarını bağımsız olarak doğrulayabilmesidir.
