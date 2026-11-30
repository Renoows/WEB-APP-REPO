# Wedding Quiz 💍

Web app kuis interaktif (ala Mentimeter/Kahoot) untuk acara pernikahan. Tampilannya dalam bahasa Jepang dengan tema white wedding.
Layar proyektor menampilkan soal, tamu menjawab dari HP lewat scan QR, dan ranking muncul secara langsung. Semuanya gratis.

- `index.html`: aplikasi (layar host, HP tamu, editor soal)
- `config.js`: tempat menempel konfigurasi Firebase


---

## 0. Coba dulu (mode demo, tanpa setup)

1. Buka https://wedding-quiz-57d13.web.app lewat Chrome di laptop.
2. Edit nama pengantin dan soal, lalu klik **ルームを作成して開始**.
3. Di layar lobby, klik **こちらのリンク** untuk membuka "HP tamu" di tab lain. Setiap tab dihitung sebagai satu tamu.

> Mode demo hanya jalan di satu browser. Supaya HP tamu bisa ikut, lanjutkan ke langkah 1–3.

---

## 1. Buat database Firebase (gratis, ±10 menit)

1. Buka https://console.firebase.google.com dan login dengan akun Google.
2. Klik **Create a project** / **プロジェクトを作成**, misalnya dengan nama `wedding-quiz`. Google Analytics boleh dimatikan.
3. Di menu kiri, buka **Build → Realtime Database → Create Database**.
   - Lokasi: pilih **asia-southeast1 (Singapore)**.
   - Pilih **Start in test mode**.
4. Buka tab **Rules**, ganti isinya dengan yang di bawah, lalu klik **Publish**:

```json
{
  "rules": {
    "rooms": {
      "$room": { ".read": true, ".write": true }
    }
  }
}
```

5. Klik ⚙️ **Project settings**, lalu di bagian **Your apps** klik ikon **</>** (Web) dan beri nama apa saja. Tidak perlu Firebase Hosting.
6. Akan muncul `firebaseConfig`. Salin isinya.

## 2. Tempel config ke `config.js`

Di GitHub, buka file `wedding-quiz/config.js`, klik ikon ✏️ (Edit), lalu ganti baris:

```js
window.FIREBASE_CONFIG = null;
```

dengan config milikmu (**pastikan ada `databaseURL`**). Setelah itu klik **Commit changes**.

## 3. Alamat web app

**https://wedding-quiz-57d13.web.app**

Situs ini di-deploy otomatis ke Firebase Hosting oleh GitHub Actions (`.github/workflows/firebase-hosting.yml`) setiap kali isi folder `wedding-quiz/` berubah. Status deploy bisa dilihat di tab **Actions**.

> QR code di layar lobby otomatis mengarah ke alamat yang sedang dibuka. Karena itu, selalu buka kuisnya dari link di atas.

---

## Persiapan sebelum hari H (13 Desember)

- [ ] Isi nama pengantin, judul, dan pesan penutup.
- [ ] **Ganti semua soal dan jawaban benar.** Jawaban di soal contoh hanya dummy.
- [ ] (Opsional) Tambahkan foto ke soal. Foto hanya tampil di layar proyektor.
- [ ] Siapkan soal **di laptop yang akan dipakai di venue**, karena data soal tersimpan di browser itu. Kalau pindah laptop, gunakan tombol **書き出し** lalu **読み込み**.
- [ ] Lakukan tes bersama 3–5 orang memakai HP sungguhan (paket data dan Wi-Fi).
- [ ] Di venue, cek koneksi internet laptop dan sinyal HP tamu.

## Cara memandu saat acara

| Tombol / tombol keyboard | Fungsi |
|---|---|
| `Space` / `Enter` / `→` | Lanjut ke langkah berikutnya (tombol utama) |
| `F` | Layar penuh |
| 締め切る | Tutup soal lebih cepat. Soal juga otomatis ditutup kalau waktu habis atau semua tamu sudah menjawab |
| 終了 (kanan atas, samar) | Kembali ke layar persiapan |

Urutannya: Lobby (tamu scan QR) → Soal → Jawaban benar dan grafik → Ranking → … → Hasil akhir. Di hasil akhir, juara 3, 2, dan 1 diumumkan satu per satu, lalu muncul efek kelopak bunga dan pesan penutup.

**Poin:** jawaban benar mendapat 500–1000 poin (makin cepat makin tinggi). Soal tipe アンケート (polling) tidak diberi poin.

**Kalau laptop host ter-refresh atau mati:** buka lagi link-nya, lalu klik **ルームに戻る**. Data tidak hilang. Tamu juga tetap tersambung, karena HP mereka mengingat nama dan skornya.

## Batasan versi gratis

- Firebase gratis (Spark) melayani **maks. 100 koneksi bersamaan**. Untuk 68 tamu dan 1 laptop host masih cukup. Minta tamu memakai satu HP saja per orang.
- Setelah acara selesai, hapus data di Realtime Database (klik `rooms` → 🗑) atau hapus seluruh project.

## Catatan deploy (Firebase Hosting)

- Deploy otomatis memakai service account `github-deploy@trusty-art-516304-f9.iam.gserviceaccount.com` (kuncinya ada di secret repo `FIREBASE_SERVICE_ACCOUNT`).
- Akun itu harus punya role berikut **di project `wedding-quiz-57d13`**, bukan di project lain: Firebase Hosting Admin, API Keys Viewer, Service Usage Consumer.
- Untuk deploy manual: buka **Actions**, pilih **Deploy Wedding Quiz to Firebase Hosting**, lalu klik **Run workflow**.
