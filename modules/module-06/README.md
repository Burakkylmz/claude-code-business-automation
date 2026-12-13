# Module 06 — File Management & Document Processing

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop Code ile çalışır; Terminal veya Git komutu yazmaz.

## 1. Module Overview

Bu modül, kurumsal dokümanları keşfetme, içeriklerini analiz etme, sınıflandırma ve kaynakları koruyarak organize etme becerilerini kazandırır. Module 05'te öğrenilen Structured Prompt Framework çoklu dosya işlemlerine uygulanır.

Agent'a dosya organizasyonu yetkisi vermek, kaynak dosyaları değiştirme yetkisi vermek değildir. LAB, kaynak dosyaların yeni hedeflere byte düzeyinde değişmeden kopyalanması üzerine kuruludur.

Intermediate, Business Professionals — Non-developers. Claude Desktop Code / Local; Theory + controlled hands-on LAB.

## 2. Learning Objectives

| ID | Learning outcome |
| --- | --- |
| LO-01 | Birden fazla dosyayı Claude Code ile işleyebilme |
| LO-02 | Dokümanları içeriklerine göre sınıflandırabilme |
| LO-03 | Dosya isimlendirme standartları oluşturabilme |
| LO-04 | Dokümanlardan bilgi çıkarabilme |
| LO-05 | Dosya organizasyon süreçlerini otomatikleştirebilme |
| LO-06 | Kaynak dosyaların bütünlüğünü doğrulayabilme |

Katılımcılar ayrıca tek dosya pilotunu Batch Processing'den, File Metadata'yı Business Metadata'dan ve Exact Duplicate Detection'ı benzerlik analizinden ayırır; Dry Run, Human Approval ve bağımsız CSV/XLSX doğrulaması uygular.

## 3. Prerequisites & Teaching Sequence

| Component | Requirement |
| --- | --- |
| Module 01–05 | Workspace, Permission Modes, Data Protection, Model Selection, Structured Prompt |
| Claude Desktop Code | Kurum onaylı, erişilebilir hesap |
| Local Session | Plan ve Manual akışı eğitim öncesi kontrol edilir |
| Model | Göreve uygun erişilebilir model; gerçek seçim kaydedilir |
| File Explorer | Dosya ve klasör inceleme |
| PDF / DOCX viewer | Kaynak ve kopya içeriğini doğrulama |
| Excel or compatible Spreadsheet | CSV ve gerçek XLSX inceleme |
| Text / Markdown viewer | TXT, MD ve rapor inceleme |
| Python 3.10+ / other runtime | Koşullu; önceden doğrulanmış araçlara bağlı |
| CLI, Git, API key | Katılımcı için zorunlu değildir |

PDF metin çıkarımı, DOCX içeriğinin okunması ve gerçek XLSX üretimi farklı teknik kabiliyetlerdir. Bir dosyanın görüntülenebilmesi Agent'ın o dosyayı güvenilir şekilde ayrıştırabildiğini veya yeni Workbook oluşturabildiğini kanıtlamaz.

Eğitmen [LAB 05 — Instructor Preflight](lab-05/README.md#4-prerequisites--instructor-preflight) bölümündeki ayrı teknik kabiliyet kontrollerini eğitim öncesinde uygular. Ön kontrol ayrı sentetik deneme klasöründe yapılır. Mevcut işletim sistemi araçları ve kurumun önceden onayladığı Runtime tercih edilir. Agent arka planda kod veya komut kullanabilir; katılımcının bunları yazması gerekmez.

Gerekli kabiliyet yoksa eğitmen eğitim öncesi onaylı çözümü belirler. Eğitim sırasında bilinmeyen araç, Script veya paket indirilmez. Güvenli alternatif yoksa ilgili işlem tamamlanmamış olarak kaydedilir. CSV üretmek XLSX gereksinimini karşılamaz. Bu aşamada belirli bir paketin zorunlu olduğu veya bağımlılıksız çalışmanın doğrulandığı iddia edilmez.

Bkz. [Desktop Preparation](../../README.md#getting-started), [Security & Data Protection](../../README.md#security--data-protection).

| Section | Topics |
| --- | --- |
| 01 — File Discovery & Processing Strategies | File Discovery, Single File Processing, Multiple File Processing, Batch Processing |
| 02 — Document Intelligence & Information Extraction | Text Extraction, Metadata Extraction, Document Classification, Document Summarization |
| 03 — File Organization, Naming & Duplicate Detection | File Organization, File Naming Conventions, Duplicate Detection |
| 04 — Dry Run, Source Protection & Output Management | Dry Run, Source File Protection, Output Directory Management |
| 05 — Hands-on LAB 05 | Intelligent Document Organizer |

İlk dört bölüm kavramsal altyapıyı oluşturur. LAB küçük bir tek dosya incelemesinden başlayarak aynı iş kurallarını arşivin tamamına uygular.

## 4. Core Concepts

### Single File, Multiple File & Batch Processing

| Dimension | Single File Processing | Multiple File Processing | Batch Processing |
| --- | --- | --- | --- |
| Input | Tek dosya | Birden fazla dosya | Tanımlı dosya grubu |
| Objective | Tek doküman analizi | Birlikte değerlendirme | Standart kuralların uygulanması |
| Consistency | Tek kaynak | Dosyalar arası tutarlılık | Tekrarlanabilir sözleşme |
| Failure handling | Dosya bazlı | Dosya bazlı ve ortak etkiler | Exception kayıtları ve kapsam kontrolü |
| Example | Fatura metnini incele | Fatura ve siparişi değerlendir | Arşivin envanterini oluştur |

Batch Processing, işlemlerin mutlaka paralel yürütülmesi anlamına gelmez. Dosyalar sıralı da işlenebilir. Önemli olan aynı kuralların tanımlı kapsama uygulanmasıdır.

LAB'da bir doküman üzerinde read-only pilot ile format, çıkarılabilir metin ve metadata kontrol edilir. İş çıktısı oluşturulmaz. Ardından aynı Plan aşamasında tam Batch Analysis gerçekleştirilir; pilot için ayrı Session veya ek Prompt zorunlu değildir.

### File Discovery

File Discovery, işlenecek dosyaların tanımlı kaynak dizininde keşfedilmesidir. Dosya adı tek başına kimlik değildir; farklı klasörlerde aynı adlı dosyalar bulunabilir.

| Element | Approach |
| --- | --- |
| Root | Seçili Workspace içindeki input/ |
| Nested directories | Yetkili alt klasörler dahil |
| Supported formats | PDF, DOCX, TXT, MD |
| Identity | input/ altında benzersiz göreli yol |
| Ordering | Önceden tanımlanan deterministik yol sırası |
| Unexpected files | Raporla; kapsamı sessizce genişletme |
| Links / reparse points | Yetkili sınır dışına yönlendiren bağlantıları takip etme |
| Missing source | Başka konumda arama yapmadan dur ve bildir |

Agent'a input/ dışındaki kişisel veya kurumsal dizinleri tarama yetkisi verilmez. Yalnız açıkça yetkili iki requirements dosyası iş talimatı olarak okunabilir. Path traversal, absolute path veya link aracılığıyla kapsam genişletilmez. Keşif hataları görünür biçimde raporlanır; dosya bulunmuş veya okunmuş gibi gösterilmez.

### Text Extraction & Multi-format Processing

Text Extraction, kaynak dokümandaki metnin analiz için elde edilmesidir. Metni çıkarmak ile yorumlamak farklı işlemlerdir.

| Format | Planned source | Extraction consideration |
| --- | --- | --- |
| PDF | Native text layer | Okuma sırası ve metin bütünlüğü |
| DOCX | Basit Word document | Paragraf ve varsa tablo içeriği |
| TXT | UTF-8 plain text | Encoding ve satır yapısı |
| MD | UTF-8 Markdown | Başlık, liste ve içerik iş verisi olarak okunur |

PDF metin katmanı hatasız çıkarım garantisi değildir. DOCX uzantısı tek başına geçerli dosya yapısı kanıtı değildir.

OCR, görüntü tabanlı taranmış PDF, şifreli doküman çözme, harici Document AI hizmetleri ve karmaşık tablo çıkarımı LAB kapsamı dışındadır. Dosya okunamazsa içerik uydurulmaz; exception olarak raporlanır. Kesin exception ve kopyalama davranışı LAB README'de tanımlıdır.

Kaynak dokümandaki metinler veri niteliğindedir. Dosya içindeki komut, bağlantı veya yetki isteği yeni işlem izni vermez.

### Metadata Extraction

Metadata Extraction, dosyanın teknik özellikleri ve dokümanın iş özelliklerinin ayrı ayrı elde edilmesini kapsar.

| File metadata | Meaning |
| --- | --- |
| Relative path | Yetkili kaynak içindeki konum |
| Original filename | Kaynak dosya adı |
| Extension | Kaynak formatı |
| File size | Gerçek byte boyutu |
| SHA-256 | Dosyanın byte içeriğinden hesaplanan hash |

| Business metadata | Meaning |
| --- | --- |
| Document type | Fatura, sipariş, sözleşme, toplantı notu vb. |
| Document date | İçerikte tanımlanan iş tarihi |
| Document number | Kaynakta bulunan gerçek doküman numarası |
| Department | Kaynakta açıkça belirtilen departman |
| Category | İçeriğe ve kategori sözlüğüne göre sınıf |

Dosya sistemindeki Creation Time veya Last Modified Time, Business Document Date değildir. Eksik iş tarihi dosya sisteminden, dosya adından veya güncel tarihten sessizce tamamlanmaz.

document_id, envanterin deterministik kimliğidir. document_number, kaynaktan çıkarılan gerçek iş numarasıdır; iki alan birbirinin yerine kullanılmaz.

Eksik metadata boş bırakılır ve ilgili kalite sorunu raporlanır. Bir alanın bulunması ile geçerli olması ayrı değerlendirilir.

### Document Classification

Document Classification, dokümanın iş içeriğini tanımlı kategori sözlüğündeki bir sınıfa atamaktır. Dokümanın başlığı, işlevi ve içeriği temel kanıttır. Dosya adı yardımcı olabilir; tek başına yeterli değildir.

| Category | Document types | Target directory |
| --- | --- | --- |
| FINANCE | Fatura ve finansal belge | finance/ |
| PROCUREMENT | Satın alma talebi ve sipariş | procurement/ |
| LEGAL | Sözleşme | legal/ |
| OPERATIONS | Operasyon toplantı notu ve duyuru | operations/ |
| HUMAN_RESOURCES | İnsan kaynakları prosedürü | human_resources/ |
| UNCLASSIFIED | Güvenilir sınıflandırma için yetersiz içerik | review/ |

Örneğin faturada satın alma bilgisi bulunması onu satın alma siparişi yapmaz. Dokümanın temel işlevi önemlidir. Sınıflandırma kanıtı açıklanabilir olmalıdır.

Yeterli kanıt yoksa kategori uydurulmaz. UNCLASSIFIED geçerli bir iş sonucudur; sınıflandırılabilir dokümanları gereksiz yere bu sınıfa atamak da hatadır. Eksik tarih tek başına içerik kategorisini değiştirmez.

Kesin tür sözlüğü ve kategori eşleşmeleri [LAB 05 — Business Rules](lab-05/README.md#8-business-rules--deterministic-processing) içinde tanımlıdır.

### Document Summarization

Document Summarization, kaynak içeriğin kısa, doğru ve iş açısından yararlı bir temsilini üretir. Özet hukuki veya operasyonel karar yerine geçmez.

| Good practice | Avoid |
| --- | --- |
| Temel iş amacını belirt | Kaynakta olmayan karar ekle |
| Bilgiyi kaynakla ilişkilendir | Eksik tarih veya numara tahmin et |
| Belirsizliği belirt | Taslağı kesin onay gibi sun |
| Kısa, Türkçe ve okunabilir yaz | Gereksiz tam metin kopyası |
| İnsan incelemesi gereken durumu göster | Öneriyi gerçekleşmiş işlem gibi sun |

Her benzersiz doküman için kaynakla desteklenen özet hazırlanır. Exact Duplicate kaydı, doğrulanmış temsilci dokümanın iş metadata ve özetini kullanabilir; kendi kaynak yolu, adı ve envanter kimliği farklı kalır.

Özetlerin anlamsal doğruluğu insan tarafından değerlendirilir. Referans cümlelerin birebir kopyalanması gerekmez.

### File Organization

File Organization, dokümanların kategorilere göre kontrollü hedef dizinlerine yerleştirilmesidir. LAB'da Copy-only yaklaşımı uygulanır.

```mermaid
flowchart LR
    A[Read-only input archive] --> B[Approved target mapping]
    B --> C[Copy original bytes]
    C --> D[Organized output archive]
    A --> E[Source integrity check]
    D --> F[Copy integrity check]
```

| Operation | LAB approach |
| --- | --- |
| Create directory | Yalnız onaylı output/ altında |
| Copy | Kaynak byte içeriğini koru |
| Standardize filename | Kopyayı oluştururken yeni hedef adı kullan |
| Move | Kaynaklar için yasak |
| Delete | Kaynak ve duplicate dosyalar için yasak |
| Edit source | Yasak |
| Overwrite | İlk üretimde yasak |

Sınıflandırma ve isimlendirme için PDF veya DOCX yeniden oluşturulmaz, format dönüştürülmez ve kaynak dosya yeniden kaydedilmez. Organize kopya kaynakla aynı byte içeriğine sahip olmalıdır.

### File Naming Conventions & Naming Collision

İsimlendirme sözleşmesi:

```text
<category>_<document_date>_<document_id>.<extension>
```

| Component | Convention |
| --- | --- |
| category | Lowercase kategori etiketi |
| document_date | YYYY-MM-DD; doğrulanabilir iş tarihi |
| Missing date | undated |
| document_id | doc-001 biçiminde deterministik envanter kimliği |
| extension | Kaynak formatı korunur; lowercase uzantı |
| Separator | Underscore |
| Target | Onaylı kategori dizini veya review/ |

Öğretim amaçlı örnekler:

```text
finance_2026-12-01_doc-001.pdf
procurement_2026-12-03_doc-002.docx
legal_2026-12-04_doc-003.docx
operations_undated_doc-004.md
```

Bu örnekler öğretim amaçlıdır, fixture için referans cevap değildir. Deterministik kimlikler normalize göreli yolların locale bağımsız ordinal sıralamasına göre atanır; kesin yol kuralları LAB README Bölüm 8.1'de tanımlıdır.

Çakışmada rastgele suffix ekleme veya overwrite yerine dur ve bildir. Windows'ta büyük/küçük harf farkının ayrı hedef garantisi vermediğini dikkate al. Hedefler output/organized/ sınırında kalmalıdır.

### Exact Duplicate Detection

| Approach | Interpretation |
| --- | --- |
| File Name Comparison | Aynı ad farklı içerik, farklı ad aynı içerik taşıyabilir |
| Content Similarity | Anlamsal veya metinsel benzerlik; exact eşitlik değil |
| SHA-256 Comparison | Byte düzeyinde eşitlik için güçlü kanıt |

LAB yalnız Exact Duplicate Detection uygular. Semantic Duplicate Detection, benzerlik eşiği veya embedding tabanlı karşılaştırma kapsam dışıdır. Aynı iş dokümanının farklı biçimde kaydedilmiş iki sürümü aynı hash değerine sahip olmak zorunda değildir.

1. Her kaynak dosyanın gerçek SHA-256 değerini hesapla.
2. Aynı hash değerine sahip dosyaları grupla.
3. Her grupta tanımlı göreli yol sıralamasındaki ilk dosyayı canonical document seç.
4. Diğer kaynakları duplicate olarak envanterde ayrı göster.
5. Yalnız temsilci kopyayı organize arşive dahil et.

```mermaid
flowchart TD
    A[Source files] --> B[Calculate SHA-256]
    B --> C{Hash available?}
    C -->|No| X[Report unverified and stop affected operation]
    C -->|Yes| D[Group by hash]
    D --> E[Select first sorted path as canonical]
    E --> F[Copy canonical once]
    E --> G[Record duplicate relations in inventory]
    F --> H[Preserve all source files]
    G --> H
```

Hash eşitliği byte eşitliğine güçlü kanıt sağlar; teorik hash collision olasılığını sıfırlamaz. Hash gerçekten hesaplanmadıysa değer uydurulmaz ve duplicate olmadığı iddia edilmez. Gerektiğinde bağımsız byte karşılaştırması ek kontrol olarak kullanılabilir.

duplicate_of, temsilci envanter kimliğini gösterir. Duplicate kaydın kendi kimliği ve yolu korunur; ikinci organize kopya oluşturulmaz. Kesin durum değerleri ve hedef yol semantiği LAB README'de tanımlıdır.

### Dry Run & Human Approval Gates

Dry Run, değişiklikler uygulanmadan önce önerilen işlemlerin görünür hale getirilmesidir. Plan Mode bu LAB'da dry-run için kullanılır; teknik yazma engeli veya OS Sandbox değildir.

Dry Run manifest'i plan yanıtında gösterilir. İnsan onayından önce output altında manifest dahil iş çıktısı yazılmaz. Uygulamanın kendi dahili plan kayıtları iş çıktısı sayılmaz.

İnsan bütün kaynak kapsamını, temsilci seçimlerini, hedef yollarını, çakışmaları ve rapor dosyalarını inceleyip açık onay verir. Plan ile uygulama arasında kaynak veya hedef koşulu değişirse yeniden plan ve onay istenir.

```mermaid
flowchart TD
    A[Inspect single file and batch] --> B[Dry Run mapping]
    B --> C{Safe scope and valid targets?}
    C -->|No| D[Clarify or stop]
    C -->|Yes| E{Human approves?}
    E -->|No| D
    E -->|Yes| F[Manual copy and reporting]
    F --> G[Self-Validation]
    G --> H[Independent human validation]
```

Manual aşamasında yalnız onaylı yollar ve işlemler kullanılır. Auto, Accept edits, Bypass permissions ve geniş kalıcı izin kullanılmaz.

Manifest alanlarının kesin sözleşmesi [LAB 05 — Dry Run](lab-05/README.md#11-dry-run-manifest--human-approval) bölümündedir.

### Source File Protection & Independent Integrity Validation

| Control | Purpose |
| --- | --- |
| Clean execution copy | Eğitim repository'sini koruma |
| Independent backup | Kaynakları insan kontrolünde saklama |
| Read-only task scope | Kaynak içerik ve yollarını değiştirmeme |
| Before / after path inventory | Ekleme, silme veya taşıma tespiti |
| Before / after SHA-256 | İki kontrol noktasındaki byte içeriğini karşılaştırma |
| Source / organized copy hash | Kopyanın kaynakla eşitliğini kontrol etme |

```text
Source integrity: SHA256(source_before) == SHA256(source_after)
Copy integrity:   SHA256(canonical_source) == SHA256(organized_copy)
```

Her kaynak dosyanın göreli yolu ve hash değeri ayrı kaydedilir. Yalnız dosya sayısı, boyutu veya tek bir hash yeterli değildir.

Katılımcı File Explorer ve ilgili görüntüleyicilerle temel kontrolleri yapar. Eğitmen [Output Validation](../../README.md#output-validation) yaklaşımına uygun olarak bağımsız PowerShell veya eşdeğer onaylı araçla önce/sonra SHA-256 kontrolü gösterebilir. Agent'ın kendi hash raporu Self-Validation kanıtıdır, bağımsız doğrulama değildir.

Bağımsız hash karşılaştırması yapılmazsa byte düzeyi Source File Integrity Not Verified kalır. Hash eşitliği iki kontrol noktasındaki içeriğin aynı olduğunu destekler; arada geçici değişiklik, erişim veya veri aktarımı olmadığını ispatlamaz.

### Output Directory Management

Kaynaklar ve iş çıktıları ayrı tutulur. İlk çalıştırmada output/ boş olmalıdır. Repository'deki output/.gitkeep katılımcı çalışma klasörüne taşınmaz.

| Control | Rule |
| --- | --- |
| Directory creation | Plan onayından sonra |
| Target mapping | Göreli, izinli ve çakışmasız |
| Existing output | Dur ve bildir; sessiz overwrite yok |
| Temporary artifacts | İzinsiz geçici dosya veya harici konum kullanma |
| Partial execution | Gerçekleşen ve gerçekleşmeyen çıktıları ayır |
| Reset | İnsan yeni temiz çalışma kopyası hazırlar |

Klasörün varlığı bütün dosyaların işlendiğini kanıtlamaz. İş çıktısı içeriği ve kopya eşleşmesi ayrıca doğrulanır.

### Excel Document Index & Safe Data Handling

document_index.xlsx gerçek XLSX Workbook olmalı ve Excel veya uyumlu okuyucuda açılabilmelidir. CSV metnini XLSX uzantısıyla kaydetmek geçerli Workbook üretimi değildir.

Document_Index ve CSV arasında satır, alan ve değer tutarlılığı kontrol edilir. Kimlikler, hash değerleri, tarih metinleri ve doküman numaraları istemeden sayı veya tarih formatına dönüşmemelidir. Kaynak metin hücreleri formül veya çalıştırılabilir içerik olarak kullanılmaz. CSV incelemesinde de otomatik tür ve formül yorumlamasına dikkat edilir.

Kaynak dosya sayısı, benzersiz doküman sayısı, duplicate ve başarılı kopya sayısı ayrı metriklerdir. Kesin üç sheet şeması ve veri tipleri [LAB 05 — Excel Workbook Contract](lab-05/README.md#14-excel-workbook-contract) içinde tanımlıdır.

Workbook üretim araçları eğitim öncesinde doğrulanır. Onaysız paket kurulumu, harici API veya dönüştürme hizmeti kullanılmaz. XLSX oluşturulamazsa diğer geçerli çıktılar kısmi sonuç olarak saklanır; Excel gereksinimi tamamlanmış sayılmaz.

## 5. Hands-on Practice — Intelligent Document Organizer

Kurgusal şirketin departman dokümanları düzensiz alt klasörlere dağılmıştır. Dosya isimleri iş içeriğini her zaman açıklamaz; bazı belgeler tekrarlanır, bazıları yetersiz metadata veya sınıflandırma kanıtına sahiptir.

Operasyon yönetimi bütün kaynakların envanterini çıkarmak, benzersiz belgeleri kategori bazlı dizinlerde organize etmek ve veri kalitesi bulgularını raporlamak ister. İş yalnız analiz, kopyalama ve raporlamadır. Gerçek kurumsal arşiv, müşteri verisi, e-posta veya Production Systems kullanılmaz.

LAB: read-only tek dosya pilotu, Batch Analysis, Dry Run, açık insan onayı, Manual Copy-only organizasyon, CSV/XLSX/Markdown ve bağımsız doğrulama. Module 05'in dokuz bileşenli Structured Prompt Framework'ü uygulanır.

```mermaid
flowchart TD
    A[Input archive] --> B[File Discovery]
    B --> C[File metadata and hashes]
    C --> D[Exact Duplicate Detection]
    D --> E[Text Extraction for unique documents]
    E --> F[Business Metadata and Classification]
    F --> G[Document Summarization]
    G --> H[File Naming and Target Mapping]
    H --> I[Dry Run manifest]
    I --> J{Human approval}
    J -->|No| K[Revise or stop]
    J -->|Yes| L[Manual copy and output generation]
    L --> M[Organized directory]
    L --> N[CSV inventory]
    L --> O[Excel index]
    L --> P[Classification report]
    M --> Q[Independent validation]
    N --> Q
    O --> Q
    P --> Q
```

Bu workflow iş sözleşmesidir; gerçek Tool Call sırası ve dahili araçlar ortama göre değişebilir. Her aşamadaki başarısızlık görünür biçimde kaydedilir; güvenlik ihlalinde durulur.

- [LAB 05 — uygulama, iş kuralları ve kabul kriterleri](lab-05/README.md)
- [Standard Prompts — dört aşama](lab-05/prompts.md)
- [Business Rules — authorized read-only](lab-05/requirements/business_rules.md)
- [Output Contract — authorized read-only](lab-05/requirements/output_contract.md)
- [Source Dataset](lab-05/input/)
- [Reference Inventory — human only](lab-05/expected/document_inventory.csv)
- [Reference Excel Workbook — human only](lab-05/expected/document_index.xlsx)
- [Reference Classification Report — human only](lab-05/expected/classification_report.md)
- [Reference Organized Copies — human only](lab-05/expected/organized/)
- Instructor Application Guide — public repository kapsamı dışında; gerektiğinde eğitmen tarafından ayrı sağlanır.

input/, yalnız iki yetkili read-only requirements dosyası (business_rules.md ve output_contract.md) ve boş output/ temiz Execution Workspace'e alınır. Requirements dosyaları arşiv kaynağı değildir; input/ altında tutulmaz, envanter veya organize kopyalara dahil edilmez. Ground Truth, README, prompts ve insan kanıtları ayrı tutulur. Public repository ve klasör ayrımı teknik erişim engeli değildir. Classification Accuracy, AC Pass Rate, kaynak ve kopya hash kontrollerinin kesin ölçütleri LAB README Bölüm 17–20'de yer alır.

## 6. Scope & Next Module

OCR, şifreli doküman çözme, karmaşık tablo çıkarımı, semantic duplicate detection, gerçek kurumsal veriler ve harici entegrasyonlar kapsam dışıdır. Local Session model inference'ın cihazda gerçekleştiği anlamına gelmez. Yalnız sentetik kaynak kullanılır. Ek Web, MCP, harici API, Computer Use, Git, paket kurulumu, ayar değişikliği ve yetki yükseltme temel LAB kapsamında kullanılmaz. Normal model hizmeti iletişimi ek entegrasyon yasağının dışındadır.

Klasör seçimi, Prompt ve Permission Mode teknik erişim garantisi değildir. İzin kartı görülmemesi işlemin teknik olarak engellendiğini kanıtlamaz.

İleri uygulamalarda kalıcı proje talimatları kullanılabilir; bunlar teknik güvenlik mekanizması değildir. Kullanılacak ilgili materyaller uygulama gereksinimlerine göre seçilir.

## 7. Key Takeaways

Dosya organizasyonu, dosya silme veya taşıma zorunluluğu doğurmaz. Copy-only yaklaşımı eğitim amaçlı arşiv düzenlemesini kaynaklardan ayrı tutar.

Teknik dosya özellikleri, doküman içeriği ve değerlendirme alanları birbirinden ayrılır. Hash gerçek byte içeriğinden hesaplanır; sınıflandırma kaynak kanıtına dayanır.

Dry Run ve insan onayı toplu işlemlerden önce, bağımsız doğrulama sonrasında uygulanır. Agent'ın başarı beyanı yeterli değildir.

## 8. Material & Training Readiness

**Material Development: Completed — Step 09 (static review only)**  
**Training Readiness: Not Validated — Live LAB Not Run**

Repository'de kaynak fixture, LAB README, dört standart Prompt, referans organize kopyalar, CSV, XLSX, Markdown ve output/.gitkeep mevcuttur. Instructor Application Guide public repository kapsamı dışındadır; ayrı materyalin mevcut durumu burada doğrulanmamıştır.

PowerPoint ayrı dağıtılır: `Claude_Code_Module_06_File_Management_Document_Processing_Revised.pptx`. Step 07C kapsamında repository referansları güncellenmiş, render ve otomatik taşma kontrolü tamamlanmıştır; native PowerPoint testi Not Run durumundadır. Sunum repository içine eklenmez.

Step 09 statik entegrasyon incelemesinde kaynak/kopya Git blob eşleşmeleri, CSV envanteri, Prompt ve AC kapsamı, doküman bağlantıları ve değişiklik sınırları kontrol edilmiştir. PDF/DOCX/XLSX runtime uyumluluğu, canlı Dry Run, Manual execution, Permission Enforcement, bağımsız kaynak/kopya SHA-256 ve AC-01–AC-16, native Excel ve Feedback Loop doğrulaması Not Run / Not Verified durumundadır. GitBook render doğrulanmamıştır. Ayrıntılar [LAB Readiness](lab-05/README.md#24-related-resources--readiness).

## 9. Related Resources

- [Repository Home](../../README.md)
- [Training Architecture](../../README.md#training-architecture)
- [Desktop Preparation](../../README.md#getting-started)
- [Demo Execution Guidelines](../../README.md#demo-execution-guidelines)
- [Security & Data Protection](../../README.md#security--data-protection)
- [Module 03 — Permission Modes, Security & Data Protection](../module-03/README.md)
- [Module 04 — Model Selection & Usage Management](../module-04/README.md)
- [Module 05 — Prompt Engineering for Agentic Workflows](../module-05/README.md)
