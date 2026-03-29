🤖 JOKO V46 — AI XSS Scanner

Scanner XSS berbasis Python dengan fitur endpoint intelligence, auto parameter discovery, dan crawler ringan.
Dirancang untuk membantu pengujian keamanan web secara cepat dan efisien.

---

🔥 Features

- 🎯 XSS Scanner (GET & POST)
- 🧠 Auto Parameter Discovery (URL, form, JS)
- 🌐 Smart Crawler (auto eksplor endpoint)
- ⚡ Endpoint Classification (HIGH / MEDIUM / LOW)
- 🧪 Payload Injection Engine
- 📄 Auto save result ("result.txt")

---

📦 Installation

git clone https://github.com/USERNAME/joko-scanner.git
cd joko-scanner
pip install -r requirements.txt

---

🚀 Usage

python joko.py

Lalu pilih:

1 → Mulai Scan
2 → Keluar

Masukkan target:

https://example.com

---

🧠 Cara Kerja Singkat

1. Crawl halaman target
2. Cari parameter (URL, form, JS)
3. Inject payload XSS
4. Analisa response
5. Simpan hasil jika ditemukan

---

📁 Output

Hasil akan disimpan di:

result.txt

Format:

URL | TIPE XSS

---

⚙️ Requirements

- Python 3.x
- requests
- beautifulsoup4
- lxml

---

⚠️ Disclaimer

Tool ini dibuat hanya untuk:

- pembelajaran
- bug bounty
- testing pada sistem milik sendiri / yang diizinkan

Segala penyalahgunaan bukan tanggung jawab pembuat.

---

👨‍💻 Author

Developed by Izam

---

⭐ Support

Kalau suka tool ini:

- ⭐ Star repo
- 🍴 Fork
- 🛠️ Contribute

---

🚀 Version

v1.0 — Initial Release
