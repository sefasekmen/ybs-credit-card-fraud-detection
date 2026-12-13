# Yapay Zekâ Destekli Kredi Kartı Dolandırıcılığı Tespiti

YBS bitirme projesi: ULB kredi kartı işlemlerinde dolandırıcılık tespiti için kural tabanlı yöntem, lojistik regresyon ve XGBoost karşılaştırması. Değerlendirme kronolojik veri bölmesiyle yapılır; temel ölçütler AP, PR-AUC ve F2'dir. Notebook ayrıca SHAP açıklamaları, kalibrasyon ve PaySim veri profili içerir.

## Depo içeriği

- `ULB_Fraud_Modelleme.ipynb`: Veri kontrolleri, modelleme, değerlendirme ve açıklanabilirlik.
- `Rapor_Fraud_Tespiti_Final.docx`: Proje raporu.
- `ulb_model_results.csv` ve `xgb_*.csv`: Model, kararlılık, bootstrap ve kalibrasyon sonuçları.
- `requirements.txt`: Çalışma ortamında kullanılan Python paket sürümleri.

## Çalıştırma

Python 3.12 kullanın. Windows PowerShell'de depo klasöründe:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Notebook'u VS Code'da açıp `.venv` Python ortamını kernel olarak seçin. Hücreleri sırasıyla çalıştırın.

## Veri dosyaları

Ham veri dosyaları boyut ve dağıtım koşulları nedeniyle depoya eklenmemiştir. Notebook'un tamamını çalıştırmak için proje ekibinin kullandığı yasal veri kopyalarını depo kök klasörüne şu adlarla yerleştirin:

- `creditcard.csv` — ULB kredi kartı fraud verisi.
- `PS_20174392719_1491204439457_log.csv` — PaySim simülatör verisi.

Dosyaların dağıtım koşullarını ve erişim şartlarını ilgili veri kaynağından kontrol edin. Veri dosyaları `.gitignore` ile dışarıda tutulur; kişisel veya lisans kısıtlı veri GitHub'a yüklenmemelidir.

## Sonuçları yorumlarken

ULB veri setindeki anonim PCA bileşenleri doğrudan iş anlamı taşımaz. İşlem tutarları gerçekleşmiş/net zarar veya önlenen kayıp olarak yorumlanmamalıdır. PaySim sentetik simülatör verisidir ve ULB sonuçlarıyla birleştirilmemelidir.
