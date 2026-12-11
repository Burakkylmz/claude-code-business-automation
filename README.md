
# Claude Code: Agentic AI Productivity & Business Automation

## Eğitim Hakkında

Bu repository, **Claude Code: Agentic AI Productivity & Business Automation** eğitimi kapsamında geliştirilen Live Demo, Hands-on LAB, Prompt, veri seti ve uygulama örneklerini içermektedir.

Eğitim, yazılım geliştirme deneyimi olmayan iş profesyonellerinin Claude Code kullanarak günlük iş süreçlerini iyileştirmelerini, tekrar eden görevleri otomatikleştirmelerini, veri analizi yapmalarını ve doğal dil aracılığıyla basit iş uygulamaları geliştirmelerini hedeflemektedir.

Eğitimin temel yaklaşımı, katılımcılara programlama öğretmek değil; güvenli, kontrollü ve doğrulanabilir Agentic AI Workflows oluşturma yetkinliği kazandırmaktır.

> **Training Architecture:** Desktop-First, CLI-Supported, Local-First. Katılımcıların temel çalışma ortamı Claude Desktop uygulamasının Code sekmesindeki Local Session'dır. Terminal, Git komutu ve programlama bilgisi zorunlu değildir.

## Eğitim Bilgileri

| Özellik            | Açıklama                                                   |
| ------------------ | ---------------------------------------------------------- |
| Eğitim             | Claude Code: Agentic AI Productivity & Business Automation |
| Seviye             | Beginner                                                   |
| Hedef Kitle        | Non-Developers & Business Professionals                    |
| Ön Koşul           | Programlama veya Terminal bilgisi gerektirmez |
| Primary Environment | Claude Desktop — Code / Local |
| Secondary Environment | Claude Code CLI — eğitmen / isteğe bağlı |
| Eğitim Yöntemi     | Theory, Live Demo & Hands-on LAB                           |
| Dokümantasyon Dili | Türkçe                                                     |
| Teknik Terminoloji | English                                                    |

## Learning Objectives

Eğitim sonunda katılımcıların aşağıdaki yetkinlikleri kazanması hedeflenmektedir:

- Claude Code ve Agentic AI çalışma mantığını anlamak.
- Traditional Chatbot ve AI Agent arasındaki farkları açıklamak.
- Claude Desktop Code arayüzünü ve bağımsız Local Workspace ortamını kullanmak.
- Desktop, CLI ve Web çalışma ortamlarının farklarını anlamak.
- Claude Code Permission Modes ve güvenlik mekanizmalarını yönetmek.
- İş problemine uygun Claude modelini seçmek.
- Structured Prompt ve Acceptance Criteria hazırlamak.
- Context, Memory ve Session Management gerçekleştirmek.
- CLAUDE.md ile kalıcı proje talimatları oluşturmak.
- Excel, CSV ve PDF dosyalarını işlemek.
- Veri kalitesi problemlerini tespit etmek.
- Otomatik raporlama süreçleri oluşturmak.
- Reusable Workflows ve Skills geliştirmek.
- Model Context Protocol (MCP) çalışma mantığını anlamak.
- Doğal dil kullanarak basit iş uygulamaları geliştirmek.
- AI Agent tarafından üretilen sonuçları doğrulamak.

## Target Audience

Bu eğitim aşağıdaki departmanlarda çalışan iş profesyonellerine yönelik hazırlanmıştır:

- Finance & Accounting
- Human Resources
- Sales
- Marketing
- Procurement
- Logistics
- Operations
- Customer Service
- Business Development
- Management

Katılımcıların programlama, Terminal veya Git bilgisine sahip olması zorunlu değildir. Claude Code arka planda kod ve Shell komutları çalıştırabilir; katılımcıların görevi iş gereksinimlerini açıklamak, izinleri değerlendirmek ve sonuçları doğrulamaktır.

## Training Curriculum

### Claude Code Fundamentals & Controlled Agentic Workflows

| Module    | Topic                                        |
| --------- | -------------------------------------------- |
| [Module 01](modules/module-01/README.md) | Claude Code & Agentic AI Fundamentals |
| [Module 02](modules/module-02/README.md) | Claude Code Environments & Workspace Management |
| [Module 03](modules/module-03/README.md) | Permission Modes, Security & Data Protection |
| [Module 04](modules/module-04/README.md) | Model Selection & Usage Management |
| [Module 05](modules/module-05/README.md) | Prompt Engineering for Agentic Workflows |
| [Module 06](modules/module-06/README.md) | File Management & Document Processing |

### Business Automation & AI-Powered Tool Development

| Module    | Topic                                            |
| --------- | ------------------------------------------------ |
| Module 07 | Context Engineering, Memory & Session Management |
| Module 08 | Excel, CSV & Business Data Processing            |
| Module 09 | Reusable Workflows, Skills & MCP Fundamentals    |
| Module 10 | AI-Powered Business Tool Development             |
| Module 11 | Integrated Business Automation LAB               |

Konu başlıkları, LAB senaryoları ve Learning Outcomes: [Training Curriculum](docs/curriculum.md).

Bu liste eğitim materyallerinin konu kataloğudur. İşlenecek konular, uygulama kapsamı ve anlatım sırası katılımcı ihtiyaçları, ortam koşulları ve eğitmenin değerlendirmesine göre uyarlanabilir.

## Training Architecture

| Environment | Role |
| --- | --- |
| Claude Desktop — Code (Local) | Temel Live Demo ve Hands-on LAB ortamı |
| Claude Desktop — Chat | Ayrı oturumda karşılaştırmalı analiz ve Prompt uygulamaları |
| Claude Code CLI | Eğitmen gösterimi, teknik destek ve isteğe bağlı ileri kullanım |
| Claude Code on the Web | Alternatif Cloud Execution ortamı; zorunlu LAB gereksinimi değil |
| Claude Cowork | Farkındalık amaçlı alternatif; temel Code ortamının yerine geçmez |
| File Explorer, Excel, Browser | Workspace hazırlama, çıktı inceleme ve bağımsız doğrulama |

```mermaid
flowchart TD
    A[Business User] --> B[Claude Desktop Code - Local]
    B --> C[Configured AI Service]
    C --> B
    B --> D[Plan and Human Approval]
    D --> E[Local Tools]
    E --> F[Clean Local Workspace]
    F --> G[Business Deliverables]
    G --> H[Independent Human Validation]
    I[Reference Archive] --> H
```

Local Execution, Local Inference anlamına gelmez. İlgili Prompt, dosya içeriği ve Tool Results yapılandırılmış AI hizmetine gönderilebilir. Yerel bir klasör seçmek de tek başına Sandbox veya erişim sınırı değildir.

Mimari kararların gerekçeleri, PoC bulguları ve Release Gates: [Architecture Decisions](docs/decisions.md).

## Documentation

| Document | Purpose |
| --- | --- |
| [curriculum.md](docs/curriculum.md) | Konu başlıkları ve uygulama senaryoları |
| [setup-guide.md](docs/setup-guide.md) | Desktop kurulumu, Local Session ve Smoke Test |
| [demo-standards.md](docs/demo-standards.md) | Demo/LAB tasarımı, Execution ve Validation standartları |
| [security-guidelines.md](docs/security-guidelines.md) | Güvenlik, veri koruma ve Permission Management |
| [decisions.md](docs/decisions.md) | Architecture Decision Records, PoC ve Release Gates |

## Repository Structure

Aşağıdaki yapı eğitim repository'sinin hedef organizasyonudur. Module 01–06 için Module ve Demo/LAB README, kaynak, Prompt ve referans çıktı materyalleri repository'de mevcuttur. Module 06 geliştirme aşamasındadır; Module 07–11 henüz repository'ye eklenmemiştir. Materyal varlığı canlı eğitim doğrulaması anlamına gelmez. PowerPoint sunumları Module 01 ile tutarlı biçimde repository dışında ayrı eğitim materyali olarak dağıtılır.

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

## Demo Architecture

Her Live Demo ve Hands-on LAB, ihtiyaçlarına göre aşağıdaki standart klasör yapısını kullanacaktır.

```text
demo-01/
├── README.md
├── prompts.md
├── input/
├── output/
│   └── .gitkeep
└── expected/
```

| Component  | Responsibility                                       |
| ---------- | ---------------------------------------------------- |
| README.md  | İş senaryosu, öğrenme hedefleri ve uygulama adımları |
| prompts.md | Demo kapsamında kullanılacak Prompt'lar              |
| input/     | Kaynak dosyalar ve sentetik veri setleri             |
| output/    | Claude Code tarafından oluşturulan çıktılar          |
| expected/  | Beklenen sonuçlar ve doğrulama referansları          |
| CLAUDE.md  | Gerektiğinde kullanılacak kalıcı proje talimatları   |

Bu yapı eğitim materyali ve referans arşivine aittir; doğrudan Agent'ın Execution Workspace'i olarak kullanılmaz.

### Clean Local Execution Workspace

File Explorer ile repository dışında ayrı bir çalışma klasörü oluşturulur. Örnek:

```text
Claude-Code-Training/
└── module-01/
    └── demo-01/
        ├── input/
        │   └── sales.csv
        └── output/
```

Yalnızca gerekli kaynak dosyalar kopyalanır. `output/` başlangıçta boş olmalıdır. `expected/`, referans cevapları içeren README ve önceki çıktılar Agent'ın çalışma klasörüne alınmaz. Gerekli ve cevap içermeyen CLAUDE.md veya Skill dosyaları yalnızca ilgili modülde onaylanarak eklenebilir. Ayrı bir Git repository'si veya Worktree zorunlu değildir.

Claude Desktop Code Local Session içerisinde yalnızca ilgili demo klasörü seçilir. Kaynak dosya bulunamazsa kapsam dışı arama yapılmaz. Ground Truth dosyaları doğrulama için ayrı tutulur; teknik erişim kontrolleri ve Permission Rules ayrıca değerlendirilir. Her bağımsız görevde yeni Session tercih edilir; kalıcı talimatlar ve Memory etkileri kontrol edilir.

## Learning Methodology

Eğitim kapsamında aşağıdaki öğrenme yaklaşımı kullanılmaktadır:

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

## Agentic Workflow

Eğitim boyunca AI Agent görevleri kontrollü bir çalışma yaklaşımı ile gerçekleştirilecektir.

```mermaid
flowchart TD
    A[Business Problem] --> B[Task Definition]
    B --> C[Context Gathering]
    C --> D[Plan Mode]
    D --> E{Human Approval}
    E -->|Approved| F[Manual Mode - Tool Execution]
    E -->|Revision Required| D
    F --> G[Independent Output Validation]
    G --> H{Validation Passed?}
    H -->|No| I[Feedback and Correction]
    I --> D
    H -->|Yes| J[Business Deliverable]
```

Bu yaklaşımın amacı, AI Agent tarafından gerçekleştirilen işlemlerin kullanıcı kontrolünde, güvenli ve doğrulanabilir olmasını sağlamaktır.

## Business Use Cases

Eğitim kapsamında aşağıdaki iş senaryoları ele alınabilir:

| Business Domain     | Use Case                          |
| ------------------- | --------------------------------- |
| Finance             | Invoice Processing                |
| Accounting          | Expense Analysis                  |
| Sales               | Sales Performance Reporting       |
| Human Resources     | Document Classification           |
| Procurement         | Supplier Quotation Comparison     |
| Logistics           | Shipment Data Consolidation       |
| Customer Service    | Customer Complaint Classification |
| Operations          | Document Processing               |
| Management          | KPI Reporting                     |
| Business Automation | Reusable Workflows                |
| Tool Development    | AI-Powered Business Applications  |

## Prerequisites

| Tool / Capability | Requirement |
| --- | --- |
| [Claude Desktop](https://claude.ai/download) — Code sekmesi | Required |
| Claude Code erişimli aktif abonelik | Required |
| Microsoft Excel veya uyumlu Spreadsheet | Required |
| Web Browser ve internet bağlantısı | Required |
| Yazılabilir Local Workspace, File Explorer, metin/PDF görüntüleyici | Required capabilities |
| Git for Windows | Recommended; normal Local Session için zorunlu değil |
| Python 3.10+ | Recommended — Python-free portability test pending |
| Claude Code CLI | Instructor / Optional |
| Visual Studio Code, GitHub Account | Optional |
| Node.js, MCP | Module-dependent; önceden doğrulanmış gereksinim |

Docker, WSL, Anaconda ve Anthropic API Key temel eğitim için gerekli değildir. Kurumsal cihazlarda IT onayı, hesap erişimi ve güvenlik politikaları önceden kontrol edilmelidir. Ayrıntılar: [Setup Guide](docs/setup-guide.md).

## Getting Started

### Step 01 — Prepare the Desktop Environment

[Setup Guide](docs/setup-guide.md) üzerinden Claude Desktop kurulumu, Code erişimi, Local Session, Plan / Manual seçenekleri ve Smoke Test tamamlanır. Terminal veya Git kurulumu temel katılımcı akışının şartı değildir.

### Step 02 — Download Training Materials

1. Repository ana sayfasını açın.
2. Code > Download ZIP seçeneğini kullanın.
3. ZIP dosyasını File Explorer ile ayıklayın ve kaynak arşivi olarak saklayın.
4. İlgili modülün README.md ve prompts.md dosyalarını ayrı olarak inceleyin.

GitHub hesabı veya Git kurulumu public materyalleri indirmek için zorunlu değildir. Git Clone, eğitmenin isteğe bağlı alternatifidir.

### Step 03 — Create a Clean Local Workspace

Repository dışında ilgili demo klasörünü File Explorer ile oluşturun. Kaynak dosyaları input altına kopyalayın; boş output klasörü hazırlayın. Referans cevapları çalışma kopyasına almayın.

### Step 04 — Start Claude Desktop Code

Code sekmesinde yeni Local Session başlatın. İlgili demo klasörünü seçin, uygun modeli ve Plan Mode'u kontrol edin. Planı incelemeden iş çıktısı oluşturulmasına onay vermeyin. Plan onaylanınca Manual üzerinden kontrollü uygulamaya geçin.

Module 01 materyalleri: [Module 01](modules/module-01/README.md). Modül talimatlarının Desktop uyumluluk revizyonu tamamlanmıştır. Revize akışın Clean Workspace Live Demo doğrulaması henüz gerçekleştirilmemiştir.

## Demo Execution Guidelines

1. İlgili README.md ve prompts.md dosyalarını Agent'a vermeden ayrı olarak inceleyin.
2. İş problemini, Business Rules ve Acceptance Criteria kapsamını anlayın.
3. File Explorer ile temiz Workspace, kaynak dosyalar ve boş output klasörünü kontrol edin.
4. Claude Desktop Code Local Session, model ve Permission Mode seçimini doğrulayın.
5. Karmaşık görevlerde Plan Mode ile planı inceleyin; gerekiyorsa revizyon isteyin.
6. Plan onayından sonra Manual Mode ile uygulamaya geçin; yalnızca kapsam içindeki işlemleri onaylayın.
7. Beklenmeyen erişim, paket kurulumu veya riskli işlemde durun ve eğitmene danışın.
8. Fiziksel çıktı dosyalarını File Explorer, Excel veya uygun görüntüleyici ile inceleyin.
9. Sonuçları Agent'dan ayrı olarak Acceptance Criteria ve Ground Truth ile karşılaştırın.
10. Hataları Feedback Loop ile düzeltin, tekrar doğrulayın ve test durumlarını kaydedin.

Katılımcılar Terminal komutu yazmaz. Agent'ın kullandığı kod ve Shell işlemleri izin ve güvenlik kapsamında değerlendirilir. Eğitmen gerektiğinde CLI kullanabilir.

## Security & Data Protection

Eğitim kapsamında aşağıdaki güvenlik prensipleri uygulanacaktır:

- Yalnızca sentetik veri setleri kullanılmalıdır.
- Gerçek müşteri verileri paylaşılmamalıdır.
- Personal Data ve Confidential Data kullanılmamalıdır.
- API Key, Password ve Credentials repository içerisinde saklanmamalıdır.
- Kaynak dosyalar korunmalı, önce/sonra bağımsız bütünlük kontrolü planlanmalıdır.
- Ground Truth ve cevap içeren dokümanlar Execution Workspace dışında tutulmalıdır.
- Plan Mode bir Sandbox değildir; Manual Mode her işlemin ayrı onaylanacağını garanti etmez. Bypass permissions kullanılmaz.
- Gereksiz Computer Use, browser integration, Remote Control, MCP ve ek klasör erişimleri etkinleştirilmemelidir.
- Gerçek Production Systems üzerinde işlem yapılmamalıdır.
- Yetkisiz dosya ve sistem işlemlerine izin verilmemelidir.
- Least Privilege Principle uygulanmalıdır.
- Riskli işlemler Human-in-the-Loop yaklaşımı ile değerlendirilmelidir.
- AI Agent tarafından üretilen sonuçlar bağımsız olarak doğrulanmalıdır.

## Output Validation

Bir görevin Claude Code tarafından tamamlanmış olması, üretilen sonucun doğru olduğu anlamına gelmez.

Her demo kapsamında uygun doğrulama kriterleri kullanılacaktır:

- Source File Integrity
- Record Count Validation
- Data Quality Validation
- Calculation Accuracy
- Business Rule Validation
- Deliverable Validation
- Acceptance Criteria
- Human Review

Agent'ın Self-Validation ve Cross-Validation sonuçları bağımsız kullanıcı doğrulamasının yerine geçmez. Excel ve referans sonuçlar ayrı kontrol edilir. Eğitmen gerekirse bağımsız SHA-256 baseline ve son değer alır; Agent'ın tek Hash iddiası veya Git Status tek başına kaynak bütünlüğünü ya da erişim sınırlarını kanıtlamaz.

## Repository Development Principles

- Dokümantasyon Türkçe hazırlanacaktır.
- Standart teknik terimler English olarak kullanılacaktır.
- Dosya ve klasör isimleri English olacaktır.
- Markdown içerikleri GitHub ve GitBook uyumlu olacaktır.
- Demo ve LAB çalışmaları kontrollü olarak geliştirilecektir.
- Kaynak veri setleri korunacaktır.
- Geçici çıktılar Version Control dışında tutulacaktır.
- Doğrulanmış referans çıktıları expected/ klasöründe paylaşılacak, Execution Workspace dışında tutulacaktır.
- Terminal komutları yalnızca eğitmen/isteğe bağlı teknik eklerde kullanılacaktır.
- Ek bağımlılıklar ve Desktop özellikleri gerçek katılımcı ortamında doğrulanacaktır.
- Her demo açık ve doğrulanabilir öğrenme hedefleri içerecektir.

## Repository Status

**Overall Release Status: In Development**

| Component | Status |
| --- | --- |
| Desktop-First architecture | Accepted as training design |
| Foundational documentation / Root README | Updated |
| Module 01 synthetic dataset and reference outputs | Prepared |
| Module 01 Desktop PoC | Completed with Findings |
| Module 01 README, demo instructions and prompts | Desktop revision completed |
| Module 01 PowerPoint | Desktop revision completed locally; repository distribution not included, live validation pending |
| Repository Consistency Audit | Completed with Findings — documentation remediation completed |
| Module 01 Desktop Acceptance Criteria | 25 defined; execution validation pending |
| Clean Workspace rerun / independent source integrity | Skipped — Not Validated (Module 01 Step 13; user decision) |
| Separate Claude Chat comparison | Skipped — Not Run (Module 01 Step 13) |
| Python-free portability and regression tests | Skipped — Not Tested (Module 01 Step 13) |
| Skills, MCP and Application Preview compatibility | Pending |
| Module 02 documentation, LAB 01, prompts and reference outputs | Prepared and committed |
| Module 02 instructor application guide | [Prepared and committed](modules/module-02/instructor/Claude_Code_M2_LAB01_Egitmen_Kilavuzu.md) |
| Module 02 PowerPoint | Prepared separately — 22 slides; not distributed in repository; live PowerPoint validation Not Run |
| Module 02 integration / static review | Completed — materials only; live LAB Not Run |
| Module 03 documentation, LAB 02, prompts and reference outputs | Prepared and committed |
| Module 03 instructor application guide | [Prepared and committed](modules/module-03/instructor/Claude_Code_M3_LAB02_Egitmen_Kilavuzu.md) |
| Module 03 PowerPoint | Prepared separately — 31 slides; not distributed in repository; native PowerPoint validation Not Run; final automated overflow retest timed out |
| Module 03 integration / static review | Completed — materials only; live LAB / Permission / Recovery Not Run |
| Module 04 documentation, LAB 03, prompts, reference outputs and evaluation template | Prepared and committed |
| Module 04 instructor application guide | [Prepared and committed](modules/module-04/instructor/Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md) |
| Module 04 PowerPoint | Prepared separately — 32 slides; not distributed in repository; render and automated overflow check passed in Step 07; native PowerPoint validation Not Run |
| Module 04 integration / static review | Completed — materials only; live model comparison and Usage measurement Not Run |
| Module 05 documentation, LAB 04, Business Brief, prompts, participant template, reference outputs and evaluation template | Prepared and committed |
| Module 05 instructor application guide | [Prepared and committed](modules/module-05/instructor/Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md) |
| Module 05 PowerPoint | Prepared separately — 35 slides; not distributed in repository; render and automated overflow check passed in Step 07; native PowerPoint validation Not Run |
| Module 05 integration / static review | Completed — materials only; live Prompt comparison and Feedback Loop Not Run |
| Modules 06–11 implementation and final release | Planned / In Development |

İlk Desktop PoC'de plan onayı ve çıktı üretimi gözlemlendi; raporlanan sayısal sonuçlar referans değerleriyle eşleşti. Ancak eğitim repository'si çalışma alanı olarak seçildiğinden Ground Truth izolasyonu doğrulanamadı. Bu çalışma bütün eğitimin Ready for Training olduğu anlamına gelmez. Release Gates için [Architecture Decisions](docs/decisions.md) incelenmelidir.

Module 01 Step 13 kapsamındaki kalan teknik doğrulamalar kullanıcı kararıyla eğitim geliştirmesine devam etmek için atlanmıştır. Bu karar mevcut Release Gates'i başarılı veya kapalı olarak işaretlemez; Module 01 PoC kaydı ve ayrıntılı kabul kriterleri korunur. Module 02–05 materyallerinin statik entegrasyonunun tamamlanması da canlı eğitim kabulü anlamına gelmez. Module 03 için AC-01–AC-14, teknik Permission Enforcement ve Checkpoint / Recovery canlı ortamda doğrulanmamıştır. Module 04 için AC-01–AC-14, eğitim hesabındaki model erişimi, iki bağımsız run ve gerçek Usage / Execution Time ölçümleri canlı ortamda doğrulanmamıştır. Module 04 sentetik fixture INVALID_REQUIRED_DATA koşulunu tetiklemez. Module 05 için AC-01–AC-12, CMP-01–CMP-03, FB-01–FB-03, gerçek model/Effort erişimi, Permission Enforcement, iki bağımsız run ve Feedback Loop canlı ortamda doğrulanmamıştır. Mevcut Module 05 fixture bütün veri kalitesi edge case'lerini kapsamaz.

Eğitim modülleri, Live Demo içerikleri, Hands-on LAB çalışmaları ve veri setleri aşamalı olarak eklenecektir.

## Official Resources

- [Claude Desktop Download](https://claude.ai/download)
- [Claude Code Desktop Quickstart](https://code.claude.com/docs/en/desktop-quickstart)
- [Claude Code Desktop Reference](https://code.claude.com/docs/en/desktop)
- [Claude Code Documentation](https://code.claude.com/docs)
- [Anthropic](https://www.anthropic.com/)
- [Claude](https://claude.ai/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [GitHub Documentation](https://docs.github.com/)

## Author

**Burak Yılmaz**

AI Engineer & Software Instructor

[GitHub Profile](https://github.com/Burakkylmz)
