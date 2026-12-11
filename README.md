DC-DC Buck Dönüştürücü Kartı

Çıkış gerilimi ayarlanabilen, 41 × 34 mm boyutunda DC-DC düşürücü (buck) güç kartı.
KOU Rover robotik takımı için Altium Designer ile tasarlanmış özgün bir karttır.


<p align="center">
  <img src="images/3d-top.png" width="600">
</p>


## Ne işe yarar?

Yüksek bir giriş gerilimini (örneğin bir bataryayı) daha düşük bir gerilime çevirir.
Çıkış gerilimi kart üzerindeki trimpot ile ayarlanır. Böylece tek kart, farklı gerilim isteyen birçok devreyi besleyebilir.

## Teknik özellikler

| Özellik | Değer |
|---|---|
| Regülatör | TI LMR33640 (senkron, anahtarlamalı buck) |
| Giriş gerilimi | 3,8 V – 33 V |
| Çıkış gerilimi | 2,8 V – 22 V (trimpot ile ayarlanır) |
| Giriş koruması | 2,6 A sigorta |
| Kontrol | Açma/kapama anahtarı, güç LED'i |
| Bağlantı | Giriş ve çıkış için vidalı klemens |
| Kart boyutu | 41 mm × 34 mm |

> Not: Buck dönüştürücü gerilimi yalnızca düşürür. Çıkış gerilimi her zaman giriş geriliminden düşük olmalıdır.

## Neden anahtarlamalı regülatör?

- **Daha az ısı:** Doğrusal regülatörler (ör. LM7805) aradaki gerilim farkını ısıya çevirerek harcar. Anahtarlamalı regülatör bu enerjinin büyük kısmını çıkışa aktarır.
- **Daha uzun batarya ömrü:** Harcanan enerji azaldığı için mobil robotlarda batarya daha uzun dayanır.
- **Küçük boyut:** Senkron yapıdaki regülatörün anahtarlama transistörleri entegrenin içindedir. Bu sayede az parça ile küçük bir kart elde edilir.
- **Tek kart, birçok gerilim:** Sabit çıkışlı bir kart yerine, 5 V, 12 V gibi farklı ihtiyaçlar aynı kartla karşılanabilir.
- 
## Tasarım süreci ve belgeler

Kartın ilk sürümü 22 V girişten sabit 5 V çıkış verecek şekilde tasarlandı. Bileşen değerleri
(bobin, giriş/çıkış kapasitörleri, feedback dirençleri) datasheet formülleriyle hesaplandı ve
devre LTspice'ta simüle edildi: 2,5 Ω yükte 5 V çıkış ve 2 A akım doğrulandı.

Güncel sürümde çıkış gerilimi trimpot ile ayarlanabilir hale getirildi.

- [İlk sürüm tasarım ve simülasyon raporu (PDF)](docs/design-report-v1.pdf)
- [Güncel şematik (PDF)](docs/schematic.pdf)
## Klasör yapısı

| Klasör | İçerik |
|---|---|
| `hardware/` | Altium proje dosyaları (şematik ve PCB) |
| `libraries/` | Bu projeye özel hazırlanmış sembol ve footprint kütüphanesi |
| `docs/` | Şematiğin PDF hali (Altium olmadan görüntülemek için) |
| `images/` | Kartın 2D ve 3D görüntüleri |

Projeye özel kütüphane repoda bulunduğu için proje, ek kütüphane kurmadan açılabilir.

## Durum

Tasarım tamamlandı, kart üretim aşamasında.

## Araçlar

Altium Designer

## Tasarlayan

Ozan Gümüş — Kocaeli Üniversitesi, Elektronik ve Haberleşme Mühendisliği
