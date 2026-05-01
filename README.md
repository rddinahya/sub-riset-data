Amber-Electricity-Task-Subriset-Data — Preprocessing
Repositori ini berisi alur kerja (workflow) preprocessing data untuk dataset kelistrikan global bulanan yang disediakan oleh Ember Climate. Fokus utama dari notebook ini adalah membersihkan, mentransformasi, dan menyiapkan data agar siap digunakan untuk analisis statistik dan visualisasi lebih lanjut.

📊 Dataset Overview
Sumber: Ember Global Electricity Data — Monthly Long Format

Penyedia Data: Ember Climate

Format: CSV (Long Format)

Cakupan: Data bulanan mengenai pembangkitan listrik, emisi sektor tenaga listrik, permintaan, dan harga listrik dari berbagai negara dan wilayah (region).

🛠️ Langkah Preprocessing
Proyek ini melakukan serangkaian transformasi data untuk memastikan akurasi analisis:

Transformasi Waktu: Konversi kolom Date ke tipe datetime dan ekstraksi fitur turunan seperti Year, Month, Quarter, dan YearMonth.

Penanganan Geografis: * Pengisian nilai kosong pada kolom ISO 3 code, Continent, dan Ember region untuk baris bertipe wilayah (Region).

Pemisahan dataset menjadi df_countries (untuk komparasi antar negara) dan df_regions (untuk agregat global/regional) guna menghindari double counting.

Manajemen Missing Values: * Menandai baris dengan Value kosong tanpa menghapusnya untuk transparansi analisis.

Menandai ketersediaan data Year-on-Year (YoY).

Fitur Tambahan (Flagging):

is_provisional: Menandai data 12 bulan terakhir yang kemungkinan besar akan direvisi oleh Ember.

is_incomplete_country: Menandai negara yang baru memiliki data di atas tahun 2019 (late starters).

is_price_data: Memisahkan kategori harga listrik (EUR/MWh) dari kategori energi lainnya.

Fungsi Helper: Menyediakan fungsi get_granular(), get_aggregate(), dan get_total_generation() untuk memudahkan filter level data tanpa risiko salah hitung.

📂 Struktur File
Amber-Electricity-Task-Subriset-Data-Preprocessing.ipynb: Notebook utama berisi kode pembersihan data.

ember_electricity_preprocessed.csv: Hasil akhir data yang sudah bersih (seluruh kolom).

ember_electricity_countries.csv: Subset data khusus untuk level negara.

ember_electricity_regions.csv: Subset data khusus untuk level wilayah/blok ekonomi.