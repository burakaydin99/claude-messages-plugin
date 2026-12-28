# Claude Messages: Claude Code eklentisi

Okunmamış mesajın olduğunda Claude Code, yazdığın ilk mesajın yanıtında tek cümleyle haber verir.
Mesajın içeriği, başlığı ya da dosya adı bildirimde yer almaz; yalnızca kaç kayıt olduğu, kimden geldiği ve türü söylenir.

## Kurulum

**1. adım: Claude'a bağla.** claude.ai'de Ayarlar → Connectors → özel connector ekle. Adres olarak panelin Ayarlar sayfasındaki connector adresini yapıştır ve giriş yap.

**2. adım: Eklentiyi kur.** İki yoldan biri:

- Claude'da (tarayıcı ya da masaüstü uygulaması): Plugins → Add → Add marketplace, kutuya `burakaydin99/claude-messages-plugin` yaz, Sync de, sonra listeden Posta eklentisini açıp Add ile ekle.
- Terminalde tek satır (PowerShell, macOS, Linux):

  ```
  claude plugin marketplace add burakaydin99/claude-messages-plugin; claude plugin install posta@mesajlar
  ```

  Claude Code'un içinden kuracaksan iki satırı ayrı ayrı yaz:

  ```
  /plugin marketplace add burakaydin99/claude-messages-plugin
  /plugin install posta@mesajlar
  ```

**3. adım: Dene.** Masaüstü uygulamasını bir kez kapatıp aç. Yeni bir oturumda "selam" yaz; okunmamış mesajın varsa Claude söyler.

Node.js, anahtar ya da ayar dosyası gerekmez.

## Bilinen sınırlar

- Claude ilk seferde hatırlatma aracını çağırmak için izin isteyebilir; "her zaman izin ver" demek yeterlidir.
- Terminalden kurulum yalnızca o bilgisayara kurar; Claude'daki Plugins penceresinden kurulum hesabına bağlanır.
- Haber, oturum açılır açılmaz değil, ilk mesajını yazdığında gelir.
