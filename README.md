DC-DC Buck Dönüştürücü Kartı

Çıkış gerilimi ayarlanabilen, 41 × 34 mm boyutunda DC-DC düşürücü (buck) güç kartı.
KOU Rover robotik takımı için Altium Designer ile tasarlanmış özgün bir karttır.


<img width="918" height="702" alt="Ekran görüntüsü 2026-12-09 200707" src="https://github.com/user-attachments/assets/ee070c06-2645-4758-b641-b209b6e1d785" />



## Ne işe yarar?

Yüksek bir giriş gerilimini (örneğin bir bataryayı) daha düşük bir gerilime çevirir.
Çıkış gerilimi kart üzerindeki trimpot ile ayarlanır. Böylece tek kart, farklı gerilim isteyen birçok devreyi besleyebilir.

## Teknik özellikler

| Özellik | Değer |
|---|---|
| Regülatör | TI LMR33640 (senkron, anahtarlamalı buck) |
| Giriş gerilimi | 3,8 V – 36 V |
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
