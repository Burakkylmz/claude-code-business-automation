# Business Automation Case Library

> Claude Code: Agentic AI Productivity & Business Automation

## 1. Purpose

Bu katalog, mevcut yedi modülü değiştirmeden iş profesyonellerine yönelik ek uygulama senaryoları geliştirmek için oluşturulmuştur. Temel yaklaşım Desktop-First, CLI-Supported, Local-First olarak korunur. Katılımcıların programlama veya Terminal bilgisi zorunlu değildir.

## 2. Case Roadmap

| ID | Case | Claude Code capability | Business deliverables | Status |
| --- | --- | --- | --- | --- |
| CASE 01 | Document Processing Plugin | Plugins | Beş sentetik PDF faturadan Excel veri tablosu, Word yönetici raporu ve PowerPoint sunumu | Planned |
| CASE 02 | Custom Invoice Processing Skill | Skills | Yeniden kullanılabilir invoice-processing Skill ve doğrulanabilir Excel çıktısı | Planned |
| CASE 03 | Multi-Agent Business Analysis | Subagents | Veri analizi, bağımsız kontrol ve raporlama görevlerinin ayrı Subagent'lara devri | Planned |
| CASE 04 | Business Workspace Configuration | CLAUDE.md | Departmana özel kalıcı iş akışı kuralları ve yeni Session'da kullanımı | Planned |

Case 01 ve 02 ortak sentetik fatura senaryosunu kullanabilir. Case 03 gerçek delegation ile tek Agent'ın rol simülasyonunu ayırt etmelidir. Case 04 mevcut Module 07'yi tekrar etmek yerine departmana özel, birden fazla görevde uygulanabilen iş kurallarına odaklanır.

## 3. Proposed Directory Structure

```text
business-cases/
├── README.md
├── case-01-document-processing-plugin/
├── case-02-custom-invoice-processing-skill/
├── case-03-multi-agent-business-analysis/
└── case-04-business-workspace-configuration/
```

Case klasörleri ilgili geliştirme adımında oluşturulur. Her case için uygun olduğunda README.md, prompts.md, input/, output/.gitkeep, expected/ ve requirements/ kullanılır. Skill ve Subagent tanımları ilgili temiz Workspace'e kontrollü biçimde aktarılır; referans cevaplar Agent'a verilmez.

## 4. Development Sequence

Her case bağımsız olarak aşağıdaki aşamalardan geçer:

1. Scope, learning objectives, business rules ve acceptance criteria.
2. Sentetik input fixtures ve bağımsız ground truth.
3. Execution workflow, prompts ve gerekli configuration artifacts.
4. Static consistency review ve bağımsız output validation planı.
5. Gerçek Claude Desktop Code / Local ortamında runtime validation.
6. Kullanıcı onayı sonrası main branch'e entegrasyon.

## 5. Security & Release Gates

- Yalnız sentetik veri ve açıkça yetkilendirilmiş dosyalar kullanılır.
- Repository kaynak arşividir; Execution Workspace değildir.
- Plan ve insan onayı sonrası kapsamı sınırlı uygulama yapılır.
- Kaynak dosyalar değiştirilmez; çıktı dosyaları output/ altında tutulur.
- Expected dosyaları ayrı tutulur; bağımsız doğrulama yapılır.
- Plugin kaynağı, bağımlılıkları, izinleri ve sürümü uygulamadan önce kontrol edilir; paket kurulumu otomatik olarak onaylanmaz.
- Plugin/Skill erişimi, Subagent delegation ve CLAUDE.md loading gerçek Desktop ortamında doğrulanır. CLI yalnız eğitmen alternatifi olabilir.
- Prompt ve CLAUDE.md teknik erişim sınırı değildir.
- Statik inceleme, runtime başarısı veya Training Readiness kanıtı değildir. Desteklenmeyen kabiliyet BLOCKED olarak kaydedilir.

## 6. Official References

- [Anthropic Agent Skills](https://github.com/anthropics/skills)
- [Document Skills marketplace manifest](https://github.com/anthropics/skills/blob/main/.claude-plugin/marketplace.json)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Memory](https://code.claude.com/docs/en/memory)

## 7. Current Status

Catalog scaffold created. All four cases are planned; case materials, fixtures and live validation are pending. Existing training modules are unchanged.
