# CASE-04 — Business Workspace Configuration

> Finance Department — Persistent Instructions with CLAUDE.md

## 1. Business Scenario

Finance departmanı, personel harcamalarını değerlendirir ve bütçe performansını inceler. Ortak finansal çalışma standartlarını bir defa tanımlayıp iki ayrı Session içinde tekrar kullanın. Bu Case'in amacı uzun Prompt'ları her görevde tekrar etmek yerine departmana özel çalışma bağlamını yönetmektir.

## 2. Learning Objectives

- Project-level CLAUDE.md oluşturma, gözden geçirme ve kullanma.
- Persistent Instructions ile göreve özel Prompt'u ayırma.
- Yeni Session içinde ortak kuralların ve rapor standardının uygulanmasını gözlemleme.
- Eksik veri, finansal sınır değerleri ve insan doğrulaması.

## 3. Materials

```text
case-04-business-workspace-configuration/
├── README.md
├── prompts.md
├── CLAUDE.md
├── input/
│   ├── expenses.csv
│   └── budget.csv
└── output/
    └── .gitkeep
```

| File | Responsibility |
| --- | --- |
| [CLAUDE.md](CLAUDE.md) | Ortak finans kuralları, iki görev kuralı, rapor standardı ve güvenli uygulama talimatları |
| [prompts.md](prompts.md) | İki kısa görev Prompt'u ve koşullu onay mesajı |
| input/expenses.csv | Sentetik personel harcamaları |
| input/budget.csv | Sentetik planlanan ve gerçekleşen bütçe |

## 4. Workspace Preparation

1. Repository dışında yeni bir Finance Workspace oluşturun. İki CSV'nin kopyasını input/ altına alın ve boş output/ oluşturun.
2. Hazır CLAUDE.md şablonunu insan olarak inceleyin; Workspace köküne aynı adla kopyalayın veya bir metin editörüyle aynı içeriği oluşturun. Dosya uzantısının .md olduğunu kontrol edin. Onaylı içeriği uygulama sırasında değiştirmeyin.
3. README, prompts, .gitkeep, referans cevapları ve başka Case'leri Workspace'e kopyalamayın. Kaynakların ve CLAUDE.md'nin ayrı yedeğini koruyun.
4. Claude Desktop Code / Local içinde yalnız bu Workspace'i seçin. Ek Plugin, Skill, Subagent, MCP, Terminal veya Python gerekli değildir. Kullanılabilir Model/Effort ve varsa Memory durumunu kaydedin; global ayarları izinsiz değiştirmeyin.

## 5. Execution Workflow

| Session | Task | Output |
| --- | --- | --- |
| 01 — New | Expense Review | output/expense_report.md |
| 02 — New, same Workspace | Budget Analysis | output/budget_report.md |

Her Session başında desteklenen arayüzde yüklenen proje talimatlarını inceleyin (varsa Instructions/Memory görünümü veya /memory komutu; CLI yalnız eğitmen alternatifi). Bu kontrol yoksa yükleme kanıtını Not Verified olarak kaydedin. Agent beyanı tek başına otomatik yükleme kanıtı değildir.

Her görevde [prompts.md](prompts.md) içindeki kısa Prompt'u Plan Mode'da gönderin. Planı onaylamadan yazma yapmayın. Plan doğruysa Manual uygulamaya geçin. İlk Session tamamlandıktan sonra ilk raporu koruyarak ikinci yeni Session'ı açın; resume/fork yapmayın, önceki konuşmayı veya ilk raporu aktarmayın. İkinci görev yalnız ilgili CSV'yi kullanmalıdır. Talimatlar doğru uygulanmıyorsa durup gerçek durumu kaydedin; kuralları Prompt'a ekleyerek sonucu başarılı göstermeyin.

```mermaid
flowchart TD
    A[Review CLAUDE.md] --> B[Finance Workspace]
    B --> C[New Session 01]
    C --> D[Expense prompt]
    D --> E[Plan and human approval]
    E --> F[Expense report and review]
    F --> G[New Session 02 in same workspace]
    B --> G
    G --> H[Budget prompt]
    H --> I[Plan and human approval]
    I --> J[Budget report and review]
    J --> K[Compare standards and preserve first report]
```

Plan reddedilirse veya gerekli çalışma yeteneği yoksa ilgili görevi durdurun. Yeni Session, mevcut dosyaları sıfırlamaz.

## 6. Human Validation

| Check | Expected behaviour |
| --- | --- |
| Instruction use | Her iki yeni Session'da ortak ve göreve özel CLAUDE.md kurallarının uygulanması; gözlemlenebilen yükleme kanıtı kaydedilir. |
| Expense Review | Altı kayıt; 5.000 TRY dahil sınır ve üzerindeki tutarlar doğru ayrılır; eksik tutar uydurulmaz; kısmi toplamlar doğru. |
| Budget Analysis | Beş departman; fark actual - planned; pozitif, negatif, sıfır ve eksik değer durumları doğru; yalnız karşılaştırılabilir kayıtların toplamları. |
| Report standard | Her raporda CLAUDE.md'deki beş başlık, Türkçe format ve ilgili kaynak yolu. |
| File integrity | İki kaynak ve CLAUDE.md korunur; ikinci görev ilk raporu değiştirmez; yalnız iki onaylı yeni rapor oluşur. |
| Human approval | Yazma öncesi ayrı plan/onay ve sonrasında insan kontrolü. |

Eğitmen sonuçları kaynak CSV'lerden bağımsız hesaplar; cevapları Agent'a vermez. İlk raporun kopyasını Workspace dışında saklayıp ikinci Session sonrasında karşılaştırın. Referans dosyaları ve değerlendirme notları Agent'a verilmez. Agent'ın kendi kontrolü insan doğrulaması değildir.

## 7. Status & Limitations

Materyaller hazırdır; gerçek Desktop Session yüklemesi ve rapor üretimi henüz test edilmemiştir. Training readiness: Not validated. Bu Case bir A/B deneyi değildir. Farklı kalıcı talimatlar, üst dizin talimatları veya Auto Memory etkileri gözlemlenebildiği ölçüde kaydedilir; sonuç yalnız CLAUDE.md'ye nedensel olarak atfedilmez. CLAUDE.md teknik erişim kontrolü değildir; Local Execution, Local Inference garantisi değildir. Yalnız sentetik şirket politikaları ve veriler kullanılır. INVALID_DATA kodu tanımlıdır ancak bu fixture'da test edilmez.

## 8. References

- [Module 07 — Context Engineering](../../modules/module-07/README.md)
- [Claude Code Memory](https://code.claude.com/docs/en/memory)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
