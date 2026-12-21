<h1 align="center">Elektronik Laboratuvarı · Çalışma sitesi</h1>

<p align="center">
  <b>Diyottan MOSFET'e: elektronik deneylerini ezberden kurmayı, ölçmeyi ve fiziğini anlatmayı öğren.</b><br>
  Akdeniz Üniversitesi Fizik · elektronik laboratuvarı (Deney 1–9) için final çalışma notları.
</p>

<p align="center">
  <a href="https://yigitkasap.github.io/elektronik-laboratuvari/"><img alt="Canlı site" src="https://img.shields.io/badge/canl%C4%B1%20site-a%C3%A7-1b7d44?style=for-the-badge"></a>
</p>
<p align="center">
  <img alt="Astro: 7" src="https://img.shields.io/badge/Astro-7-1d2733?style=flat-square&logo=astro&logoColor=white">
  <img alt="çizimler: matplotlib" src="https://img.shields.io/badge/%C3%A7izimler-matplotlib-1d2733?style=flat-square">
  <img alt="simülasyon: Devre Simülatörü" src="https://img.shields.io/badge/sim%C3%BClasyon-Devre%20Sim%C3%BClat%C3%B6r%C3%BC-1d2733?style=flat-square">
  <img alt="dil: Türkçe" src="https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-c0392b?style=flat-square">
  <img alt="içerik lisansı: CC BY-SA 4.0" src="https://img.shields.io/badge/i%C3%A7erik%20lisans%C4%B1-CC%20BY--SA%204.0-1d2733?style=flat-square">
</p>

<p align="center">
  <a href="https://yigitkasap.github.io/elektronik-laboratuvari/"><b>Deneyler</b></a> ·
  <a href="https://yigitkasap.github.io/elektronik-laboratuvari/deney/U/"><b>Uygulama kartları</b></a> ·
  <a href="https://yigitkasap.github.io/elektronik-laboratuvari/deney/F/"><b>Formül kağıdı</b></a> ·
  <a href="https://yigitkasap.github.io/devre-simulatoru/"><b>Devre Simülatörü</b></a>
</p>

<p align="center"><img alt="Ana sayfa: Elektronik deneyleri, Deney 1 ve 2 ders listesi" src="readme/ana.jpg" width="100%"></p>

## Neden?

Laboratuvar finalinde yalnız devrenin adı verilir: devre şemasız, ezberden kurulur, ölçüm alınır, sonra
kullanılan her elemanın fiziği sorulur. Bu site her deney için üç soruyu cevaplamak üzere yapıldı:
eleman nasıl çalışır, devre nasıl çalışır, neyi neden ölçüyorum? Her bölüm hesaplanmış bir çizimle başlar,
breadboard'a hangi sırayla ne takılacağını adım adım verir ve sonunda kendini sınayabileceğin sorular vardır.

## Neler var?

<table>
  <tr>
    <td width="50%" valign="top">
      <img alt="Deney 8 dersi: devre kurulumu bölümü, şema ve adımlar" src="readme/ders.jpg"><br>
      <b>Deney 1–9 dersleri</b><br>
      Diyot karakteristikleri, doğrultucular, kenetleyici ve gerilim katlayıcı, kırpıcılar, JFET, FET/BJT/MOSFET yükselteçleri ve transistör anahtar. Her deneyde elemanın fiziği, kurulum, osiloskop ayarları, beklenen ekran, hata kaynakları ve sınav soruları.
    </td>
    <td width="50%" valign="top">
      <img alt="Deney 8 sayfasında gömülü devre simülatörü: IRF510 ortak kaynaklı yükselteç" src="readme/simulasyon.jpg"><br>
      <b>Deneyi simüle et</b><br>
      Her deney sayfasında föydeki devrenin hazır örneği <a href="https://yigitkasap.github.io/devre-simulatoru/">Devre Simülatörü</a> ile açılır: fonksiyon üreteci, güç kaynağı ve iki kanallı osiloskopla aynı ölçümü tarayıcıda yap.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img alt="Deney 8 uygulama kartı: malzeme, bağlantı sırası, ayarlar" src="readme/kart.jpg"><br>
      <b>Uygulama kartları</b><br>
      Deney başına tek sayfa: malzeme, bağlantı sırası, prob ve toprak yerleri, cihaz ayarları, ölçüm tablosu, hesap ve sık yapılan hatalar.
    </td>
    <td width="50%" valign="top">
      <img alt="Formül kağıdı: her deney ayrı renkte" src="readme/formul.jpg"><br>
      <b>Formül kağıdı</b><br>
      Dokuz deneyin bağıntıları tek sayfada, her deney ayrı renkte, sayısal örnekleriyle. Sonunda direnç renk kodları.
    </td>
  </tr>
</table>

Her deneyin dersleri tek bir **PDF** olarak da indirilebilir. Sorulara verdiğin cevaplar yalnız kendi tarayıcında saklanır.

## Önemli not

- **Kişisel çalışma notudur, hocanın onayından geçmemiştir.** Resmî föy ve hocanın anlatımı her zaman önceliklidir.
- Föyde olmayan bilgi "föyde yok", doğrulanamayan bilgi "belirsiz" diye işaretlenir. Föy ile laboratuvardaki uygulama ayrıştığında ikisi de yazılır.
- Sayılar Python ile ayrıca hesaplanıp denetlendi; dersler ve kartlar bağımsız bir fizik denetiminden geçti.

## Bu depo

Bu depoda sitenin **derlenmiş** dosyaları var; site GitHub Pages ile buradan yayımlanır. Kaynak ayrı bir depoda tutuluyor.

- `deney/`: deney sayfaları (ders listesi ve gömülü simülasyon), uygulama kartları (`deney/U/`) ve formül kağıdı (`deney/F/`)
- `ders/`: bölüm bölüm dersler
- `cizim/`: devre şemaları, grafikler ve beklenen ekran çizimleri
- `indir/`, `pdf/`: PDF'ler
- `readme/`: bu dosyadaki görseller

Yapım: Astro; çizimler matplotlib ile, her biri ayrı bir Python betiğinden üretildi. Sorun ya da öneri için [Issues](../../issues).

## English

Turkish study site for the electronics teaching lab at Akdeniz University (experiments 1–9: diode characteristics,
rectifiers, clampers and voltage doubler, clippers, JFET, FET/BJT/MOSFET amplifiers, transistor switch): step-by-step
lessons with wiring order, oscilloscope settings and self-check questions, one-page lab cards, a formula sheet, and each
circuit embedded from the [Devre Simülatörü](https://yigitkasap.github.io/devre-simulatoru/) browser circuit simulator.
Personal study notes, not reviewed by the instructor.

## Lisans

**İçerik: [CC BY-SA 4.0](LICENSE).** Dersler, sorular, çizimler, PDF belgeleri ve ekran görüntüleri Creative Commons Atıf-AynıLisanslaPaylaş 4.0 lisansıyla paylaşılır.
HTML sayfalarının içindeki metinler de bu kapsamdadır.

- **Serbestsin:** kopyalayabilir, dağıtabilir, değiştirebilir, üzerine yenisini yapabilirsin; ticari kullanım dahil.
- **Atıf zorunlu:** kaynağı belirtmeli, değişiklik yaptıysan bunu söylemelisin. Atıf: *Mehmet Yiğit Kasap, Elektronik Laboratuvarı çalışma sitesi, https://yigitkasap.github.io/elektronik-laboratuvari/*.
- **Aynı lisansla paylaşma zorunlu:** türettiğin içeriği başkalarıyla paylaşırsan, onu da CC BY-SA 4.0 (ya da uyumlu bir lisans) ile paylaşmak zorundasın; kapalı bir lisansa çeviremezsin.

**Yazılım kodu: © 2026 Mehmet Yiğit Kasap, tüm hakları saklıdır.** Kök dizindeki `LICENSE` dosyası yalnız içeriği kapsar.
Sayfa şablonları, CSS ve JavaScript CC BY-SA 4.0 kapsamında değildir; yazılı izin olmadan kopyalanamaz,
değiştirilemez ve yeniden kullanılamaz. Gömülü Devre Simülatörü kendi lisansındadır.

Üçüncü taraf kütüphaneler ve yazı tipleri kendi lisanslarındadır: [NOTICE.md](NOTICE.md).
