# Computer Explorer LMS 2.0

Aplikasi pembelajaran React + Vite + Supabase untuk Pelajar dan Pensyarah. Tiada modul kuiz atau peperiksaan.

## Fungsi yang disediakan
- Log masuk dan pendaftaran pelajar; akaun pensyarah dibuat oleh pentadbir.
- Peranan database `teacher` dipadankan kepada paparan `lecturer`.
- Dashboard berasingan untuk pelajar dan pensyarah.
- Objektif pembelajaran.
- Pengurusan modul, nota dan muat naik bahan (PDF, Word, PowerPoint, imej dan video; had 50 MB).
- Tugasan dengan arahan, lampiran, tarikh dibuka, tarikh akhir dan pilihan penghantaran lewat.
- Penghantaran fail pelajar, semakan, markah dan maklum balas pensyarah.
- Kemajuan modul, profil pelajar dan eksport laporan kemajuan CSV.

## Teknologi
- React 18, Vite 6, React Router 6
- Supabase Auth, Postgres, Row Level Security dan Storage
- GitHub Pages melalui GitHub Actions

## Tetapan komputer
1. Pasang Node.js 20 atau lebih baharu.
2. Salin `.env.example` menjadi `.env`.
3. Isi `VITE_SUPABASE_URL` dan `VITE_SUPABASE_ANON_KEY` dengan Project URL dan publishable/anon key dari Supabase.
4. Jalankan `npm ci` kemudian `npm run dev`.

Jangan sekali-kali gunakan `service_role` key dalam frontend atau simpan `.env` dalam GitHub.

## Database Supabase
Peningkatan tambahan telah digunakan pada projek `computer-explorer-lms` dan tidak memadam akaun atau rekod sedia ada. Fail peningkatan disimpan di `supabase/migrations/20261226_lms_functional_upgrade.sql` untuk rujukan. Ia menambah jadual objektif, tugasan dan penghantaran; medan bahan modul; bucket storan peribadi; serta polisi RLS.

Untuk projek Supabase baharu, jalankan `supabase/schema.sql` dahulu, kemudian fail migration dalam `supabase/migrations/` melalui SQL Editor. Untuk projek yang sudah dinaik taraf, jangan jalankan schema asas sekali lagi.

Peranan pensyarah perlu ditetapkan oleh pentadbir dalam jadual `public.profiles` kepada `teacher`. Pendaftaran awam sentiasa menghasilkan peranan `student`.

## GitHub Pages
1. Pastikan repository bernama `COMPUTEREXPLORER` dan branch utama `main`.
2. Dalam GitHub, buka **Settings → Secrets and variables → Actions**.
3. Tambah repository secrets:
   - `VITE_SUPABASE_URL` = Project URL Supabase.
   - `VITE_SUPABASE_ANON_KEY` = publishable key atau legacy anon key (bukan service role).
4. Buka **Settings → Pages** dan pilih **GitHub Actions** sebagai sumber deployment.
5. Muat naik kandungan projek ke repository dan push ke `main`. Workflow akan build dan deploy secara automatik.

URL sasaran: https://raifieasmadun.github.io/COMPUTEREXPLORER/

## Had dan nota
- Upload dibenarkan sehingga 50 MB setiap fail.
- Bucket `lms-files` adalah private; aplikasi menggunakan signed URL sementara untuk melihat/muat turun fail.
- GitHub Pages hanya hosting frontend. Pengesahan, data dan fail dikendalikan oleh Supabase.
- Sebelum penggunaan sebenar, uji login kedua-dua peranan, upload, penghantaran dan pemarkahan dengan akaun ujian.
