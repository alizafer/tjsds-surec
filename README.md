# TJSDS Değerlendirme Süreci Dosyası (web sürümü)

Turkish Journal of Statistics and Data Science · e-ISSN 3062-3774

Hakem sürecine ait belgeleri (ilk hal, davet mailleri, hakem yorumları, revizyonlar, kabul, mizanpaj, son hal) dergi sırasına göre tek bir PDF'te birleştirir. İçindekiler sayfası, bölüm ayraçları ve yer imleri kendiliğinden eklenir.

**Dosyalar bilgisayardan çıkmaz.** Sunucu yalnızca sayfanın kendisini verir, birleştirme tarayıcının içinde yapılır. Sayfanın içerik güvenliği kuralı (`connect-src 'none'`, `form-action 'none'`) ağa veri gönderilmesini tarayıcı düzeyinde kapatır.

## Klasördekiler

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Aracın tamamı (kütüphaneler ve yazı tipleri içinde, dışarıdan hiçbir şey yüklemez) |
| `sw.js` | Çevrimdışı çalışma: aracın kendi dosyalarını tarayıcıda saklar |
| `manifest.webmanifest`, `icon-*.png`, `icon.svg`, `apple-touch-icon.png` | "Uygulama olarak yükle" için ad ve simgeler |
| `LISANSLAR.txt` | Kullanılan kütüphanelerin ve yazı tiplerinin lisansları |
| `.nojekyll` | GitHub Pages'in dosyaları işlememesi için (gizli dosya; yüklenmese de sorun olmaz) |
| `README.md` | Bu dosya |

## GitHub Pages'te yayımlama

1. github.com'da oturum açın. Sağ üstte **+ › New repository**. Ad: `tjsds-surec`. Görünürlük: **Public**. **Create repository**.
2. Açılan sayfada **uploading an existing file** bağlantısına tıklayın. Zip'i açın ve **içindeki tüm dosyaları** sürükleyip bırakın (zip'in kendisini değil). **Commit changes**.
3. Deponun **Settings › Pages** sayfasında Source: **Deploy from a branch**, Branch: **main**, klasör: **/ (root)** › **Save**.
4. Bir iki dakika sonra araç şu adreste açılır:
   `https://alizafer.github.io/tjsds-surec/`

Depoya yalnızca bu dosyaları yükleyin. Depo herkese açıktır; hakem raporu, yazışma ya da birleştirilmiş PDF koymayın.

## Dergi araçları sayfasına ekleme

TJSDS Editorial Tools sayfası araçları `araclar.json` dosyasından okur. O dosyanın `araclar` listesinde bu aracın kaydı şöyledir:

```json
{
  "id": "surec",
  "grup": "akis",
  "ad": "Süreç dosyası",
  "uzun": "Değerlendirme süreci dosyası",
  "url": "https://alizafer.github.io/tjsds-surec/",
  "girdi": "Hakem süreci belgeleri, mizanpaj süreci ve son hal",
  "cikti": "İçindekiler kapaklı tek PDF"
}
```

Depoya başka bir ad verirseniz `url` satırındaki `tjsds-surec` bölümünü o adla değiştirin. Kartta görünen sürüm, `index.html` içindeki `<meta name="version" content="1.1.0">` satırından gelir.

## Kullanım

- Adresi güncel Chrome, Edge, Firefox ya da Safari'de açın. Chrome ve Edge'de görünen **Uygulama olarak yükle** düğmesi aracı kendi penceresiyle kurar.
- Bir kez açıldıktan sonra internet olmadan da çalışır.
- `index.html` tek başına da çalışır: bilgisayara kaydedip çift tıklayarak yedek olarak kullanabilirsiniz.

## Güncelleme

Yeni sürümde `index.html` ve `sw.js` dosyalarını birlikte, **Add file › Upload files** ile aynı depoya yeniden yükleyin. Adres değişmez; sayfa internete bağlıyken açıldığında yeni sürüm kendiliğinden gelir.
