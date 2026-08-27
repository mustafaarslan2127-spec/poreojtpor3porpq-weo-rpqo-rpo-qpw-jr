# KPSS Kişisel Koç — Kurulum ve Çalıştırma Talimatları

Bu belge, bilgisayar konusunda ileri seviye olmasan bile uygulamayı adım adım çalıştırabilmen için hazırlandı.

---

## 1. Node.js Gerekiyor mu?

**Evet.** Bu uygulama React ile yazıldı, çalıştırmak için Node.js kurulu olmalı. VS Code zorunlu değil ama önerilir (kodu görüntülemek/düzenlemek için).

### Node.js Kurulumu (Windows / Mac)

1. Tarayıcından **https://nodejs.org** adresine git.
2. **LTS** yazan yeşil butona tıklayıp indir (örn. "20.x.x LTS").
3. İndirilen dosyayı çalıştır, "Next / İleri" butonlarına basarak kurulumu tamamla (ayar değiştirmene gerek yok).
4. Kurulum bitince bilgisayarını yeniden başlatman iyi olur.

Kurulumu doğrulamak için:
- **Windows:** Başlat menüsünden "cmd" yaz, Komut İstemi'ni aç.
- **Mac:** Spotlight'tan (Cmd+Space) "Terminal" yaz, aç.

Açılan pencereye şunu yaz ve Enter'a bas:
```
node -v
```
Bir sürüm numarası görüyorsan (örn. `v20.11.0`), Node.js kurulmuş demektir.

---

## 2. VS Code Kurulumu (Önerilir, Zorunlu Değil)

1. **https://code.visualstudio.com** adresine git.
2. "Download" butonuna bas, indir ve kur (Next/İleri diyerek ilerle).
3. Kurulum bitince VS Code'u aç.

---

## 3. Proje Dosyalarını Aç

1. İndirdiğin `kpss-koc.zip` dosyasını bilgisayarında bir klasöre (örn. Masaüstü) çıkart (sağ tık → "Tümünü Ayıkla" / "Extract All").
2. VS Code'u aç → üst menüden **File / Dosya → Open Folder / Klasör Aç** → çıkarttığın `kpss-koc` klasörünü seç.

---

## 4. Terminali Aç ve Kurulum Komutlarını Çalıştır

1. VS Code içinde üst menüden **Terminal → New Terminal** (Yeni Terminal) seçeneğine tıkla. Ekranın altında siyah bir kutu açılacak.
2. Şu komutu yaz ve Enter'a bas (internet bağlantısı gerekir, gerekli kütüphaneleri indirir, ilk seferde 1-2 dakika sürebilir):
```
npm install
```
3. Kurulum bittikten sonra uygulamayı başlatmak için:
```
npm run dev
```
4. Terminalde şuna benzer bir satır göreceksin:
```
  Local:   http://localhost:5173/
```
5. Bu adresi **Ctrl tuşuna basılı tutarak tıkla** (veya tarayıcına kopyala-yapıştır yap). Uygulama tarayıcında açılacak.

---

## 5. Localhost Adresi Nedir?

`http://localhost:5173` — bu adres sadece **senin bilgisayarında** çalışır, internete açık değildir. Uygulama kapandığında (terminal kapatılınca) bu adres de çalışmaz hale gelir.

---

## 6. Uygulamayı Durdurma

Terminal penceresi açıkken klavyeden **Ctrl + C** tuşlarına bas. Uygulama durur. Tekrar başlatmak için yine `npm run dev` yazman yeterli.

---

## 7. Kodda Değişiklik Yaptıktan Sonra

Hiçbir şey yapmana gerek yok — `npm run dev` çalışırken dosyalarda yaptığın her değişiklik tarayıcıda **otomatik olarak** görünür (sayfayı yenilemene bile gerek kalmadan).

---

## 8. Hata Alırsan

- **"npm is not recognized" / "npm bulunamadı"** hatası: Node.js düzgün kurulmamış demektir. Bilgisayarını yeniden başlat, adım 1'i tekrar dene.
- **"npm install" sırasında hata:** İnternet bağlantını kontrol et, sonra tekrar `npm install` yaz.
- **Sayfa boş/beyaz açılıyor:** Tarayıcıda **F12** tuşuna basıp "Console" sekmesine bak, kırmızı hata mesajını kopyalayıp bana gönderebilirsin.
- **Port 5173 kullanımda hatası:** Başka bir `npm run dev` penceresi açık kalmış olabilir, tüm terminalleri kapatıp tek bir tane açarak tekrar dene.

---

## 9. Uygulamayı İnternete Yayınlama (Opsiyonel)

Uygulamayı sadece kendi bilgisayarında değil, telefonundan da internetten açmak istersen en kolay yol **Vercel** veya **Netlify** kullanmaktır (ikisi de ücretsizdir):

1. **https://vercel.com** adresine git, GitHub hesabınla (veya e-posta ile) ücretsiz üye ol.
2. Proje klasörünü bir GitHub deposuna yükle (VS Code'un sol tarafındaki "Source Control" ikonundan GitHub'a gönderebilirsin, veya `git` kuruluysa terminalden `git init`, `git add .`, `git commit -m "ilk yükleme"`, sonra GitHub'da yeni repo oluşturup bağlarsın).
3. Vercel'de "Add New Project" → GitHub deponu seç → "Deploy" butonuna bas.
4. Birkaç dakika sonra sana `https://senin-projen.vercel.app` gibi bir adres verecek — bu adres her yerden, her cihazdan açılır.

> Not: Bu adım tamamen opsiyoneldir. Kendi bilgisayarında `npm run dev` ile çalıştırman günlük kullanım için yeterlidir.

---

## 10. Verilerim Kayboluyor mu?

Hayır. Uygulama tüm verilerini (denemeler, konular, çalışma süreleri, hedefler) tarayıcının **localStorage**'ında saklar. Aynı tarayıcıda (Chrome, Edge vb.) tekrar `localhost:5173` adresini açtığında verilerin orada olur.

Yine de düzenli olarak **Ayarlar → JSON Dışa Aktar** ile yedek almanı öneririm — tarayıcı verilerini temizlersen (örn. "Geçmişi Temizle") localStorage verileri de silinir.

---

## Özet — Her Gün Uygulamayı Açmak İçin

1. VS Code'u aç.
2. `kpss-koc` klasörünü aç (daha önce açtıysan otomatik hatırlar).
3. Terminal aç → `npm run dev` yaz → Enter.
4. Açılan `http://localhost:5173` adresine tıkla.

Bu kadar! 🎯
