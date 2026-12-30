# İkinci El Araba Fiyat Tahmini

MATLAB Programlama dersi final projesi. Dört kişilik ekip çalışmasıdır, sunumu 8 Ocak 2027'dedir.

Bu depoda şu an yalnızca proje raporları var, kod daha sonra eklenecek. Kimin ne yapacağı [Görev dağılımı](GOREV_DAGILIMI.md) dosyasında, işlerin ayrıntısı [issue'larda](https://github.com/SametAnaz/Matlab-/issues).

## Proje ne hakkında?

Amaç, bir ikinci el arabanın marka, yıl, kilometre, yakıt ve vites türü gibi bilgilerinden fiyatını tahmin etmek. Tahmin edilen değer bir sayı olduğu için bu bir regresyon problemidir.

Proje üç soruya cevap arar:

1. Bir arabanın fiyatı ilandaki bilgilerden ne kadar doğru tahmin edilebilir?
2. Hangi model daha iyi sonuç verir ve neden?
3. Fiyatı en çok ne belirler, model en çok hangi araçlarda yanılır?

## Veri seti

[Used Car Prices Dataset (Turkey - arabam.com)](https://www.kaggle.com/datasets/mehmettanriverdi/used-car-prices-dataset-turkey-arabam-com), Kaggle, hazırlayan: Mehmet Tanrıverdi.

Türkiye'deki ilanlardan oluştuğu ve ihtiyaç duyulan sütunların hepsini içerdiği için seçildi. Aşağıdaki bilgiler 30 Aralık 2026'da Kaggle sayfasından alındı, dosya henüz indirilip incelenmedi.

| Özellik | Değer |
|---|---|
| İçerik | arabam.com ikinci el araba ilanları |
| Toplanma tarihi | Haziran 2025 |
| Boyut | Yaklaşık 50 bin ilan, 16 sütun |
| Dosya | `car_price_prediction.csv`, 6,09 MB |
| Tahmin edilecek sütun | `fiyat` (Türk lirası) |

| Sütunlar | Anlamı |
|---|---|
| `id` | İlan numarası |
| `marka`, `seri`, `model` | Aracın markası, serisi ve modeli |
| `yil` | Üretim yılı |
| `kilometre` | Aracın kilometresi |
| `vites_tipi`, `yakit_tipi`, `kasa_tipi` | Vites, yakıt ve kasa türü |
| `renk` | Renk |
| `motor_hacmi`, `motor_gucu` | Motor hacmi (cm³) ve gücü (hp) |
| `degisen_sayisi`, `boyali_sayisi` | Değişen ve boyalı parça sayısı |
| `kimden` | Satıcı türü (sahibinden, galeriden, yetkili bayi) |
| `fiyat` | İlan fiyatı |

### Veride dikkat edilecekler

- Kilometre sütununda 0'dan 90 milyona kadar değerler var. Aşırı değerler ön işlemede ayıklanmalı.
- Marka, seri, yıl, kilometre ve yakıt sütunlarının her birinde 158, viteste 183, kasa tipinde 175, modelde 331 eksik değer görünüyor. Motor, değişen, boyalı, satıcı ve fiyat sütunlarındaki eksikler dosya indirilince kontrol edilmeli.
- Fiyatlar Haziran 2025'teki ilan fiyatlarıdır. Gerçek satış fiyatını ya da bugünkü fiyatları göstermez, sonuçlar yorumlanırken bu belirtilmeli.

### Lisans

Kaggle sayfasında lisans "CC0: Public Domain" olarak yazıyor, bu lisans dosyanın depoya konmasına izin verir. Aynı sayfanın açıklamasında ise "Non-commercial use" (ticari olmayan kullanım) notu var. Veri bu nedenle yalnızca ders projesi için, kaynağı belirtilerek kullanılmalı. Veri dosyası depoya henüz eklenmedi.

## Yöntem

1. **Keşifsel analiz:** fiyat dağılımı; fiyatın yaş, kilometre, marka, yakıt ve vites ile ilişkisi.
2. **Ön işleme:** eksik, mantıksız ve yinelenen kayıtların temizlenmesi, eğitim ve test bölmesi.
3. **Özellik çıkarma:** araç yaşı, yıllık ortalama kilometre, fiyatın logaritması, kategorik sütunların kodlanması.
4. **Temel modeller:** doğrusal regresyon, ridge, lasso, karar ağacı.
5. **Gelişmiş modeller:** rastgele orman veya güçlendirilmiş ağaçlar, SVM regresyonu, küçük bir sinir ağı.
6. **Performans analizi:** çapraz doğrulama; RMSE, MAE, R² ve yüzde hata ile karşılaştırma.
7. **Yorum:** fiyatı en çok neyin belirlediği ve modelin nerede yanıldığı.

## Teslim edilecekler

- Rapor (PDF)
- Temiz ve yorum satırlı MATLAB kodları
- 30 dakikalık sunum
- İsteğe bağlı bonus: araç bilgileri girilince tahmini fiyatı gösteren ekran (GUI)

Değerlendirme kriterleri: rapor, sunum ve konuya hakimiyet, MATLAB kodları, derse devam ve katılım.
