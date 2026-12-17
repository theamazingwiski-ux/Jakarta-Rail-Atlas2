JAKARTA RAIL ATLAS — WebGIS Persebaran dan Pengembangan Jaringan Transportasi Berbasis Rel di DKI Jakarta

Sumber: Jakarta Satu, berdasarkan keterangan penyusun. Data asli diekspor melalui QGIS dan qgis2web (OpenLayers); 7 layer unik dipertahankan. UI dan interaksi dikustomisasi dengan HTML/CSS/JavaScript. Tanggal dataset tidak tercantum pada ekspor; status dan tahun mengikuti atribut sumber, bukan kondisi operasional terkini.

CARA BUKA: ekstrak ZIP seluruhnya, buka index.html di Chrome/Edge. Basemap membutuhkan internet; data tematik dan library OpenLayers sudah lokal.

CARA PUBLIKASI: buat repositori PUBLIC di GitHub dengan nama jakarta-rail-atlas. Unggah seluruh isi folder (bukan file ZIP), pastikan index.html berada pada root, dengan folder layers, resources, styles, webfonts serta atlas.css dan atlas.js. Commit, buka Settings > Pages > Deploy from a branch > main > /(root) > Save. Uji link yang diberikan GitHub. Jangan menghapus folder library. Geolokasi memerlukan izin dan konteks aman (HTTPS).

FITUR: judul, abstrak, 7 layer, legenda, popup atribut, pencarian stasiun, pengukuran jarak dan luas, skala, 3 basemap, highlight, filter status, label, geolokasi, dan buffer geodesik 500/1000/2000 m. Untuk status KRL yang tidak memiliki atribut operasional, stasiun KRL hanya muncul pada filter Semua. Buffer menghitung semua fitur stasiun termasuk rencana dan titik pusat, bukan lokasi unik atau jarak berjalan kaki.

PENGUMPULAN EMAS 3: judul, sumber data Jakarta Satu (tambahkan tautan dataset asli jika tersedia), URL GitHub Pages yang sudah diuji. Simpan project QGIS asli sebagai dokumentasi sumber bila diminta dosen.

CATATAN KUALITAS DATA: satu titik MRT Cideng (fid 35, 117.238698 BT, 81.482425 LS) berada jauh di luar wilayah studi. Rekaman asli tetap dipertahankan dalam file layer; titik dikecualikan dari tampilan, pencarian, statistik, dan buffer hingga ada koordinat resmi yang dapat diverifikasi. Total 124 fitur stasiun ditampilkan (45 KRL, 50 MRT, 29 LRT), 23 fitur jalur, 6 wilayah administrasi.
