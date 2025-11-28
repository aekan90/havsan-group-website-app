# HAVSAN GROUP - Product Requirements Document (PRD)

## 1. PROJE ÖZET

### Proje Adı
HAVSAN Group Kurumsal Web Sitesi - Çift Modlu İnteraktif Platform

### Proje Açıklaması
HAVSAN Group, hem kurumsal müşterilere yapay zeka danışmanlığı hem de bireylere robotik kodlama eğitimi sunan hibrit bir platformdur. Web sitesi, kullanıcıların hedef kitlesine göre (B2B veya B2C) dinamik olarak içerik değiştiren, modern ve kullanıcı dostu bir arayüze sahiptir.

Proje, tek bir web sitesi üzerinden iki farklı iş kolunun profesyonel bir şekilde sunulmasını sağlayacak, her iki kitleye özel içerik, mesaj tonu ve görsel dil kullanacaktır.

### Proje Sahibi ve Paydaşlar
- **Proje Sahibi:** HAVSAN Group
- **Teknik Onay Mercii:** Atıf Bey
- **Geliştirme Ekibi:** Frontend Developer (Kadir)
- **Tasarım Onay:** Atıf Bey

### Hedef Canlıya Alma Tarihi
[❓ CLARIFICATION NEEDED: Hedef go-live tarihi belirtilmedi]

---

## 2. HEDEF KİTLE VE KULLANICI PROFİLLERİ

### 2.1 Birincil Hedef Kitle

#### MOD A: Kurumsal Yapay Zeka (B2B)
- **Demografik:** 30-55 yaş, yönetici pozisyonunda
- **Profil:** Şirket Yöneticileri, CIO, CTO, İK Müdürleri, IT Departman Yöneticileri
- **Davranış:** Problem odaklı, ROI bekleyen, güvenlik ve veri gizliliğine önem veren
- **İhtiyaç:** Kurumsal dijital dönüşüm, çalışan yetkinlik geliştirme, yapay zeka entegrasyonu

#### MOD B: Robotik Kodlama Eğitimi (B2C)
- **Demografik:** 
  - Veliler: 30-45 yaş, çocuk sahibi
  - Okul Yöneticileri: 35-55 yaş
  - Öğrenciler: 8-16 yaş
- **Profil:** Çocuklarının teknoloji eğitimi konusunda bilinçli, kaliteli eğitim arayan aileler
- **Davranış:** Duygusal karar verici, sosyal kanıt arayan, görsel içerik tüketen
- **İhtiyaç:** Çocukları için pratik, eğlenceli ve kariyer odaklı teknoloji eğitimi

### 2.2 User Personas

#### Persona 1: Mehmet Bey (IT Müdürü)
- **Yaş:** 42
- **Pozisyon:** Orta ölçekli üretim firmasında IT Müdürü
- **Hedef:** Çalışanları yapay zeka konusunda eğitmek, rekabet avantajı sağlamak
- **Pain Points:** Piyasada güvenilir, sertifikalı eğitim veren az sayıda firma var
- **Beklenti:** ISO sertifikalı, referansları olan, Google Partner bir firma

#### Persona 2: Ayşe Hanım (Veli)
- **Yaş:** 37
- **Profil:** 10 yaşında oğlu olan, eğitime önem veren anne
- **Hedef:** Çocuğunun teknolojiye ilgisini geliştirmek, sosyal becerilerini artırmak
- **Pain Points:** Sadece ekran başında oturan, teorik eğitimler yeterli değil
- **Beklenti:** Pratik yapan, takım çalışması öğreten, üretim odaklı eğitim

#### Persona 3: Zeynep Hanım (Okul Müdürü)
- **Yaş:** 48
- **Profil:** Özel okul müdürü, STEM eğitimi entegre etmek istiyor
- **Hedef:** Okulun müfredatına robotik kodlama eklemek
- **Pain Points:** Kalitesiz eğitim kurumları velilerin güvenini sarsıyor
- **Beklenti:** Uluslararası standartlara uygun, sertifikalı eğitim ortağı

---

## 3. PROJE AMAÇLARI VE BAŞARI KRİTERLERİ

### 3.1 Business Goals

**Ne Problemi Çözüyoruz?**
1. **Çift İş Kolu Sunumu:** İki farklı hedef kitleye (B2B ve B2C) tek bir platformda profesyonel hizmet sunumu
2. **Güvenilirlik Sorunu:** Piyasada sertifikasız, referanssız firmalar nedeniyle oluşan güven eksikliği
3. **Farklılaşma İhtiyacı:** Elazığ bölgesinde Google Gemini Educator ve ISO sertifikalı tek firma olma avantajını vurgulamak
4. **Karmaşık Navigasyon:** Kullanıcının yanlış içeriğe maruz kalmaması, ihtiyacına özel deneyim yaşaması

### 3.2 Success Metrics (KPI'lar)

#### Teknik Metrikler
- **Lighthouse Performance Score:** > 90
- **Page Load Time:** < 2 saniye
- **Mobile Responsive Score:** 100%
- **Accessibility (WCAG 2.1 Level AA):** Uyumlu

#### Business Metrikler
- **Conversion Rate (Contact Form):** %5+ (ilk 3 ay)
- **Mod Değiştirme Oranı:** Kullanıcıların %30'u iki modu da keşfediyor
- **Bounce Rate:** < %40
- **Average Session Duration:** > 2 dakika

#### User Engagement
- **Contact Form Submissions:** Aylık minimum 20 form
- **Gallery Interactions (Mod B):** Fotoğraflara tıklama oranı %60+
- **Referans Logoları Click-Through:** %15+

### 3.3 Out of Scope (Kapsam Dışı)

❌ **E-ticaret fonksiyonları** (ödeme altyapısı, sepet sistemi)  
❌ **Çok dilli destek** (İngilizce/Arapça sürümü)  
❌ **Kullanıcı kayıt/login sistemi** (user authentication)  
❌ **Blog/İçerik Yönetim Sistemi** (CMS entegrasyonu)  
❌ **Canlı chat destek** (live chat widget)  
❌ **Backend API geliştirme** (form gönderimi harici otomasyon araçlarıyla çözülecek)  
❌ **Video hosting** (YouTube embed kullanılacak)  
❌ **Dinamik içerik yönetimi** (statik içerik, güncellemeler kod seviyesinde)

---

## 4. ÖZELLİKLER VE FONKSİYONEL GEREKSİNİMLER

### 4.1 Modül: Çift Modlu Navigasyon Sistemi (Header)

**Amaç:** Kullanıcının hedef kitlesine göre içerik deneyimini dinamik olarak değiştirmek.

**Özellikler:**

- [x] **İki Sekme Butonu (Sticky Header):**
  - Buton 1: "YAPAY ZEKA EĞİTİMİ & DANIŞMANLIK" (Mod A)
  - Buton 2: "ROBOTİK KODLAMA" (Mod B)
  - Varsayılan seçili: Mod A (ilk ziyarette)
  
- [x] **Aktif Mod Göstergesi:**
  - Seçili sekme: Highlight renk (örn: mavi arkaplan, beyaz yazı)
  - Pasif sekme: Gri/beyaz arkaplan, koyu yazı
  
- [x] **Logo Konumu:**
  - Sol üst köşede sabit (sticky)
  - Tıklanabilir (homepage'e döndürür)
  
- [x] **Dinamik Menü Değişimi:**
  - Mod A seçiliyken: "Kurumsal Yapay Zeka Eğitimi ve Stratejisi", "Yazılım Geliştirme ve Destek", "Referanslar"
  - Mod B seçiliyken: "Eğitim Felsefemiz", "Galeri"

**Kullanıcı Akışı:**
1. Kullanıcı siteyi açar → Varsayılan olarak "Mod A" aktif
2. Header'da "ROBOTİK KODLAMA" butonuna tıklar
3. Sayfa içeriği yumuşak geçişle (smooth transition) değişir
4. Menü yapısı ve body içeriği Mod B'ye uygun şekilde güncellenir
5. Kullanıcı istediği zaman diğer moda geçiş yapabilir

**Neden Gerekli?**  
İki farklı iş kolunun farklı hedef kitleleri var. Kurumsal müdür, çocuk fotoğrafları içeren eğitim galerisi görmemeli; veli ise ISO sertifikası ve yazılım geliştirme hizmetleriyle ilgilenmez. Bu özellik, kullanıcı deneyimini kişiselleştirir ve karışıklığı önler.

**Ekran Tasarımları:**
- Wireframe: `UI/Header-Navigation.png`
- Active/Passive state mockup: `UI/Header-States.png`

---

### 4.2 Modül: MOD A - Kurumsal Yapay Zeka & Danışmanlık Sayfası

**Amaç:** B2B müşterilere HAVSAN'ın kurumsal çözümlerini profesyonel, güven verici tonla sunmak.

#### 4.2.1 Bölüm A: Kurumsal Yapay Zeka Eğitimi ve Stratejisi

**Özellikler:**

- [x] **Hero Section:**
  - Başlık: "Yapay Zeka ile Kurumunuzu Geleceğe Taşıyın"
  - Alt başlık: "ISO 42001 ve ISO 27001 sertifikalı, Google Partner ile güvenli AI dönüşümü"
  - CTA Button: "Ücretsiz Danışmanlık Alın"
  
- [x] **Birimlere Özel Faydalar (Icon Grid):**
  - 4 sütun layout (desktop), 2 sütun (tablet), 1 sütun (mobile)
  - Her birim için:
    - İkon (Üretim, Satış/Pazarlama, İK, Finans)
    - Başlık
    - 2-3 cümlelik açıklama
  
  **İçerik Önerileri:**
  - **Üretim:** "Verimlilik %30 artışı, kestirimci bakımla duruş süreleri minimize edilir"
  - **Satış/Pazarlama:** "Müşteri davranış analitiği ile hedefleme hassasiyeti artırın"
  - **İK:** "İşe alım süreçlerini otomatikleştirin, doğru yeteneği 50% daha hızlı bulun"
  - **Finans:** "Otomatik raporlama ve risk analizi ile finansal şeffaflık sağlayın"

- [x] **Özel Ürün Tanıtımı:**
  - Kart tasarım: "Kurum İçi Gemini Çözümü"
  - Açıklama: "Verileriniz tamamen size ait, kapalı devre yapay zeka altyapısı"
  - Özellikler: KVKK uyumlu, on-premise kurulum, özel eğitim
  - CTA: "Demoyu İnceleyin"

**Kullanıcı Akışı:**
1. Mod A aktif → Sayfa "Hero Section" ile açılır
2. Scroll down → Birimlere özel faydalar kartları görünür
3. Kullanıcı ilgili birime tıklar (opsiyonel: modal açılır)
4. Gemini ürünü kartına ulaşır → CTA'ya tıklar
5. Contact form'a yönlendirilir (anchor link)

**Neden Gerekli?**  
Kurumsal müşteriler, yapay zekanın "kendi departmanlarına" nasıl fayda sağlayacağını görmek ister. Genel anlatımlar yerine spesifik use-case'ler sunmak, satış dönüşümünü artırır.

---

#### 4.2.2 Bölüm B: Yazılım Geliştirme ve Destek Danışmanlık

**Özellikler:**

- [x] **Hizmet Kartları (3 Kart):**
  - **Mobil Uygulama Geliştirme** (iOS, Android)
  - **Web Uygulama Geliştirme** (Responsive, Modern)
  - **Özel Yazılım Projeleri** (ERP, CRM entegrasyonları)
  
- [x] **Google Workspace Danışmanlığı:**
  - Başlık: "Google Workspace ile İş Süreçlerinizi Dijitalleştirin"
  - Alt hizmetler: Kurulum, Admin yönetimi, Eğitim, Optimizasyon
  - Badge: "Resmi Google Workspace Partner"
  
- [x] **Yetkinlik Rozeti Gösterimi:**
  - Google Member Partner logo
  - Üzerine hover: "Resmi Google iş ortağıyız" tooltip

**Kullanıcı Akışı:**
1. Menüden "Yazılım Geliştirme ve Destek" seçilir
2. Sayfa ilgili bölüme smooth scroll yapar
3. Kullanıcı kartlara tıklayarak detaylara ulaşır (opsiyonel: expand/collapse)
4. Google Workspace rozeti dikkat çeker → güven artar
5. CTA: "Proje Teklifi Alın" → Form'a yönlendirme

**Neden Gerekli?**  
Yapay zeka danışmanlığı alan bir firma, aynı zamanda yazılım geliştirme ihtiyacı da duyabilir. Cross-sell fırsatı yaratmak ve "tek noktadan çözüm" algısı vermek için bu bölüm kritik.

---

#### 4.2.3 Bölüm C: Güven ve Otorite (Trust Signals)

**[ÖNEMLİ: Bu bölüm Footer'da DEĞİL, sayfanın gövdesinde (body) yer almalıdır]**

**Özellikler:**

- [x] **Sertifikasyon Rozet Serisi:**
  - ISO 42001 (Yapay Zeka Yönetim Sistemi)
  - ISO 27001 (Bilgi Güvenliği Yönetim Sistemi)
  - KVKK Eğitimi Yetkinliği
  - Rozet görselleri: Tıklanabilir (PDF doğrulama belgesi açılır)
  
- [x] **Google Partnerlik Rozetleri:**
  - Resmi Google Gemini Educator
  - Resmi Google Workspace Partner
  - [❓ CLARIFICATION NEEDED: Rozet görselleri sağlanacak mı?]
  
- [x] **Müşteri Referans Logoları:**
  - Grid layout: 4 sütun (desktop), 3 sütun (tablet), 2 sütun (mobile)
  - Gri tonlarda logolar (hover'da renkli)
  - Minimum 8-12 logo
  - Referans klasöründeki logolar kullanılacak: `PRD/Files/Bilgi-Belge-Görsel/Referanslarımız Logolar/`
  
- [x] **Yönetici Geri Bildirimleri (Testimonials):**
  - Carousel/Slider yapısı
  - Her slide: Fotoğraf, isim, ünvan, şirket, yorum
  - Örnek: "HAVSAN'ın AI eğitimi sayesinde üretim verimliliğimiz %25 arttı" - Ahmet Y., Üretim Müdürü, XYZ Ltd.
  - [❓ CLARIFICATION NEEDED: Gerçek testimonial içerikleri sağlanacak mı?]

**Kullanıcı Akışı:**
1. Kullanıcı sayfa içinde scroll yaparken bu bölüme ulaşır
2. Sertifikasyon rozetlerini görür → tıklar → PDF açılır
3. Referans logolarını inceler (tanıdık firma logoları güven artırır)
4. Testimonial slider'ı okur → somut faydalar görür
5. CTA: "Bizimle Çalışın" → Form'a yönlendirme

**Neden Gerekli?**  
B2B satışlarda "sosyal kanıt" (social proof) en kritik faktördür. Kurumsal müşteriler, risk almak istemez. ISO sertifikaları, Google partnerliği ve referans logoları, "bu firma güvenilir" algısını pekiştirir.

---

### 4.3 Modül: MOD B - Robotik Kodlama Eğitimi Sayfası

**Amaç:** Velilere ve öğrencilere duygusal bağ kuran, eğitim felsefesini vurgulayan, görsel ağırlıklı içerik sunmak.

#### 4.3.1 Bölüm A: Eğitim Felsefemiz

**Özellikler:**

- [x] **Hero Section:**
  - Başlık: "Çocuğunuz Sadece Kodlamayı Öğrenmiyor, Üretmeyi Öğreniyor"
  - Alt başlık: "Takım çalışması, problem çözme ve özgüven kazandıran robotik kodlama eğitimi"
  - Arkaplan: Grup halinde çalışan çocukların fotoğrafı
  
- [x] **Üç Sütunlu Değer Önerisi:**
  
  **Sütun 1: Takım Ruhu**
  - İkon: İşbirliği sembolü
  - Başlık: "Birlikte Üretiyoruz"
  - Açıklama: "Biz sadece kodlamayı değil, birlikte çalışmayı öğretiyoruz. Öğrencilerimiz projelerini ekipler halinde geliştirir, iletişim becerilerini güçlendirir."
  
  **Sütun 2: Üretim Kültürü**
  - İkon: Arduino/Robot sembolü
  - Başlık: "Fikirler Gerçeğe Dönüşüyor"
  - Açıklama: "Fikirler kağıtta kalmaz. Arduino ve elektronik setlerle çocuklar kendi oyuncaklarını, kendi akıllı sistemlerini fiziksel olarak üretir."
  
  **Sütun 3: Özgüven**
  - İkon: Yıldız/Başarı sembolü
  - Başlık: "Ben Yapabilirim!"
  - Açıklama: "Kendi ürettiği robotun hareket ettiğini gören çocukta 'Ben yapabilirim' inancı gelişir."

- [x] **CTA:**
  - "Ücretsiz Deneme Dersi İçin Kayıt Olun"
  - Form'a yönlendirme

**Kullanıcı Akışı:**
1. Mod B aktif → Hero section ile karşılanır
2. Veli, duygusal başlığı okur ("sadece kodlama değil, üretim")
3. Scroll down → Üç değer önerisini görür
4. Felsefeden etkilenir → CTA'ya tıklar
5. İletişim formunu doldurur

**Neden Gerekli?**  
Veliler, teknik detaylardan çok "çocuğumun sosyal becerisi gelişecek mi?" sorusunu sorar. Sadece ekran başında oturan eğitimler değil, pratik üreten, takım çalışması öğreten bir program olduğunu vurgulamak, farklılaşma sağlar.

---

#### 4.3.2 Bölüm B: Görsel Galeri (Projeler)

**Özellikler:**

- [x] **Masonry Grid Layout / Fotoğraf Galerisi:**
  - Responsive grid (3 sütun desktop, 2 sütun tablet, 1 sütun mobile)
  - Lazy loading (sayfa hızını artırmak için)
  
- [x] **Fotoğraf İçeriği:**
  - Öğrenciler grup halinde çalışırken
  - Arduino/robot montaj aşamaları
  - Öğrencilerin birbirine proje anlatırken çekilmiş fotoğraflar
  - **NOT:** Sadece ekrana bakan çocuk fotoğrafı KULLANILMAYACAK
  - [❓ CLARIFICATION NEEDED: Fotoğraf arşivi sağlanacak mı? Yoksa placeholder kullanılsın mı?]
  
- [x] **Lightbox Efekti:**
  - Fotoğrafa tıklandığında büyük gösterim (modal)
  - Sağ/sol ok ile galeri gezilebilir
  
- [x] **Alt Yazılar:**
  - Her fotoğrafın altında kısa açıklama
  - Örnek: "Arduino ile akıllı sera projesi geliştiren ekibimiz"

**Kullanıcı Akışı:**
1. Menüden "Galeri" seçilir
2. Fotoğraf grid'i yüklenir (lazy loading)
3. Veli, çocukların mutlu ve aktif çalıştığı fotoğrafları görür
4. Fotoğrafa tıklar → Lightbox açılır → detaylı inceleme
5. Etkilenir → CTA: "Kayıt Ol" butonuna tıklar

**Neden Gerekli?**  
Veliler, "çocuğum burada mutlu olur mu?" sorusunu görsel kanıtlarla cevaplamak ister. Galeri, sosyal kanıt sağlar ve duygusal bağ kurar.

---

#### 4.3.3 Bölüm C: Kurumsal Güvence (Eğitim Modu İçin)

**[ÖNEMLİ: Bu bölüm Footer'da DEĞİL, sayfanın gövdesinde (body) yer almalıdır]**

**Özellikler:**

- [x] **Güven Bandı (Trust Banner):**
  - Arkaplan: Açık mavi / yeşil
  - İçerik: "Elazığ'da Google Gemini Educator Sertifikasına Sahip Tek Eğitim Kurumu"
  
- [x] **Sertifikasyon Rozetleri:**
  - Google Gemini Educator Badge
  - ISO Yönetim Sistemi (velilere güven vermek için)
  
- [x] **Okul İşbirlikleri:**
  - "Elazığ'da 12+ okul ile iş birliği içindeyiz"
  - Okul logoları (opsiyonel, izin alınmışsa)

**Kullanıcı Akışı:**
1. Veli, galeriyi inceledikten sonra scroll yapar
2. "Elazığ'da tek Google sertifikalı kurum" yazısını görür
3. Sertifikasyon rozetlerini görür → güven artar
4. CTA: "İletişime Geçin" → Form'a yönlendirme

**Neden Gerekli?**  
Veliler, "bu eğitim kurumu sertifikalı mı?" sorusunu sorar. Özellikle Elazığ gibi yerel piyasalarda, uluslararası sertifikalara sahip olmak büyük avantajdır. Bu bölüm, "biz amatör değiliz" mesajını verir.

---

### 4.4 Modül: Ortak Özellikler (Her İki Modda da Var)

#### 4.4.1 İletişim Formu (Contact Form)

**Özellikler:**

- [x] **Form Alanları:**
  - Ad Soyad (zorunlu)
  - E-posta (zorunlu, validasyon)
  - Telefon (zorunlu, Türkiye telefon formatı validasyonu)
  - Şirket/Kurum Adı (opsiyonel, Mod A'da görünür)
  - Mesaj / İstek (textarea, zorunlu)
  - KVKK Onay Checkbox (zorunlu)
  
- [x] **Form Validasyonu:**
  - Real-time validasyon (kullanıcı yazdıkça)
  - Hata mesajları: Kırmızı border + kırmızı yazı
  - Başarılı gönderim: Yeşil başarı mesajı (modal veya inline)
  
- [x] **Submit Butonu:**
  - "Gönder" yazısı
  - Loading state (spinner)
  - Success/Error feedback
  
- [x] **Backend Entegrasyon:**
  - [❓ CLARIFICATION NEEDED: n8n mi, Zapier mi, Make mi kullanılacak?]
  - Form verisi → Otomasyon aracı → E-posta bildirimi (HAVSAN'a)
  - Ayrıca Google Sheets'e kayıt (opsiyonel)

**Kullanıcı Akışı:**
1. Kullanıcı herhangi bir CTA'ya tıklar → Form bölümüne smooth scroll
2. Formu doldurur → Validasyon kontrolleri geçer
3. "Gönder" butonuna tıklar → Loading spinner görünür
4. Başarılı gönderim → "Mesajınız alındı, 24 saat içinde dönüş yapacağız" mesajı
5. Form temizlenir (reset)

**Neden Gerekli?**  
Web sitesinin en kritik conversion noktası. Form olmadan lead toplama mümkün değil. Basit, hızlı ve mobil uyumlu olmalı.

---

#### 4.4.2 Newsletter Aboneliği

**Özellikler:**

- [x] **Footer İçinde Mini Form:**
  - Başlık: "Yapay Zeka ve Teknoloji Haberleri"
  - Input: E-posta adresi
  - Buton: "Abone Ol"
  
- [x] **E-posta Validasyonu:**
  - Real-time kontrol
  - Hata durumunda: "Geçerli bir e-posta giriniz"
  
- [x] **Backend Entegrasyon:**
  - n8n kullanılacak?
  - E-posta → Otomasyon aracı → Newsletter listesi

**Kullanıcı Akışı:**
1. Kullanıcı footer'a gelir
2. E-posta adresini yazar → "Abone Ol" tıklar
3. Başarı mesajı: "Teşekkürler! E-posta listemize eklendiniz"

**Neden Gerekli?**  
Form doldurmaya hazır olmayan kullanıcılar için düşük eşikli bir lead yakalama yöntemi. İleride retargeting kampanyaları için e-posta listesi oluşturur.

---

#### 4.4.3 Footer

**Özellikler:**

- [x] **3 Sütun Layout:**
  
  **Sütun 1: İletişim Bilgileri**
  - Telefon: 05347855957
  - E-posta: bilgi@havsanrobotik.com.tr
  - Adres: "Ataşehir Mahallesi, Şeyh Edebali Sk No:10/B Elazığ, 23040, Türkiye"
  - Google Maps Embed (iframe, 400x300px)
  
  **Sütun 2: Hızlı Bağlantılar**
  - Ana Sayfa
  - Hakkımızda
  - KVKK ve Gizlilik Politikası (ayrı sayfa)
  - İletişim
  
  **Sütun 3: Sosyal Medya Linkleri**
  - YouTube Kanalları (2 kanal varsa, ikisinin de linki)
  - Instagram Hesapları (2 hesap varsa, ikisinin de linki)
  - LinkedIn Hesabı
  - İkonlar: Font Awesome veya SVG
  - Hover efekti: Renk değişimi

- [x] **Copyright Yazısı:**
  - "© 2025 HAVSAN Group. Tüm hakları saklıdır."

**Neden Gerekli?**  
Footer, web sitesinin güvenilirlik göstergesidir. İletişim bilgileri, fiziksel adres ve sosyal medya linkleri, "bu firma gerçek" algısını güçlendirir.

---

#### 4.4.4 SEO ve Metadata

**Özellikler:**

- [x] **Her Sayfa İçin:**
  - Unique `<title>` tag (max 60 karakter)
  - Meta description (max 155 karakter)
  - Open Graph tags (og:title, og:description, og:image)
  - Twitter Card tags
  
- [x] **Robots.txt:**
  - Tüm sayfalara izin ver
  
- [x] **Sitemap.xml:**
  - Tüm sayfaları içerir
  - [❓ CLARIFICATION NEEDED: Sayfa yapısı belirlendikten sonra oluşturulacak]
  
- [x] **Semantic HTML:**
  - `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` kullanımı
  
- [x] **Alt Texts:**
  - Tüm görseller için açıklayıcı alt text

**Örnek Meta Tags (Mod A):**
```html
<title>Kurumsal Yapay Zeka Eğitimi ve Danışmanlık | HAVSAN Group</title>
<meta name="description" content="ISO sertifikalı yapay zeka eğitimi, Google Workspace danışmanlığı ve yazılım geliştirme hizmetleri. Üretim, satış, İK ve finans için AI çözümleri.">
```

**Neden Gerekli?**  
SEO, organik trafik için kritik. Elazığ'da "yapay zeka eğitimi", "robotik kodlama" gibi anahtar kelimelerde üst sıralarda çıkmak, reklam maliyetini azaltır.

---

## 5. TEKNİK GEREKSİNİMLER

### 5.1 Frontend Stack

**Seçilen Teknolojiler:**
- **HTML5:** Semantic markup
- **CSS3:** Modern styling (Flexbox, Grid, Custom Properties)
- **JavaScript (ES6+):** Vanilla JS (framework yok)
  
**Özel Kütüphaneler:**
- **SwiperJS:** Testimonial slider için
- **LightGallery.js:** Fotoğraf galerisi lightbox için
- **AOS (Animate On Scroll):** Scroll animasyonları için

**Neden Bu Stack?**  
Müşteri talebi: "Sadece HTML, CSS ve JS". Framework kullanmadan modern, performanslı site mümkün. Build süreci yok, deployment basit.

---

### 5.2 Backend ve Otomasyon

**Form Gönderimi:**
- n8n
- Form data → Webhook → Otomasyon aracı → E-posta + Google Sheets kayıt

**Newsletter:**
- n8n
- E-posta toplama ve liste yönetimi

**Veritabanı:**
- SUPABASE

**Authentication:**
- ❌ Kapsam dışı (kullanıcı girişi yok)

---

### 5.3 Hosting & Deployment

**Platform:**
- Coolify 
- **Önerilen:** Vercel (ücretsiz, otomatik SSL, hızlı CDN)

**Domain:**
- havsan.cloud

**SSL Sertifikası:**
- Let's Encrypt (otomatik, ücretsiz)
- Cloudflare SSL (opsiyonel, ek güvenlik katmanı)

**CI/CD:**
- Git push → Otomatik deploy (Vercel/Netlify otomatik)
-  Git repository nerede? GitHub 

---

### 5.4 Performans Optimizasyonları

**Zorunlu Uygulamalar:**

- [x] **Image Optimization:**
  - WebP formatı (fallback: JPG/PNG)
  - Lazy loading (Intersection Observer API)
  - Responsive images (`srcset`, `sizes` attributes)
  
- [x] **CSS Optimization:**
  - Minification
  - Critical CSS (above-the-fold içeriği inline)
  
- [x] **JavaScript Optimization:**
  - Minification
  - Defer/Async loading
  - Code splitting (büyük kütüphaneler için)
  
- [x] **Caching:**
  - Browser caching (Cache-Control headers)
  - Service Worker (opsiyonel, offline destek için)

**Hedef Lighthouse Skorları:**
- Performance: > 90
- Accessibility: > 90
- Best Practices: > 90
- SEO: > 90

---

## 6. TASARIM VE UX GEREKSİNİMLERİ

### 6.1 Design System

**Renk Paleti:**

**Önerilen Palet (Mod A - Kurumsal):**
- Primary: #0066CC (Güven veren mavi)
- Secondary: #00A86B (Başarı yeşili)
- Accent: #FF6B35 (CTA turuncu)
- Neutral: #333333, #666666, #F5F5F5
- Background: #FFFFFF

**Önerilen Palet (Mod B - Eğitim):**
- Primary: #FF6B35 (Enerjik turuncu)
- Secondary: #00A86B (Büyüme yeşili)
- Accent: #FFD700 (Neşeli sarı)
- Neutral: #333333, #666666, #F5F5F5
- Background: #FFFFFF

**Tipografi:**
- **Headings:** Poppins (Google Fonts) - Bold, 600, 500
- **Body Text:** Inter (Google Fonts) - Regular, 400
- **Font Sizes:**
  - H1: 48px (desktop), 32px (mobile)
  - H2: 36px (desktop), 28px (mobile)
  - H3: 24px (desktop), 20px (mobile)
  - Body: 16px (desktop), 14px (mobile)
  - Small: 14px

**Spacing System:**
- Base unit: 8px
- Scale: 8px, 16px, 24px, 32px, 48px, 64px, 96px

**Border Radius:**
- Small (buttons): 8px
- Medium (cards): 12px
- Large (images): 16px

**Shadows:**
- Small: `0 2px 4px rgba(0,0,0,0.1)`
- Medium: `0 4px 12px rgba(0,0,0,0.1)`
- Large: `0 8px 24px rgba(0,0,0,0.15)`

---

### 6.2 Responsive Breakpoints

**Desktop:** ≥ 1280px  
**Laptop:** ≥ 1024px  
**Tablet:** ≥ 768px  
**Mobile:** < 768px

**Tasarım Öncelikleri:**
- Mobile-first approach (önce mobil tasarla, sonra genişlet)
- Touch-friendly (button minimum 44x44px)
- Hamburger menu (mobile'da)

---

### 6.3 Accessibility (WCAG 2.1 Level AA)

**Zorunlu Gereksinimler:**

- [x] **Keyboard Navigation:**
  - Tüm interaktif elementler `Tab` ile erişilebilir
  - Focus states görünür (outline)
  
- [x] **Color Contrast:**
  - Text: Minimum 4.5:1 (body text)
  - Headings: Minimum 3:1
  
- [x] **Alt Texts:**
  - Tüm görseller için açıklayıcı alt text
  
- [x] **ARIA Labels:**
  - Icon buttonlar için `aria-label`
  - Modal'lar için `aria-modal="true"`
  
- [x] **Form Labels:**
  - Tüm input'lar için `<label>` kullanımı
  
- [x] **Screen Reader Destek:**
  - Semantic HTML kullanımı
  - Skip to content link (header'da gizli)

---

### 6.4 Animation ve Interaksiyon

**Kullanıcı Deneyimi Kuralları:**

- [x] **Smooth Transitions:**
  - Sayfa scroll: Smooth behavior
  - Mod değişimi: Fade in/out (300ms)
  
- [x] **Hover States:**
  - Buttons: Scale(1.05) + shadow
  - Cards: Lift effect (translateY(-4px))
  
- [x] **Loading States:**
  - Form submit: Spinner animation
  - Image loading: Skeleton screen
  
- [x] **Scroll Animations:**
  - Fade in from bottom
  - Stagger effect (kartlar sırayla belirir)
  - Parallax (opsiyonel, hero background için)

**Performance Kuralı:**
- Animasyonlar 60fps'de çalışmalı
- `transform` ve `opacity` kullan (GPU-accelerated)
- `left`, `top`, `width`, `height` kullanma (reflow tetikler)

---

## 7. KAPSAM VE KISITLAMALAR

### 7.1 Kapsam İçinde

✅ İki modlu (A/B) dinamik içerik sistemi  
✅ Responsive tasarım (mobile, tablet, desktop)  
✅ İletişim formu (backend otomasyon ile)  
✅ Newsletter abonelik sistemi  
✅ Fotoğraf galerisi (lightbox)  
✅ Testimonial slider  
✅ Google Maps entegrasyonu  
✅ Sosyal medya linkleri  
✅ SEO optimizasyonu (meta tags, sitemap)  
✅ Performans optimizasyonu (lazy loading, minification)  
✅ Accessibility (WCAG 2.1 AA)  
✅ Sertifikasyon rozetleri gösterimi  
✅ Referans logo galerisi  

### 7.2 Kapsam Dışında

❌ E-ticaret fonksiyonları (sepet, ödeme)  
❌ Kullanıcı kayıt/giriş sistemi  
❌ Blog ve CMS entegrasyonu  
❌ Çok dilli destek (sadece Türkçe)  
❌ Canlı chat widget  
❌ Video hosting (YouTube embed kullanılacak)  
❌ Backend API geliştirme (form otomasyon hariç)  
❌ Dinamik içerik yönetimi (admin panel yok)  
❌ A/B testing altyapısı  
❌ Analytics dashboard (Google Analytics kullanılacak)  

### 7.3 Kısıtlamalar

**Bütçe:**
10.000 TL

**Zaman:**
2 gün

**Teknik:**
- Framework kullanılamaz (sadece HTML, CSS, JS)
- Backend geliştirme yok (otomasyon araçları kullanılacak)

**İçerik:**
- Fotoğraf ve testimonial içerikleri müşteri tarafından sağlanacak
- Referans logoları mevcut (klasörde var)

---

## 8. MILESTONE'LAR VE TARİH ÇİZELGESİ



**Önerilen Timeline (8 Haftalık):**

### Milestone 1: Tasarım ve UI Onayı
**Tarih:** Hafta 1-2  
**Deliverable:**
- Wireframe'ler (Figma/Stitch)
- UI tasarımları (her iki mod için)
- Renk paleti ve tipografi onayı
- **Onay:** Atıf Bey

### Milestone 2: Frontend Geliştirme - Phase 1
**Tarih:** Hafta 3-4  
**Deliverable:**
- Header ve navigasyon sistemi (mod switch)
- Mod A: Hero section + Birimlere özel faydalar
- Mod B: Eğitim felsefesi bölümü
- Responsive layout (mobile, tablet, desktop)

### Milestone 3: Frontend Geliştirme - Phase 2
**Tarih:** Hafta 5-6  
**Deliverable:**
- Mod A: Yazılım geliştirme + Trust signals bölümü
- Mod B: Galeri + Güvence bölümü
- İletişim formu (frontend)
- Footer ve newsletter

### Milestone 4: Backend Entegrasyon ve Optimizasyon
**Tarih:** Hafta 7  
**Deliverable:**
- Form otomasyon entegrasyonu (n8n/Zapier/Make)
- Newsletter entegrasyonu
- SEO optimizasyonu (meta tags, sitemap)
- Performans optimizasyonu (lazy loading, minification)

### Milestone 5: Test ve Canlıya Alma
**Tarih:** Hafta 8  
**Deliverable:**
- Cross-browser test (Chrome, Safari, Firefox, Edge)
- Mobile test (iOS, Android)
- Accessibility test (WAVE, Lighthouse)
- Performance test (Lighthouse > 90)
- Deployment (Vercel/Netlify)
- Domain bağlama ve SSL kurulumu

**Go-Live Date:** [❓ CLARIFICATION NEEDED]

---

## 9. CLARIFICATION NEEDED (MÜŞTERIDEN BEKLENEN BİLGİLER)

Projeye başlamadan önce aşağıdaki bilgilerin netleştirilmesi gerekiyor:

### 9.1 İçerik ve Medya
1. **Fotoğraf Arşivi:** Robotik kodlama eğitimi fotoğrafları sağlanacak mı? (Mod B galeri için)
2. **Testimonials:** Gerçek müşteri yorumları ve referans bilgileri var mı?
3. **İletişim Bilgileri:** Telefon numarası, e-posta adresi, tam adres nedir?
4. **Sosyal Medya:** YouTube, Instagram, LinkedIn hesap linkleri nelerdir?
5. **Google Rozet Görselleri:** Google Gemini Educator ve Workspace Partner rozet görselleri sağlanacak mı?

### 9.2 Teknik Altyapı
1. **Otomasyon Aracı:** Form gönderimi için n8n / Zapier / Make'den hangisi kullanılacak?
2. **Newsletter:** E-posta toplama için hangi servis kullanılacak? (MailChimp / SendGrid / n8n)
3. **Hosting:** Coolify / Vercel / Netlify'dan hangisi tercih ediliyor?
4. **Domain:** Domain adı nedir? (örn: havsangroup.com)
5. **Git Repository:** GitHub / GitLab'da repo oluşturulacak mı?

### 9.3 Tasarım
1. **Marka Renkleri:** HAVSAN'ın resmi renk paleti var mı? (logo renkleri)
2. **Logo Dosyaları:** Yüksek çözünürlükte (SVG/PNG) logo dosyaları sağlanacak mı?
3. **Referans Siteler:** Beğenilen örnek web siteleri var mı?

### 9.4 Timeline ve Bütçe
1. **Hedef Canlıya Alma Tarihi:** Proje ne zaman tamamlanmalı?
2. **Milestone Onay Süreci:** Her milestone'da Atıf Bey'den onay mı alınacak?
3. **Bütçe:** Proje bütçesi nedir? (hosting, domain, otomasyon araçları maliyetleri için)

---

## 10. BAŞARI ÖLÇÜTLERİ (POST-LAUNCH)

Proje canlıya alındıktan sonra aşağıdaki metrikler izlenecek:

### 10.1 İlk 30 Gün
- [ ] Lighthouse Performance Score: > 90
- [ ] Contact Form Submissions: Minimum 15
- [ ] Newsletter Subscriptions: Minimum 30
- [ ] Bounce Rate: < %45
- [ ] Average Session Duration: > 1.5 dakika

### 10.2 İlk 90 Gün
- [ ] Organic Search Traffic: 500+ ziyaret
- [ ] Mod A Conversion Rate: %5+
- [ ] Mod B Conversion Rate: %3+
- [ ] Mobile Traffic: %60+ (mobil kullanıcı baskın)
- [ ] Referral Traffic: Sosyal medyadan %20+ trafik

### 10.3 Sürekli İyileştirme
- Google Analytics entegrasyonu (kullanıcı davranış analizi)
- Heatmap analizi (Hotjar / Microsoft Clarity)
- A/B testing (CTA buton metinleri, renkleri)
- SEO ranking takibi (Google Search Console)

---

## 11. PROJE RİSKLERİ VE AZALTMA STRATEJİLERİ

### Risk 1: İçerik Eksikliği (Fotoğraf, Testimonial)
**Etki:** Yüksek  
**Olasılık:** Orta  
**Azaltma:**
- Placeholder görseller kullan (Unsplash, Pexels)
- Testimonial'lar için generic örnek metinler hazırla
- Müşteriyle 2 haftalık içerik teslim süresi kararlaştır

### Risk 2: Otomasyon Aracı Seçimi Gecikmesi
**Etki:** Orta  
**Olasılık:** Yüksek  
**Azaltma:**
- Form'u önce frontend'de hazırla (submit dummy endpoint'e gitsin)
- Müşteriye 3 seçenek sun (n8n, Zapier, Make) + maliyet karşılaştırması
- Otomasyon entegrasyonunu son milestone'a bırak

### Risk 3: Scope Creep (Kapsam Genişlemesi)
**Etki:** Yüksek  
**Olasılık:** Orta  
**Azaltma:**
- PRD'yi müşteriyle birlikte gözden geçir ve imzalat
- Yeni istekleri "Phase 2" olarak not et
- Change request prosedürü belirle (ek süre/bütçe)

### Risk 4: Performans Sorunları (Fotoğraf Galerisi)
**Etki:** Orta  
**Olasılık:** Düşük  
**Azaltma:**
- Lazy loading uygula (Intersection Observer)
- WebP formatı + fallback kullan
- Lighthouse testlerini her milestone'da çalıştır

---

## 12. DESTEK VE BAKIM (POST-LAUNCH)

[❓ CLARIFICATION NEEDED: Proje teslim sonrası bakım desteği kapsama dahil mi?]

**Önerilen Destek Paketi:**

### Bronze Paket (İlk 3 Ay Ücretsiz)
- Bug fix (kritik hatalar)
- İçerik güncellemeleri (metin, fotoğraf değişimi)
- Hosting ve domain yenileme desteği

### Silver Paket (Opsiyonel)
- Aylık performans raporu (Analytics)
- SEO izleme ve optimizasyon önerileri
- Yeni özellik geliştirme danışmanlığı

### Gold Paket (Opsiyonel)
- Aktif A/B testing yönetimi
- Aylık içerik stratejisi danışmanlığı
- Sosyal medya entegrasyonu geliştirme

---

## 13. SONUÇ VE ONAY

Bu PRD, HAVSAN Group web sitesinin tüm fonksiyonel ve teknik gereksinimlerini kapsamaktadır. Dokümandaki **[❓ CLARIFICATION NEEDED]** işaretli maddeler müşteri ile netleştirilmeli ve PRD güncellenmelidir.

**Onay Süreci:**
1. Atıf Bey PRD'yi inceler
2. Clarification sorularını cevaplar
3. Tasarım önerileri (renk paleti, tipografi) onaylar
4. Timeline ve milestone'ları onaylar
5. İmzalı PRD ile geliştirme başlar

---

**Hazırlayan:** [Kadir - Product Manager & Technical Writer]  
**Tarih:** 29 Kasım 2025  
**Versiyon:** 1.0  
**Onay Bekleniyor:** Atıf Bey (HAVSAN Group)

---

**EK NOTLAR:**

- Bu PRD, proje boyunca "Single Source of Truth" (tek gerçek kaynağı) olarak kullanılacaktır.
- Herhangi bir değişiklik, versiyon numarası artırılarak dokümana eklenecektir.
- Tüm paydaşlar (geliştirici, tasarımcı, müşteri) bu dokümanı referans alacaktır.
- Geliştirme sırasında ortaya çıkan belirsizlikler, bu dokümana "Addendum" (ek) olarak eklenecektir.

**İletişim:**  
Proje ile ilgili sorular için: [❓ CLARIFICATION NEEDED: İletişim kanalı - E-posta / Slack / WhatsApp?]
