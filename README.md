# 🍏 Apple Store Homepage Clone

Apple Store modern giriş sayfasının HTML5 ve CSS3 ile geliştirilen piksel odaklı tasarım klonudur. Projede Apple'ın minimalist, ferah arka planlı ve temiz tipografi yaklaşımı baz alınarak statik bir landing page oluşturulmuştur.

> ⚠️ **Yasal Uyarı / Disclaimer:** Bu proje yalnızca eğitim ve pratik amaçlı geliştirilmiştir. Görsel ve marka materyalleri Apple Inc.'e aittir.

---

## 🚀 Tamamlanan Özellikler

- [x] **Global Navigasyon Çubuğu (Navbar):**
  - Orijinal Apple SVG ikonları (Logo, Arama, Çanta)
  - `position: sticky` ile üstte sabitlenen yapı
  - `backdrop-filter: blur(20px)` ile buzlu cam (frosted glass) efekti
  - Flexbox ile dengeli aralık ve link hover geçişleri

- [x] **Duyuru & Kampanya Bandı (Promo Ribbon):**
  - Eğitime özel kampanya metni ve `<sup>` kullanımı
  - Inline SVG (çember içi artı ikonu) ile dikey hizalı etkileşimli bağlantı

- [x] **Store Karşılama Başlığı (Store Header):**
  - Büyük "Store" tipografisi
  - Sağa yaslı slogan ve harici uzman/mağaza yönlendirme bağlantıları
  - Flexbox `space-between` ile iki yana dağıtılmış düzen

- [x] **Yatay Kaydırılabilir Ürün/Kategori Vitrini (Chapter Navigation):**
  - Mac, iPhone, iPad, Apple Watch, AirPods, AirTag, Apple TV 4K, HomePod, Aksesuarlar
  - `overflow-x: auto` ve gizlenmiş kaydırma çubuğu ile akıcı yatay kaydırma
  - `align-items: flex-end` ile alt tabana hizalı dengeli kart yapısı
  - Hover anında hafif büyüme efekti (`transform: scale(1.05)`)

- [x] **Son Çıkanlar Ürün Kartları (Product Shelf):**
  - iPhone, Mac, iPad, Apple Watch, AirPods ve Studio Display ürün kartları
  - 14 karttan oluşan genişletilmiş ürün vitrini
  - Açık ve koyu kart temaları, ürün görselleri ve fiyat bilgileri
  - Hover büyüme efekti ve yatay kaydırılabilir kart düzeni

- [x] **Yardım Bölümü (Help Shelf):**
  - "Yardım burada. Ne zaman ve ne şekilde ihtiyacınız olursa." başlığı
  - Apple Uzmanı, Apple Intelligence ve Today at Apple kartları
  - `shelf-section2` görselleriyle desteklenen dört yatay kaydırılabilir kart

- [x] **Neden Apple Store? Bölümü:**
  - Ödeme seçenekleri, kişiselleştirme, ücretsiz gönderim ve Apple Store uygulaması kartları
  - Mac kişiselleştirme kartı ve renkli inline SVG ikonlar
  - Yatay kaydırma ve kartların üzerine gelince büyüme efekti

- [x] **Aksesuarlar Vitrini (Accessories Shelf):**
  - "Yeni ve büyüleyici" ile "Tüm aksesuarları keşfedin" özel başlık ve vitrin kartları
  - Kılıf, MagSafe şarj cihazı, kordon, klavye ve pil aksesuarları için dikey ürün kartı mimarisi
  - Farklı renk seçeneklerini gösteren etkileşimli renk paletleri (swatches)
  - Orijinal Apple Store hiyerarşisine uygun başlık, etiket ve fiyat hizalaması

- [x] **Responsive Tasarım:**
  - Mobil, tablet ve masaüstü ekranlara uyumlu düzen
  - 240 px ve altındaki Apple Watch boyutlarındaki ekranlar için kompakt yerleşim
  - Mobilde yatay kaydırılabilir navbar ve ürün vitrinleri
  - Ekran genişliğine göre uyarlanan başlıklar, boşluklar ve kartlar
  - Aksesuar tanıtım görsellerini kırpmadan gösteren duyarlı görsel yerleşimi
  - Bölüm başlıkları ve kartların ortak yatay hizası

---

## 🛠️ Kullanılan Teknolojiler

- **HTML5** (Semantik etiketler, Inline SVG)
- **CSS3** (Flexbox, Backdrop Filter, CSS Reset, Custom Transitions)

---

## ▶️ Projeyi Görüntüleme

Bu proje statik bir web sayfasıdır. Görüntülemek için:

1. **Canlı demoyu görüntülemek için:** [Apple Store Homepage Clone](https://altunoglu08068.github.io/apple-landing-page-clone/)
2. Proje klasöründeki `index.html` dosyasına çift tıklayarak doğrudan herhangi bir tarayıcıda açabilirsiniz.
3. Veya VS Code kullanıyorsanız **Live Server** eklentisi ile tek tıkla çalıştırabilirsiniz.

---

## 📁 Proje Yapısı

```text
apple-landing-page-clone/
├── index.html
├── css/
│   └── style.css
├── assets/
│   └── images/
│       ├── nav-section1/
│       ├── shelf-section1/
│       ├── shelf-section2/
│       └── shelf-section3/
├── js/
│   └── script.js
└── README.md