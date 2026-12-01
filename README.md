# Dunnhumby Kupon Analizi

Bir market zincirinde kuponların çoğu kullanılmıyor. Bu projede **doğru haneyi**, **doğru kuponu** ve **kuponun gerçekten işe yarayıp yaramadığını** veriyle bulmaya çalıştık.

> Workintech veri analisti bootcamp'i (DATA0826.2) ekip projesi · Tansu Uludağ

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tansuuludag/dunnhumby-kupon-analizi/blob/main/notebooks/dunnhumby_kupon_analizi.ipynb)

📄 [Sunumun tamamı (PDF)](docs/DunnHummby_BI.pdf)

## Öne çıkan sonuçlar

| | |
|---|---|
| Kupon yanıt modeli (lojistik regresyon) | Hiç görmediği kampanyalarda **ROC AUC 0,80** (%95 GA 0,77–0,83) |
| En yüksek puanlı %20 hane | Kupon kullananların **%56'sını** yakalıyor (taban oran %14,5) |
| Kullanımı en güçlü açıklayan değişken | Hanenin kuponlu sepet oranı (rank-biserial r = 0,50) |
| Hipotez testleri | 12 birincil testten 9'unda H0 reddedildi (Benjamini-Hochberg, α = 0,05) |
| En güçlü ürün birlikteliği | Makarna ve sos, beklenenden **9,8 kat** sık birlikte alınıyor |
| Kuponun geri dönüşe etkisi | %29,9'a karşı %23,0; fark anlamlı değil (z = 1,36, p ≈ 0,17) |

![Kupon yanıt modeli](docs/images/model.png)
![Birliktelik analizi](docs/images/birliktelik.png)
![Öneri](docs/images/oneri.png)

## Veri
[Dunnhumby – The Complete Journey](https://www.dunnhumby.com/source-files/): 2.500 hanenin iki yıllık alışverişi, 8 tablo (işlemler, ürünler, kampanyalar, kuponlar, demografi).
Ham veri bu repoda yok; kaynağından indirilir.

## Mimari
BigQuery → dbt (temizlik ve modelleme) → Colab (istatistik ve ML) → Power BI (sunum)

dbt modelleri ekip reposunda: [UmitKargaci/Dunnhumby-Complete-Journey](https://github.com/UmitKargaci/Dunnhumby-Complete-Journey)

Araçlar: BigQuery, dbt, Python (pandas, statsmodels, scikit-learn, mlxtend), Power BI

## Yaptıklarımız
1. **Hane profili ve segmentasyon:** k-means ile 4 segment. k = 4, sadık müşterileri iki farklı davranışa ayırdığı için seçildi (büyük sepetli kuponcular ve sık gelen fiyat duyarlılar).
2. **Birliktelik analizi:** Makarna ve sos tesadüfen beklenenden 9,8 kat daha sık birlikte alınıyor (destek %2,6, güven %55). Kupon içeriği buna göre önerildi.
3. **Hipotez testleri:** Segmentler arası harcama ve kampanya yanıtı farkları.
4. **Kupon yanıt modeli:** Hangi hanenin kuponu kullanacağı tahmin edildi.
5. **Geri dönüş takibi:** Ziyaretleri düşen hanelerden kupon kullananların %29,9'u, kullanmayanların %23,0'ı eski düzenine döndü.

## Hipotez testleri
Her hipotezde H0 "ilişki / fark yok", H1 "ilişki / fark var". Birincil testi olan 12 ilişki tek aile olarak Benjamini-Hochberg ile düzeltildi; H0 reddedilemediğinde "ilişki yok" değil, "kanıt yetersiz" denildi. Her testte p-değerinin yanında etki büyüklüğü de raporlandı.

- **Kupon kullanımı (H1–H8):** Lojistik regresyon, standart hata hane ve kampanyaya göre iki yönlü kümelenmiş. Toplam harcama, kuponlu sepet oranı, kuponlu ürünü önceden alma, indirim derinliği, kampanya tipi ve segment anlamlı. Sepet sayısı ve son alışverişten geçen gün için kanıt yetersiz.
- **Gelecek harcama (H9–H11):** Spearman ve PPML. Geçmiş harcama (ρ = 0,77), son 13 haftanın payı ve market markası payı anlamlı.
- **Kupon kategorisi × segment (H15):** Poisson GLM, sunulan kupon offset. Segmentlerin kategori tercihi sunulandan farklı değil (p = 0,49).
- **Betimleyici (H12–H14):** Segment profilleri (Kruskal-Wallis, ε²) ve ürün birliktelikleri (Apriori). Gruplar veriden türetildiği için p-değeri yerine etki büyüklüğü raporlandı.

## Kupon yanıt modeli
Soru: **Kupon gönderilirse kullanılır mı?** Bu bir tahmin testi; model, hiç görmediği kampanyalarda kuponu kimin kullanacağını önceden bulabiliyor mu?

- **Doğrulama:** Zaman bazlı ayrım. Eğitim önceki kampanyalar, test sonraki 7 kampanya (2.098 satır). Ek olarak haneye göre gruplu 5 katlı çapraz doğrulama: ROC AUC 0,79 ± 0,02.
- **Karşılaştırma:**

| Model | ROC AUC | PR AUC | En iyi %20'de yakalama |
|---|---|---|---|
| Taban oran (sabit tahmin) | 0,50 | 0,15 | %7 |
| Yalnızca kampanya tipi | 0,60 | 0,18 | %10 |
| Tek değişken: kuponlu sepet oranı | 0,77 | 0,37 | %54 |
| **Lojistik regresyon (tam model)** | **0,80** | **0,47** | **%56** |
| HistGradientBoosting (kıyas) | 0,80 | 0,48 | %58 |

Ağaç tabanlı model aynı başarıyı verdi. Katsayıları yorumlanabildiği ve hipotez testleriyle aynı dili konuştuğu için lojistik regresyon seçildi.

## Sonuç ve sınırlar
Kupon kullananlarda geri dönüş daha yüksek, ancak fark istatistiksel olarak anlamlı değil (iki oran z testi, z = 1,36, p ≈ 0,17). Bu yüzden öneri, rastgele kontrol gruplu bir deneme: seçilen haneler ikiye bölünür, yarısına kupon gönderilir, sonuç ölçülür.

- **Segment kararlılığı:** Silhouette k ≥ 3'te 0,23–0,25 arasında; veride keskin kümeler yok, müşteriler bir süreklilik üzerinde. k = 4'ün bootstrap kararlılığı (ARI 0,61) k = 3 ve k = 5'ten düşük; segmentler iş yorumu için kullanıldı, kesin sınırlar olarak okunmamalı.
- **Gözlemsel veri:** Model kimin kullanacağını tahmin ediyor; kuponun harcamayı artırıp artırmadığını göstermiyor. Bunu yalnızca kontrol gruplu deneme ölçebilir.
