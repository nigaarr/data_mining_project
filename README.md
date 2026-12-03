# BSM461 Proje 1.A — Kredi Kartı Dolandırıcılık Analizi

> **BSM461** · Proje 1.A · Öğrenci No: **B231210560**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-orange?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)

Bu proje, **Kredi Kartı Dolandırıcılık Tespiti (Credit Card Fraud Detection)** veri seti üzerinde
uçtan uca bir veri bilimi çalışması sunmaktadır: keşifsel veri analizi (EDA), veri ön işleme ve
modelleme.

---

## 📌 İçindekiler

- [Veri Seti](#-veri-seti)
- [Proje Yapısı](#-proje-yapısı)
- [Kurulum](#-kurulum)
- [Kullanım](#-kullanım)
- [Yol Haritası](#-yol-haritası)
- [İletişim](#-iletişim)

---

## 📊 Veri Seti

**Kaynak:** [Credit Card Fraud Detection — Kaggle (ULB / MLOB)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Avrupa'daki kredi kartı işlemlerine ait 6 aylık gerçek verileri içerir. İşlemler 2013 Eylül ayında
gerçekleşmiştir ve aşırı sınıf dengesizliği ile birlikte dolandırıcılık vakaları barındırır.

| Özellik | Açıklama |
|---|---|
| Kayıt sayısı | 284.807 |
| Kolon sayısı | 31 |
| `Time` | İşlemin veri setindeki ilk işlemden saniye cinsinden uzaklığı |
| `V1` – `V28` | PCA ile dönüştürülmüş gizli özellikler |
| `Amount` | İşlem tutarı |
| `Class` | `1` = dolandırıcılık, `0` = normal |

**Önemli notlar:**

- Veri setinde **eksik değer bulunmamaktadır**; `V1–V28` PCA çıktısı olduğundan negatif değerler
  ve `Amount = 0` gibi değerler *gerçek* değerlerdir, eksik değer kodu değildir.
- **Sınıf dengesizliği** kritiktir: dolandırıcılık vakaları toplamın yalnızca ~**%0,17**'sidir.
- Ham CSV dosyası ~147 MB olduğundan GitHub 100 MB sınırına takılmamak için
  versiyon takibine alınmamıştır. Lütfen Kaggle'dan indirip `data/` klasörüne koyun.

## 🗂 Proje Yapısı

```
BSM461_Proje_1.A_B231210560/
├── README.md               ← bu dosya
├── requirements.txt        ← Python bağımlılıkları
├── .gitignore
├── data/
│   └── creditcard.csv      ← ham veri (Kaggle'dan indirilir, git'e eklenmez)
└── notebook/
    └── 01_veri_analizi_ve_onisleme.ipynb
```

## 🚀 Kurulum

```bash
# 1. Depoyu klonlayın
git clone https://github.com/nigaarr/BSM461_Proje_1.A_B231210560.git
cd BSM461_Proje_1.A_B231210560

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

| Adım | Defter | Durum |
|---|---|---|
| 1. Keşifsel Veri Analizi (EDA) | `01_veri_analizi_ve_onisleme.ipynb` | 🔄 Devam ediyor |
| 2. Veri Ön İşleme | `01_veri_analizi_ve_onisleme.ipynb` | 🔄 Devam ediyor |
| 3. Modelleme & Değerlendirme | `02_modelleme.ipynb` | 📅 Planlandı |

## 📬 İletişim

Herhangi bir soru veya geri bildiriminiz için GitHub üzerinden **issue** açabilirsiniz.
