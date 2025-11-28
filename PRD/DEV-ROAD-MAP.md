# 🗺️ FULLSTACK WEB PLATFORMU - MASTER DEVELOPMENT ROADMAP

> **📌 TEMPLATE DOKÜMANI:** Bu doküman generic bir şablondur. Yeni projelere uyarlanabilir.  
> Kendi projeniz için: `[COMPANY_NAME]`, `[YOUR_DOMAIN]`, `[MODULE_A]`, `[MODULE_B]`, `[MODULE_C]` gibi placeholder'ları kendi değerlerinizle değiştirin.

**Proje:** [COMPANY_NAME] - Kurumsal Web Platformu (Zero-to-Hero)  
**Teknoloji Stack:** Next.js 14+ (App Router), TypeScript, Tailwind CSS, Framer Motion  
**Backend:** Backend Automation Platform (örnek: n8n, Zapier, Make) + Database (örnek: Supabase, Firebase, PlanetScale)  
**Deployment:** Self-hosted PaaS (örnek: Coolify, Dokku, CapRover) veya Cloud Platform (Vercel, Netlify, Railway)  
**Hedef:** Fullstack Development - Sıfırdan Canlıya (Production)  
**Versiyon:** 2.0 (Generic Template)  
**Son Güncelleme:** 28.11.2025

---

## 📑 İÇINDEKİLER

1. [Faz 0: Ön Hazırlık ve Mimari Kararlar](#-faz-0-ön-hazırlık-ve-mimari-kararlar)
2. [Faz 1: Backend Foundation & Database](#-faz-1-backend-foundation--database)
3. [Faz 2: Core Infrastructure & Tooling](#-faz-2-core-infrastructure--tooling)
4. [Faz 3: UI Component Library](#-faz-3-ui-component-library)
5. [Faz 4: Feature Development (Modules)](#-faz-4-feature-development-modules)
6. [Faz 5: Integration & Advanced Features](#-faz-5-integration--advanced-features)
7. [Faz 6: Testing & Quality Assurance](#-faz-6-testing--quality-assurance)
8. [Faz 7: DevOps & Deployment](#-faz-7-devops--deployment)
9. [Faz 8: Post-Launch Monitoring](#-faz-8-post-launch-monitoring)

---

## 🎯 FAZ 0: ÖN HAZIRLIK VE PROJE BAŞLANGICI

> **🎬 BAŞLANGIÇ NOKTASI:** Bu faz, sıfırdan bir proje başlatmak için gerekli tüm adımları içerir.  
> **GEREKLI ARAÇLAR:** VS Code + GitHub Copilot, Müşteri İsterler Dokümanı (PDF/Word)

---

### 0.1 Proje Klasörü ve Doküman Hazırlığı

**Amaç:** Projenin temelini oluşturacak klasör yapısını oluşturmak ve müşteri isterlerini proje içine almak.

**Adımlar:**

1. **Proje Ana Klasörünü Oluştur:**
   ```powershell
   # PowerShell
   cd C:\Repos
   mkdir [project-name]
   cd [project-name]
   ```

2. **PRD Klasörünü Oluştur ve Müşteri İsterlerini Hazırla:**
   ```powershell
   mkdir PRD
   cd PRD
   
   # Müşteriden gelen dökümanı (PDF/Word/Email) PRD klasörüne kopyala
   # Dosya adını gereksinim-analizi.md olarak değiştir
   ```

   > **💡 İsimlendirme Standardı:**  
   > PRD klasörü altında şu dosyalar olmalı:
   > - **README.md** → Proje özeti (1-2 sayfa, elevator pitch)
   > - **gereksinim-analizi.md** → Müşteri isterleri (orijinal PDF'den markdown'a çevrilmiş)
   > - **PRD.md** → Product Requirements Document (Copilot ile oluşturulacak)
   > - **TASKS.md** → Görev listesi (Copilot ile oluşturulacak)
   > - **DEV-ROAD-MAP.md** → Bu dosya (roadmap şablonu)
   > - **API-DOCS.md** → API dokümantasyonu (gelecekte - opsiyonel)

3. **gereksinim-analizi.md Dosyasını Oluştur:**
   - Müşteriden gelen dokümanı (PDF/Word/Email) markdown formatına çevir
   - Copilot Chat ile:
     - `#file:[müşteri-dosyası].pdf` seç
     - Prompt: "Bu PDF'i markdown formatına çevir ve PRD/gereksinim-analizi.md olarak kaydet"

4. **README.md Dosyasını Oluştur:**
   - Copilot Chat'te şu prompt'u kullan:
   ```markdown
   SEN: Product Manager'sın.
   
   GÖREV: `#file:PRD/gereksinim-analizi.md` dosyasına bakarak kısa bir proje özeti (README.md) oluştur.
   
   İÇERİK:
   - Proje adı ve tek cümlelik açıklama
   - Hedef kitle (1-2 cümle)
   - Ana özellikler (3-5 madde)
   - Teknoloji stack (frontend, backend, database)
   - Proje durumu: 🟡 Planning
   
   FORMAT: Elevator pitch tarzında, maksimum 1 sayfa
   
   ÇIKTI: PRD/README.md dosyası olarak kaydet.
   ```

5. **Bu Roadmap Dosyasını PRD Klasörüne Ekle:**
   - Bu `DEV-ROAD-MAP.md` dosyasını `PRD/` klasörüne kopyala
   - Proje ilerledikçe bu dosyayı referans olarak kullanacaksın

**Klasör Yapısı (Başlangıç):**
```
C:\Repos\[project-name]/
├── PRD/
│   ├── README.md                # Proje özeti
│   ├── gereksinim-analizi.md    # Müşteri isterleri
│   └── DEV-ROAD-MAP.md          # Bu dosya (roadmap şablonu)
```

---

### 0.2 VS Code'da Proje Workspace'ini Aç

**Amaç:** Proje klasörünü VS Code'da açarak GitHub Copilot'u aktif hale getirmek.

**Adımlar:**

1. **VS Code'u Başlat:**
   - VS Code'u aç
   - `File` → `Open Folder...` (veya `Ctrl+K Ctrl+O`)
   - `C:\Repos\[project-name]` klasörünü seç
   - "Do you trust the authors of the files in this folder?" → **Yes, I trust the authors** tıkla

2. **Explorer Panelini Kontrol Et:**
   - Sol sidebar'da Explorer (`Ctrl+Shift+E`) açık olmalı
   - `PRD/` klasörünü gör
   - `README.md`, `gereksinim-analizi.md` ve `DEV-ROAD-MAP.md` dosyalarını gör

3. **GitHub Copilot'un Aktif Olduğunu Doğrula:**
   - Sağ alt köşede Copilot ikonu (`🤖`) görünmeli
   - İkon üzerine gelince "GitHub Copilot is ready" yazısını gör
   - Eğer görünmüyorsa: `Ctrl+Shift+P` → "GitHub Copilot: Sign In" ile giriş yap

---

### 0.3 GitHub Copilot ile PRD.md Oluştur

**Amaç:** Müşteri İsterler PDF'ini analiz ederek profesyonel bir Product Requirements Document (PRD) oluşturmak.

**Adımlar:**

1. **GitHub Copilot Chat'i Aç:**
   - Sol sidebar'da **Chat icon** (💬) tıkla (veya `Ctrl+Alt+I`)
   - Veya Command Palette (`Ctrl+Shift+P`) → "GitHub Copilot: Open Chat"

2. **Müşteri Gereksinimleri Dosyasını Context'e Ekle:**
   - Chat penceresinde **Attach Context** butonu (`📎`) tıkla
   - `#file` seç → `PRD/gereksinim-analizi.md` dosyasını seç
   - (Opsiyonel) Ek dosyalar varsa (logolar, referans görseller) onları da ekle

3. **Copilot'a PRD Oluşturma Prompt'unu Ver:**

   ```markdown
   SEN: Senior Product Manager ve Technical Writer'sın.
   
   GÖREV: `#file:PRD/gereksinim-analizi.md` dosyasını analiz ederek 
   profesyonel bir Product Requirements Document (PRD) oluştur.
   
   PRD YAPISI:
   
   # [PROJE ADI] - Product Requirements Document (PRD)
   
   ## 1. PROJE ÖZET
   - Proje adı ve kısa açıklama (1-2 paragraf)
   - Proje sahibi ve paydaşlar
   - Hedef canlıya alma tarihi
   
   ## 2. HEDEF KİTLE VE KULLANICI PROFİLLERİ
   - Birincil hedef kitle (demographics, behaviors)
   - İkincil hedef kitle
   - User personas (2-3 adet)
   
   ## 3. PROJE AMAÇLARI VE BAŞARI KRİTERLERİ
   - Business goals (ne problemi çözüyoruz?)
   - Success metrics (KPI'lar)
   - Out of scope (kapsam dışı ne var?)
   
   ## 4. ÖZELLİKLER VE FONKSİYONEL GEREKSİNİMLER
   
   ### 4.1 Modül A: [Modül Adı]
   - **Amaç:** [Açıklama]
   - **Özellikler:**
     - [ ] Feature 1: [Detaylı açıklama]
     - [ ] Feature 2: [Detaylı açıklama]
   - **Kullanıcı Akışı:** [Step-by-step]
   - **Ekran Tasarımları:** [Wireframe/mockup referansları]
   
   ### 4.2 Modül B: [Modül Adı]
   ...
   
   ### 4.3 Ortak Özellikler
   - Contact Form
   - Newsletter Subscription
   - SEO ve Metadata
   
   ## 5. TEKNİK GEREKSİNİMLER
   
   ### 5.1 Frontend Stack
   - Framework: Next.js 14+ (App Router)
   - Language: TypeScript
   - Styling: Tailwind CSS
   - Animations: Framer Motion
   
   ### 5.2 Backend Stack
   - Backend Automation: [n8n / Zapier / Make]
   - Database: [Supabase / Firebase / PostgreSQL]
   - Authentication: [NextAuth.js / Supabase Auth]
   
   ### 5.3 Hosting & Deployment
   - Platform: [Coolify / Vercel / Netlify]
   - Domain: [your-domain.com]
   - SSL: Let's Encrypt / Cloudflare
   
   ## 6. TASARIM VE UX GEREKSİNİMLERİ
   - Design system (renk paleti, tipografi, spacing)
   - Responsive breakpoints (mobile, tablet, desktop)
   - Accessibility (WCAG 2.1 Level AA)
   - Performance (Lighthouse score > 90)
   
   ## 7. KAPSAM VE KISITLAMALAR
   - Kapsam içinde: [Liste]
   - Kapsam dışında: [Liste]
   - Bütçe kısıtlamaları
   - Zaman kısıtlamaları
   
   ## 8. MİLESTONE'LAR VE TARİH ÇİZELGESİ
   - Milestone 1: [Tarih] - [Deliverable]
   - Milestone 2: [Tarih] - [Deliverable]
   - Go-Live Date: [Tarih]
   
   ---
   
   ÖZEL TALİMATLAR:
   - Müşteri dökümanındaki TÜM gereksinimleri PRD'ye yansıt
   - Belirsiz noktalar için [❓ CLARIFICATION NEEDED] ekle
   - Teknik jargon kullanma, sade Türkçe yaz
   - Her özellik için "Neden gerekli?" sorusunu cevapla
   
   ÇIKTI: `PRD/PRD.md` dosyası olarak oluştur.
   ```

4. **Copilot'un Çıktısını PRD.md Olarak Kaydet:**
   - Copilot yanıt verdiğinde:
     - **Seçenek 1:** "Create File" butonuna tıkla → dosya yolu `PRD/PRD.md`
     - **Seçenek 2:** Manuel kayıt:
       - `Ctrl+N` (yeni dosya)
       - Copilot çıktısını kopyala + yapıştır
       - `Ctrl+S` → `PRD/PRD.md` olarak kaydet

5. **PRD.md'yi Gözden Geçir ve Düzelt:**
   - Copilot'un eksik bıraktığı yerleri (`[❓ CLARIFICATION NEEDED]`) doldur
   - Müşteri dökümanı ile karşılaştır, eksik varsa ekle
   - Gerekirse Copilot'a sorular sor:
     ```markdown
     PRD.md'de şu kısım eksik: [Açıklama]
     
     Müşteri İsterler PDF'inden şu bilgiyi ekle: [Sayfa X, paragraf Y]
     ```

**🎯 Faz 0.3 Çıktısı:**
- ✅ `PRD/PRD.md` dosyası oluşturuldu
- ✅ Tüm müşteri isterleri PRD'ye yansıtıldı
- ✅ Teknik ve fonksiyonel gereksinimler netleşti

---

### 0.4 GitHub Copilot ile TASKS.md Oluştur

**Amaç:** PRD.md'den yola çıkarak detaylı, actionable bir görev listesi (task breakdown) oluşturmak.

**Adımlar:**

1. **PRD.md'yi Context'e Ekle:**
   - Copilot Chat'te `#file:PRD/PRD.md` seç

2. **Copilot'a TASKS.md Oluşturma Prompt'unu Ver:**

   ```markdown
   SEN: Senior Tech Lead ve Proje Planlayıcısısın.
   
   GÖREV: `#file:PRD/PRD.md` dosyasını analiz ederek detaylı bir 
   TASKS.md (Görev Listesi) oluştur.
   
   FORMAT:
   - Markdown checkbox formatında (`- [ ] görev adı`)
   - Fazlara göre gruplandırılmış (`## FAZ 1: BAŞLIK`)
   - Her görev atomik (tek PR'a sığacak kadar küçük)
   - Her görevin önünde tahmini süre (`[2h]`, `[30m]`)
   
   FAZ YAPISI:
   
   ## FAZ 1: PROJE KURULUMU
   ### 1.1 Development Environment
   - [ ] `[15m]` Next.js projesi oluştur (`npx create-next-app@latest`)
   - [ ] `[10m]` TypeScript strict mode aktifleştir
   - [ ] `[20m]` Tailwind CSS + PostCSS kur
   - [ ] `[30m]` ESLint + Prettier kur
   
   ### 1.2 Folder Structure
   - [ ] `[15m]` `app/`, `components/`, `lib/`, `types/` klasörlerini oluştur
   - [ ] `[10m]` README.md'ye folder structure açıklaması ekle
   
   ### 1.3 Git & GitHub Setup
   - [ ] `[10m]` Git repository initialize et
   - [ ] `[15m]` GitHub'da remote repository oluştur
   - [ ] `[5m]` .gitignore dosyasını konfigüre et
   - [ ] `[10m]` İlk commit: "chore: Initialize Next.js project"
   
   ## FAZ 2: DATABASE & BACKEND SETUP
   ### 2.1 Database Platform Setup
   - [ ] `[30m]` [Database platform] hesabı aç
   - [ ] `[20m]` Database schema tasarla (Copilot'a sor: "PRD'ye göre database schema öner")
   - [ ] `[45m]` Tables ve relations oluştur
   - [ ] `[30m]` Row Level Security (RLS) policies ekle
   
   ### 2.2 Backend Automation Setup
   - [ ] `[20m]` [Automation platform] hesabı aç (n8n/Zapier/Make)
   - [ ] `[45m]` İlk workflow: Contact form submission handler
   - [ ] `[30m]` Email notification workflow
   - [ ] `[20m]` Database insert workflow
   
   ## FAZ 3: FRONTEND CORE COMPONENTS
   ### 3.1 Layout Components
   - [ ] `[1h]` Header component (logo, navigation, mobile menu)
   - [ ] `[45m]` Footer component (links, social media, copyright)
   - [ ] `[30m]` Page transition wrapper (Framer Motion)
   
   ### 3.2 Shared UI Components
   - [ ] `[45m]` Button component (variants: primary, secondary, outline)
   - [ ] `[30m]` Card component
   - [ ] `[45m]` Modal component
   - [ ] `[30m]` Input component (text, email, tel)
   - [ ] `[30m]` Textarea component
   - [ ] `[20m]` Loader component
   
   ## FAZ 4: MODÜLLER VE ÖZELLIKLER
   ### 4.1 Modül A: [PRD'deki modül adı]
   - [ ] `[2h]` [Modül A] ana sayfa (`app/module-a/page.tsx`)
   - [ ] `[1h]` [Feature 1] component
   - [ ] `[1h]` [Feature 2] component
   - [ ] `[45m]` Form validation (Zod schema)
   - [ ] `[30m]` Server action: Form submission
   
   ### 4.2 Modül B: [PRD'deki modül adı]
   ...
   
   ## FAZ 5: INTEGRATION & TESTING
   ### 5.1 API Integration
   - [ ] `[1h]` Backend automation webhook integration
   - [ ] `[45m]` Error handling ve retry logic
   - [ ] `[30m]` Success/error toast notifications
   
   ### 5.2 Testing
   - [ ] `[2h]` Manuel testing (tüm formları doldur ve gönder)
   - [ ] `[1h]` Responsive testing (mobile, tablet, desktop)
   - [ ] `[30m]` Cross-browser testing (Chrome, Firefox, Safari)
   
   ## FAZ 6: DEPLOYMENT
   ### 6.1 Production Setup
   - [ ] `[30m]` [Deployment platform] hesabı aç
   - [ ] `[45m]` Production environment variables ekle
   - [ ] `[30m]` Custom domain bağla
   - [ ] `[20m]` SSL certificate aktifleştir
   
   ### 6.2 Go-Live
   - [ ] `[15m]` Production'a deploy et
   - [ ] `[30m]` Smoke testing (canlıda tüm özellikler çalışıyor mu?)
   - [ ] `[20m]` Müşteriye demo yap
   
   ---
   
   ÖZEL GEREKSİNİMLER:
   - Her görev bir GitHub issue'ya dönüşebilir olmalı
   - Bağımlılıkları belirt (örnek: "⚠️ Depends on: Database schema")
   - Critical path görevleri işaretle (örnek: "🔴 CRITICAL")
   - Toplam efor tahmini ekle (son satır: "TOPLAM: ~40 saat")
   
   ÇIKTI: `PRD/TASKS.md` dosyası olarak oluştur.
   ```

3. **Copilot'un Çıktısını TASKS.md Olarak Kaydet:**
   - "Create File" → `PRD/TASKS.md`
   - Veya manuel kaydet: `Ctrl+N` → yapıştır → `Ctrl+S` → `PRD/TASKS.md`

4. **TASKS.md'yi Gözden Geçir:**
   - PRD'deki tüm feature'lar TASKS'a yansımış mı?
   - Eksik görevler varsa Copilot'a eklet:
     ```markdown
     TASKS.md'de şu özellik eksik: [Feature adı]
     
     Lütfen şu görevleri FAZ 4'e ekle:
     - [ ] [Görev 1]
     - [ ] [Görev 2]
     ```

**🎯 Faz 0.4 Çıktısı:**
- ✅ `PRD/TASKS.md` dosyası oluşturuldu
- ✅ 60-100 atomik görev belirlendi
- ✅ Görevler fazlara ayrıldı ve önceliklendirildi
- ✅ Tahmini toplam efor hesaplandı

---

### 0.5 Dokümantasyon Kontrolü ve Müşteri Onayı

**Amaç:** PRD ve TASKS dokümanlarını müşteri ile review edip onay almak.

**Adımlar:**

1. **Manuel Gözden Geçirme:**
   - `PRD/PRD.md` aç ve müşteri isterler PDF ile karşılaştır
   - Eksik veya çelişkili noktalar var mı kontrol et
   - `PRD/TASKS.md` aç ve toplam efor gerçekçi mi değerlendir

2. **Müşteri ile Review Meeting:**
   - PRD.md'yi ekran paylaşarak müşteriye sun
   - Her modülü tek tek açıkla
   - TASKS.md'deki milestone'ları göster
   - Müşteriden onay al (email veya dijital imza)

3. **Git'e İlk Commit:**
   ```powershell
   git init
   git add .
   git commit -m "docs: Add PRD and TASKS documentation"
   ```

**🎯 Faz 0.5 Çıktısı:**
- ✅ PRD ve TASKS müşteri tarafından onaylandı
- ✅ İlk Git commit atıldı
- ✅ Proje resmi olarak başladı

---

**📁 Klasör Yapısı (Faz 0 Sonunda):**
```
C:\Repos\[project-name]/
├── PRD/
│   ├── README.md                # Proje özeti (elevator pitch)
│   ├── gereksinim-analizi.md    # Müşteri isterleri (orijinal)
│   ├── PRD.md                   # Product Requirements Document
│   ├── TASKS.md                 # Görev listesi
│   ├── DEV-ROAD-MAP.md          # Bu dosya (roadmap şablonu)
│   └── API-DOCS.md              # API dokümantasyonu (optional - gelecekte)
├── .git/                        # Git repository
└── README.md                    # (Opsiyonel) Proje ana README'si
```

---

### 0.6 Next.js Projesi Oluştur ve İlk Commit

**Amaç:** Faz 0 dokümanları hazır olduğuna göre, artık kod yazmaya başlayabiliriz. İlk adım: Next.js projesini oluşturmak.

**Adımlar:**

1. **Next.js Projesi Oluştur:**
   ```powershell
   # PowerShell (proje root klasöründeyken)
   npx create-next-app@latest . --typescript --tailwind --app --no-src-dir
   ```

   > **Seçenekler:**
   > - `--typescript`: TypeScript kullan
   > - `--tailwind`: Tailwind CSS kur
   > - `--app`: App Router kullan (Next.js 14+)
   > - `--no-src-dir`: `src/` klasörü oluşturma

2. **Dependencies Kur:**
   ```powershell
   pnpm install
   # veya
   npm install
   ```

3. **İlk Dev Server'ı Başlat:**
   ```powershell
   pnpm dev
   ```
   - Tarayıcıda `http://localhost:3000` aç
   - Next.js welcome sayfasını gör

4. **Git'e Commit Et:**
   ```powershell
   git add .
   git commit -m "chore: Initialize Next.js project with TypeScript and Tailwind"
   ```

**🎯 Faz 0.6 Çıktısı:**
- ✅ Next.js projesi oluşturuldu
- ✅ Dev server çalışıyor
- ✅ Git'e commit edildi
- ✅ **FAZ 0 TAMAMLANDI, FAZ 1'E GEÇ** 🚀

---

**🎉 FAZ 0 TAMAMLANDI!**

Artık:
- ✅ Müşteri isterleri PRD'ye dönüştürüldü
- ✅ Görev listesi (TASKS.md) hazır
- ✅ Next.js projesi kuruldu
- ✅ Git repository aktif

**Sonraki adım:** [Faz 0.4: Proje Planlama ve Mimari Kararlar](#04-proje-planlama-ve-mimari-kararlar) bölümünü oku ve teknoloji stack'ini finalize et.
  - [x] Demo mockup'ları göster (Figma/çizim)
  - [x] Zaman çizelgesi ve milestone'lar belirle

### 0.4 Proje Planlama ve Mimari Kararlar

**Amaç:** Projenin teknik altyapısını, klasör yapısını ve mimari stratejisini belirlemek.

---

#### 0.4.1 Teknoloji Stack Finalizasyonu

**Frontend Stack:**
- [x] **Framework:** Next.js 14+ (App Router)
  - Server Components
  - Server Actions
  - React 18+ (Server/Client Components)
  
- [x] **Stil:** Tailwind CSS 3.4+
  - Custom design system (Google Brand Colors)
  - Responsive utilities
  - Dark mode support (optional)
  
- [x] **Animasyon:** Framer Motion 11.11+
  - Page transitions
  - Component animations
  - Gesture-based interactions
  
- [x] **TypeScript:** Strict mode
  - Type safety
  - Auto-completion
  - Compile-time error checking

**Backend Stack:**
- [x] **Primary Backend:** n8n (Self-hosted)
  - Webhook-based API endpoints
  - Visual workflow editor
  - Email automation
  - Database operations
  
- [x] **Fallback/Helper:** Next.js API Routes (minimal)
  - Client-side data fetching helper
  - Middleware (auth, rate limiting)
  
- [x] **Server Actions:** Next.js 14 Server Actions
  - Form handling
  - Type-safe mutations
  - Progressive enhancement

**Database Stack:**
- [x] **Database:** Supabase (Self-hosted)
  - PostgreSQL 15+
  - Real-time subscriptions
  - Row Level Security (RLS)
  - Built-in Auth (optional)
  
- [x] **ORM:** Supabase Client SDK
  - Type-safe queries
  - Auto-generated TypeScript types
  - Real-time listeners

**Email Stack:**
- [x] **SMTP:** n8n Email Node
  - Gmail SMTP
  - Template support
  - Attachment handling
  
- [x] **Templates:** HTML email templates
  - Responsive design
  - Inline CSS

**Hosting & Infrastructure:**
- [x] **Platform:** Coolify (Self-hosted PaaS)
  - GitHub auto-deploy
  - Multi-environment (dev, staging, prod)
  - Docker containers
  - SSL (Let's Encrypt)
  
- [x] **Domain:** Hostinger
  - DNS management
  - Email hosting
  
- [x] **CDN:** Coolify Edge (otomatik)

**Development Tools:**
- [x] **Editor:** VS Code + GitHub Copilot
- [x] **AI Asistanı:** Gemini Advanced
- [x] **Package Manager:** pnpm
- [x] **Version Control:** Git + GitHub

**VS Code Copilot Komutu (Stack Doğrulama):**
```markdown
SEN: Senior Tech Lead ve DevOps uzmanısın.

GÖREV: Projenin `package.json` dosyasını incele ve şu teknoloji stack'inin doğru versiyonlarda kurulu olduğunu kontrol et:

- next: ^14.2.0
- react: ^18.3.0
- typescript: ^5.6.0
- tailwindcss: ^3.4.0
- framer-motion: ^11.11.0
- @supabase/supabase-js: latest

Eksik veya eski versiyonlar varsa, güncelleme komutlarını ver.
```

---

#### 0.4.2 Proje Klasör Yapısı Tasarımı

**Standart Dizin Mimarisi:**

```
project-template/
│
├── 📁 app/                         # Next.js App Router (Sayfalar)
│   ├── 📄 layout.tsx               # Root layout (metadata, fonts, providers)
│   ├── 📄 page.tsx                 # Landing page (/)
│   ├── 📄 globals.css              # Global styles (Tailwind, custom CSS)
│   │
│   ├── 📁 module-a/                # Module A (/module-a)
│   │   ├── 📄 page.tsx             # Ana sayfa
│   │   └── 📁 components/          # Modül-specific components
│   │       ├── 📄 CategoryCard.tsx
│   │       ├── 📄 VideoPlayer.tsx
│   │       └── 📄 RegistrationForm.tsx
│   │
│   ├── 📁 module-b/                # Module B (/module-b)
│   │   ├── 📄 page.tsx
│   │   └── 📁 components/
│   │       ├── 📄 SolutionCard.tsx
│   │       ├── 📄 CertificateModal.tsx
│   │       └── 📄 ReferenceCarousel.tsx
│   │
│   ├── 📁 module-c/                # Module C (/module-c)
│   │   ├── 📄 page.tsx
│   │   └── 📁 components/
│   │       ├── 📄 ServiceCard.tsx
│   │       └── 📄 ProjectCard.tsx
│   │
│   └── 📁 api/                     # API Routes (minimal - n8n webhook proxy)
│       └── 📁 health/
│           └── 📄 route.ts         # Health check endpoint
│
├── 📁 components/                  # Global Reusable Components
│   ├── 📄 Preloader.tsx            # Açılış animasyonu
│   │
│   ├── 📁 layout/                  # Layout Components
│   │   ├── 📄 PageTransition.tsx   # Sayfa geçiş wrapper
│   │   ├── 📄 BackButton.tsx       # Geri butonu
│   │   └── 📄 SocialLinks.tsx      # Sosyal medya linkleri
│   │
│   ├── 📁 sections/                # Complex Section Components
│   │   ├── 📄 Hero.tsx             # Hero section template
│   │   ├── 📄 VideoShowcase.tsx    # Video grid
│   │   ├── 📄 Carousel.tsx         # Generic carousel
│   │   ├── 📄 CertificateGrid.tsx  # ISO sertifikaları
│   │   └── 📄 GoogleMap.tsx        # Harita embed
│   │
│   └── 📁 shared/                  # Shared UI Components
│       ├── 📄 Button.tsx           # Multi-variant button
│       ├── 📄 Card.tsx             # Reusable card
│       ├── 📄 Modal.tsx            # Modal dialog
│       ├── 📄 Input.tsx            # Form input
│       ├── 📄 Textarea.tsx         # Multi-line input
│       ├── 📄 Select.tsx           # Dropdown select
│       ├── 📄 Loader.tsx           # Loading spinner
│       ├── 📄 Badge.tsx            # Status badge
│       └── 📄 Tooltip.tsx          # Hover tooltip
│
├── 📁 lib/                         # Business Logic & Utilities
│   ├── 📁 actions/                 # Server Actions
│   │   ├── 📄 module-a.ts          # Module A form submission
│   │   ├── 📄 module-b.ts          # Module B inquiry submission
│   │   └── 📄 module-c.ts          # Module C quote submission
│   │
│   ├── 📁 supabase/                # Supabase Client & Queries
│   │   ├── 📄 client.ts            # Browser client
│   │   ├── 📄 server.ts            # Server client (cookies)
│   │   ├── 📄 queries.ts           # Type-safe query helpers
│   │   └── 📄 policies.ts          # RLS helper functions
│   │
│   ├── 📁 validations/             # Zod Validation Schemas
│   │   ├── 📄 module-a.ts          # Module A form schema
│   │   ├── 📄 module-b.ts          # Module B form schema
│   │   └── 📄 module-c.ts          # Module C form schema
│   │
│   ├── 📁 hooks/                   # Custom React Hooks
│   │   ├── 📄 useMediaQuery.ts     # Responsive breakpoints
│   │   ├── 📄 useIntersection.ts   # Scroll animations
│   │   └── 📄 useFormSubmit.ts     # Form handling helper
│   │
│   ├── 📄 animations.ts            # Framer Motion variants
│   ├── 📄 transitions.ts           # Page transition configs
│   ├── 📄 utils.ts                 # Helper functions (cn, formatDate, etc.)
│   └── 📄 constants.ts             # App constants (SITE_CONFIG, SOCIAL_LINKS)
│
├── 📁 types/                       # TypeScript Type Definitions
│   ├── 📄 index.ts                 # Global types (Card, FormData, etc.)
│   ├── 📄 supabase.ts              # Auto-generated Supabase types
│   └── 📄 n8n.ts                   # n8n webhook response types
│
├── 📁 public/                      # Static Assets
│   └── 📁 assets/                  # Görseller, İkonlar, Dosyalar
│       ├── 📁 icons/               # SVG icons
│       ├── 📁 logos/               # Company logos
│       └── 📁 docs/                # PDF files (certificates, etc.)
│
├── 📁 PRD/                         # Proje Dokümantasyonu (Git'te)
│   ├── 📄 MASTER-PROMPT.md         # AI için master prompt
│   ├── 📄 PRD.md                   # Product Requirements Document
│   ├── 📄 TASKS.md                 # Görev listesi (task tracking)
│   ├── 📄 DEV-ROAD-MAP.md          # Bu dosya (development roadmap)
│   └── 📁 Files/                   # Referans dosyalar
│       └── 📁 Bilgi-Belge-Görsel/  # Müşteri materyalleri
│
├── 📁 BACKEND/                     # Automation Workflow Backups (Git'te)
│   ├── 📁 workflows/               # Workflow JSON export'ları (n8n, Zapier, Make)
│   │   ├── 📄 module-a-form-handler.json
│   │   ├── 📄 module-b-inquiry-handler.json
│   │   └── 📄 module-c-quote-handler.json
│   │
│   └── 📁 credentials/             # Credential templates (ŞİFRESİZ!)
│       └── 📄 supabase-template.json
│
├── 📄 .env.local                   # Environment variables (GIT'E GİTMEZ!)
├── 📄 .env.example                 # Env template (Git'e gider)
├── 📄 .gitignore                   # Git ignore rules
├── 📄 next.config.js               # Next.js configuration
├── 📄 tailwind.config.ts           # Tailwind CSS config
├── 📄 tsconfig.json                # TypeScript config
├── 📄 package.json                 # Dependencies
├── 📄 pnpm-lock.yaml               # Lock file
└── 📄 README.md                    # Proje README
```

**Klasör Yapısı Prensipleri:**

1. **Feature-based Structure:** Her modül kendi `components/` klasörüne sahip
2. **Shared Components:** Ortak bileşenler `components/shared/` altında
3. **Business Logic:** `lib/` altında (UI'dan ayrı)
4. **Type Safety:** `types/` klasöründe merkezi tip tanımları
5. **Static Assets:** `public/assets/` altında organize
6. **Documentation:** `PRD/` klasöründe versiyonlanmış
7. **Backend Backup:** `BACKEND/` altında n8n workflow'ları

**VS Code Copilot Komutu (Klasör Yapısı Oluşturma):**
```markdown
SEN: DevOps ve proje yapılandırma uzmanısın.

GÖREV: Yukarıdaki klasör yapısını otomatik oluştur. PowerShell komutlarını ver.

GEREKSİNİMLER:
- Tüm klasörleri oluştur (mkdir -p benzeri)
- Her klasöre .gitkeep ekle (boş klasörler Git'e gitmez)
- README.md'de klasör yapısını açıkla

ÇIKTI: PowerShell script veya tek komut.
```

---

#### 0.4.3 API Endpoint Şeması Tasarımı

**Backend Stratejisi:** Primary backend n8n, fallback Next.js API Routes

**n8n Webhook Endpoints (Primary):**

| Endpoint | Method | Automation Workflow | Database Table | Email |
|----------|--------|---------------------|----------------|-------|
| `/webhook/module-a-form` | POST | Module A Form Handler | `module_a_submissions` | ✅ |
| `/webhook/module-b-inquiry` | POST | Module B Inquiry Handler | `module_b_inquiries` | ✅ |
| `/webhook/module-c-quote` | POST | Module C Quote Handler | `module_c_requests` | ✅ |
| `/webhook/newsletter` | POST | Newsletter Subscription | `newsletter_subscribers` | ✅ |

**Next.js API Routes (Fallback/Helper):**

| Route | Purpose | Method |
|-------|---------|--------|
| `/api/health` | Health check (monitoring) | GET |
| `/api/videos` | Fetch YouTube videos (Supabase) | GET |
| `/api/certificates` | Fetch certificates (Supabase) | GET |
| `/api/references` | Fetch references (Supabase) | GET |

**GraphQL vs REST Kararı:**
- ✅ **REST:** Basit, n8n native desteği, kolay debug
- ❌ **GraphQL:** Over-engineering (proje için gereksiz complexity)

**GitHub Copilot Prompt (API Endpoint Dokümantasyonu):**
```markdown
SEN: API documentation uzmanısın.

GÖREV: Yukarıdaki endpoint'ler için OpenAPI (Swagger) formatında döküman oluştur.

İÇERİK:
- Request body schema (Zod → JSON Schema)
- Response examples (success/error)
- Authentication requirements (anonim/authenticated)
- Rate limiting rules

ÇIKTI: `PRD/API-DOCS.md` markdown dosyası.
```

> **💡 Not:** API-DOCS.md dosyasını proje başında oluşturmak opsiyoneldir.  
> Backend endpoint'leri netleştikten sonra (Faz 1-2'de) oluşturabilirsiniz.

---

#### 0.4.4 State Management Stratejisi

**State Katmanları:**

1. **Server State (Database → UI):**
   - **Araç:** Supabase Client SDK
   - **Kullanım:** Real-time data fetching
   - **Cache:** Browser cache (stale-while-revalidate)
   
   ```typescript
   // lib/supabase/queries.ts
   export async function getContentItems() {
     const supabase = createClient()
     const { data } = await supabase
       .from('content_items')
       .select('*')
       .eq('is_active', true)
     return data
   }
   ```

2. **Client State (UI state, form state):**
   - **Araç:** React useState, useReducer
   - **Kullanım:** Component-level state
   
   ```typescript
   const [isModalOpen, setIsModalOpen] = useState(false)
   ```

3. **Form State (Form validation, submission):**
   - **Araç:** React Hook Form + Zod
   - **Kullanım:** Complex forms
   
   ```typescript
   const { register, handleSubmit } = useForm<RoboticsFormData>({
     resolver: zodResolver(roboticsSchema)
   })
   ```

4. **Global State (Optional - eğer gerekirse):**
   - **Araç:** Zustand (lightweight)
   - **Kullanım:** User preferences, theme, auth state
   
   ```typescript
   // lib/store/useThemeStore.ts
   export const useThemeStore = create((set) => ({
     theme: 'light',
     toggleTheme: () => set((state) => ({ 
       theme: state.theme === 'light' ? 'dark' : 'light' 
     }))
   }))
   ```

**State Management Kuralları:**
- ✅ Server state → Supabase SDK (no Redux)
- ✅ Form state → React Hook Form
- ✅ UI state → React useState
- ✅ Global state → Zustand (sadece gerekirse)
- ❌ Redux/MobX → Over-engineering (bu proje için gereksiz)

**VS Code Copilot Komutu (State Setup):**
```markdown
SEN: React state management uzmanısın.

GÖREV: `lib/store/` klasöründe Zustand store'ları oluştur:

1. **usePreloaderStore:**
   - hasVisited: boolean
   - setVisited: () => void

2. **useModalStore (optional):**
   - activeModal: string | null
   - openModal: (id: string) => void
   - closeModal: () => void

Her store type-safe olmalı ve persist (localStorage) desteği olmalı.
```

---

#### 0.4.5 Authentication & Authorization Mimari (Optional - Admin Panel)

**Senaryolar:**

1. **Public Site (Mevcut):**
   - ❌ Auth gerekmez
   - Tüm sayfa anonim erişilebilir
   - Formlar public submit

2. **Admin Panel (Gelecekte eklenebilir):**
   - ✅ Auth gerekir
   - NextAuth.js + Google OAuth
   - Role-based access (ADMIN, EDITOR, VIEWER)

**NextAuth.js Setup (Optional - Admin Panel İçin):**

```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth'
import GoogleProvider from 'next-auth/providers/google'

export const authOptions = {
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    })
  ],
  callbacks: {
    async session({ session, token }) {
      // Supabase'den user role'ü çek
      const { data } = await supabase
        .from('users')
        .select('role')
        .eq('email', session.user.email)
        .single()
      
      session.user.role = data?.role
      return session
    }
  }
}

const handler = NextAuth(authOptions)
export { handler as GET, handler as POST }
```

**Role-Based Access Control:**

```typescript
// lib/auth/permissions.ts
export function hasAdminAccess(user: User): boolean {
  return user.role === 'admin'
}

export function canEditContent(user: User): boolean {
  return ['admin', 'editor'].includes(user.role)
}

// Middleware (app/admin/layout.tsx)
export default async function AdminLayout({ children }) {
  const session = await getServerSession(authOptions)
  
  if (!session || !hasAdminAccess(session.user)) {
    redirect('/unauthorized')
  }
  
  return <>{children}</>
}
```

**Şu An İçin:**
- [ ] Admin panel geliştirme daha sonra (Phase 2)
- [ ] Public site auth gerektirmiyor
- [ ] Supabase RLS yeterli (public read, admin write)

---

**🎯 Faz 0.4 Çıktısı:**
- ✅ Teknoloji stack finalize edildi (Next.js, n8n, Supabase, Coolify)
- ✅ Detaylı klasör yapısı tasarlandı (feature-based)
- ✅ API endpoint şeması belirlendi (n8n primary, Next.js fallback)
- ✅ State management stratejisi netleşti (Supabase SDK, React Hook Form, Zustand optional)
- ✅ Auth mimarisi planlandı (optional - gelecek için)

### 0.5 Development Environment Setup
- [x] Node.js (v18+) ve npm/pnpm kurulumu
- [x] Git yapılandırması ve `.gitignore` optimizasyonu
- [x] VS Code extensions (ESLint, Prettier, Tailwind IntelliSense)
- [ ] Husky pre-commit hooks kurulumu
- [ ] lint-staged yapılandırması
- [ ] Commitlint kurulumu (conventional commits)

### 0.6 Design System Çalışması
- [x] Google FX referans incelemesi
- [x] Temper Group website analizi
- [x] Color palette finalizasyonu (Google Brand + Module Colors)
- [x] Typography sistemi (Apple System Fonts)
- [ ] Design tokens oluşturma (colors, spacing, typography)
- [ ] Component design principles dokümantasyonu

**Çıktı:** Mimari kararlar netleşmiş, geliştirme ortamı hazır, design system temel kuralları belirlenmiş.

---

## 🚀 FAZ 0.5: PROJE BAŞLATMA VE ORTAM KURULUMU

### 0.5.1 VS Code Workspace ve Klasör Yapısı Oluşturma

**Adımlar:**

1. **Workspace Açma**
   - VS Code'u aç
   - Terminal: `cd C:\Repos` (veya proje ana dizini)
   - Yeni proje klasörü oluştur: `mkdir proje-adi`
   - VS Code'da aç: `code proje-adi`

2. **Temel Dizin Yapısını Manuel Oluştur**
   ```powershell
   mkdir app, components, lib, types, public, PRD, BACKEND
   mkdir components\layout, components\sections, components\shared
   mkdir lib\actions, lib\hooks, lib\utils
   mkdir public\assets
   mkdir BACKEND\workflows, BACKEND\credentials
   ```

3. **VS Code Copilot ile Proje Başlatma**
   
   Copilot Chat'e aşağıdaki komutu ver:

```markdown
SEN: Kıdemli Next.js 14+ ve TypeScript uzmanısın.

GÖREV: Bu klasörde sıfırdan bir Next.js 14 (App Router) projesi başlat. Şu adımları uygula:

1. **Next.js Kurulumu:**
   - `npx create-next-app@latest . --typescript --tailwind --app --use-pnpm`
   - Mevcut dosyalar varsa üzerine yazılmasına izin ver

2. **TypeScript Strict Mode:**
   - `tsconfig.json` dosyasını aç ve `"strict": true` ayarla
   - `paths` alias'ları ekle: `"@/*": ["./*"]`

3. **Tailwind Yapılandırması:**
   - `tailwind.config.ts` dosyasını oluştur
   - Content paths: `./app/**/*.{js,ts,jsx,tsx}`, `./components/**/*.{js,ts,jsx,tsx}`
   - Google Brand Colors'ı theme'e ekle (blue, red, yellow, green)

4. **ESLint & Prettier:**
   - `.eslintrc.json` oluştur (Next.js + TypeScript rules)
   - `.prettierrc` oluştur (semi: false, singleQuote: true, tabWidth: 2)

5. **Environment Variables:**
   - `.env.local` dosyası oluştur (boş, sadece placeholder'lar)
   - `.env.example` dosyası oluştur (paylaşılabilir şablon)

6. **Git Ignore:**
   - `.gitignore` dosyasını kontrol et, eksik varsa ekle:
     - `.env.local`
     - `BACKEND/credentials/*.json` (şifreler git'e gitmesin)
     - `node_modules/`
     - `.next/`

7. **README.md:**
   - Proje adı, teknoloji stack, kurulum komutları içeren temel README oluştur

ÇIKTI: Tüm dosyaları oluştur ve bana "Proje başlatıldı. npm install çalıştırabilirsiniz." de.
```

**Beklenen Çıktı:**
- Next.js projesi kurulmuş
- TypeScript strict mode aktif
- Tailwind CSS yapılandırılmış
- ESLint ve Prettier hazır
- Git ignore güncel

**Terminal Komutu (Kurulumu Tamamla):**
```powershell
pnpm install
```

---

### 0.5.2 Supabase Connection ve Type Generation

**Adımlar:**

1. **Supabase Client Kurulumu**
   ```powershell
   pnpm add @supabase/supabase-js
   pnpm add -D @supabase/supabase-js
   ```

2. **Supabase Config Dosyası Oluştur**
   
   VS Code Copilot'a:

```markdown
SEN: Supabase entegrasyon uzmanısın.

GÖREV: `lib/supabase/client.ts` dosyasını oluştur. Şunları içermeli:

1. **Client Singleton:**
   - `createClient` fonksiyonu (browser için)
   - Environment variables: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`

2. **Server Client (optional):**
   - `lib/supabase/server.ts` - Server Components için
   - Cookies ile auth state yönetimi

3. **Type Definitions:**
   - `types/supabase.ts` dosyası oluştur
   - Supabase CLI ile type generation komutu: 
     `npx supabase gen types typescript --project-id [PROJECT_ID] > types/supabase.ts`

ÇIKTI: Her iki dosyayı da oluştur ve `.env.example`'a gerekli değişkenleri ekle.
```

**Environment Variables Ekle (`.env.local`):**
```env
# Supabase (Self-hosted)
NEXT_PUBLIC_SUPABASE_URL=https://supabase.havsan.cloud
NEXT_PUBLIC_SUPABASE_ANON_KEY=[GÜVENLİ_ANON_KEY]
SUPABASE_SERVICE_ROLE_KEY=[GÜVENLİ_SERVICE_KEY]
```

**Gemini Prompt (Supabase Schema Tasarımı):**
```markdown
SEN: Database architect uzmanısın.

GÖREV: PRD.md dosyasındaki gereksinimlere göre Supabase için SQL schema oluştur.

İÇERİK:
- Tablolar (users, form_submissions, videos, certificates, references)
- İlişkiler (foreign keys)
- RLS (Row Level Security) politikaları
- Index'ler (performans için)
- Trigger'lar (updated_at için)

FORMAT: SQL migration dosyası olarak ver, Supabase dashboard'a yapıştırabileceğim şekilde.
```

---

### 0.5.3 n8n Workflow Şablonları ve Webhook Setup

**n8n'e Giriş ve İlk Workflow:**

1. **n8n Dashboard'a Bağlan**
   - URL: `https://n8n.havsan.cloud/`
   - Kullanıcı: `atifertugrul.kan@havsanrobotik.com.tr`
   - Şifre: `HavsanRobotik.1923`

2. **Yeni Workflow Oluştur**
   - "Create New Workflow" tıkla
   - İsim: `Robotik Form Submission Handler`

3. **Webhook Node Ekle**
   - Webhook URL: `https://n8n.havsan.cloud/webhook/robotik-form`
   - Method: POST
   - Response Code: 200
   - Test et: Postman veya curl ile

4. **Supabase Node Ekle**
   - Operation: Insert
   - Table: `robotics_registrations`
   - Data: `{{ $json.body }}`

5. **Email Node Ekle (SMTP)**
   - To: `bilgi@havsanrobotik.com.tr`
   - Subject: `Yeni Robotik Kayıt: {{ $json.body.childName }}`
   - Body: HTML template (Gemini'ye yazdır)

**Workflow'u Export Et:**
- n8n'de "Download" → JSON
- `BACKEND/workflows/robotik-form-handler.json` olarak kaydet
- Git'e commit et (şifre içermez)

**Gemini Prompt (n8n Workflow Tasarımı):**
```markdown
SEN: n8n workflow automation uzmanısın.

GÖREV: Bana şu senaryolar için n8n workflow mantığını adım adım açıkla:

1. **Robotik Form Submission:**
   - Webhook ile veri al
   - Supabase'e kaydet
   - Email gönder (müşteriye onay + bize bildirim)
   - Slack notification (optional)

2. **AI Inquiry Form:**
   - Webhook ile veri al
   - Supabase'e kaydet
   - CRM entegrasyonu (optional)
   - Auto-response email

3. **Enerji Quote Request:**
   - Webhook ile veri al
   - PDF generate et (Gotenberg)
   - Email ile gönder
   - Supabase'e kaydet

Her workflow için node isimleri, connection'lar ve error handling stratejisi ver.
```

---

### 0.5.4 Coolify Deployment Hazırlığı

**Coolify'da Yeni Proje Oluşturma:**

1. **Coolify Dashboard'a Giriş**
   - URL: `https://coolify.havsan.cloud/login` veya `http://72.60.134.217:8000/`
   - Kullanıcı: `atifertugrul.kan@havsanrobotik.com.tr`
   - Şifre: `HavsanRobotik*1923`

2. **Yeni Resource Ekle**
   - "Add Resource" → "Application"
   - Git Source: GitHub repo seç (örn: `username/project-name`)
   - Branch: `main` (production), `develop` (staging)

3. **Build Ayarları**
   - Build Command: `pnpm install && pnpm build`
   - Start Command: `pnpm start`
   - Port: `3000`

4. **Environment Variables Ekle**
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `N8N_WEBHOOK_BASE_URL=https://n8n.havsan.cloud`

5. **Domain Ayarları**
   - Custom domain: `havsangrup.com` (production)
   - Subdomain: `dev.havsangrup.com` (development)
   - SSL: Let's Encrypt otomatik

**Test Ortamı İçin Branch Stratejisi:**

- **`develop` branch**: Coolify'da ayrı bir "Application" olarak ekle
  - Domain: `dev.havsangrup.com`
  - Environment: Development
  - n8n webhook: `https://n8n.havsan.cloud/webhook-test/...`
  - Supabase: Ayrı database (test_db)

**Nasıl Test Ortamı Kullanılır (Yeni Geliştirici İçin):**

1. **Repo'yu Clone Et:**
   ```powershell
   git clone https://github.com/[username]/[project-name].git
   cd [project-name]
   git checkout develop
   ```

2. **Environment Variables Ayarla (`.env.local`):**
   ```env
   # Test ortamı için
   NEXT_PUBLIC_SUPABASE_URL=https://database.your-domain.com
   NEXT_PUBLIC_SUPABASE_ANON_KEY=[TEST_ANON_KEY]
   SUPABASE_SERVICE_ROLE_KEY=[TEST_SERVICE_KEY]
   AUTOMATION_WEBHOOK_BASE_URL=https://automation.your-domain.com
   ```

3. **Lokal Çalıştır:**
   ```powershell
   pnpm install
   pnpm dev
   ```
   - Browser: `http://localhost:3000`

4. **Feature Branch Oluştur:**
   ```powershell
   git checkout -b feature/yeni-ozellik
   ```

5. **Değişiklikleri Test Et:**
   - Lokal test: `pnpm dev`
   - Build test: `pnpm build && pnpm start`
   - Supabase test: Test database kullan (prod'u bozma!)
   - n8n test: Test webhook'ları kullan

6. **Pull Request Aç:**
   ```powershell
   git add .
   git commit -m "feat: yeni özellik eklendi"
   git push origin feature/yeni-ozellik
   ```
   - GitHub'da `develop` branch'ine PR aç
   - Review bekle
   - Merge edildikten sonra Coolify otomatik deploy eder (`dev.havsangrup.com`)

7. **Production'a Çıkmadan Önce:**
   - `develop` branch'te test et: `dev.havsangrup.com`
   - Tüm testler geçerse → `develop` → `main` PR aç
   - Production deploy: `havsangrup.com` (Coolify otomatik)

**Prod'u Bozmamak İçin Kurallar:**

- ❌ **ASLA** direkt `main` branch'e push yapma
- ❌ **ASLA** production Supabase'e manuel SQL çalıştırma
- ❌ **ASLA** production n8n workflow'ları silme/değiştirme
- ✅ **HER ZAMAN** feature branch kullan
- ✅ **HER ZAMAN** `develop` branch'te test et
- ✅ **HER ZAMAN** PR review bekle

**VS Code Copilot Komutu (Deployment Config):**
```markdown
SEN: DevOps ve deployment uzmanısın.

GÖREV: `next.config.js` dosyasını production-ready yap:

1. **Image Optimization:**
   - Domains: `images.unsplash.com`, `supabase.havsan.cloud`
   - Formats: `image/avif`, `image/webp`

2. **Headers:**
   - Security headers (X-Frame-Options, CSP, vb.)
   - CORS ayarları (n8n webhook'ları için)

3. **Redirects:**
   - www → non-www
   - HTTP → HTTPS

4. **Environment Variables Kontrolü:**
   - Missing env var'lar için runtime check

ÇIKTI: `next.config.js` dosyasını oluştur ve production best practices uygula.
```

---

**🎯 Faz 0.5 Çıktısı:**
- ✅ Proje dizin yapısı oluşturuldu
- ✅ Next.js, TypeScript, Tailwind kuruldu
- ✅ Supabase client entegre edildi
- ✅ n8n webhook şablonları hazır
- ✅ Coolify deployment yapılandırıldı
- ✅ Test ortamı (develop) ayrıldı
- ✅ Yeni geliştiriciler için onboarding dokümanı hazır

---

## 🗄️ FAZ 1: VERİTABANI VE BACKEND MİMARİSİ (SUPABASE & N8N)

### 1.0 Supabase Database Schema Oluşturma

**Supabase Dashboard'da SQL Editor:**

1. **Dashboard'a Giriş**
   - URL: `https://supabase.havsan.cloud/`
   - Kullanıcı: `aekan90aekan90@hotmail.com`
   - Şifre: `HavsanRobotik.1923`

2. **Yeni Migration Oluştur**
   - Sol menü → "SQL Editor" → "New Query"
   - Dosya adı: `001_initial_schema.sql`

**Gemini Prompt (Database Schema):**
```markdown
SEN: PostgreSQL database architect uzmanısın.

GÖREV: @PRD/PRD.md dosyasındaki gereksinimlere göre Supabase için SQL schema oluştur.

TABLOLAR:
1. **users** (id, email, role, created_at, updated_at)
2. **module_a_submissions** (id, user_name, contact_name, category, phone, email, message, status, created_at)
3. **module_b_inquiries** (id, company_name, contact_person, email, phone, service_type, message, status, created_at)
4. **module_c_requests** (id, company_name, contact_person, email, phone, location, details, message, status, created_at)
5. **content_items** (id, title, media_url, thumbnail_url, category, order, is_active, created_at)
6. **certificates** (id, title, file_url, thumbnail_url, category, issued_date, created_at)
7. **references** (id, company_name, logo_url, website, category, order, created_at)

HER TABLO İÇİN:
- Primary key (UUID)
- Timestamps (created_at, updated_at with trigger)
- Indexes (performance için)
- RLS policies (security için)
- Foreign keys (gerekirse)

ENUM TYPES:
- registration_status (pending, contacted, enrolled, rejected)
- inquiry_status (new, in_progress, quoted, closed)
- service_type (ai_consulting, training, custom_development)

ÇIKTI: Supabase'e yapıştırabileceğim SQL migration kodu ver.
```

**SQL Çalıştırma ve Doğrulama:**
```sql
-- Migration çalıştır
-- Supabase SQL Editor'de paste et ve RUN tıkla

-- Doğrulama sorguları
SELECT table_name FROM information_schema.tables WHERE table_schema = 'public';
SELECT * FROM robotics_registrations LIMIT 1;
```

---

### 1.1 Row Level Security (RLS) Politikaları

**RLS Nedir ve Neden Gerekli?**

Row Level Security, Supabase'de her satırın kim tarafından görülebileceğini/değiştirilebileceğini kontrol eden güvenlik katmanıdır. Frontend'den gelen tüm sorgular RLS'den geçer.

**Temel RLS Politikaları:**

```sql
-- 1. PUBLIC: Herkes okuyabilir (anonim kullanıcılar)
CREATE POLICY "Allow public read access" ON content_items
FOR SELECT USING (is_active = true);

CREATE POLICY "Allow public read access" ON certificates
FOR SELECT USING (true);

-- 2. AUTHENTICATED: Sadece login olmuş kullanıcılar
CREATE POLICY "Allow authenticated users" ON users
FOR SELECT USING (auth.uid() = id);

-- 3. ADMIN ONLY: Sadece admin rolü
CREATE POLICY "Admin full access" ON module_a_submissions
FOR ALL USING (
  EXISTS (
    SELECT 1 FROM users 
    WHERE users.id = auth.uid() 
    AND users.role = 'admin'
  )
);

-- 4. INSERT: Herkes form gönderebilir
CREATE POLICY "Allow public form submissions" ON module_a_submissions
FOR INSERT WITH CHECK (true);

CREATE POLICY "Allow public inquiries" ON module_b_inquiries
FOR INSERT WITH CHECK (true);
```

**VS Code Copilot Komutu (RLS Helper Functions):**
```markdown
SEN: Supabase security uzmanısın.

GÖREV: `lib/supabase/policies.ts` dosyası oluştur. İçerik:

1. **checkUserRole(userId: string): Promise<'admin' | 'editor' | 'viewer'>**
   - User'ın rolünü döndüren helper function

2. **hasAdminAccess(): boolean**
   - Client-side role check (UI için)

3. **requireAuth()**
   - Server action'larda auth zorunlu tut

ÇIKTI: Type-safe helper functions ile RLS kontrolü yap.
```

---

### 1.2 n8n Webhook Entegrasyonu ve API Endpoints

**n8n Workflow'larının Frontend ile Bağlanması:**

1. **Frontend'den n8n'e POST Request**

`lib/actions/submit-module-a-form.ts`:

```typescript
'use server'

export async function submitModuleAForm(formData: ModuleAFormData) {
  const automationWebhookUrl = process.env.AUTOMATION_WEBHOOK_BASE_URL + '/webhook/module-a-form'
  
  const response = await fetch(n8nWebhookUrl, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
  })
  
  if (!response.ok) {
    throw new Error('Form submission failed')
  }
  
  return await response.json()
}
```

2. **n8n Workflow Mantığı:**

**Module A Form Handler Workflow:**
- **Node 1: Webhook** → Veriyi al
- **Node 2: Data Validation** → Gerekli alanlar dolu mu?
- **Node 3: Database Insert** → `module_a_submissions` tablosuna kaydet
- **Node 4: Email to Customer** → Onay maili gönder
- **Node 5: Email to Admin** → Bildirim maili gönder
- **Node 6: Slack Notification** (optional)

**Gemini Prompt (n8n Email Template):**
```markdown
SEN: Email marketing uzmanısın.

GÖREV: Module A form kaydı için HTML email template tasarla.

İÇERİK:
- Kullanıcı adı: {{ $json.userName }}
- İletişim kişisi: {{ $json.contactName }}
- Kategori: {{ $json.category }}
- Mesaj: "Kaydınız alındı, en kısa sürede dönüş yapılacaktır."
- [COMPANY_NAME] logosu
- İletişim bilgileri footer

TASARIM: Modern, responsive, inline CSS (email client uyumlu).
ÇIKTI: HTML kod olarak ver.
```

3. **n8n Credentials Yönetimi:**

- Supabase URL ve Service Key'i n8n'de "Credentials" olarak kaydet
- SMTP bilgileri (Gmail App Password)
- Slack Webhook URL (optional)

**Test Etme:**

```powershell
# Automation webhook'unu test et
curl -X POST https://automation.your-domain.com/webhook/module-a-form \
  -H "Content-Type: application/json" \
  -d '{
    "userName": "Test User",
    "contactName": "Test Contact",
    "category": "Category A",
    "phone": "0555 555 55 55",
    "email": "test@example.com",
    "message": "Test mesajı"
  }'
```

**n8n Workflow Backup Stratejisi:**

1. **Export Workflow:**
   - Automation platform dashboard → Workflow seç → "Download"
   - `BACKEND/workflows/[workflow-name].json` olarak kaydet

2. **Git Commit:**
   ```powershell
   git add BACKEND/workflows/
   git commit -m "chore: automation workflow backup - module-a form handler"
   git push origin develop
   ```

3. **Restore (Gerekirse):**
   - n8n dashboard → "Import from File"
   - JSON dosyasını seç ve credentials'ı yeniden bağla

---

### 1.3 Supabase Type Generation (TypeScript Entegrasyonu)

**Supabase'den TypeScript Tipleri Oluşturma:**

1. **Supabase CLI Kurulumu:**
   ```powershell
   pnpm add -D supabase
   ```

2. **Type Generation Komutu:**
   ```powershell
   npx supabase login
   npx supabase gen types typescript --project-id [PROJECT_ID] > types/supabase.ts
   ```

   **Project ID Bulma:**
   - Supabase Dashboard → Settings → API
   - Project URL'den ID'yi kopyala: `https://[PROJECT_ID].supabase.co`

3. **Type Kullanımı:**

```typescript
// types/index.ts
import { Database } from './supabase'

export type ModuleASubmission = Database['public']['Tables']['module_a_submissions']['Row']
export type ModuleASubmissionInsert = Database['public']['Tables']['module_a_submissions']['Insert']
export type ModuleASubmissionUpdate = Database['public']['Tables']['module_a_submissions']['Update']

export type ModuleBInquiry = Database['public']['Tables']['module_b_inquiries']['Row']
export type ModuleCRequest = Database['public']['Tables']['module_c_requests']['Row']
```

4. **Type-Safe Queries:**

```typescript
// lib/supabase/queries.ts
import { createClient } from '@/lib/supabase/client'
import { ModuleASubmission } from '@/types'

export async function getModuleASubmissions(): Promise<ModuleASubmission[]> {
  const supabase = createClient()
  const { data, error } = await supabase
    .from('module_a_submissions')
    .select('*')
    .order('created_at', { ascending: false })
  
  if (error) throw error
  return data
}
```

**VS Code Copilot Komutu (Type-Safe Helpers):**
```markdown
SEN: TypeScript ve Supabase uzmanısın.

GÖREV: `lib/supabase/queries.ts` dosyası oluştur. Her tablo için type-safe CRUD helper functions:

1. **getModuleASubmissions()**
2. **insertModuleASubmission(data: ModuleASubmissionInsert)**
3. **updateSubmissionStatus(id: string, status: SubmissionStatus)**
4. **getContentItems(category?: string)**
5. **getCertificates()**
6. **getReferences()**

Her function:
- Generic return type
- Error handling
- Type-safe parameters

ÇIKTI: Tam TypeScript kodunu ver.
```

---

**🎯 Faz 1 Çıktısı:**
- ✅ Supabase database schema oluşturuldu
- ✅ RLS politikaları aktif
- ✅ n8n webhook'ları entegre edildi
- ✅ Email notification sistemi çalışıyor
- ✅ TypeScript types Supabase'den generate edildi
- ✅ Type-safe query helper'lar hazır

---

## 💻 FAZ 2: FRONTEND GELİŞTİRME SÜRECİ (AI ASSISTED FLOW)

### 2.0 Task Bazlı Geliştirme Workflow'u

**Geliştirme Döngüsü (Her Task İçin):**

```
1. TASKS.md'den bir task seç
   ↓
2. Feature branch oluştur
   ↓
3. VS Code Copilot'a context ver
   ↓
4. Kodu yaz/test et
   ↓
5. Commit + Push
   ↓
6. Pull Request aç
   ↓
7. Code Review
   ↓
8. Merge → Coolify auto-deploy
```

---

### 2.1 VS Code Copilot İş Akışı (Task Başlangıcı)

**Senaryol**: "Module A kayıt formu oluştur" task'ını yapacaksın.

**Adım 1: Branch Oluştur**
```powershell
git checkout develop
git pull origin develop
git checkout -b feature/module-a-registration-form
```

**Adım 2: VS Code Copilot Chat'e Context Ver**

```markdown
SEN: Kıdemli Frontend Developer ve UX uzmanısın.

CONTEXT:
- Proje: @PRD/PRD.md dosyasını oku
- Task: @PRD/TASKS.md dosyas indaki "Module A kayıt formu" maddesini oku
- Mevcut kod: @app/module-a/page.tsx dosyasını incele

GÖREV: Module A kayıt formu oluştur.

GEREKSİNİMLER:
1. **Form Alanları:**
   - Kullanıcı Adı Soyadı (text, required)
   - İletişim Kişisi (text, required)
   - Kategori (select, required)
   - Telefon (tel, format: 05XX XXX XX XX, required)
   - E-posta (email, required)
   - Mesaj (textarea, optional)

2. **Validation:**
   - React Hook Form + Zod kullan
   - Türkçe hata mesajları
   - Real-time validation

3. **UI/UX:**
   - Tailwind CSS (mevcut design system'i kullan)
   - Framer Motion animasyonları (form açılış/kapanış)
   - Loading state (form gönderilirken)
   - Success/error toast notifications

4. **Backend Entegrasyonu:**
   - @lib/actions/submit-module-a-form.ts server action'ını çağır
   - Automation webhook'una POST request gönder
   - Error handling (network hatası, validation hatası)

5. **Accessibility:**
   - ARIA labels
   - Keyboard navigation
   - Focus management

ÇIKTI:
1. `app/module-a/components/RegistrationForm.tsx` oluştur
2. `lib/validations/module-a.ts` (Zod schema) oluştur
3. `lib/actions/submit-module-a-form.ts` güncelle (eğer yoksa oluştur)

Başla ve her dosyayı sırayla oluştur.
```

**Beklenen Copilot Çıktısı:**
- `RegistrationForm.tsx` - Tam component kodu
- `module-a.ts` - Zod validation schema
- `submit-module-a-form.ts` - Server action

---

### 2.2 Task İlerlemesi ve Context Koruma

**Senaryo:** Form component'i yarım kaldı, ertesi gün devam edeceksin.

**VS Code Copilot Komutu (Devam Etme):**
```markdown
SEN: Kıdemli Lead Developer ve Proje Yöneticisisin.

GÖREV: Projeye kaldığımız yerden devam edeceğiz. Aşağıdaki adımları uygula:

ADIM 1 - DURUM ANALİZİ (SYNC):
1. @PRD/PRD.md ve @PRD/TASKS.md dosyalarını oku.
2. Mevcut proje dosyalarını tara:
   - @app/module-a/components/ klasörünü incele
   - @lib/actions/ klasörünü incele
   - Yarım kalan dosyalar var mı?

3. `TASKS.md` dosyasındaki "Module A kayıt formu" maddesine bak:
   - Tamamlandıysa "[x]" olarak işaretle
   - Yarım kaldıysa kalan işleri listele

ADIM 2 - SIRADAKİ GÖREV (NEXT ACTION):
1. `TASKS.md` dosyasındaki tamamlanmamış İLK maddeyi belirle.
2. Bana şu formatta özet ver:
   - 🎯 **Sıradaki Hedef:** (Şu an yapacağımız iş)
   - 🛠️ **Plan:** (Bu işi PRD'ye uygun nasıl yapacağının teknik özeti)
   - 📄 **Etkilenecek Dosyalar:** (Hangi dosyaları değiştireceğiz/oluşturacağız)

BEKLENTİM:
Henüz kod yazmaya başlama. Önce durum analizini yap, `TASKS.md` dosyasını güncelle ve sıradaki görevi onayıma sun.
```

**Beklenen Copilot Yanıtı:**
```
✅ DURUM ANALİZİ TAMAMLANDI

TAMAMLANANLAR:
- [x] Module A kayıt formu component'i oluşturuldu
- [x] Zod validation schema hazır
- [x] Server action yazıldı

YARIDA KALANLAR:
- [ ] Form toast notifications (sonny/next-sonner entegre edilmedi)
- [ ] Loading state animasyonu eksik

🎯 SIRADAKİ HEDEF:
"Toast notification sistemi entegre et ve form loading state'ini tamamla"

🛠️ PLAN:
1. `sonner` kütüphanesini kur (pnpm add sonner)
2. `app/layout.tsx`'e Toaster component ekle
3. `RegistrationForm.tsx`'de toast.success() ve toast.error() çağrıları ekle
4. Loading spinner component'i oluştur (lib/components/Spinner.tsx)

📄 ETKİLENECEK DOSYALAR:
- app/layout.tsx (Toaster ekleme)
- app/robotik/components/RegistrationForm.tsx (toast çağrıları)
- components/shared/Spinner.tsx (yeni dosya)

ONAYINIZI BEKLİYORUM.
```

**Sen:**
"Onayla, devam et."

---

### 2.3 Modül Geçişi (Context Switch)

**Senaryo:** Module A modülünü bitirdin, şimdi Module B modülüne geçiyorsun.

**VS Code Copilot Komutu (Context Reset + New Module):**
```markdown
SEN: Kıdemli Full Stack Developer'sın.

CONTEXT RESET: Yeni bir modüle başlıyoruz.

YENİ MODÜL: Module B Sayfası

GÖREV: @PRD/PRD.md dosyasındaki "Module B" bölümünü oku ve şunları yap:

1. **Sayfa Yapısını Analiz Et:**
   - Hero Section
   - Ana Özellikler (3-4 kart)
   - Sertifikalar Showcase
   - Referanslar Carousel
   - Lokasyon ve İletişim

2. **Dosya Yapısını Planla:**
   - `app/module-b/page.tsx` (ana sayfa)
   - `app/module-b/components/SolutionCard.tsx`
   - `app/module-b/components/CertificateModal.tsx`
   - `app/module-b/components/ReferenceCarousel.tsx`

3. **Bağımlılıkları Belirle:**
   - Hangi Supabase tabloları kullanılacak? (certificates, references)
   - Hangi animasyonlar? (@lib/animations.ts'den)
   - Hangi renk paleti? (tailwind.config.ts'den AI colors)

ÇIKTI:
Bana bir "Yapay Zeka Modülü Geliştirme Planı" sun. Henüz kod yazma, sadece teknik plan.
```

---

### 2.4 Component Development Best Practices (Copilot ile)

**Yeni Component Oluşturma Şablonu:**

```markdown
SEN: React ve TypeScript uzmanısın.

GÖREV: `components/shared/Button.tsx` oluştur.

GEREKSİNİMLER:
1. **Variants:**
   - primary, secondary, outline, ghost
   - Tailwind classes (@tailwind.config.ts'den colors)

2. **Sizes:**
   - sm, md, lg, xl

3. **States:**
   - loading (spinner göster, disabled yap)
   - disabled (opacity azalt, cursor değiştir)

4. **TypeScript:**
   - Generic props extend: ButtonHTMLAttributes<HTMLButtonElement>
   - Variant ve size type-safe enum

5. **Accessibility:**
   - aria-label
   - aria-disabled
   - role="button"

6. **Framer Motion:**
   - Tap animasyonu (scale 0.95)
   - Hover animasyonu (@lib/animations.ts'den buttonVariants kullan)

ÇIKTI:
- Type-safe component
- JSDoc açıklamaları
- Usage örneği (comment olarak)
```

---

**🎯 Faz 2 Çıktısı:**
- ✅ Task bazlı geliştirme workflow'u kuruldu
- ✅ VS Code Copilot komutları standartlaştırıldı
- ✅ Context koruma stratejisi belirlendi
- ✅ Component geliştirme best practices tanımlandı
- ✅ Modül geçişleri için template hazırlandı

---

## 🤝 FAZ 3: GIT VE TAKIM ÇALIŞMASI (COLLABORATION)

### 3.1 Git Branch Stratejisi (4-5 Kişilik Ekip)

**Branch Yapısı:**

```
main (production)
  ├── develop (staging)
  │   ├── feature/module-a-form (Dev 1)
  │   ├── feature/module-b-page (Dev 2)
  │   ├── feature/module-c-calculator (Dev 3)
  │   ├── bugfix/preloader-mobile (Dev 4)
  │   └── hotfix/typo-fix (Dev 5)
```

**Branch İsimlendirme Kuralları:**
- `feature/[task-name]` - Yeni özellik
- `bugfix/[issue-description]` - Bug fix
- `hotfix/[critical-fix]` - Production'a acil fix
- `refactor/[component-name]` - Kod iyileştirme
- `docs/[doc-update]` - Dokümantasyon

---

### 3.2 Commit Kuralları (Conventional Commits)

**Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Örnekler:**
```bash
feat(module-a): kayıt formu eklendi

- React Hook Form entegrasyonu
- Zod validation
- Automation webhook bağlantısı

Closes #23

---

fix(preloader): mobilde animasyon bozukluğu giderildi

SessionStorage kontrolü eklenerek sayfa yenileme sorunu çözüldü.

---

chore(deps): framer-motion 11.11.17'ye güncellendi

---

docs(readme): kurulum adımları güncellendi

---

refactor(button): variant sistemi iyileştirildi

Type-safe variant props ve Tailwind class merge optimizasyonu.
```

**Commit Zamanlaması:**
- ✅ Bir component tamamlandığında
- ✅ Bir sayfa/bölüm bittiğinde
- ✅ Bir bug fix yapıldığında
- ✅ Gün sonunda (WIP: work in progress olarak)
- ❌ Her satır değişikliğinde (çok sık commit atma)
- ❌ Birden fazla feature'ı tek commit'te (atomic commits yap)

**Git Komutları:**
```powershell
# Feature branch oluştur
git checkout develop
git pull origin develop
git checkout -b feature/module-a-form

# Değişiklikleri stage'e al
git add app/module-a/components/RegistrationForm.tsx
git add lib/validations/module-a.ts

# Commit at
git commit -m "feat(module-a): kayıt formu oluşturuldu"

# Push et
git push origin feature/module-a-form

# GitHub'da Pull Request aç
```

---

### 3.3 Pull Request Süreci

**PR Açma (Developer):**

1. **GitHub'da PR Oluştur:**
   - Base: `develop`
   - Compare: `feature/module-a-form`
   - Title: `feat(module-a): Kayıt Formu Eklendi`
   
2. **PR Açıklaması (Template):**
   ```markdown
   ## 📝 Değişiklikler
   - Module A kayıt formu component'i oluşturuldu
   - React Hook Form + Zod entegrasyonu
   - Automation webhook bağlantısı
   - Toast notifications
   
   ## ✅ Test Edilen
   - [ ] Lokal test (npm run dev)
   - [ ] Build test (npm run build)
   - [ ] Form validation (tüm edge case'ler)
   - [ ] n8n webhook (test ortamı)
   - [ ] Mobile responsive
   
   ## 📸 Screenshots
   ![Form Desktop](screenshot-desktop.png)
   ![Form Mobile](screenshot-mobile.png)
   
   ## 🔗 İlgili Task
   Closes #23 (TASKS.md'deki "Module A kayıt formu" maddesi)
   ```

3. **Reviewer Ata:**
   - Tech Lead veya Senior Developer

**Code Review (Reviewer):**

1. **Kod İnceleme Checklist:**
   - [ ] TypeScript type safety (any kullanılmış mı?)
   - [ ] Error handling (try-catch, error boundaries)
   - [ ] Accessibility (ARIA, keyboard navigation)
   - [ ] Performance (unnecessary re-renders?)
   - [ ] Naming conventions (camelCase, PascalCase)
   - [ ] Comments (complex logic açıklanmış mı?)
   - [ ] Console.log temizlenmiş mi?
   - [ ] Unused imports var mı?

2. **AI Destekli Code Review:**

**Gemini Prompt (Code Review):**
```markdown
SEN: Senior Code Reviewer ve Security Expert'sin.

GÖREV: Aşağıdaki kod diff'ini incele ve şunları kontrol et:

1. **Security Issues:**
   - XSS vulnerability
   - SQL injection (Supabase queries)
   - Sensitive data exposure
   - Rate limiting gerekliliği

2. **Performance:**
   - Unnecessary re-renders
   - Heavy computations (should be memoized?)
   - Image optimization
   - Bundle size impact

3. **Best Practices:**
   - React patterns (hooks usage)
   - TypeScript strict mode compliance
   - Error boundaries
   - Accessibility

4. **Code Quality:**
   - DRY principle
   - Single Responsibility
   - Naming conventions
   - Comment quality

KOD:
```typescript
[PR diff'ini buraya yapıştır]
```

ÇIKTI: Kritik sorunları listele (High, Medium, Low priority).
```

3. **PR Approve/Request Changes:**
   - ✅ **Approve:** "LGTM 🚀" (Looks Good To Me)
   - ❌ **Request Changes:** Yorumlarla açıklama yap
   - 💬 **Comment:** Sorun yok ama öneri var

4. **Merge Stratejisi:**
   - `develop` branch → **Squash and Merge** (tek commit olarak)
   - `develop` → `main` → **Merge Commit** (tarihçe korunsun)

---

### 3.4 Conflict Çözme (Merge Conflicts)

**Senaryo:** İki developer aynı dosyayı değiştirdi, conflict oluştu.

**Çözüm Adımları:**

1. **Conflict'i Gör:**
   ```powershell
   git pull origin develop
   # CONFLICT (content): Merge conflict in app/page.tsx
   ```

2. **VS Code Conflict Editor:**
   - "Accept Current Change" (senin değişikliğin)
   - "Accept Incoming Change" (başkasının değişikliği)
   - "Accept Both Changes" (ikisini birleştir)
   - "Compare Changes" (manuel düzelt)

3. **Manuel Düzeltme:**
   ```typescript
   <<<<<<< HEAD (Your Changes)
   const title = "Havsan Robotik"
   =======
   const title = "Havsan Grup"
   >>>>>>> develop (Incoming Changes)
   ```
   
   **Doğru olan:**
   ```typescript
   const title = "Havsan Grup" // PRD'de böyle yazdığı için
   ```

4. **Conflict Çözüldükten Sonra:**
   ```powershell
   git add app/page.tsx
   git commit -m "chore: merge conflict çözüldü"
   git push origin feature/module-a-form
   ```

---

### 3.5 Release ve Deployment Süreci

**Develop → Main (Production Release):**

1. **Develop Branch Testleri:**
   - `dev.havsangrup.com` üzerinde full test
   - Lighthouse audit (>90)
   - Cross-browser test
   - Mobile test

2. **Release PR Oluştur:**
   - Base: `main`
   - Compare: `develop`
   - Title: `release: v1.2.0`
   
3. **Release Notes:**
   ```markdown
   ## 🚀 Release v1.2.0
   
   ### ✨ Yeni Özellikler
   - Module A kayıt formu eklendi
   - Module B inquiry formu eklendi
   - Module C hesaplama modülü
   
   ### 🐛 Bug Fixes
   - Preloader mobil sorun giderildi
   - Form validation hataları düzeltildi
   
   ### ⚡ Performance
   - Image optimization (WebP)
   - Bundle size %15 azaltıldı
   
   ### 📚 Dokümantasyon
   - README güncellendi
   - API dökümanları eklendi
   ```

4. **Merge ve Deploy:**
   - PR merge edildi → `main` branch güncellendi
   - Coolify otomatik deploy tetiklendi
   - `havsangrup.com` canlıya alındı

5. **Git Tag:**
   ```powershell
   git checkout main
   git pull origin main
   git tag -a v1.2.0 -m "Release v1.2.0"
   git push origin v1.2.0
   ```

6. **Post-Deploy Kontroller:**
   - [ ] Production site açılıyor mu?
   - [ ] Forms çalışıyor mu? (test submission)
   - [ ] Automation webhook'ları çalışıyor mu?
   - [ ] Email notifications geliyor mu?
   - [ ] Analytics tracking aktif mi?

---

**🎯 Faz 3 Çıktısı:**
- ✅ Git branch stratejisi belirlendi
- ✅ Commit kuralları standartlaştırıldı
- ✅ PR süreci dokümante edildi
- ✅ Code review checklist hazırlandı
- ✅ Conflict çözme rehberi oluşturuldu
- ✅ Release ve deployment süreci netleşti

---

## 🚢 FAZ 4: DAĞITIM (DEPLOYMENT) VE SUNUCU YÖNETİMİ

### 4.1 Coolify Yapılandırması ve Otomatik Deploy

**Coolify Nedir?**
Coolify, self-hosted bir PaaS (Platform as a Service) platformudur. Vercel/Netlify gibi çalışır ama kendi sunucunuzda.

**Coolify Dashboard Erişim:**
- **URL:** https://deploy.your-domain.com/ (veya http://[SERVER_IP]:8000/)
- **Kullanıcı:** [DEV_EMAIL]
- **Şifre:** [YOUR_SECURE_PASSWORD]

---

### 4.2 Yeni Proje Ekleme (İlk Defa)

**Adım 1: Resource Oluştur**

1. Coolify Dashboard → "Resources" → "Add Resource"
2. "Application" seç
3. Git Source ekle:
   - GitHub ile bağlan
   - Repo seç: `aekan90/havsan-grup-app`
   - Branch seç: `develop` (test ortamı) veya `main` (production)

**Adım 2: Build Settings**

```yaml
# Build Pack: Nixpacks (otomatik detect eder)
# veya Dockerfile (varsa)

Build Command: pnpm install && pnpm build
Start Command: pnpm start
Port: 3000
Health Check URL: /
```

**Adım 3: Environment Variables**

**Development Ortamı (`develop` branch):**
```env
NODE_ENV=development
NEXT_PUBLIC_SITE_URL=https://dev.your-domain.com
NEXT_PUBLIC_SUPABASE_URL=https://database.your-domain.com
NEXT_PUBLIC_SUPABASE_ANON_KEY=[DEV_ANON_KEY]
SUPABASE_SERVICE_ROLE_KEY=[DEV_SERVICE_KEY]
AUTOMATION_WEBHOOK_BASE_URL=https://automation.your-domain.com
AUTOMATION_WEBHOOK_TEST_MODE=true
```

**Production Ortamı (`main` branch):**
```env
NODE_ENV=production
NEXT_PUBLIC_SITE_URL=https://your-domain.com
NEXT_PUBLIC_SUPABASE_URL=https://database.your-domain.com
NEXT_PUBLIC_SUPABASE_ANON_KEY=[PROD_ANON_KEY]
SUPABASE_SERVICE_ROLE_KEY=[PROD_SERVICE_KEY]
AUTOMATION_WEBHOOK_BASE_URL=https://automation.your-domain.com
AUTOMATION_WEBHOOK_TEST_MODE=false
```

**Adım 4: Domain Ayarları**

1. **Development:**
   - Domain: `dev.your-domain.com`
   - SSL: Let's Encrypt (otomatik)

2. **Production:**
   - Domain: `your-domain.com`
   - WWW Redirect: `www.your-domain.com` → `your-domain.com`
   - SSL: Let's Encrypt (otomatik)

3. **DNS Ayarları (Domain Provider'da):**
   
   **Domain Provider hPanel Erişim:**
   - **URL:** https://[DOMAIN_PROVIDER_PANEL_URL]/
   - **Kullanıcı:** [YOUR_EMAIL]
   - **Şifre:** [YOUR_PASSWORD]

   **DNS Records:**
   ```
   Type: A
   Name: @ (root domain)
   Value: [SERVER_IP_ADDRESS]
   TTL: 3600
   
   Type: A
   Name: dev
   Value: [SERVER_IP_ADDRESS]
   TTL: 3600
   
   Type: CNAME
   Name: www
   Value: your-domain.com
   TTL: 3600
   ```

**Adım 5: Deploy Tetikleme**

1. **Manuel Deploy:**
   - Coolify Dashboard → Application → "Deploy"

2. **Otomatik Deploy (Webhook):**
   - Coolify → Application → "Webhooks" → "Enable GitHub Webhook"
   - GitHub Repo → Settings → Webhooks → Add Webhook
   - Payload URL: `[Coolify webhook URL]`
   - Events: `push` (sadece seçili branch'lerde)

**Deploy Süreci:**
```
GitHub Push
  ↓
Coolify Webhook Tetiklendi
  ↓
Git Pull (latest code)
  ↓
Build (pnpm install && pnpm build)
  ↓
Health Check (/)
  ↓
Old Container Durdur
  ↓
New Container Başlat
  ↓
Deploy Başarılı ✅
```

---

### 4.3 Ortam Yönetimi (Dev, Test, Prod)

**3 Farklı Ortam Kurulumu:**

| Ortam | Branch | Domain | Database | Webhook Path | Deployment |
|-------|--------|--------|----------|--------------|------------|
| **Development** | `develop` | `dev.your-domain.com` | `test_db` | `/webhook-test/` | App #1 |
| **Staging** | `staging` | `staging.your-domain.com` | `staging_db` | `/webhook-staging/` | App #2 |
| **Production** | `main` | `your-domain.com` | `prod_db` | `/webhook/` | App #3 |

**Supabase'de Ortam Ayrımı:**

**Supabase Dashboard Erişim:**
- **URL:** https://database.your-domain.com/
- **Kullanıcı:** [DATABASE_ADMIN_EMAIL]
- **Şifre:** [DATABASE_PASSWORD]

**Database Schema:**
```sql
-- Development database
CREATE DATABASE test_db;

-- Staging database
CREATE DATABASE staging_db;

-- Production database (default)
-- Zaten var: prod_db
```

**Her ortam için ayrı Connection String:**
```env
# Development
DATABASE_URL=postgresql://postgres:[PASSWORD]@database.your-domain.com:5432/test_db

# Staging
DATABASE_URL=postgresql://postgres:[PASSWORD]@database.your-domain.com:5432/staging_db

# Production
DATABASE_URL=postgresql://postgres:[PASSWORD]@database.your-domain.com:5432/postgres
```

**n8n'de Ortam Ayrımı:**

**Automation Platform Dashboard Erişim:**
- **URL:** https://automation.your-domain.com/
- **Kullanıcı:** [AUTOMATION_ADMIN_EMAIL]
- **Şifre:** [AUTOMATION_PASSWORD]

**Workflow Klonlama (Development için):**

1. **Production Workflow'u Kopyala:**
   - `Robotik Form Handler` workflow'unu aç
   - "Duplicate" → İsim: `Robotik Form Handler - TEST`

2. **Webhook URL Değiştir:**
   - Production: `https://automation.your-domain.com/webhook/module-a-form`
   - Test: `https://automation.your-domain.com/webhook-test/module-a-form`

3. **Supabase Connection Değiştir:**
   - Credentials → "Supabase - TEST" ekle
   - Database: `test_db`

4. **Email Değiştir:**
   - Test ortamında gerçek email gönderme
   - To: `test@your-company.com` (test hesabı)
   - Subject: `[TEST] ...`

---

### 4.4 Canlıya Alma (Production Deployment)

**Checklist (Production'a geçmeden önce):**

- [ ] **Kod Kalitesi:**
  - [ ] Tüm testler geçti (unit, integration, E2E)
  - [ ] TypeScript hataları yok (`pnpm tsc --noEmit`)
  - [ ] ESLint warnings temizlendi (`pnpm lint`)
  - [ ] Console.log'lar temizlendi

- [ ] **Performance:**
  - [ ] Lighthouse audit: Performance >90, Accessibility >95, SEO >95
  - [ ] Core Web Vitals: LCP <2.5s, FID <100ms, CLS <0.1
  - [ ] Bundle size kontrol: `pnpm build` çıktısını incele

- [ ] **Functionality:**
  - [ ] Tüm formlar çalışıyor (dev ortamında test edildi)
  - [ ] n8n webhook'ları tetikleniyor
  - [ ] Email notifications geliyor
  - [ ] Database kayıtları doğru

- [ ] **Security:**
  - [ ] Environment variables güvenli (`.env.local` git'te yok)
  - [ ] Supabase RLS politikaları aktif
  - [ ] API rate limiting var mı? (gerekirse ekle)
  - [ ] HTTPS zorunlu

- [ ] **Backup:**
  - [ ] Supabase database backup alındı (manuel export)
  - [ ] n8n workflow'ları export edildi (`BACKEND/workflows/`)
  - [ ] Git tag oluşturuldu (`v1.0.0`)

**Production Deploy Komutu:**

```powershell
# 1. Son değişiklikleri develop'e merge et
git checkout develop
git pull origin develop
git push origin develop

# 2. Develop'den main'e PR aç (GitHub'da)
# 3. PR'ı review et ve merge et

# 4. Local'de main'i güncelle
git checkout main
git pull origin main

# 5. Git tag oluştur
git tag -a v1.0.0 -m "Production release v1.0.0"
git push origin v1.0.0

# 6. Coolify otomatik deploy eder (main branch webhook'u tetiklenir)
```

**Post-Deploy Kontroller:**

```powershell
# 1. Site açılıyor mu?
curl -I https://your-domain.com
# Beklenen: HTTP 200

# 2. API endpoint'leri çalışıyor mu?
curl -X POST https://automation.your-domain.com/webhook/module-a-form \
  -H "Content-Type: application/json" \
  -d '{"userName":"Test","contactName":"Test","category":"A","phone":"05551234567","email":"test@test.com"}'
# Beklenen: 200 OK + email geldi mi kontrol et

# 3. Database'e kayıt düştü mü?
# Database Dashboard → Table Editor → module_a_submissions
```

**Rollback (Gerekirse):**

Eğer production'da kritik hata varsa:

```powershell
# 1. Önceki tag'e dön
git checkout v0.9.0

# 2. Acil hotfix yap
git checkout -b hotfix/critical-bug
# ... düzelt ...
git add .
git commit -m "hotfix: kritik bug giderildi"
git push origin hotfix/critical-bug

# 3. Direkt main'e merge et (emergency)
git checkout main
git merge hotfix/critical-bug
git push origin main
git tag -a v1.0.1 -m "Hotfix: kritik bug"
git push origin v1.0.1

# 4. Coolify otomatik deploy eder
```

---

### 4.5 Monitoring ve Log Yönetimi

**Coolify Logs:**

1. **Dashboard → Application → Logs**
   - Real-time log stream
   - Build logs (deployment sırasında)
   - Runtime logs (application çalışırken)

2. **Log Seviyeleri:**
   - `INFO`: Normal işlemler
   - `WARN`: Uyarılar (performans, deprecated API)
   - `ERROR`: Hatalar (500, database connection fail)

**n8n Execution Logs:**

1. **Dashboard → Executions**
   - Her workflow execution'ı izle
   - Success/Fail durumları
   - Execution time

2. **Error Notifications:**
   - n8n → Settings → "Error Workflow"
   - Hata olduğunda Slack/Email bildirimi

**Supabase Logs:**

1. **Dashboard → Logs**
   - Query performance
   - Slow queries (>1s)
   - Failed queries (RLS rejection)

**Custom Logging (Optional):**

```typescript
// lib/logger.ts
import pino from 'pino'

const logger = pino({
  level: process.env.NODE_ENV === 'production' ? 'info' : 'debug',
  transport: {
    target: 'pino-pretty',
    options: { colorize: true }
  }
})

export function logError(message: string, error: any) {
  logger.error({ err: error }, message)
}

export function logInfo(message: string, data?: any) {
  logger.info(data, message)
}

// Kullanım:
logError('Form submission failed', error)
logInfo('User registered', { userId: '123' })
```

---

**🎯 Faz 4 Çıktısı:**
- ✅ Coolify deployment yapılandırıldı
- ✅ Otomatik deploy (GitHub webhook) aktif
- ✅ Dev/Staging/Prod ortamları ayrıldı
- ✅ DNS ayarları tamamlandı
- ✅ SSL sertifikaları aktif (Let's Encrypt)
- ✅ Production checklist hazırlandı
- ✅ Rollback stratejisi belirlendi
- ✅ Monitoring ve logging kuruldu

---

## 📚 EK: ALTYAPI REFERANSLARI VE GÜVENLİK

### Sunucu Erişim Bilgileri

**⚠️ GÜVENLİK UYARISI: Bu bilgiler hassastır. .env dosyalarını asla Git'e commit etmeyin!**

**1. Domain Provider (DNS Yönetimi)**
- **Panel:** https://[DOMAIN_PROVIDER_PANEL_URL]/
- **Kullanıcı:** [YOUR_EMAIL]
- **Şifre:** [YOUR_PASSWORD]
- **Kullanım:** Domain yönetimi, DNS kayıtları, email hosting

**2. Deployment Platform (Self-hosted PaaS)**
- **Panel:** https://deploy.your-domain.com/
- **Alternatif IP:** http://[SERVER_IP]:8000/
- **Kullanıcı:** [DEV_EMAIL]
- **Şifre:** [DEPLOY_PASSWORD]
- **Kullanım:** Next.js uygulaması deployment, container yönetimi

**3. Backend Automation Platform (n8n, Zapier, Make)**
- **Panel:** https://automation.your-domain.com/
- **Kullanıcı:** [AUTOMATION_ADMIN_EMAIL]
- **Şifre:** [AUTOMATION_PASSWORD]
- **Kullanım:** Backend logic, form submissions, email automation

**4. Backend-as-a-Service / Database (Supabase, Firebase, PlanetScale)**
- **Panel:** https://database.your-domain.com/
- **Kullanıcı:** [DATABASE_ADMIN_EMAIL]
- **Şifre:** [DATABASE_PASSWORD]
- **Kullanım:** PostgreSQL database, authentication, storage

---

### Environment Variables Şablonu

**`.env.example` (Git'e commit edilebilir):**
```env
# ====================
# GENEL AYARLAR
# ====================
NODE_ENV=development
NEXT_PUBLIC_SITE_URL=https://dev.your-domain.com

# ====================
# DATABASE (Supabase, Firebase, PlanetScale)
# ====================
NEXT_PUBLIC_SUPABASE_URL=https://database.your-domain.com
NEXT_PUBLIC_SUPABASE_ANON_KEY=[ANON_KEY_BURAYA]
SUPABASE_SERVICE_ROLE_KEY=[SERVICE_ROLE_KEY_BURAYA]

# ====================
# AUTOMATION WEBHOOKS (n8n, Zapier, Make)
# ====================
AUTOMATION_WEBHOOK_BASE_URL=https://automation.your-domain.com
AUTOMATION_WEBHOOK_TEST_MODE=true

# ====================
# EMAIL (SMTP)
# ====================
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=contact@your-company.com
SMTP_PASSWORD=[APP_PASSWORD_BURAYA]

# ====================
# ANALYTICS (Optional)
# ====================
NEXT_PUBLIC_GA_MEASUREMENT_ID=[GA4_ID_BURAYA]
```

**`.env.local` (Git'e commit edilmemeli - .gitignore'da):**
```env
# GERÇEK ŞİFRELER BURADA
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SMTP_PASSWORD=abcd efgh ijkl mnop
```

---

### Güvenlik Best Practices

1. **Asla Git'e Commit Etme:**
   ```gitignore
   .env.local
   .env.production
   BACKEND/credentials/*.json
   ```

2. **Coolify'da Environment Variables:**
   - Her ortam için ayrı (dev, staging, prod)
   - "Secret" olarak işaretle (UI'da gizlenir)

3. **Supabase RLS:**
   - Tüm tablolarda RLS aktif
   - Public erişim minimum (sadece read-only)

4. **n8n Credentials:**
   - Workflow export ederken credentials dahil etme
   - `BACKEND/credentials/` klasörüne sadece şablonlar (şifresiz)

5. **Şifre Rotasyonu:**
   - Her 3 ayda bir şifreleri değiştir
   - Eski şifreleri geçersiz kıl

---

**🎯 Master Roadmap Tamamlandı! 🚀**

Bu roadmap ile:
- ✅ Sıfırdan proje kurulumu
- ✅ AI destekli geliştirme workflow'u
- ✅ n8n + Supabase backend
- ✅ Coolify deployment
- ✅ Git collaboration
- ✅ Production hazırlık
- ✅ Güvenlik ve monitoring

**Tüm süreçler dokümante edildi ve her developer bu rehberi takip ederek projede çalışabilir!**

---

## 📊 İLERLEME TAKİP MATRİSİ (GÜNCEL)
- [ ] **Varlık Analizi ve ER Diyagramı**
  - [ ] `User` entity (admin, editor rolleri)
  - [ ] `RoboticsRegistration` entity (form submissions)
  - [ ] `AIInquiry` entity (yapay zeka müşteri talepleri)
  - [ ] `EnergyQuote` entity (enerji teklif talepleri)
  - [ ] `BlogPost` entity (gelecekteki blog için)
  - [ ] `Certificate` entity (ISO belgeler metadata)
  - [ ] `Reference` entity (referans firmaları)
  - [ ] `Video` entity (YouTube Shorts metadata)
  
- [ ] **Database Seçimi**
  - [ ] PostgreSQL (production için önerilen) vs MongoDB kararı
  - [ ] Prisma ORM kurulumu
  - [ ] Schema tasarımı (`schema.prisma`)
  
- [ ] **İlişkiler Tanımlama**
  ```prisma
  model User {
    id        String   @id @default(cuid())
    email     String   @unique
    role      Role     @default(VIEWER)
    createdAt DateTime @default(now())
  }
  
  model RoboticsRegistration {
    id          String   @id @default(cuid())
    parentName  String
    childName   String
    childAge    Int
    phone       String
    email       String
    message     String?
    createdAt   DateTime @default(now())
    status      Status   @default(PENDING)
  }
  
  enum Status {
    PENDING
    CONTACTED
    ENROLLED
    REJECTED
  }
  
  enum Role {
    ADMIN
    EDITOR
    VIEWER
  }
  ```

### 1.2 API Routes & Server Actions
- [ ] **Next.js API Routes (App Router)**
  - [ ] `app/api/robotics/register/route.ts` - POST endpoint
  - [ ] `app/api/ai/inquiry/route.ts` - POST endpoint
  - [ ] `app/api/energy/quote/route.ts` - POST endpoint
  - [ ] `app/api/newsletter/subscribe/route.ts` - POST endpoint
  
- [ ] **Server Actions (Next.js 14)**
  - [ ] `lib/actions/robotics.ts` - form submission action
  - [ ] `lib/actions/email.ts` - SMTP email sending
  - [ ] `lib/actions/validation.ts` - server-side validation

### 1.3 Email Service Integration
- [ ] **SMTP Configuration**
  - [ ] Nodemailer kurulumu
  - [ ] `lib/email/smtp.config.ts` oluşturma
  - [ ] Email templates (`lib/email/templates/`)
    - [ ] `robotics-registration-confirm.tsx` (React Email)
    - [ ] `ai-inquiry-notification.tsx`
    - [ ] `energy-quote-request.tsx`
  
- [ ] **Environment Variables**
  ```env
  DATABASE_URL="postgresql://..."
  SMTP_HOST="smtp.gmail.com"
  SMTP_PORT=587
  SMTP_USER="bilgi@havsanrobotik.com.tr"
  SMTP_PASSWORD="..."
  NEXT_PUBLIC_SITE_URL="https://havsangrup.com"
  ```

### 1.4 Authentication & Authorization (Optional - Admin Panel İçin)
- [ ] NextAuth.js kurulumu
- [ ] Google OAuth provider yapılandırması
- [ ] Session management
- [ ] Protected routes middleware
- [ ] Role-based access control (RBAC)

**Çıktı:** Database schema hazır, API endpoints tanımlı, email servisi entegre, optional auth sistemi kurulmuş.

---

## 🏗️ FAZ 2: CORE INFRASTRUCTURE & TOOLING

### 2.1 Project Structure & Configuration
- [x] Next.js 14+ projesi oluşturma (`npx create-next-app@latest`)
- [x] TypeScript yapılandırması (`tsconfig.json` strict mode)
- [x] Tailwind CSS kurulumu ve yapılandırması
- [x] PostCSS ve Autoprefixer
- [x] Framer Motion kurulumu
- [ ] Environment variables yapılandırması (`.env.local`, `.env.production`)
- [ ] `next.config.js` optimizasyonları
  ```js
  module.exports = {
    images: {
      domains: ['images.unsplash.com', 'i.ytimg.com'],
      formats: ['image/avif', 'image/webp'],
    },
    experimental: {
      serverActions: true,
    },
  }
  ```

### 2.2 Styling Foundation
- [x] `tailwind.config.ts` - Detaylı yapılandırma
  - [x] Google Brand Colors (Blue, Red, Yellow, Green)
  - [x] Robotik colors (Blue, Platinum, Circuit Yellow, Navy)
  - [x] AI colors (Blue → Purple → Coral gradient)
  - [x] Enerji colors (Mustard → Orange → Vermilion → Emerald → Sky)
  - [x] Custom animations (fadeIn, slideIn, pulse, etc.)
  - [x] Custom keyframes
  
- [x] `app/globals.css`
  - [x] Tailwind directives (@tailwind base, components, utilities)
  - [x] CSS reset rules
  - [x] Apple System Fonts configuration
  - [x] Custom utility classes
  - [ ] CSS variables for dynamic theming
  
- [x] `lib/utils.ts` - Utility functions
  - [x] `cn()` function (clsx + tailwind-merge)
  - [ ] `formatDate()` - Date formatting helper
  - [ ] `truncateText()` - Text truncation
  - [ ] `generateSlug()` - URL slug generator

### 2.3 Animation Library
- [x] `lib/animations.ts` - Framer Motion Variants
  - [x] Easing functions (Google Material Design)
  - [x] Fade variants (fadeIn, fadeInUp, fadeInDown)
  - [x] Slide variants (slideInLeft, slideInRight, slideInUp, slideInDown)
  - [x] Scale variants (scaleIn, zoomIn)
  - [x] Stagger container/item
  - [x] Glow pulse animation
  - [x] Float animation
  - [x] Rotate animation
  - [x] Blur in animation
  - [x] Card hover variants
  - [x] Button variants (tap, hover)

- [x] `lib/transitions.ts` - Page Transition Animations
  - [x] `pageFade` - Simple fade transition
  - [x] `pageSlideLeft/Right/Up` - Directional slides
  - [x] `pageZoom` - Zoom in/out
  - [x] `pageMorph` - Morphing transition (PRD requirement)
  - [x] `pageRotate` - 3D rotation effect
  - [x] `modalTransition` - Modal open/close
  - [x] `backdropTransition` - Backdrop fade
  - [x] `drawerTransition` - Side drawer slide
  - [x] `accordionTransition` - Accordion collapse/expand
  - [x] `tooltipTransition` - Tooltip fade/scale

### 2.4 Type Definitions
- [ ] `types/index.ts` - Global TypeScript types
  ```ts
  export interface Card {
    id: string
    title: string
    subtitle: string
    description: string
    color: string
    glowColor: string
    route: string
    bgImages: string[]
    logo: string
  }
  
  export interface ModuleAFormData {
    userName: string
    contactName: string
    category: string
    phone: string
    email: string
    message?: string
  }
  
  export interface ContentItemData {
    id: string
    title: string
    thumbnailUrl: string
    mediaUrl: string
    duration: string
  }
  ```

### 2.5 Constants & Configuration
- [ ] `lib/constants.ts` - Uygulama sabitleri
  ```ts
  export const SITE_CONFIG = {
    name: '[COMPANY_NAME]',
    description: 'Module A, Module B ve Module C Çözümleri',
    url: process.env.NEXT_PUBLIC_SITE_URL,
    ogImage: '/og-image.png',
  }
  
  export const SOCIAL_LINKS = {
    facebook: 'https://facebook.com/[company]',
    instagram: 'https://instagram.com/[company]',
    linkedin: 'https://linkedin.com/company/[company]',
    youtube: 'https://youtube.com/@[company]',
  }
  
  export const CONTACT_INFO = {
    moduleA: {
      email: 'module-a@company.com',
      phone: '+90 XXX XXX XX XX',
      address: 'City, Country',
      mapUrl: 'https://maps.google.com/...',
    },
    moduleB: {
      email: 'module-b@company.com',
      phone: '+90 XXX XXX XX XX',
      address: 'City, Country',
      mapUrl: 'https://maps.google.com/...',
    },
  }
  ```

**Çıktı:** Güçlü altyapı hazır, animasyon kütüphanesi eksiksiz, tip güvenliği sağlanmış, constants merkezi yönetiliyor.

---

## 🧩 FAZ 3: UI COMPONENT LIBRARY

### 3.1 Layout Components
- [x] `app/layout.tsx` - Root layout
  - [x] Metadata configuration
  - [x] Google Fonts optimization (Apple System Fonts)
  - [x] Global styles import
  - [ ] Analytics script injection
  - [ ] PWA manifest link
  
- [x] `components/Preloader.tsx` - Açılış animasyonu
  - [x] Stage 1: "[COMPANY]" fade-in + scale (0-1.2s)
  - [x] Stage 2: "[TAGLINE]" slide-up + fade (1.2-2.2s)
  - [x] Stage 3: Divider line + business lines (2.2-3.5s)
  - [x] Stage 4: Fade-out transition (3.5-4s)
  - [x] Google colors animated blobs
  - [x] Radial gradients ve blur effects
  - [x] SessionStorage check (gösterildi mi kontrolü)

- [ ] `components/layout/PageTransition.tsx` - Sayfa geçiş wrapper
- [ ] `components/layout/BackButton.tsx` - Geri dönüş butonu
- [ ] `components/layout/SocialLinks.tsx` - Sosyal medya linkleri

### 3.2 Shared UI Components
- [ ] `components/shared/Button.tsx` - Multi-variant button
- [ ] `components/shared/Card.tsx` - Reusable card
- [ ] `components/shared/Modal.tsx` - Modal dialog
- [ ] `components/shared/Input.tsx` - Form input
- [ ] `components/shared/Textarea.tsx` - Multi-line input
- [ ] `components/shared/Select.tsx` - Dropdown select
- [ ] `components/shared/Loader.tsx` - Loading indicators
- [ ] `components/shared/Badge.tsx` - Status badge
- [ ] `components/shared/Tooltip.tsx` - Hover tooltip

### 3.3 Complex Components
- [ ] `components/sections/Hero.tsx` - Hero section template
- [ ] `components/sections/VideoShowcase.tsx` - Video grid
- [ ] `components/sections/Carousel.tsx` - Reference carousel
- [ ] `components/sections/CertificateGrid.tsx` - ISO certificates
- [ ] `components/sections/GoogleMap.tsx` - Harita embed

**Çıktı:** Kapsamlı UI component library hazır, her bileşen accessibility ve animation standartlarına uygun.

---

## 🚀 FAZ 4: FEATURE DEVELOPMENT (MODULES)

### 4.1 Landing Page (/)
- [x] `app/page.tsx` - Ana sayfa
  - [x] Preloader entegrasyonu
  - [x] 3-split screen layout (Desktop)
  - [x] Hover effects (expand/shrink)
  - [x] Background images (rastgele seçim)
  - [x] Gradient overlays (module colors)
  - [x] Glow effects on hover
  - [x] Border pulse animations
  - [x] "Keşfet" indicator on hover
  - [x] Mobile: Stack layout (vertical scroll)
  - [ ] Click → route navigation with page transition
  - [ ] Analytics event tracking (card clicks)

### 4.2 Module A (/module-a)
- [ ] `app/module-a/page.tsx` - Ana sayfa
  - [ ] Hero Section
  - [ ] Content Section (Categories)
  - [ ] Media Showcase (Video/Image grid)
  - [ ] Location and Contact
  - [ ] Registration Form Modal (SMTP email to contact@company.com)
- [ ] `app/module-a/components/CategoryCard.tsx`
- [ ] `app/module-a/components/MediaPlayer.tsx`
- [ ] `app/module-a/components/RegistrationForm.tsx`

### 4.3 Module B (/module-b)
- [ ] `app/module-b/page.tsx` - Ana sayfa
  - [ ] Hero Section
  - [ ] Solution Cards
  - [ ] Certificates Showcase
  - [ ] References Carousel (infinite loop, grayscale → color)
  - [ ] Calendar/Schedule (optional)
  - [ ] Location and Contact
- [ ] `app/module-b/components/SolutionCard.tsx`
- [ ] `app/module-b/components/CertificateModal.tsx`
- [ ] `app/module-b/components/ReferenceCarousel.tsx`

### 4.4 Module C (/module-c)
- [ ] `app/module-c/page.tsx` - Ana sayfa
  - [ ] Hero Section
  - [ ] Services Grid
  - [ ] Technology Showcase (Charts/Graphs)
  - [ ] Project Portfolio
  - [ ] Contact and Quote Form
- [ ] `app/module-c/components/ServiceCard.tsx`
- [ ] `app/module-c/components/ProjectCard.tsx`
- [ ] `app/module-c/components/Calculator.tsx` (optional)

**Çıktı:** 3 ana modül sayfası tamamen geliştirilmiş, form entegrasyonları çalışıyor, media embed'leri aktif.

---

## 🔗 FAZ 5: INTEGRATION & ADVANCED FEATURES

### 5.1 Form Handling & Validation
- [ ] React Hook Form + Zod setup
- [ ] Validation schemas (module-a, module-b, module-c)
- [ ] Error handling ve toast notifications

### 5.2 Email Service (SMTP Integration)
- [ ] Nodemailer configuration
- [ ] React Email templates
- [ ] Email sending server actions

### 5.3 Video Integration (YouTube)
- [ ] YouTube embed component
- [ ] Hover → autoplay
- [ ] Fullscreen modal player

### 5.4 Google Maps Integration
- [ ] Map component (iframe lazy loading)
- [ ] Location URLs configuration

### 5.5 Analytics & Tracking
- [ ] Google Analytics 4 setup
- [ ] Custom event tracking
- [ ] Conversion funnels

### 5.6 SEO & Metadata Optimization
- [ ] Dynamic metadata per page
- [ ] Structured data (JSON-LD)
- [ ] Sitemap.xml generation
- [ ] robots.txt configuration

**Çıktı:** Formlar çalışıyor ve email gönderiyor, YouTube videoları entegre, haritalar embed, analytics tracking aktif, SEO optimize.

---

## 🧪 FAZ 6: TESTING & QUALITY ASSURANCE

### 6.1 Unit Testing
- [ ] Jest + React Testing Library setup
- [ ] Component tests (Button, Modal, Input)
- [ ] Utility function tests

### 6.2 Integration Testing
- [ ] Form submission flows
- [ ] Page navigation tests

### 6.3 End-to-End Testing (E2E)
- [ ] Playwright setup
- [ ] Critical user flows (landing → module-a → form → submit)
- [ ] Media playback tests
- [ ] Responsive tests

### 6.4 Performance Testing
- [ ] Lighthouse audit (>90 performance, >95 accessibility, >95 SEO)
- [ ] Core Web Vitals (LCP <2.5s, FID <100ms, CLS <0.1)
- [ ] Bundle size analysis

### 6.5 Accessibility (A11y) Testing
- [ ] Axe DevTools audit
- [ ] Keyboard navigation
- [ ] Screen reader testing
- [ ] Color contrast (WCAG AA)

### 6.6 Cross-Browser Testing
- [ ] Chrome, Safari, Firefox, Edge
- [ ] Samsung Internet (Android)

### 6.7 Device Testing
- [ ] iPhone SE (375px)
- [ ] iPhone 14 Pro (393px)
- [ ] iPad (768px)
- [ ] Desktop HD (1920px)
- [ ] Desktop 4K (3840px)

**Çıktı:** Kapsamlı test coverage, kritik user flow'lar E2E test edilmiş, accessibility standartları karşılanmış, performans hedefleri tutturulmuş.

---

## 🚢 FAZ 7: DEVOPS & DEPLOYMENT

### 7.1 Environment Configuration
- [ ] Environment variables yönetimi (.env.local, .env.production)
- [ ] Secrets rotation stratejisi

### 7.2 Build Optimization
- [ ] Next.js production build
- [ ] Image optimization (WebP/AVIF, responsive srcset)
- [ ] Font optimization (next/font, subsetting)

### 7.3 CI/CD Pipeline
- [ ] GitHub Actions setup (ci.yml, deploy.yml)
- [ ] Automated tests in CI (lint, unit, E2E, build)

### 7.4 Deployment (Cloud Platform veya Self-hosted)
- [ ] Deployment platform account setup (Vercel, Netlify, Coolify, etc.)
- [ ] GitHub repository bağlama
- [ ] Configuration dosyası hazırlama
- [ ] Environment variables tanımlama
- [ ] Custom domain bağlama (your-domain.com)
- [ ] SSL sertifikası (Let's Encrypt)

### 7.5 Monitoring & Error Tracking
- [ ] Error tracking integration (Sentry, Rollbar, etc.)
- [ ] Analytics (platform-specific veya Google Analytics)
- [ ] Custom logging (Winston/Pino)

### 7.6 Database Deployment
- [ ] Database setup (Supabase, Firebase, PlanetScale, veya self-hosted PostgreSQL)
- [ ] Schema migration deployment
- [ ] Automated daily backups

### 7.7 CDN & Caching
- [ ] CDN setup (platform-specific veya Cloudflare)
- [ ] Cache-Control headers
- [ ] ISR (Incremental Static Regeneration) - Next.js

### 7.8 Security Hardening
- [ ] Security headers (X-Content-Type-Options, X-Frame-Options, etc.)
- [ ] CSRF protection
- [ ] Rate limiting (form submissions)

**Çıktı:** Production-ready deployment, CI/CD pipeline çalışıyor, monitoring aktif, güvenlik önlemleri alınmış.

---

## 📊 FAZ 8: POST-LAUNCH MONITORING

### 8.1 Performance Monitoring
- [ ] Daily Lighthouse audits
- [ ] Real User Monitoring (RUM)
- [ ] Slow page load alerts

### 8.2 Analytics Review
- [ ] Google Analytics 4 dashboard
- [ ] User demographics
- [ ] Conversion funnels (form submissions)
- [ ] Event tracking review

### 8.3 Error Tracking & Debugging
- [ ] Sentry dashboard review
- [ ] Error frequency analysis
- [ ] User feedback collection

### 8.4 SEO Monitoring
- [ ] Google Search Console
- [ ] Index coverage
- [ ] Core Web Vitals report
- [ ] Keyword rankings

### 8.5 Maintenance Tasks
- [ ] Weekly: Dependency updates, security scan, backup verification
- [ ] Monthly: Performance audit, A/B test review
- [ ] Quarterly: Major upgrades, UI/UX refresh, new features

**Çıktı:** Uygulama canlıda, sürekli izleniyor, performans ve güvenlik optimize ediliyor, kullanıcı geri bildirimleriyle iyileştiriliyor.

---

## 📈 İLERLEME TAKİP MATRİSİ

| Faz | Kapsam | Görev Sayısı | Tamamlanan | İlerleme | Durum |
|-----|--------|--------------|------------|----------|-------|
| **Faz 0** | Ön Hazırlık & Mimari | 15 | 8 | 53% | 🟡 Devam Ediyor |
| **Faz 1** | Backend & Database | 28 | 0 | 0% | 🔴 Başlamadı |
| **Faz 2** | Core Infrastructure | 35 | 29 | 83% | ✅ Neredeyse Bitti |
| **Faz 3** | UI Component Library | 42 | 12 | 29% | 🟡 Devam Ediyor |
| **Faz 4** | Feature Development | 67 | 11 | 16% | 🟡 Devam Ediyor |
| **Faz 5** | Integration & Advanced | 48 | 0 | 0% | 🔴 Başlamadı |
| **Faz 6** | Testing & QA | 38 | 0 | 0% | 🔴 Başlamadı |
| **Faz 7** | DevOps & Deployment | 42 | 0 | 0% | 🔴 Başlamadı |
| **Faz 8** | Post-Launch | 22 | 0 | 0% | 🔴 Başlamadı |
| **TOPLAM** | **Full Stack Development** | **337** | **60** | **18%** | 🚧 **İnşa Aşamasında** |

---

## 🎯 KRİTİK BAŞARI KRİTERLERİ (Definition of Done)

### ✅ Geliştirme Tamamlandı Sayılır Eğer:
1. [ ] Tüm sayfa ve bileşenler responsive (mobile, tablet, desktop)
2. [ ] Form submissions email gönderiyor ve database'e kaydediyor
3. [ ] Tüm animasyonlar smooth ve performanslı (60fps)
4. [ ] Lighthouse skorları: Performance >90, Accessibility >95, SEO >95
5. [ ] Cross-browser test başarılı (Chrome, Safari, Firefox)
6. [ ] E2E testler geçiyor (%80+ coverage)
7. [ ] Production deploy edildi ve canlıda
8. [ ] Analytics tracking çalışıyor
9. [ ] Error monitoring aktif (Sentry)
10. [ ] Müşteri approval alındı

---

## 📚 KAYNAKLAR & REFERANSLAR

### Dokümantasyon
- [Next.js 14 Docs](https://nextjs.org/docs)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Framer Motion API](https://www.framer.com/motion/)
- [React Hook Form Docs](https://react-hook-form.com/)
- [Zod Documentation](https://zod.dev/)

### Design Inspiration
- [Google FX](https://www.google.com/design/)
- [Temper Group](https://www.tempergroup.com.au/)
- [Awwwards](https://www.awwwards.com/)

---

**Notlar:**
- Bu roadmap dinamiktir ve proje ilerledikçe güncellenecektir.
- Her faz tamamlandığında checkbox işaretlenir ve commit edilir.
- Kritik blockerlar için daily standup'larda öncelik verilir.
- Her sprint sonunda retrospective yapılarak süreç iyileştirilir.

**Son Güncelleme:** 28.11.2025  
**Sonraki Review:** Her Pazartesi 10:00 (Sprint Planning)
