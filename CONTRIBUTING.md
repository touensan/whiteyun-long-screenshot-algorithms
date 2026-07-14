# Contributing / 参与贡献

感谢你对长截屏拼接方案的兴趣。这个仓库优先接受可复现实验、失败案例、参数分析、跨平台实现和多语言文档。

## 提交前

- 先搜索已有 issue，说明你要解决的具体失败模式。
- 使用合成、打码或公开许可的图像；不要上传真实聊天、通知、账号或位置数据。
- 记录设备/渲染环境、帧尺寸、重叠范围、阈值、候选数、共识分数和输出尺寸。
- 算法改动请附一个最小可运行检查或一组可复现的指标；不要只贴“看起来更好”。

## 欢迎的贡献

- overlap search、phase correlation、optical flow、OCR seam 等对照实现；
- 周期性内容和可变滚动步长的合成数据；
- Android 之外的 Rust / Python / WebAssembly / OpenCV 适配；
- 失败保护、可解释的置信度和人工复核设计；
- README 翻译。新增语言请从 `README.en.md` 和 `docs/algorithm.md` 同步术语。

## Pull request 建议

标题直接写结果，例如 `Add phase-correlation baseline` 或 `Translate algorithm notes to Swahili`。正文包含：问题、方法、数据、结果、已知限制，以及是否改变默认阈值。大改动先开 issue 讨论。

English-speaking contributors are welcome. A translation may be partial, but it must link to the English technical source and keep units, thresholds, and failure semantics intact.
