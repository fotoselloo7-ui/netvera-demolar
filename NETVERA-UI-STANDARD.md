# NetVera UI / UX standardı

## Zorunlu CTA ve ikon kuralları
- Tüm CTA metinleri tek satır: white-space: nowrap. Kısa sektör ifadeleri: WhatsApp, Ara, Randevu, İlk Ders, Fiyat Al, Menü, Hizmetler, Paketler, Dersler, Projeler, İletişim, Instagram. Gereksiz “bilgi al”, “hakkında sor”, “ile ulaş”, “ön izlemesi” yok.
- CTA ikon ve metni yatay merkezli, 42 px masaüstü, 40 px mobil yükseklik; header 40/38 px. Aynı sıradaki butonlar eşit yükseklikte, mobilde taşmadan yan yana. En dar ekranda uygun font/padding ayarla, metin satır kırmasın.
- Tutarlı Lucide tarzı yerel inline SVG, 24×24 viewBox, 1.75 stroke, yuvarlak birleşim ve çizgi uçları. Mobil 18 px, masaüstü 20 px. Menü, aç/kapat, oklar, slider, iletişim ve kartlar vektör olmalı; emoji veya metin sembolleri kullanılmaz. WhatsApp marka simgesi vektör olarak korunur. Harici ikon CDN zorunlu değil.
- Numaralı adım kartları: numara sol üst, başlık aynı satırda sağ üst köşeye hizalı; açıklama aşağıda. İki kolon korunur.
- Önceki standartlar: marka özel tüm sayfa tasarımı; mobil dahil görsel üstünde dengeli hero başlığı; görselli hizmet ve blog kartları her ekranda 2 kolon; işlevsel kamuya açık iletişim; mobil test ve görsel kalite kontrolü.
- Canlı yayın ve gerçek tarayıcı testleri doğrulanmadan kusursuz veya müşteriye hazır olarak raporlama.

## v7 — Kolon, kompakt buton ve slider standardı (önceki ölçüleri günceller)
- Hizmet/blog/adım kartları her ekranda eşit genişlikte iki kolon; grid-auto-rows:1fr, aynı grupta eşit kart boyu ve fotoğraf oranı. Kartlar farklı üst marjla kaydırılmaz. Masaüstü fotoğraf 4:3, mobil 1:1; marka köşe stilleri korunur.
- Bölüm kenar boşlukları mobilde 18px (360px ve altında 13px), kart aralığı 12px (dar ekranda 10px). Feature görsel ve metin blokları aynı genişlik, masaüstü eşit iki kolon, mobil alt alta; görsel 4:3, metin iç boşluğu 20px 18px. Tam genişlikte tasarlanmış hero istisnadır.
- Önceki 48px CTA standardı yerine: masaüstü 42px, mobil 40px; header 40/38px. Dikey padding 0, yatay 12–15px, mobil 12px yazı, ikon 16–18px, tek satır. Aynı sıradaki butonlar eşit boyda. Menü gibi ikon kontrolleri 44px dokunma hedefini korur. Marka renk ve köşe stilleri korunur.
- Hero içinde prev/next/play/pause/sayaç kontrol grubu görünmez, HTML ve bağımlı JS kaldırılır. Otomatik geçiş kapalı; dokunmatik swipe ve odaklanmış hero üzerinde klavye oklarıyla manuel geçiş korunur. WebGL desteklenen masaüstünde korunur. İçerik fotoğrafın üzerinde kalır; alt boşluk azaltılır.
- Sabit iletişim simgesi masaüstünde 46px, mobilde 44px; sayfa içeriğini gereksiz kapatmaz. Gerçek mobil ekran kontrolü yapılmadan görsel doğrulama iddia edilmez.
