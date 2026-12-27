<div align="center">
  <img src="./public/modulin-logo-2.png" alt="Logo Modulin" width="150" />
  <h1>Modulin</h1>
  <p><strong>AI yang menyusun draf modul ajar lengkap untuk guru Indonesia, siap disunting dan diekspor ke Word.</strong></p>
  <p><a href="https://modulin-ai.my.id">Coba di modulin-ai.my.id</a></p>
  <p><a href="README.md">English</a> | Bahasa Indonesia</p>
</div>

![Halaman depan Modulin](docs/screenshot.jpg)

Modulin menyusun draf modul ajar Kurikulum Merdeka dari formulir singkat. Guru tetap memeriksa dan menyunting hasilnya.

**Juara 1 Best Digital Product, ExplorAItion Batch 2 (2026).**

## Fitur

- **Menyusun semua bagian**: capaian dan tujuan pembelajaran, kegiatan, LKPD, dan rubrik asesmen.
- **Mengikuti struktur resmi** BSKAP Kemendikbudristek No. 032/H/KR/2024.
- **Enam model pembelajaran**: PBL, PjBL, Discovery, Inquiry, Cooperative, dan CIRC, lengkap dengan sintaksnya.
- **Memakai rujukan kurikulum**: bagian yang relevan dicari dulu, lalu diberikan ke model AI.
- **Bisa disunting** langsung di browser.
- **Ekspor** ke Word dan PDF.

## Alur pakai

1. Isi identitas modul: nama guru, sekolah, mata pelajaran, fase atau kelas, dan topik.
2. Pilih model pembelajaran.
3. AI menyusun draf lengkap.
4. Periksa dan sunting di editor.
5. Unduh sebagai Word atau PDF.

## Menjalankan untuk evaluasi

Siapkan Node.js 20.9 atau lebih baru, proyek Supabase, dan [kunci API Gemini](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/ZekkCode/Exploraition-Education-Modulin.git
cd Exploraition-Education-Modulin
npm install
cp .env.example .env.local
npm run dev
```

Isi `.env.local`, jalankan `schema/modulin_schema.sql` di SQL Editor Supabase, lalu buka <http://localhost:3000>. Simpan `GEMINI_API_KEY` di server saja, jangan diberi awalan `NEXT_PUBLIC_`.

## Rencana

- Mengubah modul ajar menjadi slide presentasi
- Bank soal yang terhubung dengan topik modul
- Mode gelap

## Tim

[ZekkCode](https://github.com/ZekkCode), [zeovarince](https://github.com/zeovarince), dan [Renoslendra](https://github.com/Renoslendra).

## Lisensi

Hak cipta dilindungi, lihat [LICENSE](./LICENSE). Kode dibuka untuk peninjauan portofolio dan evaluasi. Penggunaan lain memerlukan izin tertulis dari tim Modulin.
