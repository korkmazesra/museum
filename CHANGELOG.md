# Şeh'r-i Müze - Sürüm Notları (Version History)

Bu dosya, projedeki `.html` yedek dosyalarına (`il_1.html`, `il_2.html`, `il.html`) dayanarak hazırlanan geliştirme ve versiyon takip listesidir.

---

## [v6.4.0] - Admin Paneli HTML Render Düzeltmeleri
**Dosya Karşılığı:** `il.html` (Mevcut, en güncel sürüm)  
**Tarih:** 06.03.2026

### 🐛 Hata Giderici (Bugfixes)
- **Admin Tabloları Ham `< tr >` Sorunu Giderildi:** `renderUsersTable`, `renderAdminMuseums`, `renderCapacityTable`, `initAdminPanels` fonksiyonlarındaki template literal'lerde `< tr >`, `< /tr >`, `< option >` gibi boşluklu HTML etiketleri düzeltildi. Tarayıcı artık bunları düzgün render ediyor.
- **Son Hareketler ve Loglar Boş Görünüyordu:** Firebase verisi yüklendikten sonra `renderAdminRecentLogs()` ve `renderSystemLogs()` çağrılmıyordu. `DOMContentLoaded` sonuna bu çağrılar eklenerek Firestore'dan gelen loglar görünür hale getirildi.
- **Şehir Seçimi Dropdown Düzeltildi:** `initAdminPanels` içindeki `< option >` etiketi de temizlendi.

---

## [v6.3.0] - Gemini AI Entegrasyonu ve UI Düzeltmeleri
**Dosya Karşılığı:** `il.html`  
**Tarih:** 06.03.2026

### 🚀 Yeni Özellikler
- **Gemini AI Sohbet Entegrasyonu:** Sağ alt köşedeki FAB asistan butonu Google Gemini 2.0 Flash Lite API'sine bağlandı. 12 farklı konu için anlık hazır cevap (preset) mevcut; diğer sorular Gemini'ye iletiliyor.
- **TR/EN Dil Desteği Düzeltildi:** `toggleLanguage()` fonksiyonu yeniden yazılarak `NAV_MAP` tabanlı metin tarama yaklaşımına geçildi. TR ve EN arası geçiş artık hatasız çalışıyor.

### 🎨 Arayüz ve Kullanıcı Deneyimi (UI/UX)
- **Toast Bildirim Konumu:** `.toast` CSS sınıfı `bottom: 24px` yerine `top: 80px` konumuna taşındı. Bildirimler artık sağ üstte, navbar altında görünüyor.
- **Yapay Zeka Sohbet Bot Geliştirildi:** Yazma animasyonu (dönen ikon + "Yanıtlanıyor...") eklendi. Hazır cevaplar 600ms, AI cevapları Gemini API'dan alınıyor.

### 🐛 Hata Giderici (Bugfixes)
- **renderSystemLogs HTML Tag Hatası:** Template literal'deki boşluklu HTML etiketleri (`< div >`) düzeltildi.

---

## [v6.1.0] - Gelişmiş Loglama, Bilet Tasarımı, AI Asistan ve Haritalar
**Dosya Karşılığı:** `il.html`

### 🚀 Yeni Özellikler
- **Dinamik Google Haritalar (Maps):** Müze detay paneline dinamik Google Maps iframe haritası entegre edildi.
- **Canlı AI Asistan Rehberi:** Sağ alt köşedeki FAB butonuna tıklandığında "Şeh'r-i Müze Rehberi" sohbet arayüzü açılıyor.

### 🎨 Görsel Düzeltmeler ve Optimizasyonlar
- **Skeuomorphic Bilet Tasarımı:** "Biletlerim" menüsündeki biletler gerçek bilet estetiğine kavuşturuldu.
- **Admin Sistem Logları (Sayfalama ve Filtre):** Loglar 20 kayıt/sayfa olarak sayfalandırıldı, log tipine göre dropdown filtresi eklendi.

---

## [v1.2.0] - Gelişmiş Navigasyon ve Profil Optimizasyonu
**Dosya Karşılığı:** `il.html`

### 🎨 Arayüz ve Kullanıcı Deneyimi (UI/UX)
- **Kullanıcı Paneli Admin Yönlendirmesi:** Kullanıcı arayüzündeyken "YÖNETİCİ" avatarına tıklanıldığında Admin Paneline geçilebiliyor.
- **Admin Profil Formu Otomatik Dolumu:** Form alanlarının boş gelmesi sorunu giderildi.

---

## [v1.1.0] - Oturum ve Arayüz Düzenlemeleri
**Dosya Karşılığı:** `il_2.html`

### 🚀 Yeni Özellikler
- **Kalıcı Oturum (Persistent Login):** `localStorage` sayesinde site yenilense dahi son hesap otomatik açılıyor.
- **Admin'den Ana Sayfaya Geçiş:** Admin Paneline "⬅ Ana Sayfa" butonu eklendi.

### 🐛 Hata Giderici (Bugfixes)
- Navbar hizalama hatası, Biletlerim menüsü gizlilik ayarı, logo kayma sorunu, log tarihi eksikliği düzeltildi.

---

## [v1.0.0] - Temel Sistem (İlk Sürüm)
**Dosya Karşılığı:** `il_1.html`

### 🚀 Temel Özellikler
- Kullanıcı ve Admin giriş sistemi
- Müze listeleme ve detay modal
- Temel bilet ve randevu sistemi
- Firebase Firestore entegrasyonu
