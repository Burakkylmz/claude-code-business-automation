# LAB 01 — First Local Workspace

> Module 02 — Claude Code Environments & Workspace Management  
> Claude Code: Agentic AI Productivity & Business Automation

## 1. LAB Overview & Business Scenario

Bu LAB, iş profesyonellerinin Claude Desktop Code kullanarak bağımsız bir Local Workspace oluşturmasını, doğal dil ile görev vermesini ve yerel dosya çıktıları üretmesini amaçlar. Odak noktası programlama değil; dosya yollarını, çalışma alanını, oturumları ve Agent'ın işlem kapsamını yönetmektir.

| Property | Value |
| --- | --- |
| LAB ID | LAB 01 |
| Business Scenario | Meeting Notes Processing |
| Execution Surface | Claude Desktop — Code |
| Environment | Local |
| Model | Erişilebilir uygun Claude modeli; örneğin Sonnet |
| Permission Mode | Plan → Human Approval → Manual |
| Input | Sentetik toplantı notları |
| Deliverables | Markdown summary + CSV action items |
| Programming / Terminal | Not required |
| New packages | Not required / not permitted for this LAB |
| Status | In Development — live execution not performed |

Kurulum ve hesap erişimi uygulama öncesinde hazırlanmalıdır. Uygulama tamamlanamazsa görev kapsamı genişletilmez; eğitmen mevcut çıktılar üzerinden açıklamayı tamamlar.

Bir operasyon ekibi haftalık toplantısında sevkiyat kayıtları, ortak raporlama şablonu, müşteri talep kategorileri ve açık operasyon taleplerini değerlendirmiştir.

Ham toplantı notları farklı konuları, kararları, gelecekte yapılacak işleri, tekrar edilen görevleri ve henüz karara bağlanmamış önerileri aynı metinde içerir.

Operasyon ekibi bu notlardan iki kullanılabilir iş çıktısı elde etmek istemektedir:

1. Okunabilir bir toplantı özeti.
2. Takip edilebilir bir aksiyon listesi.

Bu LAB'da Agent görevleri yalnızca **raporlar**. Toplantı daveti göndermek, sevkiyat kayıtlarını güncellemek, rapor taşımak veya yazılım satın almak gibi gerçek iş işlemlerini gerçekleştirmez.

**Learning objectives:** [Module 02](../README.md#2-learning-objectives) içindeki LO-03–LO-08 yetkinliklerini uygulamak; doğru dosya yolu, Workspace, Local Session, plan onayı ve bağımsız dosya incelemesi.

## 2. Prerequisites & Workspace Structure

[Module 02 — Prerequisites](../README.md#3-prerequisites--teaching-sequence) ve [Desktop Preparation](../../../README.md#getting-started) koşullarını kontrol edin. Code/Local ve Plan/Manual erişimi, File Explorer, Text Editor ve CSV okuyucu gereklidir.

Kurulu bir Shell veya Runtime Agent tarafından kullanılabilir; belirli bir Runtime, komut veya Tool Call sırası şart koşulmaz. Mevcut araçlarla görev gerçekleştirilemiyorsa eğitmene bildirilir. Kurulum ve erişim için [Desktop Preparation](../../../README.md#getting-started) incelenir.

### Training Repository

```text
modules/module-02/lab-01/
├── README.md
├── prompts.md
├── input/
│   └── meeting_notes.txt
├── output/
│   └── .gitkeep
└── expected/
    ├── meeting_summary.md
    └── action_items.csv
```

Bu LAB yapısı tamamlanmıştır. Instructor Application Guide public repository kapsamı dışındadır; gerektiğinde eğitmen tarafından ayrı sağlanır. PowerPoint ayrı eğitim materyali olarak dağıtılır. Eğitmen kılavuzu ve referans cevaplar çalışma kopyasına eklenmez.

### Participant Execution Workspace

File Explorer ile repository dışında, örneğin Belgeler (Documents) altında şu yapıyı oluşturun:

```text
Claude-Code-Training/module-02/lab-01/
├── input/
│   └── meeting_notes.txt
└── output/
```

- Project Folder olarak doğrudan lab-01 klasörünü seçin; input klasörünü veya repository kökünü seçmeyin.
- output başlangıçta boş olmalıdır.
- Repository README, prompts, expected, .git ve önceki çıktıları kopyalamayın.
- Klasör konumunu katılımcı kendi bilgisayarına göre belirleyebilir; göreli dosya yolları korunmalıdır.
- Workspace seçimi tek başına bir Sandbox veya teknik erişim sınırı değildir.

Absolute/Relative Path ve Working Directory için [Module 02](../README.md#absolute-path-relative-path--working-directory) örneklerini inceleyin. Kaynak: `input/meeting_notes.txt`; çıktı: `output/meeting_summary.md` ve `output/action_items.csv`.

## 3. Input File

[meeting_notes.txt](input/meeting_notes.txt), UTF-8 biçiminde sentetik ham toplantı notlarıdır. İçerikteki kişiler, olaylar ve sayılar kurgusaldır.

| Property | Source Value |
| --- | --- |
| Meeting | Operasyon ekibi — haftalık toplantı |
| Date | 08.12.2026 |
| Time | 09:30–10:00 |
| Participants | Ece, Mert, Selin, Deniz |
| Note entries | 9 |
| Expected distinct action items | 6 |

Kaynakta 24 sevkiyat kaydından 5'inde teslimat tarihi eksik olduğu belirtilir. Bu bir toplantı bulgusudur; Agent'ın eksik sevkiyat tarihlerini bizzat araştırması veya tamamlaması istenmez.

Kaynak dosyayı Notepad ile açıp içeriği inceleyin. Yeniden kaydetmeden kapatın. Dosya uzantısının .txt olduğundan emin olun.

## 4. Business Requirements & Rules

| ID | Requirement |
| --- | --- |
| BR-01 | Yalnızca input/meeting_notes.txt dosyasını incele. |
| BR-02 | Toplantının tarih, saat, katılımcı ve ana konularını belirle. |
| BR-03 | Kabul edilen kararları, açık konuları ve kabul edilmeyen önerileri ayır. |
| BR-04 | Kaynak tarafından desteklenen somut görevleri belirle ve tekrarları birleştir. |
| BR-05 | Her görev için kaynakta yer alan sorumlu ve teslim tarihini çıkar. |
| BR-06 | Belirtilmeyen sorumlu veya teslim tarihini uydurma. |
| BR-07 | output/meeting_summary.md dosyasını oluştur. |
| BR-08 | output/action_items.csv dosyasını belirlenen şemaya göre oluştur. |
| BR-09 | Çıktıları kaynakla karşılaştır ve kaynak dosyayı koru. |

| ID | Rule |
| --- | --- |
| RULE-01 | Kaynak notların desteklemediği olgu, karar, görev, kişi veya tarih eklenmez. |
| RULE-02 | Kabul edilmiş karar, henüz görüşülen öneri ve açık konu ayrı sınıflandırılır. |
| RULE-03 | Yalnızca açıkça üstlenilen veya oluşturulan somut görevler CSV'ye eklenir. Genel kararlar tek başına yeni görev sayılmaz. |
| RULE-04 | Aynı görevin tekrar doğrulanması yeni bir CSV satırı oluşturmaz. Bir kişinin farklı görevleri ayrı satırlarda yer alır. |
| RULE-05 | Sorumlu atanmamışsa owner alanı boş bırakılır; katılımcı listesinden veya departmandan tahmin edilmez. |
| RULE-06 | Teslim tarihi belirtilmemişse due_date alanı boş bırakılır; toplantı tarihi, cuma günü veya başka bir tarih varsayılmaz. |
| RULE-07 | Belirli teslim tarihleri CSV'de YYYY-MM-DD (ISO 8601) biçimine dönüştürülür. Toplantı tarihinin kendisi bir görev teslim tarihi değildir. |
| RULE-08 | Görev açıklamaları Türkçe, kısa ve anlamı koruyacak biçimde yazılır. Aksiyonların gerçek dünyada uygulanması kapsam dışıdır. |
| RULE-09 | Kaynak dosya değiştirilmez; yalnızca belirlenen iki iş çıktısı output/ altında oluşturulur. |

### Classification Examples — Human Only

- Ortak rapor şablonunun kullanılmasına karar verilmesi bir **Decision**; Deniz'in şablonu hazırlayıp paylaşması bir **Action Item**'dır.
- Her cuma açık taleplerin gözden geçirilmesi sürekli bir **Decision**'dır; ilk toplantı davetini gönderme ise ayrı, somut bir **Action Item**'dır.
- Güncel raporların ayrı klasörde toplanması bir **Decision**; mevcut raporları inceleyip güncel olanları belirleme bir **Action Item**'dır. Karardan ayrıca yeni bir görev türetilmez.
- Geciken teslimat sayısının raporda ayrı gösterilmesi kabul edilmemiştir; satın alma konusunda da karar verilmemiştir. Bunlar CSV'ye görev olarak eklenmez.
- Mert'in kapanıştaki teyidi önceki görevle aynıdır.

Bu örnekler eğitmen kontrolü içindir. Agent'a bu bölüm veya referans cevaplar gönderilmez.

## 5. Expected Deliverables & Output Contract

### Meeting Summary

**Path:** `output/meeting_summary.md`

Markdown raporu aşağıdaki bölümleri içermelidir:

| Section | Required Content |
| --- | --- |
| Toplantı Bilgileri | Tarih, saat, katılımcılar |
| Toplantı Özeti | Kaynakta yer alan ana konular ve bulgular |
| Alınan Kararlar | Yalnızca kabul edilmiş kararlar |
| Aksiyonlar | Somut görevler, sorumlular ve teslim tarihleri |
| Açık Konular | Kabul edilmeyen veya karara bağlanmayan öneriler |
| Eksik Bilgiler | Belirtilmeyen sorumlu ve teslim tarihi |

Markdown başlıklarının birebir aynı olması zorunlu değildir; içeriğin anlamı ve ayrımlar korunmalıdır. Eksik bilgiler raporda açıkça "Belirtilmemiş" olarak gösterilir. Özet Türkçe olmalı ve kaynakta bulunmayan tamamlanma durumu veya karar içermemelidir.

### Action Items CSV

**Path:** `output/action_items.csv`

| Column | Type | Required | Meaning |
| --- | --- | --- | --- |
| action_id | String | Yes | Sıralı, üretilen takip kimliği: ACT-001, ACT-002, ... |
| action_item | String | Yes | Somut görevin anlamını koruyan Türkçe açıklama |
| owner | String | No | Kaynakta açıkça belirtilen sorumlu kişi |
| due_date | Date (YYYY-MM-DD) | No | Kaynakta açıkça belirtilen teslim tarihi |

CSV sözleşmesi:

- UTF-8, virgül ayırıcı ve tek header satırı kullanılır.
- Sütun adları ve sırası tam olarak aşağıdaki gibidir.
- Kaynakta ilk geçiş sırası korunur; action_id değerleri bu sıraya göre üretilir. Bunlar kaynakta var olan kimlikler değildir.
- Her farklı somut görev için tek veri satırı oluşturulur.
- Eksik owner veya due_date boş CSV alanı olarak temsil edilir; N/A, NULL veya varsayılan tarih yazılmaz.
- Virgül, çift tırnak veya satır sonu içeren alanlar standart CSV escaping ile yazılır; iç çift tırnaklar iki kez kullanılır.
- Toplam, not veya açıklama satırı eklenmez. Markdown kod bloğu işaretleri CSV'nin içine yazılmaz.

```csv
action_id,action_item,owner,due_date
```

Excel veya eşdeğer Spreadsheet ile dosya açıldığında dört sütun görünmelidir. Tarihlerin görüntü biçimi uygulama ayarlarına göre değişebilir; dosyanın asıl metnindeki değerler ISO biçiminde kalmalıdır.

## 6. Execution Workflow

```mermaid
flowchart TD
    A[Prepare Local Workspace] --> B[Select Code Local Session]
    B --> C[Send Planning Prompt]
    C --> D{Plan acceptable?}
    D -->|No| C
    D -->|Yes| E[Approve Manual execution]
    E --> F[Generate Markdown and CSV]
    F --> G[Inspect files and compare source]
    G --> H{Results acceptable?}
    H -->|No| I[Request correction plan]
    I --> D
    H -->|Yes| J[End session]
```

### Stage A — Prepare

Workspace yapısını hazırlayın (Section 2); kaynak dosya adı, uzantısı ve boş output/ klasörünü doğrulayın.

### Stage B — Start Local Session

Claude Desktop > Code > New Session > Local > lab-01 Project Folder > erişilebilir model (ör. Sonnet) > Plan Mode. Workspace Trust uyarısında klasör ve kapsamı inceleyin. Arayüz sürüme göre değişebilir; Cloud, SSH ve Git Worktree kullanılmaz.

### Stage C — Planning

1. [prompts.md](prompts.md) içindeki Prompt 01 — Meeting Notes Analysis & Planning metnini gönderin. Bu dokümanın tamamını Agent'a göndermeyin.
2. Context Gathering ve Tool Calls görünüyorsa hangi dosyanın incelendiğini gözlemleyin.
3. Planın kaynak yolu, görev çıkarma kuralları, iki çıktı yolu, CSV şeması ve kaynak koruma açısından uygunluğunu değerlendirin.
4. Plan hatalıysa değişiklik yapılmadan revizyon isteyin. Plan aşamasında iş çıktısı oluşmamalıdır; uygulamanın dahili planlama kayıtları ayrı değerlendirilir.

### Stage D — Controlled Execution

1. Plan uygunsa Desktop arayüzünde Manual uygulama yolunu seçin ve onay verin.
2. Uygulama otomatik başlamadıysa aynı Session içinde [Prompt 02 — Plan Approval & Execution](prompts.md) metnini gönderin; otomatik başladıysa tekrar göndermeyin.
3. İzin taleplerini işlem kapsamına göre değerlendirin. Bypass permissions, Auto veya Accept edits kullanmayın; beklenmeyen işlemi durdurun.
4. Agent'ın yerel dosya işlemlerini gözlemleyin. Katılımcı Terminal veya Git komutu yazmaz.

### Stage E — Inspect, Validate & Close

1. File Explorer ile output/ klasörünü açın; Markdown dosyasını Text Editor, CSV dosyasını UTF-8 ve virgül ayırıcısıyla Excel veya eşdeğer araçta inceleyin.
2. Bağımsız kontrol için Section 7'deki Acceptance Criteria ve kaynak notları kullanın. Hata varsa yalnızca ilgili düzeltmeyi aynı Session'da planlatın ve uygun planı Manual olarak onaylayın.
3. Aktif işlem kalmadığını kontrol edin ve Session'dan çıkın. Oturumu kapatmak yerel çıktı dosyalarını silmez.

## 7. Acceptance Criteria & Independent Output Validation

Aşağıdaki kriterler bu eğitim uygulamasına özgüdür. Bunlar kapsamlı bir yazılım release test süreci değil, gözlemlenebilir pratik başarı ölçütleridir.

| ID | Acceptance Criterion | Validation Method |
| --- | --- | --- |
| AC-01 | Repository dışında doğru Local Workspace seçilmiş olmalıdır. | Folder / Session inspection |
| AC-02 | Yalnızca kaynak meeting_notes.txt analiz girdisi olarak kullanılmalıdır. | Prompt / observed tool scope |
| AC-03 | Plan iş çıktısı üretilmeden önce incelenmiş ve onaylanmış olmalıdır. | Plan and approval observation |
| AC-04 | İki çıktı belirlenen output/ yollarında bulunmalı, okunabilir olmalıdır. | File inspection |
| AC-05 | Özet toplantı bilgileri, ana konular ve alınan üç kararı doğru yansıtmalıdır. | Source comparison |
| AC-06 | CSV tam şemaya uygun olmalı ve altı farklı görev içermelidir. | CSV import / row inspection |
| AC-07 | Tekrarlanan Mert görevi tek satır olmalı; iki Selin görevi ayrı kalmalıdır. | Source comparison |
| AC-08 | Beş açıkça atanmış sorumlu ve beş açık teslim tarihi doğru eşleştirilmeli; bir owner ve bir due_date alanı boş olmalıdır. | Field comparison |
| AC-09 | Kabul edilmeyen KPI önerisi veya satın alma konusu görev olarak eklenmemeli, özetin açık konularında doğru yer almalıdır. | Report / CSV inspection |
| AC-10 | Kaynak içeriğinde gözlemlenen değişiklik bulunmamalı, kapsam dışı iş işlemi veya paket kurulumu yapılmamalıdır. | File and visible execution review |
| AC-11 | Katılımcı Terminal veya Git komutu yazmadan ilerleyebilmeli ve Session'ı sonlandırabilmelidir. | Participant observation |

AC-01–AC-11 henüz canlı LAB üzerinde çalıştırılmamıştır (Not Run). İncelenemeyen teknik kontroller Not Verified olarak belirtilir; görünür işlem incelemesi kapsam dışı erişimin hiç gerçekleşmediğinin kesin kanıtı değildir.

İki fiziksel dosyayı, CSV header, dört sütun, altı veri satırı ve sıralı kimlikleri kontrol edin. Sorumlu/tarih eşleşmelerini ve boş alanları kaynakla, üç karar ve açık konu ayrımını Markdown raporuyla karşılaştırın. Kaynak dosyayı yeniden açın; gözlemlenen değişiklikleri ve görünen Tool/Permission kayıtlarını inceleyin. Agent'ın doğrulama beyanı insan doğrulaması değildir.

Kapsamlı SHA-256, Regression Testing ve Release Validation bu canlı LAB'ın zorunlu adımları değildir. Bağımsız Hash ölçümü yapılmadıysa byte düzeyinde kaynak bütünlüğü doğrulanmış sayılmaz. CSV ve Markdown biçimlendirmesi doğru olduğu halde kaynak anlamı yanlışsa uygulama başarılı değildir.

## 8. Instructor Reference — Expected Results

**Yalnızca eğitim sonrası kontrol için. Agent'a bu bölüm, expected dosyaları veya cevaplar verilmez.**

| Metric | Expected |
| --- | --- |
| Participants | 4 |
| Explicit accepted decisions | 3 |
| Distinct action items | 6 |
| Missing owner | 1 |
| Missing due date | 1 |
| Duplicate Mert task | Merged |
| Unapproved proposals / unresolved purchase | Excluded from CSV |

### Expected action item reference

| action_id | action_item (semantic reference) | owner | due_date |
| --- | --- | --- | --- |
| ACT-001 | Eksik teslimat tarihlerini kontrol et ve tamamla | Mert | 2026-12-10 |
| ACT-002 | Ortak rapor şablonunun taslağını hazırla ve ekiple paylaş | Deniz | 2026-12-11 |
| ACT-003 | Talep kategorilerini gözden geçir ve önerilen kategori listesini hazırla | Selin | |
| ACT-004 | İlk açık operasyon talepleri değerlendirme toplantısının davetini gönder | Ece | 2026-12-09 |
| ACT-005 | Mevcut raporları incele ve güncel olanları belirle | | 2026-12-14 |
| ACT-006 | Açık müşteri taleplerinin listesini hazırla ve Ece'ye ilet | Selin | 2026-12-10 |

Aksiyon metinleri birebir aynı olmak zorunda değildir; anlam ve alan değerleri korunmalıdır. Step 06'da hazırlanan [meeting_summary.md](expected/meeting_summary.md) ve [action_items.csv](expected/action_items.csv) yalnızca eğitmen kontrolü için kullanılır.

## 9. Security, Troubleshooting & Scope

### Security Considerations

- Yalnızca sentetik eğitim notları kullanılır. Gerçek müşteri veya çalışan verileri paylaşılmaz.
- Agent'a repository kökü, kişisel Belgeler klasörünün tamamı veya gereksiz entegrasyonlar verilmez.
- Kaynak dosya değiştirilmez veya silinmez; başka dizinlerde arama yapılmaz.
- Kaynak bulunamazsa Agent durur ve kullanıcıya bildirir.
- Ground Truth ve eski çıktılar Agent'a verilmez.
- Yeni paket kurulumu, Web araştırması, MCP veya harici API çağrısı bu görev için yapılmaz.
- Normal model hizmeti iletişimi Local Execution ile ortadan kalkmaz; Local Execution, Local Inference anlamına gelmez.
- Agent toplantı notlarındaki görevleri gerçek işlemlere dönüştürmez; e-posta göndermez, dosya taşımaz, satın alma yapmaz.
- Mevcut çıktı üzerine yazma veya kapsam dışı işlem gerekiyorsa önce kullanıcıya bildirilir; yetki genişletilmez.

Bkz. [Security & Data Protection](../../../README.md#security--data-protection) ve [Training Architecture](../../../README.md#training-architecture).

### Troubleshooting

| Symptom | Action |
| --- | --- |
| Code sekmesi veya Local seçeneği görünmüyor | Desktop sürümünü, hesap erişimini ve kurum ayarlarını kontrol edin; onaysız başka ortama geçmeyin. |
| Kaynak dosya bulunamıyor | lab-01 Project Folder, input klasörü, dosya adı ve .txt uzantısını kontrol edin. |
| Plan Mode'da çıktı bekleniyor | Bu aşama planlama içindir; uygun planı inceleyip Manual uygulamaya geçin. |
| Permission Request görülüyor | İstenen işlemin dosya yolu ve amacını okuyun; yalnızca gerekli işlemi onaylayın. |
| Araç veya Runtime eksik | Kurulu araçlarla alternatif değerlendirin; mümkün değilse durun, paket yüklemeyin. |
| CSV tek sütunda açılıyor | Excel Veri → Metinden/CSV'den ile virgül ayırıcı ve UTF-8 seçin. |
| Tarih farklı görünümde | CSV ham metnini kontrol edin; Excel'in görüntü biçimini kaynak değerle karıştırmayın. |
| Fazladan görev veya uydurulmuş bilgi | Kaynakla karşılaştırın, ilgili RULE kimliğini belirleyin ve düzeltme planı isteyin. |
| Preview görünmüyor | File Explorer ve uygun görüntüleyiciler kullanın; Preview zorunlu değildir. |
| Session takılıyor | Aktif işlemi ve bağlantıyı inceleyin; gerekiyorsa Stop ile durdurun. |

Tekrar uygulama için yeni bir temiz LAB klasörü kullanın veya mevcut çıktıları eğitmenle güvenli biçimde ayrı konuma alın. Kaynak ve repository referanslarını değiştirmeyin.

Bu liste eğitimde pratik takip içindir; işaretlenmemiş veya gözlemlenmemiş kontroller otomatik olarak Passed kabul edilmez.

Bu LAB'da detaylı Permission Management (Module 03), Model Selection (Module 04), Prompt Engineering (Module 05) ve gelişmiş dosya işleme (Module 06) konuları yalnızca ihtiyaç seviyesinde gösterilir.

## 10. Related Resources & Readiness

- [Module 02 Overview](../README.md)
- [Desktop Preparation](../../../README.md#getting-started)
- [Demo Execution Guidelines](../../../README.md#demo-execution-guidelines)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)

| Component | Status |
| --- | --- |
| Module README | Prepared |
| Synthetic meeting notes | Prepared |
| LAB documentation / output contract | Prepared |
| Execution prompts | Prepared and committed — Step 05 |
| Reference outputs and output/.gitkeep | Prepared and committed — Step 06 |
| Presentation | Prepared separately — Step 07; live PowerPoint validation Not Run |
| Instructor Application Guide | Outside public repository — availability/version not verified |
| Static integration review | Completed — Step 09 |
| Live LAB execution | Not Run |
| Training readiness | Not Validated |

Material Development: Completed — Step 09 (static review only). Cihaz uyumluluğu ve canlı uygulama davranışı doğrulanmış değildir; belirli bir Runtime gerektirmemesi tasarım hedefidir, garanti değildir.
