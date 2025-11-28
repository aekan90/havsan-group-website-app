# HAVSAN GROUP - DEVELOPMENT TASKS

**Proje:** HAVSAN Group Kurumsal Web Sitesi - Çift Modlu İnteraktif Platform  
**Teknoloji:** HTML5, CSS3, Vanilla JavaScript  
**Backend:** n8n (Self-hosted) + Supabase  
**Hosting:** Coolify  
**Tarih:** 29 Kasım 2025  
**Versiyon:** 1.0

---

## 📊 ÖZET

- **Toplam Faz:** 7
- **Toplam Görev:** 112
- **Tahmini Süre:** ~85 saat
- **Kritik Yol Görevleri:** 18

---

## 🔴 FAZ 0: ÖN HAZIRLIK VE CLARIFICATION

> **Amaç:** Müşteriden eksik bilgileri toplamak ve projeye başlamadan önce tüm belirsizlikleri gidermek.

### 0.1 İçerik Toplama
- [ ] `[30m]` 🔴 CRITICAL - Fotoğraf arşivi topla (Robotik kodlama galeri için minimum 20 fotoğraf)
- [ ] `[20m]` Testimonial içerikleri topla (3-5 gerçek müşteri yorumu + fotoğraf)
- [ ] `[15m]` Google Rozet görsellerini topla (Gemini Educator, Workspace Partner - SVG/PNG)
- [ ] `[10m]` Logo dosyalarını topla (Ana logo SVG + PNG, farklı boyutlar)
- [ ] `[10m]` Sertifika PDF'lerini topla (ISO 42001, ISO 27001, KVKK)
- [ ] `[15m]` Referans firma logoları topla (minimum 8-12 logo - şeffaf PNG)

### 0.2 Teknik Kararlar
- [ ] `[15m]` Müşteri ile hosting platformu onayla (Coolify vs Vercel)
- [ ] `[10m]` Domain DNS ayarlarına erişim sağla (havsan.cloud)
- [ ] `[20m]` n8n instance kurulumunu planla (self-hosted vs cloud)
- [ ] `[15m]` Supabase project oluştur ve credentials al

### 0.3 Tasarım Onayları
- [ ] `[30m]` Renk paleti finalize et (Mod A: Mavi/Gri, Mod B: Turuncu/Yeşil)
- [ ] `[20m]` Tipografi seçimlerini onayla (Google Fonts: Poppins + Inter)
- [ ] `[15m]` İkon seti seç (Font Awesome vs Custom SVG)

**Faz 0 Toplam:** ~3.5 saat

---

## 🔵 FAZ 1: PROJE KURULUMU VE GIT SETUP

> **Amaç:** Proje klasör yapısını oluşturmak, Git repository'yi initialize etmek.

### 1.1 Proje Klasör Yapısı
- [ ] `[20m]` 🔴 CRITICAL - Proje root klasörünü oluştur ve temel yapıyı kur
  ```powershell
  mkdir havsan-group-website-app
  cd havsan-group-website-app
  mkdir public, public/assets, public/assets/icons, public/assets/logos, public/assets/images
  mkdir css, js, js/modules
  ```
- [ ] `[15m]` HTML dosyalarını oluştur (`index.html`, `kvkk.html`)
- [ ] `[10m]` CSS klasör yapısı kur (`main.css`, `reset.css`, `variables.css`, `components.css`)
- [ ] `[10m]` JavaScript klasör yapısı kur (`main.js`, `modules/modeSwitch.js`, `modules/form.js`)

### 1.2 Git & GitHub Setup
- [ ] `[10m]` 🔴 CRITICAL - Git repository initialize et
  ```powershell
  git init
  git branch -M main
  ```
- [ ] `[15m]` GitHub'da remote repository oluştur (`havsan-group-website-app`)
- [ ] `[10m]` `.gitignore` dosyası oluştur
  ```
  .env
  .DS_Store
  node_modules/
  *.log
  ```
- [ ] `[5m]` `.env.example` dosyası oluştur (API endpoints template)
- [ ] `[10m]` İlk commit: `"chore: Initialize project structure"`
- [ ] `[5m]` Remote ekle ve push et
  ```powershell
  git remote add origin <github-url>
  git push -u origin main
  ```

### 1.3 Development Tools Setup
- [ ] `[15m]` VS Code workspace settings kur (`.vscode/settings.json`)
- [ ] `[10m]` Live Server extension kur ve test et
- [ ] `[10m]` Prettier config ekle (`.prettierrc`)
- [ ] `[5m]` EditorConfig ekle (`.editorconfig`)

**Faz 1 Toplam:** ~2.5 saat

---

## 🟢 FAZ 2: BACKEND SETUP (n8n + Supabase)

> **Amaç:** Form handling, email automation ve database altyapısını kurmak.

### 2.1 Supabase Database Setup
- [ ] `[30m]` 🔴 CRITICAL - Supabase project oluştur ve database schema tasarla
- [ ] `[45m]` Tables oluştur:
  - `contact_form_submissions` (id, name, email, phone, company, message, created_at)
  - `newsletter_subscribers` (id, email, subscribed_at, is_active)
  - `mod_a_inquiries` (id, name, email, phone, inquiry_type, message, created_at)
  - `mod_b_registrations` (id, parent_name, child_name, child_age, phone, email, created_at)
- [ ] `[30m]` Row Level Security (RLS) policies ekle (public insert, admin read)
- [ ] `[20m]` Supabase API keys'i `.env` dosyasına ekle
- [ ] `[15m]` Test insert/read sorguları yap (Supabase Dashboard)

### 2.2 n8n Workflow Setup
- [ ] `[30m]` 🔴 CRITICAL - n8n instance kur (Coolify üzerinde)
- [ ] `[20m]` n8n credentials ekle (Supabase, Gmail SMTP)
- [ ] `[1h]` **Workflow 1:** Contact Form Handler
  - Webhook trigger → Supabase insert → Email to HAVSAN → Success response
- [ ] `[45m]` **Workflow 2:** Newsletter Subscription Handler
  - Webhook trigger → Supabase insert → Welcome email → Success response
- [ ] `[45m]` **Workflow 3:** Mod A Inquiry Handler
  - Webhook trigger → Supabase insert → Notification email → Success response
- [ ] `[45m]` **Workflow 4:** Mod B Registration Handler
  - Webhook trigger → Supabase insert → Confirmation email to parent → Success response
- [ ] `[30m]` Test tüm workflow'ları (Postman ile webhook test)
- [ ] `[20m]` Workflow JSON'larını export et ve `BACKEND/workflows/` klasörüne kaydet

### 2.3 Email Templates
- [ ] `[45m]` HTML email template tasarla (responsive, inline CSS)
- [ ] `[30m]` Template 1: Contact Form Confirmation (kullanıcıya)
- [ ] `[30m]` Template 2: New Contact Notification (HAVSAN'a)
- [ ] `[20m]` Template 3: Newsletter Welcome Email
- [ ] `[20m]` Template 4: Registration Confirmation (Mod B)

**Faz 2 Toplam:** ~9 saat  
**⚠️ Dependencies:** Faz 0.2 tamamlanmış olmalı

---

## 🟣 FAZ 3: CORE UI COMPONENTS (HTML + CSS)

> **Amaç:** Reusable UI bileşenlerini oluşturmak (button, card, modal, input, loader).

### 3.1 CSS Foundation
- [ ] `[30m]` 🔴 CRITICAL - `css/reset.css` oluştur (CSS normalize)
- [ ] `[45m]` `css/variables.css` oluştur (design system):
  ```css
  :root {
    /* Colors - Mod A */
    --color-primary-a: #0066CC;
    --color-secondary-a: #00A86B;
    /* Colors - Mod B */
    --color-primary-b: #FF6B35;
    --color-secondary-b: #FFD700;
    /* Typography */
    --font-heading: 'Poppins', sans-serif;
    --font-body: 'Inter', sans-serif;
    /* Spacing */
    --spacing-xs: 8px;
    --spacing-sm: 16px;
    --spacing-md: 24px;
    --spacing-lg: 32px;
    --spacing-xl: 48px;
    /* Breakpoints */
    --breakpoint-mobile: 768px;
    --breakpoint-tablet: 1024px;
    --breakpoint-desktop: 1280px;
  }
  ```
- [ ] `[20m]` Google Fonts import et (Poppins, Inter)
- [ ] `[30m]` Base typography styles (`h1`-`h6`, `p`, `a`)

### 3.2 Shared Components (HTML + CSS)
- [ ] `[45m]` Button component (`components.css`)
  - Variants: `.btn-primary`, `.btn-secondary`, `.btn-outline`
  - States: `:hover`, `:active`, `:disabled`
  - Sizes: `.btn-sm`, `.btn-md`, `.btn-lg`
- [ ] `[30m]` Card component (`.card`, `.card-header`, `.card-body`, `.card-footer`)
- [ ] `[45m]` Modal component (`.modal`, `.modal-overlay`, `.modal-close`)
  - Animations: fade in/out
- [ ] `[30m]` Input component (`.input`, `.input-error`, `.input-success`)
  - Types: text, email, tel, textarea
- [ ] `[20m]` Loader component (`.loader`, CSS spinner animation)
- [ ] `[20m]` Badge component (`.badge`, color variants)
- [ ] `[20m]` Tooltip component (`.tooltip`, position: top/bottom/left/right)

### 3.3 Layout Components
- [ ] `[30m]` Grid system (`.container`, `.row`, `.col-*`)
- [ ] `[20m]` Section wrapper (`.section`, padding, margin utilities)
- [ ] `[15m]` Utility classes (`.text-center`, `.mt-*`, `.mb-*`, `.hidden`, `.visible`)

**Faz 3 Toplam:** ~6 saat

---

## 🟡 FAZ 4: HEADER & FOOTER (Layout Sabit Bileşenler)

> **Amaç:** Sticky header (mod switch + navigation) ve footer oluşturmak.

### 4.1 Header Component
- [ ] `[1h]` 🔴 CRITICAL - HTML yapısı oluştur (`<header>`, logo, mod switch butonları)
  ```html
  <header class="header">
    <div class="container">
      <div class="header__logo">
        <img src="assets/logos/havsan-logo.svg" alt="HAVSAN Group">
      </div>
      <div class="header__mode-switch">
        <button class="mode-btn mode-btn--active" data-mode="mod-a">YAPAY ZEKA EĞİTİMİ</button>
        <button class="mode-btn" data-mode="mod-b">ROBOTİK KODLAMA</button>
      </div>
      <nav class="header__nav" id="header-nav">
        <!-- Dinamik menü buraya inject edilecek (JS ile) -->
      </nav>
      <button class="hamburger" id="hamburger-btn">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
  </header>
  ```
- [ ] `[1.5h]` CSS styling (`css/header.css`):
  - Sticky positioning
  - Mod switch buton tasarımı (active/inactive states)
  - Hamburger menu (mobile)
  - Responsive (mobile: hamburger, desktop: horizontal menu)
- [ ] `[30m]` Logo optimizasyonu (SVG cleanup, multiple sizes export)

### 4.2 Navigation (Dinamik Menü)
- [ ] `[45m]` JavaScript modülü: `js/modules/navigation.js`
  - Mod A menüsü: ["Kurumsal AI Eğitimi", "Yazılım Geliştirme", "Referanslar"]
  - Mod B menüsü: ["Eğitim Felsefemiz", "Galeri"]
  - `renderNav(mode)` fonksiyonu
  - Smooth scroll (anchor link navigation)
- [ ] `[30m]` Mobile hamburger menu (toggle open/close)
- [ ] `[20m]` Active link highlighting (scroll position detection)

### 4.3 Footer Component
- [ ] `[1h]` HTML yapısı oluştur (3 sütun: İletişim, Hızlı Linkler, Sosyal Medya)
  ```html
  <footer class="footer">
    <div class="container">
      <div class="footer__col footer__col--contact">
        <h3>İletişim</h3>
        <p>Telefon: 05347855957</p>
        <p>Email: bilgi@havsanrobotik.com.tr</p>
        <p>Adres: Ataşehir Mah. Şeyh Edebali Sk No:10/B, Elazığ</p>
      </div>
      <div class="footer__col footer__col--links">
        <h3>Hızlı Linkler</h3>
        <ul>
          <li><a href="#home">Ana Sayfa</a></li>
          <li><a href="#about">Hakkımızda</a></li>
          <li><a href="kvkk.html">KVKK</a></li>
        </ul>
      </div>
      <div class="footer__col footer__col--social">
        <h3>Sosyal Medya</h3>
        <!-- Icon linkler buraya -->
      </div>
    </div>
    <div class="footer__newsletter">
      <!-- Newsletter form buraya (Faz 6'da eklenecek) -->
    </div>
    <div class="footer__copyright">
      <p>&copy; 2025 HAVSAN Group. Tüm hakları saklıdır.</p>
    </div>
  </footer>
  ```
- [ ] `[45m]` CSS styling (`css/footer.css`)
  - 3 column grid (responsive: mobile = 1 col, tablet = 2 col, desktop = 3 col)
  - Newsletter form styling
- [ ] `[30m]` Google Maps embed ekle (iframe)
- [ ] `[20m]` Sosyal medya ikonları ekle (Font Awesome CDN)

**Faz 4 Toplam:** ~7 saat

---

## 🔴 FAZ 5: MOD SWITCH SYSTEM (Core Feature)

> **Amaç:** Çift mod sistemi (Mod A ↔ Mod B) geçişini implement etmek.

### 5.1 Mode Switch Logic
- [ ] `[2h]` 🔴 CRITICAL - JavaScript modülü: `js/modules/modeSwitch.js`
  ```javascript
  const ModeSwitch = {
    currentMode: 'mod-a', // default
    init() {
      this.bindEvents();
      this.loadMode(this.currentMode);
    },
    bindEvents() {
      document.querySelectorAll('.mode-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          const mode = e.target.dataset.mode;
          this.switchMode(mode);
        });
      });
    },
    switchMode(mode) {
      if (mode === this.currentMode) return;
      
      // Fade out current content
      document.body.classList.add('transitioning');
      
      setTimeout(() => {
        this.currentMode = mode;
        this.loadMode(mode);
        document.body.classList.remove('transitioning');
      }, 300);
    },
    loadMode(mode) {
      // Update active button
      // Load content for selected mode
      // Update navigation menu
      // Update color theme (CSS variables)
    }
  };
  ```
- [ ] `[1h]` CSS transitions (fade in/out, color theme switch)
  ```css
  body.transitioning {
    opacity: 0;
    transition: opacity 0.3s ease;
  }
  body[data-mode="mod-a"] {
    --color-primary: var(--color-primary-a);
  }
  body[data-mode="mod-b"] {
    --color-primary: var(--color-primary-b);
  }
  ```
- [ ] `[30m]` LocalStorage persistence (son seçilen modu hatırla)
- [ ] `[20m]` Browser back/forward button desteği (History API)

### 5.2 Content Container Setup
- [ ] `[30m]` HTML container yapısı:
  ```html
  <main id="main-content">
    <div id="mod-a-content" class="mode-content active">
      <!-- Mod A içeriği buraya -->
    </div>
    <div id="mod-b-content" class="mode-content hidden">
      <!-- Mod B içeriği buraya -->
    </div>
  </main>
  ```
- [ ] `[20m]` CSS show/hide logic (`.active`, `.hidden`)

**Faz 5 Toplam:** ~4.5 saat  
**⚠️ Dependencies:** Faz 4.1, Faz 4.2 tamamlanmış olmalı

---

## 🟠 FAZ 6: MOD A - KURUMSAL AI SAYFASI

> **Amaç:** Mod A (B2B) içeriğini oluşturmak (Hero, Faydalar, Hizmetler, Trust Signals).

### 6.1 Hero Section (Mod A)
- [ ] `[1h]` HTML yapısı + içerik yazımı
  ```html
  <section class="hero hero--mod-a">
    <div class="container">
      <h1>Yapay Zeka ile Kurumunuzu Geleceğe Taşıyın</h1>
      <p>ISO 42001 ve ISO 27001 sertifikalı, Google Partner ile güvenli AI dönüşümü</p>
      <button class="btn btn-primary" onclick="scrollToForm()">Ücretsiz Danışmanlık Alın</button>
    </div>
  </section>
  ```
- [ ] `[45m]` CSS styling (background gradient, typography, CTA button)
- [ ] `[30m]` Background image optimization (WebP + fallback JPG)

### 6.2 Birimlere Özel Faydalar (Icon Grid)
- [ ] `[1.5h]` HTML: 4 kart (Üretim, Satış/Pazarlama, İK, Finans)
  ```html
  <section class="benefits">
    <div class="container">
      <h2>İşletmenizin Her Departmanına Özel AI Çözümleri</h2>
      <div class="benefits__grid">
        <div class="benefit-card">
          <img src="assets/icons/production.svg" alt="Üretim">
          <h3>Üretim</h3>
          <p>Verimlilik %30 artışı, kestirimci bakımla duruş süreleri minimize edilir</p>
        </div>
        <!-- Diğer 3 kart -->
      </div>
    </div>
  </section>
  ```
- [ ] `[1h]` CSS: Grid layout (4 col → 2 col → 1 col responsive)
- [ ] `[30m]` İkonlar oluştur/topla (SVG, 4 adet: production, sales, hr, finance)
- [ ] `[20m]` Hover animasyonları (card lift, icon scale)

### 6.3 Özel Ürün Tanıtımı (Gemini)
- [ ] `[45m]` HTML: Highlight card (farklı styling)
- [ ] `[30m]` CSS: Özel gradient, badge, CTA button
- [ ] `[15m]` CTA modal açılışı (dummy - gerçek demo Faz 6'da)

### 6.4 Yazılım Geliştirme Hizmetleri
- [ ] `[1h]` HTML: 3 hizmet kartı (Mobil, Web, Özel Yazılım)
- [ ] `[45m]` CSS: Card grid (3 col → 1 col responsive)
- [ ] `[30m]` Google Workspace badge ekle (logo + tooltip)

### 6.5 Trust Signals (Sertifikalar, Referanslar, Testimonials)
- [ ] `[1h]` HTML: Sertifikasyon rozetleri (ISO 42001, ISO 27001, KVKK)
  - Tıklanabilir (PDF modal açılışı)
- [ ] `[45m]` CSS: Badge grid, hover effects
- [ ] `[1h]` HTML: Referans logoları grid (8-12 logo)
  - Grayscale default, color on hover
- [ ] `[30m]` Logo optimizasyonu (şeffaf PNG, uniform size)
- [ ] `[1.5h]` Testimonial slider (SwiperJS integration)
  ```html
  <div class="swiper testimonial-slider">
    <div class="swiper-wrapper">
      <div class="swiper-slide testimonial-card">
        <img src="assets/images/testimonial-1.jpg" alt="Ahmet Y.">
        <p>"HAVSAN'ın AI eğitimi sayesinde üretim verimliliğimiz %25 arttı"</p>
        <span>Ahmet Y. - Üretim Müdürü, XYZ Ltd.</span>
      </div>
      <!-- Diğer testimonial'lar -->
    </div>
  </div>
  ```
- [ ] `[30m]` SwiperJS CDN ekle ve konfigüre et (autoplay, pagination)

**Faz 6 Toplam:** ~12 saat  
**⚠️ Dependencies:** Faz 5 tamamlanmış olmalı

---

## 🟢 FAZ 7: MOD B - ROBOTİK KODLAMA SAYFASI

> **Amaç:** Mod B (B2C) içeriğini oluşturmak (Hero, Eğitim Felsefesi, Galeri, Güvence).

### 7.1 Hero Section (Mod B)
- [ ] `[1h]` HTML yapısı + içerik yazımı (duygusal ton)
  ```html
  <section class="hero hero--mod-b">
    <div class="container">
      <h1>Çocuğunuz Sadece Kodlamayı Öğrenmiyor, Üretmeyi Öğreniyor</h1>
      <p>Takım çalışması, problem çözme ve özgüven kazandıran robotik kodlama eğitimi</p>
      <button class="btn btn-primary">Ücretsiz Deneme Dersi İçin Kayıt Olun</button>
    </div>
  </section>
  ```
- [ ] `[45m]` CSS styling (farklı color scheme, turuncu/yeşil tema)
- [ ] `[30m]` Background image (çocuklar grup çalışırken - placeholder kullan)

### 7.2 Eğitim Felsefesi (3 Sütun Değer Önerisi)
- [ ] `[1h]` HTML: 3 value proposition kartı (Takım Ruhu, Üretim Kültürü, Özgüven)
  ```html
  <section class="philosophy">
    <div class="container">
      <h2>Neden HAVSAN Robotik Kodlama?</h2>
      <div class="philosophy__grid">
        <div class="philosophy-card">
          <img src="assets/icons/teamwork.svg" alt="Takım Ruhu">
          <h3>Birlikte Üretiyoruz</h3>
          <p>Biz sadece kodlamayı değil, birlikte çalışmayı öğretiyoruz...</p>
        </div>
        <!-- Diğer 2 kart -->
      </div>
    </div>
  </section>
  ```
- [ ] `[45m]` CSS: 3 col grid, icon + text layout
- [ ] `[30m]` İkonlar oluştur/topla (teamwork, production, confidence)

### 7.3 Fotoğraf Galerisi (Lightbox)
- [ ] `[2h]` 🔴 CRITICAL - HTML: Masonry grid layout
  ```html
  <section class="gallery">
    <div class="container">
      <h2>Projelerimizden Kareler</h2>
      <div class="gallery__grid">
        <a href="assets/images/gallery/01.jpg" class="gallery-item" data-lightbox="gallery">
          <img src="assets/images/gallery/01-thumb.jpg" alt="Arduino proje geliştirme">
          <div class="gallery-item__caption">Arduino ile akıllı sera projesi</div>
        </a>
        <!-- Diğer fotoğraflar (minimum 20) -->
      </div>
    </div>
  </section>
  ```
- [ ] `[1h]` LightGallery.js integration
  - CDN ekle: `<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lightgallery@2.7.1/css/lightgallery.min.css">`
  - Initialize: `lightGallery(document.getElementById('gallery'))`
- [ ] `[45m]` CSS: Masonry grid (3 col → 2 col → 1 col responsive)
- [ ] `[1h]` Lazy loading implement et (Intersection Observer API)
  ```javascript
  const lazyImages = document.querySelectorAll('img[data-src]');
  const imageObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const img = entry.target;
        img.src = img.dataset.src;
        imageObserver.unobserve(img);
      }
    });
  });
  lazyImages.forEach(img => imageObserver.observe(img));
  ```
- [ ] `[30m]` Fotoğraf optimizasyonu (WebP + JPG fallback, thumbnail generation)

### 7.4 Kurumsal Güvence (Trust Banner)
- [ ] `[30m]` HTML: Güven bandı (Elazığ'da tek Google sertifikalı kurum vurgusu)
- [ ] `[20m]` CSS: Highlight background, badge styling
- [ ] `[15m]` Google Gemini Educator badge ekle

**Faz 7 Toplam:** ~10 saat  
**⚠️ Dependencies:** Faz 5 tamamlanmış olmalı

---

## 🟣 FAZ 8: FORM HANDLING & VALIDATION

> **Amaç:** Contact form, newsletter form ve form validation logic implement etmek.

### 8.1 Contact Form (Ortak)
- [ ] `[1h]` HTML form yapısı (floating label design)
  ```html
  <form id="contact-form" class="contact-form">
    <div class="form-group">
      <input type="text" id="name" name="name" required>
      <label for="name">Ad Soyad</label>
      <span class="error-message"></span>
    </div>
    <div class="form-group">
      <input type="email" id="email" name="email" required>
      <label for="email">E-posta</label>
      <span class="error-message"></span>
    </div>
    <div class="form-group">
      <input type="tel" id="phone" name="phone" required>
      <label for="phone">Telefon</label>
      <span class="error-message"></span>
    </div>
    <div class="form-group">
      <input type="text" id="company" name="company">
      <label for="company">Şirket/Kurum (opsiyonel)</label>
    </div>
    <div class="form-group">
      <textarea id="message" name="message" required></textarea>
      <label for="message">Mesajınız</label>
      <span class="error-message"></span>
    </div>
    <div class="form-group form-group--checkbox">
      <input type="checkbox" id="kvkk" name="kvkk" required>
      <label for="kvkk">KVKK metnini okudum, onaylıyorum</label>
    </div>
    <button type="submit" class="btn btn-primary">
      <span class="btn-text">Gönder</span>
      <span class="btn-loader hidden"></span>
    </button>
  </form>
  ```
- [ ] `[1h]` CSS: Floating label animation, error states, responsive layout
- [ ] `[2h]` JavaScript: `js/modules/form.js` - Form validation logic
  ```javascript
  const FormValidator = {
    rules: {
      name: { required: true, minLength: 3 },
      email: { required: true, email: true },
      phone: { required: true, pattern: /^05\d{9}$/ },
      message: { required: true, minLength: 10 }
    },
    validate(form) {
      // Validation logic
    },
    showError(field, message) {
      // Error display
    },
    clearError(field) {
      // Clear error
    }
  };
  ```
- [ ] `[1h]` Real-time validation (input blur event)
- [ ] `[1.5h]` Form submission logic (n8n webhook POST request)
  ```javascript
  async function submitForm(formData) {
    try {
      const response = await fetch('https://n8n.havsan.cloud/webhook/contact-form', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData)
      });
      
      if (response.ok) {
        showSuccessMessage();
        form.reset();
      } else {
        showErrorMessage();
      }
    } catch (error) {
      console.error('Form submission error:', error);
      showErrorMessage();
    }
  }
  ```
- [ ] `[30m]` Success/error modal (toast notification)
- [ ] `[20m]` Loading state (button spinner, disable form)

### 8.2 Newsletter Form (Footer)
- [ ] `[45m]` HTML: Mini form (email only)
- [ ] `[30m]` CSS: Inline form styling
- [ ] `[45m]` JavaScript: Validation + submission (n8n webhook)
- [ ] `[15m]` Success toast notification

### 8.3 Mod-Specific Forms (Opsiyonel - gelecekte eklenebilir)
- [ ] `[1h]` Mod A: Inquiry form (kurumsal talep formu)
- [ ] `[1h]` Mod B: Registration form (deneme dersi kayıt formu)

**Faz 8 Toplam:** ~11 saat  
**⚠️ Dependencies:** Faz 2.2 (n8n workflows) tamamlanmış olmalı

---

## 🔵 FAZ 9: ANIMATIONS & INTERACTIONS

> **Amaç:** Scroll animations, hover effects, page transitions eklemek.

### 9.1 Scroll Animations (AOS.js)
- [ ] `[20m]` AOS.js CDN ekle
  ```html
  <link rel="stylesheet" href="https://unpkg.com/aos@2.3.4/dist/aos.css">
  <script src="https://unpkg.com/aos@2.3.4/dist/aos.js"></script>
  ```
- [ ] `[30m]` Initialize AOS ve data attributes ekle
  ```javascript
  AOS.init({
    duration: 800,
    easing: 'ease-in-out',
    once: true,
    offset: 100
  });
  ```
  ```html
  <div class="card" data-aos="fade-up" data-aos-delay="100">...</div>
  ```
- [ ] `[1h]` Tüm section'lara AOS attributes ekle (fade-up, fade-left, zoom-in)

### 9.2 Hover Effects & Micro-interactions
- [ ] `[45m]` Button hover effects (scale, shadow, color transition)
- [ ] `[30m]` Card hover effects (lift, shadow grow)
- [ ] `[20m]` Image hover effects (zoom, overlay)
- [ ] `[20m]` Icon hover effects (rotate, bounce)

### 9.3 Smooth Scrolling
- [ ] `[30m]` CSS smooth scroll behavior
  ```css
  html {
    scroll-behavior: smooth;
  }
  ```
- [ ] `[20m]` JavaScript scroll to section (anchor links)

**Faz 9 Toplam:** ~4 saat

---

## 🟢 FAZ 10: SEO & PERFORMANCE OPTIMIZATION

> **Amaç:** SEO meta tags, Open Graph, performance optimization.

### 10.1 SEO Meta Tags
- [ ] `[45m]` `index.html` meta tags ekle
  ```html
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HAVSAN Group | Yapay Zeka Eğitimi & Robotik Kodlama - Elazığ</title>
    <meta name="description" content="ISO sertifikalı yapay zeka eğitimi, Google Workspace danışmanlığı ve robotik kodlama. Elazığ'da Google Gemini Educator sertifikalı tek eğitim kurumu.">
    <meta name="keywords" content="yapay zeka eğitimi, robotik kodlama, elazığ, ISO 42001, Google Partner">
    <meta name="author" content="HAVSAN Group">
    
    <!-- Open Graph -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://havsan.cloud">
    <meta property="og:title" content="HAVSAN Group | Yapay Zeka & Robotik Kodlama">
    <meta property="og:description" content="ISO sertifikalı AI eğitimi ve robotik kodlama kursu">
    <meta property="og:image" content="https://havsan.cloud/assets/images/og-image.jpg">
    
    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="HAVSAN Group | Yapay Zeka & Robotik Kodlama">
    <meta name="twitter:description" content="ISO sertifikalı AI eğitimi">
    <meta name="twitter:image" content="https://havsan.cloud/assets/images/twitter-card.jpg">
  </head>
  ```
- [ ] `[20m]` Favicon set oluştur (16x16, 32x32, 180x180, 192x192)
- [ ] `[15m]` `robots.txt` oluştur
  ```
  User-agent: *
  Allow: /
  Sitemap: https://havsan.cloud/sitemap.xml
  ```
- [ ] `[30m]` `sitemap.xml` oluştur
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
    <url>
      <loc>https://havsan.cloud/</loc>
      <lastmod>2025-11-29</lastmod>
      <changefreq>weekly</changefreq>
      <priority>1.0</priority>
    </url>
    <url>
      <loc>https://havsan.cloud/kvkk.html</loc>
      <lastmod>2025-11-29</lastmod>
      <changefreq>monthly</changefreq>
      <priority>0.5</priority>
    </url>
  </urlset>
  ```

### 10.2 Semantic HTML
- [ ] `[1h]` Tüm sayfalarda semantic tags kullan (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- [ ] `[30m]` ARIA labels ekle (accessibility için)
  ```html
  <button aria-label="Menüyü aç" class="hamburger">...</button>
  ```
- [ ] `[20m]` Alt texts ekle (tüm görseller için açıklayıcı)

### 10.3 Performance Optimization
- [ ] `[45m]` Image optimization (WebP conversion, compression)
  - Tool: Squoosh, ImageOptim
- [ ] `[30m]` CSS minification (CSS minifier tool)
- [ ] `[30m]` JavaScript minification (Terser, UglifyJS)
- [ ] `[20m]` Defer/Async script loading
  ```html
  <script src="js/main.js" defer></script>
  <script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js" defer></script>
  ```
- [ ] `[30m]` Lazy loading images (native + Intersection Observer fallback)
  ```html
  <img src="placeholder.jpg" data-src="real-image.jpg" loading="lazy">
  ```
- [ ] `[20m]` Preload critical assets
  ```html
  <link rel="preload" href="fonts/Poppins-Bold.woff2" as="font" type="font/woff2" crossorigin>
  ```

### 10.4 Browser Compatibility
- [ ] `[30m]` CSS vendor prefixes ekle (autoprefixer)
- [ ] `[20m]` Polyfills ekle (Intersection Observer, Fetch API için)

**Faz 10 Toplam:** ~6.5 saat

---

## 🟡 FAZ 11: TESTING & QA

> **Amaç:** Fonksiyonel testler, responsive testler, cross-browser testler, accessibility testler.

### 11.1 Fonksiyonel Testing
- [ ] `[1h]` 🔴 CRITICAL - Mod switch testleri:
  - Mod A → Mod B geçiş (content, menu, color theme değişimi)
  - Browser back/forward button
  - LocalStorage persistence
- [ ] `[1h]` Form submission testleri:
  - Validation (boş alan, hatalı email, telefon formatı)
  - Success case (n8n webhook tetikleniyor mu?)
  - Error case (network error handling)
- [ ] `[30m]` Navigation testleri:
  - Anchor link smooth scroll
  - Mobile hamburger menu
  - Active link highlighting
- [ ] `[30m]` Gallery testleri:
  - Lightbox açılıyor mu?
  - Lazy loading çalışıyor mu?
  - Next/prev navigation

### 11.2 Responsive Testing
- [ ] `[1h]` Mobile test (375px, 414px)
  - Header sticky
  - Hamburger menu
  - Form layout
  - Gallery grid (1 col)
- [ ] `[45m]` Tablet test (768px, 1024px)
  - Grid layouts (2-3 col)
  - Footer layout (2 col)
- [ ] `[30m]` Desktop test (1280px, 1920px)
  - Max-width container
  - Large screen optimization

### 11.3 Cross-Browser Testing
- [ ] `[30m]` Chrome (latest)
- [ ] `[30m]` Firefox (latest)
- [ ] `[30m]` Safari (latest)
- [ ] `[20m]` Edge (latest)

### 11.4 Accessibility Testing
- [ ] `[30m]` WAVE tool test (webaim.org/wave/)
- [ ] `[30m]` Lighthouse Accessibility score (> 90)
- [ ] `[20m]` Keyboard navigation test (Tab, Enter, Esc)
- [ ] `[20m]` Screen reader test (NVDA/JAWS)

### 11.5 Performance Testing
- [ ] `[30m]` 🔴 CRITICAL - Lighthouse Performance test
  - Performance score: > 90
  - First Contentful Paint (FCP): < 1.8s
  - Largest Contentful Paint (LCP): < 2.5s
  - Cumulative Layout Shift (CLS): < 0.1
- [ ] `[20m]` PageSpeed Insights test (mobile + desktop)
- [ ] `[15m]` WebPageTest (waterfall analizi)

**Faz 11 Toplam:** ~9 saat

---

## 🔴 FAZ 12: DEPLOYMENT & GO-LIVE

> **Amaç:** Production environment setup, domain bağlama, SSL, canlıya alma.

### 12.1 Coolify Setup
- [ ] `[30m]` 🔴 CRITICAL - Coolify dashboard'a giriş yap
- [ ] `[45m]` Yeni project oluştur:
  - Name: `havsan-group-website`
  - Source: GitHub repo
  - Branch: `main`
  - Build command: (static site, build gerekmez)
  - Output directory: `/` (root)
- [ ] `[30m]` Environment variables ekle:
  ```
  N8N_WEBHOOK_BASE_URL=https://n8n.havsan.cloud
  SUPABASE_URL=https://xxxxx.supabase.co
  SUPABASE_ANON_KEY=xxxxx
  ```
- [ ] `[20m]` Custom domain ekle: `havsan.cloud`
- [ ] `[15m]` SSL certificate aktifleştir (Let's Encrypt)

### 12.2 DNS Configuration
- [ ] `[20m]` Hostinger DNS paneline giriş yap
- [ ] `[15m]` A record ekle:
  ```
  Type: A
  Name: @
  Value: [Coolify server IP]
  TTL: 3600
  ```
- [ ] `[15m]` CNAME record ekle (www):
  ```
  Type: CNAME
  Name: www
  Value: havsan.cloud
  TTL: 3600
  ```
- [ ] `[10m]` DNS propagation bekle (15-60 dakika)

### 12.3 Pre-Launch Checklist
- [ ] `[15m]` `.env` dosyası production değerlere güncellenmiş mi?
- [ ] `[10m]` Google Analytics tag eklenmiş mi? (optional)
- [ ] `[10m]` Meta tags (OG image URL) production domain ile güncellenmiş mi?
- [ ] `[10m]` Sitemap.xml production domain ile güncellenmiş mi?
- [ ] `[10m]` KVKK sayfası tamamlanmış mı?
- [ ] `[15m]` Tüm placeholder içerikler gerçek içerikle değiştirilmiş mi?

### 12.4 Deployment
- [ ] `[10m]` 🔴 CRITICAL - GitHub'a final commit push et
  ```powershell
  git add .
  git commit -m "chore: Production ready"
  git push origin main
  ```
- [ ] `[15m]` Coolify auto-deploy tetiklenmesini bekle (webhook)
- [ ] `[20m]` Deployment logs kontrol et (hata var mı?)

### 12.5 Post-Launch Smoke Testing
- [ ] `[30m]` 🔴 CRITICAL - Canlı sitede tüm özellikler test et:
  - [ ] Homepage yükleniyor mu?
  - [ ] Mod switch çalışıyor mu?
  - [ ] Formlar submit ediliyor mu?
  - [ ] Email bildirimleri geliyor mu?
  - [ ] Gallery açılıyor mu?
  - [ ] Mobile responsive çalışıyor mu?
- [ ] `[15m]` SSL certificate geçerli mi? (https://)
- [ ] `[10m]` Google Search Console'a site ekle (indexing için)

### 12.6 Müşteri Teslimi
- [ ] `[30m]` Müşteriye demo yap (Zoom/Teams üzerinden)
- [ ] `[20m]` Admin paneli yoksa, içerik güncelleme rehberi hazırla (PDF)
- [ ] `[15m]` Müşteriden final onay al (email)
- [ ] `[10m]` Repository'yi müşteri hesabına transfer et (optional)

**Faz 12 Toplam:** ~6 saat

---

## 🟣 FAZ 13: POST-LAUNCH & MONITORING

> **Amaç:** Analytics setup, monitoring, ilk 7 gün takip.

### 13.1 Analytics Setup
- [ ] `[30m]` Google Analytics 4 property oluştur
- [ ] `[20m]` GA4 tracking code ekle (`<head>` içine)
- [ ] `[15m]` Conversion goals tanımla (form submission, mod switch)
- [ ] `[20m]` Google Search Console verify et

### 13.2 Monitoring Setup
- [ ] `[20m]` UptimeRobot kur (uptime monitoring)
- [ ] `[15m]` Alert email ayarla (site down olursa bildirim)
- [ ] `[15m]` Coolify monitoring dashboard'u incele (resource usage)

### 13.3 İlk 7 Gün Takip
- [ ] `[30m]` Günlük GA4 raporlarını kontrol et:
  - Ziyaret sayısı
  - Bounce rate
  - Session duration
  - Form submission count
- [ ] `[20m]` n8n workflow execution logs kontrol et (başarılı/başarısız submission'lar)
- [ ] `[15m]` User feedback topla (email/telefon görüşmeleri)

### 13.4 Optimization (İlk hafta bulgularına göre)
- [ ] `[1h]` A/B test planla (CTA button texts, colors)
- [ ] `[30m]` Heatmap tool kur (Hotjar/Microsoft Clarity)
- [ ] `[30m]` SEO raporunu gözden geçir (Google Search Console)

**Faz 13 Toplam:** ~4.5 saat

---

## 📦 BONUS: NICE-TO-HAVE FEATURES (Opsiyonel - Phase 2)

### Bonus 1: Admin Panel (Headless CMS)
- [ ] `[3h]` Strapi/Sanity entegrasyonu (içerik yönetimi için)
- [ ] `[2h]` Gallery fotoğraf yükleme paneli
- [ ] `[1h]` Testimonial CRUD panel

### Bonus 2: Multi-Language Support
- [ ] `[2h]` i18n yapısı kur (en, tr)
- [ ] `[1h]` Language switcher UI

### Bonus 3: Blog Section
- [ ] `[3h]` Blog listing page
- [ ] `[2h]` Blog detail page
- [ ] `[1h]` CMS entegrasyonu

### Bonus 4: Advanced Analytics
- [ ] `[1h]` Heatmap integration (Hotjar)
- [ ] `[1h]` Session recording
- [ ] `[30m]` Conversion funnel tracking

**Bonus Toplam:** ~16.5 saat (Phase 2 için ayrı planlama gerekir)

---

## 📊 TOPLAM ESTİMASYON

| Faz | Süre (saat) | Bağımlılık |
|-----|-------------|------------|
| **Faz 0:** Ön Hazırlık | 3.5 | - |
| **Faz 1:** Proje Kurulumu | 2.5 | Faz 0 |
| **Faz 2:** Backend Setup | 9.0 | Faz 0.2 |
| **Faz 3:** Core UI Components | 6.0 | Faz 1 |
| **Faz 4:** Header & Footer | 7.0 | Faz 3 |
| **Faz 5:** Mod Switch System | 4.5 | Faz 4 |
| **Faz 6:** Mod A Sayfası | 12.0 | Faz 5 |
| **Faz 7:** Mod B Sayfası | 10.0 | Faz 5 |
| **Faz 8:** Form Handling | 11.0 | Faz 2.2 |
| **Faz 9:** Animations | 4.0 | Faz 6, 7 |
| **Faz 10:** SEO & Performance | 6.5 | Faz 9 |
| **Faz 11:** Testing & QA | 9.0 | Faz 10 |
| **Faz 12:** Deployment | 6.0 | Faz 11 |
| **Faz 13:** Post-Launch | 4.5 | Faz 12 |
| **TOPLAM** | **~85 saat** | - |

---

## 🎯 KRİTİK YOL (CRITICAL PATH)

Projenin en hızlı tamamlanması için şu görevler sırayla tamamlanmalı:

1. **[Faz 0]** İçerik toplama (fotoğraflar, logolar, testimonials)
2. **[Faz 1]** Git repository setup
3. **[Faz 2]** Supabase + n8n setup
4. **[Faz 4]** Header component (mod switch butonları)
5. **[Faz 5]** Mod switch system (core feature)
6. **[Faz 6]** Mod A içeriği
7. **[Faz 7]** Mod B içeriği
8. **[Faz 8]** Form handling (conversion critical)
9. **[Faz 11]** Testing (Lighthouse > 90)
10. **[Faz 12]** Deployment

**Minimum Viable Product (MVP) Teslim Süresi:** ~6-7 hafta (haftada 12-14 saat çalışma ile)

---

## 📝 NOTLAR

### Git Commit Konvansiyonları
- `feat:` Yeni özellik (örn: `feat: Add mod switch system`)
- `fix:` Bug fix (örn: `fix: Form validation error`)
- `style:` CSS değişiklikleri (örn: `style: Update button hover effect`)
- `refactor:` Code refactoring (örn: `refactor: Simplify navigation logic`)
- `chore:` Build, config değişiklikleri (örn: `chore: Update .gitignore`)
- `docs:` Dokümantasyon (örn: `docs: Update README`)

### Branch Stratejisi
- `main`: Production branch (canlı site)
- `develop`: Development branch (test ortamı)
- `feature/*`: Feature branches (örn: `feature/mod-switch`)
- `hotfix/*`: Acil bug fix'ler

### Code Review Checklist (Self-Review)
- [ ] Kod okunabilir mi? (naming conventions)
- [ ] Responsive mi? (mobile, tablet, desktop test)
- [ ] Accessibility uyumlu mu? (alt texts, ARIA labels)
- [ ] Performance optimize mi? (lazy loading, minification)
- [ ] Cross-browser uyumlu mu? (Chrome, Firefox, Safari)

---

**SON GÜNCELLEME:** 29 Kasım 2025  
**DOKÜMANTASYON DURUMU:** ✅ Güncel  
**PROJE DURUMU:** 🟡 Planning Phase
