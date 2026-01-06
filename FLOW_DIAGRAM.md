# 🔄 MediKids - Sistem Akış Diyagramı

## 📌 Ana Sistem Akışı

```mermaid
graph TD
    A[Kullanıcı Girişi] --> B{Profil Var mı?}
    B -->|Hayır| C[Profil Oluştur]
    B -->|Evet| D[Ana Sayfa]
    C --> D
    D --> E{İşlem Seç}
    E --> F[Kişi Yönetimi]
    E --> G[İlaç Ekleme]
    E --> H[İlaç Planı Görüntüle]
    E --> I[Raporlar]
    E --> J[Ayarlar]
```

---

## 👤 Kişi Yönetimi Akışı

```mermaid
graph TD
    A[Kişi Yönetimi] --> B{İşlem Türü?}
    B --> C[Yeni Kişi Ekle]
    B --> D[Kişi Düzenle]
    B --> E[Kişi Sil]
    
    C --> F[Kişi Bilgilerini Gir]
    F --> G[Ad/Soyad]
    F --> H[Yaş]
    F --> I[Kilo]
    F --> J[Boy]
    F --> K[Alerjiler]
    F --> L[Kronik Hastalıklar]
    F --> M[Mevcut İlaçlar]
    
    G & H & I & J & K & L & M --> N[Kaydet]
    N --> O[Profil Oluşturuldu]
    
    D --> F
    E --> P[Onay İste]
    P --> Q{Emin misin?}
    Q -->|Evet| R[Kişi Silindi]
    Q -->|Hayır| A
```

---

## 💊 İlaç Ekleme Akışı

```mermaid
graph TD
    A[İlaç Ekleme] --> B{Giriş Yöntemi?}
    B --> C[Fotoğraf ile]
    B --> D[Manuel Giriş]
    
    C --> E[Kamera Aç]
    E --> F[İlaç Kutusu/Prospektüs Fotoğrafı Çek]
    F --> G[OCR İşleme]
    G --> H[Metin Tanıma]
    H --> I[İlaç Veritabanı Araması]
    I --> J{İlaç Bulundu?}
    J -->|Evet| K[Prospektüs Bilgilerini Çek]
    J -->|Hayır| L[Manuel Giriş Öner]
    
    D --> M[İlaç Bilgilerini Gir]
    L --> M
    M --> N[İlaç Adı]
    M --> O[Etken Madde]
    M --> P[Form: Şurup/Tablet/Damla]
    M --> Q[Kutu Sayısı/Süre]
    
    K --> R[Bilgileri Göster]
    N & O & P & Q --> R
    R --> S[Kullanıcı Kontrol/Düzenleme]
    S --> T[Onayla]
    T --> U[AI Dozaj Önerisi İste]
```

---

## 🤖 AI Dozaj Önerisi Akışı

```mermaid
graph TD
    A[AI Dozaj Önerisi] --> B[Veri Toplama]
    B --> C[Kişi Bilgileri]
    B --> D[İlaç Bilgileri]
    B --> E[Prospektüs Verileri]
    
    C --> F[Yaş, Kilo, Sağlık Durumu]
    D --> G[İlaç Formu, Etken Madde]
    E --> H[Dozaj Aralıkları, Kullanım Talimatları]
    
    F & G & H --> I[AI Analizi]
    I --> J[Dozaj Hesaplama]
    J --> K[Sıklık Belirleme]
    K --> L[Zamanlama Önerisi]
    L --> M[Kullanım Koşulları]
    M --> N[Tok/Aç Karın]
    M --> O[Yemekten Önce/Sonra]
    
    N & O --> P[AI Önerisi Oluştur]
    P --> Q[Öneriyi Kullanıcıya Göster]
    Q --> R{Kullanıcı Onayı?}
    R -->|Evet| S[İlaç Planına Ekle]
    R -->|Hayır| T[Manuel Düzenleme]
    T --> S
    S --> U[Yemek Saatleri Entegrasyonu]
```

---

## 🍽️ Yemek Saatleri Entegrasyonu

```mermaid
graph TD
    A[Yemek Saatleri] --> B{Tanımlı mı?}
    B -->|Hayır| C[Yemek Saatlerini Gir]
    B -->|Evet| D[Mevcut Saatleri Kullan]
    
    C --> E[Kahvaltı Saati]
    C --> F[Öğle Yemeği]
    C --> G[Akşam Yemeği]
    C --> H[Ara Öğünler]
    
    E & F & G & H --> I[Kaydet]
    I --> D
    
    D --> J[İlaç Gereksinimlerini Al]
    J --> K{Tok/Aç Karın?}
    K -->|Tok Karın| L[Yemekten 30 dk Sonra]
    K -->|Aç Karın| M[Yemekten 30 dk Önce]
    K -->|Farketmez| N[Uygun Zaman]
    
    L & M & N --> O[Zamanlama Optimizasyonu]
    O --> P[İlaç Etkileşim Kontrolü]
```

---

## 🔄 İlaç Etkileşim Kontrolü ve Organizasyon

```mermaid
graph TD
    A[İlaç Organizasyonu] --> B[Tüm İlaçları Listele]
    B --> C[Etkileşim Analizi]
    C --> D{Etkileşim Var mı?}
    D -->|Evet| E[Etkileşim Tespiti]
    E --> F[Risk Seviyesi Belirle]
    F --> G{Risk Seviyesi?}
    G -->|Yüksek| H[Kritik Uyarı]
    G -->|Orta| I[Zaman Aralığı Öner]
    G -->|Düşük| J[Bilgi Notu]
    
    H --> K[Doktor Onayı Gerekli]
    I --> L[2-4 Saat Ara Öner]
    J --> M[Devam Et]
    
    D -->|Hayır| N[Zamanlama Optimizasyonu]
    K & L & M --> N
    
    N --> O[Çakışmaları Engelle]
    O --> P[En Optimal Zamanları Bul]
    P --> Q[Günlük Plan Oluştur]
    Q --> R[Kullanıcıya Göster]
    R --> S{Onay?}
    S -->|Evet| T[Planı Kaydet]
    S -->|Hayır| U[Manuel Düzenleme]
    U --> T
    T --> V[Hatırlatıcılar Kur]
```

---

## ⏰ Hatırlatma Sistemi Akışı

```mermaid
graph TD
    A[Hatırlatma Sistemi] --> B[Planlı İlaç Zamanı]
    B --> C[15 Dakika Önce Ön Uyarı]
    C --> D[Zamanında Push Notification]
    D --> E[Bildirim Göster]
    E --> F{Kullanıcı Aksiyonu?}
    F -->|İlaç Alındı| G[Alındı Olarak İşaretle]
    F -->|Ertele| H[10 Dakika Snooze]
    F -->|Atla| I[Atlandı Olarak İşaretle]
    F -->|Cevap Yok| J[5 Dakika Sonra Tekrar Hatırlat]
    
    G --> K[Geçmişe Kaydet]
    H --> D
    I --> L[Atlanan Doz Kaydı]
    J --> D
    
    K & L --> M[İstatistikleri Güncelle]
    M --> N{Kalan İlaç Kontrolü}
    N -->|Az Kaldı| O[Stok Uyarısı]
    N -->|Yeterli| P[Devam Et]
```

---

## 📊 Takip ve Raporlama Akışı

```mermaid
graph TD
    A[Raporlama] --> B{Rapor Türü?}
    B --> C[Günlük Özet]
    B --> D[Haftalık Rapor]
    B --> E[Aylık Rapor]
    B --> F[Özel Tarih Aralığı]
    
    C & D & E & F --> G[Veri Toplama]
    G --> H[Alınan İlaçlar]
    G --> I[Atlanan Dozlar]
    G --> J[Uyum Oranı]
    G --> K[Yan Etkiler/Notlar]
    
    H & I & J & K --> L[İstatistik Hesaplama]
    L --> M[Grafik Oluşturma]
    M --> N[Compliance Rate]
    M --> O[Zaman Çizelgesi]
    M --> P[İlaç Bazlı Analiz]
    
    N & O & P --> Q[Rapor Göster]
    Q --> R{Export?}
    R -->|PDF| S[PDF Oluştur]
    R -->|Görüntüle| T[Ekranda Göster]
    
    S --> U[PDF Kaydet/Paylaş]
```

---

## 🔐 Güvenlik ve Onay Mekanizması

```mermaid
graph TD
    A[Güvenlik Kontrolü] --> B{İşlem Türü?}
    B --> C[AI Önerisi]
    B --> D[İlaç Etkileşimi]
    B --> E[Kritik Değişiklik]
    
    C --> F[Öneriyi Göster]
    F --> G[Uyarı: Tavsiye Niteliğindedir]
    G --> H{Kullanıcı Onayı}
    H -->|Evet| I[Uygula]
    H -->|Hayır| J[Reddet/Düzenle]
    
    D --> K{Risk Seviyesi?}
    K -->|Yüksek| L[UYARI: Doktor Onayı Gerekli]
    K -->|Orta| M[DİKKAT: Zaman Aralığı Önemli]
    K -->|Düşük| N[BİLGİ: Etkileşim Notu]
    
    L --> O{Doktor Onayı Var mı?}
    O -->|Evet| I
    O -->|Hayır| P[İşlemi Engelle]
    
    M & N --> H
    
    E --> Q[Kritik İşlem Uyarısı]
    Q --> R[İki Aşamalı Onay]
    R --> S{Onay 1?}
    S -->|Evet| T{Onay 2?}
    S -->|Hayır| P
    T -->|Evet| I
    T -->|Hayır| P
    
    I --> U[İşlem Logla]
    P --> V[İşlem Reddedildi]
```

---

## 🎯 Genel Kullanıcı Deneyimi Akışı

```mermaid
graph TD
    A[Uygulama Başlat] --> B[Giriş Ekranı]
    B --> C[Ana Sayfa/Dashboard]
    C --> D[Bugünün Planı]
    D --> E[Yaklaşan İlaç: 5]
    D --> F[Alınan İlaç: 3]
    D --> G[Kalan İlaç: 2]
    
    C --> H[Hızlı Erişim Menüsü]
    H --> I[İlaç Ekle]
    H --> J[Kişi Ekle]
    H --> K[Planı Görüntüle]
    H --> L[Hatırlatıcı Ayarları]
    
    C --> M[Bildirim Geldi]
    M --> N[İlaç Zamanı]
    N --> O[Alındı/Atla/Ertele]
    
    C --> P[Alt Menü]
    P --> Q[Ana Sayfa]
    P --> R[İlaçlar]
    P --> S[Kişiler]
    P --> T[Raporlar]
    P --> U[Ayarlar]
```

---

## 📱 Ekran Yapısı ve Navigasyon

```
┌─────────────────────────────────────┐
│         MediKids Ana Sayfa          │
├─────────────────────────────────────┤
│                                     │
│   [Bugünün Planı]                   │
│   ┌───────────────────────────┐     │
│   │ 08:30 - İlaç A (Bekliyor) │     │
│   │ 10:00 - İlaç B (Alındı ✓) │     │
│   │ 13:30 - İlaç C (Yaklaşıyor)│    │
│   └───────────────────────────┘     │
│                                     │
│   [Hızlı İşlemler]                  │
│   [➕ İlaç Ekle] [👤 Kişi Ekle]     │
│                                     │
│   [Kişiler]                         │
│   👶 Ali (3 İlaç) 👧 Ayşe (2 İlaç)  │
│                                     │
├─────────────────────────────────────┤
│ [🏠] [💊] [👥] [📊] [⚙️]           │
└─────────────────────────────────────┘
```

---

## 🔄 Veri Akışı Mimarisi

```mermaid
graph LR
    A[Kullanıcı Arayüzü] --> B[İş Mantığı Katmanı]
    B --> C[AI/ML Servisi]
    B --> D[Veritabanı]
    B --> E[Bildirim Servisi]
    B --> F[OCR Servisi]
    
    C --> G[Dozaj Hesaplama]
    C --> H[Etkileşim Kontrolü]
    C --> I[Zamanlama Optimizasyonu]
    
    D --> J[Kullanıcı Verileri]
    D --> K[İlaç Verileri]
    D --> L[Plan Verileri]
    D --> M[Geçmiş/Log]
    
    F --> N[Google Vision API]
    F --> O[Tesseract OCR]
    
    E --> P[Push Notification]
    E --> Q[Alarm Manager]
```

---

## 📝 Notlar ve Açıklamalar

### Kritik Noktalar:
1. **Güvenlik**: Her AI önerisi kullanıcı onayına tabidir
2. **Doktor Onayı**: Kritik etkileşimlerde doktor onayı zorunludur
3. **Veri Mahremiyeti**: Sağlık verileri güvenli şekilde saklanır
4. **Offline Çalışma**: Temel özellikler offline kullanılabilir olmalı
5. **Yedekleme**: Düzenli veri yedekleme sistemi

### Teknoloji Stack Önerileri:
- **Frontend**: React Native / Flutter
- **Backend**: Node.js / Python (FastAPI)
- **AI/ML**: TensorFlow / PyTorch
- **OCR**: Google Vision API / Tesseract
- **Database**: PostgreSQL / MongoDB
- **Notification**: Firebase Cloud Messaging
- **Cloud**: AWS / Google Cloud

### Gelecek Özellikler:
- 🏥 Doktor entegrasyonu
- 💳 Reçete fotoğrafı ile direkt eczane siparişi
- 🌡️ Semptom takibi entegrasyonu
- 👨‍👩‍👧‍👦 Aile hesabı ve paylaşım
- 🌍 Çoklu dil desteği
- ⌚ Akıllı saat entegrasyonu
