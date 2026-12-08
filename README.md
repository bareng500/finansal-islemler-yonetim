# Finansal İşlemler Yönetim Uygulaması

Tarayıcıda çalışan, tek sayfalık finansal takvim / nakit akışı takip arayüzü.

## Özellikler

- Haftalık finansal takvim ve günlük özet
- Nakit gelen / nakit giden kayıtları
- Çek alacak ve ödenecek çek takibi (banka, çek numarası, vade)
- TL, USD ve EUR para birimleri, net alacak / borç hesabı

## Çalıştırma

Kurulum gerekmez. `Canvas.dc.html` dosyasını bir tarayıcıda açmanız yeterlidir
(React ve Babel, `support.js` tarafından CDN üzerinden yüklenir; internet bağlantısı gerekir).

Yerel sunucu ile açmak için:

```bash
python -m http.server 8000
# http://localhost:8000/Canvas.dc.html
```
