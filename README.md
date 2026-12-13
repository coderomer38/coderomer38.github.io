# Kıbrıs Kampüs

KKTC'de okuyan üniversite öğrencileri için ücretsiz, şehir ve üniversiteye özel rehber (PWA).

Canlı: https://coderomer38.github.io/KKTCKampus/

## İçerik
- Rehberler: hat, banka, ikamet, sağlık, ulaşım, barınma, kampüs, faturalar, para
- Nöbetçi eczaneler, döviz kurları, mekanlar
- Hesap gerekmez, kontrol listesi cihazda saklanır

## Teknoloji
Saf HTML, Tailwind (CDN), Vanilla JS, Supabase (Postgres, Auth, RLS), GitHub Pages. Derleme aracı yok.

## Yapı
- `index.html`, `js/app.js`: öğrenci uygulaması
- `admin.html`: yönetim paneli (giriş gerekir)
- `js/config.js`: Supabase adresi ve yalnızca `anon` (herkese açık) anahtar. `service_role` anahtarı asla buraya konmaz.
- `manifest.json`, `sw.js`, `icons/`: PWA
- `gizlilik.html`: gizlilik politikası

Bağımsız bir rehberdir, resmî bir kurum değildir. Bilgiler değişebilir, işlem öncesi resmî kaynaktan doğrula.

© 2026 coderomer38. Tüm hakları saklıdır.
