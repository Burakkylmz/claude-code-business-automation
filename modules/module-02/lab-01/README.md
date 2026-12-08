# LAB 01 — First Local Workspace

> Module 02 — Claude Code Environments & Workspace Management  
> Claude Code: Agentic AI Productivity & Business Automation

## 1. LAB Overview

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

Modülün önerilen uygulama süresi 20 dakikadır. Kurulum ve hesap erişimi eğitim öncesinde hazırlanmalıdır. Süre dolarsa görev kapsamı genişletilmez; eğitmen mevcut çıktılar üzerinden açıklamayı tamamlar.

---

## 2. Learning Objectives

Katılımcılar:

- File Explorer ile bağımsız bir Local Workspace oluşturabilir.
- File, Directory, File Extension, Absolute Path ve Relative Path kavramlarını uygulayabilir.
- Doğru Project Folder ile yeni bir Local Session başlatabilir.
- Agent'ın inceleme, planlama ve dosya oluşturma adımlarını gözlemleyebilir.
- Planı değerlendirebilir ve gerekli işlemlere kontrollü onay verebilir.
- Üretilen Markdown ve CSV dosyalarını bağımsız olarak açıp inceleyebilir.
- Görevi tamamladıktan sonra aktif işlemi kontrol edip Session'ı sonlandırabilir.

---

## 3. Business Scenario

Bir operasyon ekibi haftalık toplantısında sevkiyat kayıtları, ortak raporlama şablonu, müşteri talep kategorileri ve açık operasyon taleplerini değerlendirmiştir.

Ham toplantı notları farklı konuları, kararları, gelecekte yapılacak işleri, tekrar edilen görevleri ve henüz karara bağlanmamış önerileri aynı metinde içerir.

Operasyon ekibi bu notlardan iki kullanılabilir iş çıktısı elde etmek istemektedir:

1. Okunabilir bir toplantı özeti.
2. Takip edilebilir bir aksiyon listesi.

Bu LAB'da Agent görevleri yalnızca **raporlar**. Toplantı daveti göndermek, sevkiyat kayıtlarını güncellemek, rapor taşımak veya yazılım satın almak gibi gerçek iş işlemlerini gerçekleştirmez.

---

## 4. Prerequisites

| Component | Requirement |
| --- | --- |
| Claude Desktop | Chat ve Code erişimi olan kurulum; LAB için Code kullanılır |
| Claude account & internet | Code erişimi ve kurum politikalarına uygun hesap |
| Local Session | Başlatılabilir olmalıdır |
| Plan / Manual | Arayüzde erişilebilir olmalıdır |
| File Explorer | Workspace ve dosya işlemleri |
| Text editor | Notepad veya uygun metin görüntüleyici |
| Spreadsheet | Excel veya eşdeğer CSV okuyucu |
| Python, Node.js, Git, CLI | Katılımcı için zorunlu değildir; yeni kurulum yapılmaz |

Kurulu bir Shell veya Runtime Agent tarafından kullanılabilir; belirli bir Runtime, komut veya Tool Call sırası şart koşulmaz. Mevcut araçlarla görev gerçekleştirilemiyorsa eğitmene bildirilir. Kurulum ve erişim için [Setup Guide](../../../docs/setup-guide.md) incelenir.

---

## 5. Workspace Structure

### 5.1. Training repository structure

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

Bu LAB yapısı tamamlanmıştır. [Instructor Application Guide](../instructor/Claude_Code_M2_LAB01_Egitmen_Kilavuzu.md) ayrı instructor/ klasöründe yer alır. PowerPoint ayrı eğitim materyali olarak dağıtılır. Eğitmen kılavuzu ve referans cevaplar çalışma kopyasına eklenmez.

### 5.2. Participant Execution Workspace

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

| Path Type | Example |
| --- | --- |
| Absolute Path (örnek) | `C:\Users\Example\Documents\Claude-Code-Training\module-02\lab-01\input\meeting_notes.txt` |
| Relative Path — source | `input/meeting_notes.txt` |
| Relative Path — output | `output/meeting_summary.md` |

Göreli yollar seçilen çalışma klasörü esas alınarak yorumlanmalıdır. Agent'ın kullandığı Shell alt klasörde çalışıyorsa Working Directory değişebilir.

---

## 6. Input File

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

---

## 7. Business Requirements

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

---

## 8. Business Rules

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

### 8.1. Classification examples

- Ortak rapor şablonunun kullanılmasına karar verilmesi bir **Decision**; Deniz'in şablonu hazırlayıp paylaşması bir **Action Item**'dır.
- Her cuma açık taleplerin gözden geçirilmesi sürekli bir **Decision**'dır; ilk toplantı davetini gönderme ise ayrı, somut bir **Action Item**'dır.
- Güncel raporların ayrı klasörde toplanması bir **Decision**; mevcut raporları inceleyip güncel olanları belirleme bir **Action Item**'dır. Karardan ayrıca yeni bir görev türetilmez.
- Geciken teslimat sayısının raporda ayrı gösterilmesi kabul edilmemiştir; satın alma konusunda da karar verilmemiştir. Bunlar CSV'ye görev olarak eklenmez.
- Mert'in kapanıştaki teyidi önceki görevle aynıdır.

Bu örnekler eğitmen kontrolü içindir. Agent'a bu bölüm veya referans cevaplar gönderilmez.

---

## 9. Expected Deliverables & Output Contract

### 9.1. Meeting Summary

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

### 9.2. Action Items CSV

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

---

## 10. Execution Workflow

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

1. File Explorer ile lab-01, input ve output klasörlerini oluşturun.
2. meeting_notes.txt dosyasını input altına kopyalayın.
3. Dosyayı ve boş output klasörünü görüntüleyin.

### Stage B — Start Local Session

4. Claude Desktop uygulamasını açın ve Code sekmesine geçin.
5. Yeni bir Session başlatın, Environment olarak Local seçin.
6. Project Folder olarak hazırladığınız lab-01 klasörünü seçin.
7. Erişilebilir modeli seçin; eğitim için uygun bir Sonnet modeli kullanılabilir.
8. Permission Mode olarak Plan seçin. Varsa Workspace Trust uyarısında doğru klasörü ve kapsamı inceleyin.

Arayüz etiketleri ve konumları Desktop sürümüne göre farklılık gösterebilir. Cloud, SSH veya Git Worktree bu uygulamada kullanılmaz.

### Stage C — Planning

9. [prompts.md](prompts.md) içindeki Prompt 01 — Meeting Notes Analysis & Planning metnini gönderin. Bu dokümanın tamamını Agent'a göndermeyin.
10. Context Gathering ve Tool Calls görünüyorsa hangi dosyanın incelendiğini gözlemleyin.
11. Planın kaynak yolu, görev çıkarma kuralları, iki çıktı yolu, CSV şeması ve kaynak koruma açısından uygunluğunu değerlendirin.
12. Plan hatalıysa değişiklik yapılmadan revizyon isteyin. Plan aşamasında iş çıktısı oluşmamalıdır; uygulamanın dahili planlama kayıtları ayrı değerlendirilir.

### Stage D — Controlled Execution

13. Plan uygunsa Desktop arayüzünde Manual uygulama yolunu seçin ve onay verin.
14. Uygulama otomatik başlamadıysa aynı Session içinde [Prompt 02 — Plan Approval & Execution](prompts.md) metnini gönderin; otomatik başladıysa tekrar göndermeyin.
15. İzin taleplerini işlem kapsamına göre değerlendirin. Bypass permissions, Auto veya Accept edits kullanmayın; beklenmeyen işlemi durdurun.
16. Agent'ın yerel dosya işlemlerini gözlemleyin. Katılımcı Terminal veya Git komutu yazmaz.

### Stage E — Inspect & Close

17. İşlem tamamlandığında File Explorer ile output klasörünü açın.
18. meeting_summary.md dosyasını Notepad veya uygun Markdown görüntüleyicide açın.
19. action_items.csv dosyasını Excel veya eşdeğer araçla UTF-8 ve virgül ayırıcı kullanarak görüntüleyin.
20. Sonuçları kaynak notlar ve eğitmenin ayrı referanslarıyla karşılaştırın.
21. Hata varsa aynı Session içinde kontrollü düzeltme planı isteyin; uygun planı Manual olarak onaylayın.
22. Aktif işlemin tamamlandığını kontrol edin ve Session'dan çıkın. Oturumun kapatılması üretilen yerel dosyaları silmez.

---

## 11. Acceptance Criteria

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

---

## 12. Instructor Reference — Expected Results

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

---

## 13. Output Validation

1. output klasöründe iki beklenen dosyanın bulunduğunu kontrol edin.
2. CSV header, dört sütun, altı veri satırı ve sıralı kimlikleri inceleyin.
3. Kaynaktan sorumlu ve teslim tarihi eşleştirmelerini okuyun; boş değerleri kontrol edin.
4. Markdown raporunda üç karar ve açık konuların ayrımını inceleyin.
5. Kaynak dosyayı tekrar açın; gözlemlenen beklenmeyen değişiklikleri kontrol edin.
6. Görünen Tool / Permission kayıtlarını değerlendirin; Agent'ın kendi doğrulama beyanını insan doğrulaması ile karıştırmayın.
7. Eksik veya hatalı içerik varsa yalnızca ilgili düzeltmeyi planlatın ve kontrollü onaylayın.

Kapsamlı SHA-256, Regression Testing ve Release Validation bu canlı LAB'ın zorunlu adımları değildir. Bağımsız Hash ölçümü yapılmadıysa byte düzeyinde kaynak bütünlüğü doğrulanmış sayılmaz. CSV ve Markdown biçimlendirmesi doğru olduğu halde kaynak anlamı yanlışsa uygulama başarılı değildir.

---

## 14. Security Considerations

- Yalnızca sentetik eğitim notları kullanılır. Gerçek müşteri veya çalışan verileri paylaşılmaz.
- Agent'a repository kökü, kişisel Belgeler klasörünün tamamı veya gereksiz entegrasyonlar verilmez.
- Kaynak dosya değiştirilmez veya silinmez; başka dizinlerde arama yapılmaz.
- Kaynak bulunamazsa Agent durur ve kullanıcıya bildirir.
- Ground Truth ve eski çıktılar Agent'a verilmez.
- Yeni paket kurulumu, Web araştırması, MCP veya harici API çağrısı bu görev için yapılmaz.
- Normal model hizmeti iletişimi Local Execution ile ortadan kalkmaz; Local Execution, Local Inference anlamına gelmez.
- Agent toplantı notlarındaki görevleri gerçek işlemlere dönüştürmez; e-posta göndermez, dosya taşımaz, satın alma yapmaz.
- Mevcut çıktı üzerine yazma veya kapsam dışı işlem gerekiyorsa önce kullanıcıya bildirilir; yetki genişletilmez.

Bkz. [Security Guidelines](../../../docs/security-guidelines.md) ve [Architecture Decisions](../../../docs/decisions.md).

---

## 15. Troubleshooting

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

---

## 16. Completion Checklist

- [ ] Repository dışında lab-01 klasörü, input ve boş output hazırlandı.
- [ ] Kaynak dosya doğru isim ve uzantıyla kopyalandı.
- [ ] Yeni Desktop Code Local Session ve doğru Project Folder seçildi.
- [ ] Plan incelendi ve Manual uygulama onaylandı.
- [ ] İki çıktı dosyası oluşturuldu ve açıldı.
- [ ] Altı farklı görev, kararlar ve eksik alanlar kaynakla karşılaştırıldı.
- [ ] Beklenmeyen değişiklik veya izin isteği gözlemlenirse değerlendirildi.
- [ ] Aktif işlem tamamlandı ve Session'dan çıkıldı.

Bu liste eğitimde pratik takip içindir; işaretlenmemiş veya gözlemlenmemiş kontroller otomatik olarak Passed kabul edilmez.

---

## 17. Key Takeaways & Scope

Doğru Project Folder seçimi, Relative Path kullanımı ve input/output ayrımı Agent'ın iş kapsamını anlaşılır hale getirir. Plan ve Manual akışı kullanıcı kontrolünü destekler. Agent'ın bir dosya oluşturmuş olması içeriğin doğru olduğunu garanti etmez.

Bu LAB'da detaylı Permission Management (Module 03), Model Selection (Module 04), Prompt Engineering (Module 05) ve gelişmiş dosya işleme (Module 06) konuları yalnızca ihtiyaç seviyesinde gösterilir.

---

## 18. Related Resources & Readiness

- [Module 02 Overview](../README.md)
- [Training Curriculum](../../../docs/curriculum.md)
- [Setup Guide](../../../docs/setup-guide.md)
- [Demo Development Standards](../../../docs/demo-standards.md)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)

| Component | Status |
| --- | --- |
| Module README | Prepared |
| Synthetic meeting notes | Prepared |
| LAB documentation / output contract | Prepared |
| Execution prompts | Prepared and committed — Step 05 |
| Reference outputs and output/.gitkeep | Prepared and committed — Step 06 |
| Presentation | Prepared separately — Step 07; live PowerPoint validation Not Run |
| Instructor application guide | Prepared — Step 08; committed in Step 09 |
| Static integration review | Completed — Step 09 |
| Live LAB execution | Not Run |
| Training readiness | Not Validated |
