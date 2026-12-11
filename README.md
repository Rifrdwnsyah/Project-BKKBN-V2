# Validasi Dokumen Kepegawaian

Aplikasi Streamlit untuk memvalidasi dokumen kepegawaian (PDF). Pegawai mengunggah dokumen, sistem membaca teksnya dengan OCR, mengekstrak data penting, lalu mencocokkannya dengan data yang diisi. Admin memeriksa hasilnya dan memutuskan menerima atau menolak pengajuan.

Kategori dokumen yang didukung: Kursus, Diklat, Jabatan, Golongan, PNS, dan CPNS.

## Cara kerja

1. **OCR** (`ocr.py`): memakai text layer PDF jika ada (PyMuPDF). Jika tidak ada, halaman dibaca dengan PaddleOCR, lalu noise hasil OCR dibersihkan.
2. **Ekstraksi** (`extractor.py`): mengambil tanggal, nomor SK, jabatan, golongan, tahun diklat, serta konteks PNS/CPNS.
3. **Validasi** (`rules.py`, `similarity.py`): membandingkan data hasil ekstraksi dengan isian pegawai sesuai aturan per kategori.
4. **Pipeline** (`pipeline.py`): menjalankan langkah 1–3 secara berurutan.
5. **Antarmuka** (`app.py`): halaman Pegawai untuk mengunggah dan halaman Admin untuk verifikasi.

## Menjalankan

Butuh Python 3.12.

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Saat pertama kali dijalankan, PaddleOCR mengunduh modelnya, jadi butuh koneksi internet dan waktu tunggu yang agak lama.

Jika `pip` gagal memasang `paddlepaddle`, ikuti petunjuk instalasi resmi PaddlePaddle untuk sistem operasi Anda, lalu jalankan `pip install -r requirements.txt` lagi.

## Batas dokumen

- Ukuran file maksimal 10 MB (`server.maxUploadSize` di `.streamlit/config.toml`).
- Maksimal 20 halaman per PDF (`MAX_PDF_PAGES` di `app.py`).

## Keterbatasan

- Data pengajuan hanya tersimpan di sesi browser (`st.session_state`). Data hilang saat halaman di-refresh, dan Admin hanya melihat pengajuan dari sesi yang sama.
- Peran Admin dipilih dari sidebar tanpa login.
