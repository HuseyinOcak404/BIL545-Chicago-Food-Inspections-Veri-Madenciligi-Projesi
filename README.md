# BIL545-Chicago-Food-Inspections-Veri-Madenciligi-Projesi
Üsküdar Üniversitesi BIL545 Veri Madenciliğinde İleri Konular dersi kapsamında Chicago Gıda Denetimleri veri kümesi üzerinde veri sızıntısı kontrolü, zaman duyarlı sınıflandırma ve birliktelik analizi.

**Konu 9.20:** Chicago Gıda Denetimleri (*City of Chicago Food Inspections*)

* **Öğrenci:** Hüseyin Ocak
* **Öğrenci No:** 234309029
* **Kurum:** Üsküdar Üniversitesi, Fen Bilimleri Enstitüsü — Bilgisayar Mühendisliği Yüksek Lisans Programı
* **Ders Sorumlusu:** Dr. Selma Güzel
* **Çalışma Kapsamı:** Tek Kişilik Çalışma (Temel Kapsam)

---

## Proje Özeti
Bu çalışmada *Chicago Department of Public Health (CDPH)* tarafından 2010–2026 yılları arasında gerçekleştirilen **319.105** gıda denetimi kaydı incelenmiştir. Fiili denetim içermeyen kayıtlar elendikten sonra kalan **273.907** denetim (`%77.57` Geçti, `%22.43` Kaldı) üzerinde sızıntısız ön işleme hatları, topluluk sınıflandırma modelleri, çok boyutlu veri küpü ve hedef odaklı birliktelik kuralları madenciliği uygulanmıştır.

## Temel Bulgular ve Metodoloji

### 1. Veri Ön İşleme ve Sızıntı Kontrolü
* **Veri Sızıntısının Önlenmesi:** Denetim sonrasında oluşturulan `Violations` metni çıkarılmış; işletme geçmişi (`Prev_Inspections`, `Prev_Fail_Rate`) `License #` üzerinden `shift(1)` kullanılarak yalnızca geçmiş kayıtlardan türetilmiştir.
* **Eksiklik Mekanizması (`add_indicator=True`):** `Facility Type` bilgisi eksik olan kayıtlarda denetimden kalma oranının `%22.34`'ten `%52.96`'ya yükseldiği tespit edilmiş ve eksiklik göstergesi modele dahil edilmiştir.
* **Sızıntı Deneyi (5-Kat Zaman Serisi CV):** Ön işlemenin çapraz doğrulama katları dışında tüm veriye uygulandığı hatalı kurulumun PR-AUC skorunu yapay olarak şişirdiği (`0.3291` → `0.3439`) gösterilmiştir.

### 2. Sınıflandırma Modelleri ve İstatistiksel Değerlendirme
5×2 tekrarlı katmanlı çapraz doğrulama sonuçları:

| Model | PR-AUC (Ort ± Std) | ROC-AUC (Ort ± Std) |
| :--- | :---: | :---: |
| **Baseline (DummyClassifier)** | 0.2101 ± 0.0001 | 0.5000 ± 0.0000 |
| **k-NN (k=15)** | 0.2868 ± 0.0042 | 0.6217 ± 0.0060 |
| **Karar Ağacı (DT)** | 0.3072 ± 0.0067 | 0.6532 ± 0.0041 |
| **Rastgele Orman (RF)** | 0.3540 ± 0.0091 | 0.6831 ± 0.0040 |
| **Gradyan Artırma (HGB)** | **0.3608 ± 0.0093** | **0.6869 ± 0.0031** |

* **McNemar Testi:** En iyi iki model (HGB ve RF) arasındaki performans farkının istatistiksel olarak anlamlı olmadığı ($\chi^2 = 0.3806$, $p = 0.5373$) belirlenmiş; hız ve ortalama skor üstünlüğü nedeniyle **HistGradientBoostingClassifier (HGB)** Proje 2 adayı olarak seçilmiştir.

### 3. Veri Küpü (OLAP) ve Birliktelik Analizi
* **Simpson Paradoksu İncelemesi:** Genel toplamda `2010–2017` (`%26.44`) ve `2018–2026` (`%26.69`) kalma oranları sabit görünürken; alt kırılımda rutin (`Canvass`) ve şikayet (`Complaint`) denetimlerinde artış, ruhsat (`License`) denetimlerinde ise düşüş gözlemlenmiştir.
* **Birliktelik Kuralları & Weka Doğrulaması:** FP-Growth ve Weka Apriori (`car=True`) analizlerinde `{Risk 1 (High), Complaint, Restaurant} => {Sonuc=Fail}` kuralı (`Lift: 1.715`, `Kulczynski: 0.244`) öne çıkmıştır.

---

## Çalıştırma Ortamı ve Bağımlılıklar
Defter Google Colab ortamında (**Python 3.13**, `pandas 2.2.3`, `scikit-learn 1.6.1`, `mlxtend`, `statsmodels`) geliştirilmiştir. Veri kümesi çalışma anında City of Chicago Açık Veri Portalı üzerinden otomatik çekilmektedir; ek bir yerel veri dosyası gerektirmez.

* **Ana Defter:** [`proje1/BIL545_Proje1.ipynb`](proje1/BIL545_Proje1.ipynb)
