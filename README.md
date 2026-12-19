# NYC Sarı Taksi Yolculukları: Saatlere ve Bölgelere Göre Yoğunluk, CSV–Parquet Karşılaştırması

NYC sarı taksi verisinin Ocak 2026 ayına ait **3,7 milyon** yolculuk kaydının **PySpark** ile temizlenip analiz edildiği bir Jupyter/Colab defteri. Projede yolculukların günün saatlerine ve bölgelere göre nasıl yoğunlaştığı inceleniyor. Ayrıca aynı temiz veri CSV ve Parquet olarak kaydedilip dosya boyutu ve sorgu süresi karşılaştırılıyor.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nurgulayten/Nyc_Taxi/blob/main/NYC_Taxi_Analizi.ipynb)

---

## Araştırma soruları

| # | Soru | Yöntem |
|---|---|---|
| 1 | Yolculuklar günün hangi saatlerinde yoğunlaşıyor? Hafta içi ve hafta sonu bu düzen değişiyor mu? | Saat sütunu türetme, saate göre gruplama |
| 2 | Yolculuklar en çok hangi bölgelerden başlıyor ve hangi bölgelerde bitiyor? | Bölgeye göre gruplama, bölge tablosuyla `left join` |
| 3 | Aynı veri CSV ve Parquet olarak kaydedildiğinde dosya boyutları nasıl değişiyor? | İki biçimde yazma, klasör boyutunu ölçme |
| 4 | Aynı sorgu CSV ve Parquet üzerinde ne kadar sürede çalışıyor? | Aynı şemayla okuma, sorguyu 5 kez çalıştırıp süre ölçme |

---

## Öne çıkan sonuçlar

| | |
|---|---|
| Ham kayıt | 3.724.889 |
| Temiz kayıt | 3.514.783 (%94,36 korundu) |
| En yoğun saat | **18:00** (229.522 yolculuk) |
| En sakin saat | **04:00** (27.529 yolculuk), en yoğun saatin 8,3'te biri |
| En yoğun başlangıç bölgesi | Upper East Side South (152.485 yolculuk) |
| Manhattan'ın başlangıç payı | %85,58 |
| Dosya boyutu (CSV / Parquet) | 377,4 MB / **66,7 MB** (%82,3 daha küçük) |
| Sorgu süresi (CSV / Parquet) | 11,56 sn / **0,88 sn** (13,2 kat hızlı) |

### 1. Saatlere göre yoğunluk

![Saatlere göre yolculuk sayısı](images/saatlik_yolculuk.png)

- Talep gece boyunca azalıyor, 04:00'te en düşük seviyeye iniyor ve 18:00'de zirve yapıyor.
- Ayrı bir sabah zirvesi yok; talep gün boyunca artıyor. 15:00–19:59 arası yolculukların **%30,6'sını** oluşturuyor.
- **Hafta içi** sabah saatleri (07:00–08:00) çok daha yoğun. **Hafta sonu** ise gece yarısından sonra yoğunluk artıyor: 00:00'da hafta sonu günde ortalama 6.216, hafta içi 2.382 yolculuk var.

![Hafta içi ve hafta sonu saatlik ortalama](images/hafta_ici_hafta_sonu.png)

### 2. Bölgelere göre yoğunluk

![En çok yolculuk başlayan 15 bölge](images/en_yogun_15_bolge.png)

- En çok yolculuk başlayan 15 bölgenin 14'ü Manhattan'da; Manhattan dışından listeye yalnızca **JFK Airport** giriyor. Bu 15 bölge yolculukların %45,82'sini oluşturuyor.
- Bitiş tarafında ilk 15 bölgenin hepsi Manhattan'da; en çok yolculuğun bittiği bölge Upper East Side North.
- Queens'in bitiş payı başlangıç payından 3,61 puan düşük. Bu, havalimanlarından başlayan yolculukların çoğunun Manhattan'da bitmesiyle açıklanabilir.

![İlçelere göre başlangıç ve bitiş payı](images/ilce_baslangic_bitis.png)

### 3–4. CSV ve Parquet

![CSV ve Parquet: sorgu süresi ve dosya boyutu](images/csv_parquet.png)

- Parquet aynı veriyi %82,3 daha az yerde saklıyor.
- Aynı filtre + gruplama sorgusu Parquet'te ortalama 13,2 kat hızlı çalıştı. En yavaş Parquet ölçümü bile en hızlı CSV ölçümünden yaklaşık 8,5 kat kısa.
- İki biçim de aynı sonucu verdi (5.789 satır, 2.726.394 yolculuk); fark yalnızca okuma biçiminden geliyor. Parquet sadece gereken sütunları okuyor ve metin ayrıştırma gerektirmiyor.

---

## Veri temizliği

### `passenger_count` boşlukları
Verinin **%29,21'inde** (1.088.058 kayıt) yolcu sayısı boş. İncelendiğinde boş kayıtların tamamının `payment_type = 0`, yani TLC veri sözlüğündeki **Flex Fare** (uygulamadan önceden sabit fiyatla çağrılan) yolculuklar olduğu görüldü. Bu kayıtlar saat dağılımı ve havalimanı payı açısından diğerlerinden belirgin şekilde farklı. Bu yüzden silinmeleri sonuçları bozacaktı. Araştırma soruları yolcu sayısını kullanmadığı için bu kayıtlar veride bırakıldı.

### Temizleme kuralları

| # | Çıkarılan kayıtlar | Elenen |
|---|---|---:|
| 1 | Bitiş zamanı başlangıçla aynı veya ondan önce | 45.070 |
| 2 | Başlangıç tarihi Ocak 2026 dışında | 7 |
| 3 | Mesafe 0 veya negatif | 124.574 |
| 4 | Mesafe 100 milden fazla | 161 |
| 5 | Ücret veya toplam tutar 0 ya da negatif | 38.316 |
| 6 | Süre 300 dakikadan uzun | 1.253 |
| 7 | Ortalama hız 80 mil/saatten yüksek | 725 |
| | **Toplam** | **210.106 (%5,64)** |

---

## Veri

| | |
|---|---|
| **Kaynak** | [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| **Yolculuk verisi** | `yellow_tripdata_2026-01.parquet` (61,2 MB, 3.724.889 satır, 20 sütun) |
| **Bölge tablosu** | `taxi_zone_lookup.csv` |
| **Alt küme** | Örnekleme yapılmadı, Ocak 2026 ayının tamamı kullanıldı |

Veri dosyaları repoda yer almıyor; defter çalıştırıldığında TLC'nin sunucusundan otomatik indiriliyor.

Kullanılan sütunlar: `tpep_pickup_datetime`, `tpep_dropoff_datetime`, `trip_distance`, `PULocationID`, `DOLocationID`, `fare_amount`, `total_amount`, `passenger_count`.

---

## Defterin içeriği

1. Kurulum ve Spark oturumu
2. Verinin indirilmesi ve okunması
3. Veri kümesinin tanıtılması
4. Veri kalitesi ve temizleme (eksik değerler, Flex Fare analizi, temizleme kuralları, uç değerler)
5. Soru 1: Saatlere göre yolculuk yoğunluğu, hafta içi ve hafta sonu
6. Soru 2: Başlangıç ve bitiş bölgelerine göre yoğunluk
7. Soru 3 ve 4: CSV ve Parquet karşılaştırması
8. Çıktıların kaydedilmesi ve yeniden üretme
9. Sonuç
10. Sınırlılıklar

---

## Çalıştırma

### Google Colab (önerilen)

1. Yukarıdaki **Open in Colab** rozetine tıklayın.
2. `Runtime > Restart session and run all` ile tüm hücreleri çalıştırın.
3. İlk hücre Java 17 ve PySpark'ı kurar ve Google Drive erişim izni ister. Çıktılar en sonda Drive'daki `NYC_Taxi_Analizi` klasörüne kopyalanır.

### Yerel ortam

Java 17 kurulu olmalıdır.

```bash
git clone https://github.com/nurgulayten/Nyc_Taxi.git
cd Nyc_Taxi
pip install "pyspark==4.0.*" pandas matplotlib jupyter
jupyter notebook NYC_Taxi_Analizi.ipynb
```

Colab dışında çalıştırıldığında Drive'a kopyalama adımı otomatik olarak atlanır.

**Ortam:** Spark 4.0.5, yerel mod (`local[*]`), `spark.driver.memory = 4g`, `spark.sql.shuffle.partitions = 8`.

### Üretilen dosyalar

```
nyc_taxi_project/
├── clean_csv/                       # temiz veri (CSV)
├── clean_parquet/                   # temiz veri (Parquet)
├── outputs/
│   ├── hourly_summary.csv
│   ├── hourly_summary_parquet/
│   ├── hourly_weekday_weekend.csv
│   ├── top15_zones.csv
│   ├── top15_dropoff_zones.csv
│   ├── borough_summary.csv
│   ├── borough_pickup_dropoff.csv
│   ├── cleaning_rules.csv
│   └── csv_parquet_comparison.csv
└── veri_erisim.txt
```

Analizde rastgele bir adım olmadığı için kayıt sayıları ve tablolar her çalıştırmada aynı çıkar. Yalnızca CSV–Parquet sorgu süreleri makinenin o anki yüküne göre değişebilir.

---

## Sınırlılıklar

- **Tek ay:** Yalnızca Ocak 2026 incelendi; kış koşulları ve tatil günleri gibi aya özgü etkiler nedeniyle sonuçlar yılın geneline genellenemez.
- **Temizleme eşikleri:** 100 mil, 300 dakika ve 80 mil/saat sınırları seçilmiş değerlerdir; farklı eşikler kayıt sayılarını biraz değiştirir. Ücret için üst sınır konmadı.
- **Flex Fare kayıtları:** Bu yolculuklarda bazı taksimetre alanları doldurulmuyor; mesafe ve sürenin taksimetreli yolculuklarla aynı şekilde ölçüldüğü doğrulanamadı.
- **Bölge düzeyi:** TLC bölgelerinin büyüklükleri farklı; yolculuk sayıları alan başına yoğunluk olarak okunmamalı.
- **Performans ölçümü:** Süreler tek makinede, Spark yerel modda ve 5 tekrarla ölçüldü. Gerçek bir küme ortamında sonuçlar farklı olabilir.
