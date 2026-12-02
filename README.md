# Doğalgaz Faturam

Sayaçtaki endeksi girince aylık doğalgaz faturasını tahmin eden, telefona uygulama olarak eklenebilen tek sayfalık web uygulaması. Konut tüketicileri için kademeli fiyat uygulamasının (KFU) kurallarını izler.

Adres: https://trend7mark.github.io/dogalgaz/

## Nasıl hesaplar

- Hacim (m³) × düzeltme katsayısı = düzeltilmiş tüketim
- Sm³ = düzeltilmiş × üst ısıl değer ÷ 9155, kWh = düzeltilmiş × üst ısıl değer ÷ 860,42
- Tüketim okuma dönemindeki günlere bölünür; bir ayın tüketimi o ayın il limitini aşarsa o ayın tamamı Kademe 2, aşmazsa Kademe 1 fiyatından hesaplanır
- Tüketim bedeline %20 KDV eklenir

## Katsayılar

Düzeltme katsayısı ve üst ısıl değer, Aksa Doğalgaz'ın "Üst Isıl ve Hacim Düzeltme Katsayıları" sayfasından her gün `.github/workflows/katsayi.yml` görevi ile `katsayi.json` dosyasına çekilir (`scripts/katsayi.py`). Uygulama bu dosyayı okur.

Kademe fiyatları ve aylık il limitleri elle güncellenir (`index.html` içinde `DEF` ve `LIM`).

## Dosyalar

| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın kendisi |
| `katsayi.json` | Aksa katsayı tablosu (otomatik güncellenir) |
| `scripts/katsayi.py` | Tabloyu indiren betik |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Ana ekrana ekleme ve çevrimdışı çalışma |
