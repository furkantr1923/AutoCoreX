AutoCore X’i .NET 10 ve .NET MAUI Blazor Hybrid ile C# kullanarak geliştirdim. Uygulama, telefonu ELM327 OBD-II adaptörüne klasik Bluetooth (SPP/RFCOMM) üzerinden bağlıyor ve aracın ECU’sundan yalnızca okuma yapıyor: Mod 01 ile canlı veri (devir, hız, sıcaklık, voltaj vb.), Mod 03 ile arıza kodları. Arıza kodları için 77 kodluk bir Türkçe sözlük hazırladım. Bakım, yakıt ve yolculuk kayıtları telefonda SQLite veritabanında tutuluyor. Uygulama tamamen çevrimdışı çalışıyor, hesap gerektirmiyor. Yakıt tüketimini depo-full yöntemiyle hesaplıyor, yolculukları MAUI Geolocation ile kaydediyor, PDF raporu da Android’in yerleşik PdfDocument API’siyle oluşturuyor. Şasi numarası Android Keystore korumalı SecureStorage’da şifreli duruyor. Arayüzdeki göstergeleri SVG ve CSS animasyonlarıyla çizdim. Sesleri dosya eklemeden Web Audio API ile kodda ürettim.

---

## 🔒 Kaynak kod ve lisans

Bu depo projenin **vitrin sürümüdür**. Arayüz katmanı, belgeler, ekran görüntüleri ve proje iskeleti paylaşılmıştır;
uygulamanın **çekirdek kodu** (iş mantığı, servisler, veri katmanı, algoritmalar ve testler) kapalı kaynaktır ve bu depoda yer almaz.

**© 2026 Furkan Baykal — Tüm hakları saklıdır.** İzinsiz kopyalama, dağıtım ve kullanım yasaktır ([LICENSE](LICENSE)).
Kodun tamamına erişim, kullanım izni veya iş birliği için [GitHub profilim](https://github.com/furkantr1923) üzerinden iletişime geçebilirsiniz.
