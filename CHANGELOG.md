# Değişiklik günlüğü

## v2.4 · Aralık 2026

Oynanış dengesi, puanlama, dalga üretimi ve kayıt verisi değişmedi; yeni özellikler yalnızca ekleme olarak gelir. Yeni kayıt anahtarı yok (ipuçları Arena'nın mevcut `hints.v1` kaydını kullanır).

### Yeni
- **Dalga yol dağılımı:** Dalga kutusundaki önizleme ve dalga afişi, sıradaki dalganın kuzey ve güney yoldan kaç düşmanla geleceğini gösterir (`K 7 · G 5`). Değerler `makeWave` çıktısından yalnızca okunur; erken çağrı ve barikat kararı için bilgi verir.
- **Dokunmatikte menzil önizlemesi:** Kaide paneli açıkken kule kartına ilk dokunuş menzil halkasını gösterir ve kartı vurgular, aynı karta ikinci dokunuş kurar. Fare ve klavye tek adımda kurmaya devam eder.
- **Uyarlanır ipuçları:** İlk 4 dalgada hiç barikat kurmadan can kaybedilirse "Barikat (B)" ipucu; 2-6. dalgalarda altın birikirken erken çağrı hiç kullanılmamışsa erken çağrı ipucu çıkar. Her biri tek seferliktir, bot (`?auto`) hiçbirini göstermez.

## v2.3 · Aralık 2026

Oynanış dengesi, puanlama, dalga üretimi ve adres değişmedi; yeni özellikler yalnızca ekleme olarak gelir, eski kayıtla açılır.

### Yeni
- **Günlük hedefler:** Her yerel günde 3 hedef (düşman alt et, koçbaşı devir, dalga geç, kule yükselt, okçu/top/katran ile düşman alt et, Kalkanlı devir). Hedefler tarihe göre sabit seçilir, ilerleme günün tüm oyunlarında birikir. Ana menüde ilerleme, bitiş kartında özet görünür; tamamlanınca bildirim gelir. Ödül yoktur, oyun dengesi etkilenmez. Kayıt anahtarı: `arena.hisar.goals`.
- **Seri sayacı:** 2,2 sn içinde art arda devrilen düşmanlar seri oluşturur; x3'ten itibaren ekranda `x{n} SERİ` görünür, x5'te ve her 10'da kısa bir ses çalar. En uzun seri bitiş kartında gösterilir, kişisel rekor `arena.hisar.records` anahtarında saklanır.
- **Vuruş hissi:** Koçbaşı devrilince ve düşman kaleye ulaşınca ekran sarsılır; kule kurma/yükseltme, dalga bitişi, koçbaşı, can kaybı ve reddedilen eylemlerde kısa titreşim (destekleyen cihazlarda). Hareket azaltma ayarı sarsıntıyı ve seri animasyonunu kapatır; titreşim ayarı titreşimi kapatır. Bot (`?auto`) hiçbirini kullanmaz ve kayıt yazmaz.

## v2.2 · Aralık 2026

Oynanış dengesi, adres ve kayıt verisi (`localStorage`) değişmedi; eski kayıt, rekor ve başarımlarla açılır.

### Yeni / İyileştirilen
- **Dokunmatik barikat önizlemesi:** Barikat kipinde (`B`) dokunmatik ekranda ilk dokunuş yeni rotayı ve hayalet barikatı gösterir, ikinci dokunuş kurar ya da yıkar.
- **Mobil ve dil cilası:** Harp Rehberi dar ekranlarda tek sütuna geçer; yatay telefonda alt panel sağ alttaki dalga kutusuyla çakışmaz; üst çubuktaki `AKÇE` birimi İngilizce kipte `GOLD` olur.
- **Daha hızlı yükleme ve bellek temizliği:** Chibi görselleri varken kullanılmayan 7 düşman/başlık GLB modeli indirilmez (yalnızca chibi yüklenemezse yedek olarak indirilir); harici Google Fonts istekleri kaldırıldı; dekor ve tekne geometrileri temizlenir; su animasyonu duraklatmada/düşük kalitede seyreltilir; barikat önizlemesi ve kayıt yükleme tek Dijkstra geçişiyle çalışır.
- **Erişilebilirlik ve portal uyumluluğu:** Alt panel ve boss çubuğuna ARIA rolleri, duraklatma/ses düğmelerine `aria-pressed`, hareket azaltma ayarında sayaç animasyonu koruması eklendi; portal ortamlarında dış bağlantılar gizlenir.

### Düzeltilen
- **Günlük Meydan Okuma kule paneli:** Altın değişince kapalı kule düğmesi canlı güncellemede tıklanabilir görünüyordu; artık kapalı kalır.
- **Klavye ile kule satışı:** `S` tuşu tek basışta onaysız satıyordu; artık dokunmatik/fare gibi iki adımlı onay ister.
- **Geç gelen GLB modeli yarışı:** 15 sn zaman aşımı sonrası geç inen düşman GLB modeli chibi sprite'ı bozabiliyordu; artık etkin chibi sprite'ın üstüne yazmaz.
- **Zırh metni hizalaması:** Kalkanlı düşman uyarısı ve Harp Rehberi metni gerçek zırh hesabıyla (%55 ok hasarı azaltımı) uyumlu hâle getirildi.
- **Yeniden başlatma ve DPR senkronu:** Yeni oyunda kalan duman/parıltı parçacıkları, dalga afişi zamanlayıcısı ve boss çubuğu temizlenir; dinamik DPR değişiminde parçacık ölçeği senkron kalır; `tapTowerPad` sırasında kaydırma (`enablePan`) da geçici olarak bastırılır; `ArenaCore.his` içindeki `reducedMotion` anahtarı düzeltildi.

## v2.1 · Kasım 2026

Oynanış, adres ve kayıt verisi değişmedi; eski kayıtla ve rekorla açılır.

### Yeni
- **Başarımlar:** 9 yerel rozet (üç kule türü, son seviye kule, 100 düşman, yıkım koçu, 5. dalgada kayıpsız, 10. dalga, zafer, kusursuz zafer, sonsuz kipte 20. dalga). Kazanınca ekranda haber verilir, bitiş kartında ve Yenilikler kartında görünür. Bot (`?auto`) kayıt yazmaz.
- **Sürüm etiketi ve Yenilikler kartı:** ana menüde "v2.1 · Kasım 2026" düğmesi, ayarlarda sürüm satırı.
- **"Tüm oyunlar" bağlantısı** ana menüde (merkez sayfaya).
- **404 sayfası** (oyuna ve merkez sayfaya dönüş bağlantılarıyla).

### Düzeltilen
- Sayfa açıklaması ve paylaşım kartı İngilizceydi, sayfa ise Türkçe; Türkçe metin eklendi.
- Twitter kartında başlık, açıklama ve görsel eksikti; `theme-color` yoktu. Eklendi.
- Masaüstünde menü düğmeleri 41 px yüksekliğindeydi; hedef en az 44 px oldu.

### Test
- `test/duman.mjs`: sayfa açılıyor mu, konsol hatası, oyun başlıyor mu, kule kurma durumu değiştiriyor mu, telefon görünümünde taşma, Yenilikler kartı, eski kayıtla açılış, başarım kaydı.
