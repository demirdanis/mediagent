# 💊 MediKids - AI Destekli İlaç Takip Uygulaması

## 📋 Proje Özeti

MediKids, çocuklar ve aile bireyleri için geliştirilmiş yapay zeka destekli akıllı ilaç takip ve organizasyon uygulamasıdır. Uygulama, ilaç fotoğraflarından otomatik prospektüs tarama, kişiye özel dozaj hesaplama, yemek saatleriyle entegre planlama ve ilaç etkileşim kontrolü gibi özellikleriyle ebeveynlere çocuklarının ilaç tedavilerini güvenli ve organize bir şekilde yönetme imkanı sunar.

## 🎯 Proje Amacı

Sürekli hasta olan çocukların ilaç tedavilerini takip eden ebeveynlerin işini kolaylaştırmak ve ilaç kullanımında hata riskini minimize etmek.  Özellikle: 

- Doğru dozaj hesaplama
- Doğru zamanlama (yemek saatleri, ilaç aralıkları)
- İlaç etkileşimlerini önleme
- Unutmayı engelleyen akıllı hatırlatma sistemi

## 🚀 Temel Özellikler

### 1. 👤 Kişi Yönetimi
- Birden fazla aile bireyi profili oluşturma
- Kişiye özel bilgiler: 
  - Yaş
  - Kilo
  - Boy
  - Alerjiler
  - Kronik hastalıklar
  - Mevcut ilaçlar

### 2. 📸 AI Destekli İlaç Girişi

#### A. Fotoğrafla İlaç Tanıma
- İlaç kutusunun/prospektüsünün fotoğrafını çekme
- OCR teknolojisi ile metin tanıma
- İlaç veritabanından otomatik eşleştirme
- Prospektüs bilgilerini otomatik çekme

#### B. Manuel İlaç Girişi
- İlaç adı
- Etken madde
- Form (şurup, tablet, damla vb.)
- Toplam süre/kutu sayısı

### 3. 🤖 AI Destekli Dozaj Önerileri

AI sistemi şu verileri analiz ederek öneride bulunur:

- **Kişi Bilgileri**: Yaş, kilo, sağlık durumu
- **İlaç Prospektüsü**: Önerilen dozaj aralıkları
- **Kullanım Talimatları**: Tok/aç karın, yemekten önce/sonra

**Örnek AI Önerisi:**
```
İlaç: Augmentin 400 mg/5ml Şurup
Kişi: 3 yaş, 14 kg
Öneri: 5 ml, günde 2 kez, 12 saat arayla
Kullanım: Tok karnına (yemekten 30 dk sonra)
Süre: 7 gün
```

### 4. 🍽️ Yemek Saatleri Entegrasyonu

- Kullanıcı yemek saatlerini sisteme girer: 
  - Kahvaltı:  08:00
  - Öğle yemeği: 13:00
  - Akşam yemeği: 19:00
  - Ara öğünler (opsiyonel)

- AI, ilaçları yemek saatlerine göre optimize eder
- Tok/aç karın gereksinimlerini otomatik planlar

### 5. 🔄 Akıllı İlaç Organizasyonu

#### İlaç Etkileşim Kontrolü
- Aynı anda alınmaması gereken ilaçları tespit eder
- Zaman aralığı önerir (örn: 2 saat arayla alınmalı)
- Etkileşim risklerini kullanıcıya bildirir

#### Otomatik Planlama
- Tüm ilaçları tek bir zaman çizelgesinde organize eder
- Çakışmaları engeller
- En optimal zamanlamayı önerir

**Örnek Günlük Plan:**
```
08:00 - Kahvaltı
08:30 - İlaç A (5 ml şurup)
10:00 - İlaç B (1 tablet)
13:00 - Öğle Yemeği
13:30 - İlaç C (3 damla)
19:00 - Akşam Yemeği
19:30 - İlaç A (5 ml şurup)
21:00 - İlaç D (vitamin)
```

### 6. ⏰ Akıllı Hatırlatma Sistemi

- Push notification ile ilaç zamanı bildirimleri
- Özelleştirilebilir alarm sesleri
- Snooze (ertele) özelliği
- İlaç alındı/atlandı işaretleme
- Eksik ilaç uyarıları

### 7. 📊 Takip ve Raporlama

- İlaç kullanım geçmişi
- Uyum oranları (compliance rate)
- Atlanan dozlar
- Grafik ve istatistikler
- PDF rapor oluşturma (doktora göstermek için)

### 8. ✅ Güvenlik ve Onay Mekanizması

- AI önerileri kullanıcıya önce gösterilir
- Manuel kontrol ve onay zorunluluğu
- "Doktor onayı alınmalıdır" uyarıları
- Kritik etkileşimlerde ek uyarılar
