# CLAUDE.md

## Visualisasi data: Scientific Color Palette (preferensi user)

Berlaku untuk setiap grafik, plot, heatmap, dashboard, atau infografik yang dibuat Claude. Sumber: empat gambar "Scientific Color Palette" dari user (10 Desember 2026). Kode HEX dicocokkan dengan piksel gambar; selisih maksimum 1 per kanal.

### Aturan

1. Pakai salah satu dari empat palet di bawah sebagai acuan warna. Jangan memakai palet bawaan library atau skill (matplotlib, Plotly, Recharts, dan sejenisnya) dan jangan membuat palet baru.
2. Palet default: Palet 1. Bila user menyebut palet lain, ikuti. Untuk figur cetak hitam-putih atau proyektor, usulkan Palet 2 (rentang kecerahan terlebar, L* sekitar 26 sampai 87, dan Group 1 berkontras 10,59:1 terhadap putih). Palet 3 (pastel) untuk infografik atau poster, atau bila diminta.
3. Pakai Group 1 sampai 5 berurutan. Satu kategori memakai warna yang sama di semua gambar dalam satu dokumen.
4. Lebih dari 5 kategori: jangan mengulang warna diam-diam. Gabungkan kategori kecil menjadi "Lainnya" berwarna abu-abu netral, atau pecah menjadi beberapa panel.
5. Heatmap dan skala divergen: tiga titik henti dengan interpolasi linear RGB, dari ujung dingin (-2) lewat krem (0) ke ujung hangat (+2). Nilainya ada di tabel ramp di bawah.
6. Data simulasi atau contoh wajib diberi catatan "Simulated data for visualization only" pada gambar. Jangan mengarang data nyata.
7. Keterbacaan (validator skill dataviz, 10 Desember 2026): tidak ada palet yang lolos semua cek pembeda kategori. Pasangan bersebelahan paling mirip saat buta warna: Palet 3 G4-G5 (ΔE 3,3), Palet 4 G3-G4 (5,3), Palet 1 G4-G5 (7,2), Palet 2 G3-G4 (10,5). Sebanyak 15 dari 20 warna berkontras di bawah 3:1 terhadap putih. Karena itu: warna dipakai sebagai isian area, garis dibuat tebal (sekitar 2,5 px atau lebih), seri diberi label langsung, dan warna tidak menjadi satu-satunya pembeda (tambahkan marker atau pola).
8. Sebutkan palet yang dipakai pada setiap gambar yang dihasilkan.

### Palet (HEX dan RGB)

| Group | Palet 1 (teal-biru & koral) | Palet 2 (biru & jingga) | Palet 3 (pastel) | Palet 4 (teal & vermilion) |
| --- | --- | --- | --- | --- |
| 1 | #46788E (70, 120, 142) | #203888 (32, 56, 136) | #F9EBA7 (249, 235, 167) | #299D8F (41, 157, 143) |
| 2 | #78B7C9 (120, 183, 201) | #518DDD (81, 141, 221) | #FBD6BE (251, 214, 190) | #8AB07C (138, 176, 124) |
| 3 | #F6E093 (246, 224, 147) | #A7D2E4 (167, 210, 228) | #F6C0CE (246, 192, 206) | #E7C66B (231, 198, 107) |
| 4 | #E58B7B (229, 139, 123) | #F5D7A3 (245, 215, 163) | #CAC0E3 (202, 192, 227) | #F3A361 (243, 163, 97) |
| 5 | #97B319 (151, 179, 25) | #E19C66 (225, 156, 102) | #ABDAEC (171, 218, 236) | #E66D50 (230, 109, 80) |

### Ramp heatmap (skala divergen)

| Palet | Ujung dingin (-2) | Tengah (0) | Ujung hangat (+2) |
| --- | --- | --- | --- |
| 1 | #46788E (Group 1) | #FDF6E0 | #E58B7B (Group 4) |
| 2 | #203888 (Group 1) | #FBF6E7 | #E19C66 (Group 5) |
| 3 | #67A7C2 | #FBFBF6 | #D57F9A |
| 4 | #299D8F (Group 1) | #FDF7E4 | #E66D50 (Group 5) |

Titik tengah semua palet dan kedua ujung Palet 3 diukur dari piksel gambar (perkiraan, selisih sekitar 2 per kanal). Ujung Palet 3 lebih gelap daripada swatch-nya.

### Gaya pada contoh (boleh diikuti)

Latar putih; panel bersudut bulat dengan huruf A sampai E; judul serif tebal, teks lain sans-serif; warna judul #19242A (diukur dari piksel); sumbu dan grid abu-abu tipis; error bar tipis; legenda di atas panel.
