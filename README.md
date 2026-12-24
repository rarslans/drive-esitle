# GDrive Sync 2.0

Rust ile yazılmış, Google Drive for Desktop ve Drive web arayüzünün özelliklerini tek uygulamada
toplayan Windows istemcisi. Kurulumla veya tek `GDriveSync.exe` olarak (taşınabilir) çalışır.

## Özellikler

### Drive for Desktop karşılıkları

| Özellik | Nasıl |
|---|---|
| **Dosya akışı** | Sol panel → *Dosya akışı* → etkinleştir. Drive'ınız Gezgin'de `Google Drive (hesap)` klasörü olarak görünür (`Drive'ım` + `Ortak drive'lar`). Dosyalar yalnızca açıldığında indirilir. Windows Cloud Files API kullanılır (OneDrive ile aynı altyapı). |
| **Sürücü harfi (G:)** | Akış ayarındaki *Sürücü harfi* alanına bir harf yazın. |
| **Çevrimdışı kullanım** | Akış klasöründe sağ tık → *Her zaman bu cihazda tut*; *Alan boşalt* yerel kopyayı siler. Gezgin durum simgeleri (bulut / yeşil tik) Windows tarafından gösterilir. |
| **Klasör yansıtma** | *Senkron ve yedekleme* → *İki yönlü senkron*: yerel klasör ile Drive klasörü birbirinin aynısı tutulur. |
| **Bilgisayarı yedekleme** | *Bilgisayarı yedekle*: yerel klasör Drive'a tek yönlü yedeklenir (Drive klasörü boş bırakılırsa `Drive'ım/Bilgisayarlar/<bilgisayar adı>/`). |
| **Anlık senkron** | Yerel değişiklikler dosya izleyiciyle, Drive değişiklikleri Changes API ile (30 sn) algılanır; ayrıca ayarlanabilir aralıkla tam tarama yapılır. Uygulama kapalıyken olan Drive değişiklikleri de açılışta işlenir. |
| **Google Dokümanlar** | Akışta `.gdoc / .gsheet / .gslides…` kısayol dosyaları olarak görünür, çift tıklayınca tarayıcıda açılır. |
| **Birden çok hesap** | En fazla 4 Google hesabı; üst çubuktan hesap değiştirilir. |
| **Duraklat / sürdür** | Üst çubuk veya tepsi menüsü. |
| **Sistem tepsisi** | Pencere kapatılınca tepside çalışmaya devam eder; menüden aç / senkronize et / duraklat / çıkış. |
| **Bildirimler** | Çakışma ve hatalarda Windows bildirimi. |
| **Gezgin sağ tık menüsü** | Senkron/akış klasörlerinde: *Google Drive'da aç*, *Drive bağlantısını kopyala*, *Drive'da paylaş…* (Windows 11'de "Diğer seçenekleri göster" altında). |
| **Hız sınırı, proxy** | Ayarlar → Ağ. |
| **Yok sayma kuralları** | Eşleme → Seçenekler (`*.tmp`, `node_modules` gibi). |
| **Açılışta başlat** | Ayarlar → Davranış. |

### Drive web karşılıkları (uygulama içi gezgin)

- Drive'ım, Ortak drive'lar, Benimle paylaşılanlar, Son kullanılanlar, Yıldızlı, Çöp kutusu
- Arama (ad ve dosya içeriği), adres/ID yapıştırarak klasöre gitme, Drive kısayollarını izleme
- Yeni klasör; yeni Google Doküman / E-Tablo / Slayt / Form; dosya ve klasör yükleme
- Sağ tık: aç/önizle, indir (Google biçimleri Office biçimine dönüştürülür), farklı biçimde indir (PDF, DOCX, XLSX, PPTX, ODT, CSV…), paylaş, bağlantıyı kopyala, yeniden adlandır, taşı, kopyasını oluştur, yıldız ekle/kaldır, ayrıntılar (açıklama düzenleme), sürüm geçmişi (indir, sürekli sakla, yeni sürüm yükle), çöpe taşı
- Paylaşım penceresi: kişi ekle (Görüntüleyen/Yorumcu/Düzenleyen, e-posta bildirimi ve ileti), rol değiştir, erişimi kaldır, "Bağlantıya sahip herkes" erişimini aç/kısıtla
- Çöp kutusu: geri yükle, kalıcı sil, çöpü boşalt
- Depolama kotası göstergesi (Drive / çöp / diğer kullanım)

Kapsam dışı: Google Fotoğraflar yedeklemesi (tercihiniz doğrultusunda) ve Google'ın kaldırdığı
Office gerçek zamanlı varlık özelliği. Google Dokümanları uygulama içinde düzenlenmez, tarayıcıda açılır.

## İlk kurulum: Google OAuth istemcisi (bir kez)

Ayrıntılı, bağlantılı anlatım Drive Eşitle'nin **Yardım** sekmesindedir; giriş hata verirse çözümü pencerede açılır. Yardım sekmesi programın
kullanımını da ekran görüntüleri ve çizimlerle anlatır.

**Tek hesap (önerilen, Google'ın Kişisel modu):**

1. <https://console.cloud.google.com/auth/overview/personal> → tür **Masaüstü uygulaması (Desktop app)** → koşulları kabul edin → **Continue**.
2. Çıkan pencerede **Download JSON** (pencere kapanınca bir daha indirilemez).
3. Aynı projede [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) → **Enable**.
4. Programda kimlik dosyasını seçin, **Google ile giriş yap**.

**Birden çok hesap (en fazla 4):** Drive Eşitle'de sol alttaki hesap menüsünden **Google hesabı ekle**. Google izin
vermezse aynı pencere, o hesap için ayrı bir Kişisel mod kimliğini adım adım aldırır; her hesap kendi kimliğini kullanır.

**Bütün hesaplara tek kimlik:** *External* uygulama oluşturun, bütün adresleri **Test users** listesine ekleyin. Test durumunda
giriş 7 günde bir düşer; **Publish app** ile bu süre kalkar. "Google bu uygulamayı doğrulamadı" uyarısında
**Gelişmiş → devam et** deyin; kendi istemciniz için normaldir.

## Günlük

Eşitleme sürerken klasör kartının altında o anki işlem, ilerleme ve son işlemler görünür. Bütün işlemler ve hatalar
`%APPDATA%\GDriveSync\logs\YYYY-AA-GG.txt` dosyalarına yazılır (taşınabilir sürümde `data\logs`), 30 gün saklanır.

## Senkron kuralları

- **Üç yön:** *İki yönlü*, *Drive › Bilgisayar* (yalnızca indir) ve *Bilgisayar › Drive* (yedekle).
  Yön, klasör eklerken seçilir; sonradan klasör kartındaki *Yön* menüsünden değiştirilebilir.
- **İlk karşılaştırma:** iki tarafta boyutu ve içeriği (MD5 özeti) aynı olan dosya atlanır, yeniden kopyalanmaz.
  Boyutu farklıysa içerik okunmadan farklı sayılır. Sonraki turlarda değişiklik boyut, değiştirilme zamanı ve
  içerik özeti ile anlaşılır.
- **Karşılaştır:** Drive Eşitle'de klasör eklenince önce neyin ineceği/yükleneceği/aynı olduğu gösterilir;
  eşitleme onaylanınca başlar. Klasör kartındaki *Karşılaştır* düğmesi bunu istenen anda tekrar gösterir
  (hiçbir dosyayı değiştirmez).
- *Drive › Bilgisayar* modunda Drive'a hiçbir şey yazılmaz. Yerelde değiştirilmiş dosyanın yerine Drive
  sürümü konur, eski yerel hali Geri Dönüşüm Kutusu'na gider. Yalnızca bilgisayarda olan dosyalara dokunulmaz.
- Tek yönlü modlarda "silineni karşı tarafta da sil" seçeneği kapatılabilir.
- Yalnızca bir tarafta değişen dosya diğer tarafa kopyalanır.
- İki tarafta da değişen dosyada Drive sürümü indirilir, yerel sürüm `ad (çakışma TARİH).uzantı` olarak saklanıp yüklenir.
- Silinen dosyalar yerelde Geri Dönüşüm Kutusu'na, Drive'da çöp kutusuna gider (ikisi de geri alınabilir). Karşı taraf bu arada değiştiyse silinmez.
- Yerel klasör veya Drive klasörü birden boş görünürse (ör. harici disk takılı değil) senkron durur; toplu silme yapılmaz.
- Akış klasöründe yerelde düzenlenen dosya Drive'a yeni sürüm olarak yüklenir; aynı anda Drive'da da düzenlendiyse yerel sürüm yüklenir, önceki sürüm Drive sürüm geçmişinde kalır.

## Veriler nerede

- Kurulumlu: `%APPDATA%\GDriveSync\` — `config.json`, `state_*.json` (eşlemeler), `stream_*.json` (akış dizini), `changes_*.txt`.
- Taşınabilir: exe'nin yanında `portable.flag` varsa exe'nin yanındaki `data\`.
- Akış klasörü: `%USERPROFILE%\Google Drive (e-posta)\`.
- `config.json` hesapların oturum yenileme anahtarlarını içerir; paylaşmayın. Hesap kaldırıldığında anahtar Google tarafında da iptal edilir.

## Kaldırma

Kaldırıcı; akış kayıtlarını, Gezgin menüsünü, `.gdoc` ilişkilendirmesini, sürücü harfini ve otomatik başlatmayı temizler.
İndirilmiş dosyalar ve `%APPDATA%\GDriveSync` silinmez.

## Derleme

Gerekenler: Rust (MSVC), kurulum dosyası için [Inno Setup 6 veya 7](https://jrsoftware.org/isdl.php).

```powershell
.\build.ps1
```

| Çıktı (`dist\`) | Açıklama |
|---|---|
| `GDriveSync-Setup-2.6.2.exe` | Kurulum (yönetici izni gerekmez) |
| `GDriveSync-Portable\`, `GDriveSync-Portable.zip` | Kurulumsuz tek exe |

Testler: `cargo test` (birim), `cargo test -- --ignored` (Cloud Files API ile gerçek yer tutucu testi).
