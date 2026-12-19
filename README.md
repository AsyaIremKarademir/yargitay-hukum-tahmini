# Türkçe Yargıtay Kararlarında Hüküm Tahmini ve XAI ile Gerekçe Açıklama

Bu proje, bir davanın olay anlatımından Yargıtay'ın yerel mahkeme kararını onayacağını mı yoksa bozacağını mı tahmin eder. Tahminin hangi ifadelere dayandığını SHAP ve LIME yöntemleriyle metin üzerinde gösterir. Ayrıca 87.401 Yargıtay kararı içinde benzer davaları bulan bir emsal araştırma aracı içerir.

Araç eğitim amaçlıdır, hukuki görüş yerine geçmez.

![Karar inceleme ekranı: işaretlenmiş dava metni ve bozma tahmini](docs/gorseller/karar-incele.png)

## İçindekiler

- [Özellikler](#özellikler)
- [Çalıştırma](#çalıştırma)
- [Veri](#veri)
- [Sonuçlar](#sonuçlar)
- [Deneyleri baştan çalıştırma](#deneyleri-baştan-çalıştırma)
- [Klasörler](#klasörler)
- [Sınırlar](#sınırlar)

## Özellikler

### Karar inceleme

Dava metni yapıştırılır ya da UYAP (.udf), Word (.docx), PDF veya metin dosyası olarak yüklenir. Dosyayı inceleyecek Yargıtay dairesi de seçilebilir.

- Bozma olasılığı ve güven düzeyi (yüksek, orta, belirsiz) gösterilir. Sonuç, TF-IDF ve BERTurk modellerinin tahminleriyle karşılaştırılır.
- Metinde onamaya iten ifadeler mavi, bozmaya iten ifadeler kırmızı işaretlenir.
- Her ifade için, metinden çıkarılırsa bozma olasılığının ne olacağı yazılır. Açıklama, söz öbeği veya cümle düzeyinde incelenebilir.
- Olaya en çok benzeyen 5 karar, sonuçlarıyla birlikte listelenir.
- Tahmin, dayanaklar ve benzer kararlar tek bir rapor olarak yazdırılabilir veya PDF olarak kaydedilebilir.

![Tahmini etkileyen söz öbekleri ve en benzer 5 karar](docs/gorseller/dayanaklar-benzer-kararlar.png)

### Emsal araştırma

Dava gündelik dille anlatılabilir ya da bir karar metni yapıştırılabilir. Anlatım uygun hukuki terimlerle eşleştirilir ve 2015-2026 yıllarına ait karar havuzunda aranır.

- Sonuçlar daire, hukuk veya ceza alanı, yıl aralığı, sonuç, kanun maddesi, dava türü ve metinde geçen ifadeye göre süzülebilir.
- Özet bölümünde onama ve bozma dağılımı, daireler, yıllar, bozma gerekçeleri ve kanun maddeleri gösterilir. Birbirine çok benzeyip ters sonuçlanan kararlar ayrıca belirtilir.
- Seçilen kararlar yan yana karşılaştırılabilir, Word dosyası veya PDF olarak alınabilir.
- Araştırmalar notlarla birlikte kaydedilip sonradan açılabilir. Kayıtlar yalnızca bilgisayarda tutulur.

Varsayılan arama yöntemi TF-IDF ve LSA karmasıdır. Vektör dosyaları hazırsa filtrelerden BERTurk tabanlı anlamsal arama da seçilebilir.

![Emsal araştırma özeti: sonuç dağılımı, daireler, yıllar ve bozma gerekçeleri](docs/gorseller/emsal-ozet.png)

![Bulunan emsal kararların listesi](docs/gorseller/emsal-kararlar.png)

## Çalıştırma

### Gerekenler

- Windows
- Python 3.11, 3.12, 3.13 veya 3.14
- İlk kurulum için internet bağlantısı
- `models/` ve `data/` klasörleri

`models/` ve `data/` klasörleri boyutları ve içerdikleri karar metinleri nedeniyle depoya eklenmemiştir. Projeyi GitHub'dan indirdiyseniz bu klasörleri ayrıca edinip proje klasörüne kopyalamanız gerekir.

### Arayüzü açma

1. `Baslat.bat` dosyasına çift tıklayın.
2. İlk açılışta paketlerin kurulması için bir tuşa basın ve kurulumun bitmesini bekleyin. Bu adım bir kez yapılır.
3. Tarayıcı kendiliğinden açılır. Açılmazsa http://127.0.0.1:8000 adresine gidin.

Açılan siyah pencere sunucudur, arayüzü kullanırken açık kalmalıdır. Kapatmak için pencerede Ctrl+C tuşlarına basın.

Kurulumdan sonra arayüz terminalden de başlatılabilir:

```powershell
.\.venv\Scripts\python.exe -X utf8 src\sunucu.py
```

BERTurk varsayılan olarak işlemcide çalışır. NVIDIA ekran kartı kullanmak için komutun sonuna `--ekran-karti` ekleyin.

Tarayıcıda başka bir uygulama açılıyorsa 8000 numaralı port dolu demektir. O uygulamayı kapatıp `Baslat.bat` dosyasını yeniden çalıştırın.

## Veri

İki kaynaktan alınan 103.647 ham karardan, olay anlatımı bulunan ve açıkça onama veya bozma ile biten 13.138 karar seçildi. Bunların 7.305'i Hugging Face'teki Yargıtay karar arşivinden, 5.833'ü Yargıtay Karar Arama sitesinden geldi.

| Küme | Karar | Yıllar | Kullanım |
|---|---|---|---|
| Eğitim | 7.514 | 2015-2024 | Modeli eğitmek |
| Doğrulama | 1.611 | 2015-2024 | Ayar seçmek |
| Test | 1.611 | 2015-2024 | Genel başarıyı ölçmek |
| Gelecek | 2.402 | 2025-2026 | Yeni kararlardaki başarıyı ölçmek |

Gelecek kümesi model eğitiminde ve ayar seçiminde kullanılmadı.

## Sonuçlar

Yalnızca olay anlatımı kullanıldığında modellerin Makro F1 değerleri:

| Model | Test | 2025-2026 |
|---|---|---|
| Hukuki öbek ve daire (arayüzün ana modeli) | 0,746 | 0,648 |
| TF-IDF ve lojistik regresyon | 0,749 | 0,653 |
| Söz öbeği ve lojistik regresyon | 0,747 | 0,629 |
| BERTurk (ilk eğitim) | 0,748 | 0,645 |

- Olay anlatımından tahminde BERTurk ile TF-IDF arasında anlamlı bir fark bulunmadı.
- Başarı, 2025-2026 kararlarında bütün modellerde düşüyor.
- Yalnızca metnin uzunluğuna ve daireye bakan kontrol modeli testte 0,683 alıyor. Başarının önemli bir kısmı kararların yazılış biçiminden geliyor.
- Ana modelin olasılıkları kalibre edildi. Beklenen kalibrasyon hatası testte %2,8, 2025-2026 kararlarında %6,2.

BERTurk-Legal sonuçları, gerekçeli girdiyle yapılan deneyler, hata analizi ve yöntemin ayrıntıları [proje raporunda](docs/RAPOR.md) yer alıyor.

![Model karşılaştırması ve olasılıkların güvenilirliği](docs/gorseller/model-sonuclari.png)

## Deneyleri baştan çalıştırma

Deneyler için Python 3.11, 3.12 veya 3.13 gerekir. Yargıtay Karar Arama sitesinden toplanan kararları indiren bir betik depoda yoktur. Bu nedenle `data/raw/` içindeki `site_kararlar` dosyaları önceden hazır olmalıdır.

Önce sanal ortamı kurun:

```powershell
python -m venv .venv
```

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Ardından `src` klasöründeki betikleri tablodaki sırayla çalıştırın. Örnek:

```powershell
.\.venv\Scripts\python.exe -X utf8 src\veri_indir.py
```

| Sıra | Betik | İş |
|---|---|---|
| 1 | `veri_indir.py` | Arşivden yaklaşık 270 MB'lık rastgele örneklem indirir |
| 2 | `veri_hazirla.py` | Arşiv kararlarını etiketler, temizler ve böler (`data/ilk_surum`) |
| 3 | `veri_birlestir.py` | Site kararlarını ekler, son kümeleri üretir (`data/processed`) |
| 4 | `egit_tfidf.py` | Kontrol modellerini ve TF-IDF modelini eğitir |
| 5 | Colab eğitimi | BERTurk ve BERTurk-Legal modellerini eğitir, adımları aşağıdadır |
| 6 | `karsilastir.py` | Eğitimlerin ortalamasını, farkların güven aralıklarını ve kalibrasyonu hesaplar |
| 7 | `soz_obegi.py` | Açıklamalarda kullanılan söz öbeği sözlüğünü üretir, yalnızca veri değişirse gerekir |
| 8 | `analiz.py` | Hata analizi, McNemar testi ve açıklamaların sadakat testini yapar |
| 9 | `cumle_analizi.py` | Tek bir cümlenin tahmine etkisini ölçer |
| 10 | `kok_bul.py` | Kelimelerin köklerini bulur, yalnızca veri değişirse gerekir ve `zeyrek` paketini ister |
| 11 | `bicimbilim.py` | Kök kullanmanın başarıya etkisini ölçer |
| 12 | `kalip_ifadeler.py` | Bozma ve onama kararlarında sık geçen kalıpları çıkarır |
| 13 | `egit_obek.py` | Karşılaştırma için söz öbeği modelini eğitir |
| 14 | `egit_hukuki.py` | Arayüzün ana modelini eğitir, bitince `analiz.py` yeniden çalıştırılır |
| 15 | `benzer.py` | Benzer kararlar dizinini oluşturur |
| 16 | `emsal_havuz.py` | Emsal karar havuzunu ve arama dizinini oluşturur, yaklaşık 2 dakika sürer |
| 17 | `emsal_bert_hazirla.py` | Anlamsal arama paketini hazırlar. Ardından `colab/emsal_bert.ipynb` çalıştırılır ve çıkan `emsal_bert_sonuc.zip` proje klasörüne açılır |
| 18 | `daire_etkisi.py` | Sonucu daireden belli olan kararların etkisini ölçer |
| 19 | `sizinti_deneyi.py` | Gerekçede kalan sonuç ipuçlarının etkisini ölçer |

### Colab'da BERTurk eğitimi

1. [Google Colab](https://colab.research.google.com)'da Dosya menüsünden Not defteri yükle seçeneğiyle `colab/yargitay_bert_egitimi.ipynb` dosyasını açın.
2. Çalışma zamanı türünü T4 GPU olarak değiştirin.
3. Hücreleri sırayla çalıştırın, istendiğinde `colab/colab_paket.zip` dosyasını seçin.
4. Eğitim bitince Drive'daki `Yargitay/yargitay_sonuc.zip` dosyasını indirin. İçindeki `models` ve `results` klasörlerini proje klasörüne kopyalayın.

Bağlantı koparsa hücreleri baştan çalıştırmak yeterlidir, biten eğitimler atlanır. `colab_paket.zip` depoda bulunmaz, `src/colab_paketle.py` ile üretilir. Veri veya kod değişirse paketi yenileyin ve Drive'daki `Yargitay` klasörünü silin.

### Testler

```powershell
.\.venv\Scripts\python.exe -m pytest testler
```

## Klasörler

| Klasör | İçerik |
|---|---|
| `src/` | Veri hazırlama, eğitim, açıklama ve sunucu kodu |
| `web/` | HTML, CSS ve JavaScript ile yazılmış arayüz |
| `colab/` | Google Colab not defterleri |
| `data/` | Ham kararlar, işlenmiş kümeler ve emsal havuzu (depoda yok) |
| `models/` | Eğitilmiş modeller (depoda yok) |
| `results/` | Ölçütler, tahminler ve deney günlükleri |
| `docs/` | Proje raporu ve ekran görüntüleri |
| `testler/` | Otomatik testler |

## Sınırlar

- Olay anlatımı içermeyen kısa kararlar elendiği için veri, Yargıtay'ın bütün kararlarını temsil etmez.
- Bazı dairelerin onama kararları veri setinde çok azdır. Bu dairelerde bozma olasılığı olduğundan yüksek çıkabilir, arayüz bunu ayrıca belirtir.
- İşaretlenen ifadeler modelin neye baktığını gösterir, hukuki gerekçe sayılmaz.
- Etiketler ve kararlardan çıkarılan bilgiler bir hukukçu tarafından denetlenmedi.
