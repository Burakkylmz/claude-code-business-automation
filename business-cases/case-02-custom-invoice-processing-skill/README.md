# CASE-02 — Custom Invoice Processing Skill

> Reusable Business Workflow — PDF to Excel

## 1. Business Scenario

CASE-01'deki fatura işleme sürecini tekrar kullanılabilir project-level bir Skill'e dönüştürün. Her çalıştırmada uzun Prompt yazmak yerine /invoice-processing komutunu kullanın.

## 2. Learning Objectives

- SKILL.md ve YAML frontmatter yapısını anlama.
- Project-level Skill, manuel invocation ve Progressive Disclosure.
- Hazır PDF/XLSX Skills ile Custom Skill'in birlikte kullanılması.
- İş kurallarını tek yerde yönetme ve kontrollü tekrar çalıştırma.

## 3. Materials

```text
case-02-custom-invoice-processing-skill/
├── README.md
├── prompts.md
├── .claude/
│   └── skills/
│       └── invoice-processing/
│           └── SKILL.md
├── input/          # CASE-01 ile aynı 5 sentetik PDF
├── completed/
└── output/
```

[Skill definition](.claude/skills/invoice-processing/SKILL.md) tüm iş kurallarını içerir. CASE-01 ile aynı kaynak değerler ve Excel sözleşmesi kullanılır.

## 4. Setup & Execution

1. CASE-01'deki onaylı document-skills Plugin'ini, PDF ve XLSX Skills erişimini ve gerekli mevcut araçları kontrol edin.
2. Repository dışında yeni bir temiz Workspace oluşturun. input/ altındaki beş PDF kopyasını ve .claude/skills/invoice-processing/SKILL.md dosyasını aynı göreli yollarla taşıyın. Boş completed/ ve output/ oluşturun. Orijinal PDF'leri ayrı tutun; README, prompts, .gitkeep ve eğitmen referanslarını taşımayın. Windows'ta .claude klasörünün kopyalandığını kontrol edin.
3. Claude Desktop Code / Local içinde yalnız yeni Workspace'i seçin ve yeni Session açın. Skill menüsünde invoice-processing adını kontrol edin. Bulunmuyorsa doğru dosya yolunu, Workspace'i, sürüm ve kurum politikasını kontrol edin; sessizce uzun Prompt'a geçmeyin.
4. Plan Mode seçin; [prompts.md](prompts.md) içindeki /invoice-processing komutunu gönderin. Planı inceleyip uygun ise onaylayın ve Manual uygulamaya geçin.
5. Excel'i açarak kaynak değerleri ve dosya taşıma sonuçlarını bağımsız doğrulayın.

## 5. Invocation Design

Skill frontmatter'ında disable-model-invocation: true bulunur. Dosya taşıma ve Excel güncelleme yan etkileri nedeniyle kullanıcı açıkça komutu çalıştırır. Bu ayar diğer Agent işlemlerine teknik erişim engeli değildir. allowed-tools ile otomatik yetki verilmez.

## 6. Human Validation

İlk temiz çalışmada beş PDF için beş veri satırı, doğru veri tipleri, eksik verinin boş bırakılması, orijinal finansal değerler ve completed/ klasöründe beş PDF kopyası beklenir (teknik hata yoksa). Hatalı finansal kayıt da işlenmiş olabilir; completed finansal onay değildir.

İkinci çalıştırmada input/ boşken yeni kayıt oluşmamasını kontrol edin. Mükerrer satır önlemeyi ayrıca sınamak için insan kontrolünde ayrı temiz deneme Workspace'ine doğrulanmış Excel kopyasını ve daha önce kaydedilmiş bir PDF'nin orijinal kopyasını input/ altına koyun; completed/ boş olsun. Aynı Skill ile kayıt sayısının artmadığını ve doğru eşleşen PDF'nin taşındığını kontrol edin. Kaynak adı anahtarı farklı isimle gelen aynı faturayı garanti etmez.

Custom Skill'in ve PDF/XLSX Skills'in gerçek kullanımını ayrı ayrı gözlemleyin. Kurulum veya Agent beyanı tek başına kullanım kanıtı değildir.

## 7. Status & Limitations

Implemented — Runtime not verified. Yalnız sentetik veri kullanın. Plan Mode, Skill ve Prompt teknik izolasyon değildir. Local Execution, Local Inference garantisi değildir. Gerçek Desktop invocation, Skill Composition, dosya işlemleri ve insan kabulü henüz test edilmedi. Training readiness: Not validated.

## 8. References

- [CASE-01](../case-01-document-processing-plugin/README.md)
- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
