# Film Arşivim (`film-analyzer`)

Kişisel film arşivindeki filmleri tek bir ekranda listeleyen; **spoiler içermeyen kısa özetler**, afişler ve **benzer popüler film önerileri** sunan statik web uygulaması.

🌐 **Canlı Site (GitHub Pages):** https://gokayyilmaz.github.io/film-analyzer/

## Özellikler

- **Hızlı arama:** Film adı, oyuncu, benzer film veya konu üzerinden anlık arama (Türkçe karakter uyumlu).
- **Filtreleme:** Türe ve yıla göre filtreleme; benzer film veya tür etiketlerine tıklayarak hızlı filtreleme.
- **Sıralama:** Film adı (`A → Z`, `Z → A`) ve yıl (`Yeni → Eski`, `Eski → Yeni`) sıralaması.
- **Spoiler içermeyen özetler:** 36 filmin her biri için 3 kısa cümlelik, hızlı okunabilir açıklamalar.
- **Afiş önizleme:** Afişlere tıklayarak büyük görsel modalında inceleme.
- **Duyarlı arayüz:** Masaüstü, tablet ve mobil ekranlara uyumlu karanlık tema.

## Proje Yapısı

```text
.
├── index.html   # Uygulama arayüzü, stiller, arama/filtreleme mantığı ve gömülü film verisi
├── movies.json  # Film kataloğu verisi (36 film: ad, yıl, tür, oyuncu, özet, benzer filmler)
└── posters/     # Film afiş görselleri
```

## Yerelde Görüntüleme

Herhangi bir kurulum veya derleme adımı gerekmez. Repoyu klonladıktan sonra doğrudan `index.html` dosyasını tarayıcıda açabilir veya yerel bir sunucu başlatabilirsiniz:

```bash
python3 -m http.server 8000
```

Ardından tarayıcıda `http://localhost:8000` adresini ziyaret edin.

## Geliştirme Notları

Yeni fikirler ve iyileştirmeler [GitHub Issues](https://github.com/gokayyilmaz/film-analyzer/issues) üzerinden takip edilmektedir.
