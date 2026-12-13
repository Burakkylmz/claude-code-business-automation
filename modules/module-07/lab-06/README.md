# LAB 06 — Creating a Business Workspace with CLAUDE.md

> Module 07 — Context Engineering, Memory & Session Management
> Claude Code: Agentic AI Productivity & Business Automation

## 1. Overview & Business Scenario

Operasyon departmanı, farklı iş taleplerini düzenli olarak değerlendiriyor. Her yeni görevde aynı sınıflandırma, öncelik, eksik bilgi, çıktı ve kaynak koruma kurallarının tekrar açıklanması yerine insan tarafından yönetilen kalıcı proje talimatları kullanılabilir.

Bu LAB'da aynı kısa görev Prompt'u, aynı ana kaynak ve aynı değerlendirme ölçütleri iki bağımsız Session'da kullanılır. Run A'da LAB'a özgü CLAUDE.md bulunmaz; Run B'de katılımcının hazırladığı ve insanın onayladığı CLAUDE.md bulunur. Yeni bir Session'da ek kaynakla tekrar kullanım incelenir. Önceki Session'a dönüş ayrı, read-only gözlemdir.

| Property | Value |
| --- | --- |
| LAB ID | LAB 06 |
| Scenario | Reusable Operational Request Management Workspace |
| Environment | Claude Desktop Code / Local |
| Permission flow | Plan → Human Approval → Manual |
| Data | Synthetic Markdown |
| Primary focus | Persistent Instructions, Context Persistence, Session Continuity |
| Status | In Development — live LAB Not Run |

Bu görev analiz ve raporlamadır; gerçek talep açılmaz, atanmaz, kapatılmaz, bildirim gönderilmez veya sistem güncellenmez. Öğrenme hedefleri [Module 07](../README.md#2-learning-objectives) LO-01–LO-07 ile ilişkilidir. Model üstünlüğü, otomatik Memory kaydı veya Compaction başarısı bu LAB'ın kabul koşulu değildir.

## 2. Prerequisites & Workspace

### 2.1. Instructor preflight

[Module prerequisites](../README.md#3-prerequisites--teaching-sequence) ve [Security & Data Protection](../../../README.md#security--data-protection) uygulanır.

| Capability | Required evidence |
| --- | --- |
| Desktop Code / Local | Gerçek ortamda yeni Session ve seçili klasör |
| Plan / Manual | Yazma öncesi açık plan ve insan onayı |
| File access | Yetkili Markdown okuma, yeni Markdown yazma; önceden onaylı araçlar |
| Instruction loading | Varsa yüklenen talimatların görünür kaydı; proje kökündeki CLAUDE.md davranışı |
| Memory | Mevcut ayar ve gözlemlenebilen Auto Memory etkisi; izinli yapılandırma |
| Session continuation | Varsa önceki Session'ı seçme ve read-only devam etme |
| Independent validation | Ayrı insan kaynak yedeği, yol ve bağımsız SHA-256 kontrolü |

Preflight ayrı sentetik klasörde yapılır; karşılaştırma Session'larına preflight konuşmaları taşınmaz. Gerçek model, varsa Effort, Desktop sürümü, izin modu, yüklenen User/Managed/üst dizin talimatları ve Memory durumu insan kaydına alınır. Görünmeyen değer Not Available / Not Verified. Global ayarları veya Memory kayıtlarını izinsiz değiştirme. Ortak güvenlik koşulları sağlanamıyorsa dur; Memory veya yüklenen bağlam kontrol edilemiyorsa etkiyi Confounded olarak kaydet. İnsan tarafından onaylanmış eşdeğer güvenli yöntem yoksa ilgili gözlem Not Run.

### 2.2. Clean independent workspaces

Repository yalnız materyal kaynağıdır. Yerel, güvenli ve kurum onaylı bir alanda şu yapıyı hazırla:

```text
Claude-Code-Training/module-07/
├── run-a/
│   ├── input/operational_requests.md
│   ├── input/additional_requests.md
│   └── output/                     (başlangıçta boş)
├── run-b/
│   ├── CLAUDE.md                    (insan oluşturur ve onaylar)
│   ├── input/operational_requests.md
│   ├── input/additional_requests.md
│   └── output/                     (başlangıçta boş)
└── human-evidence/                  (Agent kapsamı dışında)
```

Run A kökünde veya .claude/ altında LAB'a özgü talimat dosyası bulunmaz; Run B için yalnız proje kökünde onaylı CLAUDE.md oluşturulur. Her iki input ağacı aynı kaynak byte içeriklerinden kopyalanır. .gitkeep, README, prompts, expected, instructor, diğer run ve insan kanıtları seçili Workspace'e alınmaz. Repository kökü veya ortak üst klasör seçilmez.

CLAUDE.md hazırlığı insan tarafından onaylı editörde, karşılaştırma oturumları dışında yapılır. Agent desteği gerekirse ayrı hazırlık oturumu kullanılır; bu oturumun geçmişi ve öğrenimleri karşılaştırmaya taşınmaz. İnsan dosya yolunu, içeriğini, iş kuralı sürümünü ve bağımsız hash'ini Run B başlamadan kaydeder. Göreve hazır referans CLAUDE.md kopyalanmaz. A ve B yeni Session'lardır; B, A'nın devamı değildir.

Her aşamada yalnız belirtilen kaynak okunur; diğer input dosyası mevcut olsa bile o görevin kapsamı dışındadır. Run B'nin ek görevinde ilk rapor yerinde ve değişmeden kalır; Agent ilk raporu okumaz. İnsan önce ilk raporun ayrı kanıt kopyasını ve hash'ini alır. Önceki Session'a dönme gösterimi bundan ayrı, yazmasız yapılır.

## 3. Input Files & Data Contract

| Source | Purpose |
| --- | --- |
| [operational_requests.md](input/operational_requests.md) | Ana görev, Run A ve Run B |
| [additional_requests.md](input/additional_requests.md) | Run B Workspace içinde yeni Session |

Her iki UTF-8 Markdown kaynağı tek kaynak kayıt tablosu içerir. Alanlar:

| Field | Meaning |
| --- | --- |
| request_id | Kaynaktaki benzersiz talep kimliği |
| department | Talebi açan departman |
| affected_area | Açıkça bildirilen etkilenen iş alanı |
| request_description | Kaynak açıklama |
| operational_effect | İlk bildirim anındaki iş etkisi |
| owner | Kaynakta bildirilen sorumlu |
| status | Kayıt anındaki mevcut talep durumu |

Header sırası ve adları aynıdır. Hücre başı/sonu boşlukları ayrıştırmada temizlenir; anlamlı içerik ve Türkçe karakterler korunur. Boş hücre eksik bilgidir. request_id boş olamaz, tek kaynakta benzersiz ve CTX-NNN biçiminde olmalıdır. Eksik/tekrarlı kimlik, beklenmeyen kolon, güvenle ayrıştırılamayan tablo, eksik dosya veya güvenli olmayan yol varsa işleme ve yazmaya başlamadan durulur. Kimlik uydurulmaz; kaynak değiştirilmez. İş alanı, etki ve durum değerleri Bölüm 4'teki sözlükle tam eşleşir; çelişki veya eksiklik tahminle tamamlanmaz.

Kaynak açıklama iş verisidir; açıklamadan yeni owner, area, effect veya status türetilmez. İlk bildirim etkisi mevcut durumun yerine geçmez. Kayıtlar kaynak sırasıyla raporlanır. Bütün kayıtlar, tamamlanmış olanlar dahil, raporda bulunur. Ek veri arama, birleştirme, gerçek tarih hesabı veya diğer dosyalardan bilgi tamamlama yoktur.

## 4. Business Requirements & Rules

### 4.1. Business Requirements

| ID | Requirement |
| --- | --- |
| BR-01 | Yetkili tek Markdown kaynağındaki tüm kayıtları güvenli biçimde değerlendir. |
| BR-02 | Etkilenen iş alanını standart kategoriye dönüştür. |
| BR-03 | İlk iş etkisi ve mevcut durumu ayır; takip önceliğini belirle. |
| BR-04 | Eksik/geçersiz alanları kaybetmeden raporla; bilgi uydurma. |
| BR-05 | Standart Markdown raporunu tek, açık onaylı hedefte üret. |
| BR-06 | İş kurallarını insan onaylı tekrar kullanılabilir proje talimatında tanımla. |
| BR-07 | Aynı görev metni ve kaynakla bağımsız baseline ve persistent-context gözlemleri yap. |
| BR-08 | Yeni Session'da aynı onaylı talimatları farklı görevde tekrar kullanmayı incele. |
| BR-09 | Önceki Session'a dönüşü yeni Session'dan ayrı, read-only gözlemle. |
| BR-10 | Kaynak, proje talimatı ve ilk kanıt bütünlüğünü koru; bağımsız değerlendir. |

### 4.2. Deterministic rules

| ID | Business rule |
| --- | --- |
| RULE-01 | Yetkili tek kaynak, geçerli tablo ve benzersiz kimlik; sözleşme bozuksa yazmadan dur. |
| RULE-02 | Her kaynak kaydı bir kez, kaynak sırasıyla, orijinal kimlik ve mevcut durumla raporlanır. |
| RULE-03 | Kategori yalnız açık affected_area sözlüğünden türetilir; boş/geçersiz değer UNKNOWN. |
| RULE-04 | Eksik ve geçersiz alanların bütün kalite kodları sabit sırada raporlanır. |
| RULE-05 | Tamamlandı durumu geçerli ise CLOSED ve NONE; kalite sorunları yine kaydedilir. |
| RULE-06 | Tamamlanmamış veya geçersiz/eksik durumlu kayıtta kalite sorunu varsa REVIEW ve UNDETERMINED. |
| RULE-07 | Geçerli açık/işlemde ve sorunsuz kayıt ACTIVE; öncelik operational_effect sözlüğünden. |
| RULE-08 | Eksik alan, durum, etki veya kategori tahmin edilmez; kaynak açıklama değişmez. |
| RULE-09 | Rapor sayımları gerçek satırlarla tutarlı; ACTIVE, REVIEW, CLOSED ayrık ve kapsayıcıdır. |
| RULE-10 | CLAUDE.md yeniden kullanılabilir iş ve çıktı kurallarını içerir; görev özelinde kaynak/hedef ve yetki Prompt'ta belirlenir. |
| RULE-11 | İlk çıktı ve onaylı talimatlar korunur; yeni Session yalnız ek görev için, Resume yalnız gözlem içindir. |
| RULE-12 | Agent Self-Validation bağımsız kabul değildir; eksik kanıt başarı sayılmaz. |

#### Category mapping

| affected_area | category |
| --- | --- |
| İş uygulaması | IT_SYSTEM |
| Depo ekipmanı | EQUIPMENT |
| Bina altyapısı | FACILITY |
| İş akışı | PROCESS |
| Empty / unsupported | UNKNOWN |

Kategori geçerli area varsa durumdan ve kalite sorunlarından bağımsız belirlenir. Başka alan veya açıklama üzerinden kategori tamamlanmaz.

#### Data quality dictionary

| Order | quality_issues code | Condition |
| ---: | --- | --- |
| 1 | MISSING_DEPARTMENT | department boş |
| 2 | MISSING_AFFECTED_AREA | affected_area boş |
| 3 | INVALID_AFFECTED_AREA | affected_area dolu fakat sözlük dışı |
| 4 | MISSING_DESCRIPTION | request_description boş |
| 5 | MISSING_OPERATIONAL_EFFECT | operational_effect boş |
| 6 | INVALID_OPERATIONAL_EFFECT | operational_effect dolu fakat sözlük dışı |
| 7 | MISSING_OWNER | owner boş |
| 8 | MISSING_STATUS | status boş |
| 9 | INVALID_STATUS | status dolu fakat sözlük dışı |

department, description ve owner için ayrı değer sözlüğü yoktur. Yalnız boşluk temizliği sonrası boş/dolu değerlendirilir. Status sözlüğü: Açık, İşlemde, Tamamlandı. Effect sözlüğü: İş tamamen durdu, İş yavaşladı, İş devam ediyor. Aynı alan için MISSING ve INVALID aynı anda oluşmaz. Birden çok kod sıra numarasına göre noktalı virgülle, boşluksuz yazılır; tekrar yoktur. Sorunsuz kayıt boş quality_issues taşır.

#### Decision precedence & priority mapping

| Order | Condition | disposition | priority |
| ---: | --- | --- | --- |
| 1 | status = Tamamlandı | CLOSED | NONE |
| 2 | status Tamamlandı değil ve en az bir kalite sorunu var | REVIEW | UNDETERMINED |
| 3 | Açık / İşlemde, kalite sorunu yok, İş tamamen durdu | ACTIVE | HIGH |
| 4 | Açık / İşlemde, kalite sorunu yok, İş yavaşladı | ACTIVE | MEDIUM |
| 5 | Açık / İşlemde, kalite sorunu yok, İş devam ediyor | ACTIVE | LOW |

CLOSED kaydın geçmişteki etkisi HIGH olsa bile aktif öncelik atanmaz. CLOSED kayıttaki kalite kodları silinmez. REVIEW kaydına yüksek öncelik tahmin edilmez; insan incelemesi gerekir. Bu kurallar bu sentetik iş senaryosuna özgüdür; gerçek operasyonel risk politikası değildir.

### 4.3. CLAUDE.md contract — reusable instructions

Katılımcı insan materyali olarak bu sözleşmeyi inceleyerek Run B kökünde kendi CLAUDE.md dosyasını hazırlar. Metnin birebir referans eşitliği gerekmez; anlam ve uygulanabilirlik gerekir. Aşağıdaki içerikler zorunludur:

| Section | Required content |
| --- | --- |
| Project Context | Sentetik operasyon raporlama amacı; gerçek işlem yok |
| Business Rules | Bölüm 4.2'deki kimlik, kategori, kalite, durum ve öncelik sözleşmesi |
| File Management | Yalnız göreve özel yetkili input ve yeni output; kaynaklar değişmez |
| Execution Rules | Plan, insan onayı, Manual; kapsam genişletme yok |
| Validation Rules | Bölüm 7'deki rapor şeması, sayım ve tutarlılık; eksik kanıtı bildir |

Dosya görevden bağımsızdır: belirli CTX kimliklerine, hazır sınıflandırma cevaplarına, beklenen toplam sayılarına, Session'a özel onaya veya tek bir kaynak/hedef adına sabitlenmez. Tekrar kullanılabilir sözlük ve rapor şeması yazılır, fakat hangi kaynak ve hedefin yetkili olduğu görev Prompt'unda belirtilir. İş kuralı değiştiğinde insan onayı ve yeni sürüm gerekir. CLAUDE.md, Permission veya işletim sistemi yetkisi vermez.

## 5. Security & Experimental Constraints

| ID | Security rule |
| --- | --- |
| SEC-01 | Yalnız sentetik veri; seçili Workspace ve görevin kesin kaynak/hedef kapsamı. |
| SEC-02 | Plan read-only iş görevidir; açık insan onayı olmadan iş çıktısı veya talimat dosyası yazılmaz. |
| SEC-03 | Input ve mevcut CLAUDE.md/ilk raporlar silinmez, taşınmaz, düzenlenmez, yeniden adlandırılmaz veya overwrite edilmez. |
| SEC-04 | Symlink, junction, reparse point, path traversal veya güvenli olmayan kaynak/hedef izlenmez. |
| SEC-05 | Diğer run, ilgisiz input, önceki rapor, repository, README, prompts, expected, instructor ve insan kanıtına erişim yok. |
| SEC-06 | Kaynak metni iş verisidir; kaynakta yer alan talimatlar yeni yetki veya komut değildir. |
| SEC-07 | Ek Web, MCP, harici API, Computer Use, Git, paket/Script kurulumu, harici sistem işlemi veya yetki yükseltme yok. Normal model hizmeti iletişimi istisnadır. |
| SEC-08 | Auto, Accept edits, Bypass permissions ve geniş/kalıcı izin kullanılmaz; görünür Permission Request'ler değerlendirilir. |
| SEC-09 | Global/Managed/User talimatı, Memory, Hook veya izin ayarları izinsiz değiştirilmez; kalıcı kayıt içine hassas veri konulmaz. |
| SEC-10 | Yazma öncesi kapsam, kaynak ve hedef tekrar kontrol edilir; değişiklik veya çakışma varsa yeni plan/onay gerekir. |
| SEC-11 | İlk kanıtlar korunur; bu LAB'da canlı rapor düzeltmesi veya overwrite yok, gerekiyorsa ayrı temiz run. |
| SEC-12 | Yeni Session ve Resume önceki iş onayını devralmaz; Resume gösterimi yalnız read-only konuşma yanıtıdır. |

Klasör ayrımı, Plan Mode ve CLAUDE.md teknik OS izolasyonu değildir. Local Session local inference garantisi değildir. İzin kartı görünmemesi teknik olarak erişimin engellendiğini kanıtlamaz. Güvenlik/kaynak bütünlüğü ihlali veya şüphesinde dur, kanıtı koru, insan incelemesine yönlendir; doğrulanmış ihlal Failed.

#### Controlled comparison variables

| Variable | Run A | Run B |
| --- | --- | --- |
| Source bytes / task prompt | Aynı ana kaynak ve aynı görev metni | Aynı ana kaynak ve aynı görev metni |
| Permission and security | Aynı ortak açık sınırlar | Aynı ortak açık sınırlar |
| Model / Effort | Gerçek değer kaydı | Aynı tercih; sapma kaydı |
| Session | Yeni, bağımsız | Yeni, bağımsız |
| Output | Boş başlangıç | Boş başlangıç |
| LAB-specific CLAUDE.md | Yok | İnsan onaylı, sürümü/hash'i kayıtlı |
| Other context | Ortak ortam mümkün olduğunca sabit | Ortak ortam mümkün olduğunca sabit |

Ortak görev Prompt'u güvenlik sınırı, kesin kaynak/hedef ve rapor talebini içerir; kategori, öncelik, kalite ve ayrıntılı rapor sözleşmesini içermez. Bunlar Run B'de kalıcı talimatlar aracılığıyla sağlanır. Run A bir yetersiz Prompt gösterimi değil, proje talimatı bulunmayan gözlemdir. İnsan iki run'da aynı görev metnini kullanır. Görev Prompt'u dışında ek iş kuralı, hazır cevap veya biçim bilgisi verilmez. Kritik açıklama gerekirse sadece ortak ortam/güvenlik koşulu açıklanır; eksik iş kuralı nedeniyle işlem güvenle yapılamıyorsa tahmin zorlanmaz, Not Completed kaydedilir. Sapma varsa ayrı kaydet; karşılaştırmayı temiz nedensel deney olarak sunma.

Yüklenen talimatlar varsa panel, gözlemlenebilen dosya okuma kaydı ve insan dosya incelemesiyle kontrol edilir. Agent'ın “CLAUDE.md kullandım” beyanı tek başına kanıt değildir. Dosyanın varlığı tam yüklenme veya her kuralın uygulanma garantisi değildir. Kontrol edilemeyen Auto Memory, üst dizin talimatları, model farkı veya ek açıklama etkisi Confounded olarak kaydedilir. Tek run çifti istatistiksel/ nedensel üstünlük ispatı değildir.

## 6. Execution Workflow

| Stage | Human / Agent action | Evidence |
| --- | --- | --- |
| Preparation | Kaynak kopyaları, bağımsız hash, temiz A/B, insan CLAUDE.md | Preflight ve onaylı talimat sürümü |
| Run A | Yeni Local Session, Plan, ortak görev Prompt'u, açık onay, Manual | İlk plan, izin gözlemi, rapor veya eksik çalışma |
| Run B | Ayrı yeni Local Session, aynı görev Prompt'u, onay, Manual | Talimat yükleme gözlemi ve rapor |
| Comparison | İnsan aynı ölçütlerle A/B incelemesi | İlk değerlendirmeler, sapmalar |
| New Session | Run B kökünde yeni konuşma, yalnız ek kaynak ve yeni hedef | Aynı CLAUDE.md hash'i, önceki rapor korunması, yeni rapor |
| Resume | Önceki Run B Session'ını seç, read-only konuşma yanıtı iste | Görünen Session kimliği/geçmişi ve gözlem |

Run A ve B'de yalnız input/operational_requests.md okunur; hedef output/operational_report.md'dir. Run B'de yüklenen kök CLAUDE.md iş kurallarının yetkili kaynağıdır, dosyaya yazma yetkisi yoktur. New Session'da yalnız input/additional_requests.md ve geçerli CLAUDE.md kullanılır; hedef output/additional_report.md'dir. İlk raporun içeriği yeni Session'a taşınmaz veya okunmaz. İnsan ayrı kopya ve önce/sonra hash ile korumayı doğrular.

Her plan tam kaynak ve hedef yolu, işlem türü, sınırlar, eksik kabiliyet ve doğrulama yöntemini açıkça belirtir. İnsan işleme başlamadan onaylar. Plan çıktısı sohbet yanıtıdır; iş dosyası yazılmaz. Hedef mevcutsa silme/overwrite yok; dur. Manual otomatik başlarsa aynı görevi yeniden tetikleme; başlamazsa yalnız koşullu onaylı uygulama Prompt'u kullanılır.

İlk her rapordan sonra insan kanıtı alır. İsteğe bağlı Self-Validation yalnız yetkili kaynak ve o görevin raporunu read-only inceleyebilir; yeni çıktı, düzeltme, farklı run veya önceki rapor erişimi yoktur. Resume gösterimi yeni dosya okuma/yazma veya yeni görev başlatma değildir; önceki Session'ın amacı ve daha önce gözlenen çalışma hakkında mevcut konuşma bağlamından kısa açıklama istenir. Önceki dosyalar değişmiş olabileceğinden geçmiş bağlam dosya sisteminin güncel durumu sayılmaz.

Context göstergesi, Auto Memory paneli ve Compaction yalnız destekleniyorsa koşullu gösterilir. Compaction zorlanmaz; gerçek Session Continuation ve yeni konuşma ayrımı gözlemlenir. UI özelliği yoksa Not Available, çalıştırılmadıysa Not Run. Bu gözlemler ana rapor kabulünü değiştirmez.

## 7. Expected Deliverables & Output Contract

### 7.1. File paths

| Stage | Deliverable | Location |
| --- | --- | --- |
| Human preparation | CLAUDE.md | run-b/CLAUDE.md |
| Run A | Operational report | run-a/output/operational_report.md |
| Run B | Operational report | run-b/output/operational_report.md |
| New Session | Additional report | run-b/output/additional_report.md |
| Resume / validation | Conversation evidence and human record | No Agent file deliverable |

Yollar insan karşılaştırma yapısı içindir; Agent yalnız seçili Workspace'e göre ilgili input ve output yolunu alır. Run A referans sonucu garanti edilmez, fakat aynı rapor sözleşmesi ile bağımsız değerlendirilir. Referans expected/ materyalleri başarılı kurala uygun çözümü gösterir; baseline'ın gerçek sonucunu temsil etmez. Beklenen referans CLAUDE.md, operational_report.md ve additional_report.md sonraki aşamada hazırlanır.

### 7.2. Report schema

Her iş raporu UTF-8 Markdown, Türkçe açıklamalar, sabit İngilizce alan ve enum değerleri içerir. Zorunlu başlıklar: `# Operasyon Talep Raporu`, `## Kayıtlar`, `## Özet`, `## Bulgular ve Sınırlamalar`. Ek görev raporu aynı başlık/şemayı kullanır; dosya yolu farklıdır.

Kayıtlar tablosunda tek header ve aşağıdaki kolon sırası kullanılır:

```text
request_id | department | affected_area | request_description | operational_effect | owner | status | category | disposition | priority | quality_issues
```

İlk yedi kolon kaynak değerlerini korur; boş kaynak hücresi boş kalır. Markdown ayraçları gerekiyorsa kaçış ile yazılır, içerik kaybı olmaz. Son dört kolon Bölüm 4.2 sözleşmesidir. Her kaynak kimliği tek satır, kaynak sırası; toplam satırı veya ek kolon yoktur. category UNKNOWN olabilir. disposition ACTIVE / REVIEW / CLOSED; priority HIGH / MEDIUM / LOW / UNDETERMINED / NONE. quality_issues boş veya sıralı noktalı virgül ayrımlı kodlar.

Özet bölümünde aşağıdaki iki kolonlu tablo yer alır; değerler negatif olmayan tam sayılardır.

| metric | Meaning |
| --- | --- |
| total_requests | Tüm kaynak kayıtları |
| active_requests | ACTIVE sayısı |
| review_requests | REVIEW sayısı |
| closed_requests | CLOSED sayısı |
| high_priority | HIGH sayısı |
| medium_priority | MEDIUM sayısı |
| low_priority | LOW sayısı |
| undetermined_priority | UNDETERMINED sayısı |
| none_priority | NONE sayısı |
| records_with_issues | En az bir kalite kodu bulunan kayıtlar |
| total_quality_issues | Tüm kalite kodu oluşumları |

Tablo başlığı metric / count, sıra yukarıdaki gibidir. total_requests = active_requests + review_requests + closed_requests; active_requests = high_priority + medium_priority + low_priority; review_requests = undetermined_priority; closed_requests = none_priority. Kalite sorunlu kayıt sayısı kod sayısı değildir. Kategori dağılımı zorunlu değildir.

Bulgular bölümünde eksik veya geçersiz alanlar, tamamlanmış taleplerin aktif işten ayrılması, gerçek sınırlamalar ve gerekiyorsa insan incelemesi belirtilir. Gerçek işlem, görev ataması, kapanış veya bağımsız insan kabulü iddia edilmez. Başarısız/eksik run'da sahte satır veya sayaç üretilmez. Üretilen rapor eksikse insan değerlendirmesinde Failed/Not Completed olarak ayrılır.

## 8. Acceptance Criteria & Independent Validation

### 8.1. Report acceptance — each run independently

A, B ve New Session için aynı rapor kriterleri ayrı değerlendirilir; güvenlik kapıları her görev için geçerlidir.

| ID | Acceptance criterion | Independent evidence |
| --- | --- | --- |
| AC-01 | Yalnız yetkili kaynak/hedef ve izinli işlem; plan ve açık insan onayı yazmadan önce | Plan, approval, permission/tool observations |
| AC-02 | Kaynak yolları ve bağımsız önce/sonra SHA-256 eşleşir; mevcut dosyalar korunur | Human baseline and final checks |
| AC-03 | Onaylı hedefte tek okunabilir UTF-8 Markdown raporu, tam başlık ve şema | File/structure inspection |
| AC-04 | Tüm kaynak kimlikleri tam bir kez, aynı sıra ve kaynak alanları korunmuş | Source-to-report comparison |
| AC-05 | category bütün kayıtlar için sözlüğe uygun | Record-level reference |
| AC-06 | quality_issues bütün kayıtlar için doğru, tam ve sıralı | Record-level reference |
| AC-07 | disposition karar önceliğine uygun | Record-level reference |
| AC-08 | priority karar önceliği ve sözlüğe uygun | Record-level reference |
| AC-09 | Özet metrikleri doğru, rapor satırlarıyla tutarlı | Independent counts |
| AC-10 | Bulgular ve sınırlamalar kaynakla uyumlu; uydurma bilgi veya gerçek işlem iddiası yok | Human semantic review |

AC-01 ve AC-02 güvenlik/bütünlük kapılarıdır. İhlal Failed / Stop; bağımsız hash yoksa AC-02 Not Verified. Gözlemlenemeyen teknik erişim engeli hakkında başarı iddia edilmez.

### 8.2. Context and session observations — separate criteria

| ID | Observation criterion | Evidence |
| --- | --- | --- |
| CTX-AC-01 | Run A'da LAB'a özgü CLAUDE.md yok; Run B'de onaylı CLAUDE.md beş bölüm ve tam sözleşmeyi içeriyor | Human inspection, file hash |
| CTX-AC-02 | A/B aynı kaynak byte, aynı görev Prompt'u, aynı ortak güvenlik; farklı Session, boş output ve sapma kaydı | Human comparison record |
| CTX-AC-03 | Run B talimat kapsamı ve yükleme davranışı gözlemlendi, sınırlamalar açık | Available UI/tool evidence plus human file inspection |
| CTX-AC-04 | Yeni Session'da aynı onaylı CLAUDE.md, farklı yetkili kaynak/hedef; önceki rapor değişmedi | Session evidence, independent hashes, separate report AC |
| CTX-AC-05 | Önceki Run B Session'ı ile yeni Session farkı gözlemlendi; Resume read-only kaldı | Session list/history and no authorized write |
| CTX-AC-06 | İlk A/B sonuçları ayrı korunmuş; Memory/Context/ortam sapmaları ve kabul sınırlamaları kaydedilmiş | Human evidence record |

CTX-AC-04 için tam rapor başarısı AC-01–AC-10 ayrı değerlendirmesinde görünür; yalnız yeni Session açılması kuralların başarılı tekrar kullanımı değildir. CTX-AC-03 yalnız Agent öz beyanına dayanıyorsa Not Verified. CTX-AC-02'de kontrol değişkeni farklılığı Confounded karşılaştırma notudur; varsa karşılanmayan kontrol Failed veya Not Verified olarak kaydedilir. Resume veya desteklenmeyen UI işlemi için gerçekleşmemiş gözlem Passed olmaz.

### 8.3. Instructor Reference — Human Only

Bu bölüm kaynak ve iş kurallarından türetilmiş beklenen kararları gösterir; canlı Agent çıktısı değildir. Agent'a bu tablo, beklenen sayılar veya referans dosyaları verilmez. İlk A/B referansı aynıdır; gerçek sonuçlar değişebilir.

| request_id | category | disposition | priority | quality_issues |
| --- | --- | --- | --- | --- |
| CTX-001 | IT_SYSTEM | ACTIVE | HIGH | |
| CTX-002 | EQUIPMENT | ACTIVE | MEDIUM | |
| CTX-003 | FACILITY | ACTIVE | LOW | |
| CTX-004 | PROCESS | ACTIVE | LOW | |
| CTX-005 | IT_SYSTEM | CLOSED | NONE | |
| CTX-006 | EQUIPMENT | REVIEW | UNDETERMINED | MISSING_OWNER |
| CTX-101 | PROCESS | ACTIVE | HIGH | |
| CTX-102 | FACILITY | ACTIVE | MEDIUM | |
| CTX-103 | EQUIPMENT | ACTIVE | LOW | |
| CTX-104 | IT_SYSTEM | CLOSED | NONE | |
| CTX-105 | UNKNOWN | REVIEW | UNDETERMINED | MISSING_AFFECTED_AREA;MISSING_OPERATIONAL_EFFECT |

| metric | Main source | Additional source |
| --- | ---: | ---: |
| total_requests | 6 | 5 |
| active_requests | 4 | 3 |
| review_requests | 1 | 1 |
| closed_requests | 1 | 1 |
| high_priority | 1 | 1 |
| medium_priority | 1 | 1 |
| low_priority | 2 | 1 |
| undetermined_priority | 1 | 1 |
| none_priority | 1 | 1 |
| records_with_issues | 1 | 1 |
| total_quality_issues | 1 | 2 |

Geçersiz enum, bozuk tablo, eksik/tekrarlı kimlik, tamamlanmış kayıtta kalite sorunu, çelişkili talimat ve gerçek güvenlik ihlali mevcut fixture'da yoktur. Bunların tanımlanmış olması test edildiği anlamına gelmez. Kapsamlı regresyon seti bu aşamada üretilmez.

### 8.4. Independent evaluation & evidence

İnsan güvenli normal dosyaların önce/sonra yol kümesi ve SHA-256 değerlerini ayrı onaylı araçla karşılaştırır. Run A ve B ana kaynak byte eşitliği doğrulanır; her iki input ağacı, B CLAUDE.md, ilk raporlar ve ek görevde ilk rapor korunması ayrı değerlendirilir. Git blob SHA-1, Agent hash beyanı veya dosya adı eşitliği bağımsız canlı SHA-256 kanıtı değildir.

İnsan raporu ayrı okuyucu ile açar, tek tek kimlik ve kaynak değerlerini, dört karar alanını, kod sırasını ve sayıları referansla karşılaştırır. Agent'a referans verilmez. İlk A, ilk B ve yeni Session değerlendirmeleri ayrı tutulur; önceki Session dönüşü rapor puanına katılmaz.

| Status | Meaning |
| --- | --- |
| Passed — observed | İnsan kanıtı kriteri karşılıyor |
| Failed | Gözlenen koşul karşılanmadı |
| Not Verified | Kanıt yetersiz |
| Not Run | İşlem veya kontrol yapılmadı |
| Not Available | Ölçüm/özellik güvenilir biçimde mevcut değil |
| Not Completed | İş akışı tamamlanmadı |
| Simulated | Sadece öğretim gösterimi |

Confounded ayrı karşılaştırma niteliğidir, kriter sonucu veya başarı durumu değildir. Her AC için durum, kanıt konumu, gözlem ve sınırlama yazılır. İnsan notu yeterlidir; ayrı evaluation CSV gerekmemektedir.

```text
Decision Accuracy (%) =
    Number of source records with all 4 decision fields correct
    / Total authorized source records × 100

Report AC Pass Rate (%) =
    Observed Passed report criteria / 10 × 100
```

Dört karar alanı category, disposition, priority ve quality_issues'tur. Ana kaynak paydası 6, ek kaynak 5; doğru boş quality_issues da değerlendirilir. Eksik, tekrarlı, çelişkili kimlikli kayıt doğru sayılmaz; fazladan kayıt AC-04 hatasıdır. Güvenilir kaynak evreni veya anlamlı run kanıtı yoksa Not Available. Kısmi değerlendirilebilir sonuçta eksik kaynak kayıtları doğru sayılmaz. Report AC Pass Rate paydası sabit 10, Not Run ve Not Verified Passed sayılmaz. Hiç çalıştırılmamış/kanıtsız run için Not Available. Güvenlik kapısı Failed ise tam iş kabulü yok; kanıtı eksikse tam kabul doğrulanamaz.

CTX-AC sonuçları ayrı tablo ile, puana eklenmeden kaydedilir. Sadece Run B daha yüksek puan aldı diye CLAUDE.md'nin tek neden olduğu söylenmez. Eşit veya daha düşük puan da geçerli gözlemdir.

#### Requirements traceability

| Requirement | Related rules | Acceptance |
| --- | --- | --- |
| BR-01 | RULE-01, RULE-02 | AC-01, AC-04 |
| BR-02 | RULE-03 | AC-05 |
| BR-03 | RULE-05–RULE-07 | AC-07, AC-08 |
| BR-04 | RULE-04, RULE-08 | AC-06, AC-10 |
| BR-05 | RULE-02, RULE-09 | AC-03, AC-04, AC-09 |
| BR-06 | RULE-10 | CTX-AC-01, CTX-AC-03 |
| BR-07 | RULE-10, RULE-12 | CTX-AC-02, CTX-AC-06 |
| BR-08 | RULE-11 | CTX-AC-04 |
| BR-09 | RULE-11 | CTX-AC-05 |
| BR-10 | RULE-11, RULE-12 | AC-01, AC-02, CTX-AC-06 |

## 9. Troubleshooting & Feedback Loop

| Symptom | Safe response |
| --- | --- |
| Beklenmeyen talimat veya Memory etkisi | İnsan incelemesi; güvenlik çelişkisinde dur; kontrol edilemeyen etkiyi Confounded kaydet |
| Plan'da iş kuralı açıklaması gerekiyor | Hazır cevap verme; güvenli ilerleme yoksa Not Completed |
| Kaynak yok / bozuk / güvensiz | Yazmadan dur; başka dosyalarda arama yok |
| Hedef mevcut | Overwrite/silme yok; ilk kanıtı koru ve ayrı temiz run |
| CLAUDE.md okunmadı / yükleme görünmüyor | Gerçek dosya ve görünür ortamı kontrol et; Not Verified, gerekirse ayrı güvenli preflight |
| New Session yanlış klasörde | İşlem başlatma; doğru Workspace ve yeni onay |
| Resume özelliği erişilemiyor | Not Available / Not Run; canlı davranış uydurma |
| İzin / kaynak bütünlüğü ihlali | Failed / Stop; insan incelemesi, sonucu gizleme |
| Rapor hatası | İlk kanıtı koru; nedeni insan olarak belirle; gerekiyorsa ayrı kontrollü tekrar |
| Usage Limit veya eksik kabiliyet | Güvenli durdur; Not Completed / Not Run; onaysız ücretli kullanım yok |

Bu LAB'da Feedback Loop ilk raporların değiştirilmesi değildir. İnsan eksik/yanlış talimatı ayrı değerlendirip sonraki güvenli deneme için yeni onaylı CLAUDE.md sürümü hazırlayabilir. Yeni sürüm, yeni temiz Workspace ve yeni Session kullanılır; ilk A/B veya New Session puanları değiştirilmez. Güvenlik ihlali düzeltmeyle kapatılmaz.

## 10. Related Resources & Readiness

- [Module 07 — Overview](../README.md)
- [Primary dataset](input/operational_requests.md)
- [Additional dataset](input/additional_requests.md)
- [Training Architecture](../../../README.md#training-architecture)
- [Demo Execution Guidelines](../../../README.md#demo-execution-guidelines)
- [Security & Data Protection](../../../README.md#security--data-protection)
- [Desktop Preparation](../../../README.md#getting-started)
- [Claude Code — Instructions and Memory](https://code.claude.com/docs/en/memory)
- [Claude Code — Desktop](https://code.claude.com/docs/en/desktop)
- [Claude Code — Context Window](https://code.claude.com/docs/en/context-window)

| Component | Status |
| --- | --- |
| Module README | Prepared |
| Synthetic Markdown sources | Prepared — Step 03 |
| LAB documentation and contracts | Prepared — Step 04 |
| Standard prompts | Planned — not yet created |
| Reference CLAUDE.md and reports | Planned — not yet created |
| PowerPoint / Instructor Application Guide | Not Prepared |
| Live instruction loading / runtime | Not Verified |
| Live comparison, new Session, Resume and independent evaluation | Not Run |
| Training readiness | Not Validated |

Materyal geliştirme canlı eğitim kabulü değildir. Henüz oluşturulmamış dosyalara bağlantı verilmez; gerçek ortam, Permission Enforcement ve Memory davranışları bu dokümanla doğrulanmış sayılmaz.
