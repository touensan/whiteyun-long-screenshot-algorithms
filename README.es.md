# WhiteYun Long Screenshot: algoritmo de unión

Este repositorio independiente documenta cómo convertir capturas consecutivas de desplazamiento en una imagen larga confiable. No contiene el código de la aplicación Android; ese código está en [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot).

La especificación técnica, con fórmulas y pseudocódigo, está en [`docs/algorithm.md`](docs/algorithm.md). Resumen en [中文](README.md) y [English](README.en.md).

## Principio

**La evidencia visual es la señal principal; los eventos de desplazamiento solo son una prioridad previa. Si hay ambigüedad, se solicita revisión manual en vez de adivinar.**

El flujo detecta bordes fijos, busca solapes desde una escala gruesa hasta 1 píxel, calcula puntuación visual y consenso por bloques, usa la mediana de los últimos 3–5 solapes confirmados para resolver contenido repetido, elige una unión segura para el texto y escribe mediante un archivo temporal verificado. La búsqueda acotada alrededor de la trayectoria es de aproximadamente ±48 px.

Se aceptan comparaciones con correlación de fase, flujo óptico, OCR, rutas Top-K/Viterbi, GPU/WebAssembly y nuevas traducciones. Usa imágenes sintéticas o anonimizadas; no subas chats ni notificaciones reales.

Más idiomas: [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md)

Comentarios · [wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="Código QR de WeChat">

</details>
