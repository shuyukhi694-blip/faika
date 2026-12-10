# Faika Usanmaz Aile Danışmanlığı – Web Sitesi

Bu klasör, faikausanmazberatung.com için hazırlanmış sitenin tamamıdır.
Ek bir program veya derleme adımı gerekmez; dosyalar olduğu gibi yayınlanır.

**Önemli:** Klasörün İÇİNDEKİ dosyaları deponun en üst seviyesine yükleyin
(`index.html` deponun ana dizininde olmalı, bir alt klasörde değil).

## Dosyalar

| Dosya / klasör | İçerik |
|---|---|
| `index.html` | Sitenin tamamı. Logo ve tüm fotoğraflar dosyanın içine gömülüdür, ayrı resim klasörü gerekmez. |
| `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `favicon-48x48.png` | Tarayıcı sekmesi simgesi |
| `apple-touch-icon.png` | iPhone/iPad ana ekran simgesi |
| `android-chrome-192x192.png`, `android-chrome-512x512.png`, `site.webmanifest` | Android ana ekran simgesi |
| `og-image.jpg` | WhatsApp, Instagram vb. üzerinden paylaşıldığında görünen önizleme resmi |
| `fonts/` | Yazı tipleri (DSGVO gereği sitenin kendi sunucusundan yüklenir) |
| `js/yazilar.js` | "Yazılar" bölümündeki yazılar – yeni yazı buraya eklenir |
| `CNAME` | GitHub Pages için alan adı |
| `.nojekyll` | GitHub Pages'in dosyaları olduğu gibi yayınlaması için (gizli dosya, yüklemeyi unutmayın) |

## Yayından ÖNCE

### 1. İki yazı tipini ekleyin
1. https://fonts.google.com/specimen/Cormorant+Garamond → Get font → Download all
2. https://fonts.google.com/specimen/Raleway → Get font → Download all
3. Zip'lerin içinden şu dosyaları yeniden adlandırıp `fonts/` klasörüne koyun:
   - `CormorantGaramond-VariableFont_wght.ttf` → `fonts/CormorantGaramond-Variable.ttf`
   - `Raleway-VariableFont_wght.ttf` → `fonts/Raleway-Variable.ttf`

### 2. Datenschutz: hosting firmasını ekleyin
`index.html` içinde `const LEGAL` → Datenschutz metni, madde 3 ("externer Hosting-Anbieter"):
- GitHub Pages: GitHub, Inc., 88 Colin P. Kelly Jr. Street, San Francisco, CA 94107, USA
- Vercel: Vercel Inc., 440 N Barranca Ave #4133, Covina, CA 91723, USA

Impressum ve Datenschutz metinleri taslaktır; yayından önce hukuki kontrol önerilir.

## Yayınlama

### GitHub Pages
1. Depoya bu klasördeki tüm dosyaları yükleyin (`.nojekyll` dahil).
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. DNS: `A` kayıtları `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `CNAME` kaydı `www` → `<kullanıcı-adı>.github.io`
4. Settings → Pages → Enforce HTTPS.

### Vercel
1. Dosyaları bir GitHub deposuna yükleyin.
2. vercel.com → Add New → Project → depoyu seçin → Framework: Other → Deploy.
3. Settings → Domains → `faikausanmazberatung.com` ekleyin, gösterilen DNS kayıtlarını girin.
4. Vercel'de `CNAME` dosyası gerekmez.

## Yeni yazı ekleme
GitHub'da `js/yazilar.js` → kalem simgesi (Edit) → dosyanın başındaki örneğe göre yeni blok ekleyin → Commit changes.

## İletişim bilgileri (sitede)
Telefon/WhatsApp: 0157 855 14 195 · E-posta: faikausanmaz@gmail.com · Adres: Korzerter Straße 24, 42349 Wuppertal · Instagram: @faika_usanmaz_ailedansmanligi
