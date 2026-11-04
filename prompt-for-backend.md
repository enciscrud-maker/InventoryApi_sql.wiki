Tolong perbarui API Stock Opname dan Swagger agar mendukung sesi audit multi-aset sesuai UI Asset Inventory.

Kontrak saat ini:
- GET/POST /api/stock-audits
- GET/PUT /api/stock-audits/{id}
- PUT /api/stock-audits/{id}/items
- POST /api/stock-audits/{id}/items/{itemId}/evidence
- POST saat ini meminta satu assetId dan StockOpnameType In/Out.

Kebutuhan perubahan:

1. Sesi audit multi-aset
- Ubah POST /api/stock-audits agar membuat satu sesi yang memiliki banyak item, bukan mewajibkan satu assetId di header.
- Terima stockOpnameName, auditDate, businessUnit, busUnitId, locationId nullable, dan items[].
- Set auditor dari identitas pengguna terautentikasi di server; jangan percaya nama/user ID auditor dari client.
- Set status awal In Progress di server.
- Hapus stockOpnameType In/Out dari model sesi audit, atau ganti dengan tipe audit yang memang bermakna untuk Stock Opname.

Contoh body:
{
  "stockOpnameName": "Audit Q4",
  "auditDate": "2026-11-05T00:00:00Z",
  "businessUnit": "MBP",
  "busUnitId": 1,
  "locationId": null,
  "items": [
    {
      "assetId": 123,
      "physicalQuantity": null,
      "actualLocationId": 456,
      "isConfirmed": false,
      "notes": ""
    }
  ]
}

2. Snapshot dan data item
- Gunakan assetId sebagai ID internal numerik, bukan assetCode.
- Saat membuat sesi, ambil systemQuantity, systemLocationId/Name, assetCode, dan assetPrefix dari data aset server; jangan menerima snapshot tersebut dari client.
- Dukung physicalQuantity null untuk item yang belum dihitung.
- Sertakan stockOpnameDetailId, assetId, assetCode, assetPrefix, systemQuantity, systemLocationId/Name, physicalQuantity nullable, variance, actualLocationId/Name, finding, isConfirmed, confirmedBy/At, notes, dan evidencePaths pada item response.
- Validasi bahwa aset dan lokasi memang termasuk Business Unit sesi.
- Hitung variance/finding di server dari snapshot dan physicalQuantity.
- Hanya approver berwenang yang boleh mengubah isConfirmed; confirmedBy/At harus ditetapkan server.
- PUT /api/stock-audits/{id}/items harus menyimpan daftar item secara transaksional dan mempertahankan ID item yang sudah ada.

3. Daftar dan detail
- GET daftar tetap mendukung pagination, search, sort, filter Business Unit, serta mengembalikan itemCount, verifiedCount, discrepancyCount, locationId/locationName, auditorName, tanggal, status, dan nomor/nama sesi.
- GET detail mengembalikan header sesi beserta seluruh item dan bukti yang terkait.
- Dokumentasikan bentuk response/error di Swagger.

4. Evidence
- Pertahankan POST upload multipart field file, PNG/JPEG/PDF maksimal 10 MB.
- Kembalikan path relatif yang dapat dibaca melalui sesi terautentikasi, misalnya:
  /api/stock-audits/{id}/items/{itemId}/evidence/{evidenceId}
- Tambahkan GET path tersebut untuk mengunduh/menampilkan bukti dengan authorization yang sama.
- Tambahkan DELETE path tersebut untuk menghapus bukti.
- Pastikan proxy dapat meneruskan file dan response binary beserta content-type.

5. Finalisasi inventory
- Tambahkan POST /api/stock-audits/{id}/complete dengan body { "updateLocation": boolean }.
- Jalankan finalisasi dalam satu transaksi: kunci sesi, ubah status menjadi Completed, dan terapkan quantity hanya untuk item yang dikonfirmasi approver.
- Bila updateLocation true, terapkan actualLocationId pada item yang dikonfirmasi.
- Item yang belum pernah dihitung dapat ditutup sebagai quantity 0/finding “Fisik tidak ada”, tetapi jangan ubah inventory untuk item yang tidak dikonfirmasi.
- Cegah finalisasi ganda dan kembalikan detail sesi final serta hasil yang konsisten.
- Tangani konflik perubahan stok sejak snapshot dengan response 409 yang terstruktur.

6. Keamanan dan pengujian
- Terapkan authorization pada seluruh endpoint dan validasi akses approver untuk konfirmasi/finalisasi.
- Tambahkan tes untuk multi-aset, scope Business Unit/Location, quantity null, bukti upload/download/delete, akses non-approver, finalisasi atomik, finalisasi ganda, dan konflik 409.
- Perbarui Swagger agar request/response mencerminkan kontrak implementasi.