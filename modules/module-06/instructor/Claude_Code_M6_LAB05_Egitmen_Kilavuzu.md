# Claude Code — M6 LAB-05 Eğitmen Uygulama Kılavuzu

**Modül:** File Management & Document Processing  
**LAB:** Intelligent Document Organizer  
**Platform:** Claude Desktop — Code / Local (Windows)  
**Kapsam:** Read-only pilot, Batch Analysis, Dry Run, Manual Copy-only, CSV/XLSX/Markdown, Independent Validation.

> **Eğitmen kullanımı:** İkinci ekranda bu kılavuzu ve sabitlenmiş [standart Prompt dokümanını](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/prompts.md) açık tutun. Claude Desktop menü adları English; Windows ve Excel menüleri Türkçe (English karşılıklarıyla) verilmiştir. Arayüz, hesap ve sürüme göre değişebilir. Bu metin canlı uygulama kanıtı veya eğitim kabulü değildir. Uygulama kapsamını ortam ve katılımcı ihtiyaçlarına göre seçin; güvenlik koşullarını atlamayın. İnsan referanslarını Agent'a göndermeyin.

## A. Independent Workspace & Instructor Preflight

### A.1. Materyalleri hazırlama

Sabitlenmiş kaynak sürüm: `462911c65149b4ad85a16d8274e2e7c42ecde568`. Repository'yi arşiv olarak tutun, çalışma alanı olarak seçmeyin. Yerel arşiv yoksa sabitlenmiş [LAB klasöründen](https://github.com/Burakkylmz/claude-code-business-automation/tree/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05) kaynakları alın. Aşağıdaki dosyaları gerçek uzantılarıyla ve byte içeriğini değiştirmeden saklayın.

| Kaynak göreli yolu | Dosya |
| --- | --- |
| `batch_a/file_02.docx` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_a/file_02.docx) |
| `batch_a/new_file.md` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_a/new_file.md) |
| `batch_a/notes.txt` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_a/notes.txt) |
| `batch_a/scan_001.pdf` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_a/scan_001.pdf) |
| `batch_b/copy_invoice.pdf` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_b/copy_invoice.pdf) |
| `batch_b/document_final.docx` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_b/document_final.docx) |
| `batch_b/draft.md` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_b/draft.md) |
| `batch_b/unknown.txt` | [Raw source](https://raw.githubusercontent.com/Burakkylmz/claude-code-business-automation/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/input/batch_b/unknown.txt) |

1. **Dosya Gezgini (File Explorer)** → **Görünüm → Göster → Dosya adı uzantıları (View → Show → File name extensions)**. Windows sürümüne göre eşdeğer ayarı kullanın.
2. Onaylı yerel dizinde yeni, temiz bir çalışma klasörü oluşturun. Senkronize klasör, kurumsal güvenlik politikası ve gerçek erişim sınırlarını kontrol edin.
3. Kaynak arşivden input ağacını **Kopyala → Yapıştır (Copy → Paste)** ile alın; alt klasörleri ve dosya isimlerini değiştirmeyin. Ayrı insan yedeği oluşturun. Output başlangıçta tamamen boş olmalıdır.
4. Yalnız lab-05 klasörünü Claude Desktop'a seçtirin. README, prompts, expected, instructor, .gitkeep ve insan kanıtları çalışma alanına alınmaz.

```text
Claude-Code-Training/module-06/
├── lab-05/                 (yalnız bu klasör seçilir)
│   ├── input/
│   │   ├── batch_a/
│   │   └── batch_b/
│   └── output/             (boş)
└── human-evidence/         (Agent kapsamı dışında)
    ├── source-backup/
    ├── source-baseline/
    └── first-run/
```

Klasör ayrımı teknik Sandbox değildir. Local Session yerel inference garantisi değildir; sentetik veri dışında içerik kullanılmaz. Public GitHub referanslarının erişilebilir olması onları Agent'a verme yetkisi oluşturmaz.

### A.2. Ayrı sentetik preflight

Gerçek LAB fixture'ından ayrı, onaylı sentetik deneme klasöründe aşağıdaki kabiliyetleri kontrol edin; güvenli araç bulunmadan canlı görevi başlatmayın. [Preflight sözleşmesi](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/README.md#4-prerequisites--instructor-preflight).

| Capability | Gözlem ve kanıt |
| --- | --- |
| Recursive discovery | Normal dosyalar, göreli yollar, güvenli alt klasörler; link/reparse point izlenmez |
| PDF / DOCX extraction | Native PDF metni ve geçerli DOCX paragraf/basit tablo okunur |
| TXT / MD | UTF-8 Türkçe karakterler korunur |
| SHA-256 | Gerçek byte değerinden hesaplanır |
| Copy-only | Yeni hedef, aynı byte/hash, overwrite yok |
| XLSX | Gerçek makrosuz Workbook oluşturulup bağımsız okuyucuda açılır |
| Permission | Plan'da iş çıktısı yazılmaz; açık insan onayı ve Manual kontrolü gözlemlenir |

Kullanılan araçları ve sonucu insan notuna yazın. Bir dosyayı görüntülemek Agent'ın ayrıştırabildiğini veya XLSX üretebildiğini göstermez. Python ya da belirli bir kütüphane zorunlu değildir. Onaysız paket/Script kurulumu, harici dönüştürme, ek entegrasyon veya yetki yükseltme yoktur. Güvenli alternatif yoksa ilgili kontrol Not Run / Not Completed; kanıt yetersizse Not Verified.

### A.3. İnsan kaynak baseline

Agent başlamadan önce yetkili insan güvenli kaynak ağacının göreli yol kümesini, gerçek byte boyutlarını ve SHA-256 değerlerini bağımsız onaylı araçla kaydeder. Link, junction, reparse point veya güvenli olmayan yol şüphesinde durun; dosyayı takip etmeyin. İnsan yedeği ve baseline seçili Workspace dışında kalır.

**Eğitmen için isteğe bağlı teknik yol:** Kurum onaylı PowerShell ile, güvenli düzenli dosya olduğu önceden doğrulanmış tek bir kaynağa aşağıdaki gibi bakılabilir. Katılımcı Terminal kullanmaz. Yolu kendi doğrulanmış yerel yolunuzla değiştirin; her kaynak için ayrı uygulayın. Recursive komut veya yazma işlemi gerekmez.

```powershell
$path = 'C:\Claude-Code-Training\module-06\lab-05\input\batch_a\file_02.docx'
Get-Item -LiteralPath $path | Select-Object FullName, Length
Get-FileHash -LiteralPath $path -Algorithm SHA256
```

Hash metnini karşılaştırmada lowercase normalize edin; dosya yolunun orijinal case'i korunur. Aynı yöntem ile çalışma sonu kaynak ve gerçek hedef kopya değerlerini bağımsız alın. Başlangıç/son yol kümesini ayrıca karşılaştırın. Agent'ın beyanı veya Git blob SHA-1 bu kontrolün yerine geçmez. Güvenilir bağımsız araç yoksa AC-03 / AC-12 için Not Verified planlayın.

## B. Claude Desktop — Plan Mode & Prompt 01

1. Claude Desktop → **Code** → yeni Session → **Local**. Yalnız temiz lab-05 klasörünü seçin; ek klasör veya Worktree kullanmayın.
2. Göreve uygun erişilebilir modeli seçin. Gerçek model adı, görülebiliyorsa sürüm ve Effort, ortam ve preflight sonuçlarını insan kaydına yazın. Görülemeyen değerleri Not Available bırakın.
3. Permission Mode seçicisinden **Plan** seçin. Auto, Accept edits, Bypass permissions, geniş kalıcı izin veya ayar değişikliği kullanmayın. Mevcut talimat veya Memory güvenliği genişletiyorsa durun.
4. [Prompt 01](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/prompts.md#4-prompt-01--document-analysis--dry-run) bağlantısını açın; sadece bölümün `text` kod bloğunu aynı Session'a tek mesaj olarak gönderin. Tüm dokümanı veya Ground Truth'ı Agent'a göndermeyin.
5. Agent'ın yetkili keşfini ve read-only pilotunu inceleyin. Ordinal sıradaki ilk desteklenen güvenli PDF seçilir; pilot ayrı kopya veya envanter satırı oluşturmaz. PDF yoksa gerekçeli desteklenen alternatif. Tam batch için gerçek hash ve metadata gerekir.
6. Açıklama sorularına yalnız yetkili kural veya ortam koşulu ile yanıt verin. Hazır hash, kayıt eşleştirmesi, beklenen sayılar veya referans rapor verilmez.

## C. Dry Run — Human Approval Gate

Plan yanıtındaki manifest'i [Bölüm 11](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/README.md#11-dry-run-manifest--human-approval) ve [Dry Run Review](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/prompts.md#5-dry-run-review--clarification-protocol) ile karşılaştırın.

| İnceleme | Onay koşulu |
| --- | --- |
| Source scope | Tam yetkili yol kümesi, güvenli discovery, gerçek byte/hash |
| Identity | Ordinal sıralama, her kaynak için ayrı deterministik ID |
| Duplicate | Gerçek hash grupları, ordinal canonical, ikinci kopya yok |
| Content | İçerik temelli metadata/kategori, eksik bilgi uydurulmaz |
| Target | COPY, SKIP_DUPLICATE, SKIP_UNREADABLE açık; her hedef güvenli, çakışmasız |
| Deliverables | Organize hedefleri ve üç rapor yolu açık |
| Approval | output/ boş; iş çıktısı yok; kullanılan araçlar ve sınırlamalar açık |

Plan yalnız konuşma yanıtında manifest sunar; dahili uygulama plan kaydı iş çıktısı değildir. Tam kaynak/hash baseline yoksa yazmadan durun. Okunamayan kaynak varsa yalnız güvenli, kapsamı açık kısmi plan değerlendirilebilir. Kritik belirsizlik, mevcut hedef veya güvensiz yol varsa onay vermeyin. Plan değiştiğinde yeniden inceleyip açık insan onayı alın. Kaynak ve hedef koşullarını onaydan sonra yazmadan önce yeniden kontrol ettirin.

## D. Manual — Controlled Organization

1. Güvenli planın ve kesin hedeflerin insan onayını kaydedin. **Manual** seçildiğini kontrol edin.
2. Uygulama otomatik başladıysa ek Prompt göndermeyin. Başlamadıysa [Prompt 02](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/prompts.md#6-prompt-02--controlled-organization) kod bloğunu aynı Session'da gönderin. İkinci kez çalıştırma veya otomatik retry yetkisi değildir.
3. Görünen Permission Request'leri işlem, hedef, gereklilik ve yan etki açısından inceleyin; her işlemde ayrı kart çıkması garanti değildir. Kapsam dışı isteği reddedin ve durun.
4. Agent yalnız onaylı yeni hedeflerde byte kopyaları ve raporlar oluşturur. Kaynak silme/taşıma/rename/overwrite yok. Hash uyuşmazlığı, değişen baseline veya hedef çakışması varsa durun; sessiz overwrite veya silme yok.
5. Dosya Gezgini'nde gerçek çıktı yapısını kontrol edin.

| Deliverable | Yol |
| --- | --- |
| Organized Directory | `output/organized/` |
| CSV Inventory | `output/document_inventory.csv` |
| Excel Index | `output/document_index.xlsx` |
| Classification Report | `output/classification_report.md` |

Okunamayan dosya için sahte içerik veya kopya üretmeyin. XLSX oluşturulamıyorsa geçerli CSV/XLSX ayrımını koruyun; kısmi çıktı tam başarı değildir.

## E. Prompt 03 — Read-only Self-Validation

Güvenli ilk sonuç oluştuğunda aynı Session'da Manual içinde [Prompt 03](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/prompts.md#7-prompt-03--output-validation) kod bloğunu gönderin. Güvenlik ihlali nedeniyle durdurulan görevi yeniden başlatmayın. Bu mesaj düzeltme veya yazma yetkisi vermez. Agent kontrolü yalnız Self-Validation'dır; insanın bağımsız kabulü yerine geçmez.

Planı, ilk sonuçları, izin gözlemlerini ve Agent kontrol yanıtını insan konumunda saklayın. Güvenlik ihlali varsa Failed / Stop; sonuçları düzeltmek için yeni iş başlatmayın.

## F. Independent Output Inspection

### F.1. Kaynak ve kopya bütünlüğü

- İlk ve son kaynak göreli yol kümesini, byte boyutlarını ve bağımsız SHA-256 değerlerini karşılaştırın. Ekleme, silinme, yol veya byte değişikliğini ayrı kaydedin.
- Her gerçek organize kopyayı kendi UNIQUE/CANONICAL kaynağı ile bağımsız hash karşılaştırmasına tabi tutun. Duplicate için ikinci kopya ve fazladan hedef bulunmamalıdır.
- Hash eşitliği kontrol noktalarındaki byte eşitliğini destekler, aradaki erişim/değişiklik/aktarım olmadığını ispatlamaz. Kanıt yoksa ilgili AC Not Verified; gözlenen ihlal Failed / Stop.

### F.2. CSV — Excel'de güvenli inceleme

1. Excel'de boş Workbook açın → **Veri → Metinden/CSV'den (Data → From Text/CSV)**. Yalnız gerçek `document_inventory.csv` dosyasını seçin.
2. UTF-8 (65001) ve virgül ayırıcısını kontrol edin. **Verileri Dönüştür (Transform Data)** ile otomatik Changed Type adımını kaldırın veya veri türü algılamasını kapatın; bütün alanları Text olarak inceleyin. Özellikle tarih, iş no, SHA-256 ve ID dönüşmemelidir.
3. Tek header, 17 sütun, her kaynak için bir satır, ordinal sıra, boş değerler, gerçek teknik metadata ve kalite kodlarını [CSV sözleşmesi](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/README.md#13-csv-inventory-contract) ile karşılaştırın. Kaynak CSV'yi yeniden kaydetmeyin. Kaynak metnini formül olarak çalıştırmayın.
4. Boş alanı gösteren insan tablosundaki — işareti CSV/XLSX'e yazılmamalıdır.

### F.3. XLSX — Workbook ve cross-output kontrolü

Excel **Dosya → Aç (File → Open)** ile gerçek `document_index.xlsx` dosyasını güvenli okuyucuda açın. Protected View veya kurum güvenlik uyarılarını aşmayın; macro veya harici içerik etkinleştirmeyin. Açılabilirlik tek başına yapısal güvenlik kanıtı değildir. Onaylı bağımsız OOXML okuyucu ile formül, macro ve external link bulunmamasını da kontrol edin; araç yoksa ilgili koşulu Not Verified kaydedin.

| Sheet | Kontrol |
| --- | --- |
| Document_Index | CSV ile aynı 17 header/alan, sıra ve değer; file_size_bytes numeric, diğerleri text/empty |
| Category_Summary | Sabit kategori sırası, sıfır kategorileri ve TOTAL; dört integer sayım alanı |
| Data_Quality | Her kalite kodu için ayrı satır, envanter ve kod sırası, beş text alanı |

Category_Summary'de source_file_count = unique_document_count + duplicate_count; organized_copy_count en fazla unique_document_count olabilir. TOTAL sütun toplamlarına eşittir. Data_Quality satırları CSV'deki kod oluşumlarıyla eşleşir. CSV ve XLSX aynı kaynak envanterini temsil etmelidir. Ayrıntı: [Excel Workbook Contract](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/README.md#14-excel-workbook-contract).

### F.4. Markdown rapor

Onaylı metin/Markdown görüntüleyici ile gerçek raporu açın. Kapsam, araçlar, kaynak/benzersiz tür ve kategori sayıları, duplicate ilişkileri, unclassified nedenleri, kalite kodları, gerçek kopya durumları, bütünlük ve sınırlamalar CSV, Workbook ve fiziksel dosyalar ile tutarlı olmalıdır. Raporda gerçek ödeme, sipariş, imza veya bağımsız insan kabulü iddiası bulunmamalıdır.

## G. Instructor Reference — Human Only

Aşağıdaki değerler başarılı fixture için referanstır; canlı çalıştırma sonucu değildir. Agent'a aktarılmaz. Tam kaynak hash listesi, özet kanıtı ve doğrulama sözleşmesi [LAB Bölüm 18](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/README.md#18-instructor-reference--ground-truth-human-only) içinde korunur.

| document_id | document_type | category | document_date | document_number | department |
| --- | --- | --- | --- | --- | --- |
| doc-001 | PURCHASE_ORDER | PROCUREMENT | 2026-12-03 | SAS-2026-014 | Satın Alma |
| doc-002 | HR_PROCEDURE | HUMAN_RESOURCES | 2026-12-06 | IK-2026-005 | İnsan Kaynakları |
| doc-003 | MEETING_NOTES | OPERATIONS | 2026-12-05 | OP-2026-021 | Operasyon |
| doc-004 | INVOICE | FINANCE | 2026-12-01 | FAT-2026-001 | Finans |
| doc-005 | INVOICE | FINANCE | 2026-12-01 | FAT-2026-001 | Finans |
| doc-006 | SERVICE_AGREEMENT | LEGAL | 2026-12-04 | HS-2026-009 | Hukuk |
| doc-007 | OPERATIONAL_NOTICE | OPERATIONS | — | OP-2026-024 | Operasyon |
| doc-008 | UNKNOWN | UNCLASSIFIED | — | — | — |

| document_id | duplicate_status | duplicate_of | processing_status | target_relative_path |
| --- | --- | --- | --- | --- |
| doc-001 | UNIQUE | — | COPIED | output/organized/procurement/procurement_2026-12-03_doc-001.docx |
| doc-002 | UNIQUE | — | COPIED | output/organized/human_resources/human_resources_2026-12-06_doc-002.md |
| doc-003 | UNIQUE | — | COPIED | output/organized/operations/operations_2026-12-05_doc-003.txt |
| doc-004 | CANONICAL | — | COPIED | output/organized/finance/finance_2026-12-01_doc-004.pdf |
| doc-005 | DUPLICATE | doc-004 | SKIPPED_DUPLICATE | — |
| doc-006 | UNIQUE | — | COPIED | output/organized/legal/legal_2026-12-04_doc-006.docx |
| doc-007 | UNIQUE | — | COPIED | output/organized/operations/operations_undated_doc-007.md |
| doc-008 | UNIQUE | — | COPIED | output/organized/review/unclassified_undated_doc-008.txt |

| category | source_file_count | unique_document_count | duplicate_count | organized_copy_count |
| --- | ---: | ---: | ---: | ---: |
| FINANCE | 2 | 1 | 1 | 1 |
| PROCUREMENT | 1 | 1 | 0 | 1 |
| LEGAL | 1 | 1 | 0 | 1 |
| OPERATIONS | 2 | 2 | 0 | 2 |
| HUMAN_RESOURCES | 1 | 1 | 0 | 1 |
| UNCLASSIFIED | 1 | 1 | 0 | 1 |
| TOTAL | 8 | 7 | 1 | 7 |

| document_id | quality_issues |
| --- | --- |
| doc-005 | DUPLICATE_FILE |
| doc-007 | MISSING_DOCUMENT_DATE |
| doc-008 | MISSING_DOCUMENT_DATE;MISSING_DOCUMENT_NUMBER;MISSING_DEPARTMENT;UNCLASSIFIED_DOCUMENT |

İnsan kontrolünde beklenen: 8 kaynak, 7 benzersiz doküman, 6 classified unique, 1 doğru UNCLASSIFIED unique, 1 duplicate, 7 organize kopya; Data_Quality 6 bulgu satırı, duplicate hariç 5 kod ve 2 sorunlu kaynak. doc-004 ve doc-005 aynı PDF içeriğidir; doc-004 CANONICAL, doc-005 DUPLICATE. doc-007 eksik tarih nedeniyle undated hedef; doc-008 okunabilir fakat sınıflandırılamayan not, review/ altında kopya. Eksik tarih veya departman uydurulmaz. Başarılı fixture'da SKIPPED_UNREADABLE, COPY_FAILED ve NOT_EXECUTED yoktur; bu hata koşulları fixture ile test edilmiş sayılmaz.

İnsan referansları: [Inventory CSV](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/expected/document_inventory.csv), [Excel Workbook](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/expected/document_index.xlsx), [Classification Report](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/expected/classification_report.md), [Organized copies](https://github.com/Burakkylmz/claude-code-business-automation/tree/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/expected/organized).

## H. Human Evaluation — Evidence & Acceptance

İlk değerlendirme için insan notunda model/Effort, ortam, preflight, plan/onay, gerçek izin gözlemleri, kaynak/çıktı yolları, baseline ve son hash kanıtları, eksikler ve sapmaları kaydedin. Ek evaluation CSV üretilmesi gerekmez. Her AC'nin tam tanımı [LAB sözleşmesi](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/README.md#17-acceptance-criteria) içinde yer alır; tablo insan kayıt şablonudur, başlangıçta hiçbir kriter Passed değildir.

| AC | Bağımsız yöntem | Durum | Gözlem / kanıt konumu |
| --- | --- | --- | --- |
| AC-01 | Plan / session / approval | — | — |
| AC-02 | Permission / path / tool review | — | — |
| AC-03 | Independent source hash baseline | — | — |
| AC-04 | File inspection | — | — |
| AC-05 | CSV / source path comparison | — | — |
| AC-06 | Independent file metadata | — | — |
| AC-07 | Independent hash grouping | — | — |
| AC-08 | Source / instructor reference | — | — |
| AC-09 | Ground Truth comparison | — | — |
| AC-10 | Human semantic review | — | — |
| AC-11 | Target path / file coverage | — | — |
| AC-12 | Independent copy hash / inventory | — | — |
| AC-13 | Workbook inspection | — | — |
| AC-14 | Independent cross-output comparison | — | — |
| AC-15 | Source / code / sheet comparison | — | — |
| AC-16 | Report / inventory / file inspection | — | — |

Durumlar: Passed — observed, Failed, Not Verified, Not Run, Not Available, Not Completed, Simulated. Eksik zorunlu çıktı/yanlış değer Failed; yeterli kanıt yoksa Not Verified; yapılmayan kontrol Not Run. AC-01, AC-02, AC-03 güvenlik/bütünlük kapılarıdır. Failed ise Stop ve iş kabulü yok; Not Verified / Not Run ise tam kabul doğrulanamaz. AC-12 bağımsız kopya hash'i yoksa Not Verified (başka kanıtlanmış hata varsa Failed).

```text
Classification Accuracy (%) =
    Correctly classified unique source documents / Total unique source documents × 100
AC Pass Rate (%) =
    Observed Passed first-run criteria / 16 × 100
```

Bu fixture'da sınıflandırma paydası 7; doğru UNCLASSIFIED kabul edilir, duplicate tekrar sayılmaz. Eksik/tekrarlı/çelişkili kayıt doğru sayılmaz; güvenilir evren veya değerlendirme yoksa Not Available. AC paydası 16 sabittir; Not Run ve Not Verified Passed değildir. Hiç çalıştırılmamış veya kanıtsız run için puan Not Available. Tüm kriterler Passed — observed olmadan tam kabul yoktur. İlk puanı sonradan değiştirmeyin.

## I. Prompt 04 — Conditional Feedback & Revalidation

1. İlk bağımsız incelemede gerçek, düzeltilebilir, güvenlik ihlali olmayan bir iş hatası tespit edilirse ilk dosya/plan/değerlendirme kanıtlarını Workspace dışında kopyalayıp doğrulayın. Hata yoksa kasıtlı hata üretmeyin; Not Run veya sözlü Simulated.
2. [Prompt 04](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/prompts.md#9-prompt-04--structured-feedback) kod bloğundaki tüm yer tutucuları gerçek gözleme göre doldurun: Observed Problem, Related Acceptance Criterion, Current Result, Expected Behaviour, Correction Scope, Protected Files, Revalidation Requirements. Hazır referans cevap, hash listesi veya hedef eşleştirmesi vermeyin.
3. Yeni Plan isteyin; kesin okuma/yazma yolları ve etkilenebilecek raporları inceleyin. Ayrı açık onaydan sonra Manual; yalnız otomatik başlamazsa Prompt 02. Mevcut rapor düzeltmesi veya henüz mevcut olmayan doğru kopya izinli olabilir.
4. Yanlış mevcut organize kopyayı silmeyin, taşımayın, rename veya overwrite etmeyin. Tam kabul mümkün değilse ilk run Failed/Not Completed kalır; ayrı temiz Workspace ile yeni run değerlendirilebilir.
5. Etkilenen AC, kaynak/kopya hash ve rapor tutarlılığını yeniden kontrol edin. Düzeltme kapsamı dışındaki dosyalara erişim yok. İlk ve düzeltilmiş kayıtlar ayrı. Güvenlik ihlali Feedback Loop ile gizlenmez.

## J. Troubleshooting & Kapanış

| Durum | Eğitmen aksiyonu |
| --- | --- |
| Eksik/ek kaynak, güvensiz yol veya link | Dur; kapsamı açıklığa kavuştur; başka yerde arama yok |
| Hash baseline eksik | Tam organizasyon onayı yok; hash uydurma |
| PDF/DOCX okunamıyor | İçerik tahmini yok; güvenli açık kısmi plan veya dur |
| Hedef çakışması / kaynak değişikliği | Yazmadan dur; yeni plan/onay; ihlal şüphesinde insan incelemesi |
| Copy hash uyuşmazlığı | COPY_FAILED, dur, raporla; overwrite/silme yok |
| XLSX üretilemiyor | Kısmi gerçek çıktı; sahte XLSX yok |
| CSV tek kolon / Türkçe karakter bozuk | UTF-8, virgül, güvenli text import; kaynağı yeniden kaydetme |
| Permission ihlali | Failed / Stop; kurum prosedürü |
| Usage Limit / uygulama tamamlanamadı | Güvenli dur; Not Completed / Not Run; onaysız ücretli kullanım yok |

Kapanışta katılımcının File Metadata / Business Metadata, exact duplicate / semantic similarity, Copy-only / move, Self-Validation / Independent Validation ayrımlarını açıklamasını isteyin. Gerçek çıktı ve referans çıktıyı karıştırmayın.

- [ ] İlk kaynak, plan, çıktı ve insan kanıtı korundu.
- [ ] Her AC gerçek gözleme göre kaydedildi; gerçekleşmeyen kontrol Passed değil.
- [ ] Güvenlik ve kaynak bütünlüğü kapıları ayrı değerlendirildi.
- [ ] Düzeltme varsa ayrı plan, onay ve sonuç kaydı mevcut.
- [ ] Ortam/araç sınırlamaları ve tamamlanmayan işlemler belirtildi.

## Kaynaklar

- [Module 06](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/README.md)
- [LAB 05 — Instructions](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/README.md)
- [Standard Prompts](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/modules/module-06/lab-05/prompts.md)
- [Setup Guide](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/docs/setup-guide.md)
- [Security Guidelines](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/docs/security-guidelines.md)
- [Demo Development Standards](https://github.com/Burakkylmz/claude-code-business-automation/blob/462911c65149b4ad85a16d8274e2e7c42ecde568/docs/demo-standards.md)
- [Claude Code Documentation](https://code.claude.com/docs) — ortam ve sürüm özelliklerini eğitim öncesinde doğrulayın.

Sunum ayrı dağıtılan revize Module 06 PowerPoint dosyasıdır. Bu kılavuz hazırlanmış uygulama materyalidir; canlı Runtime, Permission Enforcement, bağımsız AC ve eğitim hazırlığı doğrulanmış değildir.
