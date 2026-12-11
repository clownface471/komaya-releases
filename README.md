# Komaya

**Ruang kerja komik untuk kreator, penerjemah, dan studio kecil. Gratis untuk semua.**
*A comic workspace for creators, translators and small studios. Free for everyone.*

[Unduh / Download](https://github.com/clownface471/komaya-releases/releases/latest) ·
[Dukung Komaya / Support Komaya](#dukung-komaya) · [EULA](EULA.md) · [English](#english)

![Beranda Komaya](screenshots/beranda.png)

Repo ini hanya berisi installer (di [Releases](https://github.com/clownface471/komaya-releases/releases)),
tangkapan layar, dan syarat pakai. Kode Komaya tidak dibagikan (closed source).
*This repository only holds the installers, screenshots and terms of use. Komaya's code is not
published.*

## Bahasa Indonesia

Siapkan komikmu sendiri untuk rilis, kerjakan terjemahan komik, novel, dan video yang kamu punya
izinnya, dan kelola pesanan commission dalam satu aplikasi Windows. Semua berjalan di komputermu:
proyek, pesanan, dan berkasmu tidak diunggah ke mana pun.

**Semua modul gratis**, tanpa akun, kunci lisensi, atau aktivasi:

- **Kreator**: tambahkan halamanmu (PNG, JPG, WEBP, PSD, Krita .kra, Clip Studio .clip), tulis
  naskah, dan Komaya menaruh balon teks (bicara, pikiran, teriak, bisik, narasi, SFX). Ubah
  longstrip jadi halaman manga atau sebaliknya. Cek sebelum cetak/unggah, lalu ekspor dengan preset
  platform (WEBTOON, Tapas, MangaToon, GlobalComix, cetak doujinshi Jepang, Amazon KDP), termasuk
  TIFF CMYK dengan profil warna. Pustaka aset (font, gaya balon, SFX, lembar tokoh) dan moodboard.
- **Commission**: daftar pesanan klien dengan tenggat, harga, mata uang, status, dan lampiran.
  Ekspor CSV.
- **Merch & Cetak**: file siap cetak untuk stiker, poster, acrylic stand, ganci akrilik, dan ganci
  pin, dengan garis bantu bleed dan area aman serta tanda ⚠. Garis potong otomatis dari gambar
  transparan (PDF CutContour + SVG), lubang ganci dan alas acrylic stand, lapisan tinta putih
  untuk akrilik, pratinjau hasil jadi. Profil percetakan bisa disimpan.
- **Penerjemah Komik**: deteksi teks, baca teks (OCR), bersihkan, terjemahkan, dan susun ulang teks
  di halaman. Hasil bisa diperiksa dan disunting per balon; kotak yang perlu dicek diberi ⚠.
  Gambar asli tidak diubah.
- **Penerjemah Teks**: novel dan teks panjang (.txt, .docx, .epub) per paragraf, dengan glosarium
  dan memori terjemahan. Editor dua kolom, tanda ⚠, ekspor ke format aslinya.
- **Penerjemah Audio/Video**: transkripsi dengan waktu, terjemahan, lalu ekspor subtitle SRT, VTT,
  ASS, TXT, atau LRC.
- **Promo**: video tegak 9:16 untuk Shorts/Reels dari halaman komikmu, dengan judul dan musik.
- Bahasa tujuan terjemahan: Indonesia dan Inggris. Mesin terjemahan: Ollama (lokal, gratis) atau
  layanan online dengan API key-mu sendiri (Gemini, DeepL, Groq).
- Riwayat versi proyek, cadangan data, tema warna sendiri.

**Untuk siapa**: komikus dan ilustrator yang merilis karya sendiri, penerjemah resmi atau berizin,
dan studio kecil. Pakai Komaya hanya untuk karya milikmu atau karya yang kamu punya izin untuk
menerjemahkannya.

### Unduh dan pasang

Unduh `Setup-Komaya-<versi>.exe` dari [Releases](https://github.com/clownface471/komaya-releases/releases/latest),
lalu jalankan. Komaya dipasang untuk pengguna Windows-mu saja (tanpa hak admin). Versi baru
dipasang di atas versi lama; proyek dan setelanmu tetap ada. Kalau kamu setuju saat Komaya pertama
dibuka, Komaya memberi tahu bila ada versi baru di halaman ini.

Boleh dibagikan ke siapa saja tanpa biaya, asalkan berkas installer utuh dan tidak diubah
(lihat [EULA](EULA.md)).

### Syarat sistem

- Windows 10 atau 11, 64-bit.
- Ruang disk: ±600 MB untuk aplikasi. Model AI diunduh saat modul pertama kali disiapkan
  (Penerjemah Komik ±90 MB, Penerjemah Audio/Video ±0,5 GB). Model tambahan opsional untuk
  Penerjemah Komik (manga-ocr ±120 MB dan pembersih LaMa) dipasang manual bila ingin hasil lebih
  baik (petunjuknya di Bantuan aplikasi).
- Kartu grafis tidak wajib. GPU NVIDIA mempercepat transkripsi (paket GPU opsional, diunduh
  terpisah); kartu grafis lain dipakai lewat DirectML.
- RAM: minimal 8 GB (Komaya sendiri memakai paling banyak ±2,2 GB, saat transkripsi audio
  panjang). Untuk terjemahan lokal dengan Ollama disarankan 16 GB, atau kartu grafis dengan
  VRAM 8 GB.
- Internet dipakai untuk mengunduh model (selalu ditanya dulu), mesin terjemahan online, dan cek
  pembaruan sekali sehari bila kamu menyetujuinya (melihat halaman Releases ini; bisa dimatikan
  kapan saja di halaman Modul).

### Windows menampilkan "Windows melindungi PC Anda"?

Installer Komaya belum ditandatangani sertifikat kode berbayar, jadi Windows SmartScreen belum
mengenalnya. Peringatan ini tidak berarti ada virus. Cara melanjutkan:

1. Klik **Info selengkapnya** (More info).
2. Pastikan tertulis *Aplikasi: Setup-Komaya-…exe*, lalu klik **Tetap jalankan** (Run anyway).

Kalau peramban menahan unduhan (mis. Edge: "jarang diunduh"), buka menu **…** di unduhan itu,
pilih **Simpan** (Keep), lalu **Tetap simpan**.

Untuk memastikan berkasnya asli, bandingkan hash-nya dengan SHA-256 di catatan rilis. Di
PowerShell: `Get-FileHash .\Setup-Komaya-…exe`. Unduh Komaya hanya dari halaman ini. Kalau hash
berbeda, jangan jalankan berkasnya dan hubungi pyonkuro.studio@gmail.com.

### Tangkapan layar

| Penerjemah Komik | Kreator | Merch & Cetak |
|---|---|---|
| ![Penerjemah Komik](screenshots/penerjemah-komik.png) | ![Kreator](screenshots/kreator.png) | ![Merch & Cetak](screenshots/merch.png) |

Halaman komik di tangkapan layar: [Pepper&Carrot](https://www.peppercarrot.com) episode 6 oleh
David Revoy, lisensi CC BY 4.0.

## Dukung Komaya

Komaya gratis dan akan tetap gratis. Kalau Komaya membantumu, kamu bisa mendukung
pengembangannya dengan donasi. Donasi bersifat sukarela dan tidak membuka fitur apa pun: semua
orang mendapat Komaya yang sama.

*Komaya is free and will stay free. If it helps you, you can support its development with a
donation. Donations are voluntary and unlock nothing: everyone gets the same Komaya.*

**Link donasi segera menyusul. / Donation link coming soon.**

---

## English

Get your own comic ready for release, translate comics, novels and videos you have the rights to,
and keep track of commission orders, all in one Windows app. Everything runs on your computer:
your projects, orders and files are never uploaded.

**Every module is free**, with no account, license key or activation:

- **Creator**: add your pages (PNG, JPG, WEBP, PSD, Krita .kra, Clip Studio .clip), write the
  script, and Komaya places the balloons (speech, thought, shout, whisper, captions, SFX). Turn a
  long strip into manga pages or the other way round. Check before printing or uploading, then
  export with platform presets (WEBTOON, Tapas, MangaToon, GlobalComix, Japanese doujinshi print,
  Amazon KDP), including CMYK TIFF with a colour profile. Asset library (fonts, balloon styles,
  SFX, character sheets) and a moodboard.
- **Commissions**: a client order list with deadlines, prices, currencies, status and attachments.
  CSV export.
- **Merch & Print**: print-ready files for stickers, posters, acrylic stands, acrylic keychains and
  pin buttons, with bleed and safe-area guides and ⚠ warnings. Automatic cut lines from
  transparent pictures (PDF CutContour + SVG), keychain holes and acrylic stand bases, a white ink
  layer for acrylic, and a finished-look preview. Printer profiles can be saved.
- **Comic Translator**: detect text, read it (OCR), clean, translate and typeset the page. Review
  and edit every balloon; boxes worth checking are marked ⚠. Your original images are never
  changed.
- **Text Translator**: novels and long texts (.txt, .docx, .epub) paragraph by paragraph, with a
  glossary and translation memory. Two-column editor, ⚠ marks, export to the original format.
- **Audio/Video Translator**: timed transcription and translation, exported as SRT, VTT, ASS, TXT
  or LRC subtitles.
- **Promo**: vertical 9:16 videos for Shorts/Reels from your comic pages, with a title and music.
- Translation targets: Indonesian and English. Translation engines: Ollama (local, free) or online
  services with your own API key (Gemini, DeepL, Groq).
- Project version history, data backup, custom colour themes.

**Who it is for**: comic artists and illustrators who publish their own work, official or licensed
translators, and small studios. Use Komaya only on your own work or on work you have permission to
translate.

### Download and install

Download `Setup-Komaya-<version>.exe` from [Releases](https://github.com/clownface471/komaya-releases/releases/latest)
and run it. Komaya installs for your Windows user only (no admin rights needed). Install a new
version over the old one; your projects and settings stay. If you agree when Komaya first opens,
it tells you when a new version appears on this page.

You may share it with anyone free of charge, as long as the installer file is complete and
unmodified (see the [EULA](EULA.md)).

### System requirements

- Windows 10 or 11, 64-bit.
- Disk space: about 600 MB for the app. AI models are downloaded when you first set up a module
  (Comic Translator about 90 MB, Audio/Video Translator about 0.5 GB). Optional extra models for
  the Comic Translator (manga-ocr about 120 MB and the LaMa cleaner) can be added manually for
  better results (instructions in the app's Help).
- No graphics card required. An NVIDIA GPU speeds up transcription (optional GPU pack, separate
  download); other graphics cards are used through DirectML.
- RAM: 8 GB minimum (Komaya itself uses at most about 2.2 GB, while transcribing long audio).
  For local translation with Ollama, 16 GB is recommended, or a graphics card with 8 GB VRAM.
- Internet is used to download models (you're always asked first), for online translation engines,
  and for a once-a-day update check if you agree to it (it looks at this Releases page; can be
  turned off any time on the Modules page).

### Windows says "Windows protected your PC"?

The Komaya installer is not signed with a paid code-signing certificate yet, so Windows
SmartScreen does not recognise it. The warning does not mean there is a virus. To continue:

1. Click **More info**.
2. Check that it says *App: Setup-Komaya-…exe*, then click **Run anyway**.

If your browser holds the download (e.g. Edge: "not commonly downloaded"), open the **…** menu on
that download, choose **Keep**, then **Keep anyway**.

To make sure the file is genuine, compare its hash with the SHA-256 in the release notes. In
PowerShell: `Get-FileHash .\Setup-Komaya-…exe`. Download Komaya only from this page. If the hash
differs, do not run the file and contact pyonkuro.studio@gmail.com.

Comic pages in the screenshots: [Pepper&Carrot](https://www.peppercarrot.com) episode 6 by David
Revoy, CC BY 4.0.

To support Komaya, see [Dukung Komaya / Support Komaya](#dukung-komaya) above.
