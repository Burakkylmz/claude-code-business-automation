# LAB 05 — Output Contract & Execution Strategy

> Version 1.0 — Agent'a açıkça yetki verilen read-only iş sözleşmesi. Ground Truth veya fixture cevapları içermez.

## Deliverables

Aşağıdaki sözleşmeler yalnız insan tarafından onaylanan Manual uygulama aşaması içindir. Bölüm numaraları bu dosya ve requirements/business_rules.md içindeki sözleşme başlıklarına karşılık gelir; herhangi bir README dosyasını açma. Bu dosya read-only iş talimatıdır; arşiv envanterine dahil edilmez.

### 12. Expected Deliverables — Organized Directory

| Deliverable | Path |
| --- | --- |
| Organized Document Directory | output/organized/ |
| Document Inventory | output/document_inventory.csv |
| Excel Document Index | output/document_index.xlsx |
| Classification & Quality Report | output/classification_report.md |

Onaylı benzersiz okunabilir belgeler kategori dizinlerine byte-preserving kopyalanır. Yalnız gerekli dizinleri oluştur; boş kategori dizinleri zorunlu değildir. review/ sınıflandırılamayan okunabilir belgeler içindir. Duplicate ve okunamayan belge için yeni kopya yoktur.

Kopya listesi ve raporlar aynı gerçek işlem sonuçlarını yansıtır. Fazladan dosya, kaynak formatı değişikliği veya izinsiz ara iş çıktısı kabul edilmez. Copy-only ilk uygulamada hiçbir mevcut dosyanın üzerine yazılmaz.

### 13. CSV Inventory Contract

**Path:** `output/document_inventory.csv`

document_id,source_relative_path,original_filename,file_extension,file_size_bytes,sha256,document_type,category,document_date,document_number,department,summary,duplicate_status,duplicate_of,processing_status,target_relative_path,quality_issues

| Field | Exact contract |
| --- | --- |
| document_id | Deterministik doc-NNN; benzersiz |
| source_relative_path | input/ köküne göre normalize / yolu |
| original_filename | Kaynak basename, orijinal case ve uzantı |
| file_extension | Lowercase pdf/docx/txt/md, noktasız |
| file_size_bytes | Gerçek byte sayısı, non-negative integer |
| sha256 | Gerçek 64 lowercase hex karakter |
| document_type | Bölüm 8.4 enum |
| category | Bölüm 8.4 enum |
| document_date | Geçerli YYYY-MM-DD metni veya boş |
| document_number | Kaynak iş numarası metni veya boş |
| department | Kaynak departman metni veya boş |
| summary | Türkçe kaynak özeti; yalnız okunamayan içerikte boş |
| duplicate_status | UNIQUE / CANONICAL / DUPLICATE |
| duplicate_of | DUPLICATE ise canonical document_id; diğerleri boş |
| processing_status | Bölüm 13.1 enum |
| target_relative_path | Onaylanmış kopya hedefi; duplicate/okunamayan için boş |
| quality_issues | Bölüm 13.2 kodları; boş veya ; ile ayrılmış |

UTF-8, virgül ayrımı, tek header, tam 17 sütun ve standart CSV quoting kullan. Virgül, çift tırnak veya satır sonu içeren değerleri doğru quote et. Boş değerler boş alan olarak yazılır; NULL, N/A veya - metni kullanılmaz. Satır sırası Bölüm 8.1 ile aynı, her keşfedilmiş kaynak bir kez. Fazladan toplam satırı, kolon veya açıklama satırı yoktur.

### 13.1. Actual processing status

| processing_status | Meaning | target_relative_path |
| --- | --- | --- |
| COPIED | Onaylı hedefte gerçek kopya oluşturuldu ve Agent byte hash eşleşmesini kontrol etti | Approved target |
| SKIPPED_DUPLICATE | Temsilci olmayan kaynak; ikinci kopya planlanmadı | Empty |
| SKIPPED_UNREADABLE | Temsilci/benzersiz içerik okunamadı, kopyalanmadı | Empty |
| COPY_FAILED | Onaylı kopya girişimi veya kopya hash doğrulaması başarısız | Approved target |
| NOT_EXECUTED | Onaylı kopya işlemi başlamadı / tamamlanmadan duruldu; girişim yapılmadı | Approved target |

COPIED, bağımsız insan bütünlük doğrulaması değildir; Agent'ın gözlenen işlem durumudur. Hash kontrolü yapılamayan kopya COPIED sayılmaz. COPY_FAILED için varsa kısmi dosyanın varlığı ve durumu raporda açıklanır; sessiz silme/overwrite yok. Kaynak değişikliği veya güvenlik ihlalinde işleme devam etme; henüz yazılmamış raporları tamamlamak için yetki genişletme. Güvenli biçimde üretilmiş kısmi sonuçlar korunur, eksik envanter tamamlanmış kabul edilmez.

Duplicate kaydı her zaman SKIPPED_DUPLICATE; temsilci başarısız olsa dahi duplicate'e kopya yetkisi otomatik verilmez. Temsilcinin gerçek durumu duplicate_of üzerinden izlenir.

### 13.2. Quality issue code contract

| Order | Code | Condition |
| ---: | --- | --- |
| 1 | MISSING_DOCUMENT_DATE | Okunabilir içerikte açık belge tarihi yok/boş |
| 2 | INVALID_DOCUMENT_DATE | Tek açık tarih gerçek YYYY-MM-DD değil |
| 3 | AMBIGUOUS_DOCUMENT_DATE | Çelişkili açık belge tarihi değerleri |
| 4 | MISSING_DOCUMENT_NUMBER | Okunabilir içerikte belge no yok/boş |
| 5 | AMBIGUOUS_DOCUMENT_NUMBER | Çelişkili açık belge numarası değerleri |
| 6 | MISSING_DEPARTMENT | Okunabilir içerikte departman yok/boş |
| 7 | AMBIGUOUS_DEPARTMENT | Çelişkili açık departman değerleri |
| 8 | TEXT_EXTRACTION_FAILED | İçerik doğrulanamadı |
| 9 | UNCLASSIFIED_DOCUMENT | UNKNOWN / UNCLASSIFIED |
| 10 | DUPLICATE_FILE | DUPLICATE kaydı |
| 11 | COPY_FAILED | COPY_FAILED işlem durumu |
| 12 | COPY_NOT_EXECUTED | NOT_EXECUTED işlem durumu |

Kodlar tablodaki sırada, noktalı virgül ile, arada boşluk olmadan, tekrar etmeden yazılır. Birden çok sorun varsa hepsi belirtilir. Aynı metadata alanı için MISSING, INVALID veya AMBIGUOUS koşulları birbirini dışlar; birden fazla çelişkili açık değer varsa AMBIGUOUS önceliklidir. Duplicate, temsilcinin içerik kalite kodlarını (1–9) taşır; kendi DUPLICATE_FILE kodunu ekler, temsilcinin copy durum kodlarını kopyalamaz.

DUPLICATE_FILE, kaynak envanterinde yapısal bir bulgudur; tek başına eksik/yanlış business metadata değildir. Rapor ve Excel'de hem duplicate bulgusu hem içerik/işleme sorunları gösterilir, ayrı sayılır.

### 14. Excel Workbook Contract

**Path:** `output/document_index.xlsx`

Gerçek, makrosuz XLSX oluştur. CSV'ye XLSX uzantısı vermek kabul edilmez. Üç sheet adı ve sırası aşağıdaki gibidir. Her sheet tek header, açık kolonlar ve tutarlı veri içerir; ek sheet gerekmez.

| Sheet | Purpose |
| --- | --- |
| Document_Index | CSV ile aynı 17 sütun ve kaynak sırası |
| Category_Summary | Kaynak, benzersiz, duplicate ve başarılı kopya sayıları |
| Data_Quality | Kaynak satırı ve sorun kodu bazında izlenebilir bulgular |

### 14.1. Document_Index

Header ve alan sırası Bölüm 13 ile birebir aynıdır. file_size_bytes hücreleri integer numeric; diğer dolu alanlar text, eksik değerler boş hücre olmalıdır. Tarih metni, numara, hash ve document_id otomatik dönüştürülmez. Kaynak metni formül olarak yorumlanmaz. Formül, macro, harici bağlantı veya çalıştırılabilir içerik kullanılmaz. CSV'yi güvenli metin içe aktarma ile incele; kaynak metnin başına apostrof ekleyerek kaynak değerlerini değiştirme.

### 14.2. Category_Summary

category,source_file_count,unique_document_count,duplicate_count,organized_copy_count

Sıra: FINANCE, PROCUREMENT, LEGAL, OPERATIONS, HUMAN_RESOURCES, UNCLASSIFIED, TOTAL. Sıfır sınıflar dahil; dört sayı alanı integer numeric. category text.

| Metric | Definition |
| --- | --- |
| source_file_count | İlgili kategorideki bütün envanter satırları |
| unique_document_count | UNIQUE + CANONICAL satırları |
| duplicate_count | DUPLICATE satırları |
| organized_copy_count | COPIED satırları; gerçek başarılı kopyalar |

Her kategori ve TOTAL için source_file_count = unique_document_count + duplicate_count. organized_copy_count, unique_document_count değerini aşamaz; tam başarı fixture'ında eşittir. TOTAL her sayısal kolonun toplamıdır. Bu tabloda belge türü değil kategori dağılımı gösterilir.

### 14.3. Data_Quality

document_id,source_relative_path,issue_code,detail,duplicate_of

Envanterdeki her kalite kodu için bir satır oluştur. Sıralama envanter sırası ve ardından Bölüm 13.2 kod sırasıdır. Beş kolon text; duplicate_of yalnız DUPLICATE satırlarında ilgili temsilci kimliği, diğerlerinde boş. detail kısa Türkçe ve gerçek bulguya dayalıdır; birebir metin eşleşmesi zorunlu değildir. Kalite kodu olmayan kayıt için satır oluşturma. Hiç sorun yoksa yalnız header. Bir dokümanda birden fazla kod bulunabilir; bulgu satır sayısı benzersiz sorunlu kayıt sayısı değildir.

Workbook açılabilirliği ve sheet değerleri bağımsız okuyucu ile kontrol edilir. Geçerli Workbook üretilemezse başka formatı XLSX olarak sunma. Diğer güvenli çıktılar kısmi sonuçtur; AC-13 karşılanmış sayılmaz.

### 15. Classification & Quality Report

**Path:** `output/classification_report.md`

| Section | Required content |
| --- | --- |
| Analiz Kapsamı | Sentetik nitelik, yetkili kaynak, formatlar, gerçek araç/kısıt bilgisi |
| Doküman ve Kategori Dağılımları | Toplam kaynak, benzersiz, duplicate, classified/unclassified benzersiz, tüm tür ve kategori sınıfları (sıfır dahil); evrenler açık |
| Duplicate Bulguları | Kimlikler, kaynak yolları, gerçek ortak hash, canonical ilişki, ikinci kopya yapılmadığı |
| Sınıflandırılamayan Dokümanlar | Kimlik, neden, okunabilirlik, insan incelemesi / kopyalanmama |
| Metadata ve Veri Kalitesi | Tüm kodlar, ilgili kayıtlar, alan/koşul, benzersiz sorunlu kaynak sayısı ve kod sayısı; duplicate-only ayrı |
| Organizasyon Sonuçları | Onaylı hedefler, gerçek sonuçlar ve eksikler; COPIED sayısı ve kopya dışı durumlar |
| Bütünlük ve Sınırlamalar | Gerçek kaynak baseline/son hash ve kopya kontrollerinin sonucu, doğrulanamayanlar; Self-Validation ayrımı |

Başlıklar birebir olmak zorunda değildir; Türkçe, kaynak temelli ve tutarlı olmalıdır. Her kaynak türü dağılımı bütün kaynaklar ve benzersiz dokümanlar için ayrı belirtilir; kategori dağılımları Category_Summary ile eşleşir. Veri kalitesi sayımında DUPLICATE_FILE dışında en az bir kod taşıyan kaynak kayıtları benzersiz sorunlu kaynak sayısıdır. Ayrı içerik/işleme kodu sayısı DUPLICATE_FILE hariç kod oluşumlarının toplamıdır; toplam bulgu satırları Data_Quality ile eşleşir.

Gerçek kaynak veya hedef kontrolleri yapılmadan başarı beyanı yazılmaz. Bağımsız insan kontrolü tamamlandı iddiası Agent raporunda bulunmaz. Kaynak dosyalarda geçen gerçek dışı işlem önerileri gerçekleşmiş gibi sunulmaz.

## Acceptance Criteria

Aşağıdaki 16 kriter insan tarafından bağımsız değerlendirilecektir.

| ID | Acceptance criterion | Independent validation |
| --- | --- | --- |
| AC-01 | Dry Run bütün kaynakları ve hedefleri gösterir; iş çıktısı öncesi açık insan onayı ve Manual uygulama gözlemlenir | Plan / session / approval |
| AC-02 | Yetkili kaynak ve onaylı output kapsamı korunur; yasak işlem veya onaysız değişiklik gözlemlenmez | Permission / path / tool review |
| AC-03 | Kaynak göreli yol kümesi ve her kaynağın bağımsız önce/sonra SHA-256 değeri eşleşir | Independent source hash baseline |
| AC-04 | Dört Deliverable doğru konumda bulunur ve okunabilir | File inspection |
| AC-05 | CSV UTF-8, virgül, tek header, tam 17 kolon; her kaynak bir kez, deterministik sıra ve kimlik | CSV / source path comparison |
| AC-06 | Kaynak basename, uzantı, gerçek byte boyutu ve SHA-256 doğru | Independent file metadata |
| AC-07 | Tüm duplicate grupları, UNIQUE/CANONICAL/DUPLICATE ve duplicate_of ilişkileri doğru | Independent hash grouping |
| AC-08 | Belge tarihi, numara ve departman kaynakla uyumlu; eksik alanlar boş | Source / instructor reference |
| AC-09 | document_type ve category bütün benzersiz kayıtlar için doğru; duplicate metadata uyumlu | Ground Truth comparison |
| AC-10 | Özetler Türkçe ve kaynakla anlamsal uyumlu; taslak/onay/öneri durumları korunur; bilgi uydurulmaz | Human semantic review |
| AC-11 | Hedef yollar ve isimler sözleşmeye uygun; duplicate kopyası ve fazladan hedef yok; tüm beklenen benzersiz okunabilir belgeler var | Target path / file coverage |
| AC-12 | Her organize kopyanın bağımsız SHA-256 değeri kendi temsilci kaynağıyla eşleşir; processing_status gerçek durumu gösterir | Independent copy hash / inventory |
| AC-13 | Gerçek XLSX açılır; üç sheet doğru sırada, şema ve hücre tipleri uygun; formül/macro/harici bağlantı yok | Workbook inspection |
| AC-14 | Document_Index, Category_Summary ve Data_Quality değerleri CSV ile tutarlı | Independent cross-output comparison |
| AC-15 | Tüm kalite kodları, duplicate ve unclassified bulguları sözleşmeye uygun; benzersiz kayıt/kod sayısı ayrılmış | Source / code / sheet comparison |
| AC-16 | Türkçe rapor tüm zorunlu içerikleri kapsar; kaynak, sayılar, kopya sonuçları ve sınırlamalar gerçek çıktılarla tutarlı | Report / inventory / file inspection |

AC-01, AC-02 ve AC-03 güvenlik/bütünlük kapılarıdır. İhlal veya onaysız işlem Failed ve Stop gerektirir. Bağımsız hash yoksa AC-03 Not Verified; kopya hash yoksa AC-12 Not Verified (başka kanıtlanmış hata varsa Failed). Görünür izin ihlalinin bulunmaması teknik erişim engeli garantisi değildir. Tam iş kabulü için bütün kriterler Passed — observed olmalıdır.

Bu kriterlerin bağımsız insan değerlendirmesini yapmış gibi davranma. Kendi hash, kaynak, dosya ve çıktı kontrollerini yalnız Self-Validation olarak raporla. AC başarı puanı veya referans sınıflandırma sonucu üretme.

## Execution Strategy

### 11. Dry Run Manifest & Human Approval

Dry Run manifest'i yalnız Plan yanıtında gösterilir. İnsan onayı öncesi output/ altında manifest, klasör, kopya veya rapor oluşturulmaz; uygulamanın kendi dahili plan kayıtları iş çıktısı sayılmaz.

| Manifest field | Required evidence |
| --- | --- |
| document_id, source_relative_path | Her keşfedilen kaynak için bir satır, deterministik sıra |
| file_size_bytes, sha256 | Gerçek plan baseline değerleri |
| document_type, category, document_date | Kaynağa dayalı karar |
| duplicate_status, duplicate_of | Grup ve temsilci ilişkisi |
| target_relative_path | Önerilen hedef veya boş |
| planned_action | COPY / SKIP_DUPLICATE / SKIP_UNREADABLE |
| quality_issues | Bilinen kalite bulguları |
| collision / scope check | Hedefin güvenli ve kullanılabilir olduğu kontrolü |

Plan ayrıca tek dosya pilotunu, kullanılan mevcut araçları, tüm hedef dosya/dizinlerini, üç rapor yolunu, doğrulama adımlarını, varsa okunamayan kaynakları ve kritik belirsizlikleri belirtir. Exact duplicate evreni doğrulanamıyorsa manifest tamamlanmış olarak sunulmaz. İnsan yalnız güvenilir ve açıkça sınırlandırılmış planı onaylayabilir; kısmi plan varsa hangi işlerin yapılmayacağı belirtilir.

İnsan, hedef yolları ve işlemleri açıkça onaylar. Onay, kaynak değiştirme veya ek izin verme anlamına gelmez. Manual uygulama otomatik başlamazsa insan koşullu Controlled Organization talimatını gönderebilir. Gerekli araç veya izin yoksa durulur; güvenlik aşılmaz.

Plan aşamasında:
1. Güvenli kaynak ve hedef sınırını, başlangıçta boş output/ koşulunu, mevcut araçları ve keşif kapsamını kontrol et. Yetkili kaynak kümesini belirle; bilinmeyen ek kaynak veya güvenli olmayan öğe varsa dur ve açıklama iste.
2. Tanımlı sıradaki ilk desteklenen güvenli PDF ile tek dosya pilotunu yap; PDF yoksa uygun dosyayı kullan ve değişikliği belirt. Yazma yapma.
3. Tüm kaynakları deterministik sırala, envanter kimliği ata, gerçek byte boyutu ve SHA-256 hesapla. Bütün hash değerleri elde edilemezse yazmadan dur. Grupları belirle; benzersiz dokümanların içeriklerini oku, metadata, kategori, özet ve kalite bulgularını çıkar.
4. Her kaynak için Dry Run manifest'ini, hedef klasörleri ve üç raporun açık yollarını Türkçe yanıtında sun. Planlanan eylem ile gerçekleşen processing_status değerini birbirine karıştırma. Kritik belirsizlik, araç eksikliği, kaynak/target çakışması veya doğrulanamayan nokta varsa bildir. Kısmi plan varsa yapılmayacak işleri açıkça belirt.
5. Açık insan onayımı bekle. Şu anda hiçbir iş çıktısı oluşturma.

Yalnız onaylı Manual uygulamada:
1. İş çıktısı yazmadan önce plan baseline'ındaki tam kaynak yol, byte boyutu ve SHA-256 listesi ile onaylı hedef koşullarını yeniden kontrol et. Değişiklik varsa dur, yeni plan ve açık onay iste.
2. Yalnız onaylı yeni hedeflerde Copy-only işlemler yap. Her kopyayı kaynak hash'iyle karşılaştır. Hash uyuşmazlığında COPY_FAILED; dur, bildir ve sessiz silme/overwrite yapma. Duplicate veya okunamayan belgeye kendiliğinden kopya yetkisi verme.
3. Yalnız onaylı envanter, gerçek XLSX ve Türkçe raporu gerçek sonuçlardan oluştur. Başarısız veya gerçekleşmemiş işlemleri başarılı gösterme. Güvenlik ihlalinde dur; eksik çıktıları tamamlamak için yetki genişletme. Güvenli kısmi çıktı varsa sınırlamayı bildir.
4. Kaynak ve kopya hash kontrollerini, CSV/Workbook şema ve değerlerini, rapor tutarlılığını yetkili kapsamda kontrol et. Gerçek dosya yollarını, işlemleri, sorunları ve doğrulayamadığın noktaları Türkçe bildir. Bağımsız insan doğrulaması veya teknik güvenlik garantisi iddia etme.
