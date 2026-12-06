# IDS modelinin INT8 nicemlemesi

CSE-CIC-IDS2018 ile eğitilmiş küçük bir FT-Transformer saldırı tespit modeli ONNX'e aktarılır, ONNX Runtime ile dinamik
ve statik INT8'e nicemlenir. Üç model test setinde doğruluk (accuracy, macro-F1, sınıf bazlı recall), dosya boyutu ve CPU
gecikmesiyle karşılaştırılır. Model Google Colab'da (T4 GPU) eğitildi; notebook varsayılan olarak bu ağırlıkları yükler.

- Kurulum: `pip install -r requirements.txt` (Python 3.12)
- Çalıştırma: `jupyter nbconvert --to notebook --execute --inplace ids_int8.ipynb` (ya da Jupyter'de baştan sona
  çalıştırın). Süre yaklaşık bir dakikadır. Gecikme ölçümü için bilgisayar şarja takılı olmalı ve başka ağır bir iş
  çalışmamalı; bellek azsa (yaklaşık 2 GB'tan az boş) veri yüklenirken MemoryError alınabilir.
- Çıktılar: `models/` (ONNX dosyaları), `sonuclar/sonuclar.csv` ve iki şekil. Rapor: `rapor.pdf`.

## Veri Seti ve Atıf

Bu çalışmada kullanılan **CSE-CIC-IDS2018** veri seti için kaynak gösterimi:

> A Realistic Cyber Defense Dataset (CSE-CIC-IDS2018) was accessed on 2026-12-06 from https://registry.opendata.aws/cse-cic-ids2018.

İlgili makale: Sharafaldin, I., Habibi Lashkari, A., & Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*. ICISSP, 108–116.
