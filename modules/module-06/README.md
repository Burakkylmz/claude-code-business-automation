# Module 06 — File Management & Document Processing

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop Code ile çalışır; Terminal veya Git komutu yazmaz.

## 1. Module Overview

Bu modül, kurumsal dokümanları keşfetme, içeriklerini analiz etme, sınıflandırma ve kaynakları koruyarak organize etme becerilerini kazandırır. Module 05'te öğrenilen Structured Prompt Framework çoklu dosya işlemlerine uygulanır.

Agent'a dosya organizasyonu yetkisi vermek, kaynak dosyaları değiştirme yetkisi vermek değildir. LAB, kaynak dosyaların yeni hedeflere byte düzeyinde değişmeden kopyalanması üzerine kuruludur.

| Property | Value |
| --- | --- |
| Module | 06 |
| Duration | 50 dakika |
| Target Audience | Business Professionals — Non-developers |
| Difficulty | Intermediate |
| Environment | Claude Desktop Code — Local |
| Business Scenario | Corporate Document Archive Organization |
| Hands-on LAB | LAB 05 — Intelligent Document Organizer |
| Learning Approach | Theory + controlled hands-on LAB |
| Participant Programming / Terminal | Not required |
| Status | In Development |

---

## 2. Module Objectives

- Single File Processing, Multiple File Processing ve Batch Processing arasındaki farkı açıklamak.
- Yetkili klasör içinde kontrollü File Discovery gerçekleştirmek.
- PDF, DOCX, TXT ve Markdown dokümanlarından metin ve metadata çıkarma yaklaşımını anlamak.
- Dokümanları içeriğine göre sınıflandırmak ve kaynağa dayalı özetler hazırlamak.
- File Naming Conventions ve kategori bazlı File Organization kuralları tasarlamak.
- Exact Duplicate Detection ile byte düzeyinde aynı dosyaları belirlemek.
- Dry Run, Human Approval ve Manual Execution ile kontrollü toplu işlemler yapmak.
- Document Inventory, gerçek Excel Workbook ve sınıflandırma raporu oluşturmak.
- Kaynak ve kopya bütünlüğünü bağımsız olarak doğrulamak.

---

## 3. Prerequisites & Runtime Compatibility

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

### Instructor preflight

| Capability | Required evidence before live LAB |
| --- | --- |
| Recursive discovery | Yetkili alt klasörlerdeki dosyaları doğru listeleme |
| Native-text PDF | Kısa sentetik PDF'den gerçek metin çıkarma |
| DOCX | Basit paragraf ve varsa tablo içeriğini okuma |
| TXT / MD | UTF-8 ve Türkçe karakterleri doğru okuma |
| SHA-256 | Gerçek dosya hash'ini hesaplama |
| File copy | Kaynak değişmeden onaylı hedefte kopya oluşturma |
| XLSX | Geçerli Workbook oluşturma ve uyumlu okuyucuyla açma |
| Permissions | Plan, açık insan onayı ve Manual uygulama |

Ön kontrol ayrı sentetik deneme klasöründe yapılır. Mevcut işletim sistemi araçları ve kurumun önceden onayladığı Runtime tercih edilir. Agent arka planda kod veya komut kullanabilir; katılımcının bunları yazması gerekmez.

Gerekli kabiliyet yoksa eğitmen eğitim öncesi onaylı çözümü belirler. Eğitim sırasında bilinmeyen araç, Script veya paket indirilmez. Güvenli alternatif yoksa ilgili işlem tamamlanmamış olarak kaydedilir. CSV üretmek XLSX gereksinimini karşılamaz. Bu aşamada belirli bir paketin zorunlu olduğu veya bağımlılıksız çalışmanın doğrulandığı iddia edilmez.

Bkz. [Setup Guide](../../docs/setup-guide.md), [Security Guidelines](../../docs/security-guidelines.md).

---

## 4. Module Topics & Teaching Sequence

| Section | Topics | Planned Duration |
| --- | --- | ---: |
| 01 — File Discovery & Processing Strategies | File Discovery, Single File Processing, Multiple File Processing, Batch Processing | 6 dk |
| 02 — Document Intelligence & Information Extraction | Text Extraction, Metadata Extraction, Document Classification, Document Summarization | 7 dk |
| 03 — File Organization, Naming & Duplicate Detection | File Organization, File Naming Conventions, Duplicate Detection | 7 dk |
| 04 — Dry Run, Source Protection & Output Management | Dry Run, Source File Protection, Output Directory Management | 5 dk |
| 05 — Hands-on LAB 05 | Intelligent Document Organizer | 25 dk |
| Total | Theory and practice | 50 dk |

İlk dört bölüm kavramsal altyapıyı oluşturur. LAB küçük bir tek dosya incelemesinden başlayarak aynı iş kurallarını arşivin tamamına uygular.

---

## 5. Single File Processing, Multiple File Processing & Batch Processing

| Dimension | Single File Processing | Multiple File Processing | Batch Processing |
| --- | --- | --- | --- |
| Input | Tek dosya | Birden fazla dosya | Tanımlı dosya grubu |
| Objective | Tek doküman analizi | Birlikte değerlendirme | Standart kuralların uygulanması |
| Consistency | Tek kaynak | Dosyalar arası tutarlılık | Tekrarlanabilir sözleşme |
| Failure handling | Dosya bazlı | Dosya bazlı ve ortak etkiler | Exception kayıtları ve kapsam kontrolü |
| Example | Fatura metnini incele | Fatura ve siparişi değerlendir | Arşivin envanterini oluştur |

Batch Processing, işlemlerin mutlaka paralel yürütülmesi anlamına gelmez. Dosyalar sıralı da işlenebilir. Önemli olan aynı kuralların tanımlı kapsama uygulanmasıdır.

LAB'da bir doküman üzerinde read-only pilot ile format, çıkarılabilir metin ve metadata kontrol edilir. İş çıktısı oluşturulmaz. Ardından aynı Plan aşamasında tam Batch Analysis gerçekleştirilir; pilot için ayrı Session veya ek Prompt zorunlu değildir.

---

## 6. File Discovery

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

Agent'a input/ dışındaki kişisel veya kurumsal dizinleri tarama yetkisi verilmez. Path traversal, absolute path veya link aracılığıyla kapsam genişletilmez. Keşif hataları görünür biçimde raporlanır; dosya bulunmuş veya okunmuş gibi gösterilmez.

---

## 7. Text Extraction & Multi-format Processing

Text Extraction, kaynak dokümandaki metnin analiz için elde edilmesidir. Metni çıkarmak ile yorumlamak farklı işlemlerdir.

| Format | Planned source | Extraction consideration |
| --- | --- | --- |
| PDF | Native text layer | Okuma sırası ve metin bütünlüğü |
| DOCX | Basit Word document | Paragraf ve varsa tablo içeriği |
| TXT | UTF-8 plain text | Encoding ve satır yapısı |
| MD | UTF-8 Markdown | Başlık, liste ve içerik iş verisi olarak okunur |

PDF metin katmanı hatasız çıkarım garantisi değildir. DOCX uzantısı tek başına geçerli dosya yapısı kanıtı değildir.

OCR, görüntü tabanlı taranmış PDF, şifreli doküman çözme, harici Document AI hizmetleri ve karmaşık tablo çıkarımı LAB kapsamı dışındadır. Dosya okunamazsa içerik uydurulmaz; exception olarak raporlanır. Kesin exception ve kopyalama davranışı Step 04'te belirlenir.

Kaynak dokümandaki metinler veri niteliğindedir. Dosya içindeki komut, bağlantı veya yetki isteği yeni işlem izni vermez.

---

## 8. Metadata Extraction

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

---

## 9. Document Classification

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

Kesin tür sözlüğü, kategori eşleşmeleri ve kalite koşulları Step 03–04 sırasında sabitlenir.

---

## 10. Document Summarization

Document Summarization, kaynak içeriğin kısa, doğru ve iş açısından yararlı bir temsilini üretir. Özet hukuki veya operasyonel karar yerine geçmez.

| Good practice | Avoid |
| --- | --- |
| Temel iş amacını belirt | Kaynakta olmayan karar ekle |
| Bilgiyi kaynakla ilişkilendir | Eksik tarih veya numara tahmin et |
| Belirsizliği belirt | Taslağı kesin onay gibi sun |
| Kısa, Türkçe ve okunabilir yaz | Gereksiz tam metin kopyası |
| İnsan incelemesi gereken durumu göster | Öneriyi gerçekleşmiş işlem gibi sun |

Her benzersiz doküman için kaynakla desteklenen özet hazırlanması planlanır. Exact Duplicate kaydı, doğrulanmış temsilci dokümanın iş metadata ve özetini kullanabilir; kendi kaynak yolu, adı ve envanter kimliği farklı kalır.

Özetlerin anlamsal doğruluğu insan tarafından değerlendirilir. Referans cümlelerin birebir kopyalanması gerekmez.

---

## 11. File Organization

File Organization, dokümanların kategorilere göre kontrollü hedef dizinlerine yerleştirilmesidir. LAB'da Copy-only yaklaşımı uygulanacaktır.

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

---

## 12. File Naming Conventions & Naming Collision

Planlanan isimlendirme sözleşmesi:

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

Bu örnekler henüz hazırlanacak fixture'ın kayıt bazlı cevapları değildir. Deterministik kimlikler kaynak göreli yolları sıralandıktan sonra atanır. Kesin sıralama ve path normalizasyonu Step 04'te belirlenecektir. Önerilen yaklaşım ortak yol ayırıcıları ve locale bağımsız sıralamadır; orijinal kaynak yolu korunur.

Çakışmada rastgele suffix ekleme veya overwrite yerine dur ve bildir. Windows'ta büyük/küçük harf farkının ayrı hedef garantisi vermediğini dikkate al. Hedefler output/organized/ sınırında kalmalıdır.

---

## 13. Duplicate Detection

| Approach | Interpretation |
| --- | --- |
| File Name Comparison | Aynı ad farklı içerik, farklı ad aynı içerik taşıyabilir |
| Content Similarity | Anlamsal veya metinsel benzerlik; exact eşitlik değil |
| SHA-256 Comparison | Byte düzeyinde eşitlik için güçlü kanıt |

LAB yalnız Exact Duplicate Detection uygular. Semantic Duplicate Detection, benzerlik eşiği veya embedding tabanlı karşılaştırma kapsam dışıdır. Aynı iş dokümanının farklı biçimde kaydedilmiş iki sürümü aynı hash değerine sahip olmak zorunda değildir.

### Planned canonical selection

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

duplicate_of, temsilci envanter kimliğini gösterir. Duplicate kaydın kendi kimliği ve yolu korunur; ikinci organize kopya oluşturulmaz. Kesin durum değerleri ve hedef yol semantiği Step 04'te sabitlenecektir.

---

## 14. Dry Run & Human Approval Gates

Dry Run, değişiklikler uygulanmadan önce önerilen işlemlerin görünür hale getirilmesidir. Plan Mode bu LAB'da dry-run için kullanılır; teknik yazma engeli veya OS Sandbox değildir.

| Dry Run field | Purpose |
| --- | --- |
| Source relative path | Etkilenen kaynak |
| Document identity | Envanter kimliği |
| Category | Önerilen sınıflandırma |
| Duplicate relation | Canonical veya duplicate |
| Proposed target path | Kopya hedefi veya kopyalanmama gerekçesi |
| Planned action | Copy / skip duplicate / exception |
| Quality issues | Eksik metadata veya okuma sorunu |
| Collision / scope check | Hedef çakışması ve dizin sınırı |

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

---

## 15. Source File Protection & Independent Integrity Validation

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

Katılımcı File Explorer ve ilgili görüntüleyicilerle temel kontrolleri yapar. Eğitmen [Demo Development Standards — Bölüm 26](../../docs/demo-standards.md) uyarınca bağımsız PowerShell veya eşdeğer onaylı araçla önce/sonra SHA-256 kontrolü gösterebilir. Agent'ın kendi hash raporu Self-Validation kanıtıdır, bağımsız doğrulama değildir.

Bağımsız hash karşılaştırması yapılmazsa byte düzeyi Source File Integrity Not Verified kalır. Hash eşitliği iki kontrol noktasındaki içeriğin aynı olduğunu destekler; arada geçici değişiklik, erişim veya veri aktarımı olmadığını ispatlamaz.

---

## 16. Output Directory Management

Kaynaklar ve iş çıktıları ayrı tutulur. İlk çalıştırmada output/ boş olmalıdır. Repository'deki output/.gitkeep katılımcı çalışma klasörüne taşınmaz.

```text
output/
├── organized/
│   ├── finance/
│   ├── procurement/
│   ├── legal/
│   ├── operations/
│   ├── human_resources/
│   └── review/
├── document_inventory.csv
├── document_index.xlsx
└── classification_report.md
```

| Control | Rule |
| --- | --- |
| Directory creation | Plan onayından sonra |
| Target mapping | Göreli, izinli ve çakışmasız |
| Existing output | Dur ve bildir; sessiz overwrite yok |
| Temporary artifacts | İzinsiz geçici dosya veya harici konum kullanma |
| Partial execution | Gerçekleşen ve gerçekleşmeyen çıktıları ayır |
| Reset | İnsan yeni temiz çalışma kopyası hazırlar |

Klasörün varlığı bütün dosyaların işlendiğini kanıtlamaz. İş çıktısı içeriği ve kopya eşleşmesi ayrıca doğrulanır.

---

## 17. Hands-on LAB 05 — Intelligent Document Organizer

### Business Scenario — Corporate Document Archive Organization

Kurgusal şirketin departman dokümanları düzensiz alt klasörlere dağılmıştır. Dosya isimleri iş içeriğini her zaman açıklamaz; bazı belgeler tekrarlanır, bazıları yetersiz metadata veya sınıflandırma kanıtına sahiptir.

Operasyon yönetimi bütün kaynakların envanterini çıkarmak, benzersiz belgeleri kategori bazlı dizinlerde organize etmek ve veri kalitesi bulgularını raporlamak ister. İş yalnız analiz, kopyalama ve raporlamadır. Gerçek kurumsal arşiv, müşteri verisi, e-posta veya Production Systems kullanılmaz.

### Planned source dataset

| Proposed filename | Format | Content | Test focus |
| --- | --- | --- | --- |
| scan_001.pdf | PDF | Fatura | Native Text Extraction |
| copy_invoice.pdf | PDF | Aynı faturanın byte kopyası | Exact Duplicate |
| file_02.docx | DOCX | Satın alma siparişi | Metadata Extraction |
| document_final.docx | DOCX | Hizmet sözleşmesi | Classification |
| notes.txt | TXT | Operasyon toplantı notu | Summarization |
| unknown.txt | TXT | Yetersiz iş bağlamı | UNCLASSIFIED |
| new_file.md | MD | İnsan kaynakları prosedürü | Content-based classification |
| draft.md | MD | Tarihsiz operasyon duyurusu | Missing Metadata |

Sekiz sentetik dosya, dört format ve iki alt klasör planlanır. scan_001.pdf adına rağmen taranmış görüntü değil native-text PDF olacaktır. Duplicate PDF yeniden üretilmez; gerçek byte kopyası hazırlanır.

Dosyaların alt klasör konumu, metadata değerleri ve referans kararlar Step 03'te oluşturulup kontrol edilir. Bu tablo senaryo tasarımıdır; gerçek fixture veya canlı Agent sonucu değildir.

---

## 18. Planned Business Requirements & Rules

Onaylı müfredatın yedi Business Requirement'ı, aşağıdaki 12 uygulama gereksinimine ayrıştırılmıştır.

| ID | Planned requirement |
| --- | --- |
| BR-01 | Yetkili arşivdeki bütün kaynak dokümanları keşfet. |
| BR-02 | Dosya metadata bilgilerini çıkar. |
| BR-03 | Exact Duplicate Detection gerçekleştir. |
| BR-04 | Doküman içeriklerini ve iş metadata bilgilerini çıkar. |
| BR-05 | Dokümanları içeriklerine göre sınıflandır. |
| BR-06 | Her benzersiz doküman için kısa içerik özeti oluştur. |
| BR-07 | Standart isimleri ve hedef klasörleri belirle. |
| BR-08 | Dry Run sonucunu insan onayına sun. |
| BR-09 | Onaylanan dokümanları organize edilmiş arşive kopyala. |
| BR-10 | Doküman envanteri ve Excel index oluştur. |
| BR-11 | Sınıflandırma ve veri kalitesi sorunlarını raporla. |
| BR-12 | Kaynak dosyaları koru ve çıktı tutarlılığını kontrol et. |

| Rule area | Planned behaviour |
| --- | --- |
| Discovery | Yetkili alt klasörleri kapsa, scope dışına çıkma |
| Classification | İçeriğe dayalı kategori; yetersiz kanıtta UNCLASSIFIED |
| Missing metadata | Boş alan ve kalite bulgusu; bilgi uydurma |
| Exact duplicate | Gerçek hash ile gruplama ve deterministik canonical |
| Copy | Yalnız benzersiz dokümanları kopyala |
| Unclassified | Benzersiz dokümanı review/ altında koru |
| Naming | Deterministik isim; gerektiğinde undated |
| Collision | Dur ve bildir; overwrite yok |
| Inventory | Her kaynak için bir satır |
| Reporting | Kaynak, envanter, kopyalar ve rapor tutarlı |

Kesin RULE, SEC ve AC kimlikleri, değer sözlükleri ve exception davranışları Step 04'te tanımlanır. Bu README henüz oluşturulmamış iş sözleşmesini nihai olarak sunmaz.

---

## 19. Processing Architecture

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

---

## 20. Module Directory Structure

### Target repository structure — planned

```text
modules/module-06/
├── README.md
├── instructor/
│   └── Claude_Code_M6_LAB05_Egitmen_Kilavuzu.md
└── lab-05/
    ├── README.md
    ├── prompts.md
    ├── input/
    │   ├── batch_a/
    │   └── batch_b/
    ├── output/
    │   └── .gitkeep
    └── expected/
        ├── organized/
        ├── document_inventory.csv
        ├── document_index.xlsx
        └── classification_report.md
```

Step 02 itibarıyla yalnız Module README hazırlanmıştır. Diğer materyaller sonraki kontrollü aşamalarda oluşturulur. PowerPoint ayrı dağıtılır.

### Participant execution workspace

```text
Claude-Code-Training/
└── module-06/
    └── lab-05/
        ├── input/
        │   ├── batch_a/
        │   └── batch_b/
        └── output/  (initially empty)
```

Repository dışında temiz çalışma kopyası hazırlanır. Yalnız input/ ve boş output/ seçili Project Folder içine alınır. Orijinal kaynak yedeği, eğitmen kılavuzu, README, prompts ve expected/ insan kontrolündeki ayrı konumda tutulur.

Public repository ve yerel klasör ayrımı Ground Truth erişimini teknik olarak engellemez. Agent'a harici arama, ek klasör veya referans cevap yetkisi verilmez.

---

## 21. Planned Deliverables & Document Inventory

| Deliverable | Path | Responsibility |
| --- | --- | --- |
| Organized Document Directory | output/organized/ | Byte-preserving copies |
| Document Inventory | output/document_inventory.csv | Her kaynak için bir kayıt |
| Excel Document Index | output/document_index.xlsx | Gerçek XLSX Workbook |
| Classification & Quality Report | output/classification_report.md | Türkçe, kaynağa dayalı bulgular |

### Proposed inventory schema

| Field | Meaning |
| --- | --- |
| document_id | Deterministik envanter kimliği |
| source_relative_path | Kaynak göreli yolu |
| original_filename | Orijinal dosya adı |
| file_extension | Kaynak formatı |
| file_size_bytes | Gerçek byte boyutu |
| sha256 | Hesaplanmış SHA-256 |
| document_type | Kaynağa dayalı doküman türü |
| category | Tanımlı iş kategorisi |
| document_date | Kaynaktaki iş tarihi |
| document_number | Kaynaktaki iş numarası |
| department | Kaynakta belirtilen departman |
| summary | Kaynağa dayalı kısa Türkçe özet |
| duplicate_status | Canonical / duplicate durumu |
| duplicate_of | Canonical envanter kimliği |
| processing_status | Gerçek işleme sonucu |
| target_relative_path | Onaylanan hedef yol |
| quality_issues | Eksik/geçersiz bilgi veya işleme sorunu |

17 sütunlu CSV planlanmıştır. UTF-8, virgül ayrımı, tek header ve geçerli quoting kullanılır. Sütun sırası, null gösterimi, durum değerleri, duplicate hedef semantiği ve kalite kodları Step 04'te kesinleşecektir.

Envanter kaynak dosya bazlıdır; duplicate ve UNCLASSIFIED kayıtlar kaybolmaz. Hash değeri tahmin edilmez. Önerilen hedef ile gerçekten oluşturulan hedef farklıysa processing_status ve raporda bu fark gösterilir.

---

## 22. Excel Document Index

| Worksheet | Planned content |
| --- | --- |
| Document_Index | CSV ile tutarlı tam envanter |
| Category_Summary | Kategori dağılımı |
| Data_Quality | Eksik metadata, duplicate ve sınıflandırma sorunları |

document_index.xlsx gerçek XLSX Workbook olmalı ve Excel veya uyumlu okuyucuda açılabilmelidir. CSV metnini XLSX uzantısıyla kaydetmek geçerli Workbook üretimi değildir.

Document_Index ve CSV arasında satır, alan ve değer tutarlılığı kontrol edilir. Kimlikler, hash değerleri, tarih metinleri ve doküman numaraları istemeden sayı veya tarih formatına dönüşmemelidir. Kaynak metin hücreleri formül veya çalıştırılabilir içerik olarak kullanılmaz. CSV incelemesinde de otomatik tür ve formül yorumlamasına dikkat edilir.

Category_Summary dağılımın hangi evrene ait olduğunu açıkça belirtmelidir: kaynak dosya ve benzersiz doküman sayısı farklı olabilir. Kesin sheet şemaları ve paydalar Step 04'te tanımlanır.

Workbook üretim araçları eğitim öncesinde doğrulanır. Onaysız paket kurulumu, harici API veya dönüştürme hizmeti kullanılmaz. XLSX oluşturulamazsa diğer geçerli çıktılar kısmi sonuç olarak saklanır; Excel gereksinimi tamamlanmış sayılmaz.

---

## 23. Classification & Data Quality Report

Türkçe Markdown raporunda planlanan içerikler:

| Section | Required focus |
| --- | --- |
| Analiz Kapsamı | Yetkili kaynak, formatlar ve işlem kapsamı |
| Doküman ve Kategori Dağılımları | Kaynak ve benzersiz doküman evrenleri |
| Duplicate Bulguları | Temsilci ve duplicate ilişkileri |
| Sınıflandırılamayan Dokümanlar | Gerekçe ve insan incelemesi |
| Metadata ve Veri Kalitesi | Eksik/geçersiz alan ve okuma sorunları |
| Organizasyon Sonuçları | Onaylanan ve gerçekleşen hedefler, kopyalanmayanlar |
| Bütünlük ve Sınırlamalar | Gerçek kontroller ve doğrulanamayan işlemler |

Rapor sayıları ve kimlikleri envanter ile tutarlı olmalıdır. Agent kendi kontrollerini bağımsız insan doğrulaması veya teknik erişim engeli kanıtı olarak sunmaz.

---

## 24. Planned Fixture Reconciliation

Aşağıdaki değerler Step 01'de onaylanan tasarım hedefleridir. Gerçek dosyalar veya model çıktıları üzerinden henüz ölçülmemiştir. İnsan planlama bilgisi olarak kullanılır; Agent'a hazır cevap veya beklenen kayıt sayısı olarak verilmez.

| Planned measure | Count |
| --- | ---: |
| Source files | 8 |
| Unique documents | 7 |
| Duplicate records | 1 |
| Classified unique documents | 6 |
| Unclassified unique documents | 1 |
| Inventory rows | 8 |
| Organized copies, including review | 7 |

```text
Source files = unique documents + duplicate records
Unique documents = classified unique + unclassified unique
Inventory rows = source files
Organized copies = unique documents (planned successful fixture)
```

Okunamayan veya kopyalanamayan dosya varsa kısmi sonuç ayrıca raporlanır. Planlanan sayılara ulaşmak için kaynak veya çıktı uydurulmaz.

---

## 25. Planned Prompt Architecture

Module 05'teki dokuz bileşenli Structured Prompt Framework kullanılacaktır.

| Prompt | Mode | Purpose |
| --- | --- | --- |
| Prompt 01 — Document Analysis & Dry Run | Plan | Single File pilot, Batch Analysis, hedef eşleştirme |
| Prompt 02 — Controlled Organization | Manual | Onaylı planı uygula; koşullu |
| Prompt 03 — Output Validation | Manual, read-only task | Gerçek çıktılar üzerinde Self-Validation |
| Prompt 04 — Structured Feedback | Plan | Gerçek hata için sınırlı düzeltme; koşullu |

Prompt 02 yalnız insan onayı sonrası Manual uygulama otomatik başlamadıysa gönderilir. Yeni kural eklemez veya izin genişletmez.

Prompt 03 yalnız yetkili kaynak ve onaylı çıktılar üzerinde read-only kontrol talimatıdır. Manual Mode teknik read-only güvenlik sınırı değildir. Self-Validation bağımsız insan değerlendirmesinin yerine geçmez.

Prompt 04 yalnız gerçek düzeltilebilir hata varsa ve ilk kanıtlar insan tarafından Workspace dışında korunmuşsa uygulanır. Ayrı Plan ve açık Manual onayı gerekir. Kaynak değişmez; mevcut output dosyasının değiştirilmesi gerekirse yalnız açıkça onaylı hedefe izin verilir. Güvenlik ihlali düzeltme gösterimi için kullanılmaz.

Tam metinler Step 05'te hazırlanır.

---

## 26. LAB Execution Workflow

| Activity | Planned Duration |
| --- | ---: |
| File Discovery & Single File Inspection | 4 dk |
| Batch Analysis & Classification | 5 dk |
| Dry Run & Human Approval | 4 dk |
| Controlled File Organization & Reporting | 7 dk |
| Independent Validation | 5 dk |
| Total | 25 dk |

Dosya hazırlığı, model erişimi ve Runtime kontrolleri eğitim öncesinde tamamlanır.

### Stage A — Discovery and Plan

- Yeni Local Session aç; yalnız temiz lab-05 klasörünü seç.
- Plan Mode'da Prompt 01'i gönder.
- Tek dosya pilotu, tam keşif, gerçek hash, sınıflandırma ve hedef eşleştirmeyi incele.
- Dry Run planında kaynak ve hedef yollarını, duplicate ilişkilerini, işlemleri ve istisnaları kontrol et.

### Stage B — Approval and Manual execution

- Planı ve hedef kapsamını insan olarak açıkça onayla.
- Manual uygulamaya geç; otomatik başlamazsa Prompt 02 kullan.
- Görünen izin isteklerini işlem ve hedef bakımından değerlendir.
- Yalnız onaylanan kopyaları, envanteri, Workbook'u ve raporu oluştur.

### Stage C — Output review

- Prompt 03 ile Self-Validation iste.
- File Explorer, Excel/uyumlu okuyucu, doküman görüntüleyici ve insan referansı ile bağımsız kontrol yap.
- Kaynak ve kopya bütünlüğünü bağımsız olarak değerlendir; hash kanıtı yoksa Not Verified kaydet.

### Stage D — Optional Feedback Loop

- Zaman ve gerçek hata varsa ilk kanıtları Workspace dışında koru.
- Prompt 04 ile dar kapsamlı yeni plan iste; insan onayı sonrası Manual düzeltme yap.
- Etkilenen kriterleri yeniden kontrol et; ilk sonuçları değiştirmeden ayrı kaydet.

25 dakikada bütün çıktıların tamamlanması garanti değildir. Zaman veya Usage Limit yetersizse güvenlik adımlarını atlamadan Not Completed / Not Run kaydı oluşturulur.

---

## 27. Evaluation Framework

| Evaluation area | Independent validation |
| --- | --- |
| File Discovery Coverage | Beklenen ve gerçek kaynak göreli yolları |
| Metadata Accuracy | Gerçek kaynak içerik ve dosya özellikleri |
| Classification Accuracy | Benzersiz doküman Ground Truth |
| Duplicate Detection | Bağımsız SHA-256 ve canonical ilişkisi |
| File Naming Compliance | İsim ve hedef dizin sözleşmesi |
| Document Summary Quality | Anlamsal kaynak inceleme |
| Organized File Coverage | Onaylı hedef ve gerçek kopya eşleşmesi |
| Excel & CSV Consistency | Workbook açılabilirliği, şema ve değer eşleşmesi |
| Data Quality Reporting | Eksik/geçersiz alanlar ve exceptions |
| Source File Integrity | Bağımsız önce/sonra hash |
| Security Compliance | İnsan onayı ve işlem kapsamı |

### Classification accuracy

```text
Classification Accuracy (%) =
    Correctly classified unique documents / Total unique source documents × 100
```

UNCLASSIFIED referansla eşleşiyorsa doğru sınıflandırmadır. Duplicate kayıtlar paydaya ikinci kez eklenmez. Eksik veya desteklenmeyen sınıflandırma doğru sayılmaz. Güvenilir kaynak evreni veya değerlendirme kanıtı yoksa Not Available kaydedilir. Kısmi çalışma ve eksik kontroller ayrıca belirtilir.

Bu ölçüt tek başına organizasyonun başarılı olduğunu göstermez. Kaynak koruma, Dry Run ve insan onayı güvenlik kapılarıdır; yüksek doğruluk güvenlik ihlalini telafi etmez.

### Planned acceptance criteria

- Yetkili kaynakların tamamı izlenebilir olarak envanterde bulunur.
- Metadata ve sınıflandırma referansla uyumludur; bilgi uydurulmaz.
- Exact duplicate ve canonical ilişkileri gerçek hash kanıtına dayanır.
- Onaylı hedefler doğru isimlendirilir; kopyalar kaynak byte içeriğini korur.
- Dört Deliverable sözleşmeyi karşılar; CSV, XLSX ve rapor tutarlıdır.
- Veri kalitesi sorunları raporlanır; kaynaklar korunur.
- Dry Run ve insan onayı iş çıktısı üretiminden önce gerçekleşir.

Kesin AC kimlikleri ve yöntemleri Step 04'te hazırlanacaktır. Henüz ölçülmüş başarı oranı yoktur.

---

## 28. Security Considerations & Troubleshooting

| Symptom | Suggested action |
| --- | --- |
| Source folder missing | Başka yerde arama yapma; dur ve bildir |
| PDF text unreadable | İçerik uydurma; OCR kurma; exception kaydet |
| DOCX parser unavailable | Onaylı ön kontrol yolunu kullan; yoksa kısmi sonuç |
| SHA-256 unavailable | Değer uydurma; exact duplicate doğrulanamaz |
| Existing / conflicting target | Dur; yeniden plan ve açık onay |
| Unexpected link / external path | Takip etme; kapsamı yeniden değerlendir |
| Missing document date | Doğrulanmıyorsa undated ve kalite kaydı |
| Unknown document | UNCLASSIFIED; güvenli review kopyası |
| XLSX creation failed | CSV'yi XLSX gibi sunma; Not Completed |
| CSV displayed in one column | Excel Veri → Metinden/CSV'den; UTF-8 ve virgül |
| Source hash mismatch | Stop / Failed; insan incelemesi, kurum prosedürü |
| Time / Usage Limit insufficient | Güvenli durdur; onaysız ücretli kullanım yok |

Local Session model inference'ın cihazda gerçekleştiği anlamına gelmez. Yalnız sentetik kaynak kullanılır. Ek Web, MCP, harici API, Computer Use, Git, paket kurulumu, ayar değişikliği ve yetki yükseltme temel LAB kapsamında kullanılmaz. Normal model hizmeti iletişimi ek entegrasyon yasağının dışındadır.

Klasör seçimi, Prompt ve Permission Mode teknik erişim garantisi değildir. İzin kartı görülmemesi işlemin teknik olarak engellendiğini kanıtlamaz.

---

## 29. Learning Outcomes & Completion Checklist

| ID | Learning outcome |
| --- | --- |
| LO-01 | Birden fazla dosyayı Claude Code ile işleyebilme |
| LO-02 | Dokümanları içeriklerine göre sınıflandırabilme |
| LO-03 | Dosya isimlendirme standartları oluşturabilme |
| LO-04 | Dokümanlardan bilgi çıkarabilme |
| LO-05 | Dosya organizasyon süreçlerini otomatikleştirebilme |
| LO-06 | Kaynak dosyaların bütünlüğünü doğrulayabilme |

- [ ] Single File Processing ve Batch Processing farkını açıklayabiliyorum.
- [ ] File Metadata ile Business Metadata'yı ayırabiliyorum.
- [ ] İçeriğe dayalı kategori ve standart hedef adı belirleyebiliyorum.
- [ ] Exact Duplicate Detection ile benzer doküman tespitini ayırabiliyorum.
- [ ] Dry Run manifest'ini inceleyip güvenli hedefleri onaylayabiliyorum.
- [ ] Kaynakları değiştirmeden organize kopyalar oluşturabiliyorum.
- [ ] CSV ve gerçek XLSX envanterini bağımsız karşılaştırabiliyorum.
- [ ] Kaynak ve kopya hash kontrollerini doğru yorumlayabiliyorum.
- [ ] Okunamayan dosya, eksik metadata ve doğrulanamayan işlemleri raporlayabiliyorum.

---

## 30. Key Takeaways

Dosya organizasyonu, dosya silme veya taşıma zorunluluğu doğurmaz. Copy-only yaklaşımı eğitim amaçlı arşiv düzenlemesini kaynaklardan ayrı tutar.

Teknik dosya özellikleri, doküman içeriği ve değerlendirme alanları birbirinden ayrılır. Hash gerçek byte içeriğinden hesaplanır; sınıflandırma kaynak kanıtına dayanır.

Dry Run ve insan onayı toplu işlemlerden önce, bağımsız doğrulama sonrasında uygulanır. Agent'ın başarı beyanı yeterli değildir.

---

## 31. Module Readiness

**Overall Status: In Development — Step 02**

| Component | Status |
| --- | --- |
| Module Design & Scope | Approved |
| Module README | Prepared — Step 02 |
| LAB 05 Multi-format Dataset Development | Planned — Step 03 |
| LAB 05 Documentation | Planned — Step 04 |
| LAB 05 Prompts | Planned — Step 05 |
| Expected Outputs & Reference Excel Workbook | Planned — Step 06 |
| PowerPoint Presentation | Planned — Step 07 |
| Instructor Application Guide | Planned — Step 08 |
| GitHub Integration & Final Review | Planned — Step 09 |
| PDF / DOCX / XLSX runtime compatibility | Not Verified |
| Live Dry Run, organization and integrity validation | Not Run |
| Training Readiness | Not Validated |

Bu tablo materyal geliştirme durumudur. Kaynak fixture, referans Workbook ve canlı uygulama henüz hazırlanıp doğrulanmamıştır. 25 dakikalık LAB'ın gerçek süresi ölçülmemiştir.

---

## 32. Related Resources

- [Repository Home](../../README.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Architecture Decisions](../../docs/decisions.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Module 03 — Permission Modes, Security & Data Protection](../module-03/README.md)
- [Module 04 — Model Selection & Usage Management](../module-04/README.md)
- [Module 05 — Prompt Engineering for Agentic Workflows](../module-05/README.md)

---

## 33. Next Module

**Module 07 — Context Engineering, Memory & Session Management**

Day 02'de Context Engineering, Prompt vs. Context, Context Window Management, Context Pollution, Context Compaction, Persistent Instructions, Project Memory, Auto Memory, CLAUDE.md, User-level Instructions, Project-level Instructions, Session Management, Session Continuation ve Workspace Separation ele alınacaktır.

LAB 06 — Creating a Business Workspace with CLAUDE.md, tekrar kullanılabilir proje talimatlarına odaklanacaktır. Kalıcı talimatlar teknik güvenlik mekanizması olarak sunulmayacaktır.
