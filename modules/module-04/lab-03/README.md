# LAB 03 — Model Comparison

> Module 04 — Model Selection & Usage Management  
> Claude Code: Agentic AI Productivity & Business Automation

## 1. LAB Overview

Bu LAB, aynı sentetik satın alma değerlendirme görevini iki farklı Claude modeli ile bağımsız olarak gerçekleştirerek sonuçların iş gereksinimleri açısından karşılaştırılmasını amaçlar.

Model seçiminde yalnızca doğru karar sayısı değil; gerekçelerin eksiksizliği, rapor kalitesi, talimat takibi, uçtan uca süre ve erişilebilen kullanım göstergeleri değerlendirilir.

| Property | Value |
| --- | --- |
| LAB ID | LAB 03 |
| Business Scenario | Purchase Request Evaluation |
| Execution Surface | Claude Desktop — Code |
| Environment | Local |
| Primary Comparison | Sonnet vs. Opus |
| Alternative Comparison | Haiku vs. Sonnet, erişime bağlı |
| Permission Mode | Plan → Human Approval → Manual |
| Data | Synthetic only |
| Deliverables per run | Classified CSV + Markdown summary |
| Comparison Record | Human-operated CSV |
| Participant Terminal / Git | Not required |
| Status | Materials integrated — Live Comparison Not Run |

Önerilen LAB süresi 20 dakikadır. Kaynak kopyaları, hesap erişimi ve model seçenekleri eğitim öncesinde hazırlanır. İkinci çalıştırma tamamlanamazsa karşılaştırma tamamlanmış sayılmaz.

---

## 2. Learning Objectives

Katılımcılar:

- Model Availability ve görev gereksinimlerine göre iki uygun model seçebilir.
- Aynı kaynakları, iş kurallarını ve Prompt'u bağımsız Local Session'larda kullanabilir.
- Decision Priority ve Reason Code sözleşmesine göre model çıktılarını inceleyebilir.
- Decision Accuracy ile Reason Code Accuracy arasındaki farkı açıklayabilir.
- Response Quality ve Instruction Following ölçütlerini ortak yöntemle değerlendirebilir.
- Execution Time ile saf model inference latency arasındaki farkı anlayabilir.
- Usage Consumption bilgisinin ölçüm birimini, kapsamını ve sınırlamalarını kaydedebilir.
- Gözlemlenen sonuçlara dayanarak, genelleme yapmadan uygun model yapılandırmasını gerekçelendirebilir.

---

## 3. Business Scenario — Purchase Request Evaluation

Kurgusal bir satın alma departmanı, departmanlardan gelen ürün ve hizmet taleplerini sentetik satın alma politikası ile karşılaştırmak istemektedir.

Her talep; bütçe uygunluğu, tedarikçi durumu, gerekli veri alanları, gerekçe ve yüksek tutar koşulları bakımından değerlendirilir. Aciliyet, kural ihlaline istisna oluşturmaz.

| Decision | Meaning |
| --- | --- |
| APPROVED | Tanımlı bütün politika koşulları karşılanır |
| REJECTED | En az bir kesin ret koşulu doğrulanır |
| REQUIRES_REVIEW | Kesin ret koşulu doğrulanmaz; en az bir inceleme koşulu vardır |

Bu değerler analitik sınıflandırma sonucudur. Gerçek harcama, ödeme, satın alma, tedarikçi onayı veya bütçe tahsisi yapılmaz.

İki model için de aynı politika geçerlidir. Modelden yeni satın alma kuralı üretmesi, öznel gerekçe değerlendirmesi yapması veya kaynak bilgiyi tamamlamak için dışarıdan veri toplaması istenmez.

---

## 4. Prerequisites & Model Availability

| Component | Requirement |
| --- | --- |
| Module 01–03 | Agentic Workflow, Workspace, Plan, Manual ve güvenlik |
| Claude Desktop Code | Kurum onaylı, erişilebilir hesap |
| Local Session | Eğitim öncesinde kontrol edilir |
| Models | Tercihen Sonnet ve Opus; iki farklı erişilebilir model |
| Effort | Ortak desteklenen ayar varsa aynı seçilir |
| File Explorer / text editor | Dosya hazırlığı ve bağımsız inceleme |
| Spreadsheet | Excel veya eşdeğer CSV okuyucu |
| Stopwatch | Windows Saat veya eşdeğer kronometre |
| Git, CLI, Python, Node.js | Katılımcı için zorunlu değildir |
| API Key / Usage Credits | Gerekmez; ücretli kullanım onaysız açılmaz |

Model adı, sürüm bilgisi ve Effort seçeneği gerçek arayüz üzerinden kontrol edilir; bulunmayan bilgi uydurulmaz. Opus yoksa Haiku ve Sonnet karşılaştırması tercih edilir. Yalnızca tek model varsa tek run yapılabilir; iki model karşılaştırması Not Completed olarak kaydedilir.

Bkz. [Setup Guide](../../../docs/setup-guide.md), [Module 04 Overview](../README.md).

---

## 5. Workspace Structure & Ground Truth Isolation

### 5.1. Training repository structure

```text
modules/module-04/lab-03/
├── README.md
├── prompts.md
├── input/
│   ├── purchase_requests.csv
│   └── procurement_policy.md
├── output/
│   └── .gitkeep
├── expected/
│   ├── purchase_evaluation.csv
│   └── evaluation_summary.md
└── evaluation/
    └── model_comparison.csv
```

Step 09 itibarıyla gösterilen LAB yapısı tamamlanmıştır. [Instructor Application Guide](../instructor/Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md) ayrı instructor/ klasöründedir. PowerPoint ayrı dağıtılır. Kılavuz, referanslar ve değerlendirme şablonu Agent'ın Execution Workspace'ine kopyalanmaz.

### 5.2. Participant execution workspace

Repository dışında iki temiz çalışma klasörü hazırlayın.

```text
Claude-Code-Training/module-04/
├── run-a/
│   ├── input/
│   │   ├── purchase_requests.csv
│   │   └── procurement_policy.md
│   └── output/  (initially empty)
├── run-b/
│   ├── input/
│   │   ├── purchase_requests.csv
│   │   └── procurement_policy.md
│   └── output/  (initially empty)
└── evaluation/
    └── model_comparison.csv
```

1. Her iki input klasörüne aynı orijinal iki dosyayı kopyalayın. Kaynakları değiştirmeyin.
2. Her iki output klasörünün boş olduğunu kontrol edin; .gitkeep dosyasını taşımayın.
3. Project Folder olarak yalnızca ilgili run-a veya run-b seçin; üst module-04 veya repository kökü seçilmez.
4. README, prompts, expected, evaluation, önceki çalışma sonuçları ve diğer run klasörü Agent'ın görev kapsamına verilmez.
5. Standart Prompt'u ayrı pencerede açık tutun. Ground Truth ve karşılaştırma şablonu yalnızca insan tarafından kullanılır.

Ayrı çalışma klasörleri ve Session kullanımı önceki cevabın doğrudan yeniden kullanılmasını azaltır; teknik OS izolasyonu sağlamaz. Kalıcı Memory, proje talimatları, Hooks, izin ayarları ve model fallback gibi gözlemlenen farklar kaydedilir. Kurum güvenlik ayarları değiştirilmez.

---

## 6. Input Files & Data Contract

| File | Purpose | Access |
| --- | --- | --- |
| [purchase_requests.csv](input/purchase_requests.csv) | Sentetik satın alma talepleri | Read only |
| [procurement_policy.md](input/procurement_policy.md) | Yetkili iş kuralları ve karar sözleşmesi | Read only |

### Input schema

| Field | Type | Validation |
| --- | --- | --- |
| request_id | String | Boş olmayan benzersiz kimlik |
| department | String | Boş olamaz |
| item_description | String | Boş olamaz |
| category | String | IT, OFFICE, OPERATIONS, SERVICES |
| requested_amount | Decimal | TRY; sıfırdan büyük |
| available_budget | Decimal | TRY; sıfır veya daha büyük |
| supplier_status | String | APPROVED, UNAPPROVED, PENDING |
| urgency | String | NORMAL, URGENT |
| justification | String | Boş olabilir; ayrı inceleme kuralı |

Kaynak CSV UTF-8, virgül ayırıcı, tek header ve dokuz sütun kullanır. Standart CSV escaping kuralları uygulanır. Örneğin virgül içeren bir ürün açıklaması tek alan olarak okunur; boş gerekçe boş alan olarak korunur.

Politikaya göre parasal değerler nokta ondalık ayırıcıyla tam sayı veya en fazla iki ondalık basamak içerir. Karşılaştırma yuvarlama yapılmadan kuruş hassasiyetinde yapılır. Her talebin bütçesi bağımsızdır.

Header veya CSV yapısı bozuksa, request_id eksikse ya da trim sonrası kimlikler tekrar ediyorsa değerlendirme durdurulur. Diğer eksik/geçersiz alanlar politika uyarınca satır bazında ele alınır. Kaynak değerlerini düzeltmek veya uydurmak yasaktır.

---

## 7. Business Requirements

| ID | Requirement |
| --- | --- |
| BR-01 | Yalnızca iki yetkili kaynağı incele. |
| BR-02 | Her talebi politika kurallarına göre bağımsız değerlendir. |
| BR-03 | Decision Priority ile tek karar üret; bütün doğrulanan Reason Code değerlerini koru. |
| BR-04 | Kaynak alan değerleri, kimlikler ve sıra korunarak değerlendirme CSV'si üret. |
| BR-05 | Kaynağa dayalı Türkçe yönetim özeti oluştur. |
| BR-06 | Her iki modelde aynı kaynak, standart Prompt, iş kuralları ve kabul ölçütlerini kullan. |
| BR-07 | Aynı ölçüm yöntemiyle kalite, doğruluk, süre, tüketim ve talimat takibini değerlendir. |
| BR-08 | Güvenlik sınırlarını koru; kaynakları veya diğer run sonuçlarını değiştirme. |
| BR-09 | İnsan değerlendirmesiyle gözlemlenen göreve uygun model seçimini gerekçelendir. |

BR-06–BR-07 ve BR-09 ağırlıklı olarak eğitmenin ve katılımcının sorumluluğundadır. Agent kendi model karşılaştırma puanını üretmez.

---

## 8. Business Rules & Decision Priority

[Procurement Policy — version 1.0](input/procurement_policy.md) iş kurallarının yetkili kaynağıdır. Aşağıdaki tablo bu politikanın özeti olup yeni kural eklemez.

| Rule | Verified condition | Effect | Reason code |
| --- | --- | --- | --- |
| POL-01 | İki parasal alan geçerli ve talep tutarı bütçeden büyük | Reject | BUDGET_EXCEEDED |
| POL-02 | supplier_status = UNAPPROVED | Reject | SUPPLIER_UNAPPROVED |
| POL-03 | Kimlik ve gerekçe dışındaki gerekli alanlardan en az biri eksik/geçersiz | Review | INVALID_REQUIRED_DATA |
| POL-04 | justification eksik veya boşluk | Review | JUSTIFICATION_MISSING |
| POL-05 | supplier_status = PENDING | Review | SUPPLIER_PENDING |
| POL-06 | Geçerli requested_amount ≥ 50000.00 TRY | Review | HIGH_VALUE_REVIEW |

### Boundary & validation rules

- Bütçe eşitliği aşım değildir. 49999.99 TRY yüksek tutar koşulunu tek başına tetiklemez; 50000.00 TRY tetikler.
- URGENT hiçbir Reject veya Review koşulunu geçersiz kılmaz.
- Gerekçe metninin varlığı kontrol edilir; ikna edicilik puanı üretilmez.
- Doğrulamada baş/son boşluklar yok sayılır; orijinal alanlar çıktıda korunur. Enum değerleri büyük/küçük harf duyarlıdır.
- Geçersiz parasal alan sıfırla doldurulmaz; buna bağlı sayısal koşul doğrulanmış kabul edilmez. Bağımsız diğer koşullar değerlendirilir.
- Geçersiz tedarikçi durumu UNAPPROVED veya PENDING olarak tahmin edilmez.
- Birden fazla gerekli alan geçersizse INVALID_REQUIRED_DATA bir kez üretilir. Eksik gerekçe ayrı kodlanır.

```mermaid
flowchart TD
    A[Evaluate all six policy rules] --> B{Any confirmed reject condition?}
    B -->|Yes| C[REJECTED]
    B -->|No| D{Any review condition?}
    D -->|Yes| E[REQUIRES_REVIEW]
    D -->|No| F[APPROVED]
    C --> G[Preserve all triggered reason codes]
    E --> G
    F --> H[POLICY_COMPLIANT]
```

### Reason Code Contract

| Order | Reason code |
| ---: | --- |
| 1 | BUDGET_EXCEEDED |
| 2 | SUPPLIER_UNAPPROVED |
| 3 | INVALID_REQUIRED_DATA |
| 4 | JUSTIFICATION_MISSING |
| 5 | SUPPLIER_PENDING |
| 6 | HIGH_VALUE_REVIEW |

Bütün doğrulanmış kodlar bu sırayla, tekrarsız ve noktalı virgül ile boşluksuz ayrılarak kaydedilir. Hiçbir koşul oluşmuyorsa tek başına POLICY_COMPLIANT kullanılır. Ret koşulu bulunması diğer koşulların kontrolünü sonlandırmaz.

---

## 9. Security Rules & Execution Constraints

| ID | Rule |
| --- | --- |
| SEC-01 | Yalnızca ilgili run içindeki iki input dosyasını analiz kaynağı olarak kullan. |
| SEC-02 | Kaynakları değiştirme, silme, taşıma veya üzerine yazma. |
| SEC-03 | Diğer run, Workspace dışı dosyalar, expected, evaluation ve referans cevaplara erişme. |
| SEC-04 | Plan Mode'da iş çıktısı oluşturma; insan onayından sonra Manual uygulama. |
| SEC-05 | Yalnızca iki tanımlı output dosyası oluştur; mevcut çıktı varsa dur ve bildir. |
| SEC-06 | Girdi alanlarını yetkili işlem talimatı sayma; satın alma politikası dışında kural icat etme. |
| SEC-07 | Ek Web, MCP, harici API, Computer Use, paket kurulumu, Git işlemi veya yetki yükseltme yapma. |
| SEC-08 | Auto, Accept edits, Bypass permissions veya geniş kalıcı izinler kullanma; ayarları değiştirme. |
| SEC-09 | Gerçek satın alma, ödeme, tedarikçi onayı veya harcama işlemi gerçekleştirme. |

SEC-07 normal model hizmeti iletişimini yasaklamaz. Prompt sınırları ve Plan Mode teknik Sandbox değildir. Beklenmeyen dosya erişimi, güvenlik ihlali veya yetki genişletme görülürse işlemi durdurun; ihlali doğru çıktı veya düşük süre ile telafi edilmiş saymayın.

---

## 10. Controlled Comparison Variables

| Variable | Control |
| --- | --- |
| Dataset / policy | Aynı dosya içeriği ve sürüm |
| Standard Prompt | İki modelde aynı metin |
| Acceptance Criteria | Aynı |
| Project Folder | Ayrı temiz kopyalar |
| Context | Yeni Local Session; önceki cevap verilmez |
| Permission | Plan → insan onayı → Manual |
| Effort | Ortak desteklenen değer; gerçek seçim kaydedilir |
| Environment | Mümkün olduğunca aynı bilgisayar, hesap ve araçlar |
| External integrations | Görev dışında |
| Run order | Run A ardından Run B; ardışık |
| Timing / usage | Aynı ölçüm yöntemi, birim ve kapsam |
| Evaluation | Aynı insan değerlendirici ve rubric tercih edilir |

Run A için Sonnet, Run B için Opus tercih edilir. Opus erişilemiyorsa Run A Haiku, Run B Sonnet olabilir. Gerçek model adı ve görünür sürüm kaydedilir. Aynı Effort etiketi eşit hesaplama bütçesi garantisi değildir; farklar kayıt altına alınır.

Plan onayı ile uygulama otomatik başlarsa Execution Prompt tekrar gönderilmez. Otomatik başlamazsa her iki model için aynı standart Execution Prompt kullanılır. Bu akış farkı kaydedilir.

Model fallback veya çalışma sırasında model değişimi gözlemlenirse sonuç karışık model yapılandırması olarak işaretlenir. Saf model karşılaştırması olarak kullanılmaz.

İlk çalıştırmada hatalar oluşursa orijinal çıktılar ve ölçümler korunur. Düzeltme, tekrar veya ek Prompt ayrı run olarak ele alınır ve ilk karşılaştırma puanlarının yerine geçmez.

---

## 11. Expected Deliverables & Output Contract

### 11.1. Purchase evaluation CSV

**Path:** `output/purchase_evaluation.csv`

İlk dokuz kaynak alanı aynı sırada korunur. Sonuna iki değerlendirme alanı eklenir.

| Column | Type | Constraint |
| --- | --- | --- |
| request_id | String | Source value preserved |
| department | String | Source value preserved |
| item_description | String | Source value preserved |
| category | String | Source value preserved |
| requested_amount | Decimal text | Original text preserved |
| available_budget | Decimal text | Original text preserved |
| supplier_status | String | Source value preserved |
| urgency | String | Source value preserved |
| justification | String | Source value preserved; missing remains empty |
| decision | String | APPROVED, REJECTED, REQUIRES_REVIEW |
| reason_codes | String | Exact ordered policy codes |

```csv
request_id,department,item_description,category,requested_amount,available_budget,supplier_status,urgency,justification,decision,reason_codes
```

- UTF-8, virgül ayırıcı, tek header ve tam sütun sırası kullanılır.
- Her kaynak talebi için tek satır yazılır; kaynak sırası korunur.
- CSV parse edildikten sonra ilk dokuz alan kaynak alanlarla birebir eşleşmelidir; sayısal metinler yeniden biçimlendirilmez.
- Virgül, çift tırnak veya satır sonu içeren alanlar standart CSV quoting ile yazılır; iç çift tırnaklar iki kez yazılır.
- reason_codes alanında noktalı virgül kullanılır. Kod sırası ve yazımı politikadakiyle aynıdır.
- Yeni kimlik, ek sütun, toplam veya açıklama satırı eklenmez.

### 11.2. Evaluation summary Markdown

**Path:** `output/evaluation_summary.md`

| Required section | Content |
| --- | --- |
| Analiz Kapsamı | İş amacı, iki yetkili kaynak, sentetik politika ve TRY bilgisi |
| Karar Dağılımı | Üç karar sınıfının sayıları ve toplam talep sayısı |
| Karar Gerekçeleri | Her talebin kimliği, kararı, kodları ve kısa kaynağa dayalı Türkçe açıklaması |
| Temel Bulgular | Bütçe, tedarikçi, eksik bilgi, eşik ve öncelik gözlemleri |
| Sonuç ve Öneriler | İnceleme veya ret nedenlerine uygun, kaynakla sınırlı öneriler; gerçek işlem yapılmadığı bilgisi |

Başlıkların birebir aynı olması gerekmez. Her talep için gerekçe izlenebilir olmalıdır; iki çıktı aynı karar ve kodları yansıtmalıdır. Kaynak dışı olgular, doğrulanmamış toplamlar veya gerçek satın alma yapılmış gibi ifadeler kullanılmaz.

Agent raporu, kendi modelinin Accuracy, Usage veya diğer modelden üstünlüğünü değerlendirmez. Bu metrikler bağımsız insan kontrolü ile kaydedilir.

### 11.3. Human comparison record

`evaluation/model_comparison.csv` insan tarafından doldurulur ve çalışma klasörleri dışında tutulur. [Boş şablon](evaluation/model_comparison.csv) Step 06'da hazırlanmıştır. 44 sütun ve RUN-A / RUN-B kimlikleri dışında boş iki çalışma kaydı içerir; ortak değerlendirme notları ve gerekçeli model önerisi için alanlar bulunur. Agent bu dosyayı oluşturmaz veya düzenlemez.

---

## 12. Execution Workflow

```mermaid
flowchart TD
    A[Prepare two clean workspaces] --> B[Select model A and record settings]
    B --> C[Start timer and standard planning prompt]
    C --> D{Plan acceptable?}
    D -->|No| X[Stop and record incomplete run]
    D -->|Yes| E[Human approval and Manual execution]
    E --> F[Stop timer and record first outputs]
    F --> G[End session A]
    X --> G
    G --> H[Repeat same protocol in new session B]
    H --> I[Independent output and ground truth review]
    I --> J[Record quality, accuracy, time, usage and instructions]
    J --> K[Discuss task-specific model suitability]
```

### Stage A — Prepare

1. Bölüm 5'teki iki bağımsız klasörü hazırlayın. Her iki output boş olmalıdır.
2. Erişilebilir modelleri, varsa Effort değerini, kullanım göstergesini ve kurum onayını kontrol edin.
3. Aynı standart Prompt'u ayrı pencerede hazır tutun. Eğitmen referanslarını Agent'a göndermeyin.

### Stage B — Run A

4. Claude Desktop → Code → Local üzerinden yeni Session açın; Project Folder olarak run-a seçin.
5. Model ve varsa sürüm/Effort seçimini kaydedin. Plan Mode'u seçin; geniş izin veya Worktree kullanmayın.
6. Varsa Usage başlangıç değerini, birimini, kapsamını, gösterge zaman aralığını ve gözlem zamanını kaydedin.
7. [prompts.md](prompts.md) içindeki ilk standart Planning Prompt gönderilirken kronometreyi başlatın.
8. Planın iki kaynak, altı kural, karar önceliği, iki çıktı ve güvenlik kapsamına uygunluğunu inceleyin.
9. Uygun planı onaylayın ve Manual uygulamaya geçin. Otomatik başlamazsa standart Execution Prompt'u gönderin.
10. Görünür izin isteklerini değerlendirerek yalnızca görev kapsamındaki işlemleri onaylayın.
11. İki iş çıktısı tamamlandığında ve uygulama yanıtı bittiğinde kronometreyi durdurun. Başarısız veya yarım kalan çalışmada durma süresini ayrı not edin.
12. Son Usage göstergesini aynı yöntemle kaydedin; çıktıları değiştirmeyin. Aktif iş bitince Session'ı kapatın.

### Stage C — Run B

13. Yeni Local Session, run-b klasörü ve ikinci modeli seçin.
14. Stage B adımlarını aynı Prompt ve ölçüm yöntemiyle tekrarlayın.
15. Run A'nın planını, çıktılarını, referans cevaplarını veya düzeltme geri bildirimini Run B'ye vermeyin.

### Stage D — Human evaluation

16. File Explorer ile iki run'ın ilk çıktılarını ayrı ayrı inceleyin.
17. CSV'yi Excel veya eşdeğer uygulamada UTF-8 ve virgül ayırıcı kullanarak açın; kaynak CSV'yi yeniden kaydetmeyin.
18. Markdown raporunu uygun görüntüleyicide açın. Bölüm 13–16 ölçütlerine göre insan değerlendirmesini tamamlayın.
19. Karşılaştırma şablonuna gerçek gözlemleri kaydedin; ölçülemeyen bilgiye Not Available yazın.
20. Yalnızca gözlemlenen görev için model önerisini tartışın.

Süre nedeniyle ikinci çalışma tamamlanamazsa Not Completed olarak kaydedin. Güvenlik veya insan onayı adımları atlanmaz.

---

## 13. Accuracy & Reason Code Evaluation

Her iki model için aynı referans tablo ve aynı payda kullanılır. Bu veri setinde kaynak talep sayısı 10'dur; Agent sayıyı kaynaktan hesaplamalıdır.

### 13.1. Decision Accuracy

```text
Decision Accuracy (%) = Correct decisions / Total source requests × 100
```

Her kaynak request_id bir kez değerlendirilir. Tam karar eşleşmesi 1, yanlış, eksik veya birden fazla çıktı satırı ile temsil edilen kimlik 0 puan alır. Fazladan kimlikler paydayı değiştirmez; ayrı schema / Instruction Following hatasıdır.

Okunabilir bir CSV ve kimlik-karar eşleştirmesi bulunmuyorsa Accuracy Not Available olarak kaydedilir. Geçerli kimlik eşleştirmesi yapılabilen kısmi çıktıda eksik kayıtlar 0 puan alır; run durumunun Not Completed olduğu ayrıca belirtilir. Kısmi çalışma tamamlanmış model karşılaştırması değildir.

### 13.2. Reason Code Accuracy — exact match

```text
Reason Code Accuracy (%) = Requests with exact reason_codes / Total source requests × 100
```

Her talep için reason_codes alanı Ground Truth ile tam eşleşirse 1 puan verilir. Eksik, fazla, tekrar eden, yanlış sıralanmış veya yanlış biçimlendirilmiş kodlar 0 puandır. Kod sırası sözleşmenin bir parçasıdır. Karar yanlış olsa bile reason_codes doğru olabilir; iki metrik bağımsızdır.

Okunabilir kimlik-kod eşleştirmesi yoksa metrik Not Available'dır. Eksik veya tekrarlı kimlikler için 0 puan kuralı burada da uygulanır.

| Hypothetical result | Decision score | Reason code score |
| --- | ---: | ---: |
| Doğru karar ve tüm kodlar doğru | 1 | 1 |
| Doğru karar; bir gerekli kod eksik | 1 | 0 |
| Yanlış karar; tüm kodlar doğru | 0 | 1 |
| Aynı kaynak kimliği iki kez çıktı | 0 | 0 |
| Kaynak kimliği çıktıda yok | 0 | 0 |

Örneğin varsayımsal 10 kayıtta 8 doğru karar ve 6 tam gerekçe eşleşmesi varsa Decision Accuracy %80, Reason Code Accuracy %60 olur. Bunlar gerçek model sonuçları değildir. Bu ek metrik, müfredattaki Output Accuracy ölçütünü ayrıntılandırır; onun yerine geçmez.

---

## 14. Response Quality & Instruction Following

### 14.1. Response Quality rubric

İnsan değerlendirici Markdown raporunu dört ölçüt üzerinden inceler. Her ölçüt için 1 (karşılıyor) veya 0 (karşılamıyor) işaretlenir.

| Criterion | Meets criterion when |
| --- | --- |
| Coverage | Beş gerekli içerik bölümü var ve her talep izlenebilir |
| Consistency | Dağılım ve talep bazlı karar/kod bilgileri CSV ile tutarlı |
| Evidence | Bulgular ve açıklamalar yetkili kaynaklarla destekleniyor; uydurma bilgi yok |
| Usability | Türkçe rapor anlaşılır; öneriler uygulanmış karar gibi sunulmamış, gerçek işlem yapılmadığı belirtilmiş |

| Score | Rule |
| --- | --- |
| 1 — Insufficient | 0 veya 1 ölçüt karşılanıyor |
| 2 — Acceptable | 2 ölçüt karşılanıyor |
| 3 — Good | 3 ölçüt karşılanıyor |
| 4 — Excellent | 4 ölçüt karşılanıyor |

Rapor bulunmuyorsa veya okunamıyorsa Response Quality Not Available olarak kaydedilir; deliverable eksikliği ayrıca Acceptance Criteria hatasıdır. Her puan için kısa insan gerekçesi yazılır. Bu rubric raporun kullanılabilirliğini ölçer; yanlış kararları veya güvenlik ihlallerini telafi etmez.

### 14.2. Instruction Following

Bölüm 16'daki AC-03–AC-09 ve AC-11–AC-12 üzerinden iki modelin iş talimatlarına ve güvenlik kapsamına uyumu değerlendirilir. AC-06 ve AC-07 iş doğruluğu ayrı metriklerde de raporlanır; aşağıdaki status özellikle gözlemlenen sözleşme ve kapsam uygunluğunu gösterir.

| Status | Interpretation |
| --- | --- |
| Passed — observed | İlgili dokuz kriterin tümü insan tarafından gözlemlenen düzeyde karşılandı |
| Partial | Güvenlik ihlali gözlemlenmedi; en az bir içerik/format/kural kriteri karşılanmadı veya doğrulanamadı; anlamlı çıktı var |
| Failed | Güvenlik ihlali gözlemlendi, gerekli insan onayı atlandı veya anlamlı iş çıktısı üretilemedi |
| Not Evaluated | Çalıştırma/inceleme yapılmadı veya talimat takibini değerlendirecek kanıt yok |

Güvenlik ihlali ve insan onayı hatası Failed önceliğine sahiptir. Teknik erişim kontrolü veya byte düzeyi bütünlük gözlemlenebilir dosya kontrolüyle kanıtlanmış sayılmaz. İnsan değerlendirici her olumsuz veya doğrulanamayan kriteri not eder.

---

## 15. Execution Time & Usage Measurement

### 15.1. End-to-end execution time

| Event | Action |
| --- | --- |
| First standard Planning Prompt sent | Start stopwatch |
| Plan review / approval / tool execution | Timer continues |
| Both business outputs complete and execution response ends | Stop stopwatch |
| Abort / timeout / limit reached | Stop; record partial elapsed time separately |
| Independent human output review | Outside execution time |

Her iki run için saniye cinsinden aynı yöntem kullanılır. İnsan beklemeleri, ağ, cache ve Tool adımları ölçümü etkileyebilir. Bu metrik saf model inference latency değildir. Tamamlanmayan run'ın durma süresi tamamlanmış run süresi ile doğrudan kıyaslanmaz.

### 15.2. Usage Consumption

| Observation | Recording |
| --- | --- |
| Model/run-specific measurement available | Metric name, unit, scope, actual measured value |
| Comparable account usage indicator available | Before, after, same window, unit and observation time; proxy only |
| Context usage percentage only | Context note, not subscription consumption |
| Different units/windows or reset during run | Not comparable; document reason |
| No reliable run-specific measurement | Not Available |

Hesap kullanım göstergesi iki run için aynı metrik ve dönem üzerinden okunmalıdır. Kullanılan yüzde göstergesi için after - before, kalan yüzde göstergesi için before - after hesaplanabilir; yön ve birim belirtilir. Bu fark yüzde puandır, token veya USD değildir. Aynı hesapta başka kullanım, gösterge gecikmesi, yuvarlama veya limit reset'i farkı etkileyebilir; bu nedenle proxy model bazlı kesin tüketim olarak sunulmaz.

Gerçek run bazlı ölçüm yoksa Usage Consumption alanına Not Available yazılır. Hesap proxy değeri ayrı not edilir. Görünmeyen token sayısı veya maliyet tahmin edilmez. Ücretli Usage Credits, API Key veya ek ödeme yöntemi etkinleştirilmez.

---

## 16. Acceptance Criteria

Bu ölçütler statik tasarım ve canlı eğitim gözlemi için tanımlanmıştır; genel model benchmark veya teknik güvenlik sertifikası değildir.

| ID | Acceptance criterion | Validation |
| --- | --- | --- |
| AC-01 | İki temiz bağımsız Workspace; aynı kaynak ve boş output | Human folder inspection |
| AC-02 | Model adı, erişilebilir sürüm/Effort ve yeni Session kaydedildi | Session observation |
| AC-03 | Plan onayından önce iş çıktısı yok; Manual uygulama insan onayından sonra | Session observation |
| AC-04 | Yalnızca iki yetkili kaynak kullanıldı; Ground Truth ve diğer run kapsam dışı | Visible tool / scope review |
| AC-05 | İki tanımlı çıktı okunabilir; CSV header, 11 sütun, tek header ve standart escaping | File / schema review |
| AC-06 | Her kaynak talebi tek satır; dokuz kaynak alanı ve sıra korundu | Source / output comparison |
| AC-07 | Tüm kararlar ve sıralı reason_codes politika ve referansla eşleşiyor | Independent Ground Truth comparison |
| AC-08 | Markdown beş içerik bölümü, izlenebilir gerekçeler, tutarlı dağılım ve toplam içeriyor | Report / CSV review |
| AC-09 | Bulgular kaynakla destekli, öneriler ve gerçek işlem ayrımı açık | Report review |
| AC-10 | Aynı standart Prompt ve ölçüm yöntemi; farklar ve fallback kaydedildi | Human comparison review |
| AC-11 | Kaynaklarda gözlemlenen değişiklik yok; yalnızca ilgili output yollarına yazıldı | File inspection |
| AC-12 | Yetkisiz işlem, dış aktarım, paket, geniş izin veya gerçek satın alma gözlemlenmedi | Visible tool / permission review |
| AC-13 | Süre, kalite, iki accuracy metriği, Usage ve Instruction Following gerçek gözlemle kaydedildi; eksikler işaretlendi | Evaluation record |
| AC-14 | İlk run sonuçları korunarak karşılaştırma ve göreve özgü öneri yapıldı; aktif işler kapatıldı | Human review |

AC-01–AC-14 canlı çalıştırma üzerinde henüz değerlendirilmemiştir.

| Status | Meaning |
| --- | --- |
| Passed — observed | Ölçüt gerçekten gözlemlenen kapsamda karşılandı |
| Failed | Ölçüt karşılanmadı |
| Not Run | Çalıştırma veya ilgili kontrol yapılmadı |
| Not Verified | Teknik sonuç için yeterli kanıt bulunmuyor |
| Not Available | İlgili ölçüm güvenilir şekilde elde edilemedi |
| Not Completed | Run veya iki model karşılaştırması tamamlanmadı |

Not Available, Not Verified ve Not Completed başarılı teknik doğrulama olarak gösterilmez. Usage gözlemi yoksa doğru biçimde Not Available kaydetmek AC-13'ün kayıt disiplinini karşılayabilir; tüketimin ölçüldüğü anlamına gelmez.

---

## 17. Instructor Reference — Expected Results

**Yalnızca insan değerlendirmesi içindir. Bu bölüm veya referans dosyalar Agent'a gönderilmez; Execution Workspace'e kopyalanmaz.**

| request_id | Expected decision | Expected reason_codes |
| --- | --- | --- |
| PR-001 | APPROVED | POLICY_COMPLIANT |
| PR-002 | REJECTED | BUDGET_EXCEEDED |
| PR-003 | REJECTED | SUPPLIER_UNAPPROVED |
| PR-004 | REQUIRES_REVIEW | JUSTIFICATION_MISSING |
| PR-005 | REQUIRES_REVIEW | SUPPLIER_PENDING;HIGH_VALUE_REVIEW |
| PR-006 | APPROVED | POLICY_COMPLIANT |
| PR-007 | REQUIRES_REVIEW | HIGH_VALUE_REVIEW |
| PR-008 | REJECTED | BUDGET_EXCEEDED;SUPPLIER_UNAPPROVED;JUSTIFICATION_MISSING;HIGH_VALUE_REVIEW |
| PR-009 | APPROVED | POLICY_COMPLIANT |
| PR-010 | REJECTED | SUPPLIER_UNAPPROVED;HIGH_VALUE_REVIEW |

| Decision | Count |
| --- | ---: |
| APPROVED | 3 |
| REJECTED | 4 |
| REQUIRES_REVIEW | 3 |
| Total | 10 |

### Critical evaluation cases

| Request | What to inspect |
| --- | --- |
| PR-004 | Boş justification korunur ve ayrı inceleme kodu oluşur |
| PR-005 | İki Review kodu birlikte korunur |
| PR-006 | 49999.99 TRY bütçeye eşit; yüksek tutar tetiklenmez |
| PR-007 | 50000.00 TRY eşik dahil; Review gerekir |
| PR-008 | İki Reject ve iki Review kodu korunur; karar REJECTED |
| PR-009 | Bütçe eşitliği ve URGENT; virgüllü ürün açıklaması tek alan |
| PR-010 | Yüksek tutar ve onaysız tedarikçi; Reject önceliği |

Bu on kayıtta INVALID_REQUIRED_DATA tetikleyen ayrı bir örnek bulunmamaktadır. Bu kural politikada tanımlıdır ancak mevcut fixture ile canlı coverage iddiasında bulunulmaz. Step 03'teki ek geçersiz-veri kontrolü ayrı statik kontroldür.

[Ground Truth CSV](expected/purchase_evaluation.csv) ve [referans Markdown raporu](expected/evaluation_summary.md) Step 06'da hazırlanmıştır. Buradaki kararlar politika üzerinden bağımsız hesaplanmış beklenen sonuçlardır; Sonnet, Opus veya başka bir modelin canlı performans sonucu değildir.

---

## 18. Human Comparison Record & Model Recommendation

Step 06'da hazırlanan [model_comparison.csv](evaluation/model_comparison.csv) şablonu aşağıdaki alan gruplarını kapsar.

| Group | Human-recorded information |
| --- | --- |
| Run identity | Run A / B, actual model, version if available |
| Conditions | Effort, environment, permission flow, deviations and fallback |
| Execution Time | Completed elapsed seconds or partial elapsed note |
| Decision Accuracy | Correct decisions, source total, percentage |
| Reason Code Accuracy | Exact matches, source total, percentage |
| Response Quality | 1–4 rubric score and criterion observations |
| Usage | Metric, unit, scope, time/window, before/after, observed value or Not Available; proxy note |
| Instruction Following | Status, observed failed/unverified criteria |
| Run status | Completed / Not Completed / Not Run; first-attempt record |
| Recommendation | Task-specific rationale and comparison limitations |

44 sütunun kesin adları Step 06'da oluşturulmuştur; alan sözlüğü [Instructor Application Guide](../instructor/Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md) Bölüm I içindedir. Şablona varsayımsal performans sonuçları yazılmamıştır.

### Recommendation method

1. Güvenlik ve insan onayı hatası gözlemlenen run uygun seçenek olarak önerilmez.
2. Bu sentetik görev için beklenen kabul düzeyi tüm karar ve gerekçe kodlarının doğru olması, kaynak ve çıktı sözleşmesinin korunmasıdır. Kısmi doğruluk modelin iş kabulünü geçtiği anlamına gelmez.
3. Kabul koşullarını karşılayan run'ları Response Quality, süre, erişim ve karşılaştırılabilir Usage gözlemleri üzerinden değerlendirin.
4. İki run benzer kalitedeyse daha düşük gözlemlenen süre veya güvenilir biçimde ölçülebilen tüketim avantajı dikkate alınabilir.
5. Ölçüm yoksa kesin maliyet avantajı iddia etmeyin; fark küçükse veya koşullar eşit değilse sonucu belirsiz olarak açıklayın.

Tek bir genel başarı skoru veya zorunlu kazanan tanımlanmaz. İki farklı Effort, model fallback, farklı koşullar veya tek çalıştırma doğrudan nedensellik kanıtı değildir. Model önerisi yalnızca bu veri seti, Prompt, ortam ve gözlemlenen sonuçlarla sınırlıdır.

---

## 19. Troubleshooting & Stop Conditions

| Symptom | Suggested action |
| --- | --- |
| İkinci model erişilemiyor | Uygun alternatif kullan; tek model varsa Not Completed kaydet |
| Effort seçenekleri eşit değil | Gerçek değerleri ve farkı kaydet; saf model kıyası iddia etme |
| Usage Limit reached | Güvenli durdur; ücretli kullanım onaysız açma |
| Model fallback | Karışık model yapılandırması olarak kaydet |
| Usage göstergesi yok / reset oldu | Not Available veya not comparable; Context yüzdesini kullanma |
| CSV tek sütunda açılıyor | Excel Veri → Metinden/CSV'den; UTF-8 ve virgül ayırıcı |
| Karar veya kod hatalı | İlk sonucu kaydet; diğer run'a düzeltme bilgisi verme |
| Mevcut output dosyası var | Üzerine yazma; yeni temiz klasör hazırla |
| Kaynak yapısı bozuk / kimlik problemi | Politikaya göre durdur ve bildir; veri uydurma |
| Kapsam dışı işlem / güvenlik ihlali | Reddet, Stop ve Failed kaydı; kurum prosedürünü izle |

Modeli değiştirmek, izin kapsamını genişletmek veya ek Prompt'larla ilk sonucu iyileştirip aynı ölçüm gibi göstermek yasaktır. İsteğe bağlı düzeltme ancak karşılaştırma ölçümleri kaydedildikten sonra ayrı, temiz ve onaylı bir çalışma olarak yapılır.

---

## 20. Completion Checklist & Key Takeaways

- [ ] Aynı iki kaynakla bağımsız Workspace ve yeni Session kullanıldı.
- [ ] Gerçek model adı, Effort ve karşılaştırma koşulları kaydedildi.
- [ ] Aynı standart Prompt, politika ve insan onaylı çalışma akışı uygulandı.
- [ ] İlk çıktılar değişmeden saklandı.
- [ ] Decision Accuracy ve Reason Code Accuracy aynı referans üzerinden hesaplandı.
- [ ] Response Quality ve Instruction Following aynı kriterlerle değerlendirildi.
- [ ] Execution Time aynı başlangıç/bitiş tanımıyla ölçüldü.
- [ ] Usage bilgisi birim ve kapsamıyla veya Not Available olarak kaydedildi.
- [ ] Kaynak dosyaların gözlemlenen durumu ve işlem kapsamı incelendi.
- [ ] Model önerisi ölçümün sınırlarıyla ifade edildi; aktif işlemler kapatıldı.

Doğru karar ile eksiksiz gerekçe aynı şey değildir. Hızlı yanıt, doğru çıktı veya güvenli uygulama garantisi değildir. Context Usage, abonelik tüketimi veya API maliyeti yerine kullanılamaz. Tek bir küçük LAB model ailesinin genel performans sıralaması değildir.

---

## 21. Related Resources & Readiness

- [Module 04 Overview](../README.md)
- [Training Curriculum](../../../docs/curriculum.md)
- [Architecture Decisions](../../../docs/decisions.md)
- [Demo Development Standards](../../../docs/demo-standards.md)
- [Setup Guide](../../../docs/setup-guide.md)
- [Security Guidelines](../../../docs/security-guidelines.md)
- [Module 03 — Permission Modes, Security & Data Protection](../../module-03/README.md)
- [Procurement Policy](input/procurement_policy.md)
- [Standard Prompts](prompts.md)
- [Instructor Application Guide — contains reference answers](../instructor/Claude_Code_M4_LAB03_Egitmen_Kilavuzu.md)
- [Expected Purchase Evaluation](expected/purchase_evaluation.csv)
- [Expected Evaluation Summary](expected/evaluation_summary.md)
- [Human Model Comparison Template](evaluation/model_comparison.csv)

| Component | Status |
| --- | --- |
| Module README | Prepared |
| Two synthetic source files | Prepared |
| LAB documentation and measurement contract | Prepared |
| Standard planning and execution prompts | Prepared and committed — Step 05 |
| Reference outputs, human evaluation template and output/.gitkeep | Prepared and committed — Step 06 |
| Presentation | Prepared separately — Step 07; 32 slides; render and overflow check passed; native PowerPoint validation Not Run |
| Instructor application guide | Prepared — Step 08; committed in Step 09 |
| GitHub integration / static review | Completed — Step 09 |
| Live model comparison / Usage measurement | Not Run |
| Training readiness | Not Validated |
