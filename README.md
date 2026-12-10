# Saha Pusulası

Modern koyu temalı futbol ve spor bilgi platformu başlangıç projesi.

## Gereksinimler
- Node.js 18 veya üzeri
- npm

## Kurulum
```bash
npm install
npm run dev
```
Tarayıcıda Vite tarafından verilen yerel adresi açın (genellikle http://localhost:5173).

## Üretim derlemesi
```bash
npm run build
npm run preview
```

## Mevcut özellikler
- Responsive koyu tema arayüzü
- Ana sayfa ve haber kartları
- Haber arama ve kategori filtreleme
- Futbol bilgi bankası
- Demo içerik yönetimi (localStorage üzerinden ekleme/silme)
- Hakkımızda, iletişim, gizlilik ve çerez sayfaları
- API bağlantısı olmadan sahte canlı skor göstermeyen skor/fikstür/puan durumu ekranları

## Yayına almadan önce
Bu proje bir ön yüz başlangıç sürümüdür; üretim ortamına doğrudan yüklenmeye hazır tam bir haber portalı değildir.

1. Yönetim panelini gerçek sunucu tarafı kimlik doğrulama ile koruyun. Mevcut admin ekranı demo amaçlıdır ve şifre koruması yoktur.
2. Haberleri kalıcı veritabanına taşıyın (ör. Supabase/PostgreSQL).
3. Lisanslı bir futbol veri sağlayıcısı bağlayın. API anahtarlarını yalnızca sunucu tarafında saklayın.
4. E-posta aboneliği için güvenli bir servis bağlayın.
5. Gerçek reklam ağı ve çerez izin yönetimi entegrasyonunu tamamlayın.
6. Örnek iletişim adresini ve politika metinlerini gerçek işletme bilgilerinize göre güncelleyin.
7. İçeriklerde telif ve kaynak gösterme kurallarına uyun.

Görseller Unsplash üzerinden örnek amaçlı yüklenir. Üretim öncesi kullanım haklarını ve görsel sürekliliğini kontrol edin.
