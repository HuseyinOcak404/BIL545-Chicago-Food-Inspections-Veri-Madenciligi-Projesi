# BIL545-Chicago-Food-Inspections-Veri-Madenciligi-Projesi
Üsküdar Üniversitesi BIL545 Veri Madenciliğinde İleri Konular dersi kapsamında Chicago Gıda Denetimleri veri kümesi üzerinde veri sızıntısı kontrolü, zaman duyarlı sınıflandırma ve birliktelik analizi.

---

# Chicago Gıda Denetimlerinde Başarısızlık Riskinin Öngörülmesi ve Örüntü Analizi
## Proje Özeti
Bu çalışmada *Chicago Department of Public Health (CDPH)* tarafından 2010–2026 yılları arasında gerçekleştirilen **319.105** gıda denetimi kaydı incelenmiştir. Fiili denetim içermeyen kayıtlar elendikten sonra kalan **273.907** denetim (`%77.57` Geçti, `%22.43` Kaldı) üzerinde sızıntısız ön işleme hatları, topluluk sınıflandırma modelleri, çok boyutlu veri küpü ve hedef odaklı birliktelik kuralları madenciliği uygulanmıştır.


* **Kurum:** Üsküdar Üniversitesi, 
> BIL545 · Veri Madenciliğinde İleri Konular · 2026–2027 Güz · Üsküdar Üniversitesi — Fen Bilimleri Enstitüsü — Bilgisayar Mühendisliği Yüksek Lisans Programı
> Bu dosya grubun GitHub deposunun ana sayfasıdır.

## Grup

| Üye | Öğrenci no |
|---|---|
| Hüseyin Ocak | 234309029 |

- **Grup adı:** Tek Kişilik Çalışma (Hüseyin Ocak)
- **İletişim sorumlusu:** Hüseyin Ocak (huseyin.ocak@st.uskudar.edu.tr)
- **Grup tipi:** 1–3 kişi (Temel kapsam)
- **Konu 9.20:** Chicago Gıda Denetimleri (*City of Chicago Food Inspections*)
- **Ders Sorumlusu:** Dr. Selma Güzel

---

# Soru

Chicago'daki gıda işletmelerinin risk sınıfı, denetim türü, konumu ve geçmiş denetim performansı kullanılarak bir işletmenin hijyen denetiminden kalıp kalmayacağı denetim öncesinde öngörülebilir mi ve bu tahmin belediye denetim ekiplerinin önceliklendirme kararına nasıl destek olabilir?

---

# Veri

| | |
|---|---|
| **Veri kümesi** | City of Chicago Food Inspections (Konu 9.20) |
| **Kaynak** | https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5 |
| **Lisans** | Kamu Malı / Açık Veri (City of Chicago Open Data Terms of Use) |
| **Boyut** | 319.105 satır × 17 sütun (fiili denetim sonrası temizlenmiş: 273.907 satır × 15 sütun) |
| **Hedef değişken** | `Target` (`Results` sütunundan türetildi: `Fail` = 1 [%22.43], `Pass` ve `Pass w/ Conditions` = 0 [%77.57]) |

**Verinin indirilmesi:** Veri bu depoda yoktur. Defter çalıştırıldığında ilk kod hücresindeki resmi API bağlantısı (`https://data.cityofchicago.org/api/views/4ijn-s7e5/rows.csv?accessType=DOWNLOAD`) üzerinden otomatik olarak indirilir ve yerel önbelleğe (`chicago.parquet`) alınır.

---

# Depo yapısı
.
├── README.md
├── proje1/
│   └── BIL545_Proje1_HuseyinOcak.ipynb
└── proje2/
└── (Proje 2 döneminde eklenecektir)

---

# Çalıştırma

1. Defteri Colab'da açın: [Proje 1 Colab Bağlantısı]
2. Veriyi yukarıdaki adımlarla otomatik olarak yükleyin (ek dosya yüklemesi gerekmez).
3. **Çalışma Zamanı → Tümünü çalıştır.** Kütüphane sürümleri defterin ilk hücresinde yazdırılır (`Python 3.13.18`, `pandas 2.2.3`, `numpy 2.4.6`, `scikit-learn 1.6.1`).
4. Veri kümesi çalışma anında City of Chicago Açık Veri Portalı üzerinden otomatik çekilmektedir; ek bir yerel veri dosyası gerektirmez.

---

# Sonuç özeti

### Proje 1 (vize)
- **Baseline:** `DummyClassifier(strategy='prior')` — PR-AUC: `0.2101 ± 0.0001`, ROC-AUC: `0.5000 ± 0.0000` (5×2 Tekrarlı Katmanlı CV)
- **En iyi model:** `HistGradientBoostingClassifier` — PR-AUC: `0.3608 ± 0.0093`, ROC-AUC: `0.6869 ± 0.0031`
- **Sızıntı deneyi:** Ön işleme ve `TargetEncoder` adımlarının tüm veriye uygulandığı sızıntılı kurulumda PR-AUC `0.3439 ± 0.0280` çıkarken, tüm dönüşümlerin `Pipeline` içine hapsedildiği doğru kurulumda `0.3291 ± 0.0238` elde edilmiş; test katı bilgisinin sızmasının skoru yapay olarak şişirdiği gösterilmiştir.
- **Önemli bulgular:**
  - Denetim sonrası yazılan `Violations` metni çıkarılmış, işletme tarihçesi `License #` üzerinden `shift(1)` ile yalnızca geçmişe bakacak şekilde türetilmiştir.
  - `Facility Type` eksik iken denetimden kalma oranının `%22.34`'ten `%52.96`'ya yükseldiği tespit edilmiş ve `add_indicator=True` ile modele kazandırılmıştır.
  - HGB ve Random Forest modelleri arasındaki fark McNemar testi ile sınanmış ($\chi^2 = 0.3806, p = 0.5373$) ve istatistiksel olarak anlamlı fark bulunmadığı için hız avantajı nedeniyle HGB Proje 2'ye aktarılmıştır.

### Proje 2 (final)
- **Proje 1'den düzeltilenler:** (9. haftada eklenecektir)
- **Bölüm bulguları:** (9. haftada eklenecektir)
- **Sınırlılıklar:** (9. haftada eklenecektir)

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

---

# Katkı beyanı

| Üye | Çalıştığı alt başlıklar ve işler | Sunumda anlattığı alt başlık |
|---|---|---|
| Hüseyin Ocak | Tüm çalışma (Bölüm 1.1–1.7: Veri künyesi, EDA, eksiklik/sızıntı analizleri, Weka kontrolü; Bölüm 2.1–2.5: Model karşılaştırma, Nested CV, McNemar testi; Bölüm 3.1–3.4: OLAP küpü, Simpson paradoksu, FP-Growth/Apriori ve Weka doğrulaması; Varsayım defteri ve raporlama) | Tüm bölümler (Bölüm 1, Bölüm 2 ve Bölüm 3) |

---

# Yapay zekâ beyanı

Bu çalışmada kod iskeletlerinin hızlandırılması, hata ayıklama (debugging), görselleştirme biçimlendirmesi ve akademik metinlerin dil/akış kontrolü aşamalarında büyük dil modeli tabanlı yapay zekâ araçlarından (Google Gemini) yararlanılmıştır. Tüm veri ön işleme kararları, sızıntı kontrolleri, deney tasarımları ve elde edilen istatistiksel bulguların yorumlanması öğrenci tarafından doğrulanmış ve Weka 3.8.6 ortamında bağımsız olarak test edilmiştir.

---

# Kaynaklar

Kaufman, S., Rosset, S., Perlich, C. ve Stitelman, O. (2012). Leakage in data mining: Formulation, detection, and avoidance. ACM Transactions on Knowledge Discovery from Data, 6(4), 1–21.
Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. Neural Computation, 10(7), 1895–1923.
Wu, T., Chen, Y. ve Han, J. (2010). Re-examination of interestingness measures in pattern mining: A unified framework. Data Mining and Knowledge Discovery, 21(3), 371–397.
Veri Kaynağı: City of Chicago Open Data Portal — Food Inspections Dataset (https://data.cityofchicago.org/d/4ijn-s7e5).

---
---

* **Ana Defter:** [`proje1/BIL545_Proje1.ipynb`](proje1/BIL545_Proje1.ipynb)
