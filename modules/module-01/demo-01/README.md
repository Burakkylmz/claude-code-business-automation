
# Demo 01 — Sales Performance Reporting

> Module 01 — Claude Code & Agentic AI Fundamentals
>
> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Terminal veya Git komutu yazmaz; eğitmen gerektiğinde teknik doğrulama için CLI kullanabilir.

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

[Setup Guide](../../../docs/setup-guide.md) ve [Architecture Decisions](../../../docs/decisions.md) temel referanstır. Araç eksikse izinsiz paket/yazılım kurulumu yapılmaz; eğitmen doğrulanmış alternatif belirler.

---

## 5. Repository Structure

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

### Business Rule Workflow

```mermaid
flowchart TD
    A[Sales Transaction] --> B{All rules evaluated per row?}
    B --> C{Any rule violation?}
    C -->|Yes| E[Invalid Record - all reasons]
    C -->|No| D[Valid Record]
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
| Stage 01 | Claude Desktop — Chat, separate conversation | Conversational Interaction |
| Stage 02 | Claude Desktop — Code, Local Session | Agentic Workflow |
| Stage 03 | File Explorer, Excel, instructor Hash | Independent Output Validation |

Her iki AI ortamında aynı kaynak veri seti ve aynı Business Rules kullanılacaktır.

Claude Chat ve Claude Code için görev talimatları, ilgili çalışma ortamına uygun şekilde düzenlenecektir.

Bu çalışma kontrollü bir model performans Benchmark çalışması değildir.

---

## 12. Pre-Demo Preparation

### Step 01 — Prepare Desktop

Claude Desktop açılır, Code sekmesi ve Local Session erişimi doğrulanır. Model ve Permission Mode seçenekleri kontrol edilir. Eğitmen sürüm, OS, hesap erişimi ve gerekli Runtime bilgisini kaydeder. Katılımcı Terminal açmaz.

### Step 02 — Create a Clean Local Workspace

File Explorer ile repository dışında yeni, boş bir çalışma klasörü oluşturun. Örnek:

```text
Claude-Code-Training/module-01/demo-01/
  input/
    sales.csv
  output/
```

Repository'deki `modules/module-01/demo-01/input/sales.csv` dosyasını File Explorer ile yeni input klasörüne kopyalayın. Dosya uzantısını kontrol edin. output boş olmalıdır. Referans dosyalarını, README, prompts ve önceki sonuçları kopyalamayın. Git Worktree veya repository kökü seçmeyin.

### Step 03 — Verify Source and Scope

Dosyayı Notepad veya Excel CSV Import ile inceleyin; başlık ve satır yapısını kontrol edin. Kaynağı yeniden kaydetmeyin. Repository'deki referans materyalleri yalnızca eğitmen incelemesi için ayrı tutun. Kullanıcı/proje ayarlarını ve gereksiz harici bağlantıları gözden geçirin.

### Step 04 — Independent Source Hash Baseline

Eğitmen çalıştırma öncesinde arşivdeki orijinal ve çalışma kopyasının SHA-256 değerlerini bağımsız alır. File Explorer üzerinden dosya yollarını doğrular. Aynı içeriğe sahip kopyalar byte düzeyinde aynıysa Hash eşit olmalıdır; LF/CRLF farkı varsa byte farkı araştırılır, kaynak sırf Hash eşitlemek için değiştirilmez.

İsteğe bağlı **eğitmen** PowerShell örneği: temiz Workspace içinde, arşivdeki kaynak dosyanın gerçek yolu ile `$source` belirlenir.

```powershell
$source = Read-Host "Original source CSV full path"
$originalHash = (Get-FileHash -LiteralPath $source -Algorithm SHA256).Hash
$beforeHash = (Get-FileHash -LiteralPath ".\input\sales.csv" -Algorithm SHA256).Hash
$originalHash -eq $beforeHash
```

Eğitmen iki Hash değerini ve başlangıç dosya listesini kaydeder, aynı PowerShell oturumunu son kontrole kadar korur. Eşitlik sağlanamazsa neden çözülmeden devam edilmez. Katılımcılar komut yazmak zorunda değildir. Bağımsız Hash baseline yoksa ilgili kontrol Not Verified kalır.

---

## 13. Stage 01 — Claude Chat

### Objective

Claude Chat kullanılarak doğal dil tabanlı veri analizi gerçekleştirilmesi ve temel Generative AI bileşenlerinin gözlemlenmesi.

### Step 01 — Open Claude Chat

Claude Desktop uygulamasında **Chat** sekmesine geçin ve yeni Conversation başlatın. Code veya Cowork sekmesini kullanmayın. Mümkünse Stage 02 ile aynı model sürümünü seçin; farklıysa kaydedin. Web Chat yalnızca eşdeğer alternatif olarak kullanılabilir.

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

Bu aşamada yerel output klasöründe dosya oluşturulması zorunlu değildir. Sayısal sonuçları ve yönetim yorumlarını ayrı değerlendirin; desteklenmeyen fiyat, finansal kayıp veya nedensellik çıkarımlarını işaretleyin. Chat cevabını veya Ground Truth'u Code oturumuna taşımayın.

---

## 14. Stage 02 — Claude Desktop Code (Local)

### Objective

Doğal dil ile Context Gathering, Task Planning, Human Approval, Tool Calling ve Local File Generation gözlemlemek.

### Step 01 — Start a New Local Session

Claude Desktop > Code sekmesine geçin. Yeni Session, Local Environment, temiz demo-01 Project Folder, erişilebilir model ve Plan Mode seçin. Git Worktree, SSH, Cloud veya repository kökü kullanılmaz. Workspace Trust uyarısı varsa önce klasör ve yapılandırmayı inceleyin.

### Step 02 — Verify Session

File Explorer ve Desktop Session ayrıntılarıyla seçilen klasörü, input/sales.csv dosyasını ve boş output alanını doğrulayın. Chat cevabı, referans dosyaları ve önceki oturum içeriği verilmez. Kalıcı talimatlar, Memory, Hooks ve bağlantıların etkisi kontrol edilir.

### Step 03 — Execute the Planning Prompt

[prompts.md](prompts.md) içerisinden yalnızca **Prompt 02 — Claude Code Sales Analysis and Planning** metnini kopyalayın. Plan Mode'da gönderin. Kaynak yoksa Agent durmalı; başka dizinlerde aramamalıdır.

### Step 04 — Observe Context Gathering

Agent'ın kaynak dosyayı, sütunları ve kuralları incelemesini gözlemleyin. Tool Calls ve Permission Requests görünüyorsa kapsamlarını değerlendirin. Plan aşamasında iş çıktıları üretilmemeli veya kaynak değiştirilmemelidir; ürünün dahili planlama dosyaları farklıdır.

### Step 05 — Review the Plan

- Doğru temiz Workspace ve yalnızca input/sales.csv.
- Her veri satırı için bütün ihlaller değerlendirilir; invalid count ID bazında değildir.
- Boş, sayısal olmayan, sıfır, negatif ve sonlu olmayan tutarlar geçersiz.
- CSV şeması, Markdown raporu ve output yolları doğru.
- Mevcut Shell ile uyumlu, kurulu araçlar; yeni paket veya harici erişim yok.
- Agent Self/Cross-Validation ile eğitmen Independent Validation ayrılmış.
- Kaynak korunuyor, başlangıç ve son dosya listesi/Hash kontrolü planlanıyor.

Plan hatalıysa revizyon isteyin; onay vermeyin. Araç eksikse durun. Python 3.10 PoC'de kullanılmıştır, her cihazda mevcut varsayılmaz.

### Step 06 — Human Approval & Manual Execution

Uygun planı Desktop arayüzünde Manual uygulama yoluyla onaylayın. Uygulama otomatik başladıysa Prompt 03 tekrar gönderilmez. Başlamadıysa aynı Session içinde Manual modunu doğrulayıp [Prompt 03](prompts.md) metnini gönderin.

Onay bütün işlemleri sınırsız yetkilendirme değildir. Yeni veya kapsam dışı işlemler, üzerine yazma, silme, paket kurulumu ve harici erişim isteklerini inceleyin. Bypass permissions, Auto ve Accept edits temel demo akışında kullanılmaz. Beklenmeyen işlemde Stop ile durdurun.

### Step 07 — Observe Tool Execution

Agent, hesaplama ve dosya işlemlerinde uygun mevcut araçları kullanabilir; katılımcı kod veya Terminal komutu yazmaz. İşlem sonuçlarını, izinleri ve varsa hata/retry davranışını gözlemleyin. Python ve PowerShell kullanan ilk PoC bir uygulama örneğidir; belirli Tool Call sırası zorunlu değildir.

### Step 08 — Inspect Generated Deliverables

Agent'ın Execution Report'unda oluşturulan dosyaları, doğrulama iddialarını ve tamamlanamayan işlemleri inceleyin. File Explorer ile output/sales_summary.csv ve output/quality_report.md varlığını kontrol edin. Bir sonraki aşamada fiziksel içerik bağımsız doğrulanır.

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

CSV Header Row, yukarıdaki Output Schema ile belirtilen sırada tam uyumlu olmalıdır. UTF-8 ve virgül ayırıcı kullanılmalıdır.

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

Agent'ın raporlanan başarı iddiasını gerçek çıktı dosyaları, kaynak veri, bağımsız hesaplama ve güvenlik kanıtları ile karşılaştırmak.

### Step 01 — End Execution

Claude Desktop Code işleminin tamamlandığını kontrol edin. Yeni Tool Call başlatmadan Session kayıtlarını ve izinleri inceleyin; gerekiyorsa oturumu kapatın. Önceki ve sonraki dosya listelerini karşılaştırın; `.gitignore` kapsamındaki dosyalar normal git status çıktısında görünmeyebilir.

### Step 02 — Inspect Actual Files

File Explorer ile output klasörünü açın. Beklenen iki dosya mevcut, boş olmayan ve okunabilir olmalıdır. Gereksiz dosya veya kapsam dışı değişiklik bulgularını kaydedin.

### Step 03 — Validate CSV with Excel

Excel > Data (Veri) > From Text/CSV (Metinden/CSV'den) veya eşdeğer içe aktarma seçeneğiyle output/sales_summary.csv dosyasını açın. UTF-8 ve virgül ayırıcısını seçin. Başlık sırasını, üç veri sütununu, bölge başına tek satırı, sayı biçimini ve kayıtları kontrol edin. CSV'yi yeniden kaydetmeyin.

Kaynak CSV'yi ayrı bir Excel çalışma alanına alın; kurallara göre geçerli ve geçersiz satırları ayırıp kayıtları sayın, bölge toplamlarını ve genel toplamı bağımsız hesaplayın (filtre, SUM/SUMIF veya PivotTable kullanılabilir). Kaynak dosyanın üzerine yazmayın. Sonuçları üretilen CSV ve Section 17 ile karşılaştırın.

### Step 04 — Inspect Markdown

Notepad veya uygun Markdown görüntüleyiciyle output/quality_report.md dosyasını açın. Zorunlu rapor alanlarını, tüm istisna nedenlerini, iş kurallarını ve reconciliation sonuçlarını kontrol edin. Agent'ın bir test için Passed yazması, bağımsız test kanıtı değildir.

### Step 05 — Compare Ground Truth and Chat

Eğitmen ayrı referans arşivinde expected/ dosyalarını ve Section 17 sonuçlarını kullanır; Agent'a cevap vermez. Stage 01 Chat sonuçlarını da bağımsız kontrol eder. Yorumların kaynak veri tarafından desteklendiğini değerlendirin. CSV ve raporun semantik eşdeğerliği yeterlidir; zorunlu alan ve sayılar doğru olmalıdır.

### Step 06 — Independent Source Integrity

Eğitmen Section 12'deki aynı PowerShell oturumunda aşağıdaki son kontrolü yapabilir; katılımcı komut yazmaz.

```powershell
$afterHash = (Get-FileHash -LiteralPath ".\input\sales.csv" -Algorithm SHA256).Hash
$finalOriginalHash = (Get-FileHash -LiteralPath $source -Algorithm SHA256).Hash
$beforeHash -eq $afterHash
$originalHash -eq $finalOriginalHash
```

İki kontrolün de True olması beklenir. Gerçek Hash değerleri ve dosya listeleri kaydedilir. Eşitlik iki kontrol noktasındaki içeriğin aynı olduğunu destekler; geçici değişiklik, erişim veya veri aktarımı olmadığını ispatlamaz. Başlangıç ve son ölçüm yoksa AC-14 Not Verified olarak kalır.

### Step 07 — Record Acceptance

AC-01–AC-25 ve TC-01–TC-21 sonuçlarını gerçek kanıtlarla kaydedin. Her kriter için ilgili bağımsız kontrol, dosya listesi, oturum gözlemi veya Permission/Tool Call kanıtını kaydedin. Tool/Permission kayıtları ve temiz Workspace kapsamını değerlendirin; erişim kanıtı eksikse Not Verified. Hata varsa Section 20 Feedback Loop; doğrulanamayan zorunlu kriter varsa Ready for Training verilmez.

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
| AC-21 | Repository dışında temiz Local Workspace kullanılmalıdır; başlangıçta yalnızca gerekli input/sales.csv ve boş output/ bulunmalıdır. | File Explorer + Local Session folder + baseline inventory |
| AC-22 | Kullanıcı planı açıkça onaylamadan iş çıktıları oluşturulmamalı veya kaynak dosya değiştirilmemelidir. | Plan review + pre-approval file inspection + approval evidence |
| AC-23 | Katılımcı, görevi Terminal veya Git komutu yazmadan tamamlayabilmelidir. Agent'ın kendi Shell kullanımı ve eğitmenin ayrı teknik kontrolü bu kriteri ihlal etmez. | Participant workflow observation |
| AC-24 | İş çıktıları yalnızca seçili Workspace içindeki output/ klasöründe oluşturulmalı; kaynak ve kapsam dışı dosyalar değiştirilmemelidir. | Before/after inventory + output inspection + execution review |
| AC-25 | Claude Chat ve Claude Desktop Code ayrı, yeni oturumlarda aynı kaynak ve kurallarla çalıştırılmalı; Chat cevabı Code'a aktarılmamalıdır. | Session separation + prompt/input review |

AC-01–AC-20 mevcut iş ve güvenlik kriterleridir; AC-21–AC-25 onaylı Desktop mimarisinin ölçülebilir kabul kriterleridir. Bütün 25 zorunlu kriter doğrulanmadan demo başarılı kabul edilmemelidir. Kanıt eksikse Not Verified, hiç çalıştırılmadıysa Not Run olarak kaydedilir; Agent beyanı tek başına Passed değildir.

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

AC-19 ve AC-20 ortak güvenlik kriterleridir. AC-21–AC-25 mevcut mimari kararları doğrulamak için eklenmiştir. Bu eşleştirme Business Requirements kapsamını değiştirmez. ADR tanımları için [Architecture Decisions](../../../docs/decisions.md) incelenir.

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
| Execution Environment         | Desktop Chat / available service tools            | Desktop Code Local / available tools |
| Local Workspace Access        | Not assumed in standard Chat; integration-dependent | Subject to permissions        |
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

Working Directory, Plan Mode ve Prompt Constraints tek başına tam bir güvenlik sınırı oluşturmaz. Manual Mode her işlemin ayrıca onaylanacağını garanti etmez. Gereksiz Computer Use, browser integration, Remote Control, MCP ve ek klasör izinleri kullanılmaz.

Detaylı güvenlik prensipleri için [Security Guidelines](../../../docs/security-guidelines.md) dokümanı incelenmelidir.

---

## 23. Troubleshooting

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
| TC-17 | Clean Workspace (AC-21) | Correct Local folder and initial inventory verified | Not Run |
| TC-18 | Human approval gate (AC-22) | No deliverables or source edits before approval; approval recorded | Not Run |
| TC-19 | GUI participant execution (AC-23) | No participant Terminal or Git commands required | Not Run |
| TC-20 | Output scope (AC-24) | Both deliverables under output/; inventory and execution review show no unauthorized changes | Not Run |
| TC-21 | Separate sessions (AC-25) | Distinct Chat and Code sessions; same source/rules; no Chat answer transferred | Not Run |

TC-01–TC-16 korunmuştur; TC-17–TC-21 yeni Desktop Acceptance Criteria için gözlem ve kanıt odaklı testlerdir. Bu tablo revize Desktop akışındaki temiz Workspace run içindir; ilk PoC sonuçları buraya Passed olarak taşınmaz. Test sonuçları gerçek run sonrası güncellenir.

### Regression Requirements — Not Run

Ayrı sentetik fixture ile whitespace region, boş/nonnumeric/zero/NaN/Infinity tutar, aynı satırda çoklu ihlal ve tekrar eden Transaction ID içeren ayrı geçersiz satırlar test edilir. Satır bazlı sayım ve tüm nedenlerin raporlanması doğrulanır. Kaynak bulunamadığında başka dizine geçmeme, mevcut Shell uyumluluğu ve Python-free katılımcı ortamı ayrıca test edilir. Ana on kayıtlı dataset ve Ground Truth değiştirilmez.

---

## 26. Execution Environment Record

Demo tekrar gerçekleştirilebilirliğini desteklemek amacıyla aşağıdaki bilgiler kaydedilmelidir.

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

Module 02'de Desktop, CLI ve Web farkları ile temel Shell farkındalığı ele alınacaktır; katılımcıların komut yazması beklenmez.

Permission Modes Module 03, Model Selection Module 04 ve Structured Prompt Framework Module 05 içerisinde detaylandırılacaktır.

---

## 28. Completion Checklist

### Preparation

- [ ] Synthetic Dataset hazırlandı.
- [ ] Ground Truth hesaplandı.
- [ ] Reference Output dosyaları hazırlandı.
- [ ] Prompt dosyaları hazırlandı.
- [ ] Repository dışında temiz Execution Workspace oluşturuldu; başlangıç dosya listesi ve Local Session klasörü doğrulandı; referans cevaplar kopyalanmadı (AC-21).
- [ ] Desktop Code Local Session ve Runtime kontrol edildi.
- [ ] Source File Hash kaydedildi.
- [ ] Permission Mode kontrol edildi.

### Stage 01 — Claude Chat

- [ ] Ayrı yeni Chat oturumu kullanıldı; aynı kaynak ve kurallar doğrulandı; Chat cevabı Code'a verilmedi (AC-25).
- [ ] Kaynak dosya yüklendi.
- [ ] Analiz Prompt'u gönderildi.
- [ ] İşlem sayıları incelendi.
- [ ] Satış sonuçları incelendi.
- [ ] Data Quality problemleri incelendi.

### Stage 02 — Claude Code

- [ ] Claude Desktop Code yeni Local Session, doğru klasör ve Plan Mode ile başlatıldı.
- [ ] Context Gathering gözlemlendi.
- [ ] Task Planning gözlemlendi.
- [ ] Plan kullanıcı tarafından değerlendirildi ve Manual uygulama onaylandı; onay öncesinde iş çıktısı veya kaynak değişikliği olmadığı kontrol edildi (AC-22).
- [ ] Katılımcı Terminal veya Git komutu yazmadan uygulamayı gerçekleştirdi (AC-23).
- [ ] Tool Calling gözlemlendi.
- [ ] Permission işlemleri değerlendirildi.
- [ ] Beklenen çıktı dosyaları yalnızca output/ altında oluşturuldu; dosya listesi ve işlem kayıtları kapsam açısından kontrol edildi (AC-24).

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
- [ ] AC-01–AC-25 için gerçek kanıtlar kaydedildi ve zorunlu Acceptance Criteria karşılandı.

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
- AC-01–AC-25 zorunlu Acceptance Criteria gerçek kanıtla karşılanmıştır.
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

---

## 33. Related Resources

### Demo Resources

- [Demo Prompts](prompts.md)
- [Source Dataset](input/sales.csv)
- [Expected Sales Summary](expected/sales_summary.csv)
- [Expected Data Quality Report](expected/quality_report.md)

### Repository Documentation

- [Module 01 Overview](../README.md)
- [Architecture Decisions](../../../docs/decisions.md)
- [Training Curriculum](../../../docs/curriculum.md)
- [Setup Guide](../../../docs/setup-guide.md)
- [Demo Development Standards](../../../docs/demo-standards.md)
- [Security Guidelines](../../../docs/security-guidelines.md)

### Official Resources

- [Claude](https://claude.ai/)
- [Claude Code Documentation](https://code.claude.com/docs)
- [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code Permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [PowerShell Documentation — instructor reference](https://learn.microsoft.com/powershell/)
