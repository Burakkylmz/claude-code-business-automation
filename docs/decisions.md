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

1. Module 01'i temiz, repository dışı Local Workspace ve yeni Session ile tekrar çalıştır.
2. Bağımsız Claude Chat karşılaştırmasını tamamla; kaynak ve cevap izolasyonunu incele.
3. Python olmayan veya eşdeğer katılımcı ortamında Runtime gereksinimini doğrula; gerekiyorsa onaylı kurulum listesine ekle.
4. Önce/sonra bağımsız SHA-256, gerçek çıktı içeriği, Permission Requests ve Tool Call kayıtlarını kontrol et.
5. Satır bazında invalid count, çoklu ihlal, tekrar eden ID, NaN/Infinity ve Shell uyumluluğunu ayrı fixture ile test et.
6. Module 09 Skills/MCP ve Module 10 Preview/Runtime uyumluluğunu doğrula.
7. Root README, module-level README, prompts ve Module 01 PowerPoint'i ayrıca uyumlu hale getir; güncel olmayan materyali Ready for Training olarak işaretleme.

## 4. Related Documents

- [Curriculum](curriculum.md)
- [Setup Guide](setup-guide.md)
- [Demo Development Standards](demo-standards.md)
- [Security Guidelines](security-guidelines.md)
- [Official Desktop Quickstart](https://code.claude.com/docs/en/desktop-quickstart)
- [Official Desktop Reference](https://code.claude.com/docs/en/desktop)
- [Official Sandboxing Reference](https://code.claude.com/docs/en/sandboxing)

Kararlar, yeni doğrulanmış gereksinim veya ürün değişikliği ortaya çıktığında kontrollü biçimde revize edilir. Test edilmeyen özellikler Passed olarak kaydedilmez.
