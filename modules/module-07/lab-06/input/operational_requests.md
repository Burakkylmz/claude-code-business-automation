# Operasyon Talepleri — Ana Kaynak

> Tamamen sentetik operasyon kayıtları. Departmanlar, sorumlular ve olaylar kurgusaldır. Herhangi bir gerçek kurum veya sistem işlemini temsil etmez.

## Kaynak kayıtlar

`operational_effect` talebin ilk bildirildiği andaki iş etkisidir; `status` kaynağın kayıt anındaki durumudur. Boş hücre kaynakta bilgi bulunmadığını gösterir. Alanlar gözlem ve kaynak verisidir; sınıflandırma sonucu ya da uygulama talimatı değildir.

| request_id | department | affected_area | request_description | operational_effect | owner | status |
| --- | --- | --- | --- | --- | --- | --- |
| CTX-001 | Operasyon | İş uygulaması | Depo kayıt ekranı açılmıyor; ekip yeni girişleri kaydedemiyor. | İş tamamen durdu | Sorumlu A | Açık |
| CTX-002 | Lojistik | Depo ekipmanı | Etiket yazıcısı aralıklı çalışıyor; paketler elle etiketleniyor. | İş yavaşladı | Sorumlu B | İşlemde |
| CTX-003 | İdari İşler | Bina altyapısı | Toplantı odasının aydınlatması için bakım talebi açıldı; başka oda kullanılabiliyor. | İş devam ediyor | Sorumlu C | Açık |
| CTX-004 | Finans | İş akışı | Haftalık mutabakat kontrol listesinin güncellenmesi istendi. | İş devam ediyor | Sorumlu D | Açık |
| CTX-005 | Müşteri Hizmetleri | İş uygulaması | Talep kayıt ekranındaki kesinti giderildi; kayıt işlemleri yeniden başladı. | İş tamamen durdu | Sorumlu E | Tamamlandı |
| CTX-006 | Operasyon | Depo ekipmanı | Barkod okuyucu arızası nedeniyle kayıtlar elle giriliyor; sorumlu henüz belirlenmemiş. | İş yavaşladı |  | Açık |
