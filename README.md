# AI-Powered Automated ATS Screening System (n8n & Groq AI)

Proyek ini adalah sistem penyaringan CV otomatis (*Automated Tracking System*) berbasis *Event-Driven Architecture*. Sistem ini memanfaatkan **n8n** sebagai orkestrator utama untuk mendeteksi berkas baru, **PDF.co** sebagai parser teks, dan **Groq AI (Model: openai/gpt-oss-120b)** sebagai mesin pengevaluasi kompetensi kandidat secara objektif.

## 🛠️ Tech Stack & Alat
* **n8n.io** - Workflow Automation & Scheduler (Setiap 1 Menit)
* **Google Drive** - Repositori Penyimpanan & Manajemen Berkas CV Pelamar
* **PDF.co** - Document Text Extraction (Parser PDF ke Teks)
* **Groq AI (openai/gpt-oss-120b)** - Large Language Model dengan kapasitas 120B parameter untuk evaluasi kompetensi tingkat tinggi secara presisi
* **JavaScript (n8n Node Code)** - Pemformatan Data JSON & Logika Keputusan Akhir
* **Telegram Bot API** - Notifikasi Laporan Hasil Screening Real-time ke Rekruter

## 🧠 Kenapa Menggunakan Model `openai/gpt-oss-120b`?
Dalam pengembangan sistem ini, pengujian dengan model skala kecil menunjukkan kegagalan dalam konsistensi format output dan pemahaman kriteria yang kompleks. Dipilihlah model **openai/gpt-oss-120b** via Groq karena:
1. **High Reasoning Capacity:** Mampu membedah skill spesifik (Customer Service & Leadership) secara kontekstual, bukan sekadar mencocokkan kata kunci (*keyword matching*).
2. **Strict Output Integrity:** Menjamin *output* data terstruktur (JSON) yang dikirim ke node pemroses kode JavaScript n8n selalu valid dan tidak *error*.
3. **Ultra-Low Latency:** Menggunakan infrastruktur Groq LPU sehingga model sebesar 120B tetap mampu memproses evaluasi CV dalam hitungan detik.

## 🔄 Cara Menggunakan Workflow Ini
1. Unduh file `ats-screening-n8n-bot.json` yang ada di repositori ini.
2. Buka kanvas n8n kamu, buat *Workflow* baru.
3. Klik menu di pojok kanan atas, lalu pilih **Import from File** dan pilih file JSON yang sudah diunduh tadi.
4. Sesuaikan *Credentials* untuk Google Drive, PDF.co, Groq (API Key), dan Telegram Bot kamu.
5. Nyalakan saklar **Active** di n8n untuk menjalankan otomatisasi 24/7.
