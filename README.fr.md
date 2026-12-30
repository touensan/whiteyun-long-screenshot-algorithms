# WhiteYun Long Screenshot : algorithme d’assemblage

Ce dépôt indépendant décrit comment assembler une suite de captures obtenues par défilement en une longue image fiable. Le code de l’application Android est séparé, dans [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot).

La documentation technique (formules et pseudo-code) se trouve dans [`docs/algorithm.md`](docs/algorithm.md). Voir aussi le résumé [中文](README.md) et [English](README.en.md).

## Principe

**La preuve visuelle est prioritaire ; les événements de défilement ne sont qu’un a priori. En cas d’ambiguïté, on demande une vérification humaine au lieu de deviner.**

Le pipeline détecte les bords fixes, recherche le recouvrement du grossier au pixel près, combine score visuel et consensus par blocs, utilise la médiane des 3 à 5 dernières jointures pour les contenus répétés, choisit une coupe qui évite les lignes de texte et écrit dans un fichier temporaire vérifié. La recherche autour de la trajectoire est limitée à environ ±48 px.

Les expériences de corrélation de phase, flux optique, OCR, chemins Top-K/Viterbi, GPU/WebAssembly et les traductions sont les bienvenues. Utilisez des images synthétiques ou anonymisées, jamais des conversations privées.

Autres langues : [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md)

Vos retours · [wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="Code QR WeChat">

</details>
