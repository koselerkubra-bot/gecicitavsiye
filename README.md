# gecicitavsiye

2026 Syngenta geçici tavsiye sayfası (`data.js` + `index.html`).

## BKU scraper ve CI

`bku_live_scraper.py` veriyi [BKU Geçici Tavsiye](https://bku.tarimorman.gov.tr/BKUGeciciTavsiyeAlanlar/GeciciTavsiyeIndeks) üzerinden çeker.

`bku.tarimorman.gov.tr` adresine GitHub **`ubuntu-latest`** runner’larından güvenilir erişim yok (TLS timeout). Bu yüzden **bulut cron kapatıldı**; güncelleme yalnızca:

1. **Self-hosted runner** (Türkiye / kurum ağı) + workflow **「BKU Geçici Tavsiye Güncelle」**  
   - Kurulum: **Settings → Actions → Runners → New self-hosted runner**  
   - Runner **online** iken her gün **08:00 (İstanbul)** otomatik çalışır veya **Actions → Run workflow**  
2. **Lokal PC** (repo kökünde): `python bku_live_scraper.py` → `git add` / `commit` / `push`

Lokal veya runner sonrası kontrol: `head -3 data.js` bugünün tarihini göstermeli; `git diff` boşsa push edilecek yeni veri yoktur.

```bash
pip install requests beautifulsoup4 pandas openpyxl
python bku_live_scraper.py
```

Self-hosted runner yokken zamanlanmış job **«No runners»** ile kırmızı olabilir — runner kurulana kadar güncellemeyi **lokal push** ile yapın.