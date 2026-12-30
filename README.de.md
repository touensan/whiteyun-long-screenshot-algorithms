# WhiteYun Long Screenshot: Stitching-Algorithmus

Dieses eigenständige Repository beschreibt, wie aufeinanderfolgende Scroll-Screenshots zu einem verlässlichen langen Bild verbunden werden. Der Android-App-Code liegt getrennt in [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot).

Die technische Referenz mit Formeln und Pseudocode steht in [`docs/algorithm.md`](docs/algorithm.md); Kurzfassungen gibt es auf [中文](README.md) und [English](README.en.md).

## Grundsatz

**Visuelle Belege sind maßgeblich; Scroll-Ereignisse dienen nur als Prior. Bei Mehrdeutigkeit wird nicht geraten, sondern eine manuelle Prüfung verlangt.**

Die Pipeline erkennt stabile Ränder, sucht Überlappungen von grob bis pixelgenau, kombiniert visuellen Score und Blockkonsens, nutzt den Median der letzten 3–5 bestätigten Nähte bei wiederholten Inhalten, wählt eine textfreundliche Naht und veröffentlicht erst nach Prüfung einer temporären Datei. Die begrenzte Pfadsuche umfasst ungefähr ±48 px.

Beiträge zu Phasenkorrelation, optischem Fluss, OCR, Top-K/Viterbi, GPU/WebAssembly und Übersetzungen sind willkommen. Bitte nur synthetische oder anonymisierte Bilder verwenden.

Weitere Sprachen: [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md)

Feedback · [wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="WeChat-QR-Code">

</details>
