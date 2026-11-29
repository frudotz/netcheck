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

## Plan

Yönetici iki PR'ı inceledi; CI yeşil, beş zorunlu kontrol ve Release'in beş işi geçti. Eksik belge listesini ve planı sundu, sahip "yapılması gerekenleri yap" diyerek onayladı. #54 belge eksikleri #54 dalında tamamlandı; ardından #54, #55 dalına birleştirildi ve bu dalda sürüm, platform belgeleri, tetikleyici yolları ve günlük güncellendi.

## Düzeltmeler

İlk PR listelemesinde `gh` varsayılan olarak upstream (hello-mobil) #18/#19'u gösterdi; sahip düzeltti: hedef PR'lar #54/#55 idi. #55 commit başlığı "pencere alt sınırı, ikon setleri" diyor; ancak netcheck sürümünde bunlar yok: depo zaten `gen/android` ikonlarını ve 320x480 pencere alt sınırını taşıyor. Ürün yapılandırmasındaki değerleri ve üretilmiş Android/iOS hedeflerini karşılaştırdım.

Diğer `0.1.0` eşleşmeleri değişmez `v0.1.0-batch-01` etiketi ve geçmiş kayıtları, yayın belgesindeki örnek etiket ve test fixture'ındaki örnek `appVersion` değeridir; hiçbiri mevcut uygulama sürümü olarak gösterilmez.

## Doğrulama

- `lat search "release workflow tags artifacts Telegram installers CI packaging"` — semantik arama indeksi oluşturma aşamasında sonuç üretmeden durdu; doğrudan bağlam için `lat locate "Continuous integration"` ve `lat locate "Workflows"` kullanıldı.
- `cargo check --locked` (`src-tauri/`) — başarılı; `Finished dev profile`, çıkış kodu 0. Cargo.lock kilitli kaldı ve yalnız `netcheck` paket sürümü değişti.
- `lat check` — başarılı: tüm denetimler geçti (çıkış kodu 0; uyarı: Lat init sürümü kaydedilmemiş).
- PR #54 doğrulaması — verilen iş emri bağlamında beş zorunlu CI kontrolü ve Release'in beş işi (Windows, macOS universal, Linux, Android APK, iOS IPA) geçti. Yerelde çalıştırılanlar yukarıdaki Lat komutlarıdır.
- Bağlantı hedefleri — değiştirilen dosyalardaki göreli Markdown bağlantıları hedef dosya kontrolünden geçirildi.

## Bilinen sınırlamalar ve açık maddeler

- Telegram secret'ları kurulmadı veya doğrulanmadı; depo sahibi ekleyecek.
- Deneme etiketi henüz atılmadı.
- Kurulum dosyaları cihazda denenmedi.
- Sürüm 0.2.0'a çekildi (#55); deneme etiketi merge sonrasına bırakıldı.

## PR

[PR #54](https://github.com/frudotz/netcheck/pull/54) · [PR #55](https://github.com/frudotz/netcheck/pull/55)
