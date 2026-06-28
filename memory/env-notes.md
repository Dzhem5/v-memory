# ENVIRONMENT NOTES

## Netlify
- `_headers` dosyası ile Content-Type ayarla
- `_redirects` dosyası için SPA routing
- ZIP deploy kullan

## GitHub
- Token: `/opt/data/api_keys.json` → GITHUB_API_KEY
- Push: `https://x-access-token:TOKEN@github.com/Dzhem5/REPO.git`

## OpenStreetMap / Overpass API
- Krumovgrad koordinatları: 41.4731, 25.6546
- Overpass query formatı: `[out:json][timeout:25];(node["amenity"="parking"](bbox););out body;`
- Leaflet.js CDN: `https://unpkg.com/leaflet@1.9.4/dist/leaflet.js`

## Python
- venv: `/opt/hermes/.venv/`
- pip yerine `uv pip install` kullan
- Sunucuda pip yok, PEP 668 aktif

## Telegram
- Bot token: `/opt/data/api_keys.json`
- Home channel: 7333936015
- User: Dzhem (7333936015)
