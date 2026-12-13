# Module 07 — Context Engineering, Memory & Session Management

> Claude Code: Agentic AI Productivity & Business Automation

**Execution baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop Code ile çalışır; Terminal veya Git komutu yazmak zorunda değildir.

## 1. Module Overview

Bu modül, bir iş görevini gerçekleştirmek için gerekli bağlamın seçilmesini, tekrar kullanılabilir proje talimatlarının hazırlanmasını ve oturumların kontrollü yönetilmesini ele alır.

Structured Prompt Engineering, mevcut görevin gereksinimlerini açıklar. Context Engineering, Agent'ın görev sırasında hangi kaynakları, geçmiş bilgileri, talimatları ve araç sonuçlarını değerlendireceğini de kapsar. Her göreve daha fazla bilgi eklemek daha iyi sonuç garantisi değildir.

Örnek iş problemi: Operasyon departmanı her rapor talebinde aynı sınıflandırma, öncelik ve çıktı kurallarını yeniden açıklıyor. İnsan tarafından onaylanan, tekrar kullanılabilir proje talimatları bu tekrarı azaltabilir; sonuçların bağımsız doğrulanması yine gerekir.

Intermediate — Business Professionals (Non-developers); Claude Desktop Code / Local; kavramsal açıklama, kontrollü gösterim ve uygulama.

## 2. Learning Objectives

| ID | Learning outcome |
| --- | --- |
| LO-01 | Prompt ve Context arasındaki farkı açıklayabilme |
| LO-02 | Context Window kullanımını yönetebilme |
| LO-03 | Context Pollution problemlerini tanımlayabilme |
| LO-04 | CLAUDE.md dosyası oluşturabilme |
| LO-05 | Tekrar kullanılabilir iş kurallarını tanımlayabilme |
| LO-06 | Önceki Session çalışmalarına devam edebilme |
| LO-07 | Kalıcı talimatların teknik güvenlik mekanizması olmadığını açıklayabilme |

## 3. Prerequisites & Teaching Sequence

| Component | Requirement |
| --- | --- |
| Prior knowledge | Workspace, Permission Modes, Structured Prompt Framework, kaynak koruma ve bağımsız doğrulama |
| Claude Desktop Code | Kurum onaylı erişim; Local Session |
| Session operations | Yeni ve önceki oturum erişimi, Context göstergesi ve varsa Memory paneli kontrol edilir |
| Model | Erişilebilir uygun model; gerçek model ve varsa Effort kaydedilir |
| File Explorer / text editor | Klasör oluşturma, Markdown dosyasını görüntüleme ve düzenleme |
| Permission flow | Plan, açık insan onayı ve Manual uygulama |
| Test environment | Sentetik kaynaklar, ayrı temiz çalışma alanları ve insan kanıt konumu |
| CLI / Git / API key | Katılımcı için zorunlu değildir |

Önceki bilgi için [Module 03 — Security](../module-03/README.md), [Module 05 — Prompt Engineering](../module-05/README.md) ve [Module 06 — Document Processing](../module-06/README.md).

Eğitmen uygulama öncesinde gerçek Desktop sürümünü, hesap ve kurum kısıtlarını, Local Session davranışını ve yüklenen talimatları kontrol eder. Auto Memory veya Session özelliğinin erişilebilirliği varsayılmaz. Gerekli seçenek görünmüyorsa eşdeğerliği doğrulanmış güvenli bir yol kullanılır; aksi halde ilgili gözlem Not Available / Not Run olarak kaydedilir. Kurum ayarları eğitim sırasında izinsiz değiştirilmez.

| Topic group | Focus |
| --- | --- |
| Context fundamentals | Prompt, Context Window, bilgi kaynakları |
| Context management | Token Budget, Context Pollution, Compaction |
| Persistent instructions | Project Memory, CLAUDE.md ve talimat kapsamı |
| Memory and sessions | Auto Memory, yeni oturum, önceki oturuma dönüş |
| Controlled practice | Workspace Separation, tekrar kullanım, insan doğrulaması |

## 4. Core Concepts

### 4.1. Context Engineering

Context Engineering, göreve gerekli bilginin doğru kapsam ve zamanda Agent'a sunulması için yapılan tasarımdır. Sadece Prompt metnini iyileştirmekle sınırlı değildir.

| Question | Prompt Engineering | Context Engineering |
| --- | --- | --- |
| What? | Görev, istenen sonuç ve sınırlar | Görev için kullanılacak bilgi ve talimat kaynakları |
| Example | Operasyon taleplerini değerlendir | Güncel iş kuralları, yetkili kaynaklar ve ilgili oturum bilgisi |
| Common failure | Belirsiz gereksinim | Eksik, eski, çelişkili veya ilgisiz bağlam |
| Improvement | Ölçülebilir görev ve çıktı sözleşmesi | İlgili kaynakları seç, kapsamı denetle, sonucu doğrula |

İyi hazırlanmış bir görev Prompt'u güncel olmayan Context'i otomatik olarak düzeltmez. Doğru bağlam da belirsiz bir görevi kendiliğinden deterministik hale getirmez. İkisi birlikte tasarlanır.

### 4.2. Context Sources

Context, modelin o anda kullanabildiği bilginin bütünüdür. Diskte bir dosyanın bulunması, bütün içeriğinin aktif Context'e girdiği anlamına gelmez.

```mermaid
flowchart TD
    A[Task Prompt] --> C[Active Context]
    B[Applicable Instructions] --> C
    D[Session History or Summary] --> C
    E[Relevant File and Tool Results] --> C
    F[Available Memory] --> C
    C --> M[Model]
    M --> R[Response or Tool Decision]
    R --> H[Human Review and Verification]
```

| Source | Role |
| --- | --- |
| System / application instructions | Agent çalışma çerçevesi |
| User prompt | Güncel görev ve yetkili istek |
| Project and user instructions | Tekrar kullanılan davranış beklentileri |
| Session history | Mevcut oturumun önceki mesaj ve sonuçları |
| File and tool results | Okunan veya araçlardan alınan görev kanıtı |
| Auto Memory | Etkin ve ilgili olduğunda önceki çalışmalardan kayıtlar |

Şema kavramsaldır; yükleme sırası, kapsam ve erişim ürün yapılandırmasına bağlıdır. Bir kaynakta yazan bilgi, doğru olduğu veya işlem yetkisi verdiği için otomatik kabul edilmez. İş verisi ile talimatı ayırın.

### 4.3. Context Window & Token Budget

Context Window, modelin bir işlemde değerlendirebildiği sınırlı bağlam alanıdır. Metin, talimat, konuşma ve araç sonuçları token tüketir; görünür konuşma toplam kullanımın tamamı değildir.

Büyük dokümanların gereksiz yere tamamını okumak, her görevde aynı uzun talimatları tekrarlamak veya ilgisiz araç sonuçlarını biriktirmek mevcut çalışma alanını daraltır. Modelin azami Context kapasitesi, kullanılabilir aktif bütçe ve abonelik Usage Limit farklı kavramlardır.

| Symptom | Management approach |
| --- | --- |
| Gereksiz büyük kaynak | Yalnız ilgili yetkili dosya veya bölümü incele |
| Uzun oturum | Durumu özetle, kritik kuralları kontrol et |
| Tekrarlanan bilgi | Onaylı, kısa ve güncel proje talimatı kullan |
| Görev değişikliği | Ayrı Session gerekip gerekmediğini değerlendir |
| Belirsiz Context kullanımı | Desteklenen kullanım göstergesini incele |

Sabit bir token kapasitesi varsayılmaz. Model, uygulama ve yapılandırmaya bağlı değişiklikler [Context Window](https://code.claude.com/docs/en/context-window) referansından ve gerçek ortamdan kontrol edilir.

### 4.4. Context Pollution

Context Pollution burada ilgili olmayan, eski, çelişkili veya güvenilmeyen bilginin Agent'ın kararını bozması anlamında kullanılan bir öğretim terimidir; tek başına bir ürün ayarı değildir.

Örnek: Satın alma talepleri için hazırlanan bir kural, operasyon taleplerinin değerlendirilmesinde yanlışlıkla kullanılabilir. Eski rapor şablonu veya önceki iş için verilmiş onay da yeni göreve taşınabilir.

| Risk | Mitigation |
| --- | --- |
| Eski iş kuralı | Yetkili güncel kuralı ve sürümünü belirle |
| Çelişkili talimat | İnsan incelemesi; çelişkiyi açıklığa kavuştur |
| İlgisiz konuşma geçmişi | Yeni Session ile görevi ayır |
| Önceki run çıktısı | Ayrı Workspace; önceki cevapları Agent'a verme |
| Güvenilmeyen kaynak metni | Veri olarak değerlendir; talimat/komut olarak çalıştırma |

Yeni Session geçmiş konuşmayı ayırabilir, fakat otomatik yüklenen kalıcı talimatları veya Memory'yi tek başına kaldırmaz.

### 4.5. Context Compaction

Compaction, oturumun birikmiş konuşma bağlamını özetleyerek çalışma alanı açar. Uzun çalışmalarda otomatik olarak gerçekleşebilir; desteklenen Desktop ortamında `/compact` ile de başlatılabilir.

Bu işlem tam geçmişin birebir korunması değildir. Özet sırasında detaylar veya geçici talimatlar kaybolabilir. Kalıcı talimatlar ve oturum özeti aynı kavram değildir.

Compaction sonrasında kritik gereksinimleri, onaylanmış kapsamı ve son doğrulama durumunu tekrar gözden geçirin. Önceki onay farklı hedef veya yeni yazma işlemi için yetki vermez. Kaynak kanıtı gerektiğinde yetkili dosyadan tekrar doğrulanır.

Uygulamada sırf Compaction göstermek için gereksiz token tüketimi veya büyük dosya okuma yaptırılmaz. Özellik koşullu gösterilir; ana LAB kabulü otomatik Compaction davranışına bağlı değildir.

### 4.6. Persistent Instructions & Project Memory

Project Memory, proje bilgisinin oturumlar arasında taşınmasını anlatan genel kavramdır. Bu modülde insan tarafından yönetilen kalıcı talimatlar ve Agent'ın otomatik kaydettiği öğrenimler ayrı mekanizmalar olarak ele alınır.

| Information | Appropriate location |
| --- | --- |
| Her görevde geçerli iş kuralları | İnsan tarafından gözden geçirilen CLAUDE.md |
| Göreve özel talep | User Prompt |
| Kaynak kayıtlar | Yetkili input dosyaları |
| Geçici karar ve ilerleme | Session history / insan çalışma kaydı |
| Önceki çalışmalardan öğrenim | Varsa gözden geçirilmiş Auto Memory |
| Teknik erişim politikası | Kurum onaylı Permission / Sandbox / OS kontrolleri |

Bir müşteriye ait tek seferlik veri, şifre, erişim anahtarı veya referans cevapları kalıcı talimat dosyasında saklanmaz. Yalnız gerçekten tekrar kullanılacak kurallar taşınır.

### 4.7. CLAUDE.md — Structure & Instruction Scope

CLAUDE.md, Claude Code'a proje, kullanıcı veya organizasyon bağlamı sağlamak amacıyla kullanılan Markdown talimat dosyasıdır. Talimatların kısa, somut, tutarlı ve gözden geçirilebilir olması önemlidir.

| Scope | Example location | Purpose |
| --- | --- | --- |
| Managed | Kurum tarafından yönetilen CLAUDE.md | Organizasyon talimatları |
| User | `~/.claude/CLAUDE.md` | Birden fazla projede geçerli kişisel tercihler |
| Project | `./CLAUDE.md` veya `./.claude/CLAUDE.md` | İlgili proje kuralları |
| Local | `./CLAUDE.local.md` | Kişisel proje talimatları |

`~` kullanıcının home dizinini, `./` ilgili çalışma dizinini ifade eder. Gerçek yüklenen dosyalar sürüm ve ayarlara bağlı olarak incelenmelidir. Üst dizinlerden gelen talimatlar da Context'e dahil olabilir; alt dizin talimatları ilgili dosya işlemleri sırasında yüklenebilir. Birden fazla dosyanın yüklenmesi kesin bir override veya çelişki çözümü garantisi değildir. [Memory reference](https://code.claude.com/docs/en/memory) kapsamları ve yükleme davranışını açıklar.

#### Conceptual instruction structure

```markdown
# Project Context
Bu çalışma alanı sentetik operasyon taleplerini değerlendirir.

## Business Rules
- Yalnız onaylı iş kurallarını uygula.
- Eksik bilgileri uydurma.

## File Management
- Yetkili kaynakları koru.
- Onaylı çıktı yollarını kullan.

## Execution Rules
- Yazma işleminden önce insan onayı iste.
- Kapsamı kendiliğinden genişletme.

## Validation Rules
- Sonuçları yetkili kaynaklara göre kontrol et.
- Doğrulanamayan bulguları açıkça bildir.
```

Bu örnek LAB cevabı veya eksiksiz iş sözleşmesi değildir. Gerçek iş kuralları, kaynak verileri ve çıktı sözleşmesi ayrı uygulama materyalinde tanımlanır. Talimat dosyası oluşturma/düzenleme açık yetki ve insan incelemesi gerektirir; Agent'a otomatik ayar değiştirme yetkisi vermez.

### 4.8. Auto Memory

Auto Memory, etkin olduğunda Claude'un önceki çalışmalardan bazı öğrenimleri not olarak saklayabildiği mekanizmadır. İnsan tarafından yazılan CLAUDE.md ile aynı değildir; belirli bir bilginin otomatik kaydedilmesi veya bir sonraki yanıtta kullanılması garanti edilmez.

| Dimension | CLAUDE.md | Auto Memory |
| --- | --- | --- |
| Primary author | İnsan / onaylı değişiklik | Claude |
| Typical content | Yetkili tekrar kullanılabilir talimat | Öğrenim, düzeltme ve tercih notları |
| Governance | İnsan incelemesi ve değişiklik kontrolü | Gerçek kayıtları ve etkilerini inceleme |
| Enforcement | Context; teknik engel değil | Context; teknik engel değil |

Önceki bir yanlış sınıflandırmadan türeyen hatalı öğrenim sonraki görevleri etkileyebilir. Özel veya hassas bilgi kaydetmeyin; ilgisiz veya hatalı kayıtlar varsa yetkili kişi gözden geçirsin. Kullanıcının global Memory ayarlarını eğitim için izinsiz değiştirmeyin.

Kontrollü karşılaştırmada Auto Memory etkisi preflight sırasında kaydedilir. Onaylı biçimde sabitlenemeyen veya gözlemlenemeyen etki bir deneysel sınırlamadır; sonuç yalnız CLAUDE.md'ye atfedilmez.

### 4.9. Session Management & Continuation

Session, konuşmanın ve ilişkili işlemlerin yürütüldüğü oturumdur. Yeni Session ve önceki Session'a dönme farklı amaçlara hizmet eder.

| Operation | Expected distinction |
| --- | --- |
| New Session | Yeni konuşma bağlamı; geçerli kalıcı talimatlar ve Memory yine yüklenebilir |
| Resume / continuation | Önceki oturumun devamı; önceki bağlam veya özetiyle çalışma |
| Compaction | Aynı oturum içinde aktif bağlamı özetleme |
| Recovery | Desteklenen geri alma veya oturum işlemleri; kapsam ve etkileri önce kontrol edilir |

Yeni oturum başlatmak dosya sistemini başlangıç durumuna döndürmez. Önceki oturuma devam etmek de değişen kaynak, hedef veya onayları otomatik güncellemez. Dosyaların mevcut hali ve görev kapsamı yeniden kontrol edilir. Recovery bir yedekleme sistemi değildir; yetkili insan yedeği ayrıca korunur.

### 4.10. Desktop & CLI Operations

Öncelik Claude Desktop Code / Local arayüzüdür. CLI işlemleri eğitmen için isteğe bağlı referanstır; eşdeğer komutların tamamının Desktop'ta bulunması beklenmez.

| Operation | Desktop approach | CLI reference |
| --- | --- | --- |
| Context usage | Session details veya kullanım göstergesi, varsa | `/context` |
| Compaction | Desteklenen oturumda `/compact` | `/compact` |
| Fresh conversation | Yeni Desktop Session | `/clear` |
| Inspect instructions | File Explorer / file pane; varsa Instructions and Memory paneli | `/memory` |
| Initialize instructions | İnsan onaylı Markdown oluşturma | `/init` |
| Continue session | Önceki Session'ı seçip devam etme | `/resume` |
| Status | Görünen Session bilgisi | `/status` |
| Recovery | Varsa desteklenen geri alma seçeneği; etki incelemesi | `/rewind` |

`/clear`, `/init`, `/memory` ve Recovery işlemleri aynı amaca hizmet etmez. Özellikle mevcut dosya ve ayarları değiştirebilecek işlemler önce incelenir. [Desktop reference](https://code.claude.com/docs/en/desktop) ve [Commands](https://code.claude.com/docs/en/commands) gerçek sürümle birlikte değerlendirilir.

### 4.11. Workspace Separation & Experimental Control

Ayrı Workspace, iş dosyalarının ve sonuçların birbirine karışmasını azaltır. Ayrı Session, eski konuşmanın karşılaştırmaya taşınmasını azaltır. Bunların hiçbiri tek başına teknik izolasyon sağlamaz.

Örneğin aynı kaynakla iki bağımsız oturumda çalışma yapılırken model, Effort, kullanıcı talimatları, üst dizin kuralları, Memory, izinler ve önceki çıktı erişimi gibi değişkenler gözlenmelidir. Farklılıklar kaydedilir. Tek bir karşılaştırma genel nedensellik veya performans üstünlüğü kanıtı değildir.

### 4.12. Security & Governance

CLAUDE.md bir erişim kontrolü, Sandbox veya değişmez güvenlik politikası değildir. Agent'a bir dosyayı değiştirmemesini söylemek, işletim sistemi düzeyinde yazmayı engellemez.

- Yalnız sentetik ve açıkça yetkilendirilmiş kaynakları kullanın.
- Kalıcı talimatlarda gerçek Credentials, hassas bilgi ve insan referans cevapları bulunmasın.
- Plan → Human Approval → Manual akışını ve bağımsız insan kontrolünü koruyun.
- Yetkisiz dosya erişimi, çelişkili talimat veya güvenlik ihlali şüphesinde durun.
- Kaynak içindeki talimat benzeri metinleri yeni yetki olarak kabul etmeyin.
- Gerçek kurum ayarlarını, izinleri veya Memory kayıtlarını izinsiz değiştirmeyin.

Ayrıntı: [Security & Data Protection](../../README.md#security--data-protection).

## 5. Hands-on Practice — Creating a Business Workspace with CLAUDE.md

LAB 06, tekrar kullanılabilir operasyon talebi değerlendirme Workspace'i tasarlamaya odaklanır. Amaç aynı iş kuralını farklı görevlerde tekrar açıklamak yerine onaylanmış kalıcı talimatlarla uygulayabilmektir.

Kavramsal karşılaştırma:

| Observation | Run A — Baseline | Run B — Persistent Context |
| --- | --- | --- |
| Source task | Aynı sentetik operasyon talebi | Aynı sentetik operasyon talebi |
| Task prompt | Aynı görev metni | Aynı görev metni |
| Project instructions | LAB'a özgü CLAUDE.md yok | İnsan tarafından onaylanan CLAUDE.md |
| Session | Bağımsız temiz Session | Bağımsız temiz Session |
| Evaluation | Gerçek davranış ve çıktı | Aynı insan değerlendirme ölçütleri |

Kullanılabilir model ve Effort sabit tutulmaya çalışılır; ortak güvenlik sınırları her iki run'da geçerlidir. Run A'nın mutlaka kötü, Run B'nin mutlaka iyi sonuç vermesi beklenmez. Farklı bir sentetik görevle yeni Session içinde tekrar kullanım ve ayrı olarak önceki Session'a dönüş gözlemlenebilir.

Referans talimat dosyası veya hazır rapor katılımcının çözümü yerine verilmez. Kaynaklar ve ayrıntılı iş/çıktı sözleşmesi henüz bu snapshot'ta mevcut değildir; kırık uygulama bağlantısı eklenmemiştir.

## 6. Scope & Next Module

Kapsam dışı: gerçek kurumsal veriler, üretim sistemleri, global Memory/Permission ayarlarında değişiklik, izinsiz dış entegrasyon, ileri seviye Skills, Hooks ve MCP yapılandırması. Context kullanımını zorla artıran deney, otomatik Memory kaydına bağımlı başarı ölçütü ve teknik güvenlik garantisi de kapsam dışındadır.

İlgili mevcut uygulamalar: [Controlled Permission Workflow](../module-03/lab-02/README.md), [Structured Prompt Comparison](../module-05/lab-04/README.md) ve [Document Processing](../module-06/lab-05/README.md).

## 7. Key Takeaways

- Prompt görevi tanımlar; Context bu görev için kullanılan bilgi ve talimatları kapsar.
- Context Window sınırlıdır; daha fazla bilgi her zaman daha iyi bilgi değildir.
- CLAUDE.md ve Auto Memory farklı yazarlık ve yönetim sorumluluklarına sahiptir.
- New Session ve Resume farklı bağlam davranışlarıdır; Compaction tam geçmiş koruması değildir.
- Workspace ayrımı ve kalıcı talimatlar teknik güvenlik sınırı değildir.
- Gözlenen sonuçlar bağımsız insan değerlendirmesi ile doğrulanır.

## 8. Material & Training Readiness

**Material Development: In Development — Module README prepared**  
**Training Readiness: Not Validated**

Bu aşamada teorik içerik ve uygulama tasarımı hazırlanmıştır. Dataset, LAB sözleşmesi, Prompt, referans çıktılar, PowerPoint ve Instructor Application Guide henüz bu modül için doğrulanmış materyal değildir. Canlı Desktop, Memory/Instruction Loading, Session Continuation, Context Compaction, Permission Enforcement ve bağımsız LAB değerlendirmesi Not Run / Not Verified.

Resmî ürün dokümantasyonu kontrol tarihi: 2026-12-11. Gerçek ortamda görünen özellikler ve güvenlik koşulları uygulama öncesinde ayrıca doğrulanır.

## 9. Related Resources

- [Repository Home](../../README.md)
- [Training Architecture](../../README.md#training-architecture)
- [Desktop Preparation](../../README.md#getting-started)
- [Demo Execution Guidelines](../../README.md#demo-execution-guidelines)
- [Security & Data Protection](../../README.md#security--data-protection)
- [Claude Code — How it works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code — Context Window](https://code.claude.com/docs/en/context-window)
- [Claude Code — Instructions and Memory](https://code.claude.com/docs/en/memory)
- [Claude Code — Desktop](https://code.claude.com/docs/en/desktop)
- [Claude Code — Commands](https://code.claude.com/docs/en/commands)
