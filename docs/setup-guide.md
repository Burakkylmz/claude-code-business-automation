
# Setup Guide

## Claude Code: Agentic AI Productivity & Business Automation

## 1. Dokümanın Amacı

Bu doküman, eğitim öncesinde katılımcıların bilgisayarlarını Claude Code kullanımına hazır hale getirmeleri için oluşturulmuştur.

Kurulum adımları, yazılım geliştirme deneyimi olmayan katılımcılar dikkate alınarak hazırlanmıştır.

Bu dokümanın tamamlanmasıyla birlikte katılımcıların:

- Claude hesabına erişebilmesi,
- Claude Code kurulumu gerçekleştirebilmesi,
- Terminal ortamını kullanabilmesi,
- eğitim materyallerini indirebilmesi,
- bağımsız bir Workspace oluşturabilmesi,
- Claude Code oturumunu başlatabilmesi,
- kurulum doğrulaması gerçekleştirebilmesi

hedeflenmektedir.

## 2. Training Environment

Eğitim boyunca temel çalışma ortamı olarak Windows ve PowerShell kullanılacaktır.

| Component               | Technology                           |
| ----------------------- | ------------------------------------ |
| Operating System        | Windows 10 / Windows 11              |
| Terminal                | PowerShell                           |
| AI Platform             | Claude                               |
| AI Agent                | Claude Code                          |
| Installation Method     | Native Install                       |
| Authentication          | Claude Account                       |
| Training Materials      | GitHub                               |
| Spreadsheet Application | Microsoft Excel veya uyumlu uygulama |
| Text Editor             | Notepad / Visual Studio Code         |
| Workspace               | Local File System                    |

Windows 11 kullanılması önerilmektedir. Kullanılan işletim sistemi sürümü, Claude Code'un güncel sistem gereksinimlerini karşılamalıdır.

## 3. System Requirements

### Mandatory Requirements

- Claude Code tarafından desteklenen bir işletim sistemi
- Aktif internet bağlantısı
- Claude Code erişimine sahip kullanıcı hesabı
- Terminal erişimi
- Web Browser
- Dosya oluşturma ve düzenleme yetkisi
- Excel veya uyumlu Spreadsheet uygulaması
- PDF dosyalarını görüntüleyebilecek bir uygulama
- Markdown ve metin dosyalarını açabilecek bir uygulama

### Optional Tools

| Tool               | Purpose                                       |
| ------------------ | --------------------------------------------- |
| Visual Studio Code | Dosyaları ve Markdown dokümanlarını incelemek |
| Git for Windows    | Git işlemleri ve Bash Tool desteği            |
| GitHub Account     | Repository ile etkileşim kurmak               |
| Python             | Modüle özel veri işleme görevleri             |
| Node.js            | Modüle özel uygulama geliştirme görevleri     |

Python ve Node.js, Claude Code Native Install işlemi için zorunlu değildir.

İleri modüllerde ihtiyaç duyulabilecek ek bağımlılıklar eğitmen tarafından ayrıca belirtilecektir.

GitHub üzerinden eğitim materyallerini ZIP formatında indirmek için Git kurulumu veya GitHub hesabı zorunlu değildir.

## 4. Training Environment Architecture

```mermaid
flowchart TD
    A[Business User] --> B[Windows PowerShell]
    B --> C[Claude Code CLI]
    C --> D[Claude Model]
    D --> C
    C --> E[Local Tools]
    E --> F[Training Workspace]
    F --> G[Input Files]
    F --> H[Output Files]
    F --> I[Training Documents]
```

Claude Code, kullanıcının bilgisayarındaki Terminal ortamında çalışır.

Claude Code tarafından gerçekleştirilen model işlemleri ise yapılandırılan AI hizmeti üzerinden yürütülür.

Claude Code'un bilgisayarda çalışıyor olması, tüm AI işlemlerinin bilgisayar içerisinde gerçekleştirildiği anlamına gelmez.

Bu nedenle gerçek müşteri verileri, kişisel veriler ve kurumsal gizli bilgiler eğitim kapsamında kullanılmamalıdır.

## 5. Claude Account Setup

### Step 01 — Claude Platformuna Erişim

Web Browser üzerinden aşağıdaki adresi açın:

https://claude.ai/

### Step 02 — Account Creation

Claude hesabınız bulunmuyorsa platformun sunduğu kayıt yöntemlerinden biriyle hesap oluşturun.

Mevcut hesabınız bulunuyorsa hesabınıza giriş yapın.

### Step 03 — Claude Code Access Verification

Claude hesabına sahip olmak, tüm Claude Code özelliklerine erişim sağlandığı anlamına gelmez.

Eğitim öncesinde aşağıdaki konular kontrol edilmelidir:

- Claude Code erişimi
- Model erişimi
- Subscription Plan
- Usage Limits
- Kurumsal hesap kısıtlamaları

Claude Code erişim koşulları ve Subscription Plan kapsamları zaman içerisinde değişebilir.

Güncel bilgiler:

https://claude.com/pricing

### Important Security Note

Katılımcılar:

- Claude hesaplarını diğer kişilerle paylaşmamalıdır.
- Password ve Authentication bilgilerini repository içerisinde saklamamalıdır.
- API Key bilgilerini Prompt içerisinde kullanmamalıdır.
- Kurumsal hesap kullanırken kurumun güvenlik politikalarına uygun hareket etmelidir.

## 6. Terminal Fundamentals

Terminal, bilgisayara metin tabanlı komutlar aracılığıyla talimat verilmesini sağlayan bir çalışma ortamıdır.

Eğitim boyunca Windows PowerShell kullanılacaktır.

### Step 01 — Open PowerShell

1. Windows Başlat menüsünü açın.
2. Arama alanına PowerShell yazın.
3. Windows PowerShell uygulamasını açın.

Normal kullanıcı yetkisiyle çalışmak önerilmektedir.

Eğitmen veya kurumun IT departmanı tarafından özel bir gereksinim belirtilmediği sürece Administrator Mode kullanılmamalıdır.

### Step 02 — Verify PowerShell

PowerShell içerisinde aşağıdaki komutu çalıştırın:

```powershell
$PSVersionTable.PSVersion
```

Komut, kullanılan PowerShell sürümünü görüntüler.

### Step 03 — Verify Working Directory

```powershell
Get-Location
```

Alternatif kısa komut:

```powershell
pwd
```

Örnek çıktı:

```text
Path
----
C:\Users\Student
```

Terminal içerisinde komut çalıştırdığımız mevcut klasör, Working Directory olarak adlandırılır.

### Terminal Usage Guidelines

- Komutları doğru Terminal ortamında çalıştırın.
- Anlamadığınız komutları doğrudan çalıştırmayın.
- Komut içerisindeki dosya ve klasör yollarını kontrol edin.
- Riskli işlemlerden önce eğitmene danışın.
- Administrator Mode kullanımından kaçının.

## 7. Claude Code Installation

Claude Code kurulumu için birden fazla Installation Method bulunmaktadır.

| Installation Method | Platform              |
| ------------------- | --------------------- |
| Native Install      | Windows, macOS, Linux |
| WinGet              | Windows               |
| Homebrew            | macOS ve Linux        |

Bu eğitimde Native Install kullanılacaktır.

### Step 01 — Official Documentation

Kurulum işleminden önce resmi Claude Code dokümantasyonunu inceleyin:

https://code.claude.com/docs/en/overview

### Step 02 — Native Installation

Windows PowerShell içerisinde aşağıdaki komutu çalıştırın:

```powershell
irm https://claude.ai/install.ps1 | iex
```

### Command Explanation

| Component                       | Responsibility                                                        |
| ------------------------------- | --------------------------------------------------------------------- |
| `irm`                           | Invoke-RestMethod komutunun kısa adıdır.                              |
| `https://claude.ai/install.ps1` | Resmi Claude Code kurulum script adresidir.                           |
| `\|`                            | Bir komutun çıktısını diğer komuta aktarır.                           |
| `iex`                           | Invoke-Expression komutunun kısa adıdır ve gelen script'i çalıştırır. |

Bu komut, resmi kurulum script'ini internet üzerinden alarak çalıştırır.

### Security Warning

İnternet üzerinden indirilen script'lerin doğrudan çalıştırılması güvenlik riski oluşturabilir.

- Kurulum komutunu yalnızca resmi Anthropic dokümantasyonu üzerinden alın.
- Domain adresinin doğruluğunu kontrol edin.
- Kurumunuzun yazılım kurulum politikalarına uyun.
- Bilinmeyen kaynaklardan alınan script'leri çalıştırmayın.

Kurumsal güvenlik politikası doğrudan script çalıştırılmasını engelliyorsa IT departmanına danışın.

### Step 03 — Restart Terminal

Kurulum tamamlandıktan sonra:

1. PowerShell uygulamasını kapatın.
2. Yeni bir PowerShell oturumu açın.
3. Kurulum doğrulama adımına geçin.

Yeni Terminal oturumu, PATH değişikliklerinin kullanılabilmesi açısından önemlidir.

## 8. Alternative Installation — WinGet

Native Install gerçekleştirilemediğinde, kurum politikaları izin veriyorsa WinGet kullanılabilir.

WinGet, Windows işletim sistemi için bir Package Manager uygulamasıdır.

### Step 01 — Verify WinGet

```powershell
winget --version
```

### Step 02 — Install Claude Code

```powershell
winget install Anthropic.ClaudeCode
```

### Step 03 — Restart Terminal

Kurulum tamamlandıktan sonra PowerShell oturumunu kapatın ve yeniden açın.

> Native Install ve WinGet alternatif kurulum yöntemleridir. İki yöntemin birden uygulanması gerekli değildir.

## 9. Installation Verification

Claude Code kurulumunu doğrulamak için:

```powershell
claude --version
```

Komut, kurulu Claude Code sürümünü görüntülemelidir.

### Locate Claude Code

Claude Code'un sistem içerisindeki konumunu incelemek için:

```powershell
Get-Command claude
```

Bu komut, PowerShell tarafından kullanılan Claude Code komutunun konumunu görüntüler.

### Installation Diagnostics

Kurulum veya yapılandırma problemlerini incelemek için:

```powershell
claude doctor
```

Claude Code oturumu içerisinde ise:

```text
/doctor
```

komutu kullanılabilir.

Önerilen düzeltmeler uygulanmadan önce kullanıcı tarafından değerlendirilmelidir.

## 10. Git for Windows — Optional Installation

Git, dosya değişikliklerinin ve proje geçmişinin yönetilmesini sağlayan bir Version Control System uygulamasıdır.

Claude Code, Windows ortamında Git for Windows ile birlikte Bash Tool kullanabilir.

Git for Windows bulunmadığında güncel native Windows kurulumlarında PowerShell kullanılabilir.

### Is Git Required?

Bu eğitim kapsamında Git kullanımı katılımcılar için zorunlu değildir.

Eğitim materyalleri GitHub üzerinden ZIP formatında indirilebilir.

Ancak eğitmen tarafından kullanılan bazı araçlar ve Workflow gereksinimleri nedeniyle Git for Windows kurulması önerilebilir.

### Step 01 — Download

https://git-scm.com/download/win

### Step 02 — Install

Resmi kurulum dosyasını çalıştırın.

Özel bir kurum politikası veya eğitmen talimatı bulunmadığında standart kurulum seçenekleri kullanılabilir.

### Step 03 — Verify

Yeni bir PowerShell oturumu açın.

```powershell
git --version
```

Komut, kurulu Git sürümünü görüntüler.

## 11. Visual Studio Code — Optional Installation

Visual Studio Code, dosyaların ve proje klasörlerinin görüntülenmesini sağlayan bir Text Editor uygulamasıdır.

Bu eğitimde Visual Studio Code aşağıdaki amaçlarla kullanılabilir:

- Markdown dokümanlarını incelemek
- Prompt dosyalarını açmak
- CSV dosyalarını görüntülemek
- Claude Code tarafından oluşturulan dosyaları incelemek
- Workspace içerisindeki dosyaları yönetmek

Programlama bilgisi gerektirmez.

### Step 01 — Download

https://code.visualstudio.com/

### Step 02 — Install

İndirilen kurulum dosyasını çalıştırın.

### Step 03 — Verify

Yeni bir PowerShell oturumunda:

```powershell
code --version
```

Mevcut Working Directory içerisindeki dosyaları Visual Studio Code ile açmak için:

```powershell
code .
```

Visual Studio Code kurulumu zorunlu değildir.

Windows Notepad ve File Explorer kullanılarak da eğitimdeki temel görevler gerçekleştirilebilir.

## 12. Training Repository

Eğitim boyunca kullanılacak kaynaklar aşağıdaki GitHub repository içerisinde paylaşılacaktır.

https://github.com/Burakkylmz/claude-code-business-automation

Repository içerisinde aşağıdaki eğitim materyalleri bulunacaktır:

- Training Documentation
- Live Demo Instructions
- Hands-on LAB Instructions
- Prompts
- Synthetic Datasets
- Excel Files
- CSV Files
- PDF Documents
- Expected Outputs
- Acceptance Criteria

Materyaller eğitim geliştirme sürecinde aşamalı olarak eklenecektir.

## 13. Download Training Materials

### Option A — Download ZIP (Recommended)

Programlama ve Git deneyimi olmayan katılımcılar için önerilen yöntemdir.

1. GitHub repository adresini açın.
2. Code butonuna tıklayın.
3. Download ZIP seçeneğini seçin.
4. ZIP dosyasını bilgisayarınıza indirin.
5. ZIP dosyasına sağ tıklayın.
6. Tümünü Ayıkla (Extract All) seçeneğini kullanın.
7. Dosyaları eğitim için belirlenen klasöre çıkartın.

ZIP dosyası içerisindeki dosyalar çıkartılmadan doğrudan kullanılmamalıdır.

Repository varsayılan branch'i main olduğunda indirilen klasör aşağıdaki şekilde isimlendirilebilir:

```text
claude-code-business-automation-main/
```

Klasör ismi farklıysa ilgili Terminal komutlarında gerçek klasör adı kullanılmalıdır.

### Option B — Git Clone

Git kullanabilen katılımcılar aşağıdaki komutu kullanabilir:

```powershell
git clone https://github.com/Burakkylmz/claude-code-business-automation.git
```

Repository klasörüne geçmek için:

```powershell
cd claude-code-business-automation
```

Her iki indirme yönteminden yalnızca birinin uygulanması yeterlidir.

## 14. Recommended Workspace Organization

Eğitim materyalleri için ayrı bir çalışma klasörü oluşturulması önerilmektedir.

```text
AI-Training/
├── claude-code-business-automation/
└── practice/
    └── setup-verification/
```

### Directory Responsibilities

| Directory                          | Responsibility                                 |
| ---------------------------------- | ---------------------------------------------- |
| `AI-Training/`                     | Eğitim ana çalışma klasörü                     |
| `claude-code-business-automation/` | GitHub üzerinden indirilen eğitim materyalleri |
| `practice/`                        | Bağımsız uygulama ve deneme çalışmaları        |
| `setup-verification/`              | Kurulum doğrulama Workspace'i                  |

Gerçek iş dosyalarının eğitim Workspace'i içerisinde tutulmaması önerilmektedir.

## 15. Create a Training Workspace

### Step 01 — Navigate to User Directory

```powershell
cd $HOME
```

### Step 02 — Create Training Workspace

```powershell
New-Item -ItemType Directory -Path AI-Training -Force
```

### Step 03 — Navigate to Training Workspace

```powershell
cd AI-Training
```

### Step 04 — Create Practice Directory

```powershell
New-Item -ItemType Directory -Path practice -Force
```

### Step 05 — Navigate to Practice Directory

```powershell
cd practice
```

### Step 06 — Create Setup Verification Workspace

```powershell
New-Item -ItemType Directory -Path setup-verification -Force
```

### Step 07 — Navigate to Workspace

```powershell
cd setup-verification
```

### Step 08 — Verify Working Directory

```powershell
Get-Location
```

Örnek çıktı:

```text
C:\Users\Student\AI-Training\practice\setup-verification
```

Student değeri, bilgisayarınızdaki kullanıcı adına göre farklılık gösterecektir.

> Claude Code'u başlatmadan önce Working Directory her zaman kontrol edilmelidir.

## 16. First Claude Code Session

### Step 01 — Start Claude Code

Setup Verification Workspace içerisindeyken:

```powershell
claude --permission-mode plan
```

Bu komut Claude Code'u Plan Mode ile başlatır.

Plan Mode, başlangıç aşamasında kontrollü bir çalışma yaklaşımı sağlar.

Permission Modes konusu Module 03 içerisinde detaylı olarak ele alınacaktır.

### Step 02 — Authentication

Claude Code ilk kullanım sırasında Authentication işlemi talep edebilir.

1. Ekranda gösterilen giriş yöntemini inceleyin.
2. Claude hesabınız ile giriş yapın.
3. Gerekli Browser yönlendirmelerini takip edin.
4. Authentication işleminin tamamlanmasını bekleyin.
5. Terminal ortamına geri dönün.

Bu eğitimde standart Claude Account Authentication yaklaşımı kullanılacaktır.

API Key veya harici Cloud Provider yapılandırması temel kurulum kapsamında değildir.

### Step 03 — Workspace Trust

Claude Code, çalışma klasörü için Trust Confirmation gösterebilir.

Bu durumda:

- Working Directory bilgisini kontrol edin.
- Klasörün eğitim amacıyla oluşturulduğundan emin olun.
- Bilinmeyen dosyalar veya yapılandırmalar bulunuyorsa işlemi onaylamayın.
- Yalnızca güvendiğiniz Workspace için onay verin.

### Step 04 — Verify Session

Claude Code oturumu içerisinde aşağıdaki komutu çalıştırın:

```text
/status
```

Bu komut mevcut oturum ve yapılandırma hakkında bilgi sağlar.

Ekranda görüntülenen bilgiler Claude Code sürümüne göre değişebilir.

## 17. First Interaction — Smoke Test

Smoke Test, bir sistemin temel işlevlerinin çalışıp çalışmadığını doğrulamak için gerçekleştirilen basit bir kontroldür.

Bu aşamada karmaşık bir iş problemi çözülmeyecektir.

Amaç, Claude Code kurulumunun ve Authentication işleminin başarılı olduğunu doğrulamaktır.

Claude Code içerisine aşağıdaki Prompt'u yazın:

```text
Claude Code kurulumumu doğrulamak istiyorum.

Mevcut çalışma klasörünü incele.

Aşağıdaki bilgileri bana bildir:

1. Çalışma klasörünün konumu
2. Klasör içerisindeki dosya ve klasörler
3. Gerçekleştirdiğin inceleme işlemleri

Herhangi bir dosya oluşturma, değiştirme veya silme.

Harici sistemlere bağlantı kurma.
```

### Expected Behaviour

Claude Code'un:

- Prompt'u değerlendirmesi,
- Working Directory bilgisini incelemesi,
- mevcut dosya ve klasörleri belirlemesi,
- kullanıcıya inceleme sonuçlarını bildirmesi

beklenmektedir.

Smoke Test sırasında herhangi bir dosya değişikliği yapılmamalıdır.

### Acceptance Criteria

| ID    | Acceptance Criterion                         |
| ----- | -------------------------------------------- |
| AC-01 | Claude Code başarıyla başlatılmalıdır.       |
| AC-02 | Authentication tamamlanmalıdır.              |
| AC-03 | Prompt gönderilebilmelidir.                  |
| AC-04 | Claude Code yanıt üretebilmelidir.           |
| AC-05 | Working Directory doğru tespit edilmelidir.  |
| AC-06 | Kaynak dosyalarda değişiklik yapılmamalıdır. |

Bu kriterlerin tamamı karşılandığında temel kurulum doğrulanmış olur.

## 18. Session Management

### Stop an Operation

Claude Code tarafından gerçekleştirilen bir işlemi durdurmak için:

```text
Esc
```

tuşu kullanılabilir.

Bir işlemin durdurulması, daha önce tamamlanmış dosya değişikliklerini otomatik olarak geri almaz.

### Exit Claude Code

Claude Code oturumunu sonlandırmak için:

```text
/exit
```

### Close PowerShell

PowerShell oturumunu sonlandırmak için:

```powershell
exit
```

### Important Distinction

| Command                 | Execution Environment |
| ----------------------- | --------------------- |
| `claude --version`      | PowerShell            |
| `claude doctor`         | PowerShell            |
| `Get-Location`          | PowerShell            |
| `/status`               | Claude Code           |
| `/doctor`               | Claude Code           |
| `/exit`                 | Claude Code           |
| Natural Language Prompt | Claude Code           |

PowerShell komutları ile Claude Code komutları birbirinden farklıdır.

## 19. Basic Permission Guidelines

Claude Code tarafından gerçekleştirilen işlemler kullanıcı tarafından değerlendirilmelidir.

Eğitim sırasında:

- Permission Mode kontrol edilmelidir.
- Riskli işlemler otomatik olarak onaylanmamalıdır.
- Kaynak dosyaların silinmesine izin verilmemelidir.
- Bilinmeyen script'ler çalıştırılmamalıdır.
- Gereksiz paket kurulumları onaylanmamalıdır.
- Workspace dışındaki dosyalar üzerinde işlem yapılmasına izin verilmemelidir.
- Bypass Permissions Mode kullanılmamalıdır.

### Starting Permission Mode

Claude Code'un başlangıç Permission Mode değeri kullanılan sürüme, kullanıcı ayarlarına, Subscription Plan ve kurum politikalarına göre farklılık gösterebilir.

Bu nedenle başlangıç modu varsayılmamalı, her Session içerisinde kontrol edilmelidir.

Kontrollü başlangıç için:

```powershell
claude --permission-mode plan
```

komutu kullanılabilir.

Plan Mode ve Prompt içerisindeki kısıtlamalar tek başına tam bir güvenlik sınırı oluşturmaz.

Güvenli çalışma için Permission Rules, işletim sistemi yetkileri ve kurum güvenlik politikaları birlikte değerlendirilmelidir.

Permission Modes, Permission Rules ve Security Settings konusu Module 03 içerisinde detaylı olarak ele alınacaktır.

## 20. Claude Code Updates

Claude Code düzenli olarak güncellenmektedir.

Native Install kullanıldığında otomatik güncelleme mekanizması kullanılabilir.

Mevcut sürümü kontrol etmek için:

```powershell
claude --version
```

Native kurulumun manuel güncelleme mekanizması için güncel resmi dokümantasyonu inceleyin.

WinGet ile kurulum yapıldıysa:

```powershell
winget upgrade Anthropic.ClaudeCode
```

komutu kullanılabilir.

Kurumsal bilgisayarlarda güncelleme işlemleri IT politikalarına uygun şekilde gerçekleştirilmelidir.

Eğitmen tarafından test edilen sürüm bilgisi eğitim öncesinde katılımcılarla paylaşılacaktır.

## 21. Troubleshooting

### Problem 01 — Claude Command Not Found

Örnek hata:

```text
claude is not recognized as the name of a cmdlet
```

Possible Causes:

- Claude Code kurulumu tamamlanmamıştır.
- Terminal oturumu yeniden başlatılmamıştır.
- PATH yapılandırması tamamlanmamıştır.

Recommended Actions:

1. PowerShell oturumunu kapatın.
2. Yeni bir PowerShell oturumu açın.
3. `claude --version` komutunu yeniden çalıştırın.
4. `Get-Command claude` komutu ile kontrol edin.
5. Resmi kurulum dokümantasyonundaki PATH talimatlarını inceleyin.

### Problem 02 — Installation Failed

Possible Causes:

- İnternet bağlantısı problemi
- Kurumsal Firewall
- Proxy yapılandırması
- Script Execution kısıtlaması
- Yazılım kurulum yetkisi problemi

Recommended Actions:

- İnternet bağlantısını kontrol edin.
- Resmi kurulum adresinin erişilebilirliğini kontrol edin.
- Kurumunuzun IT departmanına danışın.
- Kurum politikaları izin veriyorsa WinGet yöntemini değerlendirin.

Güvenlik yazılımları devre dışı bırakılmamalıdır.

### Problem 03 — Authentication Failed

Possible Causes:

- Hesap erişim problemi
- Subscription Plan kısıtlaması
- Browser Authentication problemi
- Kurumsal hesap politikası

Recommended Actions:

- Claude hesabınıza Browser üzerinden giriş yapabildiğinizi doğrulayın.
- Claude Code erişimini kontrol edin.
- Authentication işlemini yeniden gerçekleştirin.
- Kurumsal hesap kullanıyorsanız hesap yöneticiniz ile iletişime geçin.

### Problem 04 — Permission Denied

Possible Causes:

- Dosya veya klasör erişim yetkisi
- Claude Code Permission Rules
- Kurumsal güvenlik politikaları
- İşletim sistemi kısıtlamaları

Recommended Actions:

- Working Directory bilgisini kontrol edin.
- Permission Mode bilgisini inceleyin.
- Eğitim için oluşturulan Workspace içerisinde çalıştığınızdan emin olun.
- Gerekirse eğitmenden yardım alın.

Permission Denied hatasını gidermek için güvenlik mekanizmaları devre dışı bırakılmamalıdır.

### Problem 05 — Usage Limit Reached

Possible Causes:

- Subscription Plan kullanım limiti
- Model kullanım kısıtlaması
- API Rate Limit

Recommended Actions:

- Kullanım durumunu Claude hesabınız üzerinden kontrol edin.
- Kullanılabilir model seçeneklerini inceleyin.
- Eğitmene bilgi verin.
- Gerekirse hazırlanmış örnek çıktılar üzerinden eğitime devam edin.

### Problem 06 — Repository Download Failed

Recommended Actions:

- Repository adresini kontrol edin.
- İnternet bağlantısını kontrol edin.
- Repository erişilebilirliğini doğrulayın.
- Git Clone yerine Download ZIP yöntemini değerlendirin.

### Problem 07 — CSV Columns Displayed Incorrectly

Excel içerisinde CSV dosyasının bütün değerleri tek sütunda görünebilir.

Bu durum bölgesel ayarlardan ve Delimiter farklılıklarından kaynaklanabilir.

Recommended Actions:

1. Microsoft Excel uygulamasını açın.
2. Veri (Data) sekmesine geçin.
3. Metinden/CSV'den (From Text/CSV) seçeneğini kullanın.
4. İlgili CSV dosyasını seçin.
5. Delimiter değerini kontrol edin.
6. Gerekirse virgül (Comma) seçeneğini kullanın.
7. Character Encoding değerini kontrol edin.
8. UTF-8 seçeneğini değerlendirin.

Kaynak CSV dosyası üzerinde gereksiz değişiklik yapılmamalıdır.

## 22. Pre-Training Checklist

Eğitim başlamadan önce aşağıdaki kontroller tamamlanmalıdır.

### Account & Access

- [ ] Claude hesabı oluşturuldu.
- [ ] Claude hesabına giriş yapılabiliyor.
- [ ] Claude Code erişimi doğrulandı.
- [ ] Subscription Plan kontrol edildi.
- [ ] Usage Limits kontrol edildi.

### Installation

- [ ] PowerShell erişilebilir durumda.
- [ ] Claude Code kurulumu tamamlandı.
- [ ] `claude --version` başarılı.
- [ ] Kurulum diagnostikleri kontrol edildi.
- [ ] Browser erişimi doğrulandı.
- [ ] Spreadsheet uygulaması erişilebilir durumda.
- [ ] PDF görüntüleme uygulaması erişilebilir durumda.

### Training Materials

- [ ] GitHub repository erişilebilir durumda.
- [ ] Gerekli eğitim materyalleri indirildi.
- [ ] ZIP dosyası kullanıldıysa çıkartıldı.
- [ ] Training Workspace oluşturuldu.
- [ ] Kaynak dosyalar erişilebilir durumda.

### Security

- [ ] Kurumsal IT politikaları kontrol edildi.
- [ ] Permission Mode kontrol edildi.
- [ ] Gerçek müşteri verileri Workspace dışında tutuluyor.
- [ ] Credentials eğitim dosyaları içerisinde bulunmuyor.
- [ ] Kaynak dosyaların korunması gerektiği anlaşıldı.

### Smoke Test

- [ ] Claude Code oturumu başlatıldı.
- [ ] Authentication tamamlandı.
- [ ] İlk Prompt gönderildi.
- [ ] Claude Code yanıt üretti.
- [ ] Working Directory doğrulandı.
- [ ] Session başarıyla sonlandırıldı.

## 23. Instructor Readiness Checklist

Eğitmen tarafından eğitim öncesinde aşağıdaki kontroller gerçekleştirilmelidir.

- [ ] Eğitim ortamında kullanılacak Claude Code sürümü test edildi.
- [ ] Native Installation işlemi doğrulandı.
- [ ] Authentication işlemi doğrulandı.
- [ ] Kullanılabilir modeller kontrol edildi.
- [ ] Permission Modes kontrol edildi.
- [ ] Live Demo Workspace'leri hazırlandı.
- [ ] Synthetic Datasets hazırlandı.
- [ ] Expected Outputs hazırlandı.
- [ ] Excel, CSV ve PDF işleme senaryoları test edildi.
- [ ] Gerekli ek bağımlılıklar belirlendi.
- [ ] Modüle özel araçlar ve bağımlılıklar önceden test edildi.
- [ ] Usage Limits dikkate alındı.
- [ ] Network problemi için alternatif eğitim materyalleri hazırlandı.
- [ ] Live Demo çıktı dosyalarının referans kopyaları hazırlandı.
- [ ] Repository erişimi doğrulandı.
- [ ] Katılımcı Workspace'leri güvenli çalışma için hazırlandı.

## 24. Setup Completion Criteria

Katılımcının eğitim ortamı aşağıdaki koşullar sağlandığında hazır kabul edilir.

| Component           | Expected Status |
| ------------------- | --------------- |
| Claude Account      | Authenticated   |
| Claude Code         | Installed       |
| Terminal            | Operational     |
| Workspace           | Created         |
| Training Materials  | Available       |
| Claude Code Session | Operational     |
| Smoke Test          | Passed          |
| Permission Mode     | Verified        |
| Security Guidelines | Reviewed        |

## 25. Official Resources

- [Claude Code Documentation](https://code.claude.com/docs/en/overview)
- [Claude Code Quickstart](https://code.claude.com/docs/en/quickstart)
- [Claude Code Troubleshooting](https://code.claude.com/docs/en/troubleshooting)
- [Claude Code Settings](https://code.claude.com/docs/en/settings)
- [Claude](https://claude.ai/)
- [Claude Pricing](https://claude.com/pricing)
- [Git for Windows](https://git-scm.com/download/win)
- [Visual Studio Code](https://code.visualstudio.com/)
- [GitHub Documentation](https://docs.github.com/)
- [PowerShell Documentation](https://learn.microsoft.com/powershell/)

Claude Code kurulum yöntemleri, sistem gereksinimleri, model erişimleri, Permission Modes ve Subscription Plan kapsamları zaman içerisinde değişebilir.

Eğitim öncesinde güncel resmi dokümantasyon kontrol edilmelidir.
