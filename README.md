# KeyDefender - Anti-Keylogger Koruma Sistemi

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Security](https://img.shields.io/badge/Security-4285F4?style=for-the-badge&logo=security&logoColor=white)

## 🛡️ Proje Hakkında

**KeyDefender**, kötü amaçlı keylogger yazılımlarına karşı koruma sağlamak için geliştirilmiş açık kaynak kodlu bir güvenlik sistemidir.

## ✨ Özellikler

### 🔍 Proaktif Koruma
- **Gerçek zamanlı sistem izleme**
- **Şüpheli proses tespiti**
- **API hook taraması**
- **Bellek analizi**

### 📊 Sistem Analizi
- **Çalışan proseslerin davranış analizi**
- **Ağ bağlantıları izleme**
- **Dosya sistemi değişiklik takibi**
- **Kayıt defteri (registry) koruması**

### 🚨 Uyarı Sistemi
- **Anlık güvenlik bildirimleri**
- **Detaylı günlük kayıtları**
- **E-posta/SMS uyarıları**
- **Kullanıcı dostu arayüz**

## 📋 Sistem Gereksinimleri

| Özellik | Minimum | Önerilen |
|---------|---------|-----------|
| İşletim Sistemi | Windows 10 | Windows 11 |
| RAM | 4 GB | 8 GB |
| İşlemci | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| Disk Alanı | 500 MB | 1 GB |

## 🚀 Hızlı Kurulum

### Yöntem 1: Installer ile Kurulum
```bash
# Son sürümü indirin
KeyDefender_Setup.exe --install --silent
```

### Yöntem 2: Manuel Kurulum
```powershell
# GitHub'dan klonlayın
git clone https://github.com/yourusername/KeyDefender.git

# Gerekli paketleri yükleyin
cd KeyDefender
dotnet restore

# Projeyi derleyin
dotnet build --configuration Release
```

## ⚙️ Yapılandırma

### Temel Ayarlar (appsettings.json)
```json
{
  "ProtectionSettings": {
    "RealTimeMonitoring": true,
    "ScanInterval": 5000,
    "HeuristicAnalysis": true,
    "CloudAnalysis": false
  },
  "NotificationSettings": {
    "EmailAlerts": false,
    "SoundAlerts": true,
    "PopupAlerts": true
  },
  "ScanSettings": {
    "DeepScan": false,
    "ScanArchives": true,
    "MaxFileSize": 50
  }
}
```

## 🎯 Kullanım

### Komut Satırı Arayüzü
```bash
# Tam sistem taraması
KeyDefender.exe --scan --full

# Gerçek zamanlı koruma başlatma
KeyDefender.exe --start --protection

# Şüpheli prosesleri listeleme
KeyDefender.exe --processes --suspicious

# Günlükleri görüntüleme
KeyDefender.exe --logs --today
```

### Grafik Arayüzü
```bash
# GUI modunda başlat
KeyDefender.exe --gui
```

## 🏗️ Proje Yapısı

```
KeyDefender/
├── src/
│   ├── Core/
│   │   ├── Scanner/
│   │   ├── Monitor/
│   │   └── Analyzer/
│   ├── UI/
│   │   ├── Console/
│   │   └── Graphical/
│   └── Common/
│       ├── Models/
│       └── Utilities/
├── tests/
├── docs/
└── tools/
```

## 🔧 Geliştirici Rehberi

### Geliştirme Ortamı Kurulumu
```bash
# Gerekli araçları yükleyin
choco install visualstudio2022community
choco install git

# Depoyu klonlayın
git clone https://github.com/yourusername/KeyDefender.git

# Çözüm dosyasını açın
start KeyDefender.sln
```

### Test Çalıştırma
```bash
# Birim testleri
dotnet test

# Entegrasyon testleri
dotnet test --filter "Category=Integration"

# Performans testleri
dotnet test --filter "Category=Performance"
```

## 🤝 Katkıda Bulunma

### Katkı Süreci
1. Fork oluşturun
2. Feature branch oluşturun (`git checkout -b feature/AmazingFeature`)
3. Commit yapın (`git commit -m 'Add AmazingFeature'`)
4. Branch'i push edin (`git push origin feature/AmazingFeature`)
5. Pull Request oluşturun

### Kod Standartları
- [C# Coding Conventions](https://docs.microsoft.com/tr-tr/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [Clean Code Principles](https://github.com/thangchung/clean-code-dotnet)

## 📊 Performans Metrikleri

| Senaryo | CPU Kullanımı | Bellek Kullanımı | Tarama Süresi |
|---------|---------------|------------------|---------------|
| Hızlı Tarama | <%2 | ~50 MB | <30 sn |
| Tam Tarama | <%5 | ~100 MB | <5 dk |
| Gerçek Zamanlı | <%1 | ~30 MB | Sürekli |

## 🐛 Hata Bildirme

Hata bildirimi için [GitHub Issues](https://github.com/yourusername/KeyDefender/issues) sayfasını kullanın.

**Hata bildirim şablonu:**
```markdown
## Açıklama
[Net hata açıklaması]

## Adımlar
1. [Adım 1]
2. [Adım 2]
3. [Gözlemlenen davranış]

## Beklenen Davranış
[Beklenen sonuç]

## Ekran Görüntüleri
[Varsa ekran görüntüleri]

## Ortam
- OS: [Windows 10/11]
- Version: [KeyDefender sürümü]
```

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır - detaylar için [LICENSE](LICENSE) dosyasına bakın.

## 👨‍💻 Geliştiriciler

- **Ahmet Yılmaz** - [@ahmetyilmaz](https://github.com/ahmetyilmaz)
- **Mehmet Demir** - [@mehmetdemir](https://github.com/mehmetdemir)

## 🙏 Teşekkürler

Açık kaynak topluluğuna ve bu projeye katkıda bulunan herkese teşekkürler:

- [.NET Foundation](https://dotnetfoundation.org/)
- [Newtonsoft.Json](https://www.newtonsoft.com/json)
- [Serilog](https://serilog.net/)

## 📞 Destek ve İletişim

- **Website**: [https://keydefender.com](https://keydefender.com)
- **Email**: support@keydefender.com
- **Discord**: [KeyDefender Community](https://discord.gg/keydefender)

---

<div align="center">

### ⭐ Bu projeye yıldız vermeyi unutmayın!

**Güvenlik herkesin sorumluluğudur** 🔒

</div>
