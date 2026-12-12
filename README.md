# RouteLab — Exhaustive Search untuk Traveling Salesperson Problem

Aplikasi pembelajaran interaktif untuk menyelesaikan TSP menggunakan Exhaustive Search dengan lokasi dan jaringan jalan OpenStreetMap.

## Fitur
- Pencarian nama tempat/alamat melalui Nominatim.
- Peta interaktif Leaflet dan marker titik awal/destinasi.
- Matriks durasi dan jarak jalan melalui OSRM Table API.
- Exhaustive Search terhadap seluruh permutasi urutan destinasi.
- Rute hasil optimasi digambar melalui OSRM Route API.
- Metrik jumlah permutasi, total durasi, total jarak, dan waktu komputasi.
- Trace kandidat dan pembaruan solusi terbaik sementara.

## Cara menggunakan
1. Buka melalui GitHub Pages atau VS Code Live Server.
2. Tentukan titik awal.
3. Tambahkan minimal 2 dan maksimal 8 destinasi.
4. Klik **Hitung rute optimal**.
5. Amati peta, matriks durasi, hasil urutan, dan trace algoritma.

## Alur algoritma
1. Nominatim mengubah nama lokasi menjadi koordinat.
2. OSRM Table menghitung durasi serta jarak jalan antarseluruh pasangan titik.
3. Program membangkitkan semua permutasi destinasi (titik awal tetap).
4. Setiap urutan dihitung sebagai tur: titik awal → seluruh destinasi → kembali ke titik awal.
5. Program menyimpan urutan dengan jumlah durasi terkecil.
6. OSRM Route mengembalikan geometri jalan untuk divisualisasikan.

## Kompleksitas
Untuk n destinasi (tidak termasuk titik awal), jumlah urutan adalah n!. Evaluasi semua urutan membutuhkan O(n! × n), sedangkan matriks biaya menggunakan O(n²) memori. Batas maksimal 8 destinasi menghasilkan 40.320 urutan.

## Asumsi dan batasan
- Model tur kembali ke titik awal (round trip).
- Optimasi meminimalkan total durasi, bukan jarak.
- Durasi OSRM adalah estimasi dari jaringan jalan berdasarkan profil routing, bukan prediksi lalu lintas real-time.
- Hasil Exhaustive Search optimal terhadap matriks biaya yang berhasil diperoleh.
- Nominatim dan OSRM demo merupakan layanan publik yang memiliki batas pemakaian dan ketersediaan. Untuk skala produksi, gunakan instance/penyedia yang sesuai dan cache hasil geocoding.
- Tampilkan atribusi OpenStreetMap dan OSRM. Data peta OpenStreetMap tersedia di bawah ODbL.

## Teknologi
HTML, CSS, Vanilla JavaScript, Leaflet, OpenStreetMap Nominatim, OSRM Table API dan Route API.

## Referensi
- OpenStreetMap contributors: https://www.openstreetmap.org/copyright
- Nominatim Usage Policy: https://operations.osmfoundation.org/policies/nominatim/
- OSRM API: https://project-osrm.org/docs/
