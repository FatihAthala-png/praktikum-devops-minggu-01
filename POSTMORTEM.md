# Blameless Postmortem - Insiden Kegagalan Deployment Manual

## Ringkasan Insiden

Deployment manual mengalami kegagalan karena dependensi Flask
belum tersedia pada lingkungan Operations.

## Kronologi (timeline)

1. Aplikasi diserahkan dari Development ke Operations.
2. Operations menjalankan aplikasi secara manual.
3. Muncul error karena modul Flask tidak ditemukan.
4. Dependensi ditambahkan ke requirements.txt.
5. Deployment diotomasi menggunakan setup.sh.
6. Health check berhasil dengan status HTTP 200.

## Dampak (waktu terbuang, jumlah kegagalan)

- Lead Time JOB 2: 53 menit.
- Lead Time JOB 4: 26 menit.
- Jumlah kegagalan JOB 2: 1.
- Jumlah kegagalan JOB 4: 0.

## Akar Masalah pada SISTEM (bukan pada orang)

- Dependensi aplikasi belum didefinisikan secara eksplisit.
- Proses instalasi dependensi belum diotomasi.
- Dokumentasi serah-terima belum menyediakan prosedur
  instalasi yang konsisten.

## Tindakan Perbaikan (action items) + penanggung jawab peran

- Menambahkan requirements.txt — Developer.
- Membuat setup.sh untuk instalasi dan health check — Developer.
- Menjalankan smoke test setelah deployment — Operations.
- Menyimpan artefak ke repository Git — Developer dan Operations.

## Pelajaran yang Diambil

- Dependensi harus didefinisikan secara eksplisit.
- Otomasi mengurangi langkah manual dan potensi kesalahan.
- Health check membantu memverifikasi aplikasi setelah deployment.
- Analisis insiden harus berfokus pada perbaikan sistem,
  bukan menyalahkan individu.
