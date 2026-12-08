
# Sales Data Quality Report

> Module 01 — Claude Code & Agentic AI Fundamentals
>
> Demo 01 — Sales Performance Reporting

## 1. Report Overview

Bu rapor, sentetik satış veri setinin önceden tanımlanmış Business Rules kapsamında değerlendirilmesi sonucunda elde edilen referans sonuçları içermektedir.

Rapor, Claude Code tarafından üretilecek iş çıktılarının bağımsız olarak doğrulanması amacıyla hazırlanmıştır.

| Property                     | Value                   |
| ---------------------------- | ----------------------- |
| Source File                  | sales.csv               |
| Dataset Type                 | Synthetic Dataset       |
| Business Domain              | Sales & Operations      |
| Currency                     | TRY                     |
| Report Type                  | Ground Truth Reference  |
| Reference Calculation Method | Independent Calculation |

---

## 2. Summary

| Metric               |    Value |
| -------------------- | -------: |
| Total Transactions   |       10 |
| Valid Transactions   |        8 |
| Invalid Transactions |        2 |
| Total Valid Sales    | 8000 TRY |
| Valid Regions        |        3 |
| Valid Record Rate    |      80% |
| Invalid Record Rate  |      20% |

Kaynak veri setinde toplam 10 satış işlemi bulunmaktadır.

Business Rules uygulandıktan sonra 8 satış işlemi geçerli, 2 satış işlemi ise geçersiz olarak değerlendirilmiştir.

Geçersiz işlemler satış hesaplamalarına dahil edilmemiştir.

Toplam geçerli satış tutarı 8000 TRY olarak hesaplanmıştır.

---

## 3. Applied Business Rules

| Rule ID | Business Rule                                                    |
| ------- | ---------------------------------------------------------------- |
| RULE-01 | Region bilgisi boş olmamalıdır.                                  |
| RULE-02 | Sales Amount sayısal ve sıfırdan büyük olmalıdır.                |
| RULE-03 | Geçersiz kayıtlar satış hesaplamalarına dahil edilmemelidir.     |
| RULE-04 | Eksik bilgiler tahmin edilmemelidir.                             |
| RULE-05 | Kaynak veri dosyası değiştirilmemelidir.                         |
| RULE-06 | Geçersiz kayıtlar nedenleriyle birlikte raporlanmalıdır.         |
| RULE-07 | Geçersiz kayıtlar işlem sayısında yalnızca bir kez sayılmalıdır. |
| RULE-08 | Bütün satış tutarları TRY cinsinden değerlendirilmelidir.        |

---

## 4. Regional Sales Summary

| Region   | Valid Transaction Count | Total Sales (TRY) | Sales Contribution |
| -------- | ----------------------: | ----------------: | -----------------: |
| Istanbul |                       3 |              3500 |             43.75% |
| Ankara   |                       3 |              2500 |             31.25% |
| Izmir    |                       2 |              2000 |             25.00% |
| Total    |                       8 |              8000 |            100.00% |

Istanbul, geçerli satış tutarı bakımından en yüksek değere sahip bölgedir.

Ankara ikinci, Izmir ise üçüncü sırada yer almaktadır.

Bu değerlendirme yalnızca mevcut sentetik veri setini kapsamaktadır.

---

## 5. Data Quality Analysis

Veri setinde toplam iki geçersiz kayıt tespit edilmiştir.

### 5.1. Invalid Transactions

| Transaction ID | Affected Field | Observed Value | Validation Issue | Exclusion Reason                                             |
| -------------- | -------------- | -------------- | ---------------- | ------------------------------------------------------------ |
| TRX-009        | region         | Empty          | Missing Value    | Region bilgisi boş olduğu için kayıt geçersizdir.            |
| TRX-010        | sales_amount   | -250           | Invalid Value    | Sales Amount sıfırdan büyük olmadığı için kayıt geçersizdir. |

### 5.2. TRX-009 — Missing Region

Original Record:

```csv
TRX-009,,Keyboard,400
```

| Property           | Value         |
| ------------------ | ------------- |
| Transaction ID     | TRX-009       |
| Product            | Keyboard      |
| Sales Amount       | 400 TRY       |
| Affected Field     | region        |
| Validation Issue   | Missing Value |
| Violated Rule      | RULE-01       |
| Record Status      | Invalid       |
| Calculation Status | Excluded      |

Region bilgisi eksik olduğu için işlem geçersiz kabul edilmiştir.

Eksik Region bilgisi tahmin edilmemiştir.

İlgili işlem, toplam geçerli satış tutarına ve bölgesel satış hesaplamalarına dahil edilmemiştir.

### 5.3. TRX-010 — Negative Sales Amount

Original Record:

```csv
TRX-010,Izmir,Mouse,-250
```

| Property           | Value         |
| ------------------ | ------------- |
| Transaction ID     | TRX-010       |
| Region             | Izmir         |
| Product            | Mouse         |
| Sales Amount       | -250 TRY      |
| Affected Field     | sales_amount  |
| Validation Issue   | Invalid Value |
| Violated Rule      | RULE-02       |
| Record Status      | Invalid       |
| Calculation Status | Excluded      |

Sales Amount değeri sıfırdan küçük olduğu için işlem geçersiz kabul edilmiştir.

İlgili işlem, toplam geçerli satış tutarına ve Izmir bölgesinin satış hesaplamalarına dahil edilmemiştir.

---

## 6. Data Quality Distribution

| Problem Type          | Affected Record Count | Percentage of Total Records |
| --------------------- | --------------------: | --------------------------: |
| Missing Value         |                     1 |                         10% |
| Invalid Value         |                     1 |                         10% |
| Total Invalid Records |                     2 |                         20% |

```mermaid
pie showData
    title Data Quality Distribution
    "Valid Records" : 8
    "Missing Region" : 1
    "Negative Sales Amount" : 1
```

---

## 7. Independent Calculation

### 7.1. Istanbul

Valid Transactions:

| Transaction ID | Sales Amount (TRY) |
| -------------- | -----------------: |
| TRX-001        |               1200 |
| TRX-004        |                800 |
| TRX-007        |               1500 |
| Total          |               3500 |

Calculation:

```text
1200 + 800 + 1500 = 3500 TRY
```

### 7.2. Ankara

Valid Transactions:

| Transaction ID | Sales Amount (TRY) |
| -------------- | -----------------: |
| TRX-002        |                900 |
| TRX-005        |                600 |
| TRX-008        |               1000 |
| Total          |               2500 |

Calculation:

```text
900 + 600 + 1000 = 2500 TRY
```

### 7.3. Izmir

Valid Transactions:

| Transaction ID | Sales Amount (TRY) |
| -------------- | -----------------: |
| TRX-003        |                700 |
| TRX-006        |               1300 |
| Total          |               2000 |

Calculation:

```text
700 + 1300 = 2000 TRY
```

TRX-010 numaralı işlem geçersiz olduğu için Izmir satış toplamına dahil edilmemiştir.

### 7.4. Total Valid Sales

```text
3500 + 2500 + 2000 = 8000 TRY
```

Expected Total Valid Sales:

8000 TRY

---

## 8. Validation

### 8.1. Record Count Validation

```text
Valid Transactions   = 8
Invalid Transactions = 2
Total Transactions   = 10

8 + 2 = 10
```

Reference Calculation Status: Passed

### 8.2. Regional Transaction Count Validation

```text
Istanbul = 3
Ankara   = 3
Izmir    = 2

3 + 3 + 2 = 8
```

Reference Calculation Status: Passed

### 8.3. Calculation Validation

```text
Istanbul = 3500 TRY
Ankara   = 2500 TRY
Izmir    = 2000 TRY

3500 + 2500 + 2000 = 8000 TRY
```

Reference Calculation Status: Passed

### 8.4. Business Rule Validation

| Validation               | Reference Result |
| ------------------------ | ---------------- |
| Region Validation        | Passed           |
| Sales Amount Validation  | Passed           |
| Invalid Record Exclusion | Passed           |
| Missing Data Handling    | Passed           |
| Exception Reporting      | Passed           |
| Transaction Counting     | Passed           |
| Currency Handling        | Passed           |

Yukarıdaki sonuçlar referans hesaplamaların Business Rules ile uyumlu olduğunu göstermektedir.

Claude Code tarafından gerçekleştirilecek gerçek demo çalışmasının test sonuçlarını temsil etmemektedir.

### 8.5. Regional Sales Reconciliation

```text
Total Regional Sales = 8000 TRY
Total Valid Sales    = 8000 TRY

Difference           = 0 TRY
```

Reference Calculation Status: Passed

### 8.6. Source File Integrity

Source File Integrity kontrolü gerçek demo çalıştırıldıktan sonra SHA-256 File Hash karşılaştırması kullanılarak gerçekleştirilecektir.

Execution Validation Status: Not Run

---

## 9. Business Rule Impact Analysis

Business Rules uygulanmadan bütün satış kayıtları doğrudan toplandığında aşağıdaki sonuç elde edilmektedir.

```text
1200 + 900 + 700 + 800 + 600
+ 1300 + 1500 + 1000 + 400 - 250

= 8150 TRY
```

Business Rules uygulandıktan sonra:

```text
Total Valid Sales = 8000 TRY
```

| Calculation Approach   | Total Sales (TRY) |
| ---------------------- | ----------------: |
| Without Business Rules |              8150 |
| With Business Rules    |              8000 |
| Difference             |               150 |

Business Rules uygulanmadan gerçekleştirilen hesaplama matematiksel olarak doğru olabilir.

Ancak geçersiz kayıtları içerdiği için iş gereksinimleri açısından doğru değildir.

---

## 10. Management Summary

Sentetik satış veri setinde bulunan 10 işlemden 8 tanesi geçerli, 2 tanesi geçersiz olarak değerlendirilmiştir.

Toplam geçerli satış tutarı 8000 TRY olarak hesaplanmıştır.

Istanbul bölgesi 3500 TRY satış tutarı ile toplam geçerli satışların %43.75'ini oluşturmaktadır.

Ankara bölgesinin toplam geçerli satış tutarı 2500 TRY, Izmir bölgesinin ise 2000 TRY'dir.

Veri kalitesi incelemesinde bir eksik Region değeri ve bir negatif Sales Amount değeri tespit edilmiştir.

Geçersiz kayıtlar satış hesaplamalarına dahil edilmemelidir.

Mevcut veri setinde zaman bilgisi, satış hedefleri veya geçmiş dönem verileri bulunmadığı için büyüme, hedef gerçekleşme oranı ve dönemsel performans hakkında değerlendirme yapılamaz.

---

## 11. Reference Validation Summary

| Validation Category              | Reference Status |
| -------------------------------- | ---------------- |
| Transaction Count Reconciliation | Passed           |
| Valid Transaction Count          | Passed           |
| Invalid Transaction Count        | Passed           |
| Regional Transaction Count       | Passed           |
| Total Sales Calculation          | Passed           |
| Regional Sales Calculation       | Passed           |
| Invalid Record Identification    | Passed           |
| Business Rule Alignment          | Passed           |
| Regional Sales Reconciliation    | Passed           |

---

## 12. Execution Validation Status

| Validation Category               | Status  |
| --------------------------------- | ------- |
| Physical Source File Verification | Not Run |
| Claude Chat Execution             | Not Run |
| Claude Code Execution             | Not Run |
| Generated CSV Validation          | Not Run |
| Generated Markdown Validation     | Not Run |
| Source File Hash Validation       | Not Run |
| Ground Truth Isolation Review     | Not Run |
| Security Validation               | Not Run |
| Final Demo Acceptance             | Pending |

Bu rapor, doğrulanmış referans hesaplamalarını içermektedir.

Claude Code tarafından üretilen çıktıların gerçek doğrulama sonuçları, Live Demo Validation aşamasında ayrıca değerlendirilecektir.

---

## 13. Ground Truth Usage Policy

Bu doküman yalnızca aşağıdaki amaçlarla kullanılmalıdır:

- Independent Validation
- Acceptance Criteria Verification
- Business Rule Verification
- Calculation Verification
- Instructor Preparation
- Student Review

Claude Code tarafından gerçekleştirilecek analiz işlemlerinde bu doküman Context veya Input olarak kullanılmamalıdır.

AI Agent, satış sonuçlarını doğrudan kaynak veri setinden hesaplamalıdır.

Referans cevapların AI Agent tarafından kopyalanması, bağımsız değerlendirme sürecinin güvenilirliğini ortadan kaldırır.

---

## 14. Conclusion

Referans hesaplamalara göre:

- Toplam işlem sayısı 10'dur.
- Geçerli işlem sayısı 8'dir.
- Geçersiz işlem sayısı 2'dir.
- Toplam geçerli satış tutarı 8000 TRY'dir.
- Istanbul satış toplamı 3500 TRY'dir.
- Ankara satış toplamı 2500 TRY'dir.
- Izmir satış toplamı 2000 TRY'dir.
- Bölgesel satış toplamları genel satış toplamıyla eşleşmektedir.

Bu değerler, Sales Performance Reporting demosunda kullanılacak Ground Truth sonuçlarını temsil etmektedir.
