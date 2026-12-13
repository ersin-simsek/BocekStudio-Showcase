[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# BocekStudio

## Projeye genel bakış

BocekStudio, eğitici videolar hazırlamak için geliştirilmiş bir Windows masaüstü uygulamasıdır. Düzenleme, görüntü iyileştirme, altyazı inceleme ve toplu dışa aktarma adımlarını tek akışta bir araya getirir.

## Projenin çıkış noktası

BocekStudio, Instagram'da yürüttüğüm KPSS Böcek adlı eğitici içerik projesinin video hazırlama sürecini kolaylaştırmak amacıyla ortaya çıktı.

Düzenli olarak eğitim videoları hazırlarken video kesme, görüntü kalitesini artırma, altyazı oluşturma ve uygun formatta dışa aktarma gibi tekrarlanan işlemlerle karşılaşıyordum.

Bu işlemler için farklı programlar kullanmak yerine ihtiyaç duyduğum özellikleri tek bir masaüstü uygulamasında bir araya getirmek istedim.

BocekStudio; video işleme, isteğe bağlı GPU destekli görüntü iyileştirme, otomatik altyazı oluşturma ve toplu video işleme özelliklerini bir araya getiriyor. Proje, kendi çalışma sürecimde karşılaştığım ihtiyaçlara teknoloji ve yapay zekâ destekli geliştirme araçlarıyla çözüm üretme yaklaşımımı yansıtıyor.

## Başlıca özellikler

- Birden fazla klibi sıraya alın, kesme aralıklarını ayarlayın, kısa bir bölümü önizleyin veya kareleri karşılaştırın.
- Standart ölçekleme veya Real-ESRGAN ile isteğe bağlı GPU destekli görüntü iyileştirme kullanın.
- Yerel Türkçe konuşma tanımayla taslak altyazı oluşturun, inceleyin ve SRT ya da ASS olarak dışa aktarın.
- İşlenen videoları MP4 olarak dışa aktarın ve kuyruğu toplu çalıştırın.

## Ekran görüntüleri

Ekran görüntüleri v2.1.1 sürümünde sentetik bir test klibiyle çekildi.

![Sentetik kliple uygulama kuyruğu](screenshots/studio.jpg)

[Sentetik test deseniyle yan yana kare önizlemesi](screenshots/comparison.jpg)

## Genel iş akışı

1. Klipleri sıraya alın ve kesme aralığını, çıktı biçimini ve görüntü iyileştirme ayarlarını seçin.
2. Bir kareyi veya kısa bölümü önizleyin ve gerekiyorsa oluşturulan altyazıları gözden geçirin.
3. Kuyruğu işleyin, dışa aktarılan videoyu ve altyazıları kontrol edin.

## Teknolojiler

- Windows masaüstü arayüzü için C# ve WinForms.
- Medya işleme adımlarını yönetmek için Node.js üzerinde JavaScript.
- Medya inceleme, kesme, ölçekleme, altyazı oluşturma ve kodlama için FFmpeg ve FFprobe.
- İsteğe bağlı GPU destekli görüntü iyileştirme için Vulkan ile Real-ESRGAN. Yerel konuşma tanıma için whisper.cpp.

## Genel mimari

WinForms arayüzü kuyruğu ve inceleme ekranlarını yönetir. JavaScript işleme katmanı, ilgili araçlarla medya inceleme, görüntü iyileştirme, altyazı ve dışa aktarma adımlarını yürütür.

## Katkılarım

Proje kapsamında ürün fikri, gereksinimlerin belirlenmesi, tasarım kararları, testler ve iyileştirme süreçlerini yönettim. Yazılımın geliştirilmesinde OpenAI Codex'ten yararlandım.

## Proje durumu

Bu portföy tanıtımı, dokümantasyon ve sentetik örnekler içerir. Uygulamanın kaynak kodu ve kurulum paketleri özeldir.
