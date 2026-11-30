# THPS4 — Port Android Tidak Resmi

[English](README.md) · **Bahasa Indonesia** · [Español](README.es.md) · [Português](README.pt.md)

> [!IMPORTANT]
> **Proyek ini sudah pindah.** Pengembangan dan rilis baru sekarang berada di
> [THPS4-Port-Android](https://github.com/UnknuwProjects/THPS4-Port-Android).
> Repo ini diarsipkan: rilis di bawah tetap bisa diunduh, termasuk 1.1.0,
> tetapi tidak ada yang baru lagi yang diterbitkan di sini.

Port Android tidak resmi dari **Tony Hawk's Pro Skater 4** (Xbox),
dikompilasi ulang secara statis agar berjalan native di HP ARM64.

> **Repo ini hanya saluran rilis publik.** Pengembangan berlangsung di repo
> privat; yang ada di sini hanya README ini dan rilis-rilis stabil — tidak
> ada kode sumber, dan **tidak ada data game**.

## Game tidak disertakan

Port ini tidak memuat aset game apa pun. Untuk bermain, kamu menyediakan
**data game asli atau file ISO milikmu sendiri** dan menaruhnya di folder
`THPS4` pada penyimpanan bersama HP-mu:

```
/storage/emulated/0/THPS4/
```

Launcher akan memeriksa folder itu untukmu dan menunjukkan apa yang ia temukan.

## Apakah salinanmu resmi?

Port ini hanya dirilis di halaman ini. Semua build resmi ditandatangani
dengan sertifikat yang sama, sidik jari SHA-256:

```
12474f52e9b6a461bceb2af6882a0543d8dc6e49fc8fcb06ac25de83489885bb
```

Mulai 1.0.4, game memeriksanya sendiri saat menyala dan berhenti kalau
salinannya ditandatangani ulang. Salinan dari situs lain bisa berisi kode
tambahan yang diselipkan di dalamnya — itu bukan dari kami, dan apa pun
yang dilakukan salinan seperti itu bukan bagian dari proyek ini.

## Fitur

- Game penuh: Karier, Free Skate, Create-A-Skater, Park Editor, 2 pemain split-screen
- Bahasa Inggris / **terjemahan Indonesia penuh**, bisa diganti di launcher dan di dalam game
- Pengaturan Port di dalam menu Options bawaan game (grafis, bahasa, credit)
- Opsi grafis: skala render, batas FPS, VSync, anti-aliasing, filter layar, ultrawide, bloom, fog
- Meter performa di layar: FPS, nama GPU, beban & suhu GPU, CPU, RAM, baterai
- Dukungan mod: paket mod (tekstur, deck, suara, model, level), skater kustom, paket tekstur
- Musikmu sendiri: sistem soundtrack kustom bawaan game (WMA) plus pemutar My Music (MP3/OGG/FLAC/…)
- Multiplayer System Link lewat LAN, kontrol gamepad / keyboard / mouse / sentuh
- Launcher sebelum game: status folder game, pengelola mod, pengelola musik, pemeriksa pembaruan

## Syarat

- Android 10 atau lebih baru (API 29+), perangkat ARM64
- Salinan game milikmu sendiri (lihat di atas)

## Cara pasang

1. Unduh APK terbaru dari [Releases](../../releases).
2. Pasang (semua build ditandatangani dengan kunci yang sama, jadi pembaruan terpasang menimpa versi sebelumnya).
3. Taruh data game atau ISO milikmu di folder `THPS4`.
4. Buka **THPS4** lalu tekan **Launch Game**.

Launcher juga memeriksa repo ini untuk pembaruan dan bisa mengunduhkan
versi berikutnya untukmu.

## Main online

**Satu Wi-Fi** — System Link (sampai 8 pemain) dan 2P Online (2 pemain)
langsung jalan di jaringan lokalmu tanpa perlu diatur: satu HP jadi host,
HP lain bergabung dengan kode host dari halaman Multipemain di panel.

**Beda jaringan** — HP di balik NAT operator tidak bisa saling menjangkau
langsung. Dua jalan keluarnya:

- **Aplikasi VPN (bisa dipakai sekarang):** pasang Tailscale (gratis untuk
  pemakaian pribadi) di kedua HP dan masuk ke akun yang sama. Tiap HP
  mendapat alamat `100.x.x.x` — pakai alamat host sebagai target gabung di
  panel, persis seperti alamat LAN. System Link lewat VPN bisa menampung
  sampai 8 pemain, sama seperti di LAN.
- **Room online (hadir di 1.0.4):** panel mendapat Multiplayer Port — room
  publik di server komunitas. Buat room atau gabung dari daftarnya, tanpa
  aplikasi tambahan dan tanpa tukar kode. Satu room isinya 2 pemain (itu
  mode 2 pemain lokal game ini, dimainkan lewat internet), dan banyak room
  bisa jalan bersamaan. Daftar yang sama juga memuat room link: sesi System
  Link lewat internet sampai 8 pemain, bertanda LINK di daftar.

Apa pun jalurnya, kedua HP harus memakai **versi yang sama dengan mod yang
sama** dan memilih **level yang sama** — 2P Online hanya bertukar input
tombol dan tiap HP menjalankan salinan game-nya sendiri, jadi data game
yang berbeda tidak bisa tetap sinkron. Room di daftar bertanda kalau set
mod-nya berbeda dengan milikmu, dan panel bisa mengunduhkan paket milik
host untukmu — setelah satu kali mulai ulang, set mod milikmu sama dengan
room.

## Memakai mod

Port ini punya pemuat mod, dan halaman **Mods** di launcher yang mengaturnya: pack bisa dinyalakan atau dimatikan, diatur urutan prioritasnya, diimpor dari `.zip`, dan dihapus lagi dari sana. Semua yang di bawah ini juga bisa dilakukan manual pakai pengelola berkas.

### Mod berkas

Buat folder bernama `Mods` di folder yang sama dengan game (biasanya `THPS4/` di penyimpanan HP). Di dalamnya, tiru susunan game itu sendiri — setiap berkas duduk di bawah folder `data`, di jalur yang sama seperti di dalam game:

```
THPS4/
  Mods/
    data/
      textures/...        <- jalur asli di dalam game
```

Mod juga bisa tinggal di subfoldernya sendiri — itu namanya pack. Subfolder dihitung sebagai pack kalau isinya folder `data`, folder `Textures`, `skater.ini`, atau `mod.ini` (lihat di bawah). Pack dimuat menurut urutan nama, dan kalau dua mod mengganti berkas yang sama, yang menang adalah yang posisinya lebih tinggi di daftar launcher. Tekstur, deck, suara, model, dan level semuanya bisa diganti dengan cara ini, dalam format asli game. Batasnya: 96 MB per berkas, 384 MB total, berkas kosong dilewati, dan `data/pre/qb.prx` tidak pernah diambil dari Mods — berkas itu milik port-nya sendiri. Perubahan berlaku pada start berikutnya, dan semua yang dimuat (dan dilewati) pemuat tercatat di `thps4.log`.

### Deskripsi pack (mod.ini)

Pack bisa mendeskripsikan dirinya dengan `mod.ini` di folder utamanya:

```ini
Name = My Deck Pack
Version = 1.0
Author = Someone
Description = Six new decks for the skateshop.
Image = cover.png
Url = https://example.com/mypack
```

Semua barisnya opsional. `Image` menunjuk gambar di dalam pack, dan berkas bernama `cover`, `preview`, `logo`, atau `icon` (.png/.jpg/.webp) juga ketemu dengan sendirinya — launcher menampilkannya di kartu pack tersebut.

### Pack tekstur

Tekstur juga bisa ditukar sebagai PNG biasa. Di panel dalam game (halaman About), nyalakan **Dump textures as PNG** lalu main: setiap tekstur yang ditampilkan game ditulis ke `THPS4/Textures/Dump/`, dinamai menurut hash gambarnya — misalnya `3f9a….png`. Edit yang kamu mau (ukuran berapa pun boleh; gambar diskalakan ke ukuran asli teksturnya, dan mipmap-nya dibuat ulang), taruh ke `Mods/Textures/` dengan nama berkas yang sama, lalu start ulang dengan mod menyala. Versimu akan muncul di mana pun tekstur itu dipakai — pakaian karakter, deck, gambar level, menu. Hash-nya hanya menutupi gambarnya, jadi gambar yang sama yang dipakai di beberapa tempat akan terganti semuanya sekaligus. Folder `Textures` milik pack ikut dalam urutan prioritas yang sama dengan berkas-berkasnya, di atas folder `Mods/Textures/` yang lepas.

Dua pengecualian: cubemap dan tekstur 3D tidak ditukar dengan cara ini, dan di GPU langka yang punya dukungan tekstur BC/DXT bawaan, tekstur terkompresi mempertahankan aslinya (log akan mengatakannya) — di Mali dan kebanyakan GPU HP semuanya tercakup. Matikan lagi dump-nya setelah tekstur yang kamu butuhkan terkumpul; dump sedikit memakan kecepatan.

### Pack karakter

Folder pack yang berisi `skater.ini` menambahkan skater baru ke layar pilih karakter — klon dari pro yang sudah ada (model dan triknya sama, jadi selalu tampil) dengan nama, stance, dan stat versimu sendiri:

```ini
display_name = Raka Pradana
clone = mullen
stance = regular
speed = 8
rail_balance = 7
```

Selain nama, semuanya opsional, dan sampai 8 pack bisa dipasang. Pack juga bisa membawa berkas `data/` sendiri, misalnya tampilan tekstur baru untuk si klon.

### Musik sendiri

Taruh lagu di folder `Music` di dalam `THPS4/`. Lagu lepas membentuk satu soundtrack; tiap subfolder adalah soundtrack sendiri, dinamai menurut foldernya. Untuk sumber soundtrack bawaan game, lagunya harus berupa berkas **WMA**, dan akan muncul di game lewat **Sound Options → Soundtrack**. Sumber **My Music** di launcher memainkan folder yang sama secara langsung — MP3, M4A/AAC, OGG, Opus, FLAC, dan WAV, tanpa konversi. Batas untuk sumber WMA: 64 MB per lagu, 500 lagu per album, 100 album. (Lagu bawaan game terkemas di dalam `data/streams/wma/music_wma.wad`, jadi bukan berkas tunggal yang bisa diganti folder Mods.)

## Versi

Rilis di sini memakai versi semantik yang stabil — `MAJOR.MINOR.PATCH`
(rilis publik pertama: **1.0.0**). Catatan tiap rilis merinci apa yang
berubah. Build pengembangan (jalur `beta`) dites secara privat dan tidak
diterbitkan di sini; sebuah build diterbitkan setelah dianggap stabil.

## Laporan bug

Menemukan bug? Laporkan di
[halaman Issues](https://github.com/UnknuwProjects/THPS4-Android-Releases/issues)
dengan model HP, versi Android, dan kejadiannya. Kalau bisa, lampirkan file
`thps4.log` dari folder `THPS4/logs` di penyimpananmu — log itu membuat
sebagian besar bug bisa diperbaiki.

## Credit & dukungan

Port oleh **UNKNUW** — [github.com/UnknuwProjects](https://github.com/UnknuwProjects)

Dukung proyek ini:
[Sociabuzz](https://sociabuzz.com/unknuw/tribe) ·
[Saweria](https://saweria.co/Unknuw)

*Proyek fan tidak resmi. Tidak berafiliasi dengan Activision atau Neversoft.
Tony Hawk's Pro Skater 4 adalah merek dagang pemiliknya masing-masing.*
