# Yağız Ahmet · Proje Portfolyosu

Yayımlanan web projelerini ve ürün çalışmalarını tek sayfada tanıtan statik bir portfolyo. Proje kartları kısa açıklamalar, görseller ve ilgili ürün bağlantıları sunar.

![Portfolyonun masaüstü görünümü](docs/screenshots/portfolio.png)

## Sitede neler var?

| Bölüm | İçerik |
| --- | --- |
| Projeler | FutTahmin, Dijital Oyun Hakları ve Cleris için proje kartları |
| Proje görselleri | Kartların kullandığı yerel PNG dosyaları |
| İletişim | Yeni siteye uyarlanabilen bir iletişim alanı |
| Site haritası | Arama motorları için `sitemap.xml` |

## Yerelde açma

Python 3 yüklüyse repo kökünde şu komutu çalıştırın:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Tarayıcıda `http://127.0.0.1:8000` adresini açın. Sayfa HTML, CSS ve JavaScript ile çalışır. Tarayıcı, yazı tipleri ve Tailwind için dış kaynaklara erişir.

## İçeriği güncelleme

1. Proje adını, bağlantısını ve açıklamasını `index.html` içindeki ilgili kartta güncelleyin.
2. Kart görselini aynı dizine ekleyin ve açıklayıcı bir `alt` metni verin.
3. Kendi alan adınızı kullanıyorsanız sayfanın canonical adresini ve `sitemap.xml` dosyasını birlikte değiştirin.
4. Masaüstünde ve dar ekranda kartı açarak bağlantıyı ve metin taşmalarını kontrol edin.

## Depo yapısı

- `index.html` — portfolyo, kartlar, gezinme ve sayfa animasyonları
- `*.png` — proje kartlarının kullandığı görseller
- `sitemap.xml` — site haritası
- `docs/screenshots/` — yerel kopyadan alınan masaüstü görüntüsü
