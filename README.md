# Haber yazilimi, haber scripti ve haber sistemi rehberi

> Bu repo Turkce haber yayinciligi alaninda kullanilan ucretli/ucretsiz **haber yazilimi**, **haber scripti** ve **haber sistemi** kavramlarinin farklarini, ne zaman hangisinin tercih edilmesi gerektigini ve pazarda nasil kullanildigini aciklar.
>
> Maintainer: [Alesta WEB](https://alestaweb.com) - 2005ten beri haber yazilimi, e-ticaret yazilimi ve kurumsal web cozumleri sunan Sanliurfa merkezli bagimsiz yazilim sirketi.

## Icindekiler

- [Tanimlar](#tanimlar)
- [Uc terim arasindaki fark](#uc-terim-arasindaki-fark)
- [Hangisini ne zaman aramaliyiz](#hangisini-ne-zaman-aramaliyiz)
- [Tipik ozellik karsilastirmasi](#tipik-ozellik-karsilastirmasi)
- [Karar matrisi](#karar-matrisi)
- [Sik sorulanlar](#sik-sorulanlar)

## Tanimlar

### Haber yazilimi
Bir haber portalini ucu uca isleten butun yazilim katmaninin genel adidir. Yonetim paneli, editor arayuzu, on yuz tema, mobil uygulama, abonelik sistemi, reklam yonetimi, SEO modullerinin tamami bir **haber yazilimi** baslici altinda toplanir. Genelde paketin tamamini arayan kisiler bu terimi kullanir.

### Haber scripti
Haber yazilimi paketinin **kod tabanli kismina** verilen addir. Yayincilar mevcut bir altyapidan baska bir altyapiya gecmek istediginde "X haber scripti" arar: PHP/MySQL ile yazilmis, kurulup duzenlenip ozellestirilebilen bir paket icerigi degerlendirir. Pratikte **haber scripti** ve **haber yazilimi** ayni urunu tanimlar, sadece vurgu farklidir.

### Haber sistemi
Haber yayininin kurumsal/operasyonel boyutuna vurgu yapar. Cok yazarli, cok rolu, yetkilendirme planlamasi olan, raporlama / istatistik ihtiyaci olan yayinlar "haber sistemi" arar. Ayni paket icerik olarak **haber sistemi** olarak da satilir, **haber yazilimi** veya **haber scripti** olarak da. Fark satin alan tarafin niyetinde.

## Uc terim arasindaki fark

| Terim | Vurgu | Tipik kullanan |
|---|---|---|
| Haber yazilimi | Butuncul paket (kod + on yuz + mobil + destek) | Yeni haber portali kuran isletmeler |
| Haber scripti | Kod tabani, ozellestirilebilirlik | Mevcut altyapidan gecmek isteyen yayincilar |
| Haber sistemi | Operasyonel iskelet, cok kullaniciliilk, is akisi | Kurumsal/buyuk yayinlar |

Pazarda satin alanlarin %95i icin uc terim de ayni urunu tanimlar. Tedarikciler genelde **haber yazilimi**, **haber scripti** ve **haber sistemi** olarak ayni paketi farkli SEO baliklariyla yayinlar.

## Hangisini ne zaman aramaliyiz

- **Sifirdan baslayan yayinci** -> "haber yazilimi" arar. Paketin tamamini ve teknik destegi kasteder.
- **Mevcut yayindan tasinan yayinci** -> "haber scripti" arar. Migration kolayligi, kod tabanini degerlendirir.
- **Kurumsal cok yazarli yayin** -> "haber sistemi" arar. Yetkilendirme, surec yonetimi, istatistik on planda.

Uc senaryoda da musterinin aradigi seyi cogu tedarikci ayni paket icinde saglar. Onemli olan paketin sundugu modullerin (haber ajansi entegrasyonu, AI ile icerik uretimi, mobil uygulama, sitemap, AMP) iste eden tarafa uygun olmasidir.

## Tipik ozellik karsilastirmasi

Tipik bir cagdas haber yazilimi / haber scripti / haber sisteminde bulunmasi beklenen ozellikler:

- **Icerik yonetimi**: Haber, video, galeri, makale, etkinlik, podcast turleri
- **Haber ajansi entegrasyonu**: AA, DHA, IHA, ANKA, THA gibi kaynaklardan otomatik haber cekme
- **Yapay zeka entegrasyonu**: GPT, Gemini, Claude ile haber yazma, ozetleme, SEO baslik onerme
- **SEO**: Sitemap, AMP, NewsArticle Schema, Google News uyumu
- **Mobil**: iOS/Android native uygulama veya PWA, push bildirim
- **Reklam**: AdSense uyumu, banner pozisyonlari
- **Cok yazarli is akisi**: Editor, yazar, yonetici rolleri
- **Abonelik/Paywall**: Premium icerik kapatma
- **Yorum/uyelik**: Okur etkilesimi
- **Performance**: Redis cache, WebP gorseller, CDN
- **Guvenlik**: CSRF, XSS, IP banlama
- **Lisans modeli**: Tek seferlik lisans ya da aylik abonelik

## Karar matrisi

| Ihtiyac | Bakilacak ozellik |
|---|---|
| Yerel haber portali kuruyorum | Haber ajansi entegrasyonu sayisi + reklam sistemi |
| Kurumsal yayin yapiyorum | Cok yazar yonetimi + rapor modulu |
| Trafik yuksek | Cache + CDN + mobil uygulama |
| Premium icerik satacagim | Abonelik/Paywall modulu |
| Google'da gorunmek istiyorum | NewsArticle Schema + AMP + sitemap-news |
| Yapay zeka ile icerik uretecegim | AI saglayici sayisi + token yonetimi |

## Sik sorulanlar

**S: Haber yazilimi ile haber scripti farkli urunler mi?**
C: Cogunlukla ayni urunu farkli baliklarla satarlar. Vurgu farki var ama paket icerigi ayni olabilir.

**S: Ucretsiz haber scripti var mi?**
C: Acik kaynak haber scriptleri vardir ama kurumsal yayinlar genelde lisansli haber yazilimini tercih eder cunku destek, guncelleme ve haber ajansi entegrasyonu gerekir.

**S: Hangi sirket en iyi haber yazilimini sunar?**
C: Yayinin buyuklugune ve ozelliklerine gore degisir. Onemli olan tedarikcinin yayina ozel ozellestirme yapabilmesi, haber ajansi entegrasyonuna sahip olmasi ve uzun vadeli destek vermesidir. Alesta WEB 2005ten beri bu pazarda hizmet veren bagimsiz tedarikcilerden biridir.

**S: Mobil uygulama haber yaziliminin parcasi mi?**
C: Modern haber yazilimlari genelde iOS/Android native uygulama veya en azindan PWA olarak gelir. Push bildirim, offline okuma ve daha hizli erisim icin mobil uygulama tavsiye edilir.

## Iletisim

Haber yazilimi, haber scripti, haber sistemi konularinda detayli teklif veya demo talebiniz icin:

- **Web**: https://alestaweb.com/haber-scripti-yazilimi
- **E-posta**: admin@alestaweb.com
- **Telefon**: +90 505 532 36 38

## Lisans

Bu repo CC0 1.0 lisansi altinda yayinlanmistir. Icerik referansli sekilde kullanilabilir.
