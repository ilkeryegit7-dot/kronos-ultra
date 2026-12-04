# 🛰️ KRONOS // ULTRA

**Tek dosyalık, sunucusuz, 3D dünya küresi tabanlı canlı veri ve araç paneli.**

KRONOS // ULTRA, tek bir `index.html` dosyasından oluşan; Three.js ile çizilen etkileşimli bir dünya küresi (ve 2D harita modu) üzerinde konum, hava durumu, uydular, depremler, ağ araçları, döviz, güvenlik araçları ve daha fazlasını bir araya getiren siberpunk temalı bir kontrol merkezidir. Derleme, kurulum veya backend gerekmez: dosyayı tarayıcıda açmanız yeterlidir.

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Single File](https://img.shields.io/badge/Single-HTML%20file-00e5ff)
![No Backend](https://img.shields.io/badge/Backend-none-76ff03)

> 🌐 Türkçe ve İngilizce arayüz desteği (TR / EN)

🔗 **Canlı demo:** https://ilkeryegit7-dot.github.io/kronos-ultra/

---

## ✨ Özellikler

### 🌍 Küre ve Harita
- Three.js (r128) ile 3D dünya küresi: ülke sınırları, ülke / deniz / şehir etiketleri
- 3D küre ↔ 2D harita geçişi, yakınlaştırma, atalet ile döndürme, sıfırlama
- Konuma uçuş, işaretçi halkaları, GPS işaretçisi
- Şehir / yer arama ve iki nokta arası rota ve mesafe hesabı (OSRM, büyük daire yayı)

### 📍 Konum
- GPS, IP tabanlı konum veya elle sabitlenen konum (PIN)
- Adres detayı (ters geocoding), pusula, yükseklik bilgisi
- **Yakındaki yerler** (Overpass / Nominatim ile)
- **Namaz vakitleri ve kıble yönü**
- **Seyahat günlüğü** (iz çizgisiyle birlikte)
- **SOS paylaşımı** (konumu hızlıca paylaşma)
- **Servis kontrolü**

### 🌤️ Hava ve Zaman
- Anlık hava, 7 günlük tahmin, saatlik sıcaklık ve nem grafikleri
- Güneş ve zaman bilgisi, ay fazı
- Hava radarı, çoklu şehir sıcaklık karşılaştırması
- Hava kalitesi (AQI, PM2.5, PM10, ozon vb.)
- Dünya saati ve saat dilimleri

### 🛰️ Uzay
- **ISS** canlı konumu, yörünge izi ve 3D / 2D gösterim
- **Uydu takibi** (TLE tabanlı yörünge hesabı, filtreleme, detay paneli)

### 🌋 Doğa ve Afet
- Canlı **depremler** (USGS)
- **Aktif fay hatları** (GEM veri seti)
- Afet ve volkan verileri
- Küresel salgın / COVID-19 verileri (ülke bazlı arama)

### 🌐 Ağ Araçları
- **Hız testi** (Cloudflare altyapısı, çoklu bağlantı, bufferbloat ölçümü)
- Ping ve **paket analizi** (kayıp, jitter, MOS)
- **DNS karşılaştırması** (DoH) ve DNS sorgu aracı
- GeoPing (bölgesel gecikme ölçümü)
- IP bilgim (birden fazla kaynakla)
- Trafik izleyici (sayfanın yaptığı ağ istekleri)

### 💱 Finans
- Döviz kurları, favoriler, çevirici, en çok değişenler, metaller ve çapraz kur matrisi
- Kripto fiyatları ve mini grafikler (CoinGecko)

### 🔐 Güvenlik Araçları
- **Hash laboratuvarı** (MD5, SHA ailesi, Base64, ROT13)
- Şifre gücü / entropi hesabı
- **Sızdırılmış şifre kontrolü** (Have I Been Pwned, k-anonymity: şifreniz sunucuya gönderilmez)

### 🧰 Diğer
- Ülke bilgi kartları, birim çevirici, acil durum numaraları
- Cihaz bilgisi (donanım, GPU, medya / codec desteği, depolama), pil geçmişi
- Sistem terminali / canlı log paneli
- Giriş ekranı: kullanıcı adı + şifre, verileri **AES-256-GCM + PBKDF2** ile şifrelenip yalnızca tarayıcıda (`localStorage`) saklanır

---

## 🚀 Kurulum ve Kullanım

### Yerel çalıştırma
```bash
git clone https://github.com/ilkeryegit7-dot/kronos-ultra.git
cd kronos-ultra
```
`index.html` dosyasını tarayıcıda açın. Başka hiçbir şey gerekmez.

> 💡 Konum, pil ve benzeri tarayıcı API'leri için bazı tarayıcılar sayfanın `https://` veya `localhost` üzerinden açılmasını ister. Gerekirse basit bir yerel sunucu kullanın:
> ```bash
> python -m http.server 8000
> ```
> ardından `http://localhost:8000/index.html` adresine gidin.

### GitHub Pages ile yayınlama
1. Repo → **Settings → Pages**
2. **Source:** `Deploy from a branch` → `main` / `(root)`
3. Dosya `index.html` adıyla kök dizinde durduğu için site doğrudan şu adreste açılır: https://ilkeryegit7-dot.github.io/kronos-ultra/

### İlk açılış
İlk girişte bir kullanıcı adı ve en az 8 karakterli bir şifre oluşturursunuz. Sonraki açılışlarda aynı bilgilerle giriş yaparsınız. Bu bilgiler yalnızca sizin tarayıcınızda şifreli saklanır. Ayarlar sekmesinden değiştirilebilir.

---

## 🔌 Kullanılan Kütüphaneler ve Veri Kaynakları

| Amaç | Kaynak |
|---|---|
| 3D grafik | [Three.js r128](https://threejs.org/) |
| Ülke sınırları | [world-atlas](https://github.com/topojson/world-atlas) + topojson-client |
| Hava durumu, AQI, yükseklik | [Open-Meteo](https://open-meteo.com/) |
| Geocoding / yakındaki yerler | [Nominatim](https://nominatim.org/) (OpenStreetMap), [Overpass API](https://overpass-api.de/) |
| Namaz vakitleri | [AlAdhan API](https://aladhan.com/prayer-times-api) |
| ISS | [wheretheiss.at](https://wheretheiss.at/) |
| Uydu TLE verisi | [CelesTrak](https://celestrak.org/) |
| Depremler | [USGS](https://earthquake.usgs.gov/) |
| Fay hatları | [GEM Global Active Faults](https://github.com/GEMScienceTools/gem-global-active-faults) |
| Salgın verisi | [disease.sh](https://disease.sh/) |
| Ülke bilgisi | countries.dev |
| Döviz | open.er-api.com, fawazahmed0/currency-api |
| Kripto | [CoinGecko](https://www.coingecko.com/) |
| Hız testi / IP | Cloudflare, ipify, geojs, ipapi |
| DNS (DoH) | Cloudflare, Google DNS |
| Şifre sızıntısı | [Have I Been Pwned – Pwned Passwords](https://haveibeenpwned.com/API/v3#PwnedPasswords) |
| Rota | OSRM |
| Yazı tipleri | Orbitron, Rajdhani, Share Tech Mono (Google Fonts) |

Uygulama çalışmak için internet bağlantısı gerektirir. Bu servislerin ücretsiz sürümlerinin istek limitleri vardır; ücretsiz API'ler zaman zaman yavaşlayabilir veya erişilemez olabilir.

---

## 🔒 Gizlilik

- Uygulamanın **kendi sunucusu yoktur**; tüm kod tarayıcınızda çalışır.
- Konum ve kullanıcı verileri yalnızca tarayıcınızın `localStorage` alanında tutulur.
- Konum özellikleri için tarayıcı izni istenir; reddetmeniz durumunda IP tabanlı konum veya elle seçim kullanılabilir.
- Şifre sızıntısı kontrolünde yalnızca şifrenin SHA-1 özetinin ilk 5 karakteri gönderilir.
- Harita, hava, konum arama gibi işlemler yukarıdaki üçüncü taraf servislere istek atar; bu servislerin kendi gizlilik politikaları geçerlidir.

---

## ⚠️ Sorumluluk Reddi

Deprem, afet, hava durumu, namaz vakti ve acil durum bilgileri üçüncü taraf kaynaklardan gelir ve **resmi uyarı sistemlerinin yerini tutmaz**. Can ve mal güvenliğini ilgilendiren durumlarda daima resmi kurumların (AFAD, MGM, Kandilli vb.) açıklamalarını esas alın.

---

## 🗂️ Proje Yapısı

```
.
├── index.html   # Uygulamanın tamamı (HTML + CSS + JS)
├── README.md
└── LICENSE
```

---

## 🇬🇧 English Summary

**KRONOS // ULTRA** is a single-file, serverless, cyberpunk-style dashboard built around an interactive 3D Earth (Three.js) with a 2D map mode. It combines location tools (GPS/IP, nearby places, prayer times & qibla, trip log, SOS share), weather & air quality, ISS and satellite tracking, live earthquakes and fault lines, network tools (speed test, packet analysis, DoH DNS benchmark, IP info), currency & crypto, security utilities (hash lab, password strength, Pwned Passwords check), world clock, unit converter and more. Open `index.html` in a browser, or host it on GitHub Pages. UI languages: Turkish and English. Login credentials are encrypted with AES-256-GCM + PBKDF2 and stored locally only.

---

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) ile paylaşılmıştır. Kodu özgürce kullanabilir, değiştirebilir, dağıtabilir ve kendi projelerinde kullanabilirsiniz; tek şart telif hakkı bildiriminin ve lisans metninin korunmasıdır.

Projede kullanılan harici kütüphaneler (ör. Three.js) ve veri servisleri kendi lisans ve kullanım koşullarına tabidir.

## 🤝 Katkı

Hata bildirimleri, öneriler ve pull request'ler memnuniyetle karşılanır. Bir [issue](../../issues) açabilir veya depoyu fork'layıp değişikliklerinizi gönderebilirsiniz.

---

<p align="center">MIT © 2026 ilkeryegit7-dot</p>
