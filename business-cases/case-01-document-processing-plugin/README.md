# CASE-01 — Document Processing Plugin

> Automated Invoice Processing — PDF to Excel

## 1. Business Scenario

Finance departmanına gelen sentetik PDF faturaları Claude Code ile işleyin: verileri Excel'e kaydedin, finansal kontrolleri yapın ve başarıyla kaydedilen faturaları completed/ klasörüne taşıyın.

## 2. Learning Objectives

- PDF ve XLSX Skills kullanarak veri çıkarma ve Excel oluşturma/güncelleme.
- Batch Processing, File Management ve Data Validation.
- Human-in-the-Loop ve dosya adına göre mükerrer kayıt önleme.

## 3. Materials

```text
case-01-document-processing-plugin/
├── README.md
├── prompts.md
├── input/
│   ├── invoice_001.pdf
│   ├── invoice_002.pdf
│   ├── invoice_003.pdf
│   ├── invoice_004.pdf
│   └── invoice_005.pdf
├── completed/
└── output/
```

## 4. Execution

1. Claude Desktop Code / Local erişimini, onaylı document-skills Plugin'ini ve pdf/xlsx Skills ile mevcut bağımlılıkları kontrol edin. [Resmî Agent Skills kaynağı](https://github.com/anthropics/skills).
2. Repository dışında temiz bir Local Workspace oluşturun. Beş PDF'nin kopyalarını input/ klasörüne alın; boş completed/ ve output/ klasörleri oluşturun. Orijinalleri repository'de veya ayrı bir yedekte koruyun. README, prompts, eğitmen referansı ve .gitkeep dosyalarını Workspace'e kopyalamayın.
3. Yeni Local Session'da yalnız bu Workspace'i seçin. Plan Mode'da [P01 — Automated Invoice Processing](prompts.md) kod bloğunu gönderin.
4. Planı inceleyin. Uygun bulursanız onaylayıp kontrollü Manual uygulamayı başlatın. Excel kaydı doğrulanmadan PDF taşınmamalıdır.
5. Excel'i açın. İlk temiz çalışmada beş veri satırını, kaynak değerleri ve Validation Status alanlarını kontrol edin. Başarıyla kaydedilmiş PDF'ler completed/ içinde olmalıdır. İşlenemeyen dosyalar input/ içinde kalır.

## 5. Output

Tek kalıcı iş çıktısı: `output/invoice_register.xlsx`. Bir PDF için bir satır. Mevcut Excel'e yeni kayıtlar eklenir. Hatalı finansal değerler kaynakta olduğu gibi saklanır; completed/ klasörü finansal onay anlamına gelmez.

## 6. Safety & Limitations

Yalnız sentetik veri ve yetkilendirilmiş dosyalar kullanın. PDF içeriğini değiştirmeyin, dosya çakışmalarında overwrite yapmayın. Onaysız kurulum ve ağ erişimi yok. Local Execution, Local Inference garantisi değildir; Plan Mode teknik izolasyon değildir. Ground Truth eğitmen tarafından Workspace dışında tutulur. Dosya adı anahtarı farklı adla gelen aynı faturayı tespit etmeyi garanti etmez. Plugin kurulumu tek başına Skill kullanım kanıtı değildir.

## 7. Status

Simplified case — runtime not verified. Claude Desktop Plugin/Skill execution ve bağımsız insan kabulü henüz yapılmadı. Training readiness: Not validated.
