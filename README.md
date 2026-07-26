# 🚀 Minecraft Easy Launcher

**Minecraft Easy Launcher**, C# Windows Forms ile geliştirilmiş, kullanıcı dostu, mod indirme destekli ve özelleştirilebilir bir Minecraft başlatıcısıdır. 

Gelişmiş Modrinth API entegrasyonu sayesinde modları manuel indirmekle uğraşmadan doğrudan launcher içinden Forge uyumlu modları arayabilir ve tek tıkla `mods` klasörünüze indirebilirsiniz.

---

## ✨ Öne Çıkan Özellikler

- 🎮 **Esnek Giriş Seçenekleri:** Hem Microsoft Hesabı ile güvenli giriş hem de Offline (Kullanıcı Adı) giriş desteği.
- 📁 **Özel Dizin Desteği:** Oyun dosyalarınızı varsayılan `%appdata%\.minecraft` yerine istediğiniz özel bir dizine (`D:\Mc Java` vb.) kurabilme ve çalıştırma.
- 🌐 **Mojang Sunucu İndirmeleri:** İstediğiniz Minecraft sürümünü ve Forge yükleyicisini doğrudan Mojang/Forge sunucularından indirip kurma.
- 🧩 **Modrinth Mod Yöneticisi:** 
  - Doğrudan launcher içinden Modrinth kütüphanesinde arama yapma.
  - Sadece seçili Minecraft sürümünüze ve **Forge** mod yükleyicisine özel filtreleme.
  - Fabric modlarının Forge ile karışmasını engelleyen akıllı sürüm kontrolü.
- 💾 **Ayarların Kaydedilmesi:** Son seçilen kullanıcı adı, sürüm ve dizin tercihlerinin otomatik hatırlanması.

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

- **Language / Framework:** C# / .NET Windows Forms
- **Launcher Core:** [CmlLib.Core](https://github.com/CmlLib/CmlLib.Core)
- **Forge Installer:** CmlLib.Core.Installer.Forge
- **API:** Modrinth REST API (v2)

---

## 🚀 Kurulum ve Çalıştırma

### Hazır Sürümü Kullanma
1. [Releases](../../releases) sayfasından en son yayınlanan sürümü indirin.
2. Zip dosyasını bir klasöre çıkarın.
3. `MinecraftLauncher.exe` dosyasını çalıştırın.

### Kaynak Koddan Derleme
1. Bu depoyu klonlayın:
   ```bash
   git clone [https://github.com/TRServer-Inc/Minecraft-Easy-Launcher.git](https://github.com/TRServer-Inc/Minecraft-Easy-Launcher.git)
