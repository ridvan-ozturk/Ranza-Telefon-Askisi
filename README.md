# Ranza için telefon askısı

Üst ranzada yatarken telefonu koyacak yer bulamıyordum. Bilgisayar Destekli Çizim dersinde bunun için ranza borusuna asılan bir telefon askısı çizdim. Autodesk Inventor’da tek parça olarak modelledim, böylece takmak için vida gerekmiyor.

| Inventor modeli | Ranzaya asılmış hali |
|---|---|
| ![CAD](images/ranza_cad.png) | ![Ranzada](images/ranza_photo1.jpg) |

![Telefon takılı](images/ranza_photo2.jpg)

## Ölçüleri nasıl aldım?

Önce kumpasla ranza borusunun çapını ölçtüm. Telefonu da kılıfıyla ölçtüm. Telefonun kolayca düşmemesi için hazneyi derin tuttum. Alttaki açıklıktan da şarj kablosu geçiyor.

## Inventor’da nasıl çizdim?

1. Ranzaya yaslanan dikdörtgen gövdeyi `Extrude` ile 7 mm kalınlığa getirdim.
2. Ön tarafa telefonun gireceği hazneyi ekledim. `Shell` ile içini boşaltıp duvarları 3 mm bıraktım.
3. Yan görünüşte borunun ölçüsüne göre kancayı çizdim ve gövde boyunca 90 mm uzattım.
4. Şarj kablosu için `Slot` ile çizdiğim kısmı kestim.
5. Kancayla gövdenin birleştiği yere `WorkPlane` ve `Rib` ile destek ekledim. Kenarları `Fillet` ve `Chamfer` ile düzelttim.

## Neleri geliştirirdim?

İlk tasarımda gövdeyi ve telefon haznesini geniş tuttum. Bu yüzden askı biraz blok gibi duruyor. Özellikle arka yüzeyin ve yan duvarların bazı kısımları gereğinden fazla yer kaplıyor.

Tekrar çizsem kancayı ve telefonu tutan yerleri koruyup geniş yüzeyleri küçültürdüm. Kenarları da biraz daha yuvarlatırdım. Böylece askı daha sade görünür ve baskıda daha az filament kullanarak maliyeti düşürmek mümkün olur. Yeni tasarımı basıp telefonun ve kancanın yerinde sağlam durduğunu kontrol ederdim.

## Kendin basmak istersen

Çizimdeki **90 mm gövdenin dış genişliği**. Baskıdan önce kendi telefonunun kılıflı ölçülerini haznenin içiyle, borunun çapını da kanca açıklığıyla karşılaştır. Depoya Inventor dosyasını koydum. Ölçüleri uyarladıktan sonra modeli milimetre cinsinden STL olarak dışa aktarabilirsin.

## Dosyalar

| Yol | Açıklama |
|---|---|
| [Ranza_Telefon_Askisi.ipt](cad/Ranza_Telefon_Askisi.ipt) | Inventor parça dosyası |
| [PDF](rapor/Ranza%20Telefon%20Askisi%20Proje%20Raporu.pdf) · [DOCX](rapor/VIZE%20Ranza%20Telefon%20Askisi%20Proje%20Raporu.DOCX) | Proje raporu (PDF ve DOCX) |

## Ders

Bilgisayar Destekli Çizim, Bursa Uludağ Üniversitesi TBMYO, Robotik ve Yapay Zekâ (Nisan 2026).
