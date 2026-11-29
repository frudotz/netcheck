# PR #54–#55 yayın workflow'u ve platform ayarları

## Araç ve model

Claude Code, Claude Opus 5.5, 2026-11-29.

## Şartname

### Amaç

PR #54 yayın workflow'unun belge eksiklerini tamamlamak ve PR #55 ürün sürümünü, platform gereksinimlerini ve release tetikleyicilerini belgelere eşitlemek.

### Kapsam dışı

- `.github/workflows/release.yml` ve tauri.conf ürün/minimum OS alanları değiştirilmez; istenen sürüm alanı 0.2.0 yapılır.
- Bağımlılık sürümleri değişmez; batch-01 etiketi ve geçmiş kayıtları korunur.

### Kabul ölçütleri

- Uygulama sürümü kaynakları 0.2.0 olur; Cargo.lock kilitli denetimi geçer.
- Minimum OS, paket ürün bilgisi ve tetikleyici yolları platform/Lat belgelerinde güncellenir; `lat check` geçer.
- #54/#55 istem günlüğü ve README dizin satırı güncellenir.

### Dokunulacak dosyalar

- `package.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`: uygulama sürümünü 0.2.0 yapmak.
- iOS üretilmiş proje/Info.plist: uygulama sürümünü eşitlemek.
- `docs/platform-destegi.md`, `lat.md/platforms.md`, `lat.md/workflows.md`: platform ve tetikleyici bilgisini güncellemek.
- `docs/istemler/README.md`, `docs/istemler/release-workflow.md`: #54/#55 çalışmasını kaydetmek.

### Doğrulama adımları

1. `lat check` çalıştır.
2. Değişen Markdown bağlantılarının hedef dosyalarını doğrula.
3. Diff'i ve yasak karakter/sır ölçütlerini gözden geçir.

## İstem

1. "repoya öğretmen tarafından 2 PR isteği gelmiş, içeriklerini inceleyip eksikleri tamamlayarak merge edelim"
2. "yapılması gerekenleri yap, eklememiz gereken bilgilerden buradan sana iletebileceklerimi sor, kalanlar için nerelerden hangi dosyalara ekleme yapmam gerektiğini belirt."
3. "Sürüm: #55 içinde 0.2.0 yap; deneme etiketi: evet, merge sonrası at; Telegram: henüz eklemedim"
4. "telegram secretlarını ekledim diğer adımlara devam edelim"
5. "apkyı kurmayı denedim uygulama açılıyor fonksiyonlar çalışıyor ama arayüz patlıyor. bazı menülerde butonlar temaya uygun değil, metinler tasarımın dışında konumlanabiliyor. msi ve exe dosyalarını indirdim ama henüz denemedim"
6. "ekran görüntülerini şu an iletmeye üşendim, kritik bir durum değilse pas geçelim"

## Plan

Yönetici iki PR'ı inceledi; CI yeşil, beş zorunlu kontrol ve Release'in beş işi geçti. Sahip "yapılması gerekenleri yap" diyerek planı onayladı. #54 belge eksikleri #54 dalında tamamlandı; #54 master'a birleştirildi. Ardından güncel master, #55 dalına birleştirildi; sürüm, platform belgeleri, tetikleyici yolları ve günlük güncellendi. CI yeniden yeşil olduktan sonra #55 master'a birleştirildi. İki birleştirme de sahibin "merge edelim" isteğiyle yönetici tarafından yapıldı. Sonra `v0.0.1-deneme` ve `v0.0.2-deneme` etiketleri `ba52ede`'ye atıldı; her etiket için Release çalışması başlatıldı.

## Düzeltmeler

İlk PR listelemesinde `gh` varsayılan olarak upstream (hello-mobil) #18/#19'u gösterdi; sahip düzeltti: hedef PR'lar #54/#55 idi. #55 commit başlığı "pencere alt sınırı, ikon setleri" diyor; ancak netcheck sürümünde bunlar yok: depo zaten `gen/android` ikonlarını ve 320x480 pencere alt sınırını taşıyor. Ürün yapılandırmasındaki değerleri ve üretilmiş Android/iOS hedeflerini karşılaştırdım.

Diğer `0.1.0` eşleşmeleri değişmez `v0.1.0-batch-01` etiketi ve geçmiş kayıtları, yayın belgesindeki örnek etiket ve test fixture'ındaki örnek `appVersion` değeridir; hiçbiri mevcut uygulama sürümü olarak gösterilmez.

## Doğrulama

- `lat search "release workflow tags artifacts Telegram installers CI packaging"` — semantik arama indeksi oluşturma aşamasında sonuç üretmeden durdu; doğrudan bağlam için `lat locate "Continuous integration"` ve `lat locate "Workflows"` kullanıldı.
- `cargo check --locked` (`src-tauri/`) — başarılı; `Finished dev profile`, çıkış kodu 0. Cargo.lock kilitli kaldı ve yalnız `netcheck` paket sürümü değişti.
- `lat check` — başarılı: tüm denetimler geçti (çıkış kodu 0; uyarı: Lat init sürümü kaydedilmemiş).
- PR #54: merge commit `88fe30d` (son dal commit'i `6703957`); beş zorunlu CI kontrolü ve Release'in beş işi (Windows, macOS universal, Linux, Android APK, iOS IPA) geçti.
- #54, master'a alındıktan sonra #55 dalına master merge commit'i `6b4c7b9` ile birleştirildi; CI yeniden yeşil oldu ve #55 merge commit'i `ba52ede` ile master'a alındı.
- `v0.0.1-deneme`: `ba52ede` üzerinde pre-release; Release run `46293582555` başarılı, 9 dosya. Üretilenler Windows MSI/EXE, macOS universal DMG ve `app.tar.gz`, Linux DEB/RPM/AppImage (79 MB), Android APK (35 MB) ve imzasız iOS IPA.
- `v0.0.2-deneme`: `ba52ede` üzerinde; Release run `46297243911` başarılı, 9 dosya. Sahip ekran görüntüsüyle Telegram'da başlangıç mesajını, Masaüstü/Android/iOS ✅ ve run/release bağlantılarını içeren sonuç mesajını, RPM/DEB/DMG/setup.exe/MSI/`app.tar.gz`/IPA dosyalarını ve AppImage'ın 50 MB sınırını aştığı mesajını doğruladı. Android APK (35 MB) gönderimi `curl: (28) Operation timed out after 300000 milliseconds with 0 bytes received` hatasıyla sonuçlandı; APK Release sayfasında mevcut.
- Cihaz denemesi: sahip `v0.0.2-deneme` APK'sini telefona kurdu; uygulama açıldı ve işlevler çalıştı. Bazı menülerde düğmeler tema ile uyumsuzdu ve metinler tasarım alanı dışına taşabiliyordu. Ekran görüntüsü, ekran adı ve cihaz/Android sürümü kaydedilmedi; sahip kritik bulmadı ve incelemeyi sonraya bıraktı. Yerel derlemelerle doğrulanan önceki Android denemeleri (#23, #30) ile CI release APK'si arasındaki fark, release derlemesi ve Tauri crate'lerinin `cargo update` ile güncellenmesi olabilir; bu yalnızca doğrulanmamış hipotezdir.
- MSI/EXE indirildi ancak denenmedi; macOS/Linux/iOS paketleri denenmedi.
- Bağlantı hedefleri — değiştirilen dosyalardaki göreli Markdown bağlantıları hedef dosya kontrolünden geçirildi.

## Bilinen sınırlamalar ve açık maddeler

- Android APK Telegram'a yüklenemedi: 35 MB dosya gönderimi 300 saniyede sıfır bayt alınarak zaman aşımına uğradı. `release.yml` gönderimde `sendDocument --max-time 300` kullanıyor ve yeniden deneme yapmıyor; değişiklik gerekip gerekmediğine sahip karar verecek.
- Sahip telefonda APK arayüz bozulması bildirdi; nedeni bulundu: [CSP stil nonce sorunu](csp-stil-nonce.md). Düzeltme yerel release exe'de doğrulandı; Android'de yeniden doğrulama bekliyor.
- Windows paketi sahip tarafından açıldı ve APK ile aynı arayüz bozulmasını gösterdi (aynı neden); macOS, Linux ve iOS paketleri denenmedi. iOS IPA imzasızdır.
- Telegram teslimi (release bağlantısı ve bot ekran görüntüsü) sahibin "Proje Teslimleri" kanalında yapması gereken açık maddedir; tamamlandığı doğrulanmadı.

## PR

[PR #54](https://github.com/frudotz/netcheck/pull/54) · [PR #55](https://github.com/frudotz/netcheck/pull/55)
