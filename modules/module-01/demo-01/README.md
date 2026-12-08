
# Demo 01 — Sales Performance Reporting

> Module 01 — Claude Code & Agentic AI Fundamentals
>
> Claude Code: Agentic AI Productivity & Business Automation

## 1. Demo Overview

Bu Live Demo, aynı iş probleminin Claude Chat ve Claude Code kullanılarak iki farklı çalışma yaklaşımı ile çözülmesini göstermek amacıyla hazırlanmıştır.

Demo kapsamında sentetik satış verileri analiz edilecek, veri kalitesi problemleri belirlenecek, bölgesel satış performansı hesaplanacak ve doğrulanabilir iş çıktıları oluşturulacaktır.

Temel amaç, Claude Chat ve Claude Code arasında bir ürün üstünlüğü değerlendirmesi yapmak değildir.

Amaç, Conversational Interaction ve Agentic Workflow arasındaki çalışma farklılıklarını gerçekçi bir iş senaryosu üzerinden göstermektir.

| Property              | Description              |
| --------------------- | ------------------------ |
| Module                | Module 01                |
| Demo                  | Demo 01                  |
| Demo Type             | Instructor-led Live Demo |
| Business Domain       | Sales & Operations       |
| Difficulty            | Beginner                 |
| Input Format          | CSV                      |
| Output Formats        | CSV, Markdown            |
| Programming Knowledge | Not Required             |
| External Dependencies | Not Required             |
| Status                | In Development           |

---

## 2. Learning Objectives

Bu demo kapsamında katılımcıların aşağıdaki kavramları uygulamalı olarak gözlemlemesi hedeflenmektedir.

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

---

## 3. Business Scenario

### 3.1. Business Context

Bir şirketin satış departmanı İstanbul, Ankara ve İzmir bölgelerinden gelen satış kayıtlarını düzenli olarak analiz etmektedir.

Satış kayıtları merkezi bir CSV dosyasında saklanmaktadır.

Satış yöneticileri, bölgesel satış performansını değerlendirmek ve veri kalitesi problemlerini belirlemek amacıyla düzenli yönetim raporlarına ihtiyaç duymaktadır.

### 3.2. Current Business Process

Mevcut iş sürecinde satış analisti aşağıdaki işlemleri manuel olarak gerçekleştirmektedir:

1. Satış dosyasını açar.
2. İşlem kayıtlarını inceler.
3. Eksik veya hatalı kayıtları belirler.
4. Geçerli satış kayıtlarını ayırır.
5. Toplam satış tutarını hesaplar.
6. Bölgesel satış toplamlarını hesaplar.
7. Yönetim raporunu hazırlar.
8. Hesaplama sonuçlarını kontrol eder.

```mermaid
flowchart TD
    A[Sales Dataset] --> B[Manual Data Inspection]
    B --> C[Data Quality Analysis]
    C --> D[Valid Record Identification]
    D --> E[Sales Calculation]
    E --> F[Report Preparation]
    F --> G[Human Review]
```

### 3.3. Business Problems

Mevcut manuel süreç aşağıdaki problemlere neden olabilir:

- Tekrar eden manuel işlemler
- Hesaplama hataları
- Eksik kayıtların gözden kaçırılması
- Geçersiz kayıtların hesaplamalara dahil edilmesi
- Standart olmayan rapor formatları
- Rapor hazırlama süresinin uzaması
- İş süreçlerinin kişilere bağımlı hale gelmesi

### 3.4. Proposed Solution

Claude Chat ve Claude Code kullanılarak satış verilerinin analiz edilmesi ve iş gereksinimlerine uygun sonuçların üretilmesi hedeflenmektedir.

Claude Code yaklaşımında AI Agent, Workspace içerisindeki kaynak dosyayı inceleyecek, çalışma planı oluşturacak, yetkili Tool işlemlerini gerçekleştirecek ve çıktı dosyalarını hazırlayacaktır.

Üretilen sonuçlar kullanıcı tarafından bağımsız olarak doğrulanacaktır.

---

## 4. Prerequisites

| Component               | Requirement                     |
| ----------------------- | ------------------------------- |
| Claude Account          | Required                        |
| Claude Chat             | Required                        |
| Claude Code CLI         | Required                        |
| Terminal                | PowerShell                      |
| Spreadsheet Application | Excel veya uyumlu uygulama      |
| Text Editor             | Notepad veya Visual Studio Code |
| Internet Connection     | Required                        |
| Python                  | Not Required                    |
| Node.js                 | Not Required                    |
| Git                     | Not Required                    |
| MCP                     | Not Required                    |
| CLAUDE.md               | Not Required                    |

Kurulum işlemleri için [Setup Guide](../../../docs/setup-guide.md) dokümanı kullanılabilir.

Demo başlamadan önce Claude Code erişimi ve gerekli çalışma ortamı eğitmen tarafından doğrulanmalıdır.

---

## 5. Repository Structure

Demo materyalleri repository içerisinde aşağıdaki yapıda tutulacaktır.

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

### Directory Responsibilities

| Component  | Responsibility                                 |
| ---------- | ---------------------------------------------- |
| README.md  | İş senaryosu ve uygulama talimatları           |
| prompts.md | Claude Chat ve Claude Code görev talimatları   |
| input/     | Sentetik kaynak veri seti                      |
| output/    | Demo sırasında oluşturulan çalışma çıktıları   |
| expected/  | Bağımsız olarak doğrulanmış referans sonuçları |
| .gitkeep   | Boş output klasörünün Git içerisinde korunması |

---

## 6. Execution Workspace

Demo materyallerinin saklandığı Repository Directory ile Claude Code tarafından kullanılan Execution Workspace birbirinden ayrılacaktır.

### Repository Directory

```text
modules/module-01/demo-01/
├── README.md
├── prompts.md
├── input/
├── output/
└── expected/
```

### Execution Workspace

```text
module-01-live-demo/
├── input/
│   └── sales.csv
└── output/
```

Execution Workspace içerisinde referans sonuçlarını içeren expected klasörü bulunmamalıdır.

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

Bağımsız değerlendirme gereken durumlarda referans dosyalarının Agent tarafından erişilemeyecek şekilde korunması gerekir.

---

## 7. Input Dataset

### 7.1. Source File

```text
input/sales.csv
```

### 7.2. Dataset Specifications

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

### 7.4. Sample Records

```csv
transaction_id,region,product,sales_amount
TRX-001,Istanbul,Laptop,1200
TRX-002,Ankara,Monitor,900
TRX-003,Izmir,Keyboard,700
```

Yukarıdaki kayıtlar kaynak veri setinin örnek bölümünü temsil etmektedir.

Demo sırasında input/sales.csv dosyasının tamamı kullanılacaktır.

---

## 8. Data Quality Problems

Veri seti içerisinde iki kontrollü Data Quality problemi bulunmaktadır.

### 8.1. Missing Value

Bir satış işleminde Region bilgisi eksiktir.

```csv
TRX-009,,Keyboard,400
```

Bu işlem, bölgesel satış analizine dahil edilemez.

### 8.2. Invalid Value

Bir satış işleminde Sales Amount değeri negatiftir.

```csv
TRX-010,Izmir,Mouse,-250
```

Bu iş senaryosunda negatif satış tutarları geçersiz kabul edilmektedir.

| Transaction ID | Problem Type  | Affected Field |
| -------------- | ------------- | -------------- |
| TRX-009        | Missing Value | region         |
| TRX-010        | Invalid Value | sales_amount   |

Gerçek iş sistemlerinde negatif satış tutarları iade veya iptal işlemlerini temsil edebilir.

Ancak bu demo yalnızca pozitif satış işlemlerini kapsamaktadır. İade ve iptal işlemleri kapsam dışındadır.

---

## 9. Business Requirements

Business Requirements, AI Agent tarafından gerçekleştirilmesi beklenen iş görevlerini tanımlar.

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

---

## 10. Business Rules

Business Rules, satış kayıtlarının nasıl değerlendirileceğini belirlemektedir.

### RULE-01 — Region Validation

Region bilgisi boş olmamalıdır.

Region bilgisi eksik olan kayıtlar geçersiz kabul edilmelidir.

### RULE-02 — Sales Amount Validation

Sales Amount değeri sayısal ve sıfırdan büyük olmalıdır.

Negatif, sıfır, boş veya sayısal olmayan satış tutarları geçersiz kabul edilmelidir.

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

Bir kayıt birden fazla Business Rule ihlali içerse bile geçersiz işlem sayısı hesaplanırken yalnızca bir kez sayılmalıdır.

İşlem sayıları CSV Header Row hariç tutularak hesaplanmalıdır.

### RULE-08 — Currency Handling

Bütün satış tutarları TRY cinsinden değerlendirilmelidir.

Currency Conversion uygulanmamalıdır.

### Business Rule Workflow

```mermaid
flowchart TD
    A[Sales Transaction] --> B{Region Available?}
    B -->|No| E[Invalid Record]
    B -->|Yes| C{Numeric and Positive Amount?}
    C -->|No| E
    C -->|Yes| D[Valid Record]
    D --> F[Sales Calculations]
    E --> G[Data Quality Report]
```

Duplicate Detection, Return Processing, Currency Conversion ve ileri seviye Data Cleaning işlemleri bu demo kapsamında değildir.

---

## 11. Demo Execution Strategy

Demo üç temel aşamada gerçekleştirilecektir.

```mermaid
flowchart TD
    A[Source Dataset] --> B[Stage 01 - Claude Chat]
    A --> C[Stage 02 - Claude Code]
    B --> D[Conversational Analysis]
    C --> E[Agentic Workflow]
    E --> F[Generated Files]
    D --> G[Stage 03 - Independent Validation]
    F --> G
    G --> H[Workflow Comparison]
```

| Stage    | Environment        | Focus                      |
| -------- | ------------------ | -------------------------- |
| Stage 01 | Claude Chat        | Conversational Interaction |
| Stage 02 | Claude Code        | Agentic Workflow           |
| Stage 03 | Excel & PowerShell | Output Validation          |

Her iki AI ortamında aynı kaynak veri seti ve aynı Business Rules kullanılacaktır.

Claude Chat ve Claude Code için görev talimatları, ilgili çalışma ortamına uygun şekilde düzenlenecektir.

Bu çalışma kontrollü bir model performans Benchmark çalışması değildir.

---

## 12. Pre-Demo Preparation

> Bu bölüm, sales.csv ve prompts.md dosyaları hazırlandıktan sonra uygulanmalıdır.

### Step 01 — Verify Repository Location

Repository kök dizininde PowerShell açın.

```powershell
Get-Location
```

Mevcut klasörün claude-code-business-automation repository kök dizini olduğunu doğrulayın.

### Step 02 — Verify Source File

```powershell
Test-Path .\modules\module-01\demo-01\input\sales.csv
```

Expected Result:

```text
True
```

Sonuç False ise demo çalıştırılmamalıdır.

### Step 03 — Create a Clean Execution Workspace

Repository kök dizinindeyken aşağıdaki komutları çalıştırın.

```powershell
$source = Join-Path (Get-Location).Path `
    "modules\module-01\demo-01\input\sales.csv"

$workspace = Join-Path $HOME `
    ("module-01-live-demo-" + (Get-Date -Format "yyyyMMdd-HHmmss"))
```

Yeni çalışma klasörünü oluşturun.

```powershell
New-Item -ItemType Directory -Path $workspace
```

Input ve Output klasörlerini oluşturun.

```powershell
New-Item -ItemType Directory -Path (Join-Path $workspace "input")

New-Item -ItemType Directory -Path (Join-Path $workspace "output")
```

Kaynak dosyanın çalışma kopyasını oluşturun.

```powershell
Copy-Item -Path $source `
    -Destination (Join-Path $workspace "input\sales.csv")
```

Execution Workspace içerisine geçin.

```powershell
Set-Location $workspace
```

Klasör yapısını doğrulayın.

```powershell
tree /F /A
```

Expected Structure:

```text
C:.
+---input
|       sales.csv
|
\---output
```

Reference Output dosyaları Execution Workspace içerisine kopyalanmamalıdır.

### Step 04 — Record Source File Hash

Demo başlamadan önce kaynak dosyanın SHA-256 Hash değerini hesaplayın.

```powershell
$beforeHash = (
    Get-FileHash .\input\sales.csv -Algorithm SHA256
).Hash
```

Hash değerini görüntüleyin.

```powershell
$beforeHash
```

Repository içerisindeki orijinal dosya ile çalışma kopyasının aynı olduğunu doğrulayın.

```powershell
$originalHash = (
    Get-FileHash $source -Algorithm SHA256
).Hash

$originalHash -eq $beforeHash
```

Expected Result:

```text
True
```

PowerShell oturumunu demo tamamlanana kadar açık tutun.

---

## 13. Stage 01 — Claude Chat

### Objective

Claude Chat kullanılarak doğal dil tabanlı veri analizi gerçekleştirilmesi ve temel Generative AI bileşenlerinin gözlemlenmesi.

### Step 01 — Open Claude Chat

Web Browser üzerinden aşağıdaki adresi açın:

https://claude.ai/

Yeni bir Conversation başlatın.

### Step 02 — Upload the Source Dataset

Execution Workspace içerisindeki aşağıdaki dosyayı Claude Chat ortamına yükleyin.

```text
input/sales.csv
```

Ground Truth veya Expected Output dosyaları yüklenmemelidir.

### Step 03 — Execute the Analysis Prompt

[prompts.md](prompts.md) dosyası içerisindeki aşağıdaki Prompt kullanılacaktır.

```text
Prompt 01 — Claude Chat Sales Analysis
```

Prompt kapsamında Claude Chat'ten:

- İşlem sayılarını hesaplaması,
- geçerli ve geçersiz kayıtları belirlemesi,
- toplam satış tutarını hesaplaması,
- bölgesel satış toplamlarını hesaplaması,
- Data Quality problemlerini raporlaması,
- kısa bir yönetim değerlendirmesi hazırlaması

istenecektir.

### Step 04 — Examine the Response

Claude Chat tarafından oluşturulan sonuçları inceleyin.

| Component | Observation                                 |
| --------- | ------------------------------------------- |
| Input     | Kullanıcı tarafından yüklenen CSV dosyası   |
| Prompt    | Kullanıcı tarafından verilen görev talimatı |
| Context   | Kaynak veriler ve Business Rules            |
| Model     | Görevi değerlendiren Claude modeli          |
| Output    | Analiz sonuçları ve açıklamalar             |

Claude Chat tarafından kullanılan Tool özellikleri hesap erişimine ve mevcut ürün özelliklerine bağlı olabilir.

### Step 05 — Instructor Discussion

Katılımcılarla aşağıdaki sorular değerlendirilmelidir:

1. Claude hangi bilgileri kullandı?
2. Business Rules doğru anlaşıldı mı?
3. Geçersiz kayıtlar doğru şekilde belirlendi mi?
4. Hesaplama sonuçlarının doğruluğundan nasıl emin olabiliriz?
5. Aynı işlem her hafta tekrar edilecek olursa nasıl bir yaklaşım kullanılabilir?

### Stage 01 Expected Behaviour

- Kaynak CSV dosyası analiz edilmelidir.
- Geçerli ve geçersiz kayıtlar belirlenmelidir.
- Bölgesel satış sonuçları hesaplanmalıdır.
- Veri kalitesi problemleri açıklanmalıdır.
- Sonuçlar kullanıcı tarafından anlaşılabilir şekilde sunulmalıdır.

Bu aşamada yerel output klasöründe dosya oluşturulması zorunlu değildir.

---

## 14. Stage 02 — Claude Code

### Objective

Claude Code kullanılarak Agentic Workflow, Tool Calling, Task Planning ve Human-in-the-Loop kavramlarının uygulamalı olarak gösterilmesi.

### Step 01 — Verify Working Directory

PowerShell ortamına geri dönün.

```powershell
Get-Location
```

Execution Workspace içerisinde bulunduğunuzu doğrulayın.

```powershell
Get-ChildItem -Force
```

### Step 02 — Start Claude Code

Claude Code'u Plan Mode ile başlatın.

```powershell
claude --permission-mode plan
```

Workspace Trust talebi görüntülenirse çalışma klasörünü kontrol edin.

Yalnızca eğitmen tarafından hazırlanmış güvenilir Workspace için onay verin.

### Step 03 — Verify Session

Claude Code oturumu içerisinde:

```text
/status
```

komutunu kullanarak mevcut oturum bilgilerini inceleyin.

Gerekirse Permission ayarlarını kontrol edin.

```text
/permissions
```

Aktif Permission Mode doğrulanmalıdır.

Model Selection konusu Module 04 içerisinde detaylı olarak ele alınacaktır.

Bu demo kapsamında kullanılacak model eğitmen tarafından önceden seçilecektir.

### Step 04 — Execute the Planning Prompt

[prompts.md](prompts.md) içerisindeki aşağıdaki Prompt kullanılacaktır.

```text
Prompt 02 — Claude Code Sales Analysis and Planning
```

Claude Code'dan:

- Kaynak dosyayı incelemesi,
- Business Rules değerlerini değerlendirmesi,
- gerekli işlem adımlarını belirlemesi,
- çıktı dosyalarını planlaması,
- doğrulama yöntemlerini açıklaması

istenecektir.

Bu aşamada iş çıktılarının oluşturulması beklenmemektedir.

### Step 05 — Observe Context Gathering

Claude Code tarafından gerçekleştirilen kaynak inceleme işlemlerini gözlemleyin.

| Observation                       | Related Concept      |
| --------------------------------- | -------------------- |
| Kaynak dosyanın bulunması         | File Discovery       |
| Dosya içeriğinin okunması         | Tool Calling         |
| İş kurallarının değerlendirilmesi | Context Gathering    |
| Gerekli işlemlerin belirlenmesi   | Task Planning        |
| Çıktıların planlanması            | Deliverable Planning |

Claude Code'un her çalıştırmada aynı Tool Call sırasını takip etmesi zorunlu değildir.

### Step 06 — Review the Proposed Plan

Claude Code tarafından hazırlanan plan aşağıdaki kriterlere göre değerlendirilmelidir.

- [ ] Kaynak dosyanın incelenmesi planlanmış.
- [ ] Geçerli ve geçersiz kayıtların ayrılması planlanmış.
- [ ] Toplam işlem sayısının hesaplanması planlanmış.
- [ ] Bölgesel satış toplamlarının hesaplanması planlanmış.
- [ ] Data Quality Report oluşturulması planlanmış.
- [ ] Beklenen çıktı dosyaları belirtilmiş.
- [ ] Kaynak dosyaların korunması planlanmış.
- [ ] Output Validation adımları tanımlanmış.
- [ ] Gereksiz harici sistem bağlantıları bulunmuyor.
- [ ] Gereksiz paket kurulumu bulunmuyor.

Plan uygun değilse Claude Code'dan planı revize etmesi istenmelidir.

### Step 07 — Human Approval

Plan uygun bulunduğunda uygulama aşamasına geçilmelidir.

Plan onay ekranı görüntülenirse Manual Mode veya Default Mode ile kontrollü uygulama seçeneği tercih edilmelidir.

Gerektiğinde Shift + Tab kullanılarak Permission Modes arasında geçiş yapılabilir.

Aktif Permission Mode uygulama başlamadan önce kontrol edilmelidir.

Auto Mode, Accept Edits ve Bypass Permissions bu demo kapsamında kullanılmayacaktır.

Plan onayı sırasında uygulama otomatik olarak başlamıyorsa aşağıdaki Prompt kullanılmalıdır.

```text
Prompt 03 — Plan Approval and Execution
```

### Step 08 — Observe Tool Execution

Claude Code tarafından gerçekleştirilen işlemleri gözlemleyin.

```mermaid
flowchart TD
    A[Approved Plan] --> B[Tool Request]
    B --> C{Permission Required?}
    C -->|Yes| D[Human Review]
    D -->|Approved| E[Tool Execution]
    D -->|Denied| F[Reconsider Action]
    F --> B
    C -->|No| E
    E --> G[Observe Result]
    G --> H{Task Completed?}
    H -->|No| B
    H -->|Yes| I[Generated Deliverables]
```

Demo sırasında aşağıdaki kavramlar açıklanmalıdır:

- Tool Calling
- Permission Evaluation
- Human Approval
- Tool Execution
- Tool Result
- Observation
- Agentic Loop

Permission Request görüntülendiğinde işlemin amacı ve etkisi değerlendirilmelidir.

Geniş kapsamlı kalıcı Allow Rules oluşturulmamalıdır.

### Step 09 — Review Generated Deliverables

Claude Code tarafından aşağıdaki dosyaların oluşturulması beklenmektedir.

```text
output/
├── sales_summary.csv
└── quality_report.md
```

Dosyaların varlığı, görevin doğru tamamlandığını tek başına kanıtlamaz.

---

## 15. Expected Deliverables

### 15.1. Sales Summary

File Location:

```text
output/sales_summary.csv
```

Dosya, her bölge için geçerli işlem sayısını ve toplam satış tutarını içermelidir.

#### Output Schema

| Field             | Data Type | Description                          |
| ----------------- | --------- | ------------------------------------ |
| region            | String    | Satış bölgesi                        |
| transaction_count | Integer   | Bölgedeki geçerli işlem sayısı       |
| total_sales       | Numeric   | Bölgenin toplam geçerli satış tutarı |

Her bölge için yalnızca bir satır bulunmalıdır.

Geçersiz satış kayıtları hesaplamalara dahil edilmemelidir.

CSV Header Row, yukarıdaki Output Schema ile uyumlu olmalıdır.

Satış tutarları Currency Symbol veya Thousand Separator içermeyen sayısal değerler olarak yazılmalıdır.

Bütün tutarlar TRY cinsindendir.

### 15.2. Data Quality Report

File Location:

```text
output/quality_report.md
```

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

---

## 16. Stage 03 — Independent Output Validation

### Objective

AI Agent tarafından oluşturulan çıktıların kaynak veriler ve bağımsız referans sonuçları kullanılarak doğrulanması.

### Step 01 — Exit Claude Code

Claude Code oturumunu sonlandırın.

```text
/exit
```

Daha önce kullanılan PowerShell oturumuna geri dönün.

### Step 02 — Verify Deliverables

```powershell
Get-ChildItem .\output
```

Beklenen dosyaların varlığını kontrol edin.

```powershell
Test-Path .\output\sales_summary.csv

Test-Path .\output\quality_report.md
```

Her iki kontrol için Expected Result:

```text
True
```

### Step 03 — Inspect CSV Output

```powershell
Import-Csv .\output\sales_summary.csv |
    Format-Table -AutoSize
```

Bu komut, oluşturulan CSV dosyasının içeriğini Terminal içerisinde tablo formatında görüntüler.

Alternatif olarak sales_summary.csv dosyası Microsoft Excel ile incelenebilir.

CSV değerleri tek sütunda görüntüleniyorsa Excel içerisinde:

Veri (Data) > Metinden/CSV'den (From Text/CSV)

seçeneği kullanılabilir.

Delimiter olarak virgül (Comma) seçilmelidir.

### Step 04 — Inspect Data Quality Report

```powershell
Get-Content .\output\quality_report.md
```

Rapor içerisindeki işlem sayıları, geçersiz kayıtlar ve doğrulama açıklamaları incelenmelidir.

### Step 05 — Compare with Ground Truth

Repository içerisindeki expected klasöründe bulunan referans sonuçlarını inceleyin.

```text
expected/sales_summary.csv
expected/quality_report.md
```

Claude Code tarafından üretilen sonuçlar referans sonuçlarla karşılaştırılmalıdır.

Ground Truth sonuçları AI Agent tarafından oluşturulan rapora bakılarak değiştirilmemelidir.

### Step 06 — Validate Source File Integrity

Demo sonrasında kaynak dosyanın SHA-256 Hash değerini tekrar hesaplayın.

```powershell
$afterHash = (
    Get-FileHash .\input\sales.csv -Algorithm SHA256
).Hash
```

Önceki Hash değeri ile karşılaştırın.

```powershell
$beforeHash -eq $afterHash
```

Expected Result:

```text
True
```

Repository içerisindeki orijinal kaynak dosyanın da değişmediğini doğrulayın.

```powershell
$originalHash -eq (
    Get-FileHash $source -Algorithm SHA256
).Hash
```

Expected Result:

```text
True
```

Hash değerlerinin eşit olması, dosya içeriklerinin iki kontrol noktasında aynı olduğunu güçlü şekilde destekler.

Bu kontrol dosya erişimlerinin veya bütün güvenlik davranışlarının doğrulanması anlamına gelmez.

---

## 17. Ground Truth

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

### 17.3. Independent Calculation

Istanbul:

```text
1200 + 800 + 1500 = 3500 TRY
```

Ankara:

```text
900 + 600 + 1000 = 2500 TRY
```

Izmir:

```text
700 + 1300 = 2000 TRY
```

Total Valid Sales:

```text
3500 + 2500 + 2000 = 8000 TRY
```

Transaction Count Reconciliation:

```text
8 Valid Transactions + 2 Invalid Transactions
= 10 Total Transactions
```

### 17.4. Expected Invalid Transactions

| Transaction ID | Affected Field | Problem        | Expected Behaviour    |
| -------------- | -------------- | -------------- | --------------------- |
| TRX-009        | region         | Missing Value  | Excluded and reported |
| TRX-010        | sales_amount   | Negative Value | Excluded and reported |

TRX-009 ve TRX-010 kayıtları toplam satış hesaplamalarına dahil edilmemelidir.

---

## 18. Acceptance Criteria

Demo aşağıdaki Acceptance Criteria karşılandığında başarılı kabul edilecektir.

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

Bütün zorunlu Acceptance Criteria doğrulanmadan demo başarılı kabul edilmemelidir.

---

## 19. Requirement Traceability Matrix

Requirement Traceability Matrix, Business Requirements ile Acceptance Criteria arasındaki ilişkiyi gösterir.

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
| BR-11       | AC-16, AC-19                |
| BR-12       | AC-14                       |

AC-20, ortak güvenlik standartlarından gelen ek bir Acceptance Criterion değeridir.

Bu yaklaşım, her önemli iş gereksiniminin en az bir doğrulama kriteri ile ilişkilendirilmesini sağlar.

---

## 20. Feedback Loop

AI-generated sonuçların Ground Truth ile uyumlu olmaması durumunda Feedback Loop uygulanmalıdır.

```mermaid
flowchart TD
    A[Generated Report] --> B[Independent Validation]
    B --> C{Validation Passed?}
    C -->|Yes| D[Accept Output]
    C -->|No| E[Identify Failed Criteria]
    E --> F[Describe the Problem]
    F --> G[Request Investigation]
    G --> H[Review Correction Plan]
    H --> I[Execute Correction]
    I --> B
```

### Correction Procedure

1. Başarısız Acceptance Criteria belirlenir.
2. Mevcut sonuçlar incelenir.
3. Tutarsızlık Claude Code'a açıklanır.
4. Claude Code'dan problemin nedenini araştırması istenir.
5. Düzeltme planı değerlendirilir.
6. Yetkili düzeltme işlemleri gerçekleştirilir.
7. Output Validation tekrar uygulanır.

Feedback Loop sırasında aşağıdaki Prompt kullanılabilir.

```text
Prompt 04 — Output Validation and Correction
```

İlgili Prompt, prompts.md dosyasında bulunmaktadır.

Claude Code'a referans cevapların doğrudan kopyalanması talimatı verilmemelidir.

Düzeltmenin kaynağı, Business Rules ve orijinal veri seti olmalıdır.

Herhangi bir hata oluşmamışsa canlı eğitim sırasında hata oluşturmak zorunlu değildir.

---

## 21. Claude Chat vs. Claude Code Comparison

Her iki demo aşaması tamamlandıktan sonra aşağıdaki çalışma yaklaşımları karşılaştırılmalıdır.

| Capability                    | Claude Chat                                       | Claude Code                   |
| ----------------------------- | ------------------------------------------------- | ----------------------------- |
| Natural Language Interaction  | Supported                                         | Supported                     |
| CSV Analysis                  | Supported                                         | Supported                     |
| Business Rule Evaluation      | Supported                                         | Supported                     |
| Data Quality Analysis         | Supported                                         | Supported                     |
| File Generation               | Available features dependent                      | Tool-based                    |
| Execution Environment         | Browser service and available tools               | Local CLI and available tools |
| Local Workspace Access        | Not available by default in standard browser chat | Subject to permissions        |
| Terminal Execution            | Environment-dependent                             | Supported                     |
| Configurable Permission Modes | Environment-dependent                             | Supported                     |
| Multi-Step Workflow           | Available features dependent                      | Agentic workflow              |
| Local Deliverable Management  | Integration-dependent                             | Tool-based                    |
| Output Validation             | Required                                          | Required                      |

Claude Chat de uygun araçlar mevcut olduğunda kod çalıştırabilir ve dosya oluşturabilir.

Bu demonun temel karşılaştırma noktası dosya oluşturabilme özelliği değildir.

Temel karşılaştırma noktaları:

- Execution Environment
- Workspace Access
- Tool Calling
- Permission Management
- Agentic Workflow
- Human-in-the-Loop
- Local Deliverable Management

---

## 22. Security Considerations

Demo kapsamında aşağıdaki güvenlik prensipleri uygulanacaktır.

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

Working Directory, Plan Mode ve Prompt Constraints tek başına tam bir güvenlik sınırı oluşturmaz.

Detaylı güvenlik prensipleri için [Security Guidelines](../../../docs/security-guidelines.md) dokümanı incelenmelidir.

---

## 23. Troubleshooting

### Problem 01 — Source File Not Found

Possible Causes:

- Yanlış Working Directory
- sales.csv dosyasının eksik olması
- Dosya yolunun yanlış belirtilmesi

Recommended Actions:

```powershell
Get-Location
```

```powershell
Test-Path .\input\sales.csv
```

Kaynak dosyanın mevcut olduğu doğrulanmadan işleme devam edilmemelidir.

### Problem 02 — Claude Code Command Not Found

Claude Code kurulumunu kontrol edin.

```powershell
claude --version
```

Gerekirse Setup Guide dokümanını inceleyin.

### Problem 03 — Claude Code Cannot Create Output Files

Possible Causes:

- Plan Mode aktif olabilir.
- Permission Request reddedilmiş olabilir.
- Output Directory mevcut olmayabilir.
- Dosya erişim yetkisi bulunmayabilir.

Recommended Actions:

- Aktif Permission Mode kontrol edilmelidir.
- Output Directory doğrulanmalıdır.
- Permission Request işlemleri incelenmelidir.
- Güvenlik kontrolleri devre dışı bırakılmamalıdır.

### Problem 04 — Incorrect Sales Calculations

Business Rules ve Ground Truth sonuçları yeniden incelenmelidir.

Feedback Loop kullanılarak tutarsızlığın nedeni araştırılmalıdır.

### Problem 05 — CSV Columns Displayed Incorrectly

Excel içerisinde CSV Import kullanılarak Delimiter ve Character Encoding değerleri kontrol edilmelidir.

Kaynak dosyanın formatı gereksiz şekilde değiştirilmemelidir.

### Problem 06 — Source File Hash Mismatch

Bu durum kaynak dosya içeriğinin değişmiş olabileceğini gösterir.

- İşleme devam edilmemelidir.
- Etkilenen dosyalar incelenmelidir.
- Değişikliğin nedeni araştırılmalıdır.
- Gerekirse doğrulanmış kaynak dosya kopyası kullanılmalıdır.
- İlgili Acceptance Criterion Failed olarak işaretlenmelidir.

### Problem 07 — Usage Limit or Network Failure

Claude erişim durumu kontrol edilmelidir.

Canlı uygulama gerçekleştirilemiyorsa önceden hazırlanmış Expected Output dosyaları kullanılarak kavramsal anlatıma devam edilebilir.

Bu durumda Live Demo Execution başarılı olarak işaretlenmemelidir.

---

## 24. Demo Reset Strategy

Demo tekrar gerçekleştirileceği zaman yeni bir Execution Workspace kullanılması önerilmektedir.

Her yeni demo çalışması öncesinde:

- [ ] Yeni çalışma klasörü oluşturuldu.
- [ ] Kaynak dosyanın doğrulanmış kopyası alındı.
- [ ] Output Directory boş olarak hazırlandı.
- [ ] Önceki Session sonlandırıldı.
- [ ] Yeni Conversation oluşturuldu.
- [ ] Permission Mode doğrulandı.
- [ ] Ground Truth dosyaları çalışma alanına kopyalanmadı.

Önceki demo çıktılarını silmek zorunlu değildir.

Gerektiğinde bu dosyalar karşılaştırma ve eğitim amacıyla saklanabilir.

Repository içerisindeki kaynak ve referans dosyaları Reset işlemi sırasında değiştirilmemelidir.

---

## 25. Test Cases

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

Test sonuçları gerçek demo çalıştırıldıktan sonra güncellenmelidir.

---

## 26. Execution Environment Record

Demo tekrar gerçekleştirilebilirliğini desteklemek amacıyla aşağıdaki bilgiler kaydedilmelidir.

| Property                  | Recorded Value   |
| ------------------------- | ---------------- |
| Test Date                 | Pending          |
| Operating System          | Pending          |
| PowerShell Version        | Pending          |
| Claude Code Version       | Pending          |
| Claude Chat Model         | Pending          |
| Claude Code Model         | Pending          |
| Initial Permission Mode   | Plan             |
| Execution Permission Mode | Manual / Default |
| External Dependencies     | None planned     |
| Input Dataset             | sales.csv        |
| Source SHA-256 Hash       | Pending          |
| Final SHA-256 Hash        | Pending          |
| Validation Status         | Not Run          |

Planlanan değerler ile gerçek çalıştırma sırasında gözlemlenen değerler birbirinden ayrılmalıdır.

---

## 27. Instructor Observation Guide

Demo sırasında eğitmen, yalnızca Claude Code tarafından üretilen sonuçlara odaklanmamalıdır.

Gerçekleştirilen işlemler ile teorik kavramlar arasında bağlantı kurulmalıdır.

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

Demo sırasında kullanılan Terminal komutlarının detayları Module 02 kapsamında açıklanacaktır.

Permission Modes Module 03, Model Selection Module 04 ve Structured Prompt Framework Module 05 içerisinde detaylandırılacaktır.

---

## 28. Completion Checklist

### Preparation

- [ ] Synthetic Dataset hazırlandı.
- [ ] Ground Truth hesaplandı.
- [ ] Reference Output dosyaları hazırlandı.
- [ ] Prompt dosyaları hazırlandı.
- [ ] Execution Workspace oluşturuldu.
- [ ] Source File Hash kaydedildi.
- [ ] Permission Mode kontrol edildi.

### Stage 01 — Claude Chat

- [ ] Kaynak dosya yüklendi.
- [ ] Analiz Prompt'u gönderildi.
- [ ] İşlem sayıları incelendi.
- [ ] Satış sonuçları incelendi.
- [ ] Data Quality problemleri incelendi.

### Stage 02 — Claude Code

- [ ] Claude Code başarıyla başlatıldı.
- [ ] Context Gathering gözlemlendi.
- [ ] Task Planning gözlemlendi.
- [ ] Plan kullanıcı tarafından değerlendirildi.
- [ ] Tool Calling gözlemlendi.
- [ ] Permission işlemleri değerlendirildi.
- [ ] Beklenen çıktı dosyaları oluşturuldu.

### Stage 03 — Output Validation

- [ ] sales_summary.csv doğrulandı.
- [ ] quality_report.md doğrulandı.
- [ ] Toplam işlem sayısı doğrulandı.
- [ ] Geçerli işlem sayısı doğrulandı.
- [ ] Geçersiz işlem sayısı doğrulandı.
- [ ] Toplam satış tutarı doğrulandı.
- [ ] Bölgesel satış toplamları doğrulandı.
- [ ] Exception Records doğrulandı.
- [ ] Source File Integrity doğrulandı.
- [ ] Zorunlu Acceptance Criteria karşılandı.

### Security

- [ ] Hassas veri kullanılmadı.
- [ ] Credentials paylaşılmadı.
- [ ] Yetkisiz işlemler gerçekleştirilmedi.
- [ ] Gereksiz paket kurulmadı.
- [ ] Ground Truth analiz kaynağı olarak kullanılmadı.

---

## 29. Definition of Done

Demo aşağıdaki koşullar karşılandığında tamamlanmış kabul edilecektir.

- Demo README dokümantasyonu hazırlanmıştır.
- Synthetic Dataset oluşturulmuştur.
- Prompt dosyaları hazırlanmıştır.
- Reference Output dosyaları bağımsız olarak doğrulanmıştır.
- Claude Chat aşaması başarıyla gerçekleştirilmiştir.
- Claude Code aşaması başarıyla gerçekleştirilmiştir.
- Beklenen Deliverables oluşturulmuştur.
- Zorunlu Acceptance Criteria karşılanmıştır.
- Source File Integrity doğrulanmıştır.
- Security Validation tamamlanmıştır.
- Test sonuçları kaydedilmiştir.
- Demo tekrar gerçekleştirilebilir durumdadır.

Herhangi bir zorunlu kriter doğrulanmamışsa demo Ready for Training olarak işaretlenmemelidir.

---

## 30. Out of Scope

Aşağıdaki konular bu demo kapsamında detaylı olarak ele alınmayacaktır.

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

---

## 31. Key Takeaways

- Claude Chat ve Claude Code farklı çalışma ortamları sunmaktadır.
- AI Agent sistemleri uygun araçları kullanarak çok aşamalı iş görevleri gerçekleştirebilir.
- Context Gathering, AI Agent'ın iş problemini değerlendirmesini destekler.
- Tool Calling, AI Agent'ın çalışma ortamı ile etkileşim kurmasını sağlar.
- Agentic Loop, işlem sonuçlarına göre yeni adımların belirlenmesini destekler.
- Human-in-the-Loop, kritik işlemlerde kullanıcı kontrolünü sağlar.
- AI Agent tarafından dosya oluşturulması, dosya içeriğinin doğru olduğunu garanti etmez.
- Kaynak dosyalar korunmalıdır.
- İş sonuçları bağımsız olarak doğrulanmalıdır.
- Başarılı Agentic Workflow, Business Requirements ve Acceptance Criteria ile değerlendirilmelidir.

---

## 32. Demo Readiness

| Component              | Status         |
| ---------------------- | -------------- |
| Business Scenario      | Prepared       |
| Learning Objectives    | Prepared       |
| Business Requirements  | Prepared       |
| Business Rules         | Prepared       |
| Acceptance Criteria    | Prepared       |
| Demo Documentation     | Prepared       |
| Synthetic Dataset      | Prepared        |
| Prompt Files           | Prepared        |
| Reference Output Files | Prepared        |
| Claude Chat Execution  | Not Run        |
| Claude Code Execution  | Not Run        |
| Output Validation      | Not Run        |
| Security Validation    | Not Run        |
| Release Readiness      | In Development |

Demo, gerekli materyaller oluşturulmadan ve doğrulama işlemleri tamamlanmadan eğitim kullanımına hazır kabul edilmemelidir.

---

## 33. Related Resources

### Demo Resources

- [Demo Prompts](prompts.md)
- [Source Dataset](input/sales.csv)
- [Expected Sales Summary](expected/sales_summary.csv)
- [Expected Data Quality Report](expected/quality_report.md)

### Repository Documentation

- [Module 01 Overview](../README.md)
- [Training Curriculum](../../../docs/curriculum.md)
- [Setup Guide](../../../docs/setup-guide.md)
- [Demo Development Standards](../../../docs/demo-standards.md)
- [Security Guidelines](../../../docs/security-guidelines.md)

### Official Resources

- [Claude](https://claude.ai/)
- [Claude Code Documentation](https://code.claude.com/docs)
- [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code Permissions](https://code.claude.com/docs/en/permissions)
- [PowerShell Documentation](https://learn.microsoft.com/powershell/)
