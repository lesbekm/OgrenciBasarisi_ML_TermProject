# Makine Öğrenmesi Dönem Projesi – Öğrenci Başarısı Tahmini

**Grup adı:** OgrenciBasarisi  
**Konu:** Veriden Karara: Üç Makine Öğrenmesi Modelinin Karşılaştırılması
**Problem:** Öğrencinin Portekizce dersini geçip geçmeyeceğinin (G3 ≥ 10) tahmini – iki sınıflı sınıflandırma
**Modeller:** Logistic Regression, SVM (RBF), Random Forest  
**Özellik seçimi / çıkarımı:** SelectKBest (Mutual Information, ANOVA F), SelectFromModel (L1-Logistic, Random Forest önem), PCA, LDA

## Grup üyeleri
| # | Ad Soyad | Öğrenci No |
|---|----------|-----------|
| 1 | Ecrin Özçelik | 300125013 |
| 2 | Manshuk Lesbek | 300125039 |
| 3 | Latife Şahin | 300125032 |

## Veri seti
- UCI Machine Learning Repository – Student Performance (ID 320), dosya: `student-por.csv`
- Adres: https://archive.ics.uci.edu/dataset/320/student+performance
- DOI: 10.24432/C5TG7T · Lisans: CC BY 4.0
- 649 satır, 33 sütun, `;` ayraçlı. Kopyası `data/student-por.csv` içinde yer alır.

## Klasör yapısı
```
ML_TermProject.ipynb   Açıklamalı, çalıştırılmış notebook (tüm kod + grafikler + yorumlar)
Rapor.pdf              Kısa proje raporu
ML_TermProject.pdf     Notebook'un yazdırılabilir PDF çıktısı
data/student-por.csv   Veri dosyası
figures/               Notebook'un ürettiği grafikler (EDA, özellik seçimi, PCA/LDA, Confusion Matrix)
results.json           Notebook'un ürettiği sonuç tabloları (raporda kullanıldı)
IsBolumu.md            Grup içi iş bölümü tablosu
requirements.txt       Kullanılan Python paketleri
```

## Çalıştırma adımları
1. Python 3.11+ kurulu olmalı (geliştirme Python 3.13 ile yapıldı).
2. Paketleri kurun:
   ```
   pip install -r requirements.txt
   ```
3. Bu klasörde Jupyter'i açın ve notebook'u baştan sona çalıştırın:
   ```
   jupyter notebook ML_TermProject.ipynb
   ```
   (Menü: *Kernel → Restart & Run All*.) Notebook, `data/student-por.csv` dosyasını göreli yol ile okur; klasör yapısı korunmalıdır.
4. Tüm rastgelelik `random_state=42` ile sabittir; sonuçlar her çalıştırmada aynıdır.

## Kütüphaneler
pandas, numpy, scikit-learn, matplotlib, seaborn, scipy, statsmodels (sürümler `requirements.txt` içinde).
