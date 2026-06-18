# QR Stüdyo — Logolu & Süresiz QR Oluşturucu

Modern, tarayıcıda çalışan QR kod oluşturucu. Ortasına logo gömebilir, rengini/stilini özelleştirebilir ve yüksek çözünürlükte indirebilirsin.

## Nasıl açılır?

İki yol var:

1. **En kolay:** `index.html` dosyasına çift tıkla — tarayıcıda açılır, hepsi bu. İnternet bile gerekmez.
2. **Sunucu ile:** Klasörde terminal açıp
   ```
   python -m http.server 5577
   ```
   sonra tarayıcıda `http://localhost:5577` adresine git.

## Özellikler

- 🔗 **Bağlantı veya metin** — istediğin adresi gir.
- 🖼️ **Logo yükleme** — tıkla ya da sürükle-bırak (PNG, JPG, SVG). Ortaya gömülür.
- 🎨 **Stil** — kare / yuvarlak / noktalı / şık nokta tipleri, köşe stilleri.
- 🌈 **Renkler** — tek renk veya gradyan (degrade), hazır temalar, şeffaf arka plan.
- 🎚️ **İnce ayar** — logo boyutu, kenar boşluğu, logo arkasını temizleme.
- 💾 **İndirme** — 512px'den 4096px'e (baskı kalitesi) PNG, ya da ölçeklenebilir SVG.

## Neden "süresiz"?

Bu uygulama **statik QR** üretir: girdiğin bağlantı doğrudan QR kodun deseninin içine yazılır.
Hiçbir yönlendirme servisi, hesap, abonelik veya sunucu kullanılmaz. Bu yüzden QR:

- Asla zaman aşımına uğramaz,
- Oluşturduğun anda dondurulur,
- Sonsuza kadar verdiğin adrese gider.

> Not: Statik QR olduğu için, oluşturduktan **sonra** hedef adresi değiştiremezsin
> (bunun için "dinamik QR" gerekir ve o da bir sunucuya bağımlı olur). Adres sabit
> kalacaksa statik QR en güvenli ve kalıcı seçenektir.

## Gizlilik

Her şey senin tarayıcında çalışır. Ne bağlantın ne de logon hiçbir sunucuya gönderilmez.

## Dosyalar

- `index.html` — uygulamanın tamamı (arayüz + mantık).
- `qr-code-styling.js` — QR motoru (yerel kopya, çevrimdışı çalışır).

## Lisans

Bu proje [MIT lisansı](LICENSE) ile yayınlanmıştır.

QR motoru olarak [qr-code-styling](https://github.com/kozakdenys/qr-code-styling)
(MIT, © Denys Kozak) kullanılmaktadır — bkz. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
