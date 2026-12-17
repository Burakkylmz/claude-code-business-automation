# CASE-04 — Task Prompts

> Finance Department — Persistent Instructions

Önce [README.md](README.md) uyarınca temiz Local Workspace hazırlayın ve insan tarafından gözden geçirilmiş CLAUDE.md dosyasını Workspace köküne yerleştirin. İki görev için aynı Workspace'i, fakat iki ayrı yeni Session'ı kullanın. Prompt'larda iş kurallarını tekrar etmeyin; yalnız ilgili kod bloğunu gönderin.

## Session 01 — P01: Expense Review

Yeni Claude Desktop Code / Local Session açın; Plan Mode seçin.

```text
input/expenses.csv dosyasındaki harcamaları değerlendir ve output/expense_report.md raporunu hazırla.
```

Planı kontrol edin. Özellikle uygulanacak harcama limiti, eksik veri yaklaşımı, çıktı yolu ve yazma öncesi onay beklentisini gözlemleyin. Kurallar eksik veya yanlışsa işlemi onaylamayın. Onaylı Manual uygulama sonrası raporu bağımsız kontrol edin; ilk raporu koruyun.

## Session 02 — P02: Budget Analysis

Aynı Workspace'te yeni bir Local Session açın; önceki Session'ı resume veya fork etmeyin. Plan Mode seçin. İlk raporu veya önceki konuşmayı yeni Agent'a göndermeyin.

```text
input/budget.csv dosyasındaki bütçe verilerini analiz et ve output/budget_report.md raporunu hazırla.
```

Planı kontrol edin; bütçe farkının yönü, eksik veri yaklaşımı, çıktı yolu ve ortak rapor standardını gözlemleyin. Onaylı Manual uygulama sonrası ikinci raporu ve ilk raporun değişmediğini bağımsız kontrol edin.

## Conditional approval message

Plan doğru ve kapsamı güvenli ise arayüzden onaylayın. Uygulama otomatik başlamadıysa aynı Session'da Manual Mode seçip aşağıdaki mesajı gönderin. Otomatik başladıysa tekrar göndermeyin.

```text
Planı onaylıyorum. Yalnız onaylanan kapsamda ilgili raporu oluştur.
```

## Observation

P01 ve P02'de iş kurallarını tekrar vermeyin. Yeni Session'da yüklenen talimatların gözlemlenebilir kanıtını, planı ve sonuçları kaydedin. Hatalı kuralları onaylamayın; talimat yükleme kanıtı yoksa Not Verified, gerekli çalışma yeteneği yoksa BLOCKED kaydedin. Bu uygulama kontrollü bir A/B deneyi değildir; yalnız iki görevde ortak talimat kullanımını gösterir.
