
# Module 01 — Claude Code & Agentic AI Fundamentals

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Terminal veya Git komutu yazmaz; eğitmen gerektiğinde teknik doğrulama için CLI kullanabilir.

## 1. Module Overview

Bu modül, Claude Code ve Agentic AI sistemlerinin temel çalışma prensiplerini açıklamak amacıyla hazırlanmıştır.

Katılımcıların geleneksel Chatbot sistemleri ile AI Agent sistemleri arasındaki farkları anlaması, Claude Code Functional Architecture bileşenlerini tanıması ve Agentic Workflow süreçlerini gerçekçi bir iş senaryosu üzerinden gözlemlemesi hedeflenmektedir.

Modül kapsamında programlama bilgisi gerektirmeyen, eğitmen tarafından yönetilen bir Live Demo gerçekleştirilecektir.

---

## 2. Module Objectives

Bu modülün temel amaçları:

- Generative AI çalışma mantığını anlamak.
- Large Language Model (LLM) kavramını tanımak.
- Traditional Chatbot ve AI Agent arasındaki farkları anlamak.
- Claude Chat ve Claude Code çalışma yaklaşımlarını karşılaştırmak.
- Claude Code Functional Architecture bileşenlerini tanımak.
- Agentic Workflow kavramını anlamak.
- Agentic Loop çalışma mantığını gözlemlemek.
- Tool Calling mekanizmasını anlamak.
- Human-in-the-Loop yaklaşımının önemini kavramak.
- Claude Code kullanım alanlarını ve sınırlamalarını değerlendirmek.
- AI-generated sonuçların doğrulanması gerektiğini anlamak.

---

## 3. Prerequisites

Bu modül 45 dakikalık, eğitmen tarafından yönetilen Live Demo ve kavramsal anlatımdan oluşur; programlama, Terminal veya Git bilgisi gerekmez.

| Component | Requirement |
| --- | --- |
| Claude Desktop — Chat / Code | Required |
| Claude Code erişimli hesap, internet | Required |
| Local Session, Plan ve Manual | Eğitim öncesi doğrulanır |
| File Explorer ve Web Browser | Required |
| Spreadsheet / Text Editor | Excel veya uyumlu uygulama / Notepad |
| Python 3.10+ | Recommended; PoC'de kullanıldı, Python-free test pending |
| Git for Windows | Recommended; Worktree kullanılmayacak |
| Claude Code CLI | Instructor / Optional |
| Node.js, MCP, CLAUDE.md | Not required for Module 01 |

Kurulum için [Setup Guide](../../docs/setup-guide.md), mimari için [Architecture Decisions](../../docs/decisions.md) incelenir. Runtime veya araç bulunamazsa kurulum yapmadan eğitmene bildirilir.

---

## 4. Module Topics

| Topic                   | Description                                                                 |
| ----------------------- | --------------------------------------------------------------------------- |
| Generative AI           | Yapay zekâ sistemlerinin yeni içerikler oluşturabilmesi                     |
| Large Language Model    | Doğal dil talimatlarını ve içerikleri işleyen AI modeli                     |
| Traditional Chatbot     | Kullanıcı ile konuşma tabanlı etkileşim kuran sistem                        |
| AI Agent                | Bir hedef doğrultusunda araçları kullanarak görev gerçekleştirebilen sistem |
| Functional Architecture | Claude Code sisteminin temel çalışma bileşenleri                            |
| Context                 | Görevin gerçekleştirilmesi için modele sağlanan bilgiler                    |
| Tools                   | AI Agent tarafından kullanılabilen işlem araçları                           |
| Permissions             | Belirli işlemlerin nasıl yetkilendirileceğini belirleyen kontroller         |
| Agentic Workflow        | AI Agent tarafından hedefe ulaşmak için gerçekleştirilen iş akışı           |
| Agentic Loop            | İşlem, gözlem ve yeniden değerlendirme döngüsü                              |
| Tool Calling            | AI Agent tarafından uygun araçların kullanılması                            |
| Human-in-the-Loop       | Kritik işlemlerde insan değerlendirmesi ve onayı                            |
| Output Validation       | Üretilen sonuçların iş gereksinimleriyle karşılaştırılması                  |

---

## 5. Generative AI vs. Agentic AI

Generative AI sistemleri kullanıcı tarafından sağlanan girdiler doğrultusunda metin, görsel, kod, rapor ve diğer içerikleri oluşturabilir.

Agentic AI sistemleri ise belirli hedeflere ulaşmak için planlama, Tool Calling, işlem gerçekleştirme ve sonuç değerlendirme gibi yetenekleri kullanabilir.

### Conceptual Comparison

| Capability                     | Basic Conversational AI              | Agentic AI                      |
| ------------------------------ | ------------------------------------ | ------------------------------- |
| Natural Language Understanding | Supported                            | Supported                       |
| Content Generation             | Supported                            | Supported                       |
| Task Planning                  | Limited or dependent on capabilities | Supported                       |
| Tool Calling                   | Depends on available capabilities    | Core capability                 |
| Multi-Step Execution           | Depends on available capabilities    | Supported                       |
| Environment Interaction        | Depends on available tools           | Supported                       |
| Feedback Loop                  | Usually conversation-driven          | Can be tool-driven              |
| Human Approval                 | Environment-dependent                | Can be integrated into workflow |

Bu karşılaştırma kavramsal bir modeldir.

Modern Chatbot ürünleri de Tool Calling, Code Execution ve Agentic Workflow yeteneklerine sahip olabilir.

Bu nedenle ürünler yalnızca Chatbot veya Agent olarak isimlendirilmelerine göre değerlendirilmemelidir.

---

## 6. Claude Chat vs. Claude Code

Claude Chat ve Claude Code, Claude modelleriyle farklı çalışma ortamları üzerinden etkileşim kurulmasını sağlar.

| Capability                   | Claude Chat                                       | Claude Code                               |
| ---------------------------- | ------------------------------------------------- | ----------------------------------------- |
| Natural Language Interaction | Supported                                         | Supported                                 |
| Document Analysis            | Supported                                         | Supported                                 |
| Data Analysis                | Supported                                         | Supported                                 |
| File Generation              | Depends on available features                     | Supported through tools                   |
| Execution Environment        | Desktop Chat and available service tools          | Desktop Code Local Session and local tools |
| Local Workspace Access       | Not assumed in standard Chat; integration-dependent | Subject to permissions                    |
| Permission Management        | Environment-dependent                             | Configurable                              |
| Local File Operations        | Integration-dependent                             | Supported through tools                   |
| Terminal Operations          | Environment-dependent                             | Supported through local tools             |
| Repeatable Workflows         | Supported through available features              | Well suited                               |
| Human-in-the-Loop            | Environment-dependent                             | Supported through approval mechanisms     |

Bu modülde amaç, Claude Chat ve Claude Code arasında bir ürün üstünlüğü değerlendirmesi yapmak değildir.

Temel amaç, çalışma ortamlarının, Tool kullanımının, dosya erişimlerinin ve görev gerçekleştirme yaklaşımlarının karşılaştırılmasıdır.

---

## 7. Claude Code Functional Architecture

Claude Code'un çalışma mantığı aşağıdaki kavramsal bileşenler üzerinden açıklanabilir.

```mermaid
flowchart TD
    A[Business User] --> B[User Prompt]
    B --> C[Claude Code]
    C <--> D[Claude Model]
    C <--> E[Context]
    D --> F[Tool Request]
    F --> G[Permission Evaluation]
    G -->|Permitted| H[Tool Execution]
    G -->|Denied| I[Blocked or Revised Action]
    H --> J[Local Workspace]
    J --> K[Tool Result]
    K --> C
    C --> L[Business Output]
    L --> M[Human Review]
```

Bu diagram Claude Code'un sadeleştirilmiş Functional Architecture modelidir.

Claude modelinin iç Neural Network Architecture yapısını veya Claude Code'un bütün teknik bileşenlerini temsil etmez.

### Architecture Components

| Component       | Responsibility                                                         |
| --------------- | ---------------------------------------------------------------------- |
| Business User   | İş problemini ve görev gereksinimlerini tanımlar.                      |
| User Prompt     | AI Agent'a görev talimatlarını sağlar.                                 |
| Claude Code     | Model, Context, Tools ve çalışma ortamı arasındaki etkileşimi yönetir. |
| Claude Model    | Talimatları ve mevcut bilgileri değerlendirir.                         |
| Context         | Görev kapsamında kullanılabilecek bilgileri içerir.                    |
| Tools           | Dosya ve sistem işlemlerinin gerçekleştirilmesini sağlar.              |
| Permissions     | Tool işlemlerinin yetkilendirilmesini kontrol eder.                    |
| Workspace       | Görevle ilişkili çalışma dosyalarını içerir.                           |
| Tool Result     | Gerçekleştirilen işlem sonucunu modele sağlar.                         |
| Business Output | Kullanıcı için oluşturulan iş çıktısını temsil eder.                   |
| Human Review    | Gerçekleştirilen işlemlerin ve sonuçların değerlendirilmesini sağlar.  |

### Local Execution vs. Local Inference

Claude Code tarafından kullanılan bazı Tool işlemleri yerel bilgisayarda gerçekleştirilir.

Ancak Claude modelinin Inference işlemleri, standart kullanımda yapılandırılan AI hizmeti üzerinden yürütülür.

Claude Desktop Code Local Session, Tool işlemlerinin yerel yürütülmesini sağlar; Prompt, dosya içeriği ve Tool Results yapılandırılmış AI hizmetine gönderilebilir. Local Execution, Local Inference değildir.

---

## 8. Agentic Workflow

Agentic Workflow, AI Agent tarafından belirli bir iş hedefinin gerçekleştirilmesi için yürütülen işlem sürecidir.

```mermaid
flowchart TD
    A[Business Problem] --> B[Task Definition]
    B --> C[Context Gathering]
    C --> D[Planning]
    D --> E{Human Approval}
    E -->|Revision Required| D
    E -->|Approved| F[Tool Execution]
    F --> G[Observation]
    G --> H[Output Validation]
    H --> I{Expected Result Achieved?}
    I -->|No| J[Feedback and Correction]
    J --> D
    I -->|Yes| K[Final Deliverable]
```

Bu workflow eğitim kapsamında kullanılacak kontrollü çalışma yaklaşımını temsil etmektedir.

Claude Code'un her görevde aynı işlem sırasını izlemesi veya her görev için ayrı bir plan oluşturması zorunlu değildir.

Gerçek işlem sırası görevin karmaşıklığına, model davranışına, Permission Mode ve Tool Availability değerlerine göre değişebilir.

---

## 9. Agentic Loop

Agentic Loop, AI Agent'ın gerçekleştirilen işlemlerin sonuçlarını değerlendirerek sonraki adımları belirlemesini sağlayan çalışma döngüsüdür.

```mermaid
flowchart TD
    A[Understand Task] --> B[Select Action]
    B --> C[Execute Tool]
    C --> D[Observe Result]
    D --> E[Evaluate Result]
    E --> F{Task Completed?}
    F -->|No| B
    F -->|Yes| G[Return Final Output]
```

### Agentic Loop Components

| Component     | Description                                        |
| ------------- | -------------------------------------------------- |
| Understand    | Kullanıcı talimatlarının değerlendirilmesi         |
| Select Action | Gerçekleştirilecek işlemin belirlenmesi            |
| Execute       | Uygun Tool kullanılarak işlemin gerçekleştirilmesi |
| Observe       | Tool sonucunun incelenmesi                         |
| Evaluate      | Sonucun görev gereksinimleriyle karşılaştırılması  |
| Iterate       | Gerektiğinde yeni bir işlem gerçekleştirilmesi     |
| Complete      | İş çıktısının kullanıcıya sunulması                |

Agentic Loop, AI Agent'ın doğru sonuç üreteceğini garanti etmez.

Üretilen sonuçlar bağımsız olarak doğrulanmalıdır.

---

## 10. Tool Calling

Tool Calling, AI Agent'ın belirli bir işlemi gerçekleştirmek için uygun bir aracı kullanmasıdır.

### Example Tool Capabilities

| Capability         | Business Usage                                            |
| ------------------ | --------------------------------------------------------- |
| File Reading       | Kaynak dokümanların incelenmesi                           |
| File Writing       | Yeni raporların oluşturulması                             |
| File Editing       | Mevcut çalışma dosyalarının düzenlenmesi                  |
| File Discovery     | İlgili dosyaların bulunması                               |
| Shell Tool Execution | Agent'ın hesaplama ve dosya işleme görevlerini gerçekleştirmesi; kullanıcı komut yazmaz |
| External Tools     | Harici sistemlerle yetkili etkileşim kurulması            |

Tool Calling sırasında gerçekleştirilebilecek işlemler, kullanılan ortam ve erişim yetkilerine bağlıdır.

Her Tool işlemi iş hedefi açısından gerekli ve yetkili olmalıdır.

---

## 11. Human-in-the-Loop

Human-in-the-Loop (HITL), AI Agent tarafından gerçekleştirilen kritik işlemlerde insan değerlendirmesinin ve onayının kullanılması yaklaşımıdır.

```mermaid
flowchart TD
    A[Proposed Action] --> B[Human Review]
    B --> C{Approved?}
    C -->|No| D[Reject or Revise]
    D --> A
    C -->|Yes| E[Execute Action]
    E --> F[Review Result]
```

Human-in-the-Loop aşağıdaki durumlarda özellikle önemlidir:

- Kaynak dosya değişiklikleri
- Dosya silme işlemleri
- Toplu dosya işlemleri
- Paket kurulumu
- Harici sistem erişimi
- Hassas veri işleme
- Kritik iş kararları
- Üretilen iş sonuçlarının değerlendirilmesi

AI Agent'a verilen görev, gerçekleştirebileceği bütün işlemlerin otomatik olarak onaylandığı anlamına gelmez.

---

## 12. Business Use Cases

Claude Code, uygun erişim yetkileri ve güvenlik kontrolleri ile çeşitli iş senaryolarında kullanılabilir.

| Business Domain     | Example Use Case                 |
| ------------------- | -------------------------------- |
| Finance             | Invoice Information Extraction   |
| Accounting          | Expense Reporting                |
| Sales               | Sales Performance Analysis       |
| Marketing           | Campaign Performance Reporting   |
| Procurement         | Supplier Quotation Comparison    |
| Logistics           | Shipment Data Consolidation      |
| Human Resources     | Document Organization            |
| Customer Service    | Customer Feedback Classification |
| Operations          | Batch Document Processing        |
| Management          | KPI Report Generation            |
| Business Automation | Reusable Workflows               |
| Tool Development    | Simple Business Applications     |

### Appropriate Tasks

- Sentetik veri setlerinin analiz edilmesi
- Dokümanların sınıflandırılması
- Dosyaların organize edilmesi
- CSV ve Excel raporlarının hazırlanması
- İş süreçlerinin dokümante edilmesi
- Tekrar eden düşük riskli görevlerin otomatikleştirilmesi
- Eğitim amaçlı uygulamaların geliştirilmesi

### High-Risk Tasks

- Gerçek müşteri verilerinin yetkisiz işlenmesi
- Production Database üzerinde kontrolsüz işlem yapılması
- Kritik finansal kararların otomatik olarak verilmesi
- Kurumsal Credentials bilgilerinin paylaşılması
- Kontrolsüz toplu dosya silme işlemleri
- AI-generated uygulamaların inceleme yapılmadan Production ortamına alınması
- Kurumsal güvenlik politikalarına aykırı sistem erişimleri

---

## 13. Live Demo — Sales Performance Reporting

### Business Scenario

Bir şirketin satış departmanı, farklı bölgelerden gelen satış kayıtlarını analiz ederek yönetim raporu hazırlamak istemektedir.

Satış verileri CSV formatında saklanmaktadır.

Veri seti içerisinde eksik bölge bilgileri ve geçersiz satış tutarları gibi kontrollü Data Quality problemleri bulunmaktadır.

Claude Chat ve Claude Code kullanılarak aynı kaynak veri seti üzerinde analiz gerçekleştirilecektir.

### Learning Objectives

Live Demo kapsamında aşağıdaki kavramlar gözlemlenecektir:

- User Prompt
- Context Gathering
- Task Planning
- Tool Calling
- Permission Evaluation
- Human-in-the-Loop
- Agentic Loop
- Business Rule Validation
- Deliverable Generation
- Output Validation

### Demo Stages

| Stage    | Title                        | Environment        |
| -------- | ---------------------------- | ------------------ |
| Stage 01 | Traditional Chat Interaction | Claude Desktop — Chat, new conversation |
| Stage 02 | Agentic Workflow             | Claude Desktop — Code, new Local Session, Plan → Manual |
| Stage 03 | Independent Output Validation | File Explorer, Excel, text viewer; instructor SHA-256 |

Üç aşama tek Live Demo kapsamındadır. Chat'e yalnızca CSV yüklenir; Code için repository dışında temiz Local Workspace seçilir. Aynı Business Rules ve mümkünse aynı model kullanılır. Chat çıktısı, referans sonuçları ve README Agent'a verilmez. Bu bir model benchmark'ı değildir.

### Demo Workflow

```mermaid
flowchart TD
    A[Source Sales Dataset] --> B[Claude Chat Analysis]
    A --> C[Claude Code Analysis]
    B --> D[Chat Results]
    C --> E[Generated Report Files]
    D --> F[Independent Validation]
    E --> F
    F --> G[Workflow Comparison]
```

### Demo Materials

| Resource          | Location                  |
| ----------------- | ------------------------- |
| Demo Instructions | `demo-01/README.md`       |
| Prompts           | `demo-01/prompts.md`      |
| Source Dataset    | `demo-01/input/sales.csv` |
| Generated Outputs | Temiz Local Workspace içindeki `output/` |
| Expected Outputs  | `demo-01/expected/`       |

### Expected Deliverables

| File                | Description                                         |
| ------------------- | --------------------------------------------------- |
| `sales_summary.csv` | Bölgesel satış toplamları ve geçerli işlem sayıları |
| `quality_report.md` | Veri kalitesi problemleri ve doğrulama sonuçları    |

Demo kapsamındaki ayrıntılı Business Requirements, Business Rules, Prompt talimatları ve Acceptance Criteria ilgili demo dokümantasyonunda tanımlanacaktır.

---

## 14. Module Directory Structure

Eğitim materyallerinin arşiv yapısı aşağıdaki gibidir; bu dizin Agent'ın çalışma klasörü olarak seçilmez.

```text
module-01/
├── README.md
└── demo-01/
    ├── README.md
    ├── prompts.md
    ├── input/
    │   └── sales.csv
    ├── output/
    │   └── .gitkeep
    └── expected/
        ├── sales_summary.csv
        └── quality_report.md
```

| Component         | Responsibility                                         |
| ----------------- | ------------------------------------------------------ |
| README.md         | Modülün amacı ve eğitim içeriği                        |
| demo-01/README.md | İş senaryosu ve uygulama talimatları                   |
| prompts.md        | Demo kapsamında kullanılacak Prompt'lar                |
| input/            | Kaynak veri setleri                                    |
| output/           | Claude Code tarafından oluşturulacak çalışma çıktıları |
| expected/         | Bağımsız olarak doğrulanmış referans sonuçları         |

Generated Output Files, Version Control kapsamı dışında tutulacaktır.

Expected Outputs, yalnızca doğrulama amacıyla kullanılmalıdır.

File Explorer ile repository dışında `Claude-Code-Training/module-01/demo-01/` gibi temiz bir klasör oluşturulur. Yalnızca `input/sales.csv` kopyalanır, boş `output/` hazırlanır. `expected/`, cevap içeren dokümanlar ve önceki çıktılar ayrı tutulur. Klasör seçimi tek başına teknik güvenlik sınırı değildir; erişim izinleri ve Tool Call kayıtları değerlendirilir.

---

## 15. Output Validation

AI Agent tarafından gerçekleştirilen bir görevin başarılı olarak raporlanması, üretilen sonuçların doğru olduğunu garanti etmez.

```mermaid
flowchart TD
    A[Generated Output] --> B[File Inspection]
    B --> C[Record Count Validation]
    C --> D[Calculation Validation]
    D --> E[Business Rule Validation]
    E --> F[Source File Integrity]
    F --> G[Ground Truth Comparison]
    G --> H{Validation Passed?}
    H -->|Yes| I[Accepted Output]
    H -->|No| J[Feedback and Correction]
```

### Validation Categories

| Validation               | Description                            |
| ------------------------ | -------------------------------------- |
| Deliverable Validation   | Beklenen dosyaların oluşturulması      |
| Record Count Validation  | İşlem sayılarının doğrulanması         |
| Calculation Accuracy     | Hesaplamaların doğrulanması            |
| Business Rule Validation | İş kurallarının doğru uygulanması      |
| Exception Validation     | Geçersiz kayıtların doğru raporlanması |
| Source File Integrity    | Kaynak dosyaların korunması            |
| Ground Truth Comparison  | Referans sonuçlarla karşılaştırma      |

AI Agent'ın Self-Validation ve farklı araçlarla Cross-Validation işlemleri Independent Validation değildir. Eğitmen fiziksel dosyaları, manuel/Excel hesaplarını ve referansları ayrı değerlendirir; bağımsız önce/sonra SHA-256 kanıtı yoksa Source File Integrity Not Verified kalır. Sayısal doğruluk, yönetim yorumlarının doğruluğunu garanti etmez.

---

## 16. Security Considerations

Modül kapsamında aşağıdaki güvenlik prensipleri uygulanacaktır:

- Yalnızca Synthetic Data kullanılacaktır.
- Gerçek müşteri verileri paylaşılmayacaktır.
- Kaynak dosyalar değiştirilmeyecektir.
- Çıktılar ayrı bir output klasöründe oluşturulacaktır.
- Riskli işlemler kullanıcı tarafından değerlendirilecektir.
- Bypass Permissions kullanılmayacaktır.
- Gereksiz paket kurulumu yapılmayacaktır.
- Yetkisiz harici sistem erişimleri gerçekleştirilmeyecektir.
- Ground Truth dosyaları ve cevap içeren README çalışma klasörü dışında tutulacaktır.
- Plan incelenmeden Manual uygulamaya geçilmeyecek; kapsam dışı erişim, Computer Use, browser integration, Remote Control ve gereksiz MCP kullanılmayacaktır.
- AI-generated sonuçlar bağımsız olarak doğrulanacaktır.

Working Directory ve Prompt içerisindeki kısıtlamalar tek başına teknik güvenlik sınırı oluşturmaz.

Detaylı güvenlik prensipleri için [Security Guidelines](../../docs/security-guidelines.md) dokümanını inceleyebilirsiniz.

---

## 17. Module Scope

Bu modül Claude Code ve Agentic AI Fundamentals konularına odaklanmaktadır.

Aşağıdaki konular sonraki modüllerde detaylı olarak ele alınacaktır.

| Topic                              | Related Module |
| ---------------------------------- | -------------- |
| Claude Code Environments / Basic CLI Awareness | Module 02 |
| Workspace Management               | Module 02      |
| Permission Modes                   | Module 03      |
| Security Settings                  | Module 03      |
| Model Selection                    | Module 04      |
| Usage Management                   | Module 04      |
| Prompt Engineering                 | Module 05      |
| Document Processing                | Module 06      |
| Context Engineering                | Module 07      |
| CLAUDE.md                          | Module 07      |
| Excel and Business Data Processing | Module 08      |
| Skills                             | Module 09      |
| MCP                                | Module 09      |
| Business Tool Development          | Module 10      |
| Integrated Business Automation     | Module 11      |

İleri modüllere ait bazı kavramlar Live Demo sırasında gösterilebilir.

Ancak katılımcıların bu kavramlara önceden hâkim olması beklenmemektedir.

---

## 18. Learning Outcomes

Modül sonunda katılımcıların aşağıdaki yetkinlikleri kazanması hedeflenmektedir.

| ID    | Learning Outcome                                                    |
| ----- | ------------------------------------------------------------------- |
| LO-01 | Generative AI ve LLM kavramlarını açıklayabilme                     |
| LO-02 | Traditional Chatbot ve AI Agent arasındaki farkları açıklayabilme   |
| LO-03 | Claude Chat ve Claude Code çalışma yaklaşımlarını karşılaştırabilme |
| LO-04 | Claude Code Functional Architecture bileşenlerini tanımlayabilme    |
| LO-05 | Agentic Workflow çalışma mantığını açıklayabilme                    |
| LO-06 | Agentic Loop bileşenlerini tanımlayabilme                           |
| LO-07 | Tool Calling işlemlerinin amacını açıklayabilme                     |
| LO-08 | Human-in-the-Loop yaklaşımının önemini açıklayabilme                |
| LO-09 | Claude Code için uygun iş senaryolarını belirleyebilme              |
| LO-10 | Agentic AI risklerini ve sınırlamalarını tanımlayabilme             |
| LO-11 | Output Validation gereksinimini açıklayabilme                       |

---

## 19. Module Completion Checklist

### Conceptual Understanding

- [ ] Generative AI kavramını anladım.
- [ ] LLM kavramını anladım.
- [ ] Traditional Chatbot ve AI Agent arasındaki farkı açıklayabiliyorum.
- [ ] Claude Chat ve Claude Code arasındaki temel çalışma farklarını anladım.
- [ ] Functional Architecture bileşenlerini tanımlayabiliyorum.

### Agentic AI Concepts

- [ ] Agentic Workflow kavramını anladım.
- [ ] Agentic Loop çalışma mantığını anladım.
- [ ] Tool Calling işlemlerinin amacını anladım.
- [ ] Human-in-the-Loop yaklaşımının önemini anladım.

### Live Demo

- [ ] Claude Chat analiz sürecini gözlemledim.
- [ ] Claude Code Workspace kullanımını gözlemledim.
- [ ] Agentic Workflow işlemlerini gözlemledim.
- [ ] Tool Calling işlemlerini gözlemledim.
- [ ] Üretilen çıktı dosyalarını inceledim.
- [ ] Output Validation sürecini gözlemledim.

### Security Awareness

- [ ] Local Execution ve Local Inference arasındaki farkı anladım.
- [ ] Hassas verilerin paylaşılmaması gerektiğini biliyorum.
- [ ] Riskli işlemlerde kullanıcı onayının önemini anladım.
- [ ] AI-generated sonuçların bağımsız olarak doğrulanması gerektiğini biliyorum.

---

## 20. Key Takeaways

- AI Agent sistemleri yalnızca içerik üretmekle kalmayabilir; mevcut araçları kullanarak iş görevlerini gerçekleştirebilir.
- Claude Code, Model, Context, Tools, Permissions ve Workspace bileşenleri üzerinden görev gerçekleştirir.
- Agentic Workflow, çok aşamalı iş problemlerinin kontrollü şekilde ele alınmasını destekler.
- Agentic Loop, gerçekleştirilen işlemlerin sonuçlarına göre yeni adımların belirlenmesini sağlar.
- Human-in-the-Loop, kritik işlemlerin kullanıcı tarafından değerlendirilmesini sağlar.
- Claude Code'un yerel bilgisayarda çalışması, Model Inference işlemlerinin tamamen yerel olduğu anlamına gelmez.
- Başarılı Tool Execution, doğru iş sonucunu garanti etmez.
- Output Validation, Agentic AI kullanımının temel bileşenlerinden biridir.

---

## 21. Module Readiness

| Component           | Status         |
| ------------------- | -------------- |
| Module Overview     | Prepared       |
| Learning Objectives | Prepared       |
| Module Presentation | Desktop revision completed locally — live PowerPoint validation pending; not in repository |
| Demo Documentation  | Desktop revision completed |
| Synthetic Dataset   | Prepared        |
| Demo Prompts        | Desktop revision completed — clean run pending |
| Desktop Acceptance Criteria | AC-01–AC-25 defined; validation pending |
| Expected Outputs    | Prepared        |
| Desktop PoC | Completed with Findings |
| Separate Claude Chat comparison | Not Run |
| Clean Workspace Live Demo | Not Run |
| Final Output Validation | Not Run (revised workflow) |
| Security Validation | Not Verified / clean run pending |
| Runtime portability / regression tests | Not Run |
| Release Readiness   | In Development |

2026-12-08 Desktop PoC'de kullanıcı planı onayladı ve iki çıktı üretildiği raporlandı; bildirilen sayısal değerler referansla eşleşti. Ancak repository kökü kullanıldı, ayrı Chat karşılaştırması yapılmadı, bağımsız Hash baseline/son değer ve referans erişimi doğrulanmadı. Python-free ortam ve satır bazlı sayım Edge Cases test edilmedi. Bu nedenle revize edilmiş clean run ve zorunlu AC-01–AC-25 tamamlanmadan Ready for Training verilmez. Sunumun yerel revizyonu tamamlandı; PowerPoint uygulamasında canlı sunum doğrulaması ve eğitim provası bekliyor. Sunum repository içinde dağıtılmamaktadır. Ayrıntılar: [Architecture Decisions](../../docs/decisions.md).

---

## 22. Related Resources

### Repository Documentation

- [Architecture Decisions](../../docs/decisions.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Repository Home](../../README.md)

### Official Documentation

- [Claude Code Documentation](https://code.claude.com/docs)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Claude Code Quickstart — instructor CLI](https://code.claude.com/docs/en/quickstart)
- [Claude Code Security](https://code.claude.com/docs/en/security)
- [Claude Code Permissions](https://code.claude.com/docs/en/permissions)
- [Claude](https://claude.ai/)
- [Anthropic](https://www.anthropic.com/)

---

## 23. Next Module

**Module 02 — Claude Code Environments & Workspace Management**

Bir sonraki modülde Desktop, CLI ve Web farkları, File Explorer, File System, Working Directory, Local Workspace ve Session Management uygulamalı ele alınacaktır. Terminal farkındalık seviyesindedir; katılımcılar komut yazmaz.
