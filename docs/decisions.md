# Architecture Decisions

## Claude Code: Agentic AI Productivity & Business Automation

**Decision date:** 2026-12-08  
**Architecture status:** Accepted as training design; implementation and release validation pending.

Bu kayıt, daha önceki Terminal merkezli yaklaşımı ve uygulanmamış Browser-First önerisini supersede eder. Eğitim adı, 2 gün / 12 saat (10 saat aktif eğitim), 11 modül, hedef kitle, iş senaryoları ve sentetik referans verileri korunur. Katılımcıların programlama veya Terminal bilgisi zorunlu değildir. Türkçe dokümantasyon ve English teknik terminoloji korunur.

## 1. Accepted Architecture

| ID | Decision | Rationale |
| --- | --- | --- |
| ADR-001 | Desktop-First | Claude Desktop Code görsel arayüzü non-developer katılımcıların bilişsel yükünü azaltır; aynı Claude Code agentic engine kullanılır. |
| ADR-002 | CLI-Supported | CLI eğitmen gösterimi, troubleshooting ve isteğe bağlı ileri kullanım içindir; katılımcı şartı değildir. |
| ADR-003 | Local-First | Dosya ve doküman ağırlıklı LAB'lar yerel çalışma kopyasında yürütülür; model inference'ın yerel olduğu varsayılmaz. |
| ADR-004 | Separate Chat Comparison | Claude Chat ve Code ayrı oturumlarda aynı kaynak ve kurallar ile karşılaştırılır. Cowork ve Web alternatif yüzeylerdir. |
| ADR-005 | GUI Participant Workflow | File Explorer, Desktop Code, Excel/uyumlu araç ve Browser kullanılır; Terminal veya Git komutu yazma zorunluluğu yoktur. Agent arka planda kod/komut çalıştırabilir. |
| ADR-006 | Clean Workspace | Eğitim repository'si korunur. Her demo repository dışında input/output kopyasıyla çalışır; Git Worktree ve ikinci repository zorunlu değildir. |
| ADR-007 | Ground Truth Isolation | Referans dosyaları, cevap içeren README ve önceki çıktılar Agent kapsamına verilmez. Klasör seçimi tek başına güvenlik sınırı değildir. |
| ADR-008 | Human-in-the-Loop | Plan, insan incelemesi, Manual uygulama, izin değerlendirmesi, bağımsız çıktı kontrolü. Bypass permissions yasaktır. |
| ADR-009 | Synthetic Data & Least Privilege | Hassas veri, gerçek Credentials ve Production Systems kullanılmaz; kurum politikaları korunur. |
| ADR-010 | Independent Validation | Agent Self-Validation ve Cross-Validation, insan/ayrı deterministic hesaplamadan ayrılır. Hash iddiası tek başına kanıt değildir. |
| ADR-011 | Dependency Minimization | Desktop, erişimli Claude hesabı, Spreadsheet ve Browser gerekli; Git ve Python 3.10+ önerilen/koşullu; CLI eğitmen için isteğe bağlı. Node.js/MCP LAB'a bağlı. |
| ADR-012 | Feature Compatibility | Desktop sürümü, model, Local Session, izinler, Skills, MCP, Memory, Recovery ve Preview eğitim öncesi gerçek ortamda doğrulanır. |
| ADR-013 | Local Business Tool MVP | Module 10'da mümkünse bağımlılıksız HTML/CSS/JavaScript; Preview veya normal Browser ile test; ek Runtime yalnızca önceden doğrulanmışsa. |
| ADR-014 | Controlled Release | Her LAB için Acceptance Criteria, kaynak koruma, gerçek test, bulgu kaydı ve güvenlik DoD korunur. PoC başarısı tüm eğitimin hazır olduğu anlamına gelmez. |

## 2. Module 01 Desktop PoC — Evidence and Findings

**Status:** Completed with Findings; architecture conditionally supported.

Kullanıcı Desktop Code oturumunda satış analizi yaptığını, planı onayladığını ve Agent'ın CSV ile Markdown çıktıları oluşturduğunu bildirdi. Paylaşılan Execution Report ve quality_report.md içindeki sayılar, GitHub kaynak veri setinden hesaplanan 10 toplam, 8 geçerli, 2 geçersiz, 8000 TRY ve bölgesel 3500 / 2500 / 2000 TRY sonuçlarıyla uyumludur. Agent, Python 3.10 ve PowerShell üzerinden birden fazla kontrol yaptığını ve kaynak Hash'in değişmediğini raporlamıştır.

| Check | Status / limitation |
| --- | --- |
| Desktop Local workflow, planning and human approval | Observed / user confirmed |
| Reported functional outputs | Match reference values |
| Claude Chat comparison | Not Run; ilk analiz Code sekmesinde yapılmıştı |
| Clean Workspace / Ground Truth isolation | Failed / Not Verified; repository kökü kullanıldı, referanslar erişim kapsamındaydı |
| Source integrity throughout execution | Not independently verified; ayrı başlangıç ve son yerel Hash ölçümleri yok |
| Runtime portability | Not Tested on Python-free participant-like machine |
| Generalized rule validation | Pending; ID-based invalid counting, multi-rule violations, nonfinite amounts and shell compatibility need regression tests |
| Whole-course readiness | In Development |

## 3. Release Gates

### Release Gate Status

| Gate ID | Requirement | Status |
| --- | --- | --- |
| RG-01 | Module 01'i repository dışında temiz Local Workspace ve yeni Desktop Code Session ile tekrar çalıştır; Plan / Manual akışını doğrula. | Pending |
| RG-02 | Bağımsız Claude Chat karşılaştırmasını tamamla; aynı kaynak ve kuralları kullan, cevapları Code oturumuna taşıma. | Not Run |
| RG-03 | Python olmayan veya eşdeğer katılımcı ortamında Runtime gereksinimini doğrula; gerekiyorsa onaylı kurulum listesine ekle. | Not Tested |
| RG-04 | Bağımsız önce/sonra SHA-256 ölçümleri, gerçek çıktı içeriği, dosya listesi, Permission Requests ve Tool Call kayıtlarını incele. | Not Verified for revised execution |
| RG-05 | Satır bazında invalid count, çoklu ihlal, tekrar eden ID, NaN/Infinity, diğer geçersiz tutarlar ve Shell uyumluluğunu ayrı fixture ile test et. Kaynak bulunamaması durumunu da doğrula. | Not Run |
| RG-06 | Module 09 Skills/MCP ve Module 10 Preview/Runtime uyumluluğunu ilgili modüller geliştirilirken doğrula. | Pending — future modules |
| RG-07 | Root README, temel docs, Module 01 README, demo ve Prompt dokümantasyonunu Desktop mimarisiyle uyumlu hale getir. | Completed — documentation |
| RG-08 | Module 01 PowerPoint'i Desktop mimarisine uyarla. | Completed locally — live PowerPoint validation pending; not distributed in repository |
| RG-09 | Repository Consistency Audit dokümantasyon bulgularını gider; yeni Desktop Acceptance Criteria ve test kanıtlarını tanımla. | Completed — documentation only; execution validation pending |

Module 01 için RG-01–RG-05, ilgili dokümantasyon ve sunum hazırlığı ile demo Acceptance Criteria ve Security Definition of Done değerlendirilmeden Ready for Training verilmez. RG-06 sonraki modüllere aittir; tüm kursun release durumunda ayrıca değerlendirilir. Sunumun repository üzerinden dağıtımı ayrı bir karardır.

### Repository Consistency Audit — Remediation Record (2026-12-08)

| Finding | Resolution | Status |
| --- | --- | --- |
| AUD-01 | Root README durum kayıtları güncellendi. | Closed — documentation |
| AUD-02 | Module 01 sunum durumu yerel revizyon ve canlı doğrulama ayrımıyla güncellendi. | Closed — documentation |
| AUD-03 | Release Gate durumları ayrı ayrı kaydedildi. | Closed — documentation |
| AUD-04 | Regression fixture ve RTC testleri Step 13 execution validation kapsamında ele alınacak. | Open — execution work |
| AUD-05 | AC-21–AC-25 ve karşılık gelen TC-17–TC-21 tanımlandı. | Closed — criteria defined; execution Not Run |
| AUD-06 | BR-11 hesaplama kriterleriyle eşleştirildi; izolasyon ve diğer ortak kontroller ayrı izleniyor. | Closed — documentation |
| AUD-07 | Ground Truth raporunun değişken execution durumlarından ayrılması ileride değerlendirilecek. | Deferred — reference report preserved |

Bu kayıt yalnızca migration dokümantasyonu için closure sağlar. Yeni bir Agent çalıştırması, runtime testi veya güvenlik kabulü yapılmış sayılmaz. Mevcut Ground Truth ve sentetik kaynaklar değiştirilmez. Kapsam dışındaki PowerPoint dosyası ve sonraki modüller ayrıca yönetilir.

## 4. Related Documents

- [Curriculum](curriculum.md)
- [Setup Guide](setup-guide.md)
- [Demo Development Standards](demo-standards.md)
- [Security Guidelines](security-guidelines.md)
- [Official Desktop Quickstart](https://code.claude.com/docs/en/desktop-quickstart)
- [Official Desktop Reference](https://code.claude.com/docs/en/desktop)
- [Official Sandboxing Reference](https://code.claude.com/docs/en/sandboxing)

Kararlar, yeni doğrulanmış gereksinim veya ürün değişikliği ortaya çıktığında kontrollü biçimde revize edilir. Test edilmeyen özellikler Passed olarak kaydedilmez.
