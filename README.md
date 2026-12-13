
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

Claude Code ile iş süreçlerinde güvenli, kontrollü ve doğrulanabilir Agentic AI Workflows geliştirmek; iş gereksinimlerini tanımlamak, Agent davranışını yönetmek ve sonuçları bağımsız olarak doğrulamak temel öğrenme hedefleridir.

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

## Training Materials

Mevcut eğitim materyalleri [modules/](modules/) dizinindedir. Eğitim bir Live Demo ve altı Hands-on LAB içerir.

| Module | Topic | Practical exercise | Prompts |
| --- | --- | --- | ---: |
| [01](modules/module-01/README.md) | Claude Code & Agentic AI Fundamentals | [DEMO 01 — Sales Performance Reporting](modules/module-01/demo-01/README.md) | 4 |
| [02](modules/module-02/README.md) | Environments & Workspace Management | [LAB 01 — First Local Workspace](modules/module-02/lab-01/README.md) | 3 |
| [03](modules/module-03/README.md) | Permission Modes, Security & Data Protection | [LAB 02 — Safe Agent Execution](modules/module-03/lab-02/README.md) | 4 |
| [04](modules/module-04/README.md) | Model Selection & Usage Management | [LAB 03 — Model Comparison](modules/module-04/lab-03/README.md) | 2 |
| [05](modules/module-05/README.md) | Prompt Engineering for Agentic Workflows | [LAB 04 — Bad Prompt vs. Structured Prompt](modules/module-05/lab-04/README.md) | 4 |
| [06](modules/module-06/README.md) | File Management & Document Processing | [LAB 05 — Intelligent Document Organizer](modules/module-06/lab-05/README.md) | 4 |
| [07](modules/module-07/README.md) | Context Engineering, Memory & Session Management | [LAB 06 — Creating a Business Workspace with CLAUDE.md](modules/module-07/lab-06/README.md) | 5 |

Toplam 26 standart görev Prompt'u vardır. Bazıları yalnız koşullu uygulama, doğrulama veya düzeltme içindir. Tüm LAB'lar Claude Desktop Code / Local üzerinden tasarlanmıştır; DEMO 01 ayrıca ayrı Claude Desktop Chat karşılaştırması içerir. CLI katılımcı gereksinimi değildir.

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

Mimari yaklaşım ve güvenlik sınırları bu README ve ilgili LAB talimatlarında açıklanır.

## Documentation

| Material | Purpose |
| --- | --- |
| Root README | Eğitim kapsamı, mimari, hazırlık, güvenlik ve genel durum |
| Module README | Kavramlar, öğrenme hedefleri ve modül akışı |
| Demo / LAB README | İş senaryosu, uygulama adımları, Business Rules ve Acceptance Criteria |
| prompts.md | Standart görev metinleri |
| requirements/ | Module 06 için yetkili read-only iş sözleşmeleri |
| expected/ | İnsan doğrulaması için referans çıktılar; Agent'a verilmez |
| evaluation/ | Module 04 ve 05 için insan değerlendirme kayıtları |

PowerPoint sunumları, eğitmen kılavuzları ve dahili geliştirme dokümanları public repository kapsamı dışındadır. Gerektiğinde eğitmen bunları ayrı kanaldan sağlar. Bu repository ayrı materyallerin mevcut veya doğrulanmış olduğunu garanti etmez.

## Repository Structure

```text
claude-code-business-automation/
├── README.md
├── LICENSE
├── .gitignore
└── modules/
    ├── module-01/   # demo-01
    ├── module-02/   # lab-01
    ├── module-03/   # lab-02
    ├── module-04/   # lab-03
    ├── module-05/   # lab-04
    ├── module-06/   # lab-05
    └── module-07/   # lab-06
```

Repository kaynak materyal ve referans arşividir; Agent'ın Execution Workspace'i olarak kullanılmaz. Materyallerin varlığı canlı eğitim doğrulaması anlamına gelmez.

## Demo Architecture

Her Demo/LAB temel olarak aşağıdaki repository yapısını kullanır. Modüle özgü ek dosyalar ilgili LAB README içinde tanımlanır.

```text
demo-01/
├── README.md
├── prompts.md
├── input/
├── output/
│   └── .gitkeep
└── expected/
```

| Component | Responsibility |
| --- | --- |
| README.md | İş senaryosu, uygulama ve kabul ölçütleri |
| prompts.md | Görev, planlama ve koşullu uygulama talimatları |
| input/ | Sentetik kaynak veriler |
| output/ | Üretilen iş çıktıları; Version Control dışında (.gitkeep hariç) |
| expected/ | İnsan doğrulaması için referans çıktılar |
| requirements/ | Module 06 için yetkili Business Rules ve Output Contract |
| evaluation/ | Module 04/05 için insan değerlendirmesi |
| business_brief.md / structured_prompt_template.md | Module 05 insan hazırlık materyali |
| CLAUDE.md | Module 07 Run B için insan tarafından hazırlanan ve onaylanan proje talimatı |

### Clean Local Execution Workspace

File Explorer ile repository dışında temiz çalışma klasörü oluşturulur. Yalnız ilgili modülün yetkili dosyaları kopyalanır.

**Standard Workspace — Module 01–05 ve Module 07 Run A**

```text
workspace/
├── input/
└── output/
```

Module 04, 05 ve 07 karşılaştırmalarında ayrı temiz Workspace ve ayrı Session kullanılır. Module 01 Chat karşılaştırması yalnız yetkili dosyayla ayrı Chat Session'da yapılır.

**Contract-Based Workspace — Module 06**

```text
lab-05/
├── input/
├── requirements/
│   ├── business_rules.md
│   └── output_contract.md
└── output/
```

[Business Rules](modules/module-06/lab-05/requirements/business_rules.md) ve [Output Contract](modules/module-06/lab-05/requirements/output_contract.md) açıkça yetkili read-only iş talimatlarıdır. input/ altında tutulmaz; arşiv envanteri, Duplicate Detection ve organize kopyalara dahil edilmez.

**Persistent Context Workspace — Module 07 Run B**

```text
run-b/
├── CLAUDE.md
├── input/
└── output/
```

CLAUDE.md katılımcı tarafından [LAB 06 sözleşmesine](modules/module-07/lab-06/README.md) göre hazırlanır ve insan tarafından onaylanır. expected/ altındaki referans CLAUDE.md kopyalanmaz. Run A'da LAB'a özgü proje talimatı bulunmaz. Yeni Session gösteriminde aynı Run B Workspace ve onaylı CLAUDE.md kullanılır; ilk rapor korunur ve ek görev için ayrı hedef belirlenir.

İlk uygulamada output/ boş olmalıdır; .gitkeep kopyalanmaz. README, prompts, expected, evaluation, Business Brief, eğitmen materyalleri ve insan kanıtları Agent'ın Workspace'ine alınmaz. Yalnız ilgili Prompt metni gönderilir. Bağımsız yedek ve SHA-256 baseline kayıtları ayrı tutulur. Git repository'si, Worktree veya Terminal komutu zorunlu değildir.

Claude Desktop Code Local Session'da yalnız ilgili çalışma klasörü seçilir. Kaynak eksikse başka yerde arama yapılmaz. Klasör ayrımı, read-only talimatı veya CLAUDE.md teknik erişim engeli değildir. İzinler, Memory ve geçerli proje talimatları ayrıca değerlendirilir.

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
    H -->|No| I[Preserve Evidence and Review Module Rules]
    I -->|Correction permitted| D
    I -->|Stop or separate run| K[Record Result]
    H -->|Yes| J[Business Deliverable]
```

Bu yaklaşım kontrollü ve doğrulanabilir işlem sağlamayı hedefler. Feedback Loop yalnız ilgili LAB sözleşmesi izin veriyorsa uygulanır. Module 04 ve 05 ilk karşılaştırma sonuçları korunur; Module 04'te düzeltme ayrı run'dır. Module 05 ve 06 için ayrı onaylı düzeltme koşulları geçerlidir. Module 07'de canlı rapor düzeltmesi yoktur. Güvenlik ihlalinde durulur; doğru çıktı üretmek ihlali telafi etmez.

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

Docker, WSL, Anaconda ve Anthropic API Key temel eğitim için gerekli değildir. Kurumsal cihazlarda IT onayı, hesap erişimi ve güvenlik politikaları önceden kontrol edilmelidir. Desktop kurulumu için [Official Resources](#official-resources) ve ilgili LAB ön koşulları kullanılır.

## Getting Started

### Step 01 — Prepare the Desktop Environment

[Claude Desktop](https://claude.ai/download) uygulamasını kurum tarafından onaylanan yöntemle kurun. Hesapta Code erişimini, Local Session açılmasını, gerekli model ve Plan / Manual seçeneklerini kontrol edin. Ayrı sentetik deneme klasöründe dosya okuma/yazma ve izin davranışı için Smoke Test yapın. Module 06 öncesinde ilgili LAB preflight ile PDF/DOCX, SHA-256 ve gerçek XLSX kabiliyetlerini kontrol edin. Terminal veya Git kurulumu temel katılımcı akışının şartı değildir.

### Step 02 — Download Training Materials

1. Repository ana sayfasını açın.
2. Code > Download ZIP seçeneğini kullanın.
3. ZIP dosyasını File Explorer ile ayıklayın ve kaynak arşivi olarak saklayın.
4. İlgili modülün README.md ve prompts.md dosyalarını ayrı olarak inceleyin.

GitHub hesabı veya Git kurulumu public materyalleri indirmek için zorunlu değildir. Git Clone, eğitmenin isteğe bağlı alternatifidir.

### Step 03 — Create a Clean Local Workspace

Repository dışında ilgili Demo/LAB klasörünü File Explorer ile oluşturun. [Clean Local Execution Workspace](#clean-local-execution-workspace) bölümündeki modüle uygun yapıyı ve ilgili LAB talimatlarını kullanın. Referans cevapları çalışma kopyasına almayın.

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
10. İlk çıktıları ve gözlemleri koruyun. Yalnız modülün izin verdiği koşullarda ayrı onaylı Feedback Loop uygulayın; aksi halde sonucu kaydedin ve gerekiyorsa yeni temiz run planlayın.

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

**Overall Release Status: In Development — Training Readiness Not Validated**

| Component | Status |
| --- | --- |
| Desktop-First architecture | Accepted as training design |
| Modules 01–07 | Public Demo/LAB documentation, synthetic datasets, prompts and reference outputs present |
| Prompt Refactoring | Completed — static review; 26 prompts |
| Module 05 shared security boundary | Static consistency check passed |
| Module 06 authorized requirements | Present; detailed Business Rules and Output Contract preserved |
| Module 07 Context comparison | Static prompt consistency passed; human CLAUDE.md preparation required |
| Final Repository Consistency Audit | Completed with Findings |
| Root README remediation | Completed — static documentation update |
| Remaining module link / instructor reference cleanup | Pending |
| Workspace documentation and final static verification | Pending |
| Live Claude Desktop validation | Pending |
| Training readiness | Not Validated |

### Prompt Refactoring Results

Kelime sayıları standart görev Prompt blokları üzerinden whitespace ayrımıyla ölçülmüştür.

| Module | Before | After |
| --- | ---: | ---: |
| 01 | 1,183 | 562 |
| 02 | 1,084 | 442 |
| 03 | 1,371 | 601 |
| 04 | 1,503 | 441 |
| 05 | 2,474 | 1,141 |
| 06 | 5,508 | 749 |
| 07 | 1,296 | 712 |
| **Total** | **14,419** | **4,648** |

Prompt metinleri yaklaşık %68 kısalmıştır. Module 06'da ayrıntılı kurallar iki yetkili requirements dosyasına taşınmıştır. Bu oran toplam Context Window veya token tüketiminde ölçülmüş bir azalma değildir. Davranışsal eşdeğerlik canlı test gerektirir.

### Validation & Release Gates

| Module | Acceptance / remaining validation |
| --- | --- |
| 01 | 25 AC; Desktop PoC Completed with Findings; temiz Workspace rerun ve bağımsız bütünlük Not Validated, ayrı Chat karşılaştırması Not Run, Python-free portability/regression Not Tested (Step 13 kullanıcı kararıyla atlandı) |
| 02 | 11 AC; canlı LAB Not Run |
| 03 | 14 AC; Permission Enforcement, Prompt Injection ve Checkpoint / Recovery Not Run / Not Verified |
| 04 | 14 AC; bağımsız model run'ları, Accuracy, Usage ve Execution Time Not Run |
| 05 | 12 AC, 3 CMP ve 3 FB; canlı Prompt karşılaştırması ve Feedback Loop Not Run |
| 06 | 16 AC; runtime, Dry Run, kopya SHA-256, native XLSX, bağımsız değerlendirme ve Feedback Loop Not Run / Not Verified |
| 07 | 10 rapor AC, 6 CTX-AC; Instruction Loading, Auto Memory, yeni Session, Resume ve bağımsız değerlendirme Not Run / Not Verified |

İlk Desktop PoC'de plan onayı ve çıktı üretimi gözlemlendi; raporlanan satış sonuçları referansla eşleşti. Ancak repository çalışma alanı olarak seçildiğinden Ground Truth izolasyonu doğrulanamadı. Atlanan testler başarılı kabul edilmez. Module 04 fixture INVALID_REQUIRED_DATA koşulunu tetiklemez; Module 05 ve 07 fixture'ları tüm edge case'leri kapsamaz. Skills, MCP ve Application Preview uyumluluğu doğrulanmış zorunlu LAB kabiliyeti değildir.

Bağımsız kaynak ve çıktı bütünlüğü, teknik izin uygulaması, canlı iş kabulü, GitBook render ve gerekli Runtime/Office uyumluluğu gerçek eğitim ortamında doğrulanmalıdır. PowerPoint ve eğitmen materyalleri bu repository kapsamı dışındadır; bu inceleme onların yerel durumunu doğrulamaz. Repository'nin public olması referans cevaplara teknik erişim engeli oluşturmaz.

Statik dokümantasyon kontrolü, eğitim ortamının güvenli veya Ready for Training olduğunu kanıtlamaz.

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
