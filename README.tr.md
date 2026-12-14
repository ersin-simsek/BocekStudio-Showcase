[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# BocekStudio

Instagram'da KPSS'ye yönelik eğitici videolar hazırlarken video kesme, görüntü kalitesini artırma ve altyazı oluşturma gibi işlemler için farklı araçlar kullanıyordum.

Bu işlemleri tek bir uygulamada bir araya getirerek video hazırlama sürecimi kolaylaştırmak istedim. BocekStudio, bu ihtiyaçtan ortaya çıkan bir Windows masaüstü uygulamasıdır. Videoları düzenlemeyi, görüntü kalitesini iyileştirmeyi, otomatik altyazı hazırlamayı ve birden fazla videoyu sırayla işlemeyi sağlıyor.

![Sentetik test klibiyle BocekStudio kuyruğu](screenshots/studio.jpg)

*v2.1.1 sürümünden, sentetik bir test klibiyle alınmış ekran görüntüsü. [Yan yana kare karşılaştırması](screenshots/comparison.jpg)*

## Nasıl çalışıyor?

1. Klipleri sıraya alın ve kesme aralığını, çıktı biçimini ve görüntü iyileştirme ayarlarını seçin.
2. Bir kareyi veya kısa bir bölümü önizleyin, oluşturulan altyazıları kontrol edin ve gerekirse düzeltin.
3. Kuyruğu işleyin; dışa aktarılan videoları ve altyazı dosyalarını kontrol edin.

## Özellikler

- Birden fazla klibi sıraya alma, kesme aralıklarını ayarlama ve kareleri yan yana karşılaştırma.
- Standart ölçekleme veya Real-ESRGAN ile isteğe bağlı GPU destekli görüntü iyileştirme.
- Yerel Türkçe konuşma tanımayla hazırlanan taslak altyazılar; gözden geçirildikten sonra SRT veya ASS olarak dışa aktarma.
- İşlenen videoları MP4 olarak dışa aktarma ve kuyruğun tamamını tek seferde işleme.

## Teknolojiler

**C# · WinForms · JavaScript (Node.js) · FFmpeg / FFprobe · Real-ESRGAN · whisper.cpp**

WinForms arayüzü kuyruğu ve inceleme ekranlarını yönetir. JavaScript katmanı; medya inceleme, görüntü iyileştirme, altyazı ve dışa aktarma adımlarını bu araçlar üzerinden yürütür.

## Katkım ve projenin durumu

Projenin fikrini, ihtiyaçlarını ve tasarım kararlarını belirledim. Geliştirme sürecinde yapay zekâ destekli araçlardan yararlandım ve uygulamayı test ederek gerekli iyileştirmeleri yaptım. Bu projede ürün gereksinimleri, tasarım kararları, testler ve yinelemeli geliştirme üzerinde çalıştım; yazılımın geliştirilmesinde OpenAI Codex'ten yararlanıldı.

Bu depo yalnızca herkese açık bir tanıtım sayfasıdır. Uygulamanın kaynak kodu ve kurulum paketleri özeldir; buradan indirilecek bir dosya yoktur.
