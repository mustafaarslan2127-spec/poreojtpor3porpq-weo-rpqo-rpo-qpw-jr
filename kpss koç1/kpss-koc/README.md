# KPSS Kişisel Koç

Ortaöğretim KPSS'ye hazırlanan öğrenciler için kişisel çalışma takip, analiz ve öneri uygulaması.

Kurulum ve çalıştırma talimatları için **KURULUM.md** dosyasına bakın (Türkçe, adım adım).

## Hızlı Başlangıç

```bash
npm install
npm run dev
```

Sonra tarayıcında `http://localhost:5173` adresini aç.

## Özellikler

- Canlı KPSS geri sayımı (gün/saat/dakika/saniye)
- Ders ve konu bazlı ilerleme takibi (doğru/yanlış/boş, başarı yüzdesi, durum)
- Deneme (mock exam) kayıt sistemi ve otomatik net hesaplama
- Ders bazlı ve toplam net grafiği
- Öncelik algoritması ile otomatik "eksik konu" tespiti
- "Bugün Ne Çalışmalıyım?" akıllı öneri sistemi
- Pomodoro zamanlayıcı (25/5, 50/10, özel)
- Günlük çalışma planı ve görev takibi
- Takvim görünümü (çalışılan günler, deneme günleri)
- Detaylı istatistikler sayfası
- Hedef takibi (puan/net)
- KPSS Hazırlık Skoru (0-100)
- Karanlık/Aydınlık mod
- Veri dışa/içe aktarma (JSON/CSV)
- Tüm veriler tarayıcıda (localStorage) saklanır, sunucuya hiçbir veri gönderilmez

## Teknolojiler

React 18, Vite, Tailwind CSS, Recharts, Lucide Icons.
