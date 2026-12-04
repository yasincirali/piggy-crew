# Claude Development Guidelines — Harçlıklarım

Sandık ailesinin çocuk uygulaması. Çalışma biçimi, onay eşikleri ve genel kurallar
sandık `CLAUDE.md` ile aynıdır; burada yalnız farklar ve bu repoya özgü kararlar.

- **Ürün tezi:** dopamin karakterden gelir, sayıdan değil. Grafik, yüzde listesi,
  teknik/temel analiz EKLENMEZ. Ekranda en fazla iki sayı: toplam ve fark.
- **Kumbara Takımı sabittir:** 4 karakter, tema değişse de aynı kalır (çocuğun bağ
  kurduğu şey). Yeni varlık = yeni karakter; önce tasarım, sonra kod.
- **Global:** metin iki .arb'a; para `ParaBirimi` üzerinden; TR'ye özgü varsayım
  (₺ konumu, "gram altın" = 24 ayar) yalnız `bicim.dart`/`varlik.dart`'ta.
- **Yerel-önce:** v1'de sunucu yok. Anonim hesap/yedek 2. kapıda, bayrakla.
- **Kids kategorisi:** reklam, takip, üçüncü taraf analytics, bildirim yok. Veri
  cihazda. Veli köşesi PIN ardında.
- **Karakter dili ve ödül (2026-10-15, araştırma `harcliklarim/arastirma/`):** karakter
  çocuğu suçlamaz, talep etmez, yokluğu yüzüne vurmaz, zaman baskısı kurmaz
  (`karakter_dili_test` .arb'ları tarar). Çıkartma davranışı ödüllendirir; tutar eşiği,
  rastgelelik, süreli/kaçırılabilir ödül, seri ve başka çocukla kıyas yok. Açılan çıkartma
  geri alınmaz. Yol haritası: `/mnt/project-files/harcliklarim/YOL_HARITASI.md`.
- **Fiyat kaynağı** sandık ile aynı (truncgil v4). Kaynak değişirse yalnız
  `fiyat_servisi.dart`; "uydurma sayı yasak" kuralı korunur.
- TestFlight: `main`'e birleşme → `ios-testflight.yml`. Push saatleri kuralı
  (hafta içi 08:00–18:30 TR push/PR/merge yok) bu repoda da geçerli.
- Doğrulama: `flutter gen-l10n && flutter analyze && flutter test`.

## Video ve görsel üretimi (yasin 2026-12-04: "tüm mobil uygulamalar için görsel ve video")

Araçlar sandık ile aynı kurulumdur. Skill'lerin kendi paleti/teması **alınmaz**: videoda ve
görselde Harçlıklarım'ın kendi kimliği (Kumbara Takımı karakterleri, tema token'ları) geçer; skill'lerden yalnız hareket (motion) kuralları alınır.

| İş | Skill / araç |
|---|---|
| Genel video, mağaza önizlemesi, özellik duyurusu, Reel/Short | `remotion-motion-graphics` (Remotion) |
| Anlatımlı launch videosu | `brag` → Hyperframes (`hyperframes`, `hyperframes-cli`, `media-use`, `slideshow` …) |
| Avatar / yapay ses | `heygen` MCP (`.mcp.json`, OAuth: yasin `/mcp` → heygen → giriş) |
| Poster / statik görsel kompozisyon | `canvas-design` |
| Reklam metni ve varyasyonları | `ad-creative` |

- **ffmpeg:** PATH'te yok. Hyperframes tam sürüm ffmpeg ister; Remotion'un compositor ffmpeg'i
  kısıtlı build'dir, yetmez. Video klasöründeki `ffmpeg-static`'i render komutunda PATH'e ekle:
  `export PATH="$(npm run -s ffmpeg-path):$PATH"` (video klasöründe).
- Video projesi: `store_listing/preview_video/` (`npm ci`; README orada).
- Remotion ve ffmpeg-static uygulamanın bağımlılıklarına **eklenmez**; yalnız video klasöründe durur.
- **⚠️ HeyGen'e gönderilen her şey dışarı çıkar.** Gerçek kullanıcı verisi, hesap ekranı, ham kayıt
  gönderme; demo verisiyle çalış.
- Seslendirme: Kokoro'da Türkçe yok. Gerekirse sandikapp `store_listing/preview_video/scripts/seslendir_ema.py` (EMA Lightning, yerel GPU) bu repoya uyarlanır; henüz kurulmadı.
- Hyperframes skill'leri `heygen-com/hyperframes` deposundan (Apache 2.0) `.claude/skills/` altına
  kopyalandı (2026-12-04, commit ca03407); güncellemek için aynı klasörleri yeniden kopyala.
  `brag`, `canvas-design`, `ad-creative`, `remotion-motion-graphics` sandikapp'te; bulut kurulum
  betiği hepsini her thread'de `~/.claude/skills`'e koyar.

## Skill ve MCP (sandık ile aynı set, yasin 2026-10-14)

`.claude/skills/` sandikapp'ten kopyadır (yönlendirme tablosu sandık `CLAUDE.md`'de;
Supabase/SQL satırları bu uygulamada v1'de kullanılmaz). `.mcp.json` yerel Windows
yollarını taşır; bulutta `bash tool/bulut_kurulum.sh || true` (Project settings ›
Cloud environment › Setup script) üç sunucuyu Linux yollarıyla kurar; Perplexity
yalnız ortamda `PERPLEXITY_API_KEY` varsa. Repoya hiçbir secret yazılmaz.
