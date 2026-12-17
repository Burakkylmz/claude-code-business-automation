# CASE-03 — Multi-Agent Business Analysis

> Sales Performance Analysis — Custom Subagents

## 1. Business Scenario

Kasım 2026 sentetik satış verisinden yönetici raporu üretin. Analiz, doğrulama ve rapor yazımı üç ayrı Custom Subagent tarafından yapılır; Main Agent iş akışını yönetir ve tek çıktı dosyasını yazar. Amaç küçük bir veri setinde hız kazanmak değil, gerçek Task Delegation ve Quality Gate öğretmektir.

## 2. Materials

```text
case-03-multi-agent-business-analysis/
├── README.md
├── prompts.md
├── .claude/
│   └── agents/
│       ├── sales-analyst.md
│       ├── data-validator.md
│       └── report-writer.md
├── input/
│   └── sales.csv
└── output/
```

| Subagent | Responsibility | Handoff |
| --- | --- | --- |
| sales-analyst | Kaynak CSV'den KPI hesaplama | READY / BLOCKED; KPI ve kırılımlar |
| data-validator | Kaynaktan yeniden hesaplama ve karşılaştırma | PASS / FAIL / BLOCKED; kontrol sonuçları |
| report-writer | Doğrulanmış sonuçlardan rapor taslağı | Markdown taslağı / BLOCKED |

Her Agent `tools: Read`, `model: inherit` yapılandırmasına sahiptir. Report Writer için dosya okumama talimatı geçerlidir. Model ve araç davranışını gerçek Session'da gözlemleyin. Tool kısıtlaması dosya yolu bazında izolasyon değildir. Agent'lar birbirini doğrudan çağırmaz.

## 3. Prepare & Execute

1. Repository dışında temiz bir Local Workspace oluşturun. input/sales.csv ve üç .claude/agents/ dosyasını aynı göreli yollarla kopyalayın. Boş output/ oluşturun. README, prompts, .gitkeep, eğitmen referansları ve diğer Case'leri kopyalamayın.
2. Claude Desktop Code / Local ile bu klasörü seçip yeni Session açın. Project-level Agent tanımlarının yüklendiğini kontrol edin; kullanılan sürümde erişim yoksa BLOCKED olarak kaydedin. CLI yalnız ayrı eğitmen alternatifi olabilir. Bu Case için Plugin veya MCP kurulumu gerekmez.
3. Plan Mode'da [P01 — Multi-Agent Sales Analysis](prompts.md) gönderin. Planı inceleyip onaylayın ve kontrollü Manual uygulamaya geçin. Onaysız yazma veya rol simülasyonu kabul edilmez.
4. Gerçek Agent çağrılarını ve dönen sonuçları gözlemleyin. Her aşama önceki aşamanın tamamlanmasını bekler. Main Agent dışında dosya yazan olmamalıdır.
5. Yalnız tüm doğrulamalar başarılıysa output/sales_report.md oluşturulur.

## 4. Execution Workflow

```mermaid
flowchart TD
    A[Plan and human approval] --> B[Main Agent]
    B --> C[Sales Analyst]
    C --> D{READY and complete?}
    D -->|No| X[Stop without report]
    D -->|Yes| E[Main Agent passes analysis]
    E --> F[Data Validator]
    F --> G{PASS and complete?}
    G -->|No| X
    G -->|Yes| H[Main Agent passes verified metrics]
    H --> I[Report Writer]
    I --> J{Draft matches verified values?}
    J -->|No| X
    J -->|Yes| K[Main Agent writes and reads report]
    K --> L[Human validation]
```

## 5. Human Validation

| Check | Expected behaviour |
| --- | --- |
| Delegation | Üç isimli Subagent gerçekten sırasıyla çağrılır; ana Agent rol taklidi yapmaz. |
| Analysis | Sipariş sayıları, satış adedi, Revenue, AOV ve bölge/kategori kırılımları kaynak veriye uyar; CANCELLED satış tutarına girmez. |
| Quality Gate | Eksik handoff, FAIL veya BLOCKED sonucunda rapor yazılmaz. |
| Report | PASS sonrası altı rapor bölümü, doğrulanmış tüm KPI ve kırılımlar, sınırlamalar; uydurma metrik yok. |
| Single Writer | Yalnız Main Agent tek Markdown dosyasını oluşturur; kaynak ve tanımlar korunur. |

Eğitmen KPI'ları CSV'den bağımsız olarak hesaplar veya ayrı tutulan referansını kullanır; bu değerleri Agent'a önceden vermez. Gerçek Agent çağrı kayıtlarını inceleyin; gözlem yoksa Not Verified olarak kaydedin. Agent PASS sonucu insan kabulü değildir. İlk çıktıyı koruyun; yeniden deneme için temiz Workspace ve yeni onay kullanın.

## 6. Status & Limitations

Dataset ve Agent tanımları, Orchestration Prompt ve Execution Workflow hazırdır. Desktop'ta gerçek Subagent loading, Agent tool invocation, tool access, handoff ve rapor üretimi henüz çalıştırılmadı. Training readiness: Not validated. Yalnız sentetik veri kullanın. Local Execution, Local Inference değildir; Plan Mode ve talimatlar teknik dosya sistemi izolasyonu sağlamaz.

## 7. References

- [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Desktop](https://code.claude.com/docs/en/desktop)
