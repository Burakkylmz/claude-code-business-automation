# Business Automation Case Library

> Claude Code: Agentic AI Productivity & Business Automation

## 1. Purpose

Bu katalog, mevcut yedi modülü değiştirmeden iş profesyonellerine yönelik ek uygulama senaryoları geliştirmek için oluşturulmuştur. Temel yaklaşım Desktop-First, CLI-Supported, Local-First olarak korunur. Katılımcıların programlama veya Terminal bilgisi zorunlu değildir.

## 2. Case Roadmap

| ID | Case | Claude Code capability | Business deliverables | Status |
| --- | --- | --- | --- | --- |
| CASE 01 | [Document Processing Plugin](case-01-document-processing-plugin/README.md) | Plugins | Beş sentetik PDF faturadan Excel kayıt dosyası; işlenen PDF'lerin completed/ klasörüne taşınması | Integrated into main — Runtime status not verified |
| CASE 02 | [Custom Invoice Processing Skill](case-02-custom-invoice-processing-skill/README.md) | Skills | Yeniden kullanılabilir invoice-processing Skill; Excel kayıt ve tamamlanan PDF'lerin taşınması | Integrated into main — Runtime status not verified |
| CASE 03 | [Multi-Agent Business Analysis](case-03-multi-agent-business-analysis/README.md) | Subagents | Satış KPI analizi, doğrulama ve yönetici raporu; üç Custom Subagent | Integrated into main — Runtime status not verified |
| CASE 04 | [Business Workspace Configuration](case-04-business-workspace-configuration/README.md) | CLAUDE.md | Personel harcama değerlendirmesi ve bütçe analizi; iki ayrı Session'da ortak finans kuralları | Static review completed — Runtime and main integration pending |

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
- Kaynak dosyaların içeriği değiştirilmez; çıktı dosyaları output/ altında tutulur. CASE 01 ve 02'de yalnız Workspace içindeki işlenen PDF kopyaları, Excel kaydı doğrulandıktan sonra completed/ klasörüne taşınır.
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

CASE 01–03 materials integrated into main. CASE 03 post-merge static review completed; actual Desktop invocation, tool access, quality gate and report production remain unverified. CASE 04 materials and static review completed on feature branch; runtime validation and main integration pending. The materials were integrated before runtime validation; this does not establish training readiness. Existing training modules are unchanged.
