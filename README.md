# BSM429 Proje 1.A — Kredi Kartı Dolandırıcılık Analizi

> **BSM461** · Proje 1.A
> Nigar Abdullayeva: **B231210561**
> Rafig Abdullayev: **B231210566**
> Cavid Ahmadzade: **B231210560**


Bu proje, **Kredi Kartı Dolandırıcılık Tespiti (Credit Card Fraud Detection)** veri seti üzerinde
uçtan uca bir veri bilimi çalışması sunmaktadır

---

## 📊 Veri Seti

**Kaynak:** [Credit Card Fraud Detection — Kaggle (ULB / MLOB)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Avrupa'daki kredi kartı işlemlerine ait 6 aylık gerçek verileri içerir. İşlemler 2013 Eylül ayında
gerçekleşmiştir ve aşırı sınıf dengesizliği ile birlikte dolandırıcılık vakaları barındırır.

**Önemli notlar:**
- Ham CSV dosyası ~147 MB olduğundan GitHub 100 MB sınırına takılmamak için
  versiyon takibine alınmamıştır. Lütfen Kaggle'dan indirip `data/` klasörüne koyun.

## 🗂 Proje Yapısı

```
BSM461_Proje_1.A_B231210560/
├── README.md               
├── requirements.txt        
├── .gitignore
├── data/
    └── creditcard.csv      ← ham veri 
    └── X_test_scaled.csv
    └── X_train_scaled.csv
    └── y_test.csv
    └── y_train.csv
└── notebook/
    └── 01_veri_analizi.ipynb
    └── 02_veri_onisleme.ipynb
    └── 03_denetimsiz_analiz_olap.ipynb
    └── 04_Siniflandirma.ipynb
    └── 05.ipynb
```

## 🚀 Kurulum

```bash
# 1. Depoyu klonlayın
git clone https://github.com/nigaarr/data_mining_project.git
cd data_mining_project

# 2. Sanal ortam oluşturun ve etkinleştirin
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS

# 3. Bağımlılıkları kurun
pip install -r requirements.txt
```

Veri setini [Kaggle sayfasından](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) indirin
ve `creditcard.csv` dosyasını `data/` klasörüne yerleştirin.

## 💻 Kullanım

```bash
jupyter lab notebook/
```

Defterleri sırasıyla çalıştırın. Her defter kendi içinde açıklama hücreleriyle
(bölüm başlıları ve yorumlarla) anlatılmıştır.


## 🗺 Yol Haritası

| Adım | Defter | Sorumlu Kişi |
|---|---|---|
| 1. Keşifsel Veri Analizi (EDA) | `01_veri_analizi.ipynb` | Nigar Abdullayeva |
| 2. Veri Ön İşleme | `02_veri_onisleme.ipynb` | Nigar Abdullayeva |
| 3. Bir Denetimsiz Analiz| `03_bir_denetimsiz_analiz_olap_pivot.ipynb` | Javid Ahmadzada|
| 4. Sınıflandırma Modellemesi | `04_siniflandirma_modelleri.ipynb` | Javid Ahmadzada |
| 5. Değerlendirme ve Model Karşılaştırması | `05_degerlendirme_ve_karsilastirma.ipynb` | Javid Ahmadzada |


