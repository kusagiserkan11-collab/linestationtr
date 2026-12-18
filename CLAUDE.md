# Linestation – ortak çalışma notu (tüm Claude oturumları için)

Bu depo **linestationtr.com** sitesinin tek kaynağıdır (GitHub Pages, `main` dalı, kök dizin).
Telefon, web ve masaüstü oturumları AYNI depoyu kullanır; ayrı kopya/taslak oluşturmayın.

## Kurallar
1. Değişiklik yapmadan önce her zaman `git pull` (veya `git fetch` + rebase) yapın.
2. Canlı site `index.html` + `logo.png` dosyalarıdır. **Bunları yeniden yazıp taslak/placeholder içerikle değiştirmeyin.** Düzeltme gerekiyorsa mevcut dosyayı düzenleyin.
3. `CNAME` (linestationtr.com), `robots.txt`, `sitemap.xml` dosyalarına dokunmayın (sitemap'e `changefreq` eklenmesi serbest).
4. Sahte telefon, sahte fiyat, uydurma yorum/adres koymayın. Gerçek bilgiler aşağıda.
5. Aynı anda tek oturum çalışsın; başka oturum yeni değişiklik yaptıysa önce onu alın.

## Gerçek işletme bilgileri
- Marka: Linestation – İstanbul PS5 kiralama, **sadece eve teslimat** (İstanbul geneli, 7/24, "2 saatte kapınızda").
- Telefon / WhatsApp: 0530 321 01 59 (wa.me/905303210159). Instagram: linestationtr.
- Fiyatlar (KDV dahil, teslimat dahil, depozito yok): 1 gün 2.000 ₺ · 2 gün 2.800 ₺ · 3 gün 3.500 ₺ · 5 gün 4.900 ₺ · 7 gün 6.500 ₺ · 10 gün 8.000 ₺ · 15 gün 10.500 ₺ · 30 gün 15.000 ₺.
- Paket: PS5 + 2 DualSense kol + seçilen oyunlar.
- Belgeler (kimlik ön yüzü + e-Devlet ikametgâh PDF) rezervasyon (randevu) sırasında alınır.
- Kurucu: Serkan Kuşağı.
- Google işletme profilinde adres gizli; sitede açık adres yazılmaz.

## Güncel durum (18 Aralık 2026, 22:15)
- Site yayında: https://linestationtr.com (GitHub Pages, `main` / kök). Alan adı Natro'da; DNS GitHub'a bağlı (apex A: 185.199.108/109/110/111.153, `www` CNAME → `kusagiserkan11-collab.github.io`). Natro DNS ve mail kayıtlarına dokunmayın.
- HTTPS aktif: GitHub Pages'te "DNS check successful" ve "Enforce HTTPS" işaretli. Pages ayarlarına, custom domain'e (CNAME) ve Natro'ya dokunmayın; alan adı silinip yeniden eklenirse sertifika baştan üretilir ve site bir süre uyarı verir.
- Instagram bio linki artık `https://linestationtr.com` olarak değiştirilebilir.
- Google Search Console (linestation912@gmail.com hesabı): `https://linestationtr.com/` mülkü doğrulandı, `sitemap.xml` gönderildi (18 Aralık 2026). Doğrulama `index.html` içindeki `<meta name="google-site-verification" ...>` etiketiyle yapıldı; **bu etiketi silmeyin**, `index.html` düzenlenirken korunsun.
- Telefon oturumu: yalnızca `git pull` sonrası ve kullanıcı isterse site içeriğini düzenlesin; taslak/placeholder sayfa yüklemesin.
