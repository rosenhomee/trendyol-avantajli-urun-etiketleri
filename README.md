# Trendyol Avantajlı Ürün Etiketleri

Canlı uygulama: https://rosenhomee.github.io/trendyol-avantajli-urun-etiketleri/

Haftalık Excel dosyanızı yükleyin ve otomatik bulunan kategoriler için ₺/m² maliyeti girin. Her ürünün üç yıldız satış fiyatında komisyonunu, maliyetini, kâr tutarını ve kâr oranını görün. Arama, kategori/durum filtreleri, Excel indirme ve maliyet yedekleme desteklenir.

- Alan = en × boy / 10.000 (cm ölçülerden m²).
- Kategori = MODEL KODU alanında ilk '-' öncesindeki bölüm; işaret yoksa tüm model kodu.
- Maliyet = alan × kategori m² maliyeti.
- Komisyon = satış × 0,225.
- Kâr = satış − komisyon − halı maliyeti.
- Kâr oranı = kâr / satış × 100.

Komisyon tüm yıldızlarda sabit %22,5'tir. Kargo, vergi, stopaj, reklam ve diğer giderler dahil değildir. Boş maliyet hesaplanmaz, sıfır maliyet geçerlidir. Geçersiz ölçü ve fiyatlar işaretlenir.

Excel tarayıcıda işlenir, sunucuya gönderilmez ve sayfa yenilendiğinde yeniden yüklenmelidir. Maliyetler aynı tarayıcıda saklanır. Cihazlar arasında otomatik eşitleme yoktur; JSON maliyet yedeğini indirip diğer cihazda yükleyin. Ürün dosyalarını ve maliyet yedeklerini bu depoya yüklemeyin.

## Kaynak ve yayın

Yayın sürümü index.html içinde CSS, hesaplama ve Excel kitaplığını barındırır. Doğrudan açılabilir. Ayrı kaynak dosyaları ve testler kaynak-kod.zip içindedir. ZIP açılıp uygulama klasöründe `node --test tests/core.test.cjs` çalıştırılabilir. Derleme veya API anahtarı gerekmez.

GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).

Excel kitaplığı: SheetJS CE 0.20.3, Apache 2.0. Lisans: SHEETJS-LICENSE.txt. Kaynak: https://sheetjs.com/


## Güncellenen kategori ve Excel kuralları

2- ile başlayan modeller ve ilk tire öncesindeki bölümü ARTE veya DS ile başlayan modeller ARTE sayılır. ARTE maliyeti hepsine uygulanır; eski kategori maliyetlerinden otomatik aktarım yapılmaz.

Excel indirme ekran filtrelerinden bağımsız tüm satırları içerir. Özgün sütunlar ve sıraları korunur; hesaplama sonuçları sağ tarafa eklenir. XLSX dosyasında özgün dosya bileşenleri korunur, yalnızca seçilen sayfaya sonuç hücreleri ve sayı biçimleri eklenir. Diğer sayfalar değişmez. XLS/CSV girişleri XLSX olarak dışa aktarılır. Tekrarlanan indirmeler özgün yüklemeden üretilir.

ZIP işlemleri için fflate 0.8.2 (MIT) kullanılır.
