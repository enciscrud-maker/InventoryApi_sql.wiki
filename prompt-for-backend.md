Tolong lengkapi backend API untuk menunjang fitur Asset Inventory pada aplikasi IT Inventory Management System.

Sebelum mengubah kode, periksa struktur backend, pola endpoint yang sudah ada, aturan autentikasi/otorisasi, model database, dan kontrak Swagger. Jangan mengubah kontrak endpoint yang sudah dipakai tanpa menjaga kompatibilitas atau menyediakan rencana transisi.

KONDISI API SAAT INI
- GET /api/assets mendukung pagination, pencarian, sorting, dan filter seperti CatId, GroupId, TypeId, BrandId, BusUnitId, ConditionId, AssetType, dan StatusId.
- POST /api/assets membuat aset.
- GET/PUT /api/assets/{id} membaca dan memperbarui aset.
- POST /api/assets/bulk-business-unit mendukung perubahan Business Unit massal.
- POST /api/assets/import, GET /api/assets/export, dan GET /api/assets/import-template sudah tersedia.
- Master Business Unit menggunakan /api/business-units.
- Master Location menggunakan /api/locations. Satu Business Unit dapat memiliki banyak Location; data Location memiliki relasi busUnitId.
- AssetDto dan AssetRequest saat ini memiliki busUnitId, tetapi belum memiliki locationId. AssetDto menggunakan assetId sebagai ID internal dan assetPrefix sebagai kode aset.
- AssetDto juga menyediakan rowVersion; evaluasi dan gunakan untuk menangani konflik saat beberapa pengguna mengubah aset bersamaan.

PEKERJAAN YANG DIMINTA

1. Relasi Business Unit dan Location pada aset
- Tambahkan locationId pada kontrak AssetDto dan AssetRequest.
- Jika relevan dengan pola response API yang ada, sertakan locationName agar UI dapat menampilkan lokasi tanpa query tambahan.
- Validasi di backend bahwa Location yang dikirim memang terdaftar dan merupakan milik Business Unit yang dikirim pada aset.
- Tolak kombinasi Business Unit/Location yang tidak valid dengan respons validasi yang jelas.
- Jangan hanya mengandalkan validasi frontend.
- Tinjau data aset yang sudah ada. Buat rencana pemetaan/backfill locationId sebelum menjadikan relasi wajib. Jangan menghapus atau menebak data lokasi lama tanpa strategi migrasi yang aman.

2. Create dan update aset
- Pastikan POST /api/assets dan PUT /api/assets/{id} menerima serta menyimpan locationId dan relasi aset lainnya dengan benar.
- Validasi referensi Category, Group, Type, Brand, Model, Status, Condition, Business Unit, dan Location sesuai relasi yang berlaku.
- Tetap bedakan ID internal assetId dengan kode bisnis assetPrefix.
- Terapkan validasi keunikan untuk kode aset, serial number, asset tag, dan SAP material number sesuai aturan bisnis yang disepakati.
- Gunakan rowVersion atau mekanisme konkurensi yang sudah ada untuk mendeteksi update yang memakai data lama. Kembalikan konflik secara eksplisit, bukan menimpa perubahan pengguna lain diam-diam.

3. Pemindahan aset massal
- Sediakan endpoint bulk transfer yang menerima daftar assetIds, busUnitId, dan locationId tujuan.
- Operasi harus atomik atau mengembalikan hasil per aset secara eksplisit; jangan melaporkan semua berhasil jika sebagian gagal.
- Validasi bahwa Location tujuan merupakan milik Business Unit tujuan.
- Kembalikan jumlah aset berhasil/gagal dan rincian kegagalan per aset.
- Catat nilai Business Unit/Location sebelumnya, nilai tujuan, waktu, pelaku, dan alasan jika alasan diwajibkan oleh aturan bisnis.
- Pertahankan endpoint /api/assets/bulk-business-unit untuk kompatibilitas, atau dokumentasikan mekanisme migrasi jika endpoint itu diganti.

4. Pencarian, filter, pagination, dan sorting
- Pastikan pagination/filter di GET /api/assets benar-benar dilakukan di server.
- Tambahkan filter locationId dan filter pencarian yang mencakup kode aset, nama/model, serial, tag, PO, SAP material, Business Unit, dan Location.
- Batasi sortBy ke daftar kolom yang diizinkan agar aman dan konsisten.
- Pastikan totalCount, totalPages, hasPrevious, dan hasNext konsisten dengan filter yang diterapkan.

5. Impor dan ekspor
- Pastikan POST /api/assets/import memvalidasi setiap baris di server, termasuk relasi master dan Business Unit/Location, duplikasi, serta format nilai.
- Kembalikan hasil per baris: nomor baris, status, dan pesan kesalahan yang dapat ditindaklanjuti.
- Tangani import ulang dengan aman dan jangan membuat duplikat tanpa disengaja.
- Pastikan template impor dan format ekspor sesuai dengan field/API terbaru, termasuk Business Unit dan Location.

6. Penghapusan dan audit
- Periksa apakah penghapusan aset memang diperbolehkan oleh aturan bisnis. Jika ya, sediakan endpoint yang sesuai dengan strategi soft-delete atau mekanisme retensi yang berlaku.
- Jangan menghapus aset yang masih direferensikan transaksi atau audit tanpa aturan yang jelas.
- Catat perubahan penting pada aset dan perpindahan lokasi dalam audit trail yang memuat pelaku, waktu, nilai sebelum/sesudah, dan sumber perubahan.

7. Keamanan dan dokumentasi
- Terapkan autentikasi dan otorisasi per operasi sesuai role/permission yang sudah digunakan backend.
- Validasi input di server dan gunakan respons error terstruktur yang konsisten dengan API saat ini.
- Jangan mengekspos field internal atau informasi sensitif yang tidak diperlukan.
- Perbarui Swagger/OpenAPI untuk seluruh request, response, filter, dan error baru.
- Sertakan migration/backfill bila perubahan skema membutuhkannya, berikut cara rollback atau mitigasi yang aman.

KRITERIA PENERIMAAN
- Aset dapat dibuat dan diperbarui melalui API dengan Business Unit dan Location yang valid.
- API menolak Location yang bukan milik Business Unit yang dikirim.
- Pemindahan massal mengubah Business Unit dan Location secara konsisten serta melaporkan kegagalan secara akurat.
- Pencarian/filter/pagination memberikan hasil dan metadata yang benar di server.
- Import memberi laporan validasi per baris dan tidak membuat duplikat yang tidak disengaja.
- Konflik rowVersion ditangani eksplisit.
- Perubahan skema mempertahankan makna data lama melalui rencana backfill yang terdokumentasi.
- Endpoint lama tetap kompatibel atau perubahan kontraknya memiliki rencana transisi yang jelas.
- Tambahkan automated tests untuk validasi relasi, CRUD, bulk transfer, pagination/filter, import, otorisasi, dan konflik update.