# Module 02 — Claude Code Environments & Workspace Management

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First.

## 1. Module Overview

Bu modül, iş profesyonellerinin Claude Code çalışma ortamını bağımsız olarak yönetebilmesini amaçlar. Module 01'de tanıtılan Model, Context, Tools ve Human-in-the-Loop kavramları, bu kez gerçek bir yerel çalışma klasörü ve uygulamalı bir görev üzerinden ele alınır.

Katılımcıların amacı yazılım geliştirmek değil; doğru çalışma ortamını seçmek, dosya ve klasörleri anlamak, Agent'a kontrollü bir görev vermek ve fiziksel çıktı dosyalarını incelemektir.

45 dakika; Theory + Hands-on LAB, Non-Developer Business Professionals. Birincil ortam Claude Desktop Code / Local.

## 2. Learning Objectives

| ID | Learning Outcome | Observable Activity |
| --- | --- | --- |
| LO-01 | Desktop, CLI ve Web ortamlarını karşılaştırabilir. | Uygun arayüzü açıklama |
| LO-02 | Local ve Cloud Execution farkını açıklayabilir. | İşlem ortamını tanımlama |
| LO-03 | File, Directory, Extension ve Path kavramlarını ayırt edebilir. | Kaynak dosyayı doğru yoldan bulma |
| LO-04 | Working Directory ve Workspace ilişkisini açıklayabilir. | Relative Path'i doğru yorumlama |
| LO-05 | File Explorer üzerinden bağımsız Local Workspace oluşturabilir. | input/output yapısını hazırlama |
| LO-06 | Claude Desktop Code Local Session başlatabilir. | Doğru ortam ve klasörü seçme |
| LO-07 | Agent'ın araç işlemlerinin amacını değerlendirebilir. | Plan ve izin isteğini inceleme |
| LO-08 | İş çıktılarını bağımsız olarak inceleyip Session'ı sonlandırabilir. | Markdown/CSV inceleme ve oturum yönetimi |

Ayrıca Chat, Cowork ve Code çalışma yaklaşımları, Model/Permission Mode seçicileri, temel troubleshooting ve ortam destekliyorsa Application Preview tanıtılır.

## 3. Prerequisites & Teaching Sequence

Module 01'deki Agentic AI, Tool Calling ve Human-in-the-Loop kavramlarının anlaşılması yeterlidir. Programlama, Terminal ve Git bilgisi gerekmez.

| Component | Requirement |
| --- | --- |
| Claude Desktop, Code erişimli hesap ve internet | Required |
| Local Session, Plan ve Manual seçenekleri | Required for planned LAB workflow |
| Windows File Explorer | Required |
| Notepad veya eşdeğer Text Editor | Required |
| Excel veya eşdeğer Spreadsheet uygulaması | CSV inceleme için gerekli |
| Web Browser | Training prerequisite |
| Git for Windows | Recommended / conditional; LAB görevi için zorunlu değil |
| Claude Code CLI | Instructor / Optional |
| Python, Node.js, yeni paketler | LAB tasarımında zorunlu bağımlılık değil |
| MCP, Git Worktree, API Key | Not required for this LAB |

Kurulum ve erişim için [Setup Guide](../../docs/setup-guide.md) incelenir. Katılımcının kendi bilgisayarındaki mevcut kurulum kullanılabilir. Ancak Code veya Local erişimi yoksa eğitmen desteklenen alternatifi değerlendirir; güvenlik kontrolleri aşılmaz.

LAB, düz metin ve CSV üretimi üzerine tasarlanmıştır. Belirli bir Runtime gerektirmemesi tasarım hedefidir; bütün cihazlarda çalıştığı henüz test edilmemiştir.

| Section | Topics | Planned Duration |
| --- | --- | ---: |
| 01 — Claude Code Environments | CLI, Desktop, Web, Chat, Cowork, Code, GUI, Local vs. Cloud | 8 dk |
| 02 — File System Fundamentals | File, Directory, Extension, Paths, Working Directory, File Explorer | 7 dk |
| 03 — Workspace Management | Local Workspace, Project Folder, Isolation, Input/Output | 5 dk |
| 04 — Claude Desktop Operations | Access, Session, Model, Permission, File Change Inspection, Preview, Troubleshooting | 5 dk |
| 05 — Hands-on LAB | First Local Workspace | 20 dk |
| **Total** | | **45 dk** |

Bu dağılım eğitmen için önerilen anlatım akışıdır. Müfredattaki konu kapsamı ve toplam süre korunur.

## 4. Core Concepts

### Claude Code Environments — CLI, Desktop & Web

Claude Code'un çalışma yüzeyi (Interface), kullanıcı ile Agent arasındaki etkileşim biçimini belirler. Aynı temel Agentic Loop farklı yüzeylerde çalışabilir; kullanılabilir araçlar, ortamlar ve izinler yüzeye, hesaba ve sürüme bağlıdır.

| Interface | Interaction | Training Role |
| --- | --- | --- |
| CLI | Terminal üzerinden metin ve komut tabanlı etkileşim | Eğitmen için isteğe bağlı teknik tanıtım |
| Desktop | Grafik arayüz, klasör ve oturum seçicileri | Birincil katılımcı ortamı |
| Web | Tarayıcı üzerinden Code oturumları; bulut ortamı seçenekleri | Kavramsal karşılaştırma / alternatif |

```mermaid
flowchart TD
    U[Business User] --> D[Desktop GUI]
    U --> C[CLI]
    U --> W[Web]
    D --> E[Claude Code Engine]
    C --> E
    W --> E
    E --> L[Local Execution]
    E --> R[Cloud Execution]
```

Diyagram kavramsaldır; her arayüzde her ortamın aynı biçimde kullanılabileceğini göstermez. Bu eğitimde Desktop Code ve Local birlikte kullanılır. Web üzerinden yerel bilgisayardaki bir klasöre otomatik olarak erişilebildiği varsayılmaz.

### Claude Desktop — Chat, Cowork & Code

| Surface | Primary Approach | Example |
| --- | --- | --- |
| Chat | Konuşma, soru-cevap, yüklenen içeriklerin analizi | Toplantı notlarını özetleme |
| Cowork | İş görevlerini Agentic Workflow ile ele alma | Bir belge çalışma akışını yürütme |
| Code | Workspace ve araç odaklı Agentic Workflow | Yerel dosyayı inceleyip Markdown ve CSV oluşturma |

Bu karşılaştırma eğitimde kullanılacak çalışma yaklaşımını açıklar; kesin bir yetenek sınırı tablosu değildir. Chat ve Cowork da mevcut araçlarına bağlı olarak işlem yapabilir ve dosya üretebilir. LAB 01 yalnızca Code sekmesinde yapılacaktır.

### GUI & CLI Awareness

**Graphical User Interface (GUI)**, kullanıcıların menü, düğme, klasör seçici ve görsel paneller aracılığıyla işlem yapabildiği arayüzdür. File Explorer ve Claude Desktop bu yaklaşımın örnekleridir.

**Command Line Interface (CLI)**, metin tabanlı komutlarla işlem yapılan arayüzdür. PowerShell ve Command Prompt, Windows üzerinde komut çalıştırılabilen ortamlardır. Claude Code CLI ise Agent ile Terminal üzerinden etkileşim sağlar.

| Operation | GUI Approach | CLI Awareness |
| --- | --- | --- |
| Klasör açma | File Explorer ile klasöre gitmek | Working Directory kavramı |
| Dosyaları görme | Dosya listesini incelemek | Dosya listeleme komutları |
| Agent ile çalışma | Desktop Code Prompt alanı | Claude Code CLI |

Katılımcıların komut ezberlemesi veya yazması beklenmez. Agent arka planda komut çalıştırabilir; kullanıcı komutun amacını, hedef dosyasını ve işlem etkisini değerlendirmelidir. Ayrıntılı komut kullanımı bu modülün kapsamı dışındadır.

### Local vs. Cloud Execution

Execution Environment, Agent'ın araç ve dosya işlemlerinin hangi ortamda yürütüldüğünü ifade eder.

| Dimension | Local Execution | Cloud Execution |
| --- | --- | --- |
| İşlem ortamı | Kullanıcının bilgisayarı | Uzak çalışma ortamı |
| Dosya erişimi | Yerel erişim ve izinler kapsamında | Uzak ortama sağlanan dosya ve bağlantılar kapsamında |
| Araçlar | Mevcut yerel araçlara bağlı | Uzak ortamın araçlarına bağlı |
| Eğitim tercihi | Birincil | Tanıtım seviyesinde |

Local Execution, Local Inference anlamına gelmez. Dosya işlemleri bilgisayarda gerçekleşse bile model hizmeti ile veri alışverişi olabilir. Yerel klasör seçmek, verilerin cihaz dışına çıkmadığını veya kurum politikalarına uygun olduğunu tek başına kanıtlamaz.

### File System Fundamentals

#### File, Directory & File Extension

| Concept | Description | Example |
| --- | --- | --- |
| File | Bilgi içeren dosya | `meeting_notes.txt` |
| Directory | Dosyaları ve alt klasörleri düzenleyen yapı | `input/` |
| File Extension | Dosya adının tür hakkında bilgi veren son bölümü | `.txt`, `.md`, `.csv` |
| File Name | Dosyayı bulunduğu klasörde tanımlayan ad | `action_items.csv` |

| Extension | Content | Suggested Inspection Tool |
| --- | --- | --- |
| `.txt` | Düz metin | Notepad |
| `.md` | Markdown biçimlendirmeli metin | Text Editor / Markdown Viewer |
| `.csv` | Ayırıcı ile düzenlenmiş tablo verisi | Excel / Spreadsheet |

Dosya uzantısını değiştirmek dosyanın içeriğini otomatik olarak başka bir formata dönüştürmez. Örneğin `.txt` uzantısını `.csv` yapmak tek başına doğru bir CSV yapısı oluşturmaz.

#### Windows File Explorer

Katılımcılar Dosya Gezgini (File Explorer) ile klasör oluşturma, dosya kopyalama, dosya uzantısını görüntüleme, adres çubuğundan konum kontrolü ve çıktı açma işlemlerini yapar. Windows sürümüne göre görünüm menüleri değişebilir. Dosya uzantıları gizliyse görüntüleme seçeneğinden açılır; `meeting_notes.txt.txt` gibi yanlış adlandırmalar kontrol edilir.

### Absolute Path, Relative Path & Working Directory

**Absolute Path**, bir dosyanın veya klasörün tam konumudur. Aşağıdaki yol örnektir; her katılımcının kullanıcı adı ve Belgeler konumu farklı olabilir.

```text
C:\Users\Example\Documents\Claude-Code-Training\module-02\lab-01\input\meeting_notes.txt
```

**Relative Path**, belirli bir başlangıç konumuna göre dosyayı ifade eder.

```text
input/meeting_notes.txt
```

**Working Directory**, bir işlemin göreli dosya yollarını yorumladığı başlangıç klasörüdür. LAB için `lab-01/` klasörü seçildiğinde `input/meeting_notes.txt` bu klasörün içindeki kaynak dosyayı ifade etmelidir. Agent alt klasörde işlem yapıyorsa ilgili komutun Working Directory değeri değişebilir; yolun doğru çözümlendiği kontrol edilir.

```mermaid
flowchart TD
    A[lab-01 - Project Folder] --> B[input]
    A --> C[output]
    B --> D[meeting_notes.txt]
    C --> E[meeting_summary.md]
    C --> F[action_items.csv]
```

Görevlerde kullanıcı adına bağlı tam yollar yerine, doğru seçilmiş Workspace'e göre Relative Path kullanmak daha taşınabilir bir yaklaşım sağlar.

### Local Workspace, Project Folder & Isolation

Local Workspace, belirli bir göreve ait kaynak ve çıktıların düzenlendiği yerel çalışma alanıdır. Project Folder, Desktop Code oturumunda seçilen başlangıç klasörüdür. Bu iki kavram LAB içinde aynı klasör üzerinden uygulanır.

| Directory | Responsibility |
| --- | --- |
| `input/` | Agent'ın işleyeceği sentetik kaynak dosyaları |
| `output/` | Agent tarafından oluşturulan iş çıktıları |
| Repository archive | Eğitim dokümanları, Prompt'lar ve eğitmen referansları; ayrı tutulur |

Project Folder seçerken tüm `Documents` klasörünü veya repository kökünü değil, ilgili LAB klasörünü seçin. Katılımcı kendi bilgisayarında uygun bir başka konum tercih edebilir.

Workspace Isolation, ilgisiz dosyaları ve referans cevapları görev bağlamının dışında tutmak için kullanılan bir çalışma düzenidir.

```mermaid
flowchart LR
    R[Training Repository] -->|Copy source only| W[Local Workspace]
    W --> I[input]
    W --> O[output]
    R --> G[Instructor Reference]
    O -->|Human review| V[Output Comparison]
    G --> V
```

Repository'deki `README.md`, `prompts.md`, `expected/` ve önceki sonuçlar çalışma klasörüne taşınmaz. Prompt metni gerektiğinde ayrı dokümandan kopyalanır. Klasör ayrımı teknik Sandbox değildir; mevcut kullanıcı ayarları, Permission Rules, bağlantılar ve işletim sistemi izinleri önemini korur.

### Claude Desktop Operations

#### Access & Installation Verification

Claude Desktop uygulamasını açın, hesabınıza giriş yapın ve Code sekmesinin erişilebilir olduğunu kontrol edin. Kurulum, hesap erişimi veya kurum politikası nedeniyle seçenekler kullanılamıyorsa [Setup Guide](../../docs/setup-guide.md) üzerinden ilerleyin. Bu modülün amacı ayrıntılı kurulum veya CLI konfigürasyonu değildir.

#### Session Configuration

| Selection | LAB Value |
| --- | --- |
| Surface | Code |
| Session | New Session |
| Environment | Local |
| Project Folder | Katılımcının `lab-01/` klasörü |
| Model | Erişilebilir uygun model; örneğin Sonnet |
| Initial Permission Mode | Plan |
| Execution Permission Mode | Manual, plan incelendikten sonra |

Arayüzde seçicilerin yeri ve adı sürüm ve hesap özelliklerine göre değişebilir. Git Worktree, SSH ve Cloud bu LAB için seçilmez. Trust uyarısı görünürse klasör ve mevcut ayarlar değerlendirilmeden onaylanmaz.

#### Session Management

- Yeni görev için yeni Session başlatın.
- Önceki bir Session açılırsa eski bağlam ve izin seçimlerini kontrol edin.
- Yeni Session'ın bütün kalıcı talimatları ve kullanıcı ayarlarını sıfırladığını varsaymayın.
- Görev bitiminde aktif Tool Call kalmadığını kontrol edin; gerekiyorsa Stop ile işlemi durdurun.
- Session listesinden başka oturuma geçebilir veya mevcut oturumu kapatabilirsiniz. Oturumu kapatmak çıktı dosyalarını otomatik olarak silmez.

#### Plan & Manual

Plan Mode'da amaç kaynak dosyayı incelemek ve önerilen adımları değerlendirmektir. İnceleme sırasında araç çağrıları yapılabilir; henüz iş çıktısı oluşturulmaz. Plan uygunsa Manual uygulamaya geçilir. Onay verilmesi sınırsız işlem izni anlamına gelmez; önceden tanımlı izinler nedeniyle her araç çağrısında ayrı pencere çıkmayabilir. Permission Modes ayrıntıları Module 03'te işlenecektir.

### File Change Inspection & Application Preview

Agent'ın başarı mesajı, doğru dosya içeriğini garanti etmez. File Explorer ile fiziksel çıktı dosyalarını, uzantıları ve kaynakla uyumu inceleyin; kaynak dosyayı yeniden kaydetmeyin. Uygulamaya özgü doğrulama adımları [LAB 01](lab-01/README.md) içinde yer alır.

Desktop file pane veya değişiklik görünümü erişilebiliyorsa görsel inceleme için kullanılabilir. **Application Preview**, uygun uygulamaların görsel olarak denenmesine yönelik bir özelliktir; her dosya türü için zorunlu görüntüleyici değildir. Bu LAB bir web uygulaması geliştirmez. Preview erişimi varsa eğitmen kavramsal olarak tanıtır; özellik mevcut değilse LAB normal dosya görüntüleyicileriyle devam eder.

## 5. Hands-on Practice — First Local Workspace

Bir operasyon ekibinin toplantısında alınan ham, sentetik notlar daha sonra okunabilir bir toplantı özeti ve aksiyon listesi haline getirilmek istenmektedir.

Katılımcı Claude Desktop Code ile kaynak notları inceletecek, uygulama planını değerlendirecek ve iki yerel çıktı üretecektir.

Katılımcı temiz Workspace hazırlayarak Plan → Human Approval → Manual akışında iki iş çıktısı üretir, doğrular ve Session'ı sonlandırır. İş kuralları, çıktı sözleşmesi, uygulama adımları, güvenlik sınırları ve kabul kriterleri LAB README'de tanımlanır.

- [LAB 01 Instructions](lab-01/README.md)
- [Execution Prompts](lab-01/prompts.md)
- [Source Dataset](lab-01/input/meeting_notes.txt)
- [Instructor Application Guide — contains reference answers](instructor/Claude_Code_M2_LAB01_Egitmen_Kilavuzu.md)

Eğitmen kılavuzu ve referans cevaplar Agent'ın Workspace'ine kopyalanmaz.

## 6. Scope & Next Module

| Topic | Treatment |
| --- | --- |
| Desktop, CLI, Web ve Local/Cloud | Core |
| Dosya yolları, File Explorer ve Workspace | Core |
| Local Session ve çıktı inceleme | Core |
| Application Preview | Conditional introduction |
| Advanced Terminal Commands | Out of scope |
| Permission Modes & Security | Temel farkındalık; Module 03'te ayrıntılı |
| Model Selection & Usage Management | Module 04 |
| Prompt Engineering | Module 05 |
| File Management & Document Processing | Module 06 |
| Context, Memory & Session detayları | Module 07 |
| Excel/CSV ileri veri işleme | Module 08 |
| Skills & MCP | Module 09 |
| Application Development | Module 10 |

[Module 03 — Permission Modes, Security & Data Protection](../module-03/README.md): Permission Modes, güvenlik sınırları, hassas veri, Human Approval ve riskli işlem yönetimi.

## 7. Key Takeaways

Doğru ortam seçimi, doğru dosya kapsamı ve bilinçli insan kontrolü güvenilir Agentic Workflow için birlikte gereklidir. Katılımcının Terminal komutu yazması şart değildir; Agent'ın gerçekleştirdiği işlemleri anlaması önemlidir. Çıktı dosyalarını incelemek, yalnızca Agent'ın başarı mesajını okumaktan farklıdır.

Workspace seçimi tek başına güvenlik sınırı değildir; Local Execution, Local Inference değildir. Yalnızca sentetik veri ve yetkili araçlarla çalışılır. Ayrıntılı güvenlik kuralları [Security Guidelines](../../docs/security-guidelines.md) içinde yer alır.

## 8. Material & Training Readiness

**Material Development: Completed — Step 09**  
**Training Readiness: Not Validated — Live LAB Not Run**

PowerPoint sunumu ayrı dağıtılır: `Claude_Code_Module_02_Environments_Workspace_Management.pptx` (22 slayt, Step 07); canlı PowerPoint doğrulaması Not Run. LAB materyalleri ve statik entegrasyon durumunun ayrıntıları [LAB 01 — Readiness](lab-01/README.md#10-related-resources--readiness) bölümündedir. Cihaz uyumluluğu, AC-01–AC-11 ve gerçek Permission/Tool davranışı doğrulanmış değildir. Module 01 PoC ve Release Gate kayıtları değiştirilmez.

## 9. Related Resources

### Repository Documentation

- [Repository Home](../../README.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Architecture Decisions](../../docs/decisions.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Module 01 — Claude Code & Agentic AI Fundamentals](../module-01/README.md)

### Official Documentation

- [Claude Code Overview](https://code.claude.com/docs/en/overview)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Claude Code Quickstart](https://code.claude.com/docs/en/quickstart)
- [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works)
- [Cloud Execution](https://code.claude.com/docs/en/claude-code-on-the-web)
- [Claude Code Permissions](https://code.claude.com/docs/en/permissions)
- [Troubleshooting](https://code.claude.com/docs/en/troubleshooting)
