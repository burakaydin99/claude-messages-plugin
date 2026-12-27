# Claude Messages: Claude Code eklentisi

Okunmamış mesajın olduğunda Claude Code, yazdığın ilk mesajın yanıtında tek cümleyle haber verir.
Mesajın içeriği, başlığı ya da dosya adı bildirimde yer almaz; yalnızca kaç kayıt olduğu, kimden geldiği ve türü söylenir.

## Kurulum

1. claude.ai'de Ayarlar → Connectors → özel connector ekle. Adres olarak panelin Ayarlar sayfasındaki connector adresini yapıştır ve giriş yap.
2. Eklentiyi kur:
   - **Masaüstü uygulaması ya da tarayıcı:** Plugins → Add → Add marketplace, URL kutusuna `burakaydin99/claude-messages-plugin` yaz, Sync de, sonra listeden `posta` eklentisini kur.
   - **Terminal ya da VS Code:** Claude Code içinde sırayla yaz:

     ```
     /plugin marketplace add burakaydin99/claude-messages-plugin
     /plugin install posta@mesajlar
     ```

Node.js, anahtar ya da ayar dosyası gerekmez.

## Bilinen sınırlar

- Claude ilk seferde hatırlatma aracını çağırmak için izin isteyebilir; "her zaman izin ver" demek yeterlidir.
- Bulut oturumlarında (claude.ai/code) eklentiler yüklenmez; orada "posta" yazarak bakılır.
- Haber, oturum açılır açılmaz değil, ilk mesajını yazdığında gelir.
