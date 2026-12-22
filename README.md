<div align="center">

<img src="docs/images/babelos-icon.svg" width="112" alt="BabelOS logosu">

# BabelOS

**Hafif, sade ve güvenli Linux masaüstü**

Debian 13 (trixie) ve Xfce üzerine kurulu, Türkçe arayüzlü bir Linux dağıtımı.

![Sürüm](https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.1.0-2f66f0?style=flat-square)
![Taban](https://img.shields.io/badge/taban-Debian%2013%20trixie-a81d33?style=flat-square)
![Masaüstü](https://img.shields.io/badge/masa%C3%BCst%C3%BC-Xfce-2284f2?style=flat-square)
![Mimari](https://img.shields.io/badge/mimari-x86__64-555555?style=flat-square)
![Lisans](https://img.shields.io/badge/lisans-MIT-3da639?style=flat-square)

[Özellikler](#özellikler) · [Ekran görüntüleri](#ekran-görüntüleri) · [Gereksinimler](#sistem-gereksinimleri) · [Kurulum](#kurulum) · [Yol haritası](#yol-haritası)

<br>

<img src="docs/images/masaustu.jpg" width="900" alt="BabelOS masaüstü">

</div>

---

## BabelOS nedir?

BabelOS, günlük işleri az kaynakla, temiz ve tutarlı bir arayüzle yapmak için hazırlanmış bir masaüstü işletim sistemidir. Debian'ın kararlı sürümünü temel alır; üzerine kendi masaüstü düzenini, uygulama mağazasını ve grafik kurulum sihirbazını ekler. USB bellekten kurmadan denenebilir.

## Özellikler

| Özellik | Ayrıntı |
|---|---|
| **Modern masaüstü** | Üstte hap biçimli çubuk, imleç alt kenara gelince çıkan dock, saate tıklayınca açılan kontrol merkezi |
| **İki görünüm** | *BabelOS Masaüstü* (dock'lu) ya da alışıldık görev çubuklu *Klasik Masaüstü*; Ayarlar'dan seçilir |
| **Hızlı erişim** | Launchpad (`Super`+`A`) ve Spotlight araması (`Super`+`Boşluk`) |
| **BabelOS Mağaza** | İnternet, ofis, grafik, medya, geliştirme ve araçlar kategorilerinde 30 uygulama; tek tıkla kur ve kaldır |
| **Kişiselleştirme** | 4 temada 17 duvar kâğıdı, özel giriş ekranı, açılış animasyonu ve sesi |
| **Güvenlik** | Güvenlik duvarı açık gelir, güvenlik güncellemeleri otomatik kurulur, ekran kilidi |
| **Ekstralar** | Ekran kaydı, gece ışığı, pano geçmişi, müzik modu |
| **Düşük kaynak** | Kurulu sistem boşta yaklaşık 500 MB bellek kullanır |

**Hazır gelen uygulamalar:** Brave (varsayılan tarayıcı), dosya yöneticisi, metin düzenleyici, uçbirim, PDF ve resim görüntüleyici, video ve müzik oynatıcı (mpv), arşiv yöneticisi, görev yöneticisi.

## Ekran görüntüleri

| Kontrol merkezi | Launchpad |
|:---:|:---:|
| <img src="docs/images/kontrol-merkezi.jpg" alt="Kontrol merkezi"> | <img src="docs/images/launchpad.jpg" alt="Launchpad"> |
| **BabelOS Mağaza** | **Kurulum sihirbazı** |
| <img src="docs/images/magaza.jpg" alt="BabelOS Mağaza"> | <img src="docs/images/kurulum.jpg" alt="Kurulum sihirbazı"> |
| **Klasik Masaüstü** | **Karşılama ekranı** |
| <img src="docs/images/klasik.jpg" alt="Klasik Masaüstü"> | <img src="docs/images/karsilama.jpg" alt="Karşılama ekranı"> |

## Sistem gereksinimleri

| | En az | Önerilen |
|---|---|---|
| İşlemci | 64 bit (x86-64) | Çift çekirdek ve üzeri |
| Bellek | 1 GB | 2 GB ve üzeri |
| Disk | 8 GB | 16 GB ve üzeri |
| Açılış | BIOS ya da UEFI | UEFI |

## Kurulum

> [!NOTE]
> **BabelOS 0.1.0** yayında. Kurulum dosyasını (ISO, 1,2 GB) [Releases](../../releases/latest) sayfasından indirebilirsiniz.

1. ISO dosyasını [Releases](../../releases) sayfasından indirin.
2. İndirmeyi doğrulayın (Windows PowerShell) ve çıkan değeri sürüm sayfasındaki SHA-256 ile karşılaştırın:
   ```powershell
   Get-FileHash .\babelos-0.1.0-amd64.iso -Algorithm SHA256
   ```
3. En az 4 GB'lık bir USB belleğe yazın ([Rufus](https://rufus.ie) ya da [balenaEtcher](https://etcher.balena.io)).
4. Bilgisayarı USB bellekten başlatın; BabelOS kurmadan, canlı olarak açılır.
5. Kurmak için **BabelOS'u Kur** sihirbazını izleyin.

> [!WARNING]
> Kurulumdan önce verilerinizi yedekleyin. **"Diski sil"** seçeneği seçilen diskteki her şeyi siler.

## Güncellemeler

- Debian ve uygulama güncellemeleri **Mağaza → Güncellemeler** sayfasından tek tıkla kurulur.
- Güvenlik güncellemeleri arka planda otomatik kurulur.
- BabelOS'un kendi güncelleme kanalı henüz yayında değildir. Yayına alındığında yeni BabelOS sürümleri de Mağaza'dan kurulabilecektir.

## Yol haritası

- [x] Canlı ISO, BIOS ve UEFI açılışı
- [x] Grafik kurulum sihirbazı
- [x] BabelOS Mağaza ve masaüstü bileşenleri
- [ ] BabelOS güncelleme kanalı
- [ ] Gerçek donanım testleri (Wi-Fi, ses, Bluetooth, uyku)
- [ ] Secure Boot ile kurulum doğrulaması
- [ ] Windows yanına (çift önyükleme) kurulum doğrulaması
- [ ] Yazıcı desteği

> BabelOS 0.1.0 ilk genel sürümdür ve şu ana kadar sanal makinede (VirtualBox, BIOS ve UEFI) test edilmiştir.

## Sorun bildirme ve destek

Bir sorunla karşılaşırsanız [Issues](../../issues) sayfasından bildirin. Sürüm numarasını, donanımınızı ve sorunu yeniden üreten adımları eklemeniz çözümü hızlandırır.

## Lisans

BabelOS'a özgü dosyalar [MIT lisansı](LICENSE) ile sunulur. Debian paketleri, Brave ve diğer bileşenler kendi lisanslarıyla dağıtılır. Duvar kâğıdı fotoğrafları [Pexels Lisansı](https://www.pexels.com/license/) ve Wikimedia Commons (CC0 / kamu malı) kapsamındadır.

*Debian, Software in the Public Interest, Inc. kuruluşunun tescilli markasıdır. BabelOS; Debian ya da Brave Software ile bağlantılı değildir ve onlar tarafından desteklenmez.*

<details>
<summary><b>English</b></summary>

<br>

**BabelOS** is a lightweight, clean and secure Linux desktop built on Debian 13 (trixie) with Xfce. It ships with its own desktop layout (top pill bar, auto-hiding dock, control center), an app store, a graphical installer, a firewall enabled by default and automatic security updates. The interface is currently in Turkish. Version 0.1.0 has so far been tested in virtual machines (VirtualBox, BIOS and UEFI).

</details>

<div align="center">

<sub>© 2026 BabelOS</sub>

</div>
