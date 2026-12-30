# WhiteYun 긴 스크린샷: 스티칭 알고리즘

이 저장소는 Android 앱과 분리된 알고리즘 연구·협업 공간입니다. 연속 스크롤 캡처에서 겹치는 영역과 접합선을 찾고, 불확실한 경우를 안전하게 표시하는 방법을 설명합니다.

앱 구현은 [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot)에 있으며, 수식과 의사코드는 [`docs/algorithm.md`](docs/algorithm.md)에 있습니다. 중국어 개요는 [`README.md`](README.md), 영어판은 [`README.en.md`](README.en.md)입니다.

## 핵심 원칙

**시각적 증거를 우선하고 스크롤 이벤트는 사전 정보로만 사용합니다. 증거가 부족하면 임의로 선택하지 않고 수동 검토로 보냅니다.**

고정 시스템 영역 제거, 거친 검색 후 1픽셀 정밀화, 블록 합의도, 최근 3～5개 접합의 중앙값을 이용한 궤적 보정, 텍스트를 자르지 않는 안전한 seam, 검증된 임시 파일 기반 스트리밍 출력을 사용합니다. 궤적 재검색 범위는 약 ±48 px입니다.

반복 카드·채팅, 낮은 텍스처, 가변 스크롤에 대한 개선을 환영합니다. 광류, 위상 상관, OCR, Top-K/Viterbi, GPU·WebAssembly 구현과 번역도 좋습니다. 실제 개인정보가 있는 캡처 대신 합성 또는 비식별 데이터를 사용해 주세요.

언어: [中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md)

피드백 · [wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="WeChat QR 코드">

</details>
