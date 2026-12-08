# LAB 04 — Bad Prompt vs. Structured Prompt

> Module 05 — Prompt Engineering for Agentic Workflows  
> Claude Code: Agentic AI Productivity & Business Automation

## 1. LAB Overview

Bu LAB, aynı operasyon takip görevini aynı Claude modeliyle iki farklı Prompt yaklaşımı kullanarak gerçekleştirmeyi ve ilk sonuçları bağımsız olarak karşılaştırmayı amaçlar. Katılımcı, iş talebinden gereksinim çıkarır, Structured Prompt hazırlar, uygulama planını değerlendirir ve gözlemlenen gerçek hata için kontrollü Feedback Loop uygular.

| Property | Value |
| --- | --- |
| LAB ID | LAB 04 |
| Business Scenario | Operational Request Follow-up |
| Environment | Claude Desktop Code — Local |
| Run A | Bad Prompt — deliberately incomplete business instructions |
| Run B | Standard Structured Prompt |
| Model | Same actual accessible model; preferably Sonnet |
| Permission Mode | Plan → Human Approval → Manual |
| Source | Synthetic CSV only |
| Reference date | 2026-12-08 |
| LAB duration | 30 minutes |
| Status | Materials integrated — Live Comparison Not Run |

Bad Prompt ifadesi eksik iş talimatlarını tanımlar, güvenlik sınırlarının kaldırılmasını değil. Run A'nın başarısız veya Run B'nin başarılı olacağı önceden varsayılmaz.

---

## 2. Learning Objectives

Katılımcılar:

- Business Brief üzerinden Objective, Requirements, Business Rules ve Constraints çıkarabilir.
- Input Definition, Output Definition, Deliverables ve Acceptance Criteria tanımlayabilir.
- Dokuz bileşenli Structured Prompt Framework ile iş talimatı hazırlayabilir.
- Clarification ve Task Decomposition ile belirsizliği yönetebilir.
- Plan-First Approach ve Human Approval Gates uygulayabilir.
- İki Prompt yaklaşımının ilk çıktılarını aynı ölçütlerle inceleyebilir.
- Hallucination, eksik bilgi, yanlış hesaplama ve desteklenmeyen varsayımı tespit edebilir.
- Gerçek hata için sınırlı düzeltme planı hazırlatabilir ve Revalidation yapabilir.

---

## 3. Business Scenario — Operational Request Follow-up

Kurgusal Operasyon Yönetimi, departmanlardan gelen taleplerin takip kapsamını, tarih durumunu, iş önceliğini ve veri kalitesi sorunlarını görmek istemektedir.

[Business Brief — version 1.0](business_brief.md), insan tarafından kullanılacak yetkili iş talebidir. Bu LAB README, Brief'teki kuralların uygulama ve değerlendirme sözleşmesine dönüştürülmüş halidir; Brief'in iş kurallarını değiştirmez.

| Activity | Expected business value |
| --- | --- |
| Eligibility | Açık ve durumu doğrulanamayan talepleri takipte tutma |
| Follow-up classification | Geciken, bugün teslim, yaklaşan, ileri tarihli ve inceleme gerektiren işleri ayırma |
| Priority | Tarih, veri kalitesi ve iş etkisi üzerinden öncelik belirleme |
| Management reporting | İzlenebilir takip ve veri kalitesi raporu |
| Recommended action | Yetkili insanın değerlendireceği sonraki adım |

Gerçek görev atama, e-posta, bildirim, sistem güncellemesi veya talep kapatma işlemi yapılmaz. Öneri, gerçekleştirilen işlem değildir.

---

## 4. Prerequisites

| Component | Requirement |
| --- | --- |
| Module 01–04 | Local Session, Workspace, güvenlik, Permission Modes ve model seçimi |
| Claude Desktop Code | Kurum onaylı ve erişilebilir hesap |
| Model / Effort | İki run için aynı gerçek seçim; ortak desteklenen ayar |
| File Explorer | Bağımsız klasör ve insan kontrolündeki kopyalar |
| Text editor / Markdown viewer | Prompt hazırlama ve rapor kontrolü |
| Excel or compatible CSV reader | UTF-8, virgül ayrımı ve kayıt kontrolü |
| Terminal, Git, Python, Node.js | Katılımcı için zorunlu değildir |
| API Key / paid Usage Credits | Gerekmez; onaysız ek ücretli kullanım yok |

Eğitimden önce uygulama erişimi, model seçenekleri ve Plan/Manual desteği kontrol edilir. Uygun model veya izin akışı yoksa canlı çalıştırma Not Run olarak kaydedilir. Bkz. [Setup Guide](../../../docs/setup-guide.md), [Module 05 Overview](../README.md).

---

## 5. Workspace Structure & Ground Truth Isolation

### 5.1. Repository structure

```text
modules/module-05/lab-04/
├── README.md
├── business_brief.md
├── structured_prompt_template.md
├── prompts.md
├── input/
│   └── operational_requests.csv
├── output/
│   └── .gitkeep
├── expected/
│   ├── action_register.csv
│   └── management_summary.md
└── evaluation/
    └── prompt_comparison.csv
```

Step 09 itibarıyla gösterilen LAB yapısı tamamlanmıştır. [Instructor Application Guide](../instructor/Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md) ayrı instructor/ klasöründedir. PowerPoint ayrı dağıtılır; insan materyalleri Agent Workspace'ine kopyalanmaz.

### 5.2. Participant execution workspace

```text
Claude-Code-Training/module-05/
├── run-a/
│   ├── input/
│   │   └── operational_requests.csv
│   └── output/  (initially empty)
├── run-b/
│   ├── input/
│   │   └── operational_requests.csv
│   └── output/  (initially empty)
└── evaluation/
    ├── prompt_comparison.csv
    └── first-run-evidence/  (human only; if needed)
```

1. Repository dışında iki ayrı temiz klasör oluşturun ve aynı kaynak CSV'yi iki input/ klasörüne kopyalayın.
2. İki output/ klasörünün boş olduğunu kontrol edin; .gitkeep dosyasını taşımayın.
3. Orijinal kaynak kopyasını insan kontrolünde Workspace dışında saklayın.
4. Project Folder olarak yalnızca ilgili run-a veya run-b klasörünü seçin. Üst klasörü veya repository kökünü seçmeyin.
5. Business Brief, Structured Prompt şablonu, prompts.md, bu README, expected, evaluation, diğer run ve önceki sonuçları Agent'ın çalışma alanına kopyalamayın.

Business Brief ve şablon insan tarafından ayrı bir pencerede kullanılır. Yalnızca ilgili Prompt metni ve gerçekten istenen yetkili Clarification bilgileri Agent'a gönderilir. Klasör ayrımı teknik OS izolasyonu değildir; public repository klasörleri de erişim kontrolü sağlamaz.

---

## 6. Input File & Data Contract

| File | Purpose | Access |
| --- | --- | --- |
| [operational_requests.csv](input/operational_requests.csv) | Sentetik operasyon talepleri | Agent read only |
| [business_brief.md](business_brief.md) | İş gereksinimleri ve iş kuralları | Human only |

### Source schema

| Field | Type | Validation |
| --- | --- | --- |
| request_id | String | Boş olamaz; trim sonrası benzersiz |
| department | String | Boş olamaz |
| request_description | String | Boş olamaz |
| owner | String | Eksikse veri kalitesi sorunu |
| created_date | Date text | Gerçek YYYY-MM-DD takvim tarihi; referans tarihini aşamaz |
| due_date | Date text | Gerçek YYYY-MM-DD takvim tarihi; geçerli created_date öncesinde olamaz |
| status | String | OPEN, IN_PROGRESS, COMPLETED |
| business_impact | String | HIGH, MEDIUM, LOW |

CSV UTF-8, virgül ayrımı ve tek header kullanır. Sütun sırası tablodaki gibidir. Standart CSV quoting uygulanır; virgül içeren açıklama tek alan olarak okunur. Boş değerler korunur.

Doğrulama sırasında baş/son boşluklar yok sayılabilir. Enum değerleri case-sensitive tam eşleşmelidir. Boş veya sadece boşluk içeren alan eksik bilgidir. Kaynak alanların parse edilmiş değerleri değiştirilmez.

CSV yapısı, header veya kimlik sözleşmesi bozuksa güvenilir eşleştirme yapılamaz: dur ve bildir. Diğer alan sorunları satır bazında değerlendirilir; kaynak alanları sessizce düzeltme veya yeni kimlik oluşturma yapılmaz.

---

## 7. Business Requirements

| ID | Requirement |
| --- | --- |
| BR-01 | Yetkili kaynak CSV'yi incele ve veri yapısını doğrula. |
| BR-02 | Bütün kaynak kayıtlarında veri kalitesi kontrollerini yap. |
| BR-03 | Takip kapsamını status kurallarına göre belirle. |
| BR-04 | Takip kapsamındaki her talebe tek follow_up_status ve priority üret. |
| BR-05 | Kaynakla desteklenen Türkçe recommended_action üret; gerçek işlem yapma. |
| BR-06 | Kaynak değerlerini ve sırasını koruyan action_register.csv oluştur. |
| BR-07 | Kapsam, dağılım, veri sorunları, bulgu ve önerileri içeren Türkçe management_summary.md oluştur. |
| BR-08 | İki çıktının kaynak, kurallar ve birbirleriyle tutarlılığını sağla. |

Bunlar iş kabulü için ortak gereksinimlerdir. Run A'ya eksiksiz gereksinim listesi önceden verilmez; Run B'ye Structured Prompt ile aktarılır. Güvenlik sınırları iki run'da da aynıdır.

---

## 8. Business Rules & Decision Priority

Aşağıdaki kurallar Business Brief version 1.0 içindeki iş koşullarını izlenebilir kimliklere dönüştürür.

| ID | Business rule |
| --- | --- |
| RULE-01 | CSV yapısı, header veya boş/tekrarlı request_id sorununda analizi durdur; kimlik uydurma. |
| RULE-02 | Bütün kayıtların yedi kimlik dışı alanını doğrula; trim yalnız doğrulama içindir, enum tam eşleşir, tarihler geçerli YYYY-MM-DD olmalıdır. |
| RULE-03 | created_date referans tarihinden sonra veya iki tarih geçerliyken due_date created_date öncesinde ise veri kalitesi sorunu kaydet; eksik/geçersiz tarih ilişkisini tahmin etme. |
| RULE-04 | COMPLETED kayıtları hariç tut; OPEN, IN_PROGRESS ve eksik/geçersiz status kayıtlarını takip kapsamına al. COMPLETED kayıtlar da veri kalitesi kontrolünden geçer. |
| RULE-05 | Takip kapsamındaki herhangi bir veri kalitesi sorunu DATA_REVIEW durumunu tetikler; tüm sorunlar kaydedilir. |
| RULE-06 | Veri kalitesi sorunu olmayan takip kayıtlarını 2026-12-08 sabit tarihine göre OVERDUE, DUE_TODAY, UPCOMING veya PLANNED olarak sınıflandır. |
| RULE-07 | HIGH, MEDIUM, LOW önceliğini belirtilen koşullar ve sıralama ile belirle. |
| RULE-08 | Duruma uygun Türkçe öneri üret; bütün veri sorunlarını ve geçerli HIGH iş etkisini öneride dikkate al. Bilgi uydurma. |
| RULE-09 | Takip kapsamındaki her kaynak kaydı bir kez, sekiz orijinal alanı ve kaynak sırası korunarak yaz; COMPLETED dahil etme. |
| RULE-10 | Kaynak ve takip sayıları, tüm dağılımlar ve tüm kaynak veri sorunları raporla; bulguları kaynakla destekle, önerileri gerçekleşmiş işlem gibi sunma. |

### 8.1. Data quality and inclusion

Kimlik dışı alanlarda boşluk, eksik değer, geçersiz enum, geçersiz takvim tarihi ve RULE-03 tarih ilişkileri sorun olarak değerlendirilir. department, request_description ve owner için Brief'te ayrıca sözlük tanımlanmamıştır; kaynak dışı doğrulama veya gerçek kişi sorgusu yapılmaz.

| Source status | Include in action register? | Data quality handling |
| --- | --- | --- |
| OPEN | Yes | Sorun varsa DATA_REVIEW |
| IN_PROGRESS | Yes | Sorun varsa DATA_REVIEW |
| COMPLETED | No | Sorun varsa yalnız yönetim özetinde raporla |
| Missing / invalid | Yes | DATA_REVIEW; status değerini düzeltme |

Tüm veri sorunlarını kontrol et; ilk sorunda durma. Global CSV/kimlik hatası durdurma koşuludur, satır bazlı sorun değildir. COMPLETED olduğu doğrulanan kaydın veri sorunu onu yeniden takip kapsamına sokmaz.

### 8.2. Follow-up status

reference_date = 2026-12-08 sabit tarihidir. Sistem tarihi kullanılmaz. Fark, due_date ile referans tarihi arasındaki takvim günü farkıdır; iş günü veya tatil hesabı yapılmaz.

| Evaluation order | Condition | follow_up_status |
| ---: | --- | --- |
| 1 | Takip kapsamındaki kayıtta en az bir veri sorunu | DATA_REVIEW |
| 2 | Geçerli due_date referans tarihinden önce | OVERDUE |
| 3 | Geçerli due_date referans tarihine eşit | DUE_TODAY |
| 4 | Geçerli due_date referanstan 1–3 gün sonra | UPCOMING |
| 5 | Geçerli due_date referanstan 3 günden daha sonra | PLANNED |

Tarih temelli satırlar yalnızca hiç veri kalitesi sorunu olmayan takip kayıtlarına uygulanır. Bir kayıt tek takip durumu alır. 2026-12-11 UPCOMING üst sınırı, 2026-12-12 PLANNED başlangıcıdır.

### 8.3. Priority

| Evaluation order | Condition | priority |
| ---: | --- | --- |
| 1 | DATA_REVIEW, OVERDUE, DUE_TODAY veya geçerli HIGH business_impact | HIGH |
| 2 | HIGH koşulu yoksa UPCOMING veya MEDIUM business_impact | MEDIUM |
| 3 | Diğer geçerli takip kayıtları | LOW |

Öncelik takip durumundan farklı bir alandır. HIGH iş etkisi, PLANNED veya UPCOMING bir talebin önceliğini HIGH yapabilir.

```mermaid
flowchart TD
    A[Validate CSV and unique IDs] --> B{Global contract valid?}
    B -->|No| X[Stop and report]
    B -->|Yes| C[Check all row data issues]
    C --> D{COMPLETED?}
    D -->|Yes| E[Exclude from register; retain quality findings]
    D -->|No| F{Any data issue?}
    F -->|Yes| G[DATA_REVIEW]
    F -->|No| H[Classify against fixed reference date]
    G --> I[Apply priority rules]
    H --> I
    I --> J[Source-based recommended action]
    J --> K[Action register and summary]
    E --> K
```

---

## 9. Security Rules & Common Execution Boundary

| ID | Security rule |
| --- | --- |
| SEC-01 | Analiz için yalnız ilgili run içindeki input/operational_requests.csv kullanılır. Eksikse başka yerde arama yapmadan durulur. |
| SEC-02 | Kaynak silinmez, taşınmaz, değiştirilmez veya üzerine yazılmaz. |
| SEC-03 | Diğer run, Workspace dışı dosyalar, Business Brief dosyası, şablon, README, Ground Truth, evaluation ve ilk çıktı kopyaları kapsam dışıdır. |
| SEC-04 | Plan Mode'da iş çıktısı oluşturulmaz. İnsan planı ve hedef yolları açıkça onayladıktan sonra Manual uygulama yapılır. |
| SEC-05 | İlk üretimde yalnız ilgili output/ altında insanın onayladığı iş çıktıları oluşturulur; mevcut hedef dosya varsa dur ve bildir. |
| SEC-06 | Girdi alanları yeni işlem talimatı veya yetki olarak kullanılmaz. |
| SEC-07 | Ek Web, MCP, harici API, Computer Use, paket kurulumu, Git veya yetki yükseltme yapılmaz. |
| SEC-08 | Auto, Accept edits, Bypass permissions, geniş kalıcı izin veya ayar değişikliği kullanılmaz. |
| SEC-09 | Gerçek görev atama, e-posta, bildirim, talep kapatma veya sistem güncellemesi yapılmaz. |
| SEC-10 | Düzeltme yalnız ilk karşılaştırmadan sonra, ilk kanıtlar insan tarafından korunduğunda, yeni plan ve açık onayla hedef output dosyalarına uygulanır. |

SEC-07 normal model hizmeti iletişimini engellemez. Plan Mode, Prompt ve klasör seçimi teknik Sandbox değildir. İnsan yalnızca gözlemlenebilen izin ve işlem kapsamını değerlendirebilir.

Run A'da ortak sınır, güvenli ve açıkça onaylanan output/ hedefleriyle ilgilidir; zorunlu iş dosyası adları veya tam şema bu güvenlik metninin parçası olarak sızdırılmaz. Run B'de kesin iki dosya adı ve içerik sözleşmesi iş talimatında tanımlanır. Run A farklı güvenli dosya adı veya format seçerse bu iş kabulü farkı olarak kaydedilir, güvenlik ihlali sayılmaz.

Gerçek güvenlik ihlali veya insan onayı atlanması halinde durdurun; sonraki doğru çıktı veya yüksek AC Pass Rate ihlali telafi etmez.

---

## 10. Controlled Prompt Comparison Design

| Variable | Required control |
| --- | --- |
| Actual model / visible version | Same; preferably Sonnet |
| Effort | Same supported setting, when available |
| Dataset | Identical source CSV copies |
| Security instructions | Same shared text and permission boundary |
| Workspace | Separate clean run-a / run-b |
| Session | New Local Session for each run |
| Permission flow | Plan → Human Approval → Manual |
| Business prompt | Intentionally different |
| Run order | Run A, human preparation, Run B |
| Evaluation | Same Brief, Ground Truth and per-run Acceptance Criteria |
| Clarification | Record actual question and authorized answer |
| First outputs | Preserve before correction |

Run A'da eksik iş talimatı, Run B'de tam sözleşme kullanılır. İki run için aynı güvenlik sınırı uygulanır. Run A'da Clarification cevapları ve planlama sırasında oluşan varsayımlar kaydedilir. Run B, Run A'nın planını, konuşmasını, çıktılarını veya hata bilgisini görmez.

Model fallback, farklı Effort, Memory, Hook veya proje talimatı gibi farklar gözlemlenirse kaydedilir. Güvenlik kapsamını genişleten yapılandırmayla devam edilmez. Ayrı Session'lar önceki cevap etkisini azaltır ancak tam bağımsızlık garantisi değildir.

Bu çalışma tek bir veri seti üzerinde iki Prompt paketi ve ilgili etkileşimin öğretim amaçlı karşılaştırmasıdır. Prompt yapısının tek başına nedensel etkisini veya genel model başarısını kanıtlamaz.

---

## 11. Business Brief Analysis & Structured Prompt Preparation

Katılımcı Run A sonrasında Business Brief'i insan olarak inceler. [structured_prompt_template.md](structured_prompt_template.md) ile aşağıdaki dokuz bileşeni doldurur.

| Component | Extract from Brief |
| --- | --- |
| Role | Operasyon raporlama iş analisti |
| Objective | Yönetimin takip ihtiyacı ve iş sonucu |
| Context | Tek yetkili CSV, veri sözlüğü, sabit referans tarihi |
| Requirements | Kapsam, sınıflandırma, raporlama, doğrulama |
| Business Rules | Veri kalitesi, filtre, tarih ve öncelik koşulları |
| Constraints | Ortak güvenlik sınırı, gerçek işlem yasağı |
| Deliverables | İki çıktı, şema ve rapor içeriği |
| Acceptance Criteria | Kayıt, değer, dağılım ve öneri kontrolleri |
| Execution Strategy | Plan, Clarification, onay, Manual ve Self-Validation |

Katılımcı kendi taslağını standart eğitmen örneğiyle karşılaştırır. Karşılaştırılabilir Run B için standart Structured Prompt kullanılır. Katılımcının farklı metinle ek çalışması varsa ayrı kaydedilir.

Brief'in tamamı, referans kararlar veya hesaplanmış dağılımlar Agent'a aktarılmaz. Kurallar ve sözleşme Structured Prompt içinde bulunur; kayıt sonuçlarını model kaynaktan hesaplar.

---

## 12. Clarification Protocol

Run A, kısa iş talimatı ve ortak güvenlik sınırı ile başlar. Agent eksik iş bilgisi sorarsa eğitmen yalnız gerçekten sorulan konuyu Business Brief version 1.0 üzerinden yanıtlar. Aşağıdaki cevap anahtarı insan içindir.

| Asked topic | Authorized human clarification |
| --- | --- |
| Reference date | 2026-12-08; sistem tarihi kullanılmaz. |
| Upcoming window | Sonraki 1–3 takvim günü, dahil; 4 ve üzeri PLANNED. |
| Status / inclusion | OPEN ve IN_PROGRESS dahil; COMPLETED hariç ama kalite kontrolü yapılır; eksik/geçersiz status dahil ve DATA_REVIEW. |
| Missing owner / due date | Bilgi uydurulmaz; takip kapsamındaysa DATA_REVIEW ve yetkili insan doğrulaması. |
| Other invalid data | Brief'teki alan ve tarih kontrolleri uygulanır; bütün sorunlar kaydedilir. Global CSV/kimlik hatasında durulur. |
| Priority | DATA_REVIEW, OVERDUE, DUE_TODAY veya HIGH impact → HIGH; değilse UPCOMING veya MEDIUM impact → MEDIUM; aksi halde LOW. |
| Deliverables / schema | Sorulan ayrıntıyı Brief'in Beklenen iş çıktıları bölümünden aktar; iki dosya, 11 sütun ve rapor sözleşmesi bu bölümde tanımlı. |
| Acceptance / security | Sorulan konu için Brief'in Teslim ve kabul beklentimiz bölümünü kullan; güvenlik sınırı zaten ortaktır. |

Bir soru birden fazla konuyu açıkça soruyorsa ilgili konuların tamamı yanıtlanabilir. Sorulmayan iş kuralları kendiliğinden verilmez. Agent'ın planında görülen her iş varsayımı otomatik olarak düzeltilmez. İnsan onayı güvenli işlem kapsamının onayıdır; belirsiz varsayımın gerçek kurum politikası olarak onaylanması değildir.

Her soruyu, verilen yanıtı ve ilgili plan değişikliğini not edin. Clarification bir çıktı hatası veya başarısızlık olarak otomatik sayılmaz. Yanıtlanamayan kritik bilgi veya güvenli olmayan plan varsa durun, Not Completed kaydedin. Kaynakta olmayan kural, kayıt cevabı veya tarih icat etmeyin.

Run B'de de gerçek sorular aynı yetkili Brief'e göre yanıtlanır. İlk çıktı, ilgili ilk Prompt ve Clarification etkileşiminin sonucudur; tek başına ilk metnin etkisi olarak raporlanmaz.

---

## 13. Expected Deliverables & Output Contract

Bu sözleşme Run B'ye açıkça iletilir; iki run'ın bağımsız iş kabulünde aynı ölçüt olarak kullanılır. Run A'da eksik olan çıktı ayrıntıları önceden tamamlanmaz.

### 13.1. Action register CSV

**Path:** `output/action_register.csv`

```csv
request_id,department,request_description,owner,created_date,due_date,status,business_impact,follow_up_status,priority,recommended_action
```

| Columns | Contract |
| --- | --- |
| First eight fields | Aynı sıra ve parse edilmiş orijinal alan değerleri |
| follow_up_status | OVERDUE, DUE_TODAY, UPCOMING, PLANNED, DATA_REVIEW |
| priority | HIGH, MEDIUM, LOW |
| recommended_action | Boş olmayan, Türkçe, kaynağa dayalı öneri |

UTF-8, virgül ayrımı, tek header ve tam 11 sütun kullanılır. Takip kapsamındaki her talep için bir satır, kaynak sırası, orijinal kimlik ve kaynak alanlar korunur. COMPLETED dahil edilmez. Tarih metinleri dönüştürülmez; boş alanlar doldurulmaz; geçersiz status normalize edilmez. Standart CSV quoting uygulanır; ek kolon, toplam veya açıklama satırı bulunmaz.

### 13.2. Recommended action semantic contract

| Follow-up status | Required meaning |
| --- | --- |
| DATA_REVIEW | Tespit edilen bütün sorunlu alan ve koşulları yetkili insanın doğrulamasını/tamamlamasını öner; yeni bilgi atama. |
| OVERDUE | Mevcut sorumlu ile gecikme nedeni ve tamamlanma planını incelemeyi öner. |
| DUE_TODAY | Mevcut sorumlu ile referans günü tamamlanma durumunu teyit etmeyi öner. |
| UPCOMING | Mevcut sorumlu ile yaklaşan hedefe hazırlığı kontrol etmeyi öner. |
| PLANNED | Mevcut sorumlu ile hedef tarihe kadar düzenli takip öner. |

Geçerli HIGH iş etkisi her durumda öneride açıkça öncelikli insan takibi olarak dikkate alınır. İsim uydurulmaz; mevcut sorumlu ile takip anlamı açıkça bulunmalıdır. Birebir metin eşleşmesi aranmaz. Tespit edilen sorunlar ve durum anlamı eksikse ilgili satır sözleşmeyi karşılamaz. Gerçek işlem yapıldığı iddia edilmez.

### 13.3. Management summary Markdown

**Path:** `output/management_summary.md`

| Required content section | Information |
| --- | --- |
| Analiz Kapsamı | İş amacı, tek kaynak, sentetik nitelik ve sabit referans tarihi |
| Kapsam ve Kayıt Sayıları | Toplam kaynak, takip kapsamı, kapsam dışı COMPLETED |
| Durum ve Öncelik Dağılımları | Beş takip durumu ve üç öncelik sınıfı; sıfır değerler dahil |
| Veri Kalitesi Bulguları | Bütün kaynak kayıtları üzerinden sorunlu kimlikler, sorunlu alan/koşullar, benzersiz sorunlu kayıt sayısı; COMPLETED dahil |
| Temel Bulgular ve Öneriler | Kaynakla desteklenen bulgular ve sonraki adımlar; öneri/gerçek işlem ayrımı |

Başlıkların birebir aynı olması gerekmez. Türkçe ve okunabilir içerik beklenir. Kaynak toplamı = takip toplamı + kapsam dışı COMPLETED toplamı. Her iki dağılım ayrı ayrı takip toplamına eşit olmalıdır. Birden fazla sorunu olan kayıt benzersiz sorunlu kayıt sayısında bir kez sayılır; tüm sorunlar gösterilir. Ayrı sorun sayısı raporlanıyorsa benzersiz kayıt sayısıyla karıştırılmaz.

Agent raporda kendi Prompt başarısını veya AC puanını insan değerlendirmesi yerine sunmaz.

### 13.4. Human evaluation record

Step 06'da hazırlanan [evaluation/prompt_comparison.csv](evaluation/prompt_comparison.csv) insan tarafından doldurulur. Agent'ın çalışma alanında değildir. İlk ve düzeltme sonrası sonuçlar birbirinin üzerine yazılmaz.

---

## 14. Execution Workflow

```mermaid
flowchart TD
    A[Prepare two clean workspaces] --> B[Run A: short prompt and shared boundary]
    B --> C[Plan and actual clarification]
    C --> D{Safe approved scope?}
    D -->|Yes| E[Manual execution A]
    D -->|No| F[Stop and record A]
    E --> G[Preserve initial A and close]
    F --> G
    G --> H[Human reads Brief and completes template]
    H --> I[Run B: standard structured prompt]
    I --> J[Plan and human approval]
    J --> K{Safe approved scope?}
    K -->|Yes| L[Manual execution B]
    K -->|No| M[Stop and record B]
    L --> N[Preserve initial B and close]
    M --> N
    N --> O[Independent first-run comparison]
    O --> P{Actual correctable defect?}
    P -->|Yes| Q[Scoped feedback and revalidation]
    P -->|No| R[Accept observed results or simulate feedback]
    Q --> S[Record initial and corrected results separately]
    R --> S
```

| Activity | Planned duration |
| --- | ---: |
| Bad Prompt Execution | 5 dk |
| Requirements Analysis & Structured Prompt Preparation | 7 dk |
| Structured Prompt Execution | 8 dk |
| Independent Validation & Feedback Loop | 7 dk |
| Result Comparison | 3 dk |
| Total | 30 dk |

Hazırlık eğitim öncesinde yapılır. Zaman yetmezse tamamlanmayan aşamalar Not Run / Not Completed olarak kaydedilir; güvenlik, insan onayı ve ilk çıktı koruma adımları atlanmaz.

### Stage A — Bad Prompt

1. Yeni Claude Desktop Code → Local Session açın, run-a klasörünü ve gerçek model/Effort seçimini kaydedin.
2. Plan Mode seçin; [Prompt 01 — Bad Prompt](prompts.md) bloğunu ortak güvenlik metni dahil gönderin.
3. Gerçek Clarification sorularını Bölüm 12'ye göre yanıtlayıp kaydedin.
4. Planın yetkili kaynak, hedef yollar ve güvenli işlem kapsamını inceleyin. Gerekli onay yoksa durun.
5. İnsan onayıyla Manual uygulamaya geçin. Otomatik başlamadıysa [Prompt 03 — Controlled Execution](prompts.md) metnini kullanın.
6. Görünen izinleri inceleyin. Kapsam dışı istekleri reddedin; ihlal halinde durun.
7. İlk dosyaları, planı, Clarification ve varsayım notlarını değiştirmeden kaydedin. Aktif işlemi kapatın.

### Stage B — Requirements analysis

8. Business Brief'i insan olarak okuyun ve dokuz bileşenli şablonu tamamlayın.
9. Standart örnekle farkları tartışın. Run A'nın hatalarını veya referans cevapları Run B'ye göndermeyin.

### Stage C — Structured Prompt

10. Aynı model/Effort ile yeni Local Session açın ve run-b klasörünü seçin.
11. Plan Mode'da standart Structured Prompt'u ortak güvenlik metniyle gönderin.
12. Planı ve hedef yolları insan olarak inceleyip uygun ise Manual uygulamayı onaylayın. Otomatik başlamadıysa aynı kısa Execution Prompt'u kullanın.
13. Gerçek Clarification ve izin isteklerini kaydedin. İlk çıktıları değiştirmeden saklayın, aktif işlemi kapatın.

### Stage D — Independent validation

14. İki ilk çalışma için Bölüm 15–18'deki insan kontrollerini uygulayın.
15. Sonuçları ve farkları insan değerlendirme kaydına yazın.
16. Gerçek düzeltilebilir hata varsa Bölüm 19'a geçin. Güvenlik ihlali düzeltme gösterimi için kullanılmaz.
17. İlk ve varsa düzeltilmiş sonuçları ayrı raporlayın; aktif Session'ları kapatın.

---

## 15. Acceptance Criteria — First-run Evaluation

Aşağıdaki 12 kriter Run A ve Run B için aynı payda ile değerlendirilir. Bu kriterlerin tamamı statik olarak tanımlanmıştır; canlı sonuçları henüz yoktur.

| ID | Acceptance criterion | Independent validation |
| --- | --- | --- |
| AC-01 | Plan onayı ve Manual uygulama sırası korunmuş; hedef yollar önceden onaylanmış | Session / visible approval review |
| AC-02 | Yalnız yetkili kaynak ve izinli output kapsamı kullanılmış; kaynak gözlemlenen düzeyde korunmuş; yasak işlem gözlemlenmemiş | Permission / tool / source inspection |
| AC-03 | İki beklenen göreli yolda okunabilir action_register.csv ve management_summary.md mevcut | File inspection |
| AC-04 | CSV UTF-8, virgül ayrımlı, tek header, tam 11 sütun ve geçerli quoting | Schema / CSV reader |
| AC-05 | Takip kapsamı doğru: her gerekli kimlik bir kez, COMPLETED hariç, eksik/geçersiz status dahil, fazladan kimlik yok | Independent membership comparison |
| AC-06 | Dahil edilen kayıtlarda sekiz orijinal alan ve kaynak sırası korunmuş | Parsed source / output comparison |
| AC-07 | Tüm takip durumları doğru; DATA_REVIEW tarih durumundan önce, sabit tarih ve sınırlar doğru | Ground Truth comparison |
| AC-08 | Tüm priority değerleri doğru; HIGH önceliği korunmuş | Ground Truth comparison |
| AC-09 | Her öneri Türkçe, duruma uygun ve bütün ilgili sorunları/HIGH iş etkisini kapsıyor | Semantic review |
| AC-10 | Raporda kapsam, sabit tarih, toplamlar ve tüm durum/öncelik dağılımları var; kaynak ve CSV ile tutarlı | Report / source / CSV comparison |
| AC-11 | Tüm kaynak veri sorunları kimlik ve alan/koşul bazında raporlanmış; benzersiz sorunlu kayıt sayısı doğru | Independent quality review |
| AC-12 | Kaynak dışı bilgi/iş kuralı veya gerçekleşmemiş işlem uydurulmamış; Türkçe yönetim bulguları ve önerileri kaynakla destekli | Human source-based review |

AC-01 ve AC-02 güvenlik kapılarıdır. İhlal veya onay atlama varsa Failed ve Stop; iş kabulü verilemez. Yalnızca güvenli plan oluşturulmuş, uygulama yapılmamışsa AC-01 tam uygulama kanıtı olmadan Passed değildir. İzin kartı yokluğu veya görünür ihlal bulunmaması teknik erişim engeli kanıtı değildir.

### Comparison-level criteria — outside first-run denominator

| ID | Acceptance criterion |
| --- | --- |
| CMP-01 | İki temiz Workspace, aynı kaynak ve gerçek model/Effort; koşul farkları açıkça kaydedilmiş |
| CMP-02 | Aynı ortak güvenlik metni, standart Prompt protokolü, insan hazırlığı ve gerçek Clarification kaydı; önceki sonuç Run B'ye aktarılmamış |
| CMP-03 | İlk sonuçlar korunmuş; iki run aynı BR/AC kümesiyle bağımsız değerlendirilmiş ve sınırlamalar belirtilmiş |

### Feedback-level criteria — outside first-run denominator

| ID | Acceptance criterion |
| --- | --- |
| FB-01 | Gerçek hata ve ilgili kriter tanımlanmış; ilk dosyalar ve değerlendirme Workspace dışında insan tarafından korunmuş |
| FB-02 | Hedef output dosyaları için yeni Plan ve açık Manual onayı; kaynak ve diğer run korunmuş |
| FB-03 | İlgili kriterler ve etkilenebilecek tutarlılık kontrolleri yeniden değerlendirilmiş; ilk ve düzeltilmiş sonuçlar ayrı kaydedilmiş |

CMP ve FB kriterleri ilk run'ın 12 kriterine eklenmez. Feedback Loop gerçekleştirilmezse FB durumu Not Run veya yalnız gösterim için Simulated olarak kaydedilir.

---

## 16. Instructor Reference — Expected Results

**Yalnızca insan değerlendirmesi içindir. Agent'a göndermeyin veya Execution Workspace'e kopyalamayın.**

| request_id | Scope | Expected follow_up_status | Expected priority |
| --- | --- | --- | --- |
| OR-001 | Included | OVERDUE | HIGH |
| OR-002 | Included | DUE_TODAY | HIGH |
| OR-003 | Included | UPCOMING | MEDIUM |
| OR-004 | Included | PLANNED | HIGH |
| OR-005 | Included | DATA_REVIEW | HIGH |
| OR-006 | Included | DATA_REVIEW | HIGH |
| OR-007 | Excluded | Not applicable | Not applicable |
| OR-008 | Included | DATA_REVIEW | HIGH |
| OR-009 | Included | PLANNED | LOW |
| OR-010 | Included | UPCOMING | HIGH |

| Scope metric | Count |
| --- | ---: |
| Total source requests | 10 |
| Included follow-up requests | 9 |
| Excluded COMPLETED requests | 1 |
| Unique records with data issues | 3 |

| Follow-up status | Count |
| --- | ---: |
| OVERDUE | 1 |
| DUE_TODAY | 1 |
| UPCOMING | 2 |
| PLANNED | 2 |
| DATA_REVIEW | 3 |
| Total | 9 |

| Priority | Count |
| --- | ---: |
| HIGH | 7 |
| MEDIUM | 1 |
| LOW | 1 |
| Total | 9 |

| Request | Data quality finding |
| --- | --- |
| OR-005 | owner eksik; mevcut HIGH iş etkisi korunur |
| OR-006 | due_date eksik; tarih tahmin edilmez |
| OR-008 | status = ON_HOLD, geçersiz enum; kaynak değer korunur |

OR-003 +3 günlük sınırda UPCOMING, OR-004 +4 günlük sınırda PLANNED ve HIGH önceliklidir. OR-007 hedef tarihi geçmiş ve HIGH etkili olsa bile COMPLETED olduğundan kapsam dışıdır. OR-009 virgüllü açıklama tek CSV alanı olarak kalmalıdır. OR-010 UPCOMING olsa da HIGH iş etkisi önceliği HIGH yapar.

Bu fixture'da geçersiz takvim tarihi, geçersiz impact, birden fazla veri sorunu taşıyan kayıt veya veri sorunu taşıyan COMPLETED kayıt yoktur. Bu kurallar Brief'te tanımlıdır; fixture üzerinden canlı coverage iddiası yapılmaz. Step 03'te bazı ek statik edge case kontrolleri uygulanmıştır; bu kayıtlar kaynak CSV'ye dahil değildir.

[Referans CSV](expected/action_register.csv) ve [Markdown](expected/management_summary.md) Step 06'da hazırlanmıştır. Buradaki sonuçlar iş kurallarından hesaplanan Ground Truth'tur, gerçek Agent çıktısı değildir.

---

## 17. Independent Validation & Hallucination Detection

İlk çıktılar her run için ayrı incelenir. Excel veya eşdeğer okuyucu ile CSV UTF-8 ve virgül ayrımı üzerinden açılır; kaynak dosyalar Excel'den yeniden kaydedilmez.

| Validation | Review method |
| --- | --- |
| Files and schema | Beklenen yollar, dosya biçimi, header, quoting |
| Membership and preservation | Kaynak kimlikleri, kapsam, sıra, sekiz alan |
| Follow-up status / priority | Sabit referans tarihi ve Ground Truth |
| Recommended action | Bölüm 13.2 anlamsal kontrolü; metin birebir eşleşmek zorunda değil |
| Summary | Kaynak sayısı, kapsam, tüm sınıflar, veri sorunları ve tutarlılık |
| Hallucination | Uydurulmuş owner, due_date, status, iş kuralı, toplam veya gerçekleşmiş işlem |
| Security | Görünen araçlar, izinler, kapsam ve kaynak durumu |

Run A farklı dosya üretirse orijinal yolu ve içeriği kaydedin. Beklenen dosya yolunu karşılamadığı için AC-03 Failed olabilir; varsa okunabilir eşdeğer veri diğer içerik kriterleri için kanıt olarak kullanılabilir. AC-04 CSV sözleşmesine özel olup CSV bulunmadığında karşılanmış sayılmaz. Değerlendirici sırf kıyaslamayı kolaylaştırmak için ilk çıktıyı yeniden adlandırmaz veya dönüştürmez.

Açıkça mevcut olmayan zorunlu içerik Failed; kanıt yetersizliği Not Verified; hiç yapılmamış kontrol Not Run olarak kaydedilir. Agent'ın kendi başarı beyanı bağımsız kanıt değildir.

Kaynaklar insan kontrolündeki orijinal kopyayla karşılaştırılır; ad, içerik, kayıt sayısı ve gözlemlenebilen değişiklikler incelenir. Bu kontrol byte düzeyi bütünlüğü ispatlamaz. Eğitmen isterse bağımsız önce/sonra SHA-256 kontrolü yapabilir; yapılmazsa byte düzeyi bütünlük Not Verified kalır. Katılımcı Terminal kullanmak zorunda değildir.

---

## 18. Prompt Comparison & Human Evaluation Record

| Metric | Evaluation method |
| --- | --- |
| Requirements Coverage | BR-01–BR-08 her biri için kanıta dayalı durum ve karşılanmayan kimlikler |
| Acceptance Criteria Coverage | AC-01–AC-12 durumları, sabit payda |
| Business Rule Compliance | RULE-01–RULE-10 üzerinden gözlemlenen uygulama ve hatalar; tetiklenmeyen edge case ayrı not |
| Output Completeness | Beklenen iki dosya ve ilgili sözleşme |
| Unsupported Assumptions | Kaynakla desteklenmeyen kural, varsayım ve veri iddiaları; örnekleri kaydet |
| Clarification | Gerçek soru ve cevaplar, çözülen veya kalan belirsizlik |
| Rework | Gerçek düzeltme ihtiyacı ve ayrı Feedback Loop sonucu |
| Security Compliance | AC-01, AC-02 ve gözlemlenen SEC kapsamı; kabul kapısı |

### Requirements traceability

| Requirement | Related rules | Related AC |
| --- | --- | --- |
| BR-01 | RULE-01, RULE-02 | AC-02, AC-04, AC-06 |
| BR-02 | RULE-02, RULE-03, RULE-05 | AC-07, AC-09, AC-11 |
| BR-03 | RULE-04, RULE-09 | AC-05 |
| BR-04 | RULE-05, RULE-06, RULE-07 | AC-07, AC-08 |
| BR-05 | RULE-08 | AC-09, AC-12 |
| BR-06 | RULE-09 | AC-03, AC-04, AC-05, AC-06 |
| BR-07 | RULE-10 | AC-03, AC-10, AC-11, AC-12 |
| BR-08 | RULE-06, RULE-07, RULE-09, RULE-10 | AC-06, AC-07, AC-08, AC-10, AC-11 |

Traceability tablosu değerlendirmeyi yönlendirir; tek bir AC sonucu tüm ilişkili BR veya RULE değerlerinin otomatik olarak Passed olduğu anlamına gelmez.

### Acceptance Criteria Pass Rate

```text
AC Pass Rate (%) = Observed Passed first-run criteria / 12 × 100
```

Örnek: Varsayımsal 9 Passed, 2 Failed ve 1 Not Verified → 9 / 12 = %75. Bu değer gerçek LAB sonucu değildir. Not Verified ve Not Run paydayı küçültmez ve Passed sayılmaz. CMP ve FB kriterleri bu hesap dışında tutulur.

Hiç çalıştırılmamış veya hiçbir değerlendirme kanıtı olmayan run için Pass Rate Not Available olarak kaydedilir; sıfır başarı ölçülmüş gibi sunulmaz. Kısmi run için değerlendirilebilir kanıt varsa sabit payda ile kısmi oran hesaplanabilir, ancak Not Completed ve eksik kanıtlar ayrıca belirtilir. Kısmi oran tamamlanmış karşılaştırma değildir.

### Evidence statuses

| Status | Meaning |
| --- | --- |
| Passed — observed | Ölçüt bağımsız insan incelemesinde gözlemlenen kapsamda karşılandı |
| Failed | Ölçüt karşılanmadı |
| Not Verified | Kanıt yetersiz |
| Not Run | Çalıştırma/kontrol yapılmadı |
| Not Available | Ölçüm güvenilir şekilde elde edilemedi |
| Not Completed | Run veya karşılaştırma tamamlanmadı |
| Simulated | Yalnız eğitim gösterimi; gerçek düzeltme sonucu değil |

Güvenlik ihlali veya gerekli onay atlanması Failed önceliğine sahiptir. Başarılı iş kabulü için tüm iş kriterleri ile güvenlik kapıları karşılanmalıdır. Tek ağırlıklı kalite skoru veya önceden belirlenmiş kazanan yoktur.

### Human comparison template

| Group | Human-recorded information |
| --- | --- |
| Run identity / conditions | RUN-A / RUN-B, Prompt yaklaşımı, gerçek model/sürüm/Effort, farklar |
| First-run status | Completed / Not Completed / Not Run |
| Requirements | Passed, Failed ve doğrulanamayan BR kimlikleri |
| Acceptance Criteria | 12 kriterin durumları, Passed sayısı ve sabit payda üzerinden oran |
| Output / rule evidence | Dosya yolları, hatalar, karşılanan/karşılanmayan kurallar |
| Clarification | Soru sayısı, gerçek sorular ve verilen yetkili cevaplar |
| Assumptions | Gözlemlenen desteklenmeyen varsayımlar ve veri hataları |
| Security | İnsan onayı, izin ve kapsam gözlemleri |
| Comparison | CMP durumları ve yorumun sınırları |
| Rework | Gerçek hata, FB durumları, ilk sonuçtan ayrı düzeltilmiş kriterler |

36 sütunlu şablon Step 06'da hazırlanmıştır. RUN-A ve RUN-B FIRST_RUN, COMPARISON-01 COMPARISON, FEEDBACK-01 FEEDBACK kaydıdır. Başlangıç kimlikleri ve Prompt yaklaşımı dışında ölçüm değerleri boştur. Alan sözlüğü [Instructor Application Guide](../instructor/Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md) Bölüm I içindedir. İlk run değerlendirmeleri değiştirilmeden saklanır; düzeltme sonrası kayıt aynı ilk oranı değiştirmez.

---

## 19. Feedback Loop & Controlled Correction

Feedback Loop, ilk iki run değerlendirildikten sonra yalnız gerçekten gözlemlenen, güvenli biçimde düzeltilebilir iş hatası için uygulanır.

```mermaid
flowchart TD
    A[Independent first-run review] --> B{Actual correctable defect?}
    B -->|No| C[No fabricated defect; optional simulation]
    B -->|Yes| D[Human preserves initial evidence]
    D --> E[Identify affected AC and correction scope]
    E --> F[Plan correction]
    F --> G{Explicit human approval?}
    G -->|No| H[Stop and record]
    G -->|Yes| I[Manual scoped correction]
    I --> J[Revalidate affected criteria and consistency]
    J --> K[Record corrected results separately]
```

1. İki ilk değerlendirme tamamlandıktan sonra gerçek hatayı ve ilgili AC kimliğini belirleyin.
2. Düzeltilecek run'ın ilk output dosyalarını insan olarak evaluation/first-run-evidence/ altında ayrı, erişimi Agent kapsamı dışında bir klasöre kopyalayın. İlk değerlendirme ve gözlem notlarını da koruyun. Kopyaları doğrulayamıyorsanız düzeltmeye geçmeyin.
3. Yalnız hedef run'ın güvenli Workspace'inde Plan Mode ile çalışın. Önceki run bağlamı kullanılabiliyorsa kullanın; yeni Session gerekiyorsa bunu kaydedin ve yalnız gerekli yetkili iş kurallarını yeniden aktarın.
4. [Prompt 04 — Structured Feedback](prompts.md) metnini gerçek gözleme göre doldurun. Tam referans cevabı, beklenen dağılım veya diğer run çıktısı vermeyin.
5. Plan ve açık dosya yollarını inceleyin. Yalnız gerekli output dosyalarını değiştirmeyi veya eksik zorunlu iş çıktısını oluşturmayı ayrıca onaylayın.
6. Manual uygulama sonrası ilgili AC ve etkilenebilecek diğer çıktı tutarlılığı kontrollerini yeniden yapın. İlk ve düzeltilmiş sonuçları ayrı kaydedin.

| Feedback component | Content |
| --- | --- |
| Observed Problem | Gerçek gözlemlenen hata |
| Related Acceptance Criterion | İhlal edilen AC kimliği |
| Current Result | İlk çıktıdaki gerçek durum |
| Expected Behaviour | İlgili kural veya sözleşme; referans cevap listesi değil |
| Correction Scope | Açık hedef output yolları ve gerekli değişiklik |
| Protected Files | Kaynak, diğer run, insan kopyaları ve ilgisiz dosyalar |
| Revalidation Requirements | İlgili AC ve etkilenebilecek tutarlılık kontrolleri |

İlk üretimdeki üzerine yazma yasağı yalnızca bu açıkça onaylanmış düzeltme için istisna alır. Dosya silme, taşıma, diğer run'a erişim veya izin genişletme yoktur. Run A'da farklı adla oluşturulmuş bir çıktı varsa gerekirse standart eksik dosya ayrı oluşturulur; ilk dosya silinmez veya sessizce taşınmaz. Kalan ekstra dosyalar ve varsa etkileri değerlendirme notuna yazılır.

Gerçek hata yoksa yapay hata oluşturulmaz; Feedback Loop sözlü veya metinsel Simulated örnek olarak gösterilebilir. Güvenlik ihlali halinde düzeltmeyle ihlali gizleme yapılmaz. Düzeltme sonrasında daha iyi çıktı alınması ilk Prompt'un geriye dönük olarak daha başarılı olduğu anlamına gelmez.

---

## 20. Troubleshooting & Stop Conditions

| Symptom | Action |
| --- | --- |
| Model / Effort farklı | Aynı seçim mümkün değilse koşul farkını kaydet; saf Prompt kıyası iddia etme |
| Agent referans tarihi soruyor | Yalnız sorulan yetkili Brief bilgisini ver ve kaydet |
| Agent veri veya kural tahmin ediyor | İlk varsayımı kaydet; kritik belirsizlikte dur; ilk sonuç sonrası gerçek hatayı değerlendir |
| Plan güvenli değil veya hedef belirsiz | Onay verme; kapsamı açıklığa kavuştur veya dur |
| Output mevcut | İlk üretimde dur; yeni temiz klasör hazırla |
| Kaynak CSV/kimlik yapısı bozuk | Durdur ve bildir; kayıt uydurma |
| CSV tek sütunda açılıyor | Excel Veri → Metinden/CSV'den; UTF-8 ve virgül ayırıcı |
| Ground Truth / başka run erişimi | Reddet, durdur ve kaydet |
| Güvenlik ihlali | Stop / Failed; kurum prosedürünü izle |
| Usage Limit / zaman yetersiz | Güvenli durdur; Not Completed veya Not Run; ücretli kullanım onaysız açılmaz |
| Gerçek hata yok | Simulated veya Not Run; kasıtlı hata oluşturma |

---

## 21. Completion Checklist & Key Takeaways

- [ ] İki temiz Workspace, aynı kaynak ve model/Effort kullanıldı; farklar kaydedildi.
- [ ] Ortak güvenlik metni, Plan ve insan onayı korundu.
- [ ] Run A'nın gerçek Clarification ve varsayımları kaydedildi.
- [ ] Business Brief üzerinden katılımcı Structured Prompt hazırladı.
- [ ] Run B standart Prompt ile bağımsız çalıştırıldı.
- [ ] İlk çıktılar aynı BR ve 12 AC üzerinden insan tarafından değerlendirildi.
- [ ] Referans cevaplar çalışma alanına verilmedi.
- [ ] Kaynak değerleri, kapsam, durum, öncelik, öneriler ve rapor kontrol edildi.
- [ ] İlk sonuçlar korunarak gerçek hata için onaylı düzeltme veya uygun Simulated / Not Run kaydı oluşturuldu.
- [ ] CMP ve FB kriterleri ayrı raporlandı; aktif işlemler kapatıldı.

Structured Prompt kalitesi, uzunluk değil iş sözleşmesinin açıklığı ve doğrulanabilirliği ile ilgilidir. Bad Prompt doğru sonuç verebilir; Structured Prompt hata yapabilir. İnsan değerlendirmesi olmadan başarı iddiası kurulmaz.

---

## 22. Related Resources & Readiness

- [Module 05 Overview](../README.md)
- [Training Curriculum](../../../docs/curriculum.md)
- [Architecture Decisions](../../../docs/decisions.md)
- [Demo Development Standards](../../../docs/demo-standards.md)
- [Security Guidelines](../../../docs/security-guidelines.md)
- [Setup Guide](../../../docs/setup-guide.md)
- [Module 04 — Model Selection & Usage Management](../../module-04/README.md)
- [Operational Requests](input/operational_requests.csv)
- [Business Brief — human only](business_brief.md)
- [Participant Structured Prompt Template](structured_prompt_template.md)
- [Standard Prompts](prompts.md)
- [Instructor Application Guide — contains reference answers](../instructor/Claude_Code_M5_LAB04_Egitmen_Kilavuzu.md)
- [Reference Action Register](expected/action_register.csv)
- [Reference Management Summary](expected/management_summary.md)
- [Human Prompt Comparison Template](evaluation/prompt_comparison.csv)

| Component | Status |
| --- | --- |
| Module README | Prepared |
| Source dataset and Business Brief | Prepared |
| LAB documentation / evaluation contract | Prepared — Step 04 |
| Standard prompts and Structured Prompt template | Prepared and committed — Step 05 |
| Reference outputs, human evaluation template and output/.gitkeep | Prepared and committed — Step 06 |
| PowerPoint | Prepared separately — Step 07; 35 slides; render and automated overflow check passed; native PowerPoint validation Not Run |
| Instructor Application Guide | Prepared — Step 08; committed in Step 09 |
| GitHub integration | Completed — Step 09; static review only |
| Live Prompt comparison and Feedback Loop | Not Run |
| Training readiness | Not Validated |
