# Kumikru

App Android buat ngendaliin **tim AI barengan**: kamu kasih satu perintah,
**Muse jadi ketua tim** yang mecah tugas dan verifikasi hasil, sementara
**jcode** dan **opencode** jadi anggota yang ngerjain.

> **Status jujur: v0.1.0 adalah MVP demo lokal.** Belum ada lane yang
> terhubung beneran — semua alur tim, sesi, dan diff di app ini simulasi
> lokal berlabel DEMO / BELUM TERHUBUNG. Jangan dianggap agent asli yang
> lagi kerja.

## Konsep tim

| Anggota | Peran | Lane (rencana) |
|---|---|---|
| **Muse** | Ketua tim — mecah perintah jadi tugas, assign ke anggota, verifikasi hasil | Muse via bot/bridge |
| **jcode** | Anggota — implementasi | jcode gateway |
| **opencode** | Anggota — implementasi / pengecekan | opencode server (`opencode serve`) |

Alur mode **Tim penuh**: perintah → Muse mecah tugas → assign ke
jcode/opencode → anggota ngerjain → Muse verifikasi → kamu approve/reject
diff-nya. Ada juga mode **Muse aja**, **jcode**, dan **opencode** buat
perintah langsung ke satu lane.

## Isi MVP v0.1.0

- **Tim (Beranda)** — kartu 3 anggota (Muse ketua, jcode, opencode) dengan
  status chip (siap/kerja/offline/demo), tugas aktif tim.
- **Tugas** — input perintah, pilih mode (Tim penuh / Muse aja / jcode /
  opencode), kirim → riwayat lokal + log langkah tim
  (mecah tugas → assign → hasil → verifikasi), demo berlabel jelas.
- **Sesi** — daftar sesi per lane (contoh demo).
- **Diff / Approve** — diff viewer berwarna + tombol Approve/Reject (demo,
  keputusan cuma dicatat lokal).
- **Pairing / Pengaturan** — alamat server + token per lane (jcode gateway,
  opencode server, Muse via bot/bridge) disimpan lokal di HP. Status
  jujur **BELUM TERHUBUNG** — nyimpen alamat belum bikin app nyambung.
- Maskot **Kumi** (kucing) sebagai adaptive icon, digambar sendiri.
- Dark theme, teks Bahasa Indonesia santai, ikon vektor.

## Batas MVP (yang BELUM ada)

- Transport ke lane mana pun: belum ada koneksi ke jcode gateway, opencode
  server, maupun bridge Muse. Tidak ada `serve`/pairing yang disentuh.
- Hasil tugas, sesi, dan diff masih simulasi lokal — bukan output agent.
- Token di layar Pairing cuma disimpan di SharedPreferences HP ini dan
  tidak dikirim ke mana-mana di versi ini. **Jangan isi secret produksi**
  sebelum transport + penyimpanan amannya jelas.

## Langkah pairing berikutnya (rencana)

1. **opencode**: jalankan `opencode serve` di mesin/VPS, app nyambung ke
   HTTP API-nya (auth password server), sesi + diff asli.
2. **jcode**: gateway/relay di depan harness jcode (pola jcode-mobile),
   app nyambung via gateway itu.
3. **Muse**: lewat bot/bridge yang sudah ada (queue + watcher), Muse
   menerima perintah ketua tim dan mengembalikan rencana + verifikasi.
4. Orkestrasi beneran: Muse mecah tugas, hasil anggota dikumpulkan,
   verifikasi, lalu diff gabungan buat approve/reject.

## Build

Kotlin + Jetpack Compose Material3, minSdk 26, targetSdk 34,
package `com.azerostudio.kumikru`. CI GitHub Actions
(`.github/workflows/android.yml`) build debug APK tiap push ke `main`
(pola setup-gradle, tanpa gradlew wrapper).

## Rilis

- **v0.1.0** — MVP demo lokal pertama. APK: `kumikru-v0.1.0.apk` di
  GitHub Releases.
