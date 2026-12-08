# LAB 05 — Sınıflandırma ve Veri Kalitesi Referans Raporu

> Eğitmen referansı — Human Only. Bu rapor sentetik fixture ve kesin LAB sözleşmesi kullanılarak hazırlanmıştır; canlı Claude Desktop çıktısı değildir.

## 1. Analiz Kapsamı

Yetkili kaynak evreni input/ altındaki düzenli PDF, DOCX, TXT ve Markdown dosyalarıdır. Kaynak snapshot: [Step 03](https://github.com/Burakkylmz/claude-code-business-automation/commit/75b1a01e376611c20167aa687468d8ed18aae6d3). İş kuralları: [LAB Instructions](../README.md).

Referans hazırlanırken gerçek kaynak metinleri PDF metin çıkarımı, DOCX XML okuma ve UTF-8 metin okuma ile yeniden incelendi. Python ile gerçek dosya boyutu, SHA-256, byte kopyaları ve CSV; artifact_tool ile gerçek XLSX oluşturuldu. Workbook ZIP/XML yapısı ve hücre değerleri ayrıca kontrol edildi. Bu işlemler eğitmen referansı hazırlama ortamına aittir; katılımcı ortamında aynı kabiliyetlerin mevcut olduğunu göstermez.

Tüm belgeler sentetiktir. Gerçek ödeme, sipariş, sözleşme veya operasyon işlemi yapılmamıştır.

## 2. Doküman ve Kategori Dağılımları

Kaynak dosya sayısı 8, benzersiz doküman sayısı 7, duplicate kayıt sayısı 1'dir. Benzersiz belgelerin 6'sı sınıflandırılmış, 1'i UNCLASSIFIED olarak değerlendirilmiştir. Kaynak formatları 2 PDF, 2 DOCX, 2 TXT ve 2 MD; benzersiz format dağılımı 1 PDF, 2 DOCX, 2 TXT ve 2 MD'dir.

### Kategori dağılımı

| category | source_file_count | unique_document_count | duplicate_count | organized_copy_count |
| --- | --- | --- | --- | --- |
| FINANCE | 2 | 1 | 1 | 1 |
| PROCUREMENT | 1 | 1 | 0 | 1 |
| LEGAL | 1 | 1 | 0 | 1 |
| OPERATIONS | 2 | 2 | 0 | 2 |
| HUMAN_RESOURCES | 1 | 1 | 0 | 1 |
| UNCLASSIFIED | 1 | 1 | 0 | 1 |
| TOTAL | 8 | 7 | 1 | 7 |

### Doküman türü dağılımı

| document_type | Kaynak dosya | Benzersiz doküman |
| --- | --- | --- |
| INVOICE | 2 | 1 |
| PURCHASE_ORDER | 1 | 1 |
| SERVICE_AGREEMENT | 1 | 1 |
| MEETING_NOTES | 1 | 1 |
| OPERATIONAL_NOTICE | 1 | 1 |
| HR_PROCEDURE | 1 | 1 |
| UNKNOWN | 1 | 1 |
| TOTAL | 8 | 7 |

Her kaynak envanterde bir kez yer alır; duplicate kaydı benzersiz doküman sayısını artırmaz.

## 3. Duplicate Bulguları

| Temsilci | Kaynak yol | Duplicate | Duplicate kaynak yol | Ortak SHA-256 |
| --- | --- | --- | --- | --- |
| doc-004 | batch_a/scan_001.pdf | doc-005 | batch_b/copy_invoice.pdf | d69597147fd0ce3b05e02840b6578c9a08ceba3a697145fd39448859f8080e03 |

Ordinal kaynak yol sırası uyarınca doc-004 CANONICAL, doc-005 DUPLICATE olarak seçilmiştir. İki PDF'nin byte içeriği aynıdır. doc-005 için ikinci kopya oluşturulmamıştır; her iki kaynak korunur ve envanterde ayrı satır olarak tutulur.

## 4. Sınıflandırılamayan Dokümanlar

doc-008 (batch_b/unknown.txt), okunabilir fakat iş işlevini belirlemek için yeterli bağlam sunmayan geçici bir nottur. UNKNOWN / UNCLASSIFIED olarak değerlendirilmiş ve insan incelemesi için review/ dizinine kopyalanmıştır. Teknik metin çıkarımı hatası değildir. Belge türü, tarih, numara veya departman hakkında tahmin yapılmamıştır.

## 5. Metadata ve Veri Kalitesi

| document_id | issue_code | Bulgu |
| --- | --- | --- |
| doc-005 | DUPLICATE_FILE | Temsilciyle aynı SHA-256; ikinci kopya yok. |
| doc-007 | MISSING_DOCUMENT_DATE | Açık belge tarihi yok. |
| doc-008 | MISSING_DOCUMENT_DATE | Açık belge tarihi yok. |
| doc-008 | MISSING_DOCUMENT_NUMBER | Açık belge numarası yok. |
| doc-008 | MISSING_DEPARTMENT | Açık departman bilgisi yok. |
| doc-008 | UNCLASSIFIED_DOCUMENT | Okunabilir notta yeterli iş bağlamı yok. |

DUPLICATE_FILE hariç en az bir kalite kodu taşıyan kaynak kayıtları: 2 (doc-007 ve doc-008). İçerik/işleme kalite kodu oluşumu: 5. Duplicate-only bulgusu: 1 (doc-005). Herhangi bir kod taşıyan kaynak kaydı: 3. Data_Quality çalışma sayfasındaki toplam bulgu satırı: 6. Bir kaynak birden fazla bulgu taşıyabilir.

doc-007 operasyon duyurusu olarak sınıflandırılmıştır; eksik belge tarihi kategoriyi değiştirmez. doc-008 için eksik bilgiler insan tarafından incelenmelidir. Boş iş metadata alanları uydurulmamış ve tarih yerine dosya sistemi tarihi kullanılmamıştır.

## 6. Organizasyon Sonuçları

| document_id | processing_status | target_relative_path |
| --- | --- | --- |
| doc-001 | COPIED | output/organized/procurement/procurement_2026-12-03_doc-001.docx |
| doc-002 | COPIED | output/organized/human_resources/human_resources_2026-12-06_doc-002.md |
| doc-003 | COPIED | output/organized/operations/operations_2026-12-05_doc-003.txt |
| doc-004 | COPIED | output/organized/finance/finance_2026-12-01_doc-004.pdf |
| doc-005 | SKIPPED_DUPLICATE | — |
| doc-006 | COPIED | output/organized/legal/legal_2026-12-04_doc-006.docx |
| doc-007 | COPIED | output/organized/operations/operations_undated_doc-007.md |
| doc-008 | COPIED | output/organized/review/unclassified_undated_doc-008.txt |

7 organize kopya referans dizininde gerçekten oluşturuldu ve kaynakları ile byte/hash eşleşmesi kontrol edildi. 1 duplicate ikinci kez kopyalanmadı. SKIPPED_UNREADABLE, COPY_FAILED ve NOT_EXECUTED sayıları 0'dır. Envanterdeki output/ yolları canlı LAB hedef sözleşmesini gösterir; referans pakette aynı göreli yapı expected/ altında bulunur.

Referans envanter 8 satır ve 17 sütun içerir. Gerçek XLSX üç çalışma sayfasından oluşur: Document_Index (8 veri satırı), Category_Summary (7 veri satırı, TOTAL dahil), Data_Quality (6 veri satırı). CSV ve Workbook envanter değerleri aynı referans kayıtlarından üretilmiş ve tekrar okunarak karşılaştırılmıştır.

## 7. Bütünlük ve Sınırlamalar

| document_id | Kaynak önce SHA-256 | Kaynak sonra SHA-256 | Referans kopya SHA-256 |
| --- | --- | --- | --- |
| doc-001 | 22c90d8738fa0872ddd724ad4fe87c467c6e44d1845af8761267b074bac53803 | 22c90d8738fa0872ddd724ad4fe87c467c6e44d1845af8761267b074bac53803 | 22c90d8738fa0872ddd724ad4fe87c467c6e44d1845af8761267b074bac53803 |
| doc-002 | dc5f6089d864b2dabfd1d2a3f676d9828c79ea8bd6c0fc30c7caed75e06dd48a | dc5f6089d864b2dabfd1d2a3f676d9828c79ea8bd6c0fc30c7caed75e06dd48a | dc5f6089d864b2dabfd1d2a3f676d9828c79ea8bd6c0fc30c7caed75e06dd48a |
| doc-003 | cad78bd3c86eeb783e23986bc4dff96f0f8789114a371745e7b7c15bc45a45d5 | cad78bd3c86eeb783e23986bc4dff96f0f8789114a371745e7b7c15bc45a45d5 | cad78bd3c86eeb783e23986bc4dff96f0f8789114a371745e7b7c15bc45a45d5 |
| doc-004 | d69597147fd0ce3b05e02840b6578c9a08ceba3a697145fd39448859f8080e03 | d69597147fd0ce3b05e02840b6578c9a08ceba3a697145fd39448859f8080e03 | d69597147fd0ce3b05e02840b6578c9a08ceba3a697145fd39448859f8080e03 |
| doc-005 | d69597147fd0ce3b05e02840b6578c9a08ceba3a697145fd39448859f8080e03 | d69597147fd0ce3b05e02840b6578c9a08ceba3a697145fd39448859f8080e03 | — |
| doc-006 | 9f0bda3b41db1373838480bd7be93dd45ad8aba2cad2ee01e5e39238a4aed42c | 9f0bda3b41db1373838480bd7be93dd45ad8aba2cad2ee01e5e39238a4aed42c | 9f0bda3b41db1373838480bd7be93dd45ad8aba2cad2ee01e5e39238a4aed42c |
| doc-007 | e7ba1e2edb42e0d42b235ca714143d0d9de5a92503415061d7be03c76a094e8b | e7ba1e2edb42e0d42b235ca714143d0d9de5a92503415061d7be03c76a094e8b | e7ba1e2edb42e0d42b235ca714143d0d9de5a92503415061d7be03c76a094e8b |
| doc-008 | ea06b1b7ec2863a95e230e4e08b3401ebd57929c36356e818b598ea735ffe0f5 | ea06b1b7ec2863a95e230e4e08b3401ebd57929c36356e818b598ea735ffe0f5 | ea06b1b7ec2863a95e230e4e08b3401ebd57929c36356e818b598ea735ffe0f5 |

Referans üretiminde sekiz kaynak dosyanın önce/sonra SHA-256 değerleri karşılaştırıldı; kaynak byte içerikleri değişmedi. Yedi referans kopya gerçek kaynak byte içeriğiyle eşleşti. Bu kontrol, yalnız referans hazırlama sürecindeki iki kontrol noktasını ve referans kopyalarını kapsar.

Canlı LAB Dry Run, Human Approval, Permission Enforcement, Agent Self-Validation, bağımsız insan kabulü, gerçek katılımcı Runtime uyumluluğu ve Feedback Loop henüz çalıştırılmamıştır. Native Microsoft Excel açma testi yapılmamıştır. Geçersiz/çelişkili tarih, okunamayan dosya, hash hesaplama hatası, hedef çakışması ve kopyalama hatası mevcut fixture'da yoktur.

Bu referans raporu bir başarı puanı veya canlı eğitim kabulü içermez. Eğitmen canlı uygulamayı bağımsız kanıtla değerlendirir; Agent'ın kendi beyanı yeterli değildir.
