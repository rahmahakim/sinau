# Sinau v1.8 — Batch 11B coverage (18 Desember 2026)

## Owner decision
Pengembangan soal kelas 3–9 boleh dimulai pasca screening AI tanpa menunggu review formal seluruh indikator. Keputusan ini tidak mengubah status pemetaan provisional menjadi verified. Empat persetujuan manusia yang sudah ada tetap dipertahankan. Indikator needs_revision/rejected dan kompetensi performance tidak digunakan dalam impor objective. Kelas 1–2 tetap memiliki curriculum mapping, tetapi pembuatan soal dan aktivasi misi ditunda sampai rancangan stimulus visual/audio sesuai perkembangan tersedia.

## Release
- Portal admin/validator: https://rahmahakim.github.io/sinau/manajemensoal/
- Login utama hanya siswa (username/password) dan orang tua (Google); URL validator lama mengarah ke portal baru.
- 7 batch terpisah berdasarkan kelas, 246 soal single-choice versi 1, shared dan published. Semua 198 mapping objective yang sebelumnya kosong mendapat setidaknya satu soal; total 233/233 mapping objective kelas 3–9 mempunyai soal.
- Tidak mempublikasikan kunci jawaban ke repositori. Bank dan kunci tetap di Supabase.
- Seluruh 630 soal lama dan versi/kunci lama tidak berubah (hash dibandingkan dengan baseline). Tiga draft lama dipertahankan.

| Kelas | Matematika baru | BI baru | Total published | Objective terisi | Gap target indikatif |
|---|---:|---:|---:|---:|---:|
| 3 | 26 | 18 | 44 | 25/25 | 456 |
| 4 | 8 | 7 | 155 | 26/26 | 369 |
| 5 | 13 | 9 | 232 | 34/34 | 438 |
| 6 | 24 | 19 | 43 | 33/33 | 597 |
| 7 | 25 | 20 | 45 | 35/35 | 635 |
| 8 | 26 | 20 | 46 | 37/37 | 684 |
| 9 | 20 | 11 | 311 | 43/43 | 599 |
| Total | 142 | 104 | 876 | 233/233 | 3778 |

## QA dan batasan
- Setiap item dipetakan ke competency/grade yang ada; empat opsi unik (perbedaan ejaan/kapitalisasi sengaja dipertahankan), kunci indeks 0–3, pembahasan. Posisi kunci A/B/C/D 61/61/62/62. Tidak ditemukan duplikat redaksi persis terhadap versi soal yang ada sebelum impor.
- Screening dan penyuntingan AI bukan validasi pedagogis independen. Pertahankan feedback soal untuk koreksi, gunakan versioning, dan jangan menyimpulkan mastery hanya karena satu item telah tersedia.
- Uji database dengan rollback: kelas 1–2 ditolak; setiap kelas 3–9 dapat membuat dan melanjutkan misi 30 soal dengan komposisi subject sesuai aturan. Tidak mengubah sesi anak.
- Target awal kelas baru belum cukup untuk variasi berhari-hari tanpa pengulangan. Batch berikut harus memperdalam coverage per mapping, bukan sekadar menambah soal di topik yang sudah banyak.
- Daya pembeda soal tetap memerlukan sampel yang memadai; skor kualitas empiris belum dapat disimpulkan hanya dari screening.

