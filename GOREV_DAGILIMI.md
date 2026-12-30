# Görev Dağılımı

Proje 8 işe bölündü, sunumu bütün ekip birlikte hazırlar. **Bu dağılım bir öneridir**, ekip konuşunca kesinleşecek. Kesinleşene kadar issue'lar kimseye atanmadı.

## Kim ne yapacak?

| Kişi | İşler | Sunumda anlatacağı bölüm |
|---|---|---|
| Mustafa | [1. Veri seti ve keşifsel analiz](https://github.com/SametAnaz/Matlab-/issues/1) | Problem ve veri seti |
| Emirhan | [2. Ön işleme](https://github.com/SametAnaz/Matlab-/issues/2), [7. Rapor ve kod birleştirme](https://github.com/SametAnaz/Matlab-/issues/7) | Veri temizliği, sonuçların yorumu ve kapanış |
| Görkem | [3. Özellik çıkarma ve seçme](https://github.com/SametAnaz/Matlab-/issues/3), [5. Model grubu 2: gelişmiş modeller](https://github.com/SametAnaz/Matlab-/issues/5) | Özellikler ve gelişmiş modeller |
| Samet | [4. Model grubu 1: temel modeller](https://github.com/SametAnaz/Matlab-/issues/4), [6. Performans analizi](https://github.com/SametAnaz/Matlab-/issues/6) | Temel modeller ve model karşılaştırması |
| Dördü birlikte | [8. Sunum ve GUI (bonus)](https://github.com/SametAnaz/Matlab-/issues/8) | Slaytlar ve prova ortak, GUI isteğe bağlı bonus |

Sunum toplam 30 dakika, süreler provada paylaşılır.

### Her işin projedeki yeri

- **Mustafa:** Veri setini tanıtıp grafikleri hazırlayacak. Diğer bütün parçalar bu ilk adımın üzerine kuruluyor.
- **Emirhan:** Veriyi temizleyip sonunda raporu ve kodları birleştirecek. Projenin başı ile sonu bu iki adımla birbirine bağlanıyor.
- **Görkem:** Özellikleri çıkarıp gelişmiş modelleri kuracak. Modellerin öğreneceği bilgi bu adımda ortaya çıkıyor.
- **Samet:** Temel modelleri kurup bütün modelleri karşılaştıracak. Projenin sorularına cevap bu karşılaştırmadan geliyor.

Herkes kendi işinin rapor bölümünü kendisi yazar, Emirhan bölümleri birleştirir.

## Teslimler ve bağımlılıklar

| İş | Çıktı | Önce bitmesi gereken |
|---|---|---|
| 1 | `eda.m`, grafikler, raporun giriş ve veri bölümü | Yok |
| 2 | `preprocess.m`, temiz veri dosyası | 1 |
| 3 | `features.m`, özellik önem grafiği | 2 |
| 4 | `train_basic.m`, kayıtlı modeller | 3 |
| 5 | `train_advanced.m`, kayıtlı modeller | 3 |
| 6 | `evaluate.m`, karşılaştırma tablosu ve grafikler | 4 ve 5 |
| 7 | `main.m`, rapor PDF | Diğer işlerin hepsi |
| 8 | Slaytlar, isteğe bağlı `app.mlapp` | 4, 5 ve 6 |

## Takvim

| Tarih | Yapılacak |
|---|---|
| 30-31 Aralık | İş 1: veri seti ve keşifsel analiz |
| 1-2 Ocak | İş 2: ön işleme |
| 3 Ocak | İş 3: özellik çıkarma |
| 4-5 Ocak | İş 4 ve 5: modeller (aynı anda yürür) |
| 6 Ocak | İş 6: performans analizi; GUI; rapor bölümlerinin toplanması |
| 7 Ocak | İş 7 ve 8: rapor ve kod birleştirme, slaytlar, prova |
| 8 Ocak | Sunum |

## Ortak kurallar

- Eğitim ve test bölmesi bir kez yapılır, herkes aynı dosyayı ve aynı rastgelelik tohumunu kullanır.
- Kodlama, ölçekleme ve özellik seçimi yalnızca eğitim verisinden hesaplanır.
- Zaman daralırsa ilk bırakılacak iş GUI'dir.
