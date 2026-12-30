# WhiteYun 長いスクリーンショット：画像結合アルゴリズム

これは Android アプリ本体とは分離した、長いスクリーンショットの結合方法を研究・共有するリポジトリです。連続したスクロール画像から、重複領域、接合位置、信頼度を説明可能な形で求めます。

実装本体は [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot) にあります。技術的な基準文書は [`docs/algorithm.md`](docs/algorithm.md)、中国語の概要は [`README.md`](README.md)、英語版は [`README.en.md`](README.en.md) です。

## 重要な考え方

**画像の視覚的な証拠を第一にし、スクロールイベントは事前情報としてだけ使います。曖昧な場合は推測せず、手動確認に戻します。**

処理は、固定されたシステム領域の検出、粗い検索から 1 px までの重複探索、ブロック一致率、直近 3～5 個の接合の中央値による軌跡補助、文字を切りにくい安全な接合、検証後のストリーミング出力で構成されます。軌跡の再検索幅はおよそ ±48 px です。

周期的なチャットタイル、固定ヘッダー、低テクスチャ画面などの失敗例と、新しい光フロー、位相相関、OCR、Top-K/Viterbi の提案を歓迎します。個人情報を含むスクリーンショットは投稿せず、合成画像または匿名化した指標を使ってください。

他の言語：[中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md)

フィードバック：[wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="WeChat の QR コード">

</details>
