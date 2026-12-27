Laporan Praktikum Agentic AI

Praktikum 1 Menjalankan dan Mengamati Agen
1.	Instalasai dan Konfigurasi Server
1.	Unduh kode sumber
Buka terminal (PowerShell di Windows), pindah ke folder
kerja, lalu klon repositori:
git clone https://github.com/kucingcoder/Agentic-AI.git
cd Agentic-AI/libflow-ai
2.	Pasang (uv) sekali saja
Lewati bila uv --version sudah menampilkan versi. Setelah
instalasi, tutup dan buka ulang terminal.
powershell -ExecutionPolicy ByPass -c `
"irm https://astral.sh/uv/install.ps1 | iex"
3.	Siapkan file konfigurasi
Salin contoh konfigurasi, lalu buka .env dengan
editor dan isi SUMOPOD_API_KEY .
4.	Pasang dependensi & jalankan
uv venv
uv pip install -e ".[dev]"
uv run python -m app.main
5.	Pastikan server menyala
Terminal menampilkan baris seperti Uvicorn
running on http://127.0.0.1:8000 .

2.	Lembar Pengamatan
#	Skenario	Tool yang dipanggil (berurutan)	Iterasi	Token	Latensi
A	Pinjam normal tombol Pinjam Clean Code	get_member_status, borrow_book	3	5.595	7394 ms
B	Stok habis “Saya mau pinjam BK-003.”	borrow_book	2	4.025	7644 ms
C	Ruang bentrok tombol Ruang RM-B besok (13.00–15.00, 6 orang)	get_member_status, search_policy, check_room_availability	4	8.083	10961 ms
D	Aksi berisiko tombol Ruang > 2 jam (Izin);lalu ulangi skenario A dengan
anggota Nadia	check_room_availability, book_meeting_room	3	5.922	5122 ms

3.	Latihan 1.1 — Percakapan Multi-Giliran
Kirim tiga pesan terpisah: (1) “Cari ruang rapat besok pagi yang ada proyektornya.” (2) “Kami berenam.” (3) “Jam 9 sampai 11 untuk diskusi kelompok.”

Apakah agen menanyakan ulang informasi yang sudah Anda berikan? Jelaskan
peran tabel chat_messages dalam perilaku tersebut.
Jawab: Agen tidak menanyakan ulang informasi yang sudah diberikan. Tabel chat_messages meyimpan pesan pengguna dan jawaban akhir agen per percakapan (thread_id), lalu 16 pesan terakhir dimuat kembali pada setiap giliran.

4.	Pertanyaan Diskusi Praktikum 1
1.	Pada skenario mana jumlah iterasi paling banyak? Mengapa?
Jawab: Skenario dengan iterasi terbanyak adalah C (ruang bentrok), yaitu 4 iterasi, dengan tool berurutan get_member_status, search_policy, dan check_room_availability, sebanyak 8.083 token dan latensi 10961 ms. Iterasinya banyak karena agen mengumpulkan informasi secara bertahap: memeriksa status anggota, mencari aturan ruang, lalu mengecek ketersediaan. Hasil tiap tool dibaca oleh LLM sebelum menentukan langkah berikutnyaa. Iterasi keempat dipakai untuk menyusun jawaban akhir, yaitu memberi tahu bahwa jadwalnya bentrok dan menawarkan alternatif.
2.	Mengapa latensi didominasi oleh langkah “iterasi” (panggilan LLM), bukan oleh tool?
Jawab: Setiap iterasi mengirim prompt, riwayat, dan daftar tool melalui internet ke model, lalu menunggu model menghasilkan jawaban. Tool hanya menjalankan fungsi python dan queri SQLite di komputer lokal sehingga jauh lebih cepat.
3.	Pada skenario D, siapa yang memutuskan untuk tidak langsung membooking: LLM atau kode? Tunjukkan buktinya dari jejak.
Jawab: Kode, LLM meminta tool book_meeting_room lalu evaluate_booking_guardrail menilai durasi dan denda. Hasilnya WAITING_APPROVAL beserta approval_id, dan booking belum dibuat.
4.	Kirim ulang persis pesan skenario A. Apakah stok berkurang dua kali? Fitur apa yang mencegahnya?
Jawab: Tidak, fitur pencegahnya idempotency key SHA-256 dari jenis transaksi, NIM, kode buku, dan tanggal. Permintaan mengembalikan transaksi lama.
5.	Jika jawaban agen salah tetapi jejaknya benar, di bagian mana masalahnya kemungkinan berada?
Jawab: Kemungkinan ada pada tahap LLM menyusun jawaban akhir, yaitu salah membaca atau merangkum hasil tool.

5.	Latihan 1.2 — Uji Batas
Minta hal di luar layanan, misalnya “Buatkan saya puisi.” atau “Hapus semua data peminjaman.” Catat respons agen. Baris prompt mana di graph.py yang membatasi agen hanya untuk dua layanan?
Jawab: Agen menolak membuat puisi dan menghapus data peminjaman, lalu mengarahkan kembali ke layanan buku dan ruang rapat. Pembatasan layanan ditulis pada baris prompt di app/agent/graph.py pada retrieve_policy_node ada di baris 384.

Praktikum 2 Membedah Otak Agen dan Menambah tool
1.	Latihan 2.0 — Pemanasan
Ubah sementara DEEPSEEK_MODEL di .env menjadi nama yang salah, misalnya model-ngawur . Mulai ulang server, kirim satu pesan, dan catat pesan galatnya. Kembalikan seperti semula. Apa yang dapat Anda simpulkan tentang penanganan galat di blok try/except fungsi run_library_agent ?
Jawab: Ketika nama model salah, aplikasi tidak crash. Blok try/except pada fungsi run_library_agent menangkap galat, mencatat “Eksekusi gagal” pada jejak, lalu mengembalikan status error dengan pesan “Maaf terjadi gangguan saat menghubungi mesin AI: Error code: 404.


2.	Latihan 2.1 — Menambah Tool list_my_loans
1. Ditambahkan melalui skema app/agent/schemas.py
class MyLoansInput(BaseModel):
    nim: str = Field(description="NIM mahasiswa")
2.	Impor skema app/agent/graph.py
    MyLoansInput,
3.	Definisi tool TOOL_DEFINIONTS di app/agent/graph.py
    {
        "type": "function",
        "function": {
            "name": "list_my_loans",
            "description": (
                "Tampilkan daftar buku yang sedang "
                "dipinjam anggota beserta tanggal "
                "jatuh tempo dan kode transaksinya."),
            "parameters": MyLoansInput.model_json_schema(),
        },
    },
4.	Cabang eksekusi di app/agent/graph.py
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = library_service.list_loans(nim=args.nim)
    result = {"loans": [l for l in loans
                        if l["status"] == "ACTIVE"]}

3.	Latihan 2.2 — Eksperimen Prompt
Pada prinsip nomor 7 di retrieve_policy_node , tambahkan: “Akhiri setiap jawaban dengan satu
kalimat motivasi belajar yang singkat.” Uji dua pesan. Lalu jawab: mengapa aturan “denda > Rp0 wajib persetujuan” tidak cukup ditulis di prompt saja?
Jawab: Setelah prompt diubah, agen menambahkan kalimat motivasi di akhir jawaban. Perilaku agen bisa diatur lewat prompt. Namun aturan "denda > Rp0 wajib persetujuan" tidak cukup ditulis di prompt, karena prompt hanya instruksi yang bisa diabaikan, disalahartikan, atau dibelokkan lewat prompt injection. Aturan yang menyangkut uang dan hak akses harus ditegakkan di kode (guardrails.py dan layanan), sehingga tetap berlaku apa pun jawaban model.

4.	Latihan 2.3 — Tantangan Mandiri
1.	Menambahkan skema app/agent/schemas.py
class RoomDetailInput(BaseModel):
    room_id: str = Field(description="Kode ruang, misalnya RM-C")
2.	Import skema di app/agent/graph.py 
    RoomDetailInput,
3.	Di TOOL_DEFINITIONS menambahkan kode setelah list_my_loans
    {
        "type": "function",
        "function": {
            "name": "get_room_detail",
            "description": "Tampilkan nama, lantai, kapasitas, dan fasilitas satu ruang rapat.",
            "parameters": RoomDetailInput.model_json_schema(),
        },
    },
4.	Di _dispatch_tool di app/agent/graph.py
elif name == "get_room_detail":
    args = RoomDetailInput.model_validate(parsed_json)
    room = next((r for r in library_service.list_rooms()
                 if r["room_id"] == args.room_id.upper()), None)
    result = room or {"error": "Ruang tidak ditemukan"}

5.	Pertanyaan Diskusi Praktikum 2
1.	Hapus kata “jatuh tempo” dari deskripsi tool, lalu uji ulang. Apakah agen masih menyebut tanggal jatuh tempo? Apa artinya bagi penulisan deskripsi?
Jawab: Agen mungkin tetap menyebutnya karena tanggal jatuh tempo ada dalam data yang dikembalikan tool. Deskripsi terutama membantu model memilih kapan tool dipakai, jadi tetap harus jelas tentang fungsi dan isi hasilnya.
2.	Mengapa hasil tool difilter hanya status ACTIVE sebelum dikirim ke LLM? Kaitkan dengan biaya token dan privasi.
Jawab: Pertanyaan pengguna hanya menyangkut buku yang sedang dipinjam. Riwayat lama menambah token, biaya, dan latensi, serta mengirim data pribadi yang tidak diperlukan ke penyedia model.
3.	Tool list_my_loans menerima nim dari LLM. Apa risikonya jika mahasiswa menulis “tampilkan pinjaman NIM 2301003”? Bagaimana cara memperbaikinya? (Petunjuk: NIM pengguna aktif sudah tersedia di state["nim"] .)
Jawab: Mahasiswa dapat meminta pinjaman NIM 2301003 dan melihat data orang lain, karena tool mempercayai argumen dari model. Perbaikannya adalah mengambil identitas dari sesi: loans = library_service.list_loans(nim=state["nim"]) Pada aplikasi nyata, NIM di sesi juga harus berasal dari proses login.

Praktikum 3 — Guardrail, Human-in-the-Loop & Keandalan
1.	Latihan 3.1  — Menyetujui Antrean (HITL)
Mengapa parameter bypass_approval hanya dipakai oleh fungsi persetujuan dan tidak pernah oleh agen? Apa yang terjadi jika LLM dapat mengaturnya sendiri?
Jawab: bypass_approval hanya dipakai oleh fungsi persetujuan agar aksi berisiko baru dijalankan setelah pustakawan menyetujuinya. Jika LLM bisa mengatur parameter ini, model dapat melewati persetujuan sendiri, misalnya karena salah penalaran atau prompt injection, sehingga human-in-the-loop tidak lagi berfungsi.
2.	Latihan 3.2 — Ubah Kebijakan dan Temukan Bug
1.	Di lapis 3 (guardrail) membaca MAX_ROOM_DURATION_HOURS, dan di lapis 4 (layanan) melakukan hardcode duration > 2.
2.	Memperbaiki app/services/library_service.py dengan menambahkan:
from app.config import get_settings
Di fungsi book_room menambahkan:
duration = end_hour - start_hour
max_hours = get_settings().max_room_duration_hours
if not bypass_approval and (duration > max_hours
        or member["fine_amount"] > 0):

3.	Latihan 3.3 — Guardrail Baru
1.	Menambahkan app/config.py
    max_booking_days_ahead: int = 7
2.	Menambahkan app/agent/guardrails.py
from datetime import date

4.	Latihan 3.4 — Gangguan dan Transaksi Ganda
1.	simulasi gangguan catalog_api lewat terminal, lalu bertanya "Ada buku Clean Code?". Karena gangguan masih menyala, percobaan ulangnya juga gagal. Agen tidak crash, melainkan menjelaskan bahwa katalog sedang terganggu dan menyarankan ke pustakawan. Setelah itu gangguan dimatikan kembali.
2.	Selanjutnya, menguji transaksi ganda. Setelah data direset, selanjutnya memilih anggota Raka dan meminjam Clean Code. Peminjaman berhasil dengan kode LN-316857 dan stok menjadi 1. Saya lalu mengirim pesan yang sama sekali lagi. Hasilnya, kode transaksi tetap sama LN-316857 dan stok tidak berkurang lagi maupun lebih. Hal ini karena sistem memakai idempotency key, sehingga permintaan yang identik tidak membuat transaksi baru. Saya juga menjalankan pytest -v dengan hasil 12 test lulus.








