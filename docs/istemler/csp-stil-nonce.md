# Paketli sürümde ClientRouter stil CSP düzeltmesi

## Araç ve model

Claude Code, Claude Opus 5.5, 2026-11-29.

## Şartname

### Amaç

Paketlenmiş uygulamada Astro ClientRouter sayfa geçişlerinin Svelte bileşen stillerini CSP nedeniyle kaybetmesini düzeltmek ve ölçülen nedeni belgelemek.

### Kapsam dışı

- `csp` ve `devCsp` değerleri, `script-src`, uygulama stilleri ve paketleme akışı değiştirilmez.
- Ekran görüntüleri ve kişisel veri depoya eklenmez.

### Kabul ölçütleri

- Tauri yalnız `style-src` için asset CSP nonce değişikliğini durdurur; CSP değerleri değişmez.
- Backend ve Lat belgeleri nedeni, kararı ve Release durumunu açıklar.
- Ölçüm ve doğrulama sonucu bu günlükte kaydedilir.

### Dokunulacak dosyalar

- `src-tauri/tauri.conf.json`: Tauri stil nonce değişikliğini kapatır.
- `docs/backend.md`: CSP'nin kapsamını ve nedenini açıklar.
- `lat.md/decisions.md`, `lat.md/workflows.md`: karar ve release durumu.
- `docs/istemler/README.md`, `docs/istemler/release-workflow.md`, bu günlük: iş kaydı.

### Doğrulama adımları

1. `lat check` ve `cd src-tauri && cargo check --locked` çalıştır.
2. `bun run build` çalıştır.
3. Release WebView CDP ölçümünü kaydet; bu iş ortamında ölçüm yönetici tarafından daha önce yapıldı.

## İstem

1. "pc sürümünü indirip açtım, mobildeki sorunların birebir aynısı mevcut" (+6 ekran görüntüsü; depoya eklenmedi, kişisel veri içeriyor).
2. "nasıl uygunsa, halledelim".

## Plan

Yönetici CDP ölçümüyle kök nedeni ve çözüm ayarını sundu; sahip planı onayladı. PR #56 kapatıldı, kayıtları bu PR'a taşındı. İstenen kapsam `style-src` için Tauri nonce değişikliğinin kapatılması ve kök nedenin belgelere işlenmesidir.

## Düzeltmeler

Tauri'nin HTML'deki her `<style>` için eklediği nonce, ilk belgenin CSP'sinde yer almadığından Astro ClientRouter ile sonradan eklenen stil etiketleri engelleniyordu. CSP3, nonce mevcutken `'unsafe-inline'` ifadesini yok sayar. `dangerousDisableAssetCspModification: ["style-src"]` ayarı eklendi. `csp`, `devCsp` ve `script-src` değişmedi; satır içi script hash/nonce koruması sürüyor.

## Doğrulama

Yönetici tarafından 2026-11-29'da yerel release exe ve WebView2 CDP ile ölçüldü:

| Durum | StyleSheet sayısı | `ul` list-style | CSP hatası |
|---|---:|---|---:|
| İlk yükleme, hatalı pakette | 3 | `none` | 0 |
| `/gecmis`, `/tanilama`, `/ayarlar`, `/` geçişleri sonrası hatalı pakette | 1 | `disc` | 8 |
| Aynı sayfa geçişleri, nonce değişikliği kapalı | 3 | `none` | 0 |

Hatalar, CSP'de nonce varken `'unsafe-inline'` ifadesinin yok sayıldığını bildiriyordu. `tauri dev` CSP uygulamadığından belirti geliştirme modunda görünmedi.

- `lat search "CSP ClientRouter style"` — ilgili Lat arama sonuçları bulundu.
- `lat check` — başarılı: "All checks passed" (yönetici ortamında).
- `cd src-tauri && cargo check --locked` — başarılı: `Finished dev profile`, çıkış kodu 0.
- `bun run build` — başarılı: 33 sayfa, `Complete!` (yönetici ortamında; işçi sandbox'ında `bun.exe` erişim engeline takıldı).
- CDP ölçümü — yönetici tarafından yukarıdaki tabloda verildi; bu işçi ortamında tekrar edilmedi.
- Kurulu v0.0.3 MSI, 2026-11-30'da Windows'ta ayrı WebView2 veri klasörüyle CDP üzerinden ölçüldü. Genel Bakış → Geçmiş → Tanılama → Ayarlar → Genel Bakış geçişlerinin tümünde 3 stylesheet, `ul` list-style `none` ve 0 CSP hatası görüldü. Geçmiş ve Tanılama ekranlarında düğmeler, kartlar ve durum etiketleri temaya uygun, içerik üstteydi. MSI SHA-256'sı Release digest'iyle eşleşti ve mevcut per-machine kurulumun üstüne kurulum başarılı oldu; ekran görüntüleri depoya eklenmedi.

## Bilinen sınırlamalar ve açık maddeler

- Android'de düzeltilmiş v0.0.3-deneme APK'si yeniden doğrulanmadı.
- Stil için `'unsafe-inline'` etkin hale gelir; ifade önceki CSP'de de yazılıydı. `script-src` koruması değişmedi.
- İki işçi sandbox kısıtı nedeniyle derleme yapamadı; ölçüm yönetici Anafor müdahale izniyle alındı.

## PR

PR #56 kapatıldı; ilgili kayıtlar bu PR'a taşındı (bu PR: `fix/csp-stil-nonce`). Düzeltme [PR #57](https://github.com/frudotz/netcheck/pull/57) ile yayımlandı.
