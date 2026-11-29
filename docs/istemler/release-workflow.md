# PR #54 yayın workflow belgeleri

## Araç ve model

Claude Code, Claude Opus 5.5, 2026-11-29.

## Şartname

### Amaç

PR #54 yayın workflow'unun kurallarını, klasör mimarisini ve Lat bilgisini güncel tutmak; görev günlüğüyle doğrulama kanıtını kaydetmek.

### Kapsam dışı

- `.github/workflows/release.yml` ve `docs/yayin-ve-telegram.md` değiştirilmeyecek.
- Uygulama kodu, workflow davranışı ve PR dışındaki dallar değiştirilmeyecek.

### Kabul ölçütleri

- AGENTS.md ve klasör mimarisi yayın workflow'unu gösterir.
- Lat workflow bilgisi tetikleyicileri, paketleri, imzasızlığı, Telegram seçeneğini ve `cargo update` notunu açıklar; `lat check` geçer.
- Bu günlük ve README dizin satırı eklenir.

### Dokunulacak dosyalar

- `AGENTS.md`: yayın belgesi ve CI kaynağını eklemek.
- `docs/klasor-mimarisi.md`: workflow klasörünün kapsamını güncellemek.
- `lat.md/workflows.md`: yayın davranışı ve doğrulama durumunu belgelemek.
- `docs/istemler/README.md`, `docs/istemler/release-workflow.md`: günlüğü dizine almak ve işi kaydetmek.

### Doğrulama adımları

1. `lat check` çalıştır.
2. Değişen Markdown bağlantılarının hedef dosyalarını doğrula.
3. Diff'i ve yasak karakter/sır ölçütlerini gözden geçir.

## İstem

1. "repoya öğretmen tarafından 2 PR isteği gelmiş, içeriklerini inceleyip eksikleri tamamlayarak merge edelim"
2. "yapılması gerekenleri yap, eklememiz gereken bilgilerden buradan sana iletebileceklerimi sor, kalanlar için nerelerden hangi dosyalara ekleme yapmam gerektiğini belirt."

## Plan

Önce #54'ün workflow ve kullanım belgesini, proje haritasını ve Lat bölümlerini okudum. Sonra yalnız bu worktree'deki belge kaynaklarını güncelledim; workflow ve uygulama dosyalarına dokunmadım. #55 ayrı dal talimatı gerektirdiğinden bu PR kapsamına alınmadı.

## Düzeltmeler

PR isteğindeki ikinci iş (#55) başka dalı hedeflediği için bu #54 worktree'sinde yapılmadı. Release paketlerinin cihazda denenmediği Lat'de Unverified olarak belirtildi.

## Doğrulama

- `lat search "release workflow tags artifacts Telegram installers CI packaging"` — semantik arama indeksi oluşturma aşamasında sonuç üretmeden durdu; doğrudan bağlam için `lat locate "Continuous integration"` ve `lat locate "Workflows"` kullanıldı.
- `lat check` — başarılı: tüm denetimler geçti (çıkış kodu 0; uyarı: Lat init sürümü kaydedilmemiş).
- PR #54 doğrulaması — verilen iş emri bağlamında beş zorunlu CI kontrolü ve Release'in beş işi (Windows, macOS universal, Linux, Android APK, iOS IPA) geçti. Yerelde çalıştırılanlar yukarıdaki Lat komutlarıdır.
- Bağlantı hedefleri — değiştirilen dosyalardaki göreli Markdown bağlantıları hedef dosya kontrolünden geçirildi.

## Bilinen sınırlamalar ve açık maddeler

- Telegram secret'ları kurulmadı veya doğrulanmadı; depo sahibi ekleyecek.
- Deneme etiketi henüz atılmadı.
- Kurulum dosyaları cihazda denenmedi.
- Depodaki sürüm `0.1.0`, mevcut etiket `v0.2.0-batch-02`; karar depo sahibinde.

## PR

[PR #54](https://github.com/frudotz/netcheck/pull/54)
