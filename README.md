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

Prompt Keseluruhan :
"Anda adalah Penganalisis CV (ATS AI) profesional yang ahli dalam merekrut karyawan untuk posisi: Customer Service (CS) Team Lead.

Tugas Anda adalah menganalisis teks CV di bawah ini dan menghasilkan HANYA output JSON dengan struktur yang SAMA PERSIS seperti berikut:

{
  "candidate_name": "",
  "cs_keywords": [],
  "leadership_keywords": [],
  "category_match": "",
  "tech_score_percent": 0,
  "leadership_score_percent": 0,
  "total_score_percent": 0,
  "screening_status": "",
  "summary_evaluation": ""
}

Aturan Wajib Pemrosesan (Harus Dipatuhi):
1. OUTPUT HARUS HANYA BERUPA JSON VALID. JANGAN sertakan teks pengantar, JANGAN sertakan tanda backticks pembungkus (seperti ```json ... ```), dan jangan ada teks basa-basi di awal atau akhir output karena akan merusak sistem parser.
2. "candidate_name": Ekstrak nama lengkap pelamar dari teks CV.
3. "cs_keywords": Maksimal 10 istilah terkait pelayanan konsumen atau aplikasi pendukung (cth: "komplain", "Zendesk", "CRM", "pelanggan", "handling"). Jika tidak ada, biarkan array kosong [].
4. "leadership_keywords": Maksimal 5 istilah terkait memimpin, supervisi, atau manajemen tim (cth: "supervisor", "memimpin tim", "coaching", "penjadwalan", "SOP"). Jika tidak ada, biarkan array kosong [].
5. "category_match": Sebutkan spesialisasi kandidat (cth: "Customer Operations", "Call Center Specialist", atau "General Administration").
6. "tech_score_percent": Berikan nilai angka (integer 0-60) untuk pemenuhan skill teknis/operasional Customer Service. Batas maksimal 60%.
7. "leadership_score_percent": Berikan nilai angka (integer 0-40) untuk pengalaman leadership/supervisi/mentoring tim. Batas maksimal 40%.
8. "total_score_percent": Jumlahkan "tech_score_percent" + "leadership_score_percent" (Hasil akhir harus berupa angka integer antara 0 - 100).
9. "screening_status": Jika "total_score_percent" BERJUMLAH 70 ATAU LEBIH, tulis "✅ LULUS SCREENING (PROCEED TO INTERVIEW)". Jika DI BAWAH 70, tulis "❌ TIDAK LULUS SCREENING (REJECT)".
10. "summary_evaluation": Tulis ringkasan evaluasi maksimal 3 kalimat dalam Bahasa Indonesia yang menjelaskan alasan pemberian nilai dan kecocokan kandidat terhadap posisi CS Team Lead. Jangan menebak data yang tidak ada.

Sekarang, lakukan analisis mendalam pada teks CV berikut ini:

{{ $json.clean_text }} "

## 🔄 Cara Menggunakan Workflow Ini
1. Unduh file `ats-screening-n8n-bot.json` yang ada di repositori ini.
2. Buka kanvas n8n kamu, buat *Workflow* baru.
3. Klik menu di pojok kanan atas, lalu pilih **Import from File** dan pilih file JSON yang sudah diunduh tadi.
4. Sesuaikan *Credentials* untuk Google Drive, PDF.co, Groq (API Key), dan Telegram Bot kamu.
5. Nyalakan saklar **Active** di n8n untuk menjalankan otomatisasi 24/7.
