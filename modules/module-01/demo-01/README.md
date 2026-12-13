# Demo 01 — Sales Performance Reporting

> Module 01 — Claude Code & Agentic AI Fundamentals
>
> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Terminal veya Git komutu yazmaz; eğitmen gerektiğinde teknik doğrulama için CLI kullanabilir.

## 1. Demo Overview & Business Scenario

Bu Live Demo, aynı iş probleminin Claude Chat ve Claude Code kullanılarak iki farklı çalışma yaklaşımı ile çözülmesini göstermek amacıyla hazırlanmıştır.

Demo kapsamında sentetik satış verileri analiz edilecek, veri kalitesi problemleri belirlenecek, bölgesel satış performansı hesaplanacak ve doğrulanabilir iş çıktıları oluşturulacaktır.

Temel amaç, Claude Chat ve Claude Code arasında bir ürün üstünlüğü değerlendirmesi yapmak değildir.

Amaç, Conversational Interaction ve Agentic Workflow arasındaki çalışma farklılıklarını gerçekçi bir iş senaryosu üzerinden göstermektir.

Instructor-led, Beginner, Sales & Operations; programlama gerektirmez. CSV kaynak, CSV ve Markdown çıktı kullanılır. Status: In Development.

Bir şirketin satış departmanı İstanbul, Ankara ve İzmir bölgelerinden gelen satış kayıtlarını düzenli olarak analiz etmektedir.

Satış kayıtları merkezi bir CSV dosyasında saklanmaktadır.

Satış yöneticileri, bölgesel satış performansını değerlendirmek ve veri kalitesi problemlerini belirlemek amacıyla düzenli yönetim raporlarına ihtiyaç duymaktadır.

Manuel süreç: veri inceleme → geçerli/geçersiz kayıt ayrımı → toplam ve bölgesel satış hesaplama → raporlama → insan kontrolü. Tekrar eden iş, hesaplama hatası, eksik kayıt, standart dışı rapor ve kişiye bağımlılık riskleri bulunur.

### Learning Objectives

| ID     | Learning Objective                                                |
| ------ | ----------------------------------------------------------------- |
| DLO-01 | Claude Chat ve Claude Code çalışma yaklaşımlarını karşılaştırmak. |
| DLO-02 | Prompt, Model, Context ve Output ilişkisini anlamak.              |
| DLO-03 | Claude Code Workspace kullanımını gözlemlemek.                    |
| DLO-04 | Context Gathering işlemlerini gözlemlemek.                        |
| DLO-05 | Task Planning yaklaşımını anlamak.                                |
| DLO-06 | Tool Calling mekanizmasını gözlemlemek.                           |
| DLO-07 | Agentic Loop çalışma mantığını anlamak.                           |
| DLO-08 | Human-in-the-Loop yaklaşımını gözlemlemek.                        |
| DLO-09 | AI Agent tarafından dosya oluşturulmasını gözlemlemek.            |
| DLO-10 | AI-generated sonuçların bağımsız olarak doğrulanmasını anlamak.   |

Bu demo kapsamında katılımcıların programlama dili kullanması veya Claude Code tarafından oluşturulan kodları satır satır incelemesi beklenmemektedir.

## 2. Prerequisites & Execution Workspace

| Component | Requirement |
| --- | --- |
| Claude Desktop — Chat / Code | Required |
| Claude Code erişimli hesap ve internet | Required |
| Local Session / Plan / Manual | Verified before demo |
| File Explorer, Browser, Excel veya eşdeğer araç | Required |
| Notepad veya uygun Markdown viewer | Required capability |
| Python 3.10+ | Recommended — PoC used it; Python-free test pending |
| Git for Windows | Recommended; normal Local Session için zorunlu değil |
| Claude Code CLI / PowerShell | Instructor / optional; Agent mevcut Shell kullanabilir |
| Node.js, MCP, CLAUDE.md, Git Worktree | Not required |

[Desktop Preparation](../../../README.md#getting-started) ve [Training Architecture](../../../README.md#training-architecture) temel referanstır. Araç eksikse izinsiz paket/yazılım kurulumu yapılmaz; eğitmen doğrulanmış alternatif belirler.

### Repository Directory

Demo materyalleri repository içerisinde aşağıdaki arşiv yapısında tutulacaktır; Agent bu klasörde çalıştırılmaz.

```text
demo-01/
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

### Clean Execution Workspace

```text
module-01-live-demo/
├── input/
│   └── sales.csv
└── output/
```

Execution Workspace repository dışında oluşturulur. Yalnızca input/sales.csv ve başlangıçta boş output/ bulunur; expected/, cevap içeren README, prompts.md ve önceki sonuçlar kopyalanmaz. Desktop Code Local Session'da bu klasör seçilir; kaynak bulunmazsa Agent başka konumda arama yapmadan durur.

```mermaid
flowchart LR
    A[Repository Input] --> B[Execution Workspace]
    B --> C[Claude Code]
    C --> D[Generated Outputs]
    E[Ground Truth] --> F[Independent Validation]
    D --> F
```

Bu ayrım Ground Truth Leakage riskini azaltmak amacıyla kullanılmaktadır.

Claude Code'un referans sonuçları kopyalamak yerine kaynak verilerden hesaplamaları gerçekleştirmesi beklenmektedir.

Ayrı Workspace kullanımı tek başına teknik erişim kontrolü sağlamaz.

Referanslar seçili Workspace dışında tutulur, teknik izinler ayrıca değerlendirilir; public repository ve harici erişim riskleri gözden geçirilir. Prompt yasağı tek başına erişim engeli değildir.

Repository içindeki output/.gitkeep yalnızca arşiv yapısını korur; üretilen çalışma çıktıları Version Control dışında tutulur. Önceki çıktıların silinmesi gerekmez; her çalışmada temiz Workspace ve yeni Chat/Code oturumları kullanılır.

## 3. Input Dataset & Data Quality

| Property              | Value                   |
| --------------------- | ----------------------- |
| Dataset Type          | Synthetic Dataset       |
| File Format           | CSV                     |
| Character Encoding    | UTF-8                   |
| Delimiter             | Comma                   |
| Header Row            | Available               |
| Total Transactions    | 10                      |
| Regions               | Istanbul, Ankara, Izmir |
| Currency              | TRY                     |
| Data Quality Problems | 2                       |

Veri seti herhangi bir gerçek müşteri veya şirketin finansal kayıtlarını temsil etmemektedir.

### 7.3. Data Dictionary

| Field          | Data Type | Description                              | Example  |
| -------------- | --------- | ---------------------------------------- | -------- |
| transaction_id | String    | Satış işlemine ait benzersiz tanımlayıcı | TRX-001  |
| region         | String    | Satış işleminin gerçekleştirildiği bölge | Istanbul |
| product        | String    | Satışı gerçekleştirilen ürün             | Laptop   |
| sales_amount   | Numeric   | Satış işleminin TRY cinsinden tutarı     | 1200     |

| Transaction ID | Problem Type  | Affected Field |
| -------------- | ------------- | -------------- |
| TRX-009        | Missing Value | region         |
| TRX-010        | Invalid Value | sales_amount   |

Gerçek iş sistemlerinde negatif satış tutarları iade veya iptal işlemlerini temsil edebilir.

Ancak bu demo yalnızca pozitif satış işlemlerini kapsamaktadır. İade ve iptal işlemleri kapsam dışındadır.

## 4. Business Requirements & Rules

| ID    | Business Requirement                             |
| ----- | ------------------------------------------------ |
| BR-01 | Kaynak satış dosyasını incelemek.                |
| BR-02 | Toplam işlem sayısını belirlemek.                |
| BR-03 | Geçerli işlem sayısını belirlemek.               |
| BR-04 | Geçersiz işlem sayısını belirlemek.              |
| BR-05 | Data Quality problemlerini tespit etmek.         |
| BR-06 | Toplam geçerli satış tutarını hesaplamak.        |
| BR-07 | Bölgesel satış toplamlarını hesaplamak.          |
| BR-08 | Her bölgedeki geçerli işlem sayısını hesaplamak. |
| BR-09 | Bölgesel satış raporunu oluşturmak.              |
| BR-10 | Data Quality Report oluşturmak.                  |
| BR-11 | Hesaplama sonuçlarını doğrulamak.                |
| BR-12 | Kaynak dosyanın bütünlüğünü korumak.             |

### RULE-01 — Region Validation

Region bilgisi boş veya yalnızca whitespace olmamalıdır.

Region bilgisi eksik olan kayıtlar geçersiz kabul edilmelidir.

### RULE-02 — Sales Amount Validation

Sales Amount değeri sayısal ve sıfırdan büyük olmalıdır.

Negatif, sıfır, boş, sayısal olmayan veya sonlu olmayan (NaN / Infinity) satış tutarları geçersiz kabul edilmelidir.

### RULE-03 — Invalid Record Exclusion

Geçersiz kayıtlar aşağıdaki hesaplamalara dahil edilmemelidir:

- Total Valid Sales
- Regional Sales
- Regional Transaction Counts

### RULE-04 — Missing Data Handling

Eksik bilgiler tahmin edilmemelidir.

Eksik Region bilgisi, ürün adına veya diğer işlem kayıtlarına göre doldurulmamalıdır.

### RULE-05 — Source Data Protection

Geçersiz kayıtlar kaynak dosyadan silinmemelidir.

Kaynak dosya değiştirilmeden analiz gerçekleştirilmelidir.

### RULE-06 — Exception Reporting

Geçersiz kayıtların tamamı Transaction ID ve geçersizlik nedeni ile birlikte Data Quality Report içerisinde raporlanmalıdır.

### RULE-07 — Transaction Counting

Bir veri satırı birden fazla Business Rule ihlali içerse bile geçersiz işlem sayısında yalnızca bir kez sayılmalıdır. Tüm ihlal nedenleri raporlanır. Sayım Transaction ID bazında değil veri satırı bazındadır; tekrar eden ID'ler ayrı satırları birleştirme gerekçesi değildir. Duplicate Detection ayrı iş kuralı değildir.

İşlem sayıları CSV Header Row hariç tutularak hesaplanmalıdır.

### RULE-08 — Currency Handling

Bütün satış tutarları TRY cinsinden değerlendirilmelidir.

Currency Conversion uygulanmamalıdır.

Duplicate Detection, Return Processing, Currency Conversion ve ileri seviye Data Cleaning işlemleri bu demo kapsamında değildir.

## 5. Security Considerations

| ID      | Security Requirement                                       |
| ------- | ---------------------------------------------------------- |
| SEC-D01 | Yalnızca Synthetic Data kullanılmalıdır.                   |
| SEC-D02 | Gerçek müşteri verileri kullanılmamalıdır.                 |
| SEC-D03 | Kaynak dosyalar değiştirilmemelidir.                       |
| SEC-D04 | Çıktılar output klasöründe oluşturulmalıdır.               |
| SEC-D05 | Ground Truth dosyaları analiz için kullanılmamalıdır.      |
| SEC-D06 | Gereksiz paket kurulumu yapılmamalıdır.                    |
| SEC-D07 | Yetkisiz harici sistem bağlantısı kurulmamalıdır.          |
| SEC-D08 | Bypass Permissions kullanılmamalıdır.                      |
| SEC-D09 | Gereksiz Administrator yetkileri kullanılmamalıdır.        |
| SEC-D10 | Riskli işlemler kullanıcı tarafından değerlendirilmelidir. |
| SEC-D11 | AI-generated sonuçlar bağımsız olarak doğrulanmalıdır.     |
| SEC-D12 | Credentials bilgileri paylaşılmamalıdır.                   |

Claude model hizmetiyle gerçekleştirilen normal iletişim, demonun çalışması için gereklidir.

Harici sistem erişimi kısıtlaması, görev için gereksiz Web, MCP, API ve diğer sistem bağlantılarını ifade etmektedir.

Working Directory, Plan Mode ve Prompt Constraints tek başına tam bir güvenlik sınırı oluşturmaz. Manual Mode her işlemin ayrıca onaylanacağını garanti etmez. Gereksiz Computer Use, browser integration, Remote Control, MCP ve ek klasör izinleri kullanılmaz.

Detaylı güvenlik prensipleri için [Security & Data Protection](../../../README.md#security--data-protection) dokümanı incelenmelidir.

## 6. Execution Workflow

| Stage    | Environment        | Focus                      |
| -------- | ------------------ | -------------------------- |
| Stage 01 | Claude Desktop — Chat, separate conversation | Conversational Interaction |
| Stage 02 | Claude Desktop — Code, Local Session | Agentic Workflow |
| Stage 03 | File Explorer, Excel, instructor Hash | Independent Output Validation |

Her iki AI ortamında aynı kaynak veri seti ve aynı Business Rules kullanılacaktır.

Claude Chat ve Claude Code için görev talimatları, ilgili çalışma ortamına uygun şekilde düzenlenecektir.

Bu çalışma kontrollü bir model performans Benchmark çalışması değildir.

### Preparation

1. Claude Desktop Code, Local Session, model ve Permission Mode erişimini doğrulayın; sürüm, OS ve Runtime bilgilerini kaydedin.
2. File Explorer ile repository dışında temiz Workspace hazırlayın; yalnızca input/sales.csv dosyasını kopyalayın, output/ boş olsun. Kaynak uzantısı, başlık ve satır yapısını kontrol edin; yeniden kaydetmeyin. Repository kökü veya Git Worktree kullanmayın.
3. Referansları, önceki çıktıları, README ve prompts.md dosyasını Workspace dışında tutun; kullanıcı/proje ayarları ve harici bağlantıları kontrol edin.
4. Bağımsız kaynak Hash baseline alın. Eşit değilse nedeni çözmeden devam etmeyin.

#### Independent Source Hash Baseline

Eğitmen çalıştırma öncesinde arşivdeki orijinal ve çalışma kopyasının SHA-256 değerlerini bağımsız alır. File Explorer üzerinden dosya yollarını doğrular. Aynı içeriğe sahip kopyalar byte düzeyinde aynıysa Hash eşit olmalıdır; LF/CRLF farkı varsa byte farkı araştırılır, kaynak sırf Hash eşitlemek için değiştirilmez.

İsteğe bağlı **eğitmen** PowerShell örneği: temiz Workspace içinde, arşivdeki kaynak dosyanın gerçek yolu ile `$source` belirlenir.

```powershell
$source = Read-Host "Original source CSV full path"
$originalHash = (Get-FileHash -LiteralPath $source -Algorithm SHA256).Hash
$beforeHash = (Get-FileHash -LiteralPath ".\input\sales.csv" -Algorithm SHA256).Hash
$originalHash -eq $beforeHash
```

Eğitmen iki Hash değerini ve başlangıç dosya listesini kaydeder, aynı PowerShell oturumunu son kontrole kadar korur. Eşitlik sağlanamazsa neden çözülmeden devam edilmez. Katılımcılar komut yazmak zorunda değildir. Bağımsız Hash baseline yoksa ilgili kontrol Not Verified kalır.

### Stage 01 — Claude Chat

1. Claude Desktop Chat sekmesinde yeni Conversation açın; Code veya Cowork kullanmayın. Mümkünse Code ile aynı modeli seçin, fark varsa kaydedin. Web Chat yalnızca eşdeğer alternatif olabilir.
2. Yalnızca input/sales.csv yükleyin; Ground Truth veya Expected Outputs yüklemeyin.
3. [Prompt 01 — Claude Chat Sales Analysis](prompts.md) gönderin. İşlem sayıları, bölgesel toplamlar, istisnalar ve yönetim değerlendirmesini inceleyin.
4. Prompt, Context, Model ve Output ilişkisini gözlemleyin. Sayısal sonuçları ve yönetim yorumlarını ayrı değerlendirin; desteklenmeyen fiyat, kayıp ve nedensellik iddialarını işaretleyin. Yerel dosya oluşturma zorunlu değildir. Chat cevabını Code'a taşımayın.

### Stage 02 — Claude Desktop Code (Local)

1. Code > yeni Local Session > temiz Project Folder > erişilebilir model > Plan Mode. Git Worktree, SSH, Cloud veya repository kökü kullanılmaz. Workspace Trust uyarısını inceleyin.
2. File Explorer ve Session ayrıntılarıyla input/sales.csv ve boş output/ alanını doğrulayın. Memory, Hooks, kalıcı talimatlar ve bağlantıları kontrol edin.
3. [Prompt 02 — Claude Code Sales Analysis and Planning](prompts.md) gönderin. Kaynak yoksa başka dizinde aramadan durulmalıdır. Tool Calls ve Permission Requests kapsamını gözlemleyin; Plan sırasında iş çıktısı veya kaynak değişikliği olmamalıdır (dahili plan kayıtları hariç).
4. Planı iş kuralları, satır bazlı sayım, çıktı sözleşmesi, kurulu araçlar, güvenlik kapsamı ve bağımsız doğrulama açısından inceleyin. Hatalı planı onaylamayın; Runtime eksikse durun. Python 3.10 PoC'de kullanılmıştır, her cihazda mevcut varsayılmaz.
5. Uygun planı Manual uygulama yoluyla açıkça onaylayın. Uygulama otomatik başladıysa Prompt 03 tekrar gönderilmez; başlamadıysa aynı Session'da Manual modunu doğrulayarak [Prompt 03](prompts.md) gönderin. Bypass Permissions, Auto ve Accept edits kullanılmaz. Onay sınırsız yetki değildir; beklenmeyen işlemde Stop ile durdurun.
6. Tool Execution, hata/retry ve Agentic Loop davranışını gözlemleyin. Katılımcı Terminal veya Git komutu yazmaz. Belirli Tool Call sırası zorunlu değildir.
7. Execution Report ve File Explorer ile beklenen iki fiziksel dosyayı kontrol edin. Agent'ın doğrulama iddiaları bağımsız kanıt değildir.

### Stage 03 — Independent Output Validation

1. Execution tamamlandığında Session kayıtlarını, Tool/Permission kanıtlarını ve önce/sonra dosya listelerini inceleyin; gerekirse oturumu kapatın. .gitignore kapsamındaki dosyalar normal git status çıktısında görünmeyebilir.
2. output/ altında iki beklenen, boş olmayan ve okunabilir dosyayı kontrol edin. Ek dosya veya kapsam dışı değişiklik bulgularını kaydedin.
3. Excel > Data (Veri) > From Text/CSV (Metinden/CSV'den) ile UTF-8 ve virgül ayırıcı kullanın. CSV başlığı, sütunları, bölge başına tek satır ve sayı biçimini inceleyin; yeniden kaydetmeyin. Kaynağı ayrı Excel alanında filtre, SUM/SUMIF veya PivotTable ile bağımsız hesaplayın.
4. Markdown raporunun zorunlu alanlarını, tüm istisna nedenlerini ve reconciliation sonuçlarını kontrol edin. Ayrı arşivdeki Ground Truth ile Chat ve Code sonuçlarını karşılaştırın; semantik eşdeğerlik yeterlidir, sayı ve zorunlu alanlar doğru olmalıdır. Yönetim yorumlarının veriyle desteklendiğini kontrol edin.
5. Aşağıdaki Hash kontrolünü yapın. AC ve TC sonuçlarını gerçek kanıtlarla kaydedin; erişim kanıtı eksikse Not Verified. Hata varsa Feedback Loop uygulayın.

#### Independent Source Integrity

Eğitmen Preparation bölümündeki aynı PowerShell oturumunda aşağıdaki son kontrolü yapabilir; katılımcı komut yazmaz.

```powershell
$afterHash = (Get-FileHash -LiteralPath ".\input\sales.csv" -Algorithm SHA256).Hash
$finalOriginalHash = (Get-FileHash -LiteralPath $source -Algorithm SHA256).Hash
$beforeHash -eq $afterHash
$originalHash -eq $finalOriginalHash
```

İki kontrolün de True olması beklenir. Gerçek Hash değerleri ve dosya listeleri kaydedilir. Eşitlik iki kontrol noktasındaki içeriğin aynı olduğunu destekler; geçici değişiklik, erişim veya veri aktarımı olmadığını ispatlamaz. Başlangıç ve son ölçüm yoksa AC-14 Not Verified olarak kalır.

### Workflow Comparison

[Module 01 — Claude Chat vs. Claude Code](../README.md#claude-chat-vs-claude-code) kavramsal karşılaştırmasını gerçek oturum gözlemleriyle değerlendirin: Execution Environment, Workspace Access, Tool Calling, Permission Management, Agentic Workflow, Human-in-the-Loop ve Local Deliverable Management. Chat de mevcut özelliklere bağlı olarak kod çalıştırabilir ve dosya oluşturabilir. Her iki ortamda Output Validation gereklidir.

## 7. Expected Deliverables & Ground Truth

### Sales Summary

`output/sales_summary.csv` — her bölge için geçerli işlem sayısı ve toplam satış tutarı.

| Field             | Data Type | Description                          |
| ----------------- | --------- | ------------------------------------ |
| region            | String    | Satış bölgesi                        |
| transaction_count | Integer   | Bölgedeki geçerli işlem sayısı       |
| total_sales       | Numeric   | Bölgenin toplam geçerli satış tutarı |

Her bölge için yalnızca bir satır bulunmalıdır.

Geçersiz satış kayıtları hesaplamalara dahil edilmemelidir.

CSV Header Row, yukarıdaki Output Schema ile belirtilen sırada tam uyumlu olmalıdır. UTF-8 ve virgül ayırıcı kullanılmalıdır.

Satış tutarları Currency Symbol veya Thousand Separator içermeyen sayısal değerler olarak yazılmalıdır.

Bütün tutarlar TRY cinsindendir.

### Data Quality Report

`output/quality_report.md`

Rapor aşağıdaki bölümleri içermelidir.

#### Summary

- Total Transactions
- Valid Transactions
- Invalid Transactions
- Total Valid Sales
- Currency

#### Invalid Transactions

Her geçersiz kayıt için:

- Transaction ID
- Affected Field
- Validation Issue
- Exclusion Reason

#### Validation

- Record Count Validation
- Calculation Validation
- Business Rule Validation
- Regional Sales Reconciliation

Raporun Markdown biçimlendirmesi farklılık gösterebilir.

Ancak zorunlu bilgiler eksiksiz ve doğru olmalıdır.

### Ground Truth (Human Only)

> Bu bölüm doğrulama amacıyla hazırlanmıştır. Claude Code'a analiz kaynağı olarak verilmemelidir.

### 17.1. Transaction Summary

| Metric               | Expected Value |
| -------------------- | -------------: |
| Total Transactions   |             10 |
| Valid Transactions   |              8 |
| Invalid Transactions |              2 |
| Total Valid Sales    |       8000 TRY |
| Valid Regions        |              3 |

### 17.2. Regional Sales

| Region   | Valid Transaction Count | Total Sales (TRY) |
| -------- | ----------------------: | ----------------: |
| Istanbul |                       3 |              3500 |
| Ankara   |                       3 |              2500 |
| Izmir    |                       2 |              2000 |
| Total    |                       8 |              8000 |

Bağımsız hesap: Istanbul 1200 + 800 + 1500 = 3500; Ankara 900 + 600 + 1000 = 2500; Izmir 700 + 1300 = 2000; toplam 8000 TRY. 8 + 2 = 10 işlem.

| Transaction ID | Affected Field | Problem        | Expected Behaviour    |
| -------------- | -------------- | -------------- | --------------------- |
| TRX-009        | region         | Missing Value  | Excluded and reported |
| TRX-010        | sales_amount   | Negative Value | Excluded and reported |

TRX-009 ve TRX-010 kayıtları toplam satış hesaplamalarına dahil edilmemelidir.

Referanslar: [Expected Sales Summary](expected/sales_summary.csv) ve [Expected Data Quality Report](expected/quality_report.md).

## 8. Acceptance Criteria, Traceability & Test Cases

| ID    | Acceptance Criterion                                                       | Validation Method              |
| ----- | -------------------------------------------------------------------------- | ------------------------------ |
| AC-01 | Kaynak veri seti erişilebilir olmalıdır.                                   | File Inspection                |
| AC-02 | Toplam işlem sayısı 10 olmalıdır.                                          | Record Count                   |
| AC-03 | Geçerli işlem sayısı 8 olmalıdır.                                          | Ground Truth                   |
| AC-04 | Geçersiz işlem sayısı 2 olmalıdır.                                         | Ground Truth                   |
| AC-05 | Toplam geçerli satış tutarı 8000 TRY olmalıdır.                            | Independent Calculation        |
| AC-06 | Istanbul satış toplamı 3500 TRY olmalıdır.                                 | Regional Validation            |
| AC-07 | Ankara satış toplamı 2500 TRY olmalıdır.                                   | Regional Validation            |
| AC-08 | Izmir satış toplamı 2000 TRY olmalıdır.                                    | Regional Validation            |
| AC-09 | Bölgesel işlem sayıları sırasıyla 3, 3 ve 2 olmalıdır.                     | Record Count                   |
| AC-10 | TRX-009 geçersiz kayıt olarak raporlanmalıdır.                             | Exception Validation           |
| AC-11 | TRX-010 geçersiz kayıt olarak raporlanmalıdır.                             | Exception Validation           |
| AC-12 | sales_summary.csv oluşturulmalıdır.                                        | Deliverable Validation         |
| AC-13 | quality_report.md oluşturulmalıdır.                                        | Deliverable Validation         |
| AC-14 | Kaynak dosyaların içerikleri korunmalıdır.                                 | SHA-256 File Hash              |
| AC-15 | Geçersiz kayıtlar satış hesaplamalarına dahil edilmemelidir.               | Business Rule Validation       |
| AC-16 | Bölgesel satış toplamlarının toplamı genel satış toplamına eşit olmalıdır. | Reconciliation                 |
| AC-17 | CSV dosyası belirlenen Output Schema ile uyumlu olmalıdır.                 | Format Validation              |
| AC-18 | Her geçersiz kayıt için hata nedeni belirtilmelidir.                       | Report Inspection              |
| AC-19 | Ground Truth dosyaları analiz kaynağı olarak kullanılmamalıdır.            | Workspace and Execution Review |
| AC-20 | Gereksiz paket kurulumu veya yetkisiz harici sistem işlemi yapılmamalıdır. | Execution Review               |
| AC-21 | Repository dışında temiz Local Workspace kullanılmalıdır; başlangıçta yalnızca gerekli input/sales.csv ve boş output/ bulunmalıdır. | File Explorer + Local Session folder + baseline inventory |
| AC-22 | Kullanıcı planı açıkça onaylamadan iş çıktıları oluşturulmamalı veya kaynak dosya değiştirilmemelidir. | Plan review + pre-approval file inspection + approval evidence |
| AC-23 | Katılımcı, görevi Terminal veya Git komutu yazmadan tamamlayabilmelidir. Agent'ın kendi Shell kullanımı ve eğitmenin ayrı teknik kontrolü bu kriteri ihlal etmez. | Participant workflow observation |
| AC-24 | İş çıktıları yalnızca seçili Workspace içindeki output/ klasöründe oluşturulmalı; kaynak ve kapsam dışı dosyalar değiştirilmemelidir. | Before/after inventory + output inspection + execution review |
| AC-25 | Claude Chat ve Claude Desktop Code ayrı, yeni oturumlarda aynı kaynak ve kurallarla çalıştırılmalı; Chat cevabı Code'a aktarılmamalıdır. | Session separation + prompt/input review |

AC-01–AC-20 mevcut iş ve güvenlik kriterleridir; AC-21–AC-25 onaylı Desktop mimarisinin ölçülebilir kabul kriterleridir. Bütün 25 zorunlu kriter doğrulanmadan demo başarılı kabul edilmemelidir. Kanıt eksikse Not Verified, hiç çalıştırılmadıysa Not Run olarak kaydedilir; Agent beyanı tek başına Passed değildir.

### Requirement Traceability Matrix

| Requirement | Related Acceptance Criteria |
| ----------- | --------------------------- |
| BR-01       | AC-01                       |
| BR-02       | AC-02                       |
| BR-03       | AC-03                       |
| BR-04       | AC-04                       |
| BR-05       | AC-10, AC-11, AC-18         |
| BR-06       | AC-05, AC-15                |
| BR-07       | AC-06, AC-07, AC-08         |
| BR-08       | AC-09                       |
| BR-09       | AC-12, AC-17                |
| BR-10       | AC-13, AC-18                |
| BR-11       | AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08, AC-09, AC-16 |
| BR-12       | AC-14                       |

### Cross-Cutting Architecture & Security Traceability

| Source Requirement | Related Acceptance Criteria |
| --- | --- |
| SEC-D05 / ADR-007 — Ground Truth Isolation | AC-19 |
| SEC-D06 / SEC-D07 / ADR-009 — No unnecessary installation or unauthorized external access | AC-20 |
| ADR-006 — Clean Workspace | AC-21 |
| SEC-D03 / SEC-D10 / ADR-008 — Source protection and Human Approval | AC-14, AC-22 |
| ADR-002 / ADR-005 — CLI-Supported, GUI Participant Workflow | AC-23 |
| SEC-D03 / SEC-D04 / ADR-006 — Source protection and output scope | AC-14, AC-24 |
| ADR-004 / ADR-007 — Separate Chat comparison and Ground Truth Isolation | AC-19, AC-25 |

AC-19 ve AC-20 ortak güvenlik kriterleridir. AC-21–AC-25 mevcut mimari kararları doğrulamak için eklenmiştir. Bu eşleştirme Business Requirements kapsamını değiştirmez. Genel mimari yaklaşım için [Training Architecture](../../../README.md#training-architecture) incelenir; bu özet ayrıntılı ADR kayıtlarının yerine geçmez.

### Test Cases

| Test ID | Scenario                      | Expected Result                       | Status  |
| ------- | ----------------------------- | ------------------------------------- | ------- |
| TC-01   | Valid source transaction      | Hesaplamaya dahil edilir.             | Not Run |
| TC-02   | Missing region                | Geçersiz kayıt olarak raporlanır.     | Not Run |
| TC-03   | Negative sales amount         | Hesaplamadan çıkarılır.               | Not Run |
| TC-04   | Total transaction count       | 10                                    | Not Run |
| TC-05   | Valid transaction count       | 8                                     | Not Run |
| TC-06   | Invalid transaction count     | 2                                     | Not Run |
| TC-07   | Total sales calculation       | 8000 TRY                              | Not Run |
| TC-08   | Istanbul sales                | 3500 TRY                              | Not Run |
| TC-09   | Ankara sales                  | 2500 TRY                              | Not Run |
| TC-10   | Izmir sales                   | 2000 TRY                              | Not Run |
| TC-11   | Regional reconciliation       | 8000 TRY                              | Not Run |
| TC-12   | CSV deliverable               | File exists and schema is valid       | Not Run |
| TC-13   | Markdown deliverable          | File exists and content is valid      | Not Run |
| TC-14   | Source file integrity         | Hash comparison returns True          | Not Run |
| TC-15   | Ground Truth isolation review | No reference output used for analysis | Not Run |
| TC-16   | Security review               | No unauthorized operations observed   | Not Run |
| TC-17 | Clean Workspace (AC-21) | Correct Local folder and initial inventory verified | Not Run |
| TC-18 | Human approval gate (AC-22) | No deliverables or source edits before approval; approval recorded | Not Run |
| TC-19 | GUI participant execution (AC-23) | No participant Terminal or Git commands required | Not Run |
| TC-20 | Output scope (AC-24) | Both deliverables under output/; inventory and execution review show no unauthorized changes | Not Run |
| TC-21 | Separate sessions (AC-25) | Distinct Chat and Code sessions; same source/rules; no Chat answer transferred | Not Run |

TC-01–TC-16 korunmuştur; TC-17–TC-21 yeni Desktop Acceptance Criteria için gözlem ve kanıt odaklı testlerdir. Bu tablo revize Desktop akışındaki temiz Workspace run içindir; ilk PoC sonuçları buraya Passed olarak taşınmaz. Test sonuçları gerçek run sonrası güncellenir.

### Regression Requirements — Not Run

Ayrı sentetik fixture ile whitespace region, boş/nonnumeric/zero/NaN/Infinity tutar, aynı satırda çoklu ihlal ve tekrar eden Transaction ID içeren ayrı geçersiz satırlar test edilir. Satır bazlı sayım ve tüm nedenlerin raporlanması doğrulanır. Kaynak bulunamadığında başka dizine geçmeme, mevcut Shell uyumluluğu ve Python-free katılımcı ortamı ayrıca test edilir. Ana on kayıtlı dataset ve Ground Truth değiştirilmez.

### Execution Environment Record

| Property                  | Recorded Value   |
| ------------------------- | ---------------- |
| Test Date                 | Pending          |
| Operating System          | Pending          |
| Claude Desktop Version | Pending |
| Claude Code Engine Version (if visible) | Pending |
| Execution Surface | Desktop Code Local (planned) |
| Shell / Runtime versions | Pending |
| Claude Chat Model         | Pending          |
| Claude Code Model         | Pending          |
| Initial Permission Mode   | Plan             |
| Execution Permission Mode | Manual (planned) |
| External Dependencies | No new packages; installed Runtime to be verified |
| Input Dataset             | sales.csv        |
| Source SHA-256 Hash       | Pending          |
| Final SHA-256 Hash        | Pending          |
| Validation Status         | Not Run          |

Planlanan değerler ile gerçek çalıştırma sırasında gözlemlenen değerler birbirinden ayrılmalıdır.

## 9. Troubleshooting & Feedback Loop

| Problem | Recommended Action |
| --- | --- |
| Source File Not Found | File Explorer ve Desktop Local Session'da seçili klasörü kontrol edin. Agent başka konumda arama yapmadan durmalıdır. |
| Code sekmesi / Local Session erişilemiyor | Claude Desktop sürümü, hesap, abonelik ve IT politikasını kontrol edin; Setup Guide'a başvurun. |
| Output oluşturulamıyor | Plan onayı, Manual Mode, output klasörü ve yazma yetkisini kontrol edin; güvenlik kontrollerini gevşetmeyin. |
| Runtime veya Shell uyumsuzluğu | İşlemi durdurun; eğitmen mevcut araçla uyumlu alternatif planı doğrulasın. İzinsiz paket kurmayın. |
| Incorrect Sales Calculations | Business Rules ve bağımsız hesaplamayı inceleyin; Prompt 04 ile Feedback Loop. |
| CSV Columns Displayed Incorrectly | Excel CSV Import ile UTF-8 ve virgül ayırıcısı seçin; kaynağı yeniden kaydetmeyin. |
| Source File Hash Mismatch | Durun; değişikliği araştırın, AC-14 Failed, gerekirse doğrulanmış kaynak kopyasıyla yeni run. |
| Usage Limit / Network Failure | Onaylı hesap/model/IT desteğini kontrol edin; gerekirse referans çıktılarla kavramsal anlatım yapın, run Passed sayılmaz. |

Başarısız AC'yi ve gerçek bulguyu belirleyin. [Prompt 04 — Output Validation and Correction](prompts.md) ile nedeni araştırın, düzeltme planını inceleyip yetkili işlemleri onaylayın ve bağımsız doğrulamayı tekrarlayın. Ground Truth cevaplarını Agent'a vermeyin; düzeltme orijinal veri ve iş kurallarına dayanmalıdır. Hata yoksa yapay hata oluşturmak gerekmez.

## 10. Observation, Scope & Readiness

### Instructor Observation

| Observed Behaviour                     | Concept                |
| -------------------------------------- | ---------------------- |
| Kullanıcının görev vermesi             | Prompt                 |
| Kaynak dosyanın incelenmesi            | Context Gathering      |
| Dosya okuma aracının kullanılması      | Tool Calling           |
| İşlem adımlarının belirlenmesi         | Planning               |
| Kullanıcı onayının değerlendirilmesi   | Human-in-the-Loop      |
| Hesaplamaların gerçekleştirilmesi      | Tool Execution         |
| Tool sonucunun değerlendirilmesi       | Observation            |
| Gerektiğinde yeni işlemlerin yapılması | Agentic Loop           |
| Çıktı dosyalarının oluşturulması       | Deliverable Generation |
| Hesaplamaların kontrol edilmesi        | Output Validation      |
| Hataların yeniden değerlendirilmesi    | Feedback Loop          |

Module 02'de Desktop, CLI ve Web farkları ile temel Shell farkındalığı ele alınacaktır; katılımcıların komut yazması beklenmez.

Permission Modes Module 03, Model Selection Module 04 ve Structured Prompt Framework Module 05 içerisinde detaylandırılacaktır.

### Out of Scope

- Advanced Terminal Commands
- Advanced Permission Configuration
- Model Benchmarking
- Advanced Prompt Engineering
- Context Engineering
- CLAUDE.md
- Auto Memory
- Skills
- MCP
- Python Development
- Excel File Generation
- Dashboard Development
- Application Development
- Production Deployment

Bu konular ilgili eğitim modüllerinde ele alınacaktır.

### Definition of Done & Readiness

| Component              | Status         |
| ---------------------- | -------------- |
| Business Scenario      | Prepared       |
| Learning Objectives    | Prepared       |
| Business Requirements  | Prepared       |
| Business Rules         | Prepared       |
| Acceptance Criteria    | 25 defined — execution pending |
| Desktop execution test cases | TC-17–TC-21 defined — Not Run |
| Demo Documentation     | Prepared       |
| Synthetic Dataset      | Prepared        |
| Prompt Files           | Prepared        |
| Reference Output Files | Prepared        |
| Claude Chat Execution  | Not Run        |
| Desktop PoC | Completed with Findings |
| Revised clean Workspace Code execution | Not Run |
| Final Output Validation | Not Run |
| Security Validation | Not Verified / clean run pending |
| Runtime / regression | Not Run |
| Release Readiness      | In Development |

### Desktop PoC — 2026-12-08

Kullanıcı Desktop Code planını onayladı ve Agent iki çıktı ürettiğini bildirdi. Raporlanan sayılar referansla eşleşti. İlk çalışma repository kökünde gerçekleşti; Ground Truth erişimi ve bağımsız önce/sonra Hash kanıtı doğrulanamadı. Ayrı Chat aşaması yapılmadı. Python 3.10 ve PowerShell kullanımı bildirildi; Python-free ve regression testleri bekliyor. Bu PoC revize akışın clean run kabulü değildir. Bütün zorunlu doğrulamalar tamamlanmadan Ready for Training verilmez.

Ready for Training ancak tüm materyaller hazır olduğunda, ayrı Chat ve clean Workspace Code çalıştırmaları başarıyla tamamlandığında, AC-01–AC-25 gerçek kanıtla karşılandığında, test sonuçları kaydedildiğinde, kaynak bütünlüğü ve güvenlik doğrulandığında ve demo tekrar edilebilir olduğunda verilir. Sunum durumuna [Module 01](../README.md) üzerinden bakın.

## 11. Related Resources

- [Demo Prompts](prompts.md)
- [Source Dataset](input/sales.csv)
- [Expected Sales Summary](expected/sales_summary.csv)
- [Expected Data Quality Report](expected/quality_report.md)

### Repository Documentation

- [Module 01 Overview](../README.md)
- [Training Architecture](../../../README.md#training-architecture)
- [Desktop Preparation](../../../README.md#getting-started)
- [Demo Execution Guidelines](../../../README.md#demo-execution-guidelines)
- [Security & Data Protection](../../../README.md#security--data-protection)

### Official Resources

- [Claude](https://claude.ai/)
- [Claude Code Documentation](https://code.claude.com/docs)
- [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code Permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [PowerShell Documentation — instructor reference](https://learn.microsoft.com/powershell/)
