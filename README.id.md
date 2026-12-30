# WhiteYun Long Screenshot: algoritme penyambungan

Ini adalah repositori riset yang terpisah dari aplikasi Android. Isinya menjelaskan cara mengubah rangkaian tangkapan layar saat menggulir menjadi satu gambar panjang yang dapat dipercaya. Kode aplikasi ada di [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot).

Dokumentasi teknis dengan rumus dan pseudocode ada di [`docs/algorithm.md`](docs/algorithm.md). Ringkasan tersedia dalam [中文](README.md) dan [English](README.en.md).

## Prinsip utama

**Bukti visual adalah sinyal utama; event gulir hanya menjadi prior. Jika bukti ambigu, jangan menebak—minta pemeriksaan manual.**

Pipeline mendeteksi tepi sistem yang stabil, mencari overlap dari kasar hingga 1 piksel, menggabungkan skor visual dan konsensus blok, memakai median 3–5 seam terakhir untuk konten berulang, memilih seam yang aman bagi teks, lalu menulis keluaran melalui berkas sementara yang diverifikasi. Pencarian terbatas di sekitar lintasan kira-kira ±48 px.

Kami menerima eksperimen phase correlation, optical flow, OCR, Top-K/Viterbi, GPU/WebAssembly, serta terjemahan baru. Gunakan gambar sintetis atau yang sudah dianonimkan; jangan unggah percakapan pribadi.

Bahasa lain: [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [العربية](README.ar.md)

Masukan · [wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="Kode QR WeChat">

</details>
