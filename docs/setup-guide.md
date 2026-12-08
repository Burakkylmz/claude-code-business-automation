# Setup Guide

## Claude Code: Agentic AI Productivity & Business Automation

> **Architecture baseline:** Desktop-First, CLI-Supported, Local-First. Katılımcılar Claude Desktop'ın Code sekmesindeki Local Session ile çalışır; Terminal ve programlama bilgisi zorunlu değildir. CLI yalnızca eğitmen gösterimi, teknik destek veya isteğe bağlı ileri kullanım içindir. Ayrıntılar: [Architecture Decisions](decisions.md).

## 1. Dokümanın Amacı

Katılımcıların kod yazmadan ve Terminal komutu çalıştırmadan eğitim ortamını hazırlaması, Claude Desktop Code ile güvenli bir Local Session başlatması ve ilk dosya işlemini doğrulaması hedeflenir. Bu rehber Windows 11 ağırlıklıdır; diğer desteklenen işletim sistemlerinde arayüz ve izinler farklı olabilir. Kurumun IT politikası her zaman önceliklidir.

## 2. Training Environment

| Component | Technology |
| --- | --- |
| Primary Environment | Claude Desktop — Code / Local |
| Secondary Environment | Claude Code CLI — eğitmen / isteğe bağlı |
| Alternative | Claude Code on the Web — farkındalık |
| Workspace | Local File System; repository dışında ayrı çalışma kopyası |
| Authentication | Claude hesabı ve Code erişimi |
| Training Materials | Public GitHub repository, ZIP |
| Validation | Excel, File Explorer, metin editörü; eğitmen bağımsız Hash kontrolü |

Local Execution, Local Inference değildir. Dosya ve Tool işlemleri bilgisayarda yürütülebilir; Prompt, ilgili dosya içeriği ve Tool Results model hizmetine gönderilebilir. Yalnızca sentetik veri kullanılır.

## 3. Required Tools

| Tool | Requirement | Purpose |
| --- | --- | --- |
| [Claude Desktop](https://claude.ai/download) | Required | Chat ve Code sekmeleri |
| Claude Code erişimli aktif abonelik | Required | Code oturumu ve uygun model erişimi |
| Microsoft Excel veya uyumlu Spreadsheet | Required | CSV/XLSX inceleme ve bağımsız doğrulama |
| Chrome veya Edge gibi Web Browser | Required | Eğitim materyalleri, dokümantasyon, uygulama önizleme |
| File Explorer, Notepad, PDF Viewer | Required capabilities | Yerel klasör, metin ve PDF inceleme; Windows araçları yeterli olabilir |
| Internet ve yazılabilir eğitim klasörü | Required | Kimlik doğrulama, model erişimi, dosya işlemleri |

Windows 10/11 veya Claude Desktop'ın desteklediği işletim sistemi sürümünü kullanın; Windows 11 tercih edilir. Güncel OS ve kurumsal cihaz desteğini [resmi Desktop rehberinden](https://code.claude.com/docs/en/desktop-quickstart) doğrulayın. Normal kullanım için Administrator yetkisi istemeyin.

## 4. Recommended / Conditional Tools

| Tool | Participant Requirement | Notes |
| --- | --- | --- |
| [Git for Windows](https://git-scm.com/downloads/win) | Recommended | Güncel Desktop sürümünde normal yerel klasör oturumu için zorunlu değil; Worktree kullanılırsa gerekir |
| [Python](https://www.python.org/downloads/) 3.10+ | Recommended — test pending | Module 01 PoC'de Python 3.10 kullanıldı; Python olmayan cihazda aynı akış henüz doğrulanmadı |
| Windows PowerShell | OS-provided | Agent veya eğitmen kullanabilir; katılımcı komut yazmaz |
| [Visual Studio Code](https://code.visualstudio.com/download) | Optional | Markdown, JSON, CSV ve uygulama dosyalarını inceleme |
| Claude Code CLI | Instructor / Optional | İsteğe bağlı gösterim ve troubleshooting |
| GitHub Account | Optional | Public materyalleri indirmek için gerekli değil |
| Node.js | Module-dependent | Yalnızca ilgili LAB önceden test edilmişse |
| MCP Server / Connector | Instructor-controlled | Module 09; önceden onaylı sentetik senaryo |
| Docker, WSL, Anaconda, API Key | Not Required | Temel eğitim kapsamı dışında |

Önerilen araçlar zorunlu kurulum değildir. İlgili LAB başka bir bağımlılık gerektiriyorsa eğitmen sürümü, kurulum kaynağını ve gerekçesini önceden bildirir. Python'u zorunlu ilan etmeden önce temiz cihaz veya Python kullanılmayan alternatif yol test edilir.

## 5. Training Environment Architecture

```mermaid
flowchart TD
    A[Business User] --> B[Claude Desktop Code]
    B --> C[Local Tools]
    B --> D[Configured AI Service]
    D --> B
    C --> E[Clean Local Workspace]
    E --> F[Input Files]
    E --> G[Output Files]
    G --> H[Independent Human Validation]
    I[Instructor Reference Files] --> H
    J[Optional Instructor CLI] --> C
```

Chat karşılaştırması ayrı oturumda yapılır. Cowork ve Web alternatif yüzeylerdir, temel LAB ortamı değildir.

## 6. Claude Account Setup

1. [Claude](https://claude.ai/) üzerinden kendi hesabınıza giriş yapın veya kurumunuzun onayladığı hesap oluşturma yöntemini izleyin.
2. Code erişimi olan aktif aboneliği doğrulayın. Free hesabı tek başına yeterli varsaymayın.
3. Kurumsal hesapta Code, model, Local Session, usage ve security policy kısıtlamalarını IT ile kontrol edin.
4. Hesap/parola, API Key ve diğer Credentials bilgilerini Prompt veya eğitim repository'sine yazmayın.

Plan erişimi ve kullanım limitleri değişebilir: [Claude Pricing](https://claude.com/pricing).

## 7. Install Claude Desktop

1. Resmi [Download](https://claude.ai/download) sayfasını açın.
2. İşletim sisteminize uygun kurulum dosyasını indirin.
3. Kurum tarafından izin verilen normal kurulum sürecini izleyin; yönetici onayı gerekiyorsa IT birimine başvurun.
4. Claude Desktop'ı açıp hesabınızla giriş yapın.
5. Code sekmesinin erişilebilir olduğunu doğrulayın.

Desktop uygulaması kendi Claude Code motorunu içerir; katılımcı ayrıca CLI, Node.js veya Git kurmak zorunda değildir (Git Worktree ve özel bağımlılıkların koşulları ayrıdır). Bilinmeyen kurulum script'lerini çalıştırmayın.

## 8. Installation Verification

- Claude Desktop açılıyor ve giriş yapılabiliyor.
- Code sekmesi görünüyor.
- Local Environment seçilebiliyor.
- Uygun model ve Plan / Manual seçenekleri erişilebilir.
- Uygulama sürümü Settings / About veya uygulamanın sürüm bilgisi üzerinden kaydediliyor; motor sürümü görünüyorsa ayrıca kaydedilir.
- Gerçek dosya erişimi Section 14'teki Smoke Test ile doğrulanıyor.

Arayüz yerleşimi ve adları sürüme göre değişebilir. Eğitim ekran görüntüleri ancak test edilen sürümle eşleşiyorsa kullanılmalıdır.

## 9. Optional Instructor CLI Setup

Katılımcılar bu bölümü atlar. Eğitmen CLI demosu veya troubleshooting yapacaksa [resmi Quickstart](https://code.claude.com/docs/en/quickstart) üzerinden kurum onaylı kurulum yöntemini kullanır. CLI ve Desktop ayrı sürümlere sahip olabilir.

```powershell
claude --version
claude doctor
```

Bu komutlar eğitmen içindir. CLI kurulu olmaması Desktop LAB'ları için tek başına Blocker değildir. Kurumsal güvenlik denetimlerini atlamayın.

## 10. Git for Windows & Optional Editor

Git gerekiyorsa [resmi Git kurulum sayfası](https://git-scm.com/downloads/win) kullanılabilir. Git komutu bilmek, GitHub hesabı açmak veya Worktree kullanmak katılımcı şartı değildir. Güncel Desktop, normal Git olmayan yerel klasörleri destekler; eski sürüm Git isterse önce onaylı güncelleme kontrol edilir.

VS Code isteğe bağlıdır. Notepad veya başka bir güvenilir metin görüntüleyici Markdown ve CSV kontrolü için yeterli olabilir. Excel dosyaları açılırken kaynak CSV üzerine kaydetmeyin.

## 11. Training Repository & Download

[Training Repository](https://github.com/Burakkylmz/claude-code-business-automation)

1. GitHub sayfasında Code > Download ZIP seçeneğini kullanın.
2. ZIP dosyasını File Explorer ile Tümünü Ayıkla (Extract All) seçeneği üzerinden açın.
3. Eğitim materyallerini bir kaynak arşivi olarak saklayın.
4. README, prompts ve expected dosyalarını eğitmen/kullanıcı ayrı olarak inceleyebilir; Agent'ın çalışma klasörüne kopyalamayın.

Git Clone yalnızca eğitmenin isteğe bağlı alternatifidir. GitHub üzerinden public materyal indirmek için Git veya GitHub hesabı gerekmez.

## 12. Clean Local Workspace

File Explorer kullanarak repository dışında, kurum tarafından onaylı ve yazılabilir bir eğitim klasörü oluşturun. Kişisel veya kurumsal arşivlerin bulunduğu üst dizini seçmeyin. Senkronize klasörler için kurum politikalarını kontrol edin.

```text
Claude-Code-Training/
  setup-verification/
    input/
    output/
  module-01/
    demo-01/
      input/
        sales.csv
      output/
```

Module 01 için yalnızca repository'deki `input/sales.csv` dosyasını yeni demo klasörünün input altına kopyalayın; output boş olsun. Repository kökü, `expected/`, Ground Truth içeren README ve önceki çalışma çıktıları seçilen Workspace'te bulunmamalıdır. Daha sonraki modüllerde yalnızca görev için onaylı, referans cevap içermeyen talimat dosyaları kullanılabilir.

Ayrı klasör risk azaltır, teknik Sandbox değildir. Agent'a klasör dışına erişim izni vermeyin; kaynak dosyaların yedeğini ayrı tutun.

## 13. First Claude Desktop Code Session

1. Claude Desktop > Code sekmesine geçin; yeni Session oluşturun.
2. Environment olarak Local seçin; Cloud, SSH, WSL ve Worktree bu LAB için kullanılmaz.
3. Project Folder seçicisinden yalnızca `setup-verification/` klasörünü seçin.
4. Model seçicisinden erişilebilir uygun modeli (örneğin Sonnet) seçin.
5. Permission Mode olarak Plan seçin; varsa Workspace Trust uyarısını yalnızca klasör ve ayarları kontrol ettikten sonra onaylayın.
6. Session ayrıntılarında doğru klasör ve modu doğrulayın. Yeni oturumun önceki modları veya kullanıcı ayarlarını devralabileceğini unutmayın.

Plan Mode inceleme yapabilir ve komut çalıştırabilir; tek başına Sandbox değildir. Uygulamaya geçilmesi gerektiğinde önce planı inceleyin ve Manual modunu seçin. Her işlem için mutlaka ayrı izin çıkacağını varsaymayın; mevcut Permission Rules geçerli olabilir.

## 14. First Interaction — Smoke Test

File Explorer ile `setup-verification/input/sample.txt` dosyası oluşturun. İçine yalnızca şu sentetik metni yazın:

```text
Training workspace verification.
```

Kaynak dosyanın bir kopyasını Workspace dışında saklayın. output klasörü boş olmalıdır.

### Stage A — Plan

Claude Desktop Code Prompt alanına şu talimatı girin:

> Yalnızca seçili çalışma klasöründeki input/sample.txt dosyasını incele. Dosya yoksa başka klasörde arama yapmadan dur. Kaynak içeriğini özetleyen output/verification.md dosyası üretmek için plan hazırla. Henüz dosya oluşturma veya değiştirme, harici erişim ve paket kurulumu yapma. Kullanacağın araçları ve doğrulama yöntemini açıkla; onayımı bekle.

Planın kapsamını, yolları ve araçları inceleyin. Plan aşamasında iş çıktısı oluşturulmuşsa testi başarısız olarak kaydedin.

### Stage B — Controlled Execution

Plan uygunsa Manual modunu seçin veya plan onayı arayüzünde Manual uygulama yolunu kullanın. Yalnızca gerekli işlemleri onaylayın. Gerekirse doğal dil ile onay verin; geniş kapsamlı kalıcı izin vermeyin.

### Stage C — Independent Review

File Explorer ile `output/verification.md` dosyasını açın. İçeriğin kaynak metinle tutarlı olduğunu, input dosyasının korunduğunu ve ilgisiz yeni dosya olmadığını kontrol edin. Eğitmen bağımsız SHA-256 kontrolü ile kaynak bütünlüğünü doğrulayabilir. Bu işlem katılımcıya Terminal görevi olarak verilmez. Hash kontrolü yoksa sonucu Not Verified olarak kaydedin.

Smoke Test yalnızca gerçek çalıştırma ve doğrulama sonrasında Passed sayılır. Kurulum rehberindeki örnek, testin yapılmış olduğu anlamına gelmez.

## 15. Session Management & Reset

- Yeni bağımsız görevde yeni Session ve temiz Workspace kullanın.
- Session listesi üzerinden gerektiğinde önceki oturuma dönün; otomatik Memory ve kalıcı talimatların yeni oturumları etkileyebileceğini unutmayın.
- Beklenmeyen işlemde Stop ile durdurun; onay vermeyin.
- Çıktıları kontrol edin, gerekiyorsa yedekleyin. Session arşivleme veya Worktree silme işlemleri çıktı kaybına yol açabileceğinden dikkatli olun.
- Yeniden çalışma için yeni klasör kopyası tercih edin; kaynak arşivi silmeyin.

## 16. Basic Permission & Security Guidelines

Plan ile inceleme, Manual ile kontrollü uygulama temel akıştır. Accept edits ve Auto katılımcı LAB'larında varsayılan değildir; yalnızca ilgili kontrollü eğitmen gösteriminde kullanılabilir. Bypass permissions kullanılmaz. Don't Ask CLI kavramıdır, Desktop gereksinimi değildir.

- Gerçek müşteri verisi, kişisel veri, gizli kurumsal doküman ve Credentials kullanmayın.
- Anlaşılmayan komutları, dosya silmeyi, ağ erişimini, paket kurulumunu ve kapsam dışı işlemleri reddedin.
- Desktop computer use, browser integration, MCP, Remote Control ve gereksiz ek klasör erişimlerini etkinleştirmeyin.
- Kullanıcı/proje/kurum ayarlarını, Hooks, Skills ve Plugins'i eğitmenle gözden geçirin.
- Native Windows üzerinde yerleşik Shell Sandbox varmış gibi davranmayın; kurumun zorunlu izolasyon politikasını atlamayın.

Ayrıntılar: [Security Guidelines](security-guidelines.md).

## 17. Updates & Troubleshooting

| Symptom | Action |
| --- | --- |
| Code sekmesi yok / 403 | Abonelik, hesap, kurum politikası ve oturum açmayı kontrol edin |
| Local Session açılamıyor | Klasörün varlığını ve yazma izinlerini kontrol edin; onaylı uygulama güncellemesini değerlendirin |
| Git isteniyor | Worktree kapalı mı kontrol edin; eski Desktop sürümü için güncelleme, Worktree için onaylı Git |
| Python veya başka araç bulunamıyor | İşlemi durdurun; eğitmen gerekli Runtime veya alternatif yolu belirlesin |
| Dosya bulunamıyor | Seçili klasörü File Explorer ile doğrulayın; repository köküne geçmeyin |
| Permission uyarısı | Kapsamı inceleyin; belirsiz işlemi reddedin, IT politikasını gevşetmeyin |
| Usage Limit veya model erişimi | Eğitmen alternatif onaylı model veya önceden hazırlanmış örnek çıktı kullanabilir; gerçek testi Passed saymayın |
| Uygulama önizleme sorunu | Yerel güvenilir HTML dosyasını normal Browser ile açmayı deneyin; kapsam dışı server/Runtime yüklemeyin |
| Ağ/proxy problemi | Kurumsal IT ile görüşün; güvenlik kontrollerini kapatmayın |

Uygulama güncellemesi ve hata çözümü eğitim öncesi gerçekleştirilir; sürüm, model, izin ve Runtime değişikliklerinde Smoke Test tekrar edilir. Gerektiğinde eğitmen [Troubleshooting](https://code.claude.com/docs/en/troubleshooting) rehberini kullanır.

## 18. Participant Pre-Training Checklist

- [ ] Claude Desktop güncel ve Code erişimi var.
- [ ] Local Environment, Plan ve Manual seçilebiliyor.
- [ ] Excel veya uyumlu Spreadsheet, Browser, metin ve PDF görüntüleyici hazır.
- [ ] Eğitim materyalleri indirildi ve ayıklandı.
- [ ] Repository dışında temiz Local Workspace oluşturuldu.
- [ ] Source dosyası mevcut, output boş, referans cevaplar kapsam dışında.
- [ ] Kurumsal IT onayı, internet ve hesap erişimi doğrulandı.
- [ ] Smoke Test gerçek ortamda tamamlandı.
- [ ] İlgili LAB için bildirilmiş koşullu bağımlılıklar hazır.

## 19. Instructor Readiness Checklist

- [ ] Desktop ve varsa CLI sürümleri, OS, model ve Permission Mode kaydedildi.
- [ ] Katılımcı benzeri temiz Windows ortamında her LAB test edildi.
- [ ] Python'suz yol / Runtime gereksinimi doğrulandı veya gerekli araç önceden bildirildi.
- [ ] Skills, MCP, Memory, Recovery ve Application Preview için sürüm uyumluluğu kontrol edildi.
- [ ] Ground Truth ve bağımsız doğrulama materyalleri ayrı tutuldu.
- [ ] Hash baseline ve son kontrol yöntemi belirlendi.
- [ ] Usage Limit, internet ve erişim hataları için alternatif eğitim materyali hazır.
- [ ] Katılımcı adımlarında Terminal/Git komutu zorunluluğu yok.
- [ ] Güvenlik ve Acceptance Criteria karşılanmadan LAB Ready for Training sayılmadı.

## 20. Setup Completion Criteria

| Component | Expected Status |
| --- | --- |
| Claude Desktop / Code | Installed, Authenticated |
| Local Session | Operational |
| Plan / Manual | Verified |
| Workspace | Clean, selected, source protected |
| Training Materials | Available outside execution scope |
| Smoke Test | Passed with evidence |
| Required module dependencies | Verified |
| Security Guidelines | Reviewed |

## 21. Official Resources

- [Claude Desktop Download](https://claude.ai/download)
- [Desktop Quickstart](https://code.claude.com/docs/en/desktop-quickstart)
- [Desktop Reference](https://code.claude.com/docs/en/desktop)
- [Claude Code Quickstart — optional CLI](https://code.claude.com/docs/en/quickstart)
- [Settings](https://code.claude.com/docs/en/settings)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Claude Pricing](https://claude.com/pricing)
- [Git for Windows](https://git-scm.com/downloads/win)
- [GitHub Documentation](https://docs.github.com/)
- [PowerShell Documentation — instructor reference](https://learn.microsoft.com/powershell/)

Product özellikleri ve abonelik koşulları değişebilir. Her eğitim öncesinde resmi dokümantasyon ve gerçek katılımcı ortamı kontrol edilmelidir.
