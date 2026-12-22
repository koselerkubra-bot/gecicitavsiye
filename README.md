# gecicitavsiye

2026 Syngenta geçici tavsiye sayfası (`data.js` + `index.html`).

## BKU scraper ve CI

`bku_live_scraper.py` veriyi [BKU Geçici Tavsiye](https://bku.tarimorman.gov.tr/BKUGeciciTavsiyeAlanlar/GeciciTavsiyeIndeks) üzerinden çeker.

**GitHub Actions (`ubuntu-latest`)** bazen `bku.tarimorman.gov.tr` adresine TLS / read timeout alır (bulut IP’leri). Workflow `BKU_FALLBACK_ON_ERROR=1` ile scrape başarısız olsa bile repodaki son `data.js` dosyasını koruyup **yeşil** biter; site eski veriyle kalır.

Kalıcı güncelleme için scraper’ı **Türkiye’den veya kurum ağından** çalıştırın:

- GitHub **self-hosted runner** + workflow **「BKU Scrape (self-hosted TR)」** (önerilen; otomatik commit/push), veya
- Lokal (repo kökünde): `python bku_live_scraper.py` → `git diff data.js` dolu olmalı → `git add` / `commit` / `push`

Lokal commit öncesi: `git rev-parse --show-toplevel` ile repo kökünde olduğunuzdan emin olun. `working tree clean` ise GitHub’daki `data.js` ile içerik aynıdır; push edilecek yeni veri yoktur.

Lokal test:

```bash
pip install requests beautifulsoup4 pandas openpyxl
python bku_live_scraper.py
```