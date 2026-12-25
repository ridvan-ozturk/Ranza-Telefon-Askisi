# Ranza Telefon Askısı

Ranzanın üst katında yatarken telefonu koyacak güvenli bir yer olmadığı için tasarlandı: ranza borusuna direkt asılan, vidasız ve **tek parça** bir telefon askısı. Autodesk Inventor ile modellendi, 3D baskı için tasarlandı.

| Inventor modeli | Ranzaya asılmış hali |
|---|---|
| ![CAD](images/ranza_cad.png) | ![Ranzada](images/ranza_photo1.jpg) |

![Telefon takılı](images/ranza_photo2.jpg)

## Neden böyle tasarlandı

- **Gerçek ölçülerle:** Ranza borusunun çapı ve telefonun kılıflı hali kumpasla ölçüldü, model buna göre çizildi.
- **Güvenlik:** Telefon sarsıntıda düşmesin diye hazne derin tutuldu (90 mm genişlik, telefona rahat sığacak tolerans).
- **Vidasız kurulum:** Kanca yapısı doğrudan ranza kenar borusuna asılır.
- **Şarj edilebilir:** Haznenin altındaki slot şeklindeki kablo deliği, telefon askıdayken şarj kablosunun geçmesini sağlar.

## Baskıdan önce

Kanca açıklığını ranza borusunun dış çapıyla, haznenin iç ölçülerini kılıflı telefonla karşılaştır. 90 mm gövdenin dış genişliğidir. Gerekli uyarlamalardan sonra Inventor modelini milimetre birimiyle STL olarak dışa aktar.

## Modelleme adımları

1. Ana gövde: dikdörtgen sketch, **7 mm** extrude (ranzaya yaslanan destek)
2. Hazne: ön yüzeyde sketch + extrude, ardından **Shell** ile içi boşaltıldı (**3 mm** duvar)
3. Kanca: yan kenarda boru çapına göre sketch, gövde genişliği (90 mm) kadar extrude
4. Kablo deliği: **Slot** profili, extrude cut
5. Sağlamlaştırma: kanca ile gövde arasına **WorkPlane** üzerinde **Rib** (yük altında esnemesin), **Fillet** (telefon çizilmesin, baskıda gerilme azalsın) ve **Chamfer**

Model ağacında Sketch, Extrude, Shell, Rib, Fillet, Chamfer, WorkPlane ve Slot dahil 10'dan fazla işlem var.

## Dosyalar

| Yol | Açıklama |
|---|---|
| [Ranza_Telefon_Askisi.ipt](cad/Ranza_Telefon_Askisi.ipt) | Inventor parça dosyası |
| [PDF](rapor/Ranza%20Telefon%20Askisi%20Proje%20Raporu.pdf) · [DOCX](rapor/VIZE%20Ranza%20Telefon%20Askisi%20Proje%20Raporu.DOCX) | Proje raporu (PDF ve DOCX) |

## Ders

Bilgisayar Destekli Çizim, Bursa Uludağ Üniversitesi TBMYO, Robotik ve Yapay Zeka (Nisan 2026).
