# Klasifikasi Diabetes dari Data BRFSS 2021

Proyek ini menggunakan machine learning untuk mengklasifikasikan status diabetes responden survei **CDC BRFSS 2021** ke dalam tiga kelas:

- **Non-diabetes**
- **Prediabetes**
- **Diabetes**

Eksperimen mencakup eksplorasi dan pembersihan data, rekayasa fitur, seleksi fitur, pelatihan beberapa model, serta evaluasi stacking ensemble.

## Dataset

Dataset yang digunakan adalah **CDC BRFSS Survey 2021**, tersedia di Kaggle:

- **Halaman dataset:** [CDC BRFSS Survey 2021 — Kaggle](https://www.kaggle.com/datasets/dariushbahrami/cdc-brfss-survey-2021/data)
- **Pembuat dataset Kaggle:** Dariush Bahrami
- **Sumber data survei:** Centers for Disease Control and Prevention (CDC)
- **Jika anda menginstall file dataset, ubah nama file menjadi:** `LLCP2021.csv`
- **Ukuran data pada notebook:** 438.693 baris dan 303 kolom

Dataset tidak disertakan dalam repository. Unduh melalui Kaggle, kemudian letakkan file CSV di folder `data/` dengan nama `LLCP2021.csv`.

Untuk mengunduh menggunakan script yang tersedia:

```bash
pip install kagglehub
python scripts/download_dataset.py
