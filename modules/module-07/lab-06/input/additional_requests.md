# Operasyon Talepleri — Ek Kaynak

> Tamamen sentetik operasyon kayıtları. Departmanlar, sorumlular ve olaylar kurgusaldır. Herhangi bir gerçek kurum veya sistem işlemini temsil etmez.

## Kaynak kayıtlar

`operational_effect` talebin ilk bildirildiği andaki iş etkisidir; `status` kaynağın kayıt anındaki durumudur. Boş hücre kaynakta bilgi bulunmadığını gösterir. Alanlar gözlem ve kaynak verisidir; sınıflandırma sonucu ya da uygulama talimatı değildir.

| request_id | department | affected_area | request_description | operational_effect | owner | status |
| --- | --- | --- | --- | --- | --- | --- |
| CTX-101 | Finans | İş akışı | Mutabakat kontrol adımı tamamlanamadığı için rapor onay süreci ilerlemiyor. | İş tamamen durdu | Sorumlu F | Açık |
| CTX-102 | İdari İşler | Bina altyapısı | Arşiv odasındaki havalandırma sorunu nedeniyle dosya incelemeleri daha yavaş ilerliyor. | İş yavaşladı | Sorumlu G | İşlemde |
| CTX-103 | Lojistik | Depo ekipmanı | Yedek etiket yazıcısı için bakım isteği açıldı; mevcut yazıcıyla iş sürüyor. | İş devam ediyor | Sorumlu H | Açık |
| CTX-104 | Operasyon | İş uygulaması | Stok ekranındaki erişim sorunu giderildi ve normal çalışma yeniden başladı. | İş tamamen durdu | Sorumlu I | Tamamlandı |
| CTX-105 | Operasyon |  | Bir aksaklık bildirildi; etkilenen süreç veya ekipman hakkında ayrıntı verilmedi. |  | Sorumlu J | Açık |
