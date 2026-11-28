# Setup Supabase — Daily Activity Area Triyanto

## Project
- URL: https://tncwepcxjjgiezuawqyv.supabase.co
- Bucket: `daily-activity-photos`
- Table: `public.daily_activity_reports`

## Langkah
1. Buka Supabase Dashboard untuk project ini.
2. Buka **SQL Editor** → **New query**.
3. Buka file `supabase-setup.sql` di repository ini, salin seluruh isinya, lalu jalankan.
4. Pastikan query selesai tanpa error. Jangan memasukkan service-role/secret key ke aplikasi.

## Perhatian keamanan
Aplikasi diminta tetap tanpa login. Konsekuensinya, kebijakan SQL ini memberi akses publik (anon) untuk membaca, mengirim, memperbarui, dan menghapus laporan serta foto pada bucket. Konfirmasi hapus di aplikasi hanya mencegah salah tekan; bukan pengamanan identitas atau pembatasan hak akses. Siapa pun yang dapat mengakses aplikasi/API dapat melakukan tindakan tersebut. Jangan gunakan untuk data yang perlu kerahasiaan atau penghapusan terbatas admin.

Setiap upload menyimpan foto JPEG terkompresi satu per satu (1–6 foto) beserta kolase thumbnail yang dipakai dashboard. Penghapusan per toko maupun reset seluruh laporan akan menghapus objek foto terkait dari Storage. Apps Script lama tetap dipertahankan sebagai cadangan selama tahap pengujian.
