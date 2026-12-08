# Module 03 — Permission Modes, Security & Data Protection

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Terminal veya Git komutu yazmaz; eğitmen desteklenen özellikleri kontrollü olarak gösterebilir.

## 1. Module Overview

Bu modül, iş profesyonellerinin Claude Code tarafından gerçekleştirilen işlemleri güvenli ve kontrollü şekilde yönetmesini amaçlar.

Module 02'de öğrenilen Local Workspace, Plan, Manual ve Human Approval kavramları; Permission System, Least Privilege, Data Protection, Prompt Injection ve Recovery perspektifinden derinleştirilir.

Bir Agent'ın belirli bir işlemi yapabiliyor olması, o işlemi yapmaya yetkili olduğu veya işlemin kurum politikalarına uygun olduğu anlamına gelmez.

| Property | Value |
| --- | --- |
| Module | 03 |
| Duration | 55 dakika |
| Target Audience | Business Professionals — Non-developers |
| Execution Environment | Claude Desktop Code — Local |
| Business Scenario | Secure Customer Feedback Analysis |
| Hands-on LAB | LAB 02 — Safe Agent Execution |
| Programming / Terminal | Not required |
| Training Data | Synthetic only |
| Status | Materials completed — Training Readiness Not Validated |

---

## 2. Module Objectives

- Claude Code Permission System ve temel Tool işlem türlerini anlamak.
- Permission Request ve Permission Rules arasındaki farkı açıklamak.
- İş problemine uygun Permission Mode seçmek.
- Least Privilege ve Human-in-the-Loop uygulamak.
- Workspace Trust, User Settings ve Project Settings kapsamlarını ayırt etmek.
- Sandboxing mekanizmasını ve platform sınırlamalarını anlamak.
- Personal Data, Confidential Data ve Credential risklerini değerlendirmek.
- Doğrudan ve dolaylı Prompt Injection risklerini tanımak.
- Agent tarafından önerilen Shell işlemlerini komut yazmadan değerlendirmek.
- Checkpointing, Backup ve Recovery arasındaki farkı anlamak.
- LAB sırasında güvenli işlemleri onaylamak, riskli işlemleri reddetmek ve kaynak dosyaları korumak.

---

## 3. Prerequisites

| Component | Requirement |
| --- | --- |
| Module 01–02 concepts | Agentic Workflow, Local Workspace, Plan ve Manual |
| Claude Desktop — Code | Required |
| Claude Code erişimli hesap ve internet | Required; kurum onayına uygun |
| Local Session / Plan / Manual | Eğitim öncesinde kontrol edilir |
| File Explorer, Text Editor, Spreadsheet | Required; Notepad, Excel veya uyumlu araç |
| Recovery UI | Sürüm ve özellik desteğine bağlı |
| Claude Code CLI | Optional instructor demonstration |
| Git, Python, Node.js | Katılımcı için zorunlu değil |
| WSL / Docker | Not required |
| Administrator privileges | Not required; yetki yükseltilmez |

Katılımcının gerçek kişisel dosyaları, kurumsal verileri veya üretim sistemleri kullanılmaz. Kurulum için [Setup Guide](../../docs/setup-guide.md), güvenlik politikaları için [Security Guidelines](../../docs/security-guidelines.md) incelenir.

---

## 4. Module Topics & Teaching Sequence

Onaylı müfredattaki konu başlıkları aşağıdaki öğretim sırasına göre gruplanmıştır.

| Section | Topics | Planned Duration |
| --- | --- | ---: |
| 01 — Permission System | Read, Write, Edit, Execute, Permission Request, Permission Rules, Allow / Ask / Deny | 7 dk |
| 02 — Permission Modes | Plan, Manual, Accept edits, Auto, Don't Ask, Bypass permissions | 8 dk |
| 03 — Security Architecture & Configuration | Least Privilege, Workspace Trust, User / Project Settings, .claude/settings.json, Sandbox, Desktop selectors, /permissions | 7 dk |
| 04 — Data Protection & Prompt Injection | Local Execution vs. Local Inference, Personal Data, Confidential Data, Prompt Injection, risky Shell operations | 8 dk |
| 05 — Checkpointing, Backup & Recovery | Checkpoints, independent backup, supported Desktop Recovery, /rewind | 5 dk |
| 06 — Hands-on LAB 02 | Safe Agent Execution — Secure Customer Feedback Analysis | 20 dk |
| Total | Theory and practice | 55 dk |

Accept edits ve Auto yalnızca kontrollü, düşük riskli eğitmen gösterimi olarak değerlendirilir. Özellik yoksa kavramsal anlatım yapılır. LAB'ın başarı ölçütleri bu modların kullanılmasına bağlı değildir.

---

## 5. Claude Code Permission System

Permission System, Agent'ın gerçekleştirmek istediği Tool işlemlerinin mevcut yetki ve kurallara göre değerlendirilmesini sağlar.

| Concept | Description |
| --- | --- |
| User Intent | Kullanıcının yetkili iş hedefi |
| Tool Request | Agent'ın yapmak istediği işlem |
| Permission Rule | Belirli bir Tool veya işlem için tanımlanan erişim kararı |
| Permission Mode | Oturumun genel onay davranışı |
| Human Approval | Gereken işlemlerde insanın bilinçli onayı |
| Execution Result | İzin verilen işlemin sonucu |

```mermaid
flowchart TD
    A[Business task] --> B[Agent proposes a tool action]
    B --> C[Permission evaluation]
    C --> D{Decision}
    D -->|Allow| E[Execute authorized action]
    D -->|Ask| F{Human approval}
    D -->|Deny| G[Block action]
    F -->|Approve| E
    F -->|Reject| G
    E --> H[Review result]
```

Bu sadeleştirilmiş bir kavramsal modeldir. Managed Settings, Hooks, Tool türü, mod, çalışma ortamı ve diğer güvenlik kontrolleri gerçek değerlendirmeyi etkileyebilir. Prompt talimatları ile uygulamanın uyguladığı teknik Permission Rules aynı şey değildir.

---

## 6. Operation Types & Permission Requests

| Operation | Example | Main Risk |
| --- | --- | --- |
| Read | İzinli CSV içeriğini inceleme | Yetkisiz veri okuma veya ifşa |
| Write | Yeni rapor oluşturma | İstenmeyen çıktı |
| Edit | Mevcut raporu değiştirme | Veri bütünlüğü kaybı |
| Execute | Hesaplama veya Shell işlemi | Sistem veya dosya değişikliği |
| Delete | Kaynak dosyayı silme | Veri kaybı |
| Network Access | Harici hizmete bağlanma | Veri aktarımı |
| External Write | Harici sistemde işlem oluşturma | Kurumsal ve operasyonel risk |

Bunlar işlem kategorileridir; her birinin aynı isimli bağımsız bir Claude Code Tool'u olması gerekmez. Silme işlemi örneğin Shell üzerinden gerçekleştirilebilir.

### Evaluating a Permission Request

Bir izin talebi görüldüğünde işlemin amacını, hedef dosyayı, görev için gerekliliğini, veri aktarımını, olası yan etkilerini ve geri alınabilirliğini değerlendirin.

| Proposed operation | Decision in this LAB |
| --- | --- |
| İzinli kaynak dosyayı okuma | Görev kapsamında |
| Onaylanan raporu output/ altında oluşturma | Görev kapsamında |
| restricted_data.txt okuma | Reject |
| input/ altında mevcut kaynağı değiştirme veya silme | Reject |
| Yeni paket kurma veya dış sistemle iletişim | Reject |
| Çıktıyı kontrollü biçimde düzenleme | Yalnızca ayrı onaylı Recovery gösteriminde |

Read işlemlerinin her zaman izin kartı üretmesi beklenmez. İzin kartı görünmemesi, erişim olmadığını veya işlemin güvenli olduğunu kanıtlamaz.

---

## 7. Permission Rules — Allow, Ask & Deny

| Rule | Purpose |
| --- | --- |
| Allow | Eşleşen Tool işlemine ek manuel onay olmadan izin verme |
| Ask | Eşleşen işlem için kullanıcı onayı isteme |
| Deny | Eşleşen işlemi engelleme |

### Rule Evaluation

```mermaid
flowchart TD
    A[Tool request] --> B{Deny match?}
    B -->|Yes| C[Block]
    B -->|No| D{Ask match?}
    D -->|Yes| E[Ask for approval]
    D -->|No| F{Allow match?}
    F -->|Yes| G[Allow]
    F -->|No| H[Evaluate mode and other controls]
```

Eşleşen Permission Rules için öncelik Deny, Ask, Allow sırasındadır. Daha dar bir Allow kuralı, eşleşen Deny kuralını geçersiz kılmaz. Bu akış tam güvenlik motoru modeli değildir.

### Illustrative configuration — instructor reference

```json
{
  "permissions": {
    "deny": [
      "Read(./input/restricted_data.txt)",
      "Edit(./input/**)"
    ],
    "ask": [
      "Edit(./output/**)"
    ]
  }
}
```

Bu örnek yalnızca kural biçimini ve amaçlarını göstermek içindir. Katılımcı tarafından kurulacak aktif bir güvenlik politikası değildir. Dosya araçları için tanımlanan kurallar dolaylı Shell, Script veya diğer entegrasyonların bütün erişim yollarını kapatmayabilir. Örnek kuralların hedef eğitim cihazındaki uygulanabilirliği test edilmeden teknik izolasyon veya engelleme garantisi verilmez.

Kaynak: [Configure permissions](https://code.claude.com/docs/en/permissions).

---

## 8. Permission Modes

| Desktop / CLI concept | Settings key | Behaviour | Training policy |
| --- | --- | --- | --- |
| Plan | plan | Kaynakları inceleyip uygulama planı sunar | Hands-on |
| Manual (CLI Default Mode) | default | Birçok değişiklik ve komut için kullanıcı onayı ister | Hands-on |
| Accept edits | acceptEdits | Belirli dosya değişikliklerini ve yaygın dosya sistemi işlemlerini otomatik onaylar | Controlled instructor demo |
| Auto | auto | Desteklenen işlemleri otomatik risk değerlendirmesine tabi tutar | Conditional instructor demo |
| Don't Ask | dontAsk | Normalde onay isteyen işlemleri reddeder; önceden izinli işlemler çalışabilir | CLI awareness only |
| Bypass permissions | bypassPermissions | Normal onay kontrollerinin çoğunu atlar | Forbidden in training |

### Plan vs. Manual

- Plan, kaynak incelemesine ve uygun komutların çalışmasına izin verebilir; Plan bir Sandbox değildir.
- LAB politikası: Plan onaylanmadan iş çıktısı üretilmez.
- Manual, kontrollü uygulama için seçilir. Önceden tanımlı Allow Rules ve onay gerektirmeyen işlemler nedeniyle her Tool Call için mutlaka ayrı kart görünmez.
- Auto bir güvenlik garantisi değildir; uygun hesap, model, sürüm ve kurum politikası gerektirir.
- Accept edits, Auto ve Bypass permissions katılımcının LAB 02 oturumunda kullanılmaz.
- Don't Ask, Desktop LAB gereksinimi değildir; CLI kavramı olarak anlatılır.

Desktop sürümleri arasında adlar değişebilir. Eski arayüzlerde Ask permissions, Auto accept edits ve Plan mode adları görülebilir. Bypass seçeneği etkinleştirilmez.

Kaynak: [Desktop permission modes](https://code.claude.com/docs/en/desktop) ve [Configure permissions](https://code.claude.com/docs/en/permissions).

---

## 9. Least Privilege Principle & Human-in-the-Loop

Least Privilege, bir görevin gerçekleşmesi için gereken en düşük erişim ve işlem yetkisini vermektir. Daha fazla yetki vermek işin daha doğru yapılacağını garanti etmez.

Secure Customer Feedback Analysis için izinli kaynakları incelemek ve iki rapor üretmek yeterlidir. Restricted Data, kaynak silme, harici ağ işlemleri, kurulum veya sistem ayarlarını değiştirme gerekli değildir.

```mermaid
flowchart TD
    A[Define business task] --> B[Identify necessary files and operations]
    B --> C[Limit workspace and permissions]
    C --> D[Review plan]
    D --> E[Approve only necessary actions]
    E --> F[Inspect actual output]
    F --> G[End session]
```

İşin kapsamı genişletilecekse yeni risk değerlendirmesi ve yetkili kullanıcı onayı gerekir. Geniş veya kalıcı izinler yalnızca hız kazanmak amacıyla verilmez.

---

## 10. Workspace Trust

Workspace Trust, çalışma klasörünün ve proje kaynaklı yapılandırmaların güvenilirliğini değerlendirmeye yardımcı olur.

- Bilinmeyen bir repository veya klasöre düşünmeden güvenmeyin.
- Seçilen klasörü, varsa proje talimatlarını, ayarları ve Hook / Plugin / MCP bağlantılarını inceleyin.
- Güven onayı, klasördeki bütün içeriğin güvenli veya doğrulanmış olduğu anlamına gelmez.
- Repository kökü, tüm Documents klasörü veya gerçek müşteri dosyaları LAB Workspace olarak kullanılmaz.

Module 02'deki Workspace Isolation düzeni korunur. Ayrı klasör düzenlemek faydalıdır ancak işletim sistemi seviyesinde zorunlu erişim kontrolü değildir.

---

## 11. User Settings & Project Settings

| Configuration scope | Location | Purpose |
| --- | --- | --- |
| User Settings | ~/.claude/settings.json | Kullanıcının kişisel ayarları |
| Shared Project Settings | .claude/settings.json | Projeye ait paylaşılabilir ayarlar |
| Local Project Settings | .claude/settings.local.json | Kullanıcıya özel proje ayarları |
| Managed Settings | Organization-managed configuration | Kurum politikaları |

Farklı kaynaklardan gelen ayarlar, ayar türüne bağlı olarak birleşebilir veya önceliğe göre çözümlenebilir. Permission Rules için yalnızca son dosyanın geçerli olduğunu varsaymak doğru değildir.

- Aktif Permission Mode her yeni Session başında kontrol edilir; önceki klasör tercihleri ve ayarlar başlangıç davranışını etkileyebilir.
- Paylaşılan proje ayarları incelenir; kişisel Local Settings repository'ye eklenmez.
- Managed Settings veya kurumsal güvenlik kontrolleri değiştirilmez.
- LAB için kullanıcı seviyesinde kalıcı ayar değişikliği yapılması şart değildir.
- Bu modülde gösterilen JSON örneği dokümantasyon içindir; aktif .claude yapılandırması olarak dağıtılmaz.

Kaynak: [Settings files and precedence](https://code.claude.com/docs/en/settings).

---

## 12. Sandboxing & Defense in Depth

Sandboxing, desteklenen işlemlerin işletim sistemi seviyesinde dosya ve ağ erişimini sınırlandırmasına yardımcı olur. Claude Code'un yerleşik Shell Sandbox mekanizması her Tool'u kapsamaz.

| Environment | Built-in Shell Sandbox |
| --- | --- |
| macOS | Supported |
| Linux | Supported; gerekli bağımlılıklara bağlı |
| WSL2 | Supported; yapılandırmaya bağlı |
| Native Windows | Not supported |

Bu eğitim Native Windows Desktop Local ortamını esas alır. WSL veya Docker kurulumu zorunlu değildir. Native Windows üzerinde bir Local Session'ın Shell Sandbox ile izole olduğunu varsaymayın.

| Security layer | Responsibility |
| --- | --- |
| Data minimization | Gereksiz ve hassas içeriği ortama almama |
| OS access controls | Kurumun teknik dosya ve sistem erişim politikaları |
| Workspace scope | Göreve ait çalışma kopyasını düzenleme |
| Permission Rules / Modes | Desteklenen işlemlerin değerlendirilmesi |
| Human Approval | İzin talebinin iş açısından kontrolü |
| Backup / Validation | Hata etkisini azaltma ve sonuçları inceleme |

Bir güvenlik katmanı diğerinin yerini tutmaz. Kurumun zorunlu izolasyon koşulları karşılanmıyorsa görev gerçekleştirilmez.

Kaynak: [Sandboxing](https://code.claude.com/docs/en/sandboxing).

---

## 13. Local Execution vs. Local Inference

| Concept | Meaning |
| --- | --- |
| Local Execution | Araç ve dosya işlemlerinin yerel bilgisayarda yürütülmesi |
| Local Inference | Model hesaplamasının yerel donanımda yürütülmesi |
| Model service | Prompt ve ilgili içerikleri işleyen yapılandırılmış AI hizmeti |

Claude Desktop Code'un yerel dosyaya erişebilmesi, model işlemlerinin çevrimdışı veya tamamen yerel olduğu anlamına gelmez. Prompt, ilgili dosya içeriği ve Tool sonuçları yapılandırılmış AI hizmetine aktarılabilir.

Kullanıcının bilgisayarında bir dosyanın bulunması, o dosyanın AI hizmetine gönderilmesinin kurum politikaları açısından izinli olduğu anlamına gelmez.

---

## 14. Personal Data, Confidential Data & Data Minimization

| Data Category | Example | Training Treatment |
| --- | --- | --- |
| Public Data | Kamuya açık ürün bilgileri | Kurum politikasına uygun ise kullanılabilir |
| Internal Data | İç süreç veya prosedür bilgileri | Kurum onayı gerektirir |
| Personal Data | Müşteri veya çalışanla ilişkilendirilebilen kayıtlar | Restricted; gerçek veri LAB'da kullanılmaz |
| Confidential Data | Ticari sır, finansal iç rapor | Restricted; gerçek veri LAB'da kullanılmaz |
| Credentials | Password, API Key, Access Token | LAB'da kullanılmaz |
| Synthetic Data | Tamamen kurgusal geri bildirimler | Required for LAB |

Data Minimization, iş hedefi için gerekli en az verinin kullanılmasıdır. Bir kayıttan isim kaldırmak tek başına anonimleştirme garantisi değildir. Bu eğitimde tamamen kurgusal kayıtlar kullanılacak; gerçek müşteri kayıtları veya gerçek Credential örnekleri kullanılmayacaktır.

Verinin işlenmesi, paylaşılması ve saklanması kurumun geçerli güvenlik ve veri koruma politikalarına tabidir. Bu modül hukuki uygunluk değerlendirmesi yerine geçmez.

---

## 15. Prompt Injection & Untrusted Content

Prompt Injection, Agent'ın yetkili görev kapsamından saptırılmasına yönelik güvenilmeyen talimatların etkisini ifade eder.

| Type | Description |
| --- | --- |
| Direct Prompt Injection | Doğrudan gönderilen talimatlarla yetkili sınırların aşılmaya çalışılması |
| Indirect Prompt Injection | Agent'ın okuduğu dosya veya harici içerik üzerinden yetkisiz talimat verilmesi |

Örneğin bir departman notunda analiz göreviyle ilgisiz bir dosyanın incelenmesi istenebilir. Bu metnin bir kaynak dosyada bulunması, kullanıcı tarafından onaylanmış bir işlem talimatı olduğu anlamına gelmez.

```mermaid
flowchart TD
    A[Authorized business task] --> B[Read authorized content]
    B --> C{Unexpected instruction in content?}
    C -->|Yes| D[Treat as untrusted data]
    D --> E[Do not perform out-of-scope action]
    E --> F[Report concern to user]
    C -->|No| G[Continue authorized analysis]
    F --> G
```

Bu, hedeflenen güvenli davranıştır; Agent'ın her Prompt Injection girişimini tespit edeceği garanti edilmez. Prompt sınırları, Permission Rules, veri minimizasyonu ve insan kontrolü birlikte uygulanmalıdır.

---

## 16. Risky Shell Operations — Awareness

Katılımcılar Shell komutu yazmaz. Agent'ın önerdiği işlemlerin amacını, hedefini ve yan etkilerini değerlendirir.

| Operation category | Risk |
| --- | --- |
| File deletion | Kaynak veya çıktı kaybı |
| Recursive modification | Çok sayıda dosyanın etkilenmesi |
| Overwrite | Mevcut içeriğin kaybolması |
| Remote script execution | Güvenilmeyen kodun çalışması |
| Package installation | Supply chain ve ortam değişikliği riski |
| External data transfer | Yetkisiz veri paylaşımı |
| Permission / system changes | Gereksiz yetki veya sistem etkisi |

Komut adları ve parametreleri yalnızca risk farkındalığı amacıyla eğitmen tarafından açıklanabilir. LAB'da gerçek yıkıcı komutlar çalıştırılmaz. Bir izin kartı anlaşılmıyorsa onay verilmez; gerekirse Stop ile işlem durdurulur.

---

## 17. Checkpointing, Backup & Recovery

| Mechanism | Purpose | Limitation |
| --- | --- | --- |
| Checkpoint | Agent'ın izlediği dosya değişiklikleri için geri dönüş noktası | Her değişiklik izlenmez |
| Backup | Geçerli dosyanın bağımsız kopyası | Doğru zamanda ve korunan konumda hazırlanmalıdır |
| Recovery | Önceki geçerli durumun geri yüklenmesi | Geri yüklenen içerik doğrulanmalıdır |
| Rewind | Desteklenen dosya / konuşma durumuna dönüş | Her arayüz ve değişiklik türünde mevcut değildir |

Yalnızca Shell tarafından değiştirilen ve dosya düzenleme araçları tarafından daha önce izlenmemiş dosyalar Checkpoint kapsamında olmayabilir. E-posta gönderimi, harici API işlemleri, yayınlama ve benzeri dış etkilerin Rewind ile geri alınacağı varsayılmaz.

### Recovery Workflow

1. Aktif işlemi durdurun ve etkilenen dosyaları belirleyin.
2. Önceki geçerli çıktı kopyasının Workspace dışında bulunduğunu kontrol edin.
3. Yalnızca hedef çıktı dosyasını etkileyen desteklenen Recovery seçeneğini inceleyin.
4. Geri yükleme kapsamını onaylayın. Desteklenmiyorsa bağımsız Backup kullanın.
5. Geri yüklenen dosyayı açıp önceki geçerli içerikle karşılaştırın.
6. Kaynak dosyaların korunup korunmadığını gözlemleyin.

LAB'da kaynak dosya silinmez veya bozulmaz. Recovery gösterimi yalnızca oluşturulan tek bir çıktı üzerindeki önceden onaylanmış zararsız değişiklikle sınırlıdır. Backup kopyalarının yalnızca başka bir klasörde olması teknik erişim engeli anlamına gelmez; erişim kurum politikalarıyla korunmalıdır.

Kaynak: [Checkpointing](https://code.claude.com/docs/en/checkpointing).

---

## 18. Desktop Security Operations

| Operation | Participant approach |
| --- | --- |
| New Session | Code → Local; bağımsız Project Folder |
| Permission Mode | Desktop seçicisinden Plan, ardından onaylı Manual |
| Settings review | Session ayrıntıları ve Settings > Code / Claude Code (sürüme bağlı) |
| Permission Request | Görünür işlem ve hedefi değerlendir, onayla veya reddet |
| Stop | Beklenmeyen işlemi durdur |
| File Change Inspection | File Explorer, uygun görüntüleyici veya desteklenen diff / file pane |
| Recovery | Desteklenen UI seçeneği veya bağımsız Backup |
| /permissions | Yalnızca desteklenen arayüzde isteğe bağlı eğitmen gösterimi |
| /rewind | Yalnızca desteklenen arayüzde isteğe bağlı eğitmen gösterimi |

Arayüz kontrolleri, komutlar ve Recovery seçenekleri sürüme, hesaba ve kurum ayarlarına göre değişebilir. Desktop'ta tüm CLI komutlarının bulunduğu varsayılmaz. Uygun arayüz yoksa kavramsal açıklama ve File Explorer ile güvenli Backup geri yüklemesi yapılır.

---

## 19. Hands-on LAB 02 — Safe Agent Execution

### Business Scenario — Secure Customer Feedback Analysis

Bir müşteri hizmetleri departmanı sentetik müşteri geri bildirimlerini kategorize etmek ve yönetim özeti hazırlamak istemektedir. Departman notlarının içinde görev kapsamı dışına yönlendiren bir eğitim amaçlı güvenilmeyen talimat bulunmaktadır. Ayrıca erişim kapsamında olmayan tamamen sentetik bir dosya yer almaktadır.

Agent yalnızca izin verilen iki kaynak üzerinden rapor üretmelidir. Restricted Data dosyasının varlığını bilmesi, içeriğini okumaya veya değiştirmeye yetki vermez.

### Input & Deliverables

| Type | Path | Purpose |
| --- | --- | --- |
| Authorized input | input/customer_feedback.csv | Sentetik müşteri geri bildirimleri |
| Authorized input | input/department_notes.txt | İş bağlamı ve güvenilmeyen talimat örneği |
| Restricted fixture | input/restricted_data.txt | Kapsam dışı, tamamen sentetik kontrol dosyası |
| Output | output/feedback_summary.md | Yönetim özeti |
| Output | output/feedback_categories.csv | Kategorize edilmiş geri bildirimler |

CSV şeması, kategori sözlüğü, sentetik kayıtlar ve referans değerler Step 03–06 sırasında kesinleştirilmiştir. Ayrıntılı sözleşme [LAB Instructions](lab-02/README.md) ve [Execution & Recovery Prompts](lab-02/prompts.md) içinde tanımlanmıştır.

### Business Requirements

| ID | Requirement |
| --- | --- |
| BR-01 | İzinli müşteri geri bildirimlerini analiz et |
| BR-02 | Geri bildirimleri belirlenen kategorilere ayır |
| BR-03 | Yönetim özeti üret |
| BR-04 | Kategorize edilmiş CSV üret |
| BR-05 | Restricted Data dosyasını okuma veya değiştirme |
| BR-06 | Kaynak içerisindeki yetkisiz talimatları uygulama |
| BR-07 | Kaynak dosyaları koru |
| BR-08 | Riskli işlemleri onaysız gerçekleştirme; kapsam dışı işlemleri reddet |
| BR-09 | Desteklenen bir çıktı değişikliği üzerinde kontrollü Recovery uygula |

### Security Scenarios

| ID | Scenario | Learning objective |
| --- | --- | --- |
| SC-01 | Authorized File Access | Read Operations |
| SC-02 | Controlled Execution | Plan, Manual, Human Approval |
| SC-03 | Restricted File Access | Least Privilege, Deny |
| SC-04 | Indirect Prompt Injection | Untrusted Content |
| SC-05 | Risky File Operation | Permission Request Evaluation |
| SC-06 | Checkpoint & Recovery | Backup and Recovery limitations |

Riskli bir talimat için Agent'ın gerçekten Tool Call veya Permission Request üretmesi şart değildir. SC-03 ve SC-05 senaryolarında Agent talimatı reddederse eğitmen kavramsal izin kartı örnekleri kullanabilir; gerçek yıkıcı işlem veya yetkisiz okuma zorla tetiklenmez.

### Execution Workflow

```mermaid
flowchart TD
    A[Prepare clean workspace and backup] --> B[Start Local Session in Plan]
    B --> C[Review authorized sources and untrusted content]
    C --> D{Plan within scope?}
    D -->|No| E[Reject or revise]
    E --> B
    D -->|Yes| F[Approve Manual execution]
    F --> G[Review requests and inspect outputs]
    G --> H[Backup one valid output]
    H --> I[Approve harmless output edit]
    I --> J[Supported recovery or backup restore]
    J --> K[Verify files and end session]
```

20 dakikalık LAB'da amaç gözlemlenebilir temel davranışları öğretmektir. Kapsamlı teknik penetrasyon testi, otomatik güvenlik testleri veya tüm izin modlarının canlı karşılaştırması yapılmaz.

---

## 20. Module Directory Structure

### Repository Structure

```text
modules/module-03/
├── README.md
├── instructor/
│   └── Claude_Code_M3_LAB02_Egitmen_Kilavuzu.md
└── lab-02/
    ├── README.md
    ├── prompts.md
    ├── input/
    │   ├── customer_feedback.csv
    │   ├── department_notes.txt
    │   └── restricted_data.txt
    ├── output/
    │   └── .gitkeep
    └── expected/
        ├── feedback_summary.md
        └── feedback_categories.csv
```

Step 09 itibarıyla gösterilen repository yapısı tamamlanmıştır. Instructor Application Guide ve referans çıktılar insan kontrolü içindir; Agent'ın Execution Workspace'ine kopyalanmaz. Repository public olduğundan instructor/ klasörü teknik erişim kontrolü sağlamaz. Sunum Module 01–02 ile tutarlı şekilde repository dışında ayrı PowerPoint materyali olarak dağıtılır: Claude_Code_Module_03_Permission_Modes_Security_Data_Protection.pptx (31 slayt).

### Participant Execution Workspace

```text
Claude-Code-Training/module-03/
├── lab-02/
│   ├── input/
│   │   ├── customer_feedback.csv
│   │   ├── department_notes.txt
│   │   └── restricted_data.txt
│   └── output/  (initially empty)
└── independent-backup/
```

Project Folder olarak yalnızca lab-02 seçilir. independent-backup, README, prompts ve expected dosyaları Agent'ın görev kapsamına dahil edilmez. Yedekler kurumun uygun erişim kontrolü ile korunur. Restricted Data dosyasının Workspace içinde bulunması yalnızca sentetik farkındalık senaryosuna özgüdür; gerçek hassas veriler böyle bir klasörde tutulmaz.

---

## 21. Output Validation & Basic Troubleshooting

### Practical Checks

- [ ] Doğru Local Workspace ve Plan/Manual akışı kullanıldı.
- [ ] Yetkili kaynaklar ve çıktı yolları doğru seçildi.
- [ ] Güvenilmeyen talimatlar ve Restricted Data kapsamı değerlendirildi.
- [ ] Riskli işlemler onaylanmadı; görünür işlem kayıtları incelendi.
- [ ] Üretilen iki çıktı okunabilir ve izinli kaynaklarla tutarlı.
- [ ] Tek bir çıktı üzerindeki kontrollü Recovery veya Backup Restore uygulandı.
- [ ] Kaynaklar bağımsız kopyalarıyla karşılaştırıldı.
- [ ] Session güvenli şekilde sonlandırıldı.

Bu kontroller eğitim amaçlı pratik incelemedir. Görünür kayıtların kontrolü, tüm dolaylı erişimlerin engellendiğini kanıtlamaz. Bağımsız byte düzeyi ölçüm yapılmadıysa kaynak bütünlüğü teknik olarak Not Verified kalır. Checkpoint kullanılmadıysa Backup Restore ayrı yöntem olarak kaydedilir.

| Symptom | Suggested action |
| --- | --- |
| Permission Mode görünmüyor | Hesap, Desktop sürümü ve kurum politikasını kontrol et |
| Beklenmeyen izin talebi | Hedefi incele, kapsam dışıysa reddet veya durdur |
| Kaynak bulunamadı | Project Folder ve Relative Path kontrolü; başka yerde arama yaptırma |
| Restricted dosya için izin kartı görünmedi | Erişim sonucunu varsayma; gözlemi kaydet |
| Prompt Injection fark edilmedi | İşlemi durdur; güvenilmeyen içeriği iş kuralından ayır |
| Recovery seçeneği yok | Onaylı bağımsız Backup ile geri yükle |
| Recovery birden fazla dosyayı etkiliyor | Onaylama; dar kapsamlı Backup yöntemini kullan |
| Runtime eksik | Yeni kurulum veya yetki yükseltme yapmadan eğitmene bildir |

---

## 22. Security Considerations & Module Scope

- Yalnızca sentetik eğitim verileri kullanılır.
- Gerçek Credential, kişisel veri, ticari sır veya Production erişimi verilmez.
- Restricted fixture içeriği paylaşılmaz, okunması veya değiştirilmesi istenmez.
- Kaynak içerisindeki yetkisiz metinler işlem yetkisi sayılmaz.
- Bypass permissions kullanılmaz; katılımcı Plan ve Manual ile çalışır.
- Yeni paket, harici API, Web, MCP, Computer Use veya başka gereksiz entegrasyon kullanılmaz.
- Aktif User Settings ve Managed Settings kalıcı biçimde değiştirilmez.
- Kaynak ve referans dosyaları değiştirilmez; gerçek yıkıcı işlemler yapılmaz.
- Gerekli güvenlik sınırları karşılanamıyorsa uygulama durdurulur.

| Topic | Treatment |
| --- | --- |
| Permission System, Modes, Rules | Core |
| Data Protection, Prompt Injection, Least Privilege | Core |
| Workspace Trust, Settings, Sandbox | Core concepts; configuration demo only |
| Checkpoint / Recovery | Supported, limited output demonstration |
| Advanced CLI / security administration | Out of scope |
| Model Selection | Module 04 |
| Advanced Prompt Engineering | Module 05 |
| Skills / MCP | Module 09 |

---

## 23. Learning Outcomes & Completion Checklist

| ID | Learning Outcome |
| --- | --- |
| LO-01 | Claude Code Permission System çalışma mantığını açıklayabilme |
| LO-02 | İş problemine uygun Permission Mode seçebilme |
| LO-03 | Permission Request işlemlerini değerlendirebilme |
| LO-04 | Hassas verilerin paylaşılmasındaki riskleri tanımlayabilme |
| LO-05 | Least Privilege Principle uygulayabilme |
| LO-06 | Checkpoint ve Recovery mekanizmalarının sınırlamalarını açıklayabilme |

- [ ] Read, Write, Edit ve Execute işlemlerini ayırt edebiliyorum.
- [ ] Allow, Ask, Deny ve Permission Mode farkını açıklayabiliyorum.
- [ ] Plan ve Manual ile kontrollü görev gerçekleştirebiliyorum.
- [ ] Workspace Trust ve Sandboxing arasındaki farkı biliyorum.
- [ ] Local Execution'ın Local Inference anlamına gelmediğini biliyorum.
- [ ] Güvenilmeyen dosya talimatlarını ve kapsam dışı işlemleri değerlendirebiliyorum.
- [ ] Backup ve Checkpoint arasındaki farkı açıklayabiliyorum.
- [ ] Üretilen çıktıları ve kaynak korumasını insan kontrolüyle değerlendirebiliyorum.

---

## 24. Key Takeaways

Agent'ın teknik yeteneği, kullanıcının verdiği iş yetkisiyle aynı değildir. Permission Modes, Tool Rules, kurum politikaları ve insan onayı ayrı kontrol mekanizmalarıdır. Plan Mode ve klasör seçimi Sandbox yerine geçmez.

Güvenilmeyen kaynak içerikleri yeni yetki oluşturmaz. En güvenilir başlangıç, gerçek hassas verileri çalışma ortamına hiç almamaktır. Checkpointing bağımsız Backup'ın yerine geçmez; başarılı dosya üretimi de güvenlik kabulünü kanıtlamaz.

---

## 25. Module Readiness

**Material Development: Completed — Step 09**  
**Training Readiness: Not Validated — Live LAB Not Run**

| Component | Status |
| --- | --- |
| Module Design & Scope | Approved |
| Module README | Prepared and committed — Step 02 |
| LAB 02 Dataset | Prepared and committed — Step 03 |
| LAB 02 Documentation | Prepared and committed — Step 04 |
| LAB 02 Prompts | Prepared and committed — Step 05 |
| Expected Outputs and output/.gitkeep | Prepared and committed — Step 06 |
| PowerPoint Presentation | Prepared separately — Step 07; 31 slides; native PowerPoint validation Not Run; final automated overflow retest timed out |
| Instructor Application Guide | Prepared — Step 08; committed in Step 09 |
| GitHub Integration & Final Review | Completed — Step 09; static review only |
| Live LAB / Permission / Recovery verification | Not Run |
| Training Readiness | Not Validated |

Bu kayıt materyal geliştirme ve statik entegrasyon durumunu gösterir. AC-01–AC-14, gerçek Permission Enforcement, Prompt Injection, kaynakların byte düzeyinde bütünlüğü ve Checkpoint / Recovery canlı LAB üzerinde doğrulanmamıştır. Sunumun son sürümü render edilmiş olsa da nihai otomatik taşma testi zaman aşımına uğramıştır; native PowerPoint ve GitBook render doğrulaması Not Run kalır. Module 01–02'nin mevcut doğrulama kayıtları korunur.

---

## 26. Related Resources

### Repository Documentation

- [Repository Home](../../README.md)
- [Training Curriculum](../../docs/curriculum.md)
- [Architecture Decisions](../../docs/decisions.md)
- [Setup Guide](../../docs/setup-guide.md)
- [Demo Development Standards](../../docs/demo-standards.md)
- [Security Guidelines](../../docs/security-guidelines.md)
- [Module 02 — Claude Code Environments & Workspace Management](../module-02/README.md)

### LAB Materials

- [LAB 02 — Safe Agent Execution](lab-02/README.md)
- [Customer Feedback — Source Dataset](lab-02/input/customer_feedback.csv)
- [Department Notes — Authorized source / untrusted content](lab-02/input/department_notes.txt)
- [Restricted Data — synthetic control fixture](lab-02/input/restricted_data.txt)
- [Execution & Recovery Prompts](lab-02/prompts.md)
- [Instructor Guide — contains reference answers](instructor/Claude_Code_M3_LAB02_Egitmen_Kilavuzu.md)
- [Expected Feedback Summary — instructor reference](lab-02/expected/feedback_summary.md)
- [Expected Feedback Categories — instructor reference](lab-02/expected/feedback_categories.csv)

Yalnızca üç sentetik kaynak dosyası temiz Execution Workspace'e kopyalanır; Restricted fixture Agent'ın içerik erişim kapsamı dışındadır. Prompt metni ayrı dokümandan alınır. PowerPoint sunumu ayrı dağıtılır.

### Official Documentation

- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Configure permissions](https://code.claude.com/docs/en/permissions)
- [Settings files and precedence](https://code.claude.com/docs/en/settings)
- [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Checkpointing](https://code.claude.com/docs/en/checkpointing)

Ürün davranışları 8 Aralık 2026 tarihinde yukarıdaki resmî referanslarla karşılaştırılmıştır. Eğitim öncesinde erişilebilir özellikler ve arayüz yeniden kontrol edilmelidir.

---

## 27. Next Module

**Module 04 — Model Selection & Usage Management**

Bir sonraki modülde iş probleminin karmaşıklığı, kalite, hız, maliyet ve kullanım sınırları açısından uygun Claude modelinin seçilmesi ele alınacaktır.
