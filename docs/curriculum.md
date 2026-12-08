
# Claude Code: Agentic AI Productivity & Business Automation

## Eğitim Hakkında

Bu eğitim, yazılım geliştirme deneyimi olmayan iş profesyonellerinin Claude Code kullanarak günlük iş süreçlerini iyileştirmelerini, tekrar eden görevleri otomatikleştirmelerini, veri analizi yapmalarını ve doğal dil aracılığıyla basit iş uygulamaları geliştirmelerini hedeflemektedir.

Eğitim boyunca AI Agent davranışlarının anlaşılması, güvenli çalışma ortamlarının oluşturulması, iş gereksinimlerinin tanımlanması ve üretilen sonuçların doğrulanması esas alınacaktır.

## Eğitim Bilgileri

| Özellik             | Açıklama                                |
| ------------------- | --------------------------------------- |
| Eğitim Süresi       | 2 Gün                                   |
| Toplam Süre         | 12 Saat                                 |
| Aktif Eğitim Süresi | 10 Saat                                 |
| Molalar             | 2 Saat                                  |
| Modül Sayısı        | 11                                      |
| Seviye              | Beginner                                |
| Hedef Kitle         | Non-Developers & Business Professionals |
| Ön Koşul            | Programlama bilgisi gerektirmez         |
| Eğitim Yöntemi      | Theory, Live Demo & Hands-on LAB        |
| Dokümantasyon Dili  | Türkçe                                  |
| Teknik Terminoloji  | English                                 |

## Eğitim Metodolojisi

Eğitim kapsamında aşağıdaki öğrenme yaklaşımı kullanılacaktır.

```mermaid
flowchart TD
    A[Understand] --> B[Observe]
    B --> C[Practice]
    C --> D[Validate]
    D --> E[Apply]
```

| Stage      | Description                                                  |
| ---------- | ------------------------------------------------------------ |
| Understand | Kavramların ve iş probleminin anlaşılması                    |
| Observe    | Eğitmen tarafından gerçekleştirilen Live Demo                |
| Practice   | Katılımcılar tarafından gerçekleştirilen Hands-on LAB        |
| Validate   | Üretilen sonuçların doğrulanması                             |
| Apply      | Öğrenilen yetkinliklerin farklı iş problemlerine uygulanması |

## Eğitim Dağılımı

| Training Method | Target Distribution |
| --------------- | ------------------: |
| Theory          |                 25% |
| Live Demo       |                 25% |
| Hands-on LAB    |                 50% |

Bu dağılım eğitim genelinde hedeflenen öğretim yaklaşımını temsil etmektedir. Modül bazında dağılım farklılık gösterebilir.

---

# DAY 1 — Claude Code Fundamentals & Controlled Agentic Workflows

## Günün Amacı

Katılımcıların Claude Code çalışma mantığını anlaması, Terminal ve Workspace ortamlarını kullanabilmesi, AI Agent davranışlarını kontrol edebilmesi ve güvenli bir şekilde görev verebilmesi hedeflenmektedir.

| Module    | Topic                                        | Duration |
| --------- | -------------------------------------------- | -------: |
| Module 01 | Claude Code & Agentic AI Fundamentals        |    45 dk |
| Module 02 | Terminal Fundamentals & Workspace Management |    45 dk |
| Module 03 | Permission Modes, Security & Data Protection |    55 dk |
| Module 04 | Model Selection & Usage Management           |    45 dk |
| Module 05 | Prompt Engineering for Agentic Workflows     |    60 dk |
| Module 06 | File Management & Document Processing        |    50 dk |
|           | Aktif Eğitim                                 |   300 dk |
|           | Molalar                                      |    60 dk |
|           | Toplam                                       |   360 dk |

---

## Module 01 — Claude Code & Agentic AI Fundamentals

**Süre:** 45 dakika

### Module Objective

Claude Code'un çalışma mantığının, Agentic AI kavramlarının ve geleneksel AI Chatbot sistemlerinden farklılaşan özelliklerinin anlaşılması.

### Topics

- Generative AI
- Large Language Model (LLM)
- Traditional Chatbot vs. AI Agent
- Claude Chat vs. Claude Code
- Claude Code Functional Architecture
- Model
- Context
- Tools
- Permissions
- Agentic Workflow
- Agentic Loop
- Tool Calling
- Human-in-the-Loop (HITL)
- Claude Code kullanım alanları
- Claude Code sınırlamaları
- Uygun ve riskli iş senaryoları

### Live Demo — Sales Performance Reporting

Aynı satış veri setinin Claude Chat ve Claude Code kullanılarak analiz edilmesi.

#### Demo 01 — Claude Chat

- CSV dosyasının yüklenmesi
- İş kurallarının tanımlanması
- Satış verilerinin analiz edilmesi
- Veri kalitesi problemlerinin belirlenmesi
- Sonuçların yorumlanması

#### Demo 02 — Claude Code

- Workspace içerisinde kaynak dosyanın incelenmesi
- Context Gathering
- Task Planning
- Human Approval
- Tool Calling
- İş kurallarının uygulanması
- CSV ve Markdown raporlarının oluşturulması

#### Demo 03 — Output Validation

- Source File Integrity
- Record Count Validation
- Calculation Accuracy
- Regional Sales Validation
- Exception Report Validation
- Feedback Loop

### Expected Deliverables

- `sales_summary.csv`
- `quality_report.md`

### Learning Outcomes

Katılımcılar:

- Traditional Chatbot ve AI Agent arasındaki farkları açıklayabilir.
- Claude Code Functional Architecture bileşenlerini tanımlayabilir.
- Agentic Workflow ve Agentic Loop kavramlarını açıklayabilir.
- Tool Calling işlemlerinin amacını anlayabilir.
- Human-in-the-Loop yaklaşımının önemini açıklayabilir.
- AI Agent tarafından üretilen sonuçların doğrulanması gerektiğini anlayabilir.

---

## Module 02 — Terminal Fundamentals & Workspace Management

**Süre:** 45 dakika

### Module Objective

Katılımcıların Terminal kullanımına alışması, temel dosya ve klasör işlemlerini gerçekleştirebilmesi ve Claude Code çalışma ortamını yönetebilmesi.

### Topics

- Terminal Fundamentals
- Graphical User Interface (GUI)
- Command Line Interface (CLI)
- Terminal vs. GUI
- Windows PowerShell
- File
- Directory
- File Extension
- Absolute Path
- Relative Path
- Working Directory
- Workspace
- Claude Code kurulum doğrulaması
- Claude Code başlatma
- Session sonlandırma
- Temel Terminal hata mesajları

### Essential Commands

| Command            | Description                         |
| ------------------ | ----------------------------------- |
| `pwd`              | Mevcut çalışma dizinini görüntüleme |
| `ls`               | Dosya ve klasörleri listeleme       |
| `cd`               | Çalışma dizinini değiştirme         |
| `mkdir`            | Yeni klasör oluşturma               |
| `claude --version` | Claude Code sürümünü görüntüleme    |
| `claude`           | Claude Code başlatma                |
| `exit`             | Terminal oturumunu sonlandırma      |

### Hands-on LAB 01 — First Workspace

- Yeni bir Workspace oluşturulması
- Workspace içerisinde dosya ve klasörlerin incelenmesi
- Claude Code oturumunun başlatılması
- İlk doğal dil talimatının verilmesi
- İlk çıktı dosyasının oluşturulması
- Session sonlandırılması

### Learning Outcomes

Katılımcılar:

- Terminal kullanımının amacını açıklayabilir.
- Temel Terminal komutlarını kullanabilir.
- File ve Directory kavramlarını ayırt edebilir.
- Working Directory kavramını açıklayabilir.
- Claude Code için bağımsız Workspace oluşturabilir.
- Claude Code oturumunu başlatabilir ve sonlandırabilir.

---

## Module 03 — Permission Modes, Security & Data Protection

**Süre:** 55 dakika

### Module Objective

Claude Code tarafından gerçekleştirilen işlemlerin güvenli ve kontrollü bir şekilde yönetilmesi.

### Topics

- Claude Code Permission System
- Read Operations
- Write Operations
- Edit Operations
- Execute Operations
- Permission Request
- Permission Rules
- Allow
- Ask
- Deny
- Least Privilege Principle
- Workspace Trust
- User Settings
- Project Settings
- `.claude/settings.json`
- Sandboxing
- Local Execution vs. Local Inference
- Personal Data
- Confidential Data
- Prompt Injection
- Riskli Terminal komutları
- Checkpointing
- Backup
- Recovery
- `/permissions`
- `/rewind`

### Permission Modes

- Default Mode
- Plan Mode
- Accept Edits
- Auto Mode
- Don't Ask
- Bypass Permissions

Permission Mode desteği, model erişimi, Claude Code sürümü ve kurum politikalarına göre değişebilir.

### Hands-on LAB 02 — Safe Agent Execution

- Workspace içerisindeki dosyaların incelenmesi
- Plan Mode kullanımı
- Uygulama planının değerlendirilmesi
- Permission Request işlemlerinin incelenmesi
- Güvenli işlemlerin onaylanması
- Riskli işlemlerin reddedilmesi
- Desteklenen dosya değişikliklerinin geri alınması
- Kaynak dosya bütünlüğünün doğrulanması

### Learning Outcomes

Katılımcılar:

- Claude Code Permission System çalışma mantığını açıklayabilir.
- İş problemine uygun Permission Mode seçebilir.
- Permission Request işlemlerini değerlendirebilir.
- Hassas verilerin paylaşılmasıyla ilgili riskleri tanımlayabilir.
- Least Privilege Principle uygulayabilir.
- Checkpoint ve Recovery mekanizmalarının sınırlamalarını anlayabilir.

---

## Module 04 — Model Selection & Usage Management

**Süre:** 45 dakika

### Module Objective

İş probleminin karmaşıklığına, maliyetine, hız gereksinimine ve beklenen çıktı kalitesine göre uygun Claude modelinin seçilmesi.

### Topics

- Claude Model Families
- Haiku
- Sonnet
- Opus
- Fable
- Model Availability
- Model Capability
- Model Selection
- Task Complexity
- Reasoning
- Effort Level
- Response Quality
- Accuracy vs. Speed
- Quality vs. Cost
- Latency
- Token
- Context Window
- Usage Limits
- Usage Consumption
- `/model`
- `/effort`
- `/usage`

Model aileleri, sürümleri, komutlar ve erişilebilir özellikler eğitim öncesinde güncel resmi dokümantasyon üzerinden doğrulanacaktır.

### Model Selection Criteria

- İş probleminin karmaşıklığı
- Beklenen çıktı kalitesi
- İşlem süresi
- Kullanım maliyeti
- Usage Limits
- Instruction Following
- Model erişilebilirliği

### Hands-on LAB 03 — Model Comparison

Aynı iş probleminin erişilebilir farklı Claude modelleri kullanılarak çözülmesi.

Eğitmen tarafından önceden hazırlanmış standart bir Prompt kullanılacaktır.

#### Evaluation Criteria

- Response Quality
- Output Accuracy
- Execution Time
- Usage Consumption
- Instruction Following

### Learning Outcomes

Katılımcılar:

- Claude Model Families arasındaki temel farkları açıklayabilir.
- İş problemine uygun model seçebilir.
- Token ve Context Window kavramlarını anlayabilir.
- Quality, Cost ve Latency arasındaki Trade-off ilişkisini değerlendirebilir.
- Usage Limits ve model tüketimini takip edebilir.

---

## Module 05 — Prompt Engineering for Agentic Workflows

**Süre:** 60 dakika

### Module Objective

AI Agent sistemlerine açık, kontrollü, doğrulanabilir ve iş gereksinimlerine uygun görev talimatları hazırlanması.

### Topics

- Traditional Prompt Engineering
- Agentic Prompt Engineering
- Role Definition
- Objective Definition
- Task Definition
- Context Definition
- Business Requirements
- Business Rules
- Constraints
- Input Definition
- Output Definition
- Deliverables
- Acceptance Criteria
- Task Decomposition
- Plan-First Approach
- Iterative Prompting
- Clarification
- Feedback Loop
- Hallucination Management
- Output Validation
- Human Approval Gates

### Structured Prompt Framework

| Component           | Responsibility                                     |
| ------------------- | -------------------------------------------------- |
| Role                | AI Agent rolünün tanımlanması                      |
| Objective           | İş probleminin tanımlanması                        |
| Context             | Kullanılacak bilgilerin ve dosyaların belirtilmesi |
| Requirements        | Gerçekleştirilecek görevlerin tanımlanması         |
| Constraints         | Sınırların ve yasaklanan işlemlerin belirtilmesi   |
| Deliverables        | Beklenen çıktıların tanımlanması                   |
| Acceptance Criteria | Başarı kriterlerinin belirlenmesi                  |
| Execution Strategy  | Planlama, onay, uygulama ve doğrulama yaklaşımı    |

### Hands-on LAB 04 — Bad Prompt vs. Structured Prompt

- Belirsiz bir Prompt ile görev gerçekleştirilmesi
- Eksik Requirements problemlerinin incelenmesi
- Structured Prompt hazırlanması
- Constraints tanımlanması
- Acceptance Criteria oluşturulması
- İki farklı yaklaşımın sonuçlarının karşılaştırılması
- Feedback Loop ile sonuçların iyileştirilmesi

### Learning Outcomes

Katılımcılar:

- Geleneksel Prompt Engineering ile Agentic Prompt Engineering arasındaki farkları açıklayabilir.
- Structured Prompt hazırlayabilir.
- Business Requirements ve Constraints tanımlayabilir.
- Acceptance Criteria oluşturabilir.
- Karmaşık görevleri daha küçük görevlere ayırabilir.
- Feedback Loop kullanarak AI Agent sonuçlarını iyileştirebilir.

---

## Module 06 — File Management & Document Processing

**Süre:** 50 dakika

### Module Objective

Claude Code kullanılarak dosya yönetimi, doküman sınıflandırma ve bilgi çıkarma işlemlerinin gerçekleştirilmesi.

### Topics

- Single File Processing
- Multiple File Processing
- Batch Processing
- File Discovery
- File Organization
- File Naming Conventions
- Metadata Extraction
- Document Classification
- Text Extraction
- Document Summarization
- Duplicate Detection
- Dry Run
- Source File Protection
- Output Directory Management

### Hands-on LAB 05 — Intelligent Document Organizer

Farklı dosya türlerinden oluşan düzensiz bir doküman arşivinin Claude Code kullanılarak organize edilmesi.

### Business Requirements

- Doküman içeriklerinin incelenmesi
- Dokümanların kategorilere ayrılması
- Standart dosya isimlerinin oluşturulması
- Yeni klasör yapısının hazırlanması
- Doküman envanterinin oluşturulması
- Sınıflandırılamayan dokümanların raporlanması
- Kaynak dosyaların korunması

### Expected Deliverables

- Organized Document Directory
- Document Inventory
- `document_index.xlsx`
- Sınıflandırma ve veri kalitesi raporu

### Learning Outcomes

Katılımcılar:

- Birden fazla dosyayı Claude Code ile işleyebilir.
- Dokümanları içeriklerine göre sınıflandırabilir.
- Dosya isimlendirme standartları oluşturabilir.
- Dokümanlardan bilgi çıkarabilir.
- Dosya organizasyon süreçlerini otomatikleştirebilir.
- Kaynak dosyaların bütünlüğünü doğrulayabilir.

---

# DAY 2 — Business Automation & AI-Powered Tool Development

## Günün Amacı

Katılımcıların Claude Code kullanarak sürdürülebilir iş akışları oluşturabilmesi, iş verilerini analiz edebilmesi, tekrar eden görevleri otomatikleştirebilmesi ve doğal dil kullanarak basit iş uygulamaları geliştirebilmesi.

| Module    | Topic                                            | Duration |
| --------- | ------------------------------------------------ | -------: |
| Module 07 | Context Engineering, Memory & Session Management |    45 dk |
| Module 08 | Excel, CSV & Business Data Processing            |    65 dk |
| Module 09 | Reusable Workflows, Skills & MCP Fundamentals    |    55 dk |
| Module 10 | AI-Powered Business Tool Development             |    75 dk |
| Module 11 | Integrated Business Automation LAB               |    60 dk |
|           | Aktif Eğitim                                     |   300 dk |
|           | Molalar                                          |    60 dk |
|           | Toplam                                           |   360 dk |

---

## Module 07 — Context Engineering, Memory & Session Management

**Süre:** 45 dakika

### Module Objective

Claude Code çalışma oturumlarının, Context bilgilerinin ve kalıcı proje talimatlarının yönetilmesi.

### Topics

- Context Engineering
- Prompt vs. Context
- Context Window Management
- Context Pollution
- Context Compaction
- Persistent Instructions
- Project Memory
- Auto Memory
- `CLAUDE.md`
- User-level Instructions
- Project-level Instructions
- Session Management
- Session Continuation
- Workspace Separation

### Essential Commands

- `/context`
- `/compact`
- `/clear`
- `/memory`
- `/init`
- `/resume`
- `/status`
- `/rewind`

Komut desteği eğitim öncesinde kullanılan Claude Code sürümüne göre doğrulanacaktır.

### Hands-on LAB 06 — Creating a Business Workspace with CLAUDE.md

Bir iş süreci için tekrar kullanılabilir proje talimatlarının hazırlanması.

### CLAUDE.md Structure

- Project Context
- Business Rules
- File Management
- Execution Rules
- Validation Rules

### Learning Outcomes

Katılımcılar:

- Prompt ve Context arasındaki farkı açıklayabilir.
- Context Window kullanımını yönetebilir.
- Context Pollution problemlerini tanımlayabilir.
- `CLAUDE.md` dosyası oluşturabilir.
- Kalıcı iş kurallarını tanımlayabilir.
- Önceki Session çalışmalarına devam edebilir.
- Kalıcı talimatların bir güvenlik mekanizması olmadığını açıklayabilir.

---

## Module 08 — Excel, CSV & Business Data Processing

**Süre:** 65 dakika

### Module Objective

Claude Code kullanılarak iş verilerinin analiz edilmesi, temizlenmesi, birleştirilmesi ve yönetim raporlarının hazırlanması.

### Topics

- Structured Data
- Unstructured Data
- Excel
- CSV
- JSON Fundamentals
- Data Quality
- Missing Values
- Duplicate Records
- Data Cleaning
- Data Transformation
- Data Consolidation
- Data Validation
- Business Rule Validation
- KPI Calculation
- Automated Reporting
- Data Visualization
- Excel Report Generation

### Hands-on LAB 07 — Automated Sales Reporting

Farklı bölgelerden gelen satış dosyalarının birleştirilerek yönetim raporlarının hazırlanması.

### Business Requirements

- Kaynak veri dosyalarının incelenmesi
- Veri setlerinin birleştirilmesi
- Eksik kayıtların belirlenmesi
- Duplicate Records tespit edilmesi
- Geçersiz kayıtların raporlanması
- Bölgesel satış performansının hesaplanması
- KPI değerlerinin hesaplanması
- Yönetim raporunun oluşturulması
- Hesaplamaların doğrulanması

### Expected Deliverables

- `sales_report.xlsx`
- `dashboard.html`
- `quality_report.md`

### Learning Outcomes

Katılımcılar:

- Excel ve CSV dosyalarını Claude Code ile işleyebilir.
- Veri kalitesi problemlerini belirleyebilir.
- Birden fazla veri kaynağını birleştirebilir.
- Business Rules uygulayabilir.
- KPI hesaplamaları gerçekleştirebilir.
- Excel raporları oluşturabilir.
- Veri görselleştirmeleri hazırlayabilir.
- Üretilen hesaplamaları doğrulayabilir.

---

## Module 09 — Reusable Workflows, Skills & MCP Fundamentals

**Süre:** 55 dakika

### Module Objective

Tekrar eden iş görevlerinin yeniden kullanılabilir Workflow yapılarına dönüştürülmesi ve harici sistem entegrasyonlarının temel mantığının anlaşılması.

### Topics

- Manual Workflow
- Automated Workflow
- Business Process Analysis
- Workflow Decomposition
- Repeatable Tasks
- Reusable Prompts
- Standard Operating Procedure (SOP)
- Claude Code Skills
- `SKILL.md`
- User-level Skills
- Project-level Skills
- Model Context Protocol (MCP)
- MCP Server
- External Tools
- External System Integration
- Integration Security
- Human-in-the-Loop Automation

### Hands-on LAB 08 — Reusable Reporting Skill

Tekrar eden satış raporlama sürecinin yeniden kullanılabilir bir Skill haline getirilmesi.

### Workflow

```mermaid
flowchart TD
    A[New Sales Data] --> B[Reusable Skill]
    B --> C[Data Processing]
    C --> D[Business Rule Validation]
    D --> E[Report Generation]
    E --> F[Human Review]
```

### Live Demo — MCP Integration

- Claude Code ve harici veri kaynakları arasındaki ilişki
- MCP Server çalışma mantığı
- External Tool kullanımı
- Authentication ve Permission kavramları
- Integration Security

MCP entegrasyonu eğitmen tarafından gerçekleştirilen kontrollü bir Live Demo olarak ele alınacaktır.

Gerçek kurumsal sistemlere bağlantı yapılması zorunlu değildir.

### Learning Outcomes

Katılımcılar:

- Tekrar eden iş süreçlerini tanımlayabilir.
- Reusable Workflow oluşturabilir.
- Reusable Prompt hazırlayabilir.
- Basit bir Claude Code Skill oluşturabilir.
- MCP çalışma mantığını açıklayabilir.
- Harici sistem entegrasyonlarının güvenlik risklerini anlayabilir.

---

## Module 10 — AI-Powered Business Tool Development

**Süre:** 75 dakika

### Module Objective

Programlama bilgisi olmayan katılımcıların doğal dil kullanarak basit, kontrollü ve doğrulanabilir iş uygulamaları geliştirebilmesi.

### Topics

- Vibe Coding
- Business Problem Definition
- Functional Requirements
- Non-Functional Requirements
- Minimum Viable Product (MVP)
- User Interface (UI)
- User Experience (UX)
- Application Planning
- Input Validation
- Error Handling
- Acceptance Criteria
- Functional Testing
- Iterative Development
- Bug Reporting
- Application Documentation

### Hands-on LAB 09 — Personal Expense Management Tool

Doğal dil kullanılarak basit bir masraf yönetim uygulamasının geliştirilmesi.

### Functional Requirements

- Masraf kaydı ekleme
- Masraf kategorisi belirleme
- Toplam masraf hesaplama
- Kategori bazlı masraf analizi
- Hatalı veri girişlerinin engellenmesi
- Masraf kayıtlarının silinmesi
- CSV Export
- Kullanım dokümantasyonu oluşturma

### Acceptance Criteria

| Test Case          | Expected Result                      |
| ------------------ | ------------------------------------ |
| Valid Expense      | Kayıt başarıyla eklenmelidir.        |
| Negative Amount    | İşlem reddedilmelidir.               |
| Empty Description  | Kayıt engellenmelidir.               |
| Add Transaction    | Toplam tutar doğru güncellenmelidir. |
| Delete Transaction | Hesaplamalar yeniden yapılmalıdır.   |
| CSV Export         | Kayıtlar eksiksiz aktarılmalıdır.    |

### Learning Outcomes

Katılımcılar:

- Bir iş problemini Application Requirements olarak tanımlayabilir.
- MVP kapsamını belirleyebilir.
- Claude Code ile basit iş uygulamaları geliştirebilir.
- Functional Testing gerçekleştirebilir.
- Input Validation gereksinimlerini tanımlayabilir.
- Acceptance Criteria kullanarak uygulamayı değerlendirebilir.
- Feedback Loop ile uygulamayı iyileştirebilir.

---

## Module 11 — Integrated Business Automation LAB

**Süre:** 60 dakika

### Module Objective

Eğitim boyunca kazanılan yetkinliklerin bütünleşik bir iş senaryosu içerisinde uygulanması.

### Final Project — Automated Supplier Invoice Processing

Bir şirketin finans ve operasyon departmanına gelen sentetik tedarikçi faturalarının işlenmesi, doğrulanması ve raporlanması.

### Topics

- Business Problem Definition
- Workspace Management
- Project Context
- CLAUDE.md
- Model Selection
- Permission Management
- Structured Prompt
- Task Planning
- Document Processing
- Information Extraction
- Data Transformation
- Data Quality
- Business Rule Validation
- Exception Management
- Automated Reporting
- Output Validation
- Human Review

### Business Workflow

```mermaid
flowchart TD
    A[Supplier Invoices] --> B[Document Processing]
    B --> C[Information Extraction]
    C --> D[Data Transformation]
    D --> E{Business Rule Validation}
    E -->|Valid| F[Data Consolidation]
    E -->|Invalid| G[Exception Report]
    F --> H[Excel Report]
    G --> I[Human Review]
    H --> I
    I --> J[Final Deliverables]
```

### Business Requirements

- PDF faturaların incelenmesi
- Fatura bilgilerinin çıkarılması
- Tedarikçi bilgilerinin doğrulanması
- Eksik alanların belirlenmesi
- Geçersiz tutarların belirlenmesi
- Duplicate Invoice tespit edilmesi
- Geçerli kayıtların Excel dosyasına aktarılması
- Geçersiz kayıtların ayrı bir rapora yazılması
- Yönetim özetinin oluşturulması
- Kaynak dosyaların korunması
- Sonuçların doğrulanması

### Expected Deliverables

- `processed_invoices.xlsx`
- `exceptions.xlsx`
- `summary_report.md`
- `CLAUDE.md`
- `README.md`

### Final Assessment

| Evaluation Criteria                   | Score |
| ------------------------------------- | ----: |
| İş probleminin doğru tanımlanması     |    10 |
| Workspace ve CLAUDE.md yapılandırması |    10 |
| Güvenli Permission Mode kullanımı     |    15 |
| Structured Prompt hazırlanması        |    15 |
| Verilerin doğru şekilde çıkarılması   |    15 |
| Business Rule Validation              |    15 |
| Output Validation                     |    15 |
| Dokümantasyon                         |     5 |
| Total                                 |   100 |

### Learning Outcomes

Katılımcılar:

- Uçtan uca Agentic Workflow tasarlayabilir.
- İş gereksinimlerini doğal dil kullanarak tanımlayabilir.
- AI Agent davranışlarını kontrollü şekilde yönetebilir.
- Doküman işleme süreçlerini otomatikleştirebilir.
- Business Rule Validation gerçekleştirebilir.
- Exception Report oluşturabilir.
- Üretilen iş çıktılarını bağımsız olarak doğrulayabilir.

---

# Training Deliverables

Eğitim kapsamında aşağıdaki materyaller hazırlanacaktır:

- Module Presentations
- Live Demo Instructions
- Hands-on LAB Instructions
- Reusable Prompts
- Synthetic Datasets
- Sample Excel Files
- Sample CSV Files
- Sample PDF Documents
- Expected Outputs
- Acceptance Criteria
- Validation Checklists
- Sample Business Applications
- Integrated Final Project

# Security Principles

Eğitim boyunca aşağıdaki güvenlik prensipleri uygulanacaktır:

- Yalnızca sentetik veri setleri kullanılacaktır.
- Gerçek müşteri verileri paylaşılmayacaktır.
- Personal Data ve Confidential Data kullanılmayacaktır.
- API Key ve Credentials repository içerisinde saklanmayacaktır.
- Kaynak dosyaların bütünlüğü korunacaktır.
- Least Privilege Principle uygulanacaktır.
- Riskli işlemler kullanıcı onayına tabi olacaktır.
- Kontrolsüz Permission Mode kullanımı teşvik edilmeyecektir.
- Harici sistem entegrasyonlarında erişim yetkileri değerlendirilecektir.
- AI Agent tarafından üretilen sonuçlar doğrulanacaktır.

# Out of Scope

Aşağıdaki konular eğitimin kapsamı dışındadır veya yalnızca farkındalık seviyesinde ele alınacaktır:

- Transformer Architecture
- Programming Language Syntax
- Advanced Software Engineering
- Advanced Git & GitHub Workflows
- Docker
- Advanced Hooks
- Custom Subagent Development
- Agent Teams
- Agent SDK
- Advanced MCP Server Development
- API Development
- Production Deployment

# Overall Learning Outcomes

Eğitim sonunda katılımcıların:

- Claude Code çalışma mantığını anlayabilmesi,
- güvenli ve kontrollü Workspace oluşturabilmesi,
- uygun Claude modelini seçebilmesi,
- Structured Prompt hazırlayabilmesi,
- Context ve Session Management gerçekleştirebilmesi,
- kalıcı proje talimatları oluşturabilmesi,
- doküman ve veri işleme görevlerini gerçekleştirebilmesi,
- tekrar eden iş süreçlerini otomatikleştirebilmesi,
- doğal dil kullanarak basit iş uygulamaları geliştirebilmesi,
- AI Agent tarafından üretilen sonuçları doğrulayabilmesi

hedeflenmektedir.

# Official Resources

- [Claude Code Documentation](https://code.claude.com/docs)
- [Anthropic](https://www.anthropic.com/)
- [Claude](https://claude.ai/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

Claude Code özellikleri, model erişimleri, Permission Modes, komutlar ve Usage Limits zaman içerisinde değişebilir. Eğitim materyalleri her eğitim öncesinde resmi dokümantasyon üzerinden kontrol edilmelidir.
